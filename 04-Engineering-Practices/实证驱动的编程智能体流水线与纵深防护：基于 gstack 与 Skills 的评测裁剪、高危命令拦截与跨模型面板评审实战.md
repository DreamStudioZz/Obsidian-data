---
tags:
  - ai-practice
  - engineering
  - architecture
domain: "Agent设计"
difficulty: "进阶"
date_added: 2026-12-17
---

# 💡 实证驱动的编程智能体流水线与纵深防护：基于 gstack 与 Skills 的评测裁剪、高危命令拦截与跨模型面板评审实战

> **核心摘要**：针对团队自建 Agent Skills 普遍面临的“大量未经评测的 Prompt 规则无效甚至劣化表现、60+ 技能全量加载挤爆初始上下文、自主终端执行高危命令风险以及单一模型自我审查漏检率高”四大落地瓶颈，结合 **[[gstack]]** 与 **[[MattPocock-Skills]]** 构建“A/B 评测优胜劣汰 + Core-10 精简装配 + `PreToolUse` 破坏命令防火墙 + 异构双模型 PR 面板审查”的实证工程流水线。

---

## 🎯 业务/技术背景与痛点

许多工程团队积累了数十份内部 `SKILL.md` 和工程规范，但在实际研发中却频繁踩中以下陷阱：

1. **“技能迷信”与上下文税（Context Bill）失控**：
   - 将 50–60 个团队 Skill 全量挂载到对话启动阶段，被动 Frontmatter 即可吃掉近万 Tokens；更致命的是，许多凭感觉编写的复杂流程技能在对照实验下甚至**不如直接给模型一句朴素提示词**。
2. **单一模型“自写自审”盲区严重**：
   - 同一个模型在刚写完一段逻辑后立即自我 Review，极易受自身前序推理惯性蒙蔽——实验表明单次裸读仅能捕获约 **42.2%** 的植入生产 Bug。
3. **半自主 / 并行 Agent 下的 Shell 破坏性风险**：
   - 当开发者同时拉起多个 Worktree 并行编码或执行浏览器 QA 时，智能体在清理环境或重置分支时极易误发 `rm -rf`、`git reset --hard`、`DROP TABLE` 等不可逆指令。

---

## 🏗️ 架构设计与解决方案

借鉴 **[[gstack]]** 的公开评测机制与 **[[MattPocock-Skills]]** 的技能权限分层，建立可量化度量的研发流水线：

```mermaid
flowchart TD
    IDEA["需求澄清 /office-hours & /grill-me"] --> PLAN["/autoplan & /to-spec<br/>(锁定模块边界与决策树)"]
    PLAN --> PACK["Core-10 精简技能装配<br/>(~2,180 Tokens, 削减75%开销)"]
    PACK --> EXEC["红绿 TDD 编码实现<br/>(/tdd + /diagnosing-bugs)"]
    EXEC -->|"Bash / PowerShell 调用前"| GUARD["PreToolUse 破坏命令护栏<br/>(98.1% 危险拦截 / 0.39% 误报)"]
    GUARD --> QA["/qa 真浏览器复现与回归验证"]
    QA --> SHIP["/gstack-ship 双模型面板评审<br/>(78.9% Bug 捕获率 + Evidence PR 回执)"]
    SHIP -.->|"持续离线基准测试"| EVAL["gstack-evals A/B 淘汰机制<br/>(删除跑输裸提示的 Skill)"]
```

### 核心工程机制拆解：
1. **Skill 权限分层与 Core-10 精简装配**：
   - 遵循 [[MattPocock-Skills]] 的双轴约束：**User-invoked**（如 `/grill-me`、`/gstack-ship`）专司高阶编排且禁止相互嵌套；**Model-invoked**（如 `grilling`、`writing-for-agents`）封装原子工程纪律；
   - 借鉴 [[gstack]] 的 **Context Bill（上下文账单）CI 监控**，默认仅加载高频 Core-10（约 ~2,180 Tokens，比全量 66 技能省 75%），诸如 `browser` 等重型工具包以 `--pack` 按需挂载。
