# Yu Rong · Thermofluid CFD · Packaging FEA · Topology Optimisation · Physics–ML Portfolio

> M.Eng in Mechanical Engineering (Computational Mechanics), The University of Sydney (Dec 2026)  
> 2 Years Semiconductor Etch Equipment Engineer, SMIC Shenzhen (2022.08–2024.07)  
> Focus Areas: **CAE Structural Dynamics & Thermo-Structural FEA · Liquid Cooling & Thermofluid CFD · Semiconductor / Precision Equipment R&D**  
> [中文主页 (Chinese Overview)](README.md) · [Thermofluid Repo `thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)

---

## Highlights & Portfolio Architecture

- **Custom Solver & Physics–ML Audit**: Built a 2D thermofluid FEM and exact discrete adjoint solver in MATLAB (2D Fluent check: **-28.50%** objective temperature rise) with a full-cost break-even audit of PyTorch surrogates ([`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)).
- **3D Cold-Plate CFD & Benchmarking**: Completed 3-grid convergence (**GCI ≤ 0.62%**), 6-case literature benchmarking, and 3D thermal/velocity slice diagnostics in ANSYS Fluent 2024 R1 for a copper microchannel cold plate.
- **Package Thermal–Mechanical FEA**: Reproduced FCBGA bare-package warpage across APDL, Workbench, and COMSOL (5-sig-fig agreement), calibrated effective stress-free temperature to **81.0 °C**, and analyzed 50 W operational coupling.

This portfolio centers on **electronics thermal management, package thermal–mechanical reliability, and thermo-structural optimization**, organized into two independent engineering tracks:

<table>
  <tr>
    <th width="50%" align="left">Track 1: Liquid Cooling Side (Flow · CHT · Physics–ML)</th>
    <th width="50%" align="left">Track 2: Packaging FEA & Thermoelastic TO (Warpage · Thermal Deformation)</th>
  </tr>
  <tr>
    <td valign="top">
      <p><b>1. <a href="#1-forced-convection-topology-optimisation-and-full-cost-ml-audit">Forced-Convection TO & Full-Cost ML Audit</a></b><br/>
      <code>MATLAB FEM/Adjoint</code> · <code>PyTorch</code> · <code>2D Fluent</code><br/>
      Fluent check <b>-28.50%</b> · R3 warm start 223→44 solves · 14/14 tests<br/>
      Repo: <a href="https://github.com/Excalibursoran/thermofluid-forced-to">thermofluid-forced-to</a> · <a href="https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md">ML Pipeline</a> · <a href="#1-forced-convection-topology-optimisation-and-full-cost-ml-audit">Details</a></p>
      <p><b>2. <a href="#2-3d-microchannel-cold-plate-cht-and-multi-case-benchmarking-ansys-fluent-2024-r1">3D Microchannel Cold-Plate CHT & Benchmarking</a></b><br/>
      <code>ANSYS Fluent 2024 R1</code> · <code>μ(T)</code> · <code>3-Grid GCI</code><br/>
      GCI<sub>21</sub> ≤ 0.62% · 6 operating points · Re 226 RMS 2.40% · <a href="#2-3d-microchannel-cold-plate-cht-and-multi-case-benchmarking-ansys-fluent-2024-r1">Details</a></p>
      <sub><i>Scope boundary: Projects 1 and 2 share the liquid-cooling domain but use independent models (Project 2 does not test Project 1 layouts).</i></sub>
    </td>
    <td valign="top">
      <p><b>3. <a href="#3-fcbga-package-thermalmechanical-warpage-fea-literature-reproduction">FCBGA Package Thermal–Mechanical Warpage FEA</a></b><br/>
      <code>ANSYS APDL/WB</code> · <code>COMSOL</code> · <code>50 W Operational Coupling</code><br/>
      5-sig-fig solver parity · T<sub>eff</sub> = 81.0 °C · warpage -43.9% · <a href="#3-fcbga-package-thermalmechanical-warpage-fea-literature-reproduction">Details</a></p>
      <p><b>4. <a href="#4-thermoelastic-topology-optimisation">Thermoelastic Topology Optimisation (Thesis Ch. 8)</a></b><br/>
      <code>MATLAB Sequential Adjoint</code> · <code>Projected Newton MMA</code><br/>
      Ooms (2023) match to 10<sup>-10</sup> · D<sub>th</sub> <b>-28.3%</b> · MMA 4.8–5.0× faster · <a href="#4-thermoelastic-topology-optimisation">Details</a></p>
      <sub><i>Scope boundary: Track 2 projects target distinct length scales and loading regimes with independent models.</i></sub>
    </td>
  </tr>
</table>

---

## Track 1: Liquid Cooling Side (Flow & Conjugate Heat Transfer)

### 1. Forced-Convection Topology Optimisation and Full-Cost ML Audit

