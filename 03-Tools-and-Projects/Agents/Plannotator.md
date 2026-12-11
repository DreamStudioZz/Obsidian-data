---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/backnotprop/plannotator"
stars: "17k+"
license: "MIT / Apache-2.0"
date_added: 2026-12-11
---

# 📦 Plannotator

> **一句话简介**：专为 Claude Code、OpenCode、Codex 与 Gemini CLI 等编程智能体打造的 **本地可视化人机协同审阅与批注引擎**，通过拦截 Agent 规划（Plan）阶段与本地代码 Diff，在浏览器或 VS Code 中提供类 PR 的行级批注、修改建议与多 Agent 审批收件箱。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/backnotprop/plannotator) |
| **技术栈** | TypeScript / Native Binary / VS Code Extension / CLI Hooks |
| **许可证** | MIT / Apache-2.0 License |
| **相关关联** | 关联专题: [[Cline]], [[Aider]], [[Superpowers]], [[DeepSeek-Harness]], [[Claude-Mem]] |

---

## 🚀 核心特性与亮点

1. **交互式 Plan 拦截与行级批注闭环**：
   - 在终端直接批准一长串 Markdown 执行计划极易漏掉架构隐患；`Plannotator` 通过原生 Hook 挂载到编程 Agent 的规划阶段，将计划弹窗渲染为清晰的本地 Web 审阅视图；
   - 工程师可在任意章节添加行内评论、标记删除步骤或直接给出代码替换建议，提交后将结构化反馈精准回传给 Agent 重新修订，支持计划历史版本 Diff 对比与崩溃自动保存草稿。
2. **全栈 VCS Diff 评审（Git / Jujutsu / GitButler / Perforce）**：
   - 内置高性能本地 Diff 阅读器，支持审查工作区未提交变更、Git Worktree、特定 Commit 乃至 GitHub / GitLab PR URL，实现逐行批注并一键交给 Agent 修复。
3. **Plannotator Inbox 多智能体审批中枢**：
   - 当开发者同时运行多个后台编码或研究 Agent 时，**Plannotator Inbox** 将所有待决方案、原型预览与跨会话通知汇聚到一个统一面板，大幅降低多窗口切换认知负荷。
4. **本地隐私优先与知识库自动沉淀**：
   - 全程运行于本机 `localhost`，无强制云端遥测；同时支持一键将审批通过的技术方案自动归档到 **Obsidian** 或 Bear，并提供了原生 VS Code 插件将审阅界面直接嵌入编辑器标签页。
5. **与同类工具对比**：
   - **相比于终端原生 `y/n` 计划确认或纯 IDE Diff 面板**：终端缺乏富文本与逐段批注能力，普通 Diff 面板又未与 Agent Plan Hook 打通；`Plannotator` 专攻“AI Plan + 代码 Diff”的双向交互反馈，填补了 Human-in-the-Loop（HITL）审批体验空白。

---

## 🛠️ 快速上手与配置

### 1. 一键安装本地二进制与 Agent 集成

```bash
# macOS / Linux / WSL 完整安装（含 Hooks 与 Agent 配置）
curl -fsSL https://plannotator.ai/install.sh | bash

# 仅安装独立二进制（不写入全局 Agent 配置）
curl -fsSL https://plannotator.ai/install.sh | bash -s -- --minimal
```

```powershell
# Windows PowerShell 安装
irm https://plannotator.ai/install.ps1 | iex
```

### 2. 在 Claude Code 中挂载 Marketplace 插件与命令

```text
/plugin marketplace add backnotprop/plannotator
/plugin install plannotator@plannotator

# 常用交互命令：
# /plannotator-review    -> 对当前工作区变更或 PR 发起可视化 Diff 批注
# /plannotator-annotate  -> 对指定文档、URL 或 Agent 最新输出发起批注
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：重度使用 Claude Code / OpenCode / Codex 进行中大型重构与架构设计、需要严格执行“先审计划再写代码”规范的团队、以及同时操控多个 Git Worktree 并发编码 Agent 的研发工作流；
- **潜在不足 / 局限性**：Hook 深度集成依赖各宿主机 CLI 的插件机制（如 Claude Code 与 OpenCode 支持最完善，部分冷门 CLI 需手动触发命令）；
- **个人评估结论**：**强烈建议引入使用**——与 [[Superpowers]] 的规范驱动工作流天然互补，是把“盲目 Vibe Coding”拉回“可控工程审查”的极佳轻量基础设施。
