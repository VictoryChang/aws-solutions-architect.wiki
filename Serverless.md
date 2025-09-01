# Messaging Services

**Amazon MQ**: Migrate existing MQs using JSM/AMQP/MQTT/OpenWire/STOMP   

**SQS**:
- Purpose: Message queue service (< 256KB per message)
- Use cases: decoupling, reduce throttling
- HA: Both producers and consumers can be in ASG
- Bandwidth / Limits: Standard (infinite), FIFO (300/s, 3000/s if batched)
- Polling: short/long polling (prefer: long)
- Retention / Timeout: Retained for 4 days by default, up to 14 days; visibility timeout
- Ownership / Access: Queue policies allow other accounts



# Lambda
- SnapStart: snapshots memory and storage when initialization of a new version is finished, low latency to access. Goes around cold starts.
  - supports Java (free), Python, .NET
- Credentials: you can hide environment variables by using KMS. The default will show to everyone on Lambda console. Use KMS instead so that you can restrict access to actual content.
- Up to 10 GB of ephemeral storage
- Max 15 minutes
- Pay for: requests and compute


# SNS
- use case: fanout architecture



# EventBridge
- default event bus - events are JSON
- rules > match event > target
  - use case: target can be creating ECS tasks
- cron
- Cronjob scheduling
- Reacts to events that come onto the default event bus
- sources -> destinations
- There is a partner event bus
- Can archive and review again
- All of the information comes in as JSON
- Define policies to say who can write to the event bus
  - Includes other AWS accounts
  - Can listen to cloud trail
- You put messages on a queue, it stays there until it expires, consumers can choose what they want to hear
- use case: decoupling


# Kinesis Data Streams
- Real-time (~200ms)
- 24 hour default hold
- 1 shard = 1 MB/S Write, 2 MB/S read (scales with shards)
- Records: 1MB
- Target: S3, RedShift, DynamoDB, EMR, Firehose, Lambda
- retain up to one year
- producer/consumer
- type: provisioned (choose shards) or on-demand
- Partion key for ordering


# Firehose
- Near real-time (~60)
- Consume > transform (lambda, optional) -> load
- Target HTTP, Splunk, Redshift, Opensearch, S3
- Source: Kinesis Data Streams
- Batches and runs 1MB/60s before sending
- use case: Change the format of the data that is extracted

# Managed Apache Flink
- Old name: Kinesis Data Analytics
- Reads real-time data from Kinesis Data Streams and Managed Kafka
- Cannot read from data firehose
- Realtime (SQL)
- Source: Data Stream, Firehose, S3
- Target: Firehose, Lambda, Data Stream
- Pull data liek SQL tables -> SQL -> other SQL tables
- use cases: time series, leader boards, severity, SQL

# Video Streams
- live video and audio
- only accessible from API
- works with Rekognition

# Cognito
- authn, authz, user management
- user pool: sign in -> JWT - that's it
- identity pool: temp aws credentials, guests, federated identity (swap)
- user pool can feed into identity pool
- option to enable MFA for multifactor authentication

# Glue
- Serverless ETL
- Data Catalog (one per region)
- Crawlers
- Jobs
- use case: file conversion (ie csv -> parquet)
- Bookmarks: keep track of what has already been processed

# AppFlow
- source, destination
- it's like airbyte

# Step Functions
- start > states > end
- max 1 year
- standard (default)
- express (5min)
- states: transitions + tasks (i.e. Lambda)

# API Gateway
- cache (on stage), can be encrypted
- cognito user pool/lambda
- edge: uses Cloudfront network (therefore needs us-east-1 cert).
- region: one region
- private: inside your VPC
- max: 29 seconds
- can throttle (choose #/second from an IP)

# OpenSearch
- dashboard

# Athena
- query schema S3
- original is unmodified
- structured, semi-structured, unstructured
- cloudtrail, elb logs, flow logs, glie, webserver logs, etc
- for one off since this is serverless (low cost)
- federated query (connector to non-S3)
- SQL
- Reads: CSV, JSON, ORC, Avro, Parquet (prefer columnar)
- S3 -> Athena -> QuickSight
- Can use Glue to move to Parquet
- Can Compress
- Can Partition S3 for easier querying (month=1/day=3, and so forth)
- Better for larger files
- ? Can run search using lambda (as a data source connector)


# QuickSight
- BI
- Enterprise version allows you to hide columns
- Reads from AWS Databases, SaaS, JDBC, Excel, CSV
- If you use your files, you can do some additional computing with SPICE
- Concept of Users (standard), Groups (enterprise) and share dashboards with them
