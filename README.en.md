# Yu Rong (肜誉) · Thermofluid CFD · Electronics Thermal–Mechanical FEA · Physics–ML Portfolio

> M.Eng in Mechanical Engineering (Computational Mechanics), The University of Sydney (Graduating Dec 2026)  
> 2 Years Semiconductor Etch Equipment Engineer, SMIC Shenzhen (2022–2024)  
> Target Roles: **Electronics Packaging Thermal–Mechanical FEA · Thermofluid CFD · AI-Assisted Simulation** (Greater Bay Area, China)  
> [中文主页 (Chinese Overview)](README.md) · [Flagship Repo `thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)

---

## Quick Navigation

| Focus Area | Highlights | Direct Links |
|---|---|---|
| **AI-Assisted Simulation** | Conditional U-Net / InitCNN surrogates, MATLAB `pyenv` PyTorch bridge, full-cost break-even audit | [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to) · [ML Pipeline](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md) · [Cost & Verification](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md) |
| **Thermofluid FEM & Adjoint** | 2D Stokes–Brinkman + convection–diffusion FEM, exact discrete adjoints, NS–Brinkman extension, self-written MMA | [Solver Kernel](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md) · [Chinese Guide](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/README.zh-CN.md) |
| **Packaging Thermal–Mechanical FEA** | Board-level FCBGA warpage reproduction & $T_{\text{eff}}$ calibration (ANSYS APDL / Workbench / COMSOL cross-check) | [Section 2: FCBGA Warpage](#2-fcbga-package-thermalmechanical-warpage-fea-literature-reproduction) |
| **Semiconductor Equipment Engineering** | Chiller & cooling-loop improvements, vacuum solenoid root-cause fix, tool installation & qualification at SMIC | [Section 4: SMIC Engineering](#4-semiconductor-equipment-engineering-smic-shenzhen-202208202407) |

---

## 1. Forced-Convection Topology Optimisation & Full-Cost ML Audit (`thermofluid-forced-to`)

Flagship repository: **[`Excalibursoran/thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)** (`v1.8.0-dev-backoff` frozen thesis baseline; `v1.8.1-dev-review` code-review patch).

- **Coupled Thermofluid FEM & Exact Adjoints** ([`src/physics/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md), [`src/ns/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/ns), [`src/opt/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/opt)): MATLAB finite-element implementation for steady 2D Stokes–Brinkman + conserved convection–diffusion, exact discrete adjoint sensitivities, Navier–Stokes–Brinkman Newton/chord solver (verified up to $Re_D = 15.7$), and self-written MMA. Under a **2× straight-channel pressure-drop constraint**, crisp re-analysis reduces objective temperature rise by **$28.3\%$** vs. a straight channel and **$12.5\%$** vs. the best hand-drawn channel (ANSYS Fluent CHT check: $-28.50\%$ and $-12.66\%$).
- **Physics–ML Hybrid Surrogates** ([`ml/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md), [`src/r3/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/r3)): In-process MATLAB–PyTorch inference bridge, conditional U-Net in-loop surrogate, NS InitCNN, and cross-condition layout prediction (R3 across 95 conditions: 64 train / 16 test / 15 slice) cutting median solves from **$223$** (cold start) to **$52.5$** (64-design non-ML database) and **$44$** (8-fold CNN warm start, $0.078\%$ gap after repair).
- **Full-Cost Break-Even Audit & 14-Test Suite** ([`src/loop/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md), [`src/tests/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/tests)): Quantifies break-even reuse count $N^* = (C_{\text{data}} + C_{\text{train}}) / (\bar{C}_{\text{base}} - \bar{C}_{\text{ML}})$. Shows why stale pressure-drop estimates induce MMA constraint-pricing failures inside the loop (0/48 in Experiment B, 0/12 vs. 12/12 full-order control in B′) and why R3 CNN breaks even against the non-ML database only after **$2{,}300\text{–}22{,}000$** queries.

| Optimised Channels & Thermal Field | Layout-Prediction Learning Curve & Total Cost |
| :---: | :---: |
| ![Channel temperature and speed fields](assets/thermofluid_channels.png) | ![Layout prediction and break-even cost](assets/thermofluid_learning_cost.png) |

---

## 2. FCBGA Package Thermal–Mechanical Warpage FEA (Literature Reproduction)

Reproduced board-level FCBGA warpage from Shih et al. (2023) using ANSYS APDL / Workbench and COMSOL Multiphysics:

- **Cross-solver verification**: COMSOL matches APDL to **5 significant figures**; APDL vs. Workbench differs by $-0.07\%$.
- **Calibration & sensitivity**: Calibrated effective stress-free temperature to $T_{\text{eff}} = 81.0\,^\circ\text{C}$ matching the $122\,\mu\text{m}$ shadow-moiré measurement (vs. $286.9\,\mu\text{m}$ at nominal $150\,^\circ\text{C}$), with parametric sensitivity across substrate CTE ($\pm 10\% \Rightarrow 75.8\text{–}87.5\,^\circ\text{C}$).

| Uncalibrated vs. Calibrated Warpage | $T_{\text{eff}}$ Calibration & Sensitivity |
| :---: | :---: |
| ![FCBGA warpage contours](assets/fcbga_warpage_contours.png) | ![FCBGA calibration and sensitivity](assets/fcbga_calibration.png) |

---

## 3. Thermoelastic Topology Optimisation

- Adjoint sensitivity analysis for thermal-gradient-induced structural deformation under a $\le 10\%$ stiffness-loss constraint.
- Reduces filtered squared-displacement objective by **$28.3\%$** (**$19.0\%$** after crisp thresholding; **$15.3\%$** RMS displacement reduction).

---

## 4. Semiconductor Equipment Engineering (SMIC Shenzhen, 2022.08–2024.07)

**FE Etch Equipment Engineer** · Primary owner of 4–6 Mattson A2 strip tools (secondary support on Oxide / Metal etch), $>90\%$ on-time PM completion:

- **Installation & qualification**: Independently led incoming/install/debug/qualification for 4× Mattson A2 tools on schedule; participated in LAM Poly and KLA metrology tool commissioning.
- **Thermal & cooling systems**: Maintained and improved tool chillers, cooling loops, and temperature-control pin PM workflows.
- **Root-cause analysis**: Resolved recurring KLA thin-film metrology wafer-drop anomalies by tracing residual vacuum retention to a delayed vacuum solenoid valve, institutionalising line cleaning and high-load checks into annual PM (zero recurrence for ~6 months prior to departure).

---

## Ongoing Work (Dec 2026)

- 3D chip cold-plate conjugate heat transfer in ANSYS Fluent (benchmarked against Qu & Mudawar experimental data + parallel microchannel DOE) and high-$Re$ Navier–Stokes–Brinkman adjoint extension.
