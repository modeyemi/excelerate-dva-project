# Exploratory Data Analysis (EDA) Findings

## 1. Overview

This document summarizes the initial exploratory data analysis performed on the three datasets used in this individual project developed as part of the Excelerate Data Visualization Internship.

The purpose of the EDA was to understand the structure and contents of the datasets, examine distributions, check for missing and duplicate records, and identify data quality issues that may require attention during the cleaning stage.

The analysis was conducted using PostgreSQL through pgAdmin 4. The original imported tables were not modified during this stage.

## 2. Dataset Overview

The project contains three imported tables:

| Table | Description | Imported Records |
|---|---|---:|
| `learners_demographics` | Learner demographic and academic information | 31,412 |
| `organization_programs` | Information about programs, organizations, and host countries | 32,320 |
| `registration_enrollments` | Learner registrations, applications, and completion information | 36,998 |
| **Total** | | **100,730** |

**Note:** The `organization_programs` table contains one fully empty row. The actual number of records is 32,319.

---

## 3. Learners Demographics

### 3.1 Dataset Structure

The `learners_demographics` table contains 31,412 records and 9 columns:

- `learner_pk`
- `student_full_name`
- `age`
- `gender`
- `home_country`
- `base_institution`
- `ex_college_faculty`
- `academic_major`
- `degree_level`

### 3.2 Missing Values

| Column | Missing Records |
|---|---:|
| learner_pk | 0 |
| student_full_name | 0 |
| age | 668 |
| gender | 3,945 |
| home_country | 0 |
| base_institution | 0 |
| ex_college_faculty | 0 |
| academic_major | 0 |
| degree_level | 0 |

Missing values were found in the `age` and `gender` columns.

### 3.3 Duplicate Records

No duplicate values were found in `learner_pk`.

### 3.4 Gender Distribution

The column contains seven distinct values:

| Gender Value | Record Count |
|---|---:|
| Other | 3,930 |
| female | 3,912 |
| Female | 3,952 |
| F | 3,992 |
| male | 3,859 |
| Male | 3,898 |
| M | 3,924 |
| NULL | 3,945 |

The results show inconsistent capitalization and different labels for what appear to be the same gender categories. For example, `F`, `Female`, and `female` may represent the same category. The same applies to `M`, `Male`, and `male`.

These variations will require standardization during cleaning.

### 3.5 Home Country

The column contains 27 distinct raw values, including country names, abbreviations, and variations in capitalization.

Examples include:

- Nigeria, nigeria, NIGERIA, NGA
- Ghana, ghana, GHA
- Kenya, kenya, KEN
- South Africa, south africa, ZAF
- Egypt, EGY
- Canada, CAN
- United Kingdom, UK
- United States, USA
- Germany, DEU
- India, IND
- Rwanda, RWA

These values represent 11 countries, but the different formats may affect grouping and analysis. Country names and codes will need to be mapped to consistent labels.

### 3.6 Base Institution

All 31,412 records contain `Excelerate` as the base institution.

There is no variation in this column.

### 3.7 College Faculty

The column contains 14 raw values, although they represent seven faculties.

Some values have additional spaces. For example:

- `Chaifetz School of Business`
- `  Chaifetz School of Business `

Similar variations were found across the other faculty names.

Leading and trailing spaces will need to be removed during cleaning.

### 3.8 Academic Major

The column contains 21 distinct raw values.

Some labels appear to refer to the same academic major:

- `Data Analytics` and `data analytics`
- `CS`, `Comp Sci`, and `Computer Science`
- `IT` and `Information Technology`
- `Business Admin` and `Business Administration`

These possible equivalences will need to be reviewed before standardizing the categories.

### 3.9 Degree Level

Eight distinct values were identified:

| Degree Level | Record Count |
|---|---:|
| PhD | 4,044 |
| B.Sc. | 3,991 |
| masters | 3,936 |
| Masters | 3,927 |
| undergraduate | 3,889 |
| Postgraduate | 3,887 |
| M.Sc. | 3,876 |
| Undergraduate | 3,862 |

There are capitalization inconsistencies, as seen in `masters` and `Masters`, and `undergraduate` and `Undergraduate`.

`Masters` and `Postgraduate` may represent different levels of detail, so they should not automatically be combined.

### 3.10 Age Analysis

| Measure | Result |
|---|---:|
| Minimum age | -4 |
| Maximum age | 35 |
| Average age | 22.31 |
| Median age | 23 |
| Missing values | 668 |

The minimum age of -4 is invalid and requires investigation. It should not be replaced with an assumed age.

