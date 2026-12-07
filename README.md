# Spark SQL Integration with External Sources

Data Processing with Spark

Amisha Chirote

## About

In this activity I connected Spark SQL to an external database (SQLite over JDBC), wrote join and window queries, tuned the execution, and saved the final result as Parquet.

## Files

- `CO3_Activity3.ipynb` : full notebook (code and outputs)
- `Activity_3_Report` : report with screenshots
- `olist_output/category_revenue/` : final result saved as Parquet (Snappy)
- `screenshots/` : Spark UI and notebook screenshots

## Dataset

Olist Brazilian e-commerce dataset (9 CSV files, I used 7 tables).
It is not included here. The notebook asks you to upload the dataset zip (`ecommerce_public_dataset.zip`) when you run it.

Source: Kaggle, "Brazilian E-Commerce Public Dataset by Olist".

| Table | Records |
|---|---|
| customers | 99,441 |
| orders | 99,441 |
| order_items | 112,650 |
| products | 32,951 |
| payments | 103,886 |
| reviews | 104,162 |
| sellers | 3,095 |

## External source configuration

- Database: SQLite, `jdbc:sqlite:/content/olist_jdbc.db`
- Driver: `sqlite-jdbc-3.45.3.0.jar` (class `org.sqlite.JDBC`)
- Tables written with batchsize 1000 in overwrite mode, then read back and registered as temp views.

## Queries

- INNER JOIN and LEFT JOIN between customers and orders
- Top customers by total spending (3 table join)
- Window functions: ROW_NUMBER, RANK, DENSE_RANK and a running total of monthly revenue
- A subquery (customers above average spend) and a CTE (customers who spent over 1000)
- EXPLAIN plans for the join query

## Optimization

- Adaptive Query Execution changed a SortMergeJoin into a BroadcastHashJoin by itself.
- The BROADCAST hint did not help (1.698 s baseline against 2.218 s with the hint, in my first full run).
- Shuffle partitions 4 against 8, repeated 3 times each: average 0.729 s against 1.513 s, so 4 was faster on this small data.
- Timings change from run to run.

## Output

The category revenue result (74 rows) is saved as Parquet with Snappy compression.
I read it back to check it: 74 rows in the original and 74 in the saved data, and `exceptAll` returned 0 records.

## Spark UI notes

- 161 jobs completed. 161 stages completed and 115 skipped.
- Executors: 2 cores, 208 tasks, no failed tasks, GC only 3 s.
- The largest shuffles in the stage list were about 3 MiB.

## How to run

1. Open `CO3_Activity3.ipynb` in Google Colab.
2. Use Runtime > Run all. When the upload cell appears, choose the Olist dataset zip.
3. The ngrok cell asks for a token and is only needed to open the Spark UI. You can skip it if you do not need the Spark UI.

## Notes

- Only one external source (SQLite) was used. The JDBC reads use a single partition.
- Error handling is basic (try/except on the write step).
- Spark ran in local mode on a small dataset, so timings will not match a real cluster.
