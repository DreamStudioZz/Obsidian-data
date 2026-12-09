---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/wrong-nebula/sculta"
stars: "13k+"
license: "GPL-3.0-or-later"
date_added: 2026-12-09
---

# 📦 Sculta

> **一句话简介**：原名 `forma` 的超轻量级（仅 ~1.7 MB）纯 Rust + WebAssembly **AI 智能体专用无头 3D B-rep CAD 建模引擎与 MCP 服务**，以确定性 `Sculta-Pipe` 声明式管道语言取代近 1 GB 的无头 Blender 运行时，面向 Agent 提供 `eval / inspect / tx / export` 事务型几何闭环。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/wrong-nebula/sculta) |
| **技术栈** | Rust / WebAssembly (`sculta-3d` npm) / B-rep Polyhedral Kernel / Sculta-Pipe DSL / stdio MCP |
| **许可证** | GPL-3.0-or-later |
| **相关关联** | 关联专题: [[CLI-Anything]], [[FastMCP]] |

---

## 🚀 核心特性与亮点

1. **极致体积与零 GUI 依赖的纯 Rust 几何内核**：
   - 原生编译产物仅约 **1.2–1.7 MB**（对比无头 Blender 5.3 约 953 MB–1 GB+ 体量），无需安装显卡驱动、X11/EGL 虚拟显示环境或重型 Python `bpy` 运行时，天然支持通过 WebAssembly 打包为 `sculta-3d` npm 包跨平台即开即用。
2. **`Sculta-Pipe` 声明式管道语言与多格式工业导出**：
   - 摒弃大模型编写 `bpy` 脚本极易出现上下文 API 幻觉与非流形破面的缺陷，采用简洁的可组合管道语法（如 `box(4, 2, 0.4) | bevel(...) | mat(...)`）确定性构建闭合（Watertight）实体，直接导出 **GLB、STEP (AP214)、STL** 以及多视角 **PNG 渲染图** 与 **SVG 工程线框图**；
   - 官方基准测试显示，在 AI 生成程序化 3D 几何与 STEP 导出任务上，Sculta 工作流耗时显著优于 Blender 5.3（最高达 **85× 提速**），同时输出 Token 消耗更低、一次通过率更高。
3. **专为 Agent 设计的 4 原语事务型 MCP Server（`sculta-mcp`）**：
   - 内置轻量 `stdio` MCP 服务，仅向大模型暴露 4 个高度凝练的正交工具原语：**`eval`**（执行脚本并返回几何/渲染反馈）、**`inspect`**（结构化拓扑与尺寸检查）、**`tx`**（事务性状态变更与回滚）、**`export`**（生成最终交付资产），配合 `sculta lint` 与 `--strict` 模式将几何错误拦截在推理闭环内。
4. **与同类工具对比**：
   - **相比于无头 Blender + [[CLI-Anything]]**：Blender 适合影视级复杂材质渲染与高面数雕刻，但容器镜像笨重且 `bpy` 状态机晦涩；`Sculta` 聚焦**精密参数化 B-rep 零件、工程结构件与高确定性 CAD 资产生成**，工具面极小、冷启动毫秒级、更适合高频 Agent 迭代试错。

---

## 🛠️ 快速上手与配置

### 1. 通过 NPM / Wasm 零编译接入 MCP 客户端

在 Claude Code、Cursor（`.cursor/mcp.json`）等客户端中直接配置 `sculta-mcp`：

```json
{
  "mcpServers": {
    "sculta": {
      "command": "npx",
      "args": ["-y", "-p", "sculta-3d", "sculta-mcp"]
    }
  }
}
```

### 2. 本地源码构建与 `Sculta-Pipe` CLI 验证

```bash
# 从源码编译原生 Rust 二进制 (约 1.7 MB)
git clone https://github.com/wrong-nebula/sculta.git
cd sculta
cargo build --release

# 运行严格模式校验并一次性导出 GLB 模型、PNG 预览与 SVG 视图
./target/release/sculta eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4) | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
EOF

# 静态语法检查与拓扑检查
./target/release/sculta lint
./target/release/sculta inspect
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：AI 辅助工业零件设计（STEP 导出）、3D 打印原型自动化生成（STL）、Web3D/数字孪生场景参数化白模构建（GLB），以及任何希望在无 GPU 容器或边缘节点中集成 3D 建模能力的 Agent 流水线；
- **潜在不足 / 局限性**：许可证为 **GPL-3.0-or-later**（强传染性 Copyleft），闭源商业 SaaS 若将其静态链接进核心代码需谨慎评估合规边界（推荐通过独立进程 CLI / stdio MCP 边界调用）；在影视级有机曲面、骨骼动画与 PBR 写实光照领域仍不可替代 Blender；
- **个人评估结论**：**强烈建议引入工具箱**——它是“为 AI Agent 重写传统重型软件内核（而非仅仅外挂 Wrapper）”的典范实践，详见实践沉淀 [[无头 3D CAD 与确定性几何智能体架构：基于 Sculta 的纯 Rust B-rep 引擎、Sculta-Pipe 声明式管道与事务型 MCP 闭环实战]]。
