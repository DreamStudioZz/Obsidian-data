---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/mattpocock/skills"
stars: "349k+"
license: "MIT"
date_added: 2026-12-17
---

# 📦 MattPocock-Skills

> **一句话简介**：由 TypeScript 专家 Matt Pocock 开源的**面向真实软件工程的可组合 Agent 技能集**（Skills for Real Engineers），摒弃重型黑盒流程锁定，以 `User-invoked` 与 `Model-invoked` 双轴分离设计将深度模块设计（Deep Modules）、红绿重构 TDD 与阶段门禁排障固化为跨模型可移植的工程原语。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/mattpocock/skills) |
| **技术栈** | Markdown `SKILL.md` / Shell / Claude Code & Codex & Copilot & Gemini CLI 插件生态 |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[ECC]], [[Superpowers]], [[Ponytail]], [[gstack]], [[OpenCode]] |

---

## 🚀 核心特性与亮点

1. **`User-invoked` 与 `Model-invoked` 双轴权限分离**：
   - **User-invoked（编排型，仅人工触发）**：如 `/grill-me`、`/to-spec`、`/improve-codebase-architecture`、`/handoff`，负责高层次决策访谈、上下文交接与架构重构调度；可调用下游 `Model-invoked` 技能，但绝不互相嵌套调用，避免死循环；
   - **Model-invoked（纪律型，人机均可触发）**：如 `grilling`、`writing-for-agents`，封装可复用的工程方法论与写作规范，智能体可在命中对应上下文时自动遵循。
2. **基于软件设计本质的工程技能矩阵**：
   - **`/tdd` & `/diagnosing-bugs`**：强制 Red-Green-Refactor 垂直切片测试循环与“先写稳态复现红灯 $\rightarrow$ 最小化 $\rightarrow$ 假设插桩 $\rightarrow$ 修复回归”排障流，杜绝 Agent 无反馈盲改代码；
   - **`/codebase-design` & `/improve-codebase-architecture`**：贯彻 John Ousterhout《软件设计哲学》的**深模块（Deep Modules）**理念，定期扫描代码库寻觅隐藏接口合并机会，对抗 AI 加速生成的“泥球架构（Ball of Mud）”；
   - **`/code-review` 双轴并行审查**：拆分 **Standards**（代码规范 + Fowler 坏味道基线）与 **Spec**（需求规格忠实度）两个独立子智能体并行审阅 Diff，互不污染判断视角；
   - **`/grill-me` & `/to-spec` & `/wizard`**：通过穷举式决策树追问消除需求模糊空间，并支持为基础设施配置、CI 密钥等必须人类执行的环节自动生成交互式 Bash 向导脚本。
3. **跨宿主机原生产业化分发（30 秒接入 + 自动更新）**：
   - 同时支持插件市场自动更新模式（Claude Code、Codex、GitHub Copilot CLI / VS Code）与 `skills.sh` / `Gemini CLI` 可编辑本地拷贝模式，零供应商与单一模型锁定。
4. **与同类工具对比**：
   - **相比于 GSD / BMAD / Spec-Kit**：不强行接管整个研发流水线，保留工程师对模块边界与重构节奏的完全掌控；
   - **相比于 [[gstack]]**：[[gstack]] 侧重创业全流程角色与强评测 Hook 护栏，而 `MattPocock-Skills` 更轻量精炼，专注代码设计质量、领域建模（`domain-modeling`）与团队协作（`handoff`、`to-questionnaire`、`wait-what`）。

---

## 🛠️ 快速上手与配置

### 1. 各主流 AI 编程宿主机安装（二选一，避免与 `skills.sh` 重复安装）

```bash
# Claude Code（支持自动更新）
claude plugin install mattpocock-skills@claude-plugins-official

# OpenAI Codex CLI
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock

# GitHub Copilot CLI
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock

# Gemini CLI（按技能目录按需安装）
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

### 2. 日常核心工程工作流组合

```text
# 1. 需求澄清与规格锁定
/grill-me        # 穷举逼问设计树每个分支直至无歧义
/to-spec         # 显式确认待触碰模块并输出结构化 Spec

# 2. 高反馈闭环研发与定期治理
/tdd             # 垂直切片 Red-Green-Refactor 实现
/code-review     # Standards + Spec 双子智能体并行审查
/improve-codebase-architecture  # 每隔数天扫描可深化的模块边界
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：已经跨过“Vibe Coding”新鲜期、进入中长期演进阶段的 TypeScript/Python/全栈工程团队，尤其适合治理 AI 编程导致的代码熵增、模块碎片化与测试缺失问题；
- **潜在不足 / 局限性**：属于纯方法论与工作流指令层（不包含独立沙箱、容器或 AST 级静态引擎），执行深度仍依赖宿主模型本身的推理能力与项目 `GLOSSARY.md` 基础设施完善度；
- **个人评估结论**：**强烈建议引入**作为团队个人 `.agents` / `.claude` 基础工程技能底座，按需挑选 `/grill-me`、`/tdd`、`/diagnosing-bugs` 与 `/improve-codebase-architecture` 组合使用。
