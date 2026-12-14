# Yu Rong · Thermofluid CFD · Structural Dynamics & Packaging FEA · Physics–ML Portfolio

> M.Eng in Mechanical Engineering (Computational Mechanics), The University of Sydney (Dec 2026)  
> 2 Years Semiconductor Etch Equipment Engineer, SMIC Shenzhen (2022.08–2024.07)  
> Focus Areas: **CAE Structural Dynamics & Thermo-Structural FEA · Liquid Cooling & Thermofluid CFD · Semiconductor / Precision Equipment R&D**  
> [中文主页 (Chinese Overview)](README.md) · [Thermofluid Repo `thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to) · [Equipment Dynamics Repo `equip-cantilever-dynamics`](https://github.com/Excalibursoran/equip-cantilever-dynamics)

---

## Highlights & Portfolio Architecture

- **Custom Solver & Physics–ML Audit**: Built a 2D thermofluid FEM and exact discrete adjoint solver in MATLAB (2D Fluent check: **-28.50%** objective temperature rise) with a full-cost break-even audit of PyTorch surrogates ([`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)).
- **3D Cold-Plate CFD & Benchmarking**: Completed 3-grid convergence (**GCI ≤ 0.62%**), 6-case literature benchmarking, and 3D thermal/velocity slice diagnostics in ANSYS Fluent 2024 R1 for a copper microchannel cold plate.
- **Package Thermal–Mechanical FEA**: Reproduced FCBGA bare-package warpage across APDL, Workbench, and COMSOL (5-sig-fig agreement), calibrated effective stress-free temperature to **81.0 °C**, and analyzed 50 W operational coupling.
- **Equipment Structural Dynamics & Redesign**: Built a parametric 9-body bolted box-cantilever assembly in SpaceClaim + ANSYS Mechanical (`Static → Pre-Stressed Modal → Harmonic FRF`), achieving **+20.5%** $`f_1`$ shift and **-90.5% / -87.1%** tip-amplitude reduction at V1's resonant frequencies via V2 stiffening detuning (V2 1st-mode peak **-4.8%**; [`equip-cantilever-dynamics`](https://github.com/Excalibursoran/equip-cantilever-dynamics)).

This portfolio centers on **electronics thermal management, package thermal–mechanical reliability, and precision equipment structural dynamics**, organized into two independent engineering tracks:

```mermaid
flowchart LR
    Root["Electronics Thermal · Packaging FEA · Equipment Structural Dynamics"]

    subgraph Cooling["Track 1: Liquid Cooling Side (Flow & Conjugate Heat Transfer)"]
        direction TB
        P1["Project 1: 2D Thermofluid TO & Full-Cost ML Audit<br/>MATLAB FEM/Adjoint · PyTorch · 2D Fluent Check<br/>Repo: thermofluid-forced-to"]
        P2["Project 2: 3D Microchannel Cold-Plate CHT Benchmarking<br/>ANSYS Fluent 2024 R1 · 100/200 W/cm² · 6 Cases<br/>Qu & Mudawar (2002) Straight-Channel Unit Cell"]
        P1 -. "Shared cooling domain · independent models" .- P2
    end

    subgraph Struct["Track 2: Structural Dynamics & Packaging FEA (Modal · FRF · Warpage)"]
        direction TB
        P3["Project 3: FCBGA Package Thermal-Mechanical Warpage FEA<br/>ANSYS APDL/WB + COMSOL · 50 W Operational Coupling<br/>Shih et al. (2023) Bare-Package Calibration"]
        P4["Project 4: Precision Equipment Cantilever Dynamics & Redesign<br/>SpaceClaim + ANSYS Mechanical · Bolt Pretension · Modal/FRF<br/>Repo: equip-cantilever-dynamics"]
        P5["Project 5: Thermoelastic Topology Optimisation<br/>Sequential Thermal-Elastic Adjoint · Projected Newton MMA<br/>Thesis Ch. 8 Study (Ooms et al. 2023)"]
        P3 -. "Shared thermal-deformation theme · independent models" .- P5
    end

    Root --> Cooling
    Root --> Struct
```

