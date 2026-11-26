---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/NousResearch/hermes-agent"
stars: "266.1k+"
license: "MIT"
date_added: 2026-11-26
---

# 📦 Hermes-Agent

> **一句话简介**：Nous Research 开源的“自进化（Self-Improving）”自主智能体框架，通过内置学习闭环实现经验自动沉淀为可复用 Skills、跨会话 FTS5 全文记忆检索与多平台统一网关，可零代码锁定运行在任意云端或本地推理后端。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/NousResearch/hermes-agent) |
| **技术栈** | Python / FTS5 SQLite / TUI / MCP / Multi-Backend Sandbox (Docker, SSH, Modal, Daytona) |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[OpenClaw]], [[Letta]], [[DeepAgents]], [[Ollama]], [[vLLM]] |

---

## 🚀 核心特性与亮点

1. **内置闭环学习与 Skill 自动蒸馏（Closed Learning Loop）**：
   - 与传统每次会话“从零开始”的静态 Agent 不同，`Hermes-Agent` 在完成复杂多步任务后能够主动反思并自动生成、更新标准化技能文件（兼容 `agentskills.io` 开放规范，存储于 `~/.hermes/skills/`）；
   - 通过周期性自我提示（Periodic Nudges）将用户偏好、项目规范与关键经验写入持久化记忆文件（如 `MEMORY.md` / `USER.md`），实现“越用越懂你”且无需修改模型权重。
2. **跨会话记忆与混合用户画像（FTS5 + Honcho）**：
   - 采用 SQLite FTS5 全文检索结合 LLM 自动摘要机制，跨数百个历史会话精准召回上下文；
   - 支持集成 Honcho 辩证用户建模，持续提炼用户工作习惯、技术栈约束与交互风格。
3. **多通道统一网关与原生定时自动化**：
   - 单一网关进程（`hermes gateway`）即可同时接入 Telegram、Discord、Slack、WhatsApp、Signal 与本地 CLI / TUI，支持语音备忘录转录与跨平台会话连续性；
   - 内置 Cron 调度器，支持用自然语言配置无人值守的每日巡检、日报汇总与夜间备份并投递至指定 IM 通道。
4. **全场景执行后端与极低上下文子代理委派**：
   - 原生支持 6 种终端执行后端（Local、Docker、SSH、Modal、Daytona、Vercel Sandbox），其中 Modal / Daytona 支持闲置休眠与按需唤醒，大幅降低长期驻留成本；
   - 支持派生独立子智能体并行处理任务，并可通过 Python RPC 脚本将多步工具链折叠执行，避免中间结果污染主会话上下文窗口。
5. **与同类工具对比**：
   - **相比于 [[OpenClaw]]**：两者均支持多 IM 通道与本地/云端常驻运行，但 `Hermes-Agent` 更强调**“经验到 Skill 的自动蒸馏闭环”**、FTS5 历史会话召回及面向下一代工具调用模型训练的批量轨迹生成（Batch Trajectory Generation）；
   - **相比于 [[Letta]]**：`Letta` 侧重底层有状态运行时与分层记忆 API 抽象；`Hermes-Agent` 则提供开箱即用的 TUI、跨平台 IM 网关、定时任务与标准化 `agentskills.io` 技能生态。

---

## 🛠️ 快速上手与配置

### 1. 一键安装（Linux / macOS / WSL2 / Windows）

```bash
# Linux / macOS / WSL2
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

```powershell
# Windows 原生 PowerShell（无需 WSL）
iex (irm https://hermes-agent.nousresearch.com/install.ps1)
```

### 2. 初始化模型、工具与消息网关

```bash
# 运行交互式初始化向导（配置 Nous Portal / OpenRouter / OpenAI / Ollama 等）
hermes setup

# 启动带多行编辑与斜杠补全的交互式 TUI
hermes

# 随时无痛切换底层大模型或推理网关
hermes model

# 从技能库安装扩展技能（遵循 agentskills.io 规范）
hermes skills install official/security/1password

# 配置并启动跨平台 IM 网关（Telegram / Discord / Slack 等）
hermes gateway setup
hermes gateway

# 运行环境诊断与状态检查
hermes doctor
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：
  - 个人及小团队的 7×24 小时研发/运维数字分身（通过 Telegram/Slack 远程驱动云端 VPS 或容器执行巡检、脚本修复与定时日报）；
  - 需要跨周、跨月持续累积领域规范与私有操作 SOP 的长周期知识工作流；
  - 大模型后训练团队利用其轨迹生成与压缩能力收集真实多步 Tool-Calling 样本。
- **潜在不足 / 局限性**：
  - 赋予其系统级 Shell、Cron 与持久记忆写入权限后，若长期运行在公共群聊或不可信外部输入源下，存在提示词注入污染 `MEMORY.md` 或自动生成错误 Skill 的风险；
  - Windows 原生环境内置的 `uv.exe` 可能被部分安全软件误报，需按官方指引加入目录白名单或校验签名。
- **个人评估结论**：**建议引入评估（status/evaluating）**。`Hermes-Agent` 在“持久记忆 + Skill 自蒸馏 + 多后端无服务器沙箱”上的工程闭环非常成熟，代表了自主个人与团队助理从“一次性对话工具”迈向“可成长系统”的关键演进方向。
