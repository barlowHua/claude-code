# Claude Code 架构与验证体系学习笔记（中文版）

> 本文档基于当前仓库的 `README.md` 与 `src/` 源码快照整理，重点面向：
>
> 1. 学习 Claude Code 的整体架构
> 2. 理解技能（skills）是如何装配和执行的
> 3. 理解代码变更后的测试、验证、回归机制
> 4. 为后续自定义测试 skill / verifier skill 提供参考

## 1. 文档定位

这个仓库不是一个常规意义上的“完整应用仓库”，而是一个 `Claude Code` 的源码快照镜像。

- 从 `README.md` 可以确认，它是一个公开暴露后的源码镜像，主要用于安全研究、架构分析与学习。
- 当前顶层只保留了 `README.md` 与 `src/`，没有看到与这份快照严格对应的 `package.json`、CI 配置、测试目录或完整构建脚本。
- 因此：
  - 可以清晰研究“系统是怎么设计的”
  - 也可以研究“它如何抽象技能、工具、Hook、验证器”
  - 但不能把这份仓库直接等同于一个可完整构建、完整跑测试的官方工程

本文档会尽量区分：

- `源码里真实存在的机制`
- `README 中的高层说明`
- `适合你后续复用到自定义测试 skill 的设计点`

## 2. 项目定位

按当前代码来看，Claude Code 更像是一个“终端交互式 Agent 平台”，而不是传统的前后端 Web 系统。

核心技术形态：

- Runtime: Bun
- Language: TypeScript
- UI: React + Ink
- Model loop: LLM + tool calling + streaming
- 能力扩展: tools / skills / plugins / MCP / hooks / agents

你可以把它理解成下面四层：

1. 终端交互层：负责 REPL、Ink UI、状态展示、消息流
2. Agent 执行层：负责 system prompt、query loop、tool execution、hook orchestration
3. 能力扩展层：负责 tools、skills、plugins、MCP、内置 agents
4. 验证与回归层：负责 hooks、verify skill、verification agent、project verifier skills

## 3. 总体架构图

```mermaid
flowchart TD
  A["main.tsx<br/>启动装配入口"] --> B["setup.ts<br/>cwd / hooks / worktree / env 初始化"]
  A --> C["commands.ts<br/>命令 / 技能 / 插件 聚合"]
  A --> D["tools.ts<br/>工具注册中心"]
  A --> E["screens/REPL.tsx<br/>Ink 终端 UI"]
  A --> F["QueryEngine.ts<br/>headless / SDK 初始化"]

  E --> G["query.ts<br/>主查询循环"]
  F --> G

  C --> C1["bundled skills"]
  C --> C2["文件型 skills<br/>.claude/skills / ~/.claude/skills"]
  C --> C3["plugin skills"]
  C --> C4["dynamic / conditional skills"]
  C --> C5["builtin commands"]

  G --> H["services/tools/toolOrchestration.ts<br/>工具并发 / 串行调度"]
  H --> I["tools/*<br/>Bash / Read / Edit / Write / Agent / Skill / MCP / ..."]

  G --> J["utils/hooks.ts<br/>Hook 执行与聚合"]
  G --> K["services/api/client.ts<br/>模型 API 客户端"]
  G --> L["services/mcp/*<br/>MCP 连接 / 资源 / 工具"]

  E --> M["state/AppStateStore.ts<br/>会话与 UI 状态"]
  
```

## 4. 启动链路

启动路径的主入口是 `src/main.tsx`。

它做的事情可以概括成：

1. 尽早启动预取
2. 初始化工具、技能、插件
3. 执行 `setup()`
4. 加载命令、agent 定义、MCP、上下文
5. 进入 REPL 或 headless/SDK 模式

### 启动链路图

```mermaid
sequenceDiagram
  participant U as User
  participant M as main.tsx
  participant S as setup.ts
  participant C as commands.ts
  participant T as tools.ts
  participant Q as QueryEngine/query.ts
  participant R as REPL.tsx

  U->>M: 启动 claude code
  M->>M: 启动预取（MDM / keychain / auth / MCP）
  M->>T: 注册并筛选 tools
  M->>M: 注册 bundled skills / builtin plugins
  M->>S: setup(cwd, permissions, worktree, ...)
  S->>S: 捕获 hooks 配置快照
  S->>S: 初始化 FileChanged watcher
  M->>C: 聚合 commands / skills / plugins
  M->>Q: 构造执行上下文
  alt interactive
    M->>R: 启动 Ink REPL
    R->>Q: 发起 query loop
  else headless / sdk
    M->>Q: 直接执行 query
  end
```

