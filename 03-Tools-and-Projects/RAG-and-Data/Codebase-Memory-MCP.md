---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "RAG-and-Data"
github: "https://github.com/DeusData/codebase-memory-mcp"
stars: "45k+"
license: "MIT"
date_added: 2026-12-22
---

# 📦 Codebase-Memory-MCP

> **一句话简介**：基于纯 C 静态二进制与 Tree-sitter 构建的本地**代码知识图谱 MCP 引擎**，支持 158 种编程语言与 SQLite 图存储，以亚毫秒级结构查询取代盲目全仓 `grep`，为编程智能体削减高达 99% 的上下文探索 Token 消耗。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/DeusData/codebase-memory-mcp) |
| **技术栈** | C (Zero-dependency Static Binary) / Tree-sitter / SQLite / Hybrid LSP / MCP / CBM Lens UI |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Graphify]], [[Context-Mode]], [[Aider]], [[Claude-Code-Best-Practice]], [[OpenCode]] |

---

## 🚀 核心特性与亮点

1. **零运行时依赖的极限速度**：
   - 核心采用纯 C 编译为单文件静态二进制，**无需 Docker、无需宿主机 Python/Node 运行时、无需任何云端 API Key**，100% 本地离线运行；
   - 常规仓库可在毫秒级完成索引，面对 2,800 万行代码（~7.5 万文件）的 Linux 内核全仓亦可在约 3 分钟内完成图谱构建，日常图谱查询响应 **< 1ms**。
2. **158 种语言全覆盖 + 混合 LSP 类型解析**：
   - 利用 Tree-sitter 对 158 种编程语言的 AST 进行结构化提取，自动构建函数、类、模块与跨文件依赖边，并在核心语言族叠加 LSP 类型解析以提升多态与跨包调用准确率；
   - 实测在大型代码库探索任务中相比传统“全文件读取 + `grep` 迭代”模式可降低高达 **99%** 的 Token 消耗。
3. **14+ 生产级图谱 MCP 工具与 3D 可视化**：
   - 暴露 `search_graph`、`query_graph`、`trace_call_path`（调用链追踪）、`impact_analysis`（变更影响面分析）、语义向量检索、死代码检测与架构决策记录（ADR）管理等 MCP 工具；
   - 内置可选本地 Web 图谱浏览器 *CBM Lens*，支持研发人员直观审视模块耦合拓扑。
4. **与同类工具对比**：
   - **相比于 [[Graphify]]**：`Graphify` 侧重代码与文档多模态知识图谱及社群摘要报告；`Codebase-Memory-MCP` 聚焦**纯 C 极速静态索引、158 语言覆盖与亚毫秒级结构化 MCP 工具响应**，更适合高频日常编码交互；
   - **相比于 [[Context-Mode]]**：`Context-Mode` 通过 Hook 拦截终端/工具长输出并存入 FTS5 沙箱降噪；两者可完美互补——前者负责静态代码结构精准导航，后者负责动态执行日志压缩。

---

## 🛠️ 快速上手与配置

```bash
# 方式 1：Claude Code 一键挂载（推荐）
claude mcp add codebase-memory -- npx -y codebase-memory-mcp
```

```json
// 方式 2：通用 MCP 客户端配置（mcp.json / claude_desktop_config.json / Cursor）
{
  "mcpServers": {
    "codebase-memory": {
      "command": "npx",
      "args": ["-y", "codebase-memory-mcp"]
    }
  }
}
```

```bash
# 方式 3：macOS / Linux 原生二进制安装脚本
curl -fsSL https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.sh | bash
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：10 万行以上中大型 Monorepo、跨微服务依赖排查、安全重构前的调用链影响面评估，以及对 API Token 预算敏感的 [[Claude-Code-Best-Practice|Claude Code]] / [[Cursor]] / [[OpenCode]] 重度团队。
- **潜在不足 / 局限性**：虽然原生极速，但在超大仓库首次全量建图或频繁切换 Git Worktree 分支时仍可能触发较高瞬时 CPU 占用；动态反射或高度元编程代码的隐式调用边仍需人工复核。
- **个人评估结论**：**强烈建议引入**。作为目前性价比最高的代码仓图谱 MCP 底座之一，建议与 [[Andrej-Karpathy-Skills]] 协同使用，先精准定位符号再执行外科手术式修改。
