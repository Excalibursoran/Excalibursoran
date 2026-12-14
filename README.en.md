# Yu Rong (肜誉) · Thermofluid CFD · Electronics Thermal–Mechanical FEA · Physics–ML Portfolio

> M.Eng in Mechanical Engineering (Computational Mechanics), The University of Sydney (Graduating Dec 2026)  
> 2 Years Semiconductor Etch Equipment Engineer, SMIC Shenzhen (2022–2024)  
> Focus Areas: **CAE Structural & Thermal–Fluid Simulation · Cooling Systems & Thermofluid CFD · Semiconductor / Precision Equipment Engineering**  
> [中文主页 (Chinese Overview)](README.md) · [Flagship Repo `thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)

---

## Portfolio Architecture & Project Relationships

This portfolio centers on **high-power electronics thermal management and package thermal–mechanical reliability**, organized into two complementary engineering tracks (only Project 1 has a standalone code repository; all other engineering benchmarks and validation summaries are hosted directly on this profile):

```mermaid
flowchart LR
    Root["High-Power Electronics Thermal Management & Reliability"]

    subgraph Cooling["Track 1: Cooling Side / Thermofluid CFD & Liquid Cooling"]
        direction TB
        P1["Project 1: 2D Thermofluid TO + Physics-ML Audit<br/>MATLAB Custom FEM/Adjoint + PyTorch + 2D Fluent Check<br/>Standalone Repo: Excalibursoran/thermofluid-forced-to"]
        P2["Project 2: 3D Microchannel Cold-Plate CHT Benchmarking<br/>ANSYS Fluent 2024 R1 | 100/200 W/cm² | 6 Cases<br/>Qu & Mudawar (2002) Experimental & Numerical Validation"]
        P1 -->|"2D solver foundation → 3D high-flux cold-plate extension"| P2
    end

    subgraph Packaging["Track 2: Heat-Source Side / Packaging & Thermo-Structural FEA"]
        direction TB
        P3["Project 3: FCBGA Package Thermal-Mechanical Warpage FEA<br/>ANSYS APDL/WB + COMSOL | 50 W Operational Coupling<br/>Shih et al. (2023) Reproduction & Calibration"]
        P4["Topic 4: Thermoelastic Topology Optimisation<br/>Sequential Thermal-Structural Adjoint + Projected Newton MMA<br/>Ooms et al. (2023) Benchmark"]
        P3 -.->|"Thermal-gradient warpage → algorithmic mitigation"| P4
    end

    Root --> Cooling
    Root --> Packaging
```

### Quick Navigation & Track Overview

| Engineering Track | Project & Scope | Core Tools & Methods | Role in Portfolio | Direct Links |
|---|---|---|---|---|
| **Track 1: Cooling Side** | **1. Forced-Convection TO & Full-Cost ML Audit** | MATLAB (custom FEM / adjoints / MMA), PyTorch, 2D Fluent check | Algorithm & Physics–ML foundation (standalone open-source repo) | [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to) · [ML Pipeline](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md) · [Details](#1-forced-convection-topology-optimisation-and-full-cost-ml-audit) |
| **Track 1: Cooling Side** | **2. 3D Microchannel Cold-Plate CHT & Benchmarking** | ANSYS Fluent 2024 R1 (3D CHT, $\mu(T)$, 3-grid GCI) | Commercial-CFD extension from 2D theory to 3D high-flux engineering validation | [Details](#2-3d-microchannel-cold-plate-cht-and-multi-case-benchmarking-ansys-fluent-2024-r1) |
| **Track 2: Packaging Side** | **3. FCBGA Package Thermal–Mechanical Warpage FEA** | ANSYS APDL / Workbench + COMSOL Multiphysics | Heat-source / package reliability side complementing liquid cooling | [Details](#3-fcbga-package-thermalmechanical-warpage-fea-literature-reproduction) |
| **Track 2: Packaging Side** | **4. Thermoelastic Topology Optimisation** | Sequential thermal–elastic adjoints, projected Newton MMA | Algorithmic suppression of thermal-gradient-induced deformation | [Details](#4-thermoelastic-topology-optimisation) |

---

## Track 1: Cooling Side / Thermofluid CFD & Liquid Cooling

### 1. Forced-Convection Topology Optimisation and Full-Cost ML Audit

> **Role**: Solver & AI-acceleration foundation · Flagship repository: **[`Excalibursoran/thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)** (`v1.8.0-dev-backoff` frozen thesis baseline; `v1.8.1-dev-review` code-review patch).

