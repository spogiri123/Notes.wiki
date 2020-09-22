# Overview
# Performance Tuning
## Partitioning
### Naming Conventions
* column name = value
* * s3://yourBucket/pathToTable/<PARTITION_COLUMN_NAME>=<VALUE>/<PARTITION_COLUMN_NAME>=<VALUE>/
* Alter Table <tablename> add Partition
* * Alter Table <tablename> add Partition (PARTITION_COLUMN_NAME = <VALUE>, PARTITION_COLUMN2_NAME = <VALUE>) LOCATION ‘s3://yourBucket/pathToTable/YYYY/MM/DD/’;
### Add Partitions Manually
* MSCK REPAIR
### Usage
* SELECT dest, origin FROM flights WHERE year = 1991
Which partition columns
filter candidates
### Cost
* number of partitions scanned decides the cost
* too many partitions increases cost and latency
## Bucketing
* bucket data within a single partition
* column with high cardinality
* column frequently used to filter data
* CLUSTERED BY (<bucketed columns>) INTO <number of buckets> BUCKETS
* Apache Hive to create data file
* Number of files should be equal to number of buckets
## Optimize File Sizes