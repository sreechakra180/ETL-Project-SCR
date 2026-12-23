# Demo script: COVID-19 Data Pipeline

Video: [watch the video](https://sreechakra180.github.io/project-videos/etl-project-scr/) (2:53, 1080p)

| Time | On screen | Narration |
|---|---|---|
| 0:00 | One column for every day | In twenty twenty, the world counted cases every day. The public file got one new column for each day. |
| 0:06 | One column for every day | That is easy to publish, but hard to use. This project turns it into a clean table for a database. |
| 0:13 | What it can do | These are the main features. Three source files. Wide to long format. |
| 0:19 | What it can do | Also: daily increase for each country. Database schema and diagram. |
| 0:24 | Architecture | First, the files are downloaded. |
| 0:27 | Architecture | Then they are cleaned and turned around. The result is saved as a file. |
| 0:32 | Architecture | And at the end, they go into a database. |
| 0:36 | One run, step by step | Here is one run, step by step. Download three files. Group provinces by country. Change columns into rows. |
| 0:44 | One run, step by step | Then: calculate the daily increase. Load into PostgreSQL. |
| 0:50 | How the code is organised | The code has 4 main parts: extract, transform, load and schema. |
| 0:56 | How the code is organised | The best place to start reading is the first one. Its job: download. |
| 1:01 | Before | This is the source. Every day is a separate column, and some countries have many rows, one for each region. |
| 1:09 | Clean and add up | This part removes the columns that are not needed, and keeps only the days of March. |
| 1:15 | Clean and add up | Then it adds the regions together, so each country has one row. |
| 1:19 | Turn the table around | This one command is the heart of the project. The columns with dates become rows. |
| 1:25 | Turn the table around | Then the rows are sorted by country and day. |
| 1:28 | Run again today | I ran the same functions again. The result is exactly the same as the saved file. |
| 1:34 | Run again today | But look at this. In Guyana, fifteen cases disappeared on one day. The source was corrected, and the pipeline does not notice. |
| 1:43 | The database | The three tables have simple columns, and nothing may be empty. But there is no key. |
| 1:49 | The database | The author tried to connect the tables. It did not work, because a connection needs a unique key first. |
| 1:56 | A first question | With a clean table, a chart needs only a few lines. These are the countries with the most cases in March. |
| 2:04 | Design choices | Why is it built this way? Long format makes queries simple. |
| 2:08 | Size and tools | It is built with Python, pandas, Jupyter and PostgreSQL. |
| 2:13 | Size and tools | In total, it has about 471 lines of code in 11 files. There are no automated tests yet. |
| 2:21 | What a reviewer should know | Loading adds the rows to the table. Without a key, loading twice stores everything twice. The README says that this is prevented, but it is not. |
| 2:30 | What a reviewer should know | The month is chosen by column numbers. A new file with another start would silently give other days. |
| 2:37 | What a reviewer should know | I did not run the database step here. |
| 2:40 | Run it yourself | To run it yourself, there are two commands. You find them in the README. |
| 2:45 | Run it yourself | Its status today: completed, saved results shown. |
| 2:49 | Closing card | Next: one key for country and day. |

<!-- detailed-video:end -->
