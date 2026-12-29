---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/HKUDS/Vibe-Trading"
stars: "44.4k+"
license: "MIT"
date_added: 2026-12-29
---

# 📦 Vibe-Trading

> **一句话简介**：香港大学数据科学实验室（HKUDS）开源的 **Agent 原生个人量化投研与交易平台**，集多智能体投委会协同、**Alpha Zoo** 因子库（带 AST 纯度门禁与断网回测沙箱）与 **Shadow Account** 实盘交易行为归因于一体。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/HKUDS/Vibe-Trading) |
| **技术栈** | Python 3.11+ (FastAPI / LangGraph) / React / Docker / MCP / yfinance / AKShare / CCXT |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[LangGraph]], [[DeerFlow]], [[OpenManus]], [[FastMCP]] |

---

## 🚀 核心特性与亮点

1. **多智能体投研分工与端到端策略生命周期**：
   - 借助多智能体协作编排（如多空辩论的 *Investment Committee*、因子挖掘 *Quant Strategy Desk* 与 *Risk Management Desk*），将自然语言研究意图直接拆解为数据拉取、信号构建、回测诊断与模拟执行闭环。
2. **Alpha Zoo 标准化因子库与双重安全门禁**：
   - 聚合 **GTJA191**、微软 **Qlib Alpha158**、**Alpha101** 及学术异象因子库，支持在 CSI300、S&P 500、Nifty 100 等资产池一键按 IC 与样本外表现自动筛选归类（*alive / reversed / dead*）；
   - **安全与无未来函数防护**：所有 LLM 生成的因子表达式必须先经过 **AST 静态语法树解析**（阻断任意代码执行与前视偏差），并在启用 `pytest-socket` 网络切断的沙箱环境中完成验证。
3. **Shadow Account 行为诊断与情绪归因**：
   - 突破传统“先写策略再回测”的单一路径，支持导入富途（Futu）、东方财富、盈透（Interactive Brokers）等真实交易 CSV 流水，逆向提取持仓周期、胜率、盈亏比及认知偏差（处置效应、追涨杀跌、过度交易）；
   - 自动提炼带显式入场/止损条件（如 RSI 阈值与前期收益边界）的并行“影子策略”，量化对比“严格执行规则 vs 主观人工干预”的收益差异。
4. **全渠道接口与券商连接器解耦**：
   - 内置 `yfinance`、OKX、AKShare 公开行情零 Token 回退支持，并解耦适配 Paper Trading、只读持仓诊断与受限额约束的实盘连接器；同时提供 TUI/CLI、Web UI（`8899` 端口）、MCP Server 及 Telegram/Slack/Discord/微信定时研报推送，且可将常用分析流自动沉淀为跨会话持久 Skill。
5. **与同类工具对比**：
   - **相比于通用 Deep Research 框架（如 [[GPT-Researcher]] / [[DeerFlow]]）**：`Vibe-Trading` 内置严谨的量化因子 AST 校验、断网回测沙箱与实盘行为影子归因体系，避免了通用智能体“只靠文本研报胡乱给交易建议”的工程缺陷。

---

## 🛠️ 快速上手与配置

```bash
# 方式 1：Docker Compose 一键拉起 Web UI (http://localhost:8899)
git clone https://github.com/HKUDS/Vibe-Trading.git
cd Vibe-Trading
cp agent/.env.example agent/.env   # 填入 OpenAI / DeepSeek / OpenRouter 或 Ollama 配置
docker compose up --build
```

```bash
# 方式 2：Python 3.11+ 本地源码安装与 TUI/CLI 启动
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\Activate.ps1
pip install -e .
cp agent/.env.example agent/.env
vibe-trading init
vibe-trading
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：量化研究快速筛选与对标基准因子（Alpha Zoo）、个人或小团队基于历史交割单做交易纪律诊断（Shadow Account）、结合本地模型（[[Ollama]]）构建私有化金融投研 MCP 助手。
- **潜在不足 / 局限性**：金融市场高度非平稳，LLM 自动生成的条件规则与历史回测极易过拟合；任何涉及实盘委托的 Connector 均存在策略异常放大亏损的尾端风险，严禁在未经充分纸面交易（Paper Trading）与硬性资金限额下直接托管实盘账户。
- **个人评估结论**：**垂直领域多智能体工程设计的优秀范本**（MIT，★ 44.4k+）。其“AST 代码纯度门禁 + 断网沙箱 + Shadow Account 反向规则抽取”三板斧，对其他垂直行业（如风控、运维、供应链决策）的 Agent 落地同样极具启发价值。
