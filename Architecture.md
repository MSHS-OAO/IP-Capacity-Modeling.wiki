# Architecture: IP-Capacity-Modeling

This document describes how all files in the repository work together — the data flow, execution sequence, and inter-module dependencies.

---

## Overview

This is an R-based inpatient bed capacity modeling system for Mount Sinai Health System (MSHS). It:

1. Ingests daily bed charge records from an Oracle database (refreshed weekly)
2. Models baseline utilization and what-if scenarios (volume changes, LOS reductions, service line relocations)
3. Outputs Excel workbooks and HTML visualizations for capacity planning

---

## Repository Structure

```
IP-Capacity-Modeling/
├── SQL/                          # Oracle ETL job definitions
├── model/                        # Core model + execution scripts + visualization
│   ├── model-ip-utilization.R    # Core model function
│   ├── model-execution-projections.R     # Entry point: baseline scenario
│   ├── model-execution-location-swap.R   # Entry point: location swap scenario
│   └── model-visualizations.Rmd          # HTML chart output
├── functions/                    # All utility functions (sourced by execution scripts)
│   ├── daily_demand.R
│   ├── unit_capacity.R
│   ├── volume_projections.R
│   ├── los_adjustment.R
│   ├── location_swap.R
│   ├── emergency_exclusion.R
│   ├── dow_service_group.R
│   ├── dow_unit.R
│   ├── excel_add_to_wb.R
│   ├── excel_add_to_wb_dow.R
│   ├── save_parameters.R
│   └── NA_cleanup.R
├── analysis/                     # Standalone analysis scripts and Shiny apps
│   ├── baseline_tables.R
│   ├── ED_boarders.R
│   ├── service_unit_los.R
│   ├── unit_los.R
│   ├── service_line_analysis/    # Shiny app
│   ├── utilization_by_day_of_week/  # Shiny app
│   ├── admit_type_analysis/      # Shiny app
│   ├── Unit-Switch-x-LOS-Index.Rmd
│   └── Care-Team-x-LOS-Index.Rmd
└── Model Outputs/
    └── Workbooks/                # Generated Excel output files
```

External files (not in repo, mounted via shared drive):
```
SharedDrive/.../Capacity Modeling/
├── Tableau Data/Detail_Full Data_data.csv       # Bed counts per unit per date
├── Mapping Info/unit capacity/*.csv             # Capacity scenario overrides
├── Mapping Info/volume projections/*.csv        # Volume growth/decline targets
└── Mapping Info/los adjustments/*.csv           # Target LOS by service
```

---

## Layer 1: Database / ETL (SQL/)

Four Oracle tables are refreshed every Wednesday via scheduled jobs. The R model reads only `IPCAP_BEDCHARGES` as its baseline data source; `IPCAP_PROCEDURE_DATA` is queried indirectly during emergency exclusion.

| Table | Refresh Time | Purpose |
|---|---|---|
| `IPCAP_PROCESSED_DATA` | Wed 1:00 AM | All inpatient transactions — the raw source |
| `IPCAP_CARE_TEAM` | Wed 2:00 AM | All providers involved in each encounter |
| `IPCAP_PROCEDURE_DATA` | Wed 3:00 AM | Procedures tied to inpatient encounters |
| `IPCAP_BEDCHARGES` | Wed 4:00 AM | Filtered view of PROCESSED_DATA: bed charges only |

`IPCAP_SERVICE_GROUPS` is a static mapping table (EPIC dept ID → service group / unit name) referenced by all ETL queries.

### SQL File Descriptions

- **`IPCAP_BEDCHARGES_JOB.sql`** — Filters IPCAP_PROCESSED_DATA to bed-charge billing records. Output contains: ENCOUNTER_NO, LOC_NAME, EXTERNAL_NAME, SERVICE_GROUP, SERVICE_DATE, QUANTITY (1 = one day in bed).
- **`IPCAP_PROCESSED DATA_JOB.sql`** — Joins MSX_IP_OUTPUT, OE_CHARGE_DETAIL, IPCAP_SERVICE_GROUPS, IPCAP_CPT_MAPPING, MSX_PROVIDER_V. Covers all 2025 admissions/discharges excluding MSSN.
- **`IPCAP_PROCEDURE DATA_JOB.sql`** — Joins MSX_IP_OUTPUT with MSX_IP_PROC for procedure records per encounter.
- **`IPCAP_CARE TEAM_JOB.sql`** — Joins IPCAP_BEDCHARGES, v_ra_mshs_ip_22, and MSX_PROVIDER_V for full care team per encounter.

---

## Layer 2: Entry Points (model/)

There are two execution scripts. You run one depending on the scenario type.

### `model-execution-projections.R` — Baseline Projections

Runs the model with no location swap. Compares current state against volume/LOS/capacity adjustments.