### 3.11 Summary of Findings

The main issues identified in the learner demographics dataset are:

- Missing values in age and gender.
- Inconsistent gender labels and capitalization.
- Country names represented by different names, codes, and capitalization.
- Leading and trailing spaces in faculty names.
- Possible duplicate category labels in academic majors.
- Inconsistent capitalization in degree levels.
- An invalid negative age value.
- No duplicate learner IDs.
- Only one base institution across all records.

---

## 4. Organization Programs

### 4.1 Dataset Structure

The `organization_programs` table contains 32,320 imported rows and 7 columns:

- `program_pk`
- `program_name`
- `program_category`
- `managing_organization`
- `host_country`
- `duration_weeks`
- `funding_category`

One row is completely empty, leaving 32,319 actual records.

### 4.2 Missing Values

Exactly one NULL value was found in each of the seven columns.

The missing values belong to the same fully empty row. This row will be removed during cleaning.

### 4.3 Duplicate Records

No duplicate values were found in `program_pk`.

### 4.4 Program Categories

Nine distinct program categories were identified:

| Program Category | Record Count |
|---|---:|
| Health Sciences | 4,702 |
| Technology | 4,125 |
| Business | 4,094 |
| Security | 4,086 |
| Data & AI | 4,036 |
| Marketing | 4,036 |
| Design & User Experience | 2,488 |
| Environmental & Sustainability | 2,377 |
| Social Sciences & Policy | 2,375 |

No obvious spelling or capitalization variations were identified in these categories.

### 4.5 Managing Organizations

Eight distinct organizations were identified:

| Managing Organization | Record Count |
|---|---:|
| European Study Abroad Hub | 4,128 |
| Excelerate Study Abroad Network | 4,077 |
| Excelerate Partner Hub | 4,060 |
| Global Digital Fellowships Org | 4,037 |
| Asia-Pacific Academic Alliance | 4,024 |
| Pan-African Academic Exchange | 4,007 |
| Excelerate Global Education | 4,005 |
| EX Madrid Campus Exchange | 3,981 |

No obvious variations were identified in the organization names.

### 4.6 Host Countries

Ten host countries were identified:

| Host Country | Record Count |
|---|---:|
| Australia | 3,286 |
| United Kingdom | 3,284 |
| Spain | 3,269 |
| Singapore | 3,256 |
| Ghana | 3,248 |
| Japan | 3,229 |
| Kenya | 3,227 |
| Germany | 3,196 |
| South Africa | 3,165 |
| Canada | 3,159 |

No obvious variations were identified in the country names.

### 4.7 Program Duration

| Measure | Result |
|---|---:|
| Minimum duration | 6 weeks |
| Maximum duration | 16 weeks |
| Average duration | 9.75 weeks |
| Median duration | 8 weeks |

No obvious invalid duration values were identified.

### 4.8 Funding Category

Five distinct values were identified, including the NULL value:

| Funding Category | Record Count |
|---|---:|
| Fully Funded | 6,495 |
| fully funded | 6,490 |
| Self-Funded | 6,483 |
| Partial Scholarship | 6,480 |
| PARTIAL | 6,371 |
| NULL | 1 |

`Fully Funded` and `fully funded` appear to represent the same category but differ in capitalization.

`Partial Scholarship` and `PARTIAL` may also represent the same category, but this needs to be confirmed before combining them.

### 4.9 Summary of Findings

The main issues identified in the organization programs dataset are:

- One fully empty row, resulting in one NULL in every column.
- Inconsistent program ID formats, capitalization, and spacing.
- Inconsistent capitalization in funding categories.
- Possible differences in the labels `Partial Scholarship` and `PARTIAL` that need to be reviewed.
- No duplicate program IDs.
- Nine program categories, eight managing organizations, and ten host countries.
- Program duration ranges from 6 to 16 weeks, with an average of 9.75 weeks.

---

## 5. Registration Enrollments

### 5.1 Dataset Structure

The `registration_enrollments` table contains 36,998 records and 9 columns:

- `enrollment_pk`
- `learner_fk`
- `program_fk`
- `signup_date`
- `application_date`
- `lead_time_days`
- `application_status`
- `match_confidence_pct`
- `completion_status`

### 5.2 Missing Values

| Column | Missing Records |
|---|---:|
| enrollment_pk | 0 |
| learner_fk | 0 |
| program_fk | 0 |
| signup_date | 0 |
| application_date | 0 |
| lead_time_days | 0 |
| application_status | 0 |
| match_confidence_pct | 1,904 |
| completion_status | 0 |

