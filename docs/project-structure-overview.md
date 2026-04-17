# Ragent AI 项目结构总结文档

> 基于软件工程视角，从模块划分、依赖关系、核心流程、设计模式等维度全面解析项目

---

## 一、项目概览

| 属性 | 值 |
|------|-----|
| 项目名称 | Ragent AI — RAG 综合智能体 |
| 项目定位 | 基于 Spring Boot 的企业级 Agentic RAG 系统，集成向量数据库，提供智能文档处理与检索、智能问答、知识库管理、会话记忆、深度思考等全链路能力 |
| 后端语言 | Java 17 |
| 后端框架 | Spring Boot 3.5.7 |
| 前端框架 | React 18 + TypeScript + Vite + Tailwind CSS |
| 构建工具 | Maven（多模块） |
| 服务端口 | 9090 |
| 上下文路径 | `/api/ragent` |

---

## 二、Maven 模块结构

项目采用 Maven 多模块架构，共 4 个子模块：

```
ragent (父 POM)
├── bootstrap      # 主应用启动模块 — 业务逻辑、Controller、Service、RAG 核心
├── framework      # 通用基础框架 — 异常体系、幂等、MQ、追踪、Web 通用
├── infra-ai       # AI 基础设施 — LLM/Embedding/Rerank 客户端、模型路由与熔断
└── mcp-server     # MCP 工具服务器 — JSON-RPC 协议，工具注册与执行（独立进程）
```

### 模块依赖关系图

```mermaid
graph TB
    subgraph 独立进程
        MCP[mcp-server<br/>MCP 工具服务器]
    end

    subgraph 主应用
        BOOT[bootstrap<br/>主应用启动]
        FW[framework<br/>通用基础框架]
        AI[infra-ai<br/>AI 基础设施]
    end

    subgraph 前端
        FE[frontend<br/>React 前端]
    end

    BOOT --> FW
    BOOT --> AI
    AI --> FW
    FE -.->|HTTP/SSE| BOOT
    BOOT -.->|JSON-RPC| MCP

    style BOOT fill:#4A90D9,color:#fff
    style FW fill:#67B279,color:#fff
    style AI fill:#E8A838,color:#fff
    style MCP fill:#D94A4A,color:#fff
    style FE fill:#9B59B6,color:#fff
```

**依赖规则**：
- `bootstrap` 依赖 `framework` 和 `infra-ai`，是唯一包含 `main()` 方法的可运行模块
- `infra-ai` 依赖 `framework`（复用异常体系、Result 等）
- `mcp-server` 完全独立，通过 JSON-RPC 协议与主应用通信
- `frontend` 通过 HTTP/SSE 与后端交互

---

## 三、模块详细说明

### 3.1 bootstrap — 主应用启动模块

这是项目的核心模块，包含所有业务逻辑。按业务域划分为 6 个包：

```
com/nageoffer/ai/ragent/
├── RagentApplication.java          # Spring Boot 启动类
├── admin/                          # 管理后台（Dashboard）
├── core/                           # 核心能力（文档解析、分块策略）
├── ingestion/                      # 数据摄入流水线
├── knowledge/                      # 知识库管理
├── rag/                            # RAG 核心引擎（对话、检索、意图、记忆等）
└── user/                           # 用户与认证
```

#### 3.1.1 admin — 管理后台

| 组件 | 职责 |
|------|------|
| `DashboardController` | 仪表盘数据查询：概览、性能、趋势 |
| `DashboardService` | 仪表盘数据聚合服务 |

#### 3.1.2 core — 核心能力

| 组件 | 职责 |
|------|------|
| `DocumentParser` / `TikaDocumentParser` / `MarkdownDocumentParser` | 文档解析策略模式，支持 PDF/Word/Excel/PPT/Markdown |
| `DocumentParserSelector` | 按 MIME 类型或指定类型选择解析器 |
| `ChunkingStrategy` / `ChunkingStrategyFactory` | 分块策略模式，支持固定大小切分和结构感知切分 |
| `ChunkEmbeddingService` | 为分块文本调用 Embedding API 生成向量 |

#### 3.1.3 ingestion — 数据摄入流水线

数据摄入采用 **Pipeline 编排模式**，将文档处理拆分为可组合的节点：

