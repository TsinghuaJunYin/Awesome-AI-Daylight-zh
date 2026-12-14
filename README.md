# Awesome AI 光照与采光预测

**Daylight & Illumination · Papers · Code · Datasets · Insights**

采光预测从参数代理扩展到照度场、稀疏传感和年度性能，并进入开窗设计与照明控制。几何、天气与遮挡表示影响跨场景能力，逐时阈值和眩光风险影响最终决策。

[网页阅读](index.html) · [研究洞见](docs/insights.md) · [专题综述](docs/research-brief.md) · [论文详解](docs/evidence.md) · [CSV](data/papers.csv) · [JSON](data/papers.json)

[![以链式多任务连接采光指标](assets/figures/mtl-light-df-chain-2026-fig-02.png)](assets/figures/mtl-light-df-chain-2026-fig-02.png)

**以链式多任务连接采光指标。** 房间深度、窗宽和窗高输入分阶段回归链，前序指标的预测值继续参与后序预测。

图2 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**研究资源：** [数据与指标](docs/benchmarks.md) · [作者代码与实现](docs/software.md) · [来源索引](docs/by-source.md)

## Contents · 目录
- [最新进展](#最新进展)
- [Research Insights](#research-insights)
- [论文：按方向分类、按公开时间倒序](#papers--按公开时间倒序)
  - [综述](#综述)
  - [物理基础与评价指标](#物理基础与评价指标)
  - [照度场与年度预测](#照度场与年度预测)
  - [稀疏传感与多模态](#稀疏传感与多模态)
  - [设计优化与照明控制](#设计优化与照明控制)
  - [城市阴影与环境光](#城市阴影与环境光)
- [来源索引](#来源索引)
- [数据集与评价](#数据集与评价)
- [代码、模型与数据](#代码模型与数据)

## 最新进展


- **2026-12-13：** 增补3张有来源及许可标注的论文原图，连接方法、结果与评价解读。

- **2026-12-11 · 测量与决策：** 整理20项照度、眩光、遮阳和设计优化研究；分别记录模拟样本、HDR测量、人员、整日天气留出和控制阈值的评价单位。

- **2026-12-11：** 新增七篇预印本，覆盖深度与面光源、自适应光照诊断、概率天空预报、双向融合、语义光源编辑及测量锚定HDR；七条洞见连接辐射测量、光源身份与采光决策。

- **2026-12-10：** 新增五项研究，覆盖可微眩光设计、指标显著性、多曝光天空、天空—辐照度联合预报及代理引导的光源/材质拟合；五条洞见连接物理参数、光环境边界与遮阳决策。

- **2026-12-10：** 新增十项研究，覆盖解析筛选、约束遮阳搜索、窗形、光井、改造排序及光谱校准；新增六条洞见，连接搜索预算、可行域和运行评价。

- **2026-12-10：** 新增十二项研究，覆盖图表征、现场校准设计、视觉分类、动态眩光与光谱暴露；新增六条洞见，连接几何、反馈和人员评价。

- **2026-12-10：** 新增十项研究，覆盖反射器排序、课堂Pareto分类、围护结构分级复核、百叶决策、办公室嵌入式调光与热光控制；六条新洞见连接模拟预算、物理复核与现场运行收益。

- **2026-12-10：** 新增十项研究，连接空间HDR眩光、跨气候/人员划分、多模态预测、区间不确定性与闭环遮阳；补充场景、时间块、物理量纲和控制终态比较。

- **2026-12-10 · 多任务与遮挡表达：** 加入[MTL-Light](https://doi.org/10.3390/buildings16102025)的折外链式DF预测与[SegFormer DF](https://arxiv.org/abs/2610.33737)的逐窗贡献、遮挡编码及阈值评价。

* [2026.12] [Modeling global vertical solar illuminance on building façades using adaptive neuro-fuzzy inference systems under all-sky conditions](https://doi.org/10.1016/j.enbuild.2026.118361) · *Energy and Buildings* 
  以DNI、DHI与立面入射角余弦直接估计四朝向竖直照度；2024年训练，2019–2023及2025六年记录独立评价。

* [2026.12] [Geometrical levels of detail for indoor daylight simulation: An aperture-aware definition](https://doi.org/10.1016/j.buildenv.2026.115367) · *Building and Environment* [Dataset](https://doi.org/10.4121/aea693b6-6626-4862-a09c-2d4d0753d6f2) [Code](https://doi.org/10.4121/aea693b6-6626-4862-a09c-2d4d0753d6f2)
  以面积加权立体角按窗面遮挡确定室内细节；两房间中，最简几何相对完整模型的年度光照高估上限为工作面41%、头部方向77%。

* [2026.12] [Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit](https://doi.org/10.1016/j.buildenv.2026.115357) · *Building and Environment* 
  联合优化平面和窗，以 EnergyPlus 评估能耗、热舒适与采光目标。

## Research Insights

### 1. 几何与空间：让表示响应明确的设计变化

- **几何表示与窗贡献。** 一般平面CNN/GAN将平面映射为采光结果，[MHF](https://doi.org/10.1016/j.enbuild.2026.117541)进一步编码隔墙场，多窗DA研究揭示了年度汇总与窗口组合之间的联系。几何表示和时间汇总各自控制着模型能够表达的信息。

  分别测试新隔墙、凹形空间、外部遮挡和窗口组合，再固定逐时物理序列研究年度压缩，可以定位泛化误差的来源。按变化类型组织测试集，也能帮助选择适合设计编辑的输入表示。

  [SegFormer DF研究](https://arxiv.org/abs/2610.33737)先预测每扇窗的DF贡献，再在后处理中组合，并以连续DF、阈值面积和低DF区域分别评价。它与多窗年度DA研究共同提示了一条表示选择：保留可组合的传输量，再按任务定义生成最终指标。

  按整栋源建筑留出，分别改变窗组合、阳台遮挡及材料参数，并追踪局部误差怎样进入面积和房间均值，可以定位决策敏感区域。训练中阈值附近样本的配置，也可作为独立变量，与均匀采样比较；各区域使用自己的房间数和评价mask。


[![沿预测链观察特征贡献变化](assets/figures/mtl-light-df-chain-2026-fig-13.png)](assets/figures/mtl-light-df-chain-2026-fig-13.png)

**沿预测链观察特征贡献变化。** MTL-Light的SHAP分布图依次展示基础几何特征，以及加入前序Mean、Min、Max预测后的解释。颜色、贡献方向和阶段身份共同描述模型中的信息流，可连接到几何扰动实验。

图13 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **图结构、算子与光源距离。** [CUGERLight](https://doi.org/10.1016/j.buildenv.2025.114141)将空间、表面、玻璃与二面角写入图，MHF则用隔墙场描述室内组织。两种表示提供了不同的几何与光学信息接口。

  固定几何、天气和训练预算，分别消融拓扑、角度与材料，再采用整房间留出，可以定位各类特征的收益。结合方程残差和照度输出评价，还能观察表示先验与物理约束怎样共同影响学习。

  [eCAADe图代理](https://doi.org/10.52842/conf.ecaade.2026.1.381)比较同质传感网格与窗—传感异质图，并为五种消息传递算子分别调参；[物理嵌入图模型](https://doi.org/10.1016/j.buildenv.2025.114141)则把表面空间关系接入采光表示。可固定房间、DF标签和总搜索次数，交叉节点语义、关系特征及算子，再以整间房、旋转、缩放和网格密度分别留出。联合记录误差与运行方差，可以判断几何关系在怎样的测试变化中提供稳定收益。

  [RoomLight](https://arxiv.org/abs/2609.28300)联合表示HDR辐亮度与深度，[AEGIR](https://arxiv.org/abs/2606.28635)显式拟合面光源的范围和方向分布。两种路线都把光源空间位置带入传输，适合研究窗边、灯下和房间深处的照明变化。

  可固定房间、材质和总发光量，逐步改变发光面距离与面积，再比较远场图、深度全景和面光源。空间照度、软阴影、观察点亮度与光源参数误差共同计分，让表征选择对应具体的设计尺度。


[![从世界坐标建立窗相关的局部表示](assets/figures/dayann-workflow-2026-fig-04.png)](assets/figures/dayann-workflow-2026-fig-04.png)

**从世界坐标建立窗相关的局部表示。** DayANN将坐标原点平移到窗中心线，图中保留平移前后的样点对应；方法进一步按房间宽、深归一化。坐标定义和几何尺度共同确定代理的输入表示。

图4 · Zeynep Keskin Tang et al. · [Paper](https://www.mdpi.com/2076-3417/16/6/2757) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **开口、遮挡与参数敏感性。** [孔口感知GLoD](https://doi.org/10.1016/j.buildenv.2026.115367)与几何材料扰动研究展示了模拟标签对输入细节的敏感性；点云到采光流程中，sDA、ASE与局部UDIa呈现不同的误差分布。

  按照窗、遮挡和材料对目标输出的贡献分配建模资源，并同时检查工作面与视向，可以提高标签与部署几何的一致性。将重建误差和代理误差分阶段记录，有助于决定先改几何还是先改模型。

  [十种窗形](https://doi.org/10.15627/jd.2026.29)在固定WWR下比较采光、照明能耗和视野；[图书馆光井](https://doi.org/10.15627/jd.2026.33)将平面位置连到高窗与光棚。可保持玻璃面积、透射率和天气，交叉开口高度、横竖分割及进深位置，按深区、窗区和视点分别评价。把这些变量接入几何代理后，能够测试它对相同面积下光分布差异的表达能力。

  [Metric Saliency](https://arxiv.org/abs/2607.21562)通过同一光传输过程分别计算UGR和平均亮度的参数导数，反射热点与大面积表面因目标不同而获得不同排序。可先按材料可行区间、制造公差及参数单位定义扰动，再比较归一化导数、有限差分和Morris筛选。对排名前k的参数实施独立小步修改，记录实际指标变化；跨视点和天空重复，可以形成“目标—参数—视点”敏感性表，用于分配后续仿真和传感预算。

[![用特征交互解释几何与输出的联系](assets/figures/mtl-light-df-chain-2026-fig-15.png)](assets/figures/mtl-light-df-chain-2026-fig-15.png)

**用特征交互解释几何与输出的联系。** SHAP交互图展示房间深度、窗几何与前序预测值的联合关系，支持在模型范围内分析设计变量。

图15 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. 光度接口：连接中间表征与建筑指标

- **辐亮度与链式信息流。** [RadioGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/58cbe393b4254da8966780a40d023c0b-Abstract-Conference.html)约束辐亮度与物理渲染残差，GLOW处理移动近场光互反射，LiMo恢复时空HDR探针。它们提供了从视觉表示到环境光场的不同路径。

  固定几何与材料，将恢复的光场转为工作面lux和视向DGP，再分别报告图像质量与光度误差，可以评价这些表示对建筑任务的价值。对曝光、光源移动和高亮尾部进行扰动，也有助于定位校准需求。

  [MTL-Light](https://doi.org/10.3390/buildings16102025)把同一DF场的Mean、Min、Max与DFdepth依次连接，训练阶段用折外预测构造前序特征，测试阶段传递已训练模型的输出。它提供了一个具体接口：全局统计如何帮助极值和阈值相关目标，以及前序误差如何沿链传播。

  固定数据划分、输入参数和调参预算，比较独立目标、并行多输出与不同链顺序，再对前序预测施加可控扰动，可以定位共享信息带来的收益。将极小值误差、首段达标深度和方案排序联合记录，也能研究链式学习对设计决策的作用。


[![按单位与目标阅读变量关联](assets/figures/mtl-light-df-chain-2026-fig-05.png)](assets/figures/mtl-light-df-chain-2026-fig-05.png)

**按单位与目标阅读变量关联。** 相关矩阵同时保留房间深度、窗高、窗宽与Mean、Min、Max、DFdepth。前三个DF统计量以百分比表示，达标深度按米计；变量关联可与后续链式预测的输入顺序联合阅读。

图5 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **受控编辑与语义光源。** [Artisan3D](https://arxiv.org/abs/2612.14445)把亮斑、边缘、局部色块和材料组织为四组歧义，用工具、技能及逐视图核验选择下一步。建筑光环境中的一块亮面可以关联反照率、直射光和反射路径，连续编辑为这些解释提供可检查的响应。

  可为同一位置分别调整灯源、材质和遮挡，保存各视图差图及照度响应；固定工具调用和渲染预算，比较规划、专业技能及物理拟合的收益。由此把语义判断连接到可测的光照变化。

  [HoliLight](https://arxiv.org/abs/2612.02776)用ASG光源参数连接光照理解、环境图生成和重照明，并用九球渲染损失约束输出光照。一个灯源因而可以跨照片、全景与编辑结果保持对应关系。

  可按“改变方向—调整强度—关闭局部光源”的顺序编辑，固定材质与相机，同时记录ASG参数、环境图积分和工作面照度。按源全景分组后再生成裁剪，能够把连续控制、表示一致性和数据划分放入同一实验。

### 3. 观测与预测：共同说明光谱、天空和时间信息

- **观测预算与预测步长。** [Transformer与扩散光场恢复](https://doi.org/10.1016/j.buildenv.2024.112163)和Kriging–Markov利用稀疏观测估计照度场，传感位置、观测时刻与预测跨度分别规定了任务可用信息。

  统一传感点数、历史长度和天气输入，比较空间恢复与后续时刻预测，并联合记录采集成本和端到端延迟，可以形成实际部署的选择依据。改变传感点位置与房间几何，还能检验配置与模型之间的协同。

  [FarSky](https://arxiv.org/abs/2608.11254)将同站区同一天的相机—辐照度记录分配到同一子集，PVOT与METAS分别保留60天和28天测试。这样的分组保留了共同云层事件的身份，也让相机变化与天气变化能够分开分析。

  可在原有多云筛选分布之外加入完整晴天，再保持集合规模和预测时域一致，评价概率校准、突变检出和遮阳动作次数。按天气事件统计收益，有助于选择适合运行场景的预报模型。

  [SolCloudLLM](https://arxiv.org/abs/2609.11135)在SIRTA用2分钟一步预测GHI，在SKIPP’D用1分钟一步预测PV；同样的16/32/64步对应不同分钟数和物理目标。双向融合的作用可以在共同的时间尺度上重新比较。

  可固定真实提前量、输入历史及骨干预算，再按晴天、多云和突变分层，比较视觉与数值融合。将GHI预报接入同一采光模型，继续记录室内照度、眩光越界和执行延迟，建立从外部观测到室内动作的时间链。

- **光谱、测量平面与视向。** [空间—光谱感知仪器](https://doi.org/10.1016/j.buildenv.2026.114364)提供同步HDR与光谱观测，夜间m-EDI制图使用光谱加权照度，竖直照度ANFIS则估计室外立面量。输入与输出单位直接决定数据对齐方式。

  建立联合模型时固定测量面、视向、时段和光谱权重，再逐项评价视觉照度、辐射和光谱刺激，可以把任务间的共享信息组织清楚。同步观测也为跨传感器校准提供了具体接口。

  [18人办公室实验](https://doi.org/10.1016/j.jobe.2026.116225)分别考察纸面水平照度与VDT竖直照度，玻璃谱型研究加入光谱差异和sCDA目标。测量面、视觉任务与光谱权重共同描述了具体光环境。

  在相同photopic照度下比较玻璃谱型，再按CIE计量定义报告视向和时间条件，可以研究视觉与光谱刺激的联动。独立任务表现和人员反馈有助于将这些差异接入空间使用评价。

  [八种代表性窗谱](https://doi.org/10.1016/j.buildenv.2026.114708)在相同可见波段平均透射率下比较全年日光的颜色及M/P响应，[Sapporo眼部暴露](https://doi.org/10.1016/j.buildenv.2026.115046)纳入视向、深度、季节和天气，[瞳孔实验](https://doi.org/10.1016/j.buildenv.2026.114469)提供固定亮度及mel-EDI的受控条件。可将窗谱、空间传输和活动视向串联，分别报告工作面采光、眼部m-EDI、持续时长及颜色质量，再用配对瞳孔和主观测量评价生理响应。


[![沿测量时间分别校核照度、温度与湿度](assets/figures/classroom-pareto-mlp-2026-fig-06.png)](assets/figures/classroom-pareto-mlp-2026-fig-06.png)

**沿测量时间分别校核照度、温度与湿度。** 现场与模拟结果以lux、摄氏度和相对湿度百分比分别绘制，并保留测量时刻。每个物理量独立比较，可将标签来源、校准误差与后续代理评价连起来。

图6 · Jin Yan et al. · [Paper](https://www.mdpi.com/2075-5309/16/8/1566) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **高风险事件与HDR校准。** [XGBoost反射眩光代理](https://doi.org/10.1016/j.buildenv.2026.114621)快速估计DGP，相关综述则组织了几何、反射与人体感知的验证问题。低太阳高度和较大反射立体角提供了明确的压力场景。

  在这些场景中分别记录阈值漏报、误报和独立感知结果，再用SHAP提出候选干预，可以把代理解释连接到立面调整。对干预后的几何重新模拟，能够检验特征贡献与实际改善之间的关系。

  [体育馆多光谱校准](https://doi.org/10.15627/jd.2026.23)分别调整通道边界与因子，校准后垂直照度误差为−0.4%至+1.5%。可结合已有窗谱与眼部暴露研究，先在电照明下留出灯具和测点，再加入日光混合比例、窗透射谱和视向。各层同时记录照度、光谱、CS及m-EDI误差，能识别校准参数的适用范围，并为光谱代理建立明确标签。

  [UniHDR](https://arxiv.org/abs/2611.40149)在未剪切像素处锚定线性测量，对高亮部分分别计量能量、分位数和空间误差。其全景评价还使用渲染球，把恢复出的辐亮度连接到实际光照作用。

  可固定相机响应、曝光和噪声，交叉测量锚定与高亮生成，并增加房间内的绝对光度参照。分别报告测量区偏差、高亮能量、太阳方向及照度误差，追踪HDR恢复怎样影响眩光源与采光计算。

- **多模态标签与天空边界。** [乡村医院研究](https://doi.org/10.1016/j.buildenv.2026.114663)用529条反馈比较六类模型，视觉LightGBM准确率81%，热舒适RF为62%。这为同一传感配置下的多任务比较提供了具体起点。可固定人员、时段、空间划分及调参次数，逐步加入照度、几何和多域环境信息，分别评价各任务的Macro-F1、校准及传感覆盖。特征选择放入训练折，并保存问卷条目身份，可以把采集成本与每种主观目标的增益对应起来。

  [Icarus](https://arxiv.org/abs/2603.05758)同步生成多个曝光，再融合为全天空图；512²分辨率让约0.5°太阳盘获得明确的空间表达。可共享太阳位置、云层和曝光校准，把单图模型、曝光组模型及实测HDR天空接入同一房间。分别记录太阳盘能量、积分光量、入射方向和室内照度/眩光，扫描分辨率、融合与采样预算；将晴天、遮日云和阴天各自留出，能检查生成边界怎样影响建筑性能排序。

  [FarSky](https://arxiv.org/abs/2608.11254)提供未来天空与辐照度样本，[RoomLight](https://arxiv.org/abs/2609.28300)和[HoliLight](https://arxiv.org/abs/2612.02776)提供空间或语义光源接口。可以为同一房间组织“外部天气—窗口传输—室内分布—遮阳动作”的连贯评价。

  先匹配未来时域、光路预算和动作延迟，再按完整天气事件统计照度达标、眩光越界、动作频次及光照分布的不确定性。预测误差与最终动作质量并列，有助于判断新增观测、光源表示和控制策略各自的投入价值。

### 4. 评价与物理复核：保留指标、人员与实际终态

- **运算顺序与分级复核。** [日光系数](https://doi.org/10.1177/096032718301500201)将天空亮度映射到照度，全天空模型规定天气边界，DAYSIM与五相方法处理时序和直射；多窗DA还包含阈值化与年度汇总。

  沿同一逐时物理序列，比较先组合窗口再统计与先统计单窗再组合，可以量化压缩步骤保留的信息。将组合误差按朝向和天气分层，也能帮助设计更合适的年度代理目标。

  [MOBO-Envelope](https://doi.org/10.1016/j.buildenv.2026.115340)将解析搜索、标准计算与外部模拟组织为三级路径，并复核全部789个Pareto方案。采光代理与ASE、饱和sDA的相关性各有区间，使高曝光风险与采光充足度成为可分别校准的目标。建议按模拟预算绘制代理前沿和复核前沿的超体积、可行率及排序变化，再追踪靠近sDA和ASE阈值的候选，形成“计算省在哪里、选择收益保留多少”的完整比较。


[![在统一方向的指标上比较基线](assets/figures/mtl-light-df-chain-2026-fig-08.png)](assets/figures/mtl-light-df-chain-2026-fig-08.png)

**在统一方向的指标上比较基线。** 四张雷达图分别对应DFdepth、Max、Min与Mean，比较NeuralNetTorch、LightGBM和XGBoost。图内指标已归一化为径向值越大表现越优；原始误差方向与各目标单位仍分别保留。

图8 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **眩光、虚拟体验与消眩。** [坐标条件HDR模型](https://doi.org/10.1016/j.solener.2026.115035)通过眼高图像和Evalglare建立位置相关DGP；[面部识别百叶控制](https://doi.org/10.1051/e3sconf/202675704003)则将人员不适识别接到百叶动作，再由人员判断核对终态。前者描述物理参考量，后者直接观察控制过程中的人和动作。

  在同一场景保存HDR、视向、人员反馈、百叶状态和时戳，分别计算DGP事件检出、人员不适识别及消眩成功率。让完整HDR场景留出，同时给控制器相同等待与动作预算，便能比较新增位置编码、感知信息和反馈轮次对最终体验的贡献。

  [双面教室VR](https://doi.org/10.1016/j.enbuild.2026.117249)允许控制南北窗和景观组合，[太阳入视野实验](https://doi.org/10.1016/j.enbuild.2026.118099)则以2×2光热条件同步记录问卷和生理响应。可先在VR中筛选窗洞组合，再在相同视点和任务下开展实尺度比较，保留显示标定、眼部光谱、太阳视角及热状态。满意度、眩光和年度采光各自计分，就能定位几何选择如何经由真实暴露影响人的体验。

  [可微UGR](https://arxiv.org/abs/2607.04796)把眩光源边界变成连续掩码，并让背景亮度参与梯度；中性灰光源遮罩提供保持色度的控制接口。可固定观察位置和总光量，分别扫描粗糙度、玻璃边界与遮罩自由度，联合绘制UGR、工作面照度、背景亮度和颜色变化。随后在不同天空及使用者视点复算，测量设计的可行率和最差视点，让优化目标直接连接到可使用的照明条件。

- **综合排名与事实修订。** [绘图教室改造](https://doi.org/10.15627/jd.2026.43)中C9在45组权重下居首，九方案ASE暴露仍高于10%；[固定遮阳比较](https://doi.org/10.15627/jd.2026.30)则给出窗墙比与几何共同决定的合规条件。可依次输出原始物理量、阈值可行集合和集合内排序，再对天气、占用及权重重采样。设计者能同时看到方案改善幅度、达标条件和选择稳定性。

  [AIR](https://arxiv.org/abs/2612.08726)让代理提供材质事实及光源位置，物理工具测量光强和材质，并返回不确定度。四房间、每房132训练照片与18留出视角的设置提供了清楚的比较单位。可固定几何、曝光和总代理预算，逐层加入均匀区域、材质事实与复核回路，保留每次事实修改及拟合区间。用三组新光照共同评价亮度尺度、材质与阴影，再扩展到重复运行和实测房间，研究语义先验与测量信息怎样协同消除分解歧义。


[![同时核对空间差异与误差聚合定义](assets/figures/dayann-workflow-2026-fig-09.png)](assets/figures/dayann-workflow-2026-fig-09.png)

**同时核对空间差异与误差聚合定义。** DayANN所示高误差个例并列模拟、预测与差值场。原图保留MAE标签、有正负号的格点值及房间均值；解读时将差值方向、绝对值聚合与空间分布逐项对齐。

图9 · Zeynep Keskin Tang et al. · [Paper](https://www.mdpi.com/2076-3417/16/6/2757) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 5. 设计与优化：在共同高保真预算下比较选择

- **候选排序与设计收益。** [DPPT](https://doi.org/10.1016/j.jobe.2025.113496)、采光PINN和反向开窗模型把快速预测连接到方案搜索。设计流程最终使用的是被选方案及其达标情况，阈值附近的误差因而会影响筛选和排序。

  对代理选出的候选进行独立模拟，记录达标率、排序稳定性和阈值附近的翻转，再与平均照度误差及SSIM对照，可以分析哪些模型改进最有利于设计。将重算预算优先分配给临界方案，也是一条可检验的搜索策略。

  [遗产建筑反射器研究](https://doi.org/10.1177/17442591261483172)把Spearman和Recall@TopK放进模型评价，并对高排名与随机候选补做模拟；[课堂MLP](https://doi.org/10.3390/buildings16081566)把设计池转换为Pareto类别。两种做法都把学习目标推进到“下一批模拟哪些方案”。可开展的比较是在相同标签预算下并列回归排序、Pareto分类与主动采样，统计正例召回、入选方案真实收益和每获得一个可行优解所需的模拟次数。


[![在细网格上联读分布与房间汇总](assets/figures/dayann-workflow-2026-fig-13.png)](assets/figures/dayann-workflow-2026-fig-13.png)

**在细网格上联读分布与房间汇总。** DayANN在0.1m分析网格上展示模拟UDI、预测UDI与误差场。图下房间均值与均值差单独呈现；比较设计时，将空间误差、色标和房间聚合值分别记录。

图13 · Zeynep Keskin Tang et al. · [Paper](https://www.mdpi.com/2076-3417/16/6/2757) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **原型覆盖与几何迁移。** [城市立面—房间研究](https://doi.org/10.1016/j.buildenv.2026.114971)将卡塔尼亚100个原型映射到约29,000个立面，BIM–GIS的SBI-AM提供早期采光代理。原型、映射资产和实际房间形成了不同的统计层级。

  在留出街区抽取真实房间，按朝向、遮挡与窗口构型分层复核，可以观察城市覆盖向新环境扩展的表现。将验证预算按罕见形态和高遮挡场景配置，也有助于提高原型库的代表性。

  [温室到商场多物理迁移](https://doi.org/10.1016/j.energy.2026.141159)报告了目标样本需求和从头训练误差的变化，[埃及办公形态研究](https://doi.org/10.1016/j.buildenv.2026.114614)则按性能目标选取回归器。可将两者组织成统一比较：每个目标域给相同标注预算，测试共享网络、目标专用模型、输出层微调与全量微调，并按中庭布局、窗墙比及气候整组留出。逐任务误差和入选设计收益共同揭示共享信息出现在哪个尺度。


[![用明确的几何参数界定设计空间](assets/figures/classroom-pareto-mlp-2026-fig-05.png)](assets/figures/classroom-pareto-mlp-2026-fig-05.png)

**用明确的几何参数界定设计空间。** 轴测与平面两面板共同标出教室、窗、侧墙距离和采光退距等参数。结合相同参数范围和材料条件比较代理，可把预测变化对应到明确的设计修改。

图5 · Jin Yan et al. · [Paper](https://www.mdpi.com/2075-5309/16/8/1566) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **约束、可行域与惩罚。** [树木布局研究](https://doi.org/10.15627/jd.2026.35)的ANN预测UTCI和辐射，UDI与绿视率则进入方案约束；热与辐射案例采用夏季时段。将“代理预测什么、约束检查什么、最终复核什么”列成三栏，可以把室外树荫、室内年度采光和视野要求连起来。可进一步按树种、叶季与天空状态建立独立评价组，报告约束可行率及跨季节收益，让树木数量、位置和建筑形态的共同作用落到具体设计选择。

  [曲面竖向遮阳](https://doi.org/10.15627/jd.2026.36)用五控制点和分级惩罚引导NSGA-II；[加德满都枚举](https://doi.org/10.15627/jd.2026.18)的33个非支配方案经sDA约束保留16个。可固定几何和物理调用预算，交叉统一惩罚、分级惩罚、可行性优先及约束代理。把首次可行解、可行比例、前沿覆盖和跨天气保留率一起记录，可以比较搜索效率与工程可用性。

- **耦合参数与解析筛选。** [高架车站研究](https://doi.org/10.1016/j.enbuild.2026.117928)将551栋类型调查、五站现场校准及十参数优化分层组织，[中学校形态研究](https://doi.org/10.1016/j.enbuild.2026.117501)把排数、层数与教室组织连到多目标评价，[城市—立面模型](https://doi.org/10.1016/j.buildenv.2026.115010)进一步显式化遮挡背景。可以用独立采样和耦合采样构造等预算比较，保留整个新空间作测试，并对入选方案重新模拟UDI、热舒适和能耗。将现场校准次数也计入预算，可比较一种设计规则迁移到新建筑时的成本。

  [矩形窗搜索](https://doi.org/10.15627/jd.2026.37)枚举48905个状态，再把295个候选送入Radiance。这个流程把“覆盖设计空间”和“精算候选”变成两个可控阶段。可与现有图代理共用窗洞参数、材料和天空，匹配高保真调用数，比较解析筛选、学习排序和两者串联。记录优选召回、首个合规解成本和最终复算质量，能直接评价代理怎样帮助设计搜索。


[![用现场参数分布组织采样范围](assets/figures/classroom-pareto-mlp-2026-fig-03.png)](assets/figures/classroom-pareto-mlp-2026-fig-03.png)

**用现场参数分布组织采样范围。** 现场教室参数的箱线图保留参数符号、四分位范围、均值、中位数及1.5IQR图例。将这些观测范围映射到参数化设计时，分别记录调查教室与派生模拟样本。

图3 · Jin Yan et al. · [Paper](https://www.mdpi.com/2075-5309/16/8/1566) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 6. 偏好与控制：按人员、动作和时间定义收益

- **阈值、稳健区间与现场节奏。** [SolarLab](https://doi.org/10.1016/j.energy.2026.141903)在全范围回归和500lux附近调光决策中呈现不同的模型选择；多点三年记录进一步显示窗侧与走廊侧的空间差异。

  按区域、传感位置和阈值带报告达标与动作错误，再比较过度调光和调光不足的方向，可以把统计误差连接到控制后果。将这些分层结果用于模型路由或区域化控制，是自然的后续实验。

  [散射照度区间研究](https://doi.org/10.15627/jd.2026.40)同时报告覆盖与半宽；减少天顶亮度输入时，点误差、区间宽度与覆盖呈现不同变化。[Radiance光传输](https://doi.org/10.1145/192161.192286)提供从天空与开口输入到室内分布的物理接口。

  先用同步室外—室内观测校准传输，再传播天空输入、光学参数和代理残差的不确定性。对工作面达标时长、调光次数和电耗联合评价，可以比较点值、保守分位数和区间触发三种策略。记录lux与klux、区间半宽与全宽，使每次决策对应清楚的量纲与风险预算。

  [办公室嵌入式ANN](https://doi.org/10.1038/s41598-026-58858-4)采用60秒反馈与500lx最低照度目标，四个月运行把预测、执行和电表结果连在一起。沿此思路，评价表可同时记录低照度分钟数、过度照明分布、调光跳变、人员在场时段和照明电量；再改变反馈周期与传感器位置，观察达标率和动作稳定性的变化。模型随机划分、整天留出和现场控制分别成组，可以展示从拟合到实际运行的收益传递。

- **人员反馈与迁移层级。** [HDR配对偏好研究](https://doi.org/10.1016/j.buildenv.2025.113761)包含四位受试者；遮阳干预学习构建4860个主要由模拟生成的画像，并进行单住户现场试点。画像、操作和独立人员分别提供了不同层级的信息。

  按人和完整日期留出，联合记录操作、持续使用体验与满意反馈，可以分析个性化规则在何种场景下有效。将模拟画像和现场观测分层评价，也有助于规划新增人员实验的覆盖范围。

  [三国眩光实验](https://doi.org/10.1016/j.enbuild.2026.117470)观察到日内趋势及地点差异，共享办公室的个人竖直阈值也随视向和时段变化。时间、位置与共同使用情景因此成为偏好模型的具体输入。

  按人员、完整日期和邻座组合留出，分别标注即时操作、延迟操作与满意反馈，可以刻画动态阈值。进一步比较静态规则和带时间上下文的模型，有助于评估个性化控制的收益与交互成本。

  [课堂跨气候代理](https://doi.org/10.1061/JAEIED.AEENG-2272)以气候区留一，[体育馆视觉舒适](https://doi.org/10.1177/1420326X261490703)以人员留一，[人员—灯具图](https://doi.org/10.1371/journal.pone.0358774)则将序列窗口放在各自连续时间块内。它们分别检验天气、个体与时间变化，给“泛化”提供了明确实验对象。

  采光数据可以同时保留源几何、HDR场景、日期、人员和气候标识。按这些层级逐步留出，报告各层误差、阈值事件和相对训练域的下降，再将补样预算投向变化最大的层级。这样能直接比较新增天气、几何或人员数据分别扩大了多少任务覆盖。

- **多任务共享与完整收益面板。** 白盒百叶研究评价窗传热并加入指示性采光筛选，[PV百叶VR研究](https://doi.org/10.1016/j.jobe.2026.115883)通过选择实验筛选性能约束下的设计。物理模型与用户选择分别连接能源和体验目标。

  固定能源基线、采光验证精度和人工干预条件，逐层记录物理性能、偏好与实测电耗，可以追踪设计到使用的全过程。对同一住户和时段保留成对结果，也能更清楚地评价联合收益。

  [CM-MTAN](https://doi.org/10.1016/j.buildenv.2026.114603)将平面、文字、数值与拓扑共同用于UDI、PMV、EUI和碳排，[分支CNN–LSTM](https://doi.org/10.1016/j.buildenv.2026.114378)联合表示温度、湿度与照度时序。共享表示因此可以沿模态、任务与时间三个方向分解。

  固定建筑和气候划分，比较单任务、并行共享、任务注意力及链式预测；按目标记录误差和梯度关系。再对窗墙比、遮挡和材料进行可控修改，以物理模拟复核各目标的变化方向与候选排序，把可视化解释连接到可执行设计比较。

  [模块化SVR照明](https://doi.org/10.1145/3798095)将预测开环和传感闭环放到照明需求与改造成本中比较；[Nizwa优化](https://doi.org/10.3389/fbuil.2026.1991078)同时保存点时DGP与年度UDI、cDA的变化。两者都提供了跨目标选择的具体对象。

  设计阶段保留Pareto候选和重新模拟结果，运行阶段记录照度达标、眩光、实际电耗、人工干预及校准成本。使用共同基线和同一使用时段，分别展示性能变化与经济假设，再按预算选择增加传感、改进代理或调整空间的路径。

- **固定预测器、刺激时序与控制链。** [动态百叶研究](https://doi.org/10.15627/jd.2026.20)让四种策略共享ANN接口，加权评分与穷举获得不同的采光、眩光和全年能源组合。[三状态DQN](https://doi.org/10.1038/s41598-026-67633-4)提供可调整能源—眩光权重的离散动作接口。一个直接的研究设计是固定天气、几何、预测器和动作集合，单独改变策略与奖励权重，把sDA、眩光越界时长、动作次数和电量画在同一收益面板上，再用整城市留出检验策略迁移。

  [动态眩光EEG研究](https://doi.org/10.1016/j.enbuild.2026.118222)用14种刺激、10名受试者和1896分钟记录分析强度、持续时间、变化率及遮阳行为；[多媒体教室研究](https://doi.org/10.1016/j.buildenv.2026.115154)保留任务、时段和照度波动。可按完整会话及人员留出，比较瞬时照度、变化率、暴露历史和生理信号；沿行为发生前后记录校准、误报、提前量和动作次数。固定控制器后再测试执行收益，能把识别不适与安排动作连接起来。

  [仿生膜片](https://doi.org/10.15627/jd.2026.46)通过局部辐射映射开口，在18个视点—日期—时刻条件中评价DGP；[早课遮阳](https://doi.org/10.15627/jd.2026.34)提供特定占用时段的组合设计。可把二者扩展为同一年度序列，匹配材料、开口范围与传感预算，比较固定、规则和学习策略。沿时间记录残余眩光、动作次数、延迟和照明负荷，便于研究预测准确率怎样转成实际控制价值。

  [天空—晴空指数联合扩散](https://arxiv.org/abs/2610.21795)用八帧历史预测16分钟的自然光变化，让联合辐照度头与生成天空共享信息。可将摄像头、太阳几何和实测辐照度分别列为输入资源，在共同合同下比较联合头与二阶段回归。按整天、跨年和云况评价误差、概率区间与突变事件，再把相同预报集合交给同一遮阳控制器，记录工作面照度、眩光、执行延迟和动作次数，连接概率预报与实际控制收益。

## 数据集与评价

## 保留输出定义

| 输出 | 原始出处/示例 | 不能省略的实验信息 |
| --- | --- | --- |
| 光照物理量 | [Radiance 1994](https://doi.org/10.1145/192161.192286) | 几何、材料、天空、采样参数、单位及传感网格；亮度与照度区分 |
| UDI | [Nabil/Mardaljevic 2005](https://doi.org/10.1191/1365782805li128oa) | 原始100–2000lux；上下限、时间权重和逐点/全工作面聚合规则 |
| DA空间场 | [MHF 2026](https://doi.org/10.1016/j.enbuild.2026.117541)、[多窗组合2026](https://doi.org/10.1016/j.enbuild.2026.117687) | 照度阈值、占用时段、天气、输出比例/百分数；汇总不保留全部时序重叠 |
| DGI | [稀疏天花输入2025](https://doi.org/10.1016/j.buildenv.2024.112163) | 保留眼高/视向及DGI阈值22，不与DGP概率指标合并；平均误差与事件识别错误分开 |
| DGP | [Wienold/Christoffersen 2006](https://doi.org/10.1016/j.enbuild.2006.03.017) | 视点、视向、亮度数据与主观评价；不当工作面照度的另一名称 |
| 模型中的UDI变体 | [DayANN 2026](https://doi.org/10.3390/app16062757) | 300–3000lux与原始范围分开，不直接合并排行榜 |

[![预测与模拟的逐指标对照](assets/figures/mtl-light-df-chain-2026-fig-09.png)](assets/figures/mtl-light-df-chain-2026-fig-09.png)

**预测与模拟的逐指标对照。** 四组散点分别展示采光深度、最大值、最小值与均值的拟合及区间；实测、模拟与预测的参照口径应逐项对齐。

图9 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)



## 扩展输出与评价边界

| 扩展输出 | 代表来源 | 比较边界 |
| --- | --- | --- |
| 工作面照度与调光动作 | [SolarLab 2026](https://doi.org/10.1016/j.energy.2026.141903) | 全范围回归、300–1000lux区间及500lux动作评价分别给出；误调暗与误不调暗分开 |
| 年度方向性光暴露 | [GLoD 2026](https://doi.org/10.1016/j.buildenv.2026.115367) | 工作面与头部多方向TAI分别评价，固定几何细节层级 |
| 相对视觉偏好 | [HDR偏好2026](https://doi.org/10.1016/j.buildenv.2025.113761) | 相邻条件配对标签，保留个人、工位与日期；不是绝对照度阈值 |
| 夜间melanopic EDI | [城市夜光2026](https://doi.org/10.1016/j.buildenv.2026.114276) | 记录光谱权重与夜间人工光条件；不与日光照度或健康结局混排 |
| 室外竖直照度 | [ANFIS 2026](https://doi.org/10.1016/j.enbuild.2026.118361) | 四朝向、同站跨年测试；DNI/DHI输入不等于室内传输已求解 |

## 物理参考实现

年度空间指标需记录标准版本：[IES LM-83-12](https://webstore.ansi.org/preview-pages/IESNA/preview_IES%2BLM-83-12.pdf)是2012历史方法，IES现标为deprecated；[ANSI/IES LM-83-23](https://ies.org/products/approved-method-ies-spatial-daylight-autonomy-sda-and-annual-sunlight-exposure-ase/)为2023更新。复用旧论文的sDA/ASE时保留其原始标准、遮阳处理、占用与后处理规则，不能仅因指标缩写相同就合并结果。

光谱任务采用[CIE S 026/E:2018](https://doi.org/10.25039/s026.2018)的计量定义，分别注明photopic照度、melanopic EDI及其他加权量；作者新提出的sCDA另列。人眼暴露的测量面和时段，与工作面采光目标分别记录。

气候边界可追溯到[Perez全天空亮度模型1993](https://doi.org/10.1016/0038-092x(93)90017-i)，复用原始模型时同时参照[同年更正](https://doi.org/10.1016/0038-092X(93)90157-J)。输入辐照度、天空亮度分布与室内照度分别验证，避免将整条模拟链的偏差全部归给AI代理。

[Radiance官方源码页](https://www.radiance-online.org/download-install/radiance-source-code)区分正式版、HEAD和历史版本。[LBNL GitHub镜像](https://github.com/LBNL-ETA/Radiance)默认分支为cvsimport，代码在[master](https://github.com/LBNL-ETA/Radiance/tree/master)，根目录见src与test。[License.txt](https://github.com/LBNL-ETA/Radiance/blob/master/License.txt)为Radiance Software License 2.0。

模拟器、天空模型与指标后处理分别记录版本，训练/测试采用相同单位和输出刻度。先做模拟收敛与实测对照，再评价代理误差；不将模拟器与现实之间的偏差归为学习模型性能。

## 最低比较组

空间预测按整房间/整几何划分，传感点整体留出；气候、材料和外部遮挡分别测试。年度指标保留阈值附近达标翻转、空间暗区/亮区误差与方案排序。眩光另保留尾部压力集和视向，不仅报告平均R²。多窗任务增加逐时照度组合参照，见[数学例子与研究设计](docs/evidence.md)。

[论文目录](docs/papers.md) · [来源索引](docs/by-source.md)。

## 城市与现场扩展的比较单位

[SCS2025综述](https://doi.org/10.1016/j.scs.2025.106194)区分室内daylight availability、表面solar potential与转换后的PV potential；lux、辐射能量和发电量分别记录，不合并为同一预测标签。城市密度、树木、楼间遮挡、气候范围和验证方式须随模型一起给出。

[JBE2026窗区模型](https://doi.org/10.1016/j.jobe.2026.116166)展示现场日内样本与天气事件的不同粒度。模型训练样本数、独立天数、事件数和房间数分别报告；详细天气留出设计见[证据页](docs/evidence.md)。

## 物理约束与跨地点工具的报告口径

[PINN2025](https://doi.org/10.1016/j.jobe.2024.111726)的目标为DA，[DPPT2025](https://doi.org/10.1016/j.jobe.2025.113496)预测sDA/ASE；点的年度比例、工作面面积比例及太阳暴露分别记录，不把误差直接换成lux。PINN的超参数优化成本与单次推理耗时分开。DPPT原文不同段落的LM编号不一致，复用时核对实际指标阈值、占用时段与计算版本，不根据单一关键词猜测。

## 代码、模型与数据

* **Geometrical levels of detail for indoor daylight simulation: An aperture-aware definition** [Dataset](https://doi.org/10.4121/aea693b6-6626-4862-a09c-2d4d0753d6f2) [Code](https://doi.org/10.4121/aea693b6-6626-4862-a09c-2d4d0753d6f2)
  作者代码与几何归档；具体文件和许可见数据仓库。

* **ShadeBench** [Project](https://darl-genai.github.io/shadebench/) [Dataset](https://huggingface.co/datasets/DARL-ASU/ShadeBench) [Code](https://github.com/LongchaoDa/DeepShade_repo)
  项目指向DeepShade前序ControlNet基线，含训练与推理目录；

* **Enabling scalable, human-centric daylight assessment: A validated open-source sensing system for spatial-spectral monitoring in buildings** [Code](https://github.com/NMBU-BuildingPhysics/SpatialSpectralMonitoring)
  提供硬件、嵌入式固件、Python校准与验证代码；GPL-3.0。

* **Cloud-based application for indoor daylight performance analysis through BIM-GIS Integration** [Code](https://github.com/ottertje/compute.rhino3d.appserver)
  提供案例应用服务器。

* **Integrating Weather Foundation Model and Satellite to Enable Fine-Grained Solar Irradiance Forecasting** [Code](https://github.com/DAMO-DI-ML/Baguan-solar)
  提供训练、测试与预处理脚本；ERA5、CLDAS和Himawari数据需另行获取。

* **VENI** [Project](https://paul-pw.github.io/veni/) [Dataset](https://github.com/paul-pw/veni#download-data-and-pretrained-models) [Code](https://github.com/paul-pw/veni)
  提供训练源码与配置，依赖Nerfstudio和RENI++子模块；Apache-2.0。

* **ShadowTransfer** [Project](https://shagun8.github.io/shadowtransfer/) [Dataset](https://huggingface.co/datasets/shagunmittal/ShadowTransfer) [Code](https://github.com/shagun8/shadowtransfer)
  提供训练、评估与SIB实现；MIT。README与摘要的骨干及基线数量不同，比较时须固定版本。

* **Radiometrically Consistent Gaussian Surfels for Inverse Rendering** [Project](https://qbhan.github.io/radiogs-page/) [Code](https://github.com/qbhan/RadioGS-public)
  提供训练、初始化、评价脚本；LICENSE.md限定非商业研究用途。

* **MVInverse** [Project](https://maddog241.github.io/mvinverse-page/) [Code](https://github.com/Maddog241/mvinverse)
  提供推理脚本、示例、权重下载及训练指南；复用许可见仓库。

* **Lighting in Motion: Spatiotemporal HDR Lighting Estimation** [Code](https://github.com/Eyeline-Labs/LiMo)
  代码Apache-2.0；提供训练/推理及图像、视频权重入口，权重条件见作者分享说明。

* **GLOW** [Project](https://glow-inverse-rendering.github.io/) [Code](https://github.com/GLOW-Inverse-Rendering/glow-release)
  提供多阶段训练、环境配置和场景/检查点入口；MIT。

* **Automatic evaluation and analysis of indoor visual comfort for sustainable building design using interpretable ensemble learning** [Dataset](https://github.com/sggesf/IndoorVisualComfort-Stacking-SHAP) [Code](https://github.com/sggesf/IndoorVisualComfort-Stacking-SHAP)
  提供notebook与模型文件；

* **A simple yet powerful dimensionality reduction method for annual daylighting prediction and its inverse process via pix2pix** [Dataset](https://drive.google.com/drive/folders/1yek8wcMIn5UetRKCa71XmJXRkjJ7iHsF?usp=sharing)
  作者资源分享页；具体文件与访问条件由作者维护。

* **LightCity** [Project](https://23wjj.github.io/LightCity/) [Dataset](https://huggingface.co/datasets/whalejj/LightCity) 

* **The RADIANCE lighting simulation and rendering system** [Dataset](https://www.radiance-online.org/download-install/radiance-source-code) [Code](https://github.com/LBNL-ETA/Radiance)
  LBNL官方CVS镜像，源码位于master分支；Radiance Software License 2.0。

---

更新：2026-12-09 · [专题综述](docs/research-brief.md) · [论文详解](docs/evidence.md)


## Papers · 按公开时间倒序

### 综述

- **[2026-11] [Urban form determines the paths that solar radiation reaches and distributes within cities: A systematic review](https://doi.org/10.1016/j.scs.2026.108020)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.108020)

  以目标—机制—方法框架关联形态指标和受光面，组织遮挡、天空可见、朝向角度、多次反射和动态调节等机制。

- **[2026-02-15] [Technologies, conflicts, and advancements in multi-objective optimization of thermal – daylight coupling and building energy consumption for flat skylights: A review](https://doi.org/10.1016/j.enbuild.2025.116926)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116926)

  整理平屋顶天窗热—采光—能耗冲突、材料与多目标优化进展，强调动态环境与人体反馈的结合。

- **[2026-01-15] [Multi-objective optimization of daylighting systems for energy efficiency and thermal-visual comfort in buildings: a review](https://doi.org/10.1016/j.buildenv.2025.113921)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113921)

  结合文献计量与叙述综合，把固定、动态和混合遮阳类型与性能指标、优化方法及计算工具联系起来。

- **[2026-01-01] [Reflected solar glare from building facades: A critical review of assessment methodologies](https://doi.org/10.1016/j.buildenv.2025.113902)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113902)

  按测量、模拟及综合路径梳理反射日光眩光，指出人体感知指标、统一协议与感知数据验证的缺口。

- **[2025-03] [The impact of urban morphology on sunlight availability at urban and neighborhood scales: A systematic review](https://doi.org/10.1016/j.scs.2025.106194)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2025.106194)

  系统整理城市形态与日光及太阳能可达性的关系，指出密度/气候覆盖、树木和统一验证协议等范围问题。

- **[2023-10] [A review and guide on selecting and optimizing machine learning algorithms for daylight prediction](https://doi.org/10.1016/j.buildenv.2023.110822)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2023.110822)

  梳理36类代表算法，并把问题类型、预测任务、模型构建和优化方法关联，扩充以算法名称罗列的早期综述。

- **[2023-04] [How can a daylighting and user-oriented control system be configured? A state-of-the-art critical review](https://doi.org/10.1016/j.jobe.2022.105704)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2022.105704)

  连接空间条件、传感位置/数量、控制策略与用户偏好/交互，讨论行为随机性及贝叶斯模型等配置路径。

- **[2020-05] [A review on machine learning algorithms to predict daylighting inside buildings](https://doi.org/10.1016/j.solener.2020.03.104)** · *Solar Energy*

  [Paper](https://doi.org/10.1016/j.solener.2020.03.104)

  按预测范围、算法、数据来源/规模、时间粒度与指标组织早期采光机器学习研究，提供追溯基线与实验口径。

- **[2013-11-25] [Measuring and using light in the melanopsin age](https://doi.org/10.1016/j.tins.2013.10.004)** · *Trends in Neurosciences*

  [Paper](https://doi.org/10.1016/j.tins.2013.10.004)

  综合ipRGC、视杆和视锥参与的非视觉响应，提出考虑多类光感受输入的光测量策略及建筑照明应用方向。

- **[2010-07] [A review of daylight illuminance determinations and energy implications](https://doi.org/10.1016/j.apenergy.2010.03.004)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2010.03.004)

  梳理采光测量、不同天空条件下的照度估计和日光联动照明控制，将预测与实际能源收益的评价环节连接。

### 物理基础与评价指标

- **[2026-12-01] [Geometrical levels of detail for indoor daylight simulation: An aperture-aware definition](https://doi.org/10.1016/j.buildenv.2026.115367)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115367) · [Code](https://doi.org/10.4121/aea693b6-6626-4862-a09c-2d4d0753d6f2) · [Dataset](https://doi.org/10.4121/aea693b6-6626-4862-a09c-2d4d0753d6f2)

  以面积加权立体角按窗面遮挡确定室内细节；两房间中，最简几何相对完整模型的年度光照高估上限为工作面41%、头部方向77%。

- **[2026-12-01] [HoliLight: Holistic Lighting Understanding, Estimation, and Editing](https://arxiv.org/abs/2612.02776)** · *arXiv*

  [Paper](https://arxiv.org/abs/2612.02776) · [PDF](https://arxiv.org/pdf/2612.02776) · [Project](https://lvsn.github.io/HoliLight/)

  普通照片作为全景中心裁剪，用可编辑ASG光源条件连接光照理解、HDR全景生成和重照明；九漫反射球的渲染损失约束下游光量。

- **[2026-11-29] [UniHDR: Universal HDR Reconstruction from a Single Image](https://arxiv.org/abs/2611.40149)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.40149) · [PDF](https://arxiv.org/pdf/2611.40149) · [Code](https://github.com/xpchu/UniHDR)

  未剪切像素在线性响应域锚定扩散过程，按传感噪声调整最后放松步数；从两次未锚定生成步骤估计相机逆响应曲线。

- **[2026-11-13] [Diffuse Horizontal Illuminance Estimation and Predictive Uncertainty Quantification for Daylighting Applications](https://solarlits.com/article/jd-2026-00016)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00016)

  Type-1 Sugeno ANFIS估计散射水平照度，Interval Type-2扩展产生逐样本区间；DHI、太阳高度与天顶亮度构成完整输入，另比较减少传感变量。

- **[2026-10-15] [Single-stage joint diffusion of sky images and clear-sky index for ultra-short-term irradiance forecasting: what the frame-to-irradiance stage discards](https://arxiv.org/abs/2610.21795)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.21795) · [PDF](https://arxiv.org/pdf/2610.21795)

  在一次扩散过程中联合去噪未来天空图像与晴空指数，辐照度头读取去噪后的天空预览；共享视觉—标量训练保留跨模态信息，同时输出预测分布。

- **[2026-10-01] [Spatiotemporal and occupant-centered assessment of circadian-effective daylight exposure in a single-sided window room in Sapporo](https://doi.org/10.1016/j.buildenv.2026.115046)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115046)

  ALFA模拟交叉窗朝向、视向、深度、季节和天气，以回归及概率方式评价眼部melanopic EDI及阈值覆盖。

- **[2026-09-23] [RoomLight: A 2.5D Illumination Prior for Indoor Environments](https://arxiv.org/abs/2609.28300)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.28300) · [PDF](https://arxiv.org/pdf/2609.28300) · [Project](https://andreead-a.github.io/RoomLight/) · [Code](https://github.com/andreead-a/RoomLight)

  VAE联合解码HDR辐亮度与深度，以2.5D面光源表达有限距离、遮挡及视差，接入可微渲染拟合。

- **[2026-07-19] [Assessing the Accuracy of Multispectral Simulation Tools for Predicting Non-Visual Lighting Metrics in Sports Hall Building](https://solarlits.com/article/jd-2026-00181)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00181)

  测量垂直照度与光谱辐照度，对Lark的光谱通道边界和通道因子分别校准，比较CS与melanopic EDI相关预测。

- **[2026-07-15] [Advancing spectrally selective window design: From energy–centric to energy–daylight–color coupling](https://doi.org/10.1016/j.buildenv.2026.114708)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114708)

  固定可见波段平均透射率，改变八种代表性窗谱，以实测360–830nm全年日光为边界，比较颜色、显色及melanopic/photopic比。

- **[2026-06-26] [AEGIR: Modeling Area Emitters for Indoor Inverse Rendering using Gaussian Splatting](https://arxiv.org/abs/2606.28635)** · *arXiv*

  [Paper](https://arxiv.org/abs/2606.28635) · [PDF](https://arxiv.org/pdf/2606.28635) · [Project](https://darkgeekms.github.io/projects/aegir/)

  2D高斯表面结合可分裂/裁剪的各向异性面光源，以延迟渲染、多重重要性采样和分阶段正则联合拟合几何、材质及照明。

- **[2026-06] [The influence of daytime on discomfort glare: Results of an inter-laboratory comparative study](https://doi.org/10.1016/j.enbuild.2026.117470)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117470)

  综合阿根廷、丹麦和德国三项日光实验，对相似眩光刺激下的上午/下午评价作贝叶斯有序分析，下午不适报告更多的趋势随地点而异。

- **[2026-05] [Quantifying visual comfort of daylight in offices: An experimental study linking illuminance to visual perception factors](https://doi.org/10.1016/j.jobe.2026.116225)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.116225)

  18名年轻参与者在可调百叶模拟办公室完成纸面与VDT任务，联合测量照度和主观亮度、眩光及均匀性。

- **[2026-05] [Spectral power distributions regulate pupillary adaptive adjustment via Melanopic equivalent daylight illuminance: A basis for optimizing healthy luminous environments](https://doi.org/10.1016/j.buildenv.2026.114469)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114469)

  同亮度下改变CCT与SPD，联合眼动瞳孔、主观明亮及EEG响应；通过固定mel-EDI的条件分析光谱与色温作用。

- **[2026-04] [Cloud-based application for indoor daylight performance analysis through BIM-GIS Integration](https://doi.org/10.1016/j.buildenv.2026.114376)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114376) · [Code](https://github.com/ottertje/compute.rhino3d.appserver)

  连接BIM、GIS和Rhino Compute进行房间级采光分析；SBI-AM与DA的关系支持早期代理，Sky Lumen的关联较弱。

- **[2026-03-05] [Full Dynamic Range Sky-Modelling For Image Based Lighting](https://arxiv.org/abs/2603.05758)** · *arXiv*

  [Paper](https://arxiv.org/abs/2603.05758) · [PDF](https://arxiv.org/pdf/2603.05758) · [Project](https://ianmaquignaz.gitlab.io/projects/deep_sky/icarus/)

  将HDR天空拆为同步LDR曝光组，以逐曝光及跨曝光判别保持结构和连续性，再融合为FDR环境图；太阳位置与云层语义提供条件，天空生成与光照传输共同评价。

- **[2026-03] [Clustering-derived prototypical spectral profiles of glazing for energy, daylighting, and circadian performance](https://doi.org/10.1016/j.buildenv.2026.114239)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114239)

  以6269条IGDB玻璃光谱经两阶段聚类构造25个代表谱型，联合能耗、采光与作者提出的sCDA进行比较。

- **[2026-02] [Semi-automated indoor geometry reconstruction for daylight simulation](https://doi.org/10.1016/j.buildenv.2025.114045)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114045) · [Project](https://repository.tudelft.nl/record/uuid%3A2270d2fe-e0f9-4c50-bf58-0f70ee874cc6)

  从点云重建永久表面和窗边界；四房间评估同时检查几何及Radiance采光指标，展示模拟可用模型的半自动准备流程。

- **[2024-03] [Influence of geometrical levels of detail and inaccurate material optical properties on daylight simulation](https://doi.org/10.1016/j.enbuild.2024.113924)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2024.113924)

  六个办公及教学空间结合几何细节与材料参数扰动，利用Monte Carlo分析采光模拟输入误差。

- **[2023] [ANSI/IES LM-83-23: Approved Method: IES Spatial Daylight Autonomy (sDA) and Annual Sunlight Exposure (ASE)](https://ies.org/products/approved-method-ies-spatial-daylight-autonomy-sda-and-annual-sunlight-exposure-ase/)** · *ANSI/IES LM-83-23*

  [Paper](https://ies.org/products/approved-method-ies-spatial-daylight-autonomy-sda-and-annual-sunlight-exposure-ase/)

  更新sDA与ASE的年度空间采光评价方法；比较模型时应同时固定标准版本与实现参数。

- **[2018] [CIE S 026/E:2018 CIE System for Metrology of Optical Radiation for ipRGC-Influenced Responses to Light](https://doi.org/10.25039/s026.2018)** · *CIE S 026/E:2018*

  [Paper](https://doi.org/10.25039/s026.2018)

  定义五类光感受器相关的光谱敏感函数、量及指标，用于描述380–780nm眼部光辐射的非成像刺激。

- **[2013-09] [The Five-Phase Method for Simulating Complex Fenestration with Radiance](https://bies.lbl.gov/publications/five-phase-method-simulating-complex)** · *LBNL Technical Report*

  [Paper](https://bies.lbl.gov/publications/five-phase-method-simulating-complex)

  五相方法在三相框架上将直射太阳分量与天空及互反射分量分开，改善复杂窗系统中直射光的空间分布。

- **[2013-01] [A validation of the Radiance three-phase simulation method for modelling annual daylight performance of optically complex fenestration systems](https://doi.org/10.1080/19401493.2012.671852)** · *Journal of Building Performance Simulation*

  [Paper](https://doi.org/10.1080/19401493.2012.671852)

  针对光学复杂窗系统的年度采光性能，检验Radiance三相模拟方法，为快速年度计算建立验证参照。

- **[2012] [LM-83-12: Approved Method: IES Spatial Daylight Autonomy (sDA) and Annual Sunlight Exposure (ASE)](https://webstore.ansi.org/preview-pages/IESNA/preview_IES%2BLM-83-12.pdf)** · *LM-83-12*

  [Paper](https://webstore.ansi.org/preview-pages/IESNA/preview_IES%2BLM-83-12.pdf)

  建立sDA与ASE的年度空间采光评价方法，是后续建筑采光代理常用目标的来源。

- **[2006-07] [Evaluation methods and development of a new glare prediction model for daylight environments with the use of CCD cameras](https://doi.org/10.1016/j.enbuild.2006.03.017)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2006.03.017)

  结合CCD亮度评价及人体主观反应发展DGP，为照度之外的视向相关眩光评价提供基础。

- **[2005-03] [Useful daylight illuminance: a new paradigm for assessing daylight in buildings](https://doi.org/10.1191/1365782805li128oa)** · *Lighting Research & Technology*

  [Paper](https://doi.org/10.1191/1365782805li128oa)

  提出UDI，用真实天气驱动的年度绝对照度序列替代仅静态采光因子的评价视角，兼顾不足与过量采光。

- **[2001-09] [Validation of dynamic RADIANCE-based daylight simulations for a test office with external blinds](https://doi.org/10.1016/s0378-7788(01)00058-5)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/s0378-7788(01)00058-5)

  DAYSIM以日光系数与Perez天空模型计算短时步照度，在全尺度外百叶办公室的10,097种天空条件下对照实测。

- **[1994-07-24] [The RADIANCE lighting simulation and rendering system](https://doi.org/10.1145/192161.192286)** · *SIGGRAPH 1994*

  [Paper](https://doi.org/10.1145/192161.192286) · [Code](https://github.com/LBNL-ETA/Radiance) · [Dataset](https://www.radiance-online.org/download-install/radiance-source-code)

  以确定性与随机性结合的反向光线追踪处理反射/透射及复杂几何，为采光代理的参考标签提供模拟基础。

- **[1993-03] [All-weather model for sky luminance distribution—Preliminary configuration and validation](https://doi.org/10.1016/0038-092x(93)90017-i)** · *Solar Energy*

  [Paper](https://doi.org/10.1016/0038-092x(93)90017-i)

  以常规辐照度测量描述从阴天、局部多云到晴天的瞬时天空亮度角分布，为气候采光模拟提供天空边界模型。

- **[1983-06-01] [Daylight coefficients](https://doi.org/10.1177/096032718301500201)** · *Lighting Research & Technology*

  [Paper](https://doi.org/10.1177/096032718301500201)

  引入将天空亮度分布映射到室内点照度的日光系数，并以矩阵形式高效计算连续变化天空条件。

### 照度场与年度预测

- **[2026-12-15] [Modeling global vertical solar illuminance on building façades using adaptive neuro-fuzzy inference systems under all-sky conditions](https://doi.org/10.1016/j.enbuild.2026.118361)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118361)

  以DNI、DHI与立面入射角余弦直接估计四朝向竖直照度；2024年训练，2019–2023及2025六年记录独立评价。

- **[2026-10-24] [A SegFormer-based model for spatial Daylight Factor prediction with comprehensive obstruction encoding and regulatory validation](https://arxiv.org/abs/2610.33737)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.33737) · [PDF](https://arxiv.org/pdf/2610.33737v1)

  SegFormer结合房间mask和水平／天顶遮挡角，分别预测单窗DF贡献并在后处理中组合，以连续场和阈值区域评价BIM输入的预测结果。

- **[2026-09-20] [Integrating obstruction effect into daylighting design for home-offices through an interpretable decision-tree model](https://doi.org/10.1016/j.buildenv.2026.115291)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115291)

  从11,040个参数化采光场景构建任务导向多指标决策树，提取随外部遮挡程度变化的家庭办公设计规则。

  11,040个参数化场景构成规则学习范围。比较可固定城市、材料和求解器，按外部遮挡分组，联合检查低遮挡眩光、高遮挡采光不足及规则在新参数域的稳定性。

- **[2026-08-28] [Overcoming Computational Limits in Classroom Lighting Design through Machine Learning–Based Prediction](https://doi.org/10.1061/JAEIED.AEENG-2272)** · *Journal of Architectural Engineering*

  [Paper](https://doi.org/10.1061/JAEIED.AEENG-2272)

  以机器学习代理课堂日光与能源表现，采用留一气候交叉验证评价向新气候迁移的能力，服务早期多目标设计。

- **[2026-08] [Generalizable annual daylighting performance prediction: Algorithm model for combining DA from individual windows](https://doi.org/10.1016/j.enbuild.2026.117687)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117687)

  MLP学习单窗DA，再以上午/下午分量和梯度提升器近似多窗组合，明确年度DA不能直接线性相加。

  单窗DA、上午/下午分量和多窗组合分别定义中间输出。比较可在相同逐时参考下检验组合近似与阈值操作，按对称房间、L形布局、气候和时间设置分组。

- **[2026-07] [Generalizable annual daylighting performance prediction: Unified-field encoding for partitioned interiors](https://doi.org/10.1016/j.enbuild.2026.117541)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117541)

  三通道几何对齐物理引导场结合三通道语义mask，以cGAN预测年度DA场，显式表示隔墙引起的遮挡和反射差异。

  广州单气候与室外无遮挡构成现有任务域，三通道物理场和三通道语义mask分别编码。比较可固定布局划分，再逐项加入外部遮挡、遮阳和新气候，记录DA场与遮挡区域误差。

- **[2026-06-25] [Interpretable predictive model-based architectural design strategies for mitigating reflected daylight glare in urban residential buildings](https://doi.org/10.1016/j.buildenv.2026.114621)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114621)

  参数化建筑与太阳几何生成反射眩光标签，XGBoost预测DGP并以SHAP分析入射角、立体角等特征；报告RMSE为0.0413。

  DGP预测RMSE为0.0413，SHAP描述模型对入射角和立体角等特征的归因。比较可分别记录模拟标签拟合、人员眩光反馈和完整计算成本；0.87毫秒对应模型求值。

- **[2026-06-25] [Multi-indicator performance prediction in residential buildings: A multimodal fusion method based on cross-attention](https://doi.org/10.1016/j.buildenv.2026.114603)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114603)

  图像、文字、数值和拓扑轮流作为Query读取其余模态，再以任务注意力联合预测UDI、PMV、EUI与运行碳排。

- **[2026-05-20] [MTL-Light: An Explainable Chained Multi-Task Learning Framework for Rapid Daylighting Performance Prediction in Office Units](https://www.mdpi.com/2075-5309/16/10/2025)** · *Buildings*

  [Paper](https://www.mdpi.com/2075-5309/16/10/2025)

  以384个全因子办公房间模拟串联Mean、Min、Max与DFdepth，前序任务的折外预测作为后续输入，并用SHAP解释几何与链式特征。


[![串联模拟、链式学习与模型解释](assets/figures/mtl-light-df-chain-2026-fig-01.png)](assets/figures/mtl-light-df-chain-2026-fig-01.png)

**串联模拟、链式学习与模型解释。** MTL-Light将参数化采光模拟、多个DF目标的学习与SHAP解释串成流程。图中保留数据构造、模型比较和特征交互三个层次，可分别追踪标签、预测与设计变量。

图1 · Gaoyang Liu et al. · [Paper](https://www.mdpi.com/2075-5309/16/10/2025) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-03-13] [Machine Learning for Daylight Performance Prediction](https://doi.org/10.3390/app16062757)** · *Applied Sciences*

  [Paper](https://doi.org/10.3390/app16062757)

  把Grasshopper参数模型、模拟数据传递、前馈网络与SHAP连接为迭代设计评价流程。

  单侧窗办公室与有限几何范围定义设计任务，五折结果与房间级划分共同报告。比较可固定模拟与训练预算，分别改变几何类型、外部遮挡和气候，并记录传感点及房间单位。


[![把参数模型与采光代理接成反馈链](assets/figures/dayann-workflow-2026-fig-02.png)](assets/figures/dayann-workflow-2026-fig-02.png)

**把参数模型与采光代理接成反馈链。** DayANN把Grasshopper/Climate Studio参数模型、模拟数据库、五折训练和性能解释接到同一流程。图中288的单位是模拟情景；场景、分析点和源房间可分别追踪。

图2 · Zeynep Keskin Tang et al. · [Paper](https://www.mdpi.com/2076-3417/16/6/2757) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-02] [Physical embedding on building surface spatial relationships shows better performance in graph-based daylight prediction](https://doi.org/10.1016/j.buildenv.2025.114141)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114141)

  CUGERLight以空间—表面—玻璃层次图和光传播二面角编码几何关系，结合边增强图卷积；训练标签来自1764个参数化办公建筑的Honeybee–Radiance模拟。

  1764个参数化办公建筑的Radiance模拟提供标签，空间—表面—玻璃图和二面角提供几何信息。比较可固定数据和网络容量，分别消融图关系、角度及材料特征，再检验新几何与新气候。

- **[2026] [Graph Representation and Operator Sensitivity in GNN-based Daylight Prediction](https://research.tudelft.nl/en/publications/graph-representation-and-operator-sensitivity-in-gnn-based-daylig/)** · *eCAADe 2026*

  [Paper](https://research.tudelft.nl/en/publications/graph-representation-and-operator-sensitivity-in-gnn-based-daylig/)

  比较同质传感网格图与显式区分窗—传感器的异质图；关系特征消融后，对五种消息传递算子分别调参，并测试旋转和统一缩放。

- **[2025-10-12] [Automatic evaluation and analysis of indoor visual comfort for sustainable building design using interpretable ensemble learning](https://doi.org/10.1016/j.autcon.2025.106582)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2025.106582) · [Code](https://github.com/sggesf/IndoorVisualComfort-Stacking-SHAP) · [Dataset](https://github.com/sggesf/IndoorVisualComfort-Stacking-SHAP)

  将多种采光与眩光指标接入集成学习及SHAP解释，提供早期设计的快速评价；作者提供notebook和样例表。

  集成学习拟合模拟采光与眩光标签，SHAP描述模型归因。比较可在固定标签和预算下记录IQR样本保留率、高眩光覆盖率及各指标误差，并将人员主观评价作为独立外部层。

- **[2025-10] [Daylighting performance prediction tool for early design stages using machine learning](https://doi.org/10.1016/j.jobe.2025.113496)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.113496)

  以100城市、367254个模拟案例训练ANN，结合纬度、晴朗指数与房间/窗参数，为早期设计提供网页式预测与建议。

- **[2025-04] [Utilizing physics-informed neural networks to advance daylighting simulations in buildings](https://doi.org/10.1016/j.jobe.2024.111726)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2024.111726)

  将辐射传递方程与扩散方程分别引入PINN，以HPC上的贝叶斯优化调参，并提出三维建模环境中的使用接口。

- **[2024-11] [Daylighting performance prediction model for linear layouts of teaching building clusters utilizing deep learning](https://doi.org/10.1016/j.scs.2024.105821)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2024.105821)

  自编码器把楼群平面图压缩为特征，再以ANN预测sDA和ASE，将空间表示扩展至有相互遮挡关系的建筑群。

- **[2022-07] [Machine learning-based real-time daylight analysis in buildings](https://doi.org/10.1016/j.jobe.2022.104374)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2022.104374)

  构造描述不同布局的设计变量，以ANN学习DIVA模拟的四段UDI，探索快速设计评价平台的核心预测模块。

- **[2021-12] [Predictive models for daylight performance of general floorplans based on CNN and GAN: A proof-of-concept study](https://doi.org/10.1016/j.buildenv.2021.108346)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2021.108346)

  以ResNet预测静态/年度采光指标，pix2pix输出照度图；用平面图像编码几何，扩展仅由少量参数定义房间的代理形式。

- **[2021-08] [Developing a parametric morphable annual daylight prediction model with improved generalization capability for the early stages of office building design](https://doi.org/10.1016/j.buildenv.2021.107932)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2021.107932)

  将参数化原型、天气输入、特征选择/工程和超参数优化连接到ANN，扩大设计变量可调整范围。

### 稀疏传感与多模态

- **[2026-12-05] [Performance Assessment of a Bio-inspired Adaptive Shading System for Improved Daylighting and Glare Control: An Office Building Case Study](https://solarlits.com/article/jd-2026-00061)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00061)

  把色素细胞的径向伸缩转换为六边形膜片阵列，以每片太阳辐射驱动参数化开合；在原有与遮阳立面间比较垂直眼照度和DGP。

- **[2026-11-15] [EEG-based investigation of indoor occupant tolerance under “three elements of stimuli”: Taking glare perception as an example](https://doi.org/10.1016/j.enbuild.2026.118222)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118222)

  年度采光模拟与K-means提取14种典型刺激，由可控光源重放；小波EEG特征与不耐受行为联合分析，并训练分类器识别行为前的不适相关窗口。

- **[2026-11-01] [Non-intrusive prediction of daylight glare probability using CNN-based algorithm for indoor daylighting and solar control](https://doi.org/10.1016/j.solener.2026.115035)** · *Solar Energy*

  [Paper](https://doi.org/10.1016/j.solener.2026.115035)

  CNN提取非侵入式HDR图像特征并结合目标位置坐标，预测朝窗视向的DGP；采集阶段以各位置眼高HDR和Evalglare形成参考。

- **[2026-11-01] [Task-dependent effects of dynamic daylight on alertness and cognitive control in a university multimedia classroom](https://doi.org/10.1016/j.buildenv.2026.115154)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115154)

  重复测量设计交叉三类窗帘开口与三个时段，收集SART、Stroop、问卷、ECG和fNIRS，以混合模型分析任务、时间和光照波动的关联。

- **[2026-10-08] [Explainable artificial intelligence for multimodal visual comfort prediction: Integrating environmental, physiological, and perceptual data](https://doi.org/10.1177/1420326X261490703)** · *Indoor and Built Environment*

  [Paper](https://doi.org/10.1177/1420326X261490703)

  HDR亮度分布、心率变异性、皮电和主观感知共同输入六种集成分类器，以SHAP组织变量贡献。

- **[2026-09-25] [Graph attention spatio-temporal graph neural network based human–light interaction modeling for indoor lighting environments](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0358774)** · *PLOS One*

  [Paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0358774)

  异构图注意力与自适应时间注意力表示人员位置、行为和灯具状态，并预测由光照传感器观测的环境响应。

- **[2026-08-13] [When the sun is in occupants' field of view: assessing discomfort glare, thermal comfort, and overall comfort](https://doi.org/10.1016/j.enbuild.2026.118099)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118099) · [PDF](https://www.sciencedirect.com/science/article/pii/S037877882601159X/pdf)

  Radiance辅助选择中性滤光条件，交叉两级眩光与两级热环境；同步收集环境、生理和问卷，以混合效应模型分析总体舒适。

- **[2026-07-23] [Scene Parameter Saliency via Differentiable Light Transport](https://arxiv.org/abs/2607.21562)** · *BMVC 2026*

  [Paper](https://arxiv.org/abs/2607.21562) · [PDF](https://arxiv.org/pdf/2607.21562)

  对渲染图上的标量指标执行一次反向传播，得到场景参数的带符号导数，并按可见材质身份映射回视图；UGR、平均亮度与分类logit各自产生目标相关的参数排序。

- **[2026-07] [Multi-point indoor illuminance prediction using hybrid LSTM-XGBoost for daylight-responsive lighting control](https://doi.org/10.1016/j.enbuild.2026.117579)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117579)

  用三年340,312条调光系统测量比较五个模型：窗侧混合LSTM–XGBoost较优，走廊侧独立XGBoost较优，显示模型选择随位置变化。

  三年340,312条测量记录按时间顺序划分，五模型分别在窗侧与走廊侧评价。比较可固定预测时域和位置，检查季节、天气、传感漂移及新建筑测试，并报告逐位置误差。

- **[2026-06-25] [A machine learning approach for predicting thermal and visual comfort in naturally ventilated hospital buildings in rural regions](https://doi.org/10.1016/j.buildenv.2026.114663)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114663)

  六类机器学习模型结合网格搜索、RFECV和SHAP，对现场环境与人员特征分别建立视觉及热舒适预测。

- **[2026-05-15] [High dynamic range imaging for visual comfort prediction in building entryways using luminance mapping and deep regression modeling](https://doi.org/10.1016/j.jobe.2026.116224)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.116224)

  八类入口遮阳设计生成288张鱼眼HDR图，再经径向基插值增广年度训练数据，用回归估计视场、位置与时间的亮度变化。

  八类入口设计生成288幅鱼眼HDR，年度增广采用径向基插值。比较可按原始图像、独立时间和设计留出；21 cd/m²属于实测HDR与Radiance的亮度RMSE，学习模型预测另行计分。

- **[2026-05] [Daylight-linked lighting control sensing: Real-time prediction of daylight illuminance distribution using non-intrusive image](https://doi.org/10.1016/j.jobe.2026.116166)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.116166)

  CNN-MLP仅从侧窗图像提特征，再融合时间与空间输入；17,344个样本/11天现场数据，以逐日留出和独立新一天评价。

  17,344个样本来自11天现场采集，逐日留出与独立新一天分开。比较可按整日天气和房间分组，保留阴天留出中出现的负R²，联报阈值决策、图像条件与控制误差。

- **[2026-05] [A Kriging-Markov hybrid method for real-time spatiotemporal indoor daylight prediction under data-sparse and sensor-limited conditions toward adaptive daylight control applications](https://doi.org/10.1016/j.buildenv.2026.114465)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114465)

  以Kriging空间插值结合Markov状态转移，在稀疏传感和有限历史记录条件下预测未测位置及短时未来照度，面向自适应采光控制。

  空间未测位置与短时未来时刻构成两类预测目标。比较可明确传感器数量、布局、历史长度和步长，分别检验Kriging、Markov及其组合，再把预测接入固定控制器进行评价。

- **[2026-05] [A virtual reality investigation of dual-aspect classroom daylighting: balancing adolescent satisfaction and daylight provision](https://doi.org/10.1016/j.enbuild.2026.117249)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117249)

  以现场教室建立数字及VR场景，分验证和主实验阶段采集满意、认知与视觉行为，再与年度气候采光指标联合分析窗洞方向、尺寸及景观。

- **[2026-04-15] [Enabling scalable, human-centric daylight assessment: A validated open-source sensing system for spatial-spectral monitoring in buildings](https://doi.org/10.1016/j.buildenv.2026.114364)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114364) · [Code](https://github.com/NMBU-BuildingPhysics/SpatialSpectralMonitoring)

  21通道光谱传感器与HDR鱼眼相机同步记录光谱和空间亮度，校准涉及余弦响应、温漂和相机响应；光谱MAPE为9.3%。

- **[2026-04-15] [A spatiotemporal indoor thermal and visual quality prediction framework based on a structured multi-branch CNN–LSTM network](https://doi.org/10.1016/j.buildenv.2026.114378)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114378)

  空间聚类组织预测分区，多分支CNN–LSTM学习空间与时序特征，SHAP–NMI连接输入贡献与特征关联。

- **[2026-01-01] [Toward AI-assisted, human-centered daylighting operation: Non-invasive daylighting preference evaluation using deep learning](https://doi.org/10.1016/j.buildenv.2025.113761)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113761)

  四名办公室参与者比较相邻视觉条件；十台HDR相机记录视场及非侵入位置，CNN从亮度相似性图学习逐人日光偏好。

  四名参与者和十台HDR相机支持相邻视觉条件的配对偏好学习。比较可按人员、成对事件和工位划分，分别报告近窗与远窗表现，再增加新办公室的独立评价。

- **[2025-12-15] [Lighting in Motion: Spatiotemporal HDR Lighting Estimation](https://openaccess.thecvf.com/content/CVPR2026/html/Bolduc_Lighting_in_Motion_Spatiotemporal_HDR_Lighting_Estimation_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Bolduc_Lighting_in_Motion_Spatiotemporal_HDR_Lighting_Estimation_CVPR_2026_paper.html) · [Code](https://github.com/Eyeline-Labs/LiMo)

  扩散模型预测不同曝光的镜面/漫反射球，以相对三维位置条件控制光探针，并通过可微渲染组合为时空HDR环境图。

- **[2024-10-04] [Fusing Transformer and diffusion for high-resolution prediction of daylight illuminance and glare based on sparse ceiling-mounted input](https://doi.org/10.1016/j.buildenv.2024.112163)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2024.112163)

  Transformer结合扩散模型，把稀疏天花照度映射到工作面照度及眼高DGI，考察传感数量与位置。

- **[2024-02] [A predictive model for daylight performance based on multimodal generative adversarial networks at the early design stage](https://doi.org/10.1016/j.enbuild.2023.113876)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2023.113876)

  以灰度图表示平面/立面几何，向量输入材料和太阳/天空条件，融合与强化模块共同驱动多模态GAN。

### 设计优化与照明控制

- **[2026-12-09] [Artisan3D: Reconstructing 3D Indoor Scenes with Agents that Disambiguate Geometry, Materials, and Lighting](https://arxiv.org/abs/2612.14445)** · *arXiv*

  [Paper](https://arxiv.org/abs/2612.14445) · [PDF](https://arxiv.org/pdf/2612.14445) · [Project](https://fyrichie.github.io/Artisan3D/)

  规划器按测量结果调度五类阶段代理，专用工具和技能处理几何、材质及光源；逐视图差图、指标与语义核验驱动下一步选择。

- **[2026-12-05] [AIR: Agentic Inverse Rendering of Indoor Lighting and Materials](https://arxiv.org/abs/2612.08726)** · *arXiv*

  [Paper](https://arxiv.org/abs/2612.08726) · [PDF](https://arxiv.org/pdf/2612.08726) · [Project](https://ryu0523.github.io/AIR/) · [Code](https://github.com/Ryu0523/AIR)

  视觉语言代理标注均匀材质区域、玻璃及金属等事实并定位光源；物理工具在均匀区域拟合光强，与材质拟合交替，输出参数不确定度并在新光照下检验分解。

- **[2026-12-03] [AI-based DSS framework for multi-objective daylighting optimization of a high-performance office in Nizwa, Oman](https://www.frontiersin.org/journals/built-environment/articles/10.3389/fbuil.2026.1991078/full)** · *Frontiers in Built Environment*

  [Paper](https://www.frontiersin.org/journals/built-environment/articles/10.3389/fbuil.2026.1991078/full) · [PDF](https://publikationen.bibliothek.kit.edu/1000200089/197565108)

  将UDI、cDA、DGP和GA放入Wallacei多目标搜索，以Pareto分析和Composite Performance Score筛选方案；所得性能标注连接后续DSS开发。

- **[2026-12] [Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit](https://doi.org/10.1016/j.buildenv.2026.115357)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115357)

  联合优化平面和窗，以 EnergyPlus 评估能耗、热舒适与采光目标。

- **[2026-11-26] [Daylight and Thermal Trade-offs of Glazing–Overhang Retrofits in a Hot-Coastal Educational Drawing Hall](https://solarlits.com/article/jd-2026-00058)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00058)

  三种玻璃与三种挑檐深度构成九方案，统一年度天气及HVAC模型；将ASE合规面积换算为暴露面积，以冷负荷作为能耗评分项，并测试权重敏感性。

- **[2026-11] [Real-time dimming control of integrated daylight and electric lighting systems using a multimodal generative surrogate model](https://doi.org/10.1016/j.buildenv.2026.115203)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115203)

  以现场验证的模拟生成电光贡献场，多模态代理结合启发式搜索协调灯具功率；将当前总照度场反馈接入下一控制周期。

- **[2026-10-25] [A Multilevel Penalty Function-Based NSGA-II Framework for Vertical Shading Devices: Optimizing Daylight Performance](https://solarlits.com/article/jd-2026-00212)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00212)

  先枚举等深遮阳确定片数范围，再以五个高度控制点表示弯曲轮廓，用分级惩罚引导NSGA-II联合搜索UDI、sDA和ASE。

- **[2026-10-25] [Deterministic Daylight Optimization of Rectangular Window Geometry: Extended Sky Factor Screening and Honeybee–Radiance Evaluation](https://solarlits.com/article/jd-2026-00213)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00213)

  将矩形窗的有限离散空间完整枚举，以扩展Sky Factor及四点TAD筛选，再把合规方案中排名前10%的295个状态送入Honeybee–Radiance。

- **[2026-10-15] [Multi-objective optimization of daylighting performance and thermal comfort in elevated subway stations: Integrating field calibration and data-driven analysis](https://doi.org/10.1016/j.enbuild.2026.117928)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117928)

  以车站类型调查和五站现场测量校准SET*舒适范围，十个建筑参数进入NSGA-II与代理/SHAP分析，联合优化UDI100–2000和年度热舒适。

- **[2026-10-10] [Parametric Optimization of Shading Devices to Improve Classroom Daylighting Performance](https://solarlits.com/article/jd-2026-00192)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00192)

  Revit/Insight中对四类遮阳形状、长度和角度进行迭代比较，将较优配置逐步组合，联合记录采光、视觉评价和照明能耗。

- **[2026-10-05] [Optimizing Daylighting and Energy Performance through Lightwell Placement with Façade Modifications in a Tropical Public Library](https://solarlits.com/article/jd-2026-00191)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00191)

  比较平面中光井的布置方向，再叠加高窗与光棚，以现场时点照度检查模型，分别计算年度采光和相对EUI。

- **[2026-10-01] [Prediction and multi-objective optimization of daylighting and energy performance in the university library atrium using explainable ensemble model and NSGA-II](https://doi.org/10.1016/j.enbuild.2026.117830)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117830)

  构建图书馆中庭的可解释集成预测与NSGA-II、多准则决策流程；研究天窗及中庭参数与采光、制冷性能的联系。

  天窗、中庭和相邻空间的参数共同组织设计比较。可固定气候及模拟预算，分开评价集成代理、NSGA-II搜索、多准则排序与最终方案复核，并按纬度及空间深度报告敏感性。

- **[2026-10-01] [Multi-objective optimisation of building envelopes: A surrogate-assisted three-tier verification framework](https://doi.org/10.1016/j.buildenv.2026.115340)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115340)

  NSGA-III与Matérn高斯过程组织快速搜索，标准级计算和EnergyPlus/Radiance逐级复核全部789个Pareto方案；把解析目标搜索效率与高保真前沿质量分别量化。

- **[2026-09-30] [Comparative analysis of machine learning techniques for workplane illuminance estimation and photosensor placement assessment in DLCs](https://doi.org/10.1016/j.energy.2026.141903)** · *Energy*

  [Paper](https://doi.org/10.1016/j.energy.2026.141903)

  SolarLab八个月五分钟数据比较七类模型及两处顶棚传感器；XGBoost全范围回归较优，KNN在500lux调光阈值附近决策较优。

  SolarLab八个月、五分钟间隔的数据比较七类模型与两处顶棚传感器。可将全范围回归、300–1000 lux控制区间和500 lux阈值决策分别计分，联合报告误调光方向与传感位置。

- **[2026-09-22] [Multi-objective intelligent optimization and control of indoor thermal and light environment based on NNMPC](https://link.springer.com/article/10.1007/s44163-026-02299-5)** · *Discover Artificial Intelligence*

  [Paper](https://link.springer.com/article/10.1007/s44163-026-02299-5)

  改进GA-BP作预测器，按时间滚动训练窗口更新，NSGA-II与MOPSO混合搜索多目标，再以传感反馈连接分区调光与空调执行。

- **[2026-09-20] [Integrated Multi-Metric Evaluation of Fixed External Shading Strategies and Window-To-Wall Ratio in a Hot–Dry, Clear-Sky Climate](https://solarlits.com/article/jd-2026-00188)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00188)

  三个窗墙比与六类固定遮阳构成受控模拟，以无遮阳方案为基准，共同计算年度采光、能耗和热舒适时数，再细化水平百叶几何。

- **[2026-09-15] [A calibrated white-box digital twin for predictive blind control: A passive strategy to balance solar-driven thermal loads mitigation and daylight availability](https://doi.org/10.1016/j.enbuild.2026.117799)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117799)

  校准白盒BEM、室内监测和天气预测结合，14个有效实施时段中逐时枚举每房间最多256种遮阳构型，并加入指示性采光筛选。

- **[2026-09-10] [An intelligent model for managing visual comfort and building energy consumption through facade control using reinforcement learning](https://www.nature.com/articles/s41598-026-67633-4)** · *Scientific Reports*

  [Paper](https://www.nature.com/articles/s41598-026-67633-4)

  DQN选择关闭、半开和打开三种立面状态，奖励联合能源项与DGP惩罚，提供多城市气象条件下策略比较的简化接口。

- **[2026-09-10] [Multi-Criteria Evaluation of South Classroom Windows Forms in BWh Climate: Daylight Performance, View Quality and Energy Efficiency](https://solarlits.com/article/jd-2026-00187)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00187)

  固定窗墙比并改变十种窗洞形状及分割方式，联合sDA、ASE、UDI、照明能耗和窗外视野质量，以MCDM/TOPSIS比较排序。

- **[2026-09-09] [Machine-learning-based surrogate models for daylight–glare optimisation in adaptive-reuse heritage buildings](https://doi.org/10.1177/17442591261483172)** · *Journal of Building Physics*

  [Paper](https://doi.org/10.1177/17442591261483172)

  将六个控制点各五档的15625种反射器形状组织为设计空间，以7500次ClimateStudio模拟训练树模型和MLP；使用Spearman与Recall@TopK评价筛选，再模拟确认入选与随机候选。

- **[2026-08-01] [Transfer learning-based multi-physics surrogate modeling and low-carbon optimization for complex public buildings](https://doi.org/10.1016/j.energy.2026.141159)** · *Energy*

  [Paper](https://doi.org/10.1016/j.energy.2026.141159)

  把源建筑多任务网络迁移到商场，减少目标域标注需求，并将代理接入低碳设计优化；采光属于联合性能任务。

- **[2026-07-27] [A human–shading interaction approach for deriving personal vertical illuminance setpoints for shading control in shared offices](https://doi.org/10.1016/j.buildenv.2026.115047)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115047)

  从共享办公室人—遮阳交互与HDR竖直照度推导个人阈值，按时间、工位及视向分析容忍度和调整时延。

  90百分位用于推导情境化行为阈值，工位、视向和时间共同定义样本。比较可分别标记遮阳操作者与受影响同事，记录动作延迟、竖直照度及主动偏好反馈。

- **[2026-07-15] [Real-time optimization of a dynamic solar PV integrated shading design with data-driven reactive control and spatial daylighting prediction](https://doi.org/10.1016/j.buildenv.2026.114718)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114718) · [Project](https://researchportal.hkust.edu.hk/en/publications/real-time-optimization-of-a-dynamic-solar-pv-integrated-shading-d/)

  以竖向平移与单轴旋转形成255种光伏遮阳构型，用数据驱动空间采光/眩光预测支持实时反应控制，同时权衡视野及发电。

  255种平移/旋转构型用于空间采光与眩光预测。比较可固定单窗几何、PV计量和基线控制，分别报告代理精度、视野、发电、照明及全年净能源，并接续现场闭环评价。

- **[2026-07-06] [Glare Mitigation using a Differentiable Unified Glare Rating](https://arxiv.org/abs/2607.04796)** · *EGSR 2026 — Symposium Track*

  [Paper](https://arxiv.org/abs/2607.04796) · [PDF](https://arxiv.org/pdf/2607.04796) · [Code](https://github.com/LinasBeres/differentiable-unified-glare-rating)

  用眼部PSF光学散射稳定蒙特卡洛亮度图，以sigmoid软边界替代眩光源二值分割；UGR梯度反传到粗糙度、折射率及光源遮罩，背景亮度参与对比度优化。

- **[2026-06-26] [Intelligent Control Strategies for Kinetic Façades Using Artificial Neural Networks and Multi-Criteria Decision-Making: Achieving Energy Efficiency and Visual Comfort](https://solarlits.com/article/jd-2026-00119)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00119) · [PDF](https://solarlits.com/jd/pdf/13-347.pdf)

  以3200组采光样本和25740组逐时能耗模拟训练两个ANN，再让模糊、穷举、加权评分及垂直照度策略共享同一预测接口。

- **[2026-06-26] [Adaptive lighting control in intelligent buildings using artificial neural networks: design, implementation, and experimental validation](https://www.nature.com/articles/s41598-026-58858-4)** · *Scientific Reports*

  [Paper](https://www.nature.com/articles/s41598-026-58858-4) · [PDF](https://www.nature.com/articles/s41598-026-58858-4.pdf)

  离线训练前馈ANN，将权重及激活运算嵌入Loxone控制器，经DALI-2统一调光；60秒反馈循环把日光、人员状态与500lx最低工作面照度相连。

- **[2026-06-15] [An integrated framework for optimizing daylighting and thermal performance of subtropical secondary school buildings via measurement, simulation and machine learning](https://doi.org/10.1016/j.enbuild.2026.117501)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117501)

  现场环境与七级感觉票校准热舒适评价，规则化形态生成与多目标搜索构造方案，再以GBR代理和SHAP解释楼层、排数及教室组织的性能贡献。

- **[2026-06-10] [Optimizing Horizontal Shading Devices for Daylight Performance and Energy Efficiency in Kathmandu's Office Buildings: A Multi-Objective Study Under Current and Future Climate Scenarios](https://solarlits.com/article/jd-2026-00117)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00117)

  枚举遮阳片数、深度和角度，先求Pareto前沿，再施加最低采光条件并聚类设计策略；跨SSP2-4.5和SSP5-8.5情景比较。

- **[2026-05-01] [Surrogate model-based design optimization of modular façades under multifunctional scenarios](https://doi.org/10.1016/j.buildenv.2026.114475)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114475)

  将12×18立面板开口率编码为图像，以GAN预测DA、眩光自主率和热舒适年度场，再连接NSGA-II探索三种空间布局。

  12×18立面板网格与三种空间布局定义新加坡教学建筑案例。比较可固定搜索和高保真预算，分别计量单次代理求值、全流程时间、DA、眩光与热舒适，并复核所选方案。

- **[2026-04-27] [Enhancing Building Energy Efficiency with a Modular AI-based Smart Lighting System](https://doi.org/10.1145/3798095)** · *ACM Transactions on Sensor Networks*

  [Paper](https://doi.org/10.1145/3798095)

  主灯具将SVR日光估计转为从灯具分区调光，外部传感器与固定几何、反射率及太阳位置共同输入；工作面测量用于模型训练和评价。

- **[2026-04-16] [Rapid Evaluation of University Classrooms Using an MLP Classification Model Based on Daylight–Thermal Performance](https://www.mdpi.com/2075-5309/16/8/1566)** · *Buildings*

  [Paper](https://www.mdpi.com/2075-5309/16/8/1566) · [PDF](https://www.mdpi.com/2075-5309/16/8/1566/pdf)

  用NSGA-II历史方案生成Pareto分类标签，2500方案中312正例与2188其他方案；比较MLP和树模型，使设计筛选直接输出方案类别。


[![从现场原型连接多目标设计与分类评价](assets/figures/classroom-pareto-mlp-2026-fig-01.png)](assets/figures/classroom-pareto-mlp-2026-fig-01.png)

**从现场原型连接多目标设计与分类评价。** 教室研究将现场资料与形态抽象、多目标优化、分类代理和SHAP解释串联。采光、眩光和热工目标分别进入评价，优化样本及分类标签保留各自生成阶段。

图1 · Jin Yan et al. · [Paper](https://www.mdpi.com/2075-5309/16/8/1566) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-04-12] [Optimization -informed design of office buildings in Egypt’s new capital using supervised machine learning regression and genetic algorithms](https://doi.org/10.1016/j.buildenv.2026.114614)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114614) · [Project](https://discovery.ucl.ac.uk/id/eprint/10224241/)

  参数化形态、窗墙比和遮阳与环境模拟连接，回归器按不同性能目标选择，再与遗传搜索构成设计反馈。EUI的最佳模型为Bayesian Ridge，其他目标采用梯度提升。

- **[2026-04] [User-centered multi-objective optimization of photovoltaic blinds geometric design integrating daylighting, energy, and visual preference via XGBoost, NSGA-II, discrete choice experiments](https://doi.org/10.1016/j.jobe.2026.115883)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115883)

  连接XGBoost性能代理、NSGA-II与VR离散选择实验，在满足性能约束的百叶几何方案中纳入使用者视觉偏好。

  VR离散选择用于解释和筛选满足性能约束的Pareto方案。比较可固定几何集合、视觉呈现和选择预算，分别报告采光、能源、选择概率及长期实际使用反馈。

- **[2026-02-01] [Learning personalized visual comfort: A data-driven adaptive shading control framework using artificial intelligence](https://doi.org/10.1016/j.enbuild.2025.116801)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116801)

  CNN从多日百叶人工干预行为学习个人照度及DGP范围；4860种模拟住户画像训练后，以一名真实住户做初步现场测试。

  4860种模拟画像与一名真实住户的初步测试分别列账。约70%行为不匹配下降和68%→83%接受率主要对应模拟；比较可联报主动覆盖、未操作区间和明确偏好反馈，并追踪跨人适应预算。

- **[2026-01] [Daylight-thermal-energy integrated optimisation framework for gymnasium roofs: Generative adversarial network and random forest non-dominated sorting genetic algorithm](https://doi.org/10.1016/j.jobe.2025.114651)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.114651)

  四项天窗参数驱动模拟样本，GAN增广性能数据，RF预测三目标，NSGA-III搜索天窗与BIPV折衷。

- **[2026] [Using computer-vision AI for occupant-centric control of solar shading](https://doi.org/10.1051/e3sconf/202675704003)** · *BuildSim Nordic 2026 · E3S Web of Conferences*

  [Paper](https://doi.org/10.1051/e3sconf/202675704003) · [PDF](https://vbn.aau.dk/ws/portalfiles/portal/868770292/e3sconf_buildsim-nordic2026_04003.pdf)

  人脸检测后以微调VGG-16识别眩光不适，外部照度与规则控制器共同决定百叶开合，并通过再次识别更新状态。

- **[2025-07] [A simple yet powerful dimensionality reduction method for annual daylighting prediction and its inverse process via pix2pix](https://doi.org/10.1016/j.jobe.2025.112410)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.112410) · [Dataset](https://drive.google.com/drive/folders/1yek8wcMIn5UetRKCa71XmJXRkjJ7iHsF?usp=sharing)

  将房间三维尺寸与开窗信息编码为二维输入，以pix2pix预测年度采光，并从目标性能图反求开窗配置。

- **[2022-01] [PCA-ANN integrated NSGA-III framework for dormitory building design optimization: Energy efficiency, daylight, and thermal comfort](https://doi.org/10.1016/j.apenergy.2021.117828)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2021.117828)

  以PCA-ANN整合两种宿舍类型代理，结合NSGA-III和建筑师条件决策探索多目标设计。

- **[2021-12] [Multi-objective building design optimization considering the effects of long-term climate change](https://doi.org/10.1016/j.jobe.2021.102904)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2021.102904)

  未来TMY变形天气驱动ANN代理与多目标优化，对比湿热地区课堂的能耗、热舒适和采光；将建筑寿命期天气纳入设计比较。

### 城市阴影与环境光

- **[2026-11-18] [ShadowTransfer: A Geographic Transfer Benchmark for Overhead Shadow Detection](https://neurips.cc/virtual/2026/poster/139054)** · *NeurIPS 2026 — Evaluations and Datasets*

  [Paper](https://neurips.cc/virtual/2026/poster/139054) · [Project](https://shagun8.github.io/shadowtransfer/) · [Code](https://github.com/shagun8/shadowtransfer) · [Dataset](https://huggingface.co/datasets/shagunmittal/ShadowTransfer)

  以4500个人工核验mask和留一城市协议测量阴影分割的地理迁移，比较适应方法并诊断特征/置信度变化。

- **[2026-10-14] [Optimizing the Tree Allocation Problem for Sustainable Neighborhoods Using Surrogate Models for Daylight, Solar Radiation, Outdoor Comfort, and View Assessment](https://solarlits.com/article/jd-2026-00193)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00193) · [PDF](https://solarlits.com/jd/pdf/13-646.pdf)

  每种树木布局1000个模拟样本训练ANN预测UTCI与立面辐射，NSGA-II优化20个参数，UDI与绿视率进入约束，K-means组织五类代表方案。

- **[2026-10] [How do urban morphology and façade design parameters synergistically affect building energy use, daylight, and outdoor thermal comfort? Explainable machine learning-based approach](https://doi.org/10.1016/j.buildenv.2026.115010)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115010)

  Grasshopper中用LHS构造形态—立面参数组合，以物理模拟生成EUI、DF和UTCI，再训练解释性模型并分析SHAP交互及阈值。

- **[2026-09-10] [Bidirectional Multimodal Fusion of Sky Images and Time-Series for Solar Forecasting with Large Language Models](https://arxiv.org/abs/2609.11135)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.11135) · [PDF](https://arxiv.org/pdf/2609.11135)

  对齐天空图像与时间序列patch后双向融合，再映射到LLM嵌入；按多云/晴天和少样本条件分层评价。

- **[2026-09-01] [Urban daylight model with open-source and GIS-based tools: A case study in Italy](https://doi.org/10.1016/j.buildenv.2026.114971)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114971)

  以QGIS、Blender和VI-Suite连接100个立面—房间原型与约29,000个立面平面，将Radiance结果映射到卡塔尼亚城市建筑。

- **[2026-08-06] [FarSky: Task-Aware Latent-Space Coupling for Generative Intra-Hour Solar Forecasting](https://arxiv.org/abs/2608.11254)** · *arXiv*

  [Paper](https://arxiv.org/abs/2608.11254) · [PDF](https://arxiv.org/pdf/2608.11254)

  多任务自编码器联合重建天空和估计辐照度，扩散模型预测未来潜变量，直接由潜空间解码数值预报与随机样本。

- **[2026-07] [Assessing daylight, window view, and visual privacy in high-density urban housing: A study of 10,420 rooms in New York City](https://doi.org/10.1016/j.buildenv.2026.114680)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114680)

  联合考察纽约10,420个居住空间的采光、窗景与视觉隐私，以RDS、Viewscore和PSAR分别计算三类指标。

- **[2026-05-19] [ShadeBench: A Benchmark Dataset for Building Shade Simulation in Sustainable Society](https://doi.org/10.1145/3770855.3819044)** · *KDD 2026 — AI for Sciences*

  [Paper](https://doi.org/10.1145/3770855.3819044) · [Project](https://darl-genai.github.io/shadebench/) · [Code](https://github.com/LongchaoDa/DeepShade_repo) · [Dataset](https://huggingface.co/datasets/DARL-ASU/ShadeBench)

  对齐卫星影像、模拟阴影、文本与三维建筑网格，形成城市遮阴多任务基准；正式来源确认AI for Sciences轨道。

- **[2026-04] [A Non-Invasive stacked ensemble framework with shadow correction for Cost-Effective daylight illuminance prediction in buildings](https://doi.org/10.1016/j.enbuild.2026.117116)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117116)

  将贝叶斯优化stacking基础预测与BIC引导分区阴影修正解耦，用修正模块处理遮挡比例变化。

  基础stacking与BIC分区阴影修正分别评价，训练数据来源和部署传感需求各自列账。比较可固定基础预测器，改变遮挡比例与修正信息量，联合记录分区误差、校准成本和新场景表现。

- **[2026-03-16] [Integrating Weather Foundation Model and Satellite to Enable Fine-Grained Solar Irradiance Forecasting](https://doi.org/10.1145/3770855.3818436)** · *KDD 2026 Applied Data Science*

  [Paper](https://doi.org/10.1145/3770855.3818436) · [Code](https://github.com/DAMO-DI-ML/Baguan-solar)

  Baguan-solar结合天气基础模型和高分辨率卫星，以连续昼夜中间状态预测支持公里级24小时太阳辐照度预报。

- **[2026-03-02] [Radiometrically Consistent Gaussian Surfels for Inverse Rendering](https://proceedings.iclr.cc/paper_files/paper/2026/hash/58cbe393b4254da8966780a40d023c0b-Abstract-Conference.html)** · *ICLR 2026*

  [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/58cbe393b4254da8966780a40d023c0b-Abstract-Conference.html) · [Project](https://qbhan.github.io/radiogs-page/) · [Code](https://github.com/qbhan/RadioGS-public)

  约束高斯面元学习辐亮度与物理渲染结果的残差，在未观测视角上监督间接光，以二维高斯光线追踪支持逆渲染。

- **[2026-03] [Predicting pedestrian-level melanopic illuminance from multi-source urban data with explainable machine learning](https://doi.org/10.1016/j.buildenv.2026.114276)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114276)

  以14处场地652点光谱测量与卫星、植被、建筑和POI数据训练XGBoost，绘制南京夜间行人尺度melanopic EDI。

- **[2026-02-01] [LightCity: An Urban Dataset for Outdoor Inverse Rendering and Reconstruction under Multi-illumination Conditions](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_LightCity_An_Urban_Dataset_for_Outdoor_Inverse_Rendering_and_Reconstruction_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_LightCity_An_Urban_Dataset_for_Outdoor_Inverse_Rendering_and_Reconstruction_ICCV_2025_paper.html) · [Project](https://23wjj.github.io/LightCity/) · [Dataset](https://huggingface.co/datasets/whalejj/LightCity)

  合成城市数据结合300余天空图、街道/航拍视角及5万余图像，支持内在分解、逆渲染和多光照重建。

- **[2026-01-20] [VENI: Variational Encoder for Natural Illumination](https://openaccess.thecvf.com/content/CVPR2026/html/Walker_VENI_Variational_Encoder_for_Natural_Illumination_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Walker_VENI_Variational_Encoder_for_Natural_Illumination_CVPR_2026_paper.html) · [Project](https://paul-pw.github.io/veni/) · [Code](https://github.com/paul-pw/veni) · [Dataset](https://github.com/paul-pw/veni#download-data-and-pretrained-models)

  以VN-ViT编码器和条件神经场构建SO(2)旋转等变VAE，学习自然环境光分布与平滑潜空间。

- **[2025-12-24] [MVInverse: Feed-forward Multiview Inverse Rendering in Seconds](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_MVInverse_Feed-forward_Multiview_Inverse_Rendering_in_Seconds_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_MVInverse_Feed-forward_Multiview_Inverse_Rendering_in_Seconds_CVPR_2026_paper.html) · [Project](https://maddog241.github.io/mvinverse-page/) · [Code](https://github.com/Maddog241/mvinverse)

  多视图前馈网络恢复一致的反照率、粗糙度、金属度、法线和阴影，另以未标注真实视频进行一致性微调。

- **[2025-11-28] [GLOW: Global Illumination-Aware Inverse Rendering of Indoor Scenes Captured with Dynamic Co-Located Light & Camera](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_GLOW_Global_Illumination-Aware_Inverse_Rendering_of_Indoor_Scenes_Captured_with_CVPRF_2026_paper.html)** · *CVPR 2026 Findings*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_GLOW_Global_Illumination-Aware_Inverse_Rendering_of_Indoor_Scenes_Captured_with_CVPRF_2026_paper.html) · [Project](https://glow-inverse-rendering.github.io/) · [Code](https://github.com/GLOW-Inverse-Rendering/glow-release)

  神经隐式表面与动态辐亮度缓存处理室内互反射、近场移动光及高光，联合优化几何与反射属性。


## 来源索引

### Sustainable Cities and Society (3)






* [2026.11] [Urban form determines the paths that solar radiation reaches and distributes within cities: A systematic review](https://doi.org/10.1016/j.scs.2026.108020) · *Sustainable Cities and Society* 

* [2025.03] [The impact of urban morphology on sunlight availability at urban and neighborhood scales: A systematic review](https://doi.org/10.1016/j.scs.2025.106194) · *Sustainable Cities and Society* 

* [2024.11] [Daylighting performance prediction model for linear layouts of teaching building clusters utilizing deep learning](https://doi.org/10.1016/j.scs.2024.105821) · *Sustainable Cities and Society*

### KDD 2026 — AI for Sciences (1)






* [2026.05] **ShadeBench** — [ShadeBench: A Benchmark Dataset for Building Shade Simulation in Sustainable Society](https://doi.org/10.1145/3770855.3819044) · *KDD 2026 — AI for Sciences* [Project](https://darl-genai.github.io/shadebench/) [Dataset](https://huggingface.co/datasets/DARL-ASU/ShadeBench) [Code](https://github.com/LongchaoDa/DeepShade_repo)

### Journal of Building Engineering (11)






* [2026.05] [High dynamic range imaging for visual comfort prediction in building entryways using luminance mapping and deep regression modeling](https://doi.org/10.1016/j.jobe.2026.116224) · *Journal of Building Engineering* 

* [2026.05] [Quantifying visual comfort of daylight in offices: An experimental study linking illuminance to visual perception factors](https://doi.org/10.1016/j.jobe.2026.116225) · *Journal of Building Engineering* 

* [2026.05] [Daylight-linked lighting control sensing: Real-time prediction of daylight illuminance distribution using non-intrusive image](https://doi.org/10.1016/j.jobe.2026.116166) · *Journal of Building Engineering* 

* [2026.04] [User-centered multi-objective optimization of photovoltaic blinds geometric design integrating daylighting, energy, and visual preference via XGBoost, NSGA-II, discrete choice experiments](https://doi.org/10.1016/j.jobe.2026.115883) · *Journal of Building Engineering* 

* [2026.01] [Daylight-thermal-energy integrated optimisation framework for gymnasium roofs: Generative adversarial network and random forest non-dominated sorting genetic algorithm](https://doi.org/10.1016/j.jobe.2025.114651) · *Journal of Building Engineering* 

* [2025.10] [Daylighting performance prediction tool for early design stages using machine learning](https://doi.org/10.1016/j.jobe.2025.113496) · *Journal of Building Engineering* 

* [2025.07] [A simple yet powerful dimensionality reduction method for annual daylighting prediction and its inverse process via pix2pix](https://doi.org/10.1016/j.jobe.2025.112410) · *Journal of Building Engineering* [Dataset](https://drive.google.com/drive/folders/1yek8wcMIn5UetRKCa71XmJXRkjJ7iHsF?usp=sharing)

* [2025.04] [Utilizing physics-informed neural networks to advance daylighting simulations in buildings](https://doi.org/10.1016/j.jobe.2024.111726) · *Journal of Building Engineering* 

* [2023.04] [How can a daylighting and user-oriented control system be configured? A state-of-the-art critical review](https://doi.org/10.1016/j.jobe.2022.105704) · *Journal of Building Engineering* 

* [2022.07] [Machine learning-based real-time daylight analysis in buildings](https://doi.org/10.1016/j.jobe.2022.104374) · *Journal of Building Engineering* 

* [2021.12] [Multi-objective building design optimization considering the effects of long-term climate change](https://doi.org/10.1016/j.jobe.2021.102904) · *Journal of Building Engineering*

### KDD 2026 Applied Data Science (1)






* [2026.03] [Integrating Weather Foundation Model and Satellite to Enable Fine-Grained Solar Irradiance Forecasting](https://doi.org/10.1145/3770855.3818436) · *KDD 2026 Applied Data Science* [Code](https://github.com/DAMO-DI-ML/Baguan-solar)

### Applied Sciences (1)






* [2026.03] [Machine Learning for Daylight Performance Prediction](https://doi.org/10.3390/app16062757) · *Applied Sciences*

### CVPR 2026 (3)






* [2026.01] **VENI** — [VENI: Variational Encoder for Natural Illumination](https://openaccess.thecvf.com/content/CVPR2026/html/Walker_VENI_Variational_Encoder_for_Natural_Illumination_CVPR_2026_paper.html) · *CVPR 2026* [Project](https://paul-pw.github.io/veni/) [Dataset](https://github.com/paul-pw/veni#download-data-and-pretrained-models) [Code](https://github.com/paul-pw/veni)

* [2025.12] **MVInverse** — [MVInverse: Feed-forward Multiview Inverse Rendering in Seconds](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_MVInverse_Feed-forward_Multiview_Inverse_Rendering_in_Seconds_CVPR_2026_paper.html) · *CVPR 2026* [Project](https://maddog241.github.io/mvinverse-page/) [Code](https://github.com/Maddog241/mvinverse)

* [2025.12] [Lighting in Motion: Spatiotemporal HDR Lighting Estimation](https://openaccess.thecvf.com/content/CVPR2026/html/Bolduc_Lighting_in_Motion_Spatiotemporal_HDR_Lighting_Estimation_CVPR_2026_paper.html) · *CVPR 2026* [Code](https://github.com/Eyeline-Labs/LiMo)

### NeurIPS 2026 — Evaluations and Datasets (1)






* [2026] **ShadowTransfer** — [ShadowTransfer: A Geographic Transfer Benchmark for Overhead Shadow Detection](https://neurips.cc/virtual/2026/poster/139054) · *NeurIPS 2026 — Evaluations and Datasets* [Project](https://shagun8.github.io/shadowtransfer/) [Dataset](https://huggingface.co/datasets/shagunmittal/ShadowTransfer) [Code](https://github.com/shagun8/shadowtransfer)

### ICLR 2026 (1)






* [2026] [Radiometrically Consistent Gaussian Surfels for Inverse Rendering](https://proceedings.iclr.cc/paper_files/paper/2026/hash/58cbe393b4254da8966780a40d023c0b-Abstract-Conference.html) · *ICLR 2026* [Project](https://qbhan.github.io/radiogs-page/) [Code](https://github.com/qbhan/RadioGS-public)

### CVPR 2026 Findings (1)






* [2025.11] **GLOW** — [GLOW: Global Illumination-Aware Inverse Rendering of Indoor Scenes Captured with Dynamic Co-Located Light & Camera](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_GLOW_Global_Illumination-Aware_Inverse_Rendering_of_Indoor_Scenes_Captured_with_CVPRF_2026_paper.html) · *CVPR 2026 Findings* [Project](https://glow-inverse-rendering.github.io/) [Code](https://github.com/GLOW-Inverse-Rendering/glow-release)

### Automation in Construction (1)






* [2025.10] [Automatic evaluation and analysis of indoor visual comfort for sustainable building design using interpretable ensemble learning](https://doi.org/10.1016/j.autcon.2025.106582) · *Automation in Construction · 2026卷期* [Dataset](https://github.com/sggesf/IndoorVisualComfort-Stacking-SHAP) [Code](https://github.com/sggesf/IndoorVisualComfort-Stacking-SHAP)

### ICCV 2025 (1)






* [2025] **LightCity** — [LightCity: An Urban Dataset for Outdoor Inverse Rendering and Reconstruction under Multi-illumination Conditions](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_LightCity_An_Urban_Dataset_for_Outdoor_Inverse_Rendering_and_Reconstruction_ICCV_2025_paper.html) · *ICCV 2025* [Project](https://23wjj.github.io/LightCity/) [Dataset](https://huggingface.co/datasets/whalejj/LightCity)

### ANSI/IES LM-83-23 (1)






* [2023] [ANSI/IES LM-83-23: Approved Method: IES Spatial Daylight Autonomy (sDA) and Annual Sunlight Exposure (ASE)](https://ies.org/products/approved-method-ies-spatial-daylight-autonomy-sda-and-annual-sunlight-exposure-ase/) · *ANSI/IES LM-83-23*

### Applied Energy (2)






* [2022.01] [PCA-ANN integrated NSGA-III framework for dormitory building design optimization: Energy efficiency, daylight, and thermal comfort](https://doi.org/10.1016/j.apenergy.2021.117828) · *Applied Energy* 

* [2010.07] [A review of daylight illuminance determinations and energy implications](https://doi.org/10.1016/j.apenergy.2010.03.004) · *Applied Energy*

### CIE S 026/E:2018 (1)






* [2018] [CIE S 026/E:2018 CIE System for Metrology of Optical Radiation for ipRGC-Influenced Responses to Light](https://doi.org/10.25039/s026.2018) · *CIE S 026/E:2018*

### Trends in Neurosciences (1)






* [2013.11] [Measuring and using light in the melanopsin age](https://doi.org/10.1016/j.tins.2013.10.004) · *Trends in Neurosciences · 2014卷期*

### LBNL Technical Report (1)






* [2013.09] [The Five-Phase Method for Simulating Complex Fenestration with Radiance](https://bies.lbl.gov/publications/five-phase-method-simulating-complex) · *LBNL Technical Report*

### Journal of Building Performance Simulation (1)






* [2013.01] [A validation of the Radiance three-phase simulation method for modelling annual daylight performance of optically complex fenestration systems](https://doi.org/10.1080/19401493.2012.671852) · *Journal of Building Performance Simulation*

### LM-83-12 (1)






* [2012] **LM-83-12** — [LM-83-12: Approved Method: IES Spatial Daylight Autonomy (sDA) and Annual Sunlight Exposure (ASE)](https://webstore.ansi.org/preview-pages/IESNA/preview_IES%2BLM-83-12.pdf) · *LM-83-12*

### Lighting Research & Technology (2)






* [2005.03] [Useful daylight illuminance: a new paradigm for assessing daylight in buildings](https://doi.org/10.1191/1365782805li128oa) · *Lighting Research & Technology* 

* [1983.06] [Daylight coefficients](https://doi.org/10.1177/096032718301500201) · *Lighting Research & Technology*

### SIGGRAPH 1994 (1)






* [1994.07] [The RADIANCE lighting simulation and rendering system](https://doi.org/10.1145/192161.192286) · *SIGGRAPH 1994* [Dataset](https://www.radiance-online.org/download-install/radiance-source-code) [Code](https://github.com/LBNL-ETA/Radiance)

### Solar Energy (3)






- **[2026-11-01] [Non-intrusive prediction of daylight glare probability using CNN-based algorithm for indoor daylighting and solar control](https://doi.org/10.1016/j.solener.2026.115035)** · *Solar Energy*

  [Paper](https://doi.org/10.1016/j.solener.2026.115035)

  CNN提取非侵入式HDR图像特征并结合目标位置坐标，预测朝窗视向的DGP；采集阶段以各位置眼高HDR和Evalglare形成参考。

* [2020.05] [A review on machine learning algorithms to predict daylighting inside buildings](https://doi.org/10.1016/j.solener.2020.03.104) · *Solar Energy* 

* [1993.03] [All-weather model for sky luminance distribution—Preliminary configuration and validation](https://doi.org/10.1016/0038-092x(93)90017-i) · *Solar Energy*

### ACM Transactions on Sensor Networks (1)






- **[2026-04-27] [Enhancing Building Energy Efficiency with a Modular AI-based Smart Lighting System](https://doi.org/10.1145/3798095)** · *ACM Transactions on Sensor Networks*

  [Paper](https://doi.org/10.1145/3798095)

  主灯具将SVR日光估计转为从灯具分区调光，外部传感器与固定几何、反射率及太阳位置共同输入；工作面测量用于模型训练和评价。

### Journal of Architectural Engineering (1)






- **[2026-08-28] [Overcoming Computational Limits in Classroom Lighting Design through Machine Learning–Based Prediction](https://doi.org/10.1061/JAEIED.AEENG-2272)** · *Journal of Architectural Engineering*

  [Paper](https://doi.org/10.1061/JAEIED.AEENG-2272)

  以机器学习代理课堂日光与能源表现，采用留一气候交叉验证评价向新气候迁移的能力，服务早期多目标设计。

### Indoor and Built Environment (1)






- **[2026-10-08] [Explainable artificial intelligence for multimodal visual comfort prediction: Integrating environmental, physiological, and perceptual data](https://doi.org/10.1177/1420326X261490703)** · *Indoor and Built Environment*

  [Paper](https://doi.org/10.1177/1420326X261490703)

  HDR亮度分布、心率变异性、皮电和主观感知共同输入六种集成分类器，以SHAP组织变量贡献。

### BuildSim Nordic 2026 · E3S Web of Conferences (1)






- **[2026] [Using computer-vision AI for occupant-centric control of solar shading](https://doi.org/10.1051/e3sconf/202675704003)** · *BuildSim Nordic 2026 · E3S Web of Conferences*

  [Paper](https://doi.org/10.1051/e3sconf/202675704003) · [PDF](https://vbn.aau.dk/ws/portalfiles/portal/868770292/e3sconf_buildsim-nordic2026_04003.pdf)

  人脸检测后以微调VGG-16识别眩光不适，外部照度与规则控制器共同决定百叶开合，并通过再次识别更新状态。

### Frontiers in Built Environment (1)






- **[2026-12-03] [AI-based DSS framework for multi-objective daylighting optimization of a high-performance office in Nizwa, Oman](https://www.frontiersin.org/journals/built-environment/articles/10.3389/fbuil.2026.1991078/full)** · *Frontiers in Built Environment*

  [Paper](https://www.frontiersin.org/journals/built-environment/articles/10.3389/fbuil.2026.1991078/full) · [PDF](https://publikationen.bibliothek.kit.edu/1000200089/197565108)

  将UDI、cDA、DGP和GA放入Wallacei多目标搜索，以Pareto分析和Composite Performance Score筛选方案；所得性能标注连接后续DSS开发。

### PLOS One (1)






- **[2026-09-25] [Graph attention spatio-temporal graph neural network based human–light interaction modeling for indoor lighting environments](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0358774)** · *PLOS One*

  [Paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0358774)

  异构图注意力与自适应时间注意力表示人员位置、行为和灯具状态，并预测由光照传感器观测的环境响应。

### Journal of Building Physics (1)





- **[2026-09-09] [Machine-learning-based surrogate models for daylight–glare optimisation in adaptive-reuse heritage buildings](https://doi.org/10.1177/17442591261483172)** · *Journal of Building Physics*

  [Paper](https://doi.org/10.1177/17442591261483172)

  将六个控制点各五档的15625种反射器形状组织为设计空间，以7500次ClimateStudio模拟训练树模型和MLP；使用Spearman与Recall@TopK评价筛选，再模拟确认入选与随机候选。

### Buildings (1)





- **[2026-04-16] [Rapid Evaluation of University Classrooms Using an MLP Classification Model Based on Daylight–Thermal Performance](https://www.mdpi.com/2075-5309/16/8/1566)** · *Buildings*

  [Paper](https://www.mdpi.com/2075-5309/16/8/1566) · [PDF](https://www.mdpi.com/2075-5309/16/8/1566/pdf)

  用NSGA-II历史方案生成Pareto分类标签，2500方案中312正例与2188其他方案；比较MLP和树模型，使设计筛选直接输出方案类别。

### Energy (2)





- **[2026-08-01] [Transfer learning-based multi-physics surrogate modeling and low-carbon optimization for complex public buildings](https://doi.org/10.1016/j.energy.2026.141159)** · *Energy*

  [Paper](https://doi.org/10.1016/j.energy.2026.141159)

  把源建筑多任务网络迁移到商场，减少目标域标注需求，并将代理接入低碳设计优化；采光属于联合性能任务。


* [2026.09] [Comparative analysis of machine learning techniques for workplane illuminance estimation and photosensor placement assessment in DLCs](https://doi.org/10.1016/j.energy.2026.141903) · *Energy*

### Scientific Reports (2)





- **[2026-09-10] [An intelligent model for managing visual comfort and building energy consumption through facade control using reinforcement learning](https://www.nature.com/articles/s41598-026-67633-4)** · *Scientific Reports*

  [Paper](https://www.nature.com/articles/s41598-026-67633-4)

  DQN选择关闭、半开和打开三种立面状态，奖励联合能源项与DGP惩罚，提供多城市气象条件下策略比较的简化接口。

- **[2026-06-26] [Adaptive lighting control in intelligent buildings using artificial neural networks: design, implementation, and experimental validation](https://www.nature.com/articles/s41598-026-58858-4)** · *Scientific Reports*

  [Paper](https://www.nature.com/articles/s41598-026-58858-4) · [PDF](https://www.nature.com/articles/s41598-026-58858-4.pdf)

  离线训练前馈ANN，将权重及激活运算嵌入Loxone控制器，经DALI-2统一调光；60秒反馈循环把日光、人员状态与500lx最低工作面照度相连。

### Discover Artificial Intelligence (1)





- **[2026-09-22] [Multi-objective intelligent optimization and control of indoor thermal and light environment based on NNMPC](https://link.springer.com/article/10.1007/s44163-026-02299-5)** · *Discover Artificial Intelligence*

  [Paper](https://link.springer.com/article/10.1007/s44163-026-02299-5)

  改进GA-BP作预测器，按时间滚动训练窗口更新，NSGA-II与MOPSO混合搜索多目标，再以传感反馈连接分区调光与空调执行。

### eCAADe 2026 (1)




- **[2026] [Graph Representation and Operator Sensitivity in GNN-based Daylight Prediction](https://research.tudelft.nl/en/publications/graph-representation-and-operator-sensitivity-in-gnn-based-daylig/)** · *eCAADe 2026*

  [Paper](https://research.tudelft.nl/en/publications/graph-representation-and-operator-sensitivity-in-gnn-based-daylig/)

  比较同质传感网格图与显式区分窗—传感器的异质图；关系特征消融后，对五种消息传递算子分别调参，并测试旋转和统一缩放。

### Energy and Buildings (19)




- **[2026-08-13] [When the sun is in occupants' field of view: assessing discomfort glare, thermal comfort, and overall comfort](https://doi.org/10.1016/j.enbuild.2026.118099)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118099) · [PDF](https://www.sciencedirect.com/science/article/pii/S037877882601159X/pdf)

  Radiance辅助选择中性滤光条件，交叉两级眩光与两级热环境；同步收集环境、生理和问卷，以混合效应模型分析总体舒适。

- **[2026-05] [A virtual reality investigation of dual-aspect classroom daylighting: balancing adolescent satisfaction and daylight provision](https://doi.org/10.1016/j.enbuild.2026.117249)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117249)

  以现场教室建立数字及VR场景，分验证和主实验阶段采集满意、认知与视觉行为，再与年度气候采光指标联合分析窗洞方向、尺寸及景观。

- **[2026-11-15] [EEG-based investigation of indoor occupant tolerance under “three elements of stimuli”: Taking glare perception as an example](https://doi.org/10.1016/j.enbuild.2026.118222)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118222)

  年度采光模拟与K-means提取14种典型刺激，由可控光源重放；小波EEG特征与不耐受行为联合分析，并训练分类器识别行为前的不适相关窗口。

- **[2026-10-15] [Multi-objective optimization of daylighting performance and thermal comfort in elevated subway stations: Integrating field calibration and data-driven analysis](https://doi.org/10.1016/j.enbuild.2026.117928)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117928)

  以车站类型调查和五站现场测量校准SET*舒适范围，十个建筑参数进入NSGA-II与代理/SHAP分析，联合优化UDI100–2000和年度热舒适。

- **[2026-06-15] [An integrated framework for optimizing daylighting and thermal performance of subtropical secondary school buildings via measurement, simulation and machine learning](https://doi.org/10.1016/j.enbuild.2026.117501)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117501)

  现场环境与七级感觉票校准热舒适评价，规则化形态生成与多目标搜索构造方案，再以GBR代理和SHAP解释楼层、排数及教室组织的性能贡献。



* [2026.12] [Modeling global vertical solar illuminance on building façades using adaptive neuro-fuzzy inference systems under all-sky conditions](https://doi.org/10.1016/j.enbuild.2026.118361) · *Energy and Buildings* 

* [2026.10] [Prediction and multi-objective optimization of daylighting and energy performance in the university library atrium using explainable ensemble model and NSGA-II](https://doi.org/10.1016/j.enbuild.2026.117830) · *Energy and Buildings* 

* [2026.09] [A calibrated white-box digital twin for predictive blind control: A passive strategy to balance solar-driven thermal loads mitigation and daylight availability](https://doi.org/10.1016/j.enbuild.2026.117799) · *Energy and Buildings* 

* [2026.08] [Generalizable annual daylighting performance prediction: Algorithm model for combining DA from individual windows](https://doi.org/10.1016/j.enbuild.2026.117687) · *Energy and Buildings* 

* [2026.07] [Multi-point indoor illuminance prediction using hybrid LSTM-XGBoost for daylight-responsive lighting control](https://doi.org/10.1016/j.enbuild.2026.117579) · *Energy and Buildings* 

* [2026.07] [Generalizable annual daylighting performance prediction: Unified-field encoding for partitioned interiors](https://doi.org/10.1016/j.enbuild.2026.117541) · *Energy and Buildings* 

* [2026.06] [The influence of daytime on discomfort glare: Results of an inter-laboratory comparative study](https://doi.org/10.1016/j.enbuild.2026.117470) · *Energy and Buildings* 

* [2026.04] [A Non-Invasive stacked ensemble framework with shadow correction for Cost-Effective daylight illuminance prediction in buildings](https://doi.org/10.1016/j.enbuild.2026.117116) · *Energy and Buildings* 

* [2026.02] [Technologies, conflicts, and advancements in multi-objective optimization of thermal – daylight coupling and building energy consumption for flat skylights: A review](https://doi.org/10.1016/j.enbuild.2025.116926) · *Energy and Buildings* 

* [2026.02] [Learning personalized visual comfort: A data-driven adaptive shading control framework using artificial intelligence](https://doi.org/10.1016/j.enbuild.2025.116801) · *Energy and Buildings* 

* [2024.03] [Influence of geometrical levels of detail and inaccurate material optical properties on daylight simulation](https://doi.org/10.1016/j.enbuild.2024.113924) · *Energy and Buildings* 

* [2024.02] [A predictive model for daylight performance based on multimodal generative adversarial networks at the early design stage](https://doi.org/10.1016/j.enbuild.2023.113876) · *Energy and Buildings* 

* [2006.07] [Evaluation methods and development of a new glare prediction model for daylight environments with the use of CCD cameras](https://doi.org/10.1016/j.enbuild.2006.03.017) · *Energy and Buildings* 

* [2001.09] [Validation of dynamic RADIANCE-based daylight simulations for a test office with external blinds](https://doi.org/10.1016/s0378-7788(01)00058-5) · *Energy and Buildings*

### Building and Environment (34)




- **[2026-11-01] [Task-dependent effects of dynamic daylight on alertness and cognitive control in a university multimedia classroom](https://doi.org/10.1016/j.buildenv.2026.115154)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115154)

  重复测量设计交叉三类窗帘开口与三个时段，收集SART、Stroop、问卷、ECG和fNIRS，以混合模型分析任务、时间和光照波动的关联。

- **[2026-05] [Spectral power distributions regulate pupillary adaptive adjustment via Melanopic equivalent daylight illuminance: A basis for optimizing healthy luminous environments](https://doi.org/10.1016/j.buildenv.2026.114469)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114469)

  同亮度下改变CCT与SPD，联合眼动瞳孔、主观明亮及EEG响应；通过固定mel-EDI的条件分析光谱与色温作用。

- **[2026-07-15] [Advancing spectrally selective window design: From energy–centric to energy–daylight–color coupling](https://doi.org/10.1016/j.buildenv.2026.114708)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114708)

  固定可见波段平均透射率，改变八种代表性窗谱，以实测360–830nm全年日光为边界，比较颜色、显色及melanopic/photopic比。

- **[2026-10-01] [Spatiotemporal and occupant-centered assessment of circadian-effective daylight exposure in a single-sided window room in Sapporo](https://doi.org/10.1016/j.buildenv.2026.115046)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115046)

  ALFA模拟交叉窗朝向、视向、深度、季节和天气，以回归及概率方式评价眼部melanopic EDI及阈值覆盖。

- **[2026-06-25] [A machine learning approach for predicting thermal and visual comfort in naturally ventilated hospital buildings in rural regions](https://doi.org/10.1016/j.buildenv.2026.114663)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114663)

  六类机器学习模型结合网格搜索、RFECV和SHAP，对现场环境与人员特征分别建立视觉及热舒适预测。

- **[2026-10] [How do urban morphology and façade design parameters synergistically affect building energy use, daylight, and outdoor thermal comfort? Explainable machine learning-based approach](https://doi.org/10.1016/j.buildenv.2026.115010)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115010)

  Grasshopper中用LHS构造形态—立面参数组合，以物理模拟生成EUI、DF和UTCI，再训练解释性模型并分析SHAP交互及阈值。


- **[2026-04-12] [Optimization -informed design of office buildings in Egypt’s new capital using supervised machine learning regression and genetic algorithms](https://doi.org/10.1016/j.buildenv.2026.114614)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114614) · [Project](https://discovery.ucl.ac.uk/id/eprint/10224241/)

  参数化形态、窗墙比和遮阳与环境模拟连接，回归器按不同性能目标选择，再与遗传搜索构成设计反馈。EUI的最佳模型为Bayesian Ridge，其他目标采用梯度提升。

- **[2026-10-01] [Multi-objective optimisation of building envelopes: A surrogate-assisted three-tier verification framework](https://doi.org/10.1016/j.buildenv.2026.115340)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115340)

  NSGA-III与Matérn高斯过程组织快速搜索，标准级计算和EnergyPlus/Radiance逐级复核全部789个Pareto方案；把解析目标搜索效率与高保真前沿质量分别量化。


- **[2026-04-15] [A spatiotemporal indoor thermal and visual quality prediction framework based on a structured multi-branch CNN–LSTM network](https://doi.org/10.1016/j.buildenv.2026.114378)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114378)

  空间聚类组织预测分区，多分支CNN–LSTM学习空间与时序特征，SHAP–NMI连接输入贡献与特征关联。

- **[2026-06-25] [Multi-indicator performance prediction in residential buildings: A multimodal fusion method based on cross-attention](https://doi.org/10.1016/j.buildenv.2026.114603)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114603)

  图像、文字、数值和拓扑轮流作为Query读取其余模态，再以任务注意力联合预测UDI、PMV、EUI与运行碳排。

* [2026.12] [Geometrical levels of detail for indoor daylight simulation: An aperture-aware definition](https://doi.org/10.1016/j.buildenv.2026.115367) · *Building and Environment* [Dataset](https://doi.org/10.4121/aea693b6-6626-4862-a09c-2d4d0753d6f2) [Code](https://doi.org/10.4121/aea693b6-6626-4862-a09c-2d4d0753d6f2)

* [2026.12] [Multi-objective generative design of floor plans and windows for energy use, thermal comfort, and daylight performance in a Seoul apartment unit](https://doi.org/10.1016/j.buildenv.2026.115357) · *Building and Environment* 

* [2026.11] [Real-time dimming control of integrated daylight and electric lighting systems using a multimodal generative surrogate model](https://doi.org/10.1016/j.buildenv.2026.115203) · *Building and Environment* 

* [2026.09] [Integrating obstruction effect into daylighting design for home-offices through an interpretable decision-tree model](https://doi.org/10.1016/j.buildenv.2026.115291) · *Building and Environment* 

* [2026.09] [Urban daylight model with open-source and GIS-based tools: A case study in Italy](https://doi.org/10.1016/j.buildenv.2026.114971) · *Building and Environment* 

* [2026.07] [A human–shading interaction approach for deriving personal vertical illuminance setpoints for shading control in shared offices](https://doi.org/10.1016/j.buildenv.2026.115047) · *Building and Environment* 

* [2026.07] [Real-time optimization of a dynamic solar PV integrated shading design with data-driven reactive control and spatial daylighting prediction](https://doi.org/10.1016/j.buildenv.2026.114718) · *Building and Environment* [Project](https://researchportal.hkust.edu.hk/en/publications/real-time-optimization-of-a-dynamic-solar-pv-integrated-shading-d/)

* [2026.07] [Assessing daylight, window view, and visual privacy in high-density urban housing: A study of 10,420 rooms in New York City](https://doi.org/10.1016/j.buildenv.2026.114680) · *Building and Environment* 

* [2026.06] [Interpretable predictive model-based architectural design strategies for mitigating reflected daylight glare in urban residential buildings](https://doi.org/10.1016/j.buildenv.2026.114621) · *Building and Environment* 

* [2026.05] [Surrogate model-based design optimization of modular façades under multifunctional scenarios](https://doi.org/10.1016/j.buildenv.2026.114475) · *Building and Environment* 

* [2026.05] [A Kriging-Markov hybrid method for real-time spatiotemporal indoor daylight prediction under data-sparse and sensor-limited conditions toward adaptive daylight control applications](https://doi.org/10.1016/j.buildenv.2026.114465) · *Building and Environment* 

* [2026.04] [Enabling scalable, human-centric daylight assessment: A validated open-source sensing system for spatial-spectral monitoring in buildings](https://doi.org/10.1016/j.buildenv.2026.114364) · *Building and Environment* [Code](https://github.com/NMBU-BuildingPhysics/SpatialSpectralMonitoring)

* [2026.04] [Cloud-based application for indoor daylight performance analysis through BIM-GIS Integration](https://doi.org/10.1016/j.buildenv.2026.114376) · *Building and Environment* [Code](https://github.com/ottertje/compute.rhino3d.appserver)

* [2026.03] [Predicting pedestrian-level melanopic illuminance from multi-source urban data with explainable machine learning](https://doi.org/10.1016/j.buildenv.2026.114276) · *Building and Environment* 

* [2026.03] [Clustering-derived prototypical spectral profiles of glazing for energy, daylighting, and circadian performance](https://doi.org/10.1016/j.buildenv.2026.114239) · *Building and Environment* 

* [2026.02] [Semi-automated indoor geometry reconstruction for daylight simulation](https://doi.org/10.1016/j.buildenv.2025.114045) · *Building and Environment* [Project](https://repository.tudelft.nl/record/uuid%3A2270d2fe-e0f9-4c50-bf58-0f70ee874cc6)

* [2026.02] [Physical embedding on building surface spatial relationships shows better performance in graph-based daylight prediction](https://doi.org/10.1016/j.buildenv.2025.114141) · *Building and Environment* 

* [2026.01] [Multi-objective optimization of daylighting systems for energy efficiency and thermal-visual comfort in buildings: a review](https://doi.org/10.1016/j.buildenv.2025.113921) · *Building and Environment* 

* [2026.01] [Toward AI-assisted, human-centered daylighting operation: Non-invasive daylighting preference evaluation using deep learning](https://doi.org/10.1016/j.buildenv.2025.113761) · *Building and Environment* 

* [2026.01] [Reflected solar glare from building facades: A critical review of assessment methodologies](https://doi.org/10.1016/j.buildenv.2025.113902) · *Building and Environment* 

* [2024.10] [Fusing Transformer and diffusion for high-resolution prediction of daylight illuminance and glare based on sparse ceiling-mounted input](https://doi.org/10.1016/j.buildenv.2024.112163) · *Building and Environment · 2025卷期* 

* [2023.10] [A review and guide on selecting and optimizing machine learning algorithms for daylight prediction](https://doi.org/10.1016/j.buildenv.2023.110822) · *Building and Environment* 

* [2021.12] [Predictive models for daylight performance of general floorplans based on CNN and GAN: A proof-of-concept study](https://doi.org/10.1016/j.buildenv.2021.108346) · *Building and Environment* 

* [2021.08] [Developing a parametric morphable annual daylight prediction model with improved generalization capability for the early stages of office building design](https://doi.org/10.1016/j.buildenv.2021.107932) · *Building and Environment*

### Journal of Daylighting (13)



- **[2026-07-19] [Assessing the Accuracy of Multispectral Simulation Tools for Predicting Non-Visual Lighting Metrics in Sports Hall Building](https://solarlits.com/article/jd-2026-00181)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00181)

  测量垂直照度与光谱辐照度，对Lark的光谱通道边界和通道因子分别校准，比较CS与melanopic EDI相关预测。

- **[2026-10-10] [Parametric Optimization of Shading Devices to Improve Classroom Daylighting Performance](https://solarlits.com/article/jd-2026-00192)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00192)

  Revit/Insight中对四类遮阳形状、长度和角度进行迭代比较，将较优配置逐步组合，联合记录采光、视觉评价和照明能耗。

- **[2026-12-05] [Performance Assessment of a Bio-inspired Adaptive Shading System for Improved Daylighting and Glare Control: An Office Building Case Study](https://solarlits.com/article/jd-2026-00061)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00061)

  把色素细胞的径向伸缩转换为六边形膜片阵列，以每片太阳辐射驱动参数化开合；在原有与遮阳立面间比较垂直眼照度和DGP。

- **[2026-11-26] [Daylight and Thermal Trade-offs of Glazing–Overhang Retrofits in a Hot-Coastal Educational Drawing Hall](https://solarlits.com/article/jd-2026-00058)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00058)

  三种玻璃与三种挑檐深度构成九方案，统一年度天气及HVAC模型；将ASE合规面积换算为暴露面积，以冷负荷作为能耗评分项，并测试权重敏感性。

- **[2026-09-20] [Integrated Multi-Metric Evaluation of Fixed External Shading Strategies and Window-To-Wall Ratio in a Hot–Dry, Clear-Sky Climate](https://solarlits.com/article/jd-2026-00188)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00188)

  三个窗墙比与六类固定遮阳构成受控模拟，以无遮阳方案为基准，共同计算年度采光、能耗和热舒适时数，再细化水平百叶几何。

- **[2026-09-10] [Multi-Criteria Evaluation of South Classroom Windows Forms in BWh Climate: Daylight Performance, View Quality and Energy Efficiency](https://solarlits.com/article/jd-2026-00187)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00187)

  固定窗墙比并改变十种窗洞形状及分割方式，联合sDA、ASE、UDI、照明能耗和窗外视野质量，以MCDM/TOPSIS比较排序。

- **[2026-06-10] [Optimizing Horizontal Shading Devices for Daylight Performance and Energy Efficiency in Kathmandu's Office Buildings: A Multi-Objective Study Under Current and Future Climate Scenarios](https://solarlits.com/article/jd-2026-00117)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00117)

  枚举遮阳片数、深度和角度，先求Pareto前沿，再施加最低采光条件并聚类设计策略；跨SSP2-4.5和SSP5-8.5情景比较。

- **[2026-10-05] [Optimizing Daylighting and Energy Performance through Lightwell Placement with Façade Modifications in a Tropical Public Library](https://solarlits.com/article/jd-2026-00191)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00191)

  比较平面中光井的布置方向，再叠加高窗与光棚，以现场时点照度检查模型，分别计算年度采光和相对EUI。

- **[2026-10-25] [Deterministic Daylight Optimization of Rectangular Window Geometry: Extended Sky Factor Screening and Honeybee–Radiance Evaluation](https://solarlits.com/article/jd-2026-00213)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00213)

  将矩形窗的有限离散空间完整枚举，以扩展Sky Factor及四点TAD筛选，再把合规方案中排名前10%的295个状态送入Honeybee–Radiance。

- **[2026-10-25] [A Multilevel Penalty Function-Based NSGA-II Framework for Vertical Shading Devices: Optimizing Daylight Performance](https://solarlits.com/article/jd-2026-00212)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00212)

  先枚举等深遮阳确定片数范围，再以五个高度控制点表示弯曲轮廓，用分级惩罚引导NSGA-II联合搜索UDI、sDA和ASE。



- **[2026-10-14] [Optimizing the Tree Allocation Problem for Sustainable Neighborhoods Using Surrogate Models for Daylight, Solar Radiation, Outdoor Comfort, and View Assessment](https://solarlits.com/article/jd-2026-00193)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00193) · [PDF](https://solarlits.com/jd/pdf/13-646.pdf)

  每种树木布局1000个模拟样本训练ANN预测UTCI与立面辐射，NSGA-II优化20个参数，UDI与绿视率进入约束，K-means组织五类代表方案。

- **[2026-06-26] [Intelligent Control Strategies for Kinetic Façades Using Artificial Neural Networks and Multi-Criteria Decision-Making: Achieving Energy Efficiency and Visual Comfort](https://solarlits.com/article/jd-2026-00119)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00119) · [PDF](https://solarlits.com/jd/pdf/13-347.pdf)

  以3200组采光样本和25740组逐时能耗模拟训练两个ANN，再让模糊、穷举、加权评分及垂直照度策略共享同一预测接口。


- **[2026-11-13] [Diffuse Horizontal Illuminance Estimation and Predictive Uncertainty Quantification for Daylighting Applications](https://solarlits.com/article/jd-2026-00016)** · *Journal of Daylighting*

  [Paper](https://solarlits.com/article/jd-2026-00016)

  Type-1 Sugeno ANFIS估计散射水平照度，Interval Type-2扩展产生逐样本区间；DHI、太阳高度与天顶亮度构成完整输入，另比较减少传感变量。

### EGSR 2026 — Symposium Track (1)


- **[2026-07-06] [Glare Mitigation using a Differentiable Unified Glare Rating](https://arxiv.org/abs/2607.04796)** · *EGSR 2026 — Symposium Track*

  [Paper](https://arxiv.org/abs/2607.04796) · [PDF](https://arxiv.org/pdf/2607.04796) · [Code](https://github.com/LinasBeres/differentiable-unified-glare-rating)

  用眼部PSF光学散射稳定蒙特卡洛亮度图，以sigmoid软边界替代眩光源二值分割；UGR梯度反传到粗糙度、折射率及光源遮罩，背景亮度参与对比度优化。

### BMVC 2026 (1)


- **[2026-07-23] [Scene Parameter Saliency via Differentiable Light Transport](https://arxiv.org/abs/2607.21562)** · *BMVC 2026*

  [Paper](https://arxiv.org/abs/2607.21562) · [PDF](https://arxiv.org/pdf/2607.21562)

  对渲染图上的标量指标执行一次反向传播，得到场景参数的带符号导数，并按可见材质身份映射回视图；UGR、平均亮度与分类logit各自产生目标相关的参数排序。

### arXiv (10)

- **[2026-11-29] [UniHDR: Universal HDR Reconstruction from a Single Image](https://arxiv.org/abs/2611.40149)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.40149) · [PDF](https://arxiv.org/pdf/2611.40149) · [Code](https://github.com/xpchu/UniHDR)

  未剪切像素在线性响应域锚定扩散过程，按传感噪声调整最后放松步数；从两次未锚定生成步骤估计相机逆响应曲线。

- **[2026-12-01] [HoliLight: Holistic Lighting Understanding, Estimation, and Editing](https://arxiv.org/abs/2612.02776)** · *arXiv*

  [Paper](https://arxiv.org/abs/2612.02776) · [PDF](https://arxiv.org/pdf/2612.02776) · [Project](https://lvsn.github.io/HoliLight/)

  普通照片作为全景中心裁剪，用可编辑ASG光源条件连接光照理解、HDR全景生成和重照明；九漫反射球的渲染损失约束下游光量。

- **[2026-09-10] [Bidirectional Multimodal Fusion of Sky Images and Time-Series for Solar Forecasting with Large Language Models](https://arxiv.org/abs/2609.11135)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.11135) · [PDF](https://arxiv.org/pdf/2609.11135)

  对齐天空图像与时间序列patch后双向融合，再映射到LLM嵌入；按多云/晴天和少样本条件分层评价。

- **[2026-08-06] [FarSky: Task-Aware Latent-Space Coupling for Generative Intra-Hour Solar Forecasting](https://arxiv.org/abs/2608.11254)** · *arXiv*

  [Paper](https://arxiv.org/abs/2608.11254) · [PDF](https://arxiv.org/pdf/2608.11254)

  多任务自编码器联合重建天空和估计辐照度，扩散模型预测未来潜变量，直接由潜空间解码数值预报与随机样本。

- **[2026-12-09] [Artisan3D: Reconstructing 3D Indoor Scenes with Agents that Disambiguate Geometry, Materials, and Lighting](https://arxiv.org/abs/2612.14445)** · *arXiv*

  [Paper](https://arxiv.org/abs/2612.14445) · [PDF](https://arxiv.org/pdf/2612.14445) · [Project](https://fyrichie.github.io/Artisan3D/)

  规划器按测量结果调度五类阶段代理，专用工具和技能处理几何、材质及光源；逐视图差图、指标与语义核验驱动下一步选择。

- **[2026-06-26] [AEGIR: Modeling Area Emitters for Indoor Inverse Rendering using Gaussian Splatting](https://arxiv.org/abs/2606.28635)** · *arXiv*

  [Paper](https://arxiv.org/abs/2606.28635) · [PDF](https://arxiv.org/pdf/2606.28635) · [Project](https://darkgeekms.github.io/projects/aegir/)

  2D高斯表面结合可分裂/裁剪的各向异性面光源，以延迟渲染、多重重要性采样和分阶段正则联合拟合几何、材质及照明。

- **[2026-09-23] [RoomLight: A 2.5D Illumination Prior for Indoor Environments](https://arxiv.org/abs/2609.28300)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.28300) · [PDF](https://arxiv.org/pdf/2609.28300) · [Project](https://andreead-a.github.io/RoomLight/) · [Code](https://github.com/andreead-a/RoomLight)

  VAE联合解码HDR辐亮度与深度，以2.5D面光源表达有限距离、遮挡及视差，接入可微渲染拟合。


- **[2026-12-05] [AIR: Agentic Inverse Rendering of Indoor Lighting and Materials](https://arxiv.org/abs/2612.08726)** · *arXiv*

  [Paper](https://arxiv.org/abs/2612.08726) · [PDF](https://arxiv.org/pdf/2612.08726) · [Project](https://ryu0523.github.io/AIR/) · [Code](https://github.com/Ryu0523/AIR)

  视觉语言代理标注均匀材质区域、玻璃及金属等事实并定位光源；物理工具在均匀区域拟合光强，与材质拟合交替，输出参数不确定度并在新光照下检验分解。

- **[2026-10-15] [Single-stage joint diffusion of sky images and clear-sky index for ultra-short-term irradiance forecasting: what the frame-to-irradiance stage discards](https://arxiv.org/abs/2610.21795)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.21795) · [PDF](https://arxiv.org/pdf/2610.21795)

  在一次扩散过程中联合去噪未来天空图像与晴空指数，辐照度头读取去噪后的天空预览；共享视觉—标量训练保留跨模态信息，同时输出预测分布。

- **[2026-03-05] [Full Dynamic Range Sky-Modelling For Image Based Lighting](https://arxiv.org/abs/2603.05758)** · *arXiv*

  [Paper](https://arxiv.org/abs/2603.05758) · [PDF](https://arxiv.org/pdf/2603.05758) · [Project](https://ianmaquignaz.gitlab.io/projects/deep_sky/icarus/)

  将HDR天空拆为同步LDR曝光组，以逐曝光及跨曝光判别保持结构和连续性，再融合为FDR环境图；太阳位置与云层语义提供条件，天空生成与光照传输共同评价。

