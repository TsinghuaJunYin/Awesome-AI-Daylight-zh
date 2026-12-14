# 代码、模型与数据

## Geometrical levels of detail for indoor daylight simulation: An aperture-aware definition

[Paper](https://doi.org/10.1016/j.buildenv.2026.115367) · [Code](https://doi.org/10.4121/aea693b6-6626-4862-a09c-2d4d0753d6f2) · [Dataset](https://doi.org/10.4121/aea693b6-6626-4862-a09c-2d4d0753d6f2)

以面积加权立体角按窗面遮挡确定室内细节；两房间中，最简几何相对完整模型的年度光照高估上限为工作面41%、头部方向77%。

## ShadeBench: A Benchmark Dataset for Building Shade Simulation in Sustainable Society

[Paper](https://doi.org/10.1145/3770855.3819044) · [Project](https://darl-genai.github.io/shadebench/) · [Code](https://github.com/LongchaoDa/DeepShade_repo) · [Dataset](https://huggingface.co/datasets/DARL-ASU/ShadeBench)

对齐卫星影像、模拟阴影、文本与三维建筑网格，形成城市遮阴多任务基准；正式来源确认AI for Sciences轨道。

## Integrating Weather Foundation Model and Satellite to Enable Fine-Grained Solar Irradiance Forecasting

[Paper](https://doi.org/10.1145/3770855.3818436) · [Code](https://github.com/DAMO-DI-ML/Baguan-solar)

Baguan-solar结合天气基础模型和高分辨率卫星，以连续昼夜中间状态预测支持公里级24小时太阳辐照度预报。

## Real-time optimization of a dynamic solar PV integrated shading design with data-driven reactive control and spatial daylighting prediction

[Paper](https://doi.org/10.1016/j.buildenv.2026.114718) · [Project](https://researchportal.hkust.edu.hk/en/publications/real-time-optimization-of-a-dynamic-solar-pv-integrated-shading-d/)

以竖向平移与单轴旋转形成255种光伏遮阳构型，用数据驱动空间采光/眩光预测支持实时反应控制，同时权衡视野及发电。

## VENI: Variational Encoder for Natural Illumination

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Walker_VENI_Variational_Encoder_for_Natural_Illumination_CVPR_2026_paper.html) · [Project](https://paul-pw.github.io/veni/) · [Code](https://github.com/paul-pw/veni) · [Dataset](https://github.com/paul-pw/veni#download-data-and-pretrained-models)

以VN-ViT编码器和条件神经场构建SO(2)旋转等变VAE，学习自然环境光分布与平滑潜空间。

## Enabling scalable, human-centric daylight assessment: A validated open-source sensing system for spatial-spectral monitoring in buildings

[Paper](https://doi.org/10.1016/j.buildenv.2026.114364) · [Code](https://github.com/NMBU-BuildingPhysics/SpatialSpectralMonitoring)

21通道光谱传感器与HDR鱼眼相机同步记录光谱和空间亮度，校准涉及余弦响应、温漂和相机响应；光谱MAPE为9.3%。

## Cloud-based application for indoor daylight performance analysis through BIM-GIS Integration

[Paper](https://doi.org/10.1016/j.buildenv.2026.114376) · [Code](https://github.com/ottertje/compute.rhino3d.appserver)

连接BIM、GIS和Rhino Compute进行房间级采光分析；SBI-AM与DA的关系支持早期代理，Sky Lumen的关联较弱。

## Semi-automated indoor geometry reconstruction for daylight simulation

[Paper](https://doi.org/10.1016/j.buildenv.2025.114045) · [Project](https://repository.tudelft.nl/record/uuid%3A2270d2fe-e0f9-4c50-bf58-0f70ee874cc6)

从点云重建永久表面和窗边界；四房间评估同时检查几何及Radiance采光指标，展示模拟可用模型的半自动准备流程。

## Automatic evaluation and analysis of indoor visual comfort for sustainable building design using interpretable ensemble learning

[Paper](https://doi.org/10.1016/j.autcon.2025.106582) · [Code](https://github.com/sggesf/IndoorVisualComfort-Stacking-SHAP) · [Dataset](https://github.com/sggesf/IndoorVisualComfort-Stacking-SHAP)

将多种采光与眩光指标接入集成学习及SHAP解释，提供早期设计的快速评价；作者提供notebook和样例表。

## ShadowTransfer: A Geographic Transfer Benchmark for Overhead Shadow Detection

[Paper](https://neurips.cc/virtual/2026/poster/139054) · [Project](https://shagun8.github.io/shadowtransfer/) · [Code](https://github.com/shagun8/shadowtransfer) · [Dataset](https://huggingface.co/datasets/shagunmittal/ShadowTransfer)

以4500个人工核验mask和留一城市协议测量阴影分割的地理迁移，比较适应方法并诊断特征/置信度变化。

## Radiometrically Consistent Gaussian Surfels for Inverse Rendering

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/58cbe393b4254da8966780a40d023c0b-Abstract-Conference.html) · [Project](https://qbhan.github.io/radiogs-page/) · [Code](https://github.com/qbhan/RadioGS-public)

约束高斯面元学习辐亮度与物理渲染结果的残差，在未观测视角上监督间接光，以二维高斯光线追踪支持逆渲染。

## MVInverse: Feed-forward Multiview Inverse Rendering in Seconds

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_MVInverse_Feed-forward_Multiview_Inverse_Rendering_in_Seconds_CVPR_2026_paper.html) · [Project](https://maddog241.github.io/mvinverse-page/) · [Code](https://github.com/Maddog241/mvinverse)

多视图前馈网络恢复一致的反照率、粗糙度、金属度、法线和阴影，另以未标注真实视频进行一致性微调。

## Lighting in Motion: Spatiotemporal HDR Lighting Estimation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Bolduc_Lighting_in_Motion_Spatiotemporal_HDR_Lighting_Estimation_CVPR_2026_paper.html) · [Code](https://github.com/Eyeline-Labs/LiMo)

扩散模型预测不同曝光的镜面/漫反射球，以相对三维位置条件控制光探针，并通过可微渲染组合为时空HDR环境图。

## GLOW: Global Illumination-Aware Inverse Rendering of Indoor Scenes Captured with Dynamic Co-Located Light & Camera

[Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_GLOW_Global_Illumination-Aware_Inverse_Rendering_of_Indoor_Scenes_Captured_with_CVPRF_2026_paper.html) · [Project](https://glow-inverse-rendering.github.io/) · [Code](https://github.com/GLOW-Inverse-Rendering/glow-release)

神经隐式表面与动态辐亮度缓存处理室内互反射、近场移动光及高光，联合优化几何与反射属性。

## A simple yet powerful dimensionality reduction method for annual daylighting prediction and its inverse process via pix2pix

[Paper](https://doi.org/10.1016/j.jobe.2025.112410) · [Dataset](https://drive.google.com/drive/folders/1yek8wcMIn5UetRKCa71XmJXRkjJ7iHsF?usp=sharing)

将房间三维尺寸与开窗信息编码为二维输入，以pix2pix预测年度采光，并从目标性能图反求开窗配置。

## LightCity: An Urban Dataset for Outdoor Inverse Rendering and Reconstruction under Multi-illumination Conditions

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_LightCity_An_Urban_Dataset_for_Outdoor_Inverse_Rendering_and_Reconstruction_ICCV_2025_paper.html) · [Project](https://23wjj.github.io/LightCity/) · [Dataset](https://huggingface.co/datasets/whalejj/LightCity)

合成城市数据结合300余天空图、街道/航拍视角及5万余图像，支持内在分解、逆渲染和多光照重建。

## The RADIANCE lighting simulation and rendering system

[Paper](https://doi.org/10.1145/192161.192286) · [Code](https://github.com/LBNL-ETA/Radiance) · [Dataset](https://www.radiance-online.org/download-install/radiance-source-code)

以确定性与随机性结合的反向光线追踪处理反射/透射及复杂几何，为采光代理的参考标签提供模拟基础。


## Glare Mitigation using a Differentiable Unified Glare Rating

[Paper](https://arxiv.org/abs/2607.04796) · [PDF](https://arxiv.org/pdf/2607.04796) · [Code](https://github.com/LinasBeres/differentiable-unified-glare-rating)

作者仓库提供Mitsuba3眩光优化流程、材质/光源优化模块和实验配置，采用MIT许可；场景保留各自原始署名。

## AIR: Agentic Inverse Rendering of Indoor Lighting and Materials

[Paper](https://arxiv.org/abs/2612.08726) · [PDF](https://arxiv.org/pdf/2612.08726) · [Project](https://ryu0523.github.io/AIR/) · [Code](https://github.com/Ryu0523/AIR)

作者仓库提供代理入口、光源与材质拟合工具、场景准备和Blender导出，采用MIT许可。


## RoomLight: A 2.5D Illumination Prior for Indoor Environments

[Paper](https://arxiv.org/abs/2609.28300) · [PDF](https://arxiv.org/pdf/2609.28300) · [Project](https://andreead-a.github.io/RoomLight/) · [Code](https://github.com/andreead-a/RoomLight)

作者仓库包含训练、数据准备、光照拟合与评价入口；代码CC BY 4.0，基准数据另按CC BY-NC 4.0及原始网格条款组织。

## UniHDR: Universal HDR Reconstruction from a Single Image

[Paper](https://arxiv.org/abs/2611.40149) · [PDF](https://arxiv.org/pdf/2611.40149) · [Code](https://github.com/xpchu/UniHDR)

作者仓库包含unihdr推理模块、脚本和评价目录，代码采用Apache2.0；第三方依赖另列许可。
