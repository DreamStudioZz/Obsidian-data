---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Inference"
github: "https://github.com/tetherto/qvac"
stars: "1k+"
license: "Apache-2.0"
date_added: 2026-12-28
---

# 📦 QVAC

> **一句话简介**：Tether 开源的 **全栈跨平台端侧本地 AI 运行时与多语言 SDK**，基于无 Python GIL 负担的 C++ `qvac-fabric` 引擎，在 Linux、macOS、Windows、Android、iOS 及浏览器 WebGPU 上统一承载 GGUF LLM 推理、端侧 RAG、语音转写与 P2P 算力协同。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/tetherto/qvac) |
| **技术栈** | C++ / CMake (`qvac-fabric`) / TypeScript (`@qvac/sdk`, WebGPU) / Python / Swift / Kotlin / GGUF |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[llama.cpp]], [[Ollama]], [[Magnitude]], [[LanceDB]], [[Chroma]] |

---

## 🚀 核心特性与亮点

1. **C++ `qvac-fabric` 异构推理核心（零 GIL 瓶颈）**：
   - 底层采用 C++/CMake 实现的 `qvac-fabric` 引擎，直接调度 CPU、Apple Metal、CUDA、Vulkan、OpenCL 与浏览器 WebGPU 算力，在推理与端侧微调路径上彻底绕过 Python 解释器与 GIL 开销（同生态还配套面向 NVIDIA 服务器端的高性能 `qvac-grid`）。
2. **全端多语言统一 SDK 矩阵**：
   - 面向全栈与移动端开发者提供一致抽象：**Node.js / TypeScript & 浏览器 WebGPU**（`@qvac/sdk`）、**Python**（`tetherto-qvac-sdk`）、**Swift**（iOS/macOS）与 **Kotlin**（Android），满足桌面、移动原生 App 与网页端嵌入式本地 AI 需求。
3. **多模态与 P2P 端侧全能工作负载**：
   - 单个运行时模块化整合 **GGUF 大语言模型推理**、**端侧 RAG（`@qvac/rag`）**、**音频/语音识别（Whisper / Parakeet）**、**图像/音乐/视频生成（如 FLUX）** 以及 **Peer-to-Peer（P2P）点对点分布式推理**。
4. **即插即用的 OpenAI 兼容本地网关**：
   - 支持作为后台守护进程启动兼容 OpenAI 协议的本地 HTTP 服务（默认端口 `http://localhost:11435/v1`），无需 API Key 即可无缝接入各类现有开发工具与编码代理。
5. **与同类工具对比**：
   - **相比于 [[Ollama]] / [[llama.cpp]]**：`Ollama` 强在桌面/服务器模型托管与 CLI 体验；`QVAC` 则进一步向 **iOS/Android 原生 SDK、浏览器 WebGPU、端侧多模态（图像/STT）与 P2P 推理**延伸，更适合需要把本地 AI 能力直接内嵌进跨平台消费级应用的产品团队。

---

## 🛠️ 快速上手与配置

```bash
# Node.js / TypeScript SDK 安装（端侧 RAG 可追加安装 @qvac/rag）
npm install @qvac/sdk

# Python SDK 安装
pip install tetherto-qvac-sdk
```

```typescript
import { QvacRuntime } from '@qvac/sdk';

async function runLocalAI() {
  // 初始化本地 QVAC 运行时并加载 GGUF 模型（数据全程不出端）
  const runtime = new QvacRuntime({
    modelPath: './models/qwen3-4b.gguf',
  });
  await runtime.initialize();

  const response = await runtime.complete({
    prompt: 'Summarize the key advantages of local-first AI runtimes.',
    temperature: 0.7,
    maxTokens: 150,
  });

  console.log('AI Response:', response.text);
}

runLocalAI().catch(console.error);
```

```text
# OpenAI 兼容本地端点接入配置（连接外部 Agent / IDE 工具）：
# Base URL: http://localhost:11435/v1
# API Key:  placeholder
# Model:    my-llm
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：面向隐私敏感型的跨端桌面/移动应用（离线语音纪要、端侧个人知识库 RAG、本地多模态创作工具）或需要 TypeScript/Swift/Kotlin 原生嵌入推理能力的工程团队。
- **潜在不足 / 局限性**：覆盖多端多模态模块导致生态尚处于快速演进期，部分细分硬件后端与 P2P 协同协议的稳定性需在目标机型上实测验证；在纯服务端高并发 LLM 吞吐场景下仍应首选 [[vLLM]] / [[SGLang]]。
- **个人评估结论**：**端侧全场景本地 AI SDK 的有潜力新成员**（Apache-2.0，★ 1k+）。把 LLM、RAG、STT 与 WebGPU/移动端绑定统一到同一套 Fabric 底座，切中了消费级应用“本地优先（Local-First）”的架构诉求。