### 关键模块

| 模块 | 作用 |
| --- | --- |
| `src/main.tsx` | 总启动入口，负责预取、注册、setup、模式分流 |
| `src/setup.ts` | 运行前环境准备，尤其是 hooks/watchers/worktree |
| `src/tools.ts` | 所有基础工具的注册表 |
| `src/commands.ts` | 所有命令与技能的聚合入口 |
| `src/QueryEngine.ts` | SDK/headless 路径的高层执行器 |
| `src/query.ts` | 真正的 query loop、tool loop、hook loop |
| `src/screens/REPL.tsx` | 交互式终端 UI |

## 5. 命令、工具、技能三者关系

这套系统里最容易混淆的是：

- command
- tool
- skill

可以用一句话区分：

- `tool` 是“模型直接调用的能力单元”
- `command` 是“用户输入 `/xxx` 后触发的命令单元”
- `skill` 本质上是“被包装成 prompt command 的可复用工作流”

### 关系图

```mermaid
flowchart LR
  U["用户输入 /skill-name"] --> C["commands.ts"]
  C --> S["SkillTool"]
  S --> P["把 SKILL.md / bundled skill 展开为 prompt"]
  P --> Q["query.ts 主循环"]
  Q --> T["tools/*"]

  M["模型发起工具调用"] --> T
  T --> R["tool result"]
  R --> Q
```

### 5.1 Tool System

工具是系统的能力原子。

在 `src/tools.ts` 里统一注册，主要包括：

- 文件类：`Read / Edit / Write / NotebookEdit`
- Shell 类：`Bash / PowerShell`
- 搜索类：`Glob / Grep / WebFetch / WebSearch`
- Agent 类：`Agent / SendMessage / Team tools`
- 流程类：`EnterPlanMode / ExitPlanMode / Task tools / TodoWrite`
- 集成类：`MCP / LSP / Workflow`

工具执行时并不是一股脑并发：

- 只读型、可并发型会批量并发
- 写操作和非安全并发操作会串行执行

这点对后续你设计测试 skill 很重要：

- 真正的验证步骤如果只读，天然适合并发
- 会修改环境或状态的验证步骤，应该慎重串行化

### 5.2 Command System

`commands.ts` 负责把多个来源的 command 聚合起来：

- built-in commands
- bundled skills
- builtin plugin skills
- skill directories
- plugin commands / plugin skills
- workflow commands
- dynamic skills

所以用户看到的 `/xxx`，最终是一个统一命令池，而不是多个子系统各自维护自己的入口。

### 5.3 Skill System

技能系统是本文最值得学习的部分，因为它最接近你后续要自定义的测试 skill。

技能来源分 5 类：

1. Bundled skills
2. 项目级 skills：`.claude/skills/<name>/SKILL.md`
3. 用户级 skills：`~/.claude/skills/<name>/SKILL.md`
4. Plugin skills
5. MCP skills

### 技能解析流程

```mermaid
flowchart TD
  A["loadSkillsDir.ts"] --> B["读取 SKILL.md 或 legacy commands"]
  B --> C["解析 frontmatter"]
  C --> D["生成 Command 对象"]
  D --> E["commands.ts 聚合"]
  E --> F["getSlashCommandToolSkills()"]
  F --> G["SkillTool 暴露给模型 / 用户"]
```

### skill frontmatter 能做什么

从源码看，一个 skill 至少可以控制这些内容：

- `name`
- `description`
- `when_to_use`
- `allowed-tools`
- `arguments`
- `argument-hint`
- `model`
- `disable-model-invocation`
- `hooks`
- `context: fork`
- `agent`
- `effort`
- `shell`
- `paths`

这意味着 skill 并不只是“长提示词”，它更像是：

- prompt 模板
- 工具白名单容器
- 条件激活规则
- 会话级 Hook 注册入口

这对自定义测试 skill 很关键，因为你完全可以把验证策略、允许工具、触发范围、执行上下文一起封装进去。

## 6. 技能体系细化

### 6.1 Bundled skills

Bundled skills 是系统自带技能，在启动时通过代码注册。

当前仓库里能直接看到的 bundled skills 包括：

- `verify`
- `updateConfig`
- `batch`
- `simplify`
- `remember`
- `stuck`
- `debug`
- `keybindings`
- `skillify`
- `claudeInChrome`
- 部分 feature flag 控制下的扩展技能

