### Hi there 👋 I'm Shawn Zeng. Currently working as a LLM practitioner.  
参与大模型、具身机器人、推理部署与开发工具等项目，贡献规模因项目而异。
![](https://img.shields.io/badge/WeChat-07C160?style=for-the-badge&logo=wechat&logoColor=white)：ArtificialZeng  <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/csdn_logo.png" width="100" height="40"> CSDN全站70强博客、总超1000w浏览。CSDN: [具身机器人曾小健](https://blog.csdn.net/sinat_37574187)、 [强化学习曾小健2](https://blog.csdn.net/weixin_39756314?spm=1000.2115.3001.5343)全网技术博客(CSDN id：强化学习曾小健、强化学习曾小健2、强化学习曾小健3、我是曾小健机器人具身、曾小健(金融号))总超1000w浏览、GitHub参与总贡献星数超200w star
<div align="center">

# ArtificialZeng

**让 AI 参与发现，让成果可以复现。**

AI4Science · LLM Reasoning · Reinforcement Learning · Open Source

[简体中文](README.zh-CN.md) · [English](README.md) · [Google Scholar](https://scholar.google.com/citations?user=uukwLqsAAAAJ&hl=zh-CN)

**代表论文**　[CoRL](https://openreview.net/forum?id=334wtBsPIG#discussion) · [ICML](https://icml.cc/virtual/2025/50466) · [EMNLP](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=uukwLqsAAAAJ&citation_for_view=uukwLqsAAAAJ:bEWYMUwI8FkC) · [NeurIPS](https://neurips.cc/virtual/2026/loc/sydney/poster/150771)

[机器人专辑](#机器人专辑) · [AI 系统与行为](#ai-系统与行为) · [数学、物理与计算](#数学物理与计算) · [公开数据研究](#公开数据研究)

</div>

---

## 🔬 具身智能

### 机器人专辑

| 项目 | 研究问题与结果 |
| --- | --- |
| [**ReLink**](https://github.com/ArtificialZeng/ReLink/blob/main/README.zh-CN.md) · [跨机器人回放](https://raw.githubusercontent.com/ArtificialZeng/ReLink/main/media/bridge.mp4) | 两台仿真机械臂能共用校准参数吗？对 12 组共享的指令变换，Fetch 每组探测 3 次，Sawyer 复用校准结果。在 50 项 Meta-World 脚本任务中，成功次数从未校正时的 22/600 增至 591/600。 |
| [**PenRehearsal**](https://github.com/ArtificialZeng/PenRehearsal/blob/main/README.zh-CN.md) · [对照视频](https://raw.githubusercontent.com/ArtificialZeng/PenRehearsal/main/replay.mp4) | 灵巧手只看一眼，能接住笔并转满一分钟吗？在翁家翌的 365 字节程序上加 105 行 Python，零训练预演。MuJoCo 公开组通过数从 111 增至 114（共 128 次），追加组从 222 增至 241（共 256 次）。 |
| [**KineTape**](https://github.com/ArtificialZeng/KineTape) | 让机器人在行动前比较多种未来。 |

## 🔬 AI4Science

### JEPA 数学基础

[**JEPA-Foundations**](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/README.zh-CN.md) 收录 **10 篇理论手稿**，研究联合嵌入预测架构（JEPA）学到的表示能否保留决策所需的信息。各篇结论依赖具体模型假设，尚待独立同行评审。

| 研究问题 | 手稿与中文结论 |
| --- | --- |
| 预测的平均结果完全准确，为什么仍可能选错行动？ | [X · 目标规划](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPAGoalGeometry/研究结论.md) |
| 预测损失相同，模型能保留的决策信息也相同吗？ | [VII · 相同损失景观](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPAUniversality/研究结论.md) · [VIII · 观测阶数](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPAPredictiveOrder/研究结论.md) · [IX · 内生目标](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPAEndogenousLimits/研究结论.md) |
| 在噪声下保留任务信息，要付出多少预测代价？ | [V · 决策信息的代价](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPARateDistortion/研究结论.md) · [VI · 信息容量](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPACapacity/研究结论.md) |
| 训练时能否访问整个批次，会改变模型学到的信息吗？ | [III · 决策充分性](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPALimitsV3/研究结论.md) · [IV · 批次耦合](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPABatchBoundary/研究结论.md) |
| 哪些坐标能从预测中确定，哪些信息能从表示中读出？ | [I · 坐标歧义](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPAPhase/manuscript.pdf) · [II · 有限维读出](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPAPhase2/extension.pdf) |

### KV-Cache-Foundations

[KV 缓存的数学基础](https://github.com/ArtificialZeng/KV-Cache-Foundations/blob/main/README.zh-CN.md) 研究因果注意力如何保留和读取历史信息，以及跨层共享和更新缓存会怎样影响读取精度与数据传输量。

### 公开数据研究

**18 个学科，284 个研究专题** · 点击学科进入合集，点击专题查看数据、方法与局限。部分专题使用相同资料。

[**浏览 587 条研究记录**](https://github.com/ArtificialZeng/ArtificialZeng/blob/main/research/README.zh-CN.md) · [双语清单 CSV](https://github.com/ArtificialZeng/ArtificialZeng/blob/main/research/records.csv)

本辑索引收录 284 个公开数据专题中 128 个专题的 554 条记录。另有 33 条记录归入[七个数学专题](https://github.com/ArtificialZeng/ArtificialZeng/blob/main/research/README.zh-CN.md#field-ai-has-taste)，单独统计。

**第 263 至 587 条**　新增 325 条 AI 辅助研究记录，按主题归入 14 个观测站仓库的 43 个专题，覆盖 Eurostat、IMF、BIS、WHO、IEA 与 OECD 公开统计核查。各条列出公开来源与适用边界，本次发布未独立复算。

[欧盟绿色税改逆行](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/GreenTaxAndFinance/README.zh-CN.md#r313) · [欧盟生产率与人工成本](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/MacroGrowthAndInflation/README.zh-CN.md#r327) · [欧盟贸易顺差转逆差](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/GlobalTradeAndTariffs/README.zh-CN.md#r399) · [法国国债收益率倒挂](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/studies/SovereignDebtAndBudgets/README.zh-CN.md#r412) · [欧洲痴呆死因编码差](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/MortalityAndLongevity/README.zh-CN.md#r579) · [2026 欧洲粮食收成](https://github.com/ArtificialZeng/Food-Systems-Observatory/blob/main/studies/CropsHungerAndFisheries/README.zh-CN.md#r582)

**第 110 至 262 条**　新增 153 条 AI 辅助研究记录，按问题归入 60 个专题。各条列出公开来源和适用边界，本次发布未独立复算。

[全球制造业](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/ManufacturingMix/README.zh-CN.md#r262) · [国际学生](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/studies/StudentFlows/README.zh-CN.md#r205) · [水产养殖](https://github.com/ArtificialZeng/Food-Systems-Observatory/blob/main/studies/AquacultureCrossover/README.zh-CN.md#r131) · [TikTok 标记](https://github.com/ArtificialZeng/Society-Observatory/blob/main/studies/PlatformDecisions/README.zh-CN.md#r160)

**天文**　[铅能揭示古星 DESI 1917 的钡来源吗？](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/DESI1917Lead/README.zh-CN.md) · 七组恒星模型给出可检验的铅丰度下界。锶丰度修正会改变判定，现有铅上限还无法区分来源。

**天文**　[用 23 条实测光谱检验隐藏恒星的假说](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/CompanionSpectra/README.zh-CN.md) · 在 UCAC2 9255556 的模拟观测中，同一批恒星在三个波长发光。扣除线性漂移后，最强残差的报告下界约为 0.130°。伴星身份仍待观测。

**天文**　[校准漂移会掩盖 UCAC2 9255556 的伴光吗？](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/CompanionDrift/README.zh-CN.md) · 模型中扣除固定零点后，最强信号仍至少约 0.203°。允许线性漂移和各波长独立的发光位置时，一个模拟例子降到 0.0973°。

**天文**　[UCAC2 9255556 的隐藏恒星检验](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/CompanionClosure/README.zh-CN.md) · 在理想模型中，三个时角和三个波长可使指定伴光产生至少约 0.31° 的闭合相位信号。只在中天观测可能漏检。实测仍待开展。

**天文**　[AT 2026anfn 的 A 像变暗了吗？](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ImageAFading/README.zh-CN.md) · 在静止放大图和给定热谱范围内，主测光方案要求原区域至少损失约 13% 的 F150W 带内光。扩大哈勃测光孔径后，亮度不变也能解释数据。

**天文**　[地球自转最快的月份](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RotationRecords/README.zh-CN.md) · 按同月、同天数重排历史纪录，到 2030 年元旦，UT1−UTC 每日零时峰值约为 +0.311 秒。只匹配天数可达 +1.007 秒。两种情景都不预测闰秒。

**AI 评测**　[ARC-AGI-3 的半价检验](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ArcHalfCost/README.zh-CN.md) · 给厂商适配接口的预算只有同款模型最佳标准成绩费用的一半时，16 款中仅 1 款能多拿至少 10 个百分点。至少 8 款达标所需的预算比例约为 74.7%。仅限该次榜单快照。

**天文**　[ELQUI13 的六夜观测](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Elqui13SixNights/README.zh-CN.md) · 17 个位置可以拟合出一条在木星前方往返的轨道。另一个越界示例与观测不符。其他可行轨道能否越界仍未解决。

**AI 评测**　[六个游戏能解释多少提分？](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ArcHoldout/README.zh-CN.md) · 在 25 个公开演示环境中，预选六项覆盖了 3 款模型至少一半的净提分，未达到 7 款的门槛。事后最优组合也只覆盖 4 款。结果待独立复核。

**天文**　[木星特洛伊候选体](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Elqui13Libration/README.zh-CN.md) · 若 42 个位置确属同一天体，13 条模拟轨道都在木星前方约 60° 附近往返。程序导出摘要不符，分类待核。

**AI 评测**　[ARC 的两个评测集](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ArcEnvironmentGains/README.zh-CN.md) · 公开演示与半私有榜单使用不同环境。四模型问题未决，另列三系列的演示集分析。

**AI 评测**　[跨组任务配对](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TaskPairing/README.zh-CN.md) · 同一批完整匿名曲线，仅改变跨组任务配对，合成例中满足提速与输出量要求的任务就能从 14 项变成 1 项。真实达标数未知。

**天文**　[宿主红移检验](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstHostRedshift/README.zh-CN.md) · 若两像相对固定质量中心均落在各自 50 毫角秒圆盘内，给定等温透镜模型的源红移上限约为 1.669。当前定位精度不足。

**AI 评测**　[平均曲线遗漏的信息](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TeamScalingCounts/README.zh-CN.md) · 即使公开所有小团队逐项轨迹与百智能体全程均值，合成记录中的达标数仍可取遍 0 至 14。实际数量未知。

**天文**　[双像联合解](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstLensJoint/README.zh-CN.md) 同时匹配时延和亮度顺序。两次伽马暴是否同源尚未确定。另见[钱德拉计数判据](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ChandraCountBounds/README.zh-CN.md)，仅为观测前计算。

**AI 评测**　[百智能体的 14 项任务](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TeamScaling/README.zh-CN.md) · 提速至少 8 倍且输出词元增幅不超过 25% 的任务有多少？同一组公开图表容许两种合成结果，0 项和 14 项。真实数量未知。

**天文**　[伽马暴透镜检验](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstLensGeometry/README.zh-CN.md) · 若两像相对质量中心的位置都锁定在各自基准点 10 毫角秒内，指定等温模型最多给出约 21.39 天时延，低于观测的 29.23 天。目前定位误差更大。

**天文**　[四颗鲁宾天体的轨道](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RubinApsides/README.zh-CN.md) · 126° 方向的得分在高近日点子样本上转正，结论受选样影响。

[等待观测 · 钱德拉 33685 号方案](https://github.com/ArtificialZeng/FlybyClocks/blob/b07f29b541c8f4772b9772d1234a8cb2185577fb/studies/Chandra33685/README.zh-CN.md) · 提前固定常亮源检验规则，未计入已完成研究。

**天文**　[太阳逃逸边界](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/FireballEscape/README.zh-CN.md) · 用两种坐标变换，第一套火球轨迹的临界角差分别约为 9.54 和 10.51 微弧度。真实来源待定。

**天文**　[双分支轨道](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ApsidalBranches/README.zh-CN.md) · 在四个发现位置，旧聚集方向均偏好反射轨道。速度选择效应仍待检验。

**物理**　[微镜读出延迟](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/MirrorReadoutDelay/README.zh-CN.md) · 理想模型在 500 纳秒延迟下仍允许条件压缩，实际硬件表现未知。

**天文**　[四个新增天体](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ApsidalPrediction/README.zh-CN.md) · 两个固定方向都输给均匀预测，尚未校正巡天选择。[火球视线](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/FireballPointing/README.zh-CN.md) · 两种速度能否区分，取决于两条模拟轨迹怎样分担误差。

**物理**　[自旋读出](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/SpinReadout/README.zh-CN.md) · 放宽输入分布后，15% 的独立翻转率可匹配 22 组中心值。实际设备误差未定。

**天文**　[星系年龄的共同标定误差](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/GalaxyAgeCalibration/README.zh-CN.md) · 21 个星系的公开数据能重建约 26 亿年的年龄中位数。两种重建均未复现原文的 4.7σ。

**天文**　[类星体偶极](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/QuasarDipoleDirections/README.zh-CN.md) · 扣除运动信号后，两组中心方向相差 151.58°。统计显著性待检验。

**AI 评测**　[三次物理答题机会](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/PhysicsTrialMix/README.zh-CN.md) · 同一份成绩汇总允许两项覆盖率同时提高，也允许同时下降。

**气候**　[南极海冰季节曲线](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/AntarcticSeasonalShape/README.zh-CN.md) · 初步记录。近十年的曲线超出容差，18 个历史对照也有 13 个超界。脚本导出不完整。

**天文研究**　[韦布星系年龄](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/GalaxyAgeCeilings/README.zh-CN.md) · 对照同一批 21 个目标，两种拟合各有一个年龄区间完全超过宽松上界，却指向不同星系。

**物理**　[视界面积](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/HorizonAreaDependence/README.zh-CN.md) · GW250114 的固定经验分布下，最不利配对仍有 99.311% 的概率严格增加。[中微子相位](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/NeutrinoCancellation/README.zh-CN.md) · 给出三组参数范围内每一点都能通过相位抵消的总质量区间。

**AI 评测**　[一次对四次](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/OneAgainstFour/README.zh-CN.md) · 在 73 道长任务上，GPT 的微弱领先按家族等权后反转，Claude 仍保持领先。

**天文研究**　[宿主权重与哈勃常数](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/HostWeightLimits/README.zh-CN.md) · 固定距离与标定，宿主权重调整倍率之比不超过四倍时，报告的最低值为 69.58 km/s/Mpc。源码转录件待核验。

**气候数据**　[碳排放滞留比例](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/AirborneFraction/README.zh-CN.md) · 截至 2025 年的三至十年期均未刷新同长时段纪录。只比较不重叠时段时，八年期在部分土地利用排放假设下例外。

**长任务评测与天文观测**　在 METR 四小时以上的任务中，去掉对 GPT-5.4 最有利的七个家族后，它对 o3 的领先由 20.41 降至 7.22 个百分点。三项天文研究分别检验标定偏差、距离约束和光谱形状。数值沿用研究报告，尚未独立复算。

[METR 任务家族](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/LongTaskFamilies/README.zh-CN.md) · [2024 YR4 标定](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/YR4CommonBias/README.zh-CN.md) · [DESI 联合区域](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/DESIJointRegion/README.zh-CN.md) · [K2-18 b 初步结果](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/K218bSpectralShape/README.zh-CN.md)

**新增专题 · 超快 X 射线光谱**　[CoAIMS-XAS v2](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/CoAIMSXAS/README.zh-CN.md) · [光谱能辨别什么](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/XASIdentifiability/README.zh-CN.md) · [有限光子下的反演](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/QuantumXASInference/README.zh-CN.md)

**往期专题**　[两份专利榜单](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/studies/ForeignFamilies/README.zh-CN.md) · [苏丹的 67% 与 12%](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/SudanForecast/README.zh-CN.md) · [微软两套排放总量](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MicrosoftTotals/README.zh-CN.md) · [Meta 资本货物](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MetaCapitalGoods/README.zh-CN.md) · [逐月气温门槛](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MonthlyThreshold/README.zh-CN.md) · [南极冬季海冰](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/AntarcticSeasons/README.zh-CN.md)

**选读**　[日全食的一分钟](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Totality/README.zh-CN.md#r004) · [194 地年均温](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/TemperatureThreshold/README.zh-CN.md#r062) · [2024 年的卫星为何标着 1998 年](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/StationDates/README.zh-CN.md#r084) · [Meta 重列前后的排放趋势](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MetaRevisions/README.zh-CN.md#r099)

#### 人口与环境

| 学科 | 代表性发现 | 研究专题 |
| --- | --- | --- |
| [人口学](https://github.com/ArtificialZeng/Population-Observatory/blob/main/README.zh-CN.md) · **12** | 有多少儿童生活在儿童人数低于五年前的地区？按年中估计计算，更换人口数据版本后，该比例首次过半的年份从 **2012 年移至 2021 年**。 | [儿童人口与版本修订](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/NineYears/README.zh-CN.md) · [儿童人口与地区差异](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/ChildShift/README.zh-CN.md) · [出生人数修订](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/BirthRevisions/README.zh-CN.md) · [高龄与幼儿死亡人数](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/AgeCrossing/README.zh-CN.md)<br>**生育**　[青少年生育占比](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/BirthShare/README.zh-CN.md) · [平均生育年龄](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/BirthTiming/README.zh-CN.md)<br>**地理与历年记录**　[半个世界](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/HalfWorld/README.zh-CN.md) · [七国出生记录](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/BirthRecords/README.zh-CN.md)<br>**新增专题**　[出生统计与生育历程](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/BirthCohorts/README.zh-CN.md) · [移民流量与庇护裁定](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/MigrationDecisions/README.zh-CN.md)<br>**最新专题**　[生育率新低、人口老龄化与家庭结构变迁](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/FertilityAndAging/README.zh-CN.md) · [欧洲居留许可、入籍、移出、庇护与移民就业](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/EuropeanMigration/README.zh-CN.md) |
| [气候、海洋与能源](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/README.zh-CN.md) · **57** | 五个园区的增量占谷歌 2024 至 2025 年数据中心耗水净增量的 **53.60%**。其余 31 个匹配园区合计耗水量增长 22.22%。<br>按两种方式读取同一份 2026 年工作簿，2023 至 2024 年有 **7 个经济体与年份组合**得出相反方向。 | [南极海冰季节曲线](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/AntarcticSeasonalShape/README.zh-CN.md) · [碳排放滞留比例](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/AirborneFraction/README.zh-CN.md) · [厄尔尼诺的大气纪录](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ElNinoAtmosphere/README.zh-CN.md) · [按预报增温筛选航班](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ContrailScreening/README.zh-CN.md) · [航空尾迹试验的 41 行差额](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ContrailTrial/README.zh-CN.md) · [谷歌园区用水数据](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/WaterFootprints/README.zh-CN.md) · [四家公司范围二排放](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ScopeLens/README.zh-CN.md) · [1.5°C 日期敏感性](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/WarmingWindow/README.zh-CN.md) · [数据中心与分类电价](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/DataCenterPrices/README.zh-CN.md) · [茂纳罗亚增幅预报核查](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MaunaLoaDirection/README.zh-CN.md) · [2026 年温纪录检验](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/YearEndReplay/README.zh-CN.md) · [全球化石排放降幅的修订检验](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/FossilRevisions/README.zh-CN.md) · [陆地碳汇三年收支，待复现](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/LandSinkBalance/README.zh-CN.md) · [北大西洋回流抵消率，待复现](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ReturnFlow/README.zh-CN.md) · [欧盟纯电反超与德国份额，待复现](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ElectricCrossover/README.zh-CN.md) · [海平面八年外推与档案修订，待复现](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/SeaLevelHoldout/README.zh-CN.md) · [十一月两度门槛与 57 个校准期，待复现](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/NovemberCalibration/README.zh-CN.md) · **碳核算**　[同版碳收支](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/BalanceCheck/README.zh-CN.md) · [方向复核](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/OriginTest/README.zh-CN.md) · [燃料用量复算](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/FuelTrace/README.zh-CN.md) · [隐含碳修订](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/CarbonRevisions/README.zh-CN.md)<br>**能源**　[电力修订](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/PowerShift/README.zh-CN.md) · [风光与水电](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/HydroLine/README.zh-CN.md) · [甲烷预警](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MethaneSignals/README.zh-CN.md) · [重复观测](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MethaneReturn/README.zh-CN.md)<br>**海洋与气候**　[海温比较](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/OceanSeasons/README.zh-CN.md) · [珊瑚礁热压力](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ReefShift/README.zh-CN.md) · [港口潮位](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/TideCalendar/README.zh-CN.md) · [海冰](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/IceWindows/README.zh-CN.md) · [高温](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/HeatCheck/README.zh-CN.md)<br>**用电与排放**　[小时匹配率](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/HourlyMatch/README.zh-CN.md) · [范围二排放](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ScopeCompare/README.zh-CN.md)<br>**气温与用电**　[年均温纪录](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/TemperatureThreshold/README.zh-CN.md) · [用电规模](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ElectricityScale/README.zh-CN.md)<br>**用水**　[爱荷华水账](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/CouncilBluffs/README.zh-CN.md)<br>**园区与修订**　[Meta 园区](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MetaSites/README.zh-CN.md) · [Meta 历史更正](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MetaRevisions/README.zh-CN.md) · [Google 年报版本](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/GoogleRevisions/README.zh-CN.md)<br>[茂纳罗亚二氧化碳预报](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MaunaLoa/README.zh-CN.md)<br>**月份对照**　[逐月气温门槛](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MonthlyThreshold/README.zh-CN.md) · [南极冬季海冰](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/AntarcticSeasons/README.zh-CN.md)<br>**企业排放**　[Meta 资本货物](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MetaCapitalGoods/README.zh-CN.md) · [微软两套排放总量](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MicrosoftTotals/README.zh-CN.md)<br>**新增专题**　[可再生电力与煤电的交点](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/PowerTransitions/README.zh-CN.md) · [电力贸易、化石发电与排放](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/PowerMix/README.zh-CN.md) · [算力的用水、用电与排放](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ComputingFootprint/README.zh-CN.md) · [南极冰量与排冰量](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/IceBalance/README.zh-CN.md) · [火灾、高温与甲烷监测](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/EnvironmentalMonitoring/README.zh-CN.md) · [航空燃料与乙醇掺混](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/TransportFuels/README.zh-CN.md) · [不同情景下的铜与石墨需求](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MineralScenarios/README.zh-CN.md) · [塑料生产与包装回收](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/PlasticsFlow/README.zh-CN.md)<br>**最新专题**　[电网排队、可再生发电与装机目标](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/GridAndRenewables/README.zh-CN.md) · [批发价回落后的欧洲电价、气价与能源账单](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/EnergyPricesAndBills/README.zh-CN.md) · [化石燃料依赖、用煤反弹与能源强度](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/FuelSecurityAndDemand/README.zh-CN.md) · [关键矿产供应、出口管制与循环垃圾回收](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/CriticalMineralsAndWaste/README.zh-CN.md) · [碳预算修订、野火排放、净排与气候灾损](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/CarbonBudgetsAndLosses/README.zh-CN.md) · [欧洲环境税基、绿色产业与气候融资](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/GreenTaxAndFinance/README.zh-CN.md) |
| [自然史](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/README.zh-CN.md) · **7** | 日本暖区 11 站的观测显示，冬温每高 1°C，七天内盛花的估计概率低 **20.62 个百分点**。三项樱花研究共用部分观测。<br>萨摩亚一只狐蝠从 1856 年采集到 2009 年正式命名，相隔约 153 年。另有斯里兰卡灌木蛙和澳大利亚豚足袋狸的记录。 | [实测日温与花期](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/studies/CherryDailyWeather/README.zh-CN.md) · [从始花到盛花](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/studies/CherryFullBloom/README.zh-CN.md) · [暖冬与始花](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/studies/CherryFirstBloom/README.zh-CN.md) · [标本与命名](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/studies/SpecimenDates/README.zh-CN.md)<br>**新增专题**　[遗产地面积与原生林损失](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/studies/LandAndForests/README.zh-CN.md)<br>**最新专题**　[全球森林普查、欧洲采伐与生物多样性保护](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/studies/ForestsAndBiodiversity/README.zh-CN.md) · [水资源压力、水质、生态干旱与土壤侵蚀](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/studies/WaterDroughtAndSoils/README.zh-CN.md) |

#### AI 评测、工作与交通

| 学科 | 代表性发现 | 研究专题 |
| --- | --- | --- |
| [AI 评测](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/README.zh-CN.md) · **31** | MMMLU 的 14 份语言文件共 196,588 行，**244 行**的标注答案与另一选项文字完全相同。仅凭重复无法推断分数变化。 | [ARC-AGI-3 的半价检验](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ArcHalfCost/README.zh-CN.md) · [六个游戏能解释多少提分？](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ArcHoldout/README.zh-CN.md) · [ARC 的两个评测集](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ArcEnvironmentGains/README.zh-CN.md) · [跨组任务配对](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TaskPairing/README.zh-CN.md) · [平均曲线遗漏的信息](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TeamScalingCounts/README.zh-CN.md) · [百智能体的 14 项任务](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TeamScaling/README.zh-CN.md) · [三次物理答题机会](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/PhysicsTrialMix/README.zh-CN.md) · [一次对四次](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/OneAgainstFour/README.zh-CN.md) · [METR 任务家族](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/LongTaskFamilies/README.zh-CN.md) · [小型开放模型一年追赶率](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/OneYearCatchUp/README.zh-CN.md) · [榜首三次失手时的开放模型表现](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/RepeatSolves/README.zh-CN.md) · [经济学选稿增益集中度](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/FrontierEconSelection/README.zh-CN.md) · [FantasticML 跨领域选模](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/FantasticMLHoldout/README.zh-CN.md) · [AI 经营结算日与配对检验](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/VendingSettlement/README.zh-CN.md) · [ARC 第三代同档适配器比较](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/AdapterPairs/README.zh-CN.md) · [ForecastBench 冻结名单与团队差异](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ForecastRoster/README.zh-CN.md) · [HLE 修订版的表 2 与正文提分对照](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/HLEAttribution/README.zh-CN.md) · [MMMLU 选项](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ChoiceAudit/README.zh-CN.md) · [版本差异](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/MovingInputs/README.zh-CN.md) · [音轨截断](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/At32MiB/README.zh-CN.md) · [Office 文件](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/Byte07/README.zh-CN.md)<br>**METR**　[翻倍速度](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/HorizonPace/README.zh-CN.md) · [实测时长](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ClockCoverage/README.zh-CN.md) · [长任务预测](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/LongHoldout/README.zh-CN.md) · [首次通过](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/NewGround/README.zh-CN.md) · [跨批次覆盖](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TaskRetention/README.zh-CN.md) · [换系统还是重试](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/OnePair/README.zh-CN.md)<br>**新增专题**　[智能体的任务、工具与重复运行](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/AgentComparisons/README.zh-CN.md) · [翻译、词元与未作答问题](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/LanguageBenchmarks/README.zh-CN.md) · [AI 如何回答新闻问题](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/NewsAssessments/README.zh-CN.md)<br>**最新专题**　[AI 专业任务中的专家复核瓶颈](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ReviewBottlenecks/README.zh-CN.md) |
| [AI 与工作](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/README.zh-CN.md) · **12** | 2026 年 6 月，信息检索在 Claude.ai 公布的 120 个地区中有 **119 个**排第一，含并列。全球表中该任务占 **5.82%**。 | [各地检索任务](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/SearchWave/README.zh-CN.md) · [职业排名](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/SameData/README.zh-CN.md) · [任务占比](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/OneTask/README.zh-CN.md) · [职业标签](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/TaskLabels/README.zh-CN.md) · [持续覆盖](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/Coverage/README.zh-CN.md)<br>**任务构成**　[三款 AI 产品](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/ProductMix/README.zh-CN.md)<br>**新增专题**　[AI、招聘与裁员](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/EmploymentSignals/README.zh-CN.md) · [编程、办公与客服试验](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/WorkplaceTrials/README.zh-CN.md) · [多款 AI 助手的用户重合](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/AssistantReach/README.zh-CN.md) · [模型下载与产学合作](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/OpenModels/README.zh-CN.md)<br>**最新专题**　[欧洲企业与居民的 AI 普及断层](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/EnterpriseAIAdoption/README.zh-CN.md) · [AI 时代的文创就业与技术人才短缺](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/CreativeAndTechLabor/README.zh-CN.md) |
| [交通与道路安全](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/README.zh-CN.md) · **8** | 从 Waymo 六个市场中逐一去掉一个，合并其余五地。在固定人类驾驶基准下，伤人碰撞涉事率比值的单侧 95% 上限最高为 **0.282**。 | [六组比较](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/studies/WaymoSix/README.zh-CN.md) · [运行输出](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/studies/WaymoSix/reported-output.txt)<br>**新增专题**　[港口边界、排名与过境货运](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/studies/PortRankings/README.zh-CN.md) · [无人驾驶里程与高铁建设](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/studies/RoadAndRail/README.zh-CN.md) · [航空客运、成本与油耗](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/studies/AirTraffic/README.zh-CN.md) · [寄入欧盟的邮件件数与重量](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/studies/PostalTraffic/README.zh-CN.md)<br>**最新专题**　[乘用车与公交电动化、出行负担与道路安全](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/studies/RoadAndFleetElectrification/README.zh-CN.md) · [欧洲铁路客运复苏、货运下滑、电气化与事故安全](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/studies/RailNetworksAndSafety/README.zh-CN.md) · [绿色航运、海运港口、内河货运、卡车与航空客货运](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/studies/ShippingTruckingAndAviation/README.zh-CN.md) |

#### 物理、航天与天文

| 学科 | 代表性发现 | 研究专题 |
| --- | --- | --- |
| [物理学](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/README.zh-CN.md) · **22** | 在同一原始尺度下，Willow 量子回声的两套指定模拟若对照同一非零目标，至少一套在 50 条电路上的整体相对误差超过三分之一。换用其他设置，结论可能改变。 | [微镜读出延迟](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/MirrorReadoutDelay/README.zh-CN.md) · [自旋读出](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/SpinReadout/README.zh-CN.md) · [视界面积](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/HorizonAreaDependence/README.zh-CN.md) · [中微子相位](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/NeutrinoCancellation/README.zh-CN.md) · [有限光子下的反演](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/QuantumXASInference/README.zh-CN.md) · [光谱能辨别什么](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/XASIdentifiability/README.zh-CN.md) · [CoAIMS-XAS v2](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/CoAIMSXAS/README.zh-CN.md) · [近轨道平面的自旋偏向](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/NearPlaneSpins/README.zh-CN.md) · [两颗黑洞的自旋方向](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/BlackHoleSpinSigns/README.zh-CN.md) · [Gaia DR4 短周期双星](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/GaiaDR4ShortPeriodCompacts/README.zh-CN.md) · [八次引力波事件的双初报](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/PairedSkyAlerts/README.zh-CN.md) · [引力波警报的四平方度](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/AlertSkyCoverage/README.zh-CN.md) · [层状量子材料的光谱可辨识性](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/NonHermitianUnfolding/README.zh-CN.md) · [钠碘反冲谱转移，条件估计待复现](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/RecoilTransfer/README.zh-CN.md) · [W 质量差的条件界，待复现](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/WMassMixture/README.zh-CN.md) · [量子回声](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/QuantumEchoes/README.zh-CN.md) · [证明](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/QuantumEchoes/proof.md)<br>[324 段宇称驻留时间](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/ParityDwell/README.zh-CN.md) · [中微子质量排序](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/NeutrinoPhase/README.zh-CN.md) · [255 对引力波距离](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/WaveformDistances/README.zh-CN.md) · [镧钪氢电阻曲线](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/HydrideOffsets/README.zh-CN.md) · [DESI 宇宙膨胀速度](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/ExpansionSpeed/README.zh-CN.md) · [碘化钠年调制](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/AnnualModulation/README.zh-CN.md) |
| [天文学](https://github.com/ArtificialZeng/FlybyClocks/blob/main/README.zh-CN.md) · **56** | 半径查表值与旧公式质量的相对误差在 10% 内的有 **50/50**。对照同一批行星的后续论文数值，只剩 **5/50**。 | [铅能揭示古星 DESI 1917 的钡来源吗？](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/DESI1917Lead/README.zh-CN.md) · [用 23 条实测光谱检验隐藏恒星的假说](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/CompanionSpectra/README.zh-CN.md) · [校准漂移会掩盖 UCAC2 9255556 的伴光吗？](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/CompanionDrift/README.zh-CN.md) · [UCAC2 9255556 的隐藏恒星检验](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/CompanionClosure/README.zh-CN.md) · [AT 2026anfn 的 A 像变暗了吗？](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ImageAFading/README.zh-CN.md) · [地球自转最快的月份](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RotationRecords/README.zh-CN.md) · [ELQUI13 的六夜观测](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Elqui13SixNights/README.zh-CN.md) · [木星特洛伊候选体](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Elqui13Libration/README.zh-CN.md) · [宿主红移检验](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstHostRedshift/README.zh-CN.md) · [双像联合解](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstLensJoint/README.zh-CN.md) · [钱德拉计数判据](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ChandraCountBounds/README.zh-CN.md) · [伽马暴透镜检验](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstLensGeometry/README.zh-CN.md) · [四颗鲁宾天体的轨道](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RubinApsides/README.zh-CN.md) · [太阳逃逸边界](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/FireballEscape/README.zh-CN.md) · [双分支轨道](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ApsidalBranches/README.zh-CN.md) · [四个新增天体](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ApsidalPrediction/README.zh-CN.md) · [火球视线](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/FireballPointing/README.zh-CN.md) · [星系年龄的共同标定误差](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/GalaxyAgeCalibration/README.zh-CN.md) · [类星体偶极](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/QuasarDipoleDirections/README.zh-CN.md) · [韦布星系年龄](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/GalaxyAgeCeilings/README.zh-CN.md) · [宿主权重与哈勃常数](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/HostWeightLimits/README.zh-CN.md) · [2024 YR4 标定](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/YR4CommonBias/README.zh-CN.md) · [DESI 联合区域](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/DESIJointRegion/README.zh-CN.md) · [K2-18 b 初步结果](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/K218bSpectralShape/README.zh-CN.md) · [AMORE6-B 的碳来源](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/AMORE6Carbon/README.zh-CN.md) · [AMORE6-B 的原初氦检验](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/AMORE6Helium/README.zh-CN.md) · [火流星的负能量读数与卫星位置](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/glm/README.md) · [小行星飞掠与公报时间](https://github.com/ArtificialZeng/FlybyClocks/blob/main/README.zh-CN.md#flybys) · [海底微球每克锶质量约束](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/StrontiumMassBudget/README.zh-CN.md) · [海底微球双同位素检验](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/SpheruleStrontium/README.zh-CN.md) · [三类 DESI 天体的注入检验](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RedshiftShells/README.zh-CN.md) · [十二次凌星的几何盲区](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ExomoonWindows/README.zh-CN.md) · [DESI 速度注入检验](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RedshiftRecovery/README.zh-CN.md) · [系外卫星公式更正](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ExomoonGeometry/README.zh-CN.md) · [GJ 725A 射电观测盲区](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/GJ725Timing/README.zh-CN.md) · [盖亚预报名单与 DR4](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/GaiaAlertForecast/README.zh-CN.md) · [宇宙膨胀速度的双向界限](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ExpansionSpeedBounds/README.zh-CN.md) · [宽双星逃逸边界检验](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BinaryEscape/README.zh-CN.md) · [快速射电暴的观测窗口](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstClock/README.zh-CN.md) · [3I/ATLAS 双氘水比例的条件预测](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/InterstellarWater/README.zh-CN.md) · [TRAPPIST-1 b 单通道敏感性，待复现](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/TrappistChannel/README.zh-CN.md) · [Hebe 氢线贡献的薄盘模型上界，待复现](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/HebeDisk/README.zh-CN.md) · [超新星标定差，待复现](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/SupernovaCalibration/README.zh-CN.md) · [系外行星质量](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/PlanetReplay/README.zh-CN.md) · [3I/ATLAS 彗核反冲与半径](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/AtlasRecoil/README.zh-CN.md) · [TRAPPIST-1 参照光谱模拟](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/TrappistReference/README.zh-CN.md) · [地球自转预测](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/EarthRotation/README.zh-CN.md) · [LHS 1140 b 氦风测速](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/HeliumVelocity/README.zh-CN.md)<br>**日月天象**　[日全食路径](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Totality/README.zh-CN.md) · [日出地理](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Sunrise/README.zh-CN.md) · [月亮与住址](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Moon/README.zh-CN.md) · [月全食与地平线](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/FourHorizons/README.zh-CN.md)<br>**新增专题**　[地球自转与日长](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RotationAndTime/README.zh-CN.md) · [质量估计的证据边界](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/MassEvidence/README.zh-CN.md) · [盖亚候选天体的后续观测](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/StellarFollowup/README.zh-CN.md) · [超新星样本与哈勃分歧](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/SupernovaSelection/README.zh-CN.md) |
| [卫星与再入](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/README.zh-CN.md) · **7** | 固定 53 个日期，以后期快照的 136 条载荷记录为参照，同日快照按编号和日期匹配 **4 条**，七天后匹配 **134 条**。快照时刻不一。 | [穿越 400 公里](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/README.zh-CN.md) · [再入目录](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/ReturnLedger/README.zh-CN.md)<br>[PDF](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/report.zh-CN.pdf) · [606 条记录](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/results/crossings.csv)<br>**目录日期**　[再入时间窗](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/ReentryWindows/README.zh-CN.md) · [逐日衰减月历](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/DecayCalendar/README.zh-CN.md) · [历年载荷记录](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/PayloadHistory/README.zh-CN.md) · [空间站双目录](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/StationDates/README.zh-CN.md)<br>**新增专题**　[载荷处置、活跃质量与数量](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/OrbitalIndicators/README.zh-CN.md) |

#### 公共卫生、人道援助、发展融资、科研诚信与专利

| 学科 | 代表性发现 | 研究专题 |
| --- | --- | --- |
| [公共卫生](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/README.zh-CN.md) · **10** | 接种覆盖率的逐国下界与疟疾死亡人口分解，区分全球汇总量和个体经历。 | [疟疾死亡估计与马达加斯加反例](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/MalariaPopulation/README.zh-CN.md) · [首剂接种差距](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/FirstDoseGap/README.zh-CN.md)<br>**新增专题**　[基本卫生设施缺口的地区变化](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/SanitationCoverage/README.zh-CN.md) · [消费品召回与安全警报的统计](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/ProductSafety/README.zh-CN.md)<br>**最新专题**　[疟疾、结核、艾滋病、儿童免疫与抗菌药审计](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/InfectiousDiseaseAudits/README.zh-CN.md) · [孕产妇死亡、儿童生存、发育迟缓与超重](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/MaternalAndChildHealth/README.zh-CN.md) · [肥胖、糖尿病、控烟、饮酒、贫血与运动不足](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/ChronicDiseaseAndRisk/README.zh-CN.md) · [预期寿命、健康寿命、癌症、自杀与痴呆死因编码](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/MortalityAndLongevity/README.zh-CN.md) · [空气污染、噪声暴露、安全饮水与污水处理](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/EnvironmentAndHealth/README.zh-CN.md) · [医疗支出、自付负担、医院床位、检查与医护人力](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/HealthSystemsAndStaff/README.zh-CN.md) |
| [人道援助](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/README.zh-CN.md) · **10** | 16 份 2027 年计划中，总需求人数最多的四份计划合计覆盖教育需求的目标为 **19.53%**，其余十二份为 **55.83%**。 | [教育援助目标](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/EducationGap/README.zh-CN.md)<br>**粮食援助**　[八国粮援发放](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/AidVolume/README.zh-CN.md) · [紧急援助目标](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/AidFloor/README.zh-CN.md) · [现金与粮援](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/FoodCash/README.zh-CN.md) · [苏丹的 107%](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/ScopeCheck/README.zh-CN.md) · [苏丹的 67% 与 12%](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/SudanForecast/README.zh-CN.md)<br>**新增专题**　[食品援助与学校供餐](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/FoodDelivery/README.zh-CN.md) · [单个国家与全球境内流离失所排序](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/Displacement/README.zh-CN.md) · [人道资金、援助目标与服务交付](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/AidPlans/README.zh-CN.md)<br>**最新专题**　[全球流离失所结构变化与军费格局重排](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/DisplacementAndSecurity/README.zh-CN.md) |
| [科研诚信](https://github.com/ArtificialZeng/Research-Integrity-Observatory/blob/main/README.zh-CN.md) · **3** | 次年才出现在所查导出表的 327 对论文和撤稿通知中，**321 份**通知已在前一年年底前被 Europe PMC 收录。 | [通知与引用](https://github.com/ArtificialZeng/Research-Integrity-Observatory/blob/main/studies/RetractionGap/README.zh-CN.md)<br>**新增专题**　[会议论文中的问题引文](https://github.com/ArtificialZeng/Research-Integrity-Observatory/blob/main/studies/ReferenceAudits/README.zh-CN.md) · [论文产出的地域和学科构成](https://github.com/ArtificialZeng/Research-Integrity-Observatory/blob/main/studies/PublicationShares/README.zh-CN.md) |
| [专利与创新](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/README.zh-CN.md) · **6** | 世界知识产权组织 2020 至 2022 年的两份前十榜单有五家申请人重合。按使用 PCT 的海外专利家族数，华为第一。按全部海外家族数，三星电子第一。 | [两份专利榜单](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/studies/ForeignFamilies/README.zh-CN.md) · [CSV](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/studies/ForeignFamilies/data.csv)<br>**新增专题**　[专利公开量的申请人构成](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/studies/ApplicantCounts/README.zh-CN.md) · [跨境申请与国家阶段进入](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/studies/InternationalRoutes/README.zh-CN.md) · [欧洲有效专利统计修订](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/studies/OfficeRevisions/README.zh-CN.md) · [商标、绿色专利与企业研发](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/studies/InnovationTrends/README.zh-CN.md)<br>**最新专题**　[欧洲研发强度、科研人力与专利版图](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/studies/EuropeanRDAndPatents/README.zh-CN.md) |
| [发展融资](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/README.zh-CN.md) · **8** | 固定土耳其一国的长期外债净转移后，120 个经济体的 2025 年合计在两种基准下均改变正负号。待独立复核。 | [印度与全球极贫预测修订](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/studies/PovertyRevisions/README.zh-CN.md) · [2025 年外债转向](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/studies/DebtTurnaround/README.zh-CN.md)<br>**新增专题**　[调查年份与贫困估计](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/studies/PovertyEvidence/README.zh-CN.md) · [退休收入与相对贫困](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/studies/RetirementIncome/README.zh-CN.md)<br>**最新专题**　[主权债务、付息挤压、福利刚性与防务开支](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/studies/SovereignDebtAndBudgets/README.zh-CN.md) · [全球侨汇、欧洲汇款走廊与对外援助收缩](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/studies/RemittancesAndAid/README.zh-CN.md) · [央行利率分化、偿债率、信贷缺口与影子银行](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/studies/GlobalCreditAndRates/README.zh-CN.md) · [衍生品杠杆、离岸流动性与全球住宅及商业地产风险](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/studies/DerivativesAndPropertyRisk/README.zh-CN.md) |

#### 贸易、教育、食品与社会

| 学科 | 一项发现 | 浏览专题 |
| --- | --- | --- |
| [贸易与工业](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/README.zh-CN.md) · **11** | 联合国两版统计附件给出的全球中高技术制造业占比，从 2000 到 2020 年分别下降 1.2 和上升 0.7 个百分点。 | [材料消费的地区变化与统计修订](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/MaterialUse/README.zh-CN.md) · [数字交付服务与贸易差额](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/DigitalTrade/README.zh-CN.md) · [电脑进口与 AI 相关商品出口](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/HardwareTrade/README.zh-CN.md) · [工业机器人的安装地点与品牌](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/IndustrialRobots/README.zh-CN.md) · [钢铁产能、产量与贸易](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/SteelCapacity/README.zh-CN.md) · [全球制造业技术构成的两版估计](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/ManufacturingMix/README.zh-CN.md) · [黄金首饰与旅游住宿](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/ConsumerMarkets/README.zh-CN.md)<br>**最新专题**　[关税冲击、经常账户、大宗商品、汇率与服务贸易](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/GlobalTradeAndTariffs/README.zh-CN.md) · [通胀反弹、真实人均增长、生产率、储蓄与购买力收敛](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/MacroGrowthAndInflation/README.zh-CN.md) · [制造业分化、汽车裁员、建筑周期、服务业、破产与企业规模](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/IndustryConstructionAndFirms/README.zh-CN.md) · [零售实量、跨境电商、企业网售与欧洲旅游住宿](https://github.com/ArtificialZeng/Economy-Observatory/blob/main/studies/RetailEcommerceAndTourism/README.zh-CN.md) |
| [教育与就业](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/README.zh-CN.md) · **11** | 不含毕业实习类别，2024/25 至 2025/26 学年美国国际在校生减少 73,135 人。除印度和中国外，其他生源地合计净减 65 人。 | [课堂、师资与停课](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/studies/SchoolAccess/README.zh-CN.md) · [童工与教育](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/studies/ChildWork/README.zh-CN.md) · [美国国际学生人数](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/studies/StudentFlows/README.zh-CN.md) · [博士毕业去向与预期薪酬](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/studies/GraduateCareers/README.zh-CN.md) · [工资分布与收入差异](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/studies/Earnings/README.zh-CN.md) · [高等教育各学段的支出](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/studies/UniversitySpending/README.zh-CN.md)<br>**最新专题**　[辍学、PISA 下滑、学前教育、外语、师资老龄化与教育支出](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/studies/SchoolingAndTeachers/README.zh-CN.md) · [高等教育、STEM 人才、国际留学生与成人再培训](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/studies/HigherEdAndTraining/README.zh-CN.md) · [最低工资、税楔、薪酬差距、实际时薪与工时制度](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/studies/WagesAndWorkingTime/README.zh-CN.md) · [女性劳动参与、兼职分化、托育制度与照护退出](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/studies/GenderCareAndLaborSupply/README.zh-CN.md) · [失业格局、空缺率、银发就业、灵活用工与职业安全](https://github.com/ArtificialZeng/Education-Work-Observatory/blob/main/studies/EmploymentDynamicsAndSafety/README.zh-CN.md) |
| [渔业与食物系统](https://github.com/ArtificialZeng/Food-Systems-Observatory/blob/main/README.zh-CN.md) · **5** | 两版统计中，养殖首次超过捕捞的年份由 2022 年改为 2021 年，新版只领先约 4.85 万吨。 | [养殖产量何时超过捕捞？](https://github.com/ArtificialZeng/Food-Systems-Observatory/blob/main/studies/AquacultureCrossover/README.zh-CN.md) · [哪些渔业记录会改变全球排序？](https://github.com/ArtificialZeng/Food-Systems-Observatory/blob/main/studies/FisheryRevisions/README.zh-CN.md) · [食物供应、浪费与价格](https://github.com/ArtificialZeng/Food-Systems-Observatory/blob/main/studies/FoodAccess/README.zh-CN.md)<br>**最新专题**　[全球饥饿修订、欧洲粮食收成与海洋捕捞](https://github.com/ArtificialZeng/Food-Systems-Observatory/blob/main/studies/CropsHungerAndFisheries/README.zh-CN.md) · [农药、有机农田、农场收入、氮排放与食物浪费](https://github.com/ArtificialZeng/Food-Systems-Observatory/blob/main/studies/FarmingChemicalsAndWaste/README.zh-CN.md) |
| [社会与数字普及](https://github.com/ArtificialZeng/Society-Observatory/blob/main/README.zh-CN.md) · **8** | TikTok 欧盟平台标记的视频数由 2,233 万增至 9,646 万，增量相当于全部带 AI 标记视频净增量的 94.39%。 | [平台申诉与 AI 标记](https://github.com/ArtificialZeng/Society-Observatory/blob/main/studies/PlatformDecisions/README.zh-CN.md) · [5G 覆盖、宽带速率与上网调查](https://github.com/ArtificialZeng/Society-Observatory/blob/main/studies/Connectivity/README.zh-CN.md) · [核实进度与遇害记录修订](https://github.com/ArtificialZeng/Society-Observatory/blob/main/studies/RightsReporting/README.zh-CN.md) · [足球转会费与奥运参赛人次](https://github.com/ArtificialZeng/Society-Observatory/blob/main/studies/SportParticipation/README.zh-CN.md)<br>**最新专题**　[数字技能、宽带覆盖、云计算、电子政务、网银、隐私与网络安全](https://github.com/ArtificialZeng/Society-Observatory/blob/main/studies/DigitalAccessAndGovernance/README.zh-CN.md) · [欧洲房价、权属、批建、住房错配、水电欠费与公房支出](https://github.com/ArtificialZeng/Society-Observatory/blob/main/studies/EuropeanHousingPressures/README.zh-CN.md) · [再分配、物质剥夺、贫困深度、幸福感、信任、政治代表与体育就业](https://github.com/ArtificialZeng/Society-Observatory/blob/main/studies/PovertyInequalityAndTrust/README.zh-CN.md) · [监狱爆仓、暴力与诈骗统计、司法独立、法院预算与反腐](https://github.com/ArtificialZeng/Society-Observatory/blob/main/studies/JusticeSecurityAndRuleOfLaw/README.zh-CN.md) |

### 按学科浏览

各项目的手稿状态、验证范围和复现条件见相应仓库。

#### AI 系统与行为

| 方向 | 项目 | 研究内容 |
| --- | --- | --- |
| 世界模型 | [JEPA-Foundations](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/README.zh-CN.md) | 10 篇理论手稿，涵盖可辨识性、观测范围与决策信息。 |
| 权重更新 | [bootstrap-rsi](https://github.com/ArtificialZeng/bootstrap-rsi) | 检验稠密模型和混合专家模型中免训练权重改写的局限。 |
| 基础设施 | [AI-Infra](https://github.com/ArtificialZeng/AI-Infra) | GPU、TPU 和 NPU 跨平台优化。 |
| 逻辑综合 | [LoopForge](https://github.com/ArtificialZeng/LoopForge) · [最小性证明](https://github.com/ArtificialZeng/LoopForge/blob/main/forge6/PROOF.md) | 三类固定编码电路的最小改写规则库分别需要 222、214、194 条规则。在 36 个设计中，24 个的查找表数量减少，8 个的逻辑深度增加。[逐项数据](https://github.com/ArtificialZeng/LoopForge/blob/main/forge6/results/measurements.csv) |
| 单样本识别 | [InkMatch](https://github.com/ArtificialZeng/InkMatch/blob/main/README.zh-CN.md) | 每类只给一个范字，Pocket 在 [1,880 道新留出题](https://github.com/ArtificialZeng/InkMatch/blob/main/evidence/pocket/fresh.csv)中答对 1,660 道。8 字节仅计 16 个评分系数，程序和范字另计。 |
| 模型行为 | [ai-can-feel](https://github.com/ArtificialZeng/ai-can-feel) | 人工智能与感知研究。 |

#### 数学、物理与计算

| 方向 | 项目 | 研究内容 |
| --- | --- | --- |
| 数学 | [AI Has Taste](https://github.com/ArtificialZeng/AI-Has-Taste) | 仓库收录 **461 篇手稿**，包含证明、反例、部分结果与猜想。[另列 7 个专题，共 33 条记录](https://github.com/ArtificialZeng/ArtificialZeng/blob/main/research/README.zh-CN.md#field-ai-has-taste)。 |
| 自主选题 | [The-Next-Riemann](https://github.com/ArtificialZeng/The-Next-Riemann) | 研究 AI 提出的问题及其评价方法。Lean 形式化涵盖[扩展 Frege 系统的完备性](https://github.com/ArtificialZeng/The-Next-Riemann/pull/69)、[公式编码](https://github.com/ArtificialZeng/The-Next-Riemann/pull/70)、[机器组合](https://github.com/ArtificialZeng/The-Next-Riemann/pull/71)和 [Hilbert 证明检查的部分步骤](https://github.com/ArtificialZeng/The-Next-Riemann/pull/72)。扩展 Frege 证明长度的下界问题仍未解决。 |
| 形式化验证 | [4D-topological-Poincare-lean](https://github.com/ArtificialZeng/4D-topological-Poincare-lean) | 用 Lean 4 形式化 Freedman 的四维拓扑庞加莱定理。 |
| 证明审查 | [Riemann-hypothesis-Auditing](https://github.com/ArtificialZeng/Riemann-hypothesis-Auditing) | 检查围绕黎曼猜想提出的证明思路。 |
| 物理 | [PROMETHEUS](https://github.com/ArtificialZeng/PROMETHEUS) | **96 项研究**，保留 **99 份 PDF**，包括三份历史版本。 |
| 理论计算机科学 | [Theoretical-Computer-Science](https://github.com/ArtificialZeng/Theoretical-Computer-Science) | 理论计算机科学研究。 |
| 运筹学 | [Operations-Research](https://github.com/ArtificialZeng/Operations-Research) | 优化与运筹学研究。 |

#### 生命、物质与地球科学

| 方向 | 项目 | 研究内容 |
| --- | --- | --- |
| 生物学 | [AI-Biology-Lab](https://github.com/ArtificialZeng/AI-Biology-Lab) | 计算与数学生物学研究档案。 [单拷贝表述更正](https://github.com/ArtificialZeng/AI-Biology-Lab/blob/main/projects/assembly-count-note/README.zh-CN.md) |
| 化学 | [AI4Chemistry](https://github.com/ArtificialZeng/AI4Chemistry) | AI 辅助化学研究。 |
| 地震 | [QuakeRevisions](https://github.com/ArtificialZeng/QuakeRevisions) | 追踪震后七天内 USGS PAGER 损失估计的修订。 |
| 天文学 | [FlybyClocks](https://github.com/ArtificialZeng/FlybyClocks) | 近地飞掠、火流星、星际彗星、系外行星与日月天象几何。 |

#### 历史资料

| 方向 | 项目 | 研究内容 |
| --- | --- | --- |
| 历史解读 | [History Unlocked AI](https://github.com/ArtificialZeng/history-unlocked-ai) | 历史文献与可复核的研究记录。 |
| 甲骨文 | [ai-deciphers-oracle-bone](https://github.com/ArtificialZeng/ai-deciphers-oracle-bone) | 甲骨文字形与考释研究。 |

#### 研究手稿项目

| 方向 | 项目 | 研究内容 |
| --- | --- | --- |
| 方法 | [Nature-Methods-submission](https://github.com/ArtificialZeng/Nature-Methods-submission) | 计算分析方法手稿。 |
| 能源 | [Nature-Energy-submission](https://github.com/ArtificialZeng/Nature-Energy-submission) | 能源研究手稿项目。 |
| 水科学 | [Nature-Water-submission](https://github.com/ArtificialZeng/Nature-Water-submission) | 水科学研究手稿项目。 |

## 📄 三维重建

[Blender 三维重建作品集](https://github.com/ArtificialZeng/Blender-3D-Reconstructions) 收录可编辑的场景文件和建模过程说明。

## 📄 媒体报道
[腾讯新闻 · 中文报道 AI找出数学反例推翻论文，作者确认！453篇手稿，AI开始自己出题了](https://news.qq.com/rain/a/20260929A05IPE00?id=20260929A05IPE00&path=a&app=news&suid=&redirect_pc=1) · [KuCoin · English coverage](https://www.kucoin.com/news/flash/ai-system-produces-453-math-research-manuscripts-including-6-ai-proposed-conjectures?lang=en_US) 

[新智元 - 源码公开，AI破解冷战档案！220个符号零修改，多项历史密码成果](https://news.qq.com/rain/a/20261013A0D0B900)

[36kr - Open source code, AI cracks Cold War archives, zero modifications to 220 symbols, multiple achievements in historical cryptography.](https://eu.36kr.com/en/p/4025071599341700)
 
 [Lexical - Could This ONE Line Break Claude’s Riemann Hypothesis Proof? - YouTube 06:03](https://www.youtube.com/watch?v=tuFLvWqGaKo)




> 数学与物理项目中的手稿、猜想和部分结果，其验证范围与状态以各仓库说明为准。

## 📄 论文与代表作

[**查看完整论文列表 → Google Scholar**](https://scholar.google.com/citations?user=uukwLqsAAAAJ&hl=zh-CN)

| 会议 | 代表论文 | 研究主题 |
| --- | --- | --- |
| **CoRL** | [Water-Filling Allocation and Phase Transitions in Action-Conditioned Multimodal Information Bottlenecks](https://openreview.net/forum?id=334wtBsPIG#discussion) | 机器人操作。 |
| **ICML** | [Multi-Layer GRPO: Enhancing Reasoning and Self-Correction in Large Language Models](https://icml.cc/virtual/2025/50466) | 多层强化学习，提升推理与自我纠错能力。 |
| **EMNLP** | [Differentiable Geometric Alignment for LLM Spatial Reasoning: Training-Time Symbolic Constraints, Solver-Free Inference](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=uukwLqsAAAAJ&citation_for_view=uukwLqsAAAAJ:bEWYMUwI8FkC) | 训练时引入符号约束，推理时无需求解器。 |
| **NeurIPS (NIPS)** | [Reducing Credit Assignment Variance via Counterfactual Reasoning Paths](https://neurips.cc/virtual/2026/loc/sydney/poster/150771) | 通过反事实推理路径改善信用分配。 |



---

## 👋 关于我

我是 **Shawn（曾小健 / ArtificialZeng）**，专注于大模型实践、推理与强化学习，以及 AI4Science。这里汇集我的研究项目、论文与开源工作。

**技术分享** · [CSDN](https://blog.csdn.net/sinat_37574187) · [CSDN · 强化学习](https://blog.csdn.net/weixin_39756314)  
**WeChat** · `ArtificialZeng`

## 🛠️ 原创项目与源码解析

| 项目 | 内容 |
| --- | --- |
| [Baichuan-Chat-Tuning](https://github.com/ArtificialZeng/Baichuan-Chat-Tuning) | 百川模型微调：LoRA / QLoRA。 |
| [Baichuan-Qwen-Llama-tuning-Explained](https://github.com/ArtificialZeng/Baichuan-Qwen-Llama-tuning-Explained) | 大模型微调源码解析。 |
| [llama3_explained](https://github.com/ArtificialZeng/llama3_explained) | Llama 3 逐行源码解析。 |
| [Baichuan2-Explained](https://github.com/ArtificialZeng/Baichuan2-Explained) | 百川 2 源码解析。 |
| [Qwen-Explained](https://github.com/ArtificialZeng/Qwen-Explained) | Qwen 源码解析。 |
| [LLaMA-Factory-Explained](https://github.com/ArtificialZeng/LLaMA-Factory-Explained) | LLaMA Factory 微调框架解析。 |
| [ChatGLM2-6B-Explained](https://github.com/ArtificialZeng/ChatGLM2-6B-Explained) | ChatGLM2 源码解析。 |
| [ChatGLM-Efficient-Tuning-Explained](https://github.com/ArtificialZeng/ChatGLM-Efficient-Tuning-Explained) | ChatGLM 高效微调源码解析。 |

## 🤝 开源贡献



![](https://github-readme-stats.vercel.app/api?username=ArtificialZeng&show_icons=true&theme=transparent)

发起项目主要有大模型训练，和大模型代码解析(逐行)两块。还有一些重大项目的微小贡献。  
[Baichuan微调训练](https://github.com/ArtificialZeng/Baichuan-Chat-Tuning)       *** [百川微调训练源码解析](https://github.com/ArtificialZeng/Baichuan-Qwen-Llama-tuning-Explained)  
[ChatGLM2-6B-Explained](https://github.com/ArtificialZeng/ChatGLM2-6B-Explained) ***  [ChatGLM-Efficient-Tuning-Explained](https://github.com/ArtificialZeng/ChatGLM-Efficient-Tuning-Explained)  
## 我贡献的项目：
| Company | Project | Stars | Description |      Version     |
|:--:|---|---|---|---|
| <h3 align="center">具身机器人</h3> |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/Xlerobot_logo.png" width="120" height="100"> | [XLeRobot](https://github.com/Vector-Wangel/XLeRobot) | ![GitHub Repo stars](https://img.shields.io/github/stars/Vector-Wangel/XLeRobot?style=social) | 基于Stanford ALOHA的超低成本双臂轮式具身方案 |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/ucberkeley_logo.png" width="120" height="100"> | [Berkeley-Humanoid-Lite](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite) | ![GitHub Repo stars](https://img.shields.io/github/stars/HybridRobotics/Berkeley-Humanoid-Lite?style=social) | 伯克利人形机器人具身方案 |
| <h3 align="center">强化学习</h3> |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/tsinghua_univ_logo.png" width="120" height="40"> | [slime](https://github.com/THUDM/slime) | ![GitHub Repo stars](https://img.shields.io/github/stars/THUDM/slime?style=social) | 清华强化学习Scaling Law框架、结合Megatron和SGlang |
| <h3 align="center">大语言模型</h3>  | 
| ![](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white) | [llama3](https://github.com/meta-llama/llama3) | ![GitHub Repo stars](https://img.shields.io/github/stars/meta-llama/llama3?style=social) | Meta的最强开源模型 |  
| <img src="https://avatars.githubusercontent.com/u/136167093?s=200&v=4" width="100" height="40"> | [Baichuan2](https://github.com/baichuan-inc/Baichuan2) | ![GitHub Repo stars](https://img.shields.io/github/stars/baichuan-inc/Baichuan2?style=social) | 百川智能第二代7-13B（9.6发布） |  
| ![](https://img.shields.io/badge/Alibaba_Cloud-FF6A00?style=for-the-badge&logo=alibabacloud&logoColor=white) | [Qwen](https://github.com/QwenLM/Qwen) | ![GitHub Repo stars](https://img.shields.io/github/stars/QwenLM/Qwen?style=social) | 阿里7B/14B SOTA聊天LLM项目 |
| <img src="https://avatars.githubusercontent.com/u/136167093?s=200&v=4" width="100" height="40"> | [Baichuan-M2-32B](https://github.com/baichuan-inc/Baichuan-M2-32B) | ![GitHub Repo stars](https://img.shields.io/github/stars/baichuan-inc/Baichuan-M2-32B?style=social) | 医疗模型SOTA |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/zhipu_logo.png" width="120" height="50"><img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/tsinghua_univ_logo.png" width="120" height="40"> | [GLM-4](https://github.com/THUDM/GLM-4) | ![GitHub Repo stars](https://img.shields.io/github/stars/THUDM/GLM-4?style=social) | 清华智谱第 4 代基模型/多模态 |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/Tencent_Logo.png" width="120" height="60">| [Hunyuan-MT](https://github.com/Tencent-Hunyuan/Hunyuan-MT) | ![GitHub Repo stars](https://img.shields.io/github/stars/Tencent-Hunyuan/Hunyuan-MT?style=social) | 翻译模型SOTA | 
| <img src="" width="120" height="60">| [llama-models](https://github.com/meta-llama/llama-models/tree/main) | ![GitHub Repo stars](https://img.shields.io/github/stars/meta-llama/llama-models?style=social) | 多种llama系列模型集合 | 
| <h3 align="center">MOE架构</h3>  |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/inspur_logo.png" width="130" height="50"> | [Yuan2.0-M32](https://github.com/IEIT-Yuan/Yuan2.0-M32) | ![GitHub Repo stars](https://img.shields.io/github/stars/IEIT-Yuan/Yuan2.0-M32?style=social) | 总参数40B激活参数3.7B，同等激活参数最强MOE架构 |
| <h3 align="center">大语音模型</h3>  |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/zhipu_logo.png" width="120" height="50"><img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/tsinghua_univ_logo.png" width="120" height="40"> | [GLM-4-Voice](https://github.com/THUDM/GLM-4-Voice) | ![GitHub Repo stars](https://img.shields.io/github/stars/THUDM/GLM-4-Voice?style=social) | 智谱开源的大语音模型 |  
|  | [ChatTTS](https://github.com/2noise/ChatTTS) | ![GitHub Repo stars](https://img.shields.io/github/stars/2noise/ChatTTS?style=social) | 语音ChatGPT |  
|  | [CosyVoice](https://github.com/FunAudioLLM/CosyVoice) | ![GitHub Repo stars](https://img.shields.io/github/stars/FunAudioLLM/CosyVoice?style=social) | 语音TTS、声音克隆 | 
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/funasr_damo.jpg" width="120" height="50"> | [FunASR](https://github.com/modelscope/FunASR) | ![GitHub Repo stars](https://img.shields.io/github/stars/modelscope/FunASR?style=social) | 语音识别ASR、语音活动识别 | 
| <h3 align="center">多模态大模型</h3>  |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/shanghai_ai_logo.png" width="130" height="50"> | [InternVL](https://github.com/OpenGVLab/InternVL) | ![GitHub Repo stars](https://img.shields.io/github/stars/OpenGVLab/InternVL?style=social) | 世界最强开源多模态大模型 |  
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/model_best_logo.jpeg" width="140" height="50"> | [MiniCPM-V](https://github.com/OpenBMB/MiniCPM-V) | ![GitHub Repo stars](https://img.shields.io/github/stars/OpenBMB/MiniCPM-V?style=social) | 世界最强开源端侧多模态大模型 - 小钢炮 |  
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/yolo_logo.png" width="140" height="50"> | [Yolo v11](https://github.com/ultralytics/ultralytics) | ![GitHub Repo stars](https://img.shields.io/github/stars/ultralytics/ultralytics?style=social) | Ultrlytics出品的目标检测等视觉通用框架 |  
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/shanghai_ai_logo.png" width="130" height="50"> | [InternImage](https://github.com/OpenGVLab/InternImage) | ![GitHub Repo stars](https://img.shields.io/github/stars/OpenGVLab/InternImage?style=social) | ImageNet SOTA模型 |  
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/opencv_logo.png" width="140" height="50"> | [opencv-python](https://github.com/opencv/opencv-python) | ![GitHub Repo stars](https://img.shields.io/github/stars/opencv/opencv-python?style=social) | 最经典CV框架,OpenCV python版本 |  
| <h3 align="center">文生图/视频模型</h3>  |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/black_forest_logo.png" width="130" height="50"> | [flux](https://github.com/black-forest-labs/flux) | ![GitHub Repo stars](https://img.shields.io/github/stars/black-forest-labs/flux) | AIGC顶级框架 | 
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/zhipu_logo.png" width="120" height="50"><img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/tsinghua_univ_logo.png" width="120" height="40"> | [CogVideo](https://github.com/THUDM/CogVideo) | ![GitHub Repo stars](https://img.shields.io/github/stars/THUDM/CogVideo) | 智谱文生视频顶级框架 | 
|  | [awesome-text-to-video](https://github.com/jianzhnie/awesome-text-to-video) | ![GitHub Repo stars](https://img.shields.io/github/stars/jianzhnie/awesome-text-to-video?style=social) | text-to-video相关资料 | 
| <h3 align="center">大模型微调框架</h3>  |
| ![](https://img.shields.io/badge/Alibaba_Cloud-FF6A00?style=for-the-badge&logo=alibabacloud&logoColor=white) | [swift](https://github.com/modelscope/swift) | ![GitHub Repo stars](https://img.shields.io/github/stars/modelscope/swift?style=social) | 阿里通义千问实验室官方出品多模态训练框架，支持35+LLM/MLM |  
| <h3 align="center">大模型部署+量化</h3>  |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/ucberkeley_logo.png" width="150" height="50"> | [SGLang](https://github.com/sgl-project/sglang) | ![GitHub Repo stars](https://img.shields.io/github/stars/sgl-project/sglang?style=social) | 世界效率最高、最快的LLM、VLM部署框架 |  
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/shanghai_ai_logo.png" width="130" height="50"> | [lmdeploy](https://github.com/InternLM/lmdeploy) | ![GitHub Repo stars](https://img.shields.io/github/stars/InternLM/lmdeploy?style=social) | 上海人工智能实验室出品的大模型部署框架 |  
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/inference_logo.png" width="120" height="60"> | [inference](https://github.com/xorbitsai/inference) | ![GitHub Repo stars](https://img.shields.io/github/stars/xorbitsai/inference?style=social) | 大模型部署、推理工具 | <span style="white-space: nowrap;">[0.14.1](https://mygit.osfipin.com/release/169489927) [24-08-09]</span> |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/fastllm_logo.png" width="100" height="40"> | [fastllm](https://github.com/ztxz16/fastllm) | ![GitHub Repo stars](https://img.shields.io/github/stars/ztxz16/fastllm?style=social) | 大模型加速/量化 |
| <h3 align="center">NLP基础框架</h3>  |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/huggingface_logo.png" width="130" height="50"> | [transformers](https://github.com/huggingface/transformers) | ![GitHub Repo stars](https://img.shields.io/github/stars/huggingface/transformers?style=social) | 自然语言理解的基础框架 |  
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/baidu_logo.png" width="100" height="40"> | [PaddleNLP](https://github.com/PaddlePaddle/PaddleNLP) | ![GitHub Repo stars](https://img.shields.io/github/stars/PaddlePaddle/PaddleNLP?style=social) | 百度通用基础NLP框架 |
| <h3 align="center">大模型检索增强RAG + Agentic</h3>  |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/dify_logo.jpeg" width="120" height="50"> | [dify](https://github.com/langgenius/dify) | ![GitHub Repo stars](https://img.shields.io/github/stars/langgenius/dify?style=social) | LLM app开发、RAG框架 |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/langchain_chat_logo.png" width="180" height="60"> | [Langchain-Chatchat](https://github.com/chatchat-space/Langchain-Chatchat) | ![GitHub Repo stars](https://img.shields.io/github/stars/chatchat-space/Langchain-Chatchat?style=social) | LLM Agent + RAG开发框架 |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/ragflow_logo.png" width="100" height="40"> | [RAGFlow](https://github.com/infiniflow/ragflow) | ![GitHub Repo stars](https://img.shields.io/github/stars/infiniflow/ragflow?style=social) | 顶级RAG框架 | [v0.8.0 ](https://mygit.osfipin.com/release/164392491) [24-07-08] |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/shanghai_ai_logo.png" width="130" height="50"> | [MindSearch](https://github.com/InternLM/MindSearch) | ![GitHub Repo stars](https://img.shields.io/github/stars/InternLM/MindSearch?style=social) | 上海人工智能实验室出品的RAG搜索框架 |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/microsoft_logo.png" width="120" height="70"> | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | ![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/semantic-kernel?style=social) | LLM apps快速开发 |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/PromptsLab_logo.png" width="120" height="40"> | [Awesome-Prompt-Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering) | ![GitHub Repo stars](https://img.shields.io/github/stars/promptslab/Awesome-Prompt-Engineering?style=social) | 提示工程集合 |
| <h3 align="center">量化金融</h3>  |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/hummingbot_logo.png" width="140" height="50"> | [hummingbot](https://github.com/hummingbot/hummingbot) | ![GitHub Repo stars](https://img.shields.io/github/stars/hummingbot/hummingbot?style=social) | Python语言最快的量化交易框架 |  
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/tsinghua_univ_logo.png" width="120" height="40"> | [Kronos](https://github.com/shiyu-coder/Kronos) | ![GitHub Repo stars](https://img.shields.io/github/stars/shiyu-coder/Kronos?style=social) | 清华一个专为量化打造的K线基础大模型 |
| <h3 align="center">推荐系统</h3>  |
|  | [DeepCTR](https://github.com/shenweichen/DeepCTR) | ![GitHub Repo stars](https://img.shields.io/github/stars/shenweichen/DeepCTR?style=social) | 推荐系统顶级框架 | <div align="center">[0.9.2](https://github.com/shenweichen/DeepCTR/releases/tag/v0.9.2)[22-10-16]</div> | | 
| <h3 align="center">机器学习与其他</h3>  |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/pycaret_logo.png" width="120" height="30"> | [Pycaret](https://github.com/pycaret/pycaret) | ![GitHub Repo stars](https://img.shields.io/github/stars/pycaret/pycaret?style=social) | 顶级自动化机器学习框架 |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/4_paradigm_logo.png" width="110" height="50"> | [AutoX](https://github.com/4paradigm/AutoX) | ![GitHub Repo stars](https://img.shields.io/github/stars/4paradigm/AutoX?style=social) | 第四范式出品自动化机器学习框架 |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/CUHK_logo.png" width="130" height="50"> | [ProG](https://github.com/sheldonresearch/ProG) | ![GitHub Repo stars](https://img.shields.io/github/stars/sheldonresearch/ProG?style=social) | 图神经/图提示网络统一框架(2023 KDD Best Paper) |
|  | [HDLTex](https://github.com/kk7nc/HDLTex) | ![GitHub Repo stars](https://img.shields.io/github/stars/kk7nc/HDLTex?style=social) | 层次化文本分类 |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/DefTruth.png" width="100" height="40"> | [torchlm](https://github.com/DefTruth/torchlm) | ![GitHub Repo stars](https://img.shields.io/github/stars/DefTruth/torchlm?style=social) | Torch人脸/关键点系列框架 |
| <h3 align="center">应用开发框架</h3>  |
| <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/Google_logo.png" width="110" height="70"> | [flutter](https://github.com/flutter/flutter) | ![GitHub Repo stars](https://img.shields.io/github/stars/flutter/flutter?style=social) | Google顶级多端iOS/Android开发框架 |
| **Total** | | **:star:2,000.01k** |  

### 已被合并PR但不是main分支：  
因为各种各样的原因，没有被合并到主分支，但已成功被merge PR.
| Company | Project | Stars | Description |
|---------|---------|-------|-------------|





<!--
**ArtificialZeng/ArtificialZeng** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
