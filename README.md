# NHANES Metabolic Risk Prediction

Workspace for Leanne and Shai's course project. We will test whether diet and physical activity add predictive value beyond demographics and BMI when identifying adults who meet the supplied metabolic-risk definition at the survey visit. If they help, we will test whether fewer original intake questions retain the gain.

**Current status: initial workspace only.** The notebook contains Markdown sections and assignments, with no code cells. Model training, cleaning, split creation and final evaluation are future work. The repository does not contain the raw data, trained models or completed research results.

Start with [the Hebrew work plan — חלוקת עבודה בעברית](docs/work-plan.md) and the [notebook scaffold](notebooks/01_metabolic_risk_prediction.ipynb). All 45 numbered chapters and subsections use the same titles and the same owner names in both: **ליאן** or **השותפה** (Shai). The initial workload estimate is 25 hours and 24 hours respectively, with explicit prerequisites and deliverables.

## Research and evaluation plan

- Compare a training-prevalence naive baseline and regularized logistic regression, Random Forest and GBDT (planned implementation: LightGBM).
- Compare four input sets before encoding: baseline (7), baseline plus diet (13), baseline plus activity (12), and all three groups (18). Compare each extension against its own model-family baseline using the same records and folds.
- Use a persistent stratified 70/10/20 split of the labeled file with seed 42, after documenting duplicates. Fit learned preprocessing, feature selection and unsupervised transformations inside training folds only.
- Report ROC-AUC and average precision. Choose a capacity-based referral rule on validation, then report recall, precision, referral rate and uncertainty on the locked internal test. F2 is a secondary check.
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
│   ├── raw/                         # local input CSVs, ignored
│   └── processed/                   # future split assignments, ignored
├── docs/
│   ├── work-plan.md                 # Hebrew assignments and dependencies
│   ├── data-dictionary.md
│   ├── course-requirements.md
│   └── unsupervised-plan.md
├── notebooks/
│   └── 01_metabolic_risk_prediction.ipynb
├── src/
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

For the later analysis, obtain the three CSVs as described in [data/README.md](data/README.md) and place them in `data/raw/`. Use paths relative to the repository root. Once analysis code is added, the final delivery must support Run All or one-command execution within 30 minutes on CPU or Colab, with outputs saved. This scaffold does not yet implement that analysis or claim its runtime.

## Collaboration

Follow each section's handoff in [docs/work-plan.md](docs/work-plan.md). Work on separate branches and change your assigned notebook cells; coordinate notebook edits to avoid JSON merge conflicts. Each partner reviews the other's outputs and understands the complete project. Keep data and local credentials out of Git.

## Requirements and sources

The [course requirements map](docs/course-requirements.md) distinguishes the proposal from additional course requirements. The proposal names logistic regression and Random Forest; the course's slide 8, item 4 requires at least three families including GBDT. Slide 9, item 8 requires a useful unsupervised layer and allows dimensionality reduction, clustering or anomaly detection; PCA specifically is not mandatory.

Planning used the supplied proposal, project-structure document, updated Hebrew variable dictionary, course PDF and data archive. Original Word/PDF files are retained outside this repository.

- [Kaggle competition description](https://www.kaggle.com/competitions/ahoe-metabolic-risk-benchmark/overview/description)
- [Kaggle data and access terms](https://www.kaggle.com/competitions/ahoe-metabolic-risk-benchmark/data)
- [CDC NHANES physical activity codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_PAQ.htm)
- [Additional CDC codebooks and input definitions](docs/data-dictionary.md)

The proposal reports CC0 1.0 for the processed data; competition licensing and redistribution terms still need confirmation from the accessible competition page. This repository does not grant a separate data or code license. The competition's “2019–2020” title and the linked CDC “2017–March 2020” codebooks should be distinguished when documenting provenance.

## AI assistance

Codex assisted with reading the supplied materials, checking the input-file inventory, preparing the workspace and balanced work plan, and a local preliminary training-only comparison to prioritize unsupervised tasks. That diagnostic implementation is not included in this workspace. The current notebook has no executable cells and includes no final model results. Leanne and Shai will review and explain the eventual implementation, verify results and sources, and update this disclosure as work progresses.
