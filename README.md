# 热流体仿真 / 微电子封装热–力 FEA / AI 辅助仿真作品集

> Master of Mechanical Engineering, The University of Sydney｜2 年中芯国际（SMIC）半导体刻蚀设备工程经验
> [English Version](README.en.md) · [开源旗舰仓库 `thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)

---

## 项目全景与结构关系

本作品集围绕**高功率电子芯片热管理与封装热–力可靠性**展开，分为两条相互独立、能力互补的工程主线（其中仅项目一拆出独立开源代码仓库，其余工程算例与验证总结均集中展示于本主页）：

```mermaid
flowchart LR
    Root["高功率芯片热管理与热-力可靠性作品集"]

    subgraph Cooling["主线一：冷却端 / 热流体仿真与液冷设计"]
        direction TB
        P1["项目一：2D 流热耦合拓扑优化 + Physics-ML 审计<br/>MATLAB 自研 FEM/伴随 + PyTorch + 2D Fluent 复核<br/>开源仓库: Excalibursoran/thermofluid-forced-to"]
        P2["项目二：3D 微通道冷板共轭传热与多工况对标<br/>ANSYS Fluent 2024 R1 | 100/200 W/cm² | 6 工况<br/>Qu & Mudawar (2002) 实验与数值对标"]
        P1 -->|"2D 算法底座 → 3D 真实高热流工程延伸"| P2
    end

    subgraph Packaging["主线二：发热端 / 芯片封装与热-结构 FEA"]
        direction TB
        P3["项目三：FCBGA 芯片封装热-力翘曲有限元复现<br/>ANSYS APDL/WB + COMSOL | 50 W 工作态耦合<br/>Shih et al. (2023) 文献复现与参数标定"]
        P4["专题四：热-结构耦合拓扑优化<br/>顺序传热-线弹性伴随 + 投影牛顿 MMA<br/>Ooms et al. (2023) 基准验证"]
        P3 -.->|"热梯度引发热致变形 → 算法级结构抑制"| P4
    end

    Root --> Cooling
    Root --> Packaging
```

### 快速导航与项目定位

| 工程主线 | 项目与核心内容 | 工具与技术栈 | 在整体结构中的定位 | 入口 |
|---|---|---|---|---|
| **主线一：冷却端** | **一、流热耦合冷却流道拓扑优化与 ML 全成本评估** | MATLAB（自研 FEM / 离散伴随 / MMA）、PyTorch、2D Fluent 复核 | 底层算法与 Physics–ML 底座（唯一独立代码仓库） | [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to) · [ML 管线](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md) · [详情](#一-流热耦合冷却流道拓扑优化与机器学习加速全成本评估开源旗舰仓库) |
| **主线一：冷却端** | **二、微通道冷板三维共轭传热与多工况对标** | ANSYS Fluent 2024 R1（3D CHT、 $\mu(T)$ 、三网格 GCI） | 从 2D 无量纲机理向 3D 高热流工程冷板的商业 CFD 延伸与实验对标 | [详情](#二-微通道冷板三维共轭传热仿真与多工况文献对标ansys-fluent-2024-r1) |
| **主线二：封装端** | **三、FCBGA 芯片封装热–力翘曲有限元复现** | ANSYS APDL / Workbench + COMSOL Multiphysics | 面向芯片/封装发热侧的热应力、翘曲标定与工作态耦合分析 | [详情](#三-fcbga-芯片封装热力翘曲有限元复现公开文献复现) |
| **主线二：封装端** | **四、热–结构耦合拓扑优化** | 顺序传热–线弹性伴随、投影牛顿法 MMA | 针对温度梯度热致变形的结构级优化算法补充专题 | [详情](#四-热结构耦合拓扑优化温度梯度下热致变形控制) |

---

## 主线一：冷却端 / 热流体仿真与液冷设计

### 一、 流热耦合冷却流道拓扑优化与机器学习加速全成本评估（开源旗舰仓库）

> **定位**：底层求解器与 AI 加速算法底座 · 仓库地址：**[`Excalibursoran/thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)**（含论文基线标签 `v1.8.0-dev-backoff` 与代码审查补丁 `v1.8.1-dev-review`）

本项目围绕二维常物性强制对流散热拓扑优化，采用**一仓三入口**组织：

