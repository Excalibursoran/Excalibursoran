# Yu Rong · 热流体 CFD · 封装热–力 FEA · 拓扑优化

> 悉尼大学 机械工程（计算力学）硕士（2026.12）｜中芯国际（深圳）刻蚀设备工程师 2 年（2022.08–2024.07）  
> 方向：液冷与热管理 CFD · 封装热–力耦合仿真 · 半导体 / 精密设备研发  
> [English](README.en.md) · 旗舰仓库 [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)（[中文导读](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/README.zh-CN.md)）

## 项目一览

| # | 项目 | 工具 | 关键结果 |
|---|---|---|---|
| 1 | [二维流热耦合拓扑优化与 ML 成本审计](#一流热耦合拓扑优化与全成本评估) | MATLAB 有限元 / 离散伴随 · PyTorch | 目标温升 −28.3%（Fluent 复核 −28.50%）；热启动求解次数 223 → 44 |
| 2 | [微通道冷板三维 CHT 对标、参数优化与瞬态](#二微通道冷板三维共轭传热对标与工程单元优化) | ANSYS Fluent 2024 R1 | A1：GCI ≤ 0.62%，Re 226 RMS 2.40%；A3/A4：RSM 复算误差 ≤ 1.24%、降热阻 12.93%，瞬态 τ<sub>63</sub> = 0.1428 s |
| 3 | [FCBGA 封装翘曲复现与冷板耦合](#三fcbga-封装翘曲复现与冷板耦合) | APDL · Workbench · COMSOL · Fluent → MAPDL | 多求解器 5 位有效数字一致；T<sub>eff</sub> = 81.0 °C；同流量翘曲 −36.3% |

项目 1 的拓扑流道 I1 在项目 3 的冷板–封装模型中做了三维检验；项目 2 独立建模。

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

## 二、微通道冷板三维共轭传热对标与工程单元优化

**文献基准对标（Qu & Mudawar 2002，A1）**

复现 Qu & Mudawar（2002）铜微通道冷板单元，ANSYS Fluent 三维共轭传热、局部黏度 μ(T)，覆盖 6 个工况（100 / 200 W/cm²，Re 226–1454）。

![冷板单元建模示意：沿流向剖面与单元横截面](assets/coldplate_model_schematic.png)

- **网格收敛**（Re 890，100 W/cm²）：三套 Hex8 网格（11.2 / 25.2 / 55.0 万）单调收敛，GCI<sub>21</sub> ≤ **0.62%**；能量不平衡 ≤ 0.000014%。
- **测温对标**：Re 226 四个测点全部在 ±10% 内（RMS **2.40%**）；流速升高后 RMS 增至 9.8%–15.7%。Re 890 下与原文数值解相差 ≤ 1.6 K，两者都高于实验。
- **压降**：原文总压降与通道压降之差随 Re 增大，高 Re 下约为 1.0–1.2 倍动压头，与进出口局部损失量级一致。
- **黏度敏感性**（100 W/cm²，Re 890 / 1454）：两种定值黏度都使测点升温 0.3–1.4 K、进一步偏离实验值，黏度模型不是高估实验的主因。

![冷板全 6 工况热电偶线温度对比](assets/coldplate_fig7_all6.png)

![通道压降与原文总压降对比](assets/coldplate_fig4_dp_vs_re.png)

![中截面温度/速度发展与出口边界层切片（非等比例坐标）](assets/coldplate_3d_midplane_outlet.png)

![黏度敏感性：测点温升与通道压降](assets/coldplate_viscosity_closure.png)

**工程单元参数优化与冻结流场瞬态（A3 / A4，独立于 A1 文献几何）**

![A3/A4 工程简化微通道单元建模示意：纵剖面、周期对称横截面与关键参数](assets/coldplate_a3_a4_model_schematic.png)

- **模型与网格收敛（A3_C0）**：构建 46.5 mm 单通道对称单元（15.5 mm 进/出口悬伸 + 15.5 mm 中央 50 W Si 芯片 + 0.05 mm TIM + 铜冷板，锁全板 0.5 L/min 流量、外边界绝热）；三套 Hex8（5.0 / 12.9 / 28.5 万）单调收敛，Celik GCI<sub>21</sub> = **2.06%**（Δp<sub>ch</sub>）/ **0.044%**（R<sub>th</sub>）。
- **9 点 CCD 与物理标度 RSM**：在 w<sub>c</sub> ∈ [0.30, 1.00] mm、t<sub>f</sub> ∈ [0.20, 0.60] mm 扫参，全工况单相过冷裕度 ≥ **60.17 K**、能量不平衡 ≤ 10<sup>−5</sup>%。针对层流 Δp ∝ w<sub>c</sub><sup>−3</sup> 强曲率采用 (ln w<sub>c</sub>, t<sub>f</sub>) 二次 RSM（R² > 0.9997），样本外独立 Fluent 复算误差全面 ≤ 3%：VER1 (0.48, 0.20) 为 R<sub>th</sub> +0.44%、Δp −1.17%；VER2 (0.50, 0.25) 为 +0.61% / −1.24%；VER1 较中心点降热阻 **12.93%**（0.2094 → 0.1823 K/W，压降 567.71 Pa）。
- **冻结流场功率阶跃瞬态（A4）**：由 VER1 稳态流场冻结 Flow、重设能量残差 10<sup>−11</sup> 并全四域 Patch 303.15 K，求解 0 → 5.0 s 二阶隐式阶跃；600 vs 1,200 步最大曲线差 **0.411%**（≤ 0.5%）、终值与稳态偏差 **0.0004%**（≤ 0.2%），特征时间 τ<sub>63</sub> = **0.1428 s**、t<sub>95</sub> = **0.7069 s**、t<sub>99</sub> = **1.2005 s**。

![A3 响应面等值线、Pareto 前沿与样本外复算对比](assets/coldplate_a3_rsm_pareto.png)

![A4 冻结流场 0–5 s 功率阶跃瞬态与时间步独立性验证](assets/coldplate_a4_transient.png)

---

## 三、FCBGA 封装翘曲复现与冷板耦合

![冷板–封装耦合建模示意：三维半模型、流道对比与单向耦合](assets/h3_model_schematic.png)

**文献复现**（Shih et al. 2023，裸封装球阵列区翘曲）：

- **交叉校核**：COMSOL 与 APDL 翘曲一致到 5 位有效数字，APDL 与 Workbench 相差 −0.07%。
- **标定**：按实测 122 μm 把有效无应力温度标定为 **T<sub>eff</sub> = 81.0 °C**（名义 150 °C 时算出约 287 μm）；基板 CTE ±10% 对应 75.8–87.5 °C。
- **工作态**（COMSOL，50 W）：结温 54.16 °C，翘曲降到 68.49 μm（较室温 −43.9%）。

![无应力温度标定（a）、翘曲剖面随温度的归一化（b）与参数敏感性（c）](assets/fcbga_calibration.png)

**冷板耦合**（ANSYS Fluent + MAPDL）：把项目 1 的流道 I1 平滑后装进铜冷板，与直通道 S1 对比。

- **模型**：FCBGA 半模型（50 W）+ 50 μm TIM + 铜冷板；Fluent 稳态层流共轭传热，30 °C 进水；封装温度逐节点映射到 MAPDL SOLID186 计算翘曲。13 个工况能量不平衡 ≤ 0.0082%；网格加密后结温变化 1.1 K、翘曲变化约 5%。
- **同流量（0.3 L/min）**：I1 结温低 5.6 K，翘曲幅值降低 **36.3%**（−22.6 vs −35.5 μm），芯片最大主应力 24.4 → 16.5 MPa。
- **等泵功**：I1 压降是直通道的 2.0–3.2 倍；同泵功下直通道结温低约 **4.4 K**（均匀入口），三维铜冷板中拓扑流道的换热增益被压降代价抵消。
- **适用范围**：结论取自 ≥ 0.3 L/min 工况（更低流量时水侧壁温超过 100 °C）。S1 / I1 对比统一采用均匀入口；入口条件影响显著，S1 改用充分发展入口时结温高 11.3 K。与早期 COMSOL 模型（S1，0.3 L/min，充分发展入口）相比，结温差 3.6 K，翘曲差约 14%。

![冷板耦合结果：结温、等泵功热阻、工作态翘曲与 0.3 L/min 底面位移云图（空心点：水侧壁温超过 100 °C）](assets/h3_coupling_results.png)

---

## 技能

- **仿真**：ANSYS（Fluent / Mechanical / APDL / Workbench / SpaceClaim｜3D CHT、RSM 参数优化、冻结流场瞬态）、COMSOL、MATLAB；CAD：SolidWorks / NX / AutoCAD
- **编程**：Python（PyTorch、NumPy、SciPy、Matplotlib、Fluent / Workbench 批处理）、Git / Linux
- **现场**：中芯国际刻蚀设备 2 年（Mattson / LAM / KLA 装机验收、Chiller 与冷却水路检修、真空 / RF / MFC 维护、SPC / DOE 根因分析）
