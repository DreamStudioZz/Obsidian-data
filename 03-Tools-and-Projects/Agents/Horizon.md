---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/Thysrael/Horizon"
stars: "20k+"
license: "MIT"
date_added: 2026-12-28
---

# 📦 Horizon

> **一句话简介**：v2.0.0 全面重构的 **Profile 驱动多源 AI 情报雷达与双语（中/英）日报生成器**，自动从 RSS、Hacker News、Reddit、GitHub、X、Telegram 等 10 类信源采集信息，经由可编辑的 Markdown 评分规则、主题去重与配额防霸屏管道，沉淀高质量结构化简报。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/Thysrael/Horizon) |
| **技术栈** | Python 3.11.5+ (`uv`) / Markdown-JSON Processing Profiles / MCP / Agent Skill |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Agent-Reach]], [[GPT-Researcher]], [[OpenClaw]], [[FastMCP]] |

---

## 🚀 核心特性与亮点

1. **v2.0.0 文件系统级 Processing Profiles（编辑规则无需改代码）**：
   - 彻底拆分运行时配置（`data/config.json`）与内容筛选/编排策略（`profiles/<profile-id>/`），每个 Profile 仅由 4 个声明式文件组成：`profile.json`（契约元数据）、`match.md`（路由匹配规则）、`analysis.md`（0–10 分制初筛 Rubric）与 `enrichment.md`（本地化摘要与技术要点输出模板），内置 `tech-news`、`tech-blog`、`finance-news`、`ai-creator` 等开箱模板。
2. **七阶段精密降噪与配额平衡管道**：
   - 完整贯穿 **多源采集（~10 类信源）→ Profile 动态路由 → 0–10 Rubric 阈值过滤 → 跨信源同题合并去重 → 配额平衡与历史查重（`history_search`）→ 联网背景增强 → 多渠道投递**，从架构上防止单一热门话题或高频频道挤占整份日报的篇幅。
3. **丰富信源插件与低成本模型鉴权**：
   - 覆盖 RSS/Atom、Hacker News、Reddit、GitHub Releases/Trending、X (Twitter)、Telegram、OpenBB、GDELT 与 Google News；支持接入 Claude、GPT、Gemini、DeepSeek 及本地 [[Ollama]]，并支持通过 `openai-chatgpt` OAuth 直接复用现有 ChatGPT Plus/Pro 订阅。
4. **CLI + MCP + Agent Skill 三位一体接入**：
   - 既可作为定时 CLI 任务（`uv run horizon`）自动产出 Markdown / GitHub Pages / Webhook / 邮件 / 微信推送，也可通过 **MCP** 或 `npx skills add` 挂载为 AI 助手（Claude Code、[[OpenCode]]、[[OpenClaw]]）按阶段调度的外部情报子系统。
5. **与同类工具对比**：
   - **相比于 [[GPT-Researcher]]**：`GPT-Researcher` 聚焦“针对单一命题的深水区多智能体综述研究”；`Horizon` 则定位于**周期性、多信源、强结构化 Rubrics 过滤与配额治理的自动化每日情报流水线**。

---

## 🛠️ 快速上手与配置

```bash
# 1. 克隆项目并使用 uv 安装 Python 依赖
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
uv sync

# 2. 运行交互式配置向导，生成初始 data/config.json
uv run horizon-wizard

# 3. 抓取过去 24 小时信源并生成结构化中英双语简报（输出至 data/summaries/）
uv run horizon --hours 24
```

```bash
# 作为通用 Agent Skill 安装到 Claude Code / Codex / OpenCode（需 Node.js 22.20+）
npx skills add Thysrael/Horizon --skill horizon -g
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：技术团队每日 AI/工程情报雷达、个人知识库每日自动简报采集底座、需要严格控制信息信噪比与多频道配额的自动化新闻综述系统。
- **潜在不足 / 局限性**：全链路经过路由、0–10 评分、去重与联网 Enrichment 多轮 LLM 调用，当订阅源数量庞大时 Token 消耗与单次流水线耗时需通过 `--hours` 窗口与粗筛阈值合理收敛。
- **个人评估结论**：**极佳的“配置即编辑部”AI 简报工程范本**（MIT，★ 20k+）。把“筛选标准（Rubric）与输出格式”外置为可版本化的 Markdown Profile，为构建垂直领域自动情报 Agent 提供了高度可复用的流水线架构。
