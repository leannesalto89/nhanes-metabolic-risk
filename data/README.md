# Data access and local storage

The repository tracks the three project CSV files under `data/raw/`. The source is `ahoe-metabolic-risk-benchmark.zip` from the [Kaggle competition data page](https://www.kaggle.com/competitions/ahoe-metabolic-risk-benchmark/data).

| File | Rows | Columns | Role |
| --- | ---: | ---: | --- |
| train.csv | 7,754 | 31 | 29 potential predictors, local ID and target; source of the training, validation and internal-test sets |
| test.csv | 1,939 | 30 | Same potential predictors and local ID; target unavailable |
| sample_submission.csv | 1,939 | 2 | Submission format; the target value 0.5 is a placeholder |

The initial archive inspection found 3,849 positive and 3,905 negative labeled rows (49.64% positive). IDs are unique within each file but restart at zero and must not be treated as NHANES participant IDs or model inputs. The inspection found two repeated predictor-and-label records after ignoring ID; Section 2.1 documents them and Section 2.2 removes them before splitting.

`manifest.json` records shapes and SHA-256 hashes of the original CSV bytes from the supplied ZIP. The manifest contains metadata for verifying the input files.

Keep the raw files unchanged. Section 2.2 writes the split to `data/processed/internal_split_assignment.csv` (each retained `id` mapped to `train`, `validation` or `internal_test`) and `data/processed/internal_split_metadata.csv`. These files are created when the notebook runs and are not committed.

## Split used in the notebook

Section 2.2 removes the two exact duplicate records (their targets agree) and makes a stratified 70/10/20 split of the 7,752 remaining labeled rows with seed 42: 5,425 training, 776 validation and 1,551 internal-test rows. The internal test set was opened once, in Section 6.3, after the choices were frozen in Section 6.2. Kaggle's unlabeled `test.csv` is only scored for the submission file (Section 8.5); no metric is reported for it.

## Provenance and terms

The [proposal and source distinctions](../docs/course-requirements.md) and [variable dictionary](../docs/data-dictionary.md) describe the supplied processed NHANES data. Reuse of the data and publication of the demo are covered in notebook Section 8.3.1. The supplied files omit original participant identifiers, survey weights and blood-pressure measurements; they do not support complete reconstruction of the target or nationally representative estimates.
