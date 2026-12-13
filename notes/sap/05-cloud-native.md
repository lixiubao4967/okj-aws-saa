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

## 2. W8-2 容器：EKS 网络 / ECS 进阶（待讲）

---

## 3. W8-3 数据湖仓：Lake Formation / S3 Tables（待讲）

---

## 4. 我的失分点（W8）

### W8-1 检查题批改（Q1 于 12-11、Q2–Q4 + R1–R2 于 12-13 作答，R3–R4 待答）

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

**R3、R4**：未作答（消息被中断），下次继续


---

## 5. 自测题（不写答案）

**W8-1 检查题（2026-11-30 出；Q1–Q4、R1–R2 已批改，见第 4 节；R3–R4 待答）**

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
