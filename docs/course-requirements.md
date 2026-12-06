# Course requirements and where they are met

This map connects the course requirements (`ml_Project.pdf`, slides 8–12) to the final notebook, [`notebooks/01_metabolic_risk_prediction.ipynb`](../notebooks/01_metabolic_risk_prediction.ipynb). Section numbers refer to the final notebook.

## Mandatory technical requirements

| Requirement (course slides) | Where it is met |
| --- | --- |
| Clear decision, target and someone who uses the prediction | Notebook introduction; Sections 1.2 and 8.1 |
| At least 5,000 rows and 10 features after cleaning; real data with a documented source and license | 1.1–1.2, 2.1–2.2 (7,752 rows after removing two duplicates), 8.3 |
| A split that mimics use; the test set locked and opened once | 2.2 (stratified 70/10/20, seed 42, saved to `data/processed/`), 6.2c (choices frozen), 6.3 (test opened once) |
| No leakage: every learned step inside a Pipeline fitted on training folds; every feature available at prediction time | 2.1 (allowed inputs; labs and target components excluded), 3.2, 4.2.1, 5.2–5.3 |
| Baselines: a naive model and a regularized linear model; every gain reported against them | 3.1–3.3, 4.3 |
| At least three model families, one of them GBDT; structured search inside CV with the same split for every model | 4.2.1–4.2.4 (logistic regression, Random Forest, LightGBM) |
| A metric that fits the decision; a threshold from cost or budget on validation; test results with an uncertainty interval | 6.1 (Recall@20%, written before use), 6.2 (frozen 20% cut-off), 6.3 (bootstrap 95% intervals) |
| Global SHAP and three explained local cases | 7.1.1–7.1.3 |
| Error analysis by subgroup | 3.4 (validation, by age), 7.2 (test, by age, gender, ethnicity, diet availability; label sensitivity) |
| At least one unsupervised layer that serves the question | 5.2 (PCA, not chosen), 5.3 (Isolation Forest anomaly score, chosen), 5.4 |
| Reproducibility: locked dependencies, fixed seed, end-to-end run with Run All | 0.1–0.2, 8.4, 8.7 (about 15 minutes on Colab CPU); `pyproject.toml` and `uv.lock` |

## Deliverables

| Deliverable | Where |
| --- | --- |
| GitHub repository with README, run instructions and dependency file | This repository ([README](../README.md), `pyproject.toml`, `uv.lock`) |
| Main notebook with saved outputs, readable without running | `notebooks/01_metabolic_risk_prediction.ipynb` and the [Colab notebook](https://colab.research.google.com/drive/1Xh2bU64ColD2aZduVLdhDOebegpL8rPk) |
| Report (up to six pages, ending with a model card) | `reports/` |
| Slides for a ten-minute talk | `reports/` |
| README section on AI-tool use | [README, "Use of AI Tools"](../README.md#use-of-ai-tools) |
| Bonus: small deployment | 8.6, [hosted demo](https://huggingface.co/spaces/Leanne89/metabolic-risk-demo) |

## Differences from the proposal

- The proposal names logistic regression and Random Forest. Slide 8, item 4 requires three families including GBDT, so LightGBM was added (4.2.4).
- Slide 9, item 8 allows dimensionality reduction, clustering or anomaly detection. Both PCA and an anomaly score were assessed; the anomaly score was chosen (5.4). See [the planning note](unsupervised-plan.md).
- F2 was dropped: the decision is a fixed referral budget (20 calls per 100 adults), not a probability threshold, so recall and precision at that budget are the relevant measures (6.1).
- The final model is LightGBM with age and BMI only, chosen by the rule written in Section 6.1 before the test set was opened.
