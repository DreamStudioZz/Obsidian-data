---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/garrytan/gstack"
stars: "144k+"
license: "MIT"
date_added: 2026-12-17
---

# 📦 gstack

> **一句话简介**：由 YC 总裁 Garry Tan 开源的**评测驱动型编程智能体虚拟工程团队与交付流水线**，以 `/office-hours` $\rightarrow$ `/autoplan` $\rightarrow$ `/review` $\rightarrow$ `/qa` $\rightarrow$ `/gstack-ship` 串联全研发周期，并依托公开 A/B 评测自动淘汰无效 Skill，内置高危 Bash 拦截护栏与双模型 PR 审查面板。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/garrytan/gstack) |
| **技术栈** | TypeScript / Bun / Shell / Playwright / Claude Code & Codex & Capy 插件体系 |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[ECC]], [[Ponytail]], [[MattPocock-Skills]], [[Superpowers]], [[Plannotator]] |

---

## 🚀 核心特性与亮点

1. **评测驱动的“优胜劣汰” Skill 工程（`gstack-evals`）**：
   - 公开在相同大模型下对比“挂载技能 vs 无技能裸提示”的对照基准（[`garrytan/gstack-evals`](https://github.com/garrytan/gstack-evals)），**直接删除跑输裸提示的技能**（例如已下线无显著增益的 `/investigate` 与 `/cso`）；
   - 默认仅装配精简后的 **Core-10** 核心技能，将启动被动上下文开销压降至约 **2,180 Tokens**（较全量 66 个技能削减 **75%**），其余扩展包（如 `browser`）按需以 `--pack` 显式开启。
2. **高召回确定性破坏命令防火墙（Destructive-Command Guard）**：
   - 默认注册 `PreToolUse`（针对 Bash / PowerShell）前置拦截钩子；
   - 在 **254,322 条**真实智能体 Bash 执行轨迹回放中，成功拦截 **98.1%**（930/948）的高危破坏性命令，而对 253,084 条正常命令的误拦截率仅 **0.39%**。
3. **跨模型评审面板（`/gstack-ship`）与真浏览器 `/qa`**：
   - **`/gstack-ship`**：跑通测试、文档检查并触发多视角审查面板（支持自动调用第二家异构模型如 Codex / Claude 交叉复核）；在 30 个真实 PR 植入 Bug 实验中，Claude Opus 5.5 挂载审查面板捕获率达 **78.9%**（71/90），显著高于单次裸读的 **42.2%**（38/90）；
   - **`/qa`**：直接驱动真实浏览器（Playwright）复现线上/预发环境缺陷、定位根因、补齐回归测试并二次验证；
   - **Evidence-bound PR Receipt**：可选生成绑定 Commit SHA、测试数量与二号模型评审记录的不可抵赖交付回执。
4. **与同类工具对比**：
   - **相比于 [[MetaGPT]]**：[[MetaGPT]] 是 Python 运行时内的多 Agent 角色框架；`gstack` 直接寄生在 Claude Code、Codex CLI 与 Capy 工厂之上，强调真机浏览器闭环、Shell 防护与公开量化回归评测。

---

## 🛠️ 快速上手与配置

### 1. 安装（需 Git + Bun v1.4.2+）

```bash
# 方式一：Claude Code 插件市场安装
/plugin marketplace add garrytan/gstack
/plugin install gstack@gstack
# 随后在会话内执行 /gstack:gstack-setup 编译本地辅助工具

# 方式二：手动克隆装配（支持 Claude Code / Codex CLI）
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup

# 挂载至 OpenAI Codex CLI
./setup --host codex
```

### 2. 核心四步高频用法

```text
# 1. 新想法立项前挑战前提并生成设计文档
/office-hours

# 2. 对本地已有 Diff 执行生产缺陷与并发隐患扫描
/review

# 3. 连接真实测试站点执行端到端浏览器 QA 与回归修补
/qa https://staging.myapp.com

# 4. 跑全量测试 + 双模型面板审查 + 附带验证证据开启 PR
/gstack-ship
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：追求“一人成军”高合并吞吐的小型创业团队与全栈工程师（作者团队实测在 Capy 并行 Worktree 模式下 14 天合并 197 个 PR），需要严格防止 Agent 误删库/强推分支且重视跨模型复核的场景；
- **潜在不足 / 局限性**：`/review` 与 `/gstack-ship` 多轮专家审查会带来约 **2.4x–8.9x** 的单次 Token 成本放大，且无头批处理模式下部分交互确认会退化为 Warning（仅硬拦截规则持续生效）；完整能力依赖 Bun 运行时；
- **个人评估结论**：**强烈建议引入**其中的 Core-10 精简装配思想、破坏性命令 Hook 守卫以及 `/gstack-ship` 异构双模型审查模式。
