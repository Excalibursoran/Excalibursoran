# 热流体仿真 / 微电子封装热–力 FEA / AI 辅助仿真作品集

> Master of Mechanical Engineering, The University of Sydney｜2 年中芯国际（SMIC）半导体刻蚀设备工程经验
> [English Version](README.en.md) · [开源主仓库 `thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)

---

## 快速导航

| 关注方向 | 代表工程与核心内容 | 代码 / 验证入口 |
|---|---|---|
| **AI 辅助仿真 / 算法** | 流热耦合拓扑优化 + U-Net / InitCNN 代理全成本评估与盈亏平衡分析（14 项自动化测试） | [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to) · [ML 代理管线](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md) · [成本与测试套件](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md) |
| **热流体 / 拓扑求解** | MATLAB 二维 Stokes–Brinkman + 对流传热耦合有限元程序、离散伴随、NS–Brinkman 扩展、自写 MMA | [求解与伴随内核](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md) · [中文导读](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/README.zh-CN.md) |
| **三维共轭传热与液冷** | 高热流铜微通道冷板 3D CHT（100/200 W/cm²、6 工况、三网格 Celik GCI ≤ 0.62%、多工况文献对标） | [项目四：微通道冷板 3D CHT](#四-微通道冷板三维共轭传热仿真与多工况文献对标ansys-fluent-2024-r1) |
| **半导体封装热–力 FEA** | FCBGA 板级封装热–力翘曲有限元复现与 50 W 工作态分析（COMSOL 手工建模 + APDL/WB 交叉校核） | [项目二：FCBGA 封装翘曲](#二-fcbga-芯片封装热力翘曲有限元复现公开文献复现) |

---

## 一、 流热耦合冷却流道拓扑优化与机器学习加速全成本评估（开源旗舰仓库）

仓库地址：**[`Excalibursoran/thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)**（含论文基线标签 `v1.8.0-dev-backoff` 与代码审查补丁 `v1.8.1-dev-review`）

本项目围绕二维常物性强制对流散热拓扑优化，采用**一仓三入口**组织：

