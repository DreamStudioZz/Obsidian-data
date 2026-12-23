---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "RAG-and-Data"
github: "https://github.com/zilliztech/claude-context"
stars: "12.7k+"
license: "MIT"
date_added: 2026-12-23
---

# 📦 Claude-Context

> **一句话简介**：Zilliz 开源的代码库语义检索 MCP Server（`@zilliz/claude-context-mcp`），利用 Tree-sitter AST 智能切分与 Merkle Tree 增量同步将全仓索引至 [[Milvus]] / Zilliz Cloud，通过“Dense 向量 + BM25 混合检索”让编程智能体以极低 Token 成本精准定位百万行级代码语义上下文。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/zilliztech/claude-context) |
| **技术栈** | TypeScript / Node.js / MCP (`@zilliz/claude-context-mcp`) / Tree-sitter AST / [[Milvus]] / OpenAI & Ollama Embeddings |
| **许可证** | MIT License |
| **相关关联** | 关联专题: [[Milvus]], [[Codebase-Memory-MCP]], [[Context-Mode]], [[Cline]], [[OpenCode]] |

---

## 🚀 核心特性与亮点

1. **AST 语法树感知切分（非暴力定长截断）**：
   - 基于 `tree-sitter` 解析主流编程语言语法结构，按函数、类与方法等完整逻辑单元切分代码块，避免传统按字符/行数切分导致的上下文断裂与语义失真。
2. **Dense 语义向量 + BM25 词法混合检索**：
   - 底层依托 [[Milvus]] 或 Zilliz Cloud 执行双路混合检索，既能用自然语言描述召回“鉴权中间件在哪里做 Token 刷新”等模糊语义，也能通过 BM25 精确定位具体符号名与错误码。
3. **Merkle Tree 增量索引同步**：
   - 对仓库文件构建 Merkle 哈希树指纹，代码变更时仅重新嵌入并更新发生修改的文件切片，避免每次启动对大型代码库重复全量扫描与 Embedding 费用浪费。
4. **与同类工具对比**：
   - **相比于 [[Codebase-Memory-MCP]]**：`Codebase-Memory-MCP` 是零外置数据库的纯 C 本地结构图谱引擎，强项在毫秒级调用链追踪（`trace_call_path`）与重构影响面分析；`Claude-Context` 则主打跨文件**自然语言语义召回**与大型仓库云/本地 Milvus 向量沉淀，两者分别解决“图谱结构关系”与“模糊意图检索”问题，可在大型 Monorepo 中互补并用。

---

## 🛠️ 快速上手与配置

```bash
# 方式一：一键添加到 Claude Code（使用 Zilliz Cloud / 远程 Milvus）
claude mcp add claude-context \
  -e OPENAI_API_KEY=sk-your-openai-api-key \
  -e MILVUS_TOKEN=your-zilliz-cloud-api-key \
  -- npx @zilliz/claude-context-mcp@latest
```

```json
// 方式二：通用 MCP 客户端配置（支持连接本地 Milvus）
{
  "mcpServers": {
    "claude-context": {
      "command": "npx",
      "args": ["@zilliz/claude-context-mcp@latest"],
      "env": {
        "OPENAI_API_KEY": "sk-your-openai-api-key",
        "MILVUS_ADDRESS": "http://localhost:19530"
      }
    }
  }
}
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：数十万至数百万行的大型老旧代码库、微服务跨仓检索、新成员或编程智能体快速理解“某业务概念散落在哪些文件”的场景。
- **潜在不足 / 局限性**：需要配置外部 Embedding API（或本地 Ollama 嵌入服务）及 [[Milvus]] / Zilliz Cloud 实例，运维与隐私边界相比纯本地 SQLite 方案略重；若仅需精确追踪调用链，建议优先搭配结构图谱型 MCP。
- **个人评估结论**：**大型代码库语义搜索优选 MCP 组件**。推荐在配置本地 Milvus + 私有 Embedding 模型后纳入企业级编码智能体标准工具链（注意升级 `pymilvus` 相关依赖时避开 2026-12-22 供应链投毒版本 `3.0.6`）。
