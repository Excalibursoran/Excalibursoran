# Yu Rong (肜誉) · Thermofluid CFD · Structural Dynamics & Packaging FEA · Physics–ML Portfolio

> M.Eng in Mechanical Engineering (Computational Mechanics), The University of Sydney (Dec 2026)  
> 2 Years Semiconductor Etch Equipment Engineer, SMIC Shenzhen (2022.08–2024.07)  
> Focus Areas: **CAE Structural Dynamics & Thermo-Structural FEA · Liquid Cooling & Thermofluid CFD · Semiconductor / Precision Equipment R&D** (Contact details available in resume PDF)  
> [中文主页 (Chinese Overview)](README.md) · [Flagship Repo `thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)

---

## Highlights & Portfolio Architecture

- **Custom Solver & Physics–ML Audit**: Built a 2D thermofluid FEM and exact discrete adjoint solver in MATLAB (2D Fluent check: **-28.50%** objective temperature rise) with a full-cost break-even audit of PyTorch surrogates ([`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)).
- **3D Cold-Plate CFD & Benchmarking**: Completed 3-grid convergence (**GCI ≤ 0.62%**), 6-case literature benchmarking, and 3D thermal/velocity slice diagnostics in ANSYS Fluent 2024 R1 for a copper microchannel cold plate.
- **Package Thermal–Mechanical FEA**: Reproduced FCBGA bare-package warpage across APDL, Workbench, and COMSOL (5-sig-fig agreement), calibrated effective stress-free temperature to **81.0 °C**, and analyzed 50 W operational coupling.
- **Equipment Structural Dynamics & Redesign**: Built a parametric 9-body bolted box-cantilever assembly in SpaceClaim + ANSYS Mechanical (`Static → Pre-Stressed Modal → Harmonic FRF`), validating V2 stiffening redesign (**+20.5%** $`f_1`$, **-90.5% / -87.1%** resonant attenuation).

This portfolio centers on **electronics thermal management, package thermal–mechanical reliability, and precision equipment structural dynamics**, organized into two independent engineering tracks with distinct geometries and solvers (only Project 1 has a standalone code repository; all other benchmarks are summarized here with figures and local verification records):

```mermaid
flowchart LR
    Root["Electronics Thermal · Packaging FEA · Equipment Structural Dynamics"]

    subgraph Cooling["Track 1: Liquid Cooling Side (Flow & Conjugate Heat Transfer)"]
        direction TB
        P1["Project 1: 2D Thermofluid TO & Full-Cost ML Audit<br/>MATLAB FEM/Adjoint · PyTorch · 2D Fluent Check<br/>Standalone Repo: thermofluid-forced-to"]
        P2["Project 2: 3D Microchannel Cold-Plate CHT Benchmarking<br/>ANSYS Fluent 2024 R1 · 100/200 W/cm² · 6 Cases<br/>Qu & Mudawar (2002) Straight-Channel Benchmarking"]
        P1 -. "Shared cooling domain · independent geometry & equations (P2 does not validate P1)" .- P2
    end

    subgraph Struct["Track 2: Structural Dynamics & Packaging FEA (Modal · FRF · Warpage)"]
        direction TB
        P3["Project 3: FCBGA Package Thermal-Mechanical Warpage FEA<br/>ANSYS APDL/WB + COMSOL · 50 W Operational Coupling<br/>Shih et al. (2023) Bare-Package Reproduction & Calibration"]
        P4["Project 4: Precision Equipment Cantilever Dynamics & Redesign<br/>SpaceClaim + ANSYS Mechanical · Bolt Pretension · Modal/FRF<br/>V1→V2 Redesign Loop (f1 +20.5%, -90.5% Resonance Drop)"]
        P5["Project 5: Thermoelastic Topology Optimisation (Method Validation)<br/>Sequential Thermal-Elastic Adjoint · Projected Newton MMA<br/>Thesis Ch. 8 Companion Study (Ooms et al. 2023)"]
        P3 -. "Shared thermal-deformation theme · independent geometry & loads" .- P5
    end

    Root --> Cooling
    Root --> Struct
```

### Quick Navigation & Evidence Status

