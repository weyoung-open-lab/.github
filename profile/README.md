<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/weyoung-open-lab/.github/main/profile/brand/header-dark.png">
    <img src="https://raw.githubusercontent.com/weyoung-open-lab/.github/main/profile/brand/header-light.png" alt="未泱 · we young · We Young Open Lab" width="100%">
  </picture>
</h1>

<p align="center">
  <a href="#nivra">Nivra · 离线 AI</a>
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

<a href="https://github.com/weyoung-open-lab/Nivra"><img align="left" src="https://raw.githubusercontent.com/weyoung-open-lab/Nivra/v1.1.0/assets/nivra.png" width="62" height="62" alt="Nivra"></a>

**离线 AI 创作工作室 · Offline AI workspace**　 Windows 1.1 · macOS 1.0<br>
Read documents, write code and generate images or short videos locally. Once the components are installed, you can work offline.

Windows 版可按电脑配置选择 Qwen3.5 2B、4B 或 9B。实测中，4B 编程单题中位耗时最短，9B 通过的用例最多。三档在 AIME 2024 默认模式下均为 0 / 30。完整记录列出失败案例、样片及 GPT-4o、初代 Claude 3 Opus 和 Gemini 1.5 Pro 的历史参考，测试条件有差异。

| Windows · CPU / 参考 | 2B | 4B | 9B | GPT-4o · 2024-11-20 |
| --- | ---: | ---: | ---: | --- |
| Python 用例通过数 · Cases passed | 9 / 44 | 34 / 44 | **43 / 44** | 未跑同题 |
| 单题中位耗时 · Median time | 164.5 s | **42.8 s** | 110.7 s | 无同机数据 |
| AIME 2024 | 0 / 30 | 0 / 30 | 0 / 30 | [13.1%](https://openai.com/index/gpt-4-1/) |

**[完整评测 · Benchmarks](https://github.com/weyoung-open-lab/Nivra#benchmarks)**　·　[Windows](https://github.com/weyoung-open-lab/Nivra/releases/tag/v1.1.0)　·　[macOS](https://github.com/weyoung-open-lab/Nivra/releases/tag/v1.0.0)　·　[下载离线报告 · HTML](https://github.com/weyoung-open-lab/Nivra/releases/download/v1.1.0/Nivra-1.1.0-GPT-4o-Report.html)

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
