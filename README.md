# 肜誉（Yu Rong）· 热流体 CFD · 结构动力学与封装热–力 FEA · Physics–ML 作品集

> 悉尼大学 机械工程（计算力学）硕士（2026.12）｜2 年中芯国际（SMIC 深圳，2022.08–2024.07）半导体刻蚀设备工程经验  
> 关注方向：**CAE 结构动力学与热–力耦合仿真 · 液冷与热管理 CFD · 半导体 / 精密设备研发与仿真**（联系方式见简历 PDF）  
> [English Version](README.en.md) · [开源旗舰仓库 `thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)（[中文导读](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/README.zh-CN.md)）

---

## 核心亮点与项目全景

- **底层算法与 AI 成本审计**：用 MATLAB 从零实现二维流热耦合有限元与精确离散伴随（2D Fluent 复核目标温升 **-28.50%**），并对 PyTorch 代理做全成本盈亏平衡审计（[开源仓库 `thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)）。
- **三维液冷 CFD 与多工况对标**：用 ANSYS Fluent 2024 R1 完成铜微通道冷板 3D 共轭传热三网格收敛（**GCI ≤ 0.62%**）、6 工况文献对标与 3D 流场/热场截面分析。
- **封装热–力 FEA 交叉校核**：复现 FCBGA 裸封装翘曲实验，APDL / Workbench / COMSOL 交叉一致至 5 位有效数字，标定有效无应力温度至 **81.0 °C** 并完成 50 W 工作态分析。
- **设备结构动力学与抗共振改型**：SpaceClaim 参数化 9 体螺栓法兰箱型悬臂装配，在 ANSYS Mechanical 完成摩擦接触+预紧静力 $\to$ 预应力模态 $\to$ 伺服不平衡谐响应 $\to$ V2 加筋改型闭环（ $`f_1`$ **+20.5%**，共振动位移 **-90.5% / -87.1%**）。

本作品集围绕**电子器件热管理、封装热–力可靠性与精密设备结构动力学**展开，按物理问题分为两条相互独立、几何与求解器各自成体系的工程主线（仅项目一拆出独立开源代码仓库，其余项目均于本主页汇总指标、图件与验证口径）：

```mermaid
flowchart LR
    Root["电子热管理 · 封装热-力 · 设备结构动力学作品集"]

    subgraph Cooling["主线一：液冷散热端（流场与共轭传热）"]
        direction TB
        P1["项目一：2D 流热耦合拓扑优化与 ML 全成本评估<br/>MATLAB FEM/伴随 · PyTorch · 2D Fluent 复核<br/>独立开源仓库: thermofluid-forced-to"]
        P2["项目二：3D 微通道冷板共轭传热与多工况对标<br/>ANSYS Fluent 2024 R1 · 100/200 W/cm² · 6 工况<br/>Qu & Mudawar (2002) 直微通道文献对标"]
        P1 -. "同属液冷散热 · 几何与方程独立（项目二不验证项目一流道）" .- P2
    end

    subgraph Struct["主线二：结构动力学与封装热-力 FEA（结构 · 模态 · 翘曲）"]
        direction TB
        P3["项目三：FCBGA 封装热-力翘曲有限元复现<br/>ANSYS APDL/WB + COMSOL · 50 W 工作态耦合<br/>Shih et al. (2023) 裸封装翘曲复现与标定"]
        P4["项目四：精密设备悬臂结构动力学与抗共振改型<br/>SpaceClaim + ANSYS Mechanical · 螺栓预紧 · 模态/FRF<br/>V1→V2 改型闭环（f1 +20.5%，共振衰减 90.5%）"]
        P5["项目五：热-结构耦合拓扑优化（方法验证专题）<br/>顺序热-力伴随 · 投影牛顿 MMA · 毕设第 8 章配套<br/>Ooms et al. (2023) 二维算例对照"]
        P3 -. "同属热致变形主题 · 几何与工况独立" .- P5
    end

    Root --> Cooling
    Root --> Struct
```

### 快速导航与证据状态

