# Yu Rong · 热流体 CFD · 封装热–力 FEA · 拓扑优化

> 悉尼大学 机械工程（计算力学）硕士（2026.12）｜中芯国际（深圳）刻蚀设备工程师 2 年（2022.08–2024.07）  
> 方向：液冷与热管理 CFD · 封装热–力耦合仿真 · 半导体 / 精密设备研发  
> [English](README.en.md) · 旗舰仓库 [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)（[中文导读](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/README.zh-CN.md)）

## 项目一览

| # | 项目 | 工具 | 关键结果 |
|---|---|---|---|
| 1 | [二维流热耦合拓扑优化与 ML 成本审计](#一流热耦合拓扑优化与全成本评估) | MATLAB 有限元 / 离散伴随 · PyTorch | 目标温升 −28.3%（Fluent 复核 −28.50%）；热启动求解次数 223 → 44 |

---

## 一、流热耦合拓扑优化与全成本评估

仓库：[`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)。本人负责建模、实现、预注册实验与分析；早期求解器脚手架参考过 Codex 原型，Claude 协助代码审查与文档校核（详见仓库说明）。

- **求解器**：MATLAB 二维 Stokes–Brinkman 流动 + 对流扩散有限元、全链离散伴随、Navier–Stokes 牛顿求解器（验证至 Re<sub>D</sub> = 15.7）、自写 MMA；泰勒梯度斜率 ≈ 2.00，14/14 自动化测试通过。
- **优化结果**：在 2 倍直通道压降约束下，目标温升比直通道低 **28.3%**、比最佳手绘通道低 **12.5%**（Fluent 二维复核 −28.50% / −12.66%）。
- **Physics–ML**：95 工况跨条件布局预测，测试集中位求解次数从冷启动 **223** 降到非 ML 数据库 **52.5**、CNN 热启动 **44**。
- **成本审计**：闭环代理因压降估计漂移导致 MMA 失稳（0/48 收敛）；循环外 CNN 要 **2,300–22,000** 次新工况才能抵回数据与训练成本。

![流道温度场与流速对比](assets/thermofluid_channels.png)

![布局预测与全成本回本曲线](assets/thermofluid_learning_cost.png)

---

## 技能

- **仿真**：ANSYS（Fluent / Mechanical / APDL / Workbench / SpaceClaim｜3D CHT、RSM 参数优化、冻结流场瞬态）、COMSOL、MATLAB；CAD：SolidWorks / NX / AutoCAD
- **编程**：Python（PyTorch、NumPy、SciPy、Matplotlib、Fluent / Workbench 批处理）、Git / Linux
- **现场**：中芯国际刻蚀设备 2 年（Mattson / LAM / KLA 装机验收、Chiller 与冷却水路检修、真空 / RF / MFC 维护、SPC / DOE 根因分析）
