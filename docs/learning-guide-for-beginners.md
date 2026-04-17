# Ragent AI 项目学习指南（Java 新手版）

> 适用对象：有 RAG 理论基础，但 Java 经验较少的学习者

---

## 一、学习路径总览

```
阶段1: 跑起来，用界面操作一遍
  ↓
阶段2: RAGChatController → RAGChatServiceImpl.streamChat()  ← 最关键！
  ↓
阶段3: 管道每个阶段：接口 → 实现（改写→意图→检索→记忆→Prompt→MCP）
  ↓
阶段4: 基础设施：framework（按需）→ infra-ai（模型路由+熔断）
  ↓
阶段5: 入库流程：Controller → MQ Consumer → IngestionEngine → 各 Node
```

**核心原则**：`RAGChatServiceImpl.streamChat()` 是整个项目的"地图"，反复回到这里，每次深入一个分支，逐步把整棵树展开。

---

## 二、阶段 1：先跑起来，建立直觉

**目标**：让项目跑起来，用前端界面操作一遍，建立对系统的感性认识。

### 操作步骤

1. 按项目 README 启动依赖服务（PostgreSQL、Redis、Milvus/PgVector、RocketMQ）
2. 启动后端 `RagentApplication`，启动前端
3. 在界面上完成一个完整闭环：
   - 创建知识库 → 上传文档 → 等待分块完成 → 发起对话 → 观察返回结果
   - 打开管理后台，看 Dashboard、意图树、链路追踪

> 这个阶段你不需要看任何代码，只需要**知道系统能做什么**。

---

## 三、阶段 2：从入口往下读 — 理解一次对话的完整生命周期

**目标**：理解一个 HTTP 请求从进来到响应出去，经过了哪些环节。

### 阅读顺序（严格按这个顺序读）

```
第1步：Controller（入口，最简单）
  → RAGChatController.java
  只做一件事：创建 SseEmitter，调用 Service

第2步：Service 接口
  → RAGChatService.java（接口，只有2个方法）

第3步：Service 实现（核心编排，最重要的一个文件）
  → RAGChatServiceImpl.java
  这是整个项目最值得精读的文件！
  它的 streamChat() 方法就是 RAG 管道的编排，
  每一行都是一个阶段，对照你已有的 RAG 理论：
    记忆加载 → 查询改写 → 意图解析 → 歧义引导 → 检索 → Prompt组装 → LLM输出

第4步：SSE 响应处理
  → StreamChatEventHandler.java
  理解 LLM 的流式输出如何变成 SSE 事件推给前端
```

### 关键建议

`RAGChatServiceImpl.streamChat()` 是整个项目的"目录"，读完它你就知道每个阶段调了谁，后续阅读都有方向了。

### 文件路径

| 文件 | 路径 |
|------|------|
| RAGChatController | `bootstrap/src/main/java/com/nageoffer/ai/ragent/rag/controller/RAGChatController.java` |
| RAGChatService | `bootstrap/src/main/java/com/nageoffer/ai/ragent/rag/service/RAGChatService.java` |
| RAGChatServiceImpl | `bootstrap/src/main/java/com/nageoffer/ai/ragent/rag/service/impl/RAGChatServiceImpl.java` |
| StreamChatEventHandler | `bootstrap/src/main/java/com/nageoffer/ai/ragent/rag/service/handler/StreamChatEventHandler.java` |

---

## 四、阶段 3：逐个深入 RAG 管道的每个阶段

按阶段 2 中看到的调用顺序，逐个深入。每个阶段只读**接口 + 一个实现**：

### 各阶段阅读清单

