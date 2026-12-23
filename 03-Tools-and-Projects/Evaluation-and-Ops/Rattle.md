---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Evaluation-and-Ops"
github: "https://github.com/anthropics/rattle"
stars: "26k+"
license: "Apache-2.0"
date_added: 2026-12-23
---

# 📦 Rattle

> **一句话简介**：Anthropic 开源的面向“AI 编写代码时代”的实验性类 Rust 依赖类型系统语言与端到端形式化验证工具链（研究预览版），通过 `AnTT` 证明助手与 Lean/AnTT `x86-model` 硬件模型，将 `requires` / `ensures` 数学契约一路验证到编译产出的 x86-64 机器码字节级等价性。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/anthropics/rattle) |
| **技术栈** | Rust (Cargo) / Rattle Language / AnTT Dependent Type Proof Assistant / Lean & x86-64 Formal Model |
| **许可证** | Apache-2.0 License |
| **相关关联** | 关联专题: [[Anthropic-Skills]], [[Superpowers]], [[Ponytail]] |

---

## 🚀 核心特性与亮点

1. **契约先行：人类写规范，AI 写实现与数学证明**：
   - 针对智能体海量生成代码后传统单测与人工 Review 难以为继的痛点，函数支持原生声明前置条件（`requires`）与后置条件（`ensures`）及依赖类型约束；例如数组索引越界不再依赖运行时 Panic，而是强制调用方在编译期通过数学证明合法性，未通过即拒绝编译。
2. **类 Rust 内存安全 + 自建 `AnTT` 依赖类型证明助手**：
   - 保留类 Rust 语法与受 Polonius 启发的所有权/借用检查机制，底层由 Rust 构建的 `AnTT`（Anthropic 依赖类型理论证明器）在编译阶段自动消解或校验由 AI 辅助生成的证明策略与 Obligaton。
3. **直达 x86-64 二进制机器码的端到端形式化验证**：
   - 不同于仅验证源码或 IR 后交给未验证 LLVM 编译器的传统方案，仓库内含自举 MIR 优化后端与基于 Lean / AnTT 实现的 `x86-model` 处理器及 Linux 进程语义模型，能够形式化证明最终生成的 x86-64 机器码字节严格保留源程序契约语义（仓内已包含经过验证的 zlib 解压器与光线追踪器示例）。
4. **内置 Agent Skills 协同定位**：
   - 仓库内专门配套面向 AI 编程智能体的指令配置，探索“人类定义形式化规约 → 编码 Agent 迭代生成代码与证明 → 编译器零容忍机器验证”的新型研发范式。

---

## 🛠️ 快速上手与配置

```bash
# 克隆官方研究预览仓库（需提前安装 Rust / Cargo 工具链）
git clone https://github.com/anthropics/rattle.git
cd rattle

# 通过 Cargo 构建 AnTT 证明引擎与 Rattle 编译器组件（具体目标详见仓库 README）
cargo build --release
```

```rust
// Rattle 契约语法示意：将前置/后置约束嵌入函数签名，由 AnTT 在编译期证明
fn safe_get(arr: &[u8], idx: usize) -> u8
    requires idx < arr.len()
    ensures |ret| ret == arr[idx]
{
    arr[idx]
}
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：高安全/基础设施研发团队的前沿技术调研、密码学/压缩解析/系统内核等“绝不允许静默逻辑漏洞”模块的形式化验证范式参考。
- **潜在不足 / 局限性**：Anthropic 明确声明本项目为**无维护研究预览版（unmaintained research preview）**，不接受外部 PR、未经过完整第三方安全审计且仅聚焦 x86-64 Linux 试验目标，**严禁直接用于生产关键业务编译**。
- **个人评估结论**：**具有里程碑意义的未来范式蓝图**。尽管当前不可直接替代生产 Rust，但“规范契约 + 形式化证明作为 AI 编程终极门禁”的工程思想对设计高可靠 Agent 评测与验证流水线极具启发。
