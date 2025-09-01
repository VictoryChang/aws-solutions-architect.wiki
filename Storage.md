# S3
- 0B to 5TB
- Unlimited objects
- Buckets: up to 1000
- 5,500 GETS/HEAD /sec and 3,500 Others /sec
- Bucket (resource) Policies: allow other accounts and anonymous access
- Static hosting: for Route53, the bucket name matters
- Cost: Storage, data out, # requests
- Versioning*: `disable`, `enable`, `suspend` (cannot go from `enable` -> `disable`)
  - prevent accidental deletion of object
- MFA Delete*: cannot change versionpolicy or delete versions; version-specific deletions are permanently
  - prevent changing versioning on/off and permanent deletion, unless you use mfa
- Performance: PUT (max: 5GB), multi-part upload (100MB+); retry & ^ rate of transfer using Edge/AWS Network
- Server-side Encryption (object)
  - SSE-C: you give AWS your key everytime
  - SSE-S3: S3 uses a key it manages (AES-256)
  - SSE-KMS: Compliance, role-separation; bucket-keys save on KMS costs by caching the key temporarily
- Presigned URLs:
  - Same permissions as the creator (right now) for a limited time
  - GET/PUT
  - Can create without access to the file or a missing file
  - Create it with IAM User, not Roles because it's only available for a limited time
- Object Lock
  - Requires versioning
  - No delete/overwrite (WORM)
  - Set Retention: compliance (stuck) and governance (some) with some period of time or infinite
  - Legal Hold: on/off regardless of retention (no duration can be specified)
  - retention and legal hold are separate, but can be applied at the same time
- Access Points
  - URL -> access policy -> subset of the bucket
  - subset: prefix, tag, action
  - Simplifies the bucket policy
  - Use case: only allow a specific VPC
- Multiregion Access Point
  - version all, enable all replication
  - one URL, routes to the nearest S3 bucket
  - Note: there is a delay
- S3/Glacier select
  - normally, GET returns all data
  - select and filter S3 using "SQL"
- Access Logs: write logs to another S3 bucket
- S3 Events: notify SNS, SQS, Lambda, and/or EventBridge (use SNS/SQS trust policies)
  - You can only send events to one target (SNS, SQS, Lambda) per bucket


## Storage Classes
- Standard
- Standard IA
- One Zone IA
- Glacier Instant Retrieval
  - Accessible in 1-5 minutes
- Glacier Flexible
- Glacier Deep Archive
- Intelligent Tiering
  - Moves objects based on a number of days
  - Archive and Deep are optional
  - Long lived changing and unknown patterns

- Lifecycle Config
  - transition based on time, not access
  - smaller objects cost more
  - standard (30 day min)
  - IA/One Zone IA -> Glacier requires 30 days -> Glacier
  - No One Zone IA -> Glacier Instant Retrieval
  - Can set for deletion

# EBS
- Only one AZ; Can create and transfer snapshots regionally (S3) and cross-region
- Snapshots
  - full -> incremental -> incremental
  - Fast Snapshot Restore ($$$)
- Encryption:
  - one DEK per volume, snapshots use the same DEK
  - encryption/decryption is done on host, so no performance loss on EC2
- Dedicated Network: on by default
- You can modify it while it is being used
- Data Lifecycle manager manages the creation, retention, and deletion of snapshots
- Account has an "enable EBS encryption/region"

# EFS
- Linux Only (POSIX)
- For HA: Create one per VPC
- General Purpose / Max I/O
- Bursting* / Provisioned
- Storage: Standard, Infrequent Access, Archive (no delete)
- Lifecycles

# AWS Backup:
- Multi-account and Multi-region
- Consolidate management
- plans, frequency, etc
- sources, destinations, locks

# FSx - you rent a file server from AWS that is used for specific purposes
- FSx for Lustre: high performance, parallel file system for hot data // use case: ML workloads
- FSx for NetAPP ONTAP: can consolidate windows (SMB) and linux (NSF) storage