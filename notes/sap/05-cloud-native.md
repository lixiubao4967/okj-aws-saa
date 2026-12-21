# 云原生：Serverless 模式 / 容器 / 数据湖仓

> SAP-C03 W8 · 2026-11-30 起（🚧 进行中：W8-1 讲义已出，等作答）
> **Domain 2（Design for New Solutions）+ Domain 3（Continuous Improvement）**
> SAA 基础见 `notes/saa/` 中 Lambda / SQS / SNS 相关章节

---

## 1. W8-1 Serverless 模式：Step Functions / EventBridge / 消息选型 / Lambda 进阶

> 一句话定位：SAP 不考「Lambda 是什么」，考的是**服务之间怎么连**：用编排还是用事件？出错怎么回滚？峰值怎么削？胶水代码怎么去掉？

### 1.1 Step Functions：Standard 和 Express

| | **Standard** | **Express** |
|---|---|---|
| 最长运行 | **1 年** | **5 分钟** |
| 执行语义 | **恰好一次（exactly-once）** | 异步：至少一次；同步：至多一次 |
| 计费 | 按**状态转换次数** | 按**执行次数 + 时长 + 内存** |
| 吞吐 | 较低（每秒启动数千） | 很高（每秒 10 万级） |
| 执行历史 | 控制台保留 90 天，可视化调试 | 只能写到 CloudWatch Logs |
| `.sync` / 回调令牌 | ✅ 支持 | ❌ **不支持** |

选型规则：
- 要**等人审批 / 等外部系统回调 / 跑几小时的作业** → 只能 Standard
- **高频、短小、能接受重复执行（处理要幂等）**，比如 IoT 事件转换、流数据处理 → Express，便宜很多
- 常见组合：外层 Standard 管长流程，内层高频的子步骤调用 Express 子工作流

### 1.2 Step Functions 的三种服务集成模式

| 模式 | 写法 | 行为 | 例子 |
|---|---|---|---|
| **请求-响应** | `arn:...:sqs:sendMessage` | 调用 API，拿到 HTTP 响应就往下走，**不等任务做完** | 发一条 SQS 消息 |
| **运行作业（Run a Job）** | `...:startJobRun.sync` | **等任务真正完成**再往下走 | 跑一个 Glue 作业、ECS 任务、另一个 Step Functions 执行 |
| **等待回调（Callback）** | `...:sendMessage.waitForTaskToken` | 把**任务令牌**发出去，暂停；外部系统调用 `SendTaskSuccess` / `SendTaskFailure` 带回令牌才继续 | 人工审批、等第三方系统处理完 |

- 回调模式要设 **HeartbeatSeconds / TimeoutSeconds**，否则外部系统一直不回调，执行会挂到 1 年上限
- **直接 SDK 集成**：Step Functions 可以直接调用 200 多个服务的 API（DynamoDB PutItem、SNS Publish、Bedrock 等），**不需要写 Lambda 做胶水**。题干说「减少自定义代码 / 减少 Lambda」时，这是加分点
- **Distributed Map**：并行处理 S3 里几百万个对象或一个巨大的 CSV，最多 **1 万个并发子执行**。识别信号：「大规模并行批处理 S3 上的大量文件」

### 1.3 出错处理与 Saga 模式

- **Retry**：每个状态可以按错误类型配置重试次数、间隔、**指数退避**（BackoffRate）、抖动
- **Catch**：重试用完还失败 → 跳转到指定的处理状态
- **Saga 模式**（分布式事务的标准答案）：微服务各有各的数据库，不能用一个数据库事务包住。做法是每一步配一个**补偿操作**，某一步失败时，用 Catch 跳到补偿链，**按相反顺序**撤销已完成的步骤

```
预留库存 → 扣款 → 创建物流单
               ↓失败(Catch)
          退款 ← 释放库存   （反向补偿）
```

> 识别信号：「多个微服务、各自的数据库、某一步失败要撤销前面的步骤 / 保持数据一致」→ Step Functions + Saga。干扰项常是「用分布式事务 / 两阶段提交」或「每个 Lambda 自己调下一个」。

### 1.4 编排（Orchestration）vs 编舞（Choreography）

| | 编排：Step Functions | 编舞：EventBridge |
|---|---|---|
| 谁控制流程 | 一个中心状态机 | 没有中心，各服务发事件、订阅事件 |
| 适合 | 步骤有**先后顺序、条件分支、要回滚**的业务流程 | 服务之间**松耦合**，一个事件要通知多个互不相关的消费者 |
| 可观测 | 每次执行的状态一目了然 | 要靠分布式追踪（X-Ray）拼出流程 |

> 实际常常两者都用：**服务内部**用 Step Functions 编排，**服务之间**用 EventBridge 发领域事件。

### 1.5 EventBridge 家族

**事件总线（Event Bus）+ 规则**
- 默认总线（AWS 服务事件）、自定义总线（自己的应用事件）、合作伙伴总线（**Salesforce / Zendesk / Datadog 等 SaaS** 事件直接进来）
- 规则按**事件内容**做模式匹配（前缀、数值范围、exists、anything-but 等），每条规则最多 5 个目标
- **归档与重放（Archive & Replay）**：保存历史事件，之后可以重放给新服务或修复后的服务
- **跨账户 / 跨区域**：目标可以是另一个账户或区域的事件总线 → 多账户里做「中心事件总线」
- **API destinations**：目标是任意 HTTP API，内置**认证（连接里配 API key / OAuth / Basic）**和**调用速率限制**
- **Schema Registry**：自动发现事件结构，生成代码绑定

**EventBridge Pipes —— 点对点、去掉胶水 Lambda**

```
源 ──→ 过滤 ──→ 富化（可选）──→ 目标
SQS         按内容     Lambda / Step Functions Express     EventBridge 总线 / Step Functions /
Kinesis     丢掉不要的   / API Gateway / API destination    SQS / SNS / Lambda / API destination ...
DynamoDB Streams
MSK / 自建 Kafka / Amazon MQ
```

- 和规则的区别：**规则 = 一对多路由**（总线上的事件分发给多个目标）；**Pipes = 一对一管道**（把一个**轮询型的源**接到一个目标）
- 关键点：**DynamoDB Streams、Kinesis、SQS 这类源不会自动出现在事件总线上**，要用 Pipes（或 Lambda）把它们接出来
- 过滤在源端做，被过滤掉的事件**不计费**
- 识别信号：「Lambda 只是从 A 读出来、过滤一下、转换一下、再写到 B」→ 换成 Pipes

**EventBridge Scheduler**
- 一次性或周期性调度，支持时区和夏令时，可以有**几百万个**调度，直接调用 270 多个服务
- 取代「EventBridge 规则 + cron 表达式」的老做法。识别信号：「给每个用户在指定时间触发一次」「海量定时任务」

### 1.6 消息服务选型

| 服务 | 模型 | 关键特征 | 典型场景 |
|---|---|---|---|
| **SQS** | 队列，消费者**拉取** | 削峰缓冲、消息被消费后删除；FIFO 保序 + 去重 | 后台任务、解耦生产者和消费者 |
| **SNS** | 发布/订阅，**推送** | 一条消息推给多个订阅者；订阅过滤策略 | 扇出（fan-out）、通知 |
| **SNS + SQS** | 扇出 + 缓冲 | 每个消费者一个队列，**各自独立重试、各自的速度** | 一个事件触发多个独立处理 |
| **EventBridge** | 事件路由 | **按内容路由**、SaaS 事件源、归档重放、Schema | 事件驱动架构、跨账户事件 |
| **Kinesis Data Streams** | 流 | **按分区键保序**、多个消费者**各自读同一份数据**、可回溯（默认 24h，最长 365 天） | 点击流、日志、实时分析 |

快速判断：
- 「多个消费者要读**同一份**数据，按顺序，还能回到过去重读」→ Kinesis（SQS 的消息被一个消费者处理完就没了）
- 「每秒几十万条、超高吞吐」→ Kinesis 或 SNS/SQS；EventBridge 有每秒调用配额，超高吞吐不是它的强项
- 「要接收 SaaS 的事件 / 按复杂内容规则路由」→ EventBridge
- **大消息**：SQS / SNS / EventBridge / Step Functions 都有消息大小上限（EventBridge 和 Step Functions 是 256 KB）→ **Claim Check 模式**：正文放 S3，消息里只传 S3 键

### 1.7 Lambda 进阶：并发与可靠性

**三种「并发」别混**

| 设置 | 作用 | 考点 |
|---|---|---|
| **预留并发（Reserved）** | 给某个函数**保留**一部分账户并发，同时也是这个函数的**上限** | 防止一个函数吃光账户并发，影响其他函数；也可以用来限制它打下游的速度 |
| **预置并发（Provisioned）** | 提前把执行环境**初始化好** | 解决**冷启动**，要额外付费 |
| **SQS 事件源的最大并发（Maximum concurrency）** | 限制**这个 SQS 事件源**最多拉起多少个并发 | 保护下游（比如 RDS），而且**不会像预留并发那样把超出的消息退回队列**导致反复重试 |

- 账户默认每个区域 **1000 并发**（软限制，可申请提高）
- **SnapStart**（Java / Python / .NET）：发布版本时对初始化后的环境做快照，冷启动降到亚秒级，不额外收费（Java）。和预置并发比：SnapStart 便宜，预置并发更稳定

**Lambda + SQS 的可靠性三件套**
1. **部分批处理失败（ReportBatchItemFailures）**：一批 10 条里只有 1 条失败时，只把这 1 条退回队列，**不让整批重新处理**
2. **死信队列（DLQ）**：配在 **SQS 源队列**上（maxReceiveCount），处理多次仍失败的「毒消息」移进去，不再无限重试
3. **可见性超时 ≥ 函数超时的 6 倍**（AWS 建议值），否则消息还在处理就重新出现，被重复消费

**异步调用的失败处理**
- 异步调用失败时 Lambda 自动**重试 2 次**
- **Destinations（目标）**：成功和失败都能发到 SQS / SNS / EventBridge / Lambda，并带上**请求和响应的上下文**；DLQ 只能处理失败，只带原始事件 → 新设计优先用 Destinations

**其他常考点**
- Lambda 连 RDS 连接数爆了 → **RDS Proxy**（连接池）
- 至少一次投递的地方（SQS 标准队列、Express 异步、EventBridge）都可能重复 → 处理要**幂等**（比如用 DynamoDB 条件写记录已处理的请求 ID；Powertools 有现成的幂等工具）
- **API Gateway 直接集成**：API Gateway 可以不经过 Lambda，直接把请求写进 SQS、DynamoDB，或启动 Step Functions 执行 → 「减少 Lambda / 削峰 / 立即返回 202」

### 1.8 常见架构模式速查

| 需求 | 模式 |
|---|---|
| 突发流量打垮数据库，可以异步处理 | API Gateway → **SQS** → Lambda（限制最大并发）→ RDS Proxy → RDS |
| 多步骤业务流程，失败要撤销 | Step Functions **Saga** |
| 等人工审批几天 | Step Functions Standard + **waitForTaskToken** |
| 一个事件触发多个独立处理 | SNS + SQS 扇出，或 EventBridge 规则多目标 |
| 从 Stream / 队列读、过滤、转换、写到别处 | **EventBridge Pipes** |
| 调用外部限流的 HTTP API | EventBridge **API destinations**（内置速率限制和认证） |
| 海量定时任务 | **EventBridge Scheduler** |
| 消息太大 | **Claim Check**（正文放 S3） |
| 处理 S3 上几百万个文件 | Step Functions **Distributed Map** |

---

## 2. W8-2 容器：EKS 网络 / ECS 进阶

> 一句话定位：SAP 不考「容器是什么」，考的是四件事：**Pod 把 IP 用光了怎么办**、**Pod / 任务怎么拿到最小权限**、**私有子网里怎么拉镜像**、**跨账户的服务之间怎么互相调用**。

### 2.1 EKS 网络：VPC CNI 和 IP 耗尽

EKS 默认用 **Amazon VPC CNI**：**每个 Pod 都直接拿一个 VPC 子网里的真实 IP**。好处是 Pod 能被 VPC 里任何地方直接访问，安全组和流日志都能用；坏处是 **Pod 越多，子网 IP 消耗越快**。

| 问题 | 方案 | 要点 |
|---|---|---|
| **单个节点能跑的 Pod 太少**（受实例 ENI 数 × 每 ENI 的 IP 数限制） | **前缀委派（Prefix Delegation）** | 每个 ENI 槽位分配一个 `/28` 前缀（16 个 IP），而不是 1 个 IP。只支持 Nitro 实例。⚠️ **IP 还是从同一个子网里拿**，提高的是节点密度，**解决不了子网本身不够大的问题** |
| **整个 VPC 的 IP 不够**（公司内网地址段紧张，不能再要大段） | **自定义网络（Custom Networking）+ 辅助 CIDR** | 给 VPC 加一个辅助 CIDR，通常用 **`100.64.0.0/10`**（CG-NAT 地址段，不会和企业内网冲突），用 `ENIConfig` 让 **Pod 用辅助 CIDR 的子网，节点仍用主 CIDR**。Pod 访问 VPC 外（本地机房）时 **SNAT 成节点 IP**，所以本地网络完全不用知道 100.64 |
| 彻底不想管 IPv4 | **IPv6 集群** | Pod 拿 IPv6 地址，几乎不会耗尽。访问 IPv4 服务时走节点的 IPv4 做 NAT。只能在**新建集群时**选 |

