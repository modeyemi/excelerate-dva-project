
# Data Exploration

## Overview

This stage involved exploring the three original datasets in PostgreSQL to understand their structure, record counts, column values, and data quality.

The exploration helped identify missing values, duplicate records, inconsistent categories, unusual values, and identifier formatting differences before cleaning.

The original tables were:
- `learners_demographics`
- `organization_programs`
- `registration_enrollments`

## 1. Learners Demographics

### Check the total number of records

```sql
SELECT COUNT(*) AS total_records
FROM learners_demographics;
```

### Inspect the table structure and sample records

```sql
SELECT *
FROM learners_demographics
LIMIT 10;
```

### Check missing values

```sql
SELECT
    COUNT(*) FILTER (WHERE learner_pk IS NULL) AS missing_learner_id,
    COUNT(*) FILTER (WHERE student_full_name IS NULL) AS missing_name,
    COUNT(*) FILTER (WHERE age IS NULL) AS missing_age,
    COUNT(*) FILTER (WHERE gender IS NULL) AS missing_gender,
    COUNT(*) FILTER (WHERE home_country IS NULL) AS missing_country,
    COUNT(*) FILTER (WHERE base_institution IS NULL) AS missing_institution,
    COUNT(*) FILTER (WHERE ex_college_faculty IS NULL) AS missing_faculty,
    COUNT(*) FILTER (WHERE academic_major IS NULL) AS missing_major,
    COUNT(*) FILTER (WHERE degree_level IS NULL) AS missing_degree_level
FROM learners_demographics;
```

### Check for duplicate learner IDs

```sql
SELECT
    learner_pk,
    COUNT(*) AS occurrences
FROM learners_demographics
GROUP BY learner_pk
HAVING COUNT(*) > 1;
```

### Examine age distribution and unusual values

```sql
SELECT
    COUNT(*) AS total_records,
    COUNT(age) AS valid_age_records,
    COUNT(*) FILTER (WHERE age IS NULL) AS missing_age_records,
    COUNT(*) FILTER (WHERE age < 0) AS negative_age_records,
    MIN(age) AS minimum_age,
    MAX(age) AS maximum_age,
    ROUND(AVG(age), 2) AS average_age,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY age) AS median_age
FROM learners_demographics;
```

### Examine distinct category values

```sql
SELECT DISTINCT gender
FROM learners_demographics
ORDER BY gender;
```

```sql
SELECT DISTINCT home_country
FROM learners_demographics
ORDER BY home_country;
```

```sql
SELECT DISTINCT ex_college_faculty
FROM learners_demographics
ORDER BY ex_college_faculty;
```

```sql
SELECT DISTINCT academic_major
FROM learners_demographics
ORDER BY academic_major;
```

```sql
SELECT DISTINCT degree_level
FROM learners_demographics
ORDER BY degree_level;
```

## 2. Organization Programs

### Check the total number of records

```sql
SELECT COUNT(*) AS total_records
FROM organization_programs;
```

### Inspect sample records

```sql
SELECT *
FROM organization_programs
LIMIT 10;
```

### Check for completely empty records

```sql
SELECT COUNT(*) AS empty_records
FROM organization_programs
WHERE program_pk IS NULL
  AND program_name IS NULL
  AND program_category IS NULL
  AND managing_organization IS NULL
  AND host_country IS NULL
  AND duration_weeks IS NULL
  AND funding_category IS NULL;
```

### Check for duplicate program IDs

```sql
SELECT
    program_pk,
    COUNT(*) AS occurrences
FROM organization_programs
GROUP BY program_pk
HAVING COUNT(*) > 1;
```

### Examine program duration

```sql
SELECT
    MIN(duration_weeks) AS minimum_duration,
    MAX(duration_weeks) AS maximum_duration,
    ROUND(AVG(duration_weeks), 2) AS average_duration,
    PERCENTILE_CONT(0.5)
        WITHIN GROUP (ORDER BY duration_weeks) AS median_duration
FROM organization_programs;
```

### Examine program categories

```sql
SELECT
    program_category,
    COUNT(*) AS record_count
FROM organization_programs
GROUP BY program_category
ORDER BY record_count DESC;
```

### Examine funding categories

```sql
SELECT
    funding_category,
    COUNT(*) AS record_count
FROM organization_programs
GROUP BY funding_category
ORDER BY record_count DESC;
```

### Examine managing organizations and host countries

```sql
SELECT DISTINCT managing_organization
FROM organization_programs
ORDER BY managing_organization;
```

```sql
SELECT DISTINCT host_country
FROM organization_programs
ORDER BY host_country;
```

## 3. Registration Enrollments

### Check the total number of records

```sql
SELECT COUNT(*) AS total_records
FROM registration_enrollments;
```

### Inspect sample records

```sql
SELECT *
FROM registration_enrollments
LIMIT 10;
```

### Check missing values

```sql
SELECT
    COUNT(*) FILTER (WHERE enrollment_pk IS NULL) AS missing_enrollment_id,
    COUNT(*) FILTER (WHERE learner_fk IS NULL) AS missing_learner_id,
    COUNT(*) FILTER (WHERE program_fk IS NULL) AS missing_program_id,
    COUNT(*) FILTER (WHERE signup_date IS NULL) AS missing_signup_date,
    COUNT(*) FILTER (WHERE application_date IS NULL) AS missing_application_date,
    COUNT(*) FILTER (WHERE lead_time_days IS NULL) AS missing_lead_time,
    COUNT(*) FILTER (WHERE application_status IS NULL) AS missing_application_status,
    COUNT(*) FILTER (WHERE match_confidence_pct IS NULL) AS missing_match_confidence,
    COUNT(*) FILTER (WHERE completion_status IS NULL) AS missing_completion_status
FROM registration_enrollments;
```

### Check for duplicate enrollment IDs

```sql
SELECT
    enrollment_pk,
    COUNT(*) AS occurrences
FROM registration_enrollments
GROUP BY enrollment_pk
HAVING COUNT(*) > 1;
```

### Examine application statuses

```sql
SELECT
    application_status,
    COUNT(*) AS record_count
FROM registration_enrollments
GROUP BY application_status
ORDER BY record_count DESC;
```

### Examine completion statuses

```sql
SELECT
    completion_status,
    COUNT(*) AS record_count
FROM registration_enrollments
GROUP BY completion_status
ORDER BY record_count DESC;
```

### Examine lead time values

```sql
SELECT
    COUNT(*) AS total_records,
    MIN(lead_time_days) AS minimum_lead_time,
    MAX(lead_time_days) AS maximum_lead_time,
    ROUND(AVG(lead_time_days), 2) AS average_lead_time,
    PERCENTILE_CONT(0.5)
        WITHIN GROUP (ORDER BY lead_time_days) AS median_lead_time,
    COUNT(*) FILTER (WHERE lead_time_days < 0) AS negative_lead_times,
    COUNT(*) FILTER (WHERE lead_time_days = 0) AS zero_lead_times,
    COUNT(*) FILTER (WHERE lead_time_days > 0) AS positive_lead_times
FROM registration_enrollments;
```

## Exploration Outcome

The exploration identified several data quality issues across the three datasets, including missing values, inconsistent text categories, multiple identifier formats, mixed date formats, and unusual numeric values.

These findings informed the cleaning and integration processes documented in the subsequent project stages.

