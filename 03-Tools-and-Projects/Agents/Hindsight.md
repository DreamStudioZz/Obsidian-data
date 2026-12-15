---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/hindsightai/hindsight"
stars: "70k+"
license: "MIT"
date_added: 2026-12-15
---

# 📦 Hindsight

> **一句话简介**：由 Vectorize 团队（现 Hindsight AI）开源的认知演化型智能体长期记忆系统，以 `Retain / Recall / Reflect` 三大运行时原语与四层记忆网络替代传统扁平聊天记录 RAG，使 AI Agent 能够跨会话抽取事实、消除记忆矛盾并持续演化“心理模型”。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/hindsightai/hindsight) |
| **技术栈** | Python / Docker / 混合向量与图谱检索 / Cross-Encoder Rerank / MCP |
| **许可证** | MIT License |
| **相关关联** | 关联专题: [[Graphiti]], [[Mem0]], [[Letta]], [[Claude-Mem]], [[LangGraph]] |

---

## 🚀 核心特性与亮点

1. **`Retain` / `Recall` / `Reflect` 三原语架构**：
   - **`Retain`（结构化吸收）**：并非直接切分原文入库，而是调用 LLM 从交互内容、工具返回与用户纠偏中提炼结构化实体、时间戳、事实与关系边；
   - **`Recall`（四路并行召回与预算裁剪）**：在推理前并行执行**语义向量检索、词法关键字匹配、实体图谱游走（Graph-Walking）与时间窗口过滤**，经交叉编码器（Cross-Encoder）重排后按精确 Token 预算裁剪返回；
   - **`Reflect`（反思与信念演化）**：周期性对记忆库执行归纳推理，识别长期行为模式、自动消解新旧事实冲突（如用户技术栈变更）、更新带置信度分数的观点并合成高层“心理模型（Mental Models）”。
2. **四重逻辑记忆网络隔离**：
   - 将知识清晰划分为 **World Facts（客观世界事实）**、**Experiences（智能体自身执行经历）**、**Observations（观测记录）** 与 **Opinions / Beliefs（演化中的主观观点）**，避免推测性判断污染底层客观数据。
3. **LongMemEval 长程记忆基准领先表现**：
   - 在专注于跨多轮会话记忆、时间状态演进与约束追踪的 **LongMemEval** 评测中取得 **90%+** 准确率（由独立研究团队复现验证），大幅超越传统静态 RAG 基线。
4. **与同类工具对比**：
   - **相比于 [[Mem0]]**：`Mem0` 侧重轻量化用户事实抽取与 CRUD 记忆条管理；`Hindsight` 引入了独立的 **`Reflect` 周期反思与带置信度的心理模型合成**，更擅长处理跨时间跨度的冲突消解；
   - **相比于 [[Graphiti]]**：`Graphiti` 强于 Neo4j 双时态知识图谱（Bi-temporal Graph）显式建模；`Hindsight` 以容器化服务 + 三原语统一 API 开箱提供图谱/词法/向量/时间四路融合与反思机制，接入更轻量。

---

## 🛠️ 快速上手与配置

### 1. Docker 一键拉起 Hindsight 记忆服务

```bash
docker run -d \
  --name hindsight \
  -p 8888:8888 \
  -e OPENAI_API_KEY="your-openai-api-key" \
  hindsightai/hindsight:latest
```

### 2. Python 客户端安装与 Retain-Recall-Reflect 闭环

```bash
pip install hindsight-client
```

```python
from hindsight_client import HindsightClient

client = HindsightClient(base_url="http://localhost:8888")

# 1. RETAIN：结构化沉淀用户交互与事实偏好
client.retain(
    bank_id="user_alice_memory",
    content=(
        "User Alice mentioned she prefers Python for backend development "
        "and uses PostgreSQL as her primary database. She hates ORMs."
    ),
)

# 2. RECALL：新会话中执行多路混合召回与重排
context = client.recall(
    bank_id="user_alice_memory",
    query="What database and language does Alice prefer?",
)
print(context)

# 3. REFLECT：触发离线/异步反思，消解冲突并归纳长期认知模型
client.reflect(bank_id="user_alice_memory")
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：需要跨周/跨月陪伴用户并动态适应其工作习惯变化的个人智能体、复杂 B2B 客户服务机器人（需记住客户系统环境演进），以及接入 [[LangGraph]] 或 MCP 的长程研发助手。
- **潜在不足 / 局限性**：`Retain` 与 `Reflect` 阶段均依赖后台 LLM 抽取与推理，写入与反思吞吐会带来额外 API 成本与后台延迟，建议将 `Reflect` 放到异步队列或低峰期定时批处理执行。
- **个人评估结论**：**强烈建议作为长程 Agent 记忆层候选评估**——`Retain / Recall / Reflect` 三原语与四网络隔离准确抓住了“记忆不只是检索，更是持续归纳与纠偏”的本质。
