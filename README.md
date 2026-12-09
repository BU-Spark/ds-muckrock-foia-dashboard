<h1 align="center">
  <a href="https://www.bu.edu/spark/"><img src="https://www.bu.edu/spark/files/2023/08/logo.png" alt="BU Spark!" width="200"></a>
  <br>
  MuckRock FOIA Dashboard
</h1>

<h4 align="center">Explore federal FOIA annual reports from FY2008 through FY2025.</h4>

<p align="center">
  <a href="#key-features">Key Features</a> •
  <a href="#how-to-use">How To Use</a> •
  <a href="#project-description">Project Description</a> •
  <a href="#data-locations">Data Locations</a>
</p>

## Key Features

- [Interactive dashboard](https://crazythursv50.github.io/DS701-Muckrock-Foia-project-dashboard/) for exploring requests, outcomes, and backlogs by year, agency, and component.
- [Annual update pipeline](fa26/pipeline/README.md) that downloads FOIA.gov reports, rebuilds the component tables, and validates the results.
- [Public guides](fa26/guide/), [analysis notebook](fa26/analysis/), and [storyline notebooks](fa26/storyline/) for interpreting the data.

## How To Use

Clone the FA26 branch and start the local dashboard:

```bash
git clone --branch fa26-dev https://github.com/BU-Spark/ds-muckrock-foia-dashboard.git
cd ds-muckrock-foia-dashboard
python fa26/foia_dashboard/tools/serve.py 8000 fa26/foia_dashboard/docs
```

Open [localhost:8000](http://localhost:8000/). See the [FA26 project guide](fa26/README.md) for dashboard rebuilds and pipeline setup.

## Project Description

The Fall 2026 BU Spark! team worked with MuckRock’s Data Liberation Project to make federal Freedom of Information Act (FOIA) annual report data easier to explore and reuse. The project combines records from FOIA.gov into documented datasets, provides an interactive dashboard, and includes a repeatable process for adding future fiscal years.

## Data Locations

| Location | Contents |
|---|---|
| [Agency-level tables](fa26/dataset/agency_level/) | Annual agency totals |
| [Component-level tables](fa26/dataset/component_level/) | Office-level records and the master CSV used to build the dashboard data |
| [Raw annual exports](fa26/dataset/raw_agency_level/) | FOIA.gov source CSVs by fiscal year |
| [Dataset documentation](dataset-documentation/DATASETDOC-fa26.md) | Sources, methods, known issues, and handoff notes |
