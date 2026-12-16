# Yu Rong · Thermofluid CFD · Packaging FEA · Topology Optimisation

> M.Eng Mechanical Engineering (Computational Mechanics), The University of Sydney (Dec 2026) | Etch Equipment Engineer, SMIC Shenzhen, 2 years (2022.08–2024.07)  
> Focus: liquid cooling & thermal CFD · package thermo-mechanical simulation · semiconductor / precision equipment R&D  
> [中文](README.md) · Flagship repo [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)

## Projects at a glance

| # | Project | Tools | Key results |
|---|---|---|---|
| 1 | [2D thermofluid topology optimisation & ML cost audit](#1-forced-convection-topology-optimisation-and-full-cost-ml-audit) | MATLAB FEM / discrete adjoint · PyTorch | Objective temperature rise −28.3% (Fluent check −28.50%); warm start cuts solves 223 → 44 |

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

## Skills

- **Simulation**: ANSYS (Fluent / Mechanical / APDL / Workbench / SpaceClaim | 3D CHT, RSM optimisation, frozen-flow transient), COMSOL, MATLAB; CAD: SolidWorks / NX / AutoCAD
- **Programming**: Python (PyTorch, NumPy, SciPy, Matplotlib, Fluent / Workbench batch automation), Git / Linux
- **Field**: 2 years of etch equipment at SMIC (Mattson / LAM / KLA installation and acceptance, chiller and cooling-loop maintenance, vacuum / RF / MFC troubleshooting, SPC / DOE root-cause analysis)