2. **A/B 实证裁剪（Delete What Loses）**：
   - 对每项新增工程 Skill 建立包含真实历史 PR 植入缺陷的对照评测集，在“仅裸模型 vs 挂载 Skill”间比对**精确捕获率、误报率与 Token 成本倍率**；跑输基线或无法证明正向 ROI 的 Skill（如 gstack 下线的 `/investigate` 与 `/cso`）果断删库，拒绝无效提示词堆积。
3. **确定性 `PreToolUse` 护栏 + 异构双模型审查面板**：
   - 在 `PreToolUse` 阶段部署正则与语义相结合的破坏命令拦截器（在 25.4 万条历史 Bash 回放中取得 **98.1%** 召回率与 **0.39%** 误拦截率）；
   - 在 `/gstack-ship` 提交门禁中引入**第二家异构模型（如 Claude + Codex CLI）独立交叉复核**，将植入 Bug 捕获率从单模型裸读的 **42.2%** 提升至 **78.9%**，并在 PR 描述中强制附带绑定 Commit SHA 的验证回执（Tests + Review + Diff）。

---

## 💻 关键代码 / 配置 / Prompt 模板

### 1. Core-10 精简安装与破坏护栏启用（Claude Code / Codex）

```bash
# 安装 gstack（默认仅链接 Core-10 + Destructive Guard，不加载多余 Pack）
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup

# 开启不可抵赖 PR 验证回执页脚
~/.claude/skills/gstack/bin/gstack-config set pr_receipt_footer true

# 按需叠加 MattPocock 工程原子技能（专注模块设计与排障）
claude plugin install mattpocock-skills@claude-plugins-official
```

### 2. 双模型面板评审与“删除跑输项”评测清单模板

```yaml
# skill-eval-gate.yaml（团队 Skill 准入与淘汰门禁示例）
skill_name: "custom-security-review"
baseline: "plain_prompt_two_reads + second_model_reviewer"
dataset: "30_planted_production_bugs_from_real_prs"
metrics:
  min_catch_rate_delta: "+10.0%"   # 必须显著高于裸提示对照
  max_cost_multiplier: 3.0         # 成本倍率超过 3x 且收益不达标则否决
  max_false_positive_guard: "0.5%" # 生命周期 Hook 误拦率上限
policy: "delete_if_loses_ab_eval"
```

---

## ⚠️ 生产环境踩坑与避坑指南

1. **坑点 1：无头自动化场景中确认提示退化为放行 Warning**
   - **避坑方案**：在 CI / Headless 批处理调度模式下，交互式 `AskUserQuestion` 会降级为警告而不中断执行；因此必须在配置中区分“软询问”与“硬拦截（Hard Block）”，将 `rm -rf /`、强制覆盖远程主干分支及生产凭证修改全部设为硬拦截规则（配合 [[ECC]] 的 `AgentShield` 交叉扫描）。
2. **坑点 2：高阶多专家审查带来 2.4x–8.9x 成本飙升**
   - **避坑方案**：严禁对所有微小的样式/文案改动全量触发 `/gstack-ship` 多轮专家面板；利用“两次普通裸读 + 一次异构二号模型审查”在常规 PR 中即能获得 **74.4%** 捕获率与更低延迟，将全套多专家流水线保留给核心业务状态机、支付/权限与 DB 迁移 PR。
3. **坑点 3：Agent 跳过完整审查步骤“偷懒提前收工”**
   - **避坑方案**：针对强契约技能启用 `--skill-contracts`（`Stop` Hook），当模型未产出约定的检查产物（如设计文档、测试增量、二号模型复核结果）却试图结束回合时强制拦截一次并补齐流程。

---

## 🔗 关联项目与引用
- 相关工具: [[gstack]], [[MattPocock-Skills]], [[ECC]], [[Ponytail]], [[OpenCode]]
- 参考资料 / 原文链接: [garrytan/gstack](https://github.com/garrytan/gstack) · [garrytan/gstack-evals](https://github.com/garrytan/gstack-evals) · [mattpocock/skills](https://github.com/mattpocock/skills)
