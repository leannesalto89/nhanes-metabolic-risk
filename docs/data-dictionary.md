# Input groups and data-quality decisions

This is a working English summary of `NHANES_Metabolic_Risk_Variables_HE_updated.docx` and the supplied CSV headers. The cleaning rules actually applied are documented in notebook Sections 2.1–2.2.

## Target and file roles

Use Kaggle's `target`: according to the supplied competition documentation, it is positive for HbA1c at least 5.7%, or at least three abnormal measures among waist circumference, HDL, triglycerides and blood pressure. The supplied CSVs have no blood-pressure columns, so this rule cannot be verified fully. It represents current survey-visit status.

Only `train.csv` has labels. Kaggle's `test.csv` is not the internal evaluation set. Original survey participant IDs and design variables are absent.

## Predictor groups before encoding

| Group | Columns | Count |
| --- | --- | ---: |
| Baseline | age, gender, ethnicity, poverty_ratio, education, marital_status, bmi | 7 |
| Diet | calories, carbs_g, fat_g, protein_g, sodium_mg, saturated_fat_g | 6 |
| Activity | vigorous_work_activity, moderate_work_activity, vigorous_minutes_per_day, vigorous_recreational, moderate_rec_minutes | 5 |

Compare baseline, baseline + diet, baseline + activity and all groups (7/13/12/18 inputs). These are counts of original columns, not encoded dimensions.

Age is in years (80 is top-coded); BMI is kg/m². Diet columns represent reported daily energy in kcal, nutrients in grams and sodium in mg. Activity-minute columns refer to recreational activity per active day, not weekly totals.

## Exclusions

| Columns | Reason |
| --- | --- |
| id | Local row-order identifier |
| hba1c, waist_cm, hdl_mgdl, triglycerides | Components of the supplied target |
| ldl_mgdl, total_chol | Lab inputs; LDL can encode information derived from target components |
| crp_mgl | Blood test unavailable at intended pre-lab screening |
| weight_kg, height_cm | Additional body measurements beyond the defined demographics-and-BMI baseline |
| protein_ratio, activity_score | Derived inputs excluded from the main original-variable comparison |

Never use target-component missingness flags as predictors. In the supplied dictionary, `activity_score` treats missing minutes as zero and caps code 9999 as if it were reported activity; do not use this uncorrected score.

## Fixed cleaning decisions to implement later

- Treat gender, ethnicity, education, marital status and activity yes/no fields as categorical despite numeric storage. Document the chosen treatment of education as categorical rather than silently treating codes as continuous.
- Education and activity answers: 7/9 are refusal/unknown, not valid numeric amounts. Marital status uses 77/99. Activity minutes use 7777/9999.
- Age 80 and poverty ratio 5 are top-coded, not automatic outliers.
- Education and marital status are missing by design for ages 18–19. Explain the missingness rather than deleting these rows automatically.
- Preserve zero versus unknown versus known skip. A blank vigorous-recreation duration can be assigned a structural zero only if the available vigorous-recreation response establishes a “no.” The moderate-recreation gate is absent, so its blank duration cannot simply be inferred to be zero.
- Missing diet reports can be informative. Fit imputation on training folds and inspect complete-diet sensitivity comparisons on the same records.
- Document duplicate checks and conflicts before locking a split. Verify at least 5,000 usable rows and 10 candidate predictors after cleaning, as required by the course; the seven-input comparator remains a baseline.
- Extreme diet values are review candidates, not proof of measurement errors. Apply any learned clipping, anomaly transformation or feature selection within training folds.

## Source codebooks

The linked CDC files are for the 2017–March 2020 combined pre-pandemic cycle. The competition title refers to 2019–2020; verify the processed-file provenance instead of assuming exact equivalence.

- [Demographics](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_DEMO.htm)
- [Body measurements](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_BMX.htm)
- [Daily dietary totals](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_DR1TOT.htm)
- [Physical activity](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_PAQ.htm)
- [HbA1c](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_GHB.htm)
- [Lipids](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_TRIGLY.htm)
- [CRP](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_HSCRP.htm)

Source-derived units and code meanings should be checked against the renamed processed columns during implementation.
