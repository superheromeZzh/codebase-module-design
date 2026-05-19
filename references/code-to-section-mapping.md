# 代码 ↔ AR 章节映射

这份文档告诉你"AR 模板每一章应该从代码的哪里抽信息"。SKILL.md 是流程指南，这份是知识库——填表头时回来查。

## 总览：信息源优先级

读取顺序大致是**先元数据后实现**：

1. **构建描述**（pom.xml / build.gradle）—— 决定模块身份、依赖关系
2. **README / *-design.md** —— 如果已有，复用文字
3. **包目录树**（一级/二级）—— 决定章节结构骨架
4. **入口类、Facade 类、Service 类**（public）—— 决定核心 API
5. **配置文件**（application.yml、schema.sql）—— 决定部署/持久化章节
6. **测试类**（特别是 `*IntegrationTest`）—— 反推核心使用场景
7. **commit log / git log --oneline** —— 推断需求来源（**辅助**，不要全信）

---

## 文档信息表（最开头）

| 字段 | 取值 |
|---|---|
| Story 编号 | 不填，留空让用户补 |
| Story 名称 | 用模块名，例如 `[模块名] 设计文档（基于代码 v1）` |
| 负责人 | 不填，留空 |
| 创建日期 | 当前日期 |
| 版本 | `v1.0 (code-derived)` 明示这是逆向产出 |

---

## Section 1: Story 背景

### 1.1 需求来源
代码看不出"谁提的需求"。三种处理：
- 模块有 README 写了"why" → 复用
- 没有 README，但 commit message 有规律（如"feat(ai): support Bedrock"）→ 总结为"演进式扩展，支持多 LLM 供应商"
- 啥都没 → 写 `待开发者补充`，**不要编**

### 1.2 需求背景/价值/详情
- **背景**：从模块在依赖图里的位置推断——"作为 X 层抽象，被 Y、Z 模块复用"
- **价值**：从公开 API 反推——"提供统一的 N 个能力：A、B、C"
- **详情**：列出主要公开类/接口签名作为"具体内容"

### 1.3 关联需求
表格里填**模块依赖关系**：
- 上游：`pom.xml` 的 `<dependency>` 中**项目内**的依赖（`groupId` 匹配本仓）
- 下游：在仓库内 grep 谁 `import` 了本模块的类（取几个高频）

```
| 关联Story/需求 | 关联关系 | 说明 |
| campusclaw-ai | 依赖 | 调用其 Provider/Message 类型 |
| campusclaw-agent-core | 被依赖 | agent-core 通过 X 接口集成本模块 |
```

---

## Section 2: Story 分析

### 2.1 Story 上下文
**必须用 Mermaid `flowchart LR` 画上下文图**——这是硬要求，ASCII 图不接受。本模块为中心节点，左侧上游、右侧下游、外部依赖单列。**所有节点名字必须和 1.3 关联需求表里的模块名 1:1 对齐**（不能图里写 `agent-core`、表里写 `campusclaw-agent-core`——必须一致）。

文字补充说明放在图下方，列举：
- 本模块 artifactId
- 上游：从 pom.xml 的 `<dependency>` 找项目内模块
- 下游：grep 谁 `import` 本模块的类
- 外部依赖：列 top 3-5 个

### 2.2 功能点分解
**把公开 API 的"动词"作为功能点**。例如 `agent-core` 模块：

| 序号 | 功能点 | 描述 | 优先级 | 预估工作量 |
|---|---|---|---|---|
| 1 | Agent 生命周期管理 | 通过 `Agent` 门面创建/启动/停止 agent | 高 | - |
| 2 | LLM↔工具循环驱动 | `AgentLoop` 编排多轮对话 | 高 | - |
| 3 | 工具执行管道 | `ToolExecutionPipeline` 提供 before/after hook + JSON schema 校验 | 高 | - |

工作量列填 `-`——逆向出文档时不知道当时的估算。

---

## Section 3: 实现设计（重头戏，95% 来自代码）

### 3.1 功能实现思路
**一两段话总结模块如何解决问题**。素材：
- 入口类的 javadoc / 类注释
- `AgentLoop` 这种"主循环"类的 `run()`/`start()` 方法里的步骤
- README 的"How it works" 段落

