# RDS
- 6 flavors
- Requires a subnet group
- Primary > Standby (sync)
- Primary > Read Replicas (async) - up to 5
- Multi-AZ Instance
  - all R/W goes to primary, one standby
  - backup snapshots go to S3
  - auto failover to secondary
  - 60-120s failover
- Enhanced Monitoring: monitor OS of DB in real-time
- Multi-AZ Cluster
  - 1 writer, 2 readers (sync)
  - Endpoints:
    - cluster: writer
    - reader: writer + readers
    - instance: one per instance
  - 35s failover + transactions
- Backup and Restore
  - backed by S3 (regionally available)
  - full, then incremental
  - manual or automated (35 day, 5min PIT)
  - authn stays the same
- Has storage autoscaling if you enable it

- RDS Custom: for MSSQL/Oracle, you get the underlying EC2 and OS
- RDS Proxy
  - Pool of connections behind a new URL
  - Quicker/reuse/low latency
  - abstract away failures (lower by 66%)
  - VPC only

- Enhanced CloudWatch metrics: OS processes and RDS Child processes 

# Aurora
- uses: SSD by default (high IOPS, low latency)
- primary and 0+ replicas
- shared volume across AZs, 6 copies of data stored
- don't specify storage
- billed for most used
- writer endpoint, reader endpoint (all RR, writer otherwise), custom (configurable) endpoints
- backups (like RDS)
- fast cloning
- Multi-master: all are R/W
  - no load balancers
  - your app connects to all nodes individually
- Global
  - RPO (point): 1 sec - how much data can you lose
  - RTO (time): < 1 min - how quickly you must be able to recover
  - Global read, cross-region DR by promoting a secondary cluster, ~1s replication (storage layer)
  - Secondaries have 16 RR
  - Max 5 secondary regions
- Restore (new cluster), Backtrack (same cluster)
- Clone (copy-on-write): only stores the changes to the original data, uses much less storage


# Aurora Serverless
- Capacity Units (0 = paused)
- ACU is from AWS's Pool
- Proxy Fleet: AWS's compute that talks with ACU
- Can pause after N minutes
- each ACU is approx. 2GiB of memory
- Can automatically scale up/down based on load


# Database Migration Service
- source > destination (one must be AWS)
- Types:
  - Full (bulk)
  - Full + CDC
  - CDC
- Schema Conversion Tool
  - Maps one DB schema to another
  - Not for the same type of engine
- Babelfish: converts SQL queries you write to be compatible with target database
- Could use Snowball