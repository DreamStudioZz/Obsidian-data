---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "RAG-and-Data"
github: "https://github.com/topoteretes/cognee"
stars: "34k+"
license: "Apache-2.0"
date_added: 2026-12-30
---

# 📦 Cognee

> **一句话简介**：面向 AI 智能体的开源**图谱-向量融合长期记忆引擎**，通过简洁的 `add → cognify → search`（ECL）管道将原始文档、对话与代码库转化为关联知识图谱与向量索引，并提供开箱即用的 `cognee-mcp` 服务。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/topoteretes/cognee) |
| **技术栈** | Python / AsyncIO / NetworkX & Graph DBs / LanceDB & Vector DBs / SQLite & Relational DBs / MCP |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[Mem0]], [[Graphiti]], [[LightRAG]], [[GraphRAG]], [[Claude-Mem]] |

---

## 🚀 核心特性与亮点

1. **三库协同的 ECL 认知记忆流水线**：
   - **`add`（摄取）**：统一接收纯文本、文档、Markdown、开发者规则（如 `.cursorrules`）与源代码；
   - **`cognify`（认知图谱化）**：利用 LLM 自动抽取实体、解析跨文档关系并构建结构化知识图谱，同时把状态/元数据写入关系库、语义块写入向量库、关联边写入图数据库；
   - **`forget` & `improve`（生命周期治理）**：支持跨关系/向量/图三库同步遗忘清理过期数据，并通过反馈迭代将对话经验提炼为持久化知识。
2. **多策略自动路由检索（`search` / `recall`）**：
   - 支持纯向量相似度、图谱遍历（`GRAPH_COMPLETION`）、混合检索与多跳图谱补全，可根据查询复杂度自动或显式切换检索模式，解决传统分块 RAG 丢失全局实体因果链的问题。
3. **开箱即用的原生 `cognee-mcp` 服务器**：
   - 内置 MCP 实现支持 `stdio`、`sse` 与 Streamable HTTP 传输协议，可无缝挂载到 Claude Desktop、Claude Code、Cursor、Cline 与 Zed 等客户端；向代理暴露 `remember`、`recall`、`forget` 与 `code_search` 工具；单机模式可直接依托 SQLite + LanceDB + NetworkX 零外部中间件运行。
4. **与同类工具对比**：
   - **相比于 [[Mem0]]**：`Mem0` 侧重以极简 API 提取用户偏好与会话 Fact 记忆；`Cognee` 更强调把异构文件、规则与代码构建成完整的**知识图谱 + 向量混合拓扑**，兼顾文档 RAG 与代码符号/关系检索。
   - **相比于 [[Graphiti]]**：`Graphiti` 专注带时间轴（Bi-temporal）的状态演化事实追踪；`Cognee` 则提供涵盖文档摄取、本地轻量组合到 MCP 代码记忆的全栈 ECL 数据管线。

---

## 🛠️ 快速上手与配置

```bash
# 安装 Cognee 核心库（建议 Python 3.10–3.12）
pip install cognee
```

```env
# 在工作目录 .env 中配置默认 LLM API Key
LLM_API_KEY="your_openai_api_key"
```

```python
import asyncio
import cognee
from cognee import SearchType

async def main():
    # 1. ADD：摄取原始文本或文件到指定数据集
    text_data = """
    Artificial Intelligence (AI) has revolutionized modern technology.
    Machine learning, a subset of AI, enables computers to learn from data without explicit programming.
    """
    await cognee.add(text_data, dataset_name="ai_knowledge_base")

    # 2. COGNIFY：抽取实体与关系，同步构建知识图谱与向量索引
    await cognee.cognify()

    # 3. SEARCH：通过图谱补全模式检索多跳关联知识
    results = await cognee.search(
        query_type=SearchType.GRAPH_COMPLETION,
        query_text="What is the relationship between AI and machine learning?",
    )
    for item in results:
        print(item)

if __name__ == "__main__":
    asyncio.run(main())
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：需要跨多轮会话维护结构化实体关系、既有大量技术文档/规范又有代码片段需要联合检索的研发助手或企业垂直领域 Agent。
- **潜在不足 / 局限性**：`cognify` 阶段深度依赖 LLM 执行实体抽取与图谱构建，面对海量冷启动文档时 Token 消耗与入库延迟明显高于纯 Embedding 切片；生产并发环境下需替换掉默认的本地 SQLite / NetworkX 存储组合。
- **个人评估结论**：**推荐作为 Agent 混合记忆与轻量 GraphRAG 候选底座评估**（Apache-2.0，★ 34k+），尤其适合借助 `cognee-mcp` 快速打通编程助手的跨仓上下文与长期规则记忆。