| 工程主线 | 项目与核心内容 | 工具与方法 | 定位与证据状态 | 入口 |
|---|---|---|---|---|
| **主线一：液冷散热** | **一、流热耦合冷却流道拓扑优化与全成本评估** | MATLAB（FEM / 离散伴随 / MMA）、PyTorch、2D Fluent 复核 | 底层算法与 Physics–ML 审计；**公开代码与完整测试** | [`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to) · [ML 管线](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md) · [详情](#一-流热耦合冷却流道拓扑优化与全成本评估开源旗舰仓库) |
| **主线一：液冷散热** | **二、微通道冷板三维共轭传热与多工况对标** | ANSYS Fluent 2024 R1（3D CHT、μ(T)、三网格 GCI） | 商业 CFD 3D 工程对标（独立模型，非项目一三维化）；**本页图表与本地日志** | [详情](#二-微通道冷板三维共轭传热与多工况文献对标ansys-fluent-2024-r1) |
| **主线二：结构与封装** | **三、FCBGA 封装热–力翘曲有限元复现** | ANSYS APDL / Workbench（批处理）+ COMSOL（手工建模） | 芯片封装端热–力标定与工作态耦合；**本页图表与本地报告（未建独立仓）** | [详情](#三-fcbga-封装热力翘曲有限元复现公开文献复现) |
| **主线二：结构与封装** | **四、精密设备悬臂结构动力学与抗共振改型** | SpaceClaim + ANSYS Mechanical（摩擦接触、预应力模态、FRF） | 精密设备多体静–动–改型全链 CAE（独立结构项目）；**本页图表与本地总结** | [详情](#四-精密设备悬臂结构动力学与抗共振改型spaceclaim--ansys-mechanical) |
| **主线二：结构与封装** | **五、热–结构耦合拓扑优化** | 顺序传热–线弹性伴随、投影牛顿法 MMA | 毕设第 8 章配套方法验证（复现 Ooms 2023）；**本页指标（本地代码未公开）** | [详情](#五-热结构耦合拓扑优化温度梯度下热致变形控制) |

---

## 主线一：液冷散热端（流场与共轭传热）

### 一、 流热耦合冷却流道拓扑优化与全成本评估（开源旗舰仓库）

> **定位与贡献边界**：底层求解器与 Physics–ML 成本审计仓库 **[`Excalibursoran/thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)**（`v1.8.0-dev-backoff` 论文基线、`v1.8.1-dev-review` 审查补丁）。本人主导问题建模、代码实现、预注册实验与结果分析；早期求解器脚手架参考过 Codex 原型，Claude 协助代码审查与文档校核（详见仓库贡献声明）。

本项目围绕二维常物性强制对流散热拓扑优化，采用**一仓三入口**组织：

