# Data Cleaning and Integration

## 1. Overview

This stage involved cleaning three datasets provided during the Excelerate Data Visualization Internship and combining them into a single integrated dataset.

The work was carried out in PostgreSQL using pgAdmin 4, with the original imported tables preserved. Separate clean tables were created so that the original data remained unchanged.

The three datasets were:

- `learners_demographics`
- `organization_programs`
- `registration_enrollments`

## 2. Data Cleaning

### 2.1 Learners Demographics

**Original records:** 31,412  
**Final records:** 31,412

The following cleaning activities were performed:

- Removed leading and trailing whitespace from relevant text fields and learner IDs.
- Standardized gender values into `Female`, `Male`, and `Other`.
- Standardized country names and abbreviations into consistent country names.
- Consolidated variations in academic major names, including Computer Science, Business Administration, and Information Technology.
- Standardized degree levels into four categories: Undergraduate, Masters, PhD, and Postgraduate.
- Converted 326 negative age values to NULL because they were invalid.
- Retained existing missing age and gender values rather than inventing replacements.

**Final validation:** 31,412 records, 31,412 unique learner IDs, and no duplicate learner IDs.

### 2.2 Organization Programs

**Original imported records:** 32,320  
**Final records:** 32,319

The following cleaning activities were performed:

- Removed one completely empty row.
- Removed leading and trailing whitespace from program IDs.
- Standardized funding categories:
  - `fully funded` became `Fully Funded`.
  - `PARTIAL` and `Partial Scholarship` became `Partial Scholarship`.
  - `Self-Funded` was retained.
- Reviewed program categories, managing organizations, host countries, and program durations for inconsistencies.
- Retained repeated program names because they represented separate program records with distinct IDs.

**Final validation:** 32,319 records, 32,319 unique program IDs, no duplicate IDs, and no missing values.

### 2.3 Registration Enrollments

**Original records:** 36,998  
**Final records:** 36,998

The following cleaning activities were performed:

- Removed leading and trailing whitespace from enrollment, learner, and program IDs.
- Standardized application status values, including capitalization variations.
- Standardized completion status values, including capitalization variations.
- Converted signup and application dates from text into PostgreSQL DATE fields. The different date formats were handled during conversion.
- Converted match confidence values into NUMERIC(5,2), removing percentage symbols where present.
- Preserved the original percentage scale, with scores ranging from 45 to 99.
- Retained 1,904 missing match confidence values as NULL.
- Investigated negative lead times and confirmed that they represented the difference between application and signup dates. They were retained rather than altered.
- Investigated `N/A` completion status values. They were retained because their precise business meaning could not be established from the available data.

**Final validation:** 36,998 records, 36,998 unique enrollment IDs, no duplicate enrollment IDs, and no missing enrollment IDs or foreign keys.

## 3. ID Matching and Standardization

The three datasets contained IDs with different prefixes, suffixes, and capitalization patterns.

For example, learner IDs appeared in formats such as:

- `SYS-EX-STU-...-RAW`
- `LRN_EX-STU-..._SYS`
- `LRN_EX-STU-...`

Program IDs also appeared with different prefixes and suffixes.

To connect the datasets reliably, normalized IDs were generated within SQL queries. Prefixes and suffixes were removed for matching, and the resulting codes were converted to uppercase.

The original ID values in the three cleaned source tables were preserved.

Matching validation confirmed:

- All 36,998 enrollment records matched a learner record.
- All 36,998 enrollment records matched a program record.
- No unmatched enrollment records remained.

## 4. Data Integration

The three cleaned tables were combined into a new table named:

`excelerate_integrated_dataset`

The registration enrollments table served as the main table because each record represented an enrollment.

LEFT JOIN operations were used to connect:

- `learners_demographics_clean`
- `organization_programs_clean`

Normalized learner and program IDs were used as the join keys.

The integrated dataset contains enrollment information, learner demographics, and program details in one table.

### Final Integrated Dataset Structure

The resulting table contains 26 columns covering:

- Enrollment IDs, learner references, and program references
- Signup and application dates
- Lead time, application status, completion status, and match confidence
- Learner names, ages, gender, country, institution, faculty, major, and degree level
- Program names, categories, managing organizations, host countries, durations, and funding categories

## 5. Final Integration Cleanup

After integration, the five ID columns were standardized to uppercase in `excelerate_integrated_dataset`:

- `enrollment_pk`
- `learner_fk`
- `program_fk`
- `learner_pk`
- `program_pk`

This final update was applied only to the integrated table. The three cleaned source tables were not modified by this step.

The numeric match confidence field remained numeric. Missing values remained NULL.

## 6. Final Validation Results

| Validation | Result |
|---|---:|
| Learner demographics records | 31,412 |
| Organization program records | 32,319 |
| Enrollment records | 36,998 |
| Integrated dataset records | 36,998 |
| Fully matched enrollment records | 36,998 |
| Missing learner matches | 0 |
| Missing program matches | 0 |
| Duplicate enrollment IDs | 0 |
| ID capitalization inconsistencies in integrated table | 0 |
| Missing match confidence scores | 1,904 |

## 7. Data Quality Considerations

Some data limitations were retained rather than corrected through assumptions:

- Missing learner age and gender values were preserved.
- Missing match confidence scores were preserved as NULL.
- Negative lead times were retained because they reflected the difference between the two supplied dates.
- `N/A` completion statuses were retained because their exact meaning was not documented.
- Repeated program names were retained because the associated program IDs were distinct.

These considerations are important when interpreting the results of subsequent analysis.

## 8. Outcome

The three datasets were successfully cleaned and integrated into `excelerate_integrated_dataset`.

The final table contains 36,998 enrollment records, with every enrollment matched to its corresponding learner and program record. The original imported tables and separate cleaned tables were preserved.
