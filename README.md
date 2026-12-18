# EV Charging Analytics

An Electrical Engineering and data analytics portfolio project using SQL Server, Python and Power BI to study 250,000 EV charging sessions across 500 stations and 10,000 vehicles.

## Business questions

- How much energy was delivered, and how efficiently?

- Which batteries should be reviewed, and where does limited telemetry reduce confidence?

- How do demand, renewable-enabled infrastructure and flagged sessions vary by station or region?

## Architecture

`Source datasets → SQL Server raw, clean and exception tables → Power BI semantic model`

Python/Jupyter reads the clean SQL tables for profiling, validation and exploratory analysis. The Power BI model relates four fact tables (charging sessions, battery health, telemetry and station-hour demand) to Date, Station and Vehicle dimensions. The facts retain their original grains.

SQL Server reconciled **1,649,902 raw rows** into **1,636,052 clean rows**, **13,834 conflicting rows preserved for review**, and **16 exact duplicates excluded**. No rows went unaccounted for.

## Report pages

| Page | Focus |
| --- | --- |
| Executive Overview | Network KPIs and monthly trends |
| Charging Session Analysis | Energy, recorded cost, weighted efficiency and station type |
| Battery Health Analysis | Latest state of health, risk classification, battery chemistry and vehicle category |
| Charging Telemetry Analysis | Temperature, missing readings and session coverage |
| Station & Demand Analysis | Utilization and maximum station-hour demand by hour |
| Renewable Energy & Anomaly Analysis | Renewable-enabled stations, reported solar capacity and flagged sessions |

## Report screenshots

![Executive Overview dashboard](01_Executive_Overview.png)

1. [Executive Overview](01_Executive_Overview.png)
2. [Charging Session Analysis](02_Charging_Session_Analysis.png)
3. [Battery Health Analysis](03_Battery_Health_Analysis.png)
4. [Charging Telemetry Analysis](04_Charging_Telemetry_Analysis.png)
5. [Station & Demand Analysis](05_Station_and_Demand_Analysis.png)
6. [Renewable Energy & Anomaly Analysis](06_Renewable_Energy_and_Anomaly_Analysis.png)

## Findings

- **10,089,103.74 kWh** was delivered at **91.93%** weighted efficiency (delivered energy ÷ grid energy).

- **371 vehicles** were high risk under the project's screening rules. Average latest state of health was **92.88%**. Screening is not a battery diagnosis.

- **1,039,402 telemetry readings** covered **50,000 of 250,000 sessions (20%)**. Of those readings, **2,417** lacked temperature. Sparse coverage limits conclusions about all charging sessions.

- **28.63 million kWh** was observed in station-hour records. The maximum station-hour observation is not simultaneous network peak load.

- **206 of 500 stations (41.2%)** were flagged as renewable-enabled. This is not a measure of renewable generation or electricity mix.

## Validation and access controls

- **30/30** checks passed in Power BI Desktop on the imported model.

- **9/9** report KPIs matched previously validated SQL Server results after aligning metric definitions; this was not a fresh SQL refresh.

- **5/5** region roles passed Power BI Desktop **View As**. Station-linked facts were restricted to the assigned region and vehicle visibility was based on regional activity, not ownership. Battery records were withheld from regional roles because the data did not establish regional ownership.

## Reproduce with authorized data

1. Use the original data preparation scripts to build the SQL Server clean schema in a test instance.

2. Point the Python notebook at the clean tables and rerun profiling and analysis.

3. In Power BI Desktop, use the authorized source, refresh and rerun the saved KPI and RLS checks. Compare SQL and DAX using the same snapshot, units and filter scope.

4. For a production release, validate SQL gateway credentials, verify a successful on-demand refresh, and test actual regional Viewer accounts before rollout. The six-page report was published privately to Power BI Service and checked as an imported 2025 snapshot. It is not a live dashboard: the gateway was connected but SQL refresh did not pass authentication, and regional Viewer access was not tested.

This public README does not link the private report or include source rows, credentials or connection details. Recorded session cost is not audited revenue. Operational use requires separate review of coverage, source exceptions and security.

