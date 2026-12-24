# Cohort and Structured Data Extraction

## 1. Cohort

Include patients with at least one ANA (antinuclear antibody) test result reported as **Positive**.

Extract all available historical records for these patients and specify the available date range.

For ANA, provide all available test records with the following fields:

| Field | Description |
|---|---|
| Patient ID | De-identified patient identifier, consistent across all tables |
| Test name/code | Original ANA test name and local code or LOINC, if available |
| Result | Original test result |
| Titer | Original titer, such as `1:80`, `1:160`, or `1:320`, preserving `<` and `>` symbols |
| Result date/time | Date and time of the test result |
| Reference range | Laboratory reference range or positivity cutoff |
| Test method | Assay method, if available |

Retain repeated ANA tests. Provide test result dates and encounter dates separately.

## 2. Structured Data

### 2.1 Demographics

| Field | Description |
|---|---|
| Patient ID | Patient identifier |
| Date of birth | Date of birth; alternatively, age and the date to which that age applies |
| Sex | Original sex category |
| Race | Original race category |

### 2.2 Encounters

| Field | Description |
|---|---|
| Patient ID | Patient identifier |
| Encounter ID | Unique identifier for the encounter |
| Encounter date/time | Visit or contact date/time, such as `CONTACT_DATE` |
| Department/specialty | Department or clinical specialty |
| Encounter type | Outpatient, emergency, inpatient, telephone, virtual, etc. |

### 2.3 Diagnoses

Extract all available diagnosis records, preserving repeated records and complete ICD codes.

| Field | Description |
|---|---|
| Patient ID | Patient identifier |
| Encounter ID | Associated encounter identifier, if available |
| ICD code | Complete diagnosis code, including subcodes |
| Coding system/version | ICD-10, ICD-10-CM, or the applicable coding system |
| Diagnosis name | Original diagnosis description |
| Encounter date/time | Date/time of the associated encounter, if available |
| Diagnosis date/time | Date/time recorded for the diagnosis, if available |

Provide one row per diagnosis record, retaining its associated encounter and dates.

### 2.4 Medications

Extract all available records for the following medications, including records under corresponding brand names:

- Adalimumab
- Certolizumab pegol
- Etanercept
- Golimumab
- Infliximab
- Hydralazine
- Minocycline

| Field | Description |
|---|---|
| Patient ID | Patient identifier |
| Drug name | Generic name and original recorded drug name |
| Drug code/system | Local code, RxNorm, or other identifier and coding system, if available |
| Order/record date/time | Prescription or medication record date/time |
| Medication source | Prescription, administration, or medication list |
| Encounter ID | Associated encounter identifier, if available |
| Start/end date | Medication start and end dates, if available |

### 2.5 Laboratory Tests

Extract all available results for:

- ANA screening and titer
- Anti-double-stranded DNA (dsDNA) antibody
- Hemoglobin (HGB)
- Platelet count (PLT)
- White blood cell count (WBC)
- C-reactive protein (CRP)
- Erythrocyte sedimentation rate (ESR)
- Creatinine

| Field | Description |
|---|---|
| Patient ID | Patient identifier |
| Test name/code | Original test name and local code or LOINC, if available |
| Original result | Original result text, preserving `<`, `>`, and Positive/Negative values |
| Numeric value | Numeric result, if available |
| Unit | Measurement unit |
| Result date/time | Date/time of the test result |
| Reference range | Laboratory reference range, if available |
| Encounter ID | Associated encounter identifier, if available |
| Encounter date/time | Associated encounter date/time, if available |

Provide one row per test result, including repeated tests, with the original result, unit, and result date/time.

### 2.6 Insurance

Provide Patient ID, the original insurance category, and its associated date, if available.
