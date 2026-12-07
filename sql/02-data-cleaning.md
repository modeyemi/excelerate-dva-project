
# Data Cleaning

## Overview

This stage involved cleaning the three datasets in PostgreSQL while preserving the original raw tables.

Separate cleaned tables were created for each dataset:

- `learners_demographics_clean`
- `organization_programs_clean`
- `registration_enrollments_clean`

The cleaning process addressed missing and invalid values, inconsistent text categories, extra whitespace, identifier formatting, and data type inconsistencies.

---

## 1. Learners Demographics

### Create a clean copy

```sql
CREATE TABLE learners_demographics_clean AS
SELECT *
FROM learners_demographics;
```

### Remove extra whitespace from text columns

```sql
UPDATE learners_demographics_clean
SET
    home_country = TRIM(home_country),
    ex_college_faculty = TRIM(ex_college_faculty);
```

### Standardize gender values

```sql
UPDATE learners_demographics_clean
SET gender = CASE
    WHEN LOWER(TRIM(gender)) IN ('f', 'female') THEN 'Female'
    WHEN LOWER(TRIM(gender)) IN ('m', 'male') THEN 'Male'
    WHEN LOWER(TRIM(gender)) = 'other' THEN 'Other'
    ELSE gender
END;
```

### Standardize country names

```sql
UPDATE learners_demographics_clean
SET home_country = CASE
    WHEN UPPER(TRIM(home_country)) = 'CAN'
        OR LOWER(TRIM(home_country)) = 'canada'
        THEN 'Canada'
    WHEN UPPER(TRIM(home_country)) IN ('DEU', 'GERMANY') THEN 'Germany'
    WHEN UPPER(TRIM(home_country)) IN ('EGY', 'EGYPT') THEN 'Egypt'
    WHEN UPPER(TRIM(home_country)) IN ('GHA', 'GHANA') THEN 'Ghana'
    WHEN UPPER(TRIM(home_country)) IN ('IND', 'INDIA') THEN 'India'
    WHEN UPPER(TRIM(home_country)) IN ('KEN', 'KENYA') THEN 'Kenya'
    WHEN UPPER(TRIM(home_country)) IN ('NGA', 'NIGERIA') THEN 'Nigeria'
    WHEN UPPER(TRIM(home_country)) IN ('RWA', 'RWANDA') THEN 'Rwanda'
    WHEN UPPER(TRIM(home_country)) IN ('ZAF', 'SOUTH AFRICA') THEN 'South Africa'
    WHEN UPPER(TRIM(home_country)) IN ('UK', 'UNITED KINGDOM') THEN 'United Kingdom'
    WHEN UPPER(TRIM(home_country)) IN ('USA', 'UNITED STATES') THEN 'United States'
    ELSE home_country
END;
```

### Standardize academic majors

```sql
UPDATE learners_demographics_clean
SET academic_major = CASE
    WHEN LOWER(TRIM(academic_major))
        IN ('business admin', 'business administration')
        THEN 'Business Administration'
    WHEN LOWER(TRIM(academic_major))
        IN ('comp sci', 'cs', 'computer science')
        THEN 'Computer Science'
    WHEN LOWER(TRIM(academic_major)) = 'data analytics'
        THEN 'Data Analytics'
    WHEN LOWER(TRIM(academic_major))
        IN ('it', 'information technology')
        THEN 'Information Technology'
    ELSE academic_major
END;
```

### Standardize degree levels

```sql
UPDATE learners_demographics_clean
SET degree_level = CASE
    WHEN UPPER(TRIM(degree_level)) IN ('UNDERGRADUATE', 'B.SC.')
        THEN 'Undergraduate'
    WHEN UPPER(TRIM(degree_level)) IN ('MASTERS', 'M.SC.')
        THEN 'Masters'
    WHEN UPPER(TRIM(degree_level)) = 'PHD'
        THEN 'PhD'
    WHEN UPPER(TRIM(degree_level)) = 'POSTGRADUATE'
        THEN 'Postgraduate'
    ELSE degree_level
END;
```

### Handle invalid negative ages

Negative ages were treated as invalid and converted to NULL rather than being deleted.

```sql
UPDATE learners_demographics_clean
SET age = NULL
WHERE age < 0;
```

### Standardize learner IDs by removing extra whitespace

```sql
UPDATE learners_demographics_clean
SET learner_pk = BTRIM(learner_pk, E' \t\n\r' || CHR(160));
```

### Validate the cleaned table

```sql
SELECT
    COUNT(*) AS total_records,
    COUNT(DISTINCT learner_pk) AS unique_learner_ids,
    COUNT(*) - COUNT(DISTINCT learner_pk) AS duplicate_ids,
    COUNT(*) FILTER (WHERE age < 0) AS negative_age_records,
    COUNT(*) FILTER (WHERE age IS NULL) AS missing_age_records
FROM learners_demographics_clean;
```

**Cleaning outcome:** The table retained 31,412 records. The 326 negative age values were converted to NULL, resulting in 994 missing age values. Learner IDs were unique.

---

## 2. Organization Programs

### Create a clean copy

```sql
CREATE TABLE organization_programs_clean AS
SELECT *
FROM organization_programs;
```

### Remove the completely empty record

```sql
DELETE FROM organization_programs_clean
WHERE program_pk IS NULL
  AND program_name IS NULL
  AND program_category IS NULL
  AND managing_organization IS NULL
  AND host_country IS NULL
  AND duration_weeks IS NULL
  AND funding_category IS NULL;
```

### Remove extra whitespace from program IDs

```sql
UPDATE organization_programs_clean
SET program_pk = BTRIM(program_pk, E' \t\n\r' || CHR(160));
```