1. **有限元求解与精确伴随**（[`src/physics/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md)、[`src/ns/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/ns)、[`src/opt/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/opt)）
   - 用 MATLAB 实现二维 Stokes–Brinkman 流动与守恒型对流扩散耦合有限元程序、全链精确离散伴随、Navier–Stokes–Brinkman 牛顿/弦法求解器（验证至 $`Re_D = 15.7`$ ）以及自写 MMA 优化器。
   - **验证面板**：移植回归复现参考快照（目标 $J$ 相对差 $\le 10^{-14}$ ，梯度、压降与状态场逐位一致）、Stokes 与全链二阶泰勒梯度斜率 $\approx 2.00$ 、`testThermalConsistency` 同流场双热算子结果逐位一致（14/14 自动化测试通过）；以 **2 倍直通道压降为上限约束**，清晰化复算目标温升比直通道低 **28.3%**、比最佳手绘通道低 **12.5%**（ANSYS Fluent 2D 共轭传热复核分别为 -28.50% 与 -12.66%）。
2. **Physics–ML 混合代理与跨条件布局预测**（[`ml/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md)、[`src/r3/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/r3)）
   - 基于 MATLAB `pyenv` 进程内调用 PyTorch（CPU）推理，测试覆盖条件 U-Net 闭环代理、NS 初值预测 InitCNN，以及 95 工况（64 训练 + 16 测试 + 15 切片）下 POD+GP 与 8 折 7 通道 U-Net 跨条件布局预测。
   - 跨条件布局预测将测试集 16 工况的中位求解次数从从头优化的 **$223$ 次** 降至非 ML 64 样本数据库的 **$52.5$ 次**、CNN 热启动的 **$44$ 次**（13/16 测试工况修复后中位目标差距 0.078%）。
3. **全成本–收益审计与失败机理**（[`src/loop/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md)、[`src/tests/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/tests)）
   - 将数据生成成本 $`C_{\text{data}}`$ 、训练成本 $`C_{\text{train}}`$ 与等效求解折算（ $`n_{\text{true}} + r \cdot n_{\text{skip}}`$ ）纳入统一审计，给出盈亏平衡条件：

   ```math
   N^{*} = \frac{C_{\text{data}} + C_{\text{train}}}{\bar{C}_{\text{base}} - \bar{C}_{\text{ML}}}
   ```

   - 揭示闭环代理失稳的负面机理：闭环内压降估计漂移使 MMA 误判约束可行域并过度消耗体积分数，即使引入约束回退也无法收口（实验 B 为 `0/48` 收敛；实验 B′ 为 `0/12`，全阶对照为 `12/12`）；循环外 CNN 相对 64 样本数据库需 **$2{,}300\text{–}22{,}000$ 次** 新工况才能回本。

![流道温度场与流速对比](assets/thermofluid_channels.png)

![布局预测与全成本回本曲线](assets/thermofluid_learning_cost.png)

---

### 二、 微通道冷板三维共轭传热与多工况文献对标（ANSYS Fluent 2024 R1）

> **与项目一的关系**：项目一聚焦二维常物性流道拓扑优化与 ML 代理；本项目使用 ANSYS Fluent 针对 **Qu & Mudawar（2002）平行直微通道铜冷板对称单元**独立建立 3D 高热流共轭传热（CHT）模型并与公开实验对标（两者同属液冷散热方向，但**几何、方程与求解器完全独立，本项目不验证项目一的拓扑流道**）。

模型包含铜基板、水冷微通道与聚碳酸酯盖板，采用分段线性温度相关水黏度 $\mu(T)$ 、SIMPLE 耦合及动量/能量二阶迎风格式（压力二阶），完成网格无关性与 **6 工况（ $100/200\ \mathrm{W/cm^2}$ ， $Re = 226\text{–}1454$ ）** 多工况对标：

- **三网格收敛性（ $Re = 890,\ 100\ \mathrm{W/cm^2}$ ， $`r_{32}=1.311,\ r_{21}=1.297`$ ）**：在 111,780 / 252,000 / 550,095 全正交结构化 Hex8 网格下，压降（中网格 252,000 下为 $33.35\ \mathrm{kPa}$ ）、水温升（ $10.68\ \mathrm{K}$ ）、加热底面峰值温升（ $50.55\ \mathrm{K}$ ）与末测点 TC4 温升（ $42.14\ \mathrm{K}$ ）**全部单调收敛**；Celik（2008）不等比 **$\mathrm{GCI}_{21} \le 0.62$%**（压降 $0.62$% 、加热底面峰值温升 $0.44$% 、TC4 温升 $0.52$% ）。全 6 工况能量净不平衡 $\le 0.000014$% ，出口水温升与手算焓流误差 $\le 0.015\ \mathrm{K}$ 。
- **多工况对标与偏差拆解**（数字化提取原文 Fig. 4(b) 与 Fig. 7(a)/(b)）：
  - **热电偶测温对标与判据**：按自定工程判据（各热电偶温升相对实验偏差 $\le 10$% ），6 工况中仅低流速 $Re = 226$ （水温升 $42.05\ \mathrm{K}$ ）**4 个测点全部达标**（RMS 偏差 **2.40%**，最大单点偏差 3.99%）；其余高 $Re$ / 高热流工况中， $Re = 890$ 达标 `2/4`（RMS 9.78%）、`q200_Re442` 达标 `3/4`（RMS 9.78%），高流速 `Re=1454`、`Re=864`、`Re=1220` 为 `0/4`（各工况 RMS 9.8%–15.7%，单点偏差 +2.9% 至 +19.7%）。在 $Re = 890$ 下，Fluent 温度曲线与原文作者自身数值解相差 $\le 1.6\ \mathrm{K}$ ，两者均高于实验点；偏差**候选原因（尚未单因素隔离）**包括：黏度处理差异（原文用平均温度定值黏度 vs 本模型局部 $\mu(T)$ ）、底面三条 1.6 mm 空气深槽几何简化及读图/热电偶测量误差（合成约 $\pm 0.5^\circ\mathrm{C}$ ）。
  - **压降与局部损失量级分析**：相近 $Re$ 下（如 $Re = 864$ vs $890$ ）， $200\ \mathrm{W/cm^2}$ 通道压降（ $25.30\ \mathrm{kPa}$ ）明显低于 $100\ \mathrm{W/cm^2}$ （ $33.35\ \mathrm{kPa}$ ），反映水温升高导致的黏度下降；原文数值总压降相对 Fluent 通道压降的差值在两组热流系列内均随 $Re$ 增大（ $100\ \mathrm{W/cm^2}$ ： $+1.25 / +4.03 / +11.37\ \mathrm{kPa}$ ； $200\ \mathrm{W/cm^2}$ ： $+3.63 / +4.64 / +8.40\ \mathrm{kPa}$ ），其中高 $Re$ 工况（ $Re \ge 864$ ）折算动压头倍数为 $1.0\text{–}1.2$ ，与集管进出口突缩/突扩局部损失（Eq. 18–22）量级一致，而低 $Re$ 偏差较大且 $Re = 226,\ 890$ 工况的通道压降高于实测总压降，仍受黏度模型差异与低压差测量不确定度影响。

![A1 全 6 工况热电偶线温度对比](assets/coldplate_fig7_all6.png)

![A1 通道压降与 Fig. 4b 总压降对比](assets/coldplate_fig4_dp_vs_re.png)

![A1 中截面速度边界层与出口温度场三维切片](assets/coldplate_3d_midplane_outlet.png)

![100 vs 200 W/cm² 温度场对比](assets/coldplate_100_vs_200_contours.png)

---

## 主线二：结构动力学与封装热–力 FEA（结构 · 模态 · 翘曲）

### 三、 FCBGA 封装热–力翘曲有限元复现（公开文献复现）

> **与主线一的关系**：主线一聚焦液冷散热端（流体与共轭传热），本项目聚焦芯片封装端在工艺冷却与工作发热下的热–力变形与可靠性，两者从“散热侧”与“封装侧”共同覆盖高功率芯片热管理问题。

针对 FCBGA 封装（复现 Shih et al. 2023 **裸封装**阵列区翘曲实验），开展有限元建模、多求解器交叉验证与无应力温度标定：

- **多工具交叉校核**：使用 ANSYS APDL / Workbench 批处理与 COMSOL Multiphysics 手工建模对照，底面最大向下翘曲及角点 $(19.3,\ 19.3,\ 0)$ 处结果在 COMSOL 与 APDL 间保持 **5 位有效数字一致**，APDL 与 Workbench 偏差 -0.07%。
- **参数标定与敏感性分析**：以文献实测裸封装球阵列区 P-V 翘曲 $122\ \mu\text{m}$ 为基准，将有效无应力温度标定至 $`T_{\text{eff}} = 81.0^\circ\text{C}`$ （文献名义值 $150^\circ\text{C}$ 在 COMSOL 点 $(19.3,\ 19.3)$ 对应 $286.9\ \mu\text{m}$ ，APDL 为 $286.7\ \mu\text{m}$ ），并量化基板面内热膨胀系数（±10% 对应 $`T_{\text{eff}} \in [75.8,\ 87.5]^\circ\text{C}`$ ）等关键材料参数敏感性。
- **工作态热–力耦合（H1，COMSOL 手工搭建）**：在 $50\ \text{W}$ 芯片热源与顶面等效对流工况下，芯片结温 $54.16^\circ\text{C}$ 、阵列区翘曲降至 $68.49\ \mu\text{m}$ （较室温 $122.02\ \mu\text{m}$ 降低 **43.9%**）。

![FCBGA 翘曲云图对比](assets/fcbga_warpage_contours.png)

![FCBGA 标定与敏感性](assets/fcbga_calibration.png)

---

### 四、 精密设备悬臂结构动力学与抗共振改型（SpaceClaim + ANSYS Mechanical）

> **定位**：面向半导体/激光精密设备结构可靠性需求，从零构建多体装配静力–接触–预应力模态–谐响应–结构改型闭环，补齐动力学与工业级装配边界（螺栓预紧与摩擦接触）仿真链条。

- **多体建模与边界设定**：在 SpaceClaim 中参数化构建 9 体装配（Al 6061-T6 带肋镂空箱型悬臂与末端载荷头 + 结构钢法兰底座 + 6×M12 螺栓；V1 总重 $27.12\ \mathrm{kg}$ ，V2 加筋后 $30.00\ \mathrm{kg}$ ，增重 $+10.6$% ），于 ANSYS Workbench 建立 `Static Structural → Pre-Stressed Modal → Mode Superposition Harmonic Response` 闭环；螺栓–法兰界面设摩擦接触（ $\mu = 0.15$ ）与 `6 × 25 kN` 螺栓预紧力（Load→Lock），施加 $2{,}500\ \mathrm{N}$ 端部静载荷及 $10\text{–}800\ \mathrm{Hz}$ 伺服旋转不平衡扫频激励（ $`m_e r = 10^{-3}\ \mathrm{kg\cdot m}`$ ，对比阻尼比 $\zeta = 0.02$ vs $0.05$ ）。
- **三网格收敛与理论双重校核（V1 基线）**：完成 15,854 / 37,234 / 83,791（SOLID187 二阶四面体）三套网格收敛，中到细差异： $`f_1`$ $1.30$%（ $140.01 \to 138.21\ \mathrm{Hz}$ ）、 $`f_2`$ $1.06$%（ $190.87 \to 188.87\ \mathrm{Hz}$ ）、 $`f_3`$ $0.15$%（ $599.50 \to 598.58\ \mathrm{Hz}$ ），谐响应峰值 $|U_z|$ 差异 $\le 0.28$%；对比 Rayleigh 悬臂解析解（基频 $182.5\text{–}193.3\ \mathrm{Hz}$ ，静挠度 $0.322\ \mathrm{mm}$ ）与螺栓多体 FEM（ $138.21\ \mathrm{Hz}$ ，静变形 $0.8469\ \mathrm{mm}$ ），定量揭示法兰螺栓连接柔性；由共振峰半功率带宽（-3 dB）反算阻尼比 $`\zeta_{\mathrm{est}} = 0.0206 / 0.0509`$ （与输入 $0.02 / 0.05$ 一致，共振振幅下降 $2.50\times$ ）。
- **抗共振结构改型闭环（V1 → V2 细网格对比）**：通过加厚悬臂壁厚（ $8 \to 11\ \mathrm{mm}$ ）、增设 2 道内隔板与 $175\ \mathrm{mm}$ 根部翼型加强筋（质量 $+10.6$% ），使 $`f_1`$ 提升至 $166.52\ \mathrm{Hz}$ （**+20.5%**）、 $`f_2`$ 提升至 $235.95\ \mathrm{Hz}$ （**+24.9%**）、 $`f_3`$ 提升至 $697.49\ \mathrm{Hz}$ （**+16.5%**），静力最大变形由 $0.8469$ 降至 $0.6011\ \mathrm{mm}$ （**-29.0%**）；在 V1 一阶弯曲（ $138.2\ \mathrm{Hz}$ ）与三阶扭转（ $598.6\ \mathrm{Hz}$ ）危险频点处，端部动位移 $|U_z|$ 分别衰减 **90.5%**（ $4.869 \to 0.460\ \mathrm{mm}$ ）与 **87.1%**（ $10.408 \to 1.346\ \mathrm{mm}$ ）。

![2A-1 装配体应力与模态振型三维云图对比](assets/equip_2a1_3d_panel.png)

![2A-1 三网格收敛与 V1/V2 模态频率提升对比](assets/equip_2a1_convergence_modal.png)

![2A-1 V1 vs V2 谐响应扫频 FRF 与共振衰减曲线](assets/equip_2a1_frf_v1_vs_v2.png)

---

### 五、 热–结构耦合拓扑优化（温度梯度下热致变形控制）

> **定位**：毕设第 8 章配套二维验证专题（复现 Ooms 等 2023，独立于项目三 FCBGA 与项目四悬臂装配），从拓扑优化与精确伴随层面研究温度梯度下的热致变形抑制。

- 在稳态传热 + 线弹性顺序耦合框架下推导伴随灵敏度，同设计状态复现 Ooms 等（2023）算例的位移/柔度误差约 $10^{-10}$ （解析灵敏度与参考对照约 $10^{-8}$ ），在结构柔度不超过纯力学基线 1.10 倍（C2 工况 1.05 倍）的约束下抑制温度梯度引起的热致变形。
- 滤波后平方位移目标降低 **28.3%**，二值化清晰化复算后降低 **19.0%**（**RMS 热位移降低 15.3%**）；MMA 对偶子问题改用投影牛顿法后，完整 80×40、60 步优化总墙钟时间提速约 **4.8–5.0 倍**。

---

## 技能栈与工程方向

- **仿真与建模**：ANSYS（Fluent / Mechanical / APDL / Workbench / SpaceClaim）、COMSOL Multiphysics、MATLAB（有限元与离散伴随）、SolidWorks / UG NX / AutoCAD
- **编程与科学计算**：Python（PyTorch、NumPy、SciPy、Matplotlib、Fluent/Workbench 批处理自动化）、Git / Linux 工作流
- **工程与现场实践**：2 年中芯国际（深圳）刻蚀设备工程师（Mattson A2 / LAM / KLA 装机验收、Chiller 与冷却水路检修与改良、真空/RF/MFC 硬件维护、SPC / DOE 根因闭环）
