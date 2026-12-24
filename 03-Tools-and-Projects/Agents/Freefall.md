---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/walidboulanouar/freefall"
stars: "36k+"
license: "MIT"
date_added: 2026-12-24
---

# 📦 Freefall

> **一句话简介**：爆火开源的 **BYOM（Bring Your Own Model）全双工语音与屏幕操控桌面智能体**（OpenAI Skydive 开源替代），采用原生 Client 与本地 Python Brain 通过 WebSocket 解耦架构，支持实时语音打断、`Dry-run / Guide / Drive` 三模执行与双击 `Esc` 硬件级急停。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/walidboulanouar/freefall) |
| **技术栈** | Swift (macOS 原生 Client / ScreenCaptureKit / AX) / Python (3.11+ Brain) / Local WebSocket (`ws://127.0.0.1:8765`) / Whisper STT / System Keychain |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[NVIDIA-NOCA]], [[Agent-Desktop]], [[UI-TARS]], [[LiveKit-Agents]], [[Ollama]], [[vLLM]] |

---

## 🚀 核心特性与亮点

1. **Client-Brain 解耦的本地双进程架构**：
   - **Native Client（原生 UI 与传感器层）**：驻留 macOS 菜单栏（并提供 Windows / Linux AppImage 预览构建），负责麦克风采集（Push-to-Talk 或本地 Whisper STT 回退）、通过原生 OS API（如 `ScreenCaptureKit`）捕获屏幕帧，并执行系统级点击、键入与滚动动作；
   - **Python Brain（决策推理层）**：在本地虚拟环境中独立运行，通过本地 WebSocket（`ws://127.0.0.1:8765`）与前端实时通信，完成多模态上下文解析与键鼠动作序列规划。
2. **全双工实时语音交互与即时打断（Full-Duplex Live Voice）**：
   - 原生支持 Google `gemini-live-duplex-1` 等全双工实时流式模型（1 FPS 屏幕视觉帧 + 16 kHz 音频流同步双向传输），用户可在智能体说话或执行操作中途直接开口打断或喊出 `"Stop"` 即刻中止动作链。
3. **完全模型中立（BYOM）与零绑定路由**：
   - 支持无缝接入 OpenAI、Anthropic Claude、Google Gemini、DeepSeek、OpenRouter，以及基于 [[Ollama]]、LM Studio 或 [[vLLM]] 的全本地私有模型，并支持通过 Codex CLI Token 处理器复用现有 ChatGPT 订阅额度，API 密钥统一加密存储于系统 Keychain。
4. **三级执行模式与强安全护栏**：
   - 提供 **Dry-run / Demo**（仅可视化模拟动作，零真实屏幕改动）、**Guide**（浮层引导建议，人工亲自点击）与 **Drive**（全自动键鼠接管）三档模式；涉及发邮件、付款、删文件或填充凭据等高危操作时强制弹窗确认，并支持**双击 `Esc`** 硬急停熔断。
5. **与同类工具对比**：
   - **相比于 [[NVIDIA-NOCA]]**：`NOCA` 主打企业级 Operator Host + [[OpenShell]] 沙箱 + 远程隔离目标机的三层安全拓扑；`Freefall` 则面向个人桌面极速体验与全双工实时语音交互，开箱即用且支持本地零成本 Demo 验证；
   - **相比于 [[Agent-Desktop]] / [[UI-TARS]]**：`Freefall` 将实时语音打断通道与原生桌面动作闭环融为一体，并内置分级安全门控。

---

## 🛠️ 快速上手与配置

```bash
# 方式一：macOS 一键安装（含 SHA-256 校验）
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh

# 方式二：从源码构建（需 Python 3.11+ 与 Swift 6 / Xcode CLT）
git clone https://github.com/walidboulanouar/freefall.git
cd freefall
make app
open app/build/Freefall.app
```

> **首次启动建议**：
> 1. 在 macOS `系统设置 > 隐私与安全性` 中依次授予“屏幕与系统音频录制”、“辅助功能”及“麦克风”权限；
> 2. 在菜单栏 `Settings > Models > API keys` 填入 Gemini Key（若启用全双工 Live Mode 可将模型设为 `gemini-live-duplex-1`），先用 **Dry-run** 模式校验动作坐标后再切换至 **Guide / Drive**。

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：桌面高频跨应用语音协同操作、辅助无障碍操控、本地私有视觉模型驱动的个人日常自动化，以及对标闭源桌面交互产品（如 OpenAI Skydive）的原型研发。
- **潜在不足 / 局限性**：当前主要打磨面向 macOS（Apple Silicon）原生体验，Windows 与 Linux 构建仍处预览阶段；在 Drive 模式下直接操控宿主机桌面，仍需依赖用户确认门控与双 `Esc` 急停，不适合无人值守处理不可信外网内容。
- **个人评估结论**：**极高热度的个人桌面全双工智能体标杆**（发布数日即突破 36k+ Stars），其“原生 Client + 本地 WebSocket Brain + 三级安全模式”设计非常值得桌面端 AI 客户端借鉴。