| Engineering Track | Project & Scope | Core Tools & Methods | Role & Evidence Status | Direct Links |
|---|---|---|---|---|
| **Track 1: Liquid Cooling** | **1. Forced-Convection TO & Full-Cost ML Audit** | MATLAB (FEM / adjoints / MMA), PyTorch, 2D Fluent check | Algorithm & Physics–ML foundation; **public code & 14 tests** | [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to) · [ML Pipeline](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md) · [Details](#1-forced-convection-topology-optimisation-and-full-cost-ml-audit) |
| **Track 1: Liquid Cooling** | **2. 3D Microchannel Cold-Plate CHT & Benchmarking** | ANSYS Fluent 2024 R1 (3D CHT, μ(T), 3-grid GCI) | Commercial-CFD 3D benchmarking (independent of P1 layout); **figures here + local logs** | [Details](#2-3d-microchannel-cold-plate-cht-and-multi-case-benchmarking-ansys-fluent-2024-r1) |
| **Track 2: Structure & Packaging** | **3. FCBGA Package Thermal–Mechanical Warpage FEA** | ANSYS APDL / Workbench (batch) + COMSOL (manual) | Heat-source / package warpage & operational coupling; **figures here + local reports** | [Details](#3-fcbga-package-thermalmechanical-warpage-fea-literature-reproduction) |
| **Track 2: Structure & Packaging** | **4. Equipment Cantilever Dynamics & Anti-Resonance Redesign** | SpaceClaim + ANSYS Mechanical (friction contact, modal, FRF) | Multi-body static-modal-harmonic redesign loop; **figures here + local summary** | [Details](#4-precision-equipment-cantilever-dynamics-and-anti-resonance-redesign-spaceclaim--ansys-mechanical) |
| **Track 2: Structure & Packaging** | **5. Thermoelastic Topology Optimisation** | Sequential thermal–elastic adjoints, projected Newton MMA | Thesis Ch. 8 validation study (Ooms 2023); **metrics here (local code)** | [Details](#5-thermoelastic-topology-optimisation) |

---

## Track 1: Liquid Cooling Side (Flow & Conjugate Heat Transfer)

### 1. Forced-Convection Topology Optimisation and Full-Cost ML Audit

> **Role & Attribution**: Solver & AI-acceleration foundation · Flagship repository: **[`Excalibursoran/thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)** (`v1.8.0-dev-backoff` thesis baseline; `v1.8.1-dev-review` code-review patch). The author directed formulation, implementation, registered experiments, and analysis; early solver scaffolding used Codex prototypes and Claude assisted with code review and verification (documented in repo).

- **Coupled Thermofluid FEM & Exact Adjoints** ([`src/physics/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md), [`src/ns/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/ns), [`src/opt/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/opt)): MATLAB finite-element implementation for steady 2D Stokes–Brinkman + conserved convection–diffusion, exact discrete adjoint sensitivities, Navier–Stokes–Brinkman Newton/chord solver (verified up to $`Re_D = 15.7`$), and self-written MMA.
  - **Verification Panel**: Ported regression matches reference snapshots ($J$ rel. diff $\le 10^{-14}$; gradients, pressure drop, and state fields bitwise identical), second-order Taylor slopes $\approx 2.00$, `testThermalConsistency` bitwise parity across thermal operators (14/14 tests pass). Under a **2× straight-channel pressure-drop constraint**, crisp re-analysis reduces objective temperature rise by **28.3%** vs. a straight channel and **12.5%** vs. the best hand-drawn channel (2D ANSYS Fluent CHT check: -28.50% and -12.66%).
- **Physics–ML Hybrid Surrogates** ([`ml/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md), [`src/r3/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/r3)): In-process MATLAB–PyTorch inference bridge, conditional U-Net in-loop surrogate, NS InitCNN, and cross-condition layout prediction (R3 across 95 conditions: 64 train / 16 test / 15 slice) cutting median solves on the 16 test cases from **$223$** (cold start) to **$52.5$** (64-design non-ML database) and **$44$** (8-fold CNN warm start, 0.078% median gap on 13/16 cases after repair).
- **Full-Cost Break-Even Audit & 14-Test Suite** ([`src/loop/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md), [`src/tests/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/tests)): Quantifies break-even reuse count $`N^* = (C_{\text{data}} + C_{\text{train}}) / (\bar{C}_{\text{base}} - \bar{C}_{\text{ML}})`$. Shows why stale pressure-drop estimates induce MMA constraint-pricing failures inside the loop (0/48 in Experiment B, 0/12 vs. 12/12 full-order control in B′) and why R3 CNN breaks even against the non-ML database only after **$2{,}300\text{–}22{,}000$** queries.

![Channel temperature and speed fields](assets/thermofluid_channels.png)

![Layout prediction and break-even cost](assets/thermofluid_learning_cost.png)

---

### 2. 3D Microchannel Cold-Plate CHT and Multi-Case Benchmarking (ANSYS Fluent 2024 R1)

> **Relation to Project 1**: While Project 1 develops 2D constant-property topology optimisation and ML surrogates, this project is **modelled independently in ANSYS Fluent** on the straight rectangular copper microchannel unit cell of Qu & Mudawar (2002); it does **not** validate Project 1's optimised layouts or represent a 3D extrusion of Project 1.

Built a 3D conjugate heat transfer (CHT) unit-cell model (copper base, water microchannel, polycarbonate cover) with piecewise-linear temperature-dependent water viscosity $\mu(T)$, SIMPLE coupling, second-order pressure, and second-order upwind momentum/energy schemes across **6 operating points ($100/200\ \mathrm{W/cm^2}$, $Re = 226\text{–}1454$)**:

- **3-Grid Convergence ($Re = 890,\ 100\ \mathrm{W/cm^2}$, $`r_{32}=1.311,\ r_{21}=1.297`$)**: Structured orthogonal Hex8 meshes (111,780 / 252,000 / 550,095 cells) show strictly **monotone convergence** (production 252k-mesh values: $\Delta p_{\mathrm{ch}} = 33.35\ \mathrm{kPa}$, $\Delta T_{\mathrm{out}} = 10.68\ \mathrm{K}$, heated-bottom peak rise $50.55\ \mathrm{K}$, and TC4 rise $42.14\ \mathrm{K}$), with Celik (2008) **$\mathrm{GCI}_{21} \le 0.62$%** ($\Delta p$: 0.62%, heated-bottom peak rise: 0.44%, TC4 rise: 0.52%). Energy imbalance is $\le 0.000014$% across all 6 cases, with outlet temperature rise matching hand-calculated enthalpy balance within $0.015\ \mathrm{K}$.
- **Multi-Case Benchmarking & Discrepancy Breakdown** (digitized Fig. 4b & Fig. 7a/b):
  - **Thermocouple Criteria & Trends**: Against a self-imposed $\le 10$% per-sensor criterion, only $Re = 226$ ($42.05\ \mathrm{K}$ water rise) passes on all 4 sensors (**2.40% RMS**, max point error 3.99%). At higher $Re$ and heat flux, pass counts drop ($Re = 890$: 2/4, 9.78% RMS; `q200_Re442`: 3/4, 9.78% RMS; `Re = 1454 / 864 / 1220`: 0/4, 14.0%–15.7% RMS; individual point deviations +2.9% to +19.7%). At $Re = 890$, Fluent sits within $\le 1.6\ \mathrm{K}$ of Qu & Mudawar's own numerical curve (both above experiments). **Candidate discrepancy sources (unisolated)** include viscosity treatment (mean-temperature constant vs. local $\mu(T)$ ), simplified underside 1.6 mm air slots, and digitization/thermocouple uncertainty ($\approx \pm 0.5^\circ\mathrm{C}$ combined).
  - **Pressure Drop & Minor-Loss Scaling**: At comparable $Re$ ($864$ vs. $890$), $200\ \mathrm{W/cm^2}$ yields lower channel $\Delta p$ ($25.30\ \mathrm{kPa}$) than $100\ \mathrm{W/cm^2}$ ($33.35\ \mathrm{kPa}$) due to lower $\mu(T)$. Within each heat-flux series, the offset between Qu & Mudawar's numerical total $\Delta P$ and Fluent channel $\Delta p$ rises monotonically with $Re$ ($+1.25 / +4.03 / +11.37\ \mathrm{kPa}$ at $100\ \mathrm{W/cm^2}$; $+3.63 / +4.64 / +8.40\ \mathrm{kPa}$ at $200\ \mathrm{W/cm^2}$). For $Re \ge 864$, this offset corresponds to $1.0\text{–}1.2$ channel dynamic heads, consistent in order of magnitude with plenum contraction/expansion minor losses (Eqs. 18–22), whereas low $Re$ cases ($Re = 226,\ 890$) show channel $\Delta p$ exceeding measured total $\Delta P$, indicating remaining viscosity-model and low $\Delta P$ measurement effects.

![A1 6-case thermocouple validation](assets/coldplate_fig7_all6.png)

![A1 pressure drop vs Fig. 4b](assets/coldplate_fig4_dp_vs_re.png)

![A1 3D mid-channel velocity and outlet thermal boundary layer slices](assets/coldplate_3d_midplane_outlet.png)

![100 vs 200 W/cm² thermal field comparison](assets/coldplate_100_vs_200_contours.png)

---

## Track 2: Structural Dynamics & Packaging FEA (Modal · FRF · Warpage)

### 3. FCBGA Package Thermal–Mechanical Warpage FEA (Literature Reproduction)

> **Relation to Track 1**: Track 1 addresses the liquid-cooling heat sink side; this project addresses the **package heat-source side**—thermo-mechanical warpage, stress-free temperature calibration, and operational junction-temperature coupling.

Reproduced bare-package ball-array warpage from Shih et al. (2023) using ANSYS APDL / Workbench (batch) and COMSOL Multiphysics (manual):

- **Cross-solver verification**: COMSOL matches APDL to **5 significant figures** on maximum bottom warpage and corner point $(19.3,\ 19.3,\ 0)$; APDL vs. Workbench differs by -0.07%.
- **Calibration & sensitivity**: Calibrated effective stress-free temperature to $`T_{\text{eff}} = 81.0^\circ\text{C}`$ matching the $122\ \mu\text{m}$ shadow-moiré measurement (vs. COMSOL $286.9\ \mu\text{m}$ / APDL $286.7\ \mu\text{m}$ at nominal $150^\circ\text{C}$), with parametric sensitivity across substrate CTE (±10% $\Rightarrow 75.8\text{–}87.5^\circ\text{C}$).
- **Operational thermal–mechanical state (H1, COMSOL)**: Under $50\ \text{W}$ chip heat dissipation and equivalent top convection, junction temperature reaches $54.16^\circ\text{C}$ and array warpage drops to $68.49\ \mu\text{m}$ (**−43.9%** vs. $122.02\ \mu\text{m}$ at room temperature).

![FCBGA warpage contours](assets/fcbga_warpage_contours.png)

![FCBGA calibration and sensitivity](assets/fcbga_calibration.png)

---

### 4. Precision Equipment Cantilever Dynamics and Anti-Resonance Redesign (SpaceClaim + ANSYS Mechanical)

> **Role**: Built for precision semiconductor/laser equipment structural reliability, closing the full multi-body CAE loop: bolted frictional contact statics $\to$ pre-stressed modal $\to$ harmonic sweep $\to$ V1/V2 anti-resonance redesign.

- **Multi-Body Assembly & Boundary Conditions**: Parametric 9-body assembly built in SpaceClaim (Al 6061-T6 ribbed hollow box cantilever & payload block + structural steel mounting flange + 6×M12 bolts; total mass $27.12\ \mathrm{kg}$ for V1 vs. $30.00\ \mathrm{kg}$ for V2, $+10.6$%). Configured `Static Structural → Pre-Stressed Modal → Mode Superposition Harmonic Response` in ANSYS Workbench with bolt-flange frictional contact ($\mu = 0.15$), `6 × 25 kN` bolt pretension (`Load → Lock`), $2{,}500\ \mathrm{N}$ tip static load, and $10\text{–}800\ \mathrm{Hz}$ rotating-unbalance quadrature harmonic excitation ($`m_e r = 10^{-3}\ \mathrm{kg\cdot m}`$, damping $\zeta = 0.02$ vs. $0.05$).
- **3-Grid Convergence & Analytical Checks (V1 Baseline)**: Across 15,854 / 37,234 / 83,791 quadratic tetrahedral (SOLID187) meshes, medium-to-fine shifts are $1.30$% for $`f_1`$ ($140.01 \to 138.21\ \mathrm{Hz}$), $1.06$% for $`f_2`$ ($190.87 \to 188.87\ \mathrm{Hz}$), $0.15$% for $`f_3`$ ($599.50 \to 598.58\ \mathrm{Hz}$), and $\le 0.28$% for harmonic peak $|U_z|$. Comparing analytical Rayleigh cantilever bounds ($182.5\text{–}193.3\ \mathrm{Hz}$, static deflection $0.322\ \mathrm{mm}$) against bolted multi-body FEM ($138.21\ \mathrm{Hz}$, $0.8469\ \mathrm{mm}$) quantifies bolted flange compliance; half-power (-3 dB) bandwidth extraction recovers $`\zeta_{\mathrm{est}} = 0.0206 / 0.0509`$ (vs. $0.02 / 0.05$ input, $2.50\times$ peak reduction).
- **V1 → V2 Anti-Resonance Redesign (Fine Mesh)**: Thickening arm walls ($8 \to 11\ \mathrm{mm}$) and adding 2 internal bulkheads plus $175\ \mathrm{mm}$ tapered root gussets ($+10.6$% mass) raises $`f_1`$ to $166.52\ \mathrm{Hz}$ (**+20.5%**), $`f_2`$ to $235.95\ \mathrm{Hz}$ (**+24.9%**), and $`f_3`$ to $697.49\ \mathrm{Hz}$ (**+16.5%**), while cutting static tip deflection from $0.8469$ to $0.6011\ \mathrm{mm}$ (**-29.0%**). At V1's critical bending ($138.2\ \mathrm{Hz}$) and torsion ($598.6\ \mathrm{Hz}$) resonance frequencies, tip dynamic amplitude $|U_z|$ drops by **90.5%** ($4.869 \to 0.460\ \mathrm{mm}$) and **87.1%** ($10.408 \to 1.346\ \mathrm{mm}$), respectively.

![2A-1 3D stress and modal contours](assets/equip_2a1_3d_panel.png)

![2A-1 3-mesh convergence and V1 vs V2 modal shift](assets/equip_2a1_convergence_modal.png)

![2A-1 V1 vs V2 harmonic FRF and resonance attenuation](assets/equip_2a1_frf_v1_vs_v2.png)

---

### 5. Thermoelastic Topology Optimisation

> **Role**: Companion 2D validation study for Thesis Ch. 8 (reproducing Ooms et al., 2023; independent of the FCBGA and cantilever geometries), targeting thermal-gradient-induced deformation via sequential thermal–elastic adjoint sensitivities.

- Same-design reproduction matches Ooms et al. (2023) displacements/compliance to $\sim 10^{-10}$ (analytic sensitivities verified to $\sim 10^{-8}$) under a compliance limit $\le 1.10\times$ mechanical baseline (1.05× in Case C2).
- Reduces filtered squared-displacement objective by **28.3%** (**19.0%** after crisp thresholding; **15.3%** RMS displacement reduction), while switching the MMA dual subproblem to projected Newton cuts full 80×40 (60-step) wall-clock time by **~4.8–5.0×**.

---

## Technical Stack & Engineering Background

- **Simulation & CAD**: ANSYS (Fluent / Mechanical / APDL / Workbench / SpaceClaim), COMSOL Multiphysics, MATLAB (FEM & discrete adjoints), SolidWorks / Siemens NX / AutoCAD
- **Computing & Automation**: Python (PyTorch, NumPy, SciPy, Matplotlib, headless Fluent/WB batch pipelines), Git / Linux workflows
- **Field & Facilities Experience**: 2 years as FE Etch Equipment Engineer at SMIC Shenzhen (Mattson A2 / LAM / KLA installation & acceptance, chiller/cooling-loop overhaul and improvement, vacuum/RF/MFC troubleshooting, SPC/DOE root-cause closure)
