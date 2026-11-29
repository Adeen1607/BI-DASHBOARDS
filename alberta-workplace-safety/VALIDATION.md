# Validation and limitations

## Evidence log

| Check | Result | Evidence |
|---|---|---|
| Slicer combinations | Passed in Desktop | Year, industry and city selections changed KPI values; clearing restored totals |
| Year sorting | Confirmed in saved report | Ascending Dim_Year[YEAR_NO] |
| Top 5 filter | Confirmed in saved report | Visual filter Top = 5, ordered by Total Lost-Time Claims |
| Fatality aggregation | Corrected | Occupational disease column converted to whole number; changed Count to Sum |
| Fatality reconciliation | Passed for all-data view | 122 motor vehicle + 149 occupational disease + 178 workplace incident = 449 |
| Donut centre | Confirmed disabled in saved report | Removed a misleading centre value showing only 122 |
| External Excel cross-check | Pending | Compare source totals, distinct IDs, year grouping and fatality components |
| Rate definition and coverage | Pending | Check source suppression, missingness and exposure rules |

## Why aggregation mattered

A value of 7 represents seven fatalities, not one nonblank record. COUNT would count the entry once; SUM preserves its magnitude. The type correction and reconciliation demonstrate the importance of validating the logic behind a dashboard, not just its appearance.

The saved occupational-disease projection uses the Sum aggregation function; its legacy query reference still contains CountNonNull. The displayed values reconcile, but a fresh Desktop execution is recommended after any further edit.

## Interpretation guardrails

- Annual summaries cannot support monthly or daily incident analysis.
- Missing numerical fields were not automatically replaced with zero.
- Counts do not measure relative risk; different industries have different workforce exposure.
- An employer can appear in multiple years or industry categories, so distinct employer subtotals are non-additive.
- Do not assume blanks indicate no certification or no claim.
- The calculated claim rate is not yet validated against official methodology.

## Suggested independent cross-check

In Excel, import the source Injury sheet, add it to the Data Model for Distinct Count of EMP_KEY, and build a PivotTable with YEAR_NO as rows and Sum for the claim, injury, fatality and person-year columns. Verify the all-period totals against the report and compare the component fatality sums. Inspect blanks and conversion errors before interpreting differences. Record the checks as completed only after execution.
