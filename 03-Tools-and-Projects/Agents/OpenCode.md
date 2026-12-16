---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/anomalyco/opencode"
stars: "233k+"
license: "MIT"
date_added: 2026-12-16
---

# 📦 OpenCode

> **一句话简介**：由 Anomaly（原 SST）团队开源的 **终端原生与跨平台桌面端 AI 编程智能体**，以模型中立（75+ 厂商/本地模型）、**Drizzle/SQLite 关系型持久化会话**、**LSP 实时编译器诊断闭环** 与 **`plan / build` 双代理读写分离** 成为摆脱专有 SaaS 锁定的核心开源底座。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/anomalyco/opencode) |
| **技术栈** | TypeScript / Node.js / Effect-TS / Drizzle ORM + SQLite / LSP / MCP |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[ECC]], [[Context-Mode]], [[Plannotator]], [[Paperclip]], [[Aider]], [[Cline]] |

---

## 🚀 核心特性与亮点

1. **彻底模型中立（75+ Providers）与会话内热切换**：
   - 不绑定任何单一模型厂商，原生接入 Anthropic（Claude）、OpenAI（GPT）、Google（Gemini）、AWS Bedrock、Azure、Groq、OpenRouter 以及本地 Ollama / 自建 OpenAI 兼容端点；
   - 支持在终端 TUI 中通过 `/connect` 配置凭证、`/models` 在不丢失会话历史的前提下随时切换模型（如分析用推理旗舰、编码切高性价比模型）。
2. **`plan` vs `build` Dual-Agent 读写分离架构**：
   - 按 `Tab` 键即可在两大内置角色间瞬时切换：
     - **`plan`（只读探索代理）**：专注代码库测绘、调用链梳理与方案设计，默认拦截文件修改与高危执行命令，可将方案落盘为 `.opencode/plans/*.md`；
     - **`build`（全权执行代理）**：持有完整文件读写、终端命令与测试执行权限，支持直接读取 `plan` 产出的精简蓝图文档干净起步，隔离探索阶段冗长上下文对实现阶段的干扰；
   - 此外支持在对话中通过 `@general` 动态委派子智能体处理大规模检索与多步并行任务。
3. **Effect-TS + Drizzle/SQLite 本地持久化时间线与 Git 级回滚**：
   - 抛弃传统 CLI 内存数组或粗糙扁平文件存储，基于 **Effect-TS** 结构化并发运行时与 **SQLite** 关系表持久化存储 12 种强类型消息块、会话元数据与工具调用状态；
   - 服务端状态架构支持终端断连重连、跨桌面端/移动端协同，以及结合 Git 快照实现精确的 `/undo`、`/redo` 与会话分支回溯，且代码数据全程保留本地。
4. **LSP 实时编译器闭环 + MCP 工具扩展**：
   - 原生挂载各语言 **Language Server Protocol (LSP)**，向模型暴露实时符号定义、调用链与编译诊断；每次修改代码后自动将真实类型错误/语法诊断喂回推理循环实现秒级自愈；同时完整兼容 **MCP（Model Context Protocol）** 生态。
5. **与同类工具对比**：
   - **相比于 [[Aider]]**：`Aider` 轻量敏捷、以 Repo Map 与 Git Commit 自动化著称；`OpenCode` 拥有更完整的 Effect-TS 客户端-服务端架构、SQLite 状态持久化、原生 TUI+桌面端体验以及双向 LSP 诊断集成；
   - **相比于 Claude Code / Cursor**：`OpenCode` 完全开源（MIT）且不受单一厂商账单或端到端云会话约束，并能无缝挂载 [[Context-Mode]]、[[Plannotator]] 与 [[ECC]] 等外部生态插件。

---

## 🛠️ 快速上手与配置

### 1. 多平台安装（CLI / Homebrew / npm）

```bash
# 方式一：npm 跨平台全局安装（macOS / Linux / Windows）
npm i -g @opencode/cli@latest

# 方式二：macOS / Linux Homebrew 安装
brew install anomalyco/tap/opencode-v2

# 方式三：官方脚本安装至 $HOME/.opencode/bin
curl -fsSL https://opencode.ai/v2/install | bash
```

### 2. 项目内启动与常用会话指令

```bash
# 验证版本并进入目标项目启动 TUI
opencode --version
cd your-project && opencode
```

- `/connect`：在 TUI 内绑定云端 API Key 或本地 Ollama / vLLM 端点；
- `/models`：会话进行中随时切换主模型；
- `Tab`：在 `plan`（只读规划）与 `build`（全权编码）代理间快速切换；
- `/undo` / `/redo`：基于本地快照安全回滚或重放编码变更。

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：禁止代码上下文上传专有 SaaS 平台的企业研发团队、需要灵活组合私有本地模型与多云端 API 的开发者、以及重度依赖终端 TUI + IDE/LSP 实时类型校验的 TypeScript/Go/Rust 工程。
- **潜在不足 / 局限性**：虽然原生内置持久化与 LSP 支持，但面对超大型 Monorepo 跑海量构建/单测日志时仍建议叠加 [[Context-Mode]] 防止上下文腐化；跨平台 Windows 原生终端兼容性较 macOS/Linux 仍需留意依赖环境。
- **个人评估结论**：**强烈建议引入作为主/备选开源终端编程底座**——其 Effect-TS + SQLite + LSP + `plan/build` 架构代表了当前开源 Coding Agent 的一线工程水准，详见 [[零供应商锁定与确定性本地编程智能体架构：基于 OpenCode 的 Dual-Agent 读写分离、SQLite 持久化时间线与 LSP 实时诊断闭环实战]]。