| 管道阶段 | 先读接口 | 再读实现 | 你要理解的问题 |
|----------|----------|----------|----------------|
| 查询改写 | `QueryRewriteService` | `MultiQuestionRewriteService` | 用户问题怎么被改写和拆分的？ |
| 意图解析 | `IntentClassifier` | `DefaultIntentClassifier` | 意图树怎么被 LLM 打分的？ |
| 歧义引导 | — | `IntentGuidanceService` | 什么时候系统会反问用户？ |
| 多通道检索 | `SearchChannel` | `IntentDirectedSearchChannel` + `VectorGlobalSearchChannel` | 为什么有两条检索通道？ |
| 后置处理 | — | `DeduplicationPostProcessor` + `RerankPostProcessor` | 去重和重排怎么做的？ |
| 对话记忆 | `ConversationMemoryService` | `DefaultConversationMemoryService` | 摘要压缩怎么触发？ |
| Prompt 组装 | — | `RAGPromptService` | 检索结果怎么塞进 Prompt？ |
| MCP 调用 | `MCPToolExecutor` | `RemoteMCPToolExecutor` | 意图不是知识检索时怎么调工具？ |

### 文件路径

| 组件 | 路径 |
|------|------|
| QueryRewriteService | `rag/core/rewrite/QueryRewriteService.java` |
| MultiQuestionRewriteService | `rag/core/rewrite/MultiQuestionRewriteService.java` |
| IntentClassifier | `rag/core/intent/IntentClassifier.java` |
| DefaultIntentClassifier | `rag/core/intent/DefaultIntentClassifier.java` |
| IntentGuidanceService | `rag/core/guidance/IntentGuidanceService.java` |
| SearchChannel | `rag/core/retrieve/channel/SearchChannel.java` |
| IntentDirectedSearchChannel | `rag/core/retrieve/channel/IntentDirectedSearchChannel.java` |
| VectorGlobalSearchChannel | `rag/core/retrieve/channel/VectorGlobalSearchChannel.java` |
| DeduplicationPostProcessor | `rag/core/retrieve/postprocessor/DeduplicationPostProcessor.java` |
| RerankPostProcessor | `rag/core/retrieve/postprocessor/RerankPostProcessor.java` |
| ConversationMemoryService | `rag/core/memory/ConversationMemoryService.java` |
| DefaultConversationMemoryService | `rag/core/memory/DefaultConversationMemoryService.java` |
| RAGPromptService | `rag/core/prompt/RAGPromptService.java` |
| MCPToolExecutor | `rag/core/mcp/MCPToolExecutor.java` |
| RemoteMCPToolExecutor | `rag/core/mcp/client/RemoteMCPToolExecutor.java` |

### 阅读技巧

每个阶段先看接口定义（方法签名就告诉你它做什么），再看实现类。不要一上来就追每个 private 方法的细节，先理解**输入是什么、输出是什么、这一步在管道中的位置**。

---

## 五、阶段 4：理解基础设施层

管道逻辑理解后，再看被管道调用的基础设施。

### 5.1 先看 framework（通用基础）

按需阅读，不用全看：

| 你需要时再看 | 组件 | 路径 |
|-------------|------|------|
| 想知道统一返回格式 | `Result.java` + `Results.java` | `framework/convention/` + `framework/web/` |
| 想知道异常怎么处理 | `GlobalExceptionHandler.java` + `AbstractException.java` | `framework/web/` + `framework/exception/` |
| 想知道幂等怎么实现 | `IdempotentSubmitAspect.java` | `framework/idempotent/` |
| 想知道 Trace 怎么采集 | `RagTraceAspect.java` | `bootstrap/.../rag/aop/` |
| 想知道分布式 ID | `SnowflakeIdInitializer.java` | `framework/distributedid/` |

### 5.2 再看 infra-ai（AI 基础设施）

重点读模型路由与熔断，这是生产级系统的核心能力：

```
阅读顺序：
  AIModelProperties.java        → 理解配置结构（providers、candidates、selection）
  ModelSelector.java            → 理解怎么选候选模型
  ModelHealthStore.java         → 理解断路器三态机（CLOSED/OPEN/HALF_OPEN）
  ModelRoutingExecutor.java     → 理解故障转移逻辑
  RoutingLLMService.java        → 理解流式首包探测（最复杂，最后读）
```

