---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/ccch1mneyyy/dsh-Go"
stars: "75k+"
license: "AGPL-3.0"
date_added: 2026-12-28
---

# 📦 dsh-Go

> **一句话简介**：面向移动端与桌面的多编码智能体远程控制与统一客户端（基于 Dart/Flutter），通过 **Client-Engine 分离架构、加密局域网 QR/SSH 隧道与高危动作显式审批队列**，让开发者在手机上安全遥控桌面端的 [[DeepSeek-Harness]]、Claude Code、Codex 等 AI 编程代理。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/ccch1mneyyy/dsh-Go) |
| **技术栈** | Dart / Flutter / SSH & Encrypted LAN Gateway / [[DeepSeek-Harness]] (`dsh-tui`) |
| **许可证** | AGPL-3.0 |
| **相关关联** | 关联专题: [[DeepSeek-Harness]], [[OpenClaw]], [[Orca]], [[T3-Code]], [[OpenShell]] |

---

## 🚀 核心特性与亮点

1. **Client-Engine 严格解耦与双模运行**：
   - `dsh-Go` 本身定位为纯粹的跨平台交互控制端（iOS / Android / Desktop），底层代码理解、文件修改与工具调度交由桌面宿主机或本地运行的 [[DeepSeek-Harness]]（DSH）、Claude Code、Codex 或 Antigravity 等执行引擎完成。
   - 支持 **Remote Host 模式**（重型构建、Shell 测试与文件改写留在桌面主力机，手机端负责指令下发与进度审批）与 **On-Device 本地模式**自由切换。
2. **去中心化直连 + 加密 QR / SSH 安全配对**：
   - Prompt 推理请求直连用户自配的模型渠道（Model Channels），不经第三方云端中继站转发；手机与桌面宿主机之间通过**加密局域网网关扫码（QR Code）**或 **SSH 隧道配置**建立端到端控制通道。
3. **高危操作显式审批队列（Explicit Approval Queue）**：
   - 针对自主编程代理在无人值守场景下的破坏性风险，将 Shell 命令执行与本地文件写入操作统一拦截并推入移动端**显式审批队列**，必须由开发者在手机端点击确认后才放行执行。
4. **配套生态完整（`dsh-tui` & `dsh-go-market`）**：
   - 衔接终端用户界面插件 `dsh-tui` 与社区扩展市场 `dsh-go-market`（内置扩展安全风险检查机制），同时提供“极简模式（Simple Mode）”折叠复杂高级模块，兼顾新手开箱体验与极客控制深度。
5. **与同类工具对比**：
   - **相比于 [[Orca]] / [[T3-Code]]**：`Orca` 与 `T3 Code` 侧重桌面/云端多 Git Worktree 编码代理车队并行编排；`dsh-Go` 则专攻**移动便携遥控与人工审批闭环**，解决开发者离开工位后“随时审查并放行长程代理任务”的最后一公里。

---

## 🛠️ 快速上手与配置

```bash
# 1. 从 GitHub Releases 下载对应桌面端与移动端（iOS / Android）安装包
# https://github.com/ccch1mneyyy/dsh-Go/releases

# 2. 在桌面宿主机确认已安装对应 Agent CLI 依赖（如 DeepSeek Harness / Node 运行时）
# 启动桌面端 dsh-Go Host 并进入 Model Channels 配置模型 API Key
```

```text
# 移动端与桌面端安全配对流程：
# 1. 桌面端开启 Remote Host 监听并生成加密 LAN 配对二维码（或配置 SSH Profile）
# 2. 手机端打开 dsh-Go 扫描二维码完成配对
# 3. 下发编程任务，当 Agent 触发 Shell 命令或文件写操作时，在 Explicit Approval Queue 中逐条审查并批准
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：独立开发者或工程师在通勤/离开电脑时，远程盯盘桌面端跑着的长程重构、测试修复或实验训练代理，安全审批高危命令行动作。
- **潜在不足 / 局限性**：采用 **AGPL-3.0** 协议，若企业计划基于源码二次开发并作为内部 SaaS 远程控制面提供网络服务，需重点评估开源传染性合规边界；移动端强依赖宿主机的持续在线与网络可达性（LAN 或 SSH 穿透）。
- **个人评估结论**：**极客级移动遥控 Coding Agent 的现象级客户端**（★ 75k+）。将“重执行留给桌面宿主机、重审批交给随身移动端、零第三方中继”的工程设计落到了实处。
