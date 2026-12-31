---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Inference"
github: "https://github.com/google/GNM"
stars: "10k+"
license: "Apache-2.0"
date_added: 2026-12-31
---

# 📦 GNM

> **一句话简介**：Google Research 开源的**生成式人体测量学模型生态（Generative aNthropometric Model）**，提供解耦身份/表情/姿态的 3D 参数化头部与全身统计模型、单目视觉感知拟合栈及标准 OpenXR 混合变形映射，兼容 NumPy、JAX、PyTorch 与 TensorFlow。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/google/GNM) |
| **技术栈** | Python 3.12+ / JAX / PyTorch / TensorFlow / NumPy / OpenXR / Mitsuba |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[vLLM-Omni]], [[LiveKit-Agents]] |

---

## 🚀 核心特性与亮点

1. **解剖级 3D 头部与全身统计建模（GNM Head & Body）**：
   - **精细内部解剖结构**：超越传统只建表皮的 3DMM 模型，GNM Head 完整建模可独立旋转的眼球（巩膜、瞳孔、虹膜）、上下牙齿牙龈与可形变舌体，直接支撑高逼真度语音口型同步；
   - **正交解耦控制空间**：将表征划分为身份 $\beta$（~253 维，面部与牙眼比例）、表情 $\phi$（~383 维，眼周/下半脸/舌/瞳孔局部驱动）与关节姿态 $\theta$（基于 LBS 的颈、头、下颌与眼球变换），并提供统一 API 风格的 **GNM Body** 全身预览。
2. **开箱即用的单目感知与 JAX 拟合流水线（GNM Prediction）**：
   - **GLR（Landmarks Regressor）**：从单张图像预测含口腔内部在内的 **729 个** 2D 密集地标及不确定度估计；
   - **GMR（Mesh Regressor）**：基于 `vit_large` 的前馈网格回归器，直接从无约束图像回归初始 $\beta/\phi/\theta$ 参数，再交由 **JAX Fitter** 对齐 2D 地标做多阶段精细优化。
3. **跨引擎 OpenXR 映射与四后端原生支持**：
   - 内置 `OpenXRConversion` 轻量映射器，将 GNM PCA 表情参数直接转换为 Khronos OpenXR 标准的 **63 维面部 + 5 维舌部** Blendshape 通道，即插即用导入 Unreal Engine、Unity 与 Blender；
   - 形状模型原生提供 `gnm_numpy`、`gnm_jax`、`gnm_pytorch` 与 `gnm_tensorflow` 四套数学后端，权重首次调用时从远端 CDN / Hugging Face 自动缓存。
4. **与同类工具对比**：
   - **相比于传统 3DMM / FLAME 家族**：GNM 在商业友好的 **Apache-2.0** 协议下同时补齐了口腔内部解剖（舌/齿/眼）、四框架统一后端、单目 ViT 拟合器与 OpenXR 工业映射链路，免除了繁琐的商业授权审批。

---

## 🛠️ 快速上手与配置

```bash
# 1. 创建 Python 3.12 环境（可视化渲染需确保 PATH 中存在 FFmpeg 与 LLVM）
mamba create -n gnm python=3.12 -y && mamba activate gnm
git clone https://github.com/google/GNM.git
cd GNM

# 2. 安装完整预测与多框架后端
pip install -e ".[predict-all]"

# 3. 运行内置单目地标、网格回归与视频拟合示例
python gnm/prediction/examples/run_landmarks_on_image.py --output=landmarks.png
python gnm/prediction/examples/run_gmr_on_image.py --output=gmr.png
python gnm/prediction/examples/fit_gnm_to_video.py --output=fit.mp4
```

```python
from gnm.shape import gnm_numpy  # 可替换为 gnm_jax / gnm_pytorch / gnm_tensorflow
from gnm.prediction.conversion.openxr import OpenXRConversion

# 自动从远端缓存加载 GNM Head v4 模型
gnm = gnm_numpy.GNM.from_remote(
    version=gnm_numpy.GNMMajorVersion.V4,
    variant=gnm_numpy.GNMVariant.HEAD,
)

# 初始化 OpenXR 68 通道表情映射器
openxr_mapper = OpenXRConversion.from_remote()
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：实时全双工数字人（将音频驱动特征转译为高精度口型/舌位 Blendshape）、XR 虚拟化身表情捕捉、以及具身/多模态视频生成中的 3D 人体结构条件控制。
- **潜在不足 / 局限性**：要求 Python 3.12–3.13，且若启用 Mitsuba / Dr.Jit 渲染器需配置 LLVM 与 FFmpeg 环境依赖；GNM Body 目前仍处于预览阶段，部分极端服装遮挡场景仍依赖自定义物理后处理。
- **个人评估结论**：**强烈建议音视频与 3D AIGC 团队引入评估（Evaluating）**（Apache-2.0，★ 10k+）。Apache-2.0 授权 + 开箱即用的 GMR/OpenXR 管线极大降低了高精度数字人底座的研发门槛。
