# SQL Project: Music Store Analysis

## Unique Project Angle

This analysis is framed as a music retail growth lab: using Chinook store data to identify the best festival cities, highest-value customers, and genre opportunities for marketing campaigns. The goal is not only to answer SQL questions, but also to support a real business decision: where to host a promotional music event and which customer segments to target.

## Data Story

The dataset contains a classic music store sales model with customers, invoices, artists, albums, tracks, and genres. We use SQL to answer operational and strategic questions such as:

* Which cities generate the most revenue and should receive festival marketing investment?
* Which customers are the most valuable and deserve VIP offers?
* Which genres dominate in each country and where to focus catalog promotion?
* Which artists and songs drive sales and revenue share?

## Installation

To run this project:
1. Create a database in your SQL-compatible DBMS.
2. Create tables using the schema diagram below.
3. Import CSV files from the `dataset/` folder.

If you use PostgreSQL, you can also restore the `music_store_db_backup` file to avoid manual import.

## Schema Diagram

![Schema Diagram](MusicDatabaseSchema.png)

## Database and Tools

* PostgreSQL
* PgAdmin 4
* Optional: DBeaver for query exploration

## What Changed

This version adds a clearer business narrative and expanded analysis in `analysis.sql`:

* Festival city ranking by revenue and average invoice value.
* Customer lifetime value and top spenders by country.
* Genre-market fit analysis per country with tied leaders.
* Artist revenue ranking and sales impact.
* Advanced SQL techniques using window functions and subqueries.

## Questions Answered

The updated analysis covers both the original curiosity questions and new business-focused queries:

* What are the most popular genres, artists, and songs?
* Which city should host the next promotional music festival?
* Who are the highest lifetime-value customers?
* Which genres lead in each country?
* Which artists deliver the most revenue?

## Key Findings

* `Rock` remains the most popular genre with strong purchase volume.
* The best festival city is identified by total revenue and average invoice value.
* The top customer is the highest lifetime spender, while starred customers vary by country.
* Customer and artist rankings reveal where marketing should focus.

## Credits

Original dataset and inspiration: Chinook music store dataset.

## License

Use this dataset to practice SQL, build a portfolio project, and explore music retail analytics.

---

## Badges

![postgresql](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)

## Run the Analysis

Open `analysis.sql` in your SQL editor and run the queries sequentially. The file now includes a mix of classic interview-style questions and practical business intelligence queries.
