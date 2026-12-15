# Yu Rong · 热流体 CFD · 封装热–力 FEA · 拓扑优化 · Physics–ML 作品集

> 悉尼大学 机械工程（计算力学）硕士（2026.12）｜中芯国际（SMIC 深圳，2022.08–2024.07）2 年半导体刻蚀设备工程经验  
> 关注方向：**CAE 结构动力学与热–力耦合仿真 · 液冷与热管理 CFD · 半导体 / 精密设备研发与仿真**  
> [English Version](README.en.md) · [流热旗舰仓库 `thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)（[中文导读](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/README.zh-CN.md)）

---

## 核心亮点与项目全景

- **流热耦合拓扑优化与 AI 成本审计**：在 MATLAB 中实现二维流热耦合有限元与精确离散伴随（2D Fluent 复核目标温升 **-28.50%**），并对 PyTorch 代理进行全成本盈亏平衡审计（[`thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)）。
- **三维液冷 CFD 与多工况对标**：使用 ANSYS Fluent 2024 R1 完成铜微通道冷板 3D 共轭传热三网格收敛（**GCI ≤ 0.62%**）、6 工况文献对标及三维流场/热场切片分析。
- **封装热–力 FEA 交叉校核**：复现 FCBGA 裸封装翘曲实验，APDL / Workbench / COMSOL 交叉一致至 5 位有效数字，标定有效无应力温度至 **81.0 °C** 并完成 50 W 工作态耦合分析。

本作品集围绕**电子器件热管理、封装热–力可靠性与精密结构热–力耦合优化**展开，分为两条各自独立的工程主线：

<table>
  <tr>
    <th width="50%" align="left">主线一：液冷散热端（流场 · 共轭传热 · Physics–ML）</th>
    <th width="50%" align="left">主线二：封装热–力 FEA 与热–结构拓扑（翘曲 · 热致变形控制）</th>
  </tr>
  <tr>
    <td valign="top">
      <p><b>一、<a href="#一-流热耦合冷却流道拓扑优化与全成本评估开源旗舰仓库">2D 流热耦合拓扑优化与全成本审计</a></b><br/>
      <code>MATLAB FEM/离散伴随</code> · <code>PyTorch</code> · <code>2D Fluent</code><br/>
      Fluent 复核温升 <b>-28.50%</b> · R3 热启动 223→44 次 · 14 项全测<br/>
      仓库：<a href="https://github.com/Excalibursoran/thermofluid-forced-to">thermofluid-forced-to</a> · <a href="https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md">ML 管线</a> · <a href="#一-流热耦合冷却流道拓扑优化与全成本评估开源旗舰仓库">详情</a></p>
      <p><b>二、<a href="#二-微通道冷板三维共轭传热与多工况文献对标ansys-fluent-2024-r1">3D 微通道冷板 CHT 与多工况对标</a></b><br/>
      <code>ANSYS Fluent 2024 R1</code> · <code>μ(T)</code> · <code>三网格 GCI</code><br/>
      GCI<sub>21</sub> ≤ 0.62% · 6 工况对标 · Re 226 RMS 2.40% · <a href="#二-微通道冷板三维共轭传热与多工况文献对标ansys-fluent-2024-r1">详情</a></p>
      <sub><i>边界说明：项目一与项目二同属液冷散热方向，各自独立建模（项目二未采用项目一的拓扑流道）。</i></sub>
    </td>
    <td valign="top">
      <p><b>三、<a href="#三-fcbga-封装热力翘曲有限元复现公开文献复现">FCBGA 封装热–力翘曲有限元复现</a></b><br/>
      <code>ANSYS APDL/WB</code> · <code>COMSOL</code> · <code>50 W 工作态耦合</code><br/>
      多求解器 5 位有效数字一致 · T<sub>eff</sub> = 81.0 °C · 翘曲降 43.9% · <a href="#三-fcbga-封装热力翘曲有限元复现公开文献复现">详情</a></p>
      <p><b>四、<a href="#四-热结构耦合拓扑优化温度梯度下热致变形控制">热–结构耦合拓扑优化（二维方法验证）</a></b><br/>
      <code>MATLAB 顺序热–力伴随</code> · <code>投影牛顿 MMA</code><br/>
      复现 Ooms (2023) 至 10<sup>-10</sup> · D<sub>th</sub> <b>-28.3%</b> · MMA 提速 4.8–5.0× · <a href="#四-热结构耦合拓扑优化温度梯度下热致变形控制">详情</a></p>
      <sub><i>边界说明：主线内各项目聚焦不同结构尺度与载荷场景，各自独立建模。</i></sub>
    </td>
  </tr>
