---
tags:
  - ai-practice
  - engineering
  - architecture
domain: "Agent设计"
difficulty: "中等"
date_added: 2026-11-30
---

# 💡 规范驱动与测试先行的编程智能体工作流：基于 Superpowers 的 Skill 钩子注入、Git Worktree 隔离与 TDD 闭环实战

> **核心摘要**：针对自主编程智能体在真实研发中常出现的“跳过需求确认臆测编码、无测试裸改破坏主干、连续试错陷入死循环及虚报完成”四大顽疾，基于 **[[Superpowers]]** 构建“会话启动强制钩子 + 反合理化约束 + Git Worktree 沙箱分支 + 分批执行与 TDD 实证门禁”的确定性 AI 研发工作流。

---

## 🎯 业务/技术背景与痛点

随着 Claude Code、Cursor、Codex 与 Gemini CLI 等终端/IDE 编程智能体进入日常开发，团队普遍发现单纯依赖 `CLAUDE.md` 或口头提示词难以稳定约束复杂任务的交付质量：

1. **跳过需求澄清直接臆测实现**：
   - 当需求存在模糊边界时，智能体往往立刻修改十几个文件，写完才发现架构方向与业务预期完全背离，返工成本极高。
2. **“聪明地”绕过工程规范（Rationalization）**：
   - 即便项目文档写了“先写测试”，模型在面对复杂环境或上下文压力时常自我合理化（例如在思维链中认为“这个改动很小不需要测试”），直接跳过规范步骤。
3. **主分支污染与并发冲突**：
   - 多个编码任务或长链重构直接修改当前工作树，一旦中途失败或需要回滚，极易与未提交的本地修改混杂，难以干净剥离。
4. **“我已修复”幻觉与无限试错循环**：
   - 模型可能在未运行最新测试命令的情况下凭借推断宣布任务完成，或在同一个编译报错上反复打补丁导致代码越改越乱。

---

## 🏗️ 架构设计与解决方案

引入 **[[Superpowers]]** 作为现有编码智能体之上的“过程与纪律 Harness 层”，通过生命周期钩子与阶段门禁强制收敛研发轨迹：

```mermaid
flowchart TD
    S["会话启动 SessionStart Hook"] --> U["加载 using-superpowers<br/>反合理化红线检查"]
    U --> B["brainstorming<br/>需求访谈与规格确认"]
    B --> W["创建独立 Git Worktree<br/>隔离主分支基线"]
    W --> P["writing-plans<br/>拆解 2-5 分钟粒度任务"]
    P --> E{"executing-plans / SDD<br/>每 3 步一批执行"}
    E -->|"TDD 循环"| T["RED 失败测试 -> GREEN 最小实现 -> REFACTOR"]
    T -->|"连续失败 / 阻塞"| D["systematic-debugging<br/>停止盲改并触发架构复盘"]
    T -->|"批次通过"| C["人类检查点反馈<br/>Ready for feedback"]
    C -->|"继续下一批"| E
    C -->|"全部完成"| V["verification-before-completion<br/>贴出真实 CLI 验收实证"]
    V --> F["finishing-a-development-branch<br/>收尾测试与分支清理"]
```

### 核心设计原则：
1. **入口钩子与反合理化显式阻断**：依靠 `session-start.sh` 在上下文最前端注入 `using-superpowers` 铁律——只要存在匹配的 `SKILL.md`，智能体**没有自由裁量权**，必须在读取文件或提问之前先激活技能。
2. **微粒度可执行计划（Bite-Sized Plans）**：`writing-plans` 产出的计划不再是空泛的大纲，而是包含“目标架构、逐字保留的全局约束、边缘风险焦点、精确文件路径、完整代码片段与可执行验证命令”的 `checkbox` 清单。
3. **物理隔离与批处理人机门禁**：所有修改强制落入独立 Git Worktree；`executing-plans` 默认每执行 3 个子任务即暂停汇报实测输出并等待人类确认，遇到测试连续失败或逻辑冲突必须**立即停机求助**而非继续猜测。