```mermaid
graph LR
    F[FetcherNode<br/>文档获取] --> P[ParserNode<br/>文档解析]
    P --> E[EnhancerNode<br/>文本增强]
    E --> R[EnricherNode<br/>分块增强]
    R --> C[ChunkerNode<br/>文本分块]
    C --> I[IndexerNode<br/>向量索引]

    style F fill:#4A90D9,color:#fff
    style P fill:#67B279,color:#fff
    style E fill:#E8A838,color:#fff
    style R fill:#D94A4A,color:#fff
    style C fill:#9B59B6,color:#fff
    style I fill:#1ABC9C,color:#fff
```

| 节点 | 职责 |
|------|------|
| `FetcherNode` | 文档获取，按 SourceType(FILE/URL) 路由获取策略 |
| `ParserNode` | 文档解析，将字节流解析为结构化文本 |
| `EnhancerNode` | 文本增强，调用 LLM 执行上下文增强/关键词提取/问题生成/元数据提取 |
| `EnricherNode` | 分块增强，对每个 chunk 提取关键词/摘要/元数据 |
| `ChunkerNode` | 文本分块，按策略切分文本并生成嵌入向量 |
| `IndexerNode` | 向量索引，将分块数据写入 Milvus/PgVector |

**引擎组件**：

| 组件 | 职责 |
|------|------|
| `IngestionEngine` | 流水线执行引擎，验证无环、找起始节点、顺序执行 |
| `ConditionEvaluator` | 条件评估器，支持 SpEL、逻辑组合、字段比较(eq/ne/in/contains/regex/gt/lt 等) |

#### 3.1.4 knowledge — 知识库管理

| 组件 | 职责 |
|------|------|
| `KnowledgeBaseController` | 知识库 CRUD |
| `KnowledgeDocumentController` | 文档上传、分块、启用/禁用、搜索 |
| `KnowledgeChunkController` | Chunk CRUD、批量启用/禁用 |
| `KnowledgeDocumentChunkConsumer` | 文档分块 MQ 消费者，异步执行提取/分块/嵌入/写库 |
| `UploadRateLimitFilter` | 文件上传限流 Filter（Redisson 信号量） |
| `RemoteFileFetcher` | 远程文件拉取，支持 HEAD 预检、ETag/SHA256 变更检测 |
| `KnowledgeDocumentScheduleJob` | 定时刷新任务，自动检测文档变更并重新入库 |

#### 3.1.5 rag — RAG 核心引擎

这是项目最核心的包，包含完整的 RAG 对话管道。按职责细分为：

```
rag/
├── aop/          # AOP 切面（限流、Trace 采集）
├── config/       # 配置类（Milvus、线程池、S3、限流参数等）
├── constant/     # 常量
├── controller/   # REST 控制器
├── dto/          # 数据传输对象
├── enums/        # 枚举（SSE事件类型、意图类型/层级等）
├── mq/           # MQ 消费者（消息反馈异步持久化）
├── service/      # 服务接口与实现
└── core/         # RAG 管道核心
    ├── intent/     # 意图识别与引导
    ├── guidance/   # 歧义检测与引导
    ├── rewrite/    # 查询改写与拆分
    ├── retrieve/   # 多通道检索引擎
    │   ├── channel/      # 检索通道（意图定向、全局兜底）
    │   └── postprocessor/ # 后置处理器（去重、重排序）
    ├── memory/     # 对话记忆管理
    ├── mcp/        # MCP 工具调用
    │   └── client/      # 远程 MCP 客户端
    ├── prompt/     # Prompt 组装
    └── vector/     # 向量存储（Milvus/PgVector）
```

#### 3.1.6 user — 用户与认证

| 组件 | 职责 |
|------|------|
| `AuthController` | 登录/登出（Sa-Token） |
| `UserController` | 用户 CRUD、修改密码 |
| `UserService` | 用户管理服务 |

---

### 3.2 framework — 通用基础框架

提供与业务无关的基础能力，被 `bootstrap` 和 `infra-ai` 共同依赖：