- **Coupled Thermofluid FEM & Exact Adjoints** ([`src/physics/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md), [`src/ns/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/ns), [`src/opt/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/opt)): MATLAB finite-element implementation for steady 2D Stokes–Brinkman + conserved convection–diffusion, exact discrete adjoint sensitivities, Navier–Stokes–Brinkman Newton/chord solver (verified up to $Re_D = 15.7$), and self-written MMA. Under a **2× straight-channel pressure-drop constraint**, crisp re-analysis reduces objective temperature rise by **28.3%** vs. a straight channel and **12.5%** vs. the best hand-drawn channel (ANSYS Fluent CHT check: -28.50% and -12.66%).
- **Physics–ML Hybrid Surrogates** ([`ml/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md), [`src/r3/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/r3)): In-process MATLAB–PyTorch inference bridge, conditional U-Net in-loop surrogate, NS InitCNN, and cross-condition layout prediction (R3 across 95 conditions: 64 train / 16 test / 15 slice) cutting median solves from **$223$** (cold start) to **$52.5$** (64-design non-ML database) and **$44$** (8-fold CNN warm start, 0.078% gap after repair).
- **Full-Cost Break-Even Audit & 14-Test Suite** ([`src/loop/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md), [`src/tests/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/tests)): Quantifies break-even reuse count $N^* = (C_{\text{data}} + C_{\text{train}}) / (\bar{C}_{\text{base}} - \bar{C}_{\text{ML}})$. Shows why stale pressure-drop estimates induce MMA constraint-pricing failures inside the loop (0/48 in Experiment B, 0/12 vs. 12/12 full-order control in B′) and why R3 CNN breaks even against the non-ML database only after **$2{,}300\text{–}22{,}000$** queries.

![Channel temperature and speed fields](assets/thermofluid_channels.png)

![Layout prediction and break-even cost](assets/thermofluid_learning_cost.png)

---

### 2. 3D Microchannel Cold-Plate CHT and Multi-Case Benchmarking (ANSYS Fluent 2024 R1)

> **Relation to Project 1**: While Project 1 develops 2D constant-property topology optimisation and ML surrogates, this project extends the cooling track into **3D high-flux engineering cold-plate CHT** in commercial ANSYS Fluent with full experimental benchmarking.

Built a 3D conjugate heat transfer (CHT) unit-cell model (copper base, water microchannel, polycarbonate cover) with piecewise-linear temperature-dependent water viscosity $\mu(T)$ and second-order upwind discretization against Qu & Mudawar (2002) across **6 operating points ($100/200\ \mathrm{W/cm^2}$, $Re = 226\text{–}1454$)**:

- **3-Grid Convergence ($Re = 890,\ 100\ \mathrm{W/cm^2}$)**: Structured orthogonal Hex8 meshes (111,780 / 252,000 / 550,095 cells) show strictly **monotone convergence** across $\Delta p_{\mathrm{ch}}$ ($33.35\ \mathrm{kPa}$), $\Delta T_{\mathrm{out}}$ ($10.68\ \mathrm{K}$), peak bottom rise ($50.55\ \mathrm{K}$), and TC4 rise ($42.14\ \mathrm{K}$), with Celik (2008) **$\mathrm{GCI}_{21} \le 0.62\%$** ($\Delta p$: 0.62%, $T_{\mathrm{bot,max}}$: 0.44%). Energy imbalance is $\le 0.000014\%$ across all 6 cases, with outlet temperature rise matching hand-calculated enthalpy balance within $0.014\ \mathrm{K}$.
- **Multi-Case Validation & Physics Breakdown** (digitized Fig. 4b & Fig. 7a/b):
  - At low Reynolds number ($Re = 226$, $42.05\ \mathrm{K}$ water rise), all 4 thermocouples match experiments within **2.40% RMS** (all $\le 4\%$); at higher $Re$ and heat flux, Fluent follows the same upward offset trend as Qu & Mudawar's own numerical curves (+8%–20%), traced to simplified underside air slots and entrance/roughness effects;
  - Higher heat flux ($200\ \mathrm{W/cm^2}$) reduces channel pressure drop vs. $100\ \mathrm{W/cm^2}$ at comparable $Re$ due to lower $\mu(T)$, while the offset against total plenum-to-plenum $\Delta P$ ($+1.25\text{–}+11.37\ \mathrm{kPa}$) scales monotonically with $\rho u_{\mathrm{in}}^2$ contraction/expansion minor losses (Eqs. 18–22).

![A1 6-case thermocouple validation](assets/coldplate_fig7_all6.png)

![A1 pressure drop vs Fig. 4b](assets/coldplate_fig4_dp_vs_re.png)

---

## Track 2: Heat-Source Side / Packaging & Thermo-Structural FEA

### 3. FCBGA Package Thermal–Mechanical Warpage FEA (Literature Reproduction)

> **Relation to Track 1**: Track 1 addresses the liquid-cooling heat sink side; this project addresses the **chip/package side**—thermo-mechanical warpage, stress-free temperature calibration, and operational junction-temperature coupling.

Reproduced board-level FCBGA warpage from Shih et al. (2023) using ANSYS APDL / Workbench and COMSOL Multiphysics:

- **Cross-solver verification**: COMSOL matches APDL to **5 significant figures**; APDL vs. Workbench differs by -0.07%.
- **Calibration & sensitivity**: Calibrated effective stress-free temperature to $T_{\text{eff}} = 81.0\,^\circ\text{C}$ matching the $122\,\mu\text{m}$ shadow-moiré measurement (vs. $286.9\,\mu\text{m}$ at nominal $150\,^\circ\text{C}$), with parametric sensitivity across substrate CTE (±10% $\Rightarrow 75.8\text{–}87.5\,^\circ\text{C}$).
- **Operational thermal–mechanical state (H1, COMSOL)**: Under $50\,\text{W}$ chip heat dissipation and equivalent top convection, junction temperature reaches $54.16\,^\circ\text{C}$ and array warpage drops to $68.49\,\mu\text{m}$ (**−43.9%** vs. $122.02\,\mu\text{m}$ at room temperature).

![FCBGA warpage contours](assets/fcbga_warpage_contours.png)

![FCBGA calibration and sensitivity](assets/fcbga_calibration.png)

---

### 4. Thermoelastic Topology Optimisation

> **Role**: Algorithmic mitigation of thermal-gradient-induced structural deformation using sequential thermal–elastic adjoint sensitivities.

- Sequential thermal–structural adjoint sensitivity analysis (verified to $10^{-10}$ against Ooms et al., 2023) to suppress thermal-gradient-induced deformation under a ≤ 10% stiffness-loss constraint.
- Reduces filtered squared-displacement objective by **28.3%** (**19.0%** after crisp thresholding; **15.3%** RMS displacement reduction), with projected Newton dual subproblem solver delivering a **4.8×** speedup.

---

## Technical Stack & Engineering Background

- **Simulation & CAD**: ANSYS (Fluent / Mechanical / APDL / Workbench), COMSOL Multiphysics, MATLAB (FEM & discrete adjoints), SolidWorks / Siemens NX / AutoCAD
- **Computing & Automation**: Python (PyTorch, NumPy, SciPy, Matplotlib, headless Fluent/WB batch pipelines), Git / Linux workflows
- **Field & Facilities Experience**: 2 years as FE Etch Equipment Engineer at SMIC Shenzhen (Mattson A2 / LAM / KLA installation & acceptance, chiller/cooling-loop overhaul, vacuum/RF/MFC troubleshooting, SPC/DOE root-cause closure)
