<a id="top"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/orbit-nomad/feedback-cads/blob/assets/banner-dark.svg?raw=true">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/orbit-nomad/feedback-cads/blob/assets/banner-light.svg?raw=true">
  <img alt="Feedback-CADS: Training-free closed-loop condition annealing for Stable Diffusion v1.5" src="https://github.com/orbit-nomad/feedback-cads/blob/assets/banner-light.svg?raw=true" width="100%">
</picture>

<br/>

<p>
  <strong>English</strong> &nbsp;|&nbsp; <a href="README_CN.md">简体中文</a>
</p>

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-164E8A?style=flat-square" alt="License: MIT"></a>
  <a href="environment.yml"><img src="https://img.shields.io/badge/Python-3.10.8-2563EB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10.8"></a>
  <a href="environment.yml"><img src="https://img.shields.io/badge/PyTorch-2.4.1%20%7C%20CUDA%2012.1-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch 2.4.1"></a>
  <a href="https://openreview.net/forum?id=zMoNrajk2X"><img src="https://img.shields.io/badge/Builds%20on-CADS%20(ICLR%202024)-0D9488?style=flat-square" alt="Builds on CADS (ICLR 2024)"></a>
  <a href="results/CHECKSUMS.sha256"><img src="https://img.shields.io/badge/Evidence-SHA--256%20Verified-15803D?style=flat-square" alt="SHA-256 Verified"></a>
</p>

<p>
  <a href="#highlights">Highlights</a> &nbsp;·&nbsp;
  <a href="#main-results">Main Results</a> &nbsp;·&nbsp;
  <a href="#method">Method</a> &nbsp;·&nbsp;
  <a href="#visual-overview">Visual Overview</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#reproduction-and-cli">Reproduction &amp; CLI</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a>
</p>

</div>

---

**Feedback-CADS** is a training-free, closed-loop condition-annealing method for **Stable Diffusion v1.5**. During DDIM sampling, it monitors within-prompt candidate diversity directly from the existing forward pass and adapts the next-step condition-noise strength—requiring **no model training** and **no extra UNet evaluations** relative to the matched open-loop baseline.

