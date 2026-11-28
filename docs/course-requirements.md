# Course requirements and project scope

The current request is to prepare a workspace, README, a Markdown-only notebook scaffold and a Hebrew work plan in a separate branch and PR. It does not request implementation of the analysis. Instructions in attached course materials are recorded as requirements for the students' eventual submission.

## Source roles

| Supplied material | Role in this workspace |
| --- | --- |
| Metabolic_Risk_Project_Proposal for AI.docx | Research question, intended use, supplied target, 70/10/20 split, logistic regression and Random Forest |
| NHANES_Metabolic_Risk_Variables_HE_updated.docx | Predictor groups, exclusions, special codes and label limitations |
| NHANES_Project_Structure.docx | Starting folder and notebook outline; adapted for explicit ownership of every section |
| ml_Project.pdf | Course requirements and final deliverables |
| ahoe-metabolic-risk-benchmark.zip | Verified CSV inventory and schema metadata; raw records remain local |

## Course requirements mapped to future notebook work

| Requirement in the supplied course PDF | Notebook sections |
| --- | --- |
| Clear decision, target and justified split | 1.1, 2.1–2.2 |
| At least 5,000 usable rows and 10 features after cleaning, real documented data and permitted use | 1.2, 2.1–2.4, 8.3 |
| Locked test; all learned steps fitted only on training folds | 2.2, 3.2, 4.2.1, 5.1–5.3, 6.3 |
| Naive and regularized linear baselines | 3.1–3.3 |
| At least three model families, including GBDT; structured tuning inside CV | 4.2.1–4.2.3 |
| Decision-aligned metrics and a validation-derived threshold from costs or budget; test uncertainty | 6.1–6.4 |
| Global SHAP and three explained local cases | 7.1 |
| Subgroup error analysis | 7.2–7.3 |
| Useful unsupervised layer: dimensionality reduction, clustering or anomaly detection | 5.2–5.4 |
| Locked dependencies, fixed seed and reproducible final run | 0.1–0.2, 8.6 |
| English code, notebook narrative and documentation | English README, notes and future analysis; bilingual section titles and Hebrew work plan are an explicit user-requested exception |
| Main notebook readable top to bottom with saved outputs | 3.3 and final 8.6; the present file is only a scaffold |
| Report up to six pages, no appendices, ending with a model card | 8.4 |
| Ten-minute talk and five-minute questions | 8.5 |
| Full run within 30 minutes on CPU or Colab | 4.2.1, 8.6; to verify after implementation |
| AI-use disclosure and attribution of reused material | README, 8.3 |

## Differences from the proposal

The proposal names logistic regression and Random Forest. Course slide **8/13**, item **4**, requires three model families including GBDT, so the user approved adding GBDT. LightGBM is the planned implementation; the course does not name that library.

Course slide **9/13**, item **8**, permits dimensionality reduction, clustering or anomaly detection, provided the layer serves the question. It does not mandate PCA. The user asked to compare PCA suitability with anomaly detection based on the supplied data; see [the planning note](unsupervised-plan.md).

The proposal describes validation permutation importance, whereas the course requires learned feature selection inside training folds. Section 5.1 therefore plans selection within training CV, with validation reserved for comparing the resulting candidates.

The proposal suggests F2 for a threshold. Sections 6.1–6.2 add an explicit referral-capacity rule to meet the course's decision-based threshold requirement, retaining F2 as a secondary analysis.

## Finding the relevant slides

The PDF contains repeated stages of slides and inconsistent page labels. Use the printed slide numbers and headings:

- **8/13 — Mandatory Technical Requirements (1/2)**, item 4. All four items are visibly present on physical PDF page 27.
- **9/13 — Mandatory Technical Requirements (2/2)**, item 8. All items and the reproducibility line are visibly present on physical PDF page 32.
- **10/13 — What You Submit**, for the deliverables and language requirement.

The course PDF also refers to a full requirements document on the course site that was not supplied. Proposal approval and the authoritative deadlines remain to be checked by the students in Moodle; no instructor approval is inferred here.

The course dates shown are a 2 December checkpoint and a 6 December final presentation. The initial workspace does not imply that any checkpoint analysis or final deliverable has already been completed.
