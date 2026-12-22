---
tags:
  - ai-tool
  - open-source
  - status/adopted
category: "Agents"
github: "https://github.com/multica-ai/andrej-karpathy-skills"
stars: "242k+"
license: "MIT"
date_added: 2026-12-22
---

# 📦 Andrej-Karpathy-Skills

> **一句话简介**：Multica AI 基于 Andrej Karpathy 总结的 LLM 编程常见陷阱提炼而成的**极简行为护栏指令集**（核心约 65–70 行 `CLAUDE.md`），零代码依赖即可根治 AI 编程助手静默臆断、过度工程与越界重构顽疾。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/multica-ai/andrej-karpathy-skills) |
| **技术栈** | Markdown (`CLAUDE.md`) / Cursor `.mdc` / Claude Code Plugin / Agent Skills |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Anthropic-Skills]], [[Superpowers]], [[Ponytail]], [[Claude-Code-Best-Practice]], [[Codebase-Memory-MCP]] |

---

## 🚀 核心特性与亮点

1. **四大高密度工程纪律原则**：
   - **Think Before Coding（编码前先亮明假设）**：遇到模糊需求禁止自行猜测脑补，必须显式列出前提假设、指出潜在歧义并提供更简替代路径；
   - **Simplicity First（极简优先，严防过度设计）**：禁止生成未请求的抽象层、单次使用的工厂/策略模式与投机性配置项（明确约束“能用 50 行解决绝不写 200 行”）；
   - **Surgical Changes（外科手术式精准改动）**：严格限制智能体只修改与当前任务直接相关的代码块，禁止擅自格式化、重构无关函数或删除原有注释；
   - **Goal-Driven Execution（目标驱动可验证闭环）**：强制先定义清晰的成功判据与测试检查点，逐步验证直至全部通过。
2. **极致零负担接入**：
   - 相比动辄加载数十个重型脚本的插件包，全量规则仅 ~70 行文本，对 Prompt Cache 前缀极度友好且几乎不占用有效上下文窗口；
   - 既可通过 Claude Code Marketplace 全局挂载，也可直接单文件落盘为 `CLAUDE.md` 或 `.cursor/rules/karpathy-guidelines.mdc`。
3. **与同类工具对比**：
   - **相比于 [[Ponytail]]**：`Ponytail` 是包含“七阶懒惰阶梯”、Worktree 隔离与独立 Reviewer 闭环的工程流套件；`Andrej-Karpathy-Skills` 则是更轻量的“底层宪法级提示词护栏”，两者可无缝叠加；
   - **相比于 [[Superpowers]]**：`Superpowers` 侧重复杂研发流程（脑暴 → 计划 → TDD → 子智能体分发）的多阶段 Skill 驱动；`Andrej-Karpathy-Skills` 专注日常高频单点修改与 Bug 修复时管住模型“乱改的手”。

---

## 🛠️ 快速上手与配置

```bash
# 方式 1：作为 Claude Code 全局插件安装
/plugin marketplace add multica-ai/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills
```

```bash
# 方式 2：直接下载至项目根目录作为 CLAUDE.md（通用且零依赖）
curl -o CLAUDE.md https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md

# 方式 3：通过 skills CLI 装配
npx skills add multica-ai/andrej-karpathy-skills --skill karpathy-guidelines
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：所有日常使用 [[Claude-Code-Best-Practice|Claude Code]]、[[Cursor]]、[[Aider]] 或 [[OpenCode]] 的个人与团队项目，尤其适合维护历史遗留代码库或对 PR Diff 干净度要求极高的研发团队。
- **潜在不足 / 局限性**：本质为纯提示词行为约束，在超长多轮上下文漂移或极复杂架构重构时，仍需配合外部确定性拦截（如 Git Hooks、LSP 诊断、[[Codebase-Memory-MCP]]）才能形成硬保障。
- **个人评估结论**：**强烈建议直接采纳**。几乎零成本即可立竿见影降低代码审查返工率，应作为团队基础 `CLAUDE.md` / `.cursorrules` 基线模板的一部分。