- **Pod 安全组（Security Groups for Pods）**：给单个 Pod 绑定安全组（通过 branch ENI，要求 Nitro 实例）。识别信号：「**只有某个 Pod** 能访问 RDS，同一节点上的其他 Pod 不行」。默认情况下 Pod 继承的是**节点**的安全组
- **Kubernetes NetworkPolicy**：Pod 之间的四层访问控制，VPC CNI 已原生支持。安全组管「Pod 到 AWS 资源」，NetworkPolicy 管「Pod 到 Pod」

### 2.2 EKS 入口流量：AWS Load Balancer Controller

| Kubernetes 资源 | 创建出来的 | 层 |
|---|---|---|
| `Ingress` | **ALB** | 七层，按路径/主机名路由 |
| `Service` 类型 `LoadBalancer` | **NLB** | 四层，固定 IP、TCP/UDP |

- **目标类型**：`ip` 模式直接把 **Pod IP** 注册进目标组（Fargate 上**只能用 ip 模式**）；`instance` 模式注册的是节点，流量先到 NodePort 再转给 Pod，多一跳
- 多个 Ingress 可以通过 **IngressGroup** 共用一个 ALB，省钱

### 2.3 EKS 身份：Pod 怎么拿 AWS 权限，人怎么访问集群

**Pod → AWS（重点）**

| 方式 | 机制 | 评价 |
|---|---|---|
| 节点 IAM 角色 | 节点上所有 Pod 共用 | ❌ **违反最小权限**，考试里永远是错项 |
| 把 Access Key 放进 Kubernetes Secret | 长期凭证 | ❌ 永远是错项 |
| **IRSA**（IAM Roles for Service Accounts） | 集群的 **OIDC 提供商** + 角色信任策略里写死集群 OIDC 和 ServiceAccount | ✅ 老方案。**每个集群要单独建 OIDC 提供商、改信任策略**，集群多了很麻烦 |
| **EKS Pod Identity** | 装 Pod Identity Agent 插件，用 EKS API 把「ServiceAccount ↔ IAM 角色」关联起来 | ✅ **新方案**。信任主体统一是 `pods.eks.amazonaws.com`，**同一个角色可以给多个集群复用，不用管 OIDC**；支持会话标签做 ABAC |

识别信号：「几十个集群 / 频繁新建集群 / 减少运维」→ **Pod Identity**。

**人 → 集群（kubectl 权限）**
- 老方式：`aws-auth` ConfigMap，手改 YAML，改错了可能把自己锁在外面
- 新方式：**EKS 访问条目（Access Entries）**，通过 EKS API / IaC 管理 IAM 主体 → Kubernetes 权限的映射，配合**访问策略**（如 `AmazonEKSClusterAdminPolicy`）。题干说「集中管理 / 用 API 管理 / 避免 ConfigMap 配置错误」→ Access Entries

### 2.4 EKS 计算选项

| 选项 | 适合 | 限制 / 要点 |
|---|---|---|
| **托管节点组** | 常规工作负载 | AWS 管 AMI 升级和节点滚动替换 |
| **Karpenter** | 节点要**快速、按需、混合实例类型**伸缩，大量用 Spot | 直接看待调度的 Pod 需求去开最合适的实例，比 Cluster Autoscaler 快、更省 |
| **Fargate** | 不想管节点，隔离要求高（每个 Pod 一台 microVM） | ❌ **不支持 DaemonSet、特权容器、GPU、hostNetwork**；存储只能用 **EFS**（不支持 EBS）；负载均衡只能用 ip 模式 |
| **EKS Auto Mode** | 节点、伸缩、负载均衡器、存储驱动全托管 | 2024 年底推出，背后是 Karpenter。题干说「最少运维地管理 EKS 计算」可以考虑 |
| **EKS Hybrid Nodes / EKS Anywhere** | 节点在本地机房 | Hybrid Nodes：**控制面在 AWS**，本地机器当工作节点；EKS Anywhere：**控制面和节点都在本地** |

### 2.5 ECS 进阶

**两种 IAM 角色（经典陷阱）**

| 角色 | 谁用 | 干什么 |
|---|---|---|
| **任务执行角色（Task Execution Role）** | **ECS 代理 / Fargate 平台** | **拉 ECR 镜像、写 CloudWatch Logs、在启动时取 Secrets Manager / SSM 参数注入成环境变量** |
| **任务角色（Task Role）** | **容器里的应用代码** | 应用运行时调 S3、DynamoDB 等 |

口诀：**启动前的事归执行角色，启动后应用自己做的事归任务角色**。报错 `CannotPullContainerError` 或启动时取不到 secret → 查执行角色（以及网络）。

**网络模式**
- **`awsvpc`**：**每个任务一个 ENI、自己的私有 IP、自己的安全组**。Fargate **只能用** awsvpc。EC2 启动类型上 ENI 数量会限制任务密度 → 开 **ENI Trunking** 提高密度
- `bridge`：Docker 虚拟网桥 + 动态端口映射（配 ALB 动态端口）
- `host`：直接用宿主机网络，同一端口一台主机只能跑一个任务

**私有子网（无 NAT）里跑 Fargate 要哪些 VPC 端点**
- `com.amazonaws.<region>.ecr.api` + `ecr.dkr`（接口端点）
- **S3 网关端点**（ECR 镜像层实际存在 S3 里，**最常被漏掉**）
- `logs`（用 awslogs 驱动时）
- 用到 Secrets Manager / SSM 参数时，再加 `secretsmanager` / `ssm`

**容量提供程序（Capacity Provider）策略**
- `base`：先在这个提供程序上放满的最少任务数（只能有一个提供程序设 base）
- `weight`：base 满足之后，剩下的任务按权重比例分配
- 例：Fargate `base=2, weight=1`，Fargate Spot `weight=3`，跑 10 个任务 → 先放 2 个在 Fargate，剩下 8 个按 1:3 分 → Fargate 共 4 个、Spot 6 个
- **Fargate Spot** 中断前 **2 分钟**发 SIGTERM，应用要能优雅退出
- EC2 启动类型用 **ASG 容量提供程序 + 托管伸缩**：ECS 按任务需求自动扩缩 ASG

**部署**
- 滚动更新 + **部署断路器（Deployment Circuit Breaker）**：新任务一直起不来时自动停止部署并**回滚**
- 蓝绿：传统做法用 **CodeDeploy**（流量切换、测试监听器、线性/金丝雀）；2025 年起 ECS **原生支持蓝绿部署**，不再必须接 CodeDeploy

### 2.6 服务之间怎么互相找到、互相调用

| 方案 | 范围 | 要点 |
|---|---|---|
| **Cloud Map** | 服务注册与发现（DNS / API） | 只负责「找到对方地址」 |
| **ECS Service Connect** | **ECS 内部**服务间通信 | 基于 Cloud Map，自动注入代理，提供重试、超时、流量指标，不用自己维护 sidecar |
| **App Mesh** | — | ⚠️ **已于 2026 年 9 月停止服务**，迁移到 Service Connect 或 VPC Lattice。看到它当新方案的选项一律排除 |
| **VPC Lattice** | **跨 VPC、跨账户**的服务网络 | 后端可以是 **ECS、EKS、Lambda、EC2、IP**；**支持 IAM 认证策略**（服务级授权）；**CIDR 重叠也能用**；不需要 TGW / 对等连接；通过 RAM 共享服务网络 |

