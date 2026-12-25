# Cohort and Structured Data Extraction

## 1. Cohort

Include all patients with at least one antinuclear antibody (ANA) test result reported as **Positive**. Extract all historical records for the fields below and report the date range covered.

### 1.1 ANA test records

Provide one row per ANA test, including repeat tests. Report test result dates and encounter dates separately.

| Field | Description |
|---|---|
| Patient ID | De-identified patient identifier, consistent across all tables |
| Test name/code | Original ANA test name and local code or LOINC |
| Result | Original test result |
| Titer | Original titer, such as `1:80`, `1:160`, or `1:320`, preserving `<` and `>` symbols |
| Result date/time | Date and time of the test result |
| Reference range | Laboratory reference range or positivity cutoff |
| Test method | Assay method |

### 1.2 Patient groups

Assign each patient to the first group they qualify for, in the order below. Return one row per patient with the de-identified Patient ID and group number (`1`, `2`, or `3`). Leave the group blank for patients who meet none of the criteria.

#### Group 1. ARCTD

Include patients who meet any of the five criteria below. Count each patient once, even if they qualify for multiple conditions. An asterisk (`*`) matches any suffix.

| Condition | ICD-10 codes | Criteria |
|---|---|---|
| Systemic lupus erythematosus (SLE) | `M32.1*` | At least 3 SLE diagnosis records and an ANA titer ≥1:40. For SLE only, exclude patients with any systemic sclerosis (`M34.*`) or dermatomyositis (`M33.*`) diagnosis. |
| Systemic sclerosis (scleroderma) | `M34.*` | At least 1 diagnosis record and an ANA titer ≥1:80. |
| Sjögren’s disease | `M35.0*` | At least 2 diagnosis records. |
| Myositis or dermatomyositis | `G72.41`, `M60.*`, `M33.*` | At least 2 diagnosis records across these codes. |
| Mixed connective tissue disease (MCTD) | `M35.1` | At least 1 diagnosis record. |

#### Group 2. Rheumatic diseases other than ARCTD

