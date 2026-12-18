<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/weyoung-open-lab/.github/main/profile/brand/header-dark.png">
    <img src="https://raw.githubusercontent.com/weyoung-open-lab/.github/main/profile/brand/header-light.png" alt="未泱 · we young · We Young Open Lab" width="100%">
  </picture>
</h1>

<p align="center">
  <a href="#nivra">Nivra · 离线 AI</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#axiom-agent">Axiom · 桌面智能体</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#publications--已发表论文">Publications · 论文</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#standalone-projects--独立项目">Projects · 项目</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#datasets--数据集">Datasets · 数据</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#team-and-contact--团队与联系">Contact · 联系</a>
</p>

We Young Open Lab studies intelligent systems and applied AI across robotics, esports analytics, quantitative finance, healthcare, and explainable machine learning.

未泱开放实验室关注智能系统与应用人工智能。这里汇集实验室及合作团队的研究论文、独立项目和公开数据集。

## [Nivra](https://github.com/weyoung-open-lab/Nivra)

<a href="https://github.com/weyoung-open-lab/Nivra"><img align="left" src="https://raw.githubusercontent.com/weyoung-open-lab/Nivra/model-v1.0.0/assets/nivra.png" width="52" height="52" alt="Nivra"></a>

**免费开源的离线 AI 工作室 · Windows / macOS**<br>
装好模型，断网也能读图、整理文档、写代码、生成图片和 5–10 秒短片。

