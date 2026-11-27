---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/ag-ui-protocol/ag-ui"
stars: "17.2k+"
license: "MIT"
date_added: 2026-11-27
---

# 📦 AG-UI

> **一句话简介**：开放、轻量、基于事件流的 **Agent-User Interaction Protocol（智能体-用户交互协议）**，与 MCP（Agent-Tool）和 A2A（Agent-Agent）互补，专门标准化后端自主智能体与前端 UI（Web / 移动端 / CLI）之间的实时流式通信、共享状态同步、生成式 UI 与人机协同审批。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/ag-ui-protocol/ag-ui) |
| **技术栈** | TypeScript (`@ag-ui/core`, `@ag-ui/client`) / Python (`ag-ui-protocol`) / FastAPI / SSE & WebSockets |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[CopilotKit]], [[LangGraph]], [[CrewAI]], [[Mastra]], [[PydanticAI]], [[Agno]] |

---

## 🚀 核心特性与亮点

1. **填补 Agent 协议栈最后一块拼图（Agent ↔ User 标准化）**：
   - 在智能体工程栈中，MCP 解决了“智能体如何调用外部工具”，A2A 解决了“智能体之间如何协作”，而 `AG-UI` 专注于标准化“**智能体如何与人类前端界面交互**”；
   - 采用基于 HTTP SSE / WebSocket 的轻量事件流架构，兼容主流智能体框架（[[LangGraph]]、[[CrewAI]]、[[Mastra]]、[[PydanticAI]]、[[Agno]]、[[AG2]] 等），实现后端编排框架与前端展示层彻底解耦。
2. **约 31 种强类型事件家族与状态同步原语**：
   - **生命周期事件**：`RUN_STARTED`、`RUN_FINISHED`、`RUN_ERROR`、`STEP_STARTED`、`STEP_FINISHED`，精确追踪多步推理节点耗时与失败边界；
   - **流式文本与工具调用事件**：`TEXT_MESSAGE_START/CONTENT/END` 与工具调用参数增量事件，支持实时透明展示工具输入、执行进度与中间思考；
   - **增量状态同步（`STATE_DELTA` / `STATE_SNAPSHOT`）**：支持前后端共享状态双向增量同步（JSON Patch），避免长对话与复杂工作流重复全量传输上下文。
3. **原生支持生成式 UI（Generative UI）与人机协同（Human-in-the-Loop）**：
   - 允许后端智能体通过结构化事件流动态驱动前端渲染图表、审批表单、交互看板等自定义组件；
   - 原生规范化“中断 -> 等待人类确认/修改参数 -> 恢复执行”的 HitL 交互闭环。
4. **Python 与 TypeScript 双栈强类型 SDK**：
   - Python 侧 `ag_ui.core` 基于 Pydantic 提供 `snake_case` 模型（如 `thread_id`、`run_id`）并自动映射 Wire 层的 `camelCase`（`threadId`、`runId`），配合 `EventEncoder` 一行完成 SSE 编码；
   - TypeScript 侧提供 `@ag-ui/core` 与 `@ag-ui/client`（`HttpAgent`）以及 AG-UI Dojo 调试演练场。
5. **与同类工具对比**：
   - **相比于直接使用 [[CopilotKit]]**：`CopilotKit` 是面向 React 应用的完整全栈框架与 UI 组件库，而 `AG-UI` 是其联合主流社区抽象出的**底层开放通信协议**，可用于自研前端、CLI、Flutter/移动端或非 React 框架；
   - **相比于自定义 FastAPI SSE 格式**：免除了各团队手写私有事件格式、手动处理断线续传和 Pydantic/TS 类型对齐的胶水代码，可直接复用官方 SDK 与框架适配器。

---

## 🛠️ 快速上手与配置

### 1. 安装服务端（Python）与客户端（TypeScript）SDK

```bash
# Python Agent 服务端 SDK
pip install ag-ui-protocol fastapi uvicorn

# TypeScript / React 客户端 SDK
pnpm add @ag-ui/core @ag-ui/client
```

### 2. Python FastAPI + `EventEncoder` 最小服务端示例

```python
import uuid
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
from ag_ui.core import (
    EventType,
    RunAgentInput,
    RunFinishedEvent,
    RunStartedEvent,
    TextMessageContentEvent,
    TextMessageEndEvent,
    TextMessageStartEvent,
)
from ag_ui.encoder import EventEncoder

app = FastAPI()

@app.post("/agent")
async def run_agent(input_data: RunAgentInput, request: Request):
    encoder = EventEncoder(accept=request.headers.get("accept"))
    run_id = input_data.run_id or str(uuid.uuid4())
    thread_id = input_data.thread_id or str(uuid.uuid4())

    async def event_stream():
        yield encoder.encode(
            RunStartedEvent(type=EventType.RUN_STARTED, thread_id=thread_id, run_id=run_id)
        )
        msg_id = str(uuid.uuid4())
        yield encoder.encode(
            TextMessageStartEvent(type=EventType.TEXT_MESSAGE_START, message_id=msg_id, role="assistant")
        )
        yield encoder.encode(
            TextMessageContentEvent(
                type=EventType.TEXT_MESSAGE_CONTENT,
                message_id=msg_id,
                delta="已通过 AG-UI 协议建立实时事件流。",
            )
        )
        yield encoder.encode(
            TextMessageEndEvent(type=EventType.TEXT_MESSAGE_END, message_id=msg_id)
        )
        yield encoder.encode(
            RunFinishedEvent(type=EventType.RUN_FINISHED, thread_id=thread_id, run_id=run_id)
        )

    return StreamingResponse(event_stream(), media_type="text/event-stream")
```

### 3. TypeScript 客户端消费事件流

```typescript
import { HttpAgent } from "@ag-ui/client";

const agent = new HttpAgent({ url: "http://localhost:8000/agent" });

const stream = await agent.run({
  threadId: "thread_001",
  runId: "run_001",
  messages: [{ id: "m1", role: "user", content: "分析本周线上慢查询趋势" }],
  tools: [],
  context: [],
});

for await (const event of stream) {
  if (event.type === "TEXT_MESSAGE_CONTENT") {
    process.stdout.write(event.delta);
  }
}
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：
  - 企业内部需要统一接入多种后端框架（如部分业务用 [[LangGraph]]、部分用 [[PydanticAI]] 或 [[CrewAI]]），但前端希望保持同一套交互渲染引擎与审批组件的平台团队；
  - 需要高频工具调用透明度、长任务步骤进度条、前后端共享看板状态以及 Generative UI 动态组件的复杂 Agent 应用。
- **潜在不足 / 局限性**：
  - 协议本身聚焦于交互通信契约，不负责后端任务队列持久化或长周期 Checkpoint 存储（仍需结合 LangGraph Checkpointer 或 Redis）；
  - 不同后端框架适配器对高级事件（如细粒度 JSON Patch `STATE_DELTA`）的覆盖度存在差异，引入前需在 AG-UI Dojo 中实测目标适配器。
- **个人评估结论**：**建议引入（status/evaluating）**。作为智能体生态中继 MCP 之后最具共识的前后端交互协议，`AG-UI` 能显著降低前后端联调与切换 Agent 编排框架的迁移成本。
