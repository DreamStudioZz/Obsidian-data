---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/stablyai/orca"
stars: "153k+"
license: "MIT"
date_added: 2026-12-04
---

# 📦 Orca

> **一句话简介**：由 Stably AI 开源的跨平台**多智能体并发编排 IDE 与隔离运行时底座（Agent Development Environment）**，支持复用自有订阅同时调度多支 Claude Code、Codex、Grok 等编程智能体，内置 Git Worktree 物理隔离、SSH 透明远程运行时、Ghostty 级 WebGL 终端与 Headless CLI。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/stablyai/orca) |
| **技术栈** | Electron / React + Vite / Node.js & TypeScript (RPC + WebSocket) / WebGL Terminal / Git Worktree / SSH |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[T3-Code]], [[Superpowers]], [[Claude-Mem]], [[Cline]], [[OpenClaw]], [[CLI-Anything]] |

---

## 🚀 核心特性与亮点

1. **Git Worktree 原生隔离与并行舰队管理**：
   - 针对同时运行多个编程智能体时极易互相覆盖工作区文件的问题，Orca 原生把任务执行单元绑定到独立的 **Git Worktree**（通过 UI 或 `orca worktree create` 拉起）；
   - 每个 Agent 在独立目录与分支下运行测试、修改代码，并支持集中式 Diff 审查、子工作树派发及标签页状态跟踪，避免开发主干被污染。
2. **SSH 透明扩展与 `orca-ide serve` 远程常驻**：
   - **原生 SSH 子系统**：直接读取本地 `~/.ssh/config`（支持 `ProxyJump` 与 `Include`）并校验 OpenSSH `known_hosts`，首次连接自动在远端引导轻量运行时，使文件系统、Git 操作与 PTY 终端在云主机执行而本地保持丝滑交互；
   - **Headless 远程守护模式**：在 Linux 服务器或云 VM 上通过 `orca-ide serve --port <port>` 启动常驻服务端，搭配加密可吊销配对令牌与 Tailscale 内网穿透，支持桌面端与 React Native 移动伴侣端随时重连、合盖不掉线。
3. **Ghostty 级 WebGL 终端、Agent 自驱 CLI 与插件生态**：
   - **高性能终端引擎**：基于 WebGL 渲染、支持无限分屏与跨重启持久化回滚缓冲，流畅承载 TUI 编程代理（如 Claude Code、Codex）；
   - **程序化 `orca` CLI**：提供 `orca status --json`、`orca worktree create`、`orca tab list --json`、`orca snapshot --json` 等指令，不仅供人工脚本调度，也可让外层主控 Agent 自主创建/观测子代理工作区及内嵌浏览器；
   - **插件市场（`orca-plugins`）**：支持通过 `stablyai/orca-plugins` 或社区仓库（`Settings → Plugins → Add marketplace`）扩展工作流工具、主题与自动化集成。
4. **与同类工具对比**：
   - **相比于 [[T3-Code]]**：`T3-Code` 主打 Effect TS + SQLite + `libghostty-vt` 轻量守护进程与 DPoP 远程控制；`Orca` 生态体量更庞大（153k+ Stars），提供更完整的 Electron/React 桌面 IDE 体验、内嵌可编程浏览器控制原语、`orca-plugins` 插件市场以及基于 `~/.ssh/config` 的即插即用远程 Worktree 引导；
   - **相比于 [[Cline]] / [[Continue]]**：`Cline` 与 `Continue` 聚焦单 IDE 窗口内的交互式编程辅助；`Orca` 定位为统管多 CLI 智能体并发作业的“舰队指挥台（ADE）”。

---

## 🛠️ 快速上手与配置

### 1. 安装桌面端并启用 `orca` CLI

```bash
# macOS (Homebrew Cask)
brew install --cask stablyai/orca/orca

# Arch Linux (AUR)
yay -S stably-orca-bin

# 或通过 npm 全局安装 / 源码开发模式启动
npm install -g @stablyai/orca
```

> **提示**：安装桌面应用后需在 `Settings → General → Orca CLI` 中注册命令行入口，再通过终端验证：

```bash
command -v orca
orca status --json
```

### 2. 创建隔离 Worktree 并发调度 & 远程常驻服务

```bash
# 为新任务拉起隔离的 Git Worktree 实例
orca worktree create

# 查看当前标签页与智能体运行时结构化状态
orca tab list --json
orca snapshot --json

# 在云主机/远程 Linux 工作站启动 Headless 常驻服务（建议置于 Tailscale 内网后）
orca-ide serve --port 4040
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：同时调度 3–10+ 个 Claude Code / Codex / Grok 实例并行开发多个 Feature 或修复多条 Bug 链路的团队与高阶工程师；需要本地审阅 Diff、但把重型编译与测试算力放在远程 Linux 服务器/云主机的研发流水线；
- **潜在不足 / 局限性**：桌面主壳基于 Electron + React/Vite 构建，本地同时开启大量 WebGL 终端与内嵌浏览器标签页时内存占用高于纯终端方案（重负载建议下沉至 `orca-ide serve` 远端运行）；官方插件规范与企业 SSO 权限管控仍在快速演进中；
- **个人评估结论**：**强烈建议引入**作为多智能体并行编程与远程 Worktree 隔离编排的核心工作台，配合 [[Superpowers]] 工作流规范与 [[Claude-Mem]] 跨会话记忆可发挥最大协同威力。
