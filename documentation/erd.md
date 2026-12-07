# Entity Relationship Diagram (ERD)

## Overview

The Entity Relationship Diagram (ERD) illustrates the structure and relationships between the three datasets used in this project:

1. **Learner Demographics:** Contains information about learners, including their age, gender, country, academic major, and degree level.
2. **Organization Programs:** Contains information about available programs, including program categories, managing organizations, host countries, duration, and funding categories.
3. **Registration Enrollments:** Contains enrollment and application records, including signup dates, application dates, application statuses, and completion statuses.

The three tables were connected using learner and program identifiers to create the integrated dataset used for the SQL analysis and dashboard.

## Database Relationships

The data model contains two one-to-many relationships:

- **Learner Demographics to Registration Enrollments:** One learner can have multiple enrollment records, while each enrollment record is associated with one learner.
- **Organization Programs to Registration Enrollments:** One program can have multiple enrollment records, while each enrollment record is associated with one program.

### Primary and Foreign Keys

| Table | Key | Column |
|---|---|---|
| Learner Demographics | Primary Key (PK) | `learner_pk` |
| Organization Programs | Primary Key (PK) | `program_pk` |
| Registration Enrollments | Primary Key (PK) | `enrollment_pk` |
| Registration Enrollments | Foreign Key (FK) | `learner_fk` |
| Registration Enrollments | Foreign Key (FK) | `program_fk` |

## Entity Relationship Diagram

```mermaid
erDiagram
    LEARNERS_DEMOGRAPHICS_CLEAN ||--o{ REGISTRATION_ENROLLMENTS_CLEAN : "has"
    ORGANIZATION_PROGRAMS_CLEAN ||--o{ REGISTRATION_ENROLLMENTS_CLEAN : "has"

    LEARNERS_DEMOGRAPHICS_CLEAN {
        string learner_pk PK
        string student_full_name
        integer age
        string gender
        string home_country
        string base_institution
        string ex_college_faculty
        string academic_major
        string degree_level
    }

    ORGANIZATION_PROGRAMS_CLEAN {
        string program_pk PK
        string program_name
        string program_category
        string managing_organization
        string host_country
        integer duration_weeks
        string funding_category
    }

    REGISTRATION_ENROLLMENTS_CLEAN {
        string enrollment_pk PK
        string learner_fk FK
        string program_fk FK
        date signup_date
        date application_date
        integer lead_time_days
        string application_status
        numeric match_confidence_pct
        string completion_status
    }
```

## Integrated Dataset

The three cleaned tables were joined to produce the `excelerate_integrated_dataset` table in PostgreSQL.

The integrated table contains **36,998 enrollment records and 25 columns**. All enrollment records were successfully matched to their corresponding learner and program records during integration.

The integrated dataset serves as the primary data source for the SQL analysis and Looker Studio dashboard.

## Tools

- PostgreSQL
- pgAdmin 4
- Supabase
