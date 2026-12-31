---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/saadkamal/opensky"
stars: "9.6k+"
license: "MIT"
date_added: 2026-12-31
---

# 📦 Opensky

> **一句话简介**：跨平台（macOS / Windows / Linux）开源语音与文本 AI 桌面操控智能体，基于“Listen → Decide → Act”闭环实现点击、滚动、键入与应用调度，支持云端实时 API 及 **Ollama + Whisper 100% 离线隐私模式**。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/saadkamal/opensky) |
| **技术栈** | Node.js / Electron / Whisper / Ollama / Gemini Live & OpenAI API |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Freefall]], [[Agent-Desktop]], [[Open-Interpreter]], [[Ollama]] |

---

## 🚀 核心特性与亮点

1. **“Listen → Decide → Act” 三段式跨平台桌面闭环**：
   - **Listen（感知输入）**：支持全局唤醒语音（“Hey Opensky”）与文本输入，离线模式通过本地 **Whisper** 转录语音，在线模式可直接对接 Gemini Live 实时流；
   - **Decide（意图与屏幕决策）**：截取当前桌面视图交由推理模型定位 UI 元素与规划操作序列；常规系统动作（如滚动、打开下载目录）通过内置规则零 Token 直通执行；
   - **Act（系统级执行）**：调用跨平台 GUI 自动化驱动完成鼠标点击、坐标定位、键盘键入与应用唤醒。
2. **云端旗舰模型与 100% 本地离线双轨架构**：
   - 既支持 ChatGPT/Codex、Gemini Live、OpenRouter 等云端多模态模型，也可严格按 `docs/local.md` 切换为本地 **Ollama**（如 `qwen2.5-vl`）+ 本地 **Whisper**，确保屏幕截图与语音数据完全不离开本地设备。
3. **开箱即用的跨端签名安装包**：
   - 提供 macOS Apple Silicon（`.dmg`）、Windows x64 安装包与 Linux x64 AppImage 预构建发布版，降低非工程用户的本地体验门槛。
4. **与同类工具对比**：
   - **相比于 [[Agent-Desktop]]**：`Agent-Desktop` 主打无视觉的 OS 无障碍树确定性 Ref 快照，适合编程代理后台精准调用；`Opensky` 偏重面向终端用户与本地隐私场景的“语音 + 视觉”桌面助手交互体验；
   - **相比于 [[Freefall]]**：两者均关注实时桌面语音协同，但 `Opensky` 重点强调对 Ollama + Whisper 纯离线闭环和三平台二进制分发的开箱支持。

---

## 🛠️ 快速上手与配置

```bash
# 1. 若选择 100% 本地离线模式，先拉起 Ollama 并拉取视觉语言模型
ollama pull qwen2.5-vl

# 2. 从源码启动开发环境（或直接下载 GitHub Releases 中的 .dmg / .exe / AppImage）
git clone https://github.com/saadkamal/opensky.git
cd opensky
npm install
```

```text
# 3. 离线配置指引
- 启动本地 Ollama 服务（默认端口 http://localhost:11434）
- 在 Opensky 设置中参照仓库 docs/local.md 将语音转录切换为本地 Whisper、推理引擎指向 Ollama
- 使用文本输入或 "Hey Opensky" 唤醒测试本地桌面指令（如 "open downloads" / "scroll down"）
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：内网/隐私敏感办公环境下的语音驱动桌面操作助手、跨平台个人效率辅助（比对 OpenAI Skydive 的开源本地可控方案）、以及快速测试本地 VLM（如 Qwen-VL）GUI 操控准确度。
- **潜在不足 / 局限性**：纯视觉坐标点击在多屏高 DPI 缩放、动态弹窗或细密按钮下仍受制于本地小参数 VLM 的定位精度；涉及高危系统命令或外部账务操作前，建议配合独立系统用户或沙箱隔离运行。
- **个人评估结论**：**适合离线桌面代理场景持续观察与体验（Evaluating）**（MIT，★ 9.6k+）。对“语音 + 本地 Ollama + Whisper”零出域闭环的完整工程落地具有很强参考价值。
