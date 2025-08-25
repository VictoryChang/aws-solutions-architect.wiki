# S3
- 0B to 5TB
- Unlimited objects
- Buckets: up to 1000
- Bucket (resource) Policies: allow other accounts and anonymous access
- Static hosting: for Route53, the bucket name matters
- Cost: Storage, data out, # requests
- Versioning: `disable`, `enable`, `suspend` (cannot go from `enable` -> `disable`)
- MFA Delete: cannot change versionpolicy or delete versions; version-specific deletions are permanently
- Performance: PUT (max: 5GB), multi-part upload (100MB+); retry & ^ rate of transfer using Edge/AWS Network
- Server-side Encryption (object)
  - SSE-C: you give AWS your key everytime
  - SSE-S3: S3 uses a key it manages (AES-256)
  - SSE-KMS: Compliance, role-separation; bucket-keys save on KMS costs by caching the key temporarily

