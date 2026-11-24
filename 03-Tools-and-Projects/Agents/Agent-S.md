---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/simular-ai/Agent-S"
stars: "13k+"
license: "Apache-2.0"
date_added: 2026-11-24
---

# 📦 Agent-S

> **一句话简介**：面向真实操作系统与多任务桌面环境的开源多模态自主 GUI 智能体框架，OSWorld 权威基准跑分登顶，提出经验增强的分层主动规划（Manager-Worker）与混合视觉定位机制（Mixture of Grounding）。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/simular-ai/Agent-S) |
| **技术栈** | Python / PyAutoGUI / pywinauto / Multimodal LLMs / OSWorld |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[UI-TARS]], [[OmniParser]], [[Open-Interpreter]], [[OpenHands]] |

---

## 🚀 核心特性与亮点

1. **经验增强的分层主动规划架构（Experience-Augmented Hierarchical Planning）**：
   - 彻底打破单步端到端模型在长程复杂桌面操作中“易迷航、视野局限”的死穴；
   - 采用 **Manager-Worker** 双层解耦设计：
     - **Manager 模块**：充当全局大脑，负责将用户的高级自然语言指令（如“在 Excel 中汇总报表并导出为 PDF 发送至 Slack”）分解为结构化子任务 DAG，并主动检索外部网络与历史成功轨迹库；
     - **Worker 模块**：充当灵巧双手，专注于当前单步屏幕动作（点击、输入、热键、滚动）的执行与即时校验。
2. **混合视觉与系统树定位机制（Mixture of Grounding, MoG）**：
   - 传统基于纯视觉的点击定位往往在密集 UI 或高分辨率屏幕上面临亚像素偏移，而纯系统可访问性树（Accessibility Tree）在 Electron、Canvas 或自绘应用中容易节点缺失；
   - Agent-S 独创 **MoG 机制**，将操作系统原生 UI-Tree 元素元数据与多模态大模型的视觉 Bounding Box 坐标进行交叉互补与投票，定位成功率远超单一范式。
3. **经验驱动搜索与自主容错闭环（Experience-Driven Search & bBoN）**：
   - 引入行为级最佳优先采样（Behavior Best-of-N, bBoN），通过屏幕前后帧的视觉差分（Visual Delta）评估当前动作的有效性；
   - 当遇到误点、弹窗阻断或网络卡顿时，触发自主反思机制并执行回滚（Rollback），自动重试替代路径，杜绝任务死锁。
4. **全平台操作系统支持与 OSWorld 权威标杆**：
   - 在计算机操作（Computer Use）领域最具挑战性的 **OSWorld** 基准测试中连续刷新开源模型纪录，超越基础人类基准；
   - 跨平台兼容 Windows、macOS 与 Linux/Ubuntu，通过标准化 ACI（Agent-Computer Interface）封装系统底层键鼠事件。
5. **与同类工具对比**：
   - **相比于 UI-TARS / OmniParser**：UI-TARS 与 OmniParser 重点在于单点视觉解析与绝对坐标输出，缺乏全局长程任务规划与历史经验检索；Agent-S 是全栈智能体框架，可将 OmniParser 作为其底层的定位插件之一；
   - **相比于 Open-Interpreter**：Open-Interpreter 偏向于命令行与代码沙箱执行，难以对原生 GUI 桌面软件（如 Adobe、Office、专业 CAD 客户端）进行灵巧交互；Agent-S 专精于真实视窗桌面级应用的主动操作。

---

## 🛠️ 快速上手与配置

### 1. 安装与环境依赖

```bash
# 克隆仓库并安装核心依赖
git clone https://github.com/simular-ai/Agent-S.git
cd Agent-S
pip install -r requirements.txt

# 安装操作系统交互及图像依赖
pip install pyautogui pywinauto opencv-python pillow
```

### 2. 初始化与启动 GUI Agent 执行任务

```python
import os
from agent_s import AgentS, OSWorldEnv

# 1. 初始化操作系统运行环境适配器
env = OSWorldEnv(platform="windows")  # 支持 "windows", "macos", "ubuntu"

# 2. 配置 Agent-S 引擎（配置 Manager 与 Worker 的模型底座）
agent = AgentS(
    manager_model="claude-3-7-sonnet",      # 负责全局长程拆解与规划
    worker_model="gpt-4o",                 # 负责细粒度视觉定位与键鼠动作
    enable_experience_retrieval=True,       # 启用历史轨迹经验库检索
    grounding_mode="mixture"                # 启用视觉 + UI-Tree 混合定位
)

# 3. 执行复杂桌面级端到端任务
task_instruction = "打开浏览器下载最新的财报表格，并在 Excel 中计算总和后保存到桌面"
trajectory = agent.run(instruction=task_instruction, env=env)

print(f"Task completed with status: {trajectory.status}")
print(f"Executed action steps: {len(trajectory.steps)}")
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：
  - 缺乏标准 API 的企业遗留桌面软件（ERP、CRM、本地报税客户端）的自动化业务流程接管；
  - 跨多款复杂桌面应用（如从 CAD 软件导出工程图并嵌入 Office 文档）的长流程端到端自动化；
  - 自动化 UI 探索性回归测试与操作系统级兼容性验证。
- **潜在不足 / 局限性**：
  - 多模态截屏推理与多步规划的 Token 消耗量较大，高频刷新下调用成本较高；
  - 极端动态渲染界面（如 3D 渲染器、高帧率视频播放界面）的视觉差分自愈机制可能受到干扰；
  - 在无沙箱隔离的真实宿主机上运行需严格配置危险操作门禁，防止误删核心系统文件。
- **个人评估结论**：**建议引入并深入评估（status/evaluating）**。在 Computer Use 智能体赛道中，Agent-S 代表了目前开源界最严谨、规划层级最清晰的架构范式，非常适合作为构建高自主性桌面智能体机器人的底座。
