---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/pingdotgg/t3code"
stars: "80k+"
license: "MIT"
date_added: 2026-12-01
---

# 📦 T3 Code

> **一句话简介**：由 Ping Labs（Theo Browne 团队）开源的**跨平台编程智能体统一控制面与 Harness 界面**，基于 Effect TS、SQLite 与 `libghostty-vt` 构建，在不绑定单一模型或转售 Token 的前提下，将 Claude Code、Codex、Cursor 等本地终端智能体统一纳管至桌面端、Web 端与移动端，并提供线程级 Git Worktree 隔离与加密远程控制。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/pingdotgg/t3code) |
| **技术栈** | TypeScript / Effect TS / SQLite / `libghostty-vt` / Electron / Web & Mobile |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Superpowers]], [[Cline]], [[Aider]], [[OpenHands]], [[OpenClaw]] |

---

## 🚀 核心特性与亮点

1. **去中心化服务端与多端同步控制面（`apps/server` + `t3 service`）**：
   - 刻意不做模型推理或重型 IDE，而是将重算力与本地代码执行留在宿主机后台守护进程（`t3 serve` / `t3 service`）中；
   - 基于 **Effect TS** 编写强类型异步编排引擎（`Orchestrator.ts`）与过程生命周期管理，配合本地 **SQLite** 持久化线程状态、工作树映射与对话上下文，让 Electron 桌面端、Web 浏览器与移动端实时同步同一任务状态。
2. **BYOS 与多智能体驱动抽象（`builtInDrivers.ts`）**：
   - 坚持 **Bring Your Own Subscription（自带订阅）** 原则，通过模块化 Provider/Driver 适配器直接调用开发者本地已认证的 Claude Code、Codex、Cursor 及 ACP 兼容智能体；
   - 内嵌 Ghostty 抽取的高性能终端仿真库 **`libghostty-vt`**，流畅渲染并发 Agent 产生的海量 ANSI 日志流而不掉帧。
3. **线程级 Git Worktree 隔离与一键 PR 流（`GitVcsDriverCore.ts`）**：
   - 支持为每个并行任务线程自动拉起独立的 Git Worktree（`t3 thread start --worktree`），彻底避免多智能体同时修改同一工作目录导致的文件冲突；
   - 自动记录变更检查点与统一 Diff，支持在控制面中直接审阅差异、提交并推送 PR。
4. **多模式安全远程访问（LAN / Tailscale / DPoP T3 Connect）**：
   - 支持局域网直连（`--lan`）、一键拉起 Tailscale 隧道（`--tailscale-serve`），以及基于 **DPoP（Demonstrating Proof-of-Possession）** 密码学令牌的 T3 Connect 托管隧道，方便开发者在手机或异地设备上安全审批与接管本地工作站上的长程任务。
5. **与同类工具对比**：
   - **相比于终端原生单会话 CLI（Claude Code / Codex CLI）**：原生 CLI 缺乏多任务并发可视化、跨设备状态同步与自动 Worktree 调度；`T3 Code` 为其补齐了控制面与远程协作层；
   - **相比于云端沙箱型编程代理（[[OpenHands]] / 云端 IDE）**：`T3 Code` 保留本地开发机完整环境与现有账号订阅体系，兼具本地零额外 API 溢价与远程监看能力。

---

## 🛠️ 快速上手与配置

### 1. 安装桌面端或 CLI

```bash
# macOS (Homebrew)
brew install --cask t3-code

# Windows (Winget / Scoop)
winget install T3Tools.T3Code
scoop install extras/t3code

# 一键脚本或 Node.js 快速体验
curl -fsSL https://t3.codes/install.sh | sh
npx t3@latest
```

### 2. 启动后台服务、Worktree 线程与远程配对

```bash
# 1. 交互式初始化后台守护进程与远程接入选项
t3 up --yes

# 2. 注册并启动后台常驻服务（关窗不中断长程任务）
t3 service install
t3 service status

# 3. 在指定项目开启独立 Git Worktree 隔离线程
t3 thread start --worktree --provider claude-code --json

# 4. 生成一次性安全配对码 / Tailscale 远程访问链接
t3 pair --tailscale
# 或使用无头模式绑定 Tailscale 暴露服务
t3 serve --tailscale-serve
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：同时并行推进多个功能分支或 Bug 修复、需要在台式机/工作站上挂起长程编程任务并在移动端或笔记本远程审查 Diff 与确认审批的开发者与研发团队；
- **潜在不足 / 局限性**：作为控制面本身不提供硬隔离沙箱，底层安全边界仍取决于宿主机权限与目标 CLI（如可配合 [[OpenShell]] 或容器运行）；高并发开启过多 Worktree 会带来磁盘占用与依赖目录膨胀，需做好定期清理；
- **个人评估结论**：**强烈建议引入**作为终端编程智能体（Claude Code / Codex 等）的日常并发控制面与远程监控底座。