### Quick Navigation & Evidence Status

| Engineering Track | Project & Scope | Core Tools & Methods | Role & Evidence | Direct Links |
|---|---|---|---|---|
| **Track 1: Liquid Cooling** | **1. Forced-Convection TO & Full-Cost ML Audit** | MATLAB (FEM / adjoints / MMA), PyTorch, 2D Fluent check | Solver & Physics–ML cost audit (public code & 14 tests) | [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to) · [ML Pipeline](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md) · [Details](#1-forced-convection-topology-optimisation-and-full-cost-ml-audit) |
| **Track 1: Liquid Cooling** | **2. 3D Microchannel Cold-Plate CHT & Benchmarking** | ANSYS Fluent 2024 R1 (3D CHT, μ(T), 3-grid GCI) | 3D high-flux straight-channel CFD benchmarking (figures & local logs) | [Details](#2-3d-microchannel-cold-plate-cht-and-multi-case-benchmarking-ansys-fluent-2024-r1) |
| **Track 2: Structure & Packaging** | **3. FCBGA Package Thermal–Mechanical Warpage FEA** | ANSYS APDL / Workbench (batch) + COMSOL (manual) | Bare-package warpage calibration & operational coupling (figures & reports) | [Details](#3-fcbga-package-thermalmechanical-warpage-fea-literature-reproduction) |
| **Track 2: Structural Dynamics** | **4. Equipment Cantilever Dynamics & Detuning Redesign** | SpaceClaim + ANSYS Mechanical (friction contact, modal, FRF) | Multi-body static-modal-harmonic redesign loop (open-source scripts, CAD & FRFs) | [`equip-cantilever-dynamics`](https://github.com/Excalibursoran/equip-cantilever-dynamics) · [Details](#4-precision-equipment-cantilever-dynamics-and-detuning-redesign-spaceclaim--ansys-mechanical) |
| **Track 2: Structure & Packaging** | **5. Thermoelastic Topology Optimisation** | Sequential thermal–elastic adjoints, projected Newton MMA | Thesis Ch. 8 2D validation study (figures & metrics) | [Details](#5-thermoelastic-topology-optimisation) |

---

## Track 1: Liquid Cooling Side (Flow & Conjugate Heat Transfer)

### 1. Forced-Convection Topology Optimisation and Full-Cost ML Audit

> **Role & Attribution**: Flagship repository **[`Excalibursoran/thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)** (`v1.8.0-dev-backoff` thesis baseline; `v1.8.1-dev-review` code-review patch). Author-directed formulation, implementation, registered experiments, and analysis; early solver scaffolding used Codex prototypes and Claude assisted with code review and verification (documented in repo).

- **Coupled Thermofluid FEM & Exact Adjoints** ([`src/physics/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md), [`src/ns/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/ns), [`src/opt/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/opt)): MATLAB finite-element implementation for steady 2D Stokes–Brinkman + conserved convection–diffusion, exact discrete adjoint sensitivities, Navier–Stokes–Brinkman Newton/chord solver (verified up to $`Re_D = 15.7`$), and self-written MMA.
  - **Verification Panel**: Ported regression matches reference snapshots ($J$ rel. diff $\le 10^{-14}$; gradients, pressure drop, and state fields bitwise identical), second-order Taylor slopes $\approx 2.00$, `testThermalConsistency` bitwise parity across thermal operators (14/14 tests pass). Under a **2× straight-channel pressure-drop constraint**, crisp re-analysis reduces objective temperature rise by **28.3%** vs. a straight channel and **12.5%** vs. the best hand-drawn channel (2D ANSYS Fluent CHT check: -28.50% and -12.66%).
- **Physics–ML Hybrid Surrogates** ([`ml/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md), [`src/r3/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/r3)): In-process MATLAB–PyTorch inference bridge, conditional U-Net in-loop surrogate, NS InitCNN, and cross-condition layout prediction (R3 across 95 conditions: 64 train / 16 test / 15 slice) cutting median solves on the 16 test cases from **$223$** (cold start) to **$52.5$** (64-design non-ML database) and **$44$** (8-fold CNN warm start, 0.078% median gap on 13/16 cases after repair).
- **Full-Cost Break-Even Audit & 14-Test Suite** ([`src/loop/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md), [`src/tests/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/tests)): Quantifies break-even reuse count $`N^* = (C_{\text{data}} + C_{\text{train}}) / (\bar{C}_{\text{base}} - \bar{C}_{\text{ML}})`$. Shows why stale pressure-drop estimates induce MMA constraint-pricing failures inside the loop (0/48 in Experiment B, 0/12 vs. 12/12 full-order control in B′) and why R3 CNN breaks even against the non-ML database only after **$2{,}300\text{–}22{,}000$** queries.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/thermofluid_channels.png" width="100%" alt="Channel temperature and speed fields" /><br/>
      <sub>Channel temperature and speed fields</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/thermofluid_learning_cost.png" width="100%" alt="Layout prediction and break-even cost" /><br/>
      <sub>Layout prediction and break-even cost</sub>
    </td>
  </tr>
</table>

---

### 2. 3D Microchannel Cold-Plate CHT and Multi-Case Benchmarking (ANSYS Fluent 2024 R1)

Built a 3D conjugate heat transfer (CHT) model in ANSYS Fluent 2024 R1 for the straight rectangular copper microchannel unit cell of Qu & Mudawar (2002) (copper base, water channel, polycarbonate cover) using piecewise-linear temperature-dependent water viscosity $\mu(T)$, SIMPLE coupling, second-order pressure, and second-order upwind momentum/energy schemes across **6 operating points ($100/200\ \mathrm{W/cm^2}$, $Re = 226\text{–}1454$)**:

- **3-Grid Convergence ($Re = 890,\ 100\ \mathrm{W/cm^2}$, $`r_{32}=1.311,\ r_{21}=1.297`$)**: Structured orthogonal Hex8 meshes (111,780 / 252,000 / 550,095 cells) show strictly **monotone convergence** (production 252k-mesh values: $`\Delta p_{\mathrm{ch}}`$ $= 33.35\ \mathrm{kPa}$, $`\Delta T_{\mathrm{out}}`$ $= 10.68\ \mathrm{K}$, heated-bottom peak rise $50.55\ \mathrm{K}$, and TC4 rise $42.14\ \mathrm{K}$), with Celik (2008) **$`\mathrm{GCI}_{21}`$ $\le 0.62$%** ($\Delta p$: 0.62%, heated-bottom peak rise: 0.44%, TC4 rise: 0.52%). Energy imbalance is $\le 0.000014$% across all 6 cases, with outlet temperature rise matching hand-calculated enthalpy balance within $0.015\ \mathrm{K}$.
- **Multi-Case Benchmarking & Discrepancy Analysis** (digitized Fig. 4b & Fig. 7a/b):
  - **Thermocouple Criteria & Trends**: Against a $\le 10$% per-sensor criterion, $Re = 226$ ($42.05\ \mathrm{K}$ water rise) passes on all 4 sensors (**2.40% RMS**, max point error 3.99%). At higher $Re$ and heat flux, pass counts are 2/4 at $Re = 890$ (9.78% RMS), 3/4 at `q200_Re442` (9.78% RMS), and 0/4 at `Re = 1454 / 864 / 1220` (14.0%–15.7% RMS across the three 0/4 cases; point deviations across all partially/non-passing cases range from +2.9% to +19.7%). At $Re = 890$, Fluent lies within $\le 1.6\ \mathrm{K}$ of Qu & Mudawar's own numerical curve (both above experiments). Candidate discrepancy sources include viscosity treatment (mean-temperature constant vs. local $\mu(T)$ ), simplified underside 1.6 mm air slots, and digitization/thermocouple uncertainty ($\approx \pm 0.5^\circ\mathrm{C}$ combined).
  - **Pressure Drop & Minor-Loss Scaling**: At comparable $Re$ ($864$ vs. $890$), $200\ \mathrm{W/cm^2}$ yields lower channel $\Delta p$ ($25.30\ \mathrm{kPa}$) than $100\ \mathrm{W/cm^2}$ ($33.35\ \mathrm{kPa}$) due to lower $\mu(T)$. Within each heat-flux series, the offset between Qu & Mudawar's numerical total $\Delta P$ and Fluent channel $\Delta p$ rises with $Re$ ($+1.25 / +4.03 / +11.37\ \mathrm{kPa}$ at $100\ \mathrm{W/cm^2}$; $+3.63 / +4.64 / +8.40\ \mathrm{kPa}$ at $200\ \mathrm{W/cm^2}$). For $Re \ge 864$, this offset corresponds to $1.0\text{–}1.2$ channel dynamic heads, consistent in order of magnitude with plenum contraction/expansion minor losses (Eqs. 18–22), whereas low $Re$ cases ($Re = 226,\ 890$) show channel $\Delta p$ exceeding measured total $\Delta P$, reflecting viscosity-model differences and low $\Delta P$ measurement uncertainty.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/coldplate_fig7_all6.png" width="100%" alt="6-case cold-plate thermocouple validation" /><br/>
      <sub>6-case cold-plate thermocouple validation</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/coldplate_fig4_dp_vs_re.png" width="100%" alt="Channel pressure drop vs. Fig. 4b total pressure drop (a) and dynamic-head normalized loss ratio Keff (b)" /><br/>
      <sub>Channel pressure drop vs. Fig. 4b total pressure drop (a) and dynamic-head normalized loss ratio Keff (b)</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/coldplate_3d_midplane_outlet.png" width="100%" alt="3D slices: mid-channel T/|V| development and outlet |V|/T boundary layers (outlet scaled non-isotropically)" /><br/>
      <sub>3D slices: mid-channel T/|V| development and outlet |V|/T boundary layers (outlet scaled non-isotropically)</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/coldplate_100_vs_200_contours.png" width="100%" alt="100 W/cm² · Re 890 vs 200 W/cm² · Re 442 thermal field comparison" /><br/>
      <sub>100 W/cm² · Re 890 vs 200 W/cm² · Re 442 thermal field comparison</sub>
    </td>
  </tr>
</table>

---

## Track 2: Structural Dynamics & Packaging FEA (Modal · FRF · Warpage)

### 3. FCBGA Package Thermal–Mechanical Warpage FEA (Literature Reproduction)

Reproduced bare-package ball-array warpage from Shih et al. (2023) using ANSYS APDL / Workbench (batch) and COMSOL Multiphysics (manual), completing cross-solver verification, stress-free temperature calibration, and 50 W operational coupling:

- **Cross-solver verification**: COMSOL matches APDL to **5 significant figures** on maximum bottom warpage and corner point $(19.3,\ 19.3,\ 0)$; APDL vs. Workbench differs by -0.07%.
- **Calibration & sensitivity**: Calibrated effective stress-free temperature to $`T_{\text{eff}} = 81.0^\circ\text{C}`$ matching the $122\ \mu\text{m}$ shadow-moiré measurement (vs. COMSOL $286.9\ \mu\text{m}$ / APDL $286.7\ \mu\text{m}$ at nominal $150^\circ\text{C}$), with parametric sensitivity across substrate CTE (±10% $\Rightarrow 75.8\text{–}87.5^\circ\text{C}$).
- **Operational thermal–mechanical state (COMSOL)**: Under $50\ \text{W}$ chip heat dissipation and equivalent top convection, junction temperature reaches $54.16^\circ\text{C}$ and array warpage drops to $68.49\ \mu\text{m}$ (**−43.9%** vs. $122.02\ \mu\text{m}$ at room temperature).

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/fcbga_warpage_contours.png" width="100%" alt="FCBGA warpage contours" /><br/>
      <sub>FCBGA warpage contours</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/fcbga_calibration.png" width="100%" alt="FCBGA calibration and sensitivity" /><br/>
      <sub>FCBGA calibration and sensitivity</sub>
    </td>
  </tr>
</table>

---

### 4. Precision Equipment Cantilever Dynamics and Detuning Redesign (SpaceClaim + ANSYS Mechanical)

> **Open-Source Repo**: [`Excalibursoran/equip-cantilever-dynamics`](https://github.com/Excalibursoran/equip-cantilever-dynamics) (SpaceClaim `.scdoc` assemblies, Mechanical batch ACT scripts, FRF CSVs, and analytical verification code).

Built a multi-body static-modal-harmonic-redesign loop for a precision equipment cantilever support, modeling bolted joint compliance and evaluating stiffening-based resonance detuning:

- **Multi-Body Assembly & Boundary Conditions**: Parametric 9-body assembly built in SpaceClaim (Al 6061-T6 ribbed hollow box cantilever & payload block + structural steel pedestal + 6×M12 bolts; total assembly mass $27.12\ \mathrm{kg}$ for V1 vs. $30.00\ \mathrm{kg}$ for V2, $+10.6$% total mass, $+25.4$% cantilever volume). Configured `Static Structural → Pre-Stressed Modal → Mode Superposition Harmonic Response` in ANSYS Workbench with frictional contact ($\mu = 0.15$) on flange–pedestal and under-head bolt interfaces, `Bonded` contact on threaded shanks and payload block, `6 × 25 kN` bolt pretension (`Load → Lock`), $2{,}500\ \mathrm{N}$ tip static load, and $10\text{–}800\ \mathrm{Hz}$ quadrature rotating-unbalance sweep (linear small-deformation scaling around $`m_e r = 10^{-3}\ \mathrm{kg\cdot m}`$, damping $\zeta = 0.02$ vs. $0.05$). Modal and harmonic stages linearize contact at the pre-loaded static state.
- **Mesh Sensitivity & Analytical Checks (V1 Baseline)**: Across 15,854 / 37,234 / 83,791 quadratic tetrahedral (SOLID187) meshes, $`f_3`$ ($0.15$%) and harmonic peak $`|U_z|`$ ($\le 0.28$%) are converged, while medium-to-fine shifts are $1.30$% for $`f_1`$ ( $140.01 \to 138.21\ \mathrm{Hz}$ ) and $1.06$% for $`f_2`$ ( $190.87 \to 188.87\ \mathrm{Hz}$ ); static deformation ($13.5$%) and local beam stress ($13.3$%) remain sensitive to bolted contact discretization. Comparing Rayleigh cantilever point estimates (effective length $0.565\text{–}0.587\ \mathrm{m}$: $182.5\text{–}193.3\ \mathrm{Hz}$, tip deflection $0.322\ \mathrm{mm}$) against bolted FEM ($138.21\ \mathrm{Hz}$, tip `Tip_Uz` $0.790\ \mathrm{mm}$, global max $0.8469\ \mathrm{mm}$; cutout nominal stress $4.26\ \mathrm{MPa}$ vs. FEM peak $32.13\ \mathrm{MPa}$) attributes the extra compliance to bolted flange flexibility and the distal cutout. Half-power (-3 dB) extraction on normalized compliance ($`|U|/(m_e r \omega^2)`$, V1 medium mesh) recovers $`\zeta_{\mathrm{est}} = 0.0206 / 0.0509`$ against $0.02 / 0.05$ inputs ($2.50\times$ peak ratio), confirming post-processing consistency.
- **V1 → V2 Detuning Redesign**: Thickening arm walls ($8 \to 11\ \mathrm{mm}$), increasing internal bulkheads ($1 \to 2$), enlarging triangular root gussets ($75 \to 175\ \mathrm{mm}$ long, $28 \to 50\ \mathrm{mm}$ tall, $8 \to 12\ \mathrm{mm}$ thick), and adding side gussets raises fine-mesh $`f_1`$ to $166.52\ \mathrm{Hz}$ (**+20.5%**), $`f_2`$ to $235.95\ \mathrm{Hz}$ (**+24.9%**), and $`f_3`$ to $697.49\ \mathrm{Hz}$ (**+16.5%**), while reducing fine-mesh static max total deformation from $0.8469$ to $0.6011\ \mathrm{mm}$ (**-29.0%**; tip `Tip_Uz` $0.790 \to 0.578\ \mathrm{mm}$, **-26.9%**; medium-mesh static reduction is $10.5$%). For operation near V1's critical frequencies ($138.2\ \mathrm{Hz}$ and $598.6\ \mathrm{Hz}$), detuning reduces tip dynamic $`|U_z|`$ by **90.5%** ($4.869 \to 0.460\ \mathrm{mm}$) and **87.1%** ($10.408 \to 1.346\ \mathrm{mm}$), while V2's own 1st and 3rd resonant peaks shift to $4.636\ \mathrm{mm}$ (-4.8%) and $9.489\ \mathrm{mm}$ (-8.8%). Contact-zone global stress diverges with refinement ($2.16\ \mathrm{GPa}$ singularity on V2 fine), and sharp-corner stress concentration occurs at the V2 gusset-tip/flange junction (beam-region static peak rises from V1's $32.13\ \mathrm{MPa}$ to V2's $204.89 \to 226.97\ \mathrm{MPa}$), defining filleting and local submodeling as the next design step.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/equip_2a1_convergence_modal.png" width="100%" alt="3-mesh convergence and V1 vs V2 modal shift" /><br/>
      <sub>3-mesh convergence and V1 vs V2 modal shift</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/equip_2a1_frf_v1_vs_v2.png" width="100%" alt="V1 vs V2 harmonic FRF and detuning comparison" /><br/>
      <sub>V1 vs V2 harmonic FRF and detuning comparison</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <img src="assets/equip_2a1_3d_panel.png" width="68%" alt="V1/V2 Mode-1 shapes (a/b) and cantilever beam-region static equivalent stress (c/d)" /><br/>
      <sub>V1/V2 Mode-1 shapes (a/b) and cantilever beam-region static equivalent stress (c/d) (Z denotes gravity/load axis; mode shapes are mass-normalized; c/d zoom on the arm outside bolt contact singularities)</sub>
    </td>
  </tr>
</table>

---

### 5. Thermoelastic Topology Optimisation

Companion 2D validation study for Thesis Ch. 8 (reproducing Ooms et al., 2023), deriving sequential thermal–elastic adjoint sensitivities to suppress thermal-gradient-induced deformation:

- Same-design reproduction matches Ooms et al. (2023) displacements/compliance to $\sim 10^{-10}$ (analytic sensitivities verified to $\sim 10^{-8}$) under a compliance limit $\le 1.10\times$ mechanical baseline (1.05× in Case C2).
- Reduces filtered squared-displacement objective by **28.3%** (**19.0%** after crisp thresholding; **15.3%** RMS displacement reduction), while switching the MMA dual subproblem to projected Newton cuts full 80×40 (60-step) wall-clock time by **~4.8–5.0×**.

<p align="center">
  <img src="assets/thermoelastic_topology_fields.png" width="76%" alt="Thermoelastic topology design, thermal/displacement fields, and MMA convergence" /><br/>
  <sub>Thermoelastic topology design, thermal/displacement fields, and MMA convergence</sub>
</p>

---

## Technical Stack & Engineering Background

- **Simulation & CAD**: ANSYS (Fluent / Mechanical / APDL / Workbench / SpaceClaim), COMSOL Multiphysics, MATLAB (FEM & discrete adjoints), SolidWorks / Siemens NX / AutoCAD
- **Computing & Automation**: Python (PyTorch, NumPy, SciPy, Matplotlib, headless Fluent/WB batch pipelines), Git / Linux workflows
- **Field & Facilities Experience**: 2 years as FE Etch Equipment Engineer at SMIC Shenzhen (Mattson A2 / LAM / KLA installation & acceptance, chiller/cooling-loop overhaul and improvement, vacuum/RF/MFC troubleshooting, SPC/DOE root-cause closure)
