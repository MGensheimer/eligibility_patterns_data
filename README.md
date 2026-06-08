# Data for trial eligibility patterns paper

## File explanations

- `patients for eligibility patterns.xlsx`: Characteristics and IDs for the 24 synthetic patients.
- `research_patient_elig_results.csv`: Patient-trial eligibility outcomes. Each row is one synthetic patient evaluated against one trial, with `eligible` coded as 0/1.
- `research_patient_elig_results_var_changes_by_trial.csv`: Patient-trial eligibility outcomes after systematically varying one patient characteristic at a time. Each row is one synthetic patient, varied variable, varied value, and trial, with `eligible` coded as 0/1. This file supports the patient-variable logistic mixed-effects models.
- `trial_characteristics.csv`: Trial-level characteristics used as predictors in the trial-level logistic model.
- `trial_elig_criteria.csv`: Full trial eligibility criteria, eligibility criteria evaluable using the TrialFetch.com patient data format, and trial cohort information.
