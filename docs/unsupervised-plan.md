# Choosing a useful unsupervised layer

> **Final outcome (notebook Sections 5.2–5.4).** This note is the plan written before the analysis. In the final notebook, PCA on the six diet inputs was assessed and not chosen (one component explains 79% of the diet variance, but all six answers would still be needed). The Isolation Forest anomaly score on diet reports was chosen as the unsupervised layer: it flags implausible reports, and adding it did not improve the models. The numbers below are planning diagnostics, not final results.

**Planning evidence only.** The current deliverable remains a workspace with no analysis code. A local preliminary diagnostic was performed before the request to keep the repository free of code. Its implementation, predictions and fitted models are not committed. The numbers below guide future tasks; they are not final validation or test results.

## What was checked

The diagnostic removed two identical raw predictor records, retaining the lowest local ID after checking there were no conflicting targets. It used seed 42 and a stratified 70/10/20 allocation. Only the 5,425 training records were used for diagnostic fitting and scoring, with three shared stratified CV folds. Neither validation nor internal test was evaluated.

The reference was fixed regularized logistic regression (C=1) with all 18 allowed original inputs. Median imputation and scaling for numeric inputs, categorical imputation/encoding and each candidate unsupervised transformation were fitted inside the training fold. Refusal/unknown codes were recoded first; only a documented vigorous-recreation skip was set to zero.

PCA replaced the six diet columns with 2, 3 or 4 components. Isolation Forest used the same six diet columns after imputation/scaling, with 100 trees and seed 42, without target or lab variables. Its continuous anomaly score was appended to the original model inputs.

## Initial observations

Diet variables overlap: observed training Spearman correlations ranged from 0.532 to 0.914 between distinct diet inputs. On the training data, three scaled PCA components explained 94.6% of diet variance. This makes PCA plausible as a compression experiment, but explained variance does not establish predictive value or reduce the number of original questions that must be collected.

| Variant | Mean training-CV ROC-AUC | Fold SD | Mean training-CV AP |
| --- | ---: | ---: | ---: |
| Original 18 inputs | 0.7954 | 0.0047 | 0.7720 |
| Replace diet with 2 PCA components | 0.7919 | 0.0043 | 0.7677 |
| Replace diet with 3 PCA components | 0.7919 | 0.0044 | 0.7676 |
| Replace diet with 4 PCA components | 0.7918 | 0.0041 | 0.7677 |
| Original inputs + diet anomaly score | 0.8018 | 0.0044 | 0.7766 |

The anomaly-score gain was about 0.0064 ROC-AUC and was positive in all three folds. Fold SD is not a confidence interval, and these few exploratory comparisons do not establish a statistically reliable or generalizable improvement. Validation, other model families, missingness sensitivity and final uncertainty assessment remain future work.

The 1% of training rows with the largest diet anomaly scores had median reported energy of 5,748 kcal, compared with 1,948 kcal overall. These are unusual reported profiles; they are not automatically invalid records. The cutoff was used only to describe profiles and was not a deletion rule. There were 903 training rows missing all six diet columns, which requires a specific missingness sensitivity check.

## Proposed next steps

Prioritize **Isolation Forest as an added score** for further study in notebook section 5.3. Compare it with the same model without the score, assess whether any gain is driven by missingness, and inspect the flagged profiles. A score of dietary unusualness is not a probability of metabolic risk.

Keep **PCA as a compact comparative experiment** in section 5.2. Record predictive and interpretability trade-offs. Retaining all six source questions for two components does not fulfill the separate goal of fewer original intake questions; section 5.1 addresses that goal.

Use training CV and then validation to decide the final unsupervised design in section 5.4. Do not force both into the final model. A documented null result is acceptable if the analysis explains a research-relevant limitation. Freeze all choices before the internal test.

These observations are provisional under the stated cleaning and split policy. If that policy changes during implementation, rerun the diagnostic within the new training allocation and do not treat these numbers as directly comparable.
