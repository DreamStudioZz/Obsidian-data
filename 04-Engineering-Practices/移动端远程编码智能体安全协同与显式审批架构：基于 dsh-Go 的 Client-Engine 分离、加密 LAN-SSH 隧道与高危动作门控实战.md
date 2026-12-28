---
tags:
  - ai-practice
  - engineering
  - architecture
domain: "Agent设计"
difficulty: "中等"
date_added: 2026-12-28
---

# 💡 移动端远程编码智能体安全协同与显式审批架构：基于 dsh-Go 的 Client-Engine 分离、加密 LAN-SSH 隧道与高危动作门控实战

> **核心摘要**：长程自主编码任务（大型重构、全量单测、代码审查）往往持续数十分钟，开发者离开电脑后既希望随时查看进度与纠偏，又不敢把本地 Shell 与文件写入权限完全无人值守放行，也不愿将代码与凭证托管给第三方云端中继。基于 **[[dsh-Go]]** 的**Client-Engine 分离 + 加密局域网/SSH 直连 + 移动端显式审批队列（Explicit Approval Queue）**架构，可在保障本地资产不出域的前提下完成移动端安全协同闭环。

---

## 🎯 业务/技术背景与痛点

1. **长程编程代理“离开工位即失联”**：
   - 本地运行的 [[DeepSeek-Harness]]、Claude Code 或 Codex 在遇到关键架构歧义或环境报错时会阻塞等待输入，导致开发者离开电脑期间算力空转。
2. **远程控制方案的中继泄密与高危误操作风险**：
   - 若通过第三方 Web 中继暴露本地 Terminal，源码上下文、API Key 与 Shell 会话面临泄露风险；而若为图省事直接开启 `--dangerously-skip-permissions` 全自动放行，Agent 一旦误删目录或强推分支将造成不可逆损失。
3. **多套 Agent 工具操作割裂**：
   - 团队或个人同时使用 DeepSeek Harness、Claude Code 与 Codex，各自拥有不同的终端 UI 与配置路径，移动端缺乏统一调度入口。

---

## 🏗️ 架构设计与解决方案

采用 **移动交互控制面（Client）与宿主机执行引擎（Engine）物理分离 + 加密直连通道 + 高危操作阻塞审批门控** 架构：

```mermaid
flowchart LR
    M["移动端 dsh-Go Client<br/>(Flutter App / Simple Mode)"] <-->|"加密 LAN QR 网关 / SSH 隧道<br/>(无第三方云端中继)"| H["桌面宿主机 Remote Host"]
    H --> ENG["Agent 执行引擎<br/>(DeepSeek Harness / Claude Code / Codex)"]
    ENG -->|"Prompt 推理直连"| LLM["自配 Model Channels<br/>(云端 API / 本地 Magnitude-Ollama)"]
    ENG -->|"触发 Shell / 文件写入"| Q{"Explicit Approval Queue<br/>高危动作阻塞队列"}
    Q -->|"推送差分与命令至手机端"| M
    M -->|"人工确认 Approve / Reject"| Q
    Q -->|"仅批准后放行"| OS["宿主机本地文件系统 & Shell"]
```

### 核心工程方案拆解：

1. **Client-Engine 严格解耦（重执行留在宿主机，轻控制装进口袋）**：
   - 手机端仅承载会话交互、状态订阅与审批决策；真正的 Git 仓库读写、依赖编译与单测执行全部保留在拥有完整工具链的桌面宿主机（Remote Host Mode）中，避免移动端算力与环境受限。
2. **零第三方中继的端到端直连（LAN QR + SSH Profile）**：
   - 语言模型请求从宿主机或客户端直达用户在 `Model Channels` 中配置的 API 网关，不经过任何外部 SaaS 中转服务器；跨设备配对通过局域网加密二维码或标准 SSH 隧道完成。
3. **高危副作用操作强制进队审批（Explicit Approval Queue）**：
   - 将只读探索（搜索、读文件）与有副作用操作（Shell 命令执行、本地文件写入）明确分层；后者自动挂起并推送至移动端显式审批队列，必须经人工确认后方可执行，同时结合 `dsh-go-market` 的扩展风险校验机制防堵恶意插件。

---

## 💻 关键代码 / 配置 / 接入流程

```text
# 1. 宿主机侧准备（以接入 DeepSeek Harness 为例）
#    - 安装桌面端 dsh-Go 与配套终端组件 dsh-tui（https://github.com/ccch1mneyyy/dsh-Go/releases）
#    - 确认宿主机 Node / DSH CLI 运行时可用
#    - 在 Model Channels 中录入自有模型端点（支持云端 API 或本地 Magnitude / Ollama OpenAI 兼容网关）

# 2. 安全配对与遥控闭环
#    Step A: 桌面端启用 Remote Host 监听，生成加密 LAN 配对二维码（跨网段场景切换 SSH Profile）
#    Step B: 手机端打开 dsh-Go 扫码配对，可切换 Simple Mode 聚焦核心任务流
#    Step C: 下发长程重构任务；当 Agent 请求执行 Shell 测试或修改核心配置文件时，
#            手机端 Explicit Approval Queue 弹出具体命令/Diff，人工点击 Approve 后继续推进
```

---

## ⚠️ 生产环境踩坑与避坑指南

1. **坑点 1：在公网咖啡厅 Wi-Fi 或不受信网络环境下暴露未加密 LAN 端口**
   - **避坑方案**：跨局域网或处于公共 Wi-Fi 时，务必禁用裸 LAN 广播并切换至 **SSH 密钥认证隧道**或企业内网 WireGuard/Tailscale 组网，确保控制信令全程受密钥保护。
2. **坑点 2：企业二次分发改造忽略 AGPL-3.0 协议合规义务**
   - **避坑方案**：`dsh-Go` 采用 **AGPL-3.0** 开源许可；若仅作个人或团队内部本地部署使用可放心落地，若计划修改源码并对外提供网络服务（SaaS/内部平台分发），需确保遵循 AGPL-3.0 源码公开要求，或与企业法务对齐边界；核心代码仓还应叠加 [[OpenShell]] 或 Git Worktree（参见 [[Orca]] / [[T3-Code]]）做执行态二次隔离。

---

## 🔗 关联项目与引用

- 相关工具: [[dsh-Go]], [[DeepSeek-Harness]], [[Orca]], [[T3-Code]], [[OpenShell]], [[Magnitude]], [[Ollama]]
- 参考资料 / 原文链接:
  - [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)
