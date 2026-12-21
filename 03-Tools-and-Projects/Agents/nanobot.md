---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/HKUDS/nanobot"
stars: "50.9k+"
license: "MIT"
date_added: 2026-12-21
---

# 📦 nanobot

> **一句话简介**：香港大学数据智能实验室（HKUDS）开源的**超轻量个人 AI 智能体框架**，仅用约 **3,500–4,000 行干净 Python 代码**实现完整 Agent 循环、15+ 即时通讯通道网关、Stdio/HTTP MCP 接入、持久记忆与 Cron 定时调度。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/HKUDS/nanobot) |
| **技术栈** | Python / Asyncio / WebUI & TUI / MCP (Stdio & HTTP) / Multi-IM Channels |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[OpenClaw]], [[Hermes-Agent]], [[FastMCP]], [[Pi-Agent]], [[LiteLLM]] |

---

## 🚀 核心特性与亮点

1. **~4,000 行代码的极简研究友好架构**：
   - 将庞杂的企业级智能体概念收敛至 `nanobot/` 清晰模块：`agent/loop.py`（*Perceive → Think → Act* 主循环）、`providers/`（统一路由与回退）、`channels/`（通道隔离）、`tools/`（MCP 动态注册）与 `subagent.py` / `cron/`（异步后台任务）；
   - 代码高度通透，开发者可在几小时内通读全库并按业务需求自由裁剪。
2. **统一多模型与全平台 IM 消息网关**：
   - 开箱兼容 OpenRouter、Anthropic、OpenAI、Gemini、DeepSeek、Groq 以及本地 [[vLLM]]、[[Ollama]] 与 LM Studio；
   - 原生集成 **15+ 通讯通道**（Telegram、Discord、Slack、WhatsApp、飞书 Feishu、微信、Email、Mattermost 等），支持多会话环境并发隔离运行。
3. **全界面交互 + 记忆与自动化闭环**：
   - 自带可调节多窗格 WebUI、终端 TUI、单次 CLI 与后台常驻 Gateway；
   - 支持本地 Stdio 与远程 HTTP MCP Server 扩展工具集，并内建持久会话记忆（`Memory & Dream`）、`@` 跨会话上下文链接以及 Cron / Heartbeat 周期性任务触发。
4. **与同类工具对比**：
   - **相比于 [[OpenClaw]]**：`OpenClaw` 功能庞大且生态覆盖极广但配置与代码复杂度更高；`nanobot` 以极简 Python 核心复刻个人网关与多 IM 触达能力，安装启动与二次定制门槛显著更低；
   - **相比于 [[LangGraph]] / [[CrewAI]]**：后者偏向开发后台图编排或团队协作 SDK，`nanobot` 直接交付“装好即用的个人多通道助手 + WebUI + 定时守护进程”。

---

## 🛠️ 快速上手与配置

```bash
# 方式 1：从 PyPI 一键安装（推荐在虚拟环境或 uv 工具隔离环境中运行）
python -m pip install nanobot-ai
# 或使用 uv:
uv tool install nanobot-ai

# 启动内置 WebUI 工作台
nanobot webui
```

```bash
# 方式 2：源码可编辑安装（适合深入阅读与改造 agent/loop.py）
git clone https://github.com/HKUDS/nanobot.git
cd nanobot
python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\Activate.ps1
python -m pip install -e .
nanobot webui
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：希望零臃肿搭建个人跨端 AI 助手（打通飞书/微信/Telegram/Slack 与本地文件/MCP 工具）、或高校与工程团队需要一个可读性强、易于做 Agent 算法/记忆实验的基座；
- **潜在不足 / 局限性**：主打单人及轻量工作台场景，缺乏面向大型企业多租户 RBAC、预算原子锁与 K8s 弹性控制面（企业多智能体治理可对比评估 [[Paperclip]] 或 [[TrueForge]]）；
- **个人评估结论**：**极简主义 Agent 工程典范，推荐引入作为个人生产力网关或教学/原型开发底座**。