Setup steps (shared with location-swap script):
1. Load R libraries (tidyverse, odbc, DBI, openxlsx, ggplot2, plotly, etc.)
2. Connect to `"OAO Cloud DB Production"` via ODBC
3. Query `IPCAP_BEDCHARGES` → clean hospital/facility names → store as `baseline`
4. `source()` all 12 function files from `functions/`
5. `source("model/model-ip-utilization.R")`
6. Set scenario parameters:
   ```r
   unit_capacity_adjustments <- "tisch_cancer_center_12.4.2025.csv"
   vol_projections_file      <- "2026_budget_volume.csv"
   los_projections_file      <- "los_adjustments_2027Q4.csv"
   ```
7. Compute date variables: `num_days`, `num_weekdays`, `num_weekend_days`, `dow_counts`

Then executes:
```r
results <- ip_utilization_model()   # no generator = baseline only
```

### `model-execution-location-swap.R` — Location Swap Scenarios

Runs the model with a location swap generator. Loops through multiple rerouting percentages.

Additional parameters:
```r
hospitals                      <- list("MSH", "MSM")
services                       <- list("CARDIOVASCULAR SURGERY", "VASCULAR SURGERY")
reroute_service_group_percent  <- list(
  c("Med Surg" = 0.80, "Critical Care" = 0.20),
  c("Heart" = 0.65, "Critical Care" = 0.35)
)
percentage_to_hosp1_list       <- c(0.4, 0.9)
percentage_to_hosp2_list       <- c(0.9, 0.4)
exclusion_hosp1                <- TRUE
exclusion_hosp2                <- TRUE
```

For each percentage pair:
```r
results <- ip_utilization_model(generator = "location_swap", n_simulations = 1)
```

### Shared Output Steps (both scripts)

After model execution:
1. Unpack the 6 returned data frames
2. `na_cleanup()` — replace NAs for zero-capacity units
3. `render("model-visualizations.Rmd")` → HTML report
4. `add_to_wb()` + `save_parameters()` → main Excel workbook
5. `add_to_wb_dow()` + `save_parameters()` → DOW Excel workbook
6. Save to `Model Outputs/Workbooks/`

---

## Layer 3: Core Model (`model/model-ip-utilization.R`)

**Function signature:** `ip_utilization_model(generator = "", n_simulations = 1)`

This is the orchestrator. It loops `n_simulations` times and averages results.

For each simulation:

```
1. unit_capacity()
      → bed capacity by SERVICE_GROUP and EXTERNAL_NAME

2. [if generator == "location_swap"]
      location_swap()
        └── emergency_exclusion()
      → modified baseline with encounters rerouted between hospitals

3. daily_demand(datasets_processed, level = "SERVICE_GROUP")
      → daily bed demand for baseline & scenario at service group level

4. Join demand + capacity
      → compute UTILIZATION = DAILY_DEMAND / BED_CAPACITY

5. Flag UTILIZATION_85 and UTILIZATION_95 boolean columns

6. Aggregate to:
      ip_comparison_total   (overall system totals)
      ip_comparison_daily   (one row per date)
      ip_comparison_monthly (one row per month)

7. ip_comparison_dow_service_group_function(ip_comparison_daily)
      → day-of-week averages at service group level

8. ip_comparison_dow_unit_function(datasets_processed)
      → day-of-week averages at nursing unit level
```

**Returns** a named list of 6 data frames:

| Name | Description |
|---|---|
| `ip_utilization_output` | Main results: capacity, demand, utilization by location + service group |
| `ip_comparison_total` | Aggregated baseline vs. scenario totals |
| `ip_comparison_daily` | Daily-level comparison |
| `ip_comparison_monthly` | Monthly-level aggregation |
| `ip_comparison_dow_service_group` | Day-of-week patterns at service group level |
| `ip_comparison_dow_unit` | Day-of-week patterns at nursing unit level |

---

## Layer 4: Functions (functions/)

### Data Processing

#### `daily_demand.R` — `daily_demand(datasets_processed, level)`

Aggregates raw bed charge rows into daily demand counts.

1. Takes a list with `baseline` and `scenario` datasets
2. Groups by encounter → sums BED_CHARGES (normalized 0–1)
3. If `vol_projections_file` is set → calls `volume_projections()`
4. If `los_projections_file` is set → calls `los_reduction_sim()`
5. Aggregates to `level`:
   - `"SERVICE_GROUP"`: groups by LOC_NAME + SERVICE_GROUP + SERVICE_DATE
   - `"EXTERNAL_NAME"`: groups by LOC_NAME + SERVICE_GROUP + EXTERNAL_NAME + SERVICE_DATE
6. Returns list of daily demand for baseline and scenario

#### `unit_capacity.R` — `unit_capacity(unit_capacity_adjustments, level)`

