---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "RAG-and-Data"
github: "https://github.com/VectifyAI/PageIndex"
stars: "39k+"
license: "MIT"
date_added: 2026-11-27
---

# 📦 PageIndex

> **一句话简介**：VectifyAI 开源的**无向量、基于推理的文档树检索框架（Vectorless, Reasoning-based RAG）**，彻底摒弃传统固定分块与向量相似度匹配，模拟人类查阅书籍目录的方式构建层级文档树索引，并由大模型通过树搜索推理精准定位章节与页码。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/VectifyAI/PageIndex) |
| **技术栈** | Python / LLM Tree-Search / LiteLLM / PDF & Markdown 结构解析 |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[MinerU]], [[Docling]], [[RAGFlow]], [[LightRAG]], [[GraphRAG]], [[Chonkie]] |

---

## 🚀 核心特性与亮点

1. **无向量数据库、无暴力分块（Vectorless & Chunk-free）**：
   - 传统 RAG 将长文档强行切分为固定 Token 片段并依赖向量余弦相似度召回，极易导致“语义相似但业务无关（Similarity ≠ Relevance）”以及跨页表格、上下文逻辑断裂；
   - `PageIndex` 完全无需向量库与 Embedding 模型，直接保留文档原生逻辑结构。
2. **层级文档树索引（Hierarchical Tree Index）**：
   - 自动解析长篇 PDF（如财报 10-K、法律合同、技术手册、招投标文件）或 Markdown 文档，生成包含章节标题、层级嵌套关系、页码范围与节点摘要的树状目录索引（ToC Tree）。
3. **大模型驱动的推理型树搜索（Reasoning-based Tree Search）**：
   - 检索时由 LLM 像人类专家翻阅书籍目录一样，自顶向下逐层评估树节点相关性、展开子章节并回溯页码，实现“有逻辑依据的精准定位”而非“盲盒式 Top-K 片段拼接”；
   - 所有检索结论均可严格溯源至具体章节路径与原始页码，显著降低长文档幻觉。
4. **索引与推理模型解耦（Index/Chat Model Separation）**：
   - 支持将结构建树（`index` 模型，如轻量快速的 `gpt-4o-mini` 或本地小模型）与复杂问答推理（`chat` 模型）分离，兼顾建树成本与检索准确率；
   - 既支持通过 `run_pageindex.py` + [[Ollama]] / [[vLLM]] 完全本地离线运行，也支持 `PageIndexClient` 对接本地或云端托管索引服务。
5. **与同类工具对比**：
   - **相比于传统向量 RAG（[[Chroma]] / [[Qdrant]] + [[Chonkie]]）**：在百万级碎片化短文本海量去重与毫秒级召回场景下向量检索依然不可替代；但在单份/数十份数百页高密度专业长文档（金融/法务/合规）的深度问答上，`PageIndex` 的结构完整性和可解释性显著占优；
   - **相比于 [[GraphRAG]] / [[LightRAG]]**：图谱 RAG 擅长跨文档实体关系聚合，而 `PageIndex` 专注于单份或多份超长专业文档内的**层级结构导航与精确页码溯源**，建库 Token 成本与工程复杂度更低。

---

## 🛠️ 快速上手与配置

### 1. 安装 PyPI SDK 或克隆源码运行 CLI

```bash
# 方式一：安装 Python SDK
pip install -U pageindex

# 方式二：克隆仓库使用本地 CLI（支持本地 Ollama / vLLM）
git clone https://github.com/VectifyAI/PageIndex.git
cd PageIndex
pip install -r requirements.txt
```

### 2. 使用 `run_pageindex.py` 本地构建文档树索引

```bash
# 为长篇 PDF 构建层级树索引（使用默认或自定义模型）
python3 run_pageindex.py --pdf_path data/annual_report.pdf

# 接入本地 Ollama 模型离线建树
python3 run_pageindex.py --pdf_path data/annual_report.pdf --model ollama/llama3.1

# 接入兼容 OpenAI 接口的本地 vLLM 服务
export OPENAI_API_BASE="http://localhost:8000/v1"
export OPENAI_API_KEY="placeholder"
python3 run_pageindex.py --model openai/qwen --pdf_path data/manual.pdf
```

### 3. 使用 `PageIndexClient` 进行推理型文档问答

```python
import os
from pageindex import PageIndexClient

os.environ["OPENAI_API_KEY"] = "your-api-key"

# 将建树模型与推理问答模型分离配置
client = PageIndexClient(
    index="gpt-4o-mini",
    chat="gpt-4o",
)

# 提交长文档构建层级树索引
doc_info = client.submit_document("financial_report.pdf")
doc_id = doc_info["doc_id"]

# 基于树搜索推理进行可溯源问答
answer = client.chat("请对比 2023 年与 2024 年营业利润率变化及核心驱动因素？", doc_id=doc_id)
print(answer)
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：
  - 金融研报与上市公司年报（10-K/招股书）审计分析、法务长篇合同条款交叉核对、航空/医疗/工业设备长篇技术手册精准排障；
  - 希望消除“分块大小调参地狱”、要求答案严格附带页码与章节路径溯源的企业合规问答系统。
- **潜在不足 / 局限性**：
  - 每次查询需多次调用 LLM 遍历与推理树节点，端到端延迟（数秒级）和单次查询 Token 消耗高于纯向量毫秒级检索，不适合超高并发、亚秒级响应的 C 端客服场景；
  - 若原始 PDF 为复杂扫描件或极度混乱的多栏排版，前置仍需结合 [[MinerU]] 或 [[Docling]] 做高精度版面还原。
- **个人评估结论**：**建议引入（status/evaluating）**。`PageIndex` 代表了 RAG 从“静态向量相似度拼凑”向“Agentic 推理型检索”演进的关键范式，适合在专业长文档场景与向量检索形成混合互补架构。
