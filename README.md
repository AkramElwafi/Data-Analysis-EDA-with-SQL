# EDA with SQL (SpaceX)

## Overview
This module performs exploratory data analysis directly in SQL using a SpaceX launch dataset loaded into IBM Db2. We connect via `ipython-sql`, run analytical queries, and summarize insights about launch sites, payloads, booster versions, and landing outcomes.

## What we did
- Loaded `Spacex.csv` into Db2 table `SPACEXDATASET` (via Db2 Load tool).
- Connected from the notebook using `ipython-sql` and `ibm_db_sa`.
- Executed queries to:
  - List unique launch sites.
  - Filter launches by site prefix.
  - Aggregate total payload mass for specific customers (e.g., NASA CRS).
  - Compute average payload by booster version (e.g., F9 v1.1).
  - Identify first successful ground-pad landing date.
  - List boosters with successful drone-ship landings within a payload range.
  - Count mission outcomes and rank landing outcomes over date ranges.

## Environment
- Python 3.x Jupyter Notebook
- Packages: `sqlalchemy==1.3.9`, `ibm_db_sa`, `ipython-sql`
- Database: IBM Db2 (SSL enabled)

## How to run
1. Install requirements in the notebook cell:
```
!pip install sqlalchemy==1.3.9 ibm_db_sa ipython-sql
```
2. Load the CSV into Db2 as table `SPACEXDATASET` (disable auto type detect; set date formats as instructed).
3. In the notebook, load SQL magic and connect:
```
%load_ext sql
%sql ibm_db_sa://<username>:<password>@<hostname>:<port>/<db>?security=SSL
```
4. Execute the provided `%sql` cells to reproduce results.

## Key outputs
- Unique sites, filtered records by site prefix.
- Total/average payload computations.
- Earliest success date for ground-pad landing.
- Booster versions carrying max payload mass (via subquery).
- Ranked landing outcomes between specific dates.

## File
- `EDA with SQL.ipynb`
