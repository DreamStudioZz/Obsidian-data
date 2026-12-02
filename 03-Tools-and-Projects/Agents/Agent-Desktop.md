---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/vercel-labs/agent-desktop"
stars: "17k+"
license: "Apache-2.0"
date_added: 2026-12-02
---

# 📦 Agent-Desktop

> **一句话简介**：由 Vercel Labs 开源的**无视觉跨平台桌面 Computer-Use CLI 与 C FFI 动态库**，基于 Rust 直接桥接 macOS / Windows / Linux 原生无障碍树（Accessibility Tree），以快照作用域 `ref` 与 `STALE_REF` 安全契约取代脆弱且昂贵的截图像素识别，实现不抢鼠标焦点的确定性桌面自动化。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/vercel-labs/agent-desktop) |
| **技术栈** | Rust / C FFI (`libagent_desktop_ffi`) / macOS AXAPI / Windows UIA / Linux AT-SPI / Node.js CLI |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[CLI-Anything]], [[OmniParser]], [[UI-TARS]], [[Agent-S]], [[Browser-Use]], [[Stagehand]] |

---

## 🚀 核心特性与亮点

1. **三端原生 OS 无障碍树桥接（零视觉模型依赖）**：
   - 底层不内置任何大模型、不依赖截图视觉解析，直接对接操作系统原生无障碍接口：**macOS Accessibility API (AXAPI)**、**Windows UI Automation (UIA)** 与 **Linux AT-SPI**；
   - 将窗口与控件树展平为极简结构化 JSON 信封，大幅削减多模态图像 Token 开销与推理延迟；默认采用**无头语义执行**，不会抢夺宿主机鼠标指针或窗口焦点（按需可通过 `--headed` 切换）。
2. **快照作用域 `Ref` 与 `STALE_REF` 安全熔断契约**：
   - 每次 `snapshot` 为每个可交互控件分配带快照 ID 前缀的唯一引用（如 `@s8f3k2p9:e8`），强制拒绝无前缀裸引用（如 `@e8` 直接返回 `INVALID_ARGS`），彻底杜绝跨窗口状态污染；
   - 当两次操作间 UI 发生变更导致元素失效时，拒绝盲目点击并返回标准 **`STALE_REF`** 错误码及可机读恢复建议（`recovery.strategy: "refresh_snapshot_then_retry_original"`、`disposition.retry: "safe"`）。
3. **复杂应用预算截断与 `batch` 单进程顺序执行**：
   - 针对 Electron / Chromium 等海量节点应用内置遍历预算保护，超限时优雅返回 `ok: true` 并附带 `"complete": false`、`"truncated": true` 与 `"subtree_truncated": true` 标记，避免整条调用链超时崩溃；
   - 提供约 60 个 CLI 原语及 `batch` 批量模式（支持 `--stop-on-error`），在单进程内预校验并顺序执行组合动作（如先挂起 `wait --event` 监听再触发按钮）。
4. **双层原生 C FFI 接口（`libagent_desktop_ffi`）**：
   - 导出 `.dylib` / `.so` / `.dll` 动态库消除 CLI 子进程拉起开销，支持与 CLI 完全等价的 JSON 接口（`ad_snapshot`、`ad_execute_by_ref`、`ad_wait`）以及绕过 JSON 序列化的零开销定长结构体接口（`*_exact` 系列如 `ad_list_windows_exact`、`ad_find_exact`），并内置跨进程输入锁保障并发安全。
5. **与同类工具对比**：
   - **相比于 [[UI-TARS]] / [[OmniParser]]**：视觉类方案能处理游戏、画布或无无障碍树暴露的自绘 UI，但推理慢、Token 贵且受 DPI/遮挡影响；`Agent-Desktop` 在原生桌面软件与 Electron 应用上精度与速度数量级领先；
   - **相比于 [[CLI-Anything]]**：`CLI-Anything` 需读取开源软件源码生成专用 Python CLI；`Agent-Desktop` 无需目标软件源码即可直接操控任意闭源商业桌面软件。

---

## 🛠️ 快速上手与配置

### 1. 安装 CLI 与检查系统无障碍权限

```bash
# 全局安装 CLI（支持 x64 / ARM64 原生二进制）
npm install -g agent-desktop
# 或 macOS / Linux 使用 Homebrew
brew install agent-desktop

# 检查运行环境与授权引导（macOS 需授予终端/调用方 Accessibility 权限）
agent-desktop status
agent-desktop permissions --guide
```

### 2. 核心 `Observe -> Act -> Verify` 操作闭环

```bash
# 1. Observe：抓取目标应用可交互元素快照并获取带快照前缀的 refs
agent-desktop snapshot --app Finder -i

# 2. Act：基于强约束 ref 触发点击或输入（不劫持用户鼠标）
agent-desktop click @s8f3k2p9:e8

# 3. Verify：重新抓取快照核验 UI 状态已按预期流转
agent-desktop snapshot --app Finder -i
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：面向原生桌面软件、办公套件（Finder/Excel/IDE/Slack 等）与 Electron 商业客户端的 RPA 智能体、端到端 GUI 自动化测试及后台静默辅助代理；
- **潜在不足 / 局限性**：高度依赖目标应用正确暴露 OS 无障碍树，对纯 Canvas 自绘游戏、远程桌面视频流或刻意屏蔽 Accessibility 属性的软件无法生效（此类场景需回退至 [[UI-TARS]] 等纯视觉方案）；`batch` 内部因前置校验不支持引用同批次新产生的 `ref`；
- **个人评估结论**：**强烈建议引入**作为原生桌面 Computer-Use 智能体的首选控制面底座。