其中最值得你重点研究的是：

- `verify`
- `updateConfig`
- `batch`

原因如下：

- `verify`：代表“按需验证工作流”
- `updateConfig`：代表“自动回归 Hook 工作流”
- `batch`：代表“大规模修改后如何规定 worker 做单测 + e2e 验证”

### 6.2 文件型 skills

项目和用户自己的技能目录都遵循：

```text
.claude/skills/<skill-name>/SKILL.md
~/.claude/skills/<skill-name>/SKILL.md
```

系统会自动遍历、解析并去重。

### 6.3 dynamic / conditional skills

这一点是 Claude Code skill 体系非常有辨识度的设计：

- 可以通过 `paths` frontmatter 让 skill 只在特定文件路径触发
- 当用户或模型触达更深层目录时，系统还能动态发现新的 `.claude/skills`

这意味着：

- 技能不一定全局生效
- 技能可以跟代码目录结构自然绑定

如果你未来做测试 skill，很适合用这个机制做“按子系统自动发现”的 verifier：

- `frontend/verifier-ui`
- `backend/verifier-api`
- `cli/verifier-cli`

## 7. 查询执行与工具调度

`src/query.ts` 是整个系统最核心的运行循环。

职责包括：

- 组装消息上下文
- 发起模型采样
- 接收 streaming output
- 提取 tool calls
- 调度 tools
- 汇总 tool results
- 执行 hooks
- 判断是否继续下一轮 agentic turn

### query loop 视角

```mermaid
flowchart TD
  A["用户输入 / 上下文"] --> B["构造 system prompt + attachments"]
  B --> C["调用模型"]
  C --> D{"是否产出 tool_use"}
  D -- 否 --> E["输出 assistant 消息"]
  D -- 是 --> F["提取 tool_use blocks"]
  F --> G["toolOrchestration.ts"]
  G --> H["执行 tools"]
  H --> I["生成 tool_result"]
  I --> J["执行 hooks / summaries / budgets"]
  J --> C
```

### 工具调度策略

`toolOrchestration.ts` 的关键设计不是“有没有并发”，而是“按安全性和只读性分组并发”：

- 并发安全、只读型：批量并发
- 非并发安全、写型：逐个串行

这对测试与验证尤其有意义：

- `Read / Grep / WebFetch / curl` 这类可并发
- `Edit / Write / 启停服务 / 会修改系统状态的脚本` 适合串行或显式编排

## 8. 验证、测试、回归是怎么做的

这套工程并不是把“回归”压缩成一个单一的 `npm test`，而是分层设计。

### 8.1 验证体系总图

```mermaid
flowchart TD
  A["代码修改发生"] --> B["基础自检<br/>build / test / typecheck"]
  A --> C["PostToolUse Hook<br/>自动 format / test"]
  A --> D["/verify 技能<br/>按需验证"]
  A --> E["verification agent<br/>独立对抗式验证"]
  A --> F["project verifier skills<br/>/init-verifiers 生成"]

  B --> G["验证结果汇总"]
  C --> G
  D --> G
  E --> G
  F --> G

  G --> H["PASS / FAIL / PARTIAL"]
```

### 8.2 第一层：基础自检要求

系统 prompt 明确要求：

- 完成前必须真实验证
- 测了就如实报告
- 没测也必须如实报告
- 不能把失败说成成功

所以从系统约束上，Claude Code 已经把“验证是默认收尾动作”写进了 agent contract。

### 8.3 第二层：Hook 驱动的自动回归

`setup.ts` 启动时会：

1. 捕获 hooks 配置快照
2. 初始化 `FileChanged` watcher

之后 `fileChangedWatcher.ts` 用 `chokidar` 监听变化，触发：

- `executeFileChangedHooks()`
- `executeCwdChangedHooks()`

这是“自动回归”的真正入口。

也就是说，代码改动后自动跑 formatter / tests / env sync，并不是额外魔法，而是标准 Hook 机制在工作。

### 8.4 第三层：`/update-config` 让自动回归显式化

`updateConfig` skill 其实就是“把自动化行为写成 settings.json hooks”。

它里面已经把一个典型需求直接写成范式：

- “改完代码后自动跑测试”
- 通过 `PostToolUse + Write|Edit` 实现

而且它不仅告诉你怎么写 Hook，还规定了 Hook 自己怎么验证：