Built on the [Condition-Annealed Diffusion Sampler (CADS, ICLR 2024)](https://openreview.net/forum?id=zMoNrajk2X), this repository serves as the **frozen reproducibility and evidence package** for the preregistered Feedback-CADS study on MS-COCO.

> [!NOTE]
> **Repository Scope:** The public CLI (`scripts/feedback_cads_cli.py`) replays the preregistered experiments, audits, and publication artifacts. This repository is not currently distributed as a general-purpose inference library.

---

## Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Training-Free &amp; Zero Extra UNet Passes</strong><br/>
      Maintains DDIM-50 with exactly <strong>50 batched UNet calls</strong> per 8-image prompt group—identical to fixed open-loop CADS (<code>A*</code>), with only <code>+0.0382 s</code> (<code>+0.53%</code>) runtime overhead on an RTX 4090.
    </td>
    <td width="50%" valign="top">
      <strong>Statistically Significant Diversity Gain</strong><br/>
      On held-out <code>COCO-Test-500</code> (500 prompts &times; 8 seeds, 10,000 paired bootstraps), <code>B*</code> improves DINO diversity over <code>A*</code> by <code>+0.001101</code> (95% CI <code>[0.000289, 0.001926]</code>).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Preserved Quality Non-Inferiority</strong><br/>
      Both CLIPScore (<code>-0.000608</code>) and HPSv2.1 (<code>-0.000634</code>) stay comfortably within the preregistered <strong>1% non-inferiority margin</strong> relative to <code>A*</code>.
    </td>
    <td width="50%" valign="top">
      <strong>Auditable, Hash-Frozen Evidence</strong><br/>
      All numerical tables, per-prompt records, bootstrap CIs, source CSVs, and publication figures are SHA-256 checksummed and backed by <strong>77 passing tests</strong>.
    </td>
  </tr>
</table>

---

## Main Results

The preregistered evaluation covers **500 held-out MS-COCO captions**, **8 candidate images per prompt** (16,000 images across 4 methods), paired latent/condition seeds, and **10,000 prompt-level paired bootstrap replicates**.

### Benchmark Summary (`COCO-Test-500`)

| Method | DINO Diversity ↑ | CLIP Diversity ↑ | CLIPScore ↑ | HPSv2 ↑ | Time (s / group) ↓ | Batched UNet Passes ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Vanilla SD v1.5 | 0.200100 | 0.076901 | **0.785446** | **0.260481** | **7.1916** | 50 |
| Original CADS | **0.235120** | **0.096201** | 0.778002 | 0.246984 | 7.2249 | 50 |
| A* (fixed clean-unconditional CADS) | 0.203794 | 0.078464 | 0.782338 | 0.258324 | 7.2304 | 50 |
| **Feedback-CADS (B\*)** | **0.204895†** | 0.078677 | 0.781730‡ | 0.257690‡ | 7.2686 | 50 |

<sub>
Values are prompt-group means (n = 500 prompts; K = 8 candidates per prompt). DINO diversity is the mean pairwise cosine distance between DINOv2 image features; CLIPScore is <code>2.5 * max(CLIP cosine alignment, 0)</code>; HPSv2 denotes HPSv2.1. The 50 UNet passes are batched over all 8 candidates and should not be interpreted as single-image sampling cost. Runtime was measured on an NVIDIA RTX 4090 and is hardware-dependent. Bold marks the best method mean per column. <strong>†</strong> B* exceeds A* with a positive 95% paired-bootstrap CI. <strong>‡</strong> B* passes the preregistered 1% non-inferiority margin relative to A*.
</sub>

### Preregistered Primary Comparison (`B* − A*`)

| Metric | Mean Difference (`B* − A*`) | 95% Paired-Bootstrap CI | 1% NI Margin | Non-Inferior | Significant Gain |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **DINO diversity** | `+0.001101` | `[+0.000289, +0.001926]` | `0.002038` | Pass | **Yes** |
| **CLIPScore** | `-0.000608` | `[-0.001272, -0.000012]` | `0.007823` | **Pass** | No |
| **HPSv2** | `-0.000634` | `[-0.000856, -0.000415]` | `0.002583` | **Pass** | No |

<div align="center">
  <a href="results/publication/primary_b_vs_a_ci_nature.pdf">
    <img src="results/publication/primary_b_vs_a_ci_nature.png" alt="Primary paired comparison B* minus A* with 95% bootstrap confidence intervals" width="96%">
  </a>
  <br/>
  <sub><em>Primary paired differences (B* − A*) on COCO-Test-500 with 95% paired-bootstrap confidence intervals (10,000 replicates). Click image for PDF; numerical source data in <a href="results/publication/primary_b_vs_a_ci_source_data.csv">primary_b_vs_a_ci_source_data.csv</a>.</em></sub>
</div>

> [!IMPORTANT]
> **Supported Claim Boundary:** The preregistered evidence supports a statistically significant diversity gain over the matched open-loop `A*` comparator while preserving 1% quality non-inferiority on CLIPScore and HPSv2. **Do not** describe `B*` as quality-non-inferior to Vanilla SD v1.5 across all metrics—the secondary exploratory HPSv2 comparison against Vanilla fails the 1% non-inferiority criterion.

Exact tables, all 2,000 method-prompt measurements, bootstrap records, parameter selections, reference curves, figure source CSVs, and publication figures live under [`results/`](results/). The 7 GB generated-image archive and third-party model weights are intentionally excluded from Git.

---

## Method

Rather than applying a fixed condition-noise strength $`\rho`$ to every prompt, Feedback-CADS observes within-prompt diversity online from the existing batched SD v1.5 forward pass and adjusts $`\rho`$ via a one-step-delayed proportional controller.

### Framework Architecture

The diagram below depicts the complete training-free closed-loop condition-annealing architecture — crafted in LaTeX/TikZ with custom vector icons ([`framework.tex`](https://github.com/orbit-nomad/feedback-cads/blob/assets/framework.tex) / [`framework.pdf`](https://github.com/orbit-nomad/feedback-cads/blob/assets/framework.pdf) on the [`assets`](https://github.com/orbit-nomad/feedback-cads/tree/assets) branch).

<div align="center">
  <a href="https://github.com/orbit-nomad/feedback-cads/blob/assets/framework.pdf">
    <img src="https://github.com/orbit-nomad/feedback-cads/blob/assets/framework.png?raw=true" alt="Feedback-CADS LaTeX Framework Architecture" width="100%">
  </a>
</div>

<details>
<summary><strong>Recompile the LaTeX Architecture Diagram</strong></summary>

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
    <img src="results/publication/project_figures/fig1_feedback_cads_method.png" alt="Fig. 1: Training-free closed-loop condition annealing diagram" width="96%">
  </a>
  <br/>
  <sub><em><strong>Fig. 1 | Closed-loop condition annealing.</strong> Open-loop A* fixes <code>ρ = 0.55</code>; Feedback-CADS (B*) measures online guidance and predicted-clean-latent diversity against frozen A* reference curves and updates <code>ρ</code> with a one-step delay—preserving DDIM-50 and 50 batched UNet calls.</em></sub>
</div>

### Controller Formulation

For prompt group $`p`$ and DDIM sampling step $`i`$:

```math
\begin{aligned}
q_{p,i} &= q^{\mathrm{cap}}_i \,\rho_{p,i}, \\
g^{\mathrm{target}}_i &= (1 + \alpha)\,g^{\mathrm{ref}}_i, &
z^{\mathrm{target}}_i &= (1 + \alpha)\,z^{\mathrm{ref}}_i, \\
e^g_{p,i} &= \frac{g^{\mathrm{target}}_i - g_{p,i}}{g^{\mathrm{target}}_i + \varepsilon}, &
e^z_{p,i} &= \frac{z^{\mathrm{target}}_i - z_{p,i}}{z^{\mathrm{target}}_i + \varepsilon}.
\end{aligned}
```

The normalized deficits are combined and applied with a one-step delay (no current-step rerun):

```math
e^D_{p,i} =
\begin{cases}
e^g_{p,i}, & \text{before latent control is eligible}, \\
\max\!\left(e^g_{p,i},\, e^z_{p,i}\right), & \text{afterwards},
\end{cases}
\qquad
\rho_{p,i+1} = \mathrm{clip}\!\left(\rho_{p,i} + k_D\, e^D_{p,i},\; 0,\; 1\right).
```

Here $`q^{\mathrm{cap}}_i`$ is the fixed condition-pollution cap schedule, $`g_{p,i}`$ is guidance diversity, and $`z_{p,i}`$ is predicted-clean-latent diversity. See [`src/feedback_cads/controller.py`](src/feedback_cads/controller.py) and [`src/feedback_cads/pipeline.py`](src/feedback_cads/pipeline.py) for the exact implementation.

### Frozen `B*` Configuration

| Parameter | Symbol | Frozen Value | Role |
| :--- | :---: | :---: | :--- |
| Initial strength | $`\rho_{p,0}`$ | `0.55` | Matches the frozen open-loop `A*` strength |
| Reference margin | $`\alpha`$ | `0.15` | Target diversity uplift above `A*` reference curves |
| Proportional gain | $`k_D`$ | `0.08` | Closed-loop step size for updating $`\rho_{p,i+1}`$ |
| Numerical stabilizer | $`\varepsilon`$ | $`10^{-6}`$ | Denominator stabilization in normalized deficit |
| Latent control onset | — | `0.20` (step 10) | Normalized loop progress when $`z_{p,i}`$ activates |
| Active noise window | — | Steps `0–29` | Condition noise is exactly `0` for steps `30–49` |

---

## Visual Overview

Click any figure to open its vector/high-resolution PDF. Full publication legends and figure QA notes are archived in [`results/publication/project_figures/`](results/publication/project_figures/).

### Fig. 2 | Same-Prompt, Same-Seed Qualitative Comparison

<div align="center">
  <a href="results/publication/project_figures/fig2_qualitative_same_seed.pdf">
    <img src="results/publication/project_figures/fig2_qualitative_same_seed.png" alt="Fig. 2: Same-prompt and same-seed qualitative comparison" width="98%">
  </a>
</div>

Rows compare the four methods and columns share identical initial latent seeds. This automatically selected, quality-eligible example (prompt index 410, nearest the median `B* − A*` DINO gain) illustrates within-prompt variation; population-level conclusions rest on all 500 held-out prompts.

### Fig. 3 | Closed-Loop Controller Dynamics (`COCO-Test-500`)

<div align="center">
  <a href="results/publication/project_figures/fig3_controller_dynamics.pdf">
    <img src="results/publication/project_figures/fig3_controller_dynamics.png" alt="Fig. 3: Closed-loop controller dynamics on COCO-Test-500" width="98%">
  </a>
</div>

Across `COCO-Test-500`, the controller adapts $`\rho`$ per prompt while tracking frozen guidance- and latent-diversity reference curves, with condition pollution hard-disabled after step 29. Source CSV: [`fig3_controller_dynamics_source_data.csv`](results/publication/project_figures/fig3_controller_dynamics_source_data.csv).

### Fig. 4 | Development-Set Parameter Selection & Ablation (`COCO-Dev-50`)

<div align="center">
  <a href="results/publication/project_figures/fig4_dev_ablation.pdf">
    <img src="results/publication/project_figures/fig4_dev_ablation.png" alt="Fig. 4: Development-set parameter selection and ablation" width="98%">
  </a>
</div>

`COCO-Dev-50` selects $`\rho^* = 0.55`$ for `A*` and reference margin $`\alpha^* = 0.15`$ for `B*`. Red crosses mark settings violating at least one preregistered quality non-inferiority constraint. These development-set panels document parameter selection and are not formal test-set evidence. Source CSV: [`fig4_ablation_source_data.csv`](results/publication/project_figures/fig4_ablation_source_data.csv).

---

## Quick Start

### 1. Lightweight Verification (CPU-Only, No Weights Needed)

The fastest check verifies the method logic, unit tests, and SHA-256 integrity of the delivered numerical evidence without downloading model weights or the 7 GB image archive:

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

### 2. Full GPU Environment Setup

The reproduced study used **Python 3.10.8**, **PyTorch 2.4.1 (CUDA 12.1)**, and an **NVIDIA RTX 4090**. Create the pinned Conda environment (or use `venv` + `requirements.txt` above):

```bash
conda env create -f environment.yml
conda activate feedback-cads
```

> [!TIP]
> The `hpsv2` Python package is **not** required—HPSv2.1 is evaluated via the pinned `open-clip-torch` implementation and frozen checkpoint.

### 3. Pinned Model Preparation

Generating or reevaluating images requires CUDA and the following pinned Hugging Face snapshots under `models/huggingface/hub` (review [`THIRD_PARTY.md`](THIRD_PARTY.md) before redistributing models or data):

| Resource | Hugging Face Repo | Pinned Revision |
| :--- | :--- | :--- |
| Stable Diffusion v1.5 | `stable-diffusion-v1-5/stable-diffusion-v1-5` | `451f4fe16113bff5a5d2269ed5ad43b0592e9a14` |
| DINOv2 Base | `facebook/dinov2-base` | `f9e44c814b77203eaa57a6bdbbd535f21ede1415` |
| CLIP ViT-B/32 | `sentence-transformers/clip-ViT-B-32` | `327ab6726d33c0e22f920c83f2ff9e4bd38ca37f` |
| HPSv2.1 Checkpoint | `xswu/HPSv2` | `697403c78157020a1ae59d23f111aa58ced35b0a` |

<details>
<summary><strong>Click to expand copy-paste <code>hf download</code> commands</strong></summary>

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

### 4. Data

The hash-frozen `COCO-Dev-50` and `COCO-Test-500` caption manifests are already included under [`data/coco/`](data/coco/); raw COCO images are not required. Absolute paths inside `coco_caption_splits.json` are historical provenance strings protected by the formal protocol hash, not runtime path requirements.

To rebuild splits from scratch, place `captions_val2017.json` under `data/coco/annotations/` and run:

```bash
python scripts/feedback_cads_cli.py data build-coco-splits
```

*(Keep the repository-provided `coco_caption_splits.json` intact when reproducing the published formal protocol hash.)*

---

## Reproduction and CLI

All stages are orchestrated through a single public entry point: [`scripts/feedback_cads_cli.py`](scripts/feedback_cads_cli.py). Full stage-by-stage commands, confirmation gates, and expected artifacts are documented in [`REPRODUCE.md`](REPRODUCE.md).

| Command | Purpose |
| :--- | :--- |
| `python scripts/feedback_cads_cli.py stage-a <action>` | Coarse-to-fine `A*` sweep, parameter selection, and reference curves |
| `python scripts/feedback_cads_cli.py stage-b <action>` | Reference-margin `α` sweep and frozen `B*` selection |
| `python scripts/feedback_cads_cli.py formal <action>` | Protocol validation, confirmation-gated formal generation, evaluation, and reporting |
| `python scripts/feedback_cads_cli.py publication <action>` | Rebuild publication tables, figures, and the Git-friendly `results/` package |
| `python scripts/feedback_cads_cli.py verify` | Full frozen replay (16,000 PNG hashes, metrics, audits, and all 77 tests) |

### Verification Tiers

- **GitHub checkout (no large archives):**
  ```bash
  python -m pytest -q -m "not artifact and not gpu"
  sha256sum -c results/CHECKSUMS.sha256
  ```
- **Full local checkout (with models & restored ~7 GB `outputs/` archive):**
  ```bash
  python -m pytest -q
  python scripts/feedback_cads_cli.py verify
  ```

The final local delivery audit passed all **77 tests**, reproduced all **10,000 bootstrap replicates**, and verified the SHA-256 digest and `512 × 512` resolution of all **16,000 formal PNG files**. Archived manifests preserve original absolute paths for byte-level hash identity while readers transparently rebase missing `outputs/`, `data/`, `configs/`, `models/`, or `results/` paths onto the current checkout.

---

## Repository Structure

```text
feedback-cads/ (README banners & LaTeX framework diagram are hosted on the `assets` branch)
├── configs/                    # Frozen experiment and evaluation protocols
├── data/                       # Hash-frozen COCO-Dev-50 / COCO-Test-500 prompt manifests
├── results/                    # Git-friendly numerical evidence & publication figures
│   ├── formal_test500/         #   Formal summaries, 2,000 method-prompt records, audits
│   ├── development/            #   Frozen A* & B* selections, reference curves, ablations
│   ├── publication/            #   Publication tables, PDF/PNG/SVG figures, source CSVs
│   └── CHECKSUMS.sha256        #   SHA-256 manifest for the delivered result package
├── scripts/
│   ├── feedback_cads_cli.py    # Public stage-oriented CLI
│   └── _steps/                 # Auditable generation, evaluation, and reporting stages
├── src/feedback_cads/          # Core condition noise, controller, signals, and pipeline
├── tests/                      # Unit, artifact-regression, and GPU integration tests
├── REPRODUCE.md                # Step-by-step reproduction runbook
└── THIRD_PARTY.md              # Upstream model and dataset licensing terms
```

<sub><code>models/</code> and <code>outputs/</code> are local runtime directories ignored by Git.</sub>

---

## Citation

Feedback-CADS builds on the Condition-Annealed Diffusion Sampler introduced by Sadat et al. at ICLR 2024:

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

A project-specific Feedback-CADS citation will be added here upon release of the accompanying paper or archival technical report.

---

## License

Project code and documentation are released under the [MIT License](LICENSE). Third-party model checkpoints and datasets remain governed by their respective upstream terms; see [`THIRD_PARTY.md`](THIRD_PARTY.md).

<div align="right">
  <sub><a href="#top">Back to top ↑</a></sub>
</div>
