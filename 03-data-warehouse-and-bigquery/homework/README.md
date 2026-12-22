## BigQuery Setup
> Create an external table using the Yellow Taxi Trip Records.
```sql
CREATE OR REPLACE EXTERNAL TABLE `project-10819822-1a19-4dd0-b92.zoomcamp.yellow_tripdata_2024_hwk_ext`
OPTIONS (
  format = 'PARQUET',
  uris = ['gs://zoomcamp-hwk-wk3/yellow_tripdata_*.parquet']
);
```

> Create a (regular/materialized) table in BQ using the Yellow Taxi Trip Records (do not partition or cluster this table).
```sql
CREATE OR REPLACE TABLE `project-10819822-1a19-4dd0-b92.zoomcamp.yellow_tripdata_2024_hwk`
AS
SELECT * FROM `project-10819822-1a19-4dd0-b92.zoomcamp.yellow_tripdata_2024_hwk_ext`;
```


## Question 1. Counting records

> What is count of records for the 2024 Yellow Taxi Data?

```sql
SELECT COUNT(*) FROM zoomcamp.yellow_tripdata_2024_hwk
```
- **20,332,093**

## Question 2. Data read estimation

> Write a query to count the distinct number of PULocationIDs for the entire dataset on both the tables.

```sql
/* External table */
SELECT COUNT(DISTINCT PULocationID)
FROM `project-10819822-1a19-4dd0-b92.zoomcamp.yellow_tripdata_2024_hwk_ext`

/* Materialized table */
SELECT COUNT(DISTINCT PULocationID)
FROM `project-10819822-1a19-4dd0-b92.zoomcamp.yellow_tripdata_2024_hwk`
```

> What is the **estimated amount** of data that will be read when this query is executed on the External Table and the Table?

- **0 MB for the External Table and 155.12 MB for the Materialized Table**, because BQ cannot estimate the size of external files in GCS before running the query. Once the query actually runs, it still reads the underlying Parquet bytes and bills you for them.

## Question 3. Understanding columnar storage

> Write a query to retrieve the PULocationID from the table (not the external table) in BigQuery. Now write a query to retrieve the PULocationID and DOLocationID on the same table.

```sql
/* 155.12 MB */
SELECT PULocationID FROM `project-10819822-1a19-4dd0-b92.zoomcamp.yellow_tripdata_2024_hwk`

/* 310.24 MB */
SELECT PULocationID, DOLocationID FROM `project-10819822-1a19-4dd0-b92.zoomcamp.yellow_tripdata_2024_hwk`
```

> Why are the estimated number of Bytes different?

- **BigQuery is a columnar database, and it only scans the specific columns requested in the query. Querying two columns (PULocationID, DOLocationID) requires reading more data than querying one column (PULocationID), leading to a higher estimated number of bytes processed.**

## Question 4. Counting zero fare trips

> How many records have a fare_amount of 0?

```sql
SELECT COUNT(*) FROM `project-10819822-1a19-4dd0-b92.zoomcamp.yellow_tripdata_2024_hwk` WHERE fare_amount = 0
```

- **8,333**

## Question 5. Partitioning and clustering

> What is the best strategy to make an optimized table in Big Query if your query will always filter based on tpep_dropoff_datetime and order the results by VendorID?

- **Partition by tpep_dropoff_datetime and Cluster on VendorID**

> Create a new table with this strategy.

```sql
CREATE OR REPLACE TABLE `project-10819822-1a19-4dd0-b92.zoomcamp.yellow_tripdata_2024_hwk_partitioned_clustered`
PARTITION BY DATE(tpep_dropoff_datetime)
CLUSTER BY VendorID AS
SELECT * FROM `project-10819822-1a19-4dd0-b92.zoomcamp.yellow_tripdata_2024_hwk`;
```

## Question 6. Partition benefits

> Write a query to retrieve the distinct VendorIDs between tpep_dropoff_datetime 2024-03-01 and 2024-03-15 (inclusive).

```sql
/* Materialized table */
SELECT DISTINCT VendorID
FROM `project-10819822-1a19-4dd0-b92.zoomcamp.yellow_tripdata_2024_hwk` 
WHERE tpep_dropoff_datetime between '2024-03-01' and '2024-03-15'

/* Partitioned and clustered table */
SELECT DISTINCT VendorID
FROM `project-10819822-1a19-4dd0-b92.zoomcamp.yellow_tripdata_2024_hwk_partitioned_clustered` 
WHERE tpep_dropoff_datetime between '2024-03-01' and '2024-03-15'
```

> Use the materialized table you created earlier in your from clause and note the estimated bytes.

- **310.24 MB**

> Now change the table in the from clause to the partitioned table you created for question 5 and note the estimated bytes processed.

- **26.84 MB**

## Question 7. External table storage

> Where is the data stored in the External Table you created?

- **GCP Bucket**

## Question 8. Clustering best practices

> It is best practice in Big Query to always cluster your data:

- **Mostly True**, useful when have large tables with consistent filter/join/group on specific columns, otherwise will just cause unneccessary complexity

## Question 9. Understanding table scans

> No Points: Write a `SELECT count(*)` query FROM the materialized table you created.

```sql
SELECT COUNT(*)
FROM zoomcamp.yellow_tripdata_parquet
```

> How many bytes does it estimate will be read? Why?

The estimate number of bytes is 0B, because with materialized tables, BigQuery already maintains the count of records as part of the table metadata so it dont need to scan table for this. If we added a filter, then it would need to scan then bytes estimated would go up.