识别信号：「多账户、多种计算平台的微服务互相调用 + IAM 授权 + 地址重叠 + 最少网络配置」→ **VPC Lattice**。

### 2.7 选型速查

| 题干信号 | 答案 |
|---|---|
| 已经在用 Kubernetes / 要多云一致 / 要用 Helm 等 K8s 生态 | **EKS** |
| 只想跑容器、AWS 原生、团队没有 K8s 经验 | **ECS** |
| 不想管服务器 | 再加 **Fargate** |
| 子网 IP 不够、内网地址段紧张 | EKS **自定义网络 + 100.64 辅助 CIDR** |
| 单节点 Pod 数受限 | **前缀委派** |
| Pod 级最小权限、多集群 | **EKS Pod Identity**（单集群老方案 IRSA） |
| 只允许某个 Pod 访问 RDS | **Pod 安全组** |
| 容器拉不到镜像 | 执行角色权限 + ECR 端点 + **S3 网关端点** |
| 跨账户服务互调 + IAM 授权 | **VPC Lattice** |
| 批量容器作业、按队列调度 | **AWS Batch**（底层可以是 ECS/EKS/Fargate） |

---

## 3. W8-3 数据湖仓：Lake Formation / S3 Tables

> 一句话定位：SAP 考数据湖，考的不是 Spark 怎么写，而是：**很多团队、很多账户共用一个数据湖时，怎么做细粒度授权**；**湖上怎么做更新和删除**；**怎么少写 ETL**。

### 3.1 AWS 数据湖的基本结构

```
数据源 ──采集──▶ S3（raw → cleaned → curated 分层）
                   │
         Glue Data Catalog（表结构的元数据，爬虫自动发现）
                   │
     Lake Formation（统一授权）
                   │
  查询：Athena / Redshift Spectrum / EMR / Glue / QuickSight
```

- **Glue Data Catalog** 只存元数据（库、表、列、分区、数据在 S3 的位置），数据本身还在 S3
- **采集方式选型**：

| 来源 | 选 |
|---|---|
| SaaS（Salesforce、SAP、Slack 等）定时拉数据 | **AppFlow** |
| 流数据近实时落湖，不写代码 | **Amazon Data Firehose**（可以直接写 **Iceberg 表 / S3 Tables**） |
| 关系库持续同步变更（CDC） | **DMS** → S3 |
| 批量 ETL，不想管集群 | **Glue ETL**（Serverless Spark） |
| 大规模、长期运行、要自定义框架或大量用 Spot | **EMR**（EC2 / EKS / Serverless） |

### 3.2 Lake Formation：数据湖的统一授权

**为什么不用 S3 桶策略 + IAM 就够了？**
- 桶策略和 IAM 只能控制到**对象 / 前缀**，控制不了「这张表的某一列」「某几行」
- 团队、账户一多，桶策略会膨胀到无法维护（还有 20 KB 大小上限）

**Lake Formation 能做的**

| 能力 | 说明 |
|---|---|
| **细粒度授权** | 库 / 表 / **列** / **行** / **单元格**级别。行级和单元格级用**数据过滤器（Data Filter）** |
| **LF-Tags（基于标签的授权）** | 给库、表、列打标签（如 `classification=PII`、`region=APAC`），按标签授权。**新表只要打上标签就自动生效**，不用逐表授权。题干说「表越来越多 / 授权要能扩展」→ LF-Tags |
| **跨账户共享** | 把表或 LF-Tag 授权给其他账户（底层用 RAM），**数据不复制** |
| **凭证代发（Credential Vending）** | Athena、Redshift Spectrum、EMR、Glue 查询时，由 Lake Formation 发放临时凭证去读 S3，用户本身**不需要 S3 权限** |

- 使用前要先把 S3 位置**注册（Register）**到 Lake Formation
- **混合访问模式（Hybrid Access Mode）**：已有的 IAM/桶策略访问方式保持不变，新的使用者逐步切到 Lake Formation 授权，适合迁移期
- 审计：所有数据访问都在 **CloudTrail** 里

**数据网格（Data Mesh）多账户结构**（SAP 高频）
- **生产者账户**：各业务团队拥有并维护自己的数据
- **中央治理账户**：统一的 Data Catalog + Lake Formation 授权
- **消费者账户**：被授权后，通过资源链接（Resource Link）查询，数据不复制
- 业务层面的数据目录、订阅审批流程 → **Amazon DataZone**（现在整合进 **SageMaker Unified Studio**）

### 3.3 开放表格式：湖上也能做更新、删除

普通 Parquet 文件**不能改单行**：要删一个用户的数据，只能把整个文件或分区重写一遍。

**Apache Iceberg**（Hudi、Delta Lake 同类，AWS 主推 Iceberg）带来：
- **ACID 事务**：并发写入不会读到一半的数据
- **行级 `UPDATE` / `DELETE` / `MERGE`**：识别信号是「**GDPR 删除某个用户的数据**」「CDC 数据要 upsert 进湖」
- **时间旅行（Time Travel）**：查询过去某个快照的数据，可以回滚
- **Schema 演进**：加列、改列名，不用重写数据
- Athena、EMR、Glue、Redshift 都能读写 Iceberg

**代价**：要定期做**小文件合并（Compaction）**、**过期快照清理**、**孤儿文件删除**，否则查询越来越慢、存储越来越贵。

### 3.4 S3 Tables：托管的 Iceberg

2024 年底推出。**专门存 Iceberg 表的「表桶（Table Bucket）」**。

| | 自己在普通 S3 桶上管 Iceberg | **S3 Tables** |
|---|---|---|
| 小文件合并 | 自己跑 Glue / EMR 作业 | ✅ **自动** |
| 快照过期、孤儿文件清理 | 自己做 | ✅ **自动** |
| 性能 | 普通 | 查询更快、每秒事务数更高（官方称最高约 3 倍查询性能、10 倍 TPS） |
| 授权 | 桶策略 / Lake Formation | 表级的 IAM 资源策略；接入 Glue Data Catalog 后由 **Lake Formation** 统一授权 |
| 查询 | — | Athena、Redshift、EMR、Firehose 等通过 Glue Data Catalog 集成访问 |

识别信号：「Iceberg + **减少维护工作 / 不想自己跑 compaction**」→ **S3 Tables**。

- **S3 Metadata**：自动把普通桶里**对象的元数据**（键、大小、标签、上传时间等）记成 S3 Tables 里的表，可以用 SQL 查「哪些对象是某天上传的、带某个标签」。识别信号：「要查询几十亿个对象的元数据，不想自己维护索引」