```
framework/
├── cache/           # Redis Key 序列化器（统一前缀）
├── config/          # 自动装配（MyBatis-Plus、RocketMQ、Web）
├── context/         # 上下文容器（UserContext 基于 TTL 跨线程传递）
├── convention/      # 通用约定（Result、ChatMessage、ChatRequest、RetrievedChunk）
├── database/        # MyBatis-Plus 元数据自动填充（createTime/updateTime/deleted）
├── distributedid/   # 分布式雪花 ID（Redis Lua 分配 workerId）
├── errorcode/       # 错误码体系（A 类客户端/B 类系统/C 类远程）
├── exception/       # 异常体系（ClientException/ServiceException/RemoteException）
├── idempotent/      # 幂等控制（@IdempotentSubmit 防重提交、@IdempotentConsume 防重消费）
├── mq/              # 消息队列（MessageWrapper、RocketMQ 适配器、事务消息）
├── trace/           # RAG Trace 上下文（@RagTraceRoot、@RagTraceNode、RagTraceContext）
└── web/             # Web 通用（GlobalExceptionHandler、SseEmitterSender、Results）
```

**关键设计模式**：

| 模式 | 应用 |
|------|------|
| 模板方法 | `AbstractException` 定义异常骨架，子类扩展 |
| 策略模式 | `MessageQueueProducer` 接口与 `RocketMQProducerAdapter` 实现 |
| 委托模式 | `DelegatingTransactionListener` 委托 per-message 本地事务和 per-topic 回查 |
| AOP 切面 | `IdempotentSubmitAspect` / `IdempotentConsumeAspect` 声明式幂等 |
| TTL 透传 | `UserContext` / `RagTraceContext` 使用 `TransmittableThreadLocal` 跨线程传递 |
| 雪花算法 | `SnowflakeIdInitializer` + `CustomIdentifierGenerator`，Redis Lua 分配 workerId |

---

### 3.3 infra-ai — AI 基础设施

提供 LLM/Embedding/Rerank 的统一抽象与多模型路由容错：

```
infra-ai/
├── chat/       # LLM 对话客户端
│   ├── ChatClient (接口)              # 统一对话抽象
│   ├── AbstractOpenAIStyleChatClient  # OpenAI 兼容协议模板
│   ├── BaiLianChatClient             # 阿里云百炼
│   ├── OllamaChatClient              # Ollama 本地
│   ├── SiliconFlowChatClient         # 硅基流动
│   ├── RoutingLLMService             # 路由式 LLM 服务（@Primary）
│   ├── FirstPacketAwaiter            # 首包等待器
│   └── ProbeBufferingCallback        # 首包探测缓冲回调
├── embedding/  # 文本嵌入客户端
│   ├── EmbeddingClient (接口)        # 统一嵌入抽象
│   ├── OllamaEmbeddingClient         # Ollama 嵌入
│   ├── SiliconFlowEmbeddingClient    # 硅基流动嵌入
│   └── RoutingEmbeddingService       # 路由式嵌入服务
├── rerank/     # 重排序客户端
│   ├── RerankClient (接口)           # 统一重排抽象
│   ├── BaiLianRerankClient           # 百炼 Rerank
│   ├── NoopRerankClient              # 空实现（测试/占位）
│   └── RoutingRerankService          # 路由式重排服务
├── model/      # 模型路由与熔断
│   ├── ModelSelector                 # 模型选择器（优先级+过滤不可用）
│   ├── ModelRoutingExecutor          # 路由执行器（遍历候选+故障转移）
│   └── ModelHealthStore             # 健康状态存储（断路器三态机）
├── config/     # AI 模型配置（AIModelProperties）
├── enums/      # ModelProvider / ModelCapability
├── http/       # HTTP 工具（ModelUrlResolver、ModelClientException）
├── token/      # Token 估算（启发式：英文4字符≈1token，CJK每字1token）
└── util/       # LLM 输出清理（移除 Markdown 代码围栏）
```

#### 模型路由与熔断机制

```mermaid
flowchart TD
    A[业务层调用 LLMService] --> B[RoutingLLMService]
    B --> C[ModelSelector.selectChatCandidates]
    C --> D{遍历候选模型}
    D --> E[ModelHealthStore.allowCall<br/>检查熔断状态]
    E -->|允许| F[ChatClient.streamChat]
    E -->|拒绝| G[跳过, 下一个候选]
    F --> H{首包探测}
    H -->|成功| I[ProbeBufferingCallback.commit<br/>释放缓冲事件]
    H -->|超时/错误| J[markFailure → 切换下一个]
    I --> K[markSuccess → 返回结果]
    J --> D
    D -->|所有失败| L[抛出 RemoteException]

    style B fill:#4A90D9,color:#fff
    style C fill:#67B279,color:#fff
    style E fill:#E8A838,color:#fff
    style F fill:#D94A4A,color:#fff
    style I fill:#1ABC9C,color:#fff
```

