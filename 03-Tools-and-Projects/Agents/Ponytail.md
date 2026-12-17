---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/DietrichGebert/ponytail"
stars: "214k+"
license: "MIT"
date_added: 2026-12-17
---

# 📦 Ponytail

> **一句话简介**：一款跨 20+ AI 编程智能体的**反代码膨胀与精益工程规则/技能插件**，通过“七阶懒惰决策阶梯（Ladder of Laziness）”倒逼 Agent 优先复用现有代码、标准库与平台原生能力，在不牺牲测试覆盖与安全边界的前提下砍半代码量与 Token 消耗。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/DietrichGebert/ponytail) |
| **技术栈** | JavaScript / Markdown Skills / `AGENTS.md` 跨平台适配 / 生命周期 Hooks |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[MattPocock-Skills]], [[ECC]], [[gstack]], [[Superpowers]], [[OpenCode]] |

---

## 🚀 核心特性与亮点

1. **七阶“懒惰决策阶梯”（最小必要实现原则）**：
   - 强迫编程智能体以“在公司待得比版本控制还久的老架构师”视角评估需求，命中即停，严禁无意义造轮子：
     1. **YAGNI**：真的需要存在吗？（不需要则直接跳过）；
     2. **Reuse**：当前代码库里是否已有现成实现；
     3. **Standard Library**：语言标准库能否直接解决；
     4. **Native Platform**：浏览器或 OS 原生能力是否自带（如用原生 `<input type="date">` 替代手搓 335 行日历组件）；
     5. **Installed Dependency**：复用项目已安装依赖；
     6. **One Line**：能否用一行代码解决；
     7. **Minimum Viable**：仅在前六步均不满足时，才编写最小可工作代码。
2. **严谨基准实测：代码砍半、测试率反升至 98%**：
   - 在 Claude Code（Opus 5.5，39 个含 FastAPI + React 真实仓库任务、每任务 5 次采样）盲测中，Ponytail 5 实现：**代码行数减少 53%**（仅为无技能基线的 47%）、**输出 Token 减少 45%**、**耗时缩短 41%**、**总成本降低 26%**；
   - **绝不以牺牲安全换精简**：6 项安全攻防题（SQL 注入、路径穿越、伪造 Token、限流、畸形 CSV、缓存）30 次运行全通；高风险逻辑带测试比例从基线 **68% 跃升至 98%**，智能体自写测试对注入 Bug 的捕获率从 **46% 提升至 66%**。
3. **穿透 Diff 的全调用图审查与自动化 PR 循环**：
   - **`/ponytail-review` & `/ponytail-audit`**：不止审阅 Diff 本身，而是沿着调用链排查被改动字段/函数波及的未修改文件（100% 检出 Diff 外部破坏点），按 `must fix -> should fix -> nice to have` 分级并附带“不修会发生什么”后果推演；
   - **`/ponytail-debt`**：自动收割代码中标记的 `shortcut:` 临时妥协注释生成技术债台账；
   - **`/ponytail-task-to-pr`**：在独立 Git Worktree + 分支中编码写测并开启 PR，随后由**无聊天历史污染的全新审查员**多轮行内批注审查（最多 10 轮），逐条修复或给出驳回理由直至零缺陷（仅交由人类按 Merge）。
4. **与同类工具对比**：
   - **相比于 [[ECC]]**：[[ECC]] 聚焦多角色 Harness 装配、凭证防泄与 Hook 防火墙；`Ponytail` 专攻“代码密度、系统复用率与审查深度”，两者可正交叠加（在 `CLAUDE.md` 中也可自定义技术债关键词如 `shortcut:`）。

---

## 🛠️ 快速上手与配置

### 1. 插件安装与多档位调控

```bash
# Claude Code 插件市场安装
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail

# OpenAI Codex CLI 安装（随后在 /hooks 中信任其两个生命周期 Hook）
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
```

```text
# 会话内按需切换严格程度（lite / full / ultra / off）
/ponytail full
/ponytail ultra   # 针对历史包袱极重的遗留代码库启用最强精简模式

# 其他宿主机（Cursor/Windsurf/Cline/OpenCode/Gemini）
# 复制仓库 AGENTS.md 至项目根目录，或将 skills/ponytail/SKILL.md 挂载为 Skill
```

### 2. 日常审查与全自动 PR 闭环命令

```text
/ponytail-review branch          # 审查当前分支（含跨文件未修改调用方破坏点）
/ponytail-audit                  # 全库风险排查与优先级排序
/ponytail-debt                   # 收割所有 shortcut: 注释生成技术债清单
/ponytail-task-to-pr <issue-url> # Worktree 隔离实现 + 多轮独立审查员 PR 闭环
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：所有长期演进的中大型业务代码库、全栈 Web/API 仓库，尤其适用于解决 AI Agent 动辄新增数百行重复工具类、盲目引入第三方 NPM/PyPI 包以及“只改当前文件却弄崩下游接口”的顽疾；
- **潜在不足 / 局限性**：在极端严苛的 `ultra` 模式下可能对需要为未来明确演进预留扩展点的基础设施代码过度保守（可通过明确指令覆盖或切换回 `lite`）；非 Claude Code / Codex 的纯指令宿主（如仅加载 `AGENTS.md`）无法使用 `/ponytail-task-to-pr` 等动态斜杠流与提示条 `band`；
- **个人评估结论**：**强烈建议引入**，其“不压缩校验与安全、仅剔除冗余实现”的设计哲学以及公开可复现的 39 任务基准测试代表了当前 Agent Skill 设计的最高工程水准。
