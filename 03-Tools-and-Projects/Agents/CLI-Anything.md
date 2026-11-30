---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/HKUDS/CLI-Anything"
stars: "66k+"
license: "Apache-2.0"
date_added: 2026-11-30
---

# 📦 CLI-Anything

> **一句话简介**：由香港大学数据智能实验室（HKUDS）开源的**传统软件 Agent 化改造框架**，通过分析软件源码并运行 7 阶段自动化流水线，为 GIMP、Blender、LibreOffice 等复杂桌面应用自动生成带 `--json` 输出与有状态 REPL 的确定性 Python CLI 脚手架，彻底告别脆弱的截屏像素点击式 GUI 操控。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/HKUDS/CLI-Anything) |
| **技术栈** | Python (`Click`, `pytest`) / `HARNESS.md` 流水线 / `SKILL.md` / `CLI-Hub` |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[UI-TARS]], [[OmniParser]], [[Agent-S]], [[Browser-Use]], [[E2B]] |

---

## 🚀 核心特性与亮点

1. **源码级 7 阶段自动化 CLI 生成流水线（`HARNESS.md`）**：
   - 将任意本地源码目录或 GitHub 仓库作为输入，自动执行标准化闭环：
     1. **Analyze**：扫描源码结构，定位底层核心引擎与内部 API；
     2. **Design**：设计命令分组、数据模型与执行状态模型；
     3. **Implement**：基于 **Click** 框架生成 Python CLI，内置有状态 REPL、`--json` 结构化标志及多步 `undo/redo` 历史回滚；
     4. **Plan Tests**：制定覆盖边界条件与引擎行为的测试蓝图（`TEST.md`）；
     5. **Write Tests**：落地单元测试、中间产物校验、真实后端 E2E 测试与 CLI 子进程集成测试；
     6. **Document**：生成 `SKILL.md` 说明手册，让各类编码/任务智能体即刻掌握调用方式；
     7. **Publish**：打包为可直接安装并加入系统 `PATH` 的标准 CLI 工具。
2. **原生面向 LLM 的高确定性交互协议**：
   - 所有生成的命令统一支持 `--json` 输出，彻底消除非结构化终端文本解析错误；
   - 内置持久会话的 REPL 状态机与 `undo/redo` 机制，允许智能体在参数调优或建模出错时精准回退，配合 `refine` 命令可持续补全遗漏的高级功能映射。
3. **`CLI-Hub` 开箱即用注册表生态**：
   - 官方已验证并分发多个复杂软件的预构建 CLI 封装，包括 `cli-anything-gimp`（图层与滤镜批处理）、`cli-anything-blender`（直连 `bpy` 无头 3D 建模渲染）、`cli-anything-libreoffice`（文档格式转换与表格处理），以及 OBS Studio、Inkscape、Audacity、Shotcut、Kdenlive、Draw.io 等。
4. **与同类工具对比**：
   - **相比于纯视觉 GUI 智能体（[[UI-TARS]] / [[OmniParser]] / [[Agent-S]]）**：视觉方案需持续截图、消耗海量多模态 Token 并易受 DPI 缩放、弹窗或界面改版影响；`CLI-Anything` 直接调用软件底层引擎或 Headless 接口，速度提升数个数量级且执行结果完全可预测、可单测验证；
   - **相比于人工手写 MCP Server**：免除了为庞大桌面软件逐一编写接口胶水代码的人力成本，直接借助 AI 编程代理自动完成源码测绘、测试与打包。

---

## 🛠️ 快速上手与配置

### 1. 通过 CLI-Hub 安装预构建软件封装

```bash
# 方式一：安装 CLI-Hub 元技能（兼容 Claude Code / Cursor 等）
npx skills add HKUDS/CLI-Anything --skill cli-hub-meta-skill -g -y

# 方式二：安装 Python 版 CLI-Hub 包管理器
pip install cli-anything-hub
```

### 2. 安装生成器插件并从源码生成专属 CLI

```bash
# 1. 将生成器克隆至 Claude Code 插件目录并安装基础依赖
cd ~/.claude/plugins
git clone https://github.com/HKUDS/CLI-Anything.git
pip install click pytest

# 2. 在编码智能体会话中指定目标软件源码或 GitHub 仓库自动生成
/cli-anything /path/to/software/source
```

### 3. 智能体侧调用生成后的 CLI（示例概念）

```bash
# 通过 --json 获取结构化执行结果，供下游 Agent 精确解析
cli-anything-libreoffice convert --input report.docx --to pdf --json
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：需要让 AI 智能体稳定批量操控专业开源桌面软件（如自动剪辑、3D 渲染流水线、文档批量排版转换、图像自动化处理）且目标软件具备开源代码或可控 API 的生产环境；
- **潜在不足 / 局限性**：生成的 CLI 属于外层封装，宿主机必须物理安装对应原版二进制程序（如 Blender / GIMP / LibreOffice），且大型软件的极冷门插件或着色器特性可能存在覆盖盲区；在长循环 REPL 操作中需防范进程异常导致的“状态漂移”；此外直接操作本地真实软件存在误删文件或宏执行风险，需配合隔离环境；
- **个人评估结论**：**极具工程落地价值**，为“非纯 Web 传统软件如何接入自主智能体”提供了比纯视觉点击更可靠的标准解法，建议优先纳入内部自动化工具链评估。
