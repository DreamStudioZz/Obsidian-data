---
tags:
  - ai-practice
  - engineering
  - architecture
domain: "Agent设计"
difficulty: "进阶"
date_added: 2026-12-24
---

# 💡 全双工实时视觉语音桌面智能体架构：基于 Freefall 的 Client-Brain 解耦、WebSocket 音频视频流与高危动作安全门控实战

> **核心摘要**：传统回合制（Turn-based）桌面操控智能体存在交互延迟高、执行中途无法语音纠偏打断、且往往绑定单一闭源供应商的痛点。基于 **[[Freefall]]** 的“原生 Client + 本地 WebSocket Python Brain”解耦架构，结合 `gemini-live-duplex-1` 全双工音视频流、BYOM 模型路由以及 `Dry-run / Guide / Drive` 分级安全门控，可实现亚秒级响应、可随时喊停且凭据不出本地的可控桌面智能体体验。

---

## 🎯 业务/技术背景与痛点

将具备键鼠与屏幕接管能力的桌面助手落地到日常真实工作流时，工程团队通常面临三类核心矛盾：

1. **回合制交互僵硬、无法实时打断纠偏**：
   - 传统“录完语音 → 截屏上传 → 模型思考 → 连续执行多步点击”的串行链路延迟高；一旦模型看错窗口或点偏按钮，用户只能干等序列跑完或强杀进程，缺乏自然的人类“插话喊停”体验。
2. **屏幕隐私与高危动作失控风险**：
   - 桌面环境直接暴露了邮箱、即时通讯、浏览器已登录后台与本地文件系统；若缺少动作前校验与硬件级熔断开关，一次误识别就可能导致误发消息或删改重要文件。
3. **单一闭源模型绑定与成本不可控**：
   - 闭源桌面产品往往锁死特定云端推理节点，既无法按任务复杂度动态切换 [[Ollama]] / [[vLLM]] 本地视觉模型，也难以复用开发者既有的 API/订阅资产。

---

## 🏗️ 架构设计与解决方案

采用 **双进程本地解耦 + 全双工流式通道 + 三档执行安全门控**：

```mermaid
flowchart LR
    subgraph C["Native Client (Swift / OS 层)"]
        MIC["麦克风 / Push-to-Talk<br/>(16kHz 音频流 / 本地 Whisper)"]
        SCR["ScreenCaptureKit<br/>(1 FPS 屏幕帧采集)"]
        ACT["OS 动作执行器<br/>(AX / 键鼠驱动 + 双击 Esc 急停)"]
        KC["System Keychain<br/>(API Key 加密托管)"]
    end

    subgraph B["Python Brain (本地推理编排层)"]
        WS["Local WebSocket Server<br/>(ws://127.0.0.1:8765)"]
        GATE["三级安全门控<br/>(Dry-run / Guide / Drive + 弹窗确认)"]
        ROUTER["BYOM 模型路由<br/>(Gemini Live Duplex / Claude / Ollama)"]
    end

    MIC -->|"实时音频帧"| WS
    SCR -->|"实时屏幕帧"| WS
    WS --> ROUTER
    ROUTER -->|"动作规划 / 语音回复"| GATE
    GATE -->|"Dry-run 仅高亮 / Guide 浮层"| SCR
    GATE -->|"Drive 授权动作"| ACT
    ACT -.->|"语音 'Stop' / 双击 Esc"| GATE
```

### 核心工程方案拆解：

1. **Native Client 与 Python Brain 通过本地 WebSocket 解耦**：
   - **原生 Client 专注低延迟 I/O**：利用 macOS 原生 `ScreenCaptureKit` 与辅助功能（Accessibility）完成轻量截帧与高精度键鼠合成，避免 Python 跨进程调用系统 UI 带来的性能抖动与打包膨胀；
   - **Python Brain 专注协议适配与编排**：经由 `ws://127.0.0.1:8765` 接收持续音频/视频帧，向上统一对接各家多模态大模型 API。
2. **全双工音视频流式直连与毫秒级打断**：
   - 接入 `gemini-live-duplex-1` 等全双工实时模型时，后台同步维持 1 FPS 屏幕帧流与 16 kHz 双向音频流；当用户直接出声插话或下达 `"Stop"` 指令时，模型侧与本地动作队列立即清空挂起动作并重新对齐意图（架构原理上亦与语音侧 [[LiveKit-Agents]] 的 VAD 抢话熔断思路相通）。
3. **BYOM 路由与 Keychain 零明文落盘**：
   - 敏感 API Key 全部存入操作系统 Keychain，不写入明文 `.env`；支持根据任务隐私度切换云端强模型或本地 [[Ollama]] / [[vLLM]]，在日常只读辅助场景进一步压低调用成本。
4. **`Dry-run → Guide → Drive` 渐进式授权与双重急停**：
   - 首次接入新工作流先开 **Dry-run** 仅在屏幕上可视化标定预测坐标；日常跨软件协作用 **Guide** 浮层指引；仅在充分信任的重复任务启用 **Drive** 全自动接管，且针对发送消息、支付、删除等高危意图强制触发显式确认弹窗，并始终保留**双击 `Esc`** 物理熔断后手。

---

## 💻 关键代码 / 配置 / 接入流程

### 1. 标准安装与本地源码构建校验

```bash
# macOS 官方校验脚本安装（自动执行 SHA-256 校验）
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh

# 或使用 Swift 6 + Python 3.11+ 本地编译打包验证
git clone https://github.com/walidboulanouar/freefall.git
cd freefall
make app
open app/build/Freefall.app
```

### 2. 全双工 Live Mode 调试检查清单

```text
1. 系统权限校验（macOS Privacy & Security）：
   - [x] Screen & System Audio Recording（需授权后 Quit & Reopen）
   - [x] Accessibility（辅助功能键鼠注入权限）
   - [x] Microphone（麦克风实时音频采样权限）
2. 模型与路由配置（Settings > Models）：
   - 填入 Google Gemini API Key（存 Keychain，切勿混填 OpenAI Key）
   - 开启 Live Mode 并将目标模型设为 `gemini-live-duplex-1`
3. 安全冷启动验证：
   - 先切换为 Dry-run 模式发出语音指令，确认屏幕坐标识别准确；
   - 测试语音插话 "Stop" 与物理双击 Esc，验证动作链毫秒级中止。
```

---

## ⚠️ 生产环境踩坑与避坑指南

1. **坑点 1：直接开启 Drive 模式处理含敏感信息的浏览器或终端窗口**
   - **避坑方案**：全双工视觉流会持续将当前屏幕帧发送给所选模型 Provider；处理涉密代码、内网后台或金融账户时，务必切至本地 [[Ollama]] / [[vLLM]] 视觉模型（或与 [[NVIDIA-NOCA]] 的隔离 Target VM 拓扑结合使用），避免屏幕画面外泄至公网 API。
2. **坑点 2：误把普通 API Key 填入 Live Mode 或忽略系统权限重启要求**
   - **避坑方案**：macOS 首次授予“屏幕与系统音频录制”权限后必须**完整退出并重启应用（Quit & Reopen）**才能使 `ScreenCaptureKit` 生效；同时确认所选 Provider 支持实时双向音频 WebSocket（如 `gemini-live-duplex-1`），若走标准文本/图片接口则自动回退至 Push-to-Talk + 本地 Whisper STT 模式。

---

## 🔗 关联项目与引用

- 相关工具: [[Freefall]], [[NVIDIA-NOCA]], [[Agent-Desktop]], [[LiveKit-Agents]], [[UI-TARS]], [[Ollama]], [[vLLM]]
- 参考资料 / 原文链接:
  - [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)
