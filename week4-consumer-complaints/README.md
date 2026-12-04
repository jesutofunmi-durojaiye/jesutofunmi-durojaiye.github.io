# Consumer Complaint Monitoring and Response Analysis

AnalystLab Africa Experience Lab Week 4 data analytics project. The analysis uses SQL Server and Power BI to examine consumer complaints relating to Bank of America from 1 May 2017 through 28 August 2023.

## Business question

How can complaint patterns, products, recorded responses, and CFPB forwarding intervals help operations teams decide where to investigate and monitor?

## Project contents

- Power BI dashboard with Executive Complaint Overview, Product and Issue Analysis, Company Response Analysis, and Complaint Timeline Analysis pages.
- SQL Server analysis script with import validation and the aggregate queries used for the findings.
- Data quality assessment and reproducible preparation decisions.
- KPI definitions and calculation rules.
- Findings and recommendations.

## Data profile

- 62,516 complaint records and 12 fields.
- Complaint_ID is unique across all 62,516 rows.
- Date_submitted ranges from 2017-05-01 through 2023-08-28.
- The supplied dataset is a flat table; the data dictionary provides field definitions.

## Selected results

- 62,516 total complaints.
- Checking or savings accounts: 24,814 complaints (39.69%).
- Credit or prepaid cards: 16,197 complaints (25.91%).
- “Managing an account”: 15,109 complaints (24.17%).
- Timely-response rate: 96.06% among valid Yes/No records; 1,494 blank records are marked In progress and excluded from that denominator.
- Average CFPB forwarding interval: 1.22 calendar days; median 0.00; maximum 275 days.
- January–July 2023 had 8,414 complaints versus 7,069 for January–July 2022, a 19.03% increase.

## Method and interpretation

Complaint counts use unique Complaint_ID values. Timely-response percentage is Yes divided by Yes plus No; blank values are reported separately. The CFPB forwarding interval is the calendar-day difference from Date_submitted (CFPB receipt) to Date_received (forwarding to the company). It is not company response or resolution time.

The dataset covers only part of 2017 and ends on 28 August 2023. Full-year comparisons for those years are incomplete. Monthly averages by calendar month use complete years 2018–2022 and are exploratory; no forecasting model was validated.

A complaint records a consumer report. It does not by itself prove misconduct, a regulatory violation, or consumer dissatisfaction. The data does not explain the cause of a complaint, a blank response, an in-progress status, or a long forwarding interval.

## Privacy

Use aggregate figures in public materials. Do not publish row-level complaint records or complaint identifiers when they are not needed to explain the analysis. Keep the original source data unchanged and restrict access to record-level extracts.

## Reproducibility

1. Import the supplied Excel worksheet into SQL Server and preserve Complaint_ID, date, and text field types.
2. Run the SQL analysis script in the ConsumerComplaints_Week4 database.
3. Review the KPI definitions for denominators and date interpretation.
4. Open the Power BI file in Power BI Desktop and use its filters to explore the four pages.

## Documentation

- `Week4_Data_Quality_Assessment.docx`
- `Week4_KPI_Definitions.docx`
- `Week4_Insights_and_Recommendations.docx`
- `Week4_Complaint_Analysis.sql`
- The Power BI `.pbix` file is maintained separately in the project folder.