Loads bed capacity from Tableau CSV export and applies any scenario overrides.

1. Loads `IPCAP_SERVICE_GROUPS` mapping from DB
2. Reads `Tableau Data/Detail_Full Data_data.csv`
3. Cleans: renames columns, filters out MSBI and MSSN, filters to baseline date range
4. Joins with EPIC mapping → assigns SERVICE_GROUP
5. Maps hospital names to abbreviations (MSH, MSQ, MSB, MSBI, MSM, MSW)
6. Handles special case: MSH KP2 L&D = 20 beds
7. Creates baseline and scenario copies (initially identical)
8. If `unit_capacity_adjustments` provided: reads scenario CSV, overrides SCENARIO values for affected depts
9. Aggregates to `level` and pivots wide → columns: BASELINE, SCENARIO

### Scenario Generation

#### `location_swap.R` — `location_swap(hospitals, services, percentage_to_hosp1, percentage_to_hosp2)`

Generates a scenario dataset by rerouting patient encounters between two hospitals.

1. Identifies candidate encounters:
   - Hospital 1 patients with Service 2 → candidates to move to Hospital 2
   - Hospital 2 patients with Service 1 → candidates to move to Hospital 1
2. Calls `emergency_exclusion()` on each group to filter out ED emergency admits
3. Samples encounters at specified percentages
4. For rerouted encounters: updates `LOC_NAME` and redistributes `SERVICE_GROUP` per `reroute_service_group_percent`

#### `emergency_exclusion.R` — `emergency_exclusion(indexes, exclusion, proc_lag)`

Removes emergency admits with procedures within `proc_lag` days of admission.
Queries `IPCAP_PROCEDURE_DATA` for EMERGENCY admit type + procedure date within threshold.
Returns filtered index set (emergency surgery patients are excluded from rerouting).

### Volume & LOS Adjustments

#### `volume_projections.R` — `volume_projections(df, vol_projections_file)`

Adjusts encounter volume by resampling:
- Reads CSV with columns: UNIQUE_ID, PERCENT
- For each service: samples PERCENT × current count encounters
- If PERCENT > 1: samples with replacement, adds duplicates with randomized SERVICE_DATEs within bounds
- If PERCENT < 0: removes encounters
- Assigns new SAMPLE_INSTANCE IDs

#### `los_adjustment.R` — `los_reduction_sim(encounter_days_df)`

Trims encounter-days to simulate LOS reduction:
1. Reads LOS projections CSV: Hospital + Service + TARGET_LOS
2. Computes baseline ALOS per hospital/service
3. Computes PCT_REDUCTION = 1 − (TARGET_LOS / ALOS)
4. For each encounter: keeps only the first `ceiling(n() × (1 - PCT_REDUCTION))` days
5. Returns dataset with end-of-stay days removed

### Day-of-Week Analysis

#### `dow_service_group.R` — `ip_comparison_dow_service_group_function(ip_comparison_daily)`

Groups daily utilization data by day of week at the service group level. Pivots to wide format with BASELINE and SCENARIO columns per day. Also calls `add_dow_diff_summary_columns()` to add DOW_MIN, DOW_MAX, and DOW_DIFF metrics.

#### `dow_unit.R` — `ip_comparison_dow_unit_function(datasets_processed, unit_capacity_adjustments)`

Same as above but at nursing unit (EXTERNAL_NAME) level. Internally calls `unit_capacity(level = "EXTERNAL_NAME")` and `daily_demand(level = "EXTERNAL_NAME")`.

### Output Formatting

#### `excel_add_to_wb.R` — `add_to_wb(df, sheetname)`

Writes formatted model results to an `openxlsx` workbook:
- Multi-row merged headers (Hospital | Unit Type | Baseline | Scenario)
- Color coding: dark blue headers, light blue for baseline, light pink for scenario
- Metrics: Avg Bed Capacity, Avg Daily Demand, Avg Utilization, Utilization SD, Weekday Utilization, Days >85%, DOW Min/Max/Diff

#### `excel_add_to_wb_dow.R` — `add_to_wb_dow(df, sheetname)`

Same structure as `add_to_wb` but adds 7 additional columns for Mon–Sun utilization per scenario. Handles both SERVICE_GROUP and EXTERNAL_NAME level data.

#### `save_parameters.R` — `save_parameters(generator, wb)`

Adds parameter documentation sheets to the workbook:
- `Parameters` — hospital, service line, emergency exclusion, routing logic (location swap only)
- `Bed Capacity Projections` — if `unit_capacity_adjustments` is set
- `Volume Projections` — if `vol_projections_file` is set
- `LOS Projections` — if `los_projections_file` is set

#### `NA_cleanup.R` — `na_cleanup(df)`

Replaces NAs with `"-"` for units where bed capacity is 0 or NA. Prevents display of meaningless utilization ratios for closed units.

