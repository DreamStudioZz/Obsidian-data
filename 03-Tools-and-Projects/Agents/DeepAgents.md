---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/langchain-ai/deepagents"
stars: "30.3k+"
license: "MIT"
date_added: 2026-11-25
---

# 📦 DeepAgents

> **一句话简介**：LangChain 开源的“开箱即用（Batteries-Included）”生产级长程自主智能体 Harness 框架，基于 LangGraph 持久化内核原生集成任务规划、虚拟文件系统上下文卸载、独立窗口子智能体派发与人机审批门禁。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/langchain-ai/deepagents) |
| **技术栈** | Python / LangGraph / LangChain / MCP / Virtual Filesystem |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[LangGraph]], [[OpenHands]], [[OpenManus]], [[Magentic-One]], [[Cline]] |

---

## 🚀 核心特性与亮点

1. **生产级长程 Agent Harness（超越浅层 Tool-Calling 循环）**：
   - 传统“模型 + 循环调用工具”的浅层智能体在面临数十步跨文件任务时，极易因上下文快速膨胀而迷失目标；
   - `DeepAgents` 封装了经生产验证的完整脚手架（Harness），内置基于 `write_todos` 的显式任务拆解与动态进度追踪机制，确保长链条执行不偏航。
2. **可插拔虚拟文件系统与上下文自动卸载（Context Offloading）**：
   - 原生提供 `ls`、`read_file`、`write_file`、`edit_file`、`grep`、`glob` 等文件原语，将冗长的工具输出、中间研究草稿和大文件从对话上下文中卸载到存储层；
   - 支持可插拔后端：内存状态（`StateBackend`）、带路径防穿越沙箱的本地目录（`FilesystemBackend`）、跨线程 LangGraph Store 或远程容器沙箱（如 Modal / Daytona），并在接近 Token 上限时自动触发历史摘要压缩。
3. **隔离上下文的子智能体派发（Subagent Spawning）**：
   - 主智能体可通过内置 `task` 委派工具按需启动专用子智能体（如代码编写、百页文档检索）；
   - 每个子智能体在完全隔离的子上下文窗口中消化海量中间步骤，最终仅向主线程返回精炼结构化结论，从根本上避免主上下文被噪声污染。
4. **持久化记忆、按需 Skills 与人机审批（HITL）**：
   - 支持通过 `AGENTS.md` 等规范文件跨会话加载项目级规范与长期记忆，并按需渐进式加载可复用 Skills 与外部 MCP 服务；
   - 借助 LangGraph Checkpointer 与 `interrupt_on` 策略，在执行 `write_file`、`edit_file` 或 `execute` 等敏感动作前自动挂起，等待人工审批、修改参数或拒绝后恢复执行。
5. **与同类工具对比**：
   - **相比于裸写 LangGraph 状态图**：LangGraph 提供底层图编排原语，但规划器、虚拟文件系统、摘要中间件与子智能体隔离需自行搭建；`DeepAgents` 直接构建在 LangGraph 之上，一行 `create_deep_agent()` 即可获得完整 Harness；
   - **相比于 OpenHands / Cline**：OpenHands 偏重完整容器化软件工程系统，Cline 聚焦 IDE 交互插件；`DeepAgents` 是轻量、模型中立且高度可编程的 Python SDK，可灵活嵌入自定义企业后端、研究助理或 CI 自动化流水线。

---

## 🛠️ 快速上手与配置

### 1. 安装依赖

```bash
# 推荐使用 uv 安装
uv add deepagents

# 或使用 pip 安装
pip install deepagents
```

### 2. 初始化带文件系统、子智能体与人工审批的 Deep Agent

```python
from deepagents import create_deep_agent
from deepagents.backends import FilesystemBackend
from langgraph.checkpoint.memory import MemorySaver

# 1. 初始化 Checkpointer（启用 interrupt_on 人工审批与断点恢复的必需组件）
checkpointer = MemorySaver()

# 2. 配置带路径防穿越保护的本地工作区后端
backend = FilesystemBackend(
    root_dir="./agent_workspace",
    virtual_mode=True
)

# 3. 定义具备独立上下文窗口的专用子智能体
coding_subagent = {
    "name": "code_writer",
    "description": "负责编写模块化 Python 脚本与单元测试。",
    "system_prompt": "你是一名资深软件工程师，请使用文件工具编写结构清晰的模块并完成验证。"
}

# 4. 组装 Deep Agent Harness
agent = create_deep_agent(
    model="openai:gpt-4o",
    system_prompt="你是研发主控智能体，负责拆解任务并将编码工作委派给 code_writer 子智能体。",
    backend=backend,
    subagents=[coding_subagent],
    interrupt_on={
        "write_file": True,
        "edit_file": True,
        "execute": {"allowed_decisions": ["approve", "reject"]}
    },
    checkpointer=checkpointer
)

# 5. 在持久化线程中启动执行
config = {"configurable": {"thread_id": "task-001"}}
response = agent.invoke(
    {"messages": [{"role": "user", "content": "编写一个质数计算工具 utils.py 并补充测试。"}]},
    config=config
)
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：
  - 企业内部需要长期记忆、可中断审批的多步深度研究（Deep Research）与数据分析助手；
  - 自动化代码重构、多模块生成与文档巡检流水线；
  - 需要与现有 LangGraph / LangSmith 可观测体系无缝打通的生产级 Agent 服务。
- **潜在不足 / 局限性**：
  - 高度依赖底层大模型稳定的 Tool-Calling 与复杂指令遵循能力，弱模型在多层级工具与子智能体切换时容易产生规划抖动；
  - 若开启真实磁盘读写与命令执行工具，在生产环境中必须配合容器沙箱与严格的路径边界策略，不能仅靠提示词约束。
- **个人评估结论**：**建议引入评估（status/evaluating）**。`DeepAgents` 精准提炼了新一代长程 Agent Harness 的核心设计模式（规划 + 文件系统卸载 + 子智能体隔离 + HITL），能显著缩短自研复杂智能体脚手架的试错周期。
