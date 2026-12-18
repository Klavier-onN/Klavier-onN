# Hi, I'm Klavier 👋

专注 **数据分析 / 商业分析（DA / BA）与因果增长策略**，擅长将严谨的应用统计方法落地到业务指标建模、实验评估与决策优化中。

- 📊 **核心能力**：SQL 指标口径与数据对账 · RFM / Cohort 客户留存与复购分析 · A/B 实验与因果推断（CUPED / PSM / DID / Uplift） · 统计建模与可视化看板
- 🛠️ **技术栈**：`Python` (`Pandas` / `NumPy` / `SciPy` / `Scikit-learn` / `Statsmodels` / `Streamlit`) · `SQL` (`SQLite`) · `JavaScript` · `Swift / SwiftUI`

---

### 🌟 精选代表作

#### 1. 商业分析、增长实验与因果策略
| 项目 | 业务场景与核心方法 | 工程与验证亮点 |
| :--- | :--- | :--- |
| [**llm-eval-lab**](https://github.com/Klavier-onN/llm-eval-lab) | 200 题真实 **GSM8K 提示词评测**（GLM-4.7-Flash，Cluster Bootstrap +53.5pp）与 **60 对人工盲审 / 双向 LLM-as-a-Judge 审计**（25% 换序翻转、留出集校准验证） | DuckDB SQL 指标层、盲审标注页、McNemar/延迟/成本 CI 回归门禁 |
| [**incrementality-engine**](https://github.com/Klavier-onN/incrementality-engine) | 6.4 万客户真实 **Hillstrom 三臂邮件 RCT**：SRM、三种置信区间、Holm、MDE、CUPED、S/T/X/DR Uplift 与成本门槛止损决策 | 独立 DuckDB SQL 层、5 篇 ADR、纯 SVG 报告、Streamlit 面板与 114 项全绿 CI |
| [**retail-analytics**](https://github.com/Klavier-onN/retail-analytics) | 基于 UCI 54 万行电商明细的 **数据质量审计、SQLite 指标建模、Cohort 留存、RFM 分层与时间切分（OOT）复购预测** | 严格防时间泄漏 SQL、12 项全量数据对账断言、11 项单元测试、6 场景敏感性检验 |
| [**ab-causal-growth-lab**](https://github.com/Klavier-onN/ab-causal-growth-lab) | **A/B 实验**（CUPED 方差缩减 / Delta Method）、**观测因果推断**（PSM / AIPW / DID）与 **DML Uplift ROI 策略优化** | 端到端模块化流水线、`SQL` + `pytest` + `Streamlit` 交互看板 |
| [**housing-price-sync**](https://github.com/Klavier-onN/housing-price-sync) | 基于国家统计局（NBS）官方数据的 **70 城新房与二手房价格联动方向分析** | `Python` + `SQLite` 数据管线与多维度对比分析 |
| [**cate-uplift-lab**](https://github.com/Klavier-onN/cate-uplift-lab) | 非随机干预与高维协变量下的 **异质处理效应（CATE）与 Uplift 排序评估**（8 种估计器 + Cinelli-Hazlett 敏感性分析） | 识别假设诊断（Positivity / SMD / ESS）、61 项单元测试 |

#### 2. 应用统计、精算定价与不确定性量化
| 项目 | 核心方法与验证 |
| :--- | :--- |
| [**actuarial-pricing-lab**](https://github.com/Klavier-onN/actuarial-pricing-lab) | 67.8 万张法国车险保单频率-严重度建模（DuckDB SQL 对账、Poisson/NB×Gamma、Tweedie、CatBoost+SHAP、GPD 尾部风险与[在线交互看板](https://klavier-onn.github.io/actuarial-pricing-lab/reports/dashboard.html)） |
| [**regression-diagnostics**](https://github.com/Klavier-onN/regression-diagnostics) | 纯 `NumPy` QR 分解手写 OLS 诊断引擎（VIF / Cook's D / BP / RESET / HC3 稳健标准误）与 800 次蒙特卡洛覆盖率验证 |
| [**spatiotemporal-conformal-uq**](https://github.com/Klavier-onN/spatiotemporal-conformal-uq) | 时空分布偏移与重尾噪声下的 **Conformal Prediction** 可复现基准（含 `uv` 锁定、GitHub Actions CI、`ruff` / `mypy`） |

#### 3. 产品与工程落地（加分项）
| 项目 | 简介 |
| :--- | :--- |
| [**cloud-iii-audio-lab**](https://github.com/Klavier-onN/cloud-iii-audio-lab) | HyperX Cloud III macOS 音频应用（SwiftUI + Core Audio + 本地 DTS 桥接），支持 3D 交互展示并提供正式 Release 安装包 |
| [**final-exam-quiz-kit**](https://github.com/Klavier-onN/final-exam-quiz-kit) | 离线多科目刷题训练站 + AI 题库提取 Skill（支持一键导入自定义 JSON 题库） |
