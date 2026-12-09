# FA26 FOIA project

The Fall 2026 BU Spark! team built these datasets and tools for MuckRock using
federal FOIA annual reports for FY2008–FY2025.

| What you need | Where to start |
|---|---|
| Agency totals and original exports | [Agency-level tables](dataset/agency_level/) · [Raw annual exports](dataset/raw_agency_level/) |
| Component data used by the dashboard | [Component-level tables](dataset/component_level/) · [Data type map](dataset/data_type_map.csv) |
| Dashboard preview and JSON rebuild | [Dashboard README](foia_dashboard/README.md) |
| Annual data updates and validation | [Pipeline README](pipeline/README.md) |
| Public guides and charts | [Public guides](guide/) |
| Analysis and storylines | [Analysis notebook](analysis/) · [Storyline notebooks](storyline/) |
| Handoff and known data issues | [Dataset handoff](../dataset-documentation/DATASETDOC-fa26.md) · [Lessons learned](lessons-learned.md) |

## Preview the dashboard

From the repository root:

```bash
python fa26/foia_dashboard/tools/serve.py 8000 fa26/foia_dashboard/docs
```

Open [localhost:8000](http://localhost:8000/). The bundled site reads
`docs/data/foia.json` within the dashboard folder. After a component CSV update,
follow the [dashboard rebuild instructions](foia_dashboard/README.md) to refresh
that JSON. GitHub Pages deploys the bundled JSON from `main`.

## Update the data

The [annual pipeline](pipeline/README.md) reads the FOIA.gov API and validates
the component tables before proposing an update to `fa26-dev`. The GitHub
schedule requires the workflow on the repository’s default branch and an
Actions secret named `FOIA_API_KEY`.

For standalone exports, see [Jingyi’s FOIA.gov downloader](dataset/foia_agency_downloader.py)
and [Bekayim’s bulk ZIP exporter](scripts/agency_files_yearly.py). The bulk ZIP
exporter can undercount repeated Exemption 3 statute entries. Use the
[row-level statutes table](dataset/agency_level/exemption_statutes_FY2008-2025.csv)
for statute analysis.