### 3.5 湖仓一体：Redshift 相关的三个考点

| 功能 | 解决什么 | 识别信号 |
|---|---|---|
| **Redshift Spectrum** | Redshift 直接查 S3 上的数据，不用先加载 | 「热数据在 Redshift，历史冷数据在 S3，要一起 JOIN」 |
| **Zero-ETL 集成** | **Aurora / RDS / DynamoDB → Redshift** 近实时自动同步，**不用搭 ETL 管道** | 「OLTP 数据要近实时进数仓，减少 ETL 维护」 |
| **Redshift 数据共享（Data Sharing）** | 集群之间、**跨账户、跨区域**共享实时数据，**不复制** | 「另一个团队/账户要查同一份数仓数据，不能复制、要实时」 |

- **Athena 联合查询（Federated Query）**：用 Lambda 连接器查 RDS、DynamoDB、本地数据库等，**一条 SQL 跨多个数据源**。适合临时、低频的查询，不适合高频大报表
- **SageMaker Lakehouse**：把 S3 数据湖和 Redshift 数据仓统一成 Iceberg 兼容的访问方式，权限统一用 Lake Formation

### 3.6 选型速查

| 题干信号 | 答案 |
|---|---|
| 列级 / 行级权限，隐藏 PII 列，某团队只看某区域 | **Lake Formation**（列权限 + 数据过滤器） |
| 表越来越多，授权要能扩展 | **LF-Tags** |
| 跨账户共享数据湖，不复制数据 | **Lake Formation 跨账户授权** |
| 多个业务域各自管数据、中央统一治理 | **Data Mesh**：生产者账户 + 中央治理账户 + 消费者账户 |
| 湖上要删除单个用户（GDPR）、CDC upsert、时间旅行 | **Apache Iceberg** |
| Iceberg 还要少维护 | **S3 Tables** |
| 偶尔查 S3 上的日志，按查询付费 | **Athena** |
| 长期运行的大规模 Spark，自定义框架，用 Spot | **EMR** |
| Aurora 数据近实时进 Redshift，不想维护 ETL | **Zero-ETL** |
| 另一个账户的 Redshift 要查同一份数据 | **Redshift 数据共享** |
| SaaS 数据定时拉到 S3 | **AppFlow** |

---

## 4. 我的失分点（W8）

### W8-1 检查题批改（Q1 于 12-11、其余于 12-13 作答，已全部批改）

**Q1 Step Functions 订单流程**：(a)(b) 对，(c) 只答对一半

- (a) ✅ Standard。Express 最长只能跑 5 分钟，等不了 3 天的审批
  - 🔸 可以再补一条理由：Standard 是**恰好一次**执行，Express 是**至少一次**。支付这种步骤不能重复执行，所以也该用 Standard
- (b) ✅ 回调模式（`.waitForTaskToken`）加 `TimeoutSeconds`
  - 🔸 可以补：用 Catch 捕获 `States.Timeout`，超时后跳到「升级处理 / 取消订单」分支。只设超时、不处理超时错误，流程会直接失败
- (c) ⚠️ 模式名 Saga 答对了，但「再建个任务来抵消」说得太笼统。完整答案要有三点：
  1. **用 Catch 捕获**「创建物流单」这一步的错误，跳到补偿分支
  2. 补偿操作**按相反顺序**执行：先退款，再释放库存
  3. 补偿步骤本身也要配 **Retry，而且要幂等**（重复退款会出事）
  - 考试里的干扰项通常是「两阶段提交 / 分布式事务」，或者「每个 Lambda 自己调下一个」

**Q2 EventBridge Pipes**（2026-12-13 作答）：⚠️ 选对 A，D 的理由对，B 和 C 的理由各有一处问题

- B ⚠️ 漏了最致命的一点：**Firehose 不能直接把 DynamoDB Streams 当数据源**。Firehose 的数据源只有 Direct PUT、Kinesis Data Streams、MSK；DynamoDB 要先接 Kinesis Data Streams 才行。另外，Firehose 的 HTTP endpoint 只能配一个固定的 access key，没有 OAuth 流程，也不能设每秒 50 次的速率限制
- C ❌ 有一处事实错误：**SNS 是能过滤的**（订阅过滤策略，Subscription Filter Policy）。C 真正的问题在于：
  1. 读 Stream 的 Lambda 还留着，自定义代码没有减少
  2. SNS 的 HTTPS 订阅不支持 OAuth
  3. SNS 不能按每秒 50 次限速
- D ✅ DynamoDB 不会把 item 变更发到默认事件总线（CloudTrail 只记控制面的 API 调用）。要把 Streams 接到 EventBridge，正好就得用 Pipes
- 📌 **Pipes 四段式**：源 → 过滤 → 富化 → 目标。凡是题目里有「点对点、要过滤、要补数据、要少写代码」，就想 Pipes

**Q3 SQS 削峰 + Lambda 并发**：(c) 对，(a)(b) 各漏了关键点

- (a) ⚠️ API Gateway 后面又放了一个 Lambda，在 20 倍峰值下这个 Lambda 照样会把账户并发吃光。标准答案是 **API Gateway 用 AWS 服务集成直接调 SQS `SendMessage`**，中间不经过 Lambda，直接返回 `202 Accepted`
- (b) ⚠️ 两个工具的分工答对了，但**题目问的「为什么优先用后者」没答到点上**：
  - 如果只用预留并发来限速，SQS 轮询器不知道这个上限，还是会照常拉消息去调用 Lambda。超出的调用被限流，消息回到队列，**接收次数 +1，次数到了会被误送进 DLQ**
  - 最大并发是**轮询器自己控制不超过上限**，不会出现限流错误，消息也不会被白白消耗重试次数
  - 正确用法是两个一起配：预留并发保护其他函数（同时给自己保底），最大并发 ≤ 预留并发，用来控制消费速度
  - 🔸 保护 RDS 还可以补一条：**RDS Proxy** 做连接池，避免每个 Lambda 实例各开一个连接
  - 你说的「预留并发闲置时会浪费」是对的：预留的额度其他函数用不了
- (c) ✅ `ReportBatchItemFailures`（部分批处理响应），只把失败的那条退回队列；源队列配 DLQ（redrive policy，`maxReceiveCount`），失败次数到了就进 DLQ

**Q4 消息选型**：✅ 四个全对

- 理由可以再精确一点：a 的伸缩指标是**每个实例分到的积压量**（`ApproximateNumberOfMessagesVisible` ÷ 实例数）；b 每个 SQS 队列有**各自的重试和 DLQ**，所以三件事互不影响；c 每个消费者有自己的读取位置，读得多可以开**增强扇出**；d 的 Salesforce 通过 **SaaS 合作伙伴事件源**接入，回放的前提是**事先建好 Archive**

