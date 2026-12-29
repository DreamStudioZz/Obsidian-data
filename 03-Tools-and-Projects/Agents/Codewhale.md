---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/codewhale-hq/Codewhale"
stars: "41.3k+"
license: "MIT"
date_added: 2026-12-29
---

# 📦 Codewhale

> **一句话简介**：基于 **Rust（Ratatui TUI）** 打造的模型无关全平台编程智能体，以多 Crate 职责分离、五级权限模式、OS 原生沙箱（Seatbelt / `bubblewrap`）、**Side-Git 前后置快照**与不可变安全审计日志为核心特征。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/codewhale-hq/Codewhale) |
| **技术栈** | Rust / Ratatui (TUI) / macOS Seatbelt / Linux `bwrap` / Side-Git Snapshots |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[OpenCode]], [[Goose]], [[OpenShell]], [[Orca]], [[Aider]] |

---

## 🚀 核心特性与亮点

1. **模块化 Rust 多 Crate 安全内核**：
   - 将终端运行时与任务循环（`crates/tui`）、网络策略/DNS 与代理防绕过审计（`crates/net`）、工作区前后置快照（`crates/snapshot`）、路径越界及 `.git` 独占锁保护（`crates/util`）和受限外部命令探针（`crates/dependencies`）彻底拆分，避免单文件巨型 Agent 脚本的安全隐患。
2. **五级权限门控 + 原生 OS 级沙箱**：
   - 内置 *Ask*、*Accept Edits*、*Plan*、*Auto-Review*、*Full Access* 五种执行安全模式，并支持多智能体并行拆分复杂任务（Multi-Agent Fleets）；
   - 在 OS 内核层面按平台自动探测启用隔离沙箱：macOS 调用 **Seatbelt**，Linux 调用 **bubblewrap（`bwrap`）**，从操作系统层面阻断未授权越权读写。
3. **Side-Git 隔离快照与秒级无痕回滚**：
   - 不同于直接在用户当前 Git 仓库创建临时 Commit 弄乱提交历史的方案，`Codewhale` 在独立的 `~/.codewhale/snapshots/` 目录维护每轮对话前后的工作区快照；
   - 开发者随时可执行 `/restore` 或 `revert_turn` 精准撤销单轮 AI 修改，对主 Git 分支零侵入。
4. **不可变审计日志与会话收据（Session Receipts）**：
   - 在 `~/.codewhale/audit.log` 维护仅追加（Append-Only）的安全审计流水，完整记录凭证操作、Hook 环境变量键名、上下文压缩与目标完成状态，并在 `~/.codewhale/sessions/` 保留可核验会话收据。
5. **与同类工具对比**：
   - **相比于 [[OpenCode]]**：`OpenCode` 偏向轻量双 Agent 分工与 SQLite 会话时间线；`Codewhale` 更强调**纯 Rust 原生性能、Side-Git 独立快照回滚与 OS 沙箱 + Append-Only 审计合规**，同时兼容 Claude、OpenAI、DeepSeek 与本地 [[Ollama]]/[[vLLM]]。

---

## 🛠️ 快速上手与配置

```bash
# macOS / Linux 官方脚本安装
curl -fsSL https://codewhale.net/install.sh | sh

# Windows (Winget)
winget install --id HunterBown.CodeWhale --exact --source winget

# 跨平台 npm 封装包或 Cargo 源码编译安装
npm install -g codewhale
# 或: cargo install codewhale-cli --locked
```

```bash
# 在项目目录启动 TUI，并按需使用内置恢复与模式切换指令
cd /path/to/repo
codewhale
# 会话内支持 /restore 恢复任意前置 Side-Git 快照
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：企业研发合规环境、多模型混合切换（云端强模型规划 + 本地私有模型执行）、频繁大跨度重构且要求单轮改动必须可秒级撤回的终端/桌面开发流。
- **潜在不足 / 局限性**：macOS Seatbelt 与 Linux `bwrap` 的沙箱强度与体验优于 Windows 宿主机；多智能体舰队并行改写同一工作区时仍需配合 Worktree 策略避免锁竞争。
- **个人评估结论**：**高工程完成度的 Rust 开源编码智能体代表作**（MIT，★ 41.3k+）。其 Side-Git 隔离快照与 `audit.log` 设计非常值得所有内部自研 Coding Agent 平台参考借鉴。
