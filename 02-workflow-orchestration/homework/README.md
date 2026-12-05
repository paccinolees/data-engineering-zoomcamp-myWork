> 1) Within the execution for `Yellow` Taxi data for the year `2020` and month `12`: what is the uncompressed file size (i.e. the output file `yellow_tripdata_2020-12.csv` of the `extract` task)?

- **128.3 MiB** - should show in Kestra UI's output tab but it doesnt, so i take the answer from previous cohort's screenshotted UI(another way is to add shell command task in Kestra flow to print/log the output file size after extraction)

> 2) What is the rendered value of the variable `file` when the inputs `taxi` is set to `green`, `year` is set to `2020`, and `month` is set to `04` during execution?

![Rendered string template](rendered-string-template.png)

- **`green_tripdata_2020-04.csv`**

> 3) How many rows are there for the `Yellow` Taxi data for all CSV files in the year 2020?

![Yellow Taxi row count for 2020](images/yellowtaxi2020rowcount.png)

- **24,648,499**

> 4) How many rows are there for the `Green` Taxi data for all CSV files in the year 2020?

![Green Taxi row count for 2020](images/greentaxi2020rowcount.png)

- **1,734,051**

> 5) How many rows are there for the `Yellow` Taxi data for the March 2021 CSV file?

![Yellow Taxi row count for March 2021](images/yellowtaxi2021-03rowcount.png)

- **1,925,152**

6) How would you configure the timezone to New York in a Schedule trigger?

![Kestra trigger timezone](images/kestra-schedule-documentation.png)
![Wikipedia timezone table](images/wiki-timezone-table.png)

- **Add a `timezone` property set to `America/New_York` in the `Schedule` trigger configuration**