### 3.2 功能实现设计
**核心流程**。寻找"主干类"：
- 名字含 `Loop`、`Engine`、`Pipeline`、`Orchestrator`、`Runner` → 主流程
- 列出其核心方法的 step

**必须配一张 Mermaid 图**：有清晰多角色协作时用 `sequenceDiagram`；纯单线流程用 `flowchart TD`。actor/节点名必须是真实类名，不要用 "User"/"System" 这种泛词。图里出现的 step 措辞必须和正文 step 列表一致。

例子（agent-core，sequenceDiagram）：
```mermaid
sequenceDiagram
    participant Caller
    participant Agent
    participant AgentLoop
    participant LLM
    participant ToolExecutionPipeline
    Caller->>Agent: prompt(text)
    Agent->>AgentLoop: run()
    loop until end_turn
        AgentLoop->>LLM: 流式请求
        LLM-->>AgentLoop: tool_use / text
        opt 有 tool_use
            AgentLoop->>ToolExecutionPipeline: execute(toolCalls)
            ToolExecutionPipeline-->>AgentLoop: results
        end
    end
    AgentLoop-->>Agent: AgentState
    Agent-->>Caller: 结果
```
图里的 step 措辞（`prompt(text)`、`流式请求`、`tool_use`、`execute(toolCalls)`）必须在 3.2 的正文 step 列表里有对应——这是"细节对齐"的硬要求。

如有事件系统（`*Event` 类、`@EventListener`），列事件清单。

### 3.3 GUI 前端设计
- 纯后端模块 → `本模块不涉及前端界面（作为 lib 由上游消费）`
- TUI 模块 → 列核心组件类（`Text`、`Container`、`FuzzyMatcher` 等）+ 一句话职责
- 含 Controller 的模块 → 列暴露给前端的 URL 列表

### 3.4 接口描述
**根据模块类型选填**：

#### HTTP REST 接口
找 `@RestController` + `@*Mapping`，或 `docs/openapi/*.yaml`：

| 接口名称 | 请求方式 | URL | 请求参数 | 响应参数 | 说明 |
|---|---|---|---|---|---|
| createSession | POST | /api/sessions | `CreateSessionRequest` | `Session` | 创建新会话 |

#### Java SPI / 程序接口
列 `public interface` 的方法签名作为接口表：

| 接口 | 方法 | 入参 | 返回 | 说明 |
|---|---|---|---|---|
| CronService | schedule | CronJob | String (jobId) | 提交一个定时任务 |
| CronService | cancel | String jobId | boolean | 取消任务 |

#### LLM Tool 接口
找 `AgentTool` 实现 + 其 `JsonSchema`：

| Tool 名 | 描述 | 输入 schema | 说明 |
|---|---|---|---|
| read | 读文件 | `{path: string, offset: int}` | LocalReadOperations 后端 |

### 3.5 数据库及持久化设计
寻找证据：
- `schema.sql` / `flyway/migrations/*.sql`
- `@Entity`、`@Table`
- MyBatis `*Mapper.xml`
- 自定义文件存储（JSONL、`Path` 类等）

无任何证据 → `本模块不涉及数据库持久化（状态保留在内存或由上游模块负责）`

有 → 列字段表（参考 AR 模板的字段名/类型/必填/默认值/说明）

### 3.6 代码设计
**关键类清单，按包组织**。原则：
- 每个一级包列 2-5 个**对外/入口/核心抽象**类
- 不列纯工具方法类、不列 record/DTO（除非是 sealed 协议核心）
- 每个类一行职责，**借用类的 javadoc**

**必须配一张 Mermaid 类图**（`classDiagram`），列出表/列表里出现的每一个关键类 + 类之间关系。**严格细节对齐**：
- 图里出现的类名集合 ⊆ 3.6 正文表里的类名集合（图不允许出现表里没有的类）
- 图里 ≥ 80% 的类必须出现在正文表里（允许极少数辅助类只画不写）
- 关系用 Mermaid 类图语法：`<|--`（继承）、`<|..`（实现 interface）、`*--`（组合）、`o--`（聚合）、`-->`（依赖/使用）

