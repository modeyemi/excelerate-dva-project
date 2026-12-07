
# Data Integration

## Overview

The three cleaned datasets were integrated using PostgreSQL to create one consolidated dataset.

The integration used `registration_enrollments_clean` as the main table and joined it with `learners_demographics_clean` and `organization_programs_clean`.

Before joining, the identifiers were normalized to account for differences in prefixes, suffixes, and capitalization.

The final table was named `excelerate_integrated_dataset` to preserve the existing `integrated_dataset` table.

## 1. Validate Learner ID Uniqueness

Before integration, normalized learner IDs were checked to ensure that each learner could be matched to only one demographic record.

```sql
WITH normalized_learners AS (
    SELECT
        UPPER(
            REGEXP_REPLACE(
                REGEXP_REPLACE(
                    learner_pk,
                    '^(SYS-EX-STU-|LRN_EX-STU-)',
                    '',
                    'i'
                ),
                '(-RAW|_SYS)$',
                '',
                'i'
            )
        ) AS learner_code
    FROM learners_demographics_clean
)
SELECT
    COUNT(*) AS total_records,
    COUNT(DISTINCT learner_code) AS unique_learner_codes,
    COUNT(*) - COUNT(DISTINCT learner_code) AS duplicate_normalized_ids
FROM normalized_learners;
```

## 2. Validate Program ID Uniqueness

Normalized program IDs were also checked before integration.

```sql
WITH normalized_programs AS (
    SELECT
        UPPER(
            REGEXP_REPLACE(
                REGEXP_REPLACE(
                    program_pk,
                    '^(ORG-EX-PRG-|PROG_EX-PRG-)',
                    '',
                    'i'
                ),
                '(-REF|_SYS)$',
                '',
                'i'
            )
        ) AS program_code
    FROM organization_programs_clean
)
SELECT
    COUNT(*) AS total_records,
    COUNT(DISTINCT program_code) AS unique_program_codes,
    COUNT(*) - COUNT(DISTINCT program_code) AS duplicate_normalized_ids
FROM normalized_programs;
```

Both cleaned lookup tables had unique normalized identifiers, allowing the integration to proceed without creating duplicate enrollment records from the joins.

## 3. Create the Integrated Dataset

The following query normalized the identifiers in all three tables and used LEFT JOINs to combine the records.

```sql
CREATE TABLE excelerate_integrated_dataset AS
WITH normalized_learners AS (
    SELECT
        *,
        UPPER(
            REGEXP_REPLACE(
                REGEXP_REPLACE(
                    learner_pk,
                    '^(SYS-EX-STU-|LRN_EX-STU-)',
                    '',
                    'i'
                ),
                '(-RAW|_SYS)$',
                '',
                'i'
            )
        ) AS learner_code
    FROM learners_demographics_clean
),
normalized_programs AS (
    SELECT
        *,
        UPPER(
            REGEXP_REPLACE(
                REGEXP_REPLACE(
                    program_pk,
                    '^(ORG-EX-PRG-|PROG_EX-PRG-)',
                    '',
                    'i'
                ),
                '(-REF|_SYS)$',
                '',
                'i'
            )
        ) AS program_code
    FROM organization_programs_clean
),
normalized_enrollments AS (
    SELECT
        *,
        UPPER(
            REGEXP_REPLACE(
                REGEXP_REPLACE(
                    learner_fk,
                    '^(SYS-EX-STU-|LRN_EX-STU-)',
                    '',
                    'i'
                ),
                '(-RAW|_SYS)$',
                '',
                'i'
            )
        ) AS learner_code,
        UPPER(
            REGEXP_REPLACE(
                REGEXP_REPLACE(
                    program_fk,
                    '^(ORG-EX-PRG-|PROG_EX-PRG-)',
                    '',
                    'i'
                ),
                '(-REF|_SYS)$',
                '',
                'i'
            )
        ) AS program_code
    FROM registration_enrollments_clean
)
SELECT
    e.enrollment_pk,
    e.learner_fk,
    e.program_fk,
    e.signup_date,
    e.application_date,
    e.lead_time_days,
    e.application_status,
    e.match_confidence_pct,
    e.completion_status,
    l.learner_pk,
    l.student_full_name,
    l.age,
    l.gender,
    l.home_country,
    l.base_institution,
    l.ex_college_faculty,
    l.academic_major,
    l.degree_level,
    p.program_pk,
    p.program_name,
    p.program_category,
    p.managing_organization,
    p.host_country,
    p.duration_weeks,
    p.funding_category
FROM normalized_enrollments e
LEFT JOIN normalized_learners l
    ON e.learner_code = l.learner_code
LEFT JOIN normalized_programs p
    ON e.program_code = p.program_code;
```

## 4. Validate the Integration

The integrated table was checked to confirm that all enrollment records matched their corresponding learner and program records.

```sql
SELECT
    COUNT(*) AS total_records,
    COUNT(*) FILTER (WHERE learner_pk IS NULL) AS missing_learner_matches,
    COUNT(*) FILTER (WHERE program_pk IS NULL) AS missing_program_matches,
    COUNT(*) FILTER (
        WHERE learner_pk IS NOT NULL
          AND program_pk IS NOT NULL
    ) AS fully_matched_records
FROM excelerate_integrated_dataset;
```

## 5. Standardize Identifier Capitalization

After integration, identifier values in the final table were converted to uppercase for consistent presentation.

```sql
UPDATE excelerate_integrated_dataset
SET
    enrollment_pk = UPPER(enrollment_pk),
    learner_fk = UPPER(learner_fk),
    program_fk = UPPER(program_fk),
    learner_pk = UPPER(learner_pk),
    program_pk = UPPER(program_pk);
```

## 6. Validate Identifier Capitalization

```sql
SELECT
    COUNT(*) AS total_records,
    COUNT(*) FILTER (
        WHERE enrollment_pk <> UPPER(enrollment_pk)
    ) AS inconsistent_enrollment_ids,
    COUNT(*) FILTER (
        WHERE learner_fk <> UPPER(learner_fk)
    ) AS inconsistent_learner_fks,
    COUNT(*) FILTER (
        WHERE program_fk <> UPPER(program_fk)
    ) AS inconsistent_program_fks,
    COUNT(*) FILTER (
        WHERE learner_pk <> UPPER(learner_pk)
    ) AS inconsistent_learner_ids,
    COUNT(*) FILTER (
        WHERE program_pk <> UPPER(program_pk)
    ) AS inconsistent_program_ids
FROM excelerate_integrated_dataset;
```

## Integration Results

| Validation | Result |
|---|---:|
| Total integrated records | 36,998 |
| Fully matched records | 36,998 |
| Missing learner matches | 0 |
| Missing program matches | 0 |
| Inconsistent identifier capitalization | 0 |

The integration produced a consolidated dataset containing 36,998 records and 26 columns.

All enrollment records were successfully matched to their corresponding learner and program records. The original cleaned tables were preserved, while the final capitalization update was applied only to the integrated dataset.

## Outcome

The integrated dataset provided a consolidated source for further SQL analysis and dashboard development.
```
