# Data access and local storage

Use the supplied `ahoe-metabolic-risk-benchmark.zip`, or obtain the files from the [Kaggle competition data page](https://www.kaggle.com/competitions/ahoe-metabolic-risk-benchmark/data), subject to its access terms. Extract these exact three files into `data/raw/` with your archive manager:

| File | Rows | Columns | Role |
| --- | ---: | ---: | --- |
| train.csv | 7,754 | 31 | 29 potential predictors, local ID and target; source of the future training, validation and internal-test sets |
| test.csv | 1,939 | 30 | Same potential predictors and local ID; target unavailable |
| sample_submission.csv | 1,939 | 2 | Submission format; the target value 0.5 is a placeholder |

The initial archive inspection found 3,849 positive and 3,905 negative labeled rows (49.64% positive). IDs are unique within each file but restart at zero and must not be treated as NHANES participant IDs or model inputs. The inspection found two repeated predictor-and-label records after ignoring ID; decide and document the duplicate policy before splitting.

`manifest.json` records shapes and SHA-256 hashes of the original CSV bytes from the supplied ZIP. It contains metadata only. The source files are not transformed or distributed in this repository.

Keep raw files unchanged. Later put derived tables, the saved split assignment and source hash in `data/processed/`. Both data folders are ignored except their placeholders. The repository currently contains no CSVs and no saved split.

## Future split contract

Use the labeled file only. Resolve exact duplicates consistently, checking for conflicting targets before removal. With seed 42 and records ordered by ID, reserve a stratified 20% internal test, then reserve 12.5% of the remaining records for validation. This produces approximately 70/10/20 overall. Persist the actual IDs, cleaning policy and input hash before modeling. Keep the internal test locked until notebook section 6.3. Never report metrics for Kaggle's unlabeled `test.csv`.

The local planning diagnostic used this provisional contract with two exact duplicates removed (5,425 training, 776 validation and 1,551 internal-test rows). Only training CV was scored. The project still needs to implement and verify its saved split; if duplicate or cleaning policy changes, invalidate the provisional diagnostic and record a new split before further experiments.

## Provenance and terms

The [proposal and source distinctions](../docs/course-requirements.md) and [variable dictionary](../docs/data-dictionary.md) describe the supplied processed NHANES data. Confirm competition terms before redistributing data. The supplied files omit original participant identifiers, survey weights and blood-pressure measurements; they do not support complete reconstruction of the target or nationally representative estimates.