---

## 💻 关键配置与规范流转模板

### 1. 标准研发流转指令编排

```bash
# 1. 安装方法论插件（以 Claude Code 为例）
/plugin install superpowers@claude-plugins-official

# 2. 启动复杂需求前先进入规格对齐阶段（禁止直接生成业务代码）
/superpowers:brainstorm "为订单导出接口增加异步任务状态机与失败重试幂等锁"

# 3. 规格确认后依次由技能驱动后续阶段（会话自动路由以下 SKILL.md）：
#    - writing-plans              -> 生成含精确路径与测试命令的 .superpowers/ 计划
#    - executing-plans            -> 分批执行（默认 3 Tasks/批）并汇报 "Ready for feedback."
#    - subagent-driven-development -> 复杂模块派发独立 Subagent 编码并触发双阶段代码评审
#    - verification-before-completion -> 运行完整 pytest/vitest 输出并核验通过
```

### 2. `writing-plans` 强制任务颗粒度规范示例

```markdown
## Task 1: 为幂等锁模块补充过期时间边界失败测试
- [ ] **文件路径**: `tests/test_export_lock.py`
- [ ] **TDD 阶段**: RED（确认在未实现前准确失败）
- [ ] **验证命令**: `pytest tests/test_export_lock.py -k test_lock_ttl_expiry -v`
- [ ] **预期结果**: 抛出 `AttributeError` 或断言失败，证明当前缺失 TTL 续期逻辑
```

### 3. 轻量任务分级旁路策略（防过度工程）

```markdown
# 建议在团队项目根 CLAUDE.md 中补充的任务分级边界：
- **Fast Path（豁免完整规划）**：单文件文案修正、注释补充、依赖版本号微调（< 10 行且无逻辑分支变更），仅要求执行最小化单测或 lint 验证。
- **Standard Superpowers Path（强制全流程）**：涉及新增接口、数据库变更、状态机流转、跨模块重构或缺陷修复，必须严格经过 brainstorming -> Worktree -> writing-plans -> TDD 闭环。
```

---

## ⚠️ 生产环境踩坑与避坑指南

1. **坑点 1：把 `SKILL.md` 当成硬安全沙箱，忽视越权执行风险**
   - **原因**：`Superpowers` 本质上仍是指令层约束，若模型发生严重幻觉或上下文被外部代码注释中的 Prompt 注入污染，仍可能绕过约束执行高危 Shell 命令。
   - **避坑方案**：必须将 `Superpowers` 的流程约束与物理隔离底座（如容器沙箱、[[OpenShell]] 系统调用白名单或 [[E2B]] 微虚拟机）结合使用，并在本地严格保护主分支禁止 Force Push。
2. **坑点 2：无论改动大小一律走完所有阶段导致 Token 飙升与等待焦躁**
   - **原因**：完整执行需求访谈、写入 `.superpowers/` 账本文件、多批检查点与子智能体代码审查会显著放大上下文开销与端到端耗时。
   - **避坑方案**：在团队规范中明确界定 Fast Path 阈值（如单文件、无状态变更的微调），仅对架构级、多文件与核心链路任务强制启用全套 Superpowers 门禁。
3. **坑点 3：并发创建过多 Git Worktree 引发磁盘与分支膨胀**
   - **原因**：每次独立特性或子任务新建 Worktree 后，若中途放弃任务未触发 `finishing-a-development-branch`，本地将残留大量游离目录与 `node_modules`/虚拟环境副本。
   - **避坑方案**：将 Worktree 目录统一收敛至项目外独立临时目录（如 `../.worktrees/<repo>`），并在 CI 或每周脚本中定期执行 `git worktree prune` 清理已合并或超期废弃的工作树。

---

## 🔗 关联项目与引用
- 相关工具: [[Superpowers]], [[Cline]], [[Aider]], [[OpenHands]], [[OpenShell]]
- 参考资料 / 原文链接: [obra/superpowers GitHub](https://github.com/obra/superpowers)
