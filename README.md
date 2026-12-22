
# healthcare-data-cleaning

Step-by-step data cleaning workflow on `patients_easy.csv` (632 raw rows -> 608 rows after removing 24 exact duplicates).

## What was done
- Removed 24 exact duplicate rows and standardized hidden missing values (e.g., `unknown`).
- Normalized `gender`, `city`, `insurance_provider`, and US `state` values.
- Parsed mixed date formats and added flags for anomalies (`future_dob_flag`, `reg_before_dob_flag`, `email_needs_review`, `email_typo_flag`).
- Dropped PII columns (`full_name`, `email`, `phone`) before publishing.

## Files
- `data/processed/patients_cleaned_public.csv`: PII-free cleaned dataset for public sharing.

## Known remaining issues
- 8 duplicate `patient_id` records to review.
- 55 rows where `registration_date` is earlier than `date_of_birth`.
- ZIP code length variations (4, 5, and 9 digits).