1. 先 pipe-test 原始命令
2. 再写入 settings.json
3. 再用 `jq -e` 校验结构
4. 最后做 live proof，证明 hook 真触发了

这套思路非常适合你以后做“自动测试 Hook”：

- 先验证命令自身可用
- 再验证配置正确
- 最后验证事件触发成功

### 8.5 第四层：`/verify` 技能

`/verify` 是 bundled skill，定位是“按需验证一个代码变更是否真的生效”。

它适合：

- 你主动触发一次验证
- 不想把验证放成每次编辑后都自动跑
- 希望把验证流程作为工作流而不是低层事件 Hook

对你后续做自定义测试 skill 来说，这层最值得借鉴的是：

- skill 比 hook 更适合复杂验证
- skill 比 hook 更适合长链路、多步骤、要解释结果的验证

### 8.6 第五层：verification agent

这是整套设计里最“硬核”的一层。

verification agent 的定位不是“帮实现者复读测试结果”，而是：

- 专门找问题
- 尝试破坏 happy path
- 独立复验
- 必须给出有命令和输出证据的结论

它的几个关键设计点很值得学习：

1. 明确禁止修改项目文件
2. 必须跑 build / test / lint / typecheck
3. 不能只读代码就判 PASS
4. 要求做 adversarial probes
5. 输出必须有 `Command run` / `Output observed`
6. 结尾必须给出 `VERDICT: PASS|FAIL|PARTIAL`

这说明在 Claude Code 的设计里：

- “测试”不等于“验证”
- “实现者自测通过”不等于“系统可被判定为完成”

### 8.7 第六层：project verifier skills

`/init-verifiers` 会帮项目自动生成 verifier skill。

这个命令非常适合你参考，因为它把验证分成三类：

- Web verifier
- CLI verifier
- API verifier

而且它明确说：

- 不要为 unit test / typecheck 生成 verifier
- verifier 主要做功能验证
- Web 用 Playwright / browser MCP
- CLI 用 tmux / asciinema
- API 用 curl / httpie

这基本就是你后续设计测试 skill 的最佳模板来源。

## 9. 前端、后端、CLI 的验证策略

这个仓库本身不是一个“前端应用 + 后端服务”的业务项目，但它在 verifier 体系里已经定义了三类标准验证策略。

### 9.1 前端 / UI 改动

推荐路径：

1. 启 dev server
2. 用浏览器自动化工具验证
3. 点击真实流程
4. 截图、读 console、检查子资源
5. 再跑前端测试

适合的工具：

- Playwright
- Claude in Chrome
- Chrome DevTools MCP

适合的 skill 形态：

- `verifier-playwright`
- `verifier-frontend-playwright`

### 9.2 后端 / API 改动

推荐路径：

1. 启服务
2. 真打接口
3. 校验返回结构，不只看 HTTP 状态
4. 测错误路径
5. 测边界值、幂等性、并发

适合的工具：

- `curl`
- `http`
- 必要时配合 shell 启动 dev server

适合的 skill 形态：

- `verifier-api`
- `verifier-backend-api`

### 9.3 CLI / 脚本改动

推荐路径：

1. 真执行命令
2. 校验 stdout / stderr / exit code
3. 测空输入、非法输入、边界输入
4. 检查 `--help` 和 usage

适合的工具：

- tmux
- asciinema
- Bash

适合的 skill 形态：

- `verifier-cli`

## 10. 对你最有价值的学习路径

如果你的目标是“后续自己定义测试 skill”，建议按下面的顺序看代码。

### 第一组：先看系统入口

- `src/main.tsx`
- `src/setup.ts`
- `src/commands.ts`
- `src/tools.ts`
- `src/query.ts`

目标：

- 先搞清楚 skill / tool / hook 分别在什么阶段介入

### 第二组：再看 skill 是怎么被装配成 command 的

- `src/skills/loadSkillsDir.ts`
- `src/skills/bundled/index.ts`
- `src/skills/bundledSkills.ts`
- `src/tools/SkillTool/*`

目标：

- 理解一个 `SKILL.md` 如何变成系统可调用能力

### 第三组：重点看验证体系

- `src/skills/bundled/verify.ts`
- `src/skills/bundled/updateConfig.ts`
- `src/commands/init-verifiers.ts`
- `src/tools/AgentTool/built-in/verificationAgent.ts`
- `src/utils/hooks.ts`
- `src/utils/hooks/fileChangedWatcher.ts`

