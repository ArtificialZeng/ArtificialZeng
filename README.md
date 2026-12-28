### Hi there 👋 I’m Shawn Zeng, an LLM practitioner.
Contributed to projects spanning **Large Language Models (LLMs), Embodied AI and Robotics, AI Inference and Deployment, and Developer Tools**, with varying levels of involvement across projects. **WeChat** ![](https://img.shields.io/badge/WeChat-07C160?style=for-the-badge&logo=wechat&logoColor=white)：ArtificialZeng  <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/csdn_logo.png" width="100" height="40"> Ranked among the **Top 70 Bloggers Platform-Wide**, with over **10 million cumulative views** across technical blogs, including [Embodied Robotics – Zeng Xiaojian](https://blog.csdn.net/sinat_37574187) and [Reinforcement Learning – Zeng Xiaojian 2](https://blog.csdn.net/weixin_39756314?spm=1000.2115.3001.5343). Other CSDN accounts include 强化学习曾小健, 强化学习曾小健2, 强化学习曾小健3, 我是曾小健机器人具身, and 曾小健(金融号). **GitHub:** Contributed to open-source projects with a combined total of over **2 million stars**.

<div align="center">

# ArtificialZeng

**AI-assisted research and reproducible experiments**

AI4Science · LLM Reasoning · Reinforcement Learning · Open Source

[简体中文](README.zh-CN.md) · [English](README.md) · [Google Scholar](https://scholar.google.com/citations?user=uukwLqsAAAAJ&hl=en)

**Selected papers**　[CoRL](https://openreview.net/forum?id=334wtBsPIG#discussion) · [ICML](https://icml.cc/virtual/2025/50466) · [EMNLP](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=uukwLqsAAAAJ&citation_for_view=uukwLqsAAAAJ:bEWYMUwI8FkC) · [NeurIPS](https://neurips.cc/virtual/2026/loc/sydney/poster/150771)

</div>

---

## 🔬 AI4Science

### JEPA math

[**JEPA-Foundations**](https://github.com/ArtificialZeng/JEPA-Foundations) collects **10 theoretical manuscripts** on joint-embedding predictive architectures (JEPAs). They ask when learned representations retain the information needed for decisions. The results depend on the stated models and await independent peer review.

| Research question | Papers |
| --- | --- |
| Can an exact prediction of the mean outcome still lead to a poor choice of action? | [X · Goal planning](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPAGoalGeometry/manuscript.pdf) |
| Can equal prediction losses hide different amounts of useful information? | [VII · Identical losses](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPAUniversality/manuscript.pdf) · [VIII · Observation order](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPAPredictiveOrder/manuscript.pdf) · [IX · Endogenous targets](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPAEndogenousLimits/manuscript.pdf) |
| What does it cost to retain task information under noise? | [V · Cost of a decision](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPARateDistortion/manuscript.pdf) · [VI · Information capacity](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPACapacity/manuscript.pdf) |
| How does access to the full training batch change what the model learns? | [III · Decision sufficiency](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPALimitsV3/manuscript.pdf) · [IV · Batch coupling](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPABatchBoundary/manuscript.pdf) |
| Which coordinates does prediction identify, and what can a linear model read out? | [I · Coordinate ambiguity](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPAPhase/manuscript.pdf) · [II · Finite readouts](https://github.com/ArtificialZeng/JEPA-Foundations/blob/main/studies/JEPAPhase2/extension.pdf) |
### KV-Cache-Foundations
https://github.com/ArtificialZeng/KV-Cache-Foundations

### Public data studies

**181 studies in 14 fields** · Open a field for its collection or follow a study for data, methods and limits. Several studies use the same sources.

**Astronomy**　[What could lead reveal about DESI 1917?](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/DESI1917Lead/README.md) · A strontium correction changes what a future lead measurement could rule out for seven stellar yield models. The present limit leaves the source open.

**Astronomy**　[Testing hidden stars with 23 measured spectra](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/CompanionSpectra/README.md) · For UCAC2 9255556, tying the same stars to three wavelengths gives a reported model floor of about 0.130° after fitting linear drift. The companion remains unidentified.

**Astronomy**　[Can calibration drift mask a companion to UCAC2 9255556?](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/CompanionDrift/README.md) · The modeled signal stays above 0.203° after removing constant offsets. With linear drift and different emitting positions at each wavelength, one example falls to 0.0973°.

**Astronomy**　[A test for hidden stars around UCAC2 9255556](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/CompanionClosure/README.md) · Three hour angles and three wavelengths give a model floor of about 0.31° for the strongest closure phase from the specified luminous companions. Observing only at transit can miss them. Observations are pending.

**Astronomy**　[Did image A of AT 2026anfn fade?](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ImageAFading/README.md) · With a fixed lens and the specified thermal spectra, the primary measurement requires the original region to lose at least 13% of its F150W light. A wider Hubble aperture admits a solution with no fading.

**Astronomy**　[Earth’s fastest months](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RotationRecords/README.md) · In a replay through January 1, 2030, the largest midnight UT1−UTC is +0.311 s when calendar months and lengths match. Matching only length gives +1.007 s. Neither scenario predicts leap seconds.

**AI evaluation**　[What half the budget buys on ARC-AGI-3](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ArcHalfCost/README.md) · Only 1 of 16 models gained at least 10 percentage points with a provider adapter capped at half the cost of its best standard score. The budget share needed for 8 models was about 74.7% in this snapshot.

**Astronomy**　[Six nights on ELQUI13](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Elqui13SixNights/README.md) · An orbit fitted to 17 positions oscillates ahead of Jupiter. One example crossing to the other side fails the fit. Whether another orbit can fit and cross remains open.

**AI evaluation**　[Six games on nine new models](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ArcHoldout/README.md) · Six fixed games accounted for at least half the net gain in 3 of 9 models, below the target of 7. Even the best six picked afterward covered only 4. Public demos only. Independent review is pending.

**Astronomy**　[A possible Jupiter Trojan](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Elqui13Libration/README.md) · If 42 positions belong to one body, all 13 modeled paths oscillate near 60° ahead of Jupiter. The exported script has a digest mismatch. Classification is provisional.

**AI evaluation**　[Which ARC environments count?](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ArcEnvironmentGains/README.md) · Public demonstrations and semi-private scores use different environments. The four-model question remains open. A separate analysis covers three series on the demos.

**AI evaluation**　[Which tasks match?](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TaskPairing/README.md) · Reassigning the same complete anonymous histories changes the number of tasks meeting both speed and output targets from 14 to 1 in synthetic examples. Actual outcomes are unknown.

**Astronomy**　[A host redshift test](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstHostRedshift/README.md) · If both burst images lie in their respective 50 mas disks relative to a fixed mass center, the specified isothermal model limits the source redshift to about 1.669. Current positions are less precise.

**AI evaluation**　[What the mean conceals](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TeamScalingCounts/README.md) · Synthetic histories yield every count from zero to fourteen even with identical smaller-team trajectories and continuous means. The actual count is unknown.

**Astronomy**　[A joint lens example](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstLensJoint/README.md) fits the delay and brightness order. A common origin remains open. The separate [Chandra thresholds](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ChandraCountBounds/README.md) are pre-observation calculations.

**AI evaluation**　[100 agents on 14 tasks](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TeamScaling/README.md) · How many tasks can run at least 8× faster with at most 25% more output tokens? Two synthetic examples fit the same charts. None qualify in one and all 14 qualify in the other. The actual count is unknown.

**Astronomy**　[A conditional lens test](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstLensGeometry/README.md) · If both images lie within 10 mas of their adopted positions relative to the lens center, the specified isothermal family allows about 21.39 days at most. The observed gap is 29.23 days. Current positions are less precise.

**Astronomy**　[Four Rubin orbits](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RubinApsides/README.md) · The 126° score turns positive in the high-perihelion subset. Sample selection matters.

[Pending observation · Chandra 33685 protocol](https://github.com/ArtificialZeng/FlybyClocks/blob/b07f29b541c8f4772b9772d1234a8cb2185577fb/studies/Chandra33685/README.md) · A test for steady emission, excluded from the completed study count.

**Astronomy**　[The solar escape boundary](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/FireballEscape/README.md) · Two frame transformations give angular thresholds of 9.54 and 10.51 µrad for one fireball model. The actual origin remains open.

**Astronomy**　[Orbital branches](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ApsidalBranches/README.md) · The old clustering direction favors the reflected orbit at all four discovery positions. Motion-dependent selection remains open.

**Physics**　[Micromirror delay](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/MirrorReadoutDelay/README.md) · An ideal model still permits conditional squeezing after 500 ns of readout delay. Hardware performance remains unknown.

**Astronomy**　[Four new orbits](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ApsidalPrediction/README.md) · Both frozen directions score below uniform before accounting for survey selection. [Fireball sight lines](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/FireballPointing/README.md) · Sharing angular errors changes how well two modeled tracks agree.

**Physics**　[Spin readout](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/SpinReadout/README.md) · With relaxed inputs, 15% independent flips fit 22 sets of central values. The hardware error remains unknown.

**Astronomy**　[Shared calibration in JWST ages](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/GalaxyAgeCalibration/README.md) · The printed data for 21 galaxies recover a median near 2.6 billion years. Neither reconstruction reproduces the published 4.7σ.

**Astronomy**　[Quasar dipoles](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/QuasarDipoleDirections/README.md) · Subtracting the motion signal leaves the central directions 151.58° apart. Statistical significance remains open.

**AI evaluation**　[Three physics attempts](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/PhysicsTrialMix/README.md) · The same benchmark totals allow both coverage measures to improve or both to fall.

**Climate**　[Antarctic seasons](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/AntarcticSeasonalShape/README.md) · Preliminary. The recent curve exceeds the tolerance, as do 13 of 18 historical controls. The script export is incomplete.

**Astronomy**　[JWST galaxy ages](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/GalaxyAgeCeilings/README.md) · Across the same 21 targets, each fit puts one age interval above a generous cosmic age ceiling. The two fits flag different galaxies.

**Physics**　[Horizon area](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/HorizonAreaDependence/README.md) · The least favorable pairing still gives a 99.311% probability of an increase for fixed GW250114 samples. [Neutrino phases](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/NeutrinoCancellation/README.md) · A total-mass interval allows cancellation at every point in three parameter boxes.

**AI evaluation**　[One attempt against four](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/OneAgainstFour/README.md) · On 73 long tasks, the small GPT lead reverses under family weighting. The Claude lead persists.

**Astronomy**　[Host weights and the Hubble constant](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/HostWeightLimits/README.md) · With calibration fixed and host multipliers within a factor of four, the reported minimum is 69.58 km/s/Mpc. The code transcription remains unverified.

**Climate data**　[Airborne fraction](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/AirborneFraction/README.md) · None of the three- to ten-year periods ending in 2025 set a record. With overlapping periods excluded, the eight-year result depends on the land-use assumption.

**Long tasks and astronomical observations**　On METR tasks lasting at least four human hours, removing the seven families most favorable to GPT-5.4 reduced its lead over o3 from 20.41 to 7.22 percentage points. Three astronomy studies examine calibration, distance constraints and spectral shape. All four analyses await independent replication.

[METR task families](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/LongTaskFamilies/README.md) · [2024 YR4 calibration](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/YR4CommonBias/README.md) · [DESI joint region](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/DESIJointRegion/README.md) · [K2-18 b · preliminary](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/K218bSpectralShape/README.md)

[**Explore the 109-record research index**](https://github.com/ArtificialZeng/ArtificialZeng/blob/main/research/README.md) · [Bilingual CSV](https://github.com/ArtificialZeng/ArtificialZeng/blob/main/research/records.csv)

The index covers 76 records from 25 of the 181 public data studies, plus 33 records from [seven mathematics studies](https://github.com/ArtificialZeng/ArtificialZeng/blob/main/research/README.md#field-ai-has-taste), counted separately.

**New studies · Ultrafast X-ray spectroscopy**　[CoAIMS-XAS v2](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/CoAIMSXAS/README.md) · [What spectra can distinguish](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/XASIdentifiability/README.md) · [Inference under a photon budget](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/QuantumXASInference/README.md)

**Earlier highlights**　[Two patent rankings](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/studies/ForeignFamilies/README.md) · [Sudan’s 67% and 12%](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/SudanForecast/README.md) · [Microsoft’s two totals](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MicrosoftTotals/README.md) · [Meta’s capital goods](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MetaCapitalGoods/README.md) · [Monthly temperature thresholds](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MonthlyThreshold/README.md) · [Antarctic winter extent](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/AntarcticSeasons/README.md)

**Explore**　[A minute of totality](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Totality/README.md#r004) · [194 temperature histories](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/TemperatureThreshold/README.md#r062) · [Why 2024 satellites carry a 1998 date](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/StationDates/README.md#r084) · [Meta’s restated emissions](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MetaRevisions/README.md#r099)

#### Population and the environment

| Field | One finding | Explore the studies |
| --- | --- | --- |
| [Population and demography](https://github.com/ArtificialZeng/Population-Observatory/blob/main/README.md) · **8** | When did most children live in places where the under-15 population had fallen over five years? The first July above half moved from **2012 to 2021** across UN revisions. | [Population revisions](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/NineYears/README.md) · [Children by location](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/ChildShift/README.md) · [Birth estimates](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/BirthRevisions/README.md) · [Annual deaths by age](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/AgeCrossing/README.md)<br>**Births**　[Adolescent birth share](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/BirthShare/README.md) · [Maternal age](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/BirthTiming/README.md)<br>**Geography and records**　[Half the world](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/HalfWorld/README.md) · [G7 births](https://github.com/ArtificialZeng/Population-Observatory/blob/main/studies/BirthRecords/README.md) |
| [Climate, oceans and energy](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/README.md) · **43** | Five campuses accounted for **53.60%** of Google’s 2024–25 net increase in data center water consumption. The other 31 matched campuses together used 22.22% more.<br>Two ways of reading one 2026 workbook give opposite trade directions for **seven economy-year pairs** in 2023–24. | [Antarctic seasons](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/AntarcticSeasonalShape/README.md) · [Airborne fraction](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/AirborneFraction/README.md) · [El Niño across seasons](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ElNinoAtmosphere/README.md) · [Ranking flights by forecast warming](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ContrailScreening/README.md) · [The 41-row gap in a contrail trial](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ContrailTrial/README.md) · [Google campus water data](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/WaterFootprints/README.md) · [Four companies’ Scope 2 emissions](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ScopeLens/README.md) · [Sensitivity of the 1.5°C date](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/WarmingWindow/README.md) · [Data center states and electricity prices](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/DataCenterPrices/README.md) · [Mauna Loa forecast wording](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MaunaLoaDirection/README.md) · [2026 year-end temperature test](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/YearEndReplay/README.md) · [How much of the projected fossil CO₂ decline survives revisions?](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/FossilRevisions/README.md) · [Three years of land carbon uptake, replication pending](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/LandSinkBalance/README.md) · [Atlantic return flow, replication pending](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ReturnFlow/README.md) · [EU electric car lead and the German mix, replication pending](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ElectricCrossover/README.md) · [Sea-level predictions before and after revisions, replication pending](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/SeaLevelHoldout/README.md) · [November’s 2 °C threshold across 57 periods, replication pending](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/NovemberCalibration/README.md) · **Carbon**　[Conflicting balances](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/BalanceCheck/README.md) · [Sign checks](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/OriginTest/README.md) · [Fuel reconstruction](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/FuelTrace/README.md) · [Carbon revisions](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/CarbonRevisions/README.md)<br>**Energy**　[Power revisions](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/PowerShift/README.md) · [Wind, solar and hydro](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/HydroLine/README.md) · [Alert status](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MethaneSignals/README.md) · [Repeat detections](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MethaneReturn/README.md)<br>**Oceans and climate**　[Ocean warmth](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/OceanSeasons/README.md) · [Reef heat stress](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ReefShift/README.md) · [Port sea levels](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/TideCalendar/README.md) · [Sea ice](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/IceWindows/README.md) · [Heat](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/HeatCheck/README.md)<br>**Electricity and emissions**　[Hourly matching](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/HourlyMatch/README.md) · [Scope 2 trends](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ScopeCompare/README.md)<br>**Temperature and electricity**　[Annual temperatures](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/TemperatureThreshold/README.md) · [Electricity comparisons](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/ElectricityScale/README.md)<br>**Water**　[Iowa water accounts](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/CouncilBluffs/README.md)<br>**Sites and revisions**　[Meta sites](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MetaSites/README.md) · [Meta restatements](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MetaRevisions/README.md) · [Google report editions](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/GoogleRevisions/README.md)<br>[Mauna Loa CO₂ forecast](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MaunaLoa/README.md)<br>**Seasonal comparisons**　[Monthly temperature thresholds](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MonthlyThreshold/README.md) · [Antarctic winter extent](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/AntarcticSeasons/README.md)<br>**Corporate emissions**　[Meta’s capital goods](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MetaCapitalGoods/README.md) · [Microsoft’s two totals](https://github.com/ArtificialZeng/Climate-Energy-Observatory/blob/main/studies/MicrosoftTotals/README.md) |
| [Natural history](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/README.md) · **4** | At 11 warm sites in Japan, a 1°C warmer winter was associated with a **20.62 percentage point** lower estimated chance of full bloom within seven days. The three cherry studies share observations.<br>A Samoan flying fox collected in 1856 was formally described in 2009, about 153 years later. The case series also covers Sri Lankan frogs and an Australian bandicoot. | [Daily weather and cherry blossoms](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/studies/CherryDailyWeather/README.md) · [Time to full bloom](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/studies/CherryFullBloom/README.md) · [First flowering](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/studies/CherryFirstBloom/README.md) · [Specimen dates](https://github.com/ArtificialZeng/Natural-History-Observatory/blob/main/studies/SpecimenDates/README.md) |

#### AI evaluation, work and transport

| Field | One finding | Explore the studies |
| --- | --- | --- |
| [AI evaluation](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/README.md) · **27** | Across 14 MMMLU language files, the labeled answer text matched another option in **244 of 196,588 rows**. A repeated string alone cannot establish a score change. | [What half the budget buys on ARC-AGI-3](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ArcHalfCost/README.md) · [Six games on nine new models](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ArcHoldout/README.md) · [Which ARC environments count?](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ArcEnvironmentGains/README.md) · [Which tasks match?](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TaskPairing/README.md) · [What the mean conceals](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TeamScalingCounts/README.md) · [100 agents on 14 tasks](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TeamScaling/README.md) · [Three physics attempts](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/PhysicsTrialMix/README.md) · [One attempt against four](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/OneAgainstFour/README.md) · [METR task families](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/LongTaskFamilies/README.md) · [One year to match the frontier](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/OneYearCatchUp/README.md) · [Repeat solves on leader misses](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/RepeatSolves/README.md) · [FrontierEcon selection gains](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/FrontierEconSelection/README.md) · [FantasticML held-out fields](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/FantasticMLHoldout/README.md) · [Vending-Bench 3 closing dates and pairings](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/VendingSettlement/README.md) · [ARC-AGI-3 adapters at matching effort](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/AdapterPairs/README.md) · [ForecastBench by entry and by team](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ForecastRoster/README.md) · [HLE-Verified gains in Table 2 and §5.2](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/HLEAttribution/README.md) · [MMMLU choices](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ChoiceAudit/README.md) · [Version drift](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/MovingInputs/README.md) · [Audio cuts](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/At32MiB/README.md) · [Office files](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/Byte07/README.md)<br>**METR**　[Doubling time](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/HorizonPace/README.md) · [Measured times](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/ClockCoverage/README.md) · [Long-task forecasts](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/LongHoldout/README.md) · [First successes](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/NewGround/README.md) · [Coverage by cohort](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/TaskRetention/README.md) · [Split or retry](https://github.com/ArtificialZeng/AI-Benchmark-Audits/blob/main/studies/OnePair/README.md) |
| [AI and work](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/README.md) · **6** | In June 2026, information search ranked first in **119 of 120** reporting areas on Claude.ai, including ties. Its share in the global table was **5.82%**. | [Search across countries](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/SearchWave/README.md) · [Rankings](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/SameData/README.md) · [Task shares](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/OneTask/README.md) · [Job labels](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/TaskLabels/README.md) · [Persistence](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/Coverage/README.md)<br>**Task mix**　[Three AI products](https://github.com/ArtificialZeng/AI-Work-Observatory/blob/main/studies/ProductMix/README.md) |
| [Transport and road safety](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/README.md) · **1** | Across six Waymo markets, the highest one-sided 95% upper bound on the pooled injury involvement rate ratio after dropping one market was **0.282**. The human benchmark was held fixed. | [Six comparisons](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/studies/WaymoSix/README.md) · [Reported output](https://github.com/ArtificialZeng/Mobility-Observatory/blob/main/studies/WaymoSix/reported-output.txt) |

#### Physics, space and astronomy

| Field | One finding | Explore the studies |
| --- | --- | --- |
| [Physics](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/README.md) · **22** | For two specific Willow simulation settings on the same raw scale, at least one relative error across 50 circuits exceeds one third against any common nonzero target. The result depends on the settings. | [Micromirror delay](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/MirrorReadoutDelay/README.md) · [Spin readout](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/SpinReadout/README.md) · [Horizon area](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/HorizonAreaDependence/README.md) · [Neutrino phases](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/NeutrinoCancellation/README.md) · [Inference under a photon budget](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/QuantumXASInference/README.md) · [What spectra can distinguish](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/XASIdentifiability/README.md) · [CoAIMS-XAS v2](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/CoAIMSXAS/README.md) · [Spin tilts near the orbital plane](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/NearPlaneSpins/README.md) · [Black hole spin directions](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/BlackHoleSpinSigns/README.md) · [Short-period binaries in Gaia DR4](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/GaiaDR4ShortPeriodCompacts/README.md) · [Eight paired gravitational-wave alerts](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/PairedSkyAlerts/README.md) · [Four square degrees after a gravitational wave](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/AlertSkyCoverage/README.md) · [Spectral identifiability in layered quantum materials](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/NonHermitianUnfolding/README.md) · [Recoil transfer to ANAIS, conditional estimate pending replication](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/RecoilTransfer/README.md) · [Conditional W mass bound, replication pending](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/WMassMixture/README.md) · [Quantum echoes](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/QuantumEchoes/README.md) · [Proof](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/QuantumEchoes/proof.md)<br>[324 parity dwell times](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/ParityDwell/README.md) · [Neutrino mass ordering](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/NeutrinoPhase/README.md) · [255 event pairs](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/WaveformDistances/README.md) · [La–Sc–H resistance](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/HydrideOffsets/README.md) · [DESI expansion speed](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/ExpansionSpeed/README.md) · [NaI annual modulation](https://github.com/ArtificialZeng/PROMETHEUS/blob/main/studies/AnnualModulation/README.md) |
| [Astronomy](https://github.com/ArtificialZeng/FlybyClocks/blob/main/README.md) · **52** | A radius lookup came within 10% of **50 of 50** earlier formula masses and **5 of 50** later literature values for the same planets. | [What could lead reveal about DESI 1917?](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/DESI1917Lead/README.md) · [Testing hidden stars with 23 measured spectra](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/CompanionSpectra/README.md) · [Can calibration drift mask a companion to UCAC2 9255556?](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/CompanionDrift/README.md) · [A test for hidden stars around UCAC2 9255556](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/CompanionClosure/README.md) · [Did image A of AT 2026anfn fade?](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ImageAFading/README.md) · [Earth’s fastest months](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RotationRecords/README.md) · [Six nights on ELQUI13](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Elqui13SixNights/README.md) · [A possible Jupiter Trojan](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Elqui13Libration/README.md) · [A host redshift test](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstHostRedshift/README.md) · [A joint lens example](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstLensJoint/README.md) · [Chandra thresholds](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ChandraCountBounds/README.md) · [A conditional lens test](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstLensGeometry/README.md) · [Four Rubin orbits](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RubinApsides/README.md) · [The solar escape boundary](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/FireballEscape/README.md) · [Orbital branches](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ApsidalBranches/README.md) · [Four new orbits](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ApsidalPrediction/README.md) · [Fireball sight lines](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/FireballPointing/README.md) · [Shared calibration in JWST ages](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/GalaxyAgeCalibration/README.md) · [Quasar dipoles](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/QuasarDipoleDirections/README.md) · [JWST galaxy ages](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/GalaxyAgeCeilings/README.md) · [Host weights and the Hubble constant](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/HostWeightLimits/README.md) · [2024 YR4 calibration](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/YR4CommonBias/README.md) · [DESI joint region](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/DESIJointRegion/README.md) · [K2-18 b · preliminary](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/K218bSpectralShape/README.md) · [Carbon sources in AMORE6-B](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/AMORE6Carbon/README.md) · [Primordial helium in AMORE6-B](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/AMORE6Helium/README.md) · [Fireball readings and satellite positions](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/glm/README.en.md) · [Asteroid flybys and bulletin timing](https://github.com/ArtificialZeng/FlybyClocks/blob/main/README.md#flybys) · [Strontium mass per gram of spherule](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/StrontiumMassBudget/README.md) · [Strontium in seafloor spherules](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/SpheruleStrontium/README.md) · [Three DESI tracer tests](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RedshiftShells/README.md) · [Twelve transit windows](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ExomoonWindows/README.md) · [DESI signal recovery](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/RedshiftRecovery/README.md) · [Exomoon protocol correction](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ExomoonGeometry/README.md) · [GJ 725A observing gaps](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/GJ725Timing/README.md) · [Gaia forecast against DR4](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/GaiaAlertForecast/README.md) · [Expansion-speed bounds](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/ExpansionSpeedBounds/README.md) · [Wide binary escape thresholds](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BinaryEscape/README.md) · [A test window for FRB 20240209A](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/BurstClock/README.md) · [Conditional D₂O/HDO prediction for 3I/ATLAS](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/InterstellarWater/README.md) · [TRAPPIST-1 b single-channel sensitivity, replication pending](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/TrappistChannel/README.md) · [Hebe’s hydrogen line and a thin-disk limit, replication pending](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/HebeDisk/README.md) · [Supernova calibration gap, replication pending](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/SupernovaCalibration/README.md) · [Exoplanet masses](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/PlanetReplay/README.md) · [3I/ATLAS recoil and radius](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/AtlasRecoil/README.md) · [TRAPPIST-1 reference spectra](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/TrappistReference/README.md) · [Earth rotation projections](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/EarthRotation/README.md) · [LHS 1140 b wind velocity](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/HeliumVelocity/README.md)<br>**Sun and Moon**　[Solar eclipses](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Totality/README.md) · [Sunrise geography](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Sunrise/README.md) · [Moon over homes](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/Moon/README.md) · [Lunar eclipses](https://github.com/ArtificialZeng/FlybyClocks/blob/main/studies/FourHorizons/README.md) |
| [Satellites and reentry](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/README.md) · **6** | For 53 fixed dates, **4 of 136** payload records in the reference archive matched on the same date and **134** matched seven days later. Snapshot times vary. | [400 km crossings](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/README.md) · [Reentry catalog](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/ReturnLedger/README.md)<br>[PDF](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/report.pdf) · [606 crossings](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/results/crossings.csv)<br>**Catalog dates**　[Reentry windows](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/ReentryWindows/README.md) · [Decay calendar](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/DecayCalendar/README.md) · [Payload history](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/PayloadHistory/README.md) · [ISS dates](https://github.com/ArtificialZeng/StarlinkDescent/blob/main/studies/StationDates/README.md) |

#### Public health, humanitarian response, development finance, research integrity and patents

| Field | One finding | Explore the studies |
| --- | --- | --- |
| [Public health](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/README.md) · **2** | How much do country patterns matter for the global vaccination gap and estimated malaria deaths? | [Malaria estimates and Madagascar](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/MalariaPopulation/README.md) · [First-dose coverage gap](https://github.com/ArtificialZeng/Public-Health-Observatory/blob/main/studies/FirstDoseGap/README.md) |
| [Humanitarian assistance](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/README.md) · **6** | Across 16 plans for 2027, the four with the largest overall needs targeted **19.53%** of education needs. The other twelve targeted **55.83%**. | [Education targets](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/EducationGap/README.md)<br>**Food aid**　[Eight-country food delivery](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/AidVolume/README.md) · [Emergency targets](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/AidFloor/README.md) · [Cash and food](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/FoodCash/README.md) · [Sudan’s 107%](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/ScopeCheck/README.md) · [Sudan’s 67% and 12%](https://github.com/ArtificialZeng/Humanitarian-Observatory/blob/main/studies/SudanForecast/README.md) |
| [Research integrity](https://github.com/ArtificialZeng/Research-Integrity-Observatory/blob/main/README.md) · **1** | Of 327 pairs added to a tracked export the following year, Europe PMC had indexed **321** retraction notices by year-end. | [Notices and citations](https://github.com/ArtificialZeng/Research-Integrity-Observatory/blob/main/studies/RetractionGap/README.md) |
| [Patents and innovation](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/README.md) · **1** | Five applicants appear in both WIPO top tens for 2020–22. Huawei led among families using the PCT route, while Samsung Electronics led across all routes. | [Two patent rankings](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/studies/ForeignFamilies/README.md) · [CSV](https://github.com/ArtificialZeng/Patent-Observatory/blob/main/studies/ForeignFamilies/data.csv) |
| [Development finance](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/README.md) · **2** | Holding Türkiye at either baseline reverses the sign of 2025 long-term debt transfers in a 120-economy panel. Replication pending. | [India and the global poverty revision](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/studies/PovertyRevisions/README.md) · [The 2025 debt turnaround](https://github.com/ArtificialZeng/Development-Finance-Observatory/blob/main/studies/DebtTurnaround/README.md) |

### Research by field

The individual repositories document the status of each manuscript and the scope of any verification.

#### AI systems and behavior

| Area | Project | Focus |
| --- | --- | --- |
| World models | [JEPA-Foundations](https://github.com/ArtificialZeng/JEPA-Foundations) | Ten manuscripts on identifiability, observation access and information for decisions. |
| Weight updates | [bootstrap-rsi](https://github.com/ArtificialZeng/bootstrap-rsi) | Tests the limits of training-free weight rewriting on dense and mixture-of-experts models. |
| Infrastructure | [AI-Infra](https://github.com/ArtificialZeng/AI-Infra) | GPU, TPU and NPU optimization across hardware platforms. |
| Model behavior | [ai-can-feel](https://github.com/ArtificialZeng/ai-can-feel) | Experiments on AI and affect. |

#### Mathematics, physics and computing

| Area | Project | Focus |
| --- | --- | --- |
| Mathematics | [AI Has Taste](https://github.com/ArtificialZeng/AI-Has-Taste) | The archive lists **461 manuscripts** including proofs, counterexamples, partial results and conjectures. [7 discrete mathematics studies with 33 records](https://github.com/ArtificialZeng/ArtificialZeng/blob/main/research/README.md#field-ai-has-taste). |
| Research questions | [The-Next-Riemann](https://github.com/ArtificialZeng/The-Next-Riemann) | Studies questions proposed by AI systems and how to evaluate them. |
| Formal verification | [4D-topological-Poincare-lean](https://github.com/ArtificialZeng/4D-topological-Poincare-lean) | A Lean 4 formalization of Freedman’s four-dimensional topological Poincaré theorem. |
| Proof review | [Riemann-hypothesis-Auditing](https://github.com/ArtificialZeng/Riemann-hypothesis-Auditing) | Examination of proposed arguments about the Riemann hypothesis. |
| Physics | [PROMETHEUS](https://github.com/ArtificialZeng/PROMETHEUS) | **96 indexed studies** and **99 preserved PDFs**, including three historical versions. |
| Computer science | [Theoretical-Computer-Science](https://github.com/ArtificialZeng/Theoretical-Computer-Science) | Research in theoretical computer science. |
| Operations research | [Operations-Research](https://github.com/ArtificialZeng/Operations-Research) | Optimization and operations research. |

#### Life, physical and Earth sciences

| Area | Project | Focus |
| --- | --- | --- |
| Biology | [AI-Biology-Lab](https://github.com/ArtificialZeng/AI-Biology-Lab) | An archive of computational and mathematical biology studies. [Single-copy evidence note](https://github.com/ArtificialZeng/AI-Biology-Lab/blob/main/projects/assembly-count-note/README.md) |
| Chemistry | [AI4Chemistry](https://github.com/ArtificialZeng/AI4Chemistry) | AI-assisted chemistry research. |
| Earthquakes | [QuakeRevisions](https://github.com/ArtificialZeng/QuakeRevisions) | How USGS PAGER loss estimates change in the first seven days. |
| Astronomy | [FlybyClocks](https://github.com/ArtificialZeng/FlybyClocks) | Near-Earth flybys, fireballs, interstellar comets, exoplanets and the geometry of the Sun and Moon. |

#### Historical sources

| Area | Project | Focus |
| --- | --- | --- |
| Historical records | [History Unlocked AI](https://github.com/ArtificialZeng/history-unlocked-ai) | Historical documents and reproducibility records. |
| Oracle bones | [ai-deciphers-oracle-bone](https://github.com/ArtificialZeng/ai-deciphers-oracle-bone) | Studies of oracle-bone inscriptions and proposed readings. |

#### Manuscript projects

| Area | Project | Focus |
| --- | --- | --- |
| Methods | [Nature-Methods-submission](https://github.com/ArtificialZeng/Nature-Methods-submission) | Computational methods manuscript. |
| Energy | [Nature-Energy-submission](https://github.com/ArtificialZeng/Nature-Energy-submission) | Energy research manuscript project. |
| Water | [Nature-Water-submission](https://github.com/ArtificialZeng/Nature-Water-submission) | Water research manuscript project. |

## 📄 3D-Reconstructions
| 3D-Reconstructions | [3D-Reconstructions](https://github.com/ArtificialZeng/Blender-3D-Reconstructions) | 3D-Reconstructions. |

## 📄 Media coverage

**AI and mathematics**

[腾讯新闻 · 中文报道](https://news.qq.com/rain/a/20260929A05IPE00?id=20260929A05IPE00&path=a&app=news&suid=&redirect_pc=1) · [KuCoin · English coverage](https://www.kucoin.com/news/flash/ai-system-produces-453-math-research-manuscripts-including-6-ai-proposed-conjectures?lang=en_US)

**Historical archives** · [AI Era on Tencent News (中文)](https://news.qq.com/rain/a/20261013A0D0B900) · [36Kr (English)](https://eu.36kr.com/en/p/4025071599341700)

**Riemann hypothesis** · [Lexical on YouTube, 6 min 3 sec](https://www.youtube.com/watch?v=tuFLvWqGaKo)

> For manuscript status, conjectures, partial results and verification scope, see the individual repositories.

## 📄 Papers & Selected Research

[**Full publication list → Google Scholar**](https://scholar.google.com/citations?user=uukwLqsAAAAJ&hl=en)

| Venue | Selected paper | Focus |
| --- | --- | --- |
| **CoRL** | [Water-Filling Allocation and Phase Transitions in Action-Conditioned Multimodal Information Bottlenecks](https://openreview.net/forum?id=334wtBsPIG#discussion) | Robotic manipulation. |
| **ICML** | [Multi-Layer GRPO: Enhancing Reasoning and Self-Correction in Large Language Models](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=uukwLqsAAAAJ&citation_for_view=uukwLqsAAAAJ:ufrVoPGSRksC) · [Conference page](https://icml.cc/virtual/2025/50466) | Multi-layer reinforcement learning for reasoning and self-correction. |
| **EMNLP** | [Differentiable Geometric Alignment for LLM Spatial Reasoning: Training-Time Symbolic Constraints, Solver-Free Inference](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=uukwLqsAAAAJ&citation_for_view=uukwLqsAAAAJ:bEWYMUwI8FkC) | Training-time symbolic constraints with solver-free inference. |
| **NeurIPS (NIPS)** | [Reducing Credit Assignment Variance via Counterfactual Reasoning Paths](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=uukwLqsAAAAJ&citation_for_view=uukwLqsAAAAJ:-f6ydRqryjwC) · [Conference page](https://neurips.cc/virtual/2026/loc/sydney/poster/150771) | Counterfactual reasoning paths for credit assignment. |

---

## 👋 About Me

I’m **Shawn (曾小健 / ArtificialZeng)**, an LLM practitioner working on reasoning, reinforcement learning and AI4Science. This profile brings together my research projects, papers and open-source work.

**Technical writing** · [CSDN](https://blog.csdn.net/sinat_37574187) · [CSDN · Reinforcement Learning](https://blog.csdn.net/weixin_39756314)  
**WeChat** · `ArtificialZeng`

## 🛠️ Original Projects & Code Walkthroughs

| Project | Description |
| --- | --- |
| [Baichuan-Chat-Tuning](https://github.com/ArtificialZeng/Baichuan-Chat-Tuning) | Baichuan fine-tuning with LoRA / QLoRA. |
| [Baichuan-Qwen-Llama-tuning-Explained](https://github.com/ArtificialZeng/Baichuan-Qwen-Llama-tuning-Explained) | Annotated LLM fine-tuning source code. |
| [llama3_explained](https://github.com/ArtificialZeng/llama3_explained) | Line-by-line Llama 3 code explanations. |
| [Baichuan2-Explained](https://github.com/ArtificialZeng/Baichuan2-Explained) | Annotated Baichuan 2 source code. |
| [Qwen-Explained](https://github.com/ArtificialZeng/Qwen-Explained) | Annotated Qwen source code. |
| [LLaMA-Factory-Explained](https://github.com/ArtificialZeng/LLaMA-Factory-Explained) | Annotated LLaMA Factory fine-tuning framework. |
| [ChatGLM2-6B-Explained](https://github.com/ArtificialZeng/ChatGLM2-6B-Explained) | Annotated ChatGLM2 source code. |
| [ChatGLM-Efficient-Tuning-Explained](https://github.com/ArtificialZeng/ChatGLM-Efficient-Tuning-Explained) | Annotated efficient ChatGLM fine-tuning code. |

## 🤝 Open-source Contributions

Contributions across LLMs, embodied robotics, inference and developer tools. The scope of contribution varies by project.

![](https://img.shields.io/badge/WeChat-07C160?style=for-the-badge&logo=wechat&logoColor=white)：ArtificialZeng  <img src="https://github.com/ArtificialZeng/ArtificialZeng/blob/main/logo_file/csdn_logo.png" width="100" height="40"> 150w+点击CSDN: [AI生成曾小健](https://blog.csdn.net/sinat_37574187)

![](https://github-readme-stats.vercel.app/api?username=ArtificialZeng&show_icons=true&theme=transparent)
| Project | Description | Stars |
|---------|-------------|-------|
| [llama3](https://github.com/meta-llama/llama3) | Meta's most powerful open-source model | ![GitHub Repo stars](https://img.shields.io/github/stars/meta-llama/llama3?style=social) |
| [transformers](https://github.com/huggingface/transformers) | Fundamental framework for natural language understanding | ![GitHub Repo stars](https://img.shields.io/github/stars/huggingface/transformers?style=social) |
| [Qwen](https://github.com/QwenLM/Qwen) | Alibaba's Qwen 7B/14B SOTA chat project | ![GitHub Repo stars](https://img.shields.io/github/stars/QwenLM/Qwen?style=social) |
| [Baichuan2](https://github.com/baichuan-inc/Baichuan2) | Second version of Baichuan 7-13B (released 9.6) | ![GitHub Repo stars](https://img.shields.io/github/stars/baichuan-inc/Baichuan2?style=social) |
| [RAGFlow](https://github.com/infiniflow/ragflow) | RAG framework with nearly 10k stars | ![GitHub Repo stars](https://img.shields.io/github/stars/infiniflow/ragflow?style=social) |
| [fastllm](https://github.com/ztxz16/fastllm) | Large model acceleration/quantization | ![GitHub Repo stars](https://img.shields.io/github/stars/ztxz16/fastllm?style=social) |
| [Awesome-Prompt-Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering) | Prompt engineering collection | ![GitHub Repo stars](https://img.shields.io/github/stars/promptslab/Awesome-Prompt-Engineering?style=social) |
| [PaddleNLP](https://github.com/PaddlePaddle/PaddleNLP) | Baidu's general NLP framework | ![GitHub Repo stars](https://img.shields.io/github/stars/PaddlePaddle/PaddleNLP?style=social) |
| [Pycaret](https://github.com/pycaret/pycaret) | Top automated machine learning framework | ![GitHub Repo stars](https://img.shields.io/github/stars/pycaret/pycaret?style=social) |
| [AutoX](https://github.com/4paradigm/AutoX) | Automated machine learning | ![GitHub Repo stars](https://img.shields.io/github/stars/4paradigm/AutoX?style=social) |
| [ProG](https://github.com/sheldonresearch/ProG) | Graph neural network framework | ![GitHub Repo stars](https://img.shields.io/github/stars/sheldonresearch/ProG?style=social) |
| [torchlm](https://github.com/DefTruth/torchlm) | Torch-based framework | ![GitHub Repo stars](https://img.shields.io/github/stars/DefTruth/torchlm?style=social) |
| **Total** | | **:star:218.8k** |





The initiated projects mainly include large model training and large model code analysis (line by line).   
There are also minor contributions to major projects.   
Baichuan fine-tuning training *** Baichuan fine-tuning training source code analysis 
ChatGLM2-6B-Explained *** 
ChatGLM-Efficient-Tuning-Explained Source Code Contributor