**断路器状态机**：

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN : 连续失败 >= failureThreshold(2)
    OPEN --> HALF_OPEN : 等待 openDurationMs(30s) 超时
    HALF_OPEN --> CLOSED : 探测成功
    HALF_OPEN --> OPEN : 探测失败
```

---

### 3.4 mcp-server — MCP 工具服务器

独立 Spring Boot 应用，通过 JSON-RPC 协议对外提供工具调用服务：

```
mcp-server/
├── MCPServerApplication.java   # 启动类
├── core/                       # 工具抽象
│   ├── MCPToolRegistry         # 工具注册表（自动发现所有 MCPToolExecutor Bean）
│   ├── MCPToolExecutor (接口)  # 工具执行器抽象
│   ├── MCPToolDefinition       # 工具定义（id + 参数 Schema）
│   ├── MCPToolRequest/Response # 请求/响应
│   └── DefaultMCPToolRegistry  # 默认注册表实现
├── endpoint/                   # HTTP 端点
│   ├── MCPEndpoint             # POST /mcp（JSON-RPC 入口）
│   └── MCPDispatcher           # 方法分发（initialize/tools/list/tools/call）
├── executor/                   # 具体工具实现
│   ├── SalesMCPExecutor        # 销售数据查询
│   ├── TicketMCPExecutor       # 工单数据查询
│   └── WeatherMCPExecutor      # 天气查询
└── protocol/                   # JSON-RPC 协议
    ├── JsonRpcRequest/Response/Error
    └── MCPToolSchema
```

---

## 四、核心业务流程

### 4.1 RAG 对话流程（最核心）

这是整个系统最核心的请求处理流程，从用户提问到 SSE 流式返回：

```mermaid
sequenceDiagram
    actor User
    participant Controller as RAGChatController
    participant Service as RAGChatServiceImpl
    participant Memory as ConversationMemoryService
    participant Rewrite as QueryRewriteService
    participant Intent as IntentResolver
    participant Guidance as IntentGuidanceService
    participant Retrieval as RetrievalEngine
    participant Prompt as RAGPromptService
    participant LLM as RoutingLLMService
    participant SSE as StreamChatEventHandler

    User->>Controller: GET /rag/v3/chat?question=xxx
    Controller->>Controller: 创建 SseEmitter
    Controller->>Service: streamChat(question, conversationId, deepThinking, emitter)

    rect rgb(230, 245, 255)
        Note over Service,Memory: 1. 记忆加载
        Service->>Memory: loadAndAppend(conversationId, userMessage)
        Memory-->>Service: historyMessages + summary
    end

    rect rgb(230, 255, 230)
        Note over Service,Rewrite: 2. 查询改写 + 拆分
        Service->>Rewrite: rewriteWithSplit(question, history)
        Rewrite->>Rewrite: 术语归一化 (QueryTermMappingService)
        Rewrite->>LLM: LLM 改写 + 拆分
        Rewrite-->>Service: RewriteResult(rewrittenQuestion, subQuestions)
    end

    rect rgb(255, 245, 230)
        Note over Service,Intent: 3. 意图解析
        Service->>Intent: resolve(rewriteResult)
        par 每个子问题并行
            Intent->>LLM: LLM 对叶子节点打分
        end
        Intent-->>Service: List<SubQuestionIntent>
    end

    rect rgb(255, 230, 230)
        Note over Service,Guidance: 4. 歧义引导
        Service->>Guidance: detectAmbiguity(question, subIntents)
        alt 有歧义
            Guidance-->>SSE: 返回引导提示（让用户选择）
            SSE-->>User: SSE MESSAGE(guidance)
        else 无歧义
            Guidance-->>Service: GuidanceDecision.NONE
        end
    end

    rect rgb(240, 230, 255)
        Note over Service,Retrieval: 5. 多通道检索 + MCP 调用
        Service->>Retrieval: retrieve(subIntents, topK)
        par KB 检索
            Retrieval->>Retrieval: IntentDirectedSearchChannel (意图定向)
            Retrieval->>Retrieval: VectorGlobalSearchChannel (全局兜底)
            Retrieval->>Retrieval: DeduplicationPostProcessor (去重)
            Retrieval->>Retrieval: RerankPostProcessor (重排序)
        and MCP 调用
            Retrieval->>LLM: 提取工具参数
            Retrieval->>Retrieval: MCPToolExecutor.execute (并行)
        end
        Retrieval-->>Service: RetrievalContext(kbChunks, mcpResponses)
    end

    rect rgb(230, 255, 255)
        Note over Service,LLM: 6. Prompt 组装 + LLM 流式输出
        Service->>Prompt: buildStructuredMessages(context)
        Prompt-->>Service: messages[system, evidence, history, user]
        Service->>LLM: streamChat(messages, callback)
        LLM-->>SSE: onContent → SSE MESSAGE
        LLM-->>SSE: onThinking → SSE MESSAGE(think)
        LLM-->>SSE: onComplete → DB 落库 + SSE FINISH + SSE DONE
    end

    SSE-->>User: SSE 事件流
