# Data Analysis

## Overview

This stage involved analyzing the integrated dataset using SQL in PostgreSQL. The analysis examined learner demographics, program characteristics, signup activity, application statuses, and completion outcomes.

The analysis used the `excelerate_integrated_dataset` table, which contains 36,998 enrollment records and 26 columns.

## Dataset Overview

The integrated dataset contains:

- **36,998** enrollment records
- **21,799** unique learners
- **22,006** unique programs
- **8,341** records with an Accepted application status
- **8,310** records with an Enrolled application status
- **6,717** records with a Completed completion status
- **3,189** records with a Dropped Out completion status
- **6,745** records with an In Progress completion status

### SQL Query

```sql
SELECT
    COUNT(*) AS total_enrollment_records,
    COUNT(DISTINCT learner_pk) AS unique_learners,
    COUNT(DISTINCT program_pk) AS unique_programs,
    COUNT(*) FILTER (WHERE application_status = 'Accepted') AS accepted_applications,
    COUNT(*) FILTER (WHERE application_status = 'Enrolled') AS enrolled_applications,
    COUNT(*) FILTER (WHERE completion_status = 'Completed') AS completed_records,
    COUNT(*) FILTER (WHERE completion_status = 'Dropped Out') AS dropout_records,
    COUNT(*) FILTER (WHERE completion_status = 'In Progress') AS in_progress_records
FROM excelerate_integrated_dataset;
```

## 1. Application Status Distribution

### SQL Query

```sql
SELECT
    application_status,
    COUNT(*) AS total_records,
    ROUND(
        COUNT(*) * 100.0 /
        SUM(COUNT(*)) OVER (),
        2
    ) AS percentage
FROM excelerate_integrated_dataset
GROUP BY application_status
ORDER BY total_records DESC;
```

### Findings

| Application Status | Records | Percentage |
|---|---:|---:|
| Accepted | 8,341 | 22.54% |
| Enrolled | 8,310 | 22.46% |
| Pending | 4,135 | 11.18% |
| Completed | 4,073 | 11.01% |
| Withdrawn | 4,068 | 11.00% |
| Applied | 4,042 | 10.92% |
| Rejected | 4,029 | 10.89% |

Accepted and Enrolled are the two largest application status groups, each representing approximately 22% of records. The remaining statuses have relatively similar representation.

## 2. Completion Status Distribution

### SQL Query

```sql
SELECT
    completion_status,
    COUNT(*) AS total_records,
    ROUND(
        COUNT(*) * 100.0 /
        SUM(COUNT(*)) OVER (),
        2
    ) AS percentage
FROM excelerate_integrated_dataset
GROUP BY completion_status
ORDER BY total_records DESC;
```

### Findings

| Completion Status | Records | Percentage |
|---|---:|---:|
| N/A | 20,347 | 54.99% |
| In Progress | 6,745 | 18.23% |
| Completed | 6,717 | 18.16% |
| Dropped Out | 3,189 | 8.62% |

More than half of the records have an N/A completion status. These records were kept separate because their completion outcomes were not reported.

### Completion Outcomes Excluding N/A

To compare reported completion outcomes, records with an N/A status were excluded.

```sql
SELECT
    completion_status,
    COUNT(*) AS total_records,
    ROUND(
        COUNT(*) * 100.0 /
        SUM(COUNT(*)) OVER (),
        2
    ) AS percentage
FROM excelerate_integrated_dataset
WHERE completion_status <> 'N/A'
GROUP BY completion_status
ORDER BY total_records DESC;
```

| Completion Status | Records | Percentage |
|---|---:|---:|
| In Progress | 6,745 | 40.51% |
| Completed | 6,717 | 40.34% |
| Dropped Out | 3,189 | 19.15% |

Among the 16,651 records with reported completion outcomes, 40.34% were completed, 19.15% were dropped out, and 40.51% were still in progress.

## 3. Monthly Signup Trends

### SQL Query

```sql
SELECT
    DATE_TRUNC('month', signup_date)::DATE AS signup_month,
    COUNT(*) AS total_enrollments,
    COUNT(DISTINCT learner_pk) AS unique_learners
FROM excelerate_integrated_dataset
GROUP BY DATE_TRUNC('month', signup_date)
ORDER BY signup_month;
```

### Findings

Signup records cover September 2023 through April 2026. Monthly signup activity was generally stable between September 2023 and March 2026, with most full months recording approximately 1,100–1,250 enrollments.

May 2024 recorded the highest monthly total, with 1,253 enrollments. April 2026 recorded 279 enrollments, but this represents only part of the month because the available signup data ends on April 8, 2026.

