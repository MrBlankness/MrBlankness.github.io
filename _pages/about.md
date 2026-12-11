---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Hi! I am Weibin Liao (廖伟斌), a Ph.D. candidate at Peking University, advised by [Prof. Yasha Wang (王亚沙)](https://faculty.pku.edu.cn/wangyasha/zh_CN/yjfx/10532/list/index.htm).

I graduated from [College of Information and Electrical Engineering](https://ciee.cau.edu.cn/), China Agricultural University (中国农业大学信息与电气工程学院) with a bachelor degree, advised by [Prof. Zhenbo Li (李振波)](https://faculty.cau.edu.cn/lzb/list.htm) and from the [School of Computer Science & Technology](https://cs.bit.edu.cn/), Beijing Institute of Technology (北京理工大学计算机学院) with a master degree, advised by [Prof. Xuesong Li (李雪松)](https://cs.bit.edu.cn/szdw/jsml/bssds/cd86c91f836d4eb8b2ca82c8e3ca5f68.htm). 
I also collaborate with [Prof. Liantao Ma (马连韬)](http://scholar.pku.edu.cn/malt) form Peking University, [Dr. Yinghao Zhu (朱英豪)](https://yhzhu99.github.io/) from The University of Hong Kong, [Dr. Junyi Gao (高峻逸)](https://aboutme.vixerunt.org/) from The University of Edinburgh, [Prof. Yifan Zhu (朱一凡)](https://zhuyf8899.github.io/) from Beijing University of Posts and Telecommunications, and [Dr. Haoyi Xiong (熊昊一)](https://sites.google.com/site/haoyixiongshomepage/) from Microsoft Research Asia closely.

My research interest includes **Reasoning**, **NL2SQL**, and **HealthCare** of *Large Language Models*. As the first author, I have published 10+ papers at the top international AI conferences and journals such as NeurIPS, ICLR, ICML, KDD, ACL, EMNLP, AAAI, INFFUS, ACM TOIS, IEEE TAI. 


# 🔥 News
- ```2026.12```: &nbsp;🎉🎉 Our work, *ConfDistil*, is accepted by AAAI 2027.
- ```2026.09```: &nbsp;🎉🎉 Our work, *MIMIC*, is selected for an <span style="color:red">Oral</span> presentation at EMNLP 2026.
- ```2026.09```: &nbsp;🎉🎉 Our work, *DiagSQL*, is accepted by NeurIPS 2026.
- ```2026.08```: &nbsp;🎉🎉 Our works, *SchemaToken* and *MIMIC* are accepted by EMNLP 2026 main, *EvoRubrics* is accepted by EMNLP 2026 findings.
- ```2026.06```: &nbsp; Our work, *HyFunc*, is selected for an <span style="color:red">Oral</span> presentation at KDD 2026.
- ```2026.05```: &nbsp; Our work, *Apex-SQL*, is accepted by KDD 2026.
- ```2026.05```: &nbsp; Our works, *DynaSteer* is accepted by ICML 2026, $\ell_2$ *Norm* is accepted by ICML 2026 <span style="color:red">Spotlight</span>.
- ```2026.04```: &nbsp; Our work, *ProMed*, is accepted by ACL 2026.
- ```2026.03```: &nbsp; Our work, *ClinicRealm*, is accepted by npj Digital Medicine.
- ```2026.01```: &nbsp; Our works, *LearNAT* and *ADEPT*, are accepted by ICLR 2026.
- ```2025.11```: &nbsp; Our work, *HyFunc*, is accepted by KDD 2026.
- ```2025.11```: &nbsp; Our work, *EAG-RL*, is accepted by AAAI 2026 <span style="color:red">Oral</span>.
- ```2025.09```: &nbsp; Our work, *Magical*, is accepted by NeurIPS 2025.
- ```2025.08```: &nbsp; Our work, *CUPre*, is accepted by Information Fusion.
- ```2025.08```: &nbsp; Our works, *3DS* is accepted by EMNLP 2025 main, *PlanLearn* is accepted by EMNLP 2025 findings.
- ```2025.01```: &nbsp; Our work, *TPO*, is accepted by ICLR 2025.
- ```2024.11```: &nbsp; Our work, *PAI*, is accepted by KDD 2025.


# 📝 Publications 

- \*: Equal contribution.
- ‡: Project Lead.

### 2027

- ``AAAI 2027`` ConfDistil: Calibrating Confidence of Large Language Models via On-Policy Distillation, **Weibin Liao\*‡**, Yuhang Wang\*, Tianlong Wang\*, Jinyang Zhang\*, Xin Gao, Xinyu Ma, Yang Lin, Yuheng Huang, Yasha Wang, Wang Xiting, Yinghao Zhu, Liantao Ma.

### 2026

<div class='paper-box'>
  <div class='paper-box-image'>
  <div>
    <div class="badge">EMNLP 2026</div>

    <div style="display:flex; gap:10px;">
      <img src='images/paper_figures/SchemaToken_EMNLP26_v1.png'
           alt="PosterV1"
           style="width:calc(60% - 5px); height:300px; object-fit:contain;">

      <img src='images/paper_figures/SchemaToken_EMNLP26_v2.png'
           alt="PosterV2"
           style="width:calc(40% - 5px); height:300px; object-fit:contain;">
    </div>
  </div>
</div>
  <div class='paper-box-text' markdown="1">

[SchemaToken: Tokenizing Database Schemas for Efficient and Robust Text-to-SQL Linking](https://aclanthology.org/2026.emnlp-main.2019/)

EMNLP 2026

**Weibin Liao**, Jingwen Liu, Rihong Qiu, Xin Gao, Xinyu Ma, Hongxin Ding, Yue Fang, Yifan Zhu, Yuheng Huang, Junfeng Zhao, Yasha Wang.

[**Code Repository Here**](https://github.com/MrBlankness/SchemaToken) 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">KDD 2026 Oral</div><img src='images/paper_figures/HyFunc_KDD26.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[HyFunc: Accelerating LLM-based Function Calls for Agentic AI through Hybrid-Model Cascade and Dynamic Templating](https://arxiv.org/abs/2602.13665)

KDD 2026 <span style="color:red">Oral</span>

**Weibin Liao**, Jian-Guang Lou, Haoyi Xiong.

[**Code Repository Here**](https://github.com/MrBlankness/HyFunc) 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='images/paper_figures/DynaSteer_ICML26.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Search for Truth from Reasoning: A Dynamic Representation Editing Framework for Steering LLM Trajectories](http://arxiv.org/abs/2606.28589)

ICML 2026

Tianlong Wang\*, Yuhang Wang\*, **Weibin Liao\*‡**, Xin Gao, Xinyu Ma, Yang Lin, Yasha Wang, Liantao Ma.

[**Code Repository Here**](https://github.com/tianlwang/DynaSteer) 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='images/paper_figures/LearNAT_ICLR26.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[LearNAT: Learning NL2SQL with AST-guided Task Decomposition for Large Language Models](https://openreview.net/forum?id=q6kXd8Gpfj)

ICLR 2026

**Weibin Liao**, Xin Gao, Tianyu Jia, Rihong Qiu, Yifan Zhu, Yang Lin, Xinyu Ma, Junfeng Zhao, Yasha Wang.

[**Code Repository Here**](https://github.com/MrBlankness/LearNAT) 

</div>
</div>

- ``Arxiv 2026`` [Database Context Compression for Text-to-SQL on Real-World Large Databases](http://arxiv.org/abs/2606.28601), Jingwen Liu\*, **Weibin Liao\*‡**, Xin Gao, Junfeng Zhao, Yasha Wang.
- ``NeurIPS 2026`` [DiagSQL: A Diagnostic Validator for Text-to-SQL with Reward Allocation and Co-occurrence Shaping](https://openreview.net/forum?id=5TcCMJta3q), **Weibin Liao**, Bowen Cao, Dong Fang, Wai Lam.
- ``EMNLP 2026`` <span style="color:red">(Oral)</span> [The Imitation Game: When LLMs Learn to Reason Like Programs via Code-Centric Reasoning Data Synthesis](https://aclanthology.org/2026.emnlp-main.1561/), Jinyang Zhang, **Weibin Liao**, Keqin Bao, Sihang Li, Shaobo Wang, Muyang Ye, Hongxin Ding, Yue Fang, Tianyi Tang, Fei Huang, Kexin Yang, Xingzhang Ren, Dayiheng Liu.
- ``EMNLP 2026 Findings`` [EvoRubrics: Dynamic Rubrics as Rewards via Adversarial Co-Evolution for LLM Reinforcement Learning](https://aclanthology.org/2026.findings-emnlp.2273/), Hongxin Ding, Baixiang Huang, Yue Fang, **Weibin Liao**, Zheng Li, Jinyang Zhang, Zhijing Wu, Junfeng Zhao, Yasha Wang.
- ``KDD 2026`` [APEX-SQL: Talking to the data via Agentic Exploration for Text-to-SQL](https://arxiv.org/abs/2602.16720), Bowen Cao\*, **Weibin Liao\***, Yushi Sun, Dong Fang, Haitao Li, Wai Lam.
- ``ICML 2026 `` <span style="color:red">(Spotlight)</span> [The Tell-Tale Norm: $\ell_2$ Magnitude as a Signal for Reasoning Dynamics in Large Language Models](https://arxiv.org/abs/2606.06188), Jinyang Zhang\*, Hongxin Ding\*, Yue Fang\*, **Weibin Liao\***, Muyang Ye, Junfeng Zhao, Yasha Wang.
- ``ACL 2026`` [ProMed: Shapley Information Gain Guided Reinforcement Learning for Proactive Medical LLMs](https://arxiv.org/abs/2508.13514), Hongxin Ding\*, Baixiang Huang\*, Yue Fang\*, **Weibin Liao\***, Xinke Jiang, Zheng Li, Junfeng Zhao, Yasha Wang.
- ``npj Digital Medicine`` [ClinicRealm: Re-evaluating Large Language Models with Conventional Machine Learning for Non-Generative Clinical Prediction Tasks](https://arxiv.org/abs/2407.18525), Yinghao Zhu\*, Junyi Gao\*, Zixiang Wang\*, **Weibin Liao\***, Xiaochen Zheng, Lifang Liang, Miguel O Bernabeu, Yasha Wang, Lequan Yu, Chengwei Pan, Ewen M Harrison, Liantao Ma.
- ``ICLR 2026`` [ADEPT: Continual Pretraining via Adaptive Expansion and Dynamic Decoupled Tuning](https://openreview.net/forum?id=vcWDDfA4Ev), Jinyang Zhang\*, Yue Fang\*, Hongxin Ding\*, **Weibin Liao\***, Muyang Ye, Xu Chu, Junfeng Zhao, Yasha Wang.
- ``AAAI 2026`` <span style="color:red">(Oral)</span> [Toward Better EHR Reasoning in LLMs: Reinforcement Learning with Expert Attention Guidance](https://arxiv.org/abs/2508.13579), Yue Fang\*, Yuxin Guo\*, Jiaran Gao\*, Hongxin Ding\*, Xinke Jiang, **Weibin Liao**, Yongxin Xu, Yinghao Zhu, Zhibang Yang, Liantao Ma.
- ``INFFUS`` [CUPre: Cross-domain Unsupervised Pre-training for Few-Shot Cell Segmentation](https://www.sciencedirect.com/science/article/pii/S1566253525007134), **Weibin Liao**, Xuhong Li, Qingzhong Wang, Yanwu Xu, Zhaozheng Yin, Haoyi Xiong.

### 2025

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2025</div><img src='images/paper_figures/magical_neurips25.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Magical: Medical Lay Language Generation via Semantic Invariance and Layperson-tailored Adaptation](https://arxiv.org/abs/2508.08730)

NeurIPS 2025

**Weibin Liao**, Tianlong Wang, Yinghao Zhu, Yasha Wang, Junyi Gao, Liantao Ma

[**Code Repository Here**](https://github.com/tianlwang/Magical) 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2025</div><img src='images/paper_figures/tpo_iclr25.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TPO: Aligning Large Language Models with Multi-branch \& Multi-step Preference Trees](https://openreview.net/forum?id=O0sQ9CPzai)

ICLR 2025

**Weibin Liao**, Xu Chu, Yasha Wang

[**Code Repository Here**](https://github.com/MrBlankness/TPO) 

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">KDD 2025</div><img src='images/paper_figures/pai_kdd25.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Learnable Prompt as Pseudo-Imputation: Rethinking the Necessity of Traditional EHR Data Imputation in Downstream Clinical Prediction](https://dl.acm.org/doi/abs/10.1145/3690624.3709166)

KDD 2025

**Weibin Liao**, Yinghao Zhu, Zhongji Zhang, Yuhang Wang, Zixiang Wang, Xu Chu, Yasha Wang, Liantao Ma

[**Code Repository Here**](https://github.com/MrBlankness/PAI) 

</div>
</div>

- ``Arxiv 2025`` [Bridging Global Intent with Local Details: A Hierarchical Representation Approach for Semantic Validation in Text-to-SQL](https://arxiv.org/abs/2512.22744), Rihong Qiu\*, Zhibang Yang\*, Xinke Jiang\*, **Weibin Liao**, Xin Gao, Xu Chu, Junfeng Zhao, Yasha Wang.
- ``EMNLP 2025 Findings`` [Teaching LLMs to Plan, Not Just Solve: Plan Learning Boosts LLMs Generalization in Reasoning Tasks](https://aclanthology.org/anthology-files/anthology-files/pdf/findings/2025.findings-emnlp.453.pdf), Tianlong Wang\*, Junzhe Chen\*, **Weibin Liao\***, Xueting Han, Jing Bai.
- ``EMNLP 2025`` [3DS: Medical Domain Adaptation of LLMs via Decomposed Difficulty-based Data Selection](https://aclanthology.org/2025.emnlp-main.983/), Hongxin Ding\*, Yue Fang\*, Runchuan Zhu\*, Xinke Jiang, Jinyang Zhang, Yongxin Xu, **Weibin Liao**, Xu Chu, Junfeng Zhao, Yasha Wang.
- ``Electronics`` [HistoMoCo: Momentum Contrastive Learning Pre-Training on Unlabeled Histopathological Images for Oral Squamous Cell Carcinoma Detection](https://www.mdpi.com/2079-9292/14/7/1252), **Weibin Liao\***, Yifan He\*, Bowen Jiang\*, Junfeng Zhao, Min Gao, Xiaoyun Zhang.

### 2024
- ``ACM TOIS`` [RevGNN: Negative Sampling Enhanced Contrastive Graph Learning for Academic Reviewer Recommendation](https://dl.acm.org/doi/abs/10.1145/3679200), **Weibin Liao**, Yifan Zhu, Yanyan Li, Qi Zhang, Zhonghong Ou, Xuesong Li.
- ``IEEE TAI`` [MTPret: Improving X-ray Image Analytics with Multi-Task Pre-training](https://ieeexplore.ieee.org/abstract/document/10531186/), **Weibin Liao**, Qingzhong Wang, Xuhong Li, Yi Liu, Zeyu Chen, Siyu Huang, Dejing Dou, Yanwu Xu, Haoyi Xiong.
- ``MRI`` [Accurate and Robust Segmentation of Cerebral Vasculature on Four-dimensional Arterial Spin Labeling Magnetic Resonance Angiography Using Machine-learning Approach](https://www.sciencedirect.com/science/article/pii/S0730725X24001358), **Weibin Liao**, Gen Shi, Yi Lv, Lixin Liu, Xihe Tang, Yongjian Jin, Zihan Ning, Xihai Zhao, Xuesong Li, Zhensen Chen.
- ``Arxiv 2024`` [LightM-UNet: Mamba Assists in Lightweight UNet for Medical Image Segmentation](https://arxiv.org/abs/2403.05246), **Weibin Liao**, Yinghao Zhu, Xinyuan Wang, Chengwei Pan, Yasha Wang, Liantao Ma.

### 2023
- ``CMPB`` [Deep Learning based MRI Reconstruction with Transformer](https://www.sciencedirect.com/science/article/pii/S0169260723001189), Zhengliang Wu, **Weibin Liao**, Chao Yan, Mangsuo Zhao, Guowen Liu, Ning Ma, Xuesong Li.
- ``ISBI 2023`` [MCRLe: Multi-Modal Contrastive Representation Learning For Stroke Onset Time Diagnosis](https://ieeexplore.ieee.org/abstract/document/10230570/), **Weibin Liao**, Peirong Jiang, Yi Lv, Yunjing Xue, Zhensen Chen, Xuesong Li.
- ``ISBI 2023`` [A Deep-Learning-Based Framework for Automatic Segmentation and Labelling of Intracranial Artery](https://ieeexplore.ieee.org/abstract/document/10230456/), Yi Lv, **Weibin Liao**, Wenjin Liu, Zhensen Chen, Xuesong Li.
- ``ISBI 2023`` [MFR-NET: Multi-scale Feature Representation Module for 3d Cerebrovascular Segmentation](https://ieeexplore.ieee.org/abstract/document/10230701/), Yi Lv, **Weibin Liao**, Zhensen Chen, Xuesong Li.

### 2022
- ``MICCAI 2022`` [MUSCLE: Multi-task Self-supervised Continual Learning to Pre-train Deep Models for X-ray Images of Multiple Body Parts](https://link.springer.com/chapter/10.1007/978-3-031-16452-1_15), **Weibin Liao**, Haoyi Xiong, Qingzhong Wang, Yan Mo, Xuhong Li, Yi Liu, Zeyu Chen, Siyu Huang, Dejing Dou.

### 2020
- ``MICCAI-CADA 2020`` [Detect and Identify Aneurysms Based on Adjusted 3D Attention UNet](https://link.springer.com/chapter/10.1007/978-3-030-72862-5_4), Yizhuan Jia\*, **Weibin Liao\***, Yi Lv, Ziyu Su, Jiaqi Dou, Zhongwei Sun, Xuesong Li.
- ``MICCAI-CADA 2020`` [3D Attention U-net with Pretraining: A Solution to CADA-Aneurysm Segmentation Challenge](https://link.springer.com/chapter/10.1007/978-3-030-72862-5_6), Ziyu Su, Yizhuan Jia, **Weibin Liao**, Yi Lv, Jiaqi Dou, Zhongwei Sun, Xuesong Li.

# 🍳 Program Committee & Reviewer Service
- **Program Committee Member** of ICLR25/26/27, NeurIPS25/26, ARR25/26, AAAI26/27, ICML26/27, KDD26/27, WWW27
- **Reviewer** of IEEE TKDE, IEEE TDSC, ACM TOIS, INFFUS

# 🏆 Honors and Awards
- ```2026``` Nomination of Top Ten Scholars @ Peking University
- ```2026``` Excellent Scientific Research Award @ Peking University
- ```2026``` Principal's Scholarship @ Peking University
- ```2025``` National Scholarship @ Peking University
- ```2025``` Merit Student Award @ Peking University
- ```2021 & 2022``` First-Class Scholarship for Outstanding Students @ Beijing Institute of Technology
- ```2020``` Champion of the MICCAI-CADA2020 - Cerebral Aneurysm Detection Challenge
- ```2020``` Champion of the MICCAI-CADA2020 - Cerebral Aneurysm Segmentation Challenge
- ```2018``` National Second Prize of National Student Mathematical Modeling Competition
- ```2018``` Second Prize of "Minsheng Cup" Mathematical Modeling Competition
- ```2017 & 2018 & 2019``` First-Class Scholarship for Outstanding Students @ China Agricultural University
- ```2017 & 2018``` Anlifang Scholarship @ China Agricultural University

# 📖 Educations
- ```2023.09 - 2027.06 (now)``` Ph.D student, School of Computer Science, Peking University, Beijing
  - Major in *Computer Software and Theory*
  - Advisors: [Prof. Yasha Wang (王亚沙)](https://faculty.pku.edu.cn/wangyasha/zh_CN/yjfx/10532/list/index.htm)
- ```2020.09 - 2023.06``` Master, School of Computer Science & Technology, Beijing Institute of Technology, Beijing
  - Major in *Computer Science and Technology*
  - Advisors: [Prof. Xuesong Li (李雪松)](https://cs.bit.edu.cn/szdw/jsml/bssds/cd86c91f836d4eb8b2ca82c8e3ca5f68.htm)
- ```2016.09 - 2020.06``` Undergraduate, College of Information and Electrical Engineering, China Agricultural University, Beijing
  - Major in *Computer Science and Technology*
  - Advisors: [Prof. Zhenbo Li (李振波)](https://faculty.cau.edu.cn/lzb/list.htm)
  - Minor in *Mathematics and Applied Mathematics*

# 💻 Internships
- ```2021.11 - 2022.12``` [Baidu Inc.](https://research.baidu.com/), Beijing.
  - Topic: *Medical Image Analysis*
  - Worked with [Dr. Haoyi Xiong (熊昊一)](https://sites.google.com/site/haoyixiongshomepage/)
