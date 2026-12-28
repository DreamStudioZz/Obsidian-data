---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/Panniantong/Agent-Reach"
stars: "120k+"
license: "MIT"
date_added: 2026-12-28
---

# 📦 Agent-Reach

> **一句话简介**：为 AI 编程智能体（Claude Code、Cursor、Windsurf、[[OpenClaw]] 等）提供 **零 API 费用的全网多平台只读与检索统一路由层**，通过优先级后端路由表、原生上游 CLI 直调与本地凭证隔离，让 Agent 一条命令安全读取 14+ 技术与社交平台内容。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/Panniantong/Agent-Reach) |
| **技术栈** | Python / `uv` / CLI + `SKILL.md` / MCP / `yt-dlp` / `gh` / Jina Reader / Exa |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[OpenClaw]], [[Firecrawl]], [[Crawl4AI]], [[FastMCP]] |

---

## 🚀 核心特性与亮点

1. **去中心化优先级路由表（Priority Routing Table）**：
   - 不同于把单一爬虫逻辑硬编码进 Agent 工具的做法，`Agent-Reach` 将每个平台抽象为有序的**多后端优先级路由表**。当某平台因反爬策略升级导致主后端失效时，只需更新底层路由映射，上层 Agent 的 `SKILL.md` 与调用提示词无需任何改动即可无缝切换。
2. **直接上游调用 + 零代理拦截**：
   - 运行时并不充当所有流量的重量级中间代理，而是负责安装、体检并编排成熟开源 CLI（如 `yt-dlp`、`gh` CLI、`bili-cli`、`rdt-cli`、`twitter-cli`、Jina Reader `r.jina.ai`、Exa 与 `feedparser`），由智能体直接以标准子命令 `agent-reach <channel> <action>` 触发。
3. **14+ 平台开箱覆盖与零配置分层**：
   - **免 Key 零配置通道**：GitHub（仓库/Issue/PR）、YouTube（检索与字幕提取）、通用网页（Jina Reader 转干净 Markdown）、RSS/Atom、V2EX 热榜与语义网页搜索；
   - **需认证的社交/媒体通道**：Twitter/X、Reddit、Bilibili、小红书、微博、雪球及小宇宙播客（集成 Groq Whisper 转录），通过本地 Cookie/Session 导入接入。
4. **本地凭证隔离与离线自检（`agent-reach doctor`）**：
   - 所有 Cookie 与 Token 仅保存在用户本机 `~/.agent-reach/` 目录，绝不托管明文密码或偷读浏览器钥匙串；内置 `agent-reach doctor` 在不发外网请求的前提下离线校验通道就绪状态与当前激活的路由后端，同时提供 `SKILL.md` 与 MCP 服务（支持本地与 OAuth 远程 MCP）双接入形态。
5. **与同类工具对比**：
   - **相比于 [[Firecrawl]] / [[Crawl4AI]]**：后两者主打通用网页批量爬取、反爬渲染与 RAG 文档清洗；`Agent-Reach` 更聚焦**编码智能体终端会话中的跨平台即时信息检索**（视频字幕、GitHub Issue、社区讨论串与社交帖），且以统一轻量 CLI + `SKILL.md` 形态零 API 费接入。

---

## 🛠️ 快速上手与配置

```bash
# 1. 官方推荐：直接在 Claude Code / Cursor 中让 Agent 读取安装说明自动配置
# Install Agent Reach: https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md

# 2. 手动通过 uv 安装（注意：切勿使用 PyPI 上的同名无关包 pip install agent-reach）
uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip
agent-reach setup

# 3. 诊断所有通道状态与路由配置
agent-reach doctor
agent-reach channels
```

```bash
# 常用通道调用示例
agent-reach github search "agent reach" --limit 2
agent-reach youtube subtitle "https://www.youtube.com/watch?v=VIDEO_ID" --lang en
agent-reach read https://www.v2ex.com/t/1253999

# 按需启用并绑定本地登录态（不保存账号密码）
agent-reach add reddit
agent-reach login reddit
agent-reach reddit search "local llm" --limit 5
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：AI 编程助手深度调研开源仓库 Issue、拉取 YouTube/B 站技术分享字幕、追踪社区动态或构建本地个人研究 Agent 时的“外网触手层”。
- **潜在不足 / 局限性**：高度依赖各上游社区非官方 CLI 与公开页面结构，在强风控社交平台（如 X、小红书）上仍需用户周期性刷新本地 Cookie，且仅定位为**只读信息检索**而非写操作自动化或大规模合规数据抓取。
- **个人评估结论**：**编码智能体时代高性价比的“免 API 联网外挂”**（MIT，★ 120k+）。将脆弱的平台抓取逻辑下沉为可热替换的路由表与健康探活工具，极大降低了维护私有爬虫 MCP 的工程成本。
