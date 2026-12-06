# NHANES Metabolic Risk Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Xh2bU64ColD2aZduVLdhDOebegpL8rPk)

Final course project by Leanne Salto and Shai Mataraso (TCDS27, Advanced Data Science). We test whether diet and physical-activity questions help a preventive health program decide whom to call first for follow-up screening, beyond demographics and BMI, when it can make 20 calls per 100 adults.

**Status: complete.** All chapters (0–8) are implemented, and the notebook runs from top to bottom in about 15 minutes on a standard Colab CPU runtime.

## Project links

| What | Where |
| --- | --- |
| Main notebook (Colab, the version we present) | [NHANES Submission final](https://colab.research.google.com/drive/1Xh2bU64ColD2aZduVLdhDOebegpL8rPk) |
| Same notebook in this repository, with saved outputs | [`notebooks/01_metabolic_risk_prediction.ipynb`](notebooks/01_metabolic_risk_prediction.ipynb) |
| Hosted demo (bonus) | [Who gets called first? (Hugging Face Space)](https://huggingface.co/spaces/Leanne89/metabolic-risk-demo) |
| Report and slides | [Report](reports/Metabolic_risk_report.docx) · [Slides](reports/Metabolic_Risk_Final.pptx) |
| Work plan and section owners (Hebrew) | [`docs/work-plan.md`](docs/work-plan.md) |
| Course requirements mapped to notebook sections | [`docs/course-requirements.md`](docs/course-requirements.md) |

The notebook can be read from top to bottom without running it; every output is saved.

## Answer in brief

- **Research question:** do diet and physical-activity questions improve who is reached at 20 calls per 100 adults, beyond demographics and BMI? **No.** Adding a one-day diet recall, the activity questions or both changed Recall@20% on the internal test by less than about half a point, and every 95% bootstrap interval included zero (Sections 6.3.2 and 8.1.1).
- **Recommendation:** a two-question intake form (age, plus height and weight for BMI) scored by the frozen LightGBM model, calling the top 20% by predicted risk. On the internal test this reaches 34.3% of at-risk adults (about 17 per 100 calls, against about 10 with random calls), about 85% of what a perfect ranking could reach (Sections 6.3–6.4 and 8.1.2).
- **Main limits:** one NHANES release without survey weights, a label that includes blood pressure that is not in the data, BMI measured here but self-reported in practice, and weaker reach among at-risk men and Non-Hispanic Asian adults (Section 8.2).

## Workflow

| Chapter | What it does |
| --- | --- |
| 0 Setup and Reproducibility | Installs and imports, fixed seed (42), paths, package-version check |
| 1 Data Loading and Verification | Loads the three Kaggle CSVs and checks shapes, IDs and labels |
| 2 Data Quality and Exploratory Analysis | Leakage and codebook rules, removal of two exact duplicates, a stratified 70/10/20 split saved to `data/processed/` (5,425 / 776 / 1,551 rows), EDA on the training set only |
| 3 Baseline Pipeline | Naive baseline and regularized logistic regression on seven baseline inputs; first validation errors by age |
| 4 Model and Feature Set Comparison | Logistic regression, Random Forest and LightGBM (GBDT), tuned inside the same 5-fold CV, on four input sets: baseline, + diet, + activity, + both |
| 5 Fewer Inputs and Unsupervised Learning | Permutation importance and a shorter form; PCA on the diet inputs (not chosen) and an Isolation Forest anomaly score on diet reports (the chosen unsupervised layer: it flags implausible reports but did not improve the models) |
| 6 Validation and Final Evaluation | Selection rule written before the test, referral and calibration on validation, choices frozen, internal test opened once with bootstrap intervals |
| 7 Interpretation and Error Analysis | Global SHAP, a decision map, three local cases, errors by subgroup and label-sensitivity checks |
| 8 Conclusions and Submission | Answer and recommendation, limitations, references and license, reproducibility checks, Kaggle submission file, hosted demo, team roles and runtime |

Every learned step (imputation, scaling, encoding, PCA and the diet anomaly score) is fitted inside a scikit-learn `Pipeline` on training folds only. The internal test set was used once, after the choices were frozen in Section 6.2.

## How to run

### Colab (recommended, about 15 minutes on CPU)

1. Open the [Colab notebook](https://colab.research.google.com/drive/1Xh2bU64ColD2aZduVLdhDOebegpL8rPk) and choose **Runtime → Run all**. No GPU, sign-in or API key is needed.
2. The first code cell (Section 0) installs `gdown`, downloads a ZIP of this repository from a shared Google Drive link and extracts it under `/content/`. The three input CSVs are in `data/raw/` inside that ZIP.
3. Outputs are written inside the runtime: figures to `reports/figures/`, tables to `reports/tables/`, the Kaggle file to `reports/submission.csv` and the demo model to `reports/model/demo_model.json`. Table 8.7b reports the runtime by chapter and in total.

### Local

Install Python 3.12 and [uv](https://docs.astral.sh/uv/getting-started/installation/). In a terminal at the repository root:

```shell
uv sync --locked
uv run jupyter lab notebooks/01_metabolic_risk_prediction.ipynb
```

The environment is defined by `pyproject.toml`, `.python-version` and `uv.lock`. The setup cell was written for Colab: it downloads the data ZIP and uses `/content/` paths. For a local run, set `PROJECT_ROOT` in that cell to the repository root and skip the download lines; the input CSVs are already in `data/raw/`.

## Repository structure

```text
.
├── README.md
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
├── ai-logs/                         # AI-tool logs (see "Use of AI Tools")
│   ├── claude-transcript.pdf
│   └── cursor-project-structure.md
├── data/
│   ├── README.md
│   ├── manifest.json                # shapes and SHA-256 hashes of the input CSVs
│   ├── raw/                         # train.csv, test.csv, sample_submission.csv
│   └── processed/                   # split assignment, written by Section 2.2
├── docs/
│   ├── work-plan.md                 # Hebrew work plan and section owners
│   ├── data-dictionary.md
│   ├── course-requirements.md
│   └── unsupervised-plan.md
├── notebooks/
│   └── 01_metabolic_risk_prediction.ipynb
├── src/
│   └── metabolic_risk/              # placeholder; all code lives in the notebook (see its README)
└── reports/
    ├── README.md
    ├── Metabolic_risk_report.docx   # final report
    ├── Metabolic_Risk_Final.pptx    # slides
    ├── figures/                     # written by the notebook
    └── tables/                      # written by the notebook
```

## Use of AI Tools

AI tools were used to refine the writing, find relevant sources, clarify data science concepts, and assist with implementing the analysis workflow.

In addition, AI tools helped write and debug notebook code (data checks, pipelines, tuning, evaluation, figures and table formatting), solve Colab and GitHub setup problems, plan the work and its division, and draft the report and presentation style and notes. All AI-assisted code was reviewed and run by us, and we can explain every line.

### Leanne

- **ChatGPT** — shared conversations:
  - [Project planning: metabolic risk model](https://chatgpt.com/share/6b144f63-cebc-83eb-b81f-77ec35faaa08)
  - [Environment-check code (Section 0.1)](https://chatgpt.com/share/6b144f5b-6d44-83eb-89c1-fc7d3b743a91)
  - [Baseline models and table formatting (Chapter 3)](https://chatgpt.com/share/6b144f2e-6258-83eb-b706-c1cf4c07914f)
  - [Planning a section and splitting it into subgroups](https://chatgpt.com/share/6b144eec-cbcc-83eb-ade4-08d34a1df242)
  - [Linking a Colab notebook to GitHub](https://chatgpt.com/share/6b144f23-a68c-83eb-8a0f-97954a1d8708)
  - [Solving a Colab issue](https://chatgpt.com/share/6b144f15-6f60-83eb-ac66-31674975392b)
- **Claude** — [shared conversation: project planning](https://claude.ai/share/eeb61c59-13ee-4ce9-b3c9-1893a0992b80). Claude also edited this repository's documentation; those commits are marked `Co-Authored-By: Claude`.

### Shai

- **Claude** — helped write the notebook code and conclusions for Chapters 6–8, the Chapter 6 and 7 explanation documents, the Chapter 7 plan, the report draft and its merge, and the presenter notes. Full transcript: [`ai-logs/claude-transcript.pdf`](ai-logs/claude-transcript.pdf).
- **Cursor** (Grok Build agent) — set up the folder structure, then helped with the EDA code and explanations (Sections 2.3–2.4), the hyperparameter-tuning code for Random Forest, logistic regression and LightGBM (Sections 4.2.2–4.2.4), and the redesign of their figures and notes. Log: [`ai-logs/cursor-project-structure.md`](ai-logs/cursor-project-structure.md).
- **ChatGPT** — earlier notebook code. Shared conversations: [conversation 1](https://chatgpt.com/s/cx_6b14429075288191842ef69ff1d09999), [conversation 2](https://chatgpt.com/s/cx_6b14428605ac8191a512ce3d524b412d).

## Data, license and sources

- Data: processed CDC NHANES data from Kaggle's [AHOE Metabolic Risk Benchmark](https://www.kaggle.com/competitions/ahoe-metabolic-risk-benchmark/data), listed under CC0 1.0. Kaggle labels it "NHANES 2019–2020", but the files match the NHANES 2017–March 2020 pre-pandemic release (Section 8.3.2).
- 7,754 labeled rows in `train.csv` (7,752 after removing two exact duplicates) and 1,939 unlabeled rows in `test.csv`. IDs restart at zero and are not NHANES participant IDs.
- Blood pressure is part of the target definition but is not in the CSVs, so we used the labels supplied by Kaggle (Section 8.3.3).
- Full references, license notes and the CDC codebooks are in Section 8.3 of the notebook and in [`docs/data-dictionary.md`](docs/data-dictionary.md).
- [Kaggle competition description](https://www.kaggle.com/competitions/ahoe-metabolic-risk-benchmark/overview/description)
- [CDC NHANES physical activity codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_PAQ.htm)

This repository does not grant a separate data or code license.