模块特别小（< 5 个核心类）可改用 `flowchart` 代替 `classDiagram`，规则不变。

示例（节选）：

```mermaid
classDiagram
    class Agent
    class AgentLoop
    class ToolExecutionPipeline
    class AgentTool
    <<interface>> AgentTool
    Agent *-- AgentLoop
    AgentLoop --> ToolExecutionPipeline : uses
    ToolExecutionPipeline --> AgentTool : invokes
```

正文表：

```
com.campusclaw.agent
- Agent: agent 实例门面，封装 LLM + tool + state
- AgentBuilder: 构造器模式入口

com.campusclaw.agent.loop
- AgentLoop: 多轮对话驱动
- AgentLoopConfig: 循环配置

com.campusclaw.agent.tool
- AgentTool: 工具抽象 (sealed/interface)
- ToolExecutionPipeline: before/after hook + schema 校验
```

图里的 `Agent`/`AgentLoop`/`ToolExecutionPipeline`/`AgentTool` 都能在表中找到对应——这是"细节对齐"。

### 3.7 安装部署设计
判定路径：
- 模块**作为 lib 被上游聚合**（无 main、无 application.yml） → `本模块作为 lib 由 coding-agent-cli 聚合，不单独部署`
- 模块**有独立 main / Spring Boot starter**：
  - 列 `application.yml` 关键配置项（前缀分组）
  - 列必需环境变量
  - 列依赖的外部服务（DB、Redis、消息队列）

---

## Section 4: DFX

### 4.1 性能
搜代码迹象：
- **并发模型**：`@Async`、`CompletableFuture`、`Mono/Flux`、`ExecutorService` 用法 → 写"基于 Reactor 流式 / 线程池 X"
- **缓存**：`@Cacheable`、Caffeine、HashMap 缓存
- **批处理**：`@Scheduled`、批量 fetch

没有具体指标？写：`性能目标待定，当前实现关注 [正确性/低延迟/高吞吐]`，**不要编 P99=100ms 这类数字**。

### 4.2 兼容性
- **JDK 版本**：从 `pom.xml` 的 `<maven.compiler.release>` / `<source>` 读
- **接口稳定性**：grep `@Deprecated`；说明哪些接口对外稳定、哪些是 internal
- **协议版本**：HTTP API 有 `/v1/`、`/v2/` ？

### 4.3 可维护性
- **日志**：grep `LoggerFactory.getLogger` 确认走 SLF4J；如果有 `System.out.println` → 标"违反规范，待治理"
- **指标**：grep `MeterRegistry`、`@Timed`
- **健康检查**：`HealthIndicator` 实现？

### 4.4 全球化
- grep `Locale`、`ResourceBundle`、`messages*.properties`
- 没有 → `本模块不涉及多语言/多时区处理`

### 4.5 产品资料
列出本模块同步影响的文档：
- `docs/module-architecture.md` 中的本模块段落
- `docs/openapi/*.yaml`（如果是 HTTP API 模块）
- `docs/asyncapi/*.yaml`（如果是 WS/事件模块）
- 模块根 README

---

## Section 5: 安全 Checklist（**逐项搜代码实证**）

最容易翻车的章节。不要默认填"不涉及"——**每行都跑一次 grep**。

