---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/morluto/rea"
stars: "115k+"
license: "MIT"
date_added: 2026-12-09
---

# 📦 REA

> **一句话简介**：**Reverse Engineer Anything (REA)** 是一款以**“证据优先（Evidence-First）”**为核心架构的开源软件逆向与二进制分析 CLI 及 **MCP Server**，将编程智能体安全桥接至本地 Ghidra/IDA/Hopper 与静态 JS/Electron/固件解析链，强制区分直接观测（Observations）与工具推导（Derivations），彻底遏制无源码分析场景下的模型幻觉。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/morluto/rea) |
| **技术栈** | TypeScript / Node.js (`rea-agents` npm) / Model Context Protocol (MCP) / Ghidra & Headless Decompilers |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[FastMCP]], [[Cline]], [[Orca]], [[OpenShell]] |

---

## 🚀 核心特性与亮点

1. **严格的认识论分层与内容寻址 `Evidence` 对象**：
   - 传统 LLM 在分析反编译伪代码或混淆前端包时极易“脑补”不存在的调用链。REA 在规范（`AGENTS.md`）与协议输出中强制切分四类信息：**Observations**（原始字节、字面量字符串、入口点、导出符号等直接观测事实）、**Derivations**（Ghidra/Hopper/JADX 等工具计算出的控制流图、交叉引用 xrefs、依赖图）、**Inferences**（模型推断）与 **Unknowns**（尚未覆盖的盲区）；
   - 每次工具返回都封装为带 **SHA-256 目标指纹与来源工具溯源** 的稳定 `Evidence` 对象，Agent 在多轮调查中通过 Evidence ID 精确引用，避免重复跑重型反编译引擎且支持冲突检测。
2. **多模态软件制品全覆盖（Native / JS & Electron / Firmware）**：
   - **原生二进制（`.exe` / `.dll` / `.so` / Mach-O）**：以无头/临时数据库方式调度本地 Ghidra、IDA Pro、Hopper 或 Kuna 提取汇编、伪代码与符号交叉引用，不修改原始二进制字节；
   - **JavaScript 与 Electron 应用**：无需启动应用或依赖重型反编译器，直接静态解包 ASAR 归档、解析 Source Maps、路由与 Electron IPC 通信边界；
   - **固件与移动端包体**：支持 Android APK（ADB/Apktool）、.NET 程序集、WebAssembly、Apple Image4、Qualcomm MBN、Android DTBO 与 UBI 卷等专用格式。
3. **一键式多 Agent 客户端注册与独立 JSON CLI**：
   - 通过 `npx rea-agents setup` 自动检测本地工具链、备份现有配置并向 Claude Code、Cursor、Codex、Windsurf 或 Gemini CLI 注入 MCP 服务；同时支持脱离 MCP 单独运行 `--json` 流水线。
4. **与同类工具对比**：
   - **相比于直接给 Agent 挂载原始 Ghidra MCP 插件**：通用反编译 MCP 往往把海量无约束文本直接倾倒进上下文，既烧 Token 又容易让模型把“反编译器猜测的变量名/类型”当成客观事实；`REA` 增加了**认识论边界（Observation vs Derivation）**、**内容寻址 Evidence 账本**与**静态 JS/固件开箱即用流水线**。

---

## 🛠️ 快速上手与配置

### 1. 交互式接入 Claude Code / Cursor / Codex

```bash
# 检测本地环境、备份已有配置并注册 REA MCP Server
npx rea-agents setup
```

### 2. 独立命令行静态分析（输出结构化 JSON Evidence）

```bash
# 对 Electron/Web 应用目录或 ASAR 包执行静态分析（不运行目标代码）
npx -y rea-agents@latest analyze-javascript-application /absolute/path/to/app --json
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：安全团队对第三方 SDK/闭源客户端做合规审计与漏洞排查、遗留无源码老旧系统（`.NET` / Native / Electron）的协议与行为重建、Android APK 与嵌入式固件自动化静态测绘；
- **潜在不足 / 局限性**：核心代码采用 MIT 协议，但底层对接的第三方后端（如 IDA Pro、Hopper 等商业工具）仍受各自独立授权限制；针对高强度加壳、虚拟化混淆（VMProtect）二进制，静态推导仍需配合动态沙箱验证；
- **个人评估结论**：**强烈建议安全与逆向工程师引入**——其“强制隔离直接观测、工具推导与未知盲区”的 `Evidence` 协议设计非常值得迁移到所有高可靠性 Agent 工具链中，详见 [[证据驱动的无源码软件分析智能体架构：基于 REA 的 Observation-Derivation 认识论边界、内容寻址 Evidence 与多后端 MCP 实战]]。