The only SQL NULL values found in this table are in `match_confidence_pct`.

### 5.3 Duplicate Records

No duplicate values were found in `enrollment_pk`.

### 5.4 ID Formatting

The ID columns contain variations in capitalization, formatting, and spacing.

Some IDs include leading and trailing spaces, while others use different capitalization.

These inconsistencies may affect matching between enrollment records and the learner and program tables. They will need to be standardized before checking relationships between the tables.

### 5.5 Date Formatting

The `signup_date` and `application_date` columns contain multiple date formats.

Examples include:

- `24/11/2024`
- `2024-04-03`
- `Jan 01, 2026`

The different formats will need to be standardized into a consistent date format during cleaning.

### 5.6 Application Status

Nine distinct application status values were identified:

| Application Status | Record Count |
|---|---:|
| Accepted | 4,200 |
| enrolled | 4,181 |
| ACCEPTED | 4,141 |
| pending | 4,135 |
| Enrolled | 4,129 |
| Completed | 4,073 |
| Withdrawn | 4,068 |
| Applied | 4,042 |
| Rejected | 4,029 |

The results show capitalization inconsistencies:

- `Accepted` and `ACCEPTED`
- `enrolled` and `Enrolled`
- `pending` appears in lowercase.

These labels will need to be standardized.

### 5.7 Completion Status

Six distinct values were identified:

| Completion Status | Record Count |
|---|---:|
| N/A | 20,347 |
| in progress | 3,431 |
| Completed | 3,377 |
| COMPLETED | 3,340 |
| In Progress | 3,314 |
| Dropped Out | 3,189 |

The following capitalization inconsistencies were identified:

- `Completed` and `COMPLETED`
- `in progress` and `In Progress`

`N/A` appears in 20,347 records. It is stored as text rather than SQL NULL, and its meaning needs to be understood before deciding how to handle it.

### 5.8 Lead Time Analysis

| Measure | Result |
|---|---:|
| Minimum lead time | -2 days |
| Maximum lead time | 90 days |
| Average lead time | 15.08 days |
| Median lead time | 7 days |

A total of **3,119 records** have negative lead times.

A sample of ten affected records showed that the application date was two days earlier than the signup date in every case, corresponding to a lead time of -2 days.

This suggests a possible issue with the date order or lead time calculation. The records require further investigation before any values are changed.

### 5.9 Match Confidence

The `match_confidence_pct` column was imported as TEXT because some values contain percentage signs.

The EDA identified:

- 1,904 missing values.
- Numeric-looking values stored as text, such as `75.28` and `60.67`.
- Other values containing percentage signs, such as `56.5%` and `93.2%`.
- A minimum value of 45.
- A maximum value of 99.

The values fall within the expected 0–100 percentage range.

The column will need formatting standardization and conversion to a numeric data type during cleaning. The percentage signs can be removed without dividing the values by 100.

### 5.10 Summary of Findings

The main issues identified in the registration enrollments dataset are:

- Missing match confidence values in 1,904 records.
- Inconsistent capitalization in application and completion status labels.
- `N/A` stored as text in the completion status column.
- Mixed date formats in signup and application dates.
- Inconsistent ID capitalization, spacing, and formatting.
- 3,119 records with negative lead times.
- Match confidence values stored as text, with some containing percentage signs.
- No duplicate enrollment IDs.

---

## 6. Overall EDA Summary

The initial EDA identified several data quality issues across the three datasets.

| Dataset | Main Issues Identified |
|---|---|
| Learners Demographics | Missing age and gender values, inconsistent categories, extra spaces, invalid negative age |
| Organization Programs | One fully empty row, inconsistent program IDs, inconsistent funding labels |
| Registration Enrollments | Missing match confidence values, mixed date formats, inconsistent statuses and IDs, negative lead times, percentage formatting differences |

### Key Observations

1. All three tables contain data that requires some level of standardization.
2. Missing values are present in selected columns rather than across every column.
3. Several categorical columns contain inconsistent labels or capitalization.
4. Some ID columns contain extra spaces and inconsistent formatting.
5. The registration table has date and lead time issues that need further investigation.
6. The original imported tables have been preserved without changes during EDA.

## 7. Next Stage

The next stage of the project is data cleaning and preparation.

The cleaning process will address the identified issues, standardize formats and categories, investigate unusual values, and prepare the datasets for integration and further SQL analysis.

The original imported tables will remain unchanged, while cleaned versions will be created separately.