</table>

---

## 主线一：液冷散热端（流场与共轭传热）

### 一、 流热耦合冷却流道拓扑优化与全成本评估（开源旗舰仓库）

> **仓库与贡献边界**：[`Excalibursoran/thermofluid-forced-to`](https://github.com/Excalibursoran/thermofluid-forced-to)（含 `v1.8.0-dev-backoff` 论文基线与 `v1.8.1-dev-review` 审查补丁）。本人主导问题建模、代码实现、预注册实验与结果分析；早期求解器脚手架参考过 Codex 原型，Claude 协助代码审查与文档校核（详见仓库贡献说明）。

本项目面向二维常物性强制对流散热拓扑优化，按三大核心模块组织：

1. **有限元求解与精确伴随**（[`src/physics/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/physics/README.md)、[`src/ns/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/ns)、[`src/opt/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/opt)）
   - 在 MATLAB 中实现二维 Stokes–Brinkman 流动与守恒型对流扩散耦合有限元程序、全链精确离散伴随、Navier–Stokes–Brinkman 牛顿/弦法求解器（验证至 $`Re_D = 15.7`$ ）及自写 MMA 优化器。
   - **验证面板**：移植回归复现参考快照（目标 $J$ 相对差 $\le 10^{-14}$ ，梯度、压降与状态场逐位一致）、Stokes 与全链二阶泰勒梯度斜率 $\approx 2.00$ 、`testThermalConsistency` 同流场双热算子结果逐位一致（14/14 自动化测试通过）；以 **2 倍直通道压降为上限约束**，清晰化复算目标温升比直通道低 **28.3%**、比最佳手绘通道低 **12.5%**（ANSYS Fluent 2D 共轭传热复核分别为 -28.50% 与 -12.66%）。
2. **Physics–ML 混合代理与跨条件布局预测**（[`ml/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/ml/README.md)、[`src/r3/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/r3)）
   - 基于 MATLAB `pyenv` 进程内调用 PyTorch（CPU）推理，测试覆盖条件 U-Net 闭环代理、NS 初值预测 InitCNN，以及 95 工况（64 训练 + 16 测试 + 15 切片）下 POD+GP 与 8 折 7 通道 U-Net 跨条件布局预测。
   - 跨条件布局预测将测试集 16 工况的中位求解次数从冷启动优化的 **$223$ 次** 降至非 ML 64 样本数据库的 **$52.5$ 次**、CNN 热启动的 **$44$ 次**（13/16 测试工况修复后中位目标差距 0.078%）。
3. **全成本–收益审计与失败机理**（[`src/loop/`](https://github.com/Excalibursoran/thermofluid-forced-to/blob/main/src/loop/README.md)、[`src/tests/`](https://github.com/Excalibursoran/thermofluid-forced-to/tree/main/src/tests)）
   - 将数据生成成本 $`C_{\text{data}}`$ 、训练成本 $`C_{\text{train}}`$ 与等效求解折算（ $`n_{\text{true}} + r \cdot n_{\text{skip}}`$ ）纳入统一审计，给出盈亏平衡条件：

   ```math
   N^{*} = \frac{C_{\text{data}} + C_{\text{train}}}{\bar{C}_{\text{base}} - \bar{C}_{\text{ML}}}
   ```

   - 揭示闭环代理失稳机理：闭环内压降估计漂移使 MMA 误判约束可行域并过度消耗体积分数，引入约束回退后仍无法收口（实验 B 为 `0/48` 收敛；实验 B′ 为 `0/12`，全阶对照为 `12/12`）；循环外 CNN 相对 64 样本数据库需 **$2{,}300\text{–}22{,}000$ 次** 新工况回本。

![流道温度场与流速对比](assets/thermofluid_channels.png)

![布局预测与全成本回本曲线](assets/thermofluid_learning_cost.png)

---

### 二、 微通道冷板三维共轭传热与多工况文献对标（ANSYS Fluent 2024 R1）

基于 Qu & Mudawar（2002）平行直微通道铜冷板对称单元（铜基板–水冷微通道–聚碳酸酯盖板），在 ANSYS Fluent 2024 R1 中建立三维共轭传热（CHT）模型，采用分段线性温度相关水黏度 $\mu(T)$ 、SIMPLE 耦合及动量/能量二阶迎风格式（压力二阶），完成三网格收敛性与 **6 工况（ $100/200\ \mathrm{W/cm^2}$ ， $Re = 226\text{–}1454$ ）** 文献对标：

- **三网格收敛性（ $Re = 890,\ 100\ \mathrm{W/cm^2}$ ， $`r_{32}=1.311,\ r_{21}=1.297`$ ）**：在 111,780 / 252,000 / 550,095 全正交结构化 Hex8 网格下，压降（中网格 252,000 下为 $33.35\ \mathrm{kPa}$ ）、水温升（ $10.68\ \mathrm{K}$ ）、加热底面峰值温升（ $50.55\ \mathrm{K}$ ）与末测点 TC4 温升（ $42.14\ \mathrm{K}$ ）**全部单调收敛**；Celik（2008）不等比 **$`\mathrm{GCI}_{21} \le 0.62`$%**（压降 $0.62$% 、加热底面峰值温升 $0.44$% 、TC4 温升 $0.52$% ）。全 6 工况能量净不平衡 $\le 0.000014$% ，出口水温升与手算焓流误差 $\le 0.015\ \mathrm{K}$ 。
- **多工况对标与偏差分析**（数字化提取原文 Fig. 4(b) 与 Fig. 7(a)/(b)）：
  - **热电偶测温对标**：按单点温升偏差 $\le 10$% 判据，低流速 $Re = 226$ （水温升 $42.05\ \mathrm{K}$ ）**4 个测点全部通过**（RMS 偏差 **2.40%**，最大单点偏差 3.99%）；随流速与热流升高，各工况偏差增大（ $Re = 890$ 通过 `2/4`，RMS 9.78%；`q200_Re442` 通过 `3/4`，RMS 9.78%；高流速 `Re=1454`、`Re=864`、`Re=1220` 为 `0/4`，0/4 三工况 RMS 14.0%–15.7%，含 $Re=890$ 在内的未全达标工况单点偏差 +2.9% 至 +19.7%）。在 $Re = 890$ 下，Fluent 温度曲线与原文作者数值解相差 $\le 1.6\ \mathrm{K}$ ，两者均高于实验值。偏差候选来源包括黏度处理差异（原文按平均温度取定值 vs 本模型局部 $\mu(T)$ ）、底面三条 1.6 mm 空气深槽几何简化及读图/热电偶测量误差（合成约 $\pm 0.5^\circ\mathrm{C}$ ）。
  - **压降与局部损失量级**：相近 $Re$ 下（ $864$ vs $890$ ）， $200\ \mathrm{W/cm^2}$ 通道压降（ $25.30\ \mathrm{kPa}$ ）低于 $100\ \mathrm{W/cm^2}$ （ $33.35\ \mathrm{kPa}$ ），体现水温升高带来的黏度下降；原文数值总压降与 Fluent 通道压降之差在各自热流系列内随 $Re$ 递增（ $100\ \mathrm{W/cm^2}$ ： $+1.25 / +4.03 / +11.37\ \mathrm{kPa}$ ； $200\ \mathrm{W/cm^2}$ ： $+3.63 / +4.64 / +8.40\ \mathrm{kPa}$ ），其中高 $Re$ 工况（ $Re \ge 864$ ）折算动压头倍数为 $1.0\text{–}1.2$ ，与集管进出口突缩/突扩局部损失（Eq. 18–22）量级一致；低 $Re$ 下 $Re = 226,\ 890$ 的通道压降高于实测总压降，受黏度模型差异与低压差测量不确定度影响。

![冷板全 6 工况热电偶线温度对比](assets/coldplate_fig7_all6.png)

![冷板通道压降与 Fig. 4b 总压降对比（a）及动压头归一化局部损失系数 Keff（b）](assets/coldplate_fig4_dp_vs_re.png)

![冷板中截面温度/速度发展（a/b）与出口速度/温度边界层切片（c/d）（均采用非等比例坐标展示；实际通道截面 231×713 μm）](assets/coldplate_3d_midplane_outlet.png)

![100 W/cm² · Re 890 vs 200 W/cm² · Re 442 截面温度场对比](assets/coldplate_100_vs_200_contours.png)

---

## 主线二：封装热–力 FEA 与热–结构拓扑（翘曲 · 热致变形控制）

### 三、 FCBGA 封装热–力翘曲有限元复现（公开文献复现）

针对 FCBGA 封装（复现 Shih et al. 2023 **裸封装**球阵列区翘曲实验），开展有限元建模、多求解器交叉验证、无应力温度标定及工作态热–力耦合分析：

- **多工具交叉校核**：结合 ANSYS APDL / Workbench 批处理与 COMSOL Multiphysics 手工建模对照，底面最大向下翘曲及角点 $(19.3,\ 19.3,\ 0)$ 处结果在 COMSOL 与 APDL 间保持 **5 位有效数字一致**，APDL 与 Workbench 偏差 -0.07%。
- **参数标定与敏感性分析**：以文献实测裸封装球阵列区 P-V 翘曲 $122\ \mu\text{m}$ 为基准，将有效无应力温度标定至 $`T_{\text{eff}} = 81.0^\circ\text{C}`$ （文献名义值 $150^\circ\text{C}$ 在 COMSOL 点 $(19.3,\ 19.3)$ 对应 $286.9\ \mu\text{m}$ ，APDL 为 $286.7\ \mu\text{m}$ ），并量化基板面内热膨胀系数（±10% 对应 $`T_{\text{eff}} \in [75.8,\ 87.5]^\circ\text{C}`$ ）的敏感性。
- **工作态热–力耦合（COMSOL 建模）**：在 $50\ \text{W}$ 芯片热源与顶面等效对流工况下，芯片结温 $54.16^\circ\text{C}$ 、阵列区翘曲降至 $68.49\ \mu\text{m}$ （较室温 $122.02\ \mu\text{m}$ 降低 **43.9%**）。

![FCBGA 翘曲云图对比](assets/fcbga_warpage_contours.png)

![FCBGA 标定与敏感性](assets/fcbga_calibration.png)

---

### 四、 热–结构耦合拓扑优化（温度梯度下热致变形控制）

作为毕设第 8 章二维方法验证专题（复现 Ooms 等 2023 算例），在稳态传热 + 线弹性顺序耦合框架下推导伴随灵敏度，研究温度梯度下的热致变形抑制：

- 同设计状态复现 Ooms 等（2023）算例的位移/柔度误差约 $10^{-10}$ （解析灵敏度与参考对照约 $10^{-8}$ ），在结构柔度不超过纯力学基线 1.10 倍（C2 工况 1.05 倍）的约束下抑制温度梯度引起的热致变形。
- 滤波后平方位移目标降低 **28.3%**，二值化清晰化复算后降低 **19.0%**（**RMS 热位移降低 15.3%**）；MMA 对偶子问题改用投影牛顿法后，完整 80×40、60 步优化总墙钟时间提速约 **4.8–5.0 倍**。

![热–结构耦合拓扑构型、温度与热位移场及 MMA 收敛历程](assets/thermoelastic_topology_fields.png)

---

## 技能栈与工程方向

- **仿真与建模**：ANSYS（Fluent / Mechanical / APDL / Workbench / SpaceClaim）、COMSOL Multiphysics、MATLAB（有限元与离散伴随）、SolidWorks / UG NX / AutoCAD
- **编程与科学计算**：Python（PyTorch、NumPy、SciPy、Matplotlib、Fluent/Workbench 批处理自动化）、Git / Linux 工作流
- **工程与现场实践**：2 年中芯国际（深圳）刻蚀设备工程师（Mattson A2 / LAM / KLA 装机验收、Chiller 与冷却水路检修与改良、真空/RF/MFC 硬件维护、SPC / DOE 根因闭环）
