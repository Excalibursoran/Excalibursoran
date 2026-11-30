# 肜誉 (Yu Rong) · 热流体仿真 / 微电子封装热–力 FEA / AI 辅助仿真作品集

> 悉尼大学机械工程（计算力学方向）硕士（2026.12 毕业）｜2 年中芯国际（SMIC）半导体刻蚀设备工程经验
> 期望方向：**微电子封装热–力仿真工程师 · 热流体 CFD 仿真工程师 · AI 辅助仿真 / 仿真算法工程师**｜目标城市：**深圳 / 广州（珠三角）**
> [English Version](README.en.md) · [开源主仓库 `thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)

---

## 快速导航（按投递方向直达）

| 关注方向 | 代表工程与核心内容 | 代码 / 验证入口 |
|---|---|---|
| **AI 辅助仿真 / 算法** | 流热耦合拓扑优化 + U-Net / InitCNN 代理全成本评估与盈亏平衡分析（14 项自动化测试） | [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to) · [ML 代理管线](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md) · [成本与测试套件](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md) |
| **热流体 / 拓扑求解** | MATLAB 二维 Stokes–Brinkman + 对流传热耦合有限元程序、离散伴随、NS–Brinkman 扩展、自写 MMA | [求解与伴随内核](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md) · [中文导读](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/README.zh-CN.md) |
| **半导体封装热–力 FEA** | FCBGA 板级封装热–力翘曲有限元复现（ANSYS APDL / Workbench / COMSOL 交叉校核） | [项目二：FCBGA 封装翘曲](#二-fcbga-芯片封装热力翘曲有限元复现与标定公开文献复现) |
| **工程现场与设备温控** | 中芯国际 2 年 Strip/Etch 机台冷水机管路改良、KLA 真空系统根因排查与装机交付 | [工程背景：SMIC 设备经验](#四-半导体设备工程经验中芯国际-smic202208202407) |

---

## 一、 流热耦合冷却流道拓扑优化与机器学习加速全成本评估（开源旗舰仓库）

仓库地址：**[`Excalibursoran/thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)**（含论文基线标签 `v1.8.0-dev-backoff` 与代码审查补丁 `v1.8.1-dev-review`）

本项目围绕二维常物性强制对流散热拓扑优化，采用**一仓三入口**组织：