```

**管道各阶段职责总结**：

| 阶段 | 核心组件 | 职责 |
|------|----------|------|
| 1. 记忆加载 | `DefaultConversationMemoryService` | 加载摘要 + 最近 N 轮历史，追加当前用户消息 |
| 2. 查询改写 | `MultiQuestionRewriteService` | 术语归一化 → LLM 改写 → 多问句拆分 |
| 3. 意图解析 | `IntentResolver` → `DefaultIntentClassifier` | 对每个子问题并行调用 LLM 对意图树叶子节点打分 |
| 4. 歧义引导 | `IntentGuidanceService` | 多系统匹配且 score 接近时，主动询问用户选择 |
| 5. 多通道检索 | `MultiChannelRetrievalEngine` | 意图定向检索 + 全局兜底检索 → 去重 → Rerank |
| 5'. MCP 调用 | `RetrievalEngine.executeMcpTools` | LLM 提取参数 → 并行执行 MCP 工具 |
| 6. Prompt 组装 | `RAGPromptService` | 按场景(KB/MCP/MIXED)选模板，构造消息序列 |
| 7. LLM 输出 | `RoutingLLMService` → `StreamChatEventHandler` | 流式输出 → SSE 推送 → 完成落库 |

### 4.2 知识入库流程

```mermaid
sequenceDiagram
    actor User
    participant Controller as KnowledgeDocumentController
    participant MQ as RocketMQ
    participant Consumer as KnowledgeDocumentChunkConsumer
    participant Engine as IngestionEngine
    participant Vector as VectorStoreService

    User->>Controller: POST /knowledge-base/{kb-id}/docs/upload
    Controller->>Controller: 信号量限流检查
    Controller->>MQ: 发送分块事务消息
    MQ-->>Consumer: 消费分块消息

    rect rgb(230, 245, 255)
        Note over Consumer,Vector: Pipeline 执行
        Consumer->>Engine: execute(pipeline, context)
        Engine->>Engine: FetcherNode → ParserNode
        Engine->>Engine: EnhancerNode → EnricherNode
        Engine->>Engine: ChunkerNode (切分 + Embedding)
        Engine->>Vector: IndexerNode (写入 Milvus/PgVector)
    end

    Consumer-->>Consumer: 更新文档状态为 SUCCESS
```

### 4.3 模型路由容错流程

```mermaid
sequenceDiagram
    participant Service as RoutingLLMService
    participant Selector as ModelSelector
    participant Executor as ModelRoutingExecutor
    participant Health as ModelHealthStore
    participant Client as ChatClient

    Service->>Selector: selectChatCandidates(deepThinking)
    Selector-->>Service: [modelA, modelB, modelC] (按优先级)

    loop 遍历候选模型
        Service->>Health: allowCall(modelX)
        alt 熔断关闭/半开
            Health-->>Service: 允许调用
            Service->>Client: streamChat(request, probeCallback)
            Client-->>Service: 首包探测结果
            alt 首包成功
                Service->>Health: markSuccess(modelX)
                Service->>Service: commit 缓冲事件 → 返回
            else 首包超时/错误
                Service->>Health: markFailure(modelX)
                Service->>Service: cancel → 切换下一个模型
            end
        else 熔断打开
            Health-->>Service: 拒绝调用 → 跳过
        end
    end

    alt 所有模型失败
        Service-->>Service: 抛出 RemoteException
    end
