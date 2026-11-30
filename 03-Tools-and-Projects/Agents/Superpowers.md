---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/obra/superpowers"
stars: "329k+"
license: "MIT"
date_added: 2026-11-30
---

# 📦 Superpowers

> **一句话简介**：由 Jesse Vincent（`obra`）开源的**编程智能体技能框架与软件开发方法论**，通过 `SessionStart` 钩子与模块化 `SKILL.md` 规范，为 Claude Code、Cursor、Codex、Gemini CLI 等自主编程代理强注入“规格先行、Worktree 隔离、分批规划、严格 TDD 与实证验收”工程纪律。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/obra/superpowers) |
| **技术栈** | Markdown (`SKILL.md`) / Shell Hooks (`session-start.sh`) / Plugin Manifests (`.claude-plugin/plugin.json`) |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Cline]], [[Aider]], [[OpenHands]], [[SWE-agent]], [[DeepAgents]] |

---

## 🚀 核心特性与亮点

1. **生命周期钩子强注入与反合理化规则（Anti-Rationalization）**：
   - 在会话启动或上下文重置时，通过 `SessionStart` 钩子自动执行 `session-start.sh`，向 Agent 注入入口技能 `using-superpowers`；
   - 明确列出 Agent 试图绕过流程的典型“危险借口”（如“这只是个简单问题”“先探索下代码再说”），强制模型在动手或提问前先匹配并激活对应工程技能。
2. **全生命周期模块化技能库（`skills/*/SKILL.md`）**：
   - **需求澄清（`brainstorming`）**：通过 `/superpowers:brainstorm` 在写任何一行代码前先与开发者交互对齐需求边界并形成规格设计；
   - **工作区隔离（Git Worktrees）**：强制在独立 Git Worktree 分支中实施改造，避免实验性变更污染主干环境；
   - **粒度规划与分批执行（`writing-plans` / `executing-plans`）**：将批准的设计拆解为 2–5 分钟粒度的任务复选框（含精确文件路径与可执行验证命令），默认按 3 步为一批推进并在检查点暂停等待人类反馈；
   - **严格 TDD 与系统化排错（`systematic-debugging`）**：强制执行 **RED -> GREEN -> REFACTOR** 循环（未见失败测试前严禁编写生产代码），并在连续修复失败时触发强制架构复盘；
   - **子智能体开发与实证验收（`subagent-driven-development` / `verification-before-completion`）**：支持按任务派发隔离的子智能体并发实现与双阶段代码审查（对照规格与 DRY/YAGNI 原则），并在交付前强制要求贴出真实命令行验证输出。
3. **跨平台轻量化垫片（Cross-Platform Shims）**：
   - 核心方法论完全沉淀为平台无关的标准 Markdown 文件，配合 `.claude-plugin/plugin.json` 或特定扩展清单即可在 Claude Code、Cursor、Codex、GitHub Copilot CLI 与 Gemini CLI 间复用。
4. **与同类工具对比**：
   - **相比于普通 `.cursorrules` / `CLAUDE.md` 静态规则**：静态提示词往往在长对话后被模型遗忘或选择性忽略；`Superpowers` 通过 `SessionStart` 钩子、阶段性强门禁（Gate）与可按需加载的 `SKILL.md` 形成强制状态流转；
   - **相比于重型框架 [[MetaGPT]] / [[OpenHands]]**：`Superpowers` 不替代你现有的编码 CLI 或 IDE，而是一个零运行时侵入的“过程约束与技能插件层”，直接提升现有商业或开源编码助手的工程交付下限。

---

## 🛠️ 快速上手与配置

### 1. 在主流编码智能体 CLI 中安装

```bash
# 方式一：Claude Code 官方插件市场安装
/plugin install superpowers@claude-plugins-official

# 方式二：添加 Superpowers 官方自定义市场安装
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace

# 方式三：Gemini CLI 扩展安装
gemini extensions install https://github.com/obra/superpowers
```

### 2. 典型项目开发闭环流程

```text
1. 需求对齐：触发 /superpowers:brainstorm，逐轮澄清业务约束并确认设计规格
2. 隔离环境：按指引创建独立 Git Worktree，确保主分支工作区保持干净
3. 生成计划：调用 writing-plans 输出含文件路径、代码块与验收命令的粒度计划
4. 分批执行：调用 executing-plans（每批 3 步检查点）或 subagent-driven-development
5. 严格验证：遵循 RED -> GREEN -> REFACTOR TDD，并通过 verification-before-completion 出具测试实证
6. 收尾合并：调用 finishing-a-development-branch 完成全量测试扫尾与分支清理
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：中大型功能开发、重构、复杂 Bug 根因定位、以及多人协作团队希望统一 AI 编码助手的测试覆盖率与代码审查标准时；
- **潜在不足 / 局限性**：本质仍属于基于 Prompt 与 Hook 的软性行为约束，并非内核或容器级硬沙箱；对于单行拼写修正等极简单任务，强制走完整“头脑风暴 + 规划 + 审查”链条会带来明显的 Token 消耗与交互延迟，且 `.superpowers/` 过程记录会占用额外上下文窗口；
- **个人评估结论**：**强烈建议引入**作为团队级 AI 辅助研发标准工作流插件，并根据任务复杂度配合快速跳过规则分层使用。
