# Athena
- query schema S3
- original is unmodified
- structured, semi-structured, unstructured
- cloudtrail, elb logs, flow logs, glie, webserver logs, etc
- for one off since this is serverless (low cost)
- federated query (connector to non-S3)
- Serverless SQL
- Reads: CSV, JSON, ORC, Avro, Parquet (prefer columnar)
- S3 -> Athena -> QuickSight
- Can use Glue to move to Parquet
- Can Compress
- Can Partition S3 for easier querying (month=1/day=3, and so forth)
- Better for larger files
- ? Can run search using lambda (as a data source connector)

# DynamoDB
- single-digit ms read
- infinite rows, 400kb/item
- on demand/provisioned (WCR, RCU)
- backup: on demand or 35 day 1 sec granularity
- Transactions: DynamoDB+NoSQL + ACID
- Has auto-scaling
- use cases: can replace ElastiCache, serverless apps
- Single-digit ms performance
- Streams for event processing
- Global table option (where all can be read/write at the same time)
- Can import and export data to S3 without consuming read/write capacity units
- Standard/IA
- Small 400 kb/row (max?)
- use case: rapidly evolving schema (just add a key)
- Types: provisioned (choose R/W) or On-demand (more expensive)
- DAX: cache with microsecond latency
- Global: write to any table (active-active)
- Can have TTL column
- Backup: Anytime within 35 days and recover by creating a new table

## DynamoDB DAX
- millisecond to microsecond
- install SDK
- just one call (can write too)
- one per AZ in VPC
- 1 Primary, many Read Replicas (autofailover), HA
- GET, Query, Scan
- In memory cache
- Eventually consistent

## DynamoDB Global Tables
- multi-master, cross-region (all R/W)
- Last writer wins
- eventually consistent
- strongly consistent only on writer
- replica (within a second)
- Global HA/ Global DR
- requires: Streams to be enabled

## Streams/Triggers
- "trigger architecture"
- keep changes for 24 hours (insert, update, delete)
- views: keys, new image, old image, new+old image
- lambda can process these changes
- query: based on Partition or Composite key; can filter, but you pay for all of the data
- scan: less efficient, it does a full scan, so you pay for all of the data in the table

## Indexes
- both are sparse indexes (drops nulls on null cols)
- projection is possible
- local: diff sort, same partition, max 5, share RCU/WCU, create @start
- global: diff partition/sort, max 20, own RCU/WCU, create anytime


# Redshift
- PB data warehoyse
- OLAP (online analytical processing) - column base
- spectrum - can query S4 directly
- federated query - from other databases
- server-based
- one AZ, High performance (replicates 1 node)
- leader node (orchestrate) and worker nodes
- enhanced VPC routing
- automated snapshots (1 day, hold for 35 days) or manual
  - can be copied to another region
- source: Firehose, DMS

# Neptune
- streams

## Consistency?
- 3AZ, one node is leader
- replication (ms) is eventually consistent
- strongly consist: read the leader node

|Database|Purpose|Sources -> Targets|
|---|---|---|
|DocumentDB|MongoDB (NoSQL)||
|ElastiCache|Caching, Leaderboards (sorted sets)|Redis/ValKey/Memcached|
|Neptune|Graph||
|Timestream|Time series|IOT/Logs -> QuickSight, SageMaker, Grafana, any JDBC|
|OpenSearch|ElasticSearch|real-time search, analysis, visualization|