```

---

## 五、RESTful API 总览

所有接口基础路径为 `/api/ragent`，共 14 组约 70+ 个端点：

| 模块 | 接口数 | 核心端点 |
|------|--------|----------|
| **RAG 对话** | 2 | `GET /rag/v3/chat`（SSE 流式）、`POST /rag/v3/stop` |
| **会话管理** | 4 | `GET/PUT/DELETE /conversations`、`GET /conversations/{id}/messages` |
| **消息反馈** | 1 | `POST /conversations/messages/{id}/feedback` |
| **知识库管理** | 6 | `POST/PUT/DELETE/GET /knowledge-base`、分块策略 |
| **文档管理** | 9 | 上传、分块、启用/禁用、搜索、日志 |
| **Chunk 管理** | 6 | CRUD + 批量启用/禁用 |
| **摄入流水线** | 5 | Pipeline CRUD |
| **摄入任务** | 5 | 创建任务、上传触发、节点记录 |
| **意图树** | 7 | 树形意图节点 CRUD + 批量操作 |
| **关键词映射** | 5 | 映射规则 CRUD |
| **RAG 设置/追踪** | 4 | 系统配置、链路运行记录、节点详情 |
| **示例问题** | 6 | 随机获取 + CRUD |
| **用户/认证** | 8 | 登录/登出、用户 CRUD、改密 |
| **Dashboard** | 3 | 概览、性能、趋势 |
| **MCP Server** | 1 | `POST /mcp`（JSON-RPC） |

---

## 六、技术栈与中间件

```mermaid
graph LR
    subgraph 应用层
        SB[Spring Boot 3.5.7]
        MP[MyBatis-Plus 3.5.14]
        ST[Sa-Token 1.43.0]
    end

    subgraph 存储层
        PG[(PostgreSQL<br/>关系数据)]
        RD[(Redis<br/>缓存/锁/限流)]
        ML[(Milvus 2.6.6<br/>向量检索)]
        PV[(PgVector<br/>向量检索)]
        S3[(RustFS/S3<br/>对象存储)]
    end

    subgraph 消息层
        RMQ[RocketMQ 2.3.5<br/>异步任务/事务消息]
    end

    subgraph AI 层
        LLM[LLM<br/>qwen3-max/qwen-plus/glm-4.7]
        EMB[Embedding<br/>Qwen3-Embedding-8B]
        RR[Rerank<br/>qwen3-rerank]
    end

    subgraph 前端
        RE[React 18]
        TS[TypeScript]
        TL[Tailwind CSS]
        ZS[Zustand]
    end

    SB --> PG
    SB --> RD
    SB --> ML
    SB --> PV
    SB --> S3
    SB --> RMQ
    SB --> LLM
    SB --> EMB
    SB --> RR

    style SB fill:#4A90D9,color:#fff
    style PG fill:#336791,color:#fff
    style RD fill:#D82C2C,color:#fff
    style ML fill:#00A1EA,color:#fff
    style RMQ fill:#D24A27,color:#fff
    style LLM fill:#67B279,color:#fff
