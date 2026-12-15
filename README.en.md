# Yu Rong · Thermofluid CFD · Packaging FEA · Topology Optimisation

> M.Eng Mechanical Engineering (Computational Mechanics), The University of Sydney (Dec 2026) | Etch Equipment Engineer, SMIC Shenzhen, 2 years (2022.08–2024.07)  
> Focus: liquid cooling & thermal CFD · package thermo-mechanical simulation · semiconductor / precision equipment R&D  
> [中文](README.md) · Flagship repo [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)

## Projects at a glance

| # | Project | Tools | Key results |
|---|---|---|---|
| 1 | [2D thermofluid topology optimisation & ML cost audit](#1-forced-convection-topology-optimisation-and-full-cost-ml-audit) | MATLAB FEM / discrete adjoint · PyTorch | Objective temperature rise −28.3% (Fluent check −28.50%); warm start cuts solves 223 → 44 |
| 2 | [3D microchannel cold-plate CHT benchmark](#2-3d-microchannel-cold-plate-cht-benchmark) | ANSYS Fluent 2024 R1 | GCI ≤ 0.62%; 6-case literature benchmark, Re 226 RMS 2.40% |
| 3 | [FCBGA warpage reproduction & cold-plate coupling](#3-fcbga-warpage-reproduction-and-cold-plate-coupling) | APDL · Workbench · COMSOL · Fluent → MAPDL | 5-sig-fig solver parity; T<sub>eff</sub> = 81.0 °C; warpage −36.3% at equal flow |
| 4 | [Thermoelastic topology optimisation](#4-thermoelastic-topology-optimisation) | MATLAB sequential adjoint · MMA | Ooms (2023) matched to 10<sup>−10</sup>; thermal deformation −28.3% |

Project 1's topology channel I1 is tested in 3D inside Project 3's cold-plate–package model; Projects 2 and 4 are modelled independently.

---

## 1. Forced-Convection Topology Optimisation and Full-Cost ML Audit

Repo: [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to). I led the formulation, implementation, registered experiments and analysis; early solver scaffolding used Codex prototypes, and Claude assisted with code review and documentation (see the repo).

- **Solver**: MATLAB 2D Stokes–Brinkman flow + convection–diffusion FEM, full discrete adjoint, Navier–Stokes Newton solver (verified to Re<sub>D</sub> = 15.7), self-written MMA; Taylor slopes ≈ 2.00, 14/14 tests pass.
- **Optimisation**: Under a 2× straight-channel pressure-drop limit, objective temperature rise is **28.3%** below a straight channel and **12.5%** below the best hand-drawn channel (2D Fluent check: −28.50% / −12.66%).
- **Physics–ML**: Cross-condition layout prediction over 95 cases cuts median test solves from **223** (cold start) to **52.5** (non-ML database) and **44** (CNN warm start).
- **Cost audit**: In-loop surrogates destabilise MMA through drifting pressure-drop estimates (0/48 converged); the out-of-loop CNN needs **2,300–22,000** new queries to repay its data and training cost.

![Channel temperature and speed fields](assets/thermofluid_channels.png)

![Layout prediction and break-even cost](assets/thermofluid_learning_cost.png)

---

## 2. 3D Microchannel Cold-Plate CHT Benchmark

Reproduces the Qu & Mudawar (2002) copper microchannel cell with 3D conjugate heat transfer in ANSYS Fluent and local viscosity μ(T), over 6 cases (100 / 200 W/cm², Re 226–1454).

![Cold-plate unit-cell model: streamwise section and unit-cell cross-section](assets/coldplate_model_schematic.png)

- **Grid convergence** (Re 890, 100 W/cm²): Three Hex8 grids (112k / 252k / 550k) converge monotonically, GCI<sub>21</sub> ≤ **0.62%**; energy imbalance ≤ 0.000014%.
- **Thermocouples**: At Re 226 all four sensors fall within ±10% (RMS **2.40%**); at higher flow RMS grows to 9.8%–15.7%. At Re 890 Fluent is within 1.6 K of the authors' numerical curve, and both sit above the experiment.
- **Pressure drop**: The gap between the paper's total and the channel pressure drop grows with Re, reaching 1.0–1.2 dynamic heads at high Re, consistent with inlet/outlet minor losses.
- **Viscosity sensitivity** (100 W/cm², Re 890 / 1454): Both constant-viscosity bounds raise sensor temperatures by 0.3–1.4 K, further from the experiment, so viscosity modelling is not the main cause of the over-prediction.

![6-case thermocouple validation](assets/coldplate_fig7_all6.png)

![Channel pressure drop vs. the paper's total pressure drop](assets/coldplate_fig4_dp_vs_re.png)

![Mid-channel temperature/velocity development and outlet boundary-layer slices (non-isotropic axes)](assets/coldplate_3d_midplane_outlet.png)

![Viscosity sensitivity: sensor rise and channel pressure drop](assets/coldplate_viscosity_closure.png)

---

## 3. FCBGA Warpage Reproduction and Cold-Plate Coupling

**Literature reproduction** (Shih et al. 2023, bare-package ball-array warpage):

- **Cross-solver check**: COMSOL and APDL warpage agree to 5 significant figures; APDL vs. Workbench differs by −0.07%.
- **Calibration**: Matching the measured 122 μm gives an effective stress-free temperature **T<sub>eff</sub> = 81.0 °C** (the nominal 150 °C predicts about 287 μm); ±10% substrate CTE maps to 75.8–87.5 °C.
- **Operating state** (COMSOL, 50 W): junction 54.16 °C, warpage down to 68.49 μm (−43.9% vs. room temperature).

**Cold-plate coupling** (ANSYS Fluent + MAPDL): Project 1's channel I1, smoothed, is placed in a copper cold plate and compared with a straight channel S1.

- **Model**: Half-symmetric FCBGA (50 W) + 50 μm TIM + copper plate; steady laminar Fluent CHT with 30 °C inlet water; package temperatures mapped node by node into MAPDL SOLID186 for warpage. Energy imbalance ≤ 0.0082% over 13 cases; mesh refinement shifts junction temperature by 1.1 K and warpage by about 5%.
- **Same flow (0.3 L/min)**: I1 runs 5.6 K cooler, warpage magnitude falls **36.3%** (−22.6 vs. −35.5 μm), die maximum principal stress drops from 24.4 to 16.5 MPa.
- **Equal pumping power**: I1 costs 2.0–3.2× the pressure drop; at equal pumping power the straight channel runs about **4.4 K** cooler (uniform inlet), as the pressure-drop penalty outweighs the topology channel's heat-transfer gain in a 3D copper plate.
- **Scope**: Conclusions use cases at ≥ 0.3 L/min (at lower flow the water-side wall exceeds 100 °C). S1 / I1 comparisons use the uniform inlet; the inlet matters, since S1 runs 11.3 K hotter with a fully developed inlet. Against an earlier COMSOL model (S1, 0.3 L/min, fully developed inlet), junction temperature differs by 3.6 K and warpage by about 14%.

![FCBGA warpage contours](assets/fcbga_warpage_contours.png)

![Cold-plate–package model: 3D half model, channel designs and one-way coupling](assets/h3_model_schematic.png)

![Junction temperature, pressure drop, equal-pumping-power thermal resistance and water-wall temperature](assets/h3_thermofluid_pareto.png)

![Operating warpage, die principal stress and bottom displacement maps](assets/h3_warpage_coupling.png)

---

## 4. Thermoelastic Topology Optimisation

Thesis Ch. 8 2D validation study (reproducing Ooms et al. 2023): sequential thermal–elastic adjoint sensitivities to suppress deformation from temperature gradients.

- Displacements / compliance match the reference to about 10<sup>−10</sup>; compliance limited to 1.10× the mechanical baseline.
- Squared-displacement objective down **28.3%** (19.0% after thresholding; RMS thermal displacement −15.3%); a projected-Newton MMA dual solver runs **4.8–5.0×** faster.

![Thermoelastic topology design, thermal/displacement fields and MMA convergence](assets/thermoelastic_topology_fields.png)

---

## Skills

- **Simulation**: ANSYS (Fluent / Mechanical / APDL / Workbench / SpaceClaim), COMSOL, MATLAB; CAD: SolidWorks / NX / AutoCAD
- **Programming**: Python (PyTorch, NumPy, SciPy, Matplotlib, Fluent / Workbench batch automation), Git / Linux
- **Field**: 2 years of etch equipment at SMIC (Mattson / LAM / KLA installation and acceptance, chiller and cooling-loop maintenance, vacuum / RF / MFC troubleshooting, SPC / DOE root-cause analysis)
