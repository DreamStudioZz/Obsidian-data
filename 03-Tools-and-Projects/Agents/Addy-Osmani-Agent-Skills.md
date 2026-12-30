---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/addyosmani/agent-skills"
stars: "127k+"
license: "MIT"
date_added: 2026-12-30
---

# 📦 Addy-Osmani-Agent-Skills

> **一句话简介**：由 Google Chrome 工程负责人 Addy Osmani 开源的**生产级软件开发生命周期（SDLC）Agent 技能仓库**，通过 **Anti-Rationalization 博弈表**与**渐进式上下文披露**，强制编码智能体遵循规格先行、TDD 与严格代码审查等高级工程师纪律。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/addyosmani/agent-skills) |
| **技术栈** | Markdown `SKILL.md` / `npx skills` CLI / Claude Code Plugin / Cursor & Codex Rules |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[MattPocock-Skills]], [[Superpowers]], [[Andrej-Karpathy-Skills]], [[Impeccable]], [[ECC]] |

---

## 🚀 核心特性与亮点

1. **Anti-Rationalization Tables（防合理化偷懒博弈表）**：
   - 针对 AI 编码助手习惯“走捷径直接交差”的行为心理，每项核心技能均内置专门的防合理化对照表——预先列出模型常见的推诿借口（例如“只是两行小改不需要测试”、“稍后再补边界处理”），并绑定不可妥协的反驳与强制执行指令。
2. **26 项覆盖全 SDLC 的工程技能矩阵**：
   - **元路由（Meta）**：`using-agent-skills` 提供决策流程图，引导智能体根据当前意图匹配正确技能；
   - **定义与规划（Define & Plan）**：`interview-me`、`idea-refine`、`spec-driven-development`、`constraint-driven-development`、`planning-and-task-breakdown`；
   - **构建与验证（Build & Verify）**：`test-driven-development`（增量红绿循环）与 `debugging-and-error-recovery`；
   - **审查与发布（Review & Ship）**：`code-review-and-quality`、`code-simplification`、`shipping-and-launch` 与上线复盘流程。
3. **渐进式披露（Progressive Disclosure）上下文管理**：
   - 仅将核心工作流路由与关键约束保留在根 `SKILL.md` 中，而将详尽参考清单拆分为独立附属文档按需读取，避免 26 套技能一次性塞满系统提示词并稀释模型注意力。
4. **与同类工具对比**：
   - **相比于 [[MattPocock-Skills]]**：`MattPocock-Skills` 更聚焦“深模块（Deep Modules）”软件架构美学与极客化双轴交互（`/grill-me`、`/to-spec`）；`Addy-Osmani-Agent-Skills` 则更偏大厂标准化的全 SDLC 流程治理与 Anti-Rationalization 纪律封堵。
   - **相比于 [[Superpowers]]**：两者均有强 TDD 与 Worktree/Spec 理念，`Addy-Osmani-Agent-Skills` 的目录模块化与 `npx skills` 跨 70+ Agent 的开箱适配度更轻便。

---

## 🛠️ 快速上手与配置

```bash
# 1. 预览仓库内全部 26 项工程技能（通用 Skills CLI，适配 70+ 宿主机）
npx skills add addyosmani/agent-skills --list

# 2. 一键安装全套技能到当前项目
npx skills add addyosmani/agent-skills
```

```text
# Claude Code 插件市场安装（自带 /spec、/build、/ship 等快捷斜杠命令）
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills

# 若与原生命令冲突可使用命名空间调用
/agent-skills:review
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：希望快速建立团队级编码 Agent 行为基准线、防止初级开发或无人值守代理跳过需求澄清与单元测试直接大面积改写仓库的团队。
- **潜在不足 / 局限性**：与所有纯 Markdown `SKILL.md` 体系相同，其约束力依赖底层模型的指令遵循能力；若同时安装多个风格相近的技能包（如与 [[Superpowers]]、[[MattPocock-Skills]] 混装），需手动精简重叠触发词以免路由混乱。
- **个人评估结论**：**建议纳入工程技能参考底座并按需裁剪**（MIT，★ 127k+）。其中“Anti-Rationalization Tables”和“渐进式披露”设计非常值得直接借鉴到团队自研 `SKILL.md` 规范中。