1. **有限元求解与精确伴随**（[`src/physics/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md)、[`src/ns/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/ns)、[`src/opt/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/opt)）
   - 用 MATLAB 实现二维 Stokes–Brinkman 流动与守恒型对流扩散耦合有限元程序、全链精确离散伴随、Navier–Stokes–Brinkman 牛顿/弦法求解器（验证至 $Re_D = 15.7$ ）以及自写 MMA 优化器。
   - **验证面板**：移植回归逐位复现参考快照（R2024b $\le 10^{-14}$ ）、Stokes 与全链二阶泰勒梯度斜率 $\approx 2.00$ 、双热算子装配逐位一致（`testThermalConsistency`）；以 **2 倍直通道压降为上限约束**，清晰化复算目标温升比直通道低 **28.3%**、比最佳手绘通道低 **12.5%**（ANSYS Fluent 共轭传热复核分别为 -28.50% 与 -12.66%）。
2. **Physics–ML 混合代理与跨条件布局预测**（[`ml/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md)、[`src/r3/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/r3)）
   - 基于 MATLAB `pyenv` 进程内调用 PyTorch（CPU）推理，测试覆盖条件 U-Net 闭环代理、NS 初值预测 InitCNN，以及 95 工况（64 训练 + 16 测试 + 15 切片）下 POD+GP 与 8 折 7 通道 U-Net 跨条件布局预测。
   - 跨条件布局预测将中位求解次数从从头优化的 **$223$ 次** 降至非 ML 64 样本数据库的 **$52.5$ 次**、CNN 热启动的 **$44$ 次**（修复后目标差距 0.078%）。
3. **全成本–收益审计与失败机理**（[`src/loop/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md)、[`src/tests/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/tests)）
   - 将数据生成成本 $C_{\text{data}}$ 、训练成本 $C_{\text{train}}$ 与等效求解折算（ $n_{\text{true}} + r \cdot n_{\text{skip}}$ ）纳入统一审计，给出盈亏平衡条件：

$$N^{*} = \frac{C_{\text{data}} + C_{\text{train}}}{\bar{C}_{\text{base}} - \bar{C}_{\text{ML}}}$$

   - 揭示闭环代理失稳机理：过时的压降约束值诱导 MMA 交叉定价买下约束违反，即使引入约束回退（实验 B `0/48`、B′ `0/12` vs 全阶对照 `12/12`）仍无法收口；循环外 CNN 相对 64 样本数据库需 **$2{,}300\text{–}22{,}000$ 次** 新工况才能回本。

![流道温度场与流速对比](assets/thermofluid_channels.png)

![布局预测与全成本回本曲线](assets/thermofluid_learning_cost.png)

---

### 二、 微通道冷板三维共轭传热仿真与多工况文献对标（ANSYS Fluent 2024 R1）

> **与项目一的关联**：项目一聚焦二维常物性拓扑优化与代理模型；本项目是面向**三维真实高热流工程冷板**的商业 CFD 延伸与公开实验对标（两者独立建模，均服务于液冷散热设计）。

围绕 Qu & Mudawar（2002）单通道对称单元（铜基板–水冷微通道–聚碳酸酯盖板），采用温度相关分段线性水黏度 $\mu(T)$ 与二阶迎风格式，完成高热流三维共轭传热（CHT）网格无关性研究与 **6 工况（ $100/200\ \mathrm{W/cm^2}$ ， $Re = 226\text{–}1454$ ）** 全面复核：

- **三网格收敛性（ $Re = 890,\ 100\ \mathrm{W/cm^2}$ ）**：111,780 / 252,000 / 550,095 全正交结构化 Hex8 网格下，压降（ $33.35\ \mathrm{kPa}$ ）、水温升（ $10.68\ \mathrm{K}$ ）、芯片底面峰值温升（ $50.55\ \mathrm{K}$ ）与末测点温升（ $42.14\ \mathrm{K}$ ）**全部单调收敛**，Celik（2008）不等比 **$\mathrm{GCI}_{21} \le 0.62$%**（ $\Delta p$ 0.62%、峰值温升 0.44%）；全 6 工况能量净不平衡 $\le 0.000014$% ，出口温升与手算焓流误差 $\le 0.014\ \mathrm{K}$ 。
- **多工况对标与物理解释**：数字化提取原文 Fig. 4(b) 与 Fig. 7(a)/(b) 实验数据并对比分析：
  - 低流速 $Re = 226$ （水温升 $42.05\ \mathrm{K}$ ）下，4 个热电偶温升相对实验 **RMS 偏差仅 2.40%**（全部 $\le 4$% ）；随 $Re$ 与热流增加，Fluent 与作者自身数值解呈现一致的系统偏高趋势（8%–20%），已定位至底面空气深槽几何简化与高流速入口/粗糙度换热差异；
  - 同 $Re$ 下 $200\ \mathrm{W/cm^2}$ 通道压降明显低于 $100\ \mathrm{W/cm^2}$ （水升温后黏度下降），且原文数值总压降相对 Fluent 通道压降的差值（ $+1.25\text{–}+11.37\ \mathrm{kPa}$ ）随 $\rho u_{\mathrm{in}}^2$ 单调放大，定量印证集管进出口突缩/突扩局部损失（Eq. 18–22）。

![A1 全 6 工况热电偶线温度对比](assets/coldplate_fig7_all6.png)

![A1 通道压降与 Fig. 4b 总压降对比](assets/coldplate_fig4_dp_vs_re.png)

---

## 主线二：发热端 / 芯片封装与热–结构耦合 FEA

### 三、 FCBGA 芯片封装热–力翘曲有限元复现（公开文献复现）

> **与主线一的关联**：主线一聚焦液冷散热端（流场与对流换热），本项目聚焦芯片/封装发热端在工艺冷却与工作态下的结构热–力可靠性，与液冷散热共同构成芯片热管理的上下游视角。

针对板级 FCBGA 封装（复现公开文献 Shih et al. 2023），开展有限元建模、多求解器交叉验证与无应力温度标定：

- **多工具交叉校核**：使用 ANSYS APDL / Workbench 批处理与 COMSOL Multiphysics 手工建模对照，COMSOL 与 APDL 结果保持 **5 位有效数字一致**，APDL 与 Workbench 偏差 -0.07%。
- **参数标定与敏感性分析**：以文献实测阵列区翘曲 $122\ \mu\text{m}$ 为基准，将有效无应力温度标定至 $T_{\text{eff}} = 81.0^\circ\text{C}$ （文献给定名义值 $150^\circ\text{C}$ 对应 $286.9\ \mu\text{m}$ ），并量化基板面内热膨胀系数（±10% 对应 $T_{\text{eff}} \in [75.8,\ 87.5]^\circ\text{C}$ ）等关键材料参数敏感性。
- **工作态热–力耦合（H1，COMSOL 手工搭建）**：在 $50\ \text{W}$ 芯片热源与顶面等效对流工况下，芯片结温 $54.16^\circ\text{C}$ 、阵列区翘曲降至 $68.49\ \mu\text{m}$ （较室温 $122.02\ \mu\text{m}$ 降低 **43.9%**）。

![FCBGA 翘曲云图对比](assets/fcbga_warpage_contours.png)

![FCBGA 标定与敏感性](assets/fcbga_calibration.png)

---

### 四、 热–结构耦合拓扑优化（温度梯度下热致变形控制）

> **定位**：针对温度梯度诱发结构热致变形这一核心痛点，从拓扑优化与精确伴随层面提供结构设计方法验证。

- 在稳态传热 + 线弹性顺序耦合框架下推导伴随灵敏度，复现 Ooms 等（2023）算例（误差约 $10^{-10}$ ），于结构刚度损失不超过 10% 的约束下抑制温度梯度引起的热致变形。
- 滤波后平方位移目标降低 **28.3%**，二值化清晰化复算后降低 **19.0%**（**RMS 热位移降低 15.3%**）；MMA 对偶子问题改用投影牛顿法求解提速 **4.8 倍**。

---

## 技能栈与工程方向

- **仿真与建模**：ANSYS（Fluent / Mechanical / APDL / Workbench）、COMSOL Multiphysics、MATLAB（有限元与离散伴随）、SolidWorks / UG NX / AutoCAD
- **编程与科学计算**：Python（PyTorch、NumPy、SciPy、Matplotlib、Fluent/Workbench 批处理自动化）、Git / Linux 工作流
- **工程与现场实践**：2 年中芯国际刻蚀设备工程师（Mattson A2 / LAM / KLA 装机验收、Chiller 与冷却水路排故、真空/RF/MFC 硬件维护、SPC / DOE 根因闭环）
