<a id="top"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/orbit-nomad/feedback-cads/blob/assets/banner-dark.svg?raw=true">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/orbit-nomad/feedback-cads/blob/assets/banner-light.svg?raw=true">
  <img alt="Feedback-CADS：面向 Stable Diffusion v1.5 的免训练闭环条件退火方法" src="https://github.com/orbit-nomad/feedback-cads/blob/assets/banner-light.svg?raw=true" width="100%">
</picture>

<br/>

<p>
  <a href="README.md">English</a> &nbsp;|&nbsp; <strong>简体中文</strong>
</p>

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-164E8A?style=flat-square" alt="License: MIT"></a>
  <a href="environment.yml"><img src="https://img.shields.io/badge/Python-3.10.8-2563EB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10.8"></a>
  <a href="environment.yml"><img src="https://img.shields.io/badge/PyTorch-2.4.1%20%7C%20CUDA%2012.1-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch 2.4.1"></a>
  <a href="https://openreview.net/forum?id=zMoNrajk2X"><img src="https://img.shields.io/badge/Builds%20on-CADS%20(ICLR%202024)-0D9488?style=flat-square" alt="Builds on CADS (ICLR 2024)"></a>
  <a href="results/CHECKSUMS.sha256"><img src="https://img.shields.io/badge/Evidence-SHA--256%20Verified-15803D?style=flat-square" alt="SHA-256 Verified"></a>
</p>

<p>
  <a href="#核心亮点">核心亮点</a> &nbsp;·&nbsp;
  <a href="#主要实验结果">主要实验结果</a> &nbsp;·&nbsp;
  <a href="#方法原理">方法原理</a> &nbsp;·&nbsp;
  <a href="#结果可视化">结果可视化</a> &nbsp;·&nbsp;
  <a href="#快速开始">快速开始</a> &nbsp;·&nbsp;
  <a href="#复现与命令行工具">复现与 CLI</a> &nbsp;·&nbsp;
  <a href="#引用">引用</a>
</p>

</div>

---

**Feedback-CADS** 是一种面向 **Stable Diffusion v1.5** 的**免训练（training-free）闭环条件退火**采样方法。它在 DDIM 采样过程中直接复用当前前向传播结果，在线观测同一提示词下候选图像的多样性，并自适应调节下一步的条件噪声强度——相比对应的开环基线，**无需额外模型训练**，也**不增加任何 UNet 前向调用次数**。

