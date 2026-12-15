# Yu Rong · 热流体 CFD · 封装热–力 FEA · 拓扑优化

> 悉尼大学 机械工程（计算力学）硕士（2026.12）｜中芯国际（深圳）刻蚀设备工程师 2 年（2022.08–2024.07）  
> 方向：液冷与热管理 CFD · 封装热–力耦合仿真 · 半导体 / 精密设备研发  
> [English](README.en.md) · 旗舰仓库 [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)（[中文导读](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/README.zh-CN.md)）

## 项目一览

| # | 项目 | 工具 | 关键结果 |
|---|---|---|---|
| 1 | [二维流热耦合拓扑优化与 ML 成本审计](#一流热耦合拓扑优化与全成本评估) | MATLAB 有限元 / 离散伴随 · PyTorch | 目标温升 −28.3%（Fluent 复核 −28.50%）；热启动求解次数 223 → 44 |
| 2 | [微通道冷板三维共轭传热对标](#二微通道冷板三维共轭传热对标) | ANSYS Fluent 2024 R1 | GCI ≤ 0.62%；6 工况文献对标，Re 226 RMS 2.40% |
| 3 | [FCBGA 封装翘曲复现与冷板耦合](#三fcbga-封装翘曲复现与冷板耦合) | APDL · Workbench · COMSOL · Fluent → MAPDL | 多求解器 5 位有效数字一致；T<sub>eff</sub> = 81.0 °C；同流量翘曲 −36.3% |
| 4 | [热–结构耦合拓扑优化](#四热结构耦合拓扑优化) | MATLAB 顺序伴随 · MMA | 复现 Ooms (2023) 至 10<sup>−10</sup>；热变形目标 −28.3% |

项目 1 的拓扑流道 I1 在项目 3 的冷板–封装模型中做了三维检验；项目 2、4 独立建模。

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

## 二、微通道冷板三维共轭传热对标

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

---

## 三、FCBGA 封装翘曲复现与冷板耦合

**文献复现**（Shih et al. 2023，裸封装球阵列区翘曲）：

- **交叉校核**：COMSOL 与 APDL 翘曲一致到 5 位有效数字，APDL 与 Workbench 相差 −0.07%。
- **标定**：按实测 122 μm 把有效无应力温度标定为 **T<sub>eff</sub> = 81.0 °C**（名义 150 °C 时算出约 287 μm）；基板 CTE ±10% 对应 75.8–87.5 °C。
- **工作态**（COMSOL，50 W）：结温 54.16 °C，翘曲降到 68.49 μm（较室温 −43.9%）。

**冷板耦合**（ANSYS Fluent + MAPDL）：把项目 1 的流道 I1 平滑后装进铜冷板，与直通道 S1 对比。

- **模型**：FCBGA 半模型（50 W）+ 50 μm TIM + 铜冷板；Fluent 稳态层流共轭传热，30 °C 进水；封装温度逐节点映射到 MAPDL SOLID186 计算翘曲。13 个工况能量不平衡 ≤ 0.0082%；网格加密后结温变化 1.1 K、翘曲变化约 5%。
- **同流量（0.3 L/min）**：I1 结温低 5.6 K，翘曲幅值降低 **36.3%**（−22.6 vs −35.5 μm），芯片最大主应力 24.4 → 16.5 MPa。
- **等泵功**：I1 压降是直通道的 2.0–3.2 倍；同泵功下直通道结温低约 **4.4 K**（均匀入口），三维铜冷板中拓扑流道的换热增益被压降代价抵消。
- **适用范围**：结论取自 ≥ 0.3 L/min 工况（更低流量时水侧壁温超过 100 °C）。S1 / I1 对比统一采用均匀入口；入口条件影响显著，S1 改用充分发展入口时结温高 11.3 K。与早期 COMSOL 模型（S1，0.3 L/min，充分发展入口）相比，结温差 3.6 K，翘曲差约 14%。

![FCBGA 翘曲云图对比](assets/fcbga_warpage_contours.png)

![冷板–封装耦合建模示意：三维半模型、流道对比与单向耦合](assets/h3_model_schematic.png)

![结温、压降、等泵功热阻与水侧壁温](assets/h3_thermofluid_pareto.png)

![工作态翘曲、芯片主应力与底面位移云图](assets/h3_warpage_coupling.png)

---

## 四、热–结构耦合拓扑优化

毕设第 8 章二维方法验证（复现 Ooms et al. 2023），在稳态传热 + 线弹性顺序耦合下推导伴随灵敏度，抑制温度梯度引起的热变形。

- 位移 / 柔度与参考算例相差约 10<sup>−10</sup>；结构柔度限制在纯力学基线的 1.10 倍以内。
- 平方位移目标降低 **28.3%**（清晰化复算 19.0%，RMS 热位移 −15.3%）；MMA 对偶子问题改用投影牛顿法后提速 **4.8–5.0 倍**。

![热–结构耦合拓扑构型、温度与热位移场及 MMA 收敛](assets/thermoelastic_topology_fields.png)

---

## 技能

- **仿真**：ANSYS（Fluent / Mechanical / APDL / Workbench / SpaceClaim）、COMSOL、MATLAB；CAD：SolidWorks / NX / AutoCAD
- **编程**：Python（PyTorch、NumPy、SciPy、Matplotlib、Fluent / Workbench 批处理）、Git / Linux
- **现场**：中芯国际刻蚀设备 2 年（Mattson / LAM / KLA 装机验收、Chiller 与冷却水路检修、真空 / RF / MFC 维护、SPC / DOE 根因分析）
