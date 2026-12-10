---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/RinDig/icm-architect"
stars: "8.6k+"
license: "MIT"
date_added: 2026-12-10
---

# 📦 ICM-Architect

> **一句话简介**：实现 **ICM（Interpretable Context Methodology，可解释上下文方法论）** 的开源 Agent Skill，主张以**“目录结构即智能体架构（Folder Structure as Agent Architecture）”**取代笨重的多智能体编排框架，用纯编号文件夹、分层路由 `AGENTS.md` 与阶段契约 `CONTEXT.md` 让任意单兵 AI 智能体高效驾驭复杂长流程。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/RinDig/icm-architect) |
| **技术栈** | Agent Skills (`SKILL.md`) / Markdown (`AGENTS.md`, `CONTEXT.md`) / 文件系统拓扑 |
| **许可证** | MIT License |
| **相关关联** | 关联专题: [[Superpowers]], [[DeepAgents]], [[Graphify]] |

---

## 🚀 核心特性与亮点

1. **去框架化：以文件系统原语替代编排代码**：
   - 摒弃动辄数千行状态机代码的重型 Multi-Agent 编排框架，完全依托人类与模型共同天然理解的**目录树与纯 Markdown** 承载工作流：**编号目录**（如 `01_research/`、`02_compile/`）表达严格线性执行顺序；**目录层级**自然隔离局部上下文作用域；根目录 `AGENTS.md` / `CLAUDE.md` 与各级 `CONTEXT.md` 承担路由与输入输出契约。
2. **双模式运作：从零构建（Build）与存量重构（Restructure）**：
   - **Build 模式**：输入一段业务流程或想法描述，自动提炼执行阶段、校验门禁与上下文形态（Pipeline / Record Library / Knowledge Bundle / Context Map），生成最小可用的标准化工作区；
   - **Restructure 模式**：对现有混乱的仓库、文档库或 Obsidian 笔记库进行全量审计，将文件分类为 `Catalog / Contract / Factory / Product / Dead`，输出迁移映射表并在确认后完成规范化重构。
3. **记忆无关的 Walk Test 确定性验证与彻底零锁定**：
   - 完成架构生成后，强制执行 **Walk Test**（验证一个毫无历史会话记忆的全新 Agent 仅靠逐级阅读目录中的 `AGENTS.md` 与 `CONTEXT.md` 即可顺利走完全部流程）；所有产物均为纯文件与 Markdown，100% 脱离特定模型厂商或闭源平台锁定。
4. **与同类工具对比**：
   - **相比于 [[Superpowers]] / [[DeepAgents]]**：`Superpowers` 侧重为编码 Agent 注入 TDD、Git Worktree 等工程纪律技能；`DeepAgents` 是在运行时代码层面提供虚拟文件系统卸载；`ICM-Architect` 则更进一步，**直接把项目或知识库的物理目录结构重构为“自解释的 Agent 状态机”**，单日 GitHub 星标暴涨 2.8k+，成为无代码上下文工程的极简代表。

---

## 🛠️ 快速上手与配置

### 1. 安装到 Claude Code / Codex / Gemini CLI

```bash
# 方式一：直接克隆到 Claude Code Skills 目录
mkdir -p ~/.claude/skills
git clone https://github.com/RinDig/icm-architect.git ~/.claude/skills/icm-architect

# 方式二：通过 Skills CLI 工具安装
npx skills add RinDig/icm-architect --agent claude-code
# 或
npx @agentskillshub/cli install RinDig/icm-architect
```

### 2. 自然语言触发两种核心工作流

```text
# 模式 A（Build）：从零设计标准化 Agent 工作区
"Structure this process into an ICM workspace: ..."

# 模式 B（Restructure）：审计并重构混乱的现有项目或知识库
"Audit this folder and restructure it into an ICM"
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：多阶段内容生产/文档工程流水线、长期积累导致 Agent 频频迷失方向的庞杂仓库治理、以及希望用纯文件系统沉淀跨 Claude Code / Cursor / Codex 通用规范的工程团队；
- **潜在不足 / 局限性**：高度依赖执行 Agent 遵循阅读 `AGENTS.md` / `CONTEXT.md` 导航约定的自觉性，对于需要并发 API 调度、细粒度错误重试或强权限鉴权的生产后端业务，仍需代码级编排底座兜底；
- **个人评估结论**：**极高性价比的上下文工程方法论工具**——“用文件夹层级做上下文作用域隔离”的思路几乎可零成本反哺所有团队的 Repo 组织规范。