| 评测 | Nivra 9B · 16 GB Mac | GPT-4o · 2024-11-20 |
| --- | --- | --- |
| HumanEval 编程 | 首答 88.4% → 复核 **95.1%** | [90.2%](https://github.com/openai/simple-evals/blob/652c89d0ca9df547706735883097e9537d40dc47/README.md#benchmark-results) |
| AIME 2024 数学 | 原型长推理 **30.0%** | [13.1%](https://openai.com/index/gpt-4-1/) |

Mac 工程版复核时会运行代码。GPT-4o 为历史参考，测试条件不同。公开 Windows 版 9B 通过 **43/44** 个编程用例，AIME 默认模式为 0/30。

**[免费下载](https://github.com/weyoung-open-lab/Nivra/releases/tag/model-v1.0.0)**　·　[源代码](https://github.com/weyoung-open-lab/Nivra)　·　[完整评测](https://github.com/weyoung-open-lab/Nivra#benchmarks)　·　[图片与视频](https://github.com/weyoung-open-lab/Nivra#samples)

## [Axiom Agent](https://github.com/weyoung-open-lab/Axiom)

<a href="https://github.com/weyoung-open-lab/Axiom"><img align="left" src="https://raw.githubusercontent.com/weyoung-open-lab/Axiom/main/assets/axiom.png" width="52" height="52" alt="Axiom Agent"></a>

**桌面 AI 智能体 · Apple 芯片 Mac · macOS 13.5 及以上**<br>
在项目文件夹里查找代码问题、核对论文图表、汇总文档，也能在本机生成图片和视频，用微信跟进任务。

| 本地模型 | 工具调用评测（BFCL 子集） | 请求耗时中位数 | 文件任务 |
| --- | ---: | ---: | ---: |
| Qwen3.5 4B | 729/840 | **8.49 秒** | 50/50 |
| Qwen3.5 9B | **735/840** | 14.58 秒 | 50/50 |

评测在 16 GB 内存的 M4 Mac 上完成。安装包包含智能体运行时，模型需另行配置，可使用本地模型或连接云端服务。

**[下载 Mac 版](https://github.com/weyoung-open-lab/Axiom/releases/latest)**　·　[中文指南](https://github.com/weyoung-open-lab/Axiom/blob/main/README.zh-CN.md)　·　[完整评测](https://github.com/weyoung-open-lab/Axiom/tree/main/benchmarks/2026-12-17)　·　[图片与视频](https://github.com/weyoung-open-lab/Axiom/tree/main/assets/studio)

## Publications · 已发表论文

### 2026

- **[EGSO: an eikonal-guided swarm optimization paradigm with a provably local-minima-free navigation field for path planning](https://link.springer.com/article/10.1007/s44443-026-01514-8)**<br>
  Zhang et al. · *Journal of King Saud University Computer and Information Sciences* · [Code](https://github.com/zhangx1ang03620/EGSO-PathPlanning)

- **[Learning Player Habits from Professional Counter-Strike 2 Demos for Physically Consistent, Cross-Era Match Simulation](https://journals.weyoungpress.com/jgti/en/article/view/14)**<br>
  Yuan et al. · *Journal of Games, Technology & Interaction* · [Code](https://github.com/weyoung-open-lab/cs2-dream-match)

- **[BBAQ-MAS: a target-asymmetric multi-specialist model for robust tabular ranking](https://link.springer.com/article/10.1007/s44443-026-01425-8)**<br>
  Jiang et al. · *Journal of King Saud University Computer and Information Sciences* · [Code](https://github.com/weyoung-open-lab/bull-bear-mas-ashare)

- **[When More Metrics Do Not Improve Faithfulness Assessment: A Document-Level Evaluation of AI-Generated News Summaries](https://ojs.apspublisher.com/index.php/jaet/article/view/1811)**<br>
  Chen et al. · *Journal of Advances in Engineering and Technology*

- **[Beyond correlation: a survey on causal inference for dynamics-aware perception and introspective decision-making in robotics](https://link.springer.com/article/10.1007/s11071-026-12695-2)**<br>
  Cai et al. · *Nonlinear Dynamics (Review)*

- **[EEFOLLM: LLM-guided reward shaping for electric eel foraging optimization in robot path planning](https://link.springer.com/article/10.1007/s44443-026-00955-5)**<br>
  Yuan et al. · *Journal of King Saud University Computer and Information Sciences* · [Code](https://github.com/weyoung-open-lab/EEFOLLM)

- **[Toward edge-intelligent consumer robots: a decoupled RL–LLM architecture for robust navigation under partial observability](https://link.springer.com/article/10.1007/s44443-026-00870-9)**<br>
  Cai et al. · *Journal of King Saud University Computer and Information Sciences* · [Code](https://github.com/weyoung-open-lab/Decoupled-Dual-Brain-Nav) · [Upstream](https://github.com/Yule-Cai/Decoupled-Dual-Brain-Nav)

- **[PaperOrchestrator: An LLM-Orchestrated multi-agent pipeline for automated end-to-end scientific paper writing](https://link.springer.com/article/10.1007/s44443-026-00708-4)**<br>
  Yuan et al. · *Journal of King Saud University Computer and Information Sciences* · [Code](https://github.com/weyoung-open-lab/Paper-Orchestrator)

- **[TAGNet: Temporal Attention Graph Network for Defensive Tactical Pattern Recognition in Professional Counter-Strike 2](https://doi.org/10.1109/TG.2026.3745970)**<br>
  Zhang et al. · *IEEE Transactions on Games (Early Access)* · [Code](https://github.com/weyoung-open-lab/TAGNet-CS2) · [Upstream](https://github.com/zhangx1ang03620/TAGNet-CS2)

## Standalone projects · 独立项目

- **[Visperative（视择）](https://jiahaoyuan82-sudo.github.io/Visperative/)**<br>
  Experience-driven gait adaptation for humanoid robots · 基于经验的人形机器人步态自适应 · [Paper (PDF)](https://jiahaoyuan82-sudo.github.io/Visperative/Visperative_Paper.pdf)

- **[Integrated Risk Assessment for Wind Farms](https://github.com/weyoung-open-lab/Integrated-Risk-Assessment-Windfarm)**<br>
  Machine learning and SHAP for load-shedding and infrastructure risk analysis · 风电集群负荷损失与基础设施风险评估

- **[Hierarchical Bilateral Retinal Modelling](https://github.com/weyoung-open-lab/hierarchical-bilateral-retinal-modelling)**<br>
  Bilateral retinal image modelling with synthetic examples and aggregate results · 双眼眼底影像建模

- **[ASD Companion System](https://github.com/weyoung-open-lab/asd-companion-system)**<br>
  Simulation-first companion robot with perception, policy, and walkthrough demos · ASD 陪伴机器人仿真与演示

- **[Explainable Bank Marketing](https://github.com/weyoung-open-lab/Optimizing-Bank-Marketing-Campaigns-with-Explainable-Machine-Learning)**<br>
  Deposit-subscription prediction and SHAP analysis for contact prioritization · 银行营销预测与可解释分析

## Datasets · 数据集

- [CS2 S-Tier Demos](https://github.com/weyoung-open-lab/cs2-s-tier-demos) · Parsed professional match demos for esports research. [Downloads](https://github.com/weyoung-open-lab/cs2-s-tier-demos/releases)
- [Multimodal Classroom Teaching Quality Dataset](https://www.kaggle.com/datasets/weyoungopenlab/multimodal-classroom-teaching-quality-dataset) · Classroom teaching evaluation data released by the lab. [Study using the dataset](https://link.springer.com/article/10.1007/s44163-026-02114-1)

## Team and contact · 团队与联系

- Chunhong Yuan ([coralr-1](https://github.com/coralr-1))
- Tianshi Wei ([whynotEm](https://github.com/whynotEm))
- [Liu94330](https://github.com/Liu94330)
- Yule Cai ([Yule-Cai](https://github.com/Yule-Cai))

For research collaboration, email [yuanchunhong5@gmail.com](mailto:yuanchunhong5@gmail.com).

未泱开放实验室隶属杭州未泱纪元科技有限公司。
