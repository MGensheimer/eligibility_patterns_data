# Data for trial eligibility patterns paper

## File explanations

- patients for eligibility patterns.xlsx: This lists the characteristics and IDs of the 24 synthetic patients
- trials_list_with_elig_counts.csv: This lists all 746 advanced/metastatic trials for the study cancer types, with the number of synthetic patients eligibile for each trial
- trial_elig_criteria.csv: For each trial, this contains the trial's full eligiblity criteria, and the eligibility criteria evaluable using the data present in the TrialFetch.com patient data format. It also includes a list of cohorts in this trial that patients can be included in.
- research_patient_elig_results.csv: Eligibility (yes/no) for each synthetic patient for each trial
- research_patient_elig_results_summary.csv: Number of eligible trials for each patient
- research_patient_elig_results_var_changes.csv: Results for each patient when systematically varying certain variables one by one, like perforamnce status or age