### Standardize funding categories

```sql
UPDATE organization_programs_clean
SET funding_category = CASE
    WHEN LOWER(TRIM(funding_category)) = 'fully funded'
        THEN 'Fully Funded'
    WHEN UPPER(TRIM(funding_category))
        IN ('PARTIAL', 'PARTIAL SCHOLARSHIP')
        THEN 'Partial Scholarship'
    ELSE funding_category
END;
```

### Validate the cleaned table

```sql
SELECT
    COUNT(*) AS total_records,
    COUNT(DISTINCT program_pk) AS unique_program_ids,
    COUNT(*) - COUNT(DISTINCT program_pk) AS duplicate_ids,
    COUNT(*) FILTER (WHERE program_pk IS NULL) AS missing_program_ids,
    COUNT(*) FILTER (WHERE funding_category IS NULL) AS missing_funding_categories
FROM organization_programs_clean;
```

**Cleaning outcome:** One completely empty record was removed, leaving 32,319 records. Program IDs were unique, and funding categories were consolidated into Fully Funded, Partial Scholarship, and Self-Funded.

---

## 3. Registration Enrollments

### Create a clean copy

```sql
CREATE TABLE registration_enrollments_clean AS
SELECT *
FROM registration_enrollments;
```

### Remove extra whitespace from identifiers

```sql
UPDATE registration_enrollments_clean
SET
    enrollment_pk = BTRIM(enrollment_pk, E' \t\n\r' || CHR(160)),
    learner_fk = BTRIM(learner_fk, E' \t\n\r' || CHR(160)),
    program_fk = BTRIM(program_fk, E' \t\n\r' || CHR(160));
```

### Standardize application statuses

```sql
UPDATE registration_enrollments_clean
SET application_status = CASE
    WHEN LOWER(TRIM(application_status)) = 'accepted' THEN 'Accepted'
    WHEN LOWER(TRIM(application_status)) = 'enrolled' THEN 'Enrolled'
    WHEN LOWER(TRIM(application_status)) = 'pending' THEN 'Pending'
    ELSE application_status
END;
```

### Standardize completion statuses

```sql
UPDATE registration_enrollments_clean
SET completion_status = CASE
    WHEN UPPER(TRIM(completion_status)) = 'COMPLETED'
        THEN 'Completed'
    WHEN LOWER(TRIM(completion_status)) = 'in progress'
        THEN 'In Progress'
    ELSE completion_status
END;
```

### Convert date columns to DATE

The source dates contained multiple formats. They were converted into PostgreSQL DATE values.

```sql
ALTER TABLE registration_enrollments_clean
    ALTER COLUMN signup_date TYPE DATE
    USING CASE
        WHEN signup_date ~ '^\d{4}-\d{2}-\d{2}$'
            THEN TO_DATE(signup_date, 'YYYY-MM-DD')
        WHEN signup_date ~ '^\d{2}/\d{2}/\d{4}$'
            THEN TO_DATE(signup_date, 'DD/MM/YYYY')
        WHEN signup_date ~ '^[A-Za-z]{3} \d{1,2}, \d{4}$'
            THEN TO_DATE(signup_date, 'Mon DD, YYYY')
    END,
    ALTER COLUMN application_date TYPE DATE
    USING CASE
        WHEN application_date ~ '^\d{4}-\d{2}-\d{2}$'
            THEN TO_DATE(application_date, 'YYYY-MM-DD')
        WHEN application_date ~ '^\d{2}/\d{2}/\d{4}$'
            THEN TO_DATE(application_date, 'DD/MM/YYYY')
    END;
```

### Convert match confidence to a numeric data type

Percentage symbols were removed before converting the column to NUMERIC(5,2). Missing values were preserved as NULL.

```sql
ALTER TABLE registration_enrollments_clean
ALTER COLUMN match_confidence_pct TYPE NUMERIC(5,2)
USING NULLIF(
    REPLACE(match_confidence_pct, '%', ''),
    ''
)::NUMERIC(5,2);
```

### Validate the cleaned table

```sql
SELECT
    COUNT(*) AS total_records,
    COUNT(DISTINCT enrollment_pk) AS unique_enrollment_ids,
    COUNT(*) - COUNT(DISTINCT enrollment_pk) AS duplicate_ids,
    COUNT(*) FILTER (WHERE enrollment_pk IS NULL) AS missing_enrollment_ids,
    COUNT(*) FILTER (WHERE learner_fk IS NULL) AS missing_learner_ids,
    COUNT(*) FILTER (WHERE program_fk IS NULL) AS missing_program_ids,
    COUNT(*) FILTER (WHERE signup_date IS NULL) AS missing_signup_dates,
    COUNT(*) FILTER (WHERE application_date IS NULL) AS missing_application_dates,
    COUNT(*) FILTER (WHERE match_confidence_pct IS NULL) AS missing_match_confidence,
    COUNT(*) FILTER (WHERE lead_time_days IS NULL) AS missing_lead_times
FROM registration_enrollments_clean;
```

**Cleaning outcome:** The table retained 36,998 records. Dates were converted to DATE, match confidence was converted to NUMERIC(5,2), and inconsistent status labels were standardized.

Negative lead times were retained because they matched the calculated difference between application date and signup date. Completion status values of N/A were also retained because their meaning could not be established from the available data.

---

## Overall Cleaning Validation

| Cleaned table | Final records |
|---|---:|
| learners_demographics_clean | 31,412 |
| organization_programs_clean | 32,319 |
| registration_enrollments_clean | 36,998 |

The three cleaned tables were validated for record counts, duplicate identifiers, and relevant missing values before integration.