### 文件路径

| 组件 | 路径 |
|------|------|
| AIModelProperties | `infra-ai/src/main/java/.../infra/config/AIModelProperties.java` |
| ModelSelector | `infra-ai/src/main/java/.../infra/model/ModelSelector.java` |
| ModelHealthStore | `infra-ai/src/main/java/.../infra/model/ModelHealthStore.java` |
| ModelRoutingExecutor | `infra-ai/src/main/java/.../infra/model/ModelRoutingExecutor.java` |
| RoutingLLMService | `infra-ai/src/main/java/.../infra/chat/RoutingLLMService.java` |

### 建议

`RoutingLLMService` 的流式首包探测是这个模块最复杂的部分，建议最后读。先理解同步调用的路由逻辑（`ModelRoutingExecutor.executeWithFallback`），再理解流式场景的特殊处理。

---

## 六、阶段 5：理解知识入库流程

对话流程理解后，入库流程是第二个核心流程：

### 阅读顺序

```
KnowledgeDocumentController.java    → 入口：上传文档
KnowledgeDocumentChunkConsumer.java → MQ 消费者：异步触发分块
IngestionEngine.java               → Pipeline 编排引擎
各 Node 实现                        → Fetcher → Parser → Enhancer → Enricher → Chunker → Indexer
```

### 文件路径

| 组件 | 路径 |
|------|------|
| KnowledgeDocumentController | `knowledge/controller/KnowledgeDocumentController.java` |
| KnowledgeDocumentChunkConsumer | `knowledge/mq/KnowledgeDocumentChunkConsumer.java` |
| IngestionEngine | `ingestion/engine/IngestionEngine.java` |
| FetcherNode | `ingestion/node/FetcherNode.java` |
| ParserNode | `ingestion/node/ParserNode.java` |
| EnhancerNode | `ingestion/node/EnhancerNode.java` |
| EnricherNode | `ingestion/node/EnricherNode.java` |
| ChunkerNode | `ingestion/node/ChunkerNode.java` |
| IndexerNode | `ingestion/node/IndexerNode.java` |

---

## 七、给 Java 新手的额外建议

### 7.1 遇到不认识的 Java 特性，按这个优先级查

| 特性 | 项目中大量使用 | 举例 |
|------|---------------|------|
| **注解（Annotation）** | 最先搞懂 | `@RestController`、`@Service`、`@Aspect`、`@Component` |
| **接口 + 实现类** | 到处都是 | `QueryRewriteService`(接口) → `MultiQuestionRewriteService`(实现) |
| **Lombok** | 几乎每个类 | `@Data`、`@Builder`、`@Slf4j`、`@RequiredArgsConstructor` |
| **CompletableFuture** | 并行执行 | 意图分类、多通道检索、MCP 调用都是并行的 |
| **泛型 + 函数式接口** | infra-ai 模块 | `ModelCaller<C,T>` 是 `@FunctionalInterface` |
| **Sealed Interface** | core/chunk | `ChunkingOptions` 是 sealed interface |

### 7.2 善用 IDE 的功能

| 快捷键 | 功能 | 用途 |
|--------|------|------|
| Ctrl+点击 | 跳转到定义 | 读接口时跳到实现 |
| Ctrl+Alt+B | 查看接口的所有实现类 | 理解一个接口有哪些实现 |
| Alt+F7 | 查看谁调用了这个方法 | 理解调用链 |
| Debug 断点 | 逐步跟踪 | 在 `RAGChatServiceImpl.streamChat()` 打断点，发起一次对话，逐步跟踪 |

### 7.3 不要逐行读，要"自顶向下 + 按需深入"

```
错误方式：从第1个文件第1行开始逐行读

正确方式：
  1. 先读类名和方法签名（1分钟知道这个类做什么）
  2. 再读 public 方法的主体逻辑（5分钟理解流程）
  3. 需要时才深入 private 方法和工具类
```

