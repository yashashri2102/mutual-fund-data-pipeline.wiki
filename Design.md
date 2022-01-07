# Data Ingestion Pipeline:

**Data Analysis:**

Since a large amount of data is generated every day with some values changed.
It will be good if we store similar data together as the big query uses columnar storage and also uses compression over it.
This way it will be a database put performant strategy.

Inserting data to bigquery, using a dataflow job.
This job will take 2 inputs 
1. Dataset name
2. Start date (Inclusive) from which the data should be fetched. If not given it takes the 1 day back data and put it into Bigquery.

**Modelling:**
* DB chosen: Bigquery

Since the amount of data generated is huge.

Whereas this Bigquery table is partitioned and clustered to have performant queries.
Range Partitioned by - Scheme Code 
and Clustered by Year and Month



