# codebase-module-design

一个 Claude Code Skill —— **基于现有源码反向生成 Story/AR 风格的模块实现设计文档**。

输入是"哪个模块"，输出是 `docs/designs/<module-name>.md`，章节内容来自对源码、构建文件、依赖图、关键类、配置的静态分析，而不是用户访谈。

## 与 story-ar-design 的区别

| | story-ar-design | codebase-module-design |
|---|---|---|
| 起点 | 待开发的 Story / 需求描述 | 已存在的模块代码 |
| 信息来源 | 与用户对话收集 | 扫描 `pom.xml` / `build.gradle` / `src` / `application.yml` 等 |
| 适用阶段 | 编码前 | 编码后补设计 / 归档 / 对外交付 |

## 适用场景

- 给一个 Maven / Gradle 多模块仓库补齐 AR 设计文档
- 单个模块要沉淀技术资产、归档、交付
- 用户说"为 `modules/agent-core` 出设计文档"、"分模块生成设计文档"、"反向写设计"

## 不适用

- 起点是需求 / Story → 用 `story-ar-design`
- 只要架构 / 依赖概览，不需要 AR 七章 → 直接读 `docs/module-architecture.md` 之类
- 单文件、单类说明 → 写 Javadoc 就够了

## 安装

把整个目录放到 Claude Code 的 skills 目录下：

```bash
git clone https://github.com/superheromeZzh/codebase-module-design.git \
  ~/.claude/skills/codebase-module-design
```

Claude Code 启动后会自动识别。

## 使用

在 Claude Code 里直接用自然语言触发：

```
为 modules/agent-core 出一份设计文档
```

或显式调用：

```
/codebase-module-design modules/agent-core
```

批量模式：

```
给这个仓库每个模块都写一份 AR 设计文档，输出到 docs/designs/
```

批量场景下 skill 会**逐模块串行处理**，避免一轮上下文塞多个模块导致章节内容互相窜味。

## 目录结构

```
codebase-module-design/
├── SKILL.md                              # Skill 主入口，含触发条件与工作流
├── README.md                             # 本文件
├── references/
│   ├── template.md                       # AR 七章模板（输出目标格式）
│   └── code-to-section-mapping.md        # 每个章节该从代码哪里取信息
└── evals/
    └── evals.json                        # Skill 触发评测样例
```

`code-to-section-mapping.md` 是本 skill 的核心知识 —— 比 AR 模板本身更重要。

## 核心原则

- **别造背景**：1.1 需求来源、1.2 业务价值从代码推不出来就写"待开发者补充"，不要写"为了提升用户体验"这种万能占位
- **优先复用**：已有 `*-design.md` 或 README 详细段落，复用原文，不要重写
- **章节"不涉及"要给原因**：`本模块不涉及 GUI（纯后端 lib）` > `不涉及`
- **Mermaid 图与正文对齐**：2.1、3.2、3.6 必出图，图里出现的类名 / 模块名必须和同一章节正文表格里的名字逐字一致
- **5. 安全 Checklist 逐项实证**：不要默认填"不涉及"，每一行都要 grep 代码后再下结论

## 输出示例（节选）

```markdown
## 2.1 Story 上下文

\`\`\`mermaid
flowchart LR
    ai[campusclaw-ai]
    tui[campusclaw-tui]
    core[campusclaw-agent-core]
    cron[campusclaw-cron]
    ai --> core
    core --> cron
\`\`\`

## 3.6 代码设计

| 包 | 关键类 | 职责 |
|---|---|---|
| `agent.core` | `Agent` | Agent 主循环入口 |
| `agent.core` | `AgentLoop` | 单步推理执行器 |
| `agent.tool` | `AgentTool` | LLM 工具抽象 |
```

## 反馈与贡献

Issue / PR 欢迎。改 Skill 的核心 prompt 在 `SKILL.md`，改章节抽取规则在 `references/code-to-section-mapping.md`。

## License

MIT
