---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/paperclipai/paperclip"
stars: "120k+"
license: "MIT"
date_added: 2026-12-11
---

# 📦 Paperclip

> **一句话简介**：面向“零人类公司（Zero-Human Company）”的开源多智能体控制平面与运营编排平台，以组织架构图（Org Chart）、目标树、Heartbeat 心跳调度、原子任务锁与分级预算熔断，将 Claude Code、Codex、Cursor、OpenCode 等异构 AI Agent 纳管为可持续协作的数字化团队。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/paperclipai/paperclip) |
| **技术栈** | TypeScript / React 19 / Express 5 / PostgreSQL 17 (PGlite) / Drizzle ORM |
| **许可证** | MIT License |
| **相关关联** | 关联专题: [[Orca]], [[T3-Code]], [[DeepSeek-Harness]], [[OpenClaw]], [[Hermes-Agent]], [[Pi-Agent]] |

---

## 🚀 核心特性与亮点

1. **BYOA（Bring Your Own Agent）异构运行时纳管**：
   - 不要求用特定框架重写智能体，而是通过 `server/src/adapters/` 标准化适配器驱动纳管现有 CLI 与外部 Agent，内置支持 **Claude Code（`claude_local`）、OpenAI Codex（`codex_local`）、Cursor（`cursor`）、Gemini CLI（`gemini_local`）、OpenCode（`opencode_local`）、[[Pi-Agent]]（`pi_local`）、[[Hermes-Agent]]** 以及通用 HTTP / Webhook 执行器；
   - 统一负责拉起子进程、注入环境变量与任务 Prompt、采集 `stdout` 产物以及解析执行成本与会话状态。
2. **企业级组织治理、Heartbeat 心跳与原子任务锁**：
   - **Org Chart & 目标对齐**：将任务、项目评论与决策上下文持久化于控制平面数据库中，按角色汇报链（如 CEO Agent 统筹下属工程/运营 Agent）推进长程项目，摆脱易失的本地终端会话；
   - **Heartbeat 心跳驱动**：按计划周期或分配事件唤醒对应 Agent 检查看板待办并汇报进度；
   - **Atomic Task Checkout**：内置单归属执行排他锁，防止多 Agent 在并发心跳下重复认领并覆盖同一任务。
3. **精细化 Token 成本追踪与预算熔断**：
   - 支持在公司级与单个 Agent 员工级配置月度预算上限（Monthly Budget Caps），实时汇总各 Adapter 解析出的用量账单，避免死循环或异常重试导致的算力账单失控。
4. **与同类工具对比**：
   - **相比于 [[Orca]] / [[T3-Code]]**：Orca 与 T3-Code 侧重单个开发者在本地 Git Worktree 与多端面板中并行监督编程 Agent；`Paperclip` 进一步上升为“虚拟公司运营控制平面”，引入了汇报层级、目标对齐、跨天 Heartbeat 调度与独立财务预算治理；
   - **相比于 [[CrewAI]] / [[Agno]]**：CrewAI 等代码级框架要求在 Python 内构建工作流；`Paperclip` 采用 BYOA 外部进程控制面思路，直接编排市面上成熟的商业或开源 CLI Agent。

---

## 🛠️ 快速上手与配置

### 1. 零配置本地秒级启动（内嵌 PGlite）

需要 Node.js `24.11.0` 及以上版本：

```bash
# 一键初始化本地控制面（内嵌 PGlite 数据库，状态保存于 ~/.paperclip）
npx paperclipai@latest onboard --yes
# 启动后访问控制台: http://localhost:3100

# 或启动带模拟 CEO Agent 的临时沙箱体验
npx paperclipai test-drive
```

### 2. 源码开发模式与生产守护部署

```bash
# 方式一：生产脚本托管安装（macOS / Linux / WSL2）
curl -fsSL https://paperclip.ing/install.sh | bash

# 方式二：源码启动（pnpm monorepo）
git clone https://github.com/paperclipai/paperclip.git
cd paperclip
pnpm install
pnpm dev
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：需要将多个 Claude Code / Codex / OpenCode / 自定义 Webhook Agent 组合为“持续运转研发或运营团队”的中小团队与独立开发者、需要跨多日追踪任务上下文与严格管控每条 Agent 产线 Token 预算的自动化工作流；
- **潜在不足 / 局限性**：要求 Node.js 24.11+ 较新运行时；在允许 Agent 自主执行本地代码修改时，仍需配合隔离工作树（Git Worktree）或容器沙箱避免宿主机环境污染；
- **个人评估结论**：**强烈建议引入评估**——BYOA + Heartbeat + 预算治理切中了多智能体规模化落地最核心的管理与成本痛点，详见实践沉淀 [[企业级多智能体控制平面与预算治理架构：基于 Paperclip 的 BYOA 适配器、Heartbeat 心跳调度与原子锁防并发冲突实战]]。
