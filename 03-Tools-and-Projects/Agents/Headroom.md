---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/headroomlabs-ai/headroom"
stars: "81.4k+"
license: "Apache-2.0"
date_added: 2026-12-03
---

# 📦 Headroom

> **一句话简介**：面向 AI 编程智能体与长程工作流的开源**上下文压缩代理、SDK 与 MCP 服务**，通过 `Live-Zone` 前缀冻结保护 Provider KV Cache、`ContentRouter` 按数据形态智能压缩（`SmartCrusher` / AST `CodeCompressor` / `Kompress-v2-base` ONNX）以及 CCR 原文按需回捞机制，最高削减 60%–95% 结构化负载 Token 而不损推理精度。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/headroomlabs-ai/headroom) |
| **技术栈** | Python / TypeScript SDK / HTTP Proxy / MCP / ONNX Runtime (`ModernBERT-base`) / Tree-sitter AST |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[Claude-Mem]], [[Chonkie]], [[Bifrost]], [[Cline]], [[Langfuse]] |

---

## 🚀 核心特性与亮点

1. **`Live-Zone` 前缀锁定（零破坏 Prompt Caching）**：
   - 传统滑动窗口截断或定时摘要会不断改写早期历史前缀，直接击穿 Anthropic / OpenAI 的 KV Cache 缓存命中，反而推高计费；
   - `Headroom` 仅针对最新一轮传入的工具响应、构建日志与检索片段执行压缩，确保系统提示词、工具定义与历史对话前缀保持**字节级一致**，从不粗暴丢弃历史。
2. **`ContentRouter` 多模态负载分型压缩**：
   - **`SmartCrusher`（JSON 载荷）**：针对 API 返回与日志 JSON 数组进行统计保留，留下首尾边界项、Schema 骨架与含 `FATAL`/`Error` 的异常对象，折叠千篇一律的重复条目（100–500 项 JSON 数组可压缩 48%–90.6%，延迟 <2 ms）；
   - **`CodeCompressor`（源码与 Grep 结果）**：基于多语言 AST（Python/JS/TS/Go/Rust/Java/C++）折叠无关函数体与冗余注释；对精确源码读取与约 200 行内的 `grep` 结果默认采取 **0% 压缩无损直通**，确保零语法破坏；
   - **`Kompress-v2-base`（散文与文档）**：基于 150M 参数 `answerdotai/ModernBERT-base` + 轻量 LoRA 双头（Token 分类 + 1D 跨度卷积）的抽取式压缩模型，代理运行时直接通过 **ONNX Runtime** 推理，无需挂载重型 PyTorch（20K 文档 Token 可压至 1.6K，约 92% 削减）；在 HTML 抽取基准中以 94.8% 压缩率取得 98.5% 召回率与 0.919 F1。
3. **CCR（Compress-Cache-Retrieve）可逆安全网**：
   - 所有被折叠的原始完整数据均安全缓存在本地；当模型判断确实需要审阅被略去的细节行时，可通过自动注入的 `headroom_retrieve` MCP/工具调用实时取回原文，兼顾极致省钱与零信息盲区。
4. **与同类工具对比**：
   - **相比于 [[Claude-Mem]]**：`Claude-Mem` 解决的是**跨会话**长期记忆沉淀与召回；`Headroom` 解决的是**单次会话内**单轮庞大工具输出、JSON 与日志的瞬时瘦身，两者在生产中可完全正交互补；
   - **相比于简单提示词压缩（如 `Caveman`）**：后者偏重缩减模型输出风格或基于启发式删减文本，而 `Headroom` 深入到结构化 JSON、CI 日志与 AST 代码路由，并提供代理、终端包裹与原生 MCP 回捞闭环。

---

## 🛠️ 快速上手与配置

### 1. 安装与 CLI 终端无感包裹

```bash
# 推荐：通过 uv 安装全量组件（包含 proxy、SDK 与 MCP）
uv tool install --python 3.13 "headroom-ai[all]"
# 或通过 pip 安装
pip install "headroom-ai[all]"

# 方式一：直接包裹 Claude Code 等终端编程智能体
headroom wrap claude

# 方式二：启动本地透明 HTTP 代理（兼容 /v1/messages, /v1/chat/completions, /v1/responses）
headroom proxy --port 8787

# 方式三：为支持 MCP 的客户端一键挂载 headroom_compress / headroom_retrieve / headroom_stats
headroom mcp install
```

### 2. Python SDK 直接嵌入调用链

```python
import json
from headroom import compress

messages = [
    {"role": "system", "content": "You are a data analysis assistant."},
    {"role": "user", "content": "Fetch the latest query execution logs."},
    {
        "role": "tool",
        "tool_call_id": "call_logs_001",
        "content": json.dumps({
            "logs": [
                {
                    "id": i,
                    "status": "ok" if i != 998 else "FATAL",
                    "message": "Success" if i != 998 else "Database connection timeout error",
                }
                for i in range(1000)
            ]
        }),
    },
]

# ContentRouter 自动识别大型 JSON 数组并调用 SmartCrusher 保留异常与边界项
result = compress(messages, model="gpt-4o")
print(f"Saved {result.tokens_saved} tokens ({result.compression_ratio * 100:.1f}%)")
# 直接把 result.messages 传给 OpenAI / Anthropic 客户端
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：高频调用外部 REST API（返回冗长 JSON）、跑通大规模单测/CI 排障日志（SRE Debug 可削减 ~92% Token，Issue 分诊削减 ~73%）的编程智能体与后台自动化 Agent 流水线；
- **潜在不足 / 局限性**：开启代理模式会引入约 ~52ms（P50）至 ~309ms（P90）的请求预处理延迟（相对数秒级 LLM 首字生成可忽略，但超低延迟短问答场景可直接跳过）；若需要百分百逐字审计的金融/合规原始记录，需通过 `headroom_retrieve` 显式回溯或配置白名单直通；
- **个人评估结论**：**强烈建议引入**作为高频编程与排障智能体的前置上下文降本标准中间件。