本项目基于 [Condition-Annealed Diffusion Sampler (CADS, ICLR 2024)](https://openreview.net/forum?id=zMoNrajk2X) 构建，是冻结版 Feedback-CADS 预注册研究在 MS-COCO 上的**完整复现与证据归档仓库**。

> [!NOTE]
> **仓库定位说明：** 公开命令行工具（`scripts/feedback_cads_cli.py`）用于重放预注册实验、完整性审计与论文图表构建；当前仓库并非面向通用推理场景分发的独立推理库。

---

## 核心亮点

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>免训练且零额外 UNet 开销</strong><br/>
      保持 DDIM-50 采样与每组 8 张候选图 <strong>50 次批处理 UNet 调用</strong>，与固定开环基线（<code>A*</code>）完全一致；在 RTX 4090 上端到端耗时仅增加 <code>+0.0382 秒</code>（<code>+0.53%</code>）。
    </td>
    <td width="50%" valign="top">
      <strong>统计显著的多样性提升</strong><br/>
      在留出集 <code>COCO-Test-500</code>（500 条提示词 &times; 8 个随机种子，10,000 次提示词级成对自助法）上，<code>B*</code> 相对 <code>A*</code> 的 DINO 多样性提升 <code>+0.001101</code>（95% CI <code>[0.000289, 0.001926]</code>）。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>严格保持质量非劣性</strong><br/>
      CLIPScore（<code>-0.000608</code>）与 HPSv2.1（<code>-0.000634</code>）均稳定通过相对 <code>A*</code> 的预注册 <strong>1% 非劣性检验边界</strong>。
    </td>
    <td width="50%" valign="top">
      <strong>哈希冻结、可审计的证据包</strong><br/>
      所有汇总表、逐提示词记录、自助法置信区间、源数据 CSV 与论文图表均配有 SHA-256 校验清单，并通过 <strong>77 项测试</strong>验证。
    </td>
  </tr>
</table>

---

## 主要实验结果

预注册正式评测基于 **500 条留出 MS-COCO 文本描述**、**每条提示词生成 8 张候选图像**（4 种方法共 16,000 张图像）、配对潜变量与条件噪声种子，以及 **10,000 次提示词级成对自助法重采样**。

### 主结果汇总（`COCO-Test-500`）

| 方法 | DINO 多样性 ↑ | CLIP 多样性 ↑ | CLIPScore ↑ | HPSv2 ↑ | 耗时（秒 / 组）↓ | 批处理 UNet 调用 ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Vanilla SD v1.5 | 0.200100 | 0.076901 | **0.785446** | **0.260481** | **7.1916** | 50 |
| Original CADS | **0.235120** | **0.096201** | 0.778002 | 0.246984 | 7.2249 | 50 |
| A*（固定干净无条件 CADS） | 0.203794 | 0.078464 | 0.782338 | 0.258324 | 7.2304 | 50 |
| **Feedback-CADS (B\*)** | **0.204895†** | 0.078677 | 0.781730‡ | 0.257690‡ | 7.2686 | 50 |

<sub>
表中数值为提示词组均值（n = 500 条提示词，每组 K = 8 张候选图）。DINO 多样性为 DINOv2 图像特征的平均两两余弦距离；CLIPScore 定义为 <code>2.5 * max(CLIP 余弦对齐度, 0)</code>；HPSv2 指 HPSv2.1。50 次 UNet 调用为 8 张候选图的批处理开销，不应理解为单图采样成本。耗时在 NVIDIA RTX 4090 上测得，与具体硬件相关。粗体表示各列最优均值；<strong>†</strong> 表示 B* 相对 A* 在 95% 成对自助法置信区间上显著为正；<strong>‡</strong> 表示 B* 通过相对 A* 的预注册 1% 非劣性检验。
</sub>

### 预注册主要成对比较（`B* − A*`）

| 指标 | 均值差（`B* − A*`） | 95% 成对自助法 CI | 1% 非劣性容差 | 非劣性检验 | 显著提升 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **DINO 多样性** | `+0.001101` | `[+0.000289, +0.001926]` | `0.002038` | 通过 | **是** |
| **CLIPScore** | `-0.000608` | `[-0.001272, -0.000012]` | `0.007823` | **通过** | 否 |
| **HPSv2** | `-0.000634` | `[-0.000856, -0.000415]` | `0.002583` | **通过** | 否 |

<div align="center">
  <a href="results/publication/primary_b_vs_a_ci_nature.pdf">
    <img src="results/publication/primary_b_vs_a_ci_nature.png" alt="COCO-Test-500 上 B* 与 A* 的主要成对比较及 95% 自助法置信区间" width="96%">
  </a>
  <br/>
  <sub><em>COCO-Test-500 上 B* − A* 的成对差值与 95% 自助法置信区间（10,000 次重采样）。点击图片查看 PDF；原始数值见 <a href="results/publication/primary_b_vs_a_ci_source_data.csv">primary_b_vs_a_ci_source_data.csv</a>。</em></sub>
</div>

> [!IMPORTANT]
> **结论适用边界：** 本研究严格支持的结论是：在保持预注册 1% 质量非劣性（CLIPScore 与 HPSv2）的前提下，闭环 `B*` 相比匹配的开环 `A*` 基线取得了统计显著的多样性提升。**不得**将 `B*` 表述为在所有指标上相对 Vanilla SD v1.5 均满足质量非劣性——针对 Vanilla 的探索性 HPSv2 比较未通过 1% 非劣性标准。

完整的数值表、全部 2,000 条方法-提示词测量记录、自助法结果、参数选择记录、参考曲线、图表源数据与出版级图表均存放于 [`results/`](results/)。7 GB 生成图像归档与第三方模型权重未直接存入 Git。

---

## 方法原理

不同于对所有提示词使用固定条件噪声强度 $`\rho`$ 的开环策略，Feedback-CADS 在现有批处理 SD v1.5 前向传播中在线计算组内多样性信号，并通过**一步延迟的比例控制器**动态更新下一步噪声强度 $`\rho`$。

### 系统框架图

下图展示了完整的免训练闭环条件退火架构，采用 **LaTeX / TikZ** 搭配定制矢量图标绘制（可编辑源码 [`framework.tex`](https://github.com/orbit-nomad/feedback-cads/blob/assets/framework.tex) 与矢量版 [`framework.pdf`](https://github.com/orbit-nomad/feedback-cads/blob/assets/framework.pdf) 独立托管于 [`assets`](https://github.com/orbit-nomad/feedback-cads/tree/assets) 分支）。

<div align="center">
  <a href="https://github.com/orbit-nomad/feedback-cads/blob/assets/framework.pdf">
    <img src="https://github.com/orbit-nomad/feedback-cads/blob/assets/framework.png?raw=true" alt="Feedback-CADS LaTeX 框架架构图" width="100%">
  </a>
</div>

<details>
<summary><strong>重新编译 LaTeX 架构图</strong></summary>

```bash
git checkout assets
pdflatex -interaction=nonstopmode framework.tex
gs -dSAFER -dBATCH -dNOPAUSE -sDEVICE=png16m -r300 \
   -dTextAlphaBits=4 -dGraphicsAlphaBits=4 \
   -sOutputFile=framework.png framework.pdf
```

</details>

<br/>

<div align="center">
  <a href="results/publication/project_figures/fig1_feedback_cads_method.pdf">
    <img src="results/publication/project_figures/fig1_feedback_cads_method.png" alt="图 1：免训练闭环条件退火方法示意图" width="96%">
  </a>
  <br/>
  <sub><em><strong>Fig. 1 | 免训练闭环条件退火。</strong> 开环基线 A* 固定使用 <code>ρ = 0.55</code>；Feedback-CADS (B*) 在前向过程中实时度量引导多样性与预测干净潜变量多样性，与冻结的 A* 参考曲线对比，并以一步延迟方式更新下一时间步的条件噪声强度，全程保持 DDIM-50 与 50 次批处理 UNet 调用。</em></sub>
</div>

### 控制器数学形式

对于提示词组 $`p`$ 与 DDIM 采样步 $`i`$：

```math
\begin{aligned}
q_{p,i} &= q^{\mathrm{cap}}_i \,\rho_{p,i}, \\
g^{\mathrm{target}}_i &= (1 + \alpha)\,g^{\mathrm{ref}}_i, &
z^{\mathrm{target}}_i &= (1 + \alpha)\,z^{\mathrm{ref}}_i, \\
e^g_{p,i} &= \frac{g^{\mathrm{target}}_i - g_{p,i}}{g^{\mathrm{target}}_i + \varepsilon}, &
e^z_{p,i} &= \frac{z^{\mathrm{target}}_i - z_{p,i}}{z^{\mathrm{target}}_i + \varepsilon}.
\end{aligned}
```

控制器合并两项归一化多样性缺口，并以一步延迟作用于下一步（无需重跑当前步）：

```math
e^D_{p,i} =
\begin{cases}
e^g_{p,i}, & \text{潜变量控制尚未启用阶段}, \\
\max\!\left(e^g_{p,i},\, e^z_{p,i}\right), & \text{启用之后},
\end{cases}
\qquad
\rho_{p,i+1} = \mathrm{clip}\!\left(\rho_{p,i} + k_D\, e^D_{p,i},\; 0,\; 1\right).
```

其中 $`q^{\mathrm{cap}}_i`$ 为固定的条件污染上限调度，$`g_{p,i}`$ 为引导多样性（guidance diversity），$`z_{p,i}`$ 为预测干净潜变量多样性（predicted-clean-latent diversity）。具体实现位于 [`src/feedback_cads/controller.py`](src/feedback_cads/controller.py) 与 [`src/feedback_cads/pipeline.py`](src/feedback_cads/pipeline.py)。

### 冻结的 `B*` 关键配置

| 参数 | 符号 | 冻结取值 | 作用说明 |
| :--- | :---: | :---: | :--- |
| 初始控制强度 | $`\rho_{p,0}`$ | `0.55` | 与冻结的开环 `A*` 基线强度一致 |
| 参考裕度 | $`\alpha`$ | `0.15` | 相对 `A*` 参考曲线的目标多样性提升幅度 |
| 比例增益 | $`k_D`$ | `0.08` | 闭环更新 $`\rho_{p,i+1}`$ 的步长系数 |
| 数值稳定项 | $`\varepsilon`$ | $`10^{-6}`$ | 归一化缺口分母防除零稳定常数 |
| 潜变量控制启用点 | — | `0.20`（第 10 步） | 归一化采样进度达到 0.20 后启用 $`z_{p,i}`$ |
| 条件噪声激活窗口 | — | 第 `0–29` 步 | 第 `30–49` 步条件噪声严格置为 `0`（干净条件） |

---

## 结果可视化

点击任意图片可打开矢量/高清 PDF 版本；完整图注与图表质检记录归档于 [`results/publication/project_figures/`](results/publication/project_figures/)。

### Fig. 2 | 同提示词、同随机种子定性对比

<div align="center">
  <a href="results/publication/project_figures/fig2_qualitative_same_seed.pdf">
    <img src="results/publication/project_figures/fig2_qualitative_same_seed.png" alt="图 2：同提示词同随机种子定性对比图" width="98%">
  </a>
</div>

每行对应一种采样方法，每列共享相同的初始潜变量种子。该示例从正式测试集中自动筛选（满足质量条件且最接近 `B* − A*` 中位 DINO 增益的 prompt #410），仅作直观展示；总体统计结论以全部 500 条留出提示词为准。

### Fig. 3 | 闭环控制器动态轨迹（`COCO-Test-500`）

<div align="center">
  <a href="results/publication/project_figures/fig3_controller_dynamics.pdf">
    <img src="results/publication/project_figures/fig3_controller_dynamics.png" alt="图 3：COCO-Test-500 上的闭环控制器动态轨迹" width="98%">
  </a>
</div>

在 `COCO-Test-500` 上，控制器按提示词自适应调节 $`\rho`$，持续跟踪冻结的引导多样性与预测干净潜变量多样性目标曲线，并在第 29 步后硬关闭条件噪声污染。绘图源数据：[`fig3_controller_dynamics_source_data.csv`](results/publication/project_figures/fig3_controller_dynamics_source_data.csv)。

### Fig. 4 | 开发集参数选择与消融分析（`COCO-Dev-50`）

<div align="center">
  <a href="results/publication/project_figures/fig4_dev_ablation.pdf">
    <img src="results/publication/project_figures/fig4_dev_ablation.png" alt="图 4：COCO-Dev-50 开发集参数选择与消融实验" width="98%">
  </a>
</div>

在 `COCO-Dev-50` 开发集上选定 `A*` 的最优固定强度 $`\rho^* = 0.55`$ 与 `B*` 的参考裕度 $`\alpha^* = 0.15`$。红色叉号标示至少违反一项预注册质量非劣性约束的配置。以上面板仅记录参数选择过程，不作为正式测试集证据。绘图源数据：[`fig4_ablation_source_data.csv`](results/publication/project_figures/fig4_ablation_source_data.csv)。

---

## 快速开始

### 1. 轻量级验证（仅需 CPU，无需下载模型与图像归档）

最快验证方式无需下载模型权重或 7 GB 生成图像归档，即可完整检验方法逻辑、单元测试与交付数值证据包的 SHA-256 完整性：

```bash
git clone https://github.com/orbit-nomad/feedback-cads.git
cd feedback-cads

python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

python -m pytest -q -m "not artifact and not gpu"
sha256sum -c results/CHECKSUMS.sha256
```

### 2. 完整 GPU 环境配置

原始复现环境采用 **Python 3.10.8**、**PyTorch 2.4.1（CUDA 12.1）** 与 **NVIDIA RTX 4090**。可使用锁定版本的 Conda 环境（或上方的 `venv` + `requirements.txt`）：

```bash
conda env create -f environment.yml
conda activate feedback-cads
```

> [!TIP]
> **无需安装 `hpsv2` Python 包：** HPSv2.1 评测直接使用锁定版本的 `open-clip-torch` 实现与冻结权重文件。

### 3. 锁定版本模型准备

如需重新生成图像或重新执行评测，需要 CUDA 环境并将以下锁定 revision 的 Hugging Face 快照下载至 `models/huggingface/hub`（再分发模型或数据前请先阅读 [`THIRD_PARTY.md`](THIRD_PARTY.md)）：

| 资源 | Hugging Face 仓库 | 锁定 Revision |
| :--- | :--- | :--- |
| Stable Diffusion v1.5 | `stable-diffusion-v1-5/stable-diffusion-v1-5` | `451f4fe16113bff5a5d2269ed5ad43b0592e9a14` |
| DINOv2 Base | `facebook/dinov2-base` | `f9e44c814b77203eaa57a6bdbbd535f21ede1415` |
| CLIP ViT-B/32 | `sentence-transformers/clip-ViT-B-32` | `327ab6726d33c0e22f920c83f2ff9e4bd38ca37f` |
| HPSv2.1 权重 | `xswu/HPSv2` | `697403c78157020a1ae59d23f111aa58ced35b0a` |

<details>
<summary><strong>点击展开一键复制的 <code>hf download</code> 下载命令</strong></summary>

```bash
mkdir -p models/huggingface/hub

hf download stable-diffusion-v1-5/stable-diffusion-v1-5 \
  --revision 451f4fe16113bff5a5d2269ed5ad43b0592e9a14 \
  --cache-dir models/huggingface/hub

hf download facebook/dinov2-base \
  --revision f9e44c814b77203eaa57a6bdbbd535f21ede1415 \
  --cache-dir models/huggingface/hub

hf download sentence-transformers/clip-ViT-B-32 \
  --revision 327ab6726d33c0e22f920c83f2ff9e4bd38ca37f \
  --cache-dir models/huggingface/hub

hf download xswu/HPSv2 \
  --revision 697403c78157020a1ae59d23f111aa58ced35b0a \
  --cache-dir models/huggingface/hub
```

</details>

### 4. 数据集说明

哈希冻结的 `COCO-Dev-50` 与 `COCO-Test-500` 文本清单已内置在 [`data/coco/`](data/coco/) 目录中，**无需下载原始 COCO 图像**。`coco_caption_splits.json` 中记录的绝对路径为受正式协议哈希保护的历史溯源字符串，并非运行时路径依赖。

如需从原始标注重新构建划分，请将 `captions_val2017.json` 放置于 `data/coco/annotations/` 后运行：

```bash
python scripts/feedback_cads_cli.py data build-coco-splits
```

*（若需严格复现已公布的正式协议哈希，请保留仓库自带的 `coco_caption_splits.json`。）*

---

## 复现与命令行工具

所有实验阶段均通过统一入口 [`scripts/feedback_cads_cli.py`](scripts/feedback_cads_cli.py) 编排。分阶段完整命令、确认门控（confirmation gates）及预期产物详见 [`REPRODUCE.md`](REPRODUCE.md)。

| 命令 | 说明 |
| :--- | :--- |
| `python scripts/feedback_cads_cli.py stage-a <action>` | 由粗到细扫描 `A*` 强度、参数选择与参考曲线构建 |
| `python scripts/feedback_cads_cli.py stage-b <action>` | 参考裕度 `α` 消融扫描与冻结 `B*` 选择 |
| `python scripts/feedback_cads_cli.py formal <action>` | 协议校验、受确认门控保护的正式生成、评测与报告构建 |
| `python scripts/feedback_cads_cli.py publication <action>` | 重建论文表格、图表及适配 Git 的 `results/` 交付包 |
| `python scripts/feedback_cads_cli.py verify` | 完整冻结重放（校验 16,000 张 PNG 哈希、指标、审计与全部 77 项测试） |

### 分级校验方式

- **GitHub 轻量检出（无大型权重/图像归档）：**
  ```bash
  python -m pytest -q -m "not artifact and not gpu"
  sha256sum -c results/CHECKSUMS.sha256
  ```
- **完整本地检出（已恢复模型缓存与约 7 GB `outputs/` 归档）：**
  ```bash
  python -m pytest -q
  python scripts/feedback_cads_cli.py verify
  ```

最终本地交付审计通过了全部 **77 项测试**，完整复现了 **10,000 次自助法重采样**，并校验了全部 **16,000 张正式 PNG 图像**的 SHA-256 摘要与 `512 × 512` 分辨率。归档清单保留原始绝对路径以确保字节级哈希一致，读取器会自动将缺失的 `outputs/`、`data/`、`configs/`、`models/` 或 `results/` 路径重映射到当前检出目录。

---

## 仓库结构

```text
feedback-cads/（README 横幅与 LaTeX 架构图独立托管于 `assets` 分支）
├── configs/                    # 冻结的实验与评测协议配置
├── data/                       # 哈希冻结的 COCO-Dev-50 / COCO-Test-500 提示词清单
├── results/                    # 适配 Git 的数值证据包与论文级图表
│   ├── formal_test500/         #   正式汇总、2,000 条方法-提示词记录与独立审计
│   ├── development/            #   冻结的 A* / B* 选择、参考曲线与开发集消融
│   ├── publication/            #   出版表格、PDF/PNG/SVG 图表与绘图源数据 CSV
│   └── CHECKSUMS.sha256        #   结果交付包 SHA-256 校验清单
├── scripts/
│   ├── feedback_cads_cli.py    # 统一分阶段公开 CLI
│   └── _steps/                 # 可审计的生成、评测与报告构建脚本
├── src/feedback_cads/          # 核心条件噪声、闭环控制器、在线信号与采样管线
├── tests/                      # 单元测试、产物回归测试与 GPU 集成测试
├── REPRODUCE.md                # 分阶段复现手册
└── THIRD_PARTY.md              # 第三方模型与数据集许可说明
```

<sub><code>models/</code> 与 <code>outputs/</code> 为本地运行时目录，已被 Git 忽略。</sub>

---

## 引用

Feedback-CADS 基于 Sadat 等人于 ICLR 2024 提出的 Condition-Annealed Diffusion Sampler（CADS）：

```bibtex
@inproceedings{sadat2024cads,
  title     = {CADS: Unleashing the Diversity of Diffusion Models through
               Condition-Annealed Sampling},
  author    = {Sadat, Seyedmorteza and Buhmann, Jakob and Bradley, Derek and
               Hilliges, Otmar and Weber, Romann M.},
  booktitle = {International Conference on Learning Representations},
  year      = {2024},
  url       = {https://openreview.net/forum?id=zMoNrajk2X}
}
```

Feedback-CADS 项目专属的 BibTeX 引用条目将在对应论文或技术报告正式发布后补充于此处。

---

## 开源协议

本项目代码与文档基于 [MIT License](LICENSE) 开源发布。第三方模型权重与数据集仍受其各自上游许可协议约束，详见 [`THIRD_PARTY.md`](THIRD_PARTY.md)。

<div align="right">
  <sub><a href="#top">返回顶部 ↑</a></sub>
</div>
