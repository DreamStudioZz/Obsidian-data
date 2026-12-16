---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "RAG-and-Data"
github: "https://github.com/run-llama/liteparse"
stars: "13.7k+"
license: "Apache-2.0"
date_added: 2026-12-16
---

# 📦 LiteParse

> **一句话简介**：由 [[LlamaIndex]] 开源的 **Rust 核心本地极速文档空间解析引擎**，提供 CLI、Python、TypeScript 与浏览器 WASM 全栈接口；搭配 **OCRia-nano-1.5**（32M 参数 / ~55 MB）可在普通 CPU 上以 **26+ 页/秒** 完成高精度版面、表格与多语言 OCR 解析，全程零 GPU 与零云端依赖。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/run-llama/liteparse) |
| **技术栈** | Rust / Python / TypeScript (Node.js) / WebAssembly / OCRia-nano-1.5 (LayoutNet + HGNetV2-B0) |
| **许可证** | Apache-2.0（LiteParse 主库；OCRia-nano 模型权重按需下载并适用独立模型协议） |
| **相关关联** | 关联专题: [[LlamaIndex]], [[MinerU]], [[Docling]], [[MarkItDown]], [[Unstructured]], [[RAGFlow]] |

---

## 🚀 核心特性与亮点

1. **OCRia-nano-1.5 驱动的纯 CPU 高速本地 OCR 与版面分析**：
   - 传统高精度文档解析往往依赖重型视觉大模型与高端 GPU；`LiteParse` 集成仅 **32M 参数**（整套权重仅约 **55 MB**）的 **OCRia-nano-1.5** 本地管线，无需任何 GPU 即可在 16-vCPU 普通机器上跑出 **26+ 页/秒**的吞吐速度；
   - 管线融合**多语言脚本路由器**（覆盖拉丁、CJK、阿拉伯/希伯来 RTL 等 17+ 文字体系）、文本行检测识别器以及基于 `HGNetV2-B0` 骨干网络的 **LayoutNet** 联合版面与表格模型，自动判定阅读顺序、区分标题/列表/图注并还原无框线表格行列结构；
   - 在 ParseBench-2 与 OmniParseBench 基准上较 OCRia-nano-1.0 提升约 5–8 个百分点。
2. **精确空间包围盒（Bounding Box）与多模态页面截图**：
   - 除导出干净的 Markdown 外，支持输出包含页码与逐文本块 `[x, y, width, height]` 坐标的 JSON 结构，便于构建点击高亮溯源（Citation Grounding）界面；
   - 内置 `lit screenshot` 能力快速生成分页截图，方便后续交由 VLM 或 [[ColPali]] 执行复杂图表二次精读。
3. **Rust 底座全栈绑定与浏览器边缘运行**：
   - 单一 Rust 核心同时提供独立 CLI（`lit`）、Python 包（`liteparse`）、Node.js/TypeScript 包（`@llamaindex/liteparse`）以及可直接运行在浏览器端的 WebAssembly 版本（`@llamaindex/liteparse-wasm`）。
4. **与同类工具对比**：
   - **相比于 [[MinerU]] / [[Docling]]**：`MinerU` 与 `Docling` 在复杂科研双栏论文、LaTeX 复杂公式与极高密度跨页表格还原上精度占优，但通常需要 GPU 支撑且部署体积较重；`LiteParse` 主打**极轻量化、纯 CPU 高并发吞吐、低成本边缘/端侧离线运行**，非常适合作为海量日常企业文档的前置主力解析器或分级路由第一站；
   - **相比于 [[MarkItDown]]**：`MarkItDown` 侧重 Office/HTML 等多格式快速转纯文本 Markdown；`LiteParse` 具备精确空间坐标保留、原生扫描件 CPU OCR 识别与物理表格结构还原能力。

---

## 🛠️ 快速上手与配置

### 1. 多端安装与命令行速用

```bash
# Node.js / 全局 CLI（提供 lit 命令）
npm i -g @llamaindex/liteparse

# Python / Rust
pip install liteparse
cargo install liteparse
```

```bash
# 将 PDF 解析为 Markdown 文件
lit parse document.pdf --format markdown -o output.md

# 输出带精确空间坐标包围盒的 JSON，或批量处理整个目录
lit parse document.pdf --format json -o output.json
lit batch-parse ./input_pdfs ./output_dir

# 导出各页图像供多模态智能体按需细读
lit screenshot document.pdf -o ./screenshots
```

### 2. Python / TypeScript 编程集成

```python
from liteparse import LiteParse

# 初始化本地解析器（按需开启纯 CPU 本地 OCR）
parser = LiteParse(ocr_enabled=True)
result = parser.parse("document.pdf")

print(result.text)
for page in result.pages:
    for item in page.textItems:
        print(f"[P{page.pageNum} @ {item.x},{item.y}] {item.text}")
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：无 GPU 预算的纯 CPU 文档摄取流水线、需严守数据不出域的桌面端/浏览器端离线知识库、以及需要为前端 PDF 阅读器提供坐标级溯源高亮的 RAG 应用。
- **潜在不足 / 局限性**：轻量 32M 参数模型在极端密集的学术数学公式、手写体或重度扭曲扫描件上精度不及 2B/4B 级重型云端 VLM（如 LlamaParse Agentic 层的 OCRia-1.5-4B）或 GPU 版 [[MinerU]]，生产大库建议采用“LiteParse 常规全量初筛 + 复杂页面路由至重型 VLM”的分级策略。
- **个人评估结论**：**建议纳入 RAG 文档摄取核心候选组件**——仅 55 MB 模型体积即可在 CPU 跑出 26+ 页/秒并支持 WASM，极具工程性价比。