> **Role & Attribution**: Flagship repository **[`Excalibursoran/thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)** (`v1.8.0-dev-backoff` thesis baseline; `v1.8.1-dev-review` code-review patch). Author-directed formulation, implementation, registered experiments, and analysis; early solver scaffolding used Codex prototypes and Claude assisted with code review and verification (documented in repo).

- **Coupled Thermofluid FEM & Exact Adjoints** ([`src/physics/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md), [`src/ns/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/ns), [`src/opt/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/opt)): MATLAB finite-element implementation for steady 2D Stokes–Brinkman + conserved convection–diffusion, exact discrete adjoint sensitivities, Navier–Stokes–Brinkman Newton/chord solver (verified up to $`Re_D = 15.7`$), and self-written MMA.
  - **Verification Panel**: Ported regression matches reference snapshots ($J$ rel. diff $\le 10^{-14}$; gradients, pressure drop, and state fields bitwise identical), second-order Taylor slopes $\approx 2.00$, `testThermalConsistency` bitwise parity across thermal operators (14/14 tests pass). Under a **2× straight-channel pressure-drop constraint**, crisp re-analysis reduces objective temperature rise by **28.3%** vs. a straight channel and **12.5%** vs. the best hand-drawn channel (2D ANSYS Fluent CHT check: -28.50% and -12.66%).
- **Physics–ML Hybrid Surrogates** ([`ml/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md), [`src/r3/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/r3)): In-process MATLAB–PyTorch inference bridge, conditional U-Net in-loop surrogate, NS InitCNN, and cross-condition layout prediction (R3 across 95 conditions: 64 train / 16 test / 15 slice) cutting median solves on the 16 test cases from **$223$** (cold start) to **$52.5$** (64-design non-ML database) and **$44$** (8-fold CNN warm start, 0.078% median gap on 13/16 cases after repair).
- **Full-Cost Break-Even Audit & 14-Test Suite** ([`src/loop/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md), [`src/tests/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/tests)): Quantifies break-even reuse count $`N^* = (C_{\text{data}} + C_{\text{train}}) / (\bar{C}_{\text{base}} - \bar{C}_{\text{ML}})`$. Shows why stale pressure-drop estimates induce MMA constraint-pricing failures inside the loop (0/48 in Experiment B, 0/12 vs. 12/12 full-order control in B′) and why R3 CNN breaks even against the non-ML database only after **$2{,}300\text{–}22{,}000$** queries.

![Channel temperature and speed fields](assets/thermofluid_channels.png)

![Layout prediction and break-even cost](assets/thermofluid_learning_cost.png)

---

### 2. 3D Microchannel Cold-Plate CHT and Multi-Case Benchmarking (ANSYS Fluent 2024 R1)

Built a 3D conjugate heat transfer (CHT) model in ANSYS Fluent 2024 R1 for the straight rectangular copper microchannel unit cell of Qu & Mudawar (2002) (copper base, water channel, polycarbonate cover) using piecewise-linear temperature-dependent water viscosity $\mu(T)$, SIMPLE coupling, second-order pressure, and second-order upwind momentum/energy schemes across **6 operating points ($100/200\ \mathrm{W/cm^2}$, $Re = 226\text{–}1454$)**:

- **3-Grid Convergence ($Re = 890,\ 100\ \mathrm{W/cm^2}$, $`r_{32}=1.311,\ r_{21}=1.297`$)**: Structured orthogonal Hex8 meshes (111,780 / 252,000 / 550,095 cells) show strictly **monotone convergence** (production 252k-mesh values: $`\Delta p_{\mathrm{ch}}`$ $= 33.35\ \mathrm{kPa}$, $`\Delta T_{\mathrm{out}}`$ $= 10.68\ \mathrm{K}$, heated-bottom peak rise $50.55\ \mathrm{K}$, and TC4 rise $42.14\ \mathrm{K}$), with Celik (2008) **$`\mathrm{GCI}_{21}`$ $\le 0.62$%** ($\Delta p$: 0.62%, heated-bottom peak rise: 0.44%, TC4 rise: 0.52%). Energy imbalance is $\le 0.000014$% across all 6 cases, with outlet temperature rise matching hand-calculated enthalpy balance within $0.015\ \mathrm{K}$.
- **Multi-Case Benchmarking & Discrepancy Analysis** (digitized Fig. 4b & Fig. 7a/b):
  - **Thermocouple Criteria & Trends**: Against a $\le 10$% per-sensor criterion, $Re = 226$ ($42.05\ \mathrm{K}$ water rise) passes on all 4 sensors (**2.40% RMS**, max point error 3.99%). At higher $Re$ and heat flux, pass counts are 2/4 at $Re = 890$ (9.78% RMS), 3/4 at `q200_Re442` (9.78% RMS), and 0/4 at `Re = 1454 / 864 / 1220` (14.0%–15.7% RMS across the three 0/4 cases; point deviations across all partially/non-passing cases range from +2.9% to +19.7%). At $Re = 890$, Fluent lies within $\le 1.6\ \mathrm{K}$ of Qu & Mudawar's own numerical curve (both above experiments). Candidate discrepancy sources include viscosity treatment (mean-temperature constant vs. local $\mu(T)$ ), simplified underside 1.6 mm air slots, and digitization/thermocouple uncertainty ($\approx \pm 0.5^\circ\mathrm{C}$ combined).
  - **Pressure Drop & Minor-Loss Scaling**: At comparable $Re$ ($864$ vs. $890$), $200\ \mathrm{W/cm^2}$ yields lower channel $\Delta p$ ($25.30\ \mathrm{kPa}$) than $100\ \mathrm{W/cm^2}$ ($33.35\ \mathrm{kPa}$) due to lower $\mu(T)$. Within each heat-flux series, the offset between Qu & Mudawar's numerical total $\Delta P$ and Fluent channel $\Delta p$ rises with $Re$ ($+1.25 / +4.03 / +11.37\ \mathrm{kPa}$ at $100\ \mathrm{W/cm^2}$; $+3.63 / +4.64 / +8.40\ \mathrm{kPa}$ at $200\ \mathrm{W/cm^2}$). For $Re \ge 864$, this offset corresponds to $1.0\text{–}1.2$ channel dynamic heads, consistent in order of magnitude with plenum contraction/expansion minor losses (Eqs. 18–22), whereas low $Re$ cases ($Re = 226,\ 890$) show channel $\Delta p$ exceeding measured total $\Delta P$, reflecting viscosity-model differences and low $\Delta P$ measurement uncertainty.

