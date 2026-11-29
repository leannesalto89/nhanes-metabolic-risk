# Data access and local storage

This branch tracks the three project CSV files under `data/raw/`. The source is `ahoe-metabolic-risk-benchmark.zip` from the [Kaggle competition data page](https://www.kaggle.com/competitions/ahoe-metabolic-risk-benchmark/data).

| File | Rows | Columns | Role |
| --- | ---: | ---: | --- |
| train.csv | 7,754 | 31 | 29 potential predictors, local ID and target; source of the future training, validation and internal-test sets |
| test.csv | 1,939 | 30 | Same potential predictors and local ID; target unavailable |
| sample_submission.csv | 1,939 | 2 | Submission format; the target value 0.5 is a placeholder |

The initial archive inspection found 3,849 positive and 3,905 negative labeled rows (49.64% positive). IDs are unique within each file but restart at zero and must not be treated as NHANES participant IDs or model inputs. The inspection found two repeated predictor-and-label records after ignoring ID; decide and document the duplicate policy before splitting.

`manifest.json` records shapes and SHA-256 hashes of the original CSV bytes from the supplied ZIP. The manifest contains metadata for verifying the input files.

Keep the raw files unchanged. Save derived data and the split assignment with its source hash in `data/processed/`. The branch does not yet contain a saved split.

## Future split contract

Use the labeled file only. Resolve exact duplicates consistently, checking for conflicting targets before removal. With seed 42 and records ordered by ID, reserve a stratified 20% internal test, then reserve 12.5% of the remaining records for validation. This produces approximately 70/10/20 overall. Persist the actual IDs, cleaning policy and input hash before modeling. Keep the internal test locked until notebook section 6.3. Never report metrics for Kaggle's unlabeled `test.csv`.

The local planning diagnostic used this provisional contract with two exact duplicates removed (5,425 training, 776 validation and 1,551 internal-test rows). Only training CV was scored. The project still needs to implement and verify its saved split; if duplicate or cleaning policy changes, invalidate the provisional diagnostic and record a new split before further experiments.

## Provenance and terms

The [proposal and source distinctions](../docs/course-requirements.md) and [variable dictionary](../docs/data-dictionary.md) describe the supplied processed NHANES data. Confirm competition terms before redistributing data. The supplied files omit original participant identifiers, survey weights and blood-pressure measurements; they do not support complete reconstruction of the target or nationally representative estimates.
