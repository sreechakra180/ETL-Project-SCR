# Demo script: COVID-19 Data Pipeline

Video: [watch the video](https://sreechakra180.github.io/project-videos/etl-project-scr/) (3:09, 1080p)

| Time | On screen | Narration |
|---|---|---|
| 0:00 | Fifteen COVID cases disappeared in one day | The source file had corrected its number for Guyana. The pipeline ran without an error, and did not notice anything. |
| 0:07 | One column for every day | In twenty twenty, the world counted cases every day. The public file got one new column for each day. |
| 0:15 | One column for every day | That is easy to publish, but hard to use. This project turns it into a clean table for a database. |
| 0:22 | What it can do | These are the main features. Three source files. Wide to long format. |
| 0:29 | What it can do | Also: daily increase for each country. Database schema and diagram. |
| 0:35 | Architecture | First, the files are downloaded. |
| 0:38 | Architecture | Then they are cleaned and turned around. The result is saved as a file. |
| 0:43 | Architecture | And at the end, they go into a database. |
| 0:47 | One run, step by step | Here is one run, step by step. Download three files. Group provinces by country. Change columns into rows. |
| 0:57 | One run, step by step | Then: calculate the daily increase. Load into PostgreSQL. |
| 1:02 | How the code is organised | The code has 4 main parts: extract, transform, load and schema. |
| 1:07 | How the code is organised | The best place to start reading is the first one. Its job: download. |
| 1:14 | Before | This is the source. Every day is a separate column, and some countries have many rows, one for each region. |
| 1:21 | Clean and add up | This part removes the columns that are not needed, and keeps only the days of March. |
| 1:26 | Clean and add up | Then it adds the regions together, so each country has one row. |
| 1:31 | Turn the table around | This one command is the heart of the project. The columns with dates become rows. |
| 1:37 | Turn the table around | Then the rows are sorted by country and day. |
| 1:41 | Run again today | I ran the same functions again. The result is exactly the same as the saved file. |
| 1:47 | Run again today | But look at this. In Guyana, fifteen cases disappeared on one day. The source was corrected, and the pipeline does not notice. |
| 1:56 | The database | The three tables have simple columns, and nothing may be empty. But there is no key. |
| 2:02 | The database | The author tried to connect the tables. It did not work, because a connection needs a unique key first. |
| 2:09 | A first question | With a clean table, a chart needs only a few lines. These are the countries with the most cases in March. |
| 2:17 | Design choices | Why is it built this way? Long format makes queries simple. |
| 2:22 | Size and tools | It is built with Python, pandas, Jupyter and PostgreSQL. |
| 2:27 | Size and tools | In total, it has about 471 lines of code in 11 files. There are no automated tests yet. |
| 2:35 | What a reviewer should know | Loading adds the rows to the table. Without a key, loading twice stores everything twice. The README says that this is prevented, but it is not. |
| 2:44 | What a reviewer should know | The month is chosen by column numbers. A new file with another start would silently give other days. |
| 2:51 | What a reviewer should know | I did not run the database step here. |
| 2:55 | Run it yourself | To run it yourself, there are two commands. You find them in the README. |
| 3:00 | Run it yourself | Its status today: completed, saved results shown. |
| 3:04 | Closing card | Next: one key for country and day. |

<!-- detailed-video:end -->
