# Alberta Workplace Safety Analytics

**Power BI · Power Query · DAX · Data quality · Public-sector analytics**

An end-to-end business intelligence case study examining Alberta occupational health and safety employer records from 2020–2024. Built to make annual injury patterns, claim volumes and fatality composition accessible to stakeholders while preserving the limitations of the source.

## Original dashboard preview

![Original Power BI Desktop dashboard screenshot: six KPI cards, three slicers, line chart, Top 5 industry bar chart, donut chart and industry matrix](Alberta_OHS_Dashboard_Preview.png)

> This is the author's actual Power BI Desktop screenshot, cropped to the report canvas. It was captured before the misleading 122 centre label was switched off; the submitted PBIX has the centre value disabled. The image and PBIX are pending binary upload to this folder. No reconstructed dashboard is presented as the original.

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
- Industry matrix for detailed numerical comparisons at the available industry aggregation level.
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

The original `Alberta_OHS_Analytics.pbix` (16,902,288 bytes) was inspected locally. Its saved report contains six cards, three slicers, a line chart, a clustered bar chart, a donut chart, an industry matrix, and the report heading. The binary upload is pending because the connected GitHub tools cannot transfer the original attachment directly. After both original files are uploaded to this folder, [download the PBIX](Alberta_OHS_Analytics.pbix) and open it in Power BI Desktop; no work email is required. Refreshing may require updating the Excel source path.

SHA-256 of the submitted original: `6f73f02fe29647d61b9023c38fcdfe86c8f5a4dd339538e7a92291bf2ef74ee4`.

**Evidence status:** Dashboard totals and interactive tests were observed during development. Report definitions inspected; the embedded model was not executed in this environment. Independent Excel/source reconciliation and official rate-methodology verification remain pending.

[Back to BI portfolio](../README.md) · [Author profile](https://github.com/Adeen1607)
