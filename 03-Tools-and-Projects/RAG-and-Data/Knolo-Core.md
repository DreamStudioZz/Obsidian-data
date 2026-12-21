---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "RAG-and-Data"
github: "https://github.com/HiveForensics-AI/knolo-core"
stars: "790+"
license: "Apache-2.0"
date_added: 2026-12-21
---

# 📦 Knolo-Core

> **一句话简介**：本地优先、无需向量数据库的**可验证智能体知识镜像（Knowledge Image）框架**，将文档与规则打包为域隔离 SHA-256 摘要锁定的 `.knolo` 二进制包，通过本地只读 MCP（`@knolo/mcp`）挂载并生成可审计证据凭证。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/HiveForensics-AI/knolo-core) |
| **技术栈** | TypeScript / Rust / WASM / Deterministic CBOR / SHA-256 / MCP (`stdio`) |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[MemPalace]], [[Graphiti]], [[PageIndex]], [[Chroma]], [[Qdrant]] |

---

## 🚀 核心特性与亮点

1. **知识镜像（`.knolo`）取代漂浮向量库**：
   - 像容器镜像封装应用运行时一样，将原始文档、声明（Claims）、元数据与索引结构编译为单文件、离线可迁移、只读可挂载的 **Knowledge Image**（V5 格式，采用确定性 CBOR 编码）；
   - 运行检索时无需启动远程向量库、Redis 或云端 Embedding API。
2. **词法优先脊柱 + 确定性检索计划**：
   - 以精确标识符、条款号与术语为第一信任脊柱（Lexical-First Grounding），可选叠加轻量语义重排；
   - 在相同镜像、查询条件与策略边界下，每次执行的检索计划与返回证据完全确定、可跨节点复现。
3. **域隔离 SHA-256 内容寻址与 Fail-Closed 安全校验**：
   - 对所有对象、事件、提交与状态根执行域隔离 **SHA-256** 摘要计算（如 `knolo:<domain>:v1`），保证 TypeScript、Rust 与 WebAssembly 多端实现哈希一致；
   - 智能体挂载前必须经过 `verifyKnowledgeImageV5` 校验——一旦发现分段缺失、边界重叠或摘要与 Pin 不符，即刻 **Fail-Closed 拒绝挂载**，杜绝带病或被篡改的知识流入推理链。
4. **原生 MCP 挂载与机器可读执行凭证（Receipts）**：
   - 通过 `@knolo/mcp` 启动本地只读 `stdio` MCP Server，向 Claude Desktop、Cursor、Cline 等暴露 `knolo_search`、`knolo_get`、`knolo_verify`、`knolo_status`；
   - 每次查询均自动落盘机器可读的 **Read / Run Receipts**，精确记录命中证据 ID、原文片段跨度（Source Spans）与状态根，无需解析非结构化聊天记录即可完成合规审计。
5. **与同类工具对比**：
   - **相比于 [[Chroma]] / [[Qdrant]] 等向量库**：传统向量库面向高维相似度与在线增量写入，`Knolo-Core` 面向**只读分发、跨团队/跨智能体可验证交接与确定性回放**；
   - **相比于 [[MemPalace]]**：`MemPalace` 解决“个人编码会话原文长期留存”，`Knolo-Core` 解决“企业制度/规范/取证包如何像 Docker 镜像一样加密防篡改分发并出具引用回执”。

---

## 🛠️ 快速上手与配置

```bash
# 1. 全局安装 Knolo CLI
npm install -g @knolo/cli

# 检索、拉取、校验知识包，或结合本地 Ollama 执行有据问答
knolo search "refund policy"
knolo info acme/refund-policy
knolo add acme/refund-policy@1.2.0
knolo verify ./path/to/knowledge.v5
knolo ask "what is the refund window?" --model llama3.2
```

```json
// 2. 在 MCP 客户端中挂载只读本地 @knolo/mcp 服务（knolo-mcp.json 需使用绝对路径）
{
  "mcpServers": {
    "knolo": {
      "command": "npx",
      "args": [
        "-y",
        "@knolo/mcp",
        "--config",
        "/absolute/path/to/knolo-mcp.json"
      ]
    }
  }
}
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：企业规章/退款政策/合规标准发布、金融与法务证据包跨智能体交接、离线安全环境（Air-gapped）AI 辅助诊断、以及需要回答“模型究竟依据哪份固定版本条款得出结论”的审计场景；
- **潜在不足 / 局限性**：定位是不可变只读快照知识包，不适合毫秒级高频实时写入的动态用户状态记忆（实时动态实体关系演化仍建议结合 [[Graphiti]]）；社区尚处早期爆发阶段，生态规模小于成熟向量库；
- **个人评估结论**：**极具工程启发性的 RAG 架构新物种**，将软件供应链的“不可变镜像 + Digest Pinning + 审计回执”理念精准引入了 Agent 知识层。