![6-case cold-plate thermocouple validation](assets/coldplate_fig7_all6.png)

![Channel pressure drop vs. Fig. 4b total pressure drop (a) and dynamic-head normalized loss ratio Keff (b)](assets/coldplate_fig4_dp_vs_re.png)

![3D slices: mid-channel T/|V| development (a/b) and outlet |V|/T boundary layers (c/d) (non-isotropic coordinates; channel section 231×713 μm)](assets/coldplate_3d_midplane_outlet.png)

![100 W/cm² · Re 890 vs 200 W/cm² · Re 442 thermal field comparison](assets/coldplate_100_vs_200_contours.png)

---

## Track 2: Packaging FEA & Thermoelastic TO (Warpage · Thermal Deformation)

### 3. FCBGA Package Thermal–Mechanical Warpage FEA (Literature Reproduction)

Reproduced bare-package ball-array warpage from Shih et al. (2023) using ANSYS APDL / Workbench (batch) and COMSOL Multiphysics (manual), completing cross-solver verification, stress-free temperature calibration, and 50 W operational coupling:

- **Cross-solver verification**: COMSOL matches APDL to **5 significant figures** on maximum bottom warpage and corner point $(19.3,\ 19.3,\ 0)$; APDL vs. Workbench differs by -0.07%.
- **Calibration & sensitivity**: Calibrated effective stress-free temperature to $`T_{\text{eff}} = 81.0^\circ\text{C}`$ matching the $122\ \mu\text{m}$ shadow-moiré measurement (vs. COMSOL $286.9\ \mu\text{m}$ / APDL $286.7\ \mu\text{m}$ at nominal $150^\circ\text{C}$), with parametric sensitivity across substrate CTE (±10% $\Rightarrow 75.8\text{–}87.5^\circ\text{C}$).
- **Operational thermal–mechanical state (COMSOL)**: Under $50\ \text{W}$ chip heat dissipation and equivalent top convection, junction temperature reaches $54.16^\circ\text{C}$ and array warpage drops to $68.49\ \mu\text{m}$ (**−43.9%** vs. $122.02\ \mu\text{m}$ at room temperature).

![FCBGA warpage contours](assets/fcbga_warpage_contours.png)

![FCBGA calibration and sensitivity](assets/fcbga_calibration.png)

---

### 4. Thermoelastic Topology Optimisation

Companion 2D validation study for Thesis Ch. 8 (reproducing Ooms et al., 2023), deriving sequential thermal–elastic adjoint sensitivities to suppress thermal-gradient-induced deformation:

- Same-design reproduction matches Ooms et al. (2023) displacements/compliance to $\sim 10^{-10}$ (analytic sensitivities verified to $\sim 10^{-8}$) under a compliance limit $\le 1.10\times$ mechanical baseline (1.05× in Case C2).
- Reduces filtered squared-displacement objective by **28.3%** (**19.0%** after crisp thresholding; **15.3%** RMS displacement reduction), while switching the MMA dual subproblem to projected Newton cuts full 80×40 (60-step) wall-clock time by **~4.8–5.0×**.

![Thermoelastic topology design, thermal/displacement fields, and MMA convergence](assets/thermoelastic_topology_fields.png)

---

## Technical Stack & Engineering Background

- **Simulation & CAD**: ANSYS (Fluent / Mechanical / APDL / Workbench / SpaceClaim), COMSOL Multiphysics, MATLAB (FEM & discrete adjoints), SolidWorks / Siemens NX / AutoCAD
- **Computing & Automation**: Python (PyTorch, NumPy, SciPy, Matplotlib, headless Fluent/WB batch pipelines), Git / Linux workflows
- **Field & Facilities Experience**: 2 years as FE Etch Equipment Engineer at SMIC Shenzhen (Mattson A2 / LAM / KLA installation & acceptance, chiller/cooling-loop overhaul and improvement, vacuum/RF/MFC troubleshooting, SPC/DOE root-cause closure)