The dashboard distinguishes the partial April 2026 period from complete months.

## 4. Learner Distribution by Country

### SQL Query

```sql
SELECT
    home_country,
    COUNT(DISTINCT learner_pk) AS total_learners,
    ROUND(
        COUNT(DISTINCT learner_pk) * 100.0 /
        SUM(COUNT(DISTINCT learner_pk)) OVER (),
        2
    ) AS percentage
FROM excelerate_integrated_dataset
GROUP BY home_country
ORDER BY total_learners DESC;
```

### Findings

| Country | Learners | Percentage |
|---|---:|---:|
| Nigeria | 4,071 | 18.68% |
| Kenya | 2,760 | 12.66% |
| Ghana | 2,708 | 12.42% |
| South Africa | 2,700 | 12.39% |
| Egypt | 1,422 | 6.52% |
| Canada | 1,379 | 6.33% |
| United Kingdom | 1,374 | 6.30% |
| Germany | 1,362 | 6.25% |
| India | 1,351 | 6.20% |
| United States | 1,345 | 6.17% |
| Rwanda | 1,327 | 6.09% |

Learners are represented across 11 countries. Nigeria has the largest share, accounting for 18.68% of unique learners, followed by Kenya, Ghana, and South Africa.

## 5. Learner Distribution by Gender

### SQL Query

```sql
SELECT
    gender,
    COUNT(DISTINCT learner_pk) AS total_learners,
    ROUND(
        COUNT(DISTINCT learner_pk) * 100.0 /
        SUM(COUNT(DISTINCT learner_pk)) OVER (),
        2
    ) AS percentage
FROM excelerate_integrated_dataset
GROUP BY gender
ORDER BY total_learners DESC NULLS LAST;
```

### Findings

| Gender | Learners | Percentage |
|---|---:|---:|
| Male | 8,145 | 37.36% |
| Female | 8,135 | 37.32% |
| Missing | 2,768 | 12.70% |
| Other | 2,751 | 12.62% |

Male and female representation is almost equal. Gender information is missing for 12.70% of learners, which is retained as a separate group in the analysis.

## 6. Learner Age Distribution

### SQL Query

```sql
WITH age_distribution AS (
    SELECT
        CASE
            WHEN age BETWEEN 17 AND 20 THEN '17–20'
            WHEN age BETWEEN 21 AND 25 THEN '21–25'
            WHEN age BETWEEN 26 AND 30 THEN '26–30'
            WHEN age BETWEEN 31 AND 35 THEN '31–35'
            ELSE 'Unknown'
        END AS age_group,
        COUNT(DISTINCT learner_pk) AS total_learners
    FROM excelerate_integrated_dataset
    GROUP BY age_group
)
SELECT
    age_group,
    total_learners,
    ROUND(
        total_learners * 100.0 /
        SUM(total_learners) OVER (),
        2
    ) AS percentage
FROM age_distribution
ORDER BY
    CASE age_group
        WHEN '17–20' THEN 1
        WHEN '21–25' THEN 2
        WHEN '26–30' THEN 3
        WHEN '31–35' THEN 4
        ELSE 5
    END;
```

### Findings

| Age Group | Learners | Percentage |
|---|---:|---:|
| 17–20 | 5,130 | 23.53% |
| 21–25 | 12,600 | 57.80% |
| 26–30 | 3,283 | 15.06% |
| 31–35 | 83 | 0.38% |
| Unknown | 703 | 3.22% |

The 21–25 age group represents the largest share of learners at 57.80%. A total of 81.33% of learners are between 17 and 25 years old. Age information is unavailable for 703 learners.

## 7. Enrollment Distribution by Program Category

### SQL Query

```sql
SELECT
    program_category,
    COUNT(*) AS total_enrollments,
    ROUND(
        COUNT(*) * 100.0 /
        SUM(COUNT(*)) OVER (),
        2
    ) AS percentage
FROM excelerate_integrated_dataset
GROUP BY program_category
ORDER BY total_enrollments DESC;
```

### Findings

| Program Category | Enrollments | Percentage |
|---|---:|---:|
| Health Sciences | 5,373 | 14.52% |
| Security | 4,817 | 13.02% |
| Technology | 4,729 | 12.78% |
| Business | 4,681 | 12.65% |
| Marketing | 4,580 | 12.38% |
| Data & AI | 4,512 | 12.20% |
| Social Sciences & Policy | 2,810 | 7.60% |
| Design & User Experience | 2,798 | 7.56% |
| Environmental & Sustainability | 2,698 | 7.29% |