1. **有限元求解与精确伴随**（[`src/physics/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md)、[`src/ns/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/ns)、[`src/opt/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/opt)）
   - 用 MATLAB 实现二维 Stokes–Brinkman 流动与守恒型对流扩散耦合有限元程序、全链精确离散伴随、Navier–Stokes–Brinkman 牛顿/弦法求解器（验证至 $Re_D = 15.7$）以及自写 MMA 优化器。
   - **验证面板**：移植回归逐位复现参考快照（R2024b $\le 10^{-14}$）、Stokes 与全链二阶泰勒梯度斜率 $\approx 2.00$、双热算子装配逐位一致（`testThermalConsistency`）；以 **2 倍直通道压降为上限约束**，清晰化复算目标温升比直通道低 **28.3%**、比最佳手绘通道低 **12.5%**（ANSYS Fluent 共轭传热复核分别为 -28.50% 与 -12.66%）。
2. **Physics–ML 混合代理与跨条件布局预测**（[`ml/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md)、[`src/r3/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/r3)）
   - 基于 MATLAB `pyenv` 进程内调用 PyTorch（CPU）推理，测试覆盖条件 U-Net 闭环代理、NS 初值预测 InitCNN，以及 95 工况（64 训练 + 16 测试 + 15 切片）下 POD+GP 与 8 折 7 通道 U-Net 跨条件布局预测。
   - 跨条件布局预测将中位求解次数从从头优化的 **$223$ 次** 降至非 ML 64 样本数据库的 **$52.5$ 次**、CNN 热启动的 **$44$ 次**（修复后目标差距 0.078%）。
3. **全成本–收益审计与失败机理**（[`src/loop/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md)、[`src/tests/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/tests)）
   - 将数据生成成本 $C_{\text{data}}$、训练成本 $C_{\text{train}}$ 与等效求解折算（$n_{\text{true}} + r \cdot n_{\text{skip}}$）纳入统一审计，给出盈亏平衡条件：

$$N^{*} = \frac{C_{\text{data}} + C_{\text{train}}}{\bar{C}_{\text{base}} - \bar{C}_{\text{ML}}}$$

   - 揭示闭环代理失稳机理：过时的压降约束值诱导 MMA 交叉定价买下约束违反，即使引入约束回退（实验 B `0/48`、B′ `0/12` vs 全阶对照 `12/12`）仍无法收口；循环外 CNN 相对 64 样本数据库需 **$2{,}300\text{–}22{,}000$ 次** 新工况才能回本。

![流道温度场与流速对比](assets/thermofluid_channels.png)

![布局预测与全成本回本曲线](assets/thermofluid_learning_cost.png)

---

## 二、 FCBGA 芯片封装热–力翘曲有限元复现（公开文献复现）

针对板级 FCBGA 封装（复现公开文献 Shih et al. 2023），开展有限元建模、多求解器交叉验证与无应力温度标定：

- **多工具交叉校核**：使用 ANSYS APDL / Workbench 批处理与 COMSOL Multiphysics 手工建模对照，COMSOL 与 APDL 结果保持 **5 位有效数字一致**，APDL 与 Workbench 偏差 -0.07%。
- **参数标定与敏感性分析**：以文献实测阵列区翘曲 $122\,\mu\text{m}$ 为基准，将有效无应力温度标定至 $T_{\text{eff}} = 81.0\,^\circ\text{C}$（文献给定名义值 $150\,^\circ\text{C}$ 对应 $286.9\,\mu\text{m}$），并量化基板面内热膨胀系数（±10% 对应 $T_{\text{eff}} \in [75.8, 87.5]\,^\circ\text{C}$）等关键材料参数敏感性。
- **工作态热–力耦合（H1，COMSOL 手工搭建）**：在 $50\,\text{W}$ 芯片热源与顶面等效对流工况下，芯片结温 $54.16\,^\circ\text{C}$、阵列区翘曲降至 $68.49\,\mu\text{m}$（较室温 $122.02\,\mu\text{m}$ 降低 **43.9%**）。

![FCBGA 翘曲云图对比](assets/fcbga_warpage_contours.png)

![FCBGA 标定与敏感性](assets/fcbga_calibration.png)

---

## 三、 热–结构耦合拓扑优化（温度梯度下热致变形控制）

- 在稳态传热 + 线弹性顺序耦合框架下推导伴随灵敏度，复现 Ooms 等（2023）算例（误差约 $10^{-10}$），于结构刚度损失不超过 10% 的约束下抑制温度梯度引起的热致变形。
- 滤波后平方位移目标降低 **28.3%**，二值化清晰化复算后降低 **19.0%**（**RMS 热位移降低 15.3%**）；MMA 对偶子问题改用投影牛顿法求解提速 **4.8 倍**。

---

## 四、 微通道冷板三维共轭传热仿真与多工况文献对标（ANSYS Fluent 2024 R1）

围绕 Qu & Mudawar（2002）单通道对称单元（铜基板–水冷微通道–聚碳酸酯盖板），采用温度相关分段线性水黏度 $\mu(T)$ 与二阶迎风格式，完成高热流三维共轭传热（CHT）网格无关性研究与 **6 工况（$100/200\ \mathrm{W/cm^2}$，$Re = 226\text{–}1454$）** 全面复核：

- **三网格收敛性（$Re = 890,\ 100\ \mathrm{W/cm^2}$）**：111,780 / 252,000 / 550,095 全正交结构化 Hex8 网格下，压降（$33.35\ \mathrm{kPa}$）、水温升（$10.68\ \mathrm{K}$）、芯片底面峰值温升（$50.55\ \mathrm{K}$）与末测点温升（$42.14\ \mathrm{K}$）**全部单调收敛**，Celik（2008）不等比 **$\mathrm{GCI}_{21} \le 0.62\%$**（$\Delta p$ 0.62%、峰值温升 0.44%）；全 6 工况能量净不平衡 $\le 0.000014\%$，出口温升与手算焓流误差 $\le 0.014\ \mathrm{K}$。
- **多工况对标与物理解释**：数字化提取原文 Fig. 4(b) 与 Fig. 7(a)/(b) 实验数据并对比分析：
  - 低流速 $Re = 226$（水温升 $42.05\ \mathrm{K}$）下，4 个热电偶温升相对实验 **RMS 偏差仅 2.40%**（全部 $\le 4\%$）；随 $Re$ 与热流增加，Fluent 与作者自身数值解呈现一致的系统偏高趋势（8%–20%），已定位至底面空气深槽几何简化与高流速入口/粗糙度换热差异；
  - 同 $Re$ 下 $200\ \mathrm{W/cm^2}$ 通道压降明显低于 $100\ \mathrm{W/cm^2}$（水升温后黏度下降），且原文数值总压降相对 Fluent 通道压降的差值（$+1.25\text{–}+11.37\ \mathrm{kPa}$）随 $\rho u_{\mathrm{in}}^2$ 单调放大，定量印证集管进出口突缩/突扩局部损失（Eq. 18–22）。

![A1 全 6 工况热电偶线温度对比](assets/coldplate_fig7_all6.png)

![A1 通道压降与 Fig. 4b 总压降对比](assets/coldplate_fig4_dp_vs_re.png)

---

## 技能栈与工程方向

- **仿真与建模**：ANSYS（Fluent / Mechanical / APDL / Workbench）、COMSOL Multiphysics、MATLAB（有限元与离散伴随）、SolidWorks / UG NX / AutoCAD
- **编程与科学计算**：Python（PyTorch、NumPy、SciPy、Matplotlib、Fluent/Workbench 批处理自动化）、Git / Linux 工作流
- **工程与现场实践**：2 年中芯国际刻蚀设备工程师（Mattson A2 / LAM / KLA 装机验收、Chiller 与冷却水路排故、真空/RF/MFC 硬件维护、SPC / DOE 根因闭环）