**R1 Transfer Family 迁移**：✅ 满分。自定义主机名、导入主机密钥、VPC 端点（Internet-facing）+ EIP、安全组白名单、用户和逻辑目录，全都答到了。W7-4 Q3 漏的三处这次都补上了，**移出轮换**

**R2 带宽计算**：⚠️ 算式没写完，80% 也没乘进去

- 你的式子 `200×1024 / (1/8 × 86400)` 算出来约 19 天，这是按 100% 利用率算的
- 正确算法：200 TB × 8 = 1600 Tb = 1.6 × 10¹⁵ bit；有效带宽 1 Gbps × 80% = 8 × 10⁸ bit/s；1.6 × 10¹⁵ ÷ 8 × 10⁸ = 2 × 10⁶ 秒 ≈ **23 天**
- 记个经验值：**1 Gbps 跑满约 10 TB/天，按 80% 算约 8.6 TB/天**

**R3 ADS Agentless Collector**（12-13 作答）：✅ 两处限制都答到了：① 只能通过 **vCenter** 采集 **VMware 虚拟机**，物理机和其他虚拟化平台都采集不了（要用 Discovery Agent）② 拿不到 VM **内部的进程和网络连接**，所以画不出服务器之间的依赖关系。前两次都只答了一半，这次完整，**移出轮换**

**R4 DMS 不迁什么**：✅ 二级索引、外键、CHECK 约束、视图、存储过程、函数、触发器、序列都列全了；同构用原生工具（如 `pg_dump --schema-only`、`mysqldump --no-data`），异构用 **SCT**。🔸 可以补一点：**用户和权限**也不会迁

### W8-2 检查题批改（2026-12-19 作答）

**Q1 EKS IP 耗尽**：✅ 三问都对

- (a) ✅ 🔸 可以再补一点：VPC CNI 会给每个节点**预热一批空闲 IP / ENI**（`WARM_ENI_TARGET`），所以 IP 消耗比实际 Pod 数还要多
- (b) ✅ 结论说清楚了：能提高单节点密度，但**创造不了新的地址空间**，所以解决不了这道题的问题
- (c) ✅ 🔸 答题时把具体地址段写出来更好：辅助 CIDR 用 **`100.64.0.0/10`**，通过 **`ENIConfig`** 让 Pod 用新子网；源 IP 是**节点的主 IP**（SNAT）

**Q2 Pod Identity**：✅ 选 C，三个错项都讲清楚了

- A 🔸 「传统长期密钥」可以说得更具体：长期凭证要手动轮换、泄露风险高，而且 Kubernetes Secret 默认只是 base64 编码，没有加密
- B、D ✅ 讲得很到位。D「安全组管网络、不管 IAM 权限」这个区分正是考点

**Q3 ECS 私有子网 + 两个角色**：✅ 三问都对

- (a) ✅ 三个端点全对，而且说出了各自的作用。🔸 S3 网关端点要**关联到任务所在子网的路由表**才生效；用 awslogs 驱动的话还需要 `logs` 接口端点
- (b) ✅
- (c) ✅ 数量算对了（Fargate 4 个、Spot 6 个）。🔸 题目问的是「策略怎么配」，要写出 base 配在哪一个提供程序上：`FARGATE base=2 weight=1`，`FARGATE_SPOT weight=3`（base 只能配在一个提供程序上）

**Q4 VPC Lattice**：⚠️ 选对 C，D 漏了最硬的那条理由

- A ✅ CIDR 重叠没法路由，安全组也不是 IAM 授权，两点都对
- B ⚠️ 理由对，但还可以补两点：① PrivateLink 其实**能容忍 CIDR 重叠**（这一点它没问题），它的问题是**规模**：每个服务一个 NLB + 端点服务，每个调用方账户都要建接口端点，服务一多数量就爆炸 ② Lambda 不能直接当 NLB 的目标
- D ⚠️ 只说了「题目不想要」，漏了硬伤：**CIDR 重叠的 VPC 根本建不了对等连接**。另外对等连接不传递，三个 VPC 要两两连接
- 📌 **CIDR 重叠时各方案能不能用**：VPC 对等连接 ❌ 建不了；TGW ❌ 路由冲突；**PrivateLink ✅；VPC Lattice ✅**

**R1 SNS 过滤 / Firehose 数据源**：✅ 都对，上次的错误纠正过来了

**R2 SQS 最大并发 vs 预留并发**：❌ **第二次没答到点**

- 你答的「不会预留账户级并发」是一个附带好处，但**不是核心原因**
- 核心原因（必须能说出这条因果链）：只用预留并发限速时，**SQS 轮询器不知道这个上限**，还会照常调用 Lambda → 超出的调用被**限流** → 消息回到队列，**接收次数 +1** → 次数到了 `maxReceiveCount`，**正常的消息被误送进 DLQ**
- 最大并发是**轮询器自己就不超过上限**，所以根本不会发生限流
- **继续留在轮换里**

**R3 带宽计算**：✅ 这次乘了 80%，算出约 12 天。🔸 你用的是 1024 进制，按 1000 进制算约 11.6 天，两种都可以，考试里只看量级

### W8-3 检查题批改（2026-12-21 作答）

**Q1 Lake Formation**：⚠️ 功能都对，但服务名答错了

- (a) ⚠️ **Data Mesh 不是服务，是一种组织架构模式**。服务是 **Lake Formation**。三个功能都答对了：列级权限、行级数据过滤器、LF-Tags（LF-TBAC）。考试里四个选项写的都是服务名，概念和服务对不上就会选错
- (b) ✅ RAM 共享 + 资源链接 + 凭证代发。🔸 资源链接建好以后，消费者账户的数据湖管理员还要把权限**再授权**给本账户里的分析人员
- (c) ✅ 🔸 还可以补一点：桶策略有 20 KB 大小上限，20 个账户加上几十张表，根本写不下

**Q2 Iceberg / S3 Tables**：✅ 基本都对，(a)(b) 各差一个点

- (a) ⚠️ 不可变文件的问题答对了，但漏了**按天分区**这一层：分区键是日期不是用户，所以一个用户的记录**散落在 3 年约 1100 个分区里**，删一个用户就要把几乎整个数据集重写一遍
- (b) ✅ Iceberg + `DELETE FROM ... WHERE user_id = ...`（Athena、Spark 都支持）。🔸 **GDPR 的关键细节**：Iceberg 的 DELETE 先生成一个新快照，**旧快照里还留着这条数据**，通过时间旅行还能查回来。必须等**快照过期 + 删除孤儿文件**之后，数据才算物理删除。这正好和 (c) 衔接上
- (c) ✅ 三件事都对

**Q3 Zero-ETL / Data Sharing**：⚠️ (a)(b) 对，(c) 理由有误

