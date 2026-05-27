# EV Charging Demand Analysis — Charlottesville, Virginia (2025)

**Raymond Santiago Flores · DS 2001: Data Systems Capstone · Spring 2026 · University of Virginia**

An end-to-end data engineering and analytics pipeline for characterizing EV charging demand patterns, demand surge detection, and geospatial station utilization across the Charlottesville, Virginia charging network using multi-format, multi-source data retrieved from Google Cloud Storage.

---

## Overview

As electric vehicle adoption accelerates, grid operators and charging network managers face growing pressure to anticipate demand spikes and optimize infrastructure placement. This capstone project constructs a reproducible ETL and analysis pipeline over 2025 Charlottesville EV charging session data to answer five operational and analytical questions covering demand patterns, surge detection, and station-level performance.

The pipeline handles data ingestion from a Google Cloud Storage bucket, multi-format timestamp normalization across four distinct datetime schemas, station ID standardization, SQLite-backed relational querying, and geospatial visualization. A 14-day rolling baseline methodology is implemented for demand surge detection.

---

## Research Questions

1. What are the daily and hourly demand patterns across the Charlottesville charging network, and do they vary by station type or operator?
2. Which stations exhibit the highest utilization rates and longest average session durations?
3. When does grid demand surge above baseline, and what station-level or temporal factors predict surge events?
4. How does vehicle type composition vary across stations and regions, and what are the implications for infrastructure planning?
5. What is the spatial distribution of charging stations relative to demand density, and are there coverage gaps in the service area?

---

## Data

**Source:** Google Cloud Storage — bucket `ds2002-capstone-sp26-v2`, team-21 prefix

> **Data access note:** Raw data files are stored on Google Cloud Storage and are not included in this repository. Access requires valid GCP credentials and membership in the DS 2001 course project group. Contact the author for details.

| File | Format | Description |
|---|---|---|
| `charging_sessions.csv` | CSV | Individual charging session records — session ID, station ID, start/end timestamps, energy delivered (kWh), vehicle type |
| `station_locations.csv` | CSV | Station metadata — station ID, coordinates (lat/lon), operator, charger type (L2/DC fast), capacity |
| `vehicle_types.csv` | CSV | Vehicle type reference table — make, model, battery capacity, connector type |
| `grid_operators.csv` | CSV | Grid operator reference — operator ID, service territory, pricing tier |
| `energy_and_demand.db` | SQLite | Pre-aggregated energy and demand tables for relational querying |

---

## Pipeline Architecture

### Ingestion

- GCP authentication via service account credentials
- Programmatic download from `ds2002-capstone-sp26-v2` bucket using `google.cloud.storage`

### Preprocessing

- **Timestamp normalization:** Four distinct datetime formats present across source files; all normalized to a single ISO 8601 schema using format-detection logic
- **Station ID standardization:** Station identifiers normalized to the form `STN-{int:03d}` (zero-padded three-digit integer) to ensure consistent join keys across tables
- **Missing value audit:** Session records with missing energy delivery or duration values flagged and excluded from utilization metrics

### Demand Surge Detection

- A **14-day rolling baseline** is computed for each station independently: daily demand (kWh) is compared against the trailing 14-day mean and standard deviation
- A surge event is flagged when observed demand exceeds baseline mean + 1.5σ
- Surge events are annotated with station metadata and temporal context for downstream analysis

### Relational Queries

- `energy_and_demand.db` queried via `sqlite3` to join session-level records with station and operator metadata
- Aggregations computed at hourly, daily, and station levels

### Geospatial Analysis

- Station coordinates mapped using `geopandas` over Charlottesville/Albemarle County administrative boundaries
- Demand density computed at the station level; coverage gap analysis identifies underserved geographic zones

---

## Technical Stack

- **Language:** Python 3
- **Key libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `geopandas`, `sqlite3`, `google.cloud.storage`, `requests`
- **Infrastructure:** Google Cloud Storage (GCS), SQLite
- **Methods:** ETL pipeline design, time-series rolling baselines, geospatial visualization, relational database querying, exploratory data analysis

---

## Repository Structure

```
├── DS2001_Capstone.ipynb     # Full analysis notebook — ingestion, ETL, modeling, visualization
└── README.md
```

> All data files reside on GCS (`gs://ds2002-capstone-sp26-v2/team-21/`). No data is committed to this repository. To reproduce the analysis, configure GCP credentials and update the bucket path in the notebook's ingestion cell.

---

## Setup

```bash
pip install pandas numpy matplotlib seaborn geopandas google-cloud-storage
```

GCP authentication:
```python
from google.cloud import storage
# Set GOOGLE_APPLICATION_CREDENTIALS environment variable to your service account key path
# or authenticate via `gcloud auth application-default login`
```

---

## About

Completed as the capstone project for DS 2001: Data Systems at the University of Virginia, Spring 2026.

**Author:** Raymond Santiago Flores | [raymondosf@gmail.com](mailto:raymondosf@gmail.com)
