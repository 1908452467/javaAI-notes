# D3 学习笔记：Spring AI 框架全景与面试要点

> 日期：2026-08-16（周日）· 阶段：L1 AI 认知地基 · 状态：**D3 进行中**
> 学习方式：贾维知识地图课 + 对照 ai-chat-demo 真实代码 + 官方文档精读（1.0 版）
> 我的版本：JDK 21 · Spring Boot 3.4.7 · Spring AI 1.0.0 · DeepSeek API（OpenAI 兼容协议）

---

## 一、今日战果速览

**学习日志（3 行格式）**
- 今天学会了：Spring AI 三层知识地图（P0/P1/P2 共 11 个模块）、学习视角与面试视角的对应关系、版本兼容重灾区（1.0 vs 2.0 文档）
- 今天踩的坑：官方文档默认页已是 2.0（配 Boot 4.x），照抄会炸；必须用带 `/1.0/` 的入口
- 明天要注意：D4 结构化输出 `entity()` —— RAG 和 Agent 的地基

**当前进度自检**：P0 四模块全绿 ✅（ChatClient / Prompt 消息 / 流式响应 / 配置&Usage）

---

## 二、框架定位（面试必问第一题）

### Spring AI 是什么

Spring 官方的 AI 应用框架，核心价值一句话：**把"调用大模型"变成 Spring 生态里的一等公民**。

### vs 直接调 OpenAI/DeepSeek API —— 标准答案

> 三个词：**抽象、集成、横切**。
> 1. **抽象层**：ChatClient/ChatModel 屏蔽不同模型差异，换模型只改 starter 依赖 + 配置，代码不动
> 2. **Spring 生态集成**：DI 注入 ChatClient.Builder、配置中心管理 api-key、Actuator 监控，天然融合
> 3. **Advisor 横切机制**：日志/安全/记忆/重试做成可插拔的拦截链，类似 AOP 但作用于 AI 调用

### vs LangChain4j —— 标准答案

> 定位不同。Spring AI 深度绑定 Spring Boot（DI/AOP/Actuator 天然集成），适合存量 Spring 技术栈；LangChain4j 框架无关、更像 LangChain 的 Java 移植，功能迭代快但生态薄。我的技术栈是 10 年 Java + Spring，选 Spring AI 顺理成章。

---

## 三、核心架构：ChatModel vs ChatClient（概念层必问）

```
ChatClient（高层 fluent API，日常用这个）
   ↓ 底层调用
ChatModel（底层接口，对接具体模型 SDK）
   ↓ HTTP
DeepSeek API（OpenAI 兼容协议，base-url 指向 api.deepseek.com）
```

> **标准答案**：ChatModel 是底层接口，直接对接模型 SDK，返回原始 ChatResponse；ChatClient 是高层 fluent API，封装了 Prompt 构建、Advisor 链、结构化输出转换。日常开发用 ChatClient，需要精细控制参数时降级到 ChatModel。

**我的代码印证**（ai-chat-demo / ChatController）：

```java
private final ChatClient chatClient;

public ChatController(ChatClient.Builder builder) {   // Spring 自动注入 Builder
    this.chatClient = builder.build();                 // 构建一次，线程安全复用
}

ChatResponse response = chatClient.prompt()   // fluent 链式调用
        .system(request.system())             // System 消息：设定角色
        .user(request.message())              // User 消息：用户提问
        .call()                               // 同步调用（.stream() 是流式）
        .chatResponse();                      // 拿完整响应（含 usage）
```

---

## 四、P0 模块详解（已掌握 ✅，面试要能讲出代码）

### 4.1 ChatClient 基础调用

| API | 作用 |
|---|---|
| `ChatClient.Builder.build()` | 构建 client，构造器注入，单例复用 |
| `.prompt().user("...")` | 构建 Prompt |
| `.call()` / `.stream()` | 同步调用 / 流式调用 |
| `.content()` | 直接拿回复文本 |
| `.chatResponse()` | 拿完整响应（含 metadata/usage） |

### 4.2 Prompt 与消息三角色

- `.system()` → SystemMessage（导演，定规则，最优先）
- `.user()` → UserMessage（用户提问）
- 多轮对话时历史回复必须作为 assistant 消息回传（D2 概念在接口层的落地）

### 4.3 流式响应（工程层高频）

**我的代码印证**：
```java
chatClient.prompt().user(request.message())
        .stream()                    // 返回 Flux<ChatResponse>
        .chatResponse()
        .doOnNext(response -> {
            emitter.send(Map.of("type","token","content", text));  // SSE 逐块推送
        })
        .doOnComplete(() -> emitter.send(Map.of("type","done", ...)))
        .blockLast();
```

> **标准答案**：后端 Reactor `Flux<ChatResponse>` + SSE（`text/event-stream` 长连接），前端 EventSource 接收。非流式要等全量生成完才返回（首字延迟高），流式逐 token 推送、体验好，代价是 usage 只在最后一个 chunk 里拿。**坑**：`SseEmitter` 超时要显式设置，我在代码里设了 2 分钟。

### 4.4 配置与 Usage（token 计费的落地）

```yaml
spring:
  ai:
    openai:
      api-key: ${DEEPSEEK_API_KEY}     # 从 .env.local 读，绝不硬编码
      base-url: https://api.deepseek.com   # DeepSeek 兼容 OpenAI 协议
      chat:
        options:
          model: deepseek-chat
          temperature: 1.5   # demo 阶段看发散；生产金融场景 ≤0.3
```