- (a)(b) ✅ 🔸 跨账户数据共享要由生产者账户授权、消费者账户关联，两边都要操作
- (c) ⚠️ 「联合查询是用来查 S3 的」说错了。**Athena 查 S3 不需要联合查询；联合查询就是专门查 S3 以外的数据源**（RDS、Aurora、DynamoDB、本地数据库）。不适合做看板的真正原因：
  1. 每次刷新看板都**直接打到生产 OLTP 库**，大查询会拖慢交易
  2. 要经过 Lambda 连接器，**性能和并发都有限**，不适合高频的大聚合查询
  3. 「Aurora 是业务库，不是数仓」这个方向是对的：行存储不适合分析
- 📌 联合查询的定位：**低频、临时、跨源**的查询

**Q4 采集和计算选型**：✅ 四个全对

- 🔸 c 的理由可以再精确一点：Firehose **能直接以 Iceberg 表为目标**，不用写消费程序（KDS 还要自己写消费者）
- 🔸 d 的理由太笼统。要说出 EMR 和 Glue / Athena 的区别：EMR **可以自选开源组件版本、改配置**，适合**长期运行的集群**，并且支持**实例队列（Instance Fleets）里混用大量 Spot**；Glue 和 Athena 是 Serverless，版本和环境由 AWS 决定

**R1 SQS 最大并发 vs 预留并发**：✅ **第三次终于完整写出了因果链**：限流 → 可见性超时到期后消息重新可见 → 接收次数 +1 → 达到 3 次进 DLQ。改法也对：最大并发 ≤ 预留并发

- 🔸 补充：最大并发的最小值是 2；也可以顺手把 `maxReceiveCount` 调大一点（AWS 建议至少 5），可见性超时设为函数超时的 6 倍
- 再抽查一次，答对就移出轮换

**R2 CIDR 重叠**：✅ PrivateLink、VPC Lattice 能用。🔸 说法上可以更精确：对等连接不是「建了以后冲突」，而是**根本建不了**（AWS 会直接拒绝）

**R3 权限边界**：⚠️ 结论对，但**没说为什么**，防线也少了一道

- **为什么不能**：有效权限 = 身份策略 **∩** 权限边界。边界里没有 `iam:*`，所以他实际上**连 `iam:CreateRole` 都调不了**。身份策略里写了 `iam:*` 也没用
- 题目真正想考的是另一种情况：**边界放行了 `iam:CreateRole` 的时候**怎么防止绕过。完整的四道防线：
  1. `CreateRole` / `CreateUser` 加条件 `iam:PermissionsBoundary = 指定的边界策略`，不带边界就建不了
  2. 禁止 `DeleteRolePermissionsBoundary` / `PutRolePermissionsBoundary` 去拿掉或替换边界
  3. ❗**禁止修改边界策略本身**（`CreatePolicyVersion`、`SetDefaultPolicyVersion`、`DeletePolicy` 作用在边界策略的 ARN 上）：**这一道你漏了**，不加的话他可以直接把边界改宽
  4. 限制 `iam:PassRole`，只能传递特定路径下的角色
- 又是「知道结论，说不出为什么」，**留在轮换里**

---

## 5. 自测题（不写答案）

**W8-1 检查题（2026-11-30 出；已全部批改，见第 4 节）**

1. 电商订单流程：预留库存 → 调用第三方支付 → 金额超过 100 万日元时等财务人工审批（最长 3 天）→ 创建物流单。如果创建物流单失败，必须退款并释放库存。
   - (a) 用 Step Functions 的哪种工作流类型？为什么另一种不行？
   - (b) 人工审批这一步用哪种服务集成模式？还要配置什么，防止审批人一直不处理？
   - (c) 物流单失败后的退款和释放库存怎么实现？这个模式叫什么？
2. 订单表（DynamoDB）的状态变成 `SHIPPED` 时，要先查询客户信息补全数据，再推送到第三方物流 SaaS 的 HTTP API（对方要求 OAuth 认证，限流每秒 50 次）。现在用一个 Lambda 读 Stream、过滤、查客户信息、调 HTTP，重试和限流逻辑都是自己写的，维护负担重。要求尽量减少自定义代码。
   - A. EventBridge Pipes：源为 DynamoDB Streams，过滤只保留 `SHIPPED`，用 Lambda 做富化查询客户信息，目标为 API destination（连接里配 OAuth，设置调用速率限制）
   - B. DynamoDB Streams 接 Amazon Data Firehose，投递到 HTTP endpoint
   - C. 保留读 Stream 的 Lambda，改为发布到 SNS 主题，物流 SaaS 用 HTTPS 订阅
   - D. 在默认事件总线上建规则，匹配 DynamoDB 的 item 变更事件，目标为 API destination
   选哪个？其他三个分别错在哪？
3. 架构是 API Gateway → Lambda → RDS MySQL。黑五流量是平时的 20 倍，结果 RDS 连接数被打满，而且这个 Lambda 把账户并发用光，导致其他业务的函数也被限流。业务确认：请求可以先受理、几分钟内处理完即可。
   - (a) 怎么改造来吸收峰值？API Gateway 这一层怎么接？
   - (b) 怎么保护 RDS 和账户里的其他函数？「预留并发」和「SQS 事件源最大并发」分别起什么作用，为什么限制处理速度时优先用后者？
   - (c) 一批 10 条消息里有 1 条格式错误，导致整批反复重试。怎么修？那条坏消息最后去哪？
4. 下面四个场景分别选 SQS、SNS + SQS 扇出、EventBridge、Kinesis Data Streams 中的哪一个？每个说一句理由。
   - a. 订单服务把生成发票的任务交给后台 worker，worker 数量按积压量自动伸缩
   - b. 用户上传图片后，要同时做缩略图、病毒扫描、元数据入库三件事，每件事要能各自独立重试，互不影响
   - c. 网站点击流每秒 10 万条，要求同一用户的事件保持顺序，3 个分析应用各自按自己的速度读取同一份数据，出问题时能回到 24 小时前重新读
   - d. 要接收 Salesforce 的商机变更事件，按「金额 > 1000 万且区域 = APAC」路由给销售分析服务，新服务上线时还要能把过去 7 天的事件重放给它

**同时出的复习题**

- R1.（W7-4 Q3 缺三处）把本地 SFTP 服务器迁到 Transfer Family，要让合作伙伴的客户端完全感觉不到变化、并且只允许固定 IP 访问。需要做哪几件事？
- R2.（W7-4 Q2 计算偏乐观）200 TB 数据，1 Gbps 专线全部可用，纯在线传输大约要多少天？写出算式。
- R3.（W7-3 Q2、W7-4 R2 两次只答一半）ADS 的 Agentless Collector 有哪两处限制？
- R4.（W7-4 Q1）只用 DMS 迁移数据库时，目标库里会缺哪些对象？用什么补？

**W8-2 检查题（2026-12-13 出；已于 12-19 批改，见第 4 节）**