1. **有限元求解与精确伴随**（[`src/physics/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md)、[`src/ns/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/ns)、[`src/opt/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/opt)）
   - 用 MATLAB 实现二维 Stokes–Brinkman 流动与守恒型对流扩散耦合有限元程序、全链精确离散伴随、Navier–Stokes–Brinkman 牛顿/弦法求解器（验证至 $Re_D = 15.7$）以及自写 MMA 优化器。
   - **验证面板**：移植回归逐位复现参考快照（R2024b $\le 10^{-14}$）、Stokes 与全链二阶泰勒梯度斜率 $\approx 2.00$、双热算子装配逐位一致（`testThermalConsistency`）；以 **2 倍直通道压降为上限约束**，清晰化复算目标温升比直通道低 **$28.3\%$**、比最佳手绘通道低 **$12.5\%$**（ANSYS Fluent 共轭传热复核分别为 $-28.50\%$ 与 $-12.66\%$）。
2. **Physics–ML 混合代理与跨条件布局预测**（[`ml/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md)、[`src/r3/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/r3)）
   - 基于 MATLAB `pyenv` 进程内调用 PyTorch（CPU）推理，测试覆盖条件 U-Net 闭环代理、NS 初值预测 InitCNN，以及 95 工况（64 训练 + 16 测试 + 15 切片）下 POD+GP 与 8 折 7 通道 U-Net 跨条件布局预测。
   - 跨条件布局预测将中位求解次数从从头优化的 **$223$ 次** 降至非 ML 64 样本数据库的 **$52.5$ 次**、CNN 热启动的 **$44$ 次**（修复后目标差距 $0.078\%$）。
3. **全成本–收益审计与失败机理**（[`src/loop/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md)、[`src/tests/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/tests)）
   - 将数据生成成本 $C_{\text{data}}$、训练成本 $C_{\text{train}}$ 与等效求解折算（$n_{\text{true}} + r \cdot n_{\text{skip}}$）纳入统一审计，给出盈亏平衡条件：

$$N^{*} = \frac{C_{\text{data}} + C_{\text{train}}}{\bar{C}_{\text{base}} - \bar{C}_{\text{ML}}}$$

   - 揭示闭环代理失稳机理：过时的压降约束值诱导 MMA 交叉定价买下约束违反，即使引入约束回退（实验 B `0/48`、B′ `0/12` vs 全阶对照 `12/12`）仍无法收口；循环外 CNN 相对 64 样本数据库需 **$2{,}300\text{–}22{,}000$ 次** 新工况才能回本。

| 流道温度场与 Fluent 对照 | 跨条件布局预测学习曲线与全成本盈亏平衡 |
| :---: | :---: |
| ![流道温度场与流速对比](assets/thermofluid_channels.png) | ![布局预测与全成本回本曲线](assets/thermofluid_learning_cost.png) |

---

## 二、 FCBGA 芯片封装热–力翘曲有限元复现（公开文献复现）

针对板级 FCBGA 封装（复现公开文献 Shih et al. 2023），开展有限元建模、多求解器交叉验证与无应力温度标定：

- **多工具交叉校核**：使用 ANSYS APDL / Workbench 批处理与 COMSOL Multiphysics 手工建模对照，COMSOL 与 APDL 结果保持 **5 位有效数字一致**，APDL 与 Workbench 偏差 $-0.07\%$。
- **参数标定与敏感性分析**：以文献实测阵列区翘曲 $122\,\mu\text{m}$ 为基准，将有效无应力温度标定至 $T_{\text{eff}} = 81.0\,^\circ\text{C}$（文献给定名义值 $150\,^\circ\text{C}$ 对应 $286.9\,\mu\text{m}$），并量化基板面内热膨胀系数（$\pm 10\%$ 对应 $T_{\text{eff}} \in [75.8, 87.5]\,^\circ\text{C}$）等关键材料参数敏感性。

| 标定前后底部翘曲云图对比 | 有效无应力温度标定与参数敏感性 |
| :---: | :---: |
| ![FCBGA 翘曲云图对比](assets/fcbga_warpage_contours.png) | ![FCBGA 标定与敏感性](assets/fcbga_calibration.png) |

---

## 三、 热–结构耦合拓扑优化（温度梯度下热致变形控制）

- 在热–结构单向耦合框架下推导伴随灵敏度，于结构刚度损失不超过 $10\%$ 的约束下抑制温度梯度引起的热致变形。
- 滤波后平方位移目标降低 **$28.3\%$**，二值化清晰化复算后降低 **$19.0\%$**（RMS 位移降低 **$15.3\%$**）。

---

## 四、 半导体设备工程经验（中芯国际 SMIC，2022.08–2024.07）

**深圳厂前段刻蚀设备工程师（FE Etch）** · 主责 4–6 台 Mattson A2（次要支持 Oxide / Metal 刻蚀机台），PM 按期完成率 $>90\%$：

- **装机与交付**：独立牵头 4 台 Mattson A2 机台进厂、装机调试与验收按期完成；参与 LAM Poly 与 KLA 薄膜量测机台装机调试。
- **温控与冷却系统**：检修并改良机台冷水机（chiller）与冷却管路，优化温控针（temperature-control pin）PM 流程。
- **根因排查固化**：主导 KLA 薄膜量测设备反复掉片/取片异常排查，通过规律分析、控片高负载复现与 OEM 协同，定位真空电磁阀响应滞后造成的隐性真空滞留问题，将整改措施固化为年度 PM 标准流程（离职前约半年内同类异常未再复发）。

---

## 技能栈与近期推进

- **仿真与建模**：ANSYS（Fluent / Mechanical / APDL）、COMSOL Multiphysics、MATLAB（有限元与离散伴随）、SolidWorks / UG NX / AutoCAD
- **编程与科学计算**：Python（PyTorch、NumPy、SciPy、Matplotlib）、Git / Linux 工作流
- **2026.12 在途推进**：三维芯片液冷板共轭传热仿真（ANSYS Fluent 对标 Qu & Mudawar 实验 + 平行微通道参数化 DOE）与高 $Re$ Navier–Stokes–Brinkman 伴随扩展（验证完成后将单独整理开源）。