Exclude Group 1. Include patients with **at least 2 diagnosis records** in total matching [Table 1](#table-1) or [Table 2](#table-2). Count each record once, even when its code appears in both tables.

#### Group 3. Non-rheumatic diseases

Exclude Groups 1 and 2. Include patients with **fewer than 3 rheumatology encounters** and **no diagnosis records** matching [Table 1](#table-1) or [Table 2](#table-2).

### 1.3 ICD-10 codes for Groups 2 and 3

#### Table 1

| Diagnosis | ICD-10 codes |
|---|---|
| Vasculitis | `M30.1`, `M31.3`, `M31.7` |
| Psoriatic arthritis | `L40.5`, `M07.0`, `M07.1`, `M07.3` |
| Axial spondyloarthritis (axSpA) | `M45`, `M46.8`, `M46.9` |
| Rheumatoid arthritis | `M05`, `M06` |

[Download Table 1 with one row per code (CSV)](table_1_icd10.csv)

#### Table 2

[Download all 1,455 ICD-10 codes and their classifications (CSV)](table_2_icd10.csv)

<details>
<summary>Show all Table 2 codes</summary>

```text
A01.04
A02.23
A18.02
A39.83  A39.84
A54.42
A69.23
B06.82
B26.85
B42.82
D68.62
D86  D86.0  D86.1  D86.2  D86.3  D86.8  D86.89  D86.9
E78.81
E79.0
G98.0
H01.12  H01.121  H01.122  H01.123  H01.124  H01.125  H01.126  H01.129
H44.11  H44.111  H44.112  H44.113  H44.119  H44.13  H44.131  H44.132  H44.133
H44.139
L40  L40.0  L40.1  L40.2  L40.3  L40.4  L40.5  L40.50  L40.51  L40.52  L40.53
L40.54  L40.59  L40.8  L40.9
L41.0  L41.1  L41.3  L41.4
L93.0  L93.1  L93.2
L94.0  L94.1
M05  M05.0  M05.00  M05.01  M05.011  M05.012  M05.019  M05.02  M05.021  M05.022
M05.029  M05.03  M05.031  M05.032  M05.039  M05.04  M05.041  M05.042  M05.049
M05.05  M05.051  M05.052  M05.059  M05.06  M05.061  M05.062  M05.069  M05.07
M05.071  M05.072  M05.079  M05.09  M05.1  M05.10  M05.11  M05.111  M05.112
M05.119  M05.12  M05.121  M05.122  M05.129  M05.13  M05.131  M05.132  M05.139
M05.14  M05.141  M05.142  M05.149  M05.15  M05.151  M05.152  M05.159  M05.16
M05.161  M05.162  M05.169  M05.17  M05.171  M05.172  M05.179  M05.19  M05.2
M05.20  M05.21  M05.211  M05.212  M05.219  M05.22  M05.221  M05.222  M05.229
M05.23  M05.231  M05.232  M05.239  M05.24  M05.241  M05.242  M05.249  M05.25
M05.251  M05.252  M05.259  M05.26  M05.261  M05.262  M05.269  M05.27  M05.271
M05.272  M05.279  M05.29  M05.3  M05.30  M05.31  M05.311  M05.312  M05.319
M05.32  M05.321  M05.322  M05.329  M05.33  M05.331  M05.332  M05.339  M05.34
M05.341  M05.342  M05.349  M05.35  M05.351  M05.352  M05.359  M05.36  M05.361
M05.362  M05.369  M05.37  M05.371  M05.372  M05.379  M05.39  M05.4  M05.40
M05.41  M05.411  M05.412  M05.419  M05.42  M05.421  M05.422  M05.429  M05.43
M05.431  M05.432  M05.439  M05.44  M05.441  M05.442  M05.449  M05.45  M05.451
M05.452  M05.459  M05.46  M05.461  M05.462  M05.469  M05.47  M05.471  M05.472
M05.479  M05.49  M05.5  M05.50  M05.51  M05.511  M05.512  M05.519  M05.52
M05.521  M05.522  M05.529  M05.53  M05.531  M05.532  M05.539  M05.54  M05.541
M05.542  M05.549  M05.55  M05.551  M05.552  M05.559  M05.56  M05.561  M05.562
M05.569  M05.57  M05.571  M05.572  M05.579  M05.59  M05.6  M05.60  M05.61
M05.611  M05.612  M05.619  M05.62  M05.621  M05.622  M05.629  M05.63  M05.631
M05.632  M05.639  M05.64  M05.641  M05.642  M05.649  M05.65  M05.651  M05.652
M05.659  M05.66  M05.661  M05.662  M05.669  M05.67  M05.671  M05.672  M05.679
M05.69  M05.7  M05.70  M05.71  M05.711  M05.712  M05.719  M05.72  M05.721
M05.722  M05.729  M05.73  M05.731  M05.732  M05.739  M05.74  M05.741  M05.742
M05.749  M05.75  M05.751  M05.752  M05.759  M05.76  M05.761  M05.762  M05.769
M05.77  M05.771  M05.772  M05.779  M05.79  M05.8  M05.80  M05.81  M05.811
M05.812  M05.819  M05.82  M05.821  M05.822  M05.829  M05.83  M05.831  M05.832
M05.839  M05.84  M05.841  M05.842  M05.849  M05.85  M05.851  M05.852  M05.859
M05.86  M05.861  M05.862  M05.869  M05.87  M05.871  M05.872  M05.879  M05.89
M05.9
M06  M06.0  M06.00  M06.01  M06.011  M06.012  M06.019  M06.02  M06.021  M06.022
M06.029  M06.03  M06.031  M06.032  M06.039  M06.04  M06.041  M06.042  M06.049
M06.05  M06.051  M06.052  M06.059  M06.06  M06.061  M06.062  M06.069  M06.07
M06.071  M06.072  M06.079  M06.08  M06.09  M06.1  M06.2  M06.20  M06.21  M06.211
M06.212  M06.219  M06.22  M06.221  M06.222  M06.229  M06.23  M06.231  M06.232
M06.239  M06.24  M06.241  M06.242  M06.249  M06.25  M06.251  M06.252  M06.259
M06.26  M06.261  M06.262  M06.269  M06.27  M06.271  M06.272  M06.279  M06.28
M06.29  M06.3  M06.30  M06.31  M06.311  M06.312  M06.319  M06.32  M06.321
M06.322  M06.329  M06.33  M06.331  M06.332  M06.339  M06.34  M06.341  M06.342
M06.349  M06.35  M06.351  M06.352  M06.359  M06.36  M06.361  M06.362  M06.369
M06.37  M06.371  M06.372  M06.379  M06.38  M06.39  M06.4  M06.8  M06.80  M06.81
M06.811  M06.812  M06.819  M06.82  M06.821  M06.822  M06.829  M06.83  M06.831
M06.832  M06.839  M06.84  M06.841  M06.842  M06.849  M06.85  M06.851  M06.852
M06.859  M06.86  M06.861  M06.862  M06.869  M06.87  M06.871  M06.872  M06.879
M06.88  M06.89  M06.9
M08  M08.0  M08.00  M08.01  M08.011  M08.012  M08.019  M08.02  M08.021  M08.022
M08.029  M08.03  M08.031  M08.032  M08.039  M08.04  M08.041  M08.042  M08.049
M08.05  M08.051  M08.052  M08.059  M08.06  M08.061  M08.062  M08.069  M08.07
M08.071  M08.072  M08.079  M08.08  M08.09  M08.1  M08.2  M08.20  M08.21  M08.211
M08.212  M08.219  M08.22  M08.221  M08.222  M08.229  M08.23  M08.231  M08.232
M08.239  M08.24  M08.241  M08.242  M08.249  M08.25  M08.251  M08.252  M08.259
M08.26  M08.261  M08.262  M08.269  M08.27  M08.271  M08.272  M08.279  M08.28
M08.29  M08.3  M08.4  M08.40  M08.41  M08.411  M08.412  M08.419  M08.42  M08.421
M08.422  M08.429  M08.43  M08.431  M08.432  M08.439  M08.44  M08.441  M08.442
M08.449  M08.45  M08.451  M08.452  M08.459  M08.46  M08.461  M08.462  M08.469
M08.47  M08.471  M08.472  M08.479  M08.48  M08.8  M08.80  M08.81  M08.811
M08.812  M08.819  M08.82  M08.821  M08.822  M08.829  M08.83  M08.831  M08.832
M08.839  M08.84  M08.841  M08.842  M08.849  M08.85  M08.851  M08.852  M08.859
M08.86  M08.861  M08.862  M08.869  M08.87  M08.871  M08.872  M08.879  M08.88
M08.89  M08.9  M08.90  M08.91  M08.911  M08.912  M08.919  M08.92  M08.921
M08.922  M08.929  M08.93  M08.931  M08.932  M08.939  M08.94  M08.941  M08.942
M08.949  M08.95  M08.951  M08.952  M08.959  M08.96  M08.961  M08.962  M08.969
M08.97  M08.971  M08.972  M08.979  M08.98  M08.99
M10  M10.0  M10.00  M10.01  M10.011  M10.012  M10.019  M10.02  M10.021  M10.022
M10.029  M10.03  M10.031  M10.032  M10.039  M10.04  M10.041  M10.042  M10.049
M10.05  M10.051  M10.052  M10.059  M10.06  M10.061  M10.062  M10.069  M10.07
M10.071  M10.072  M10.079  M10.08  M10.09  M10.1  M10.10  M10.11  M10.111
M10.112  M10.119  M10.12  M10.121  M10.122  M10.129  M10.13  M10.131  M10.132
M10.139  M10.14  M10.141  M10.142  M10.149  M10.15  M10.151  M10.152  M10.159
M10.16  M10.161  M10.162  M10.169  M10.17  M10.171  M10.172  M10.179  M10.18
M10.19  M10.2  M10.20  M10.21  M10.211  M10.212  M10.219  M10.22  M10.221
M10.222  M10.229  M10.23  M10.231  M10.232  M10.239  M10.24  M10.241  M10.242
M10.249  M10.25  M10.251  M10.252  M10.259  M10.26  M10.261  M10.262  M10.269
M10.27  M10.271  M10.272  M10.279  M10.28  M10.29  M10.3  M10.30  M10.31
M10.311  M10.312  M10.319  M10.32  M10.321  M10.322  M10.329  M10.33  M10.331
M10.332  M10.339  M10.34  M10.341  M10.342  M10.349  M10.35  M10.351  M10.352
M10.359  M10.36  M10.361  M10.362  M10.369  M10.37  M10.371  M10.372  M10.379
M10.38  M10.39  M10.4  M10.40  M10.41  M10.411  M10.412  M10.419  M10.42
M10.421  M10.422  M10.429  M10.43  M10.431  M10.432  M10.439  M10.44  M10.441
M10.442  M10.449  M10.45  M10.451  M10.452  M10.459  M10.46  M10.461  M10.462
M10.469  M10.47  M10.471  M10.472  M10.479  M10.48  M10.49  M10.9
M13  M13.0  M13.1  M13.10  M13.11  M13.111  M13.112  M13.119  M13.12  M13.121
M13.122  M13.129  M13.13  M13.131  M13.132  M13.139  M13.14  M13.141  M13.142
M13.149  M13.15  M13.151  M13.152  M13.159  M13.16  M13.161  M13.162  M13.169
M13.17  M13.171  M13.172  M13.179  M13.8  M13.80  M13.81  M13.811  M13.812
M13.819  M13.82  M13.821  M13.822  M13.829  M13.83  M13.831  M13.832  M13.839
M13.84  M13.841  M13.842  M13.849  M13.85  M13.851  M13.852  M13.859  M13.86
M13.861  M13.862  M13.869  M13.87  M13.871  M13.872  M13.879  M13.88  M13.89
M15  M15.0  M15.3  M15.4  M15.8  M15.9
M16  M16.0  M16.1  M16.10  M16.11  M16.12  M16.2  M16.3  M16.30  M16.31  M16.32
M16.4  M16.5  M16.50  M16.51  M16.52  M16.6  M16.7  M16.9
M17  M17.0  M17.1  M17.10  M17.11  M17.12  M17.2  M17.3  M17.30  M17.31  M17.32
M17.4  M17.5  M17.9
M18  M18.0  M18.1  M18.10  M18.11  M18.12  M18.2  M18.3  M18.30  M18.31  M18.32
M18.4  M18.5  M18.50  M18.51  M18.52  M18.9
M19  M19.0  M19.01  M19.011  M19.012  M19.019  M19.02  M19.021  M19.022  M19.029
M19.03  M19.031  M19.032  M19.039  M19.04  M19.041  M19.042  M19.049  M19.07
M19.071  M19.072  M19.079  M19.1  M19.11  M19.111  M19.112  M19.119  M19.12
M19.121  M19.122  M19.129  M19.13  M19.131  M19.132  M19.139  M19.14  M19.141
M19.142  M19.149  M19.17  M19.171  M19.172  M19.179  M19.2  M19.21  M19.211
M19.212  M19.219  M19.22  M19.221  M19.222  M19.229  M19.23  M19.231  M19.232
M19.239  M19.24  M19.241  M19.242  M19.249  M19.27  M19.271  M19.272  M19.279
M19.9  M19.90  M19.91  M19.92  M19.93
M1A  M1A.0  M1A.00  M1A.00X0  M1A.00X1  M1A.01  M1A.011  M1A.0110  M1A.0111
M1A.012  M1A.0120  M1A.0121  M1A.019  M1A.0190  M1A.0191  M1A.02  M1A.021
M1A.0210  M1A.0211  M1A.022  M1A.0220  M1A.0221  M1A.029  M1A.0290  M1A.0291
M1A.03  M1A.031  M1A.0310  M1A.0311  M1A.032  M1A.0320  M1A.0321  M1A.039
M1A.0390  M1A.0391  M1A.04  M1A.041  M1A.0410  M1A.0411  M1A.042  M1A.0420
M1A.0421  M1A.049  M1A.0490  M1A.0491  M1A.05  M1A.051  M1A.0510  M1A.0511
M1A.052  M1A.0520  M1A.0521  M1A.059  M1A.0590  M1A.0591  M1A.06  M1A.061
M1A.0610  M1A.0611  M1A.062  M1A.0620  M1A.0621  M1A.069  M1A.0690  M1A.0691
M1A.07  M1A.071  M1A.0710  M1A.0711  M1A.072  M1A.0720  M1A.0721  M1A.079
M1A.0790  M1A.0791  M1A.08  M1A.08X0  M1A.08X1  M1A.09  M1A.09X0  M1A.09X1
M1A.1  M1A.10  M1A.10X0  M1A.10X1  M1A.11  M1A.111  M1A.1110  M1A.1111  M1A.112
M1A.1120  M1A.1121  M1A.119  M1A.1190  M1A.1191  M1A.12  M1A.121  M1A.1210
M1A.1211  M1A.122  M1A.1220  M1A.1221  M1A.129  M1A.1290  M1A.1291  M1A.13
M1A.131  M1A.1310  M1A.1311  M1A.132  M1A.1320  M1A.1321  M1A.139  M1A.1390
M1A.1391  M1A.14  M1A.141  M1A.1410  M1A.1411  M1A.142  M1A.1420  M1A.1421
M1A.149  M1A.1490  M1A.1491  M1A.15  M1A.151  M1A.1510  M1A.1511  M1A.152
M1A.1520  M1A.1521  M1A.159  M1A.1590  M1A.1591  M1A.16  M1A.161  M1A.1610
M1A.1611  M1A.162  M1A.1620  M1A.1621  M1A.169  M1A.1690  M1A.1691  M1A.17
M1A.171  M1A.1710  M1A.1711  M1A.172  M1A.1720  M1A.1721  M1A.179  M1A.1790
M1A.1791  M1A.18  M1A.18X0  M1A.18X1  M1A.19  M1A.19X0  M1A.19X1  M1A.2  M1A.20
M1A.20X0  M1A.20X1  M1A.21  M1A.211  M1A.2110  M1A.2111  M1A.212  M1A.2120
M1A.2121  M1A.219  M1A.2190  M1A.2191  M1A.22  M1A.221  M1A.2210  M1A.2211
M1A.222  M1A.2220  M1A.2221  M1A.229  M1A.2290  M1A.2291  M1A.23  M1A.231
M1A.2310  M1A.2311  M1A.232  M1A.2320  M1A.2321  M1A.239  M1A.2390  M1A.2391
M1A.24  M1A.241  M1A.2410  M1A.2411  M1A.242  M1A.2420  M1A.2421  M1A.249
M1A.2490  M1A.2491  M1A.25  M1A.251  M1A.2510  M1A.2511  M1A.252  M1A.2520
M1A.2521  M1A.259  M1A.2590  M1A.2591  M1A.26  M1A.261  M1A.2610  M1A.2611
M1A.262  M1A.2620  M1A.2621  M1A.269  M1A.2690  M1A.2691  M1A.27  M1A.271
M1A.2710  M1A.2711  M1A.272  M1A.2720  M1A.2721  M1A.279  M1A.2790  M1A.2791
M1A.28  M1A.28X0  M1A.28X1  M1A.29  M1A.29X0  M1A.29X1  M1A.3  M1A.30  M1A.30X0
M1A.30X1  M1A.31  M1A.311  M1A.3110  M1A.3111  M1A.312  M1A.3120  M1A.3121
M1A.319  M1A.3190  M1A.3191  M1A.32  M1A.321  M1A.3210  M1A.3211  M1A.322
M1A.3220  M1A.3221  M1A.329  M1A.3290  M1A.3291  M1A.33  M1A.331  M1A.3310
M1A.3311  M1A.332  M1A.3320  M1A.3321  M1A.339  M1A.3390  M1A.3391  M1A.34
M1A.341  M1A.3410  M1A.3411  M1A.342  M1A.3420  M1A.3421  M1A.349  M1A.3490
M1A.3491  M1A.35  M1A.351  M1A.3510  M1A.3511  M1A.352  M1A.3520  M1A.3521
M1A.359  M1A.3590  M1A.3591  M1A.36  M1A.361  M1A.3610  M1A.3611  M1A.362
M1A.3620  M1A.3621  M1A.369  M1A.3690  M1A.3691  M1A.37  M1A.371  M1A.3710
M1A.3711  M1A.372  M1A.3720  M1A.3721  M1A.379  M1A.3790  M1A.3791  M1A.38
M1A.38X0  M1A.38X1  M1A.39  M1A.39X0  M1A.39X1  M1A.4  M1A.40  M1A.40X0
M1A.40X1  M1A.41  M1A.411  M1A.4110  M1A.4111  M1A.412  M1A.4120  M1A.4121
M1A.419  M1A.4190  M1A.4191  M1A.42  M1A.421  M1A.4210  M1A.4211  M1A.422
M1A.4220  M1A.4221  M1A.429  M1A.4290  M1A.4291  M1A.43  M1A.431  M1A.4310
M1A.4311  M1A.432  M1A.4320  M1A.4321  M1A.439  M1A.4390  M1A.4391  M1A.44
M1A.441  M1A.4410  M1A.4411  M1A.442  M1A.4420  M1A.4421  M1A.449  M1A.4490
M1A.4491  M1A.45  M1A.451  M1A.4510  M1A.4511  M1A.452  M1A.4520  M1A.4521
M1A.459  M1A.4590  M1A.4591  M1A.46  M1A.461  M1A.4610  M1A.4611  M1A.462
M1A.4620  M1A.4621  M1A.469  M1A.4690  M1A.4691  M1A.47  M1A.471  M1A.4710
M1A.4711  M1A.472  M1A.4720  M1A.4721  M1A.479  M1A.4790  M1A.4791  M1A.48
M1A.48X0  M1A.48X1  M1A.49  M1A.49X0  M1A.49X1  M1A.9  M1A.9XX0  M1A.9XX1
M45  M45.0  M45.1  M45.2  M45.3  M45.4  M45.5  M45.6  M45.7  M45.8  M45.9  M45.A
M45.A0  M45.A1  M45.A2  M45.A3  M45.A4  M45.A5  M45.A6  M45.A7  M45.A8  M45.AB
M46  M46.0  M46.00  M46.01  M46.02  M46.03  M46.04  M46.05  M46.06  M46.07
M46.08  M46.09  M46.1  M46.8  M46.80  M46.81  M46.82  M46.83  M46.84  M46.85
M46.86  M46.87  M46.88  M46.89  M46.9  M46.90  M46.91  M46.92  M46.93  M46.94
M46.95  M46.96  M46.97  M46.98  M46.99
M77.2  M77.20  M77.21  M77.22
```

</details>

## 2. Structured Data

### 2.1 Demographics

| Field | Description |
|---|---|
| Patient ID | Patient identifier |
| Date of birth | Date of birth or age and the date to which that age applies |
| Sex | Original sex category |
| Race | Original race category |

### 2.2 Encounters

| Field | Description |
|---|---|
| Patient ID | Patient identifier |
| Encounter ID | Unique identifier for the encounter |
| Encounter date/time | Visit or contact date/time, such as `CONTACT_DATE` |
| Department/specialty | Department or clinical specialty |
| Encounter type | Original encounter type, such as outpatient, emergency, inpatient, telephone, or virtual |

### 2.3 Diagnoses

Extract all diagnosis records. Retain repeated diagnoses and complete ICD codes, including subcodes.

| Field | Description |
|---|---|
| Patient ID | Patient identifier |
| Encounter ID | Associated encounter identifier |
| ICD code | Complete diagnosis code, including subcodes |
| Coding system/version | ICD-10, ICD-10-CM, or the applicable coding system |
| Diagnosis name | Original diagnosis description |
| Encounter date/time | Date/time of the associated encounter |
| Diagnosis date/time | Date/time recorded for the diagnosis |

Provide one row per diagnosis record, retaining its associated encounter and dates.

### 2.4 Medications

Extract all records for these medications, including records under their brand names.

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
| Drug code/system | Local code, RxNorm, or other identifier and coding system |
| Order/record date/time | Prescription or medication record date/time |
| Medication source | Prescription, administration, or medication list |
| Encounter ID | Associated encounter identifier |
| Start/end date | Medication start and end dates |

### 2.5 Laboratory Tests

Extract all results for these tests.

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
| Test name/code | Original test name and local code or LOINC |
| Original result | Original result text, preserving `<`, `>`, and Positive/Negative values |
| Numeric value | Numeric result |
| Unit | Measurement unit |
| Result date/time | Date/time of the test result |
| Reference range | Laboratory reference range |
| Encounter ID | Associated encounter identifier |
| Encounter date/time | Associated encounter date/time |

Provide one row per test result, including repeated tests, with the original result, unit, and result date/time.

### 2.6 Insurance

Provide Patient ID, the original insurance category, and the associated date.
