# 采光预测：指标、模拟与比较基线

## 保留输出定义

| 输出 | 原始出处/示例 | 不能省略的实验信息 |
| --- | --- | --- |
| 光照物理量 | [Radiance 1994](https://doi.org/10.1145/192161.192286) | 几何、材料、天空、采样参数、单位及传感网格；亮度与照度区分 |
| UDI | [Nabil/Mardaljevic 2005](https://doi.org/10.1191/1365782805li128oa) | 原始100–2000lux；上下限、时间权重和逐点/全工作面聚合规则 |
| DA空间场 | [MHF 2026](https://doi.org/10.1016/j.enbuild.2026.117541)、[多窗组合2026](https://doi.org/10.1016/j.enbuild.2026.117687) | 照度阈值、占用时段、天气、输出比例/百分数；汇总不保留全部时序重叠 |
| DGI | [稀疏天花输入2025](https://doi.org/10.1016/j.buildenv.2024.112163) | 保留眼高/视向及DGI阈值22，不与DGP概率指标合并；平均误差与事件识别错误分开 |
| DGP | [Wienold/Christoffersen 2006](https://doi.org/10.1016/j.enbuild.2006.03.017) | 视点、视向、亮度数据与主观评价；不当工作面照度的另一名称 |
| 模型中的UDI变体 | [DayANN 2026](https://doi.org/10.3390/app16062757) | 300–3000lux与原始范围分开，不直接合并排行榜 |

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

空间预测按整房间/整几何划分，传感点整体留出；气候、材料和外部遮挡分别测试。年度指标保留阈值附近达标翻转、空间暗区/亮区误差与方案排序。眩光另保留尾部压力集和视向，不仅报告平均R²。多窗任务增加逐时照度组合参照，见[数学例子与研究设计](evidence.md)。

[论文目录](papers.md) · [来源索引](by-source.md)。

## 城市与现场扩展的比较单位

[SCS2025综述](https://doi.org/10.1016/j.scs.2025.106194)区分室内daylight availability、表面solar potential与转换后的PV potential；lux、辐射能量和发电量分别记录，不合并为同一预测标签。城市密度、树木、楼间遮挡、气候范围和验证方式须随模型一起给出。

[JBE2026窗区模型](https://doi.org/10.1016/j.jobe.2026.116166)展示现场日内样本与天气事件的不同粒度。模型训练样本数、独立天数、事件数和房间数分别报告；详细天气留出设计见[证据页](evidence.md)。

## 物理约束与跨地点工具的报告口径

[PINN2025](https://doi.org/10.1016/j.jobe.2024.111726)的目标为DA，[DPPT2025](https://doi.org/10.1016/j.jobe.2025.113496)预测sDA/ASE；点的年度比例、工作面面积比例及太阳暴露分别记录，不把误差直接换成lux。PINN的超参数优化成本与单次推理耗时分开。DPPT原文不同段落的LM编号不一致，复用时核对实际指标阈值、占用时段与计算版本，不根据单一关键词猜测。


## 结构化研究协议

[JSON](../data/study-protocols.json) · [CSV](../data/study-protocols.csv)

协议按任务、输入输出、规模单位、来源标注、划分、泛化、泄漏、指标、基线、预算、版本、入口及许可组织；房间、建筑、时间点、参与者和重采样各用对应统计单位。

## DF链式预测与遮挡条件化的空间场

[MTL-Light](https://doi.org/10.3390/buildings16102025)在384个受控办公房间模拟中串联DF均值、极值及首段达标深度；采用80/20划分、训练内五折选择与折外链式特征。固定数据和调参预算后，改变链顺序并扰动前序输出，可以定位共享信息与误差传播。

[SegFormer DF预印本](https://arxiv.org/abs/2610.33737)结合房间mask及水平／天顶遮挡角，逐窗预测后组合DF。18个真实建筑模型的102房间使用Radiance作参考；低DF表对应90房间子集。按整栋源建筑划分，并分别评价连续DF、阈值面积与房间均值，可以连接局部误差和设计判断。


## 研究协议：独立性、量纲与决策

协议按研究组组织，图像、位置配对、时步、人员与气候区分别计量。室外散射照度通过光度传输接口接入工作面决策；区间半宽明确保存。

| 研究 | 规模 | 指标 | 划分／迁移 |
| --- | --- | --- | --- |
| [Non-intrusive prediction of daylight glare probability using CNN-based algorithm for indoor daylighting and solar control](https://doi.org/10.1016/j.solener.2026.115035) | 1000 HDR_images; 12 predefined_locations; 4 locations_per_image; 4000 image_coordinate_samples | DGP R²; MSE; location error; end-to-end latency |  |
| [Enhancing Building Energy Efficiency with a Modular AI-based Smart Lighting System](https://doi.org/10.1145/3798095) | 230 collection_days; 2 workplane_positions; 6 luminaires; 42 office_area_m2 | illuminance prediction; artificial-lighting demand; installation/cost scenarios |  |
| [Multi-indicator performance prediction in residential buildings: A multimodal fusion method based on cross-attention](https://doi.org/10.1016/j.buildenv.2026.114603) | 14 climate_cities; 5 climate_zones | MAE; RMSE; R²; MAPE; CV-RMSE by target |  |
| [Overcoming Computational Limits in Classroom Lighting Design through Machine Learning–Based Prediction](https://doi.org/10.1061/JAEIED.AEENG-2272) | 4 climate_zones | target-wise prediction; leave-one-climate-out transfer | Leave one climate out; four climates |
| [A spatiotemporal indoor thermal and visual quality prediction framework based on a structured multi-branch CNN–LSTM network](https://doi.org/10.1016/j.buildenv.2026.114378) | 案例协议 | temperature RMSE°C; humidity RMSE%RH; illuminance RMSE lx |  |
| [Diffuse Horizontal Illuminance Estimation and Predictive Uncertainty Quantification for Daylighting Applications](https://solarlits.com/article/jd-2026-00016) | 1 measurement_stations; 1 sampling_interval_minutes; 1 training_years; 5 external_test_years; 95438 training_records | nRMSE; nMBE; nMAE; R²; coverage; interval semi-width klux | Train 2024; external tests 2019–2023 |
| [Explainable artificial intelligence for multimodal visual comfort prediction: Integrating environmental, physiological, and perceptual data](https://doi.org/10.1177/1420326X261490703) | 6 ensemble_classifiers; 3 comfort_classes | classification accuracy; SHAP feature contributions | Leave one subject out |
| [Using computer-vision AI for occupant-centric control of solar shading](https://doi.org/10.1051/e3sconf/202675704003) | 3 people; 2 light_source_directions; 2 light_change_states; 3 repeats_per_case; 36 control_trials; 18 glare_removal_trials; 18 reopening_trials | glare removal success; reopening success; reaction time; subject judgment |  |
| [AI-based DSS framework for multi-objective daylighting optimization of a high-performance office in Nizwa, Oman](https://www.frontiersin.org/journals/built-environment/articles/10.3389/fbuil.2026.1991078/full) | 12 design_variables; 30 preliminary_cases; 450 search_individuals; 89 Pareto_solutions | UDI; cDA; DGP; GA; Composite Performance Score |  |
| [Graph attention spatio-temporal graph neural network based human–light interaction modeling for indoor lighting environments](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0358774) | 7 collection_days; 1 sampling_interval_seconds; 302400 time_steps; 6 human_nodes; 8 luminaire_nodes | MAE;MSE;RMSE;R²;target sensor illuminance | Chronological contiguous70/15/15 |


## 从设计池到现场照明的协议

| 研究 | 样本及单位 | 输出 | 评价 |
| --- | --- | --- | --- |
| [Machine-learning-based surrogate models for daylight–glare optimisation in adaptive-reuse heritage buildings](https://doi.org/10.1177/17442591261483172) | 15625 shape_candidates; 7500 annual_simulations; 119 position_screen_candidates | sDA、平均照度与sDG | RMSE;MAE;R²;Spearman;Recall@TopK;sDA;sDG |
| [Multi-objective optimisation of building envelopes: A surrogate-assisted three-tier verification framework](https://doi.org/10.1016/j.buildenv.2026.115340) | 3 climate_cases; 5 random_seeds; 5 CV_folds; 789 verified_Pareto_designs; 200 initial_LHS_points | 热、结构、采光、成本目标与复核前沿 | R²;Spearman;hypervolume;sDA;ASE1000,250;annual EUI;cost |
| [Intelligent Control Strategies for Kinetic Façades Using Artificial Neural Networks and Multi-Criteria Decision-Making: Achieving Energy Efficiency and Visual Comfort](https://solarlits.com/article/jd-2026-00119) | 3200 daylight_samples; 25740 hourly_energy_simulations; 4 decision_strategies | rUDI、Ev、逐时能耗及控制角度 | R²;MAE;rUDI;Ev;sDA;glare control;annual total energy |
| [Optimizing the Tree Allocation Problem for Sustainable Neighborhoods Using Surrogate Models for Daylight, Solar Radiation, Outdoor Comfort, and View Assessment](https://solarlits.com/article/jd-2026-00193) | 1000 samples_per_allocation; 2 allocation_types; 20 design_parameters; 100 generations; 50 population; 5 clusters | UTCI/辐射代理、UDI/绿视约束 | R²;MAE;UTCI;incident radiation;UDI;green view |
| [Adaptive lighting control in intelligent buildings using artificial neural networks: design, implementation, and experimental validation](https://www.nature.com/articles/s41598-026-58858-4) | 4 field_months; 60 feedback_interval_seconds; 50 training_repeats; 1 control_zones; 500 minimum_illuminance_lux | 灯具调光比例与实测照度/电量 | R²;lighting electrical energy;minimum-illuminance compliance |
| [Optimization -informed design of office buildings in Egypt’s new capital using supervised machine learning regression and genetic algorithms](https://doi.org/10.1016/j.buildenv.2026.114614) | 50 thermal_zones | 能源及环境性能目标 | Target-specific regression error;EUI;environmental objectives |
| [Rapid Evaluation of University Classrooms Using an MLP Classification Model Based on Daylight–Thermal Performance](https://www.mdpi.com/2075-5309/16/8/1566) | 50 survey_classrooms; 10 survey_campuses; 2500 simulated_designs; 312 positive_designs; 2188 other_designs; 2000 training_designs; 500 test_designs; 11 design_parameters | Pareto分类标签 | Accuracy;recall;F1;sDA;UDI;DGP;heating energy |
| [Transfer learning-based multi-physics surrogate modeling and low-carbon optimization for complex public buildings](https://doi.org/10.1016/j.energy.2026.141159) |  | 多任务性能预测及优化候选 | Prediction error;target sample budget;multi-objective performance |
| [An intelligent model for managing visual comfort and building energy consumption through facade control using reinforcement learning](https://www.nature.com/articles/s41598-026-67633-4) | 3 weather_cities; 3 facade_states | 离散动作与模拟能源/DGP | DGP;reported hourly W/m²;action accuracy |
| [Multi-objective intelligent optimization and control of indoor thermal and light environment based on NNMPC](https://link.springer.com/article/10.1007/s44163-026-02299-5) | 5 building_storeys; 8 envelope_variables; 100 optimization_population; 200 optimization_iterations | 环境预测及空调/照明控制 | Target-specific prediction error;illuminance compliance;PPD;IGD;HV;energy |


## 建筑几何与工程评价协议

场景、建筑、构件、运行和候选数量各有单位。混合领域基准保留建筑子集，论文、数据与软件权限分别组织。

| 研究 | 任务与参照 | 规模单位 | 指标 |
| --- | --- | --- | --- |
| [An integrated framework for optimizing daylighting and thermal performance of subtropical secondary school buildings via measurement, simulation and machine learning](https://doi.org/10.1016/j.enbuild.2026.117501) | 现场校准的学校形态与采光多目标设计; 中学现场校准及参数化模拟 |  | Daylight objectives;thermal comfort;energy;GBR error;SHAP;verified Pareto quality |
| [Multi-objective optimization of daylighting performance and thermal comfort in elevated subway stations: Integrating field calibration and data-driven analysis](https://doi.org/10.1016/j.enbuild.2026.117928) | 高架车站窗墙比与透射率耦合设计; 类型调查、武汉五站测量与模拟 | 551 typology_survey_buildings; 5 field_calibration_stations; 10 architectural_parameters | UDI100–2000;SET* comfort;surrogate error;SHAP;Pareto feasibility |
| [How do urban morphology and façade design parameters synergistically affect building energy use, daylight, and outdoor thermal comfort? Explainable machine learning-based approach](https://doi.org/10.1016/j.buildenv.2026.115010) | 城市形态与立面对DF的联合影响; LHS物理性能模拟 | 16 retained_variables; 11 urban_form_variables; 5 facade_variables | DF prediction error;EUI;UTCI;SHAP;parameter interactions |
| [A machine learning approach for predicting thermal and visual comfort in naturally ventilated hospital buildings in rural regions](https://doi.org/10.1016/j.buildenv.2026.114663) | 自然通风医院的视觉舒适分类; 自然通风乡村医院现场调查 | 529 field_feedback_records; 31 reported_variables; 6 model_families | Accuracy;F1;confusion matrix;MSE;RMSE;SHAP |
| [Graph Representation and Operator Sensitivity in GNN-based Daylight Prediction](https://research.tudelft.nl/en/publications/graph-representation-and-operator-sensitivity-in-gnn-based-daylig/) | 采光图表征与消息传递算子的控制比较; 单窗房间采光代理 | 2 graph_formulations; 5 message_passing_operators | DF error;operator variance;feature ablation;rotation/scale response |
| [EEG-based investigation of indoor occupant tolerance under “three elements of stimuli”: Taking glare perception as an example](https://doi.org/10.1016/j.enbuild.2026.118222) | 动态眩光下EEG不适窗口与遮阳行为; 模拟刺激聚类与实验舱重放 | 10 participants; 14 stimulus_profiles; 1896 recorded_minutes; 2 collection_batches | AUC;accuracy;EEG features;stimulus intensity/duration/rate;lead time;false alarms |
| [A virtual reality investigation of dual-aspect classroom daylighting: balancing adolescent satisfaction and daylight provision](https://doi.org/10.1016/j.enbuild.2026.117249) | 双面开窗的VR感知与年度采光比较; 现场教室、VR和气候采光模拟 | 40 presence_questionnaire_participants | IPQ;subjective satisfaction;cognitive tasks;gaze;DA;UDI |
| [When the sun is in occupants' field of view: assessing discomfort glare, thermal comfort, and overall comfort](https://doi.org/10.1016/j.enbuild.2026.118099) | 真实太阳入视野时的光热交叉评价; LOBSTER真人与真实太阳实验 | 2 glare_levels; 2 thermal_levels; 4 factorial_conditions | DGP;visual ratings;thermal ratings;overall comfort;physiology;mixed effects |
| [Spatiotemporal and occupant-centered assessment of circadian-effective daylight exposure in a single-sided window room in Sapporo](https://doi.org/10.1016/j.buildenv.2026.115046) | 时空与视向条件下的眼部m-EDI暴露; Sapporo单房间ALFA模拟 | 1 modeled_room_typologies | m-EDI;area≥250lx;exposure probability;time/season/weather interactions |
| [Advancing spectrally selective window design: From energy–centric to energy–daylight–color coupling](https://doi.org/10.1016/j.buildenv.2026.114708) | 固定平均透射率下的光谱形状比较; 北京全年实测日光谱 | 8 representative_glazing_spectra; 360 spectral_wavelength_min_nm; 830 spectral_wavelength_max_nm | M/P;CCT;color rendering;window-induced color difference;spectral-average transmittance |
| [Spectral power distributions regulate pupillary adaptive adjustment via Melanopic equivalent daylight illuminance: A basis for optimizing healthy luminous environments](https://doi.org/10.1016/j.buildenv.2026.114469) | 光谱、mel-EDI与瞳孔响应校准; 光学实验室受控光源 | 20 participants; 11 LED_channels | mel-EDI;relative pupil diameter;brightness ratings;EEG arousal |
| [Task-dependent effects of dynamic daylight on alertness and cognitive control in a university multimedia classroom](https://doi.org/10.1016/j.buildenv.2026.115154) | 动态日光、任务及时间的多模态评价; 真实大学多媒体教室重复测量 | 44 participants; 3 aperture_conditions; 3 times_of_day; 2 cognitive_tasks | SART;Stroop;illuminance CV;screen/background ratio;ECG;fNIRS;mixed effects |


## 采光设计与校准协议

方案、现场点、球场、日期和配对条件各自保留单位；占用时段、天气与指标定义随研究分别组织。

| 研究 | 规模单位 | 指标 |
| --- | --- | --- |
| [A Multilevel Penalty Function-Based NSGA-II Framework for Vertical Shading Devices: Optimizing Daylight Performance](https://solarlits.com/article/jd-2026-00212) | 5 profile_control_points; 30 population; 60 generations | UDI100–3000;sDA;ASE;feasible fraction;simulator calls |
| [Deterministic Daylight Optimization of Rectangular Window Geometry: Extended Sky Factor Screening and Honeybee–Radiance Evaluation](https://solarlits.com/article/jd-2026-00213) | 48905 viable_window_configurations; 295 Radiance_shortlist_states; 3 field_reference_points | Sky Factor;TAD;DF;contrast ratio;field MAPE;shortlist recall |
| [Optimizing Daylighting and Energy Performance through Lightwell Placement with Façade Modifications in a Tropical Public Library](https://solarlits.com/article/jd-2026-00191) | 1 case_buildings | sDA300/50%;ASE1000,250h;glare;EUI;spatial coverage |
| [Optimizing Horizontal Shading Devices for Daylight Performance and Energy Efficiency in Kathmandu's Office Buildings: A Multi-Objective Study Under Current and Future Climate Scenarios](https://solarlits.com/article/jd-2026-00117) | 210 simulated_designs; 33 nondominated_designs; 16 daylight_feasible_designs; 3 feasible_ASE_zero_designs | sDA;ASE;EUI;Pareto membership;feasibility;climate regret |
| [Multi-Criteria Evaluation of South Classroom Windows Forms in BWh Climate: Daylight Performance, View Quality and Energy Efficiency](https://solarlits.com/article/jd-2026-00187) | 10 window_configurations | sDA;ASE;UDI;lighting energy;quality of view;TOPSIS sensitivity |
| [Integrated Multi-Metric Evaluation of Fixed External Shading Strategies and Window-To-Wall Ratio in a Hot–Dry, Clear-Sky Climate](https://solarlits.com/article/jd-2026-00188) | 3 WWR_scenarios; 6 fixed_shading_families | sDA;UDI;ASE;EUI;thermal comfort hours;feasibility |
| [Daylight and Thermal Trade-offs of Glazing–Overhang Retrofits in a Hot-Coastal Educational Drawing Hall](https://solarlits.com/article/jd-2026-00058) | 3 glazing_families; 3 overhang_depths; 9 facade_cases; 6 independent_monitoring_days; 42 temperature_pairs; 45 weight_combinations | sDA;ASE exposed area;UDI;cooling load;PMV;MAE;RMSE;rank stability |
| [Performance Assessment of a Bio-inspired Adaptive Shading System for Improved Daylighting and Glare Control: An Office Building Case Study](https://solarlits.com/article/jd-2026-00061) | 3 view_scenarios; 2 solstice_dates; 3 times_per_date; 18 paired_conditions; 17 conditions_with_DGP_decrease; 7 shaded_disturbing_or_intolerable_conditions | DGP;vertical eye illuminance;glare class;paired change;action count |
| [Parametric Optimization of Shading Devices to Improve Classroom Daylighting Performance](https://solarlits.com/article/jd-2026-00192) | 4 shading_families; 1 case_classrooms | Study-schedule sDA;ASE;UDI;UGR;lighting energy;view-specific DGP in proposed comparisons |
| [Assessing the Accuracy of Multispectral Simulation Tools for Predicting Non-Visual Lighting Metrics in Sports Hall Building](https://solarlits.com/article/jd-2026-00181) | 5 badminton_courts | Vertical illuminance error;spectral irradiance error;CS;melanopic EDI |


## 光照、眩光与预报协议

| 研究 | 规模与单位 | 输出 | 指标 |
| --- | --- | --- | --- |
| [Glare Mitigation using a Differentiable Unified Glare Rating](https://arxiv.org/abs/2607.04796) | 3 radiometric_domains; 64 spatial_map_width; 4096 spatial_map_parameters | 优化材质/光源与连续UGR目标 | Soft/hard UGR;luminance;task illuminance;color shift;convergence time |
| [Scene Parameter Saliency via Differentiable Light Transport](https://arxiv.org/abs/2607.21562) | 6 max_path_bounces; 1024 samples_per_pixel | 带符号参数导数及材质显著性 | Derivative magnitude/sign;rank agreement;realized metric change;render budget |
| [Full Dynamic Range Sky-Modelling For Image Based Lighting](https://arxiv.org/abs/2603.05758) | 256 comparison_resolution_low; 512 comparison_resolution_high; 0.5 solar_disk_degrees | FDR天空图及下游光照 | EV;integrated illumination;solid-angle peak quantity;FID;HDR-VDP3;room illuminance |
| [Single-stage joint diffusion of sky images and clear-sky index for ultra-short-term irradiance forecasting: what the frame-to-irradiance stage discards](https://arxiv.org/abs/2610.21795) | 2 cadence_minutes; 8 history_frames; 8 future_frames; 16 forecast_horizon_minutes; 1998 matched_test_windows | 未来八帧与晴空指数/辐照度分布 | GHI RMSE W/m²;CRPS;CRPSS;interval coverage;ramp-event scores |
| [AIR: Agentic Inverse Rendering of Indoor Lighting and Materials](https://arxiv.org/abs/2612.08726) | 4 synthetic_rooms; 132 training_images_per_room; 18 heldout_views_per_room; 3 new_lighting_setups | 光源、逐面材质及可重照明Blender场景 | PSNR dB;relative brightness;parameter uncertainty;fact consistency;agent cost |


## 空间、辐射与天气事件评价协议

| 研究 | 规模与单位 | 输出 | 指标 |
| --- | --- | --- | --- |
| [RoomLight: A 2.5D Illumination Prior for Indoor Environments](https://arxiv.org/abs/2609.28300) | 2233 training_panoramas; 25 external_prior_evaluation_panoramas | 深度对齐辐亮度与可优化面光源 | LDR PSNR/SSIM/LPIPS;linear-HDR PSNR;depth AbsRel;render error |
| [AEGIR: Modeling Area Emitters for Indoor Inverse Rendering using Gaussian Splatting](https://arxiv.org/abs/2606.28635) | 20000 deferred_optimization_steps; 40 reported_single_GPU_minutes_approx | 可分解的面光源、材质和照明 | PSNR;SSIM;LPIPS;local/environment light reconstruction;render cost |
| [Artisan3D: Reconstructing 3D Indoor Scenes with Agents that Disambiguate Geometry, Materials, and Lighting](https://arxiv.org/abs/2612.14445) | 5 synthetic_scenes; 5 real_phone_scenes; 5 stage_agent_types; 4 ambiguity_groups | 可编辑几何、材质与灯光 | Perceptual reconstruction;ambiguity diagnosis;edit correctness;time/tokens |
| [FarSky: Task-Aware Latent-Space Coupling for Generative Intra-Hour Solar Forecasting](https://arxiv.org/abs/2608.11254) | 30 image_interval_seconds; 128 input_image_side_pixels; 60 PVOT_test_days; 12 PVOT_validation_days; 28 METAS_test_days | 未来辐照度分布与天空样本 | RMSE;forecast skill;CRPS;prediction intervals;ramp F1 |
| [Bidirectional Multimodal Fusion of Sky Images and Time-Series for Solar Forecasting with Large Language Models](https://arxiv.org/abs/2609.11135) | 2 SIRTA_step_minutes; 1 SKIPPD_step_minutes; [16, 32, 64] forecast_steps; 20 SKIPPD_test_days; 100 SKIPPD_validation_days | 各数据集独立定义的多步GHI或PV | Normalized MSE/MAE;clear/cloudy stratification;few-shot error;inference cost |
| [HoliLight: Holistic Lighting Understanding, Estimation, and Editing](https://arxiv.org/abs/2612.02776) | 5938 real_HDR_panoramas; 9 azimuth_crops_per_panorama; 7 max_OLAT_renders_per_view; 9 diffuse_spheres_in_render_loss | 语义光源、HDR环境图及编辑结果 | Recall@30;direction error;log-intensity error;color angle;shape IoU;render RMSE |
| [UniHDR: Universal HDR Reconstruction from a Single Image](https://arxiv.org/abs/2611.40149) | 86580 training_LDR_HDR_pairs; 4170 source_panoramas; 181 SI_HDR_test_scenes; 150 Laval_test_panoramas; 117 outdoor_test_panoramas; 12 transformer_evaluations_per_image | 线性HDR图与逆相机响应 | PU21-PSNR/SSIM;highlight energy/quantile/spatial error;render RMSE;sun direction |


## 测量、天气与控制决策的评价单位

以下比较分别计量模拟场景、HDR图像、重复测量、参与者和控制事件，将照度、亮度、年度采光指标及偏好对应到各自任务。比较列描述可开展的研究设计。

| 研究 | 输入→输出 | 规模与单位 | 指标 | 比较设计 |
| --- | --- | --- | --- | --- |
| [Integrating obstruction effect into daylighting design for home-offices through an interpretable decision-tree model](https://doi.org/10.1016/j.buildenv.2026.115291) | Home-office design and obstruction → 多视觉舒适指标分类 | 11040 parametric scenarios | Daylight/glare outcomes; obstruction groups; rule stability | 11,040个参数化场景构成规则学习范围。比较可固定城市、材料和求解器，按外部遮挡分组，联合检查低遮挡眩光、高遮挡采光不足及规则在新参数域的稳定性。 |
| [Prediction and multi-objective optimization of daylighting and energy performance in the university library atrium using explainable ensemble model and NSGA-II](https://doi.org/10.1016/j.enbuild.2026.117830) | 中庭、天窗、相邻空间参数与气候 → 采光制冷预测及多目标设计方案 |  | Daylighting; cooling; surrogate error; Pareto/ranking; re-simulation | 天窗、中庭和相邻空间的参数共同组织设计比较。可固定气候及模拟预算，分开评价集成代理、NSGA-II搜索、多准则排序与最终方案复核，并按纬度及空间深度报告敏感性。 |
| [A human–shading interaction approach for deriving personal vertical illuminance setpoints for shading control in shared offices](https://doi.org/10.1016/j.buildenv.2026.115047) | 遮阳交互事件、工位视向和HDR竖直照度 → 个人行为阈值及动作延迟 |  | Vertical-illuminance setpoint; action delay; person/view context; feedback | 90百分位用于推导情境化行为阈值，工位、视向和时间共同定义样本。比较可分别标记遮阳操作者与受影响同事，记录动作延迟、竖直照度及主动偏好反馈。 |
| [Comparative analysis of machine learning techniques for workplane illuminance estimation and photosensor placement assessment in DLCs](https://doi.org/10.1016/j.energy.2026.141903) | Ceiling sensor observations → 工作面照度与500lux调光决策 | 8 observation months; 5 sampling interval minutes; 7 model families; 2 ceiling sensors | Regression error; control-range error; threshold decisions; sensor location | SolarLab八个月、五分钟间隔的数据比较七类模型与两处顶棚传感器。可将全范围回归、300–1000 lux控制区间和500 lux阈值决策分别计分，联合报告误调光方向与传感位置。 |
| [Generalizable annual daylighting performance prediction: Algorithm model for combining DA from individual windows](https://doi.org/10.1016/j.enbuild.2026.117687) | Single-window and morning/afternoon DA → 上午/下午DA分布与多窗DA |  | Single/multi-window DA; hourly-reference agreement; geometry transfer | 单窗DA、上午/下午分量和多窗组合分别定义中间输出。比较可在相同逐时参考下检验组合近似与阈值操作，按对称房间、L形布局、气候和时间设置分组。 |
| [Real-time optimization of a dynamic solar PV integrated shading design with data-driven reactive control and spatial daylighting prediction](https://doi.org/10.1016/j.buildenv.2026.114718) | PV shading geometry and current conditions → 空间采光、眩光、视野及PV/能耗目标 | 255 shading configurations | Spatial daylight; glare; view; PV generation; net energy; control | 255种平移/旋转构型用于空间采光与眩光预测。比较可固定单窗几何、PV计量和基线控制，分别报告代理精度、视野、发电、照明及全年净能源，并接续现场闭环评价。 |
| [Multi-point indoor illuminance prediction using hybrid LSTM-XGBoost for daylight-responsive lighting control](https://doi.org/10.1016/j.enbuild.2026.117579) | Multi-point time series → 室内照度 | 3 measurement years; 340312 measurement records; 5 models | Location-specific error; chronological performance; weather/building transfer | 三年340,312条测量记录按时间顺序划分，五模型分别在窗侧与走廊侧评价。比较可固定预测时域和位置，检查季节、天气、传感漂移及新建筑测试，并报告逐位置误差。 |
| [Generalizable annual daylighting performance prediction: Unified-field encoding for partitioned interiors](https://doi.org/10.1016/j.enbuild.2026.117541) | Partition geometry and encoded conditions → Radiance模拟DA热图 | 3 physical-field channels; 3 semantic-mask channels | DA-field error; partition/obstruction regions; climate transfer | 广州单气候与室外无遮挡构成现有任务域，三通道物理场和三通道语义mask分别编码。比较可固定布局划分，再逐项加入外部遮挡、遮阳和新气候，记录DA场与遮挡区域误差。 |
| [Interpretable predictive model-based architectural design strategies for mitigating reflected daylight glare in urban residential buildings](https://doi.org/10.1016/j.buildenv.2026.114621) | Building and solar geometry → Daylight Glare Probability |  | DGP RMSE; attribution; human glare feedback; end-to-end time | DGP预测RMSE为0.0413，SHAP描述模型对入射角和立体角等特征的归因。比较可分别记录模拟标签拟合、人员眩光反馈和完整计算成本；0.87毫秒对应模型求值。 |
| [High dynamic range imaging for visual comfort prediction in building entryways using luminance mapping and deep regression modeling](https://doi.org/10.1016/j.jobe.2026.116224) | Entryway geometry, view, and time → 视场亮度函数与亮度分布 | 8 entryway design types; 288 HDR images | Luminance RMSE; image/time/design holdout; augmentation sensitivity | 八类入口设计生成288幅鱼眼HDR，年度增广采用径向基插值。比较可按原始图像、独立时间和设计留出；21 cd/m²属于实测HDR与Radiance的亮度RMSE，学习模型预测另行计分。 |
| [Surrogate model-based design optimization of modular façades under multifunctional scenarios](https://doi.org/10.1016/j.buildenv.2026.114475) | Facade-aperture image → DA、GA和TCP空间场 | 12 panel-grid rows; 18 panel-grid columns; 3 spatial layouts | DA; glare autonomy; thermal comfort; evaluation/end-to-end cost | 12×18立面板网格与三种空间布局定义新加坡教学建筑案例。比较可固定搜索和高保真预算，分别计量单次代理求值、全流程时间、DA、眩光与热舒适，并复核所选方案。 |
| [Daylight-linked lighting control sensing: Real-time prediction of daylight illuminance distribution using non-intrusive image](https://doi.org/10.1016/j.jobe.2026.116166) | Window crop, coordinates, and time → 工作面三个方向照度Eh、Es、Ee | 17344 samples; 11 field days | Daily/weather-group error; R2; threshold/control error | 17,344个样本来自11天现场采集，逐日留出与独立新一天分开。比较可按整日天气和房间分组，保留阴天留出中出现的负R²，联报阈值决策、图像条件与控制误差。 |
| [A Kriging-Markov hybrid method for real-time spatiotemporal indoor daylight prediction under data-sparse and sensor-limited conditions toward adaptive daylight control applications](https://doi.org/10.1016/j.buildenv.2026.114465) | Sparse sensors and limited history → 未布传感位置与未来时步日光照度/lux |  | Spatial/time prediction error; sensor/history budget; fixed-controller outcomes | 空间未测位置与短时未来时刻构成两类预测目标。比较可明确传感器数量、布局、历史长度和步长，分别检验Kriging、Markov及其组合，再把预测接入固定控制器进行评价。 |
| [User-centered multi-objective optimization of photovoltaic blinds geometric design integrating daylighting, energy, and visual preference via XGBoost, NSGA-II, discrete choice experiments](https://doi.org/10.1016/j.jobe.2026.115883) | 百叶几何、采光能源标签和VR选择 → Pareto方案、视觉偏好及方案排序 |  | Daylight/energy; Pareto feasibility; choice probabilities; use feedback | VR离散选择用于解释和筛选满足性能约束的Pareto方案。比较可固定几何集合、视觉呈现和选择预算，分别报告采光、能源、选择概率及长期实际使用反馈。 |
| [A Non-Invasive stacked ensemble framework with shadow correction for Cost-Effective daylight illuminance prediction in buildings](https://doi.org/10.1016/j.enbuild.2026.117116) | Parametric scenes and obstruction correction → 模拟照度及后处理修正 |  | Regional illuminance error; shadow ablation; calibration cost; transfer | 基础stacking与BIC分区阴影修正分别评价，训练数据来源和部署传感需求各自列账。比较可固定基础预测器，改变遮挡比例与修正信息量，联合记录分区误差、校准成本和新场景表现。 |
| [Machine Learning for Daylight Performance Prediction](https://doi.org/10.3390/app16062757) | Room parameters and sensor position → Climate Studio模拟UDI与DF | 5 validation folds | Daylight prediction; room-level validation; geometry/climate transfer | 单侧窗办公室与有限几何范围定义设计任务，五折结果与房间级划分共同报告。比较可固定模拟与训练预算，分别改变几何类型、外部遮挡和气候，并记录传感点及房间单位。 |
| [Learning personalized visual comfort: A data-driven adaptive shading control framework using artificial intelligence](https://doi.org/10.1016/j.enbuild.2025.116801) | Blind overrides and illuminance/glare → 个人WPI/DGP范围与行为不匹配 | 4860 simulated profiles; 1 field occupants | Override mismatch; simulated acceptance; explicit preference; adaptation | 4860种模拟画像与一名真实住户的初步测试分别列账。约70%行为不匹配下降和68%→83%接受率主要对应模拟；比较可联报主动覆盖、未操作区间和明确偏好反馈，并追踪跨人适应预算。 |
| [Physical embedding on building surface spatial relationships shows better performance in graph-based daylight prediction](https://doi.org/10.1016/j.buildenv.2025.114141) | Hierarchical geometry and propagation angles → 模拟采光性能 | 1764 parametric office buildings | Daylight-field error; graph/feature ablation; geometry/climate transfer | 1764个参数化办公建筑的Radiance模拟提供标签，空间—表面—玻璃图和二面角提供几何信息。比较可固定数据和网络容量，分别消融图关系、角度及材料特征，再检验新几何与新气候。 |
| [Toward AI-assisted, human-centered daylighting operation: Non-invasive daylighting preference evaluation using deep learning](https://doi.org/10.1016/j.buildenv.2025.113761) | Paired adjacent visual conditions → 相邻视觉条件的偏好类别 | 4 participants; 10 HDR cameras | Paired preference; person/event/workstation split; office transfer | 四名参与者和十台HDR相机支持相邻视觉条件的配对偏好学习。比较可按人员、成对事件和工位划分，分别报告近窗与远窗表现，再增加新办公室的独立评价。 |
| [Automatic evaluation and analysis of indoor visual comfort for sustainable building design using interpretable ensemble learning](https://doi.org/10.1016/j.autcon.2025.106582) | Simulated daylight and glare indicators → UDI、ASE、sGA、GA_window等模拟指标 |  | Simulated metric error; IQR retention; high-glare coverage; human validation | 集成学习拟合模拟采光与眩光标签，SHAP描述模型归因。比较可在固定标签和预算下记录IQR样本保留率、高眩光覆盖率及各指标误差，并将人员主观评价作为独立外部层。 |
