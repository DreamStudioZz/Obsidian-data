---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Evaluation-and-Ops"
github: "https://github.com/BitterSecurity/Decepticon"
stars: "18k+"
license: "Apache-2.0"
date_added: 2026-12-17
---

# 📦 Decepticon

> **一句话简介**：开源的**企业级自主红队渗透测试智能体平台**，采用双网络硬件级隔离、持久化 tmux 交互式终端、`dynamic-spawn` 按需容器调度与 Neo4j 双宿攻击知识图谱，驱动 16 个分阶段红队专家 Agent 执行真实多跳杀伤链（Kill Chain）而非表面端口扫描。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/BitterSecurity/Decepticon) |
| **技术栈** | Python / LangGraph / LiteLLM / PostgreSQL / Neo4j / Docker Compose / Kali Sandbox（正推进 Rust 重构） |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[REA]], [[Security-Audit-Skill]], [[Promptfoo]], [[LangGraph]], [[LiteLLM]] |

---

## 🚀 核心特性与亮点

1. **双平面双网络严格隔离 + 按需动态容器编排（ADR-0006）**：
   - 将 **管理平面（`decepticon-net`）**（[[LiteLLM]]、PostgreSQL、Skillogy、[[LangGraph]]）与 **Kali 沙箱执行平面（`sandbox-net`）**（沙箱、C2 与靶标环境）物理分离，仅 **Neo4j** 双宿跨越两网，用于把沙箱侧采集的资产与路径沉淀为全局攻击知识图谱；
   - **Dynamic-Spawn 机制**：重型专项工具（BloodHound CE、Sliver C2、基于 [[REA]] 的 Ghidra 逆向工作负载）平时零占用，仅当编排器显式调用 `ops_start(...)` 时按需拉起。
2. **原生持久化 `tmux` 交互式 Shell 驱动**：
   - 打破普通 Agent 只能执行单发无状态命令的局限，所有渗透工具在持久化 `tmux` 会话中运行，配合自动提示符检测实现与 `msfconsole`、`sliver-client`、`evil-winrm` 等全交互式 REPL 的连续多步会话操控。
3. **16 角色杀伤链智能体集群与分级成本路由**：
   - 按侦察、漏洞研究、利用、后渗透、AD 域控、云环境、智能合约、二进制逆向与蓝队监测（Blue Cell）划分为 **16 个专家 Agent**，每个目标独立分配干净上下文窗口避免噪音漂移；
   - 基于 [[LiteLLM]] 凭据感知降级链提供 `eco`（默认按角色高低配混用）/ `max`（全量旗舰模型）/ `test`（全轻量模型）三档配置，支持主流云 API、订阅 OAuth 及本地 Ollama。
4. **支持 Claude Code / Codex MCP 无缝挂载 & 自托管 Web 工作台**：
   - 提供原生交互式 CLI（`/plan`、`/mode red`、`/mode blue`、`/sessions`）、可直连 Claude Code/Codex 的 MCP Server，以及集成终端、浏览器、Ghidra 与 BloodHound 实况回放的自托管 Web 预览工作台。

---

## 🛠️ 快速上手与配置

### 1. 一键安装与服务编排启动（需 Docker + Compose v2）

```bash
# macOS / Linux / WSL2
curl -fsSL https://decepticon.red/install | bash
decepticon onboard   # 交互式配置模型厂商、API Key 与 eco/max 档位
decepticon           # 拉起核心 Docker 栈并进入交互式终端 CLI
```

```powershell
# Windows (PowerShell 原生)
irm https://decepticon.red/install.ps1 | iex
decepticon onboard
decepticon
```

### 2. 常见交互与源码二次开发模式

```text
# 终端 CLI 内切换红蓝模式或规划模式
/plan
/mode red
/mode blue
/sessions
```

```bash
# 本地源码开发与热重载（Dogfood）
git clone https://github.com/BitterSecurity/Decepticon.git
cd Decepticon && make dogfood
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：企业内网授权红蓝对抗演练（Purple/Red Teaming）、CTF/靶场自动化攻防验证、结合“Offensive Vaccine（攻击 $\rightarrow$ 防御 $\rightarrow$ 验证）”闭环自动校验安全加固有效性的安全工程团队；
- **潜在不足 / 局限性**：必须配合严格的授权范围（RoE，Rules of Engagement）与独立隔离靶场网络使用，严禁对未授权公网目标运行；完整 Docker 栈（含 Neo4j、PostgreSQL、Kali 与按需拉起的 Ghidra/BloodHound）对宿主机内存有一定要求，且项目当前处于向 Rust 全面迁移的快速迭代期；
- **个人评估结论**：**建议安全与 DevSecOps 团队作为授权红队自动化底座重点评估**，其双网隔离架构、`tmux` 交互式控制及与 [[REA]] 的逆向协同设计非常值得借鉴。
