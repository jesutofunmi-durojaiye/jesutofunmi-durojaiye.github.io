Healthcare Operations and Financial Intelligence

An AnalystLab Africa Experience Lab Week 3 data analytics project using SQL Server and Power BI to examine encounter patterns, claim costs, payer coverage, and procedure utilization.

 Business question

How can hospital operations teams use historical encounter, payer, and procedure data to understand demand, recorded costs, coverage gaps, and procedure utilization?

 Tools and methods

- Power BI and Power Query for data preparation, modeling, and interactive dashboarding
- SQL Server for aggregate analysis and calculation checks
- Data quality review of the supplied encounters, patients, procedures, payers, and organizations tables

 Dashboard indicators

- 27,891 unique encounters
- 47,701 recorded procedure rows
- $101.51M total claim cost
- $31.10M recorded payer coverage
- $3,639.68 average claim cost per encounter
- 13,586 encounters with zero recorded payer coverage (48.71%)

 Key findings

- Ambulatory encounters are the largest class, with 12,537 encounters (44.95%); outpatient encounters account for 6,300 (22.59%).
- 76 encounters (0.27%) lasted more than 24 hours; 1,068 were exactly 24 hours.
- The most frequent procedure description is “Assessment of health and social care needs,” recorded 4,596 times.
- “Admit to ICU” has the highest average procedure base cost at $206,260.40, based on only five records. Low-frequency averages should be interpreted cautiously.
- The 2022 encounter total is 220 through February 5 only, so it is a partial year.

 Recommendations

1. Review why encounters have zero recorded payer coverage before setting improvement targets; the available data does not explain the cause of each zero.
2. Use the encounter-class mix to guide further capacity and scheduling review, alongside local staffing and peak-period information.
3. Review high-cost procedures with their frequency, sample size, coding, and case mix before making budget or service decisions.

 Validation and limitations

SQL aggregate results were compared with the Power BI indicators. The encounter count, claim-cost total, payer-coverage total, average claim cost, and zero-coverage rate matched. The source timestamps are marked UTC; year-based SQL results were adjusted to align with the source calendar year. The 2022 period is incomplete. A zero payer-coverage value does not explain why coverage is zero, and this descriptive analysis does not support clinical conclusions.

 Privacy

Public project materials contain aggregate results only. Raw patient-level files, names, addresses, identifiers, and the Power BI file containing patient-level data are not included in this public project description.

 Dashboard preview

Add a sanitized dashboard screenshot to this repository and update the image path below if its filename or folder differs.

![Healthcare operations dashboard](Week3_Dashboard_Overview.png)
