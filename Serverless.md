# Messaging Services
| Feature / Aspect     | SQS                                                                 | Amazon MQ                                                   |
|----------------------|---------------------------------------------------------------------|-------------------------------------------------------------|
| Purpose              | Message queue service (< 256KB per message)                         | Queue for JSM/AMQP/MQTT/OpenWire/STOMP                      |
| Usage                | Use cases: decoupling, reduce throttling                            | For migration (use SNS/SQS for new apps)                    |
| HA                   | Both producers and consumers can be in ASG                          |                                                             |
| Bandwidth / Limits   | Standard (infinite), FIFO (300/s, 3000/s if batched)                |                                                             |
| Polling              | Short/long polling*                                                 |                                                             |
| Retention / Timeout  | Retained for 4 days by default, up to 14 days; visibility timeout   |                                                             |
| Ownership / Access   | Queue policies allow other accounts                                 | Private VPC support only  


# Lambda
- SnapStart: snapshots memory and storage when initialization of a new version is finished, low latency to access. Goes around cold starts.
  - supports Java (free), Python, .NET
- Credentials: you can hide environment variables by using KMS. The default will show to everyone on Lambda console. Use KMS instead so that you can restrict access to actual content.
- Up to 10 GB of ephemeral storage



# SNS
- use case: fanout architecture



# EventBridge
- default event bus - events are JSON
- rules > match event > target
  - use case: target can be creating ECS tasks
- cron

# Kinesis Data Streams
- Real-time (~200ms)
- 24 hour default hold
- Scales with shards (1MB in/2MB out)
- Records: 1MB
- Target: S3, RedShift, DynamoDB, EMR, Firehose, Lambda

# Firehose
- Near real-time (~60)
- Consume > transform (lambda) -> load
- Target HTTP, Splunk, Redshift, Opensearch, S3
- Source: Kinesis Data Streams
- Batches and runs 1MB/60s before sending
- use case: Change the format of the data that is extracted

# Kinesis Data Analytics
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

