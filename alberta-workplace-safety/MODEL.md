# Model and DAX

## Logical model

```mermaid
flowchart LR
  S["Alberta Excel workbook"] --> P["Power Query: profile, clean, type"]
  P --> F["Fact_Injury"]
  F --> D["Dim_Year: distinct reporting years"]
  D -->|"1 to many: YEAR_NO"| F
  F --> M["DAX measures"]
  M --> R["Interactive Power BI report"]
```

The year dimension contains 2020–2024. The fact table retains annual employer/industry records. A unique composite fact key has not been established; no deduplication was performed based on an unverified grain.

## Measures

The following are the formulas used during the walkthrough (documented from development, not extracted from the compressed semantic model).

```dax
Dim_Year = DISTINCT(Fact_Injury[YEAR_NO])

Total Employers = DISTINCTCOUNT(Fact_Injury[EMP_KEY])

Total Lost-Time Claims = SUM(Fact_Injury[LOST_TIME_CLAIM_COUNT])

Disabling Injuries = SUM(Fact_Injury[ANNUAL_DISABLING_INJURIES_COUNT])

Fatalities = SUM(Fact_Injury[ANNUAL_FATALITY_COUNT])

Person-Years = SUM(Fact_Injury[PERSON_YEARS_COUNT])

Lost-Time Claim Rate =
DIVIDE([Total Lost-Time Claims], [Person-Years]) * 100
```

The calculated rate is a ratio of recorded totals per 100 person-years. It is preliminary; do not equate it with an official published rate until denominator coverage, missingness and rate eligibility rules are checked. Do not average employer-level rates or sum distinct employer counts across industries.

## Visual configuration

| Visual | Field configuration |
|---|---|
| KPI cards | Six explicit measures above |
| Year slicer | Dim_Year[YEAR_NO] |
| Industry slicer | Fact_Injury[WCB_INDUSTRY_NAME] |
| City slicer | Fact_Injury[CITY_NAME] |
| Line chart | Year ascending; lost-time claims and disabling injuries |
| Clustered bar | Industry; lost-time claims; visual-level Top N = 5 by claims, descending |
| Donut | SUM of three fatality component columns |
| Matrix | Industry rows; employers, claims, disabling injuries, fatalities, person-years |

The annual source does not contain individual event dates. A date dimension cannot reconstruct missing months or days.
