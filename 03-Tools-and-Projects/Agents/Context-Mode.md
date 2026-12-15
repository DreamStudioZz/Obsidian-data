---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/mksglu/context-mode"
stars: "27k+"
license: "ELv2"
date_added: 2026-12-15
---

# 📦 Context-Mode

> **一句话简介**：面向主流终端与 IDE 编程智能体（Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode、Cursor、[[Pi-Agent]]）的本地优先（Local-First）Hook 插件与 MCP 沙箱引擎，通过拦截庞大工具输出、多语言沙箱执行与 SQLite FTS5 按需检索，最高减少 98%–99% 无效上下文占用。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/mksglu/context-mode) |
| **技术栈** | TypeScript / Node.js / SQLite (WAL + FTS5) / MCP (Model Context Protocol) |
| **许可证** | Elastic License v2 (ELv2，个人与一般办公场景永久免费使用) |
| **相关关联** | 关联专题: [[Headroom]], [[Claude-Mem]], [[Superpowers]], [[Plannotator]], [[Pi-Agent]] |

---

## 🚀 核心特性与亮点

1. **`PreToolUse` / `PostToolUse` 双向生命周期拦截**：
   - **`PreToolUse` 前置门禁**：在 `Bash`、`Read`、`WebFetch`、`Grep` 等原生工具执行前同步校验规则与负载大小，例如当单次全量文件读取超过 `16,384` 字节时自动拦截并引导改用分段/检索方式，同时将高噪 Shell 命令重路由至沙箱；
   - **`PostToolUse` 后置落盘**：当工具返回超过阈值（如 `REPLACE_TRIGGER_BYTES > 4,096` 字节）时，将原始大文本截留写入本地库，仅向对话上下文返回精简索引指针，避免单次构建或测试日志直接击穿上下文窗口。
2. **`PolyglotExecutor` 多语言沙箱与安全凭证透传**：
   - 暴露 `ctx_execute`、`ctx_batch_execute`、`ctx_execute_file` 与 `ctx_fetch_and_index` 等专用 MCP 工具，支持在隔离的子进程边界中运行 Node.js、Bun、Python、Go、Rust、Ruby、PHP 等代码；
   - 仅返回最终 `stdout`（超限则自动入库），并支持对 `gh`、`aws`、`gcloud`、`kubectl` 等 CLI 透传环境变量凭证，避免敏感 Token 残留在 Prompt 对话历史中。
3. **每项目 SQLite WAL + FTS5 三级混合模糊检索**：
   - 在 `~/.context-mode/` 按项目维护 WAL 模式 `context.db`，将抓取网页与长日志按 Markdown 标题切分并保持代码块完整；
   - 查询时执行 **Porter 词干 $\rightarrow$ Trigram 子串 $\rightarrow$ Levenshtein 拼写纠错** 三级级联检索，结合 BM25 评分精准抽取命中行周边上下文窗口，同时记录文件变更、Git 操作与决策元数据维持跨压缩会话连续性。
4. **与同类工具对比**：
   - **相比于 [[Headroom]]**：`Headroom` 工作在 HTTP 代理 / SDK 层，侧重对已发出的请求载荷执行 `SmartCrusher`（JSON）/ `CodeCompressor`（AST）/ ONNX 模型压缩；`Context-Mode` 工作在 Agent 客户端 **Hook + MCP 沙箱层**，从源头禁止原始大输出进入对话历史并转为本地 FTS5 检索库，两者可独立使用或正交互补；
   - **相比于 [[Claude-Mem]]**：`Claude-Mem` 聚焦跨会话工程记忆沉淀；`Context-Mode` 聚焦单会话内高频工具输出防爆与本地资料即时索引。

---

## 🛠️ 快速上手与配置

### 1. 全局安装与多 Agent 一键初始化

```bash
# 安装基础 CLI 与 MCP 服务
npm install -g context-mode

# 为指定的编程智能体自动配置 Hook 与 MCP（如 codex / gemini / opencode 等）
context-mode setup --agents codex

# 自检 Hook 绑定与本地 SQLite FTS5 运行时健康状态
context-mode doctor
```

### 2. 在 Claude Code 中通过插件市场安装

```bash
# 添加插件市场并安装 context-mode
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode

# 在会话内使用内置诊断命令验证
# /ctx-doctor
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：运行大型单体仓库测试套件、频繁排查千行级构建/CI 报错日志、需要让编程 Agent 批量抓取官方技术文档而不希望会话迅速触发 Context Compaction（上下文压缩失真）的团队。
- **潜在不足 / 局限性**：许可证为 **ELv2**（Source-Available，非 OSI 传统开源协议），若拟将其二次封装作为托管 SaaS 商业产品对外售卖需核对 ELv2 限制；此外，启用仓库级或本地 Hook 需注意供应链安全边界（参见 [[2026-12-15-AI-Digest]] 中对 `.claude/` / `.gemini/` Hook 投毒的预警）。
- **个人评估结论**：**建议立即评估试用**——无外部模型依赖、纯本地 SQLite FTS5 零遥测实现最高 98%–99% 的冗余上下文削减，是当前终端编码智能体最实用的工程提效插件之一，详见 [[编程智能体上下文隔离与本地按需检索架构：基于 Context-Mode 的 Hook 拦截、多语言沙箱与 SQLite FTS5 实战]]。
