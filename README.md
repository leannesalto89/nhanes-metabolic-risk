# NHANES Metabolic Risk Prediction

Workspace for Leanne and Shai's course project. We will test whether diet and physical activity add predictive value beyond demographics and BMI when identifying adults who meet the supplied metabolic-risk definition at the survey visit. If they help, we will test whether fewer original intake questions retain the gain.

**Current status.** The [working Colab notebook](https://colab.research.google.com/drive/1KVMrAsjPERflByIa-fH9qzIcKOEx31xw) contains the introduction, setup checks, and CSV inventory. Data cleaning, split creation, model training, and final evaluation are planned. This branch contains the Markdown notebook scaffold and the three input CSVs in `data/raw/`.

Start with [the Hebrew work plan — חלוקת עבודה בעברית](docs/work-plan.md) and the [notebook scaffold](notebooks/01_metabolic_risk_prediction.ipynb). The scaffold and work plan use the same numbered headings and owners. The work plan records each task’s prerequisites and deliverables.

## Research and evaluation plan

- Compare a training-prevalence naive baseline and regularized logistic regression, Random Forest and GBDT (planned implementation: LightGBM).
- Compare four input sets before encoding: baseline (7), baseline plus diet (13), baseline plus activity (12), and all three groups (18). Compare each extension against its own model-family baseline using the same records and folds.
- Use a persistent stratified 70/10/20 split of the labeled file with seed 42, after documenting duplicates. Fit learned preprocessing, feature selection and unsupervised transformations inside training folds only.
- Report ROC-AUC and average precision. Use top-k ranking with a primary capacity of 20 calls per 100 adults and check capacities of 10 and 30 on validation. Compare recall and precision at the same capacity, and report subgroup errors and selection rates by age using the overall ranking. Evaluate the frozen primary rule on the locked internal test. F2 is a secondary check.
- Assess a diet-only anomaly score and PCA as candidate unsupervised layers. The [planning note](docs/unsupervised-plan.md) explains why an anomaly score currently has priority for further validation. Do not automatically remove unusual records.
- Include SHAP, three local explanations, prespecified subgroup errors and limitations.

The target describes current status under a competition rule, rather than future disease onset. Blood pressure is part of the documented label definition but is unavailable in the CSVs, so the supplied labels cannot be reconstructed fully. See the [data dictionary](docs/data-dictionary.md).

## Folder structure

```text
.
├── README.md
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
├── data/
│   ├── README.md
│   ├── manifest.json
│   ├── raw/                         # input CSVs tracked on this branch
│   └── processed/                   # future split assignments, ignored
├── docs/
│   ├── work-plan.md                 # Hebrew assignments and dependencies
│   ├── data-dictionary.md
│   ├── course-requirements.md
│   └── unsupervised-plan.md
├── notebooks/
│   └── 01_metabolic_risk_prediction.ipynb
├── Source/
│   └── metabolic_risk/              # empty placeholder for future shared code
└── reports/
    ├── README.md
    ├── figures/
    └── tables/
```

## Open the workspace

Install Python 3.12 and [uv](https://docs.astral.sh/uv/getting-started/installation/). In a terminal at the repository root:

```shell
uv sync --locked
uv run jupyter lab notebooks/01_metabolic_risk_prediction.ipynb
```

The environment is defined by `pyproject.toml`, `.python-version` and the generated `uv.lock`. The source directory is intentionally empty and this is an environment-only uv project, not an installable project package. Opening the notebook works without raw data because it contains only Markdown.

For Colab, make the project folder and the three CSVs under `data/raw/` available to the runtime before running the setup cell. See [data/README.md](data/README.md) for the file inventory. Section 0.1 checks Colab package versions against the recorded Colab environment and saves `reports/tables/environment_and_paths.csv`. The local setup above uses `uv.lock`. The final delivery must support Run All or one-command execution within 30 minutes on CPU or Colab, with outputs saved.

## Collaboration

Follow each section's handoff in [docs/work-plan.md](docs/work-plan.md). Work on separate branches and change your assigned notebook cells; coordinate notebook edits to avoid JSON merge conflicts. Each partner reviews the other's outputs and understands the complete project. Keep generated data, row-level predictions, and local credentials out of Git.

## AI usage

The course allows AI tools if their use is documented. Logs are in `ai-logs/`.

### Shai

- **Claude:** helped write the notebook code and conclusions for Chapters 6–8, the Chapter 6 and 7 explanation documents, the Chapter 7 plan, the report draft and its merge, and the presenter notes. Full transcript: `ai-logs/claude-transcript.pdf`.
- **Cursor** (the Grok Build agent): set up the folder structure, then helped with the EDA code and explanations (Sections 2.3–2.4), the hyperparameter tuning code for Random Forest, logistic regression and LightGBM (Sections 4.2.2–4.2.4), and the redesign of their figures and notes. Log: `ai-logs/cursor-project-structure.md`.
- **ChatGPT:** used for earlier notebook code. Shared conversations: [conversation 1](https://chatgpt.com/s/cx_6b14429075288191842ef69ff1d09999), [conversation 2](https://chatgpt.com/s/cx_6b14428605ac8191a512ce3d524b412d).

### Leanne

> **TODO (Leanne):** list the AI tools you used, what each was used for, and links or logs.

The authors reviewed and ran all AI-assisted code and can explain every line.


## Requirements and sources

The [course requirements map](docs/course-requirements.md) distinguishes the proposal from additional course requirements. The proposal names logistic regression and Random Forest; the course's slide 8, item 4 requires at least three families including GBDT. Slide 9, item 8 requires a useful unsupervised layer and allows dimensionality reduction, clustering or anomaly detection; PCA specifically is not mandatory.

Planning used the supplied proposal, project-structure document, updated Hebrew variable dictionary, course PDF and data archive. Original Word/PDF files are retained outside this repository.

- [Kaggle competition description](https://www.kaggle.com/competitions/ahoe-metabolic-risk-benchmark/overview/description)
- [Kaggle data and access terms](https://www.kaggle.com/competitions/ahoe-metabolic-risk-benchmark/data)
- [CDC NHANES physical activity codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_PAQ.htm)
- [Additional CDC codebooks and input definitions](docs/data-dictionary.md)

The proposal reports CC0 1.0 for the processed data; competition licensing and redistribution terms still need confirmation from the accessible competition page. This repository does not grant a separate data or code license. The competition's “2019–2020” title and the linked CDC “2017–March 2020” codebooks should be distinguished when documenting provenance.