---

## Layer 5: Visualization (`model/model-visualizations.Rmd`)

Rendered to HTML after model execution. Contains 5 charts:

| Chart | Description |
|---|---|
| Bed Charges by Hospital Over Time | LOESS smoothed trend from raw `baseline` data |
| System Utilization: Baseline vs. Scenario | Overall system-level utilization curves |
| Hospital Utilization: Baseline vs. Scenario | Faceted curves by hospital |
| Baseline vs. Scenario IP Utilization | Monthly bar charts by hospital + service group |
| Daily Scenario IP Utilization | Daily utilization faceted by hospital, colored by service group |

All charts use the Mount Sinai color scheme and include an 85% utilization threshold reference line.

---

## Layer 6: Analysis Scripts (analysis/)

Standalone files for ad-hoc and exploratory analysis. These do **not** feed back into the model.

| File | Purpose |
|---|---|
| `baseline_tables.R` | ALOS, ELOS, admission type mix (emergency/planned/transfer) by unit |
| `ED_boarders.R` | ED patients boarding in inpatient units |
| `service_unit_los.R` | LOS analysis by service × unit |
| `unit_los.R` | LOS analysis by nursing unit |
| `Unit-Switch-x-LOS-Index.Rmd` | Impact of unit transfers on LOS |
| `Care-Team-x-LOS-Index.Rmd` | Care team composition vs. LOS |
| `service_line_analysis/app.R` | Shiny app: interactive service line capacity dashboard |
| `utilization_by_day_of_week/app.R` | Shiny app: interactive DOW utilization heatmaps |
| `admit_type_analysis/app.R` | Shiny app: emergency vs. planned admission volume analysis |

---

## Full Dependency Graph

```
Oracle DB (IPCAP_BEDCHARGES) ──────────────────────────────────────────────────┐
Oracle DB (IPCAP_PROCEDURE_DATA) ───── emergency_exclusion()                   │
                                               ↑                               │
model-execution-projections.R                  │           model-execution-    │
model-execution-location-swap.R  ←─────────────┘           location-swap.R     │
         │                                                       │             │
         └───────────────────────┬─────────────────────────────┘               │
                                 │  ← loaded from `baseline` ←─────────────────┘
                                 v
                      ip_utilization_model()
                        │
                        ├── unit_capacity()
                        │     └── Tableau CSV + capacity adjustment CSV
                        │
                        ├── [location_swap()]
                        │     └── emergency_exclusion()
                        │           └── queries IPCAP_PROCEDURE_DATA
                        │
                        ├── daily_demand()
                        │     ├── volume_projections()  ← volume CSV
                        │     └── los_reduction_sim()   ← LOS CSV
                        │
                        ├── ip_comparison_dow_service_group_function()
                        │     └── add_dow_diff_summary_columns()
                        │
                        └── ip_comparison_dow_unit_function()
                              ├── unit_capacity()
                              ├── daily_demand()
                              └── add_dow_diff_summary_columns()
                                         │
                                         v
                              [6 data frames returned]
                                         │
                        ┌────────────────┼────────────────┐
                        v                v                v
                   na_cleanup()   render(.Rmd)      add_to_wb()
                                  → HTML report     add_to_wb_dow()
                                                    save_parameters()
                                                         │
                                                         v
                                                  Excel Workbooks
                                              Model Outputs/Workbooks/
```

---

## Key Global Variables

Defined in execution scripts and consumed across functions:

```r
con_prod                    # ODBC connection to "OAO Cloud DB Production"
baseline                    # IPCAP_BEDCHARGES with cleaned names
num_days                    # Total days in date range
num_weekdays                # Weekday count (Mon–Fri)
num_weekend_days            # Weekend day count (Sat–Sun)
dow_counts                  # Named vector: count per day of week

unit_capacity_adjustments   # CSV filename or NULL
vol_projections_file        # CSV filename or NULL
los_projections_file        # CSV filename or NULL

# Location swap only:
hospitals                   # List of 2 hospital abbreviations
services                    # List of 2 service names
percentage_to_hosp1         # Numeric: fraction rerouted to hospital 1
percentage_to_hosp2         # Numeric: fraction rerouted to hospital 2
exclusion_hosp1/2           # Logical: exclude emergency admits
reroute_service_group_percent  # List: service group distribution for rerouted patients

wb, wb_dow                  # openxlsx Workbook objects
```

---

## R Package Dependencies

| Category | Packages |
|---|---|
| Data manipulation | tidyverse, dplyr, tidyr, readr |
| Database | odbc, DBI, dbplyr |
| Dates | lubridate |
| Excel | openxlsx, readxl |
| Visualization | ggplot2, plotly, scales |
| Reporting | rmarkdown, knitr |
| Interactive apps | shiny, shinyWidgets, DT |
| String utilities | glue |