目标：

- 学会区分：
  - 什么时候做 skill
  - 什么时候做 hook
  - 什么时候做 verifier agent

## 11. 自定义测试 skill 的设计建议

这是本文最偏实操的部分。

### 11.1 先决定你要的是 skill、hook，还是 verifier

#### 适合做 skill

当你的验证流程：

- 不是每次编辑都要执行
- 步骤比较多
- 需要解释结果
- 需要针对不同模块传参数

例如：

- `/verify-api users`
- `/verify-ui checkout`
- `/verify-release`

#### 适合做 hook

当你的动作：

- 确定性强
- 执行时间短
- 每次触发都合理
- 不需要复杂推理

例如：

- Edit/Write 后自动 format
- Edit/Write 后自动跑一个快速单测
- Bash 前自动记录命令

#### 适合做 verifier skill / verification agent

当你要的是：

- 独立复验
- 对抗式验证
- 有明确 PASS/FAIL/PARTIAL 结论
- 不希望实现者同时也是裁判

### 11.2 推荐的自定义 skill 分层

建议不要只写一个大而全的 `/verify`，而是按项目域拆开：

- `.claude/skills/verifier-api/SKILL.md`
- `.claude/skills/verifier-web/SKILL.md`
- `.claude/skills/verifier-cli/SKILL.md`

如果是多模块项目，可以继续细分：

- `.claude/skills/verifier-frontend-playwright/SKILL.md`
- `.claude/skills/verifier-backend-api/SKILL.md`

### 11.3 推荐的 frontmatter 模板

```markdown
---
name: verifier-api
description: 验证 API 改动是否真实生效，并检查主要回归风险
allowed-tools:
  - Bash(curl:*)
  - Bash(npm:*)
  - Read
  - Glob
  - Grep
---
```

如果是 Web：

```markdown
---
name: verifier-web
description: 启动前端并用浏览器自动化验证关键页面与交互
allowed-tools:
  - Bash(npm:*)
  - Read
  - Glob
  - Grep
  - mcp__playwright__*
---
```

### 11.4 推荐的 skill 内容结构

```markdown
# Verifier API

你是验证执行器，不是实现者。你的目标是证明改动真实可用。

## Setup
- 如何启动服务
- ready signal 是什么
- base URL 是什么

## Checks
1. Happy path
2. Error path
3. Boundary values
4. Idempotency / regression spot-check

## Reporting
每个检查必须包含：
- Command run
- Output observed
- Result: PASS / FAIL

## Cleanup
- 停止服务
- 清理临时文件
```

### 11.5 建议加入的验证维度

不要只验证 happy path。

推荐至少覆盖一类对抗性检查：

- Boundary values
- Error path
- Idempotency
- Concurrency
- Missing resource / orphan operation

这正是 verification agent 的设计理念，也是最值得复用的部分。

## 12. 推荐的学习地图

### 从“理解架构”角度

1. `README.md`
2. `src/main.tsx`
3. `src/commands.ts`
4. `src/tools.ts`
5. `src/query.ts`
6. `src/screens/REPL.tsx`

### 从“理解技能”角度

1. `src/skills/loadSkillsDir.ts`
2. `src/skills/bundled/index.ts`
3. `src/skills/bundled/verify.ts`
4. `src/tools/SkillTool/*`

### 从“理解验证系统”角度

1. `src/skills/bundled/updateConfig.ts`
2. `src/utils/hooks.ts`
3. `src/utils/hooks/fileChangedWatcher.ts`
4. `src/commands/init-verifiers.ts`
5. `src/tools/AgentTool/built-in/verificationAgent.ts`

## 13. 总结

如果只抓住一句话来理解这份源码，建议记住下面这句：

> Claude Code 不是“一个会改代码的 CLI”，而是“一个以 query loop 为核心、以 tool/skill/hook/agent 为扩展面、以验证为强约束的终端 Agent 平台”。

对你后续自定义测试 skill 最有参考价值的，不是某个单独文件，而是这三条组合思路：

1. `Skill` 负责封装长流程验证
2. `Hook` 负责自动化、事件驱动的快速回归
3. `Verification agent / verifier skill` 负责独立裁决与证据化输出

如果后续你要在这个项目里继续补文档，建议下一步新增：

- `docs/skills-design.zh-CN.md`
- `docs/verifier-skill-templates.zh-CN.md`

分别沉淀：

- skill 设计规范
- API / Web / CLI verifier 模板

