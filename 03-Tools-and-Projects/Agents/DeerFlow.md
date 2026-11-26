---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/bytedance/deer-flow"
stars: "85.8k+"
license: "MIT"
date_added: 2026-11-26
---

# 📦 DeerFlow

> **一句话简介**：字节跳动开源的长程自主“超级智能体运行底座（SuperAgent Harness）”，基于 LangGraph 构建，原生整合子智能体并行编排、Docker/K8s/云端沙箱隔离执行、可扩展 Skills 与 MCP 服务以及长程上下文压缩能力。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/bytedance/deer-flow) |
| **技术栈** | Python 3.12+ / LangGraph / LangChain / Docker & K8s Sandbox / Next.js / MCP |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[LangGraph]], [[DeepAgents]], [[OpenManus]], [[OpenHands]], [[E2B]] |

---

## 🚀 核心特性与亮点

1. **从深度研究框架全面重构为通用 SuperAgent Harness（2.0 架构）**：
   - `DeerFlow 2.0` 彻底重写了初代 Deep Research 架构，定位于“开箱即用、可拆解可定制”的超级智能体运行时底座；
   - 基于 [[LangGraph]] 与 LangChain 构建持久状态循环，覆盖深度调研、数据管道构建、可视化看板生成与全栈自动化交付等分钟级至小时级长程任务。
2. **多级隔离沙箱执行架构与标准化工作目录**：
   - 原生将文件读写、Shell 命令与代码执行隔离在容器沙箱（`AioSandboxProvider`、Docker/K8s 或 BytePlus veFaaS / boxd 云沙箱）中，避免宿主机越权风险；
   - 约定确定性的沙箱三段式目录契约：`/mnt/user-data/uploads/`（用户输入附件）、`/mnt/user-data/workspace/`（脚本与中间计算工作区）、`/mnt/user-data/outputs/`（最终报告与交付产物）。
3. **动态子智能体委派与长程上下文治理**：
   - 主控规划器将复杂目标拆解后，并行派发至具备独立上下文与工具权限限制的子智能体执行；
   - 支持长期记忆持久化、自动/手动上下文压缩（Context Compaction）及可选 SQLite/Redis Checkpoint 历史追溯，防止超长任务发生 Token 爆炸。
4. **可扩展 Skills、MCP OAuth 与跨模型路由**：
   - 支持通过标准化 Python 函数或带 OAuth 认证流的 MCP Server 扩展工具生态，原生集成智能搜索抓取套件 InfoQuest；
   - 支持 Doubao-Seed-2.0-Code、DeepSeek、Qwen、OpenAI、Claude、Gemini 等多模型统一配置，并可通过 Webhook / WebSocket 对接飞书（Lark）、Slack、Telegram 等 IM 平台。
5. **与同类工具对比**：
   - **相比于 [[DeepAgents]]**：`DeepAgents` 是轻量级 Python SDK 库，适合直接嵌入已有 Python 后端；`DeerFlow` 则提供包含 Web 控制台（`localhost:2026`）、AIO 容器沙箱编排、前端交互与 IM 网关在内的完整端到端工作台（配套 `LLM Space` 可进行单步回放与评测）；
   - **相比于 [[OpenManus]]**：`DeerFlow 2.0` 在生产级 Docker/K8s 多租户沙箱隔离、MCP OAuth 授权与中文办公生态（如飞书、BytePlus InfoQuest）集成上更为完善。

---

## 🛠️ 快速上手与配置

### 1. 克隆项目与交互式配置

```bash
git clone https://github.com/bytedance/deer-flow.git
cd deer-flow

# 交互式初始化配置向导（约 2 分钟生成 config.yaml 与 .env）
make setup

# 配置好模型 API Key 后执行环境体检
make doctor
```

### 2. 启动 Docker 沙箱与全栈服务

```bash
# 1. 拉取并初始化 AIO 沙箱镜像
make docker-init

# 2. 启动后端、前端与沙箱网络服务（访问 http://localhost:2026）
make docker-start
```

### 3. `config.yaml` 沙箱与 Python Client 调用示例

```yaml
# config.yaml 核心沙箱配置片段
sandbox:
  use: deerflow.community.aio_sandbox:AioSandboxProvider
```

```python
from deerflow.client import DeerFlowClient

# 初始化连接本地或远程 DeerFlow 服务端的客户端
client = DeerFlowClient()

# 触发跨步自主分析与产物交付任务
response = client.chat(
    prompt="读取 uploads 目录中的销售数据，编写 Python 清洗脚本并生成可视化分析报告至 outputs 目录。",
    thread_id="sales-pipeline-20261126"
)
print(response)
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：
  - 企业内部需要“上传数据 -> 沙箱写代码分析 -> 生成报告/图表/PPT”的端到端智能数据分析与研究工作台；
  - 需要通过飞书、Slack 等企业 IM 入口触达、且要求强容器隔离与操作审计的长程自动化助手；
  - 需快速验证复杂多智能体协作并借助配套 `LLM Space` 进行单步失败回放的研发团队。
- **潜在不足 / 局限性**：
  - 完整栈依赖 Docker、Node.js 22+、pnpm 与 `uv` 等组件，本地全栈部署对开发机内存与容器环境有一定要求；
  - 2.0 版本与 1.x 分支代码完全不兼容，老版本自定义插件需按新 Harness 接口迁移。
- **个人评估结论**：**建议引入评估（status/evaluating）**。`DeerFlow` 2.0 精准把握了从“Prompt 链”向“带沙箱、带文件系统和子智能体隔离的 Harness 运行时”演进的工程规律，适合作为企业级内部超级智能体工作台的参考底座。
