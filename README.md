# COVID-19 Data Pipeline

Turns wide daily case tables into a clean database format.

<!-- demo:start -->
[![Watch the demo of COVID-19 Data Pipeline](https://sreechakra180.github.io/project-videos/etl-project-scr/thumb.jpg)](https://sreechakra180.github.io/project-videos/etl-project-scr/)

**[Watch the video](https://sreechakra180.github.io/project-videos/etl-project-scr/)** (3:09, AI voice) · [Google Drive](https://drive.google.com/file/d/1UGwdTvRqUtfSFdJGJq5nJiThUwlnCHoo/view) · **[MP4 file](https://sreechakra180.github.io/project-videos/etl-project-scr/video.mp4)** · [Architecture](./ARCHITECTURE.md) · [Narration script](./DEMO_SCRIPT.md)

**Status:** Completed - saved results shown
<!-- demo:end -->

## The problem

Public case data has one column for each day. That is hard to query and hard to join with other data.

## What it does

- Three source files
- Wide to long format
- Daily increase for each country
- Database schema and diagram

## How it works

```mermaid
flowchart LR
    n00["Extract<br/>Case CSV files"]
    n10["Transform<br/>Long format, daily change"]
    n20["Clean CSV<br/>Three tables"]
    n30["Load<br/>PostgreSQL"]
    n00 --> n10
    n10 --> n20
    n20 --> n30
```

| Part | Where | What it does |
|---|---|---|
| Extract | `Part-01-Extract/Extract.ipynb` | Download |
| Transform | `Part-02-Transform/Transform.ipynb` | Clean and reshape |
| Load | `Part-03-Load/Load_new.ipynb` | Write to the database |
| Schema | `schema.sql` | Tables and keys |

## Design decisions

- Long format makes queries simple

## Run it

```
Run the notebooks in Part-01, Part-02 and Part-03
psql -f schema.sql
```

## Built with

Python, pandas, Jupyter, PostgreSQL

## Known limits

- The PostgreSQL step was not run
- Data covers March 2020 only