Health Sciences has the highest number of enrollment records at 14.52%. The distribution is relatively spread across the nine program categories, although the final three categories have smaller shares.

## 8. Enrollment Distribution by Funding Category

### SQL Query

```sql
SELECT
    funding_category,
    COUNT(*) AS total_enrollments,
    ROUND(
        COUNT(*) * 100.0 /
        SUM(COUNT(*)) OVER (),
        2
    ) AS percentage
FROM excelerate_integrated_dataset
GROUP BY funding_category
ORDER BY total_enrollments DESC;
```

### Findings

| Funding Category | Enrollments | Percentage |
|---|---:|---:|
| Fully Funded | 14,931 | 40.36% |
| Partial Scholarship | 14,673 | 39.66% |
| Self-Funded | 7,394 | 19.98% |

Fully funded and partially funded programs together account for 80.02% of enrollment records. Self-funded programs account for the remaining 19.98%.

## 9. Completion Outcomes by Program Category

### SQL Query

```sql
SELECT
    program_category,
    completion_status,
    COUNT(*) AS total_records,
    ROUND(
        COUNT(*) * 100.0 /
        SUM(COUNT(*)) OVER (PARTITION BY program_category),
        2
    ) AS percentage
FROM excelerate_integrated_dataset
WHERE completion_status <> 'N/A'
GROUP BY
    program_category,
    completion_status
ORDER BY
    program_category,
    completion_status;
```

### Findings

Completion rates range from 38.63% to 42.78% across the nine program categories. Dropout rates range from 18.29% to 19.94%.

- Environmental & Sustainability has the highest completion rate at 42.78% and the lowest dropout rate at 18.29%.
- Business has the lowest completion rate at 38.63%.
- Health Sciences has the highest dropout rate at 19.94%.

The differences across categories are relatively small. These results describe the distribution of reported outcomes and do not establish that program category causes differences in completion.

## 10. Completion Outcomes by Funding Category

### SQL Query

```sql
SELECT
    funding_category,
    completion_status,
    COUNT(*) AS total_records,
    ROUND(
        COUNT(*) * 100.0 /
        SUM(COUNT(*)) OVER (PARTITION BY funding_category),
        2
    ) AS percentage
FROM excelerate_integrated_dataset
WHERE completion_status <> 'N/A'
GROUP BY
    funding_category,
    completion_status
ORDER BY
    funding_category,
    completion_status;
```

### Findings

| Funding Category | Completed | Dropped Out | In Progress |
|---|---:|---:|---:|
| Fully Funded | 39.96% | 19.18% | 40.86% |
| Partial Scholarship | 40.04% | 19.53% | 40.44% |
| Self-Funded | 41.70% | 18.36% | 39.94% |

Self-funded programs have the highest completion rate at 41.70% and the lowest dropout rate at 18.36%. The differences between funding categories are small and do not establish a causal relationship between funding type and completion outcomes.

## 11. Completion Outcomes by Country

### SQL Query

```sql
SELECT
    home_country,
    completion_status,
    COUNT(*) AS total_records,
    ROUND(
        COUNT(*) * 100.0 /
        SUM(COUNT(*)) OVER (PARTITION BY home_country),
        2
    ) AS percentage
FROM excelerate_integrated_dataset
WHERE completion_status <> 'N/A'
GROUP BY
    home_country,
    completion_status
ORDER BY
    home_country,
    completion_status;
```

### Findings

- Germany has the highest completion rate at 43.33%.
- Rwanda has the lowest completion rate at 38.02% and the highest dropout rate at 20.33%.
- India has the lowest dropout rate at 16.96%.
- Nigeria has the highest number of records with reported completion outcomes.

The differences across countries are descriptive and do not establish that location influences completion outcomes.

## Key Analysis Considerations

- The analysis uses enrollment records for program, funding, and status distributions. These records do not necessarily represent distinct learners.
- Learner demographic distributions use distinct learner IDs to avoid counting the same learner more than once.
- The integrated dataset contains 21,799 unique learners and 22,006 unique programs because it represents learners and programs linked to the enrollment records.
- N/A completion statuses are retained and reported separately. Completion and dropout percentages are calculated using only the 16,651 records with reported completion outcomes.
- April 2026 signup data covers only part of the month and is not directly comparable with complete months.
- Missing demographic information is presented separately rather than being treated as a known category.

## Tools Used

- PostgreSQL
- pgAdmin 4
- SQL

## Outcome

The SQL analysis provides an overview of learner demographics, program participation, funding distribution, signup trends, application statuses, and reported completion outcomes. The findings inform the project dashboard developed in Looker Studio.