**防御式提取 token 用量**（我踩过的坑，面试加分点）：
```java
Usage u = response.getMetadata().getUsage();
usage.put("promptTokens", u != null && u.getPromptTokens() != null ? u.getPromptTokens() : 0);
```
> 模型可能不返回 usage，判空防 NPE——说明真跑过、真踩过坑。

---

## 五、P1 / P2 模块预览（后续逐个攻克）

| 优先级 | 模块 | 核心 API | 学的时间 | 一句话定位 |
|---|---|---|---|---|
| P1 | **结构化输出** | `.entity(Class)` / `BeanOutputConverter` | D4（明天） | 模型返回 JSON→Java 对象，RAG/Agent 的地基 |
| P1 | **Advisors** | `Advisor` 接口、`advisor()` 注册 | 第 2 周 | AI 调用的拦截链：日志/安全/记忆/重试 |
| P1 | **Function Calling** | `@Bean Function` + `@Description` | 第 3 周 | 模型调用我的 Java 方法，Agent 核心能力 |
| P1 | **ChatMemory** | `MessageWindowChatMemory` | 第 3 周 | 多轮记忆 + 历史窗口控制（直接关联成本） |
| P2 | **RAG 全链路** | Embedding/VectorStore/DocumentReader | 第 3-5 周 | 项目①金融知识库 AI 助手 |
| P2 | **Evaluation** | RelevancyEvaluator/FactChecking | 第 5-8 周 | 防幻觉——"带出处"卖点的技术支撑 |
| P2 | **Observability** | Micrometer/Actuator | 第 9-12 周 | 链路追踪 + token 成本监控 |

---

## 六、面试高频问答速刷（按出现频率排序）

**Q1：Spring AI 和直接调 API 的区别？**
→ 抽象（换模型只改配置）、集成（DI/Actuator/配置中心）、横切（Advisor 拦截链）。见第二节标准答案。

**Q2：流式响应怎么实现的？**
→ Reactor Flux + SSE 长连接；`.stream()` vs `.call()`；usage 在最后一个 chunk；SseEmitter 要设超时。我有代码。

**Q3：一次调用花多少 token？怎么算钱？**
→ 输入（System+历史+提问）+ 输出各自计费；D2 两笔账：单轮 0.13 分 vs 20 轮 1.23 分（9 倍）；缓存命中便宜 50 倍——所以 System Prompt 固定、历史要管理。

**Q4：成本怎么控制？**
→ 四板斧：temperature ≤0.3 减少发散重试；max_tokens 限输出；System Prompt 固定走缓存；ChatMemory 窗口截断历史。

**Q5：ChatClient vs ChatModel？**
→ 高层 fluent API vs 底层接口。见第三节。

**Q6：Spring AI vs LangChain4j？**
→ 生态绑定 vs 框架无关；我选 Spring AI 因为 10 年 Spring 技术栈。见第二节。

**Q7：三种消息角色？**
→ System 定规则最优先、User 提问、Assistant 历史必须回传（也是历史全量计费的原因）。

**Q8（项目层，简历写了必问）：怎么防幻觉？**
→ 带出处（citation）+ RelevancyEvaluator 评估相关性，低于阈值标注"不确定"。（第 5-8 周学完能答全）

---

## 七、版本兼容坑（今天新踩，面试可讲）

| 坑 | 正确做法 |
|---|---|
| 官方文档默认页是 2.0（配 Boot 4.x），抄了直接炸 | 文档 URL 带 `/1.0/`：`docs.spring.io/spring-ai/reference/1.0/getting-started.html` |
| pom 里 `spring-milestones` 仓库 | 1.0 GA 已在 Maven Central，可删 |
| BOM 版本 | 用 `spring-ai-bom 1.0.0`（GA），别抄文档里的 SNAPSHOT |
| 兼容矩阵 | Spring AI 1.0 ↔ Boot 3.4.x/3.5.x ↔ Java 17+（推荐 21） |

---

## 八、30 秒话术速记

- **Spring AI** = 把调大模型变成 Spring 一等公民：抽象 + 集成 + Advisor 横切
- **ChatClient** 高层 fluent，**ChatModel** 底层接口，日常用前者
- **流式** = Flux + SSE，usage 在最后一个 chunk，SseEmitter 记得设超时
- **计费** = 输入 + 输出分开算，历史全量重发，缓存命中省 50 倍
- **成本四板斧** = 低温 + max_tokens + 固定 System Prompt + 记忆窗口
- **我的版本** = Boot 3.4.7 / Spring AI 1.0 / JDK 21 / DeepSeek（OpenAI 兼容协议）

---

## 九、与后续课程的关联

| 今天学的 | 后面用到哪 |
|---|---|
| ChatClient 全套调用 | 一切后续开发的基础语法 |
| 防御式 usage 提取 | 第 10 周成本监控（每个接口都带 token 统计） |
| 流式 + SSE | 第 4 周 KB 助手前端逐字显示答案 |
| 版本坑（1.0 vs 2.0 文档） | 后面每次查文档都要带版本号 |
| `.entity()` 预告 | D4 明天学 → 第 3 周 RAG 返回带出处的结构化答案 |

*D3 进行中。下一站：D4 结构化输出 `entity()` —— 让模型返回 Java 对象，程序才能自动处理。*
