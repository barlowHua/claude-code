# 第三方依赖梳理

## 说明

这份仓库没有原始 `package.json`，当前清单是基于 `src/` 代码快照重建出来的研究版依赖说明，不是官方发布时的原始清单。

我采用了下面这套方式做重建：

1. 扫描 `src/` 下 `import / export from / dynamic import / require` 的第三方模块引用
2. 去掉相对路径、本地 `src/*` 路径、Node 内建模块、`bun:*` 导入
3. 对候选依赖做人工复核，排除明显的注释示例和本地 vendored 代码
4. 用 npm registry 校验依赖是否公开可获取
5. 生成一个可以被 `yarn` 管理的 `package.json`

## 结论

### 1. 这个项目不是 LangChain 风格框架项目

从依赖看，这个项目没有直接依赖 `langchain`、`langgraph`、`llamaindex` 一类上层 Agent 框架。它更像是：

- 官方/基础 SDK
- React 终端 UI
- MCP / LSP / WebSocket / Cloud SDK
- 大量文件、文本、渲染、权限、监控等基础库
- 上层 agent loop、tool orchestration、skills、hooks、verification 由项目自己实现

### 2. `Ink` 在这份快照里更像 vendored 实现

README 写的是 `React + Ink`，但当前快照里终端渲染主体实际落在本地的 [`src/ink`](</Users/huayafei/IdeaProjects/claude-code/src/ink>) 目录。  
因此重建的 `package.json` 没有把 `ink` 放进正式依赖，而是记录到 `package.json` 的 `x-researchNotes.vendoredDependencies` 中。

### 3. 有一组内部包无法公开安装

代码里确实引用了下面这些内部包：

- `@ant/claude-for-chrome-mcp`
- `@ant/computer-use-input`
- `@ant/computer-use-mcp`
- `@ant/computer-use-swift`

这些包在公开 npm registry 不可获取，所以没有放进 `dependencies`，而是记录在 `package.json` 的 `x-researchNotes.unresolvedInternalPackages` 中。

### 4. 有一组“已识别但未纳入安装”的公开包

目前还有一个特殊包：

- `@anthropic-ai/claude-agent-sdk`

这个包在公开 npm registry 可见，但其平台子包发布结构会让 `yarn@1` 进入交互式版本选择，导致自动化安装卡住。  
当前源码里它只被 `src/cli/print.ts` 当作一次 `type import` 使用，所以暂时没有放进 `dependencies`，而是记录在 `package.json` 的 `x-researchNotes.omittedInstallPackages` 中。

### 5. 有一组原生模块更适合放 `optionalDependencies`

这些包都是真实被代码引用的原生依赖，但它们更容易受平台、预编译二进制、运行时环境影响：

- `audio-capture-napi`
- `color-diff-napi`
- `image-processor-napi`
- `modifiers-napi`
- `url-handler-napi`

为了让 `yarn install` 尽量可落地，它们被放在 `optionalDependencies`。

## 依赖分组

### Agent / API / MCP / Sandbox

- `@anthropic-ai/sdk`
- `@anthropic-ai/bedrock-sdk`
- `@anthropic-ai/foundry-sdk`
- `@anthropic-ai/vertex-sdk`
- `@anthropic-ai/mcpb`
- `@anthropic-ai/sandbox-runtime`
- `@modelcontextprotocol/sdk`

### Cloud / Auth / Identity

- `@aws-sdk/client-bedrock`
- `@aws-sdk/client-bedrock-runtime`
- `@aws-sdk/credential-provider-node`
- `@aws-sdk/credential-providers`
- `@azure/identity`
- `google-auth-library`
- `@smithy/core`
- `@smithy/node-http-handler`

### 终端 UI / 渲染 / 文本呈现

- `react`
- `react-reconciler`
- `chalk`
- `figures`
- `cli-boxes`
- `cli-highlight`
- `code-excerpt`
- `qrcode`
- `highlight.js`
- `supports-hyperlinks`
- `wrap-ansi`
- `indent-string`
- `emoji-regex`
- `get-east-asian-width`
- `bidi-js`

### 配置 / 验证 / 数据结构

- `zod`
- `ajv`
- `yaml`
- `jsonc-parser`
- `type-fest`
- `lodash-es`
- `lru-cache`

### 文件 / Diff / 搜索 / Markdown / 内容处理

- `chokidar`
- `ignore`
- `picomatch`
- `diff`
- `marked`
- `turndown`
- `xss`
- `fflate`
- `plist`
- `proper-lockfile`
- `cacache`
- `fuse.js`
- `semver`

### 网络 / 进程 / 通信

- `axios`
- `undici`
- `ws`
- `execa`
- `tree-kill`
- `shell-quote`
- `https-proxy-agent`
- `signal-exit`

### 交互 / 辅助工具

- `commander`
- `@commander-js/extra-typings`
- `usehooks-ts`
- `p-map`
- `env-paths`
- `strip-ansi`
- `stack-utils`
- `auto-bind`
- `asciichart`
- `@alcalzone/ansi-tokenize`

### 原生与图像相关

- `sharp`
- `audio-capture-napi`
- `color-diff-napi`
- `image-processor-napi`
- `modifiers-napi`
- `url-handler-napi`

### 观测与特性开关

- `@growthbook/growthbook`
- `@opentelemetry/api`
- `@opentelemetry/api-logs`
- `@opentelemetry/core`
- `@opentelemetry/exporter-logs-otlp-http`
- `@opentelemetry/exporter-trace-otlp-http`
- `@opentelemetry/resources`
- `@opentelemetry/sdk-logs`
- `@opentelemetry/sdk-metrics`
- `@opentelemetry/sdk-trace-base`
- `@opentelemetry/semantic-conventions`

## `package.json` 的处理策略

重建后的 [`package.json`](</Users/huayafei/IdeaProjects/claude-code/package.json>) 采用下面的约束：

- `dependencies`
  - 放公开可安装、且从源码里能确认被直接引用的依赖
- `optionalDependencies`
  - 放原生 `.napi` 类依赖，尽量避免平台差异导致整个安装失败
- `devDependencies`
  - 只放基础的 TypeScript 与类型支持
- `packageManager`
  - 固定为 `yarn@1.22.22`

版本策略没有强行猜“官方原始版本”，大部分包采用 `latest` 标签，让 `yarn.lock` 记录当前解析出来的精确版本。  
只有 `undici` 被显式钉到了 `7.16.0`，原因是 `undici@latest` 对本机 `Node 22.15.1` 的 engine 要求更高，会阻塞 `yarn install`。  
这更适合研究场景：先让依赖图能被恢复和管理，再根据实际运行错误逐步向更精确的历史版本收敛。

## 当前已知限制

1. 这份清单是“源码可见依赖重建”，不是官方发布清单。
2. 缺失 `@ant/*` 内部包后，`computer use`、`claude in chrome` 相关能力无法完整恢复。
3. 该项目是 Bun 风格源码快照，不代表只靠 `yarn install` 就能立刻完整运行。
4. 如果后续要继续做“尽量可运行”的恢复，下一步更合理的是继续补：
   - `tsconfig.json`
   - 启动脚本
   - Bun / Node 兼容层说明
   - 缺失内部依赖的 mock 或 shim