| 序号 | 检查项 | grep 关键字 | 实证逻辑 |
|---|---|---|---|
| 5.1 | 认证机制 | `@PreAuthorize`, `Authentication`, `SecurityFilterChain`, `Bearer`, JWT, `OAuth2` | 命中 → 写认证方式 + 类名；纯 lib 模块通常不涉及 |
| 5.2 | 纵向/横向越权 | `@PreAuthorize("hasRole")`, `Subject.getPrincipal`, ownership 校验 | 命中即"是"；无任何资源属主概念则"不涉及" |
| 5.3 | 操作日志 | `audit`, `AuditLog`, `log.info\|warn.*user\|action` | 看是否记录关键操作 |
| 5.4 | SQL 注入 | `executeQuery`, `String.format.*SELECT`, JPQL 拼接 vs `PreparedStatement` / MyBatis `#{}` | 用 `?` / `#{}` → 不涉及风险；存在 `+` 拼接 → 是，且需详写 |
| 5.5 | XSS 注入 | 仅 HTTP 模块需要：是否对用户输入做转义；React/Thymeleaf 自动转义即可 | 纯后端 lib 不涉及 |
| 5.6 | XML 注入 | `DocumentBuilderFactory`, `SAXParserFactory`, XXE 防护 (`setFeature` disable external entity) | 找 XML 解析点 |
| 5.7 | 命令注入 | `ProcessBuilder`, `Runtime.exec` | 本仓 BashTool 必涉及；写白名单/沙箱策略 |
| 5.8 | 输入校验 | `@Valid`, `@NotNull`, `@Size`, JsonSchema validator | 接口入口的校验 |
| 5.9 | 敏感数据 | `password`, `apiKey`, `token`, `Secret`, mask/redact | 是否脱敏日志 |
| 5.10 | 加解密 | `Cipher`, `MessageDigest`, `SecretKey`, BouncyCastle | 列出算法 |
| 5.11 | 文件上传下载 | `MultipartFile`, `Files.copy`, 文件流读写 | 看是否做大小/类型/路径穿越校验 |
| 5.12 | 硬编码 | grep 字符串字面量含 `password=`, `apiKey=`, hostname | 配置应用 `@Value("${...}")` |
| 5.13 | 安全资料 | 是否更新通信矩阵/用户清单 | 默认"否，待补充" |
| 5.14 | 不安全算法/协议 | `MD5`, `SHA1`, `DES`, `SSLv3`, `TLSv1.0`, `Random` (vs SecureRandom) | 命中即"是"，详写整改建议 |
| 5.15 | 文件权限 | `Files.setPosixFilePermissions`, `umask` | 涉及创建文件的模块 |
| 5.16 | 权限最小化 | 是否以普通用户运行；类加载器隔离 | 一般"不涉及" |
| 5.17 | Sudo 提权 | `sudo` 字符串 | 大多"不涉及" |

**每行的"说明"列要指向具体类名**，例如：

```
| 5.7 | 命令注入 | 是 | BashTool 通过 ProcessBuilder 执行；通过沙箱 (HybridBashTool) 隔离，支持 LOCAL/SANDBOX 切换 |
| 5.4 | SQL 注入 | 不涉及 | 本模块无数据库访问 |
```

---

## Section 6: 转测 Checklist

默认全填"否"，让开发者勾选。模板原样输出：

```
| 6.1 | 串讲与反串讲是否完成 | 否 | 待执行 |
| 6.2 | 设计文档是否齐全 | 是 | 本文档即设计文档 v1 |
| 6.3 | CodeChecker 是否清零 | 否 | 跑 `./mvnw -pl modules/X validate` 后填 |
| 6.4 | 代码审视意见是否清零 | 否 | 待 review |
| 6.5 | 接口是否已经归档 | 否 | 待归档 |
| 6.6 | 是否完成开发自测用例输出并且用例和 US 关联 | 否 | 现有 src/test/java 已有 N 个测试类，待与 Story 关联 |
```

`N` 替换为实际 `find src/test/java -name "*Test.java" | wc -l`。

---

## Section 7: 讨论与决策记录

留表头让用户后续填写。可以预填 1 行作为示例：

```
| YYYY-MM-DD | - | - | 设计文档由 codebase-module-design skill 基于代码逆向生成 v1 | - | 由开发者补充关键决策 | 开放 |
```

---

## 各模块惯用语速查（仅供 campusclaw 项目使用）

- `ai` 模块：多 Provider 抽象、Reactor 流式、Provider 枚举
- `tui` 模块：JLine + Lanterna、ANSI 工具、终端组件
- `agent-core` 模块：Agent 门面、AgentLoop、ToolExecutionPipeline、sealed AgentEvent
- `cron` 模块：JobRunr、CronTool（agent 自调度）
- `assistant` 模块：会话通道、MyBatis 持久化
- `coding-agent-cli` 模块：Spring Boot + Picocli、五种执行模式、Skill/Extension 双扩展机制

非本项目时**忽略这一节**，按通用规则推导。
