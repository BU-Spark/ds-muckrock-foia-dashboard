# FY2025 data check

**Result: passed. The new rows can be published.**

## Summary

| Fiscal Year | Data types | Agencies reporting | Agencies with components | Component rows | Agencies added vs prior year | Agencies removed vs prior year | Master rows | 03/11 rows | 06 rows |
|---|---|---|---|---|---|---|---|---|---|
| 2025 | 32 | 118 | 28 | 306 | 1 | 5 | 425 | 822 | 1101 |

The first seven numbers are the new line for the per-year table in `dataset_documentation/FOIA_dataset_documentation.md` and `component_level/component_documentation.md`.

## Errors (0)

None.

## Warnings (4)

Known-issue type problems in foia.gov's data. Read them, and add the important ones to "Known issues" in `component_level/README.md`.

- Agencies added since the year before (1): CRCCRRB
- Agencies not reported this year (5): ONHIR, OPPR, SSAB, USADF, USIP
- Components vs Agency Overall (full list in FY2025_component_sum_differences.csv):
    DOC: 1 columns (blank total)
    DOC: 2 columns (does not add up)
    DOE: 1 columns (blank total)
    DOJ: 1 columns (blank total)
    DOL: 1 columns (blank total)
    DOL: 1 columns (does not add up)
    DoD: 1 columns (blank total)
    DoD: 3 columns (does not add up)
    EEOC: 1 columns (blank total)
    EEOC: 1 columns (does not add up)
    USDA: 1 columns (blank total)
    USDA: 1 columns (does not add up)
    VA: 1 columns (blank total)
    VA: 44 columns (does not add up)
- Negative numbers: HHS ARPA-H 30_ComparisonsRequestsBacklogged__BacklogLastYearQuantity = -2

## Dashboard check

Passed. Details: `FY2025_dashboard_check.md`.
