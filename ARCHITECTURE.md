# Architecture: COVID-19 Data Pipeline

## Overview

Public case data has one column for each day. That is hard to query and hard to join with other data. Turns wide daily case tables into a clean database format.

## Diagram

```mermaid
flowchart LR
  n0["Extract<br/><small>Case CSV files</small>"]
  n1["Transform<br/><small>Long format, daily change</small>"]
  n2["Clean CSV<br/><small>Three tables</small>"]
  n3["Load<br/><small>PostgreSQL</small>"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

## Components

| Component | Location | Responsibility |
|---|---|---|
| Extract | `Part-01-Extract/Extract.ipynb` | Download |
| Transform | `Part-02-Transform/Transform.ipynb` | Clean and reshape |
| Load | `Part-03-Load/Load_new.ipynb` | Write to the database |
| Schema | `schema.sql` | Tables and keys |

## Data flow

1. Download three files
2. Group provinces by country
3. Change columns into rows
4. Calculate the daily increase
5. Load into PostgreSQL

## Key design decisions

- Long format makes queries simple

## Limitations and current status

**Status:** Completed - saved results shown

- The PostgreSQL step was not run
- Data covers March 2020 only
- The tables have no key and loading appends rows, so running the load step twice stores everything twice. The README says that this is prevented
- The days are chosen by fixed column numbers, so a file with another start date gives other days
- Corrections in the source appear as negative daily cases (Guyana, 24 March 2020: -15)