### 7.4 对照 RAG 理论读代码

你已有的理论知识是最好的导航：

| 你的 RAG 知识 | 对应代码位置 |
|--------------|-------------|
| Query Rewriting | `rag/core/rewrite/MultiQuestionRewriteService.java` |
| Intent Detection | `rag/core/intent/DefaultIntentClassifier.java` |
| Vector Retrieval | `rag/core/retrieve/channel/IntentDirectedSearchChannel.java` |
| Reranking | `rag/core/retrieve/postprocessor/RerankPostProcessor.java` |
| Chunking Strategy | `core/chunk/ChunkingStrategy.java` + 各实现 |
| Embedding | `infra-ai/embedding/EmbeddingService.java` |
| Prompt Engineering | `resources/prompt/*.st` 模板文件 |
| Conversation Memory | `rag/core/memory/DefaultConversationMemoryService.java` |

---

## 八、常见问题解答

### Q1：代码太多，记不住怎么办？

不需要记住所有代码。你只需要记住：
1. **入口在哪里**：`RAGChatController` → `RAGChatServiceImpl.streamChat()`
2. **管道有哪些阶段**：记忆 → 改写 → 意图 → 引导 → 检索 → Prompt → LLM
3. **每个阶段的核心类名**：上表已列出

有了这个框架，具体细节随时可以查。

### Q2：遇到看不懂的设计模式怎么办？

项目用到的设计模式在 `project-structure-overview.md` 中有总结。遇到看不懂的代码，先问自己：
- 这是在解决什么问题？
- 为什么需要这个抽象层？

例如：`SearchChannel` 接口有 `IntentDirectedSearchChannel` 和 `VectorGlobalSearchChannel` 两个实现，这是**策略模式**，解决的问题是"不同检索策略可插拔替换"。

### Q3：如何验证自己理解对了？

最有效的方法：**Debug 断点跟踪一次完整对话**。

1. 在 `RAGChatServiceImpl.streamChat()` 第一行打断点
2. 发起一次对话
3. 逐步 Step Over，观察每个阶段的输入输出
4. 对照你的理解，看是否一致

### Q4：想深入某个模块，但不知道从哪开始？

回到 `RAGChatServiceImpl.streamChat()`，找到调用该模块的那一行，从那里往下追。

例如想深入检索模块：
```java
// RAGChatServiceImpl.streamChat() 中有这样一行
RetrievalContext context = retrievalEngine.retrieve(subIntents, DEFAULT_TOP_K);
```
从这里进入 `RetrievalEngine.retrieve()`，再往下追。

---

## 九、推荐的学习资源

### Java 基础

| 主题 | 推荐资源 |
|------|----------|
| Spring Boot 注解 | [Spring Boot 官方文档 - Core Features](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html) |
| Lombok | [Project Lombok 官方文档](https://projectlombok.org/features/) |
| CompletableFuture | [Java 并发编程实战](https://www.amazon.com/dp/0134685997) 或 [Baeldung 教程](https://www.baeldung.com/java-completablefuture) |
| 函数式接口 | [Java 8 函数式接口](https://www.baeldung.com/java-8-functional-interfaces) |

### RAG 相关

| 主题 | 推荐资源 |
|------|----------|
| RAG 原理 | [LangChain RAG 教程](https://python.langchain.com/docs/tutorials/rag/) |
| 向量检索 | [Milvus 官方文档](https://milvus.io/docs) |
| Prompt Engineering | [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering) |

---

## 十、总结

学习这个项目的关键：

1. **不要从第一行开始逐行读** — 自顶向下，先理解骨架
2. **抓住核心文件** — `RAGChatServiceImpl.streamChat()` 是地图
3. **对照 RAG 理论** — 你的理论知识是最好的导航
4. **动手 Debug** — 断点跟踪一次完整对话，胜过读十遍代码
5. **按需深入** — 先理解"做什么"，再理解"怎么做"

祝学习顺利！