```

---

## 七、核心设计模式总结

| 设计模式 | 应用场景 | 关键类 |
|----------|----------|--------|
| **管道模式** | RAG 对话全流程编排 | `RAGChatServiceImpl` |
| **策略模式** | 文档解析、分块策略、检索通道、向量存储、LLM 客户端 | `DocumentParser`、`ChunkingStrategy`、`SearchChannel`、`RetrieverService`、`ChatClient` |
| **模板方法** | OpenAI 兼容协议调用骨架 | `AbstractOpenAIStyleChatClient` |
| **工厂模式** | 分块策略创建、StreamCallback 创建 | `ChunkingStrategyFactory`、`StreamCallbackFactory` |
| **注册表模式** | MCP 工具注册与发现 | `MCPToolRegistry` / `DefaultMCPToolRegistry` |
| **命令模式** | MCP 工具调用封装 | `MCPToolExecutor` |
| **分发器模式** | JSON-RPC 方法分发 | `MCPDispatcher` |
| **断路器模式** | 模型健康检查与熔断 | `ModelHealthStore`（CLOSED/OPEN/HALF_OPEN） |
| **首包探测** | 流式调用故障转移 | `FirstPacketAwaiter` + `ProbeBufferingCallback` |
| **AOP 切面** | 幂等控制、限流、Trace 采集 | `IdempotentSubmitAspect`、`ChatRateLimitAspect`、`RagTraceAspect` |
| **委托模式** | RocketMQ 事务消息 | `DelegatingTransactionListener` |
| **Null Object** | Rerank 空实现 | `NoopRerankClient` |
| **条件装配** | Milvus/PgVector 切换 | `@ConditionalOnProperty(name="rag.vector.type")` |
| **TTL 透传** | 跨线程上下文传递 | `UserContext`、`RagTraceContext`（TransmittableThreadLocal） |
| **雪花算法** | 分布式 ID 生成 | `SnowflakeIdInitializer` + `CustomIdentifierGenerator` |
| **Builder** | 请求/响应/定义对象 | `ChatRequest`、`MCPToolDefinition`、`VectorChunk` 等 |

---

## 八、Prompt 模板体系

系统通过 StringTemplate（`.st` 文件）管理所有 Prompt，按场景选择不同模板：

| 模板文件 | 场景 | 核心策略 |
|----------|------|----------|
| `answer-chat-kb.st` | 知识库问答 | 自然表达/内容为王/块级引用约束/禁止暴露文档结构 |
| `answer-chat-system.st` | 系统对话 | 问题分类(打招呼/关于自己/超出范围/企业内部) |
| `answer-chat-mcp.st` | MCP 数据问答 | JSON → 自然语言/数据量与格式对应/隐私合规 |
| `answer-chat-mcp-kb-mixed.st` | MCP+KB 混合 | 动态数据优先/冲突处理/话题融合 |
| `conversation-summary.st` | 会话摘要 | 话题导向/状态标注/禁止记录具体答案 |
| `conversation-title.st` | 会话标题 | 保留核心主题和关键词 |
| `guidance-prompt.st` | 引导式问答 | 让用户选择具体子主题 |
| `intent-classifier.st` | 意图分类 | 实体/主题导向匹配/评分标准(>0.8强/0.4-0.8中/<0.4弱) |
| `mcp-parameter-extract.st` | MCP 参数提取 | 必填/非必填+默认值/类型处理 |
| `pdf-format-guard.st` | PDF 格式修复 | 只修复格式不改内容 |
| `user-question-rewrite.st` | 问题改写 | 保留专有名词/删除礼貌用语/拆分多问句 |

---

## 九、并发与限流设计

| 机制 | 实现方式 | 应用场景 |
|------|----------|----------|
| SSE 全局限流 | `ChatQueueLimiter`（Redisson 信号量 + 有序集合队列 + Pub/Sub） | 对话并发控制 |
| 文档上传限流 | `UploadRateLimitFilter`（Redisson 可过期信号量） | 上传并发控制 |
| 表单幂等 | `@IdempotentSubmit`（Redisson 分布式锁 + MD5） | 防重复提交 |
| MQ 消费幂等 | `@IdempotentConsume`（Redis Lua 脚本） | 防重复消费 |
| 跨节点任务取消 | `StreamTaskManager`（Redis Pub/Sub） | 多实例部署下停止对话 |
| 分布式调度锁 | `ScheduleLockManager`（Redisson 分布式锁） | 定时任务防重执行 |

---

## 十、线程池配置

| 线程池 | 核心/最大 | 用途 |
|--------|-----------|------|
| `mcpBatchThreadPoolExecutor` | CPU / 2*CPU | MCP 批处理 |
| `ragContextThreadPoolExecutor` | 2 / 4 | RAG 上下文处理 |
| `ragRetrievalThreadPoolExecutor` | CPU / 2*CPU | RAG 检索 |
| `ragInnerRetrievalThreadPoolExecutor` | 2*CPU / 4*CPU (queue=100) | RAG 内部检索 |
| `intentClassifyThreadPoolExecutor` | CPU / 2*CPU | 意图识别并行 |
| `memorySummaryThreadPoolExecutor` | 1 / max(2,CPU/2) (queue=200) | 对话记忆摘要 |
| `modelStreamExecutor` | — / — (AbortPolicy) | 模型流式输出 |
| `chatEntryExecutor` | — / — (AbortPolicy) | SSE 排队后执行 |
| `knowledgeChunkExecutor` | — / — (AbortPolicy) | 知识库文档分块 |

---

## 十一、配置要点

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `rag.vector.type` | `pg` | 向量存储类型（pg/milvus） |
| `rag.query-rewrite.enabled` | `true` | 查询重写开关 |
| `rag.memory.history-keep-turns` | `4` | 保留原文轮数 |
| `rag.memory.summary-enabled` | `true` | 摘要压缩开关 |
| `rag.memory.summary-start-turns` | `5` | 开始摘要轮数 |
| `rag.rate-limit.global.max-concurrent` | `1` | SSE 最大并发数 |
| `rag.search.channels.vector-global.confidence` | `0.6` | 全局检索置信度阈值 |
| `rag.search.channels.intent-directed.minScore` | `0.4` | 意图定向最低分数 |
| `ai.chat.default-model` | `qwen3-max` | 默认对话模型 |
| `ai.selection.failureThreshold` | `2` | 熔断失败阈值 |
| `ai.selection.openDurationMs` | `30000` | 熔断打开持续时间 |

---

## 十二、项目目录总览

```
ragent/
├── pom.xml                          # 父 POM
├── bootstrap/                       # 主应用模块
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/nageoffer/ai/ragent/
│       │   ├── RagentApplication.java
│       │   ├── admin/               # 管理后台
│       │   ├── core/                # 核心能力（解析、分块）
│       │   ├── ingestion/           # 数据摄入流水线
│       │   ├── knowledge/           # 知识库管理
│       │   ├── rag/                 # RAG 核心引擎
│       │   │   ├── aop/             # 限流、Trace 切面
│       │   │   ├── config/          # 配置类
│       │   │   ├── controller/      # REST 控制器
│       │   │   ├── core/            # RAG 管道核心
│       │   │   │   ├── intent/      # 意图识别
│       │   │   │   ├── guidance/    # 歧义引导
│       │   │   │   ├── rewrite/     # 查询改写
│       │   │   │   ├── retrieve/    # 多通道检索
│       │   │   │   ├── memory/      # 对话记忆
│       │   │   │   ├── mcp/         # MCP 工具调用
│       │   │   │   ├── prompt/      # Prompt 组装
│       │   │   │   └── vector/      # 向量存储
│       │   │   ├── dto/             # 数据传输对象
│       │   │   ├── enums/           # 枚举
│       │   │   ├── mq/              # MQ 消费者
│       │   │   └── service/         # 服务接口与实现
│       │   └── user/                # 用户与认证
│       └── resources/
│           ├── application.yaml      # 核心配置
│           ├── prompt/              # Prompt 模板（.st 文件）
│           └── lua/                 # Redis Lua 脚本
├── framework/                       # 通用基础框架
│   ├── pom.xml
│   └── src/main/java/.../framework/
│       ├── cache/                   # Redis Key 序列化
│       ├── config/                  # 自动装配
│       ├── context/                 # 用户上下文
│       ├── convention/              # 通用约定
│       ├── database/                # 元数据自动填充
│       ├── distributedid/           # 分布式 ID
│       ├── errorcode/               # 错误码
│       ├── exception/               # 异常体系
│       ├── idempotent/              # 幂等控制
│       ├── mq/                      # 消息队列
│       ├── trace/                   # Trace 上下文
│       └── web/                     # Web 通用
├── infra-ai/                        # AI 基础设施
│   ├── pom.xml
│   └── src/main/java/.../infra/
│       ├── chat/                    # LLM 对话客户端
│       ├── embedding/               # 文本嵌入客户端
│       ├── rerank/                  # 重排序客户端
│       ├── model/                   # 模型路由与熔断
│       ├── config/                  # AI 模型配置
│       ├── http/                    # HTTP 工具
│       ├── token/                   # Token 估算
│       └── util/                    # 工具类
├── mcp-server/                      # MCP 工具服务器
│   ├── pom.xml
│   └── src/main/java/.../mcp/
│       ├── core/                    # 工具抽象
│       ├── endpoint/                # HTTP 端点
│       ├── executor/                # 具体工具实现
│       └── protocol/                # JSON-RPC 协议
├── frontend/                        # React 前端
│   ├── package.json
│   └── src/
│       ├── pages/                   # 页面
│       ├── components/              # UI 组件
│       ├── services/                # API 调用
│       └── stores/                  # Zustand 状态管理
├── resources/                       # 资源文件
│   ├── database/                    # SQL Schema
│   └── docker/                      # Docker Compose
└── docs/                            # 文档
```
