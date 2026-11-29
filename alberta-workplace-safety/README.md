# Alberta Workplace Safety Analytics

**Power BI · Power Query · DAX · Data quality · Public-sector analytics**

An end-to-end business intelligence case study examining Alberta occupational health and safety employer records from 2020–2024. Built to make annual injury patterns, claim volumes and fatality composition accessible to stakeholders while preserving the limitations of the source.

![Static portfolio preview of the workplace safety dashboard](dashboard-preview.svg)

> This is a static portfolio summary reconstructed from the report's displayed results, not a live Power BI report or a pixel-for-pixel screenshot. Counts in the annual and Top 5 charts are rounded.

## Executive summary

| Metric | Dashboard total |
|---|---:|
| Source records profiled | 841,761 |
| Distinct employer IDs | 236,365 |
| Recorded lost-time claims | 149,713 |
| Recorded disabling injuries | 245,642 |
| Recorded fatalities | 449 |
| Person-years | 8,936,493.21 |
| Calculated lost-time claim rate per 100 person-years (preliminary) | 1.68 |

**Business observations:** Both recorded injury measures peaked in 2022, then declined through 2024. Public healthcare services and cities were the leading categories by recorded lost-time claim volume. Workplace incidents represented the largest share of the reported fatality breakdown (178 of 449).

Raw claim volumes do not establish which industries are most dangerous. Exposure, reporting completeness and the official methodology must be considered.

## What the report delivers

- Six dynamic KPI cards and three dropdown slicers (reporting year, industry, city).
- Annual injury trends, sorted chronologically.
- Dynamic Top 5 industry ranking by lost-time claims, with exposure and disabling injuries in tooltips.
- Fatalities by recorded cause, reconciled against the total.
- Industry matrix for granular comparison and drill-through of numerical results at the available industry aggregation level (not an event-level drill-through page).
- One 1920 × 1080 Power BI report page; two model tables, `Fact_Injury` and `Dim_Year`.

## Engineering workflow

| Stage | Work performed |
|---|---|
| Extract | Imported Injury (2020–2024) from the official Excel workbook |
| Profile | Checked full-dataset column distributions and data types |
| Transform | Trim/Clean categorical fields, remove unused trade name, replace null city with UNKNOWN, convert industry code to text, retain numeric blanks |
| Model | Separate year dimension, one-to-many filtering into the fact table |
| Calculate | Explicit DAX measures, measure branching and safe division |
| Report | KPI cards, slicers, line/bar/donut charts and matrix |
| Validate | Slicer testing, data-type/aggregation correction and fatality reconciliation |

See [model and DAX notes](MODEL.md) and [validation and limitations](VALIDATION.md).

## Source and reproducibility

- [Government of Alberta employer records documentation](https://www.alberta.ca/employer-records-using-database)
- [Official 2020–2024 employer records workbook](https://open.alberta.ca/dataset/a2772d8c-48be-4d39-bcf2-dafca456d724/resource/fb8cd062-039a-4f4f-b012-a4220fdc8a67/download/2024_ohs-employer-record-open-data.xlsx)

The raw workbook is not republished here. Consult the source's terms of use before redistribution. Only public-source aggregates are displayed in the static preview.

### Power BI file

The original `Alberta_OHS_Analytics.pbix` was inspected locally. Its report configuration confirms the visual bindings, ascending year sort, Top 5 filter and disabled donut centre value. The binary is **not yet uploaded** to this repository; the connected publishing interface accepts text files but cannot transfer this local binary. Once uploaded, it can be downloaded and opened in Power BI Desktop without a Power BI Service account. Refreshing may require updating the Excel source path.

SHA-256 of the submitted original: `6f73f02fe29647d61b9023c38fcdfe86c8f5a4dd339538e7a92291bf2ef74ee4`.

**Evidence status:** Dashboard totals and interactive tests were observed during development. Report definitions inspected; the embedded model was not executed in this environment. Independent Excel/source reconciliation and official rate-methodology verification remain pending.

[Back to BI portfolio](../README.md) · [Author profile](https://github.com/Adeen1607)
