---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/shanraisshan/claude-code-best-practice"
stars: "72.5k+"
license: "MIT"
date_added: 2026-12-18
---

# 📦 Claude-Code-Best-Practice

> **一句话简介**：GitHub 7.2 万+ 星标的现象级代理式编程工程手册与实战参考库，系统沉淀从“Vibe Coding”迈向确定性“Agentic Engineering”的 **Command → Agent → Skill 编排范式**、分层记忆治理与前沿运行时特性实践。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/shanraisshan/claude-code-best-practice) |
| **技术栈** | Claude Code / Subagents / Skills / Hooks / MCP / Settings JSON |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[ECC]], [[Superpowers]], [[gstack]], [[MattPocock-Skills]], [[Ponytail]] |

---

## 🚀 核心特性与亮点

1. **清晰的 `Command → Agent (Preloaded Skill) → Independent Skill` 编排模型**：
   - 通过可运行的 Weather Orchestrator 等端到端参考实现，明确区分三大构建原语职责边界：Slash Command 担任用户入口与流程总控；Subagent 预加载领域专属 Skill（如 `weather-fetcher`）隔离上下文执行检索/计算；独立 Skill（如 `weather-svg-creator`）仅在主流程收口时按需调用产出交付物。
2. **全维度 Claude Code 工程原语最佳实践与可运行源码对照**：
   - 每个核心概念（Subagents、Commands、Skills、Hooks、MCP Servers、Plugins、Settings、`CLAUDE.md` + `.claude/rules/` 分层记忆）均同时提供**理论最佳实践文档（`best-practice/`）**与**仓库内可运行实现（`implementation/` / `.claude/`）**；
   - 收录针对大型 Monorepo 的 Skill 组织策略及 Auto Memory 深度拆解报告（`reports/`）。
3. **紧跟前沿运行时的生产配置与演进雷达**：
   - 系统整理并追踪 **Ultrareview（`/code-review ultra`）**、**Advisor Strategy（`/advisor`）**、**Auto Mode（`--permission-mode auto`）**、**Code Mode（`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`）**、**Channels（`--channels`）** 与 **No Flicker TUI** 等高级特性配置与研发技巧。
4. **与同类工具对比**：
   - **相比于 [[ECC]] / [[gstack]]**：`ECC` 与 `gstack` 是可直接安装的插件/拦截器工具集，`Claude-Code-Best-Practice` 则是**可审计、可对照学习、可直接抄作业的“白盒参考架构与配置百科”**，极适合研发团队建立内部规范前进行体系化对标。

---

## 🛠️ 快速上手与配置

```bash
# 克隆仓库并在本地对照学习 .claude/ 目录结构与 orchestration-workflow/
git clone https://github.com/shanraisshan/claude-code-best-practice.git
cd claude-code-best-practice

# 核心目录导览
# ├── best-practice/           # Subagents / Skills / Memory / Settings / CLI 启动参数指南
# ├── implementation/          # 各能力落地实现步骤与对照说明
# ├── orchestration-workflow/  # Command -> Agent -> Skill 三层编排实战
# └── .claude/                 # 真实可复用的 agents / commands / skills / settings.json
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：团队推进 AI 编程转型期，需要统一培训工程师理解 `CLAUDE.md` 层级记忆、Subagent 上下文隔离、Hooks 确定性拦截以及高阶编排工作流的设计规范；
- **潜在不足 / 局限性**：项目迭代极快且偏重 Claude Code 生态（部分特性如 Ultrareview、Advisor 属特定客户端专属能力），在向 [[OpenCode]] 或 Codex 迁移时需做一层抽象映射；
- **个人评估结论**：**AI Coding 团队必读的工程实践基准参考库**，建议与 [[ECC]]、[[MattPocock-Skills]] 配合阅读并裁剪为团队内部工程模板。
