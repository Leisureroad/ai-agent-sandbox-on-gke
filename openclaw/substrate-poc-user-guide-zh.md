# OpenClaw × Agent Substrate on GKE —— 飞书多用户智能体 POC 搭建指南

> 版本：v1.0（基于 Agent Substrate v1.0.0、OpenClaw 2026.11.2、GKE 1.37 Rapid）
> 适用对象：希望在 GKE 上为**每个终端用户运行一个隔离的 AI 智能体沙箱**，并通过**飞书**对话的团队

---

## 目录

1. [方案概述](#1-方案概述)
2. [架构](#2-架构)
3. [前置条件](#3-前置条件)
4. [第一步：准备工作目录与环境变量](#4-第一步准备工作目录与环境变量)
5. [第二步：创建 GCP 基础设施与 GKE 集群](#5-第二步创建-gcp-基础设施与-gke-集群)
6. [第三步：安装 Agent Substrate](#6-第三步安装-agent-substrate)
7. [第四步：配置智能体存储（Filestore VolumePool / 本地快照）](#7-第四步配置智能体存储)
8. [第五步：创建飞书应用](#8-第五步创建飞书应用)
9. [第六步：构建镜像](#9-第六步构建镜像)
10. [第七步：部署 OpenClaw 网关、模板与控制台](#10-第七步部署-openclaw-网关模板与控制台)
11. [第八步：弹性扩缩容（NAP + ComputeClass + Standby Buffer + 预热）](#11-第八步弹性扩缩容)
12. [验证清单](#12-验证清单)
13. [使用两个界面](#13-使用两个界面)
14. [优化方案汇总](#14-优化方案汇总)
15. [性能参考数据](#15-性能参考数据)
16. [常见问题与排障](#16-常见问题与排障)
17. [生产化建议](#17-生产化建议)
18. [清理环境](#18-清理环境)

---

## 1. 方案概述

### 1.1 目标

| 能力 | 说明 |
|---|---|
| 一人一沙箱 | 每个飞书用户（私聊）或每个飞书群对应一个独立的 OpenClaw 智能体，运行在 gVisor 沙箱中，彼此隔离 |
| 空闲自动挂起 | 对话空闲 30 秒后，沙箱连同**进程内存 + 文件系统**做快照并释放计算资源 |
| 消息自动唤醒 | 用户再次发消息时，从快照恢复，**对话上下文和工作区文件都还在**，通常 2–7 秒 |
| 多用户零配置 | 新用户第一次给机器人发消息时自动创建沙箱，不需要预先登记 |
| 飞书群聊 | 群里 @机器人 即可对话，每个群一个共享的智能体 |
| 弹性扩缩容 | 活跃用户数超过当前 Worker 数时自动扩容 Worker；节点不足时由 GKE Standby Capacity Buffer 秒级提供预热节点 |
| 两个界面 | ① 智能体集群管理控制台；② 终端用户对话视图（可模拟多用户） |

### 1.2 核心思路：网关常驻 + 智能体按需

OpenClaw 被拆成两部分：

- **网关（Gateway，常驻）**：接入飞书 WebSocket，负责会话路由、空闲检测与挂起。很轻，一个 Pod 即可。
- **智能体（Actor，按需）**：真正调用大模型、读写工作区的 OpenClaw 实例。每个会话一个，由 Substrate 在 gVisor 沙箱中运行，空闲即挂起。

这样，1000 个注册用户里只有正在说话的那部分会占用计算资源。Worker（运行沙箱的 Pod）数量只需要覆盖**并发活跃**用户数。

### 1.3 能力归属：Substrate 内置 vs 网关插件实现

方案里的各项能力并非都由 Substrate 提供。Substrate 是一个“低主张”的运行时，只负责沙箱的调度、快照与网络；**什么时候挂起、会话怎么路由、出错后怎么恢复**，由上层（本方案中是 OpenClaw 网关里的 `substrate` 插件）决定。

| 能力 | 由谁提供 | 说明 |
|---|---|---|
| gVisor 沙箱、Worker 预热池（WorkerPool） | **Substrate 内置** | |
| 内存 + 文件系统快照（suspend / resume / revert） | **Substrate 内置** | 通过 `SuspendActor` / `RevertActor` 等 API 或 `kubectl ate` 调用 |
| **收到请求自动唤醒** | **Substrate 内置** | atenet-router 发现 actor 处于挂起状态时，分配 Worker、恢复快照、再转发请求（等待上限由 `--parked-request-budget` 控制） |
| 出网默认拒绝、按 actor 的出网策略 | **Substrate 内置**（策略内容由插件下发） | |
| **空闲自动挂起**（默认 30s） | **网关插件**（`idle-suspender.ts`） | Substrate v1.0 **没有**空闲超时 / TTL 配置，只提供挂起 API；官方文档的表述是“由用户或上层系统在 actor 空闲时请求挂起”。actor 在沙箱里没有 ateapi 凭证，不能自己挂起，所以由持有凭证、也最清楚会话活跃度的网关来做 |
| 同步挂起（快照写入 GCS 才算完成） | **网关插件**（调用时加 `--mode=sync`） | Substrate 默认异步挂起，见 11.5 |
| 会话 → actor 路由、新用户自动建 actor | **网关插件**（`actor-router.ts`、`reply_dispatch` 兜底） | 按飞书私聊 SenderId / 群 ID 哈希出 `conv-<hash>` |
| actor 被删后自动重建、CRASHED 后自动 revert | **网关插件**（`acp-runtime.ts`、`actor-provisioner.ts`） | 见 14.5 第 10、13 条 |
| Worker 扩缩容、节点预热、Churn | **控制台内置控制器**（`dashboard2/autoscaler.mjs`） | Substrate v1.0 的 WorkerPool 只暴露 `/scale`，没有内置 autoscaler |

> [!NOTE]
> `extensions/substrate` 插件源自 Substrate 官方示例仓库 [agent-substrate/always-on-agent](https://github.com/agent-substrate/always-on-agent)（OpenClaw on Agent Substrate），空闲挂起、会话路由、ACP 后端都来自该示例。本方案在其基础上做的修改见文末“附：与上游 always-on-agent 的差异”。

---

## 2. 架构

```mermaid
flowchart LR
  subgraph Feishu["飞书开放平台"]
    U1["用户 A 私聊"]
    U2["用户 B 私聊"]
    G1["群聊 @机器人"]
  end

  subgraph GKE["GKE 集群"]
    subgraph ns_openclaw["命名空间 openclaw"]
      GW["OpenClaw Gateway<br/>+ substrate 插件<br/>+ Envoy mTLS sidecar"]
      DB["管理控制台 / 对话视图<br/>+ 自定义扩缩容控制器"]
    end
    subgraph ate["命名空间 ate-system（Substrate 控制面）"]
      API["ate-api-server"]
      RT["atenet-router"]
      EG["atenet-egress"]
      PG[("Postgres")]
    end
    subgraph workers["命名空间 openclaw-workers"]
      W1["Worker Pod 1<br/>gVisor 沙箱: Actor A"]
      W2["Worker Pod 2<br/>gVisor 沙箱: Actor B"]
      W3["Worker Pod 3<br/>空闲"]
    end
    CB["CapacityBuffer<br/>standby 节点（挂起态）"]
  end

  GCS[("GCS 快照桶")]
  FS[("Filestore VolumePool<br/>（可选）")]
  GEM["Gemini API"]

  U1 & U2 & G1 -- WebSocket --> GW
  GW -- "kubectl-ate: 创建/挂起" --> API
  GW -- "HTTP over mTLS" --> RT
  RT --> W1 & W2
  W1 & W2 -- 快照 --> GCS
  W1 & W2 -. 工作区 .-> FS
  W1 & W2 -- "出网策略 (TLS 透传)" --> EG --> GEM
  DB -- 扩缩 WorkerPool --> workers
  CB -. 节点不足时秒级恢复 .-> workers
```

### 2.1 一条消息的生命周期

```mermaid
sequenceDiagram
  participant U as 飞书用户
  participant GW as Gateway(插件)
  participant API as ate-api
  participant RT as atenet-router
  participant W as Worker(gVisor)
  U->>GW: 发送消息
  GW->>GW: 按 SenderId/群 ID 计算 actor 名 conv-xxxx
  alt 首次对话
    GW->>API: CreateActor(从 golden 模板) + 出网策略
  end
  GW->>RT: POST /v1/chat/completions (mTLS, Host=actor)
  RT->>API: actor 已挂起 → ResumeActor
  API->>W: 分配空闲 Worker，下载并恢复快照
  W-->>RT: 就绪（通常 2-7s）
  RT-->>GW: 流式回复
  GW-->>U: 回复消息
  Note over GW: 空闲 30s
  GW->>API: SuspendActor → 内存+磁盘快照写入 GCS，Worker 释放
```

### 2.2 组件清单

| 组件 | 来源 | 作用 |
|---|---|---|
| Agent Substrate v1.0.0 | 开源 `github.com/agent-substrate/substrate`，公开镜像 `ghcr.io/agent-substrate/substrate:v1.0.0` | 沙箱生命周期、快照、路由、出网控制 |
| substrate-gke 工具 | 开源 `github.com/ai-on-gke/substrate-gke`（`tools/setup-gcp`、`tools/cleanup-gcp`） | 一键创建 GCP 资源和集群 |
| Filestore CSI（Substrate overlay） | 开源 `kubernetes-sigs/gcp-filestore-csi-driver` 的 `deploy/kubernetes/overlays/substrate` | 每个智能体挂载一块 Filestore VolumePool 卷（可选） |
| OpenClaw 2026.11.2-slim | 公开镜像 `ghcr.io/openclaw/openclaw`（按 digest 固定） | 智能体与网关 |
| POC 代码 | 本仓库 [`openclaw/substrate-poc/`](./substrate-poc/) | 网关插件、镜像构建、部署脚本、控制台、扩缩容控制器 |

---

## 3. 前置条件

### 3.1 GCP

- 一个有 Owner（或同等权限）的 GCP 项目，已绑定结算账号
- 启用 API：`container`、`compute`、`artifactregistry`、`cloudbuild`、`storage`、`iam`、`file`（使用 Filestore 时）
- 配额：所选区域至少 **40 vCPU**（2×n2d-standard-8 系统节点 + 1–2 台 n2d-standard-8 Worker 节点（含 standby）+ 弹性余量）
- 如需 Filestore 存储：在**同一 VPC、同一区域**内已有或可创建 Filestore **VolumePool**

> [!TIP]
> 选机型前先确认区域内库存。POC 期间 `c3-standard-8` / `n2-standard-8` 曾遇到 `ZONE_RESOURCE_POOL_EXHAUSTED`，改用 **n2d** 系列后正常。

### 3.2 本地工具

| 工具 | 版本 |
|---|---|
| gcloud SDK | 最新 |
| kubectl | ≥ 1.33 |
| Go | ≥ 1.25（用于运行 setup 工具和编译 `kubectl-ate`），设置 `GOTOOLCHAIN=auto` |
| git、jq、python3 | 任意近期版本 |
| Docker | 可选（镜像统一用 Cloud Build 构建） |

### 3.3 其他

- **Gemini API Key**（Google AI Studio 或 GCP 控制台中创建）
- **飞书企业自建应用**（第 8 节创建）

---

## 4. 第一步：准备工作目录与环境变量

```bash
export WORK=$HOME/openclaw-poc && mkdir -p $WORK && cd $WORK

# 1) 开源组件
git clone https://github.com/agent-substrate/substrate.git && (cd substrate && git checkout v1.0.0)
git clone https://github.com/ai-on-gke/substrate-gke.git
git clone --depth 1 https://github.com/kubernetes-sigs/gcp-filestore-csi-driver.git   # 使用 Filestore 时

# 2) POC 代码（本仓库 openclaw/substrate-poc/ 目录）
git clone https://github.com/Leisureroad/ai-agent-sandbox-on-gke.git
cp -r ai-agent-sandbox-on-gke/openclaw/substrate-poc openclaw-demo

# 3) 密钥目录（不要提交到任何仓库）
mkdir -p secrets && chmod 700 secrets
echo -n "<你的 Gemini API Key>" > secrets/gemini.key
openssl rand -hex 24 > secrets/gateway.token
touch secrets/feishu-peers.txt                    # 可留空，见 10.3
```

目录结构必须如下，`deploy.sh` 依赖这些相对路径：

```text
$WORK/
├── substrate/                  # Substrate v1.0.0 源码
├── substrate-gke/              # setup-gcp / cleanup-gcp + .ate-dev-env.sh
├── gcp-filestore-csi-driver/   # 可选
├── openclaw-demo/              # POC 代码包
└── secrets/                    # gemini.key, gateway.token, feishu-peers.txt
```

创建环境文件 `substrate-gke/.ate-dev-env.sh`，把 `<...>` 换成你的值：

```bash
#!/usr/bin/env bash
export PATH="$HOME/google-cloud-sdk/bin:$HOME/go/bin:$PATH"
export GOTOOLCHAIN=auto
export PROJECT_ID="<project-id>"
export PROJECT_NUMBER="<project-number>"
export CLOUDSDK_CORE_PROJECT="$PROJECT_ID"

export GCE_REGION=us-central1
export CLUSTER_LOCATION=us-central1-c
export NETWORK=<vpc 名称>             # 使用 Filestore 时须与 VolumePool 同一 VPC
export SUBNETWORK=<子网名称>

export CLUSTER_NAME=openclaw-demo
export CLUSTER_VERSION=1.37
export RELEASE_CHANNEL=rapid
export NODE_POOL_NAME=substrate-node-pool
export NODE_MACHINE_TYPE=n2d-standard-8
export ENABLE_NESTED_VIRTUALIZATION=false
export BOOT_DISK_SIZE_GB=200
export KUBECTL_CONTEXT=

export BUCKET_NAME="snap-openclaw-demo-${PROJECT_ID}"
export SNAPSHOT_LOCATION="gs://${BUCKET_NAME}/"
export SNAPSHOT_TRANSFER_GSA_NAME=ate-snapshot-transfer
export NODE_GSA_NAME=ate-gke-node
export ATELET_SNAPSHOT_ACCESS=false

export ARTIFACT_REGISTRY_REPOSITORY=ate-images
export KO_DOCKER_REPO="${GCE_REGION}-docker.pkg.dev/${PROJECT_ID}/ate-images"
export KO_DEFAULTPLATFORMS=linux/amd64

# 可选：Filestore VolumePool
export VOLUMEPOOL_LOCATION=us-central1
export VOLUMEPOOL_NAME=<volume-pool 名称>

export KUBECONFIG="$HOME/.kube/openclaw-demo.yaml"
```

```bash
source $WORK/substrate-gke/.ate-dev-env.sh
gcloud auth login && gcloud auth application-default login
```

### 4.1 项目相关值全部来自环境变量

代码包中不再写死任何项目 ID 或区域，客户无需修改代码文件：

| 位置 | 取值来源 |
|---|---|
| `deploy/deploy.sh` | 读取 `.ate-dev-env.sh`（可用 `ENV_FILE=/path/to/env.sh` 指定其他文件）中的 `PROJECT_ID`（必填）、`GCE_REGION`（默认 `us-central1`）、`ARTIFACT_REGISTRY_REPOSITORY`（默认 `ate-images`）、`NODE_GSA_NAME`（默认 `ate-gke-node`）；也可直接设置 `NODE_SA` 覆盖节点服务账号 |
| `deploy/computeclass.yaml.tmpl` | `${NODE_SA}` 由 `deploy.sh` 渲染为 `<NODE_GSA_NAME>@<PROJECT_ID>.iam.gserviceaccount.com` |
| `build/cloudbuild-*.yaml` | 镜像地址为 `${_REGION}-docker.pkg.dev/${PROJECT_ID}/${_AR_REPO}`：`PROJECT_ID` 由 Cloud Build 按 `--project` 自动填入；`_REGION`（默认 `us-central1`）和 `_AR_REPO`（默认 `ate-images`）可通过 `--substitutions` 覆盖 |

唯一可能需要按需修改的是智能体人设：`openclaw-demo/build/actor/SOUL.md`、`IDENTITY.md`（默认是中文助手 “Ada”）。

---

## 5. 第二步：创建 GCP 基础设施与 GKE 集群

```bash
cd $WORK/substrate-gke && source .ate-dev-env.sh
go -C tools/setup-gcp run . bootstrap --create-repository 2>&1 | tee ../bootstrap.log
```

该命令会创建：

- GKE Standard 集群（含 Substrate 系统节点池、Postgres 节点池、Worker 节点池）
- GCS 快照桶 `snap-openclaw-demo-<project>`，以及快照传输 GSA
- 节点 GSA `ate-gke-node` 及所需 IAM
- Artifact Registry 仓库 `ate-images`

```bash
gcloud container clusters get-credentials $CLUSTER_NAME --zone $CLUSTER_LOCATION --project $PROJECT_ID
kubectl get nodes -o wide
```

---

## 6. 第三步：安装 Agent Substrate

### 6.1 安装控制面（使用公开发布的 v1.0.0 镜像）

```bash
cd $WORK/substrate
go run ./cmd/ate-setup deploy ate-system \
  --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/openclaw/sa/openclaw-gateway,spiffe://cluster.local/ns/openclaw/sa/openclaw-dashboard,spiffe://cluster.local/ns/ate-system/sa/atenet-client \
  --image-repo ghcr.io/agent-substrate/substrate --image-tag v1.0.0 \
  --sandbox-classes=gvisor --preview=ExternalVolumes

go install ./cmd/kubectl-ate          # 安装 kubectl ate 插件
kubectl -n ate-system get pods        # ate-api-server / ate-controller / atenet-router / atenet-egress 均为 Running
```

参数说明：

- `--ingress-allowed-spiffe-ids`：Substrate v1.0 的 router **只接受 SPIFFE mTLS**，只有白名单里的身份能访问智能体。这里放网关和控制台的 ServiceAccount。
- `--preview=ExternalVolumes`：开启外部卷（Filestore VolumePool），使用本地存储时也建议保留。

### 6.2 调大 router 的请求等待时间（重要）

沙箱冷启动（新节点首次恢复）可能需要 50 秒以上。router 默认只让请求等待 5 秒，超时会直接返回 504。把它调到 180 秒：

```bash
kubectl -n ate-system patch deploy atenet-router --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--parked-request-budget=180s"}]'
kubectl -n ate-system rollout status deploy/atenet-router
```

> [!WARNING]
> 这是直接修改 Deployment 的补丁。**任何 `ate-setup deploy`（包括 Substrate 升级流程中的 `deploy atenet` / `deploy ate-system`）都会覆盖它**，之后需要再打一次，并确认参数还在：
>
> ```bash
> kubectl -n ate-system get deploy atenet-router \
>   -o jsonpath='{.spec.template.spec.containers[0].args}' | tr ',' '\n' | grep parked-request-budget
> ```

---

## 7. 第四步：配置智能体存储

`deploy.sh` 通过 `STORAGE` 变量二选一：

| 选项 | 存储布局 | 适用 |
|---|---|---|
| `STORAGE=filestore`（推荐） | OpenClaw 工作目录 `~/.openclaw/workspace` 用 Substrate `durableDir`（随快照保存）；**用户文件**放在每个用户独享的 Filestore VolumePool 卷（2 GiB），挂载在 `/home/node/files`，在工作区里以 `files/` 软链接出现 | 生产推荐：用户文件独立于快照长期保存 |
| `STORAGE=local` | 工作目录和文件都在 `durableDir`，随快照存到 GCS | 零依赖；Filestore 不可用时 |

> [!IMPORTANT]
> **为什么工作目录不直接放 Filestore**：OpenClaw 2026.11 用硬链接原子写入工作区的引导文件和状态文件，而 Filestore NFS 卷经 gVisor（9p）挂进沙箱后不支持硬链接，会报 `Workspace filesystem does not support atomic bootstrap publication`，对话回复为空。因此只把**用户文件**放 Filestore。（2026.8.2 没有这个要求，但为了两个版本行为一致，仍采用同一布局。）

### 7.1 创建 VolumePool 并安装 Filestore CSI

```bash
# 1) 新建 VolumePool（与 GKE 同 VPC、同区域；v1beta1 预览 API）
TOKEN=$(gcloud auth print-access-token)
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  "https://file.googleapis.com/v1beta1/projects/$PROJECT_ID/locations/$VOLUMEPOOL_LOCATION/volumePools?volumePoolId=$VOLUMEPOOL_NAME" \
  -d "{\"network\": \"projects/$PROJECT_ID/global/networks/$NETWORK\", \"defaultVolumeQuotaMib\": 2048}"
gcloud filestore instances list --location $VOLUMEPOOL_LOCATION   # 等底层实例变为 READY（约 10 分钟）

# 2) 安装 Filestore CSI（Substrate overlay）并创建 StorageClass
cd $WORK/gcp-filestore-csi-driver/deploy/kubernetes/overlays/substrate
./deploy.sh --project-id $PROJECT_ID --volumepool-location $VOLUMEPOOL_LOCATION \
  --volumepool-name $VOLUMEPOOL_NAME --storageclass-name substrate-volumepool-sc

# 3) 让 CSI node 组件也跑在带 compute-class taint 的 Worker 节点上（否则沙箱挂不上卷）
kubectl -n gcp-filestore-csi-driver patch ds gcp-filestore-csi-node --type=merge \
  -p '{"spec":{"template":{"spec":{"tolerations":[{"operator":"Exists"}]}}}}'

# 4) CSI 控制器证书安全网：每 12 小时重启一次控制器，避免证书过期导致建卷失败
kubectl apply -f $WORK/openclaw-demo/deploy/filestore-csi-cert-refresh.yaml
```

> [!CAUTION]
> POC 中遇到的 Filestore 问题：① 旧 VolumePool 唯一的底层实例长期 `REPAIRING`，且已达 100 个 share 上限，只能新建池；② CSI 控制器的 24 小时证书过期后没有自动轮换，建卷报 `x509: certificate has expired`（重启控制器即可，CronJob 自动处理）；③ Substrate v1.0 的外部卷是预览功能，所有 `kubectl ate` 调用需要带 `--preview`（代码包已内置）；④ 新卷根目录为 `root:root 0755`，沙箱内无法 chown，所以 Filestore 版 actor 镜像（`:demo-fs`）以 root 运行。

---

## 8. 第五步：创建飞书应用

1. 打开飞书开放平台 → **创建企业自建应用** → 记下 **App ID**（`cli_...`）和 **App Secret**。
2. **添加应用能力** → 机器人。
3. **权限管理**，开通以下权限：
   - `im:message`（获取与发送单聊、群组消息）
   - `im:message.p2p_msg:readonly`（读取用户发给机器人的单聊消息）
   - `im:message.group_at_msg:readonly`（接收群聊中 @机器人 的消息，**群聊必需**）
   - `im:message:send_as_bot`（以应用身份发消息）
   - `contact:user.base:readonly`（可选，用于显示用户名）
4. **事件与回调** → 订阅方式选 **使用长连接接收事件**（WebSocket，不需要公网回调地址）→ 添加事件 `im.message.receive_v1`。
5. **版本管理与发布** → 创建版本并发布。可用范围设为需要试用的人员或部门。
6. 把凭据写入集群（集群在第 10 节部署后存在命名空间；也可以先建好命名空间）：

```bash
kubectl create namespace openclaw --dry-run=client -o yaml | kubectl apply -f -
kubectl -n openclaw create secret generic openclaw-feishu \
  --from-literal=FEISHU_APP_ID=cli_xxxxxxxx \
  --from-literal=FEISHU_APP_SECRET='xxxxxxxx' \
  --dry-run=client -o yaml | kubectl apply -f -
```

> [!IMPORTANT]
> 每次修改权限后，都必须**重新发布版本**才会生效。群聊不响应时，最常见的原因就是缺少 `im:message.group_at_msg:readonly` 或修改后没有重新发布。

---

## 9. 第六步：构建镜像

所有镜像都用 Cloud Build 构建。OpenClaw 版本通过 `_OPENCLAW_IMAGE`（按 digest 固定）选择，**网关和 actor 必须用同一个**；推荐 **2026.8.2**（快照约 70 MB，见 14.3）。

```bash
cd $WORK/openclaw-demo
V8=ghcr.io/openclaw/openclaw@sha256:5d25165995041caa6a7175bec82b25ad98c44eb269bb42435da8e27ec06e6be4   # 2026.8.2-slim
SUBS="_REGION=${GCE_REGION},_AR_REPO=${ARTIFACT_REGISTRY_REPOSITORY},_OPENCLAW_IMAGE=$V8"
B="gcloud builds submit --project $PROJECT_ID --region $GCE_REGION"
$B --substitutions=$SUBS,_TAG=demo-v8 --config build/cloudbuild-gateway.yaml .                      # 网关
$B --substitutions=$SUBS,_TAG=demo-fs-v8,_RUN_AS_UID=0 --config build/cloudbuild-actor.yaml .         # actor（Filestore 版，root）
$B --substitutions=$SUBS,_TAG=demo-v8,_RUN_AS_UID=1000 --config build/cloudbuild-actor.yaml .         # actor（本地存储版，churn 用）
$B --substitutions=_REGION=${GCE_REGION},_AR_REPO=${ARTIFACT_REGISTRY_REPOSITORY} --config build/cloudbuild-dashboard2.yaml .   # 控制台
```

| 镜像 | 内容 | 关键点 |
|---|---|---|
| `openclaw-actor:demo-fs-v8` / `:demo-v8` | OpenClaw slim + 人设文件 + 预热 entrypoint + 就绪探针 `wakeup.mjs` | `RUN_AS_UID`：本地存储版 1000，Filestore 版 0；精简插件 `plugins.allow` |
| `openclaw-gateway:demo-v8` | OpenClaw slim + 编译后的 `substrate` 插件 + `kubectl-ate v1.0.0` | 飞书插件版本自动与 OpenClaw 版本一致 |
| `openclaw-dashboard:demo` | 控制台 + 扩缩容控制器 + churn + 生命周期视图 | 见 11.4、13 |

不带 `OPENCLAW_VERSION` 时使用 2026.11.2 的默认 tag（`demo`、`demo-fs`）。

---

## 10. 第七步：部署 OpenClaw 网关、模板与控制台

### 10.1 一键部署

```bash
cd $WORK/openclaw-demo/deploy
source ../../substrate-gke/.ate-dev-env.sh
# 前提：已按 11.2 开启集群节点自动配置（NAP），ComputeClass 和 CapacityBuffer 依赖它
OPENCLAW_VERSION=2026.8.2 \
STORAGE=filestore VOLUMEPOOL_STORAGECLASS=substrate-volumepool-sc \
FEISHU_PEERS=$(paste -sd, ../../secrets/feishu-peers.txt) FEISHU_ENABLED=true \
./deploy.sh

# churn 压测用的本地存储模板（只建模板，不动网关）
TEMPLATE_ONLY=true OPENCLAW_VERSION=2026.8.2 STORAGE=local ./deploy.sh
```

非默认的 OpenClaw 版本会自动使用独立的镜像 tag、模板名和网关状态 PVC（后缀 `-v8`），回滚只需去掉 `OPENCLAW_VERSION` 再执行一次。

`deploy.sh` 是幂等的，依次完成：

0. 渲染并应用 Worker 节点类 **ComputeClass** `openclaw-workers`，以及 Standby / Active 两个 **CapacityBuffer**（仅在不存在时创建，重复部署不会覆盖控制台里改过的份数；设置 `CAPACITY_BUFFER_ENABLED=false` 可跳过）
1. 创建命名空间 `openclaw-workers`，部署 **WorkerPool** `openclaw`（默认 3 个 Worker，每个 request 500m/3.5Gi，limit 4CPU/4Gi）
2. 创建命名空间 `openclaw`（打上 `ate.dev/api-access=true` 标签）和密钥
3. 创建 **atespace** `openclaw-demo`，并通过 access policy 把 `editor` 角色授予网关和控制台的 SA
4. 创建 golden **ActorTemplate**（Filestore 模式为 `openclaw-agent-warm-fs6-v8`，本地存储模式及 churn 压测为 `openclaw-agent-warm2-v8`）：
   - `wakeupProbe: GET :8079/, timeout 900s`：actor 镜像的 entrypoint 在 OpenClaw `/readyz` 通过后，先在沙箱内跑一次本地预热对话，再启动 `wakeup.mjs` 打开 8079 端口；`wakeup.mjs` 在每次唤醒时补齐引导文件并创建 `files/` 软链接，且始终返回就绪。golden 因此包含**完整初始化后的 agent 运行时**，新用户首轮不用再等约 40 秒的懒加载（详见 14.2）
   - `preferredFidelity: SNAPSHOT_FIDELITY_MEMORY`：连同进程内存一起快照，唤醒后直接接着对话
   - 资源：1 vCPU / 2.5 GiB
5. 部署 **Gateway**（OpenClaw + substrate 插件 + Envoy mTLS sidecar）和 **Dashboard**（含 LoadBalancer）

```bash
kubectl -n openclaw rollout status deploy/openclaw-gateway --timeout=400s
kubectl -n openclaw get svc openclaw-dashboard     # 记下 EXTERNAL-IP
kubectl ate get actor-templates -a openclaw-demo
```

> [!NOTE]
> 首次创建模板时，Substrate 会冷启动一个 OpenClaw 来生成 golden 快照：2026.8.2 本地存储约 **1.5 分钟**、Filestore 约 **3 分钟**；2026.11 约 3–5 分钟。之后所有新用户都从这个快照派生，不再冷启动。

### 10.2 网关关键配置（`gateway.yaml.tmpl`，已内置）

| 配置 | 值 | 作用 |
|---|---|---|
| `acp.backend` | `substrate` | 对话交给 Substrate 智能体处理 |
| `plugins.entries.substrate.config.idleTimeoutSeconds` | `30` | 空闲多久后挂起（可通过 `IDLE_TIMEOUT_SECONDS` 调整） |
| `session.dmScope` | `per-channel-peer` | 每个飞书用户一个会话 |
| `channels.feishu.connectionMode` | `websocket` | 长连接，不需要公网回调 |
| `channels.feishu.dmPolicy` / `allowFrom` | `open` / `["*"]` | 允许所有可见范围内的用户私聊 |
| `channels.feishu.groupPolicy` / `requireMention` / `groupSessionScope` | `open` / `true` / `group` | 群里 @机器人 才回复，每个群一个智能体 |
| `agents.defaults.model` | `google/gemini-3-flash-preview` | 可改为其他 Gemini 模型 |
| actor 镜像 `openclaw.json`：`tools.web.search.provider` / `plugins.entries.google.config.webSearch.model` | `gemini` / `gemini-3-flash-preview` | 联网搜索走 Gemini grounding（只需要 `generativelanguage.googleapis.com` 出网）。默认的 `gemini-2.5-flash` 在该 API 上返回 404，智能体会回复“搜索工具出现技术故障” |
| Envoy `x-forwarded-for` | `%ENVIRONMENT(POD_IP)%` | OpenClaw 2026.11 要求代理带客户端归属头，缺失会返回 403 |

### 10.3 多用户路由（零配置）

- **自动路由**：插件在 `reply_dispatch` 阶段做兜底。任何没有显式绑定的飞书私聊（按 `SenderId`）或群聊（按群 ID）都会自动路由到它自己的智能体，名字是 `conv-<hash>`，首次对话时自动创建。
- **显式绑定（可选）**：`secrets/feishu-peers.txt` 中每行一个用户的 `open_id`（`ou_...`），`deploy.sh` 会为其生成 ACP 精确绑定。不需要逐个登记用户，留空即可。

### 10.4 智能体出网

Substrate v1.0 默认**拒绝沙箱的所有出网（包括 DNS）**。插件在创建每个智能体后，立即为它下发出网策略（`deploy/egress-policy.yaml`）：

```yaml
rules:
- tls_passthrough:
    hostnames: [generativelanguage.googleapis.com]
    ports: { numbers: [443] }
```

需要访问其他外部服务（如企业知识库、搜索 API）时，把对应域名加进 `gateway.yaml.tmpl` 中的 `egress-policy.yaml`，然后重新部署。

---

## 11. 第八步：弹性扩缩容

### 11.1 设计

```mermaid
flowchart TD
  A["活跃用户数 active + 排队 waiting"] --> B{"desired = active + spare<br/>(限制在 min..max)"}
  B -->|"desired > replicas"| C["立即扩容 WorkerPool"]
  B -->|"desired < replicas"| D["冷却 180s 后每次缩 1 个"]
  C --> E{"节点放得下?"}
  E -->|是| F["Worker 秒级就绪"]
  E -->|否| G["Pending Pod → GKE 恢复 standby 节点（~30s）<br/>不够时 NAP 新建节点"]
  G --> H["控制器在新节点上跑一个预热沙箱<br/>（拉取并解压镜像、缓存 golden 快照）"]
  H --> I["之后该节点上的唤醒约 2s"]
```

三层分别负责：

| 层 | 机制 | 作用 |
|---|---|---|
| Worker 层 | 自定义控制器（控制台内置）按活跃用户数扩缩 WorkerPool | 秒级响应，决定跑多少个沙箱槽位 |
| 节点层 | GKE NAP + ComputeClass `openclaw-workers` | 按 Pending Pod 自动创建或回收 n2d-standard-8 节点（每节点最多放 7 个 Worker） |
| 预备层 | GKE **CapacityBuffer（standby / active）** | standby：预留已初始化并**挂起**的节点，闲置时不收计算费用，需要时约 20–30 秒恢复；active：预留**运行中**的空闲容量，新 Worker 立即调度（按运行节点计费） |

> [!NOTE]
> **为什么不用 HPA？** GKE 没有现成的“活跃沙箱数”指标。HPA 方案需要把 Substrate 指标导出到 Cloud Monitoring，再配 Custom Metrics Adapter，链路长、响应慢（通常 30–60s）。POC 采用自定义控制器：直接读取 Substrate 的 actor 状态，在 1 秒内决策，还能顺带做节点预热。生产上两种方式都可以，见第 17 节。

### 11.2 启用节点自动配置（NAP）和 ComputeClass

Standard 集群上，Standby CapacityBuffer **必须由 NAP + ComputeClass 承载**。用普通的手工节点池会报 `NotTriggerScaleUp`。

```bash
gcloud container clusters update $CLUSTER_NAME --zone $CLUSTER_LOCATION \
  --enable-autoprovisioning --min-cpu 0 --max-cpu 96 --min-memory 0 --max-memory 384 \
  --autoprovisioning-service-account ate-gke-node@${PROJECT_ID}.iam.gserviceaccount.com

# ComputeClass 由 deploy.sh 渲染并应用（deploy/computeclass.yaml.tmpl），无需手动 apply
```

`computeclass.yaml.tmpl` 的要点：`machineType: n2d-standard-8`、`nodePoolAutoCreation.enabled: true`、`whenUnsatisfiable: ScaleUpAnyway`。WorkerPool 通过 `nodeSelector: cloud.google.com/compute-class: openclaw-workers` 调度到这类节点。

### 11.3 创建 Standby CapacityBuffer

```bash
# deploy.sh 已自动应用 deploy/capacitybuffer.yaml，这里只需检查状态
kubectl -n openclaw-workers get capacitybuffer openclaw-worker-standby -o yaml
```

- `PodTemplate openclaw-worker-shape`：与 Worker Pod 相同的规格（500m / 3584Mi，带 compute-class 容忍）
- `CapacityBuffer`：`provisioningStrategy: buffer.gke.io/standby-capacity`，`replicas: 7`，即预留一整台 n2d-standard-8 节点

约 5 分钟后，GKE 会创建一台节点，初始化完成后把它**挂起**。可在 Compute Engine 实例列表中看到它处于 `SUSPENDED` 状态。

同一个文件里还有一个 **Active CapacityBuffer** `openclaw-worker-active`（`provisioningStrategy: buffer.x-k8s.io/active-capacity`，默认 `replicas: 0`）。两者对比：

| | Standby Buffer | Active Buffer |
|---|---|---|
| 预留形式 | 已初始化后**挂起**的节点 | 运行中节点上的空闲容量（虚拟占位 Pod，条件 `FakePodsInjected`） |
| 闲置成本 | 只收磁盘费用 | 按运行节点计费 |
| 被消耗后的就绪时间 | 约 20–30s（恢复节点） | 立即（节点已在运行） |
| 消耗后 | GKE 自动再建一台节点并挂起，补满份数 | CA 自动补足空闲容量 |

> [!IMPORTANT]
> **buffer 只在 Worker Pod 因“现有节点放不下”而 Pending 时才会被消耗。** 每份 = 1 个 Worker 的资源（500m / 3.5Gi），一台 n2d-standard-8 约放 7–8 个 Worker。
> - 如果 `AUTOSCALE_MAX` 很小（例如 9），2 台运行节点就能放下全部 Worker，永远不会 Pending，buffer 也就不会被触发。演示 buffer 时请把上限调到 21 以上（`dashboard.yaml.tmpl` 默认已改为 21，也可在控制台在线修改）。
> - Active Buffer 的份数如果小于现有节点上的空位，CA 认为已满足，不会新拉节点；要看到“多一台空闲运行节点”，份数需要大于现有空位。
> - 控制台上 buffer 的大数字是**设定的份数**（`spec.replicas`），被消耗后 GKE 会自动补回，所以这个数字通常不变；实际发生的恢复看“已恢复”计数、节点构成行和事件流。

**触发演示**：

1. 控制台把“最多 Worker”调到 21，点 **⚡ Churn 20**：Worker 需求超过 2 台节点的容量，Pending Pod 触发 standby 节点恢复，事件流出现“Standby 节点 xxx 已被恢复”，随后 GKE 再建一台新的挂起节点补足份数。
2. Active：把 Active Buffer 设为大于现有空位的份数（例如 12），等出现一台“空闲运行节点”，再点 Churn 20，新 Worker 直接落在这台节点上。演示后改回 0 以节省成本。

### 11.4 自定义扩缩容控制器（控制台内置）

控制器代码在 `dashboard2/autoscaler.mjs`，通过 `dashboard.yaml.tmpl` 中的环境变量配置：

| 变量 | 默认值 | 说明 |
|---|---|---|
| `AUTOSCALE` | `true` | 总开关 |
| `AUTOSCALE_MIN` / `AUTOSCALE_MAX` | `3` / `21` | Worker 副本上下限（上限太小时 buffer 不会被触发，见 11.3） |
| `AUTOSCALE_SPARE` | `1` | 在活跃数之外额外保留的空闲 Worker，调大可降低新用户的等待 |
| `AUTOSCALE_COOLDOWN_MS` | `180000` | 缩容冷却时间，每次只缩 1 个 |
| `CAPACITY_BUFFER` / `ACTIVE_CAPACITY_BUFFER` | `openclaw-worker-standby` / `openclaw-worker-active` | 控制台展示并可在线调整的 buffer |

**节点预热**：控制器发现新的 Worker 节点后，会在该节点上创建一个 `warmup-*` 临时沙箱，让 atelet 先拉取并解压 OpenClaw 镜像、缓存 golden 快照，完成后立即删除。一次只预热一个节点，每个节点最多重试 3 次。

> [!NOTE]
> 沙箱镜像由 atelet 自己的镜像缓存拉取，不经过 containerd，所以 **GKE Image Streaming 对沙箱冷启动没有加速效果**。控制器层面的预热才是有效手段。

控制台“自动扩缩容”面板可以实时查看 active / waiting / desired / replicas、运行中的 GKE 节点数、两个 buffer、节点构成、预热状态和事件流，也可以在线修改 min / max / spare（保存在 ConfigMap `openclaw-autoscaler-config`，控制台重启后保留）以及 Active / Standby buffer 份数（0–21）。

---

### 11.5 缩容 / 节点回收时 actor 会不会丢记忆

Worker Pod 被删除（控制器缩容、GKE 回收节点、节点升级、Spot 抢占）时，actor 的结果取决于它当时的状态：

| actor 状态 | 结果 | 记忆 |
|---|---|---|
| `SUSPENDED`（快照已在 GCS） | 不受影响，下次唤醒到任意空闲 Worker | 完整保留 |
| `SUSPENDING`（正在挂起） | Worker 收到 SIGTERM 后会等快照上传完成再退出，实测正常进入 `SUSPENDED` | 完整保留 |
| `RUNNING`（正在对话） | 沙箱被终止，actor 变为 `CRASHED`；下一条消息到来时网关自动 `revert` 到最后一次挂起的快照，再重发消息 | 退回到**上一次挂起时**，只丢本次唤醒后的对话（通常 1–2 轮） |

> [!IMPORTANT]
> 网关必须使用**同步挂起**（`kubectl ate suspend --mode=sync`，代码包已内置）。Substrate 默认是异步挂起：快照先留在节点本地，稍后才上传 GCS。如果节点在上传前被回收，最新快照就丢了，唤醒时会 `CRASHED`，`revert` 也只能退回更早的快照。POC 中真实发生过一次：一个飞书用户的 actor 被退回到了 golden 初始状态。同步挂起每次多花约 10–15 秒，但发生在用户空闲之后，用户感知不到。

实测（POC）：

- 同步挂起后，快照立即是 `durableSnapshot: COMPLETED`。
- 挂起过程中删除 Worker：actor 正常进入 `SUSPENDED`，记忆完整。
- 运行中删除 Worker：actor 变为 `CRASHED`。下一条消息触发网关自动 `RevertActor`，19 秒后正常回复，保留了上次挂起前的记忆，丢失了崩溃前那一轮的新信息。

可选的进一步加固（POC 未实现）：控制器给有 actor 在运行的 Worker Pod 打上 `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"`，让 GKE 只回收全空闲的节点；缩容前先主动挂起目标 Worker 上的 actor。

---

## 12. 验证清单

| # | 验证项 | 操作 | 预期 |
|---|---|---|---|
| 1 | 控制面健康 | `kubectl -n ate-system get pods` | 全部 Running |
| 2 | Worker 就绪 | `kubectl ate get workers` | 3 个 Worker 空闲 |
| 3 | 模板就绪 | `kubectl ate get actor-templates -a openclaw-demo` | golden 快照已生成 |
| 4 | 网页对话 | 打开 `http://<EXTERNAL-IP>/chat`，以“张三”身份发消息 | 首次约 50s，之后几秒内回复 |
| 5 | 自动挂起 | 等待 30s，查看控制台 | actor 变为 `SUSPENDED`，Worker 被释放 |
| 6 | 唤醒恢复上下文 | 问“我刚才说了什么？” | 2–7s 回复，内容连贯 |
| 7 | 工作区持久化 | 让智能体写文件 `note.txt`，挂起后再让它读出来 | 内容一致 |
| 8 | 飞书私聊 | 在飞书中搜索机器人并私聊 | 收到以 `🤖` 开头的回复 |
| 9 | 新用户零配置 | 让一位没有登记的同事私聊机器人 | 自动创建新的 `conv-*` 沙箱并回复 |
| 10 | 飞书群聊 | 把机器人拉进群，发 `@机器人 你好` | 群内回复；不 @ 时不回复 |
| 11 | 并发扩容 | 在对话视图同时让 7 个模拟用户发消息 | Worker 3→7，节点增加，standby 节点恢复 |
| 12 | 缩容 | 停止对话 | 冷却 180s 后每次缩 1 个 Worker |
| 13 | 删除后自愈 | 在控制台删除某用户的 actor，该用户再发消息 | 自动重建并回复（之前的记忆会丢失） |
| 14 | 挂起持久化 | 对话后等待 30s，执行 `kubectl ate get actor <name> -a openclaw-demo -o json \| jq '.status.snapshots'` | 最新快照的 `durableSnapshot.state` 为 `COMPLETED` |
| 15 | 崩溃自愈 | actor 处于 RUNNING 时删除它的 Worker Pod，等状态变为 `CRASHED` 后再发消息 | 网关自动 revert 并回复，保留上次挂起前的记忆 |

压测示例（7 个并发用户）：

```bash
IP=<EXTERNAL-IP>
for u in zhangsan:张三 lisi:李四 wangwu:王五 zhaoliu:赵六 sunqi:孙七 zhouba:周八 wujiu:吴九; do
  id=${u%%:*}; name=${u#*:}
  ( t0=$(date +%s)
    curl -s -m 300 -X POST http://$IP/api/chat -H 'content-type: application/json' \
      -d "{\"user\":\"$id\",\"displayName\":\"$name\",\"text\":\"你好，用两句话介绍一下你自己\"}" >/dev/null
    echo "$name 用时 $(( $(date +%s)-t0 ))s" ) &
done; wait
curl -s http://$IP/api/state | jq '.autoscaler | {active, waiting, desired, replicas, readyReplicas}'
```

---

## 13. 使用两个界面

### 界面一：管理控制台 `http://<EXTERNAL-IP>/`

- **智能体列表**：状态（RUNNING / SUSPENDED / RESUMING）、所在 Worker 与节点、快照代数、所属飞书用户
- **Worker 池**：每个 Worker 当前承载哪个智能体，挂起后释放情况一目了然
- **操作**：挂起、删除、查看日志、全部挂起
- **自动扩缩容面板**：参数、节点、standby buffer、预热进度、事件时间线
- **唤醒耗时分解**：download / oci_unpack / restore 等各阶段耗时

> [!WARNING]
> “删除”会同时删掉该用户的快照和工作区，用户再发消息时会作为新用户重新开始。只想释放资源时请用“挂起”。

### 控制台新增功能

- **实例表**：分页（每页 5 个，RUNNING 排前）；点击实例名，右侧展开该 Actor 的**生命周期面板**，再次点击或点 ✕ 关闭；名字旁的 ↗ 打开全屏页 `/lifecycle?actor=<name>`。
- **生命周期**：按 Actor 展示每次 唤醒 → 对话 → 空闲 → 挂起，耗时分解（调度/路由、下载快照、解压镜像、恢复进程、对话、空闲、Checkpoint、上传快照）来自 atelet 的 `Restore / Checkpoint timing breakdown` 日志（控制台需要读取 `ate-system` Pod 日志的只读权限，已内置）。
- **自动扩缩容面板**：
  - KPI：活跃 + 排队会话、目标 Worker 数、就绪 / 期望 Worker、**运行中的 GKE 节点（台）**、Active Buffer 份数、Standby Buffer 份数（附挂起节点数和“已恢复”次数）。
  - **Worker 节点构成**行：运行中节点（其中由 standby 恢复的）、空闲运行节点、挂起的 standby 节点、准备中节点，以及每台节点上的 Worker 数。
  - 在线输入框：Worker 最少 / 最多 / 预留空闲，Active / Standby buffer 份数。
  - standby 恢复检测：GKE 恢复节点时会移除 standby taint，控制台记住曾是 standby 的节点，在 taint 消失时记录恢复时间（写入 ConfigMap），并在事件流中提示。
- **⚡ Churn 10 / 20**：合成 Actor 在 Worker 池上循环 唤醒→占用 1.5s→挂起；排队的 Actor 计入扩容需求（会触发 Worker 扩容和 standby 节点恢复）；结束后自动删除 churn Actor；使用 `CHURN_TEMPLATE`（本地存储模板），不创建 Filestore 卷。

### 界面二：终端用户对话视图 `http://<EXTERNAL-IP>/chat`

- 以飞书风格展示每个用户的对话，包含真实飞书用户和网页模拟用户
- 可以新增模拟用户（如张三、李四），无需飞书账号即可演示多用户并发
- 每条回复显示首字节延迟，并标注本次是热回复还是挂起后唤醒

> [!CAUTION]
> 控制台的 LoadBalancer 默认对 `0.0.0.0/0` 开放。请在部署时用 `DASHBOARD_SOURCE_RANGES='["<你的办公网段>/32"]'` 限制访问来源。

---

## 14. 优化方案汇总

本节先列**让沙箱唤醒、启动更快的优化**（14.1），再给出定位瓶颈的分析过程（14.2、14.3）。POC 中遇到的错误及修复放在最后（14.5），可以直接作为实施检查表。

### 14.1 唤醒与启动提速

**效果一览**（OpenClaw 2026.8.2，gVisor，n2d-standard-8 Worker 节点；明细见第 15 节）：

| 场景 | 优化前 | 优化后 |
|---|---|---|
| 新用户首轮对话 | 约 49 s（golden 抓在懒加载之前） | **约 12 s**（预热 golden，节点已缓存） |
| 老用户唤醒，命中节点本地快照 | 2.0 s（2026.11） | **0.3 s**（另加 Filestore 挂载约 3.1 s） |
| 老用户唤醒，从 GCS 下载快照 | 15.4 s（2026.11，快照 339 MB） | **7.2 s**（快照 69 MB） |
| 挂起（checkpoint） | 7.3 s | **0.3 s** |
| 新节点上第一次唤醒 | 约 60 s（镜像解压约 45 s） | **约 2 s**（节点已预热） |
| 冷节点上的第一个请求 | 等 5 s 后返回 504 | 等待最长 180 s，正常回复 |

#### A. 快照与 golden：让沙箱“热启动”

| # | 优化 | 做法 | 效果 |
|---|---|---|---|
| 1 | **内存级快照** | ActorTemplate 设 `preferredFidelity: SNAPSHOT_FIDELITY_MEMORY`，进程内存和文件系统一起存快照 | 唤醒后进程直接续跑，不重新启动 OpenClaw（gVisor 中冷启动约 240 s） |
| 2 | **golden 在完全就绪后才抓** | 模板加 `wakeupProbe: GET :8079/`，超时 900 s | golden 不会抓在 OpenClaw 启动到一半，新用户第一条消息不再返回 503 |
| 3 | **预热 golden** | `build/actor/entrypoint.sh`：`/readyz` 通过后，先在沙箱内对 `127.0.0.1` 发一次本地对话，完成 agent 运行时的懒加载，再打开 8079 端口通过探针 | 新用户首轮从约 49 s 降到**约 12 s**（分析见 14.2） |
| 4 | **精简 actor 插件** | `build/actor/openclaw.json` 设 `plugins.allow: ["google", "memory-core", "web-readability"]` | 运行时加载的插件从 14 个降到 1 个，快照小约 6%，挂起从 17.9 s 降到 15.9 s |
| 5 | **改用 OpenClaw 2026.8.2** | `OPENCLAW_VERSION=2026.8.2`（网关和 actor 用同一个 digest） | 快照从 339 MB 降到 **69 MB**；下载唤醒 15.4 → 7.2 s；本地唤醒 2.0 → 0.3 s；checkpoint 7.3 → 0.3 s（见 14.3） |
| 6 | **Filestore 只放用户文件** | OpenClaw 工作区留在 Substrate durable dir，用户文件放 Filestore 卷并软链接为 `files/` | 绕开 2026.11 的硬链接要求；用户文件不进快照，快照保持小 |

#### B. 容量与缓存：唤醒时有 Worker、有节点、有本地缓存

| # | 优化 | 做法 | 效果 |
|---|---|---|---|
| 7 | **Worker 数少于用户数** | 空闲 30 s 自动挂起并让出 Worker | 3 个 Worker 即可服务数十个注册用户；唤醒时更容易有空闲 Worker |
| 8 | **自定义扩缩容控制器**（控制台内置，见 11.4） | 目标 Worker 数 = active + waiting + spare，限制在 min..max；缩容冷却 180 s，每次缩 1 个 | 并发上升后 1 s 内扩容；缩容平滑、不抖动 |
| 9 | **GKE Standby CapacityBuffer**（NAP + ComputeClass，见 11.3） | 预留已初始化并**挂起**的节点 | 需要时约 30 s 恢复，比新建节点（2–3 分钟）快得多；挂起期间不收计算费用 |
| 10 | **Active CapacityBuffer**（可选） | 预留**运行中**的空闲容量 | 新 Worker 立即调度（按运行节点计费） |
| 11 | **新节点预热**（warmup actor） | 控制器在新 Worker 节点上跑一个 `warmup-*` 临时沙箱，让 atelet 先拉取并解压镜像、缓存 golden 快照 | 首个用户不再承担约 45 s 的镜像解压；预热后该节点唤醒约 2 s |
| 12 | **Worker 规格对齐节点** | Worker request 500m / 3.5Gi、CPU limit 4，一台 n2d-standard-8 放 7 个 | 装箱率高，一份 buffer 正好对应一个 Worker；每台节点 Worker 多，唤醒更容易命中节点本地快照 |
| 13 | 可选：`AUTOSCALE_SPARE=2` | 多保留一个常驻空闲 Worker | 新用户在扩容瞬间也不用等节点 |

#### C. 请求链路

| # | 优化 | 做法 | 效果 |
|---|---|---|---|
| 14 | **router 请求等待时间 5 s → 180 s** | `atenet-router --parked-request-budget=180s`（见 6.2） | 冷节点恢复约 47 s 时请求不再返回 504 |
| 15 | 评估过 GKE Image Streaming（**未采用**） | — | 对沙箱无效：atelet 自带镜像缓存，不经过 containerd，只对普通 Pod 镜像有用；节点预热（第 11 条）才是有效手段 |

> [!WARNING]
> 第 14 条是直接修改 `atenet-router` Deployment 的补丁。**任何 `ate-setup deploy`（包括 Substrate 升级时的 `deploy atenet` / `deploy ate-system`）都会覆盖它**，之后必须按 6.2 重新打一次，并用下面的命令确认：
>
> ```bash
> kubectl -n ate-system get deploy atenet-router \
>   -o jsonpath='{.spec.template.spec.containers[0].args}' | tr ',' '\n' | grep parked-request-budget
> ```

### 14.2 唤醒时延分析（与上游 WhatsApp demo 对比）

POC 早期（OpenClaw 2026.11）发现，上游 WhatsApp demo（Substrate release-0.1 + OpenClaw 2026.8.2）的唤醒明显更快。用 atelet 的 `Restore timing breakdown` 日志和 GCS 中的快照对象逐项对比：

| 指标 | WhatsApp demo | 本方案（2026.11） |
|---|---|---|
| 内存快照（`pages.img.zstd`） | 74–95 MB | 约 320–340 MB |
| 从 GCS 下载的唤醒 | 2.5–3.7 s | 13–17 s（其中下载 11–15 s） |
| 命中节点本地快照的唤醒 | — | 1.4–1.7 s |

| 实验 | 结果 | 结论 |
|---|---|---|
| Worker 节点 n2d-standard-4 → n2d-standard-8，Worker CPU limit 2 → 4 | 下载耗时没有改善（11.7–15.2 s 对比 12.3 s） | 瓶颈不在节点网络或 CPU，而在快照大小 |
| 限制 V8 堆 `NODE_OPTIONS=--max-old-space-size=768` | 快照 348.6 MB 对比 338.9 MB，基本无变化 | 快照大不是 JS 堆膨胀造成的 |
| 抓取新 actor 第一轮的日志 | 恢复约 6 s，之后约 30 s 在加载插件 SDK、工具 schema 和 embedded agent；`post-ready.startup-maintenance` 在 ready **之后**才开始 | **根因**：2026.11 的 `/readyz` 通过得太早，agent 运行时要等第一条消息才懒加载；golden 抓在懒加载之前，每个新用户首轮都要补一次初始化，进程内存也从 181 MB 涨到约 339 MB |

据此做了 14.1 的第 3 条（预热 golden）和第 4 条（精简插件）。剩下约 320 MB 是 2026.11 运行时本身的开销，所以最终改用更轻的 2026.8.2（14.3）。在快照大小不变的前提下，提高节点本地快照的命中率（更大的节点、减少节点抖动、节点预热）比换机型更有效。

### 14.3 切换到 OpenClaw 2026.8.2

同一集群、同一模板配置下对比：

| 指标 | 2026.11.2 | 2026.8.2 |
|---|---|---|
| 内存快照 `pages.img.zstd` | ~339 MB | **69.4 MB** |
| 从 GCS 下载唤醒（含 Filestore 挂载 3.1 s） | 15.4 s（下载 12.9 s） | **7.2 s**（下载 3.6 s） |
| 节点本地唤醒 | 2.0 s（+ 挂载 3.1 s） | **0.3 s**（+ 挂载 3.1 s） |
| Checkpoint + 上传 | 7.3 s + 2.6 s | **0.3 s + 1.2 s** |
| golden 生成 | 3–5 分钟 | 1.5–3 分钟 |
| Churn 10 / 90 s（Worker 3→9） | 14 个周期，checkpoint 平均 36.8 s | **46 个周期**，checkpoint 平均 13.1 s，0 错误 |

2026.8.2 不需要硬链接（没有 atomic bootstrap publication），所需的插件钩子（`reply_dispatch`、`registerAcpRuntimeBackend`）都已具备。切换后剩下的主要开销是 Filestore 卷的挂载/卸载（各约 3.1 s）。

### 14.4 可观测与演示工具

| 工具 | 用途 |
|---|---|
| **按 Actor 的生命周期视图**（atelet 耗时分解） | 定位每次唤醒 / 挂起慢在哪个阶段（下载、解压、恢复、挂载） |
| **Churn 压测**（触发扩容，结束自动删除） | 直观展示多路复用、背压和弹性扩容 |
| **控制台**：实例分页（每页 5 个，RUNNING 排前）、实时请求路径图 | 实例多时也方便定位活跃用户 |

### 14.5 问题与修复记录

POC 过程中遇到的错误、根因和最终方案（均已内置于代码包）。唤醒提速相关的配置见 14.1，这里不重复。

| # | 问题 / 现象 | 根因 | 方案 |
|---|---|---|---|
| 1 | 智能体无法访问 Gemini，DNS 也解析失败 | Substrate v1.0 默认拒绝沙箱的所有出网 | 插件创建 actor 后立即下发**单 actor 出网策略**（TLS 透传 `generativelanguage.googleapis.com:443`） |
| 2 | 网关直连 actor 失败 | router 只接受 SPIFFE mTLS | 网关 Pod 加 **Envoy sidecar**，使用 Substrate 签发的证书发起 mTLS；把网关和控制台 SA 加入 `--ingress-allowed-spiffe-ids` |
| 3 | golden 快照崩溃：`runsc checkpoint exit 128 / no checkpointable filesystems` | 沙箱内去掉了 capabilities，root 没有 `DAC_OVERRIDE`，读取 node 用户的文件时报 EACCES | actor 镜像改为 **`USER 1000`** 运行 |
| 4 | 新用户第一条消息返回 503 | golden 快照抓在 OpenClaw 启动到一半的时候（默认只预热 20 s，而 gVisor 中冷启动约 240 s） | 模板加 `wakeupProbe`，超时 900 s（14.1 第 2、3 条） |
| 5 | 返回 403 `proxy_attribution_required` | OpenClaw 2026.11 要求代理请求带 `X-Forwarded-For` | Envoy 注入 `x-forwarded-for: <网关 Pod IP>`；actor 的 `trustedProxies` 设为 `169.254.0.0/16` |
| 6 | 飞书插件安装失败 | `/tmp` emptyDir 权限 2777 且没有 sticky 位 | 去掉 tmp emptyDir，init 容器使用 `readOnlyRootFilesystem: false` 并自建临时目录 |
| 7 | 未登记的飞书用户收到 “Couldn't sign in to the AI service” | OpenClaw ACP 绑定只匹配精确 peer id，通配符 `*` 不生效，消息落到了没有 Key 的网关主 agent | 插件在 `reply_dispatch` 中**自动路由兜底**：按私聊 SenderId / 群 ID 自动路由到独立 actor |
| 8 | 群消息被丢弃 `groupPolicy=disabled` | 默认关闭群聊 | `groupPolicy: open` + `requireMention: true` + `groupSessionScope: group`，并在飞书开通 `im:message.group_at_msg:readonly` |
| 9 | ActorTemplate 无法引用 K8s Secret | v1.0 的模板 env 不支持 `secretKeyRef` | 由 `deploy.sh` 渲染为字面值后创建，**渲染出的文件不落盘、不提交** |
| 10 | 控制台删除 actor 后，该用户一直报 “⚠️ This model was not found” | 网关缓存了“actor 已存在”，router 对已删除的 actor 返回 404 | 插件遇到 404 时清除缓存，**从 golden 模板自动重建并重试一次**；空闲挂起器遇到 NotFound 时停止跟踪 |
| 11 | 冷节点上的首个请求返回 504 | router 默认只让请求等待 5 s（POC 中试过 90 s 仍不够），而冷节点恢复需要约 47 s | `--parked-request-budget=180s` 并配合节点预热（14.1 第 11、14 条） |
| 12 | 节点被回收后，用户收到 “The AI service is temporarily overloaded”，且记忆丢失 | 默认**异步挂起**，快照还在节点本地没上传，节点就被 GKE 回收；唤醒时找不到快照，actor 变为 `CRASHED`，router 返回 503 | 网关改用**同步挂起** `--mode=sync`，快照写入 GCS 后才算挂起完成（见 11.5） |
| 13 | actor 运行中 Worker 被删除，之后一直报 503 | actor 进入 `CRASHED`，没有任何组件处理 | 网关收到 503 时先确认状态是 `CRASHED`，再自动 `RevertActor` 到最后一个已上传的快照，然后重发消息；空闲挂起器遇到 `CRASHED` 时停止重试 |
| 14 | 网关运行约一天后，所有用户都秒回 “The AI service is temporarily overloaded”，沙箱根本没被唤醒 | 网关 Envoy sidecar 访问 router 的客户端证书（podCertificate）有效期 24 h，kubelet 轮换后 Envoy 的 `watched_directory` 没有加载新证书，仍用过期证书，mTLS 握手失败返回 503 | `router-proxy` 启动时记录时间戳，**livenessProbe** 发现证书文件比启动时间新就判失败，kubelet 只重启这个 sidecar（约 1 s，网关和飞书连接不受影响） |
| 15 | Substrate 从 v1.0.0 升级到 v1.0.1 后，冷节点唤醒又开始偶发 504 | 升级流程里的 `ate-setup deploy atenet` 重新生成了 `atenet-router` Deployment，第 11 条的 `--parked-request-budget=180s` 补丁被覆盖，等待时间回到默认 5 s | 每次 `ate-setup deploy` 之后按 6.2 重新打补丁，并用 14.1 末尾的命令确认 |
| 16 | 部署时飞书用户收到 `ACP error (ACP_TURN_FAILED): aborted` | 重启网关（`rollout restart deploy/openclaw-gateway`）时，正在进行的一轮对话被中断 | 用户重发即可，actor 本身不受影响（新网关会接管并按空闲挂起）。重启网关前先用 `kubectl ate get actors -A` 确认没有 `RUNNING` 的 actor |

---

## 15. 性能参考数据

POC 实测数据（gVisor，Gemini Flash 模型；Worker 节点起初为 n2d-standard-4，后改为 n2d-standard-8，两者下载速度基本一致）：

| 场景 | 端到端耗时 | 说明 |
|---|---|---|
| golden 模板首次生成 | ~240s | 只发生一次 |
| 新用户首次对话（未预热 golden） | ~49s | 从 golden 恢复约 6.7s + OpenClaw 首轮懒加载约 40s |
| 新用户首次对话（预热 golden，节点已缓存） | **~12s** | 从 golden 恢复约 1.4s + 首轮对话 |
| 新用户首次对话（预热 golden，节点未缓存） | ~21s | 先从 GCS 下载 golden（约 12s） |
| 老用户唤醒（热节点） | **5–6s**（其中恢复 1.4–7s） | 下载快照约 1–2s，恢复约 2s |
| 老用户唤醒（未预热的新节点） | ~60s | download ~10s + **oci_unpack ~45s** + restore ~2s |
| 沙箱挂起（同步，快照写入 GCS） | ~15s | 用户空闲后在后台执行，用户无感知 |
| 崩溃后自动恢复（revert + 唤醒 + 回复） | ~19s | |
| Worker 扩容决策 | < 1s | 3→7 |
| standby 节点恢复 | ~30s | 挂起 → Ready |
| 新节点预热 | ~48s | 预热完成后该节点唤醒约 2s |
| 4 用户并发 | 全部 5–20s | Worker 3→5 |
| 7 用户并发 | 老用户 5–6s，新用户 56–59s | 新用户的主要耗时在等待第 7 个 Worker 所需的新节点 |

---

## 16. 常见问题与排障

| 现象 | 排查命令 | 处理 |
|---|---|---|
| 飞书 @机器人 没反应 | `kubectl -n openclaw logs deploy/openclaw-gateway -c gateway \| grep feishu` | 没有任何 received 日志：检查权限、事件订阅（长连接 + `im.message.receive_v1`）和版本是否已发布；日志里有 `groupPolicy=disabled`：检查群聊配置 |
| 回复 “Couldn't sign in to the AI service” | 网关日志中查看 `dispatching to agent` 的 session | 应该是 `acp:...` 形式。如果不是，确认插件版本包含自动路由兜底 |
| 新用户回复为空，actor 日志有 `atomic bootstrap publication` | OpenClaw 2026.11 的工作区放在了 Filestore 上 | 使用代码包的 Filestore 布局（工作区本地、用户文件在 `files/`），或改用 2026.8.2 |
| 所有用户都秒回 “The AI service is temporarily overloaded”，atelet 没有任何唤醒日志 | `kubectl -n openclaw exec deploy/openclaw-gateway -c gateway -- curl -s localhost:15000/certs \| grep expiration_time` | Envoy sidecar 仍在用已过期的 router 客户端证书（podCertificate 有效期 24h，Envoy 没有加载轮换后的新证书），mTLS 握手失败返回 503。代码包已为 `router-proxy` 加 livenessProbe：检测到新证书就只重启这个 sidecar。临时处理：`kubectl -n openclaw exec deploy/openclaw-gateway -c router-proxy -- kill 1` |
| 智能体回复“搜索工具出现技术故障 / API 接口配置问题” | actor 日志中 web_search 返回 404 | 搜索模型不可用：把 actor 镜像 `openclaw.json` 中 `webSearch.model` 设为 `gemini-3-flash-preview`，重新构建镜像并创建新模板。配置打包在镜像和快照里，**已有 actor 不会生效**，需要删除后让网关按新模板重建（会丢失记忆） |
| Standby / Active buffer 一直没被触发 | 控制台“Worker 节点构成”行 | Worker 上限太小，现有节点放得下全部 Worker，不会 Pending。把最多 Worker 调到 21 以上再压测（见 11.3） |
| 创建 actor 报 `require the ExternalVolumes preview gate ... --preview` | 调用 kubectl-ate 没带 `--preview` | 代码包已内置；手动操作时用 `kubectl ate --preview ...` |
| golden 一直生成不出来，ate-controller 报 `CSI CreateVolume failed ... certificate has expired` | Filestore CSI 控制器证书过期 | `kubectl -n gcp-filestore-csi-driver rollout restart deploy/gcp-filestore-csi-controller`；并应用 `filestore-csi-cert-refresh.yaml` |
| agent 说 `files/` 没有写权限 | Filestore 卷根目录属于 root，actor 以 uid 1000 运行 | Filestore 模式使用 `:demo-fs` 镜像（`RUN_AS_UID=0`），`deploy.sh` 自动选择 |
| 回复 “The AI service is temporarily overloaded” | `kubectl ate get actors -a openclaw-demo` 查看是否为 `CRASHED` | actor 崩溃了。新版网关会自动 revert；也可以手动执行 `kubectl ate revert actor <name> -a openclaw-demo` |
| 回复 “⚠️ This model was not found” | `kubectl ate get actors -a openclaw-demo` | actor 被删除了。确认网关已更新到包含 404 自愈的版本，用户再发一次即可 |
| 504 / 等很久没回复 | `kubectl -n ate-system logs deploy/atenet-router` | 确认 `--parked-request-budget=180s` 还在（`ate-setup deploy` / 升级后会丢失，见 6.2）；查看是否有 Worker 空闲（`kubectl ate get workers`） |
| actor 卡在 RESUMING | `kubectl ate logs actor <name> -a openclaw-demo` | 使用 Filestore 时检查 VolumePool 实例状态和 NFS 挂载 |
| 503 首次请求 | 查看模板的 `wakeupProbe` | 模板不可修改，需要新建模板（改名）后重新部署 |
| CapacityBuffer 不生效（`NotTriggerScaleUp`） | `kubectl -n openclaw-workers get events --field-selector involvedObject.kind=CapacityBuffer` | 确认已开启 NAP，且 PodTemplate 和 WorkerPool 都选择了 ComputeClass |
| 扩容后 Worker 一直 Pending | `kubectl -n openclaw-workers describe pod <worker>` | 检查 NAP 的 CPU / 内存上限和区域配额 |
| 切换回 Filestore | — | VolumePool 实例 `READY` 后执行 `STORAGE=filestore ./deploy.sh`（会创建新模板 `openclaw-agent`，已有用户仍沿用旧模板，新用户才会用新模板） |

常用命令：

```bash
kubectl ate get actors -a openclaw-demo               # 所有智能体
kubectl ate get workers                               # Worker 占用情况
kubectl ate suspend actor <name> -a openclaw-demo     # 手动挂起
kubectl ate logs actor <name> -a openclaw-demo        # 沙箱内日志
curl -s http://<EXTERNAL-IP>/api/state | jq .autoscaler
```

---

## 17. 生产化建议

| 方面 | POC 做法 | 生产建议 |
|---|---|---|
| 密钥 | Gemini Key 以字面值写入模板 | 使用 Vertex AI + Workload Identity，免 Key；或用 Secret Manager 加注入代理 |
| 飞书凭据 | K8s Secret | Secret Manager + External Secrets；**POC 结束后重置 App Secret** |
| 控制台暴露 | 公网 LB | Identity-Aware Proxy 或内网 LB，加上 `DASHBOARD_SOURCE_RANGES` |
| 网关高可用 | 单副本 + Recreate | 飞书 WebSocket 同一时间只能有一个消费者，可做主备；会话状态放到 PVC 或外部存储 |
| 存储 | `local` | Filestore VolumePool，并配置备份 |
| 扩缩容 | 自定义控制器（状态在内存中，重启会丢失预热记录） | 控制器状态持久化；或将 Substrate 指标导出到 Cloud Monitoring，用 HPA 和 Custom Metrics Adapter |
| 新用户延迟 | `spare=1` | 按峰值并发设置 `spare` 和 CapacityBuffer 的 `replicas`；按时段预扩容 |
| 版本 | 镜像按 digest 固定 | 保持 gateway 与 actor 使用同一 OpenClaw digest，`kubectl-ate` 与控制面版本一致 |
| 可观测性 | 控制台 | 接入 Substrate 的 Prometheus 指标和 Cloud Logging，并设置告警（唤醒 P95、504 比例、Worker 饱和度） |
| 出网 | 只放通 Gemini | 按业务最小化放通，所有外部访问都走 egress 策略 |

---

## 18. 清理环境

```bash
cd $WORK/substrate-gke && source .ate-dev-env.sh
kubectl delete -f $WORK/openclaw-demo/deploy/capacitybuffer.yaml --ignore-not-found
kubectl delete computeclass openclaw-workers --ignore-not-found
# 删除集群（含其上所有工作负载）、快照桶、GSA、IAM 绑定等；脚本会先要求确认
./tools/cleanup-gcp --project $PROJECT_ID --cluster $CLUSTER_NAME --location $CLUSTER_LOCATION --bucket $BUCKET_NAME
```

另外需要手动处理：

- 删除或重置飞书应用的 App Secret
- 删除 Gemini API Key
- 如创建过专用的 Filestore VolumePool，按需删除

---

### 附：代码包结构

```text
openclaw-demo/
├── extensions/substrate/       # 网关插件
│   ├── index.ts                #   插件入口：ACP 后端、自动路由兜底、observer 服务、网页对话
│   ├── acp-runtime.ts          #   把对话转发给 actor（mTLS），404 时自动重建
│   ├── actor-provisioner.ts    #   幂等创建 actor（singleflight + 缓存 + forget）
│   ├── kubectl-ate-client.ts   #   调用 kubectl-ate：创建/挂起/删除 actor，下发出网策略
│   ├── idle-suspender.ts       #   空闲检测与挂起
│   └── observer.ts             #   对话与耗时观测，供控制台读取
├── build/
│   ├── actor.Dockerfile, actor/   # 智能体镜像：人设、entrypoint（预热）、wakeup.mjs（就绪探针 + 引导文件 + files/ 软链接）
│   ├── gateway.Dockerfile         # 网关镜像
│   └── cloudbuild-*.yaml
├── dashboard2/                 # 控制台（console.html）、生命周期页（lifecycle.html）、对话视图、扩缩容控制器、churn
└── deploy/
    ├── deploy.sh               # 一键部署
    ├── workerpool.yaml.tmpl, actortemplate.yaml.tmpl, gateway.yaml.tmpl, dashboard.yaml.tmpl
    ├── egress-policy.yaml
    ├── computeclass.yaml.tmpl
    └── capacitybuffer.yaml
```

### 附：与上游 always-on-agent 的差异

`extensions/substrate` 插件和网关 / actor 拆分的部署思路来自官方示例 [agent-substrate/always-on-agent](https://github.com/agent-substrate/always-on-agent)（上游 WhatsApp demo，基于 Substrate release-0.1）。本方案适配 Substrate v1.0 和飞书多用户场景，做了以下修改：

**网关插件 `extensions/substrate/`**

| 文件 | 上游 | 本方案的修改 | 原因 |
|---|---|---|---|
| `idle-suspender.ts` | 空闲超时后调用挂起 | ① 增加 `onSuspendStart` / `onSuspendDone` 回调，记录挂起耗时供控制台“生命周期”面板使用；② actor 已删除（NotFound）或 `CRASHED` 时停止跟踪，不再反复重试 | 核心计时逻辑未改 |
| `kubectl-ate-client.ts` | `kubectl-ate` 端口转发，release-0.1 的 `--template-ref` | ① 用网关 SA 的投射令牌 `--token-file` 鉴权；② 统一加 `--preview`（Filestore 外部卷是预览功能）；③ 创建 actor 后立即下发出网策略；④ 挂起改为 `--mode=sync`；⑤ 新增 `revertActor`（仅对 `CRASHED` 的 actor 回退）；⑥ 使用 v1.0 的 `--template` | v1.0 默认拒绝出网、默认异步挂起，见 11.5、14.5 |
| `acp-runtime.ts` | 把对话转发给 actor | 收到 404 时清缓存、重建 actor 并重试一次；收到 503 时尝试 revert 并重试一次；接入 observer 上报对话事件 | 14.5 第 10、13 条 |
| `actor-provisioner.ts` | 幂等创建（singleflight + 缓存） | 新增 `forget()`（清除“已存在”缓存）和 `revert()` | 配合上面的自愈 |
| `ateapi-client.ts` | 客户端接口 | 接口增加可选的 `revertActor` | |
| `index.ts` | ACP 后端、只处理显式绑定的会话 | ① `reply_dispatch` **自动路由兜底**：未绑定的飞书私聊 / 群聊自动路由到各自的 actor（`autoRouteChannels`，默认 `feishu`）；② 网页模拟用户对话接口；③ 启动 observer 服务（端口 18790） | ACP 绑定只匹配精确 peer id，见 14.5 第 7 条 |
| `observer.ts` | 无 | 新增：会话、对话、挂起耗时的内存观测，供控制台读取 | |
| `openclaw.plugin.json` | 插件配置 schema | 增加 `autoRouteChannels` 配置项 | |

**镜像与部署**（上游没有或做法不同）

- actor 镜像：预热 entrypoint（golden 快照包含已初始化的 agent 运行时）、`wakeup.mjs` 就绪探针、精简插件 `plugins.allow`、Gemini 联网搜索配置、Filestore 版 `RUN_AS_UID=0`。
- 网关：新增 Envoy mTLS sidecar（v1.0 的 router 只接受 SPIFFE mTLS，见 14.5 第 2 条）及其证书轮换 livenessProbe（14.5 第 14 条）；飞书插件版本与 OpenClaw 版本自动对齐。
- 部署：`deploy.sh` 一键部署、Filestore VolumePool 与 CSI 修补、`atenet-router --parked-request-budget=180s`、ComputeClass + Standby / Active CapacityBuffer。
- 控制台 `dashboard2/`：扩缩容控制器、节点预热、Churn 压测、生命周期视图、buffer 在线调整，均为本方案新增。
