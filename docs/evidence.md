# 光照与采光预测：证据与研究问题

## 先区分物理量、年度汇总与图像任务

[阴影修正研究](https://doi.org/10.1016/j.enbuild.2026.117116)预测瞬时照度；[MHF隔墙研究](https://doi.org/10.1016/j.enbuild.2026.117541)预测年度DA场；[ShadeBench](https://doi.org/10.1145/3770855.3819044)组织城市阴影生成和分割。它们的输出不能共用一个“光照准确率”。

**可检验设计**：同一方案保存逐时lux序列、由该序列计算的年度指标与最终阈值达标判断。分别报告照度误差、指标误差和达标翻转率；模型只输出年度汇总时，不能据此宣称已恢复逐时动态。阴影mask另报几何边界/覆盖，不当作lux或眩光真值。

## 几何对齐表示不等于已解决所有物理条件

[MHF研究](https://doi.org/10.1016/j.enbuild.2026.117541)将三通道物理引导场与三通道语义mask对齐，以cGAN学习DA场。出版方局限明确广州单气候、无遮挡室外和未显式表示遮阳系统。这里的physics-guided主要描述输入表示，不据此改称已验证的物理定律求解器。

**可检验设计**：固定相同几何/材料和训练量，比较语义mask、全部六通道及逐通道消融；将整布局、外部遮挡、气候分别留出。特别评价隔墙背后的暗区、窗边亮区和阈值附近的DA，避免全图平均误差掩盖设计关键区域。所有输入场构造时间都计入端到端预测时间。

## 模块化阴影修正：把适应成本算完整

[ENB 2026阴影修正框架](https://doi.org/10.1016/j.enbuild.2026.117116)把stacking基础模型与BIC分区修正分开。“Non-invasive”指不需现场传感测试；这不等于无需模拟、室内外参数或修正信息。

**可检验设计**：设置无修正、固定通用修正、目标遮挡重新校准及完整重训四组；固定目标数据预算，计入几何准备、修正参数估计和校准时间。留出遮挡类型和遮挡比例范围，检查模块收益来自可迁移结构还是目标场景额外拟合。

## 参数化房间：房间与网格点是两种独立单位

[DayANN](https://doi.org/10.3390/app16062757)利用288个模拟场景及传感位置预测UDI/DF，数据声明为按请求提供。单侧采光办公类型的5折结果不能替代新类型、外部遮挡和新气候评价。

**可检验设计**：先按完整房间配置划分，再展开传感点；与随机点划分并列，另留出窗墙尺寸区间。UDI阈值范围、占用时程与DF天空条件明确列出，避免把高R²直接解释为跨气候可靠。SHAP反映模型在现有分布中的归因，不直接证明设计变量的干预效应。

## 联合采光与眩光：极端样本和人的反馈不可省略

[AIC 2026视觉舒适研究](https://doi.org/10.1016/j.autcon.2025.106582)基于模拟指标联合评价采光与眩光；原文说明IQR清理，并承认GA对反射/散射眩光覆盖及主观反馈不足。[作者仓库](https://github.com/sggesf/IndoorVisualComfort-Stacking-SHAP)提供样例表和notebook，

**可检验设计**：保留未清理的高眩光场景作为压力集，在训练折内拟合清理规则；按眩光尾部、近窗位置与视向分别报告误差。比较单个指标和联合目标的方案排序，增加使用者视点反馈，检验模拟代理对设计决策和真实视觉体验的联系。

## 城市遮阴：地理隔离与资源版本

[ShadeBench官方KDD轨道记录](https://kdd2026.kdd.org/papers/)确认AI for Sciences；[作者项目](https://darl-genai.github.io/shadebench/)同时展示前序DeepShade方法。项目指向的[代码](https://github.com/LongchaoDa/DeepShade_repo)README称最小ControlNet基线，不能自动当作2026全部基准实现。[数据卡](https://huggingface.co/datasets/DARL-ASU/ShadeBench)约137k文件与viewer185423行不是同一计数；

**可检验设计**：按城市/街区/卫星瓦片隔离，再留出太阳角度与季节；同一瓦片不同时间不能随机跨训练和测试。并列IoU、边界误差与预测遮阴时长，另评价城市形态和太阳位置分组；SSIM高不自动保证阴影边界及行人路径遮阴比可用。

## 多窗DA不是可相加的光通量

[多窗组合研究，ENB 2026](https://doi.org/10.1016/j.enbuild.2026.117687)先预测单窗DA，再用上午/下午分量学习组合，明确其为有边界的启发式。摘要中简单对称空间与L形空间的R²约为0.90和0.57，提示几何变化仍影响可靠性。

下表是用于解释信息损失的数学例子，不是论文实验：假设两个等权时段、阈值300lux，并假设已知两窗照度贡献可相加。

| 情况 | 窗A照度序列/lux | 窗B照度序列/lux | 两窗各自DA | 合并照度对应DA |
| --- | --- | --- | --- | --- |
| 同时变亮 | [400, 0] | [400, 0] | 50%、50% | 50% |
| 交替变亮 | [400, 0] | [0, 400] | 50%、50% | 100% |

单窗年度汇总相同，合并DA却不同；摘要指标已经丢失跨窗时间重叠信息。上午/下午拆分可减少部分混淆，但不保证恢复分段内所有时间关系。

**可检验设计**：用逐时照度叠加后计算DA作为参照，比较直接DA相加、上午/下午学习组合及保留更细时间基底的组合；在同年、同天空和材料下留出窗间朝向/遮挡组合，再测试L形与有隔墙空间。分别报告阈值翻转与几何域变化，不能只看训练域R²。

## 原始指标版本会改变模型要学习的目标

[UDI 2005原文摘要](https://doi.org/10.1191/1365782805li128oa)使用100–2000lux，并涉及工作面照度同时落在区间内的年度出现定义。[DayANN 2026](https://doi.org/10.3390/app16062757)采用300–3000lux目标。上下限、逐点/全工作面聚合和占用时段不同，即使都叫UDI，也不是同一标签。2006应用论文与2005提出文献不混为一篇。

**可检验设计**：保留同一逐时序列，分别按两组阈值和明确的空间聚合规则重算，比较方案排序、达标比例与代理误差。若模型仅输出一个UDI汇总，不能在改变阈值后直接复用旧输出；比较条件化阈值模型与逐时/分布预测后处理。

## 从物理模拟到主观眩光：分开两段误差

[Radiance 1994](https://doi.org/10.1145/192161.192286)提供物理光照模拟基础；[DGP 2006](https://doi.org/10.1016/j.enbuild.2006.03.017)则联系视环境与使用者眩光评价。准确拟合模拟标签，和这些标签准确描述真实人体体验，是不同证据链。

**可检验设计**：先固定模型在不同模拟采样参数下比较标签收敛，再用同场景的照度/亮度测量检查模拟偏差；预测器误差在同一参考设置下单独报告。眩光实验保留视点、视向和主观量表，不以水平工作面lux替代亮度分布。当前[源码镜像](https://github.com/LBNL-ETA/Radiance)与1994论文版本分开记录。

[Ayoub 2020综述](https://doi.org/10.1016/j.solener.2020.03.104)按预测范围、算法、数据和指标组织2006–2019研究，适合作为早期工作追溯框架；其文献范围止于2019年。

## 观测阴影与未来阴影：地理迁移不能用时间条件替代

[ShadowTransfer，NeurIPS2026](https://neurips.cc/virtual/2026/poster/139054)以三个城市的人工核验mask和留一城市协议研究地理迁移；它与模拟多时刻阴影的ShadeBench任务互补。原文指出，增加训练影像或采用适应方法也不保证减少城市迁移差距。

**可检验设计**：先分开同一影像的阴影分割和新太阳位置的阴影生成；城市、瓦片和时间条件分别留出。固定标注与目标观测预算，比较无适应、直方图匹配、特征适应与分架构微调；同时给出阴影类置信度校准和边界误差，避免背景像素的高置信掩盖阴影失败。

## 环境光先验：相对HDR不等于绝对lux

[VENI，CVPR2026](https://openaccess.thecvf.com/content/CVPR2026/html/Walker_VENI_Variational_Encoder_for_Natural_Illumination_CVPR_2026_paper.html)学习自然环境光的旋转等变潜表示。[原文第3节数据/损失说明](https://openaccess.thecvf.com/content/CVPR2026/papers/Walker_VENI_Variational_Encoder_for_Natural_Illumination_CVPR_2026_paper.pdf)指出未知曝光导致尺度歧义，只能知道像素之间相对亮度。重建视觉质量和平滑插值不能直接验证建筑绝对照度。

**可检验设计**：将环境光重建接入固定几何/材料的模拟器，分别比较无尺度标定、单点实测标定和独立多点验证。报告太阳方向、光强尺度和室内lux误差，并保留未参与标定的天气/视向；把相机响应和LDR转HDR误差作为单独误差来源。

## 从参数可变到任务匹配：先比较问题，再比较算法

[Han等2021](https://doi.org/10.1016/j.buildenv.2021.107932)把参数化原型、天气输入、特征工程与ANN连接；[2023算法指南综述](https://doi.org/10.1016/j.buildenv.2023.110822)进一步区分回归/分类及时间、空间、时空任务。综述推荐等级不是统一测试集的获胜概率。

**可检验设计**：在同一数据、同样调参预算与房间/气候划分上，比较简单线性/树模型、MLP和结构化模型；分开空间插值、整房间留出及未来时间预测。输入更多天气信息后的改善，须与同输入的基线对比；缺失输入的获取成本也要记录。

## 稀疏传感：把当前空间补全与未来预测拆开

[Kriging–Markov 2026](https://doi.org/10.1016/j.buildenv.2026.114465)将空间插值和时间状态转移组合，针对传感点少、历史数据短的办公环境。空间上拟合未测点与时间上预测尚未发生的照度，是两种信息预算；办公场景验证不能直接支持跨建筑结论。

**可检验设计**：建立“未测位置×未来步长”矩阵，分别报告当前时刻插值、已有传感位置未来预测、未测位置未来预测。固定可用传感数、历史窗口和更新频率；对照最近值保持、Kriging加保持、逐点Markov及完整混合模型。测试时间之后的照度、离散状态边界或归一化统计不得参与训练。滚动评价按连续天/天气事件分段，另留出传感布局；报告突发遮挡和云变时的欠照风险及最差延迟。具体步长和预算为建议的实验设置。

## 日光响应调光：代理输出与控制成绩需要分别解释

[ML-RDC 2026](https://doi.org/10.1016/j.buildenv.2026.115203)预测灯具电光贡献场，以当前总照度反馈和启发式搜索选功率；它并非未来日光预测器。摘要24个年度数值案例中的33.8%照明节电，相对半功率基线；86.89%为遮阳条件下舒适照度比例，并非主观舒适或全楼节能。

**可检验设计**：先锁定同一调光优化器，替换物理求解、简单可加电光模型和多模态代理，比较代理误差对控制的影响；再锁定同一预测器比较反馈和前馈策略。所有方法使用同一当前照度信息、灯具功率上下界、遮阳时程和照度目标。计入传感、通信、求解与执行总延迟，单独报告短时照度偏差和功率频繁切换；现场校准的模拟与长期真实闭环结果分开呈现。

## 资源组织也会制造虚假的样本增长

[ShadowTransfer数据卡](https://huggingface.co/datasets/shagunmittal/ShadowTransfer)明确原城市目录与LOCO折为同一组图像/mask的不同组织。直接合并两个目录会重复计数，跨分辨率同地点影像也需要关联地理元数据。

**可检验设计**：以原图来源和地理位置建唯一索引，先按城市/瓦片划分，再生成折。发布原始样本数、派生视图数和每折训练预算；不以自动viewer行数当独立场景规模。源码与论文范围按版本核对，README的3骨干/7基线与论文摘要4/8保留差异，

## 从平面图像到多模态条件：比较时固定输入信息

[He等2021](https://doi.org/10.1016/j.buildenv.2021.108346)分别用ResNet预测汇总指标、pix2pix预测照度图；[Li等2024](https://doi.org/10.1016/j.enbuild.2023.113876)把平面/立面图像与材料、太阳及天空向量融合。后者增强了条件表达，但跨论文成绩无法区分“信息增加”和“融合结构更好”各自的贡献。RPLAN提供真实平面几何，不代表光照标签来自实测。

**可检验设计**：同一建筑/天气划分下比较图像单模态、图像加向量简单拼接、完整多模态融合。保留完全一致的材料/气象输入和调参预算，再逐项移除条件。评价整体图像SSIM、按lux还原的误差、UDI/sDA重算结果和候选设计排序；同一场景的图像缩放/旋转派生版本必须留在同一数据分组。对模拟时间节省，同时报告几何重建、图像编码和预测用时。

## 稀疏输入的眩光风险：平均拟合之外检查事件错误

[Huang等2025](https://doi.org/10.1016/j.buildenv.2024.112163)从天花照度输入联合预测工作面照度与DGI。作者[机构题录摘要](https://scholars.cityu.edu.hk/en/publications/fusing-transformer-and-diffusion-for-high-resolution-prediction-o/)给出DGI>22事件检测错误率：无卷帘5.55%，动态卷帘23.13%。它们是错误率，不直接当作漏检率；该文报告的照度MAE还限定在3000lux以下。

**可检验设计**：固定传感点数，分别报告各卷帘位置/变化事件的DGI误差、混淆矩阵和最差风险。构造天花观测接近但视野亮度不同的模拟场景，检验稀疏观测是否足以唯一确定眩光；用条件分布或风险区间与单张平均图对照。加入视向或遮阳状态后的收益须扣除额外传感成本。扩散模型输出多样性是否能表示物理不确定性，需要校准验证，不能由“生成多样”直接推定。

## 现场样本很多，天气独立性仍可能不足

[JBE窗区图像2026](https://doi.org/10.1016/j.jobe.2026.116166)以窗区取像结合CNN-MLP、坐标和时间特征，避免依赖室内占用像素。现场17,344个样本来自11天；独立新一天表现较好，而逐日留出中的阴天折暴露严重天气不平衡，五种模型出现负R²。这里的失败不能被总体平均分掩盖。

**可检验设计**：建立“留一天×留天气类型×跨季节”三层测试，按整日/天气事件而非样本点划分。固定标注时长，分别增加同一天高频样本和新增阴天/云变事件，比较收益。相机曝光、窗玻璃反射及盲帘状态单独留出；时间特征消融在同一事件划分上进行。报告欠照事件、最差天气与置信区间；窗区裁切还需检查反射中是否仍有可识别室内信息，不能仅凭non-intrusive命名认定隐私已经验证。

## 从单栋到楼群：压缩表示需要跨布局家族验证

[SCS教学楼群2024](https://doi.org/10.1016/j.scs.2024.105821)以AE压缩线性楼群平面，再由ANN预测sDA/ASE。[JBE多布局2022](https://doi.org/10.1016/j.jobe.2022.104374)则构造设计变量，以400个参数建筑的DIVA数据学习四段UDI；其在线平台仍是后续构想。两者扩大了表征对象，但都不能只凭测试集拟合证明任意形态通用。

**可检验设计**：按楼群拓扑/排列家族及建筑数量留出，而非随机拆图；对照显式密度/间距特征、AE加线性模型、AE-ANN和图结构表示。AE/PCA只在训练分组拟合；若使用未标注测试几何预训练，则明确报告传导设置，与完全不见测试几何分开。分别测量sDA和ASE的达标翻转及楼间遮挡极端场景，避免压缩表示保持平均性能却丢失高风险局部。

## 多目标设计：代理选出的最优点需要重新核实

[Applied Energy宿舍2022](https://doi.org/10.1016/j.apenergy.2021.117828)将PCA-ANN与NSGA-III连接，整合两类宿舍的能耗、采光和热舒适目标。方案改善是相对参考设计的综合决策结果，不等于代理的预测误差下降；热舒适只涉及自由运行期。

**可检验设计**：固定相同候选与计算预算，比较统一代理和分类型代理；再固定代理比较优化器。独立物理模拟复核Pareto边界、极端解和折衷解，报告代理前沿与复核前沿的支配关系变化。另留一种未训练宿舍类型，区分两类整合与真正新类型迁移。参考设计、占用时程、自由运行期及最终偏好权重必须公开，不能用不同目标时段的百分比直接相加。

## 性能图反求开窗：目标一致性不要求唯一几何

[JBE2025降维/反向pix2pix](https://doi.org/10.1016/j.jobe.2025.112410)将房间三维信息编码到二维图，并反求开窗。论文还强调移除无关背景的评价。反问题可能对应多个合理开窗方案，逐像素复原唯一训练答案不一定是最合适的设计目标；较高图像相似度也不能保证目标性能实现。

**可检验设计**：对同一目标图采样多个开窗候选，分别检查墙内定位、窗面积、相交与可建尺寸约束，再独立物理模拟。报告目标DA/cDA/UDI误差、候选有效率和有效几何多样性；固定预测区域，分别给全图和去背景结果。不同空间尺寸还须按物理面积加权，避免仅以像素比例评价。

## GAN增广与GAN代理是两种不同的证据链

[JBE体育馆2026](https://doi.org/10.1016/j.jobe.2025.114651)用GAN增广模拟性能数据，RF承担UDI/TCP/PPG预测，NSGA-III负责搜索。它与图像到性能的pix2pix不是同一种GAN用途。合成数据量增加，并没有增加独立物理求解或新建筑测量的数量。

**可检验设计**：先按原始物理场景划分训练/测试，再仅用训练数据拟合GAN；对照不增广、简单重采样、GAN增广和增加等成本物理模拟四组。所有组的测试集由独立物理模拟构成，另对Pareto候选重新求解；分别记录原始模拟数、合成数、代理误差和复核后目标变化。固定RF/优化器预算，检查增广是否仅强化既有样本密集区域。TCP与真实使用者投票分开，SHAP与因果干预分开。

## 城市外边界：先区分受光面，再迁移形态特征

[SCS2026机制综述](https://doi.org/10.1016/j.scs.2026.108020)区分遮挡、天空可见、角度、多次反射与动态调节，并按受光面组织研究；[Applied Energy2010综述](https://doi.org/10.1016/j.apenergy.2010.03.004)则联系天空、室外/室内照度及照明控制。由城市形态到室内采光，需要验证一系列物理转换，不能将太阳能关联直接当作室内lux代理。

**可检验设计**：分开屋顶、立面与工作面，固定天气输入比较形态特征的迁移；辐射量同时报告单位面积与总量，照度另按光度条件验证。先测外表面遮挡/天空边界误差，再固定室内几何和材料检查传播误差，最后评价调光决策。跨纬度、立面朝向与植被季节分别留出；相关性变化不直接解释为形态干预的因果收益。

## PINN：约束内容和获得模型的代价都要验证

[Labib 2025](https://doi.org/10.1016/j.jobe.2024.111726)分别使用RTE与扩散方程引导DA预测，并通过HPC上的贝叶斯优化选择模型。摘要所述估算128小时与约16小时是优化成本口径，不能用来声称单次推理比物理模拟快8倍。仅凭PINN命名或较小拟合误差，也不能确认所有新几何均满足光学边界。

**可检验设计**：用同一数据、网络规模及调参预算比较无物理项、RTE约束和扩散约束；另固定超参数只改变物理损失权重。明确残差约束的变量、单位及其到年度DA的聚合过程，分别检查边界误差与DA阈值附近翻转。按直射/漫射、强遮挡和新材料分层测试；报告标签模拟、超参数搜索、训练、推理各阶段的硬件/时间，而非只给在线一阶段用时。方程残差在未参与训练的点上独立评价。

## 跨城市工具：地点覆盖与未见气候外推分开

[DPPT 2025](https://doi.org/10.1016/j.jobe.2025.113496)以100城市的367254个模拟案例训练办公空间ANN，再扩展地点应用。原文明确，工具用于简化的早期空间选项，不承担复杂采光策略的详细精调。能够对3000城市输出结果，不能直接理解为3000城市均已独立验证。

**可检验设计**：分别按城市、气候区和几何家族留出，组合成“已见气候/未见城市”和“未见气候/未见城市”两组。用纬度与晴朗指数等相同输入比较ANN与简单树/插值基线；不因测试地点名称新就认定气候条件也新。对纬度/晴朗指数边缘和复杂遮阳场景，报告超出训练范围的标记与回退到模拟的成本。sDA与ASE分别验证目标定义、归一化和达标翻转，网页可用性与源码/数据开放分别说明。

## 用户偏好：物理达标不是个人满意度的替代标签

[用户导向日光控制综述2023](https://doi.org/10.1016/j.jobe.2022.105704)将空间配置、传感布局和控制策略，与用户偏好、行为随机性及交互联系。它对贝叶斯行为模型的推荐来自文献证据，不能当作统一数据上优于所有模型的结论。

**可检验设计**：固定同一物理照度预测器，比较固定目标、静态个人目标与随任务更新的偏好模型；物理误差、偏好校准、主动覆写和照明电耗分别报告。按用户而非单次操作随机分组，另留出共享空间中的群体组成；同时给出平均偏好满足度和最差个体，避免平均表现掩盖冲突。交互动作还要区分任务变化、暂时遮挡与稳定偏好，不能将每次手动调光都当作同一个偏好标签。

## 从几何标签到现场决策：2026年的具体证据

| 论文与证据位置 | 实验单位及实际发现 | 可以继续检验的问题 |
| --- | --- | --- |
| [GLoD 2024](https://doi.org/10.1016/j.enbuild.2024.113924)，摘要；[孔口GLoD 2026](https://doi.org/10.1016/j.buildenv.2026.115367)，摘要与数据声明 | 前者按物体大小删减，后者按窗面遮挡选细节；两种层级定义不能直接合并误差 | 固定时间预算，比较按大小、窗遮挡贡献和随机保留物体；同时测水平面和视向误差 |
| [点云到采光几何](https://doi.org/10.1016/j.buildenv.2025.114045)，摘要 | 四房间中，空间几何距离、sDA/ASE与局部UDIa并未同步变化 | 在窗边界、细长遮挡物和凹形空间分别设压力案例，检查几何评价能否预测光照误差 |
| [SolarLab照度与控制](https://doi.org/10.1016/j.energy.2026.141903)，Highlights与摘要 | 同一模型的全范围回归优势不保证阈值附近决策优势 | 统一两种传感位置，以欠照却调暗、已足照却不调暗分别计错，并评价动作持续时间 |
| [非侵入HDR偏好](https://doi.org/10.1016/j.buildenv.2025.113761)，实验设置及偏好分类 | 四人记录相邻视觉条件偏好，监视器与顶棚视点可提供有效信息 | 以完整日期和个人划分；共享相邻原图的图像对保持同组，再检查新工位迁移 |
| [个人遮阳反馈](https://doi.org/10.1016/j.enbuild.2025.116801)，摘要 | 大规模画像训练主要来自模拟；现场仅为初步单住户试点 | 分开模拟画像与真人数量；比较新人的冷启动、任务变化及误干预后恢复时间 |
| [入口HDR代理](https://doi.org/10.1016/j.jobe.2026.116224)，摘要 | 年度样本由288张模拟HDR径向基插值生成；实测对模拟的RMSE不能当代理误差 | 先留出原始场景再做插值；增加未参与插值的天气和时刻进行独立物理复核 |
| [空间—光谱仪器](https://doi.org/10.1016/j.buildenv.2026.114364)，摘要与作者仓库 | 同步获得光谱与空间亮度；相机亮度验证MAPE为4.1%，与光谱误差分别报告 | 在预测器比较前固定校准和单位，再评估光谱漂移、曝光与天空变化造成的误差 |
| [反射眩光代理](https://doi.org/10.1016/j.buildenv.2026.114621)，摘要；[反射眩光综述](https://doi.org/10.1016/j.buildenv.2025.113902)，摘要 | 预测DGP和解释几何特征并未同时解决人体感知验证 | 按太阳位置和整栋几何留出，增测峰值眩光事件；以独立使用者反馈检查阈值适用性 |

## 设计优化的气候与边界条件

[未来气候设计2021](https://doi.org/10.1016/j.jobe.2021.102904)已把能耗、热舒适和采光置于同一课堂设计比较。后续[模块立面GAN 2026](https://doi.org/10.1016/j.buildenv.2026.114475)扩展到多性能空间场，[中庭集成模型2026](https://doi.org/10.1016/j.enbuild.2026.117830)关注中庭和天窗参数。三者适合构成“天气—空间使用—几何构型”测试矩阵：固定代理和优化预算，比较历史天气、未来情景及不同布局下的最终选点，再由独立物理模型复核各目标。

[采光系统优化综述](https://doi.org/10.1016/j.buildenv.2025.113921)与[平天窗热—光耦合综述](https://doi.org/10.1016/j.enbuild.2025.116926)支持把指标、遮阳类型及人体反馈放在同一比较框架。可检验的目标是方案在条件改变后仍保持达标和排序，而不是只增加优化器名称或代理网络深度。

## 物理传输可以组合，年度达标比例需要先保留时间

[日光系数1983](https://doi.org/10.1177/096032718301500201)描述天空亮度到室内点照度的映射；[DAYSIM验证2001](https://doi.org/10.1016/s0378-7788(01)00058-5)把天气和直射处理纳入短时步计算；[五相报告2013](https://bies.lbl.gov/publications/five-phase-method-simulating-complex)进一步分开直射太阳分量。它们给年度AI代理提供了可检查的中间过程。

固定几何、材料与遮阳状态时，先计算每时刻照度，再按占用、阈值及空间面积聚合，能够保留窗间的时序重叠。与只学习年度比例相比，可检验的替代方案是预测可组合的传输表示或逐时压缩表示，然后用相同后处理生成DA、sDA、UDI和ASE；比较时增加直射斑、遮阳状态变化及阈值附近案例。

## 视觉体验：任务、测量面、时段与行为标签分别保留

| 原始研究及位置 | 证据范围 | 对评价设计的具体含义 |
| --- | --- | --- |
| [办公室感知实验](https://doi.org/10.1016/j.jobe.2026.116225)，摘要 | 18名年轻参与者；纸面偏好750–1500lux为水平面，VDT偏好500–2000lux为竖直面 | 同一个数值区间不能跨测量面复用；增加人群和任务留出，分别评价亮度、眩光及均匀性 |
| [跨实验室时段比较](https://doi.org/10.1016/j.enbuild.2026.117470)，摘要及讨论 | 相似刺激筛选后，下午较高不适趋势的强度随地点变化；2000数据集是重采样 | 同一人、场景和日期应保持分组，报告各地点后验与敏感性，不能把重采样次数当样本量 |
| [共享办公室个人阈值](https://doi.org/10.1016/j.buildenv.2026.115047)，5.1–5.2 | 上容忍阈值及响应时延随工位、朝向与时段变化 | 将操作者、邻座受影响者及动作等待时间单独编码；在没有动作的时段增加独立满意度询问 |
| [VR离散选择百叶设计](https://doi.org/10.1016/j.jobe.2026.115883)，引言贡献说明 | 在性能可行方案中加入视觉偏好筛选 | 用同一可行方案集比较偏好筛选与单一性能排序；实际部署后再测长期满意度和人工干预 |

## 快速控制的收益需要对应到实际测量量

[白盒百叶数字孪生](https://doi.org/10.1016/j.enbuild.2026.117799)使用指示性采光筛选；其建筑未主动制冷，因此热需求潜力不能直接换成制冷电表节省。与[动态光伏遮阳](https://doi.org/10.1016/j.buildenv.2026.114718)比较时，应统一净/毛用能口径、PV抵扣方式及采光验证等级，再分别评价遮阳动作、窗传热和照明/制冷电耗。实际电表缺失的目标保留为模拟量。

## 从视觉逆渲染接入建筑物理：三个可分离的误差

[LiMo](https://arxiv.org/abs/2512.13597)估计时空HDR探针，[MVInverse](https://arxiv.org/abs/2512.21003)恢复多视图一致属性，[GLOW](https://glow-inverse-rendering.github.io/)处理室内动态光与互反射，[RadioGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/58cbe393b4254da8966780a40d023c0b-Abstract-Conference.html)以辐亮度残差约束未观测视角。可将建筑接口分为光场估计、材料/几何恢复、向工作面和眼部的传播三个误差源：先固定后两项测光场，再逐项放开，最后检查联合误差。

[LightCity](https://23wjj.github.io/LightCity/)适合在可控城市天空和多光照条件下检验前两项，但同视点的八种照明应保持同组；真实街区还需校准材料、尺寸和光度单位。[Baguan-solar](https://arxiv.org/abs/2603.14845)提供天气外边界预测，辐照度预报误差应先经过窗面光度转换和室内传播，再评价采光或控制收益。

## 玻璃光谱与非视觉量：先固定定义，再训练多任务模型

[Lucas等2014综述](https://doi.org/10.1016/j.tins.2013.10.004)与[CIE S 026/E:2018](https://doi.org/10.25039/s026.2018)提供光谱感受和计量基础；[2026玻璃谱型研究](https://doi.org/10.1016/j.buildenv.2026.114239)将代表谱型用于多性能比较。一个具体对照是固定几何、天气及photopic照度，改变玻璃谱型，分别计算眼部melanopic EDI、工作面视觉指标及能耗。作者定义的sCDA、标准sDA和健康结局保持独立标签。


## DF链式预测与遮挡条件化的空间场

[MTL-Light](https://doi.org/10.3390/buildings16102025)在384个受控办公房间模拟中串联DF均值、极值及首段达标深度；采用80/20划分、训练内五折选择与折外链式特征。固定数据和调参预算后，改变链顺序并扰动前序输出，可以定位共享信息与误差传播。

[SegFormer DF预印本](https://arxiv.org/abs/2610.33737)结合房间mask及水平／天顶遮挡角，逐窗预测后组合DF。18个真实建筑模型的102房间使用Radiance作参考；低DF表对应90房间子集。按整栋源建筑划分，并分别评价连续DF、阈值面积与房间均值，可以连接局部误差和设计判断。


## 方法比较：表示、验证与动作

| 研究 | 方法机制 | 可开展的实验 |
| --- | --- | --- |
| [Non-intrusive prediction of daylight glare probability using CNN-based algorithm for indoor daylighting and solar control](https://doi.org/10.1016/j.solener.2026.115035) | CNN提取非侵入式HDR图像特征并结合目标位置坐标，预测朝窗视向的DGP；采集阶段以各位置眼高HDR和Evalglare形成参考。 | 按完整HDR场景和采集日期留出，比较纯图像、坐标融合与亮度校准，并在DGP阈值附近报告漏报、误报和位置误差。 |
| [Enhancing Building Energy Efficiency with a Modular AI-based Smart Lighting System](https://doi.org/10.1145/3798095) | 主灯具将SVR日光估计转为从灯具分区调光，外部传感器与固定几何、反射率及太阳位置共同输入；工作面测量用于模型训练和评价。 | 在相同时段、目标照度和占用下比较开环、闭环及选择性补传感器，联合记录达标时长、照明电耗、校准与安装成本。 |
| [Multi-indicator performance prediction in residential buildings: A multimodal fusion method based on cross-attention](https://doi.org/10.1016/j.buildenv.2026.114603) | 图像、文字、数值和拓扑轮流作为Query读取其余模态，再以任务注意力联合预测UDI、PMV、EUI与运行碳排。 | 按源布局与气候分组留出，固定参数和调参预算，对比模态拼接、交叉注意力及任务共享；按各目标分别报告误差和方案排序。 |
| [Overcoming Computational Limits in Classroom Lighting Design through Machine Learning–Based Prediction](https://doi.org/10.1061/JAEIED.AEENG-2272) | 以机器学习代理课堂日光与能源表现，采用留一气候交叉验证评价向新气候迁移的能力，服务早期多目标设计。 | 在同一源几何与天气文件上比较随机样本划分和留气候划分，再联合留出布局；记录各气候绝对误差、性能下降与高保真复核次数。 |
| [A spatiotemporal indoor thermal and visual quality prediction framework based on a structured multi-branch CNN–LSTM network](https://doi.org/10.1016/j.buildenv.2026.114378) | 空间聚类组织预测分区，多分支CNN–LSTM学习空间与时序特征，SHAP–NMI连接输入贡献与特征关联。 | 固定预测步长和观测点，消融空间聚类、卷积与时序分支，按完整日期和分区留出；使用持续性基线及相同历史窗口比较。 |
| [Diffuse Horizontal Illuminance Estimation and Predictive Uncertainty Quantification for Daylighting Applications](https://solarlits.com/article/jd-2026-00016) | Type-1 Sugeno ANFIS估计散射水平照度，Interval Type-2扩展产生逐样本区间；DHI、太阳高度与天顶亮度构成完整输入，另比较减少传感变量。 | 固定训练年与区间目标，按天空状态和太阳高度测覆盖、宽度与偏差；经室内传输校准后再评价不确定性对调光阈值的影响。 |
| [Explainable artificial intelligence for multimodal visual comfort prediction: Integrating environmental, physiological, and perceptual data](https://doi.org/10.1177/1420326X261490703) | HDR亮度分布、心率变异性、皮电和主观感知共同输入六种集成分类器，以SHAP组织变量贡献。 | 在人员留出基础上增加完整日期和场地留出，逐类消融环境、生理及感知输入；将部署时可获得的特征与评价问卷分别配置。 |
| [Using computer-vision AI for occupant-centric control of solar shading](https://doi.org/10.1051/e3sconf/202675704003) | 人脸检测后以微调VGG-16识别眩光不适，外部照度与规则控制器共同决定百叶开合，并通过再次识别更新状态。 | 固定分类器与百叶硬件，交叉比较检测阈值、等待窗口和动作幅度，按新人员与真实太阳条件复核成功率、反应时和手动干预。 |
| [AI-based DSS framework for multi-objective daylighting optimization of a high-performance office in Nizwa, Oman](https://www.frontiersin.org/journals/built-environment/articles/10.3389/fbuil.2026.1991078/full) | 将UDI、cDA、DGP和GA放入Wallacei多目标搜索，以Pareto分析和Composite Performance Score筛选方案；所得性能标注连接后续DSS开发。 | 固定模拟预算，对比不同目标归一化、权重及Pareto筛选，记录各指标变化、方案稳定性和复核成本；再评价代理排序对优化终点的作用。 |
| [Graph attention spatio-temporal graph neural network based human–light interaction modeling for indoor lighting environments](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0358774) | 异构图注意力与自适应时间注意力表示人员位置、行为和灯具状态，并预测由光照传感器观测的环境响应。 | 先加入相同历史窗口的持续性基线，再对比静态图、异构注意力和时间注意力，按连续日期及新灯具/人员配置留出评价照度响应。 |


## 方案选择、物理复核与控制

| 研究 | 机制 | 可开展的控制比较 |
| --- | --- | --- |
| [Machine-learning-based surrogate models for daylight–glare optimisation in adaptive-reuse heritage buildings](https://doi.org/10.1177/17442591261483172) | 将六个控制点各五档的15625种反射器形状组织为设计空间，以7500次ClimateStudio模拟训练树模型和MLP；使用Spearman与Recall@TopK评价筛选，再模拟确认入选与随机候选。 | 在相同模拟预算下比较RMSE排序与TopK排序；独立保留未模拟形状作确认集，联合报告入选收益与年度sDG。 |
| [Multi-objective optimisation of building envelopes: A surrogate-assisted three-tier verification framework](https://doi.org/10.1016/j.buildenv.2026.115340) | NSGA-III与Matérn高斯过程组织快速搜索，标准级计算和EnergyPlus/Radiance逐级复核全部789个Pareto方案；把解析目标搜索效率与高保真前沿质量分别量化。 | 固定参考点、模拟次数和可行约束，分别比较解析超体积、物理复核后超体积、sDA与ASE，绘制精度—预算曲线。 |
| [Intelligent Control Strategies for Kinetic Façades Using Artificial Neural Networks and Multi-Criteria Decision-Making: Achieving Energy Efficiency and Visual Comfort](https://solarlits.com/article/jd-2026-00119) | 以3200组采光样本和25740组逐时能耗模拟训练两个ANN，再让模糊、穷举、加权评分及垂直照度策略共享同一预测接口。 | 锁定同一预测器与天气，改变选择策略及眩光权重，同时比较动作频率、sDA、眩光和总能耗；另设真实测量验证队列。 |
| [Optimizing the Tree Allocation Problem for Sustainable Neighborhoods Using Surrogate Models for Daylight, Solar Radiation, Outdoor Comfort, and View Assessment](https://solarlits.com/article/jd-2026-00193) | 每种树木布局1000个模拟样本训练ANN预测UTCI与立面辐射，NSGA-II优化20个参数，UDI与绿视率进入约束，K-means组织五类代表方案。 | 为不同树种与叶季独立建组，比较固定UDI约束和自适应约束的可行率，并复核年度采光及季节热舒适。 |
| [Adaptive lighting control in intelligent buildings using artificial neural networks: design, implementation, and experimental validation](https://www.nature.com/articles/s41598-026-58858-4) | 离线训练前馈ANN，将权重及激活运算嵌入Loxone控制器，经DALI-2统一调光；60秒反馈循环把日光、人员状态与500lx最低工作面照度相连。 | 按季节和整天留出模型数据，在相同占用时段比较最低照度达标率、电量、调光跳变和反馈周期。 |
| [Optimization -informed design of office buildings in Egypt’s new capital using supervised machine learning regression and genetic algorithms](https://doi.org/10.1016/j.buildenv.2026.114614) | 参数化形态、窗墙比和遮阳与环境模拟连接，回归器按不同性能目标选择，再与遗传搜索构成设计反馈。EUI的最佳模型为Bayesian Ridge，其他目标采用梯度提升。 | 锁定形态候选和标签预算，比较共享模型与目标专用模型，再在独立几何族上复核候选排名和采光—能耗权衡。 |
| [Rapid Evaluation of University Classrooms Using an MLP Classification Model Based on Daylight–Thermal Performance](https://www.mdpi.com/2075-5309/16/8/1566) | 用NSGA-II历史方案生成Pareto分类标签，2500方案中312正例与2188其他方案；比较MLP和树模型，使设计筛选直接输出方案类别。 | 按几何族留出，比较Pareto分类、连续回归后排序与随机筛选；固定标签定义并报告正例召回、精确率和高保真筛选收益。 |
| [Transfer learning-based multi-physics surrogate modeling and low-carbon optimization for complex public buildings](https://doi.org/10.1016/j.energy.2026.141159) | 把源建筑多任务网络迁移到商场，减少目标域标注需求，并将代理接入低碳设计优化；采光属于联合性能任务。 | 给目标域相同样本数，比较从头训练、只调输出层和全量微调；加入采光单任务消融，并按中庭布局和气候留出。 |
| [An intelligent model for managing visual comfort and building energy consumption through facade control using reinforcement learning](https://www.nature.com/articles/s41598-026-67633-4) | DQN选择关闭、半开和打开三种立面状态，奖励联合能源项与DGP惩罚，提供多城市气象条件下策略比较的简化接口。 | 固定同一物理评价器，扫描DGP奖励权重，比较DQN、规则与MPC；按城市整组留出并记录动作次数、越界时长及照明电量。 |
| [Multi-objective intelligent optimization and control of indoor thermal and light environment based on NNMPC](https://link.springer.com/article/10.1007/s44163-026-02299-5) | 改进GA-BP作预测器，按时间滚动训练窗口更新，NSGA-II与MOPSO混合搜索多目标，再以传感反馈连接分区调光与空调执行。 | 固定滚动窗口和天气信息集，分别消融GA-BP、混合搜索及设备联动；按目标单位报告预测误差、照度达标率、热舒适和电量。 |


## 构件、修改与验证

| 研究 | 表征与机制 | 可开展的控制比较 |
| --- | --- | --- |
| [An integrated framework for optimizing daylighting and thermal performance of subtropical secondary school buildings via measurement, simulation and machine learning](https://doi.org/10.1016/j.enbuild.2026.117501) | 现场环境与七级感觉票校准热舒适评价，规则化形态生成与多目标搜索构造方案，再以GBR代理和SHAP解释楼层、排数及教室组织的性能贡献。 | 按完整学校形态留出，固定场地、气象和模拟次数，比较规则生成、随机采样与代理筛选；以物理复算同时检验采光、舒适和能耗前沿。 |
| [Multi-objective optimization of daylighting performance and thermal comfort in elevated subway stations: Integrating field calibration and data-driven analysis](https://doi.org/10.1016/j.enbuild.2026.117928) | 以车站类型调查和五站现场测量校准SET*舒适范围，十个建筑参数进入NSGA-II与代理/SHAP分析，联合优化UDI100–2000和年度热舒适。 | 保持站台类型、天气及评价阈值，比较独立变量采样与耦合参数采样；留出新车站后，以物理复算记录UDI、过热、前沿可行率及校准成本。 |
| [How do urban morphology and façade design parameters synergistically affect building energy use, daylight, and outdoor thermal comfort? Explainable machine learning-based approach](https://doi.org/10.1016/j.buildenv.2026.115010) | Grasshopper中用LHS构造形态—立面参数组合，以物理模拟生成EUI、DF和UTCI，再训练解释性模型并分析SHAP交互及阈值。 | 按完整街区形态与遮阳家族留出，固定模拟预算，比较分离模型与联合输入模型；对SHAP提示的参数组合重新模拟，评价DF误差和多目标权衡。 |
| [A machine learning approach for predicting thermal and visual comfort in naturally ventilated hospital buildings in rural regions](https://doi.org/10.1016/j.buildenv.2026.114663) | 六类机器学习模型结合网格搜索、RFECV和SHAP，对现场环境与人员特征分别建立视觉及热舒适预测。 | 按人员、调查时段及空间留出，嵌套执行RFECV和调参，比较只用照度、加入空间及多域环境的配置；报告各类召回、Macro-F1、校准和传感预算。 |
| [Graph Representation and Operator Sensitivity in GNN-based Daylight Prediction](https://research.tudelft.nl/en/publications/graph-representation-and-operator-sensitivity-in-gnn-based-daylig/) | 比较同质传感网格图与显式区分窗—传感器的异质图；关系特征消融后，对五种消息传递算子分别调参，并测试旋转和统一缩放。 | 固定训练房间、目标DF与调参次数，交叉图语义、关系特征和算子；按房间及几何变换留出，报告误差、方差、采样密度与计算量。 |
| [EEG-based investigation of indoor occupant tolerance under “three elements of stimuli”: Taking glare perception as an example](https://doi.org/10.1016/j.enbuild.2026.118222) | 年度采光模拟与K-means提取14种典型刺激，由可控光源重放；小波EEG特征与不耐受行为联合分析，并训练分类器识别行为前的不适相关窗口。 | 以完整人员、刺激和会话留出，比较光学时间特征、EEG和联合模型；沿行为时间轴逐窗评价校准、提前量、误报及遮阳动作收益。 |
| [A virtual reality investigation of dual-aspect classroom daylighting: balancing adolescent satisfaction and daylight provision](https://doi.org/10.1016/j.enbuild.2026.117249) | 以现场教室建立数字及VR场景，分验证和主实验阶段采集满意、认知与视觉行为，再与年度气候采光指标联合分析窗洞方向、尺寸及景观。 | 固定显示标定、视点与任务，交叉两侧开窗和景观；联合记录临场感、满意、眼动及年度UDI/DA，再在实尺度房间对照亮度和眩光响应。 |
| [When the sun is in occupants' field of view: assessing discomfort glare, thermal comfort, and overall comfort](https://doi.org/10.1016/j.enbuild.2026.118099) | Radiance辅助选择中性滤光条件，交叉两级眩光与两级热环境；同步收集环境、生理和问卷，以混合效应模型分析总体舒适。 | 固定太阳入射、视线与滤光谱，交叉光热条件及其暴露顺序，按人建模；比较DGP、热指标与交互项对总体舒适的增量，并分列实际视野和辐射暴露。 |
| [Spatiotemporal and occupant-centered assessment of circadian-effective daylight exposure in a single-sided window room in Sapporo](https://doi.org/10.1016/j.buildenv.2026.115046) | ALFA模拟交叉窗朝向、视向、深度、季节和天气，以回归及概率方式评价眼部melanopic EDI及阈值覆盖。 | 固定光谱、眼高和气象，比较工作面平均照度、固定视向与按活动加权的眼部暴露；评价空间覆盖、持续时长和阈值概率，并现场测量校准。 |
| [Advancing spectrally selective window design: From energy–centric to energy–daylight–color coupling](https://doi.org/10.1016/j.buildenv.2026.114708) | 固定可见波段平均透射率，改变八种代表性窗谱，以实测360–830nm全年日光为边界，比较颜色、显色及melanopic/photopic比。 | 在同一入射光谱下分别约束波段平均、明视觉加权及能量透射率，比较光谱形状的独立收益；再与空间传输结合，报告眼部m-EDI、色差和年度采光。 |
| [Spectral power distributions regulate pupillary adaptive adjustment via Melanopic equivalent daylight illuminance: A basis for optimizing healthy luminous environments](https://doi.org/10.1016/j.buildenv.2026.114469) | 同亮度下改变CCT与SPD，联合眼动瞳孔、主观明亮及EEG响应；通过固定mel-EDI的条件分析光谱与色温作用。 | 保持视场、亮度和暴露历史，交叉SPD、CCT及mel-EDI；按人和完整暴露留出，比较光谱指标、瞳孔及主观模型，再用日光条件进行配对测量。 |
| [Task-dependent effects of dynamic daylight on alertness and cognitive control in a university multimedia classroom](https://doi.org/10.1016/j.buildenv.2026.115154) | 重复测量设计交叉三类窗帘开口与三个时段，收集SART、Stroop、问卷、ECG和fNIRS，以混合模型分析任务、时间和光照波动的关联。 | 固定任务顺序或交叉平衡，以完整人员和天次留出；对照平均照度、波动、光谱与屏幕对比，分列行为、主观和生理输出，并记录暴露时长。 |


## 几何、约束与决策协议

| 研究 | 机制 | 可开展的比较 |
| --- | --- | --- |
| [A Multilevel Penalty Function-Based NSGA-II Framework for Vertical Shading Devices: Optimizing Daylight Performance](https://solarlits.com/article/jd-2026-00212) | 先枚举等深遮阳确定片数范围，再以五个高度控制点表示弯曲轮廓，用分级惩罚引导NSGA-II联合搜索UDI、sDA和ASE。 | 固定五控制点、模拟调用和种群预算，比较统一惩罚、分级惩罚及可行性优先排序；记录首次可行解成本、可行率和复算前沿。 |
| [Deterministic Daylight Optimization of Rectangular Window Geometry: Extended Sky Factor Screening and Honeybee–Radiance Evaluation](https://solarlits.com/article/jd-2026-00213) | 将矩形窗的有限离散空间完整枚举，以扩展Sky Factor及四点TAD筛选，再把合规方案中排名前10%的295个状态送入Honeybee–Radiance。 | 在共同高保真预算下比较解析筛选、随机筛选和学习代理；改变筛选比例、材料反射率与天空条件，记录优选召回、DF和空间对比度。 |
| [Optimizing Daylighting and Energy Performance through Lightwell Placement with Façade Modifications in a Tropical Public Library](https://solarlits.com/article/jd-2026-00191) | 比较平面中光井的布置方向，再叠加高窗与光棚，以现场时点照度检查模型，分别计算年度采光和相对EUI。 | 交叉光井位置和立面组合，固定建筑、天气与传感网格；比较顺序优化与联合优化，按深区和窗区报告采光、ASE、视向眩光和能耗。 |
| [Optimizing Horizontal Shading Devices for Daylight Performance and Energy Efficiency in Kathmandu's Office Buildings: A Multi-Objective Study Under Current and Future Climate Scenarios](https://solarlits.com/article/jd-2026-00117) | 枚举遮阳片数、深度和角度，先求Pareto前沿，再施加最低采光条件并聚类设计策略；跨SSP2-4.5和SSP5-8.5情景比较。 | 保持方案库与最低采光约束，在现今、2050和2080天气间复算；记录前沿成员更替、约束可行率与选择后悔值，并加入视向DGP。 |
| [Multi-Criteria Evaluation of South Classroom Windows Forms in BWh Climate: Daylight Performance, View Quality and Energy Efficiency](https://solarlits.com/article/jd-2026-00187) | 固定窗墙比并改变十种窗洞形状及分割方式，联合sDA、ASE、UDI、照明能耗和窗外视野质量，以MCDM/TOPSIS比较排序。 | 固定玻璃面积、透射率和天空，交叉窗高、分割与视点；对TOPSIS权重做敏感性分析，并报告各项原始指标与合规集合。 |
| [Integrated Multi-Metric Evaluation of Fixed External Shading Strategies and Window-To-Wall Ratio in a Hot–Dry, Clear-Sky Climate](https://solarlits.com/article/jd-2026-00188) | 三个窗墙比与六类固定遮阳构成受控模拟，以无遮阳方案为基准，共同计算年度采光、能耗和热舒适时数，再细化水平百叶几何。 | 在新朝向、窗墙比和城市天气上留出测试，比较按类型选择与按几何连续优化；固定占用、HVAC和指标阈值，以可行率与最坏场景表现评价。 |
| [Daylight and Thermal Trade-offs of Glazing–Overhang Retrofits in a Hot-Coastal Educational Drawing Hall](https://solarlits.com/article/jd-2026-00058) | 三种玻璃与三种挑檐深度构成九方案，统一年度天气及HVAC模型；将ASE合规面积换算为暴露面积，以冷负荷作为能耗评分项，并测试权重敏感性。 | 将阈值可行性作为排序入口，再在可行集合内比较权重与Pareto方法；分别评价采光现场误差、温度误差、相对冷负荷和方案排名稳定性。 |
| [Performance Assessment of a Bio-inspired Adaptive Shading System for Improved Daylighting and Glare Control: An Office Building Case Study](https://solarlits.com/article/jd-2026-00061) | 把色素细胞的径向伸缩转换为六边形膜片阵列，以每片太阳辐射驱动参数化开合；在原有与遮阳立面间比较垂直眼照度和DGP。 | 固定视点和太阳条件，比较固定开口、规则映射和学习控制；在全年序列加入动作延迟、限幅及运行成本，记录DGP分布、残余暴露和动作次数。 |
| [Parametric Optimization of Shading Devices to Improve Classroom Daylighting Performance](https://solarlits.com/article/jd-2026-00192) | Revit/Insight中对四类遮阳形状、长度和角度进行迭代比较，将较优配置逐步组合，联合记录采光、视觉评价和照明能耗。 | 匹配遮阳面积与材料，比较逐步组合、全组合枚举和代理筛选；在晨间与完整占用时间分别复算，并按视向、季节和位置报告误差及收益。 |
| [Assessing the Accuracy of Multispectral Simulation Tools for Predicting Non-Visual Lighting Metrics in Sports Hall Building](https://solarlits.com/article/jd-2026-00181) | 测量垂直照度与光谱辐照度，对Lark的光谱通道边界和通道因子分别校准，比较CS与melanopic EDI相关预测。 | 按灯具、测点和光谱留出，比较统一缩放与逐通道校准；再在混合日光条件中测试迁移，分列照度、光谱及眼部m-EDI误差。 |


## 光传输与决策接口

| 研究 | 机制 | 可开展的比较 |
| --- | --- | --- |
| [Glare Mitigation using a Differentiable Unified Glare Rating](https://arxiv.org/abs/2607.04796) | 用眼部PSF光学散射稳定蒙特卡洛亮度图，以sigmoid软边界替代眩光源二值分割；UGR梯度反传到粗糙度、折射率及光源遮罩，背景亮度参与对比度优化。 | 固定观察位置、光通量及参数可行范围，比较硬/软源掩码、PSF和平滑程度；与CMA-ES、Powell在相同墙钟及采样预算下比较，联合记录UGR、工作面照度、背景亮度与颜色变化。 |
| [Scene Parameter Saliency via Differentiable Light Transport](https://arxiv.org/abs/2607.21562) | 对渲染图上的标量指标执行一次反向传播，得到场景参数的带符号导数，并按可见材质身份映射回视图；UGR、平均亮度与分类logit各自产生目标相关的参数排序。 | 将参数变化按可行区间或制造公差归一化，在相同光路预算下比较反向导数、有限差分及Morris筛选；跨观察位置与天空重新排序，测量前k参数召回和实际指标改变量。 |
| [Full Dynamic Range Sky-Modelling For Image Based Lighting](https://arxiv.org/abs/2603.05758) | 将HDR天空拆为同步LDR曝光组，以逐曝光及跨曝光判别保持结构和连续性，再融合为FDR环境图；太阳位置与云层语义提供条件，天空生成与光照传输共同评价。 | 共享太阳方向、云掩码和曝光校准，比较单图预测与同步曝光融合；将环境图送入同一房间，评价太阳盘能量、方向性、照度分布及眩光随分辨率和融合方法的变化。 |
| [Single-stage joint diffusion of sky images and clear-sky index for ultra-short-term irradiance forecasting: what the frame-to-irradiance stage discards](https://arxiv.org/abs/2610.21795) | 在一次扩散过程中联合去噪未来天空图像与晴空指数，辐照度头读取去噪后的天空预览；共享视觉—标量训练保留跨模态信息，同时输出预测分布。 | 固定摄像头、历史和预测时域，比较联合头与相同生成帧上的独立回归头；按整天、跨年及云况评价RMSE、CRPS和区间覆盖，再把同一预测集合接到遮阳策略，记录照度/眩光越界及动作成本。 |
| [AIR: Agentic Inverse Rendering of Indoor Lighting and Materials](https://arxiv.org/abs/2612.08726) | 视觉语言代理标注均匀材质区域、玻璃及金属等事实并定位光源；物理工具在均匀区域拟合光强，与材质拟合交替，输出参数不确定度并在新光照下检验分解。 | 固定几何、相机、曝光及代理预算，交叉比较语义事实、测量工具与复核回路；保留事实修订、参数区间和亮度尺度误差，再用新光源、视角及真实房间测试照明分解。 |


## 空间光照与预报机制

| 研究 | 机制 | 比较设计 |
| --- | --- | --- |
| [RoomLight: A 2.5D Illumination Prior for Indoor Environments](https://arxiv.org/abs/2609.28300) | VAE联合解码HDR辐亮度与深度，以2.5D面光源表达有限距离、遮挡及视差，接入可微渲染拟合。 | 固定辐射标定与物体材质，改变全景采样点、物体间距及光源距离；比较远场图和2.5D光源的空间照度、阴影和跨位置拟合误差。 |
| [AEGIR: Modeling Area Emitters for Indoor Inverse Rendering using Gaussian Splatting](https://arxiv.org/abs/2606.28635) | 2D高斯表面结合可分裂/裁剪的各向异性面光源，以延迟渲染、多重重要性采样和分阶段正则联合拟合几何、材质及照明。 | 在同一几何与材质下交叉光源面积、角度分布及光源数；匹配光路样本和优化步数，记录照度衰减、软阴影、渲染误差及灯具参数偏差。 |
| [Artisan3D: Reconstructing 3D Indoor Scenes with Agents that Disambiguate Geometry, Materials, and Lighting](https://arxiv.org/abs/2612.14445) | 规划器按测量结果调度五类阶段代理，专用工具和技能处理几何、材质及光源；逐视图差图、指标与语义核验驱动下一步选择。 | 固定输入视图和总预算，交叉规划、拟合工具、技能和核验；对同一亮斑分别修改灯源与反照率，观察多视图一致性及物理指标响应。 |
| [FarSky: Task-Aware Latent-Space Coupling for Generative Intra-Hour Solar Forecasting](https://arxiv.org/abs/2608.11254) | 多任务自编码器联合重建天空和估计辐照度，扩散模型预测未来潜变量，直接由潜空间解码数值预报与随机样本。 | 按完整天气日分组，另设未筛除全晴天的部署分布；在相同集合规模和时域下比较潜变量直读与先生成图再回归，记录CRPS、突变F1和遮阳动作成本。 |
| [Bidirectional Multimodal Fusion of Sky Images and Time-Series for Solar Forecasting with Large Language Models](https://arxiv.org/abs/2609.11135) | 对齐天空图像与时间序列patch后双向融合，再映射到LLM嵌入；按多云/晴天和少样本条件分层评价。 | 固定日级划分、输入窗口与骨干预算，比较单向、双向和无视觉融合；按天空状态分别报告标准化误差，记录新增图像观测对遮阳提前量的贡献。 |
| [HoliLight: Holistic Lighting Understanding, Estimation, and Editing](https://arxiv.org/abs/2612.02776) | 普通照片作为全景中心裁剪，用可编辑ASG光源条件连接光照理解、HDR全景生成和重照明；九漫反射球的渲染损失约束下游光量。 | 按原始全景和场景划分，固定相机与材质，连续编辑视内/视外光源；比较ASG参数、环境图及室内计算结果，追踪光源身份和能量变化。 |
| [UniHDR: Universal HDR Reconstruction from a Single Image](https://arxiv.org/abs/2611.40149) | 未剪切像素在线性响应域锚定扩散过程，按传感噪声调整最后放松步数；从两次未锚定生成步骤估计相机逆响应曲线。 | 按源全景/拍摄会话留出，交叉响应估计、测量锚定和噪声放松；分别记录高亮能量、分位数、空间位置及渲染照明误差，再以绝对光度参照测试室内照度。 |