1. 某公司的 EKS 集群在 VPC `10.20.0.0/16` 里，这个地址段是网络团队从企业内网统一分配的，不能再要新的段。节点子网都是 `/24`，随着 Pod 数量增长，子网 IP 快用完了，新 Pod 一直处于 Pending。Pod 需要访问本地机房的数据库，但本地机房不需要主动访问 Pod。
   - (a) 为什么 Pod 会把子网 IP 用完？
   - (b) 有人提议开启前缀委派，能解决这个问题吗？为什么？
   - (c) 你的方案是什么？Pod 访问本地数据库时，本地看到的源 IP 是什么？
2. 一个账户里有 30 个 EKS 集群，而且每个月都会新建几个。各个应用的 Pod 需要访问不同的 S3 桶和 DynamoDB 表。现在的做法是把所有权限都加在节点 IAM 角色上。要求做到 Pod 级最小权限，并且新建集群时的配置工作尽量少。
   - A. 每个应用建一个 IAM 用户，把 Access Key 存到 Kubernetes Secret 里，Pod 启动时挂载
   - B. 为每个集群创建 OIDC 提供商，用 IRSA 给每个 ServiceAccount 绑定 IAM 角色
   - C. 安装 EKS Pod Identity Agent，用 Pod Identity 关联把 ServiceAccount 绑定到 IAM 角色
   - D. 给需要访问 S3 的 Pod 配置 Pod 安全组，只允许访问 S3 的前缀列表
   选哪个？其他三个分别错在哪？
3. 一个 ECS Fargate 服务部署在**没有 NAT 网关**的私有子网里，镜像在同区域的 ECR。部署后任务起不来，报 `CannotPullContainerError`。修好之后，任务能启动了，但应用代码运行时读 S3 桶报 `AccessDenied`。
   - (a) 要让任务拉到镜像，网络上需要哪几个 VPC 端点？
   - (b) 拉镜像的权限和读 S3 的权限，分别应该加在哪个角色上？
   - (c) 这个服务想用 Fargate Spot 省钱，但至少要有 2 个任务一直跑在普通 Fargate 上，剩下的 1/4 放 Fargate、3/4 放 Spot。容量提供程序策略怎么配？跑 10 个任务时各放几个？
4. 一家公司有 3 个业务账户：A 账户的服务跑在 ECS，B 账户跑在 EKS，C 账户是 Lambda。服务之间要互相调用，要求：只有被授权的调用方 IAM 角色才能调用某个服务；三个 VPC 的 CIDR 有重叠；网络团队不想维护路由表和对等连接。
   - A. Transit Gateway 连接三个 VPC，用安全组限制来源
   - B. 每个服务前面放 NLB，用 PrivateLink 端点服务分别暴露给其他账户
   - C. VPC Lattice：建服务网络，用 RAM 共享给三个账户，各服务注册为 Lattice 服务，用认证策略限制调用方
   - D. 三个 VPC 两两建 VPC 对等连接，用 ECS Service Connect 做服务发现
   选哪个？其他三个分别错在哪？

**同时出的复习题**

- R1.（W8-1 Q2 理由有误）SNS 能不能按消息内容过滤？Amazon Data Firehose 能直接用哪几种数据源？
- R2.（W8-1 Q3(b) 没答到点）用 SQS 触发 Lambda 并且要限制处理速度时，为什么优先用 SQS 事件源的「最大并发」，而不是只靠预留并发？
- R3.（W8-1 R2 没乘 80%）50 TB 数据，500 Mbps 专线，按 80% 利用率算，纯在线传输大约要多少天？写出算式。

**W8-3 检查题（2026-12-19 出；已于 12-21 批改，见第 4 节）**

1. 一家公司在中央数据账户里建了数据湖（S3 + Glue Data Catalog），有 20 个分析团队分布在不同的 AWS 账户。要求：所有团队都看不到 `customers` 表里的身份证号、电话号码列；APAC 团队只能看到 `region = 'APAC'` 的行；以后每个月会新增几十张表，授权不能每次都手工逐表配置；数据不能复制到各团队账户。
   - (a) 用什么服务、哪几种功能分别满足「隐藏列」「只看某些行」「新表自动生效」？
   - (b) 跨账户怎么让分析团队查到数据？团队成员需要直接拥有 S3 桶的读权限吗？为什么？
   - (c) 为什么只用 S3 桶策略 + IAM 做不到这些要求？
2. 某公司在普通 S3 桶上用 Parquet 文件存了 3 年的用户行为数据，按天分区。现在法务要求：收到用户的删除请求后 30 天内，要从数据湖里删掉该用户的所有记录。另外，数据工程团队抱怨每天的小文件太多，查询越来越慢，他们不想再自己写和维护合并作业。
   - (a) 为什么现在的 Parquet + 按天分区的结构很难满足删除要求？
   - (b) 换成什么表格式能解决？删除时用什么语句？
   - (c) 怎么同时解决「小文件」和「不想维护」的问题？它自动帮你做了哪几件事？
3. 一个电商平台的订单库是 Aurora MySQL。现在每天晚上跑一个 Glue 作业，把数据导到 Redshift，报表要等到第二天才能看到。管理层要求看板延迟降到几分钟以内，并且不想再维护 ETL 管道。另外，风控团队在另一个 AWS 账户有自己的 Redshift Serverless，也要实时查询这份订单数据，但不允许再复制一份。
   - (a) 订单数据怎么近实时进 Redshift？
   - (b) 风控团队怎么查询？
   - (c) 有人提议用 Athena 联合查询直接查 Aurora 来做看板，为什么不合适？
4. 下面四个场景分别选 Athena、EMR、AppFlow、Amazon Data Firehose 中的哪一个？每个说一句理由。
   - a. 每天把 Salesforce 和 Zendesk 的数据拉到 S3，不写代码
   - b. 安全团队每月几次临时查询 S3 上的 CloudTrail 日志，希望按查询量付费、不维护任何集群
   - c. 网站点击流要近实时写进 Iceberg 表，不写消费程序
   - d. 一个 7×24 运行的 Spark 和 Flink 混合计算平台，要用自定义的开源组件版本，大量使用 Spot 实例降低成本

**同时出的复习题**

- R1.（W8-1 Q3(b)、W8-2 R2 连续两次没答到点）一个 SQS 队列触发 Lambda，函数设了预留并发 = 5，队列配了 DLQ（`maxReceiveCount = 3`）。高峰时发现很多**格式完全正确**的消息进了 DLQ。原因是什么？怎么改？请把整条因果链写出来。
- R2.（W8-2 Q4 D 漏了硬伤）VPC 对等连接、Transit Gateway、PrivateLink、VPC Lattice，哪几个在 CIDR 重叠时还能用？不能用的分别是什么原因？
- R3.（原定 W9 抽查）一个开发者的 IAM 策略允许 `iam:*`，管理员给他设了一个权限边界，边界只允许 `s3:*` 和 `ec2:Describe*`。他能自己创建一个带 `AdministratorAccess` 的新角色并使用吗？管理员要怎么防止「用新建角色绕过边界」？
