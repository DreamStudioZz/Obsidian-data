---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "RAG-and-Data"
github: "https://github.com/chonkie-inc/chonkie"
stars: "5.2k+"
license: "MIT"
date_added: 2026-11-24
---

# 📦 Chonkie

> **一句话简介**：面向现代 RAG 检索流水线的羽量级、极速文本智能切分引擎，零膨胀依赖，吞吐较传统框架提升 10-50 倍，原生支持句子、语义分块与前沿 Late Chunking 跨块语义无损切分。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/chonkie-inc/chonkie) |
| **技术栈** | Python / Rust Tokenizers / tiktoken / SentencePiece |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Docling]], [[MinerU]], [[FlagEmbedding]], [[Qdrant]], [[LightRAG]] |

---

## 🚀 核心特性与亮点

1. **极致轻量与超高处理吞吐（Featherweight & 10x-50x Speedup）**：
   - 彻底摆脱 LangChain 或 LlamaIndex 为了分块而捆绑数百 MB 重型全家桶依赖的弊端；
   - 基础安装包仅数 MB，底层直接绑定高度优化的 C/Rust 分词内核（`tiktoken` 与 `tokenizers`），处理海量文档时的吞吐速度比传统 Python 循环分块快 10 至 50 倍。
2. **专业且完备的分块策略矩阵（Rich Chunking Taxonomy）**：
   - **TokenChunker**：基于精确 Token 数量进行严格硬截断与重叠窗口划分；
   - **SentenceChunker**：尊重多语言句子结构与标点符号，防止断章取义；
   - **RecursiveChunker**：基于分级分隔符（段落、换行、标点、词）递归分解长文本，完美适配 Markdown 和结构化报告；
   - **SemanticChunker**：基于前后句向量相似度曲线检测语义断裂点，实现语义内聚的自适应切分；
   - **CodeChunker**：支持基于 AST 抽象语法树的代码感知分块，保证函数和类定义的原子完整性。
3. **原生支持晚期分块（Late Chunking Support）**：
   - 传统 RAG “先切分后向量化” 会导致代词丢失（如前段的“苹果公司”切分到后段变成“该公司”而失去召回特征）；
   - Chonkie 率先原生支持 **Late Chunking** 范式：先通过长上下文 Embedding 模型对全文进行全局双向注意力编码，获取所有 Token 的上下文增强向量，再依据 Chonkie 划分的 Chunk 边界进行池化（Mean Pooling），生成兼顾宏观上下文与微观粒度的高质量块向量。
4. **多模型 Tokenizer 确定性对齐**：
   - 原生支持 OpenAI (`cl100k_base`, `o200k_base`)、Anthropic、Llama/Mistral 等分词方案，切分结果与后续模型上下文窗口 100% 精确对其，彻底告别字符长度与 Token 数量换算估算的隐式越界隐患。
5. **与同类工具对比**：
   - **相比于 LangChain RecursiveCharacterTextSplitter**：Chonkie 安装体积缩小 90%，无多余隐式依赖；Token 计数精度达到 100%；执行性能大幅跃升；
   - **相比于 Unstructured / Docling**：Unstructured 和 Docling 主攻多模态版面解析与文档 OCR 转换；Chonkie 专注于结构化文本提取之后的高性能语义切片与向量对齐，二者形成完美上下游互补。

---

## 🛠️ 快速上手与配置

### 1. 安装基础版与扩展依赖

```bash
# 安装轻量核心版本
pip install chonkie

# 若需使用语义分块与向量扩展
pip install "chonkie[semantic]"
```

### 2. 核心分块示例（递归分块与语义分块）

```python
from chonkie import RecursiveChunker, SemanticChunker

document_text = """
人工智能技术在2026年迎来了生产级落地爆发期。现代企业不再单纯追求模型的参数规模，
而是更加聚焦于端到端工程架构的稳定性和系统的全链路可观测性。

在RAG检索增强生成架构中，文档切分作为数据摄取层的第一道工序，直接决定了下游召回的质量上限。
传统基于固定字符数的机械切分，割裂了段落的连贯语义，导致大量检索噪音。
"""

# 1. 递归分块：适合包含标题和段落的 Markdown / 纯文本文档
recursive_chunker = RecursiveChunker(
    tokenizer="cl100k_base",
    chunk_size=128,
    chunk_overlap=16
)
chunks = recursive_chunker(document_text)

for i, chunk in enumerate(chunks):
    print(f"--- Chunk {i+1} [Tokens: {chunk.token_count}] ---")
    print(chunk.text)
```

### 3. Late Chunking 跨块语义无损切分示例

```python
from chonkie import LateChunker
from sentence_transformers import SentenceTransformer

# 加载长上下文嵌入模型（如 jina-embeddings-v3）
model = SentenceTransformer("jinaai/jina-embeddings-v3", trust_remote_code=True)

# 初始化 Late Chunking 引擎
late_chunker = LateChunker(
    embedding_model=model,
    chunk_size=256
)

# 传入全文：先全局编码，再在 Token 级别按边界池化得到无损向量
chunked_embeddings = late_chunker(document_text)

for item in chunked_embeddings:
    print(f"Chunk text: {item.text}")
    print(f"Contextualized Vector shape: {len(item.embedding)}")
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：
  - 生产级 RAG 知识库批量数据摄取流水线（如数十万篇文档的离线处理与实时入库）；
  - 法律合同、金融财报、医疗文献等代词繁多、前后上下文紧密依赖的高精度检索问答场景；
  - 资源敏感型微服务、Serverless 向量化任务与边缘设备上的轻量文档切分。
- **潜在不足 / 局限性**：
  - 仅专注文本层面的分块与向量对齐，对于扫描件 OCR、复杂表格坐标抽取等上游版面解析，需搭配 Docling 或 MinerU 配合完成；
  - Late Chunking 依赖支持较长上下文的 Embedding 模型，且需要模型开放 Token 级别的最后一层隐藏状态输出。
- **个人评估结论**：**建议引入生产栈（status/evaluating）**。Chonkie 以极小的工程代价解决了 RAG 体系中长期被忽视却致命的“分块污染”与依赖膨胀问题，是构建现代化 RAG 数据清洗管道的利器。
