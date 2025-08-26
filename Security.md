# Parameter store
- hierarchy and versioning

# Secrets Manager
- secrets/rotation/integration with services

# CloudHSM
- like KMS
- Hardware Security Module
- AWS provisioned, you manage fully- FIPS 140-2 L3 compliant
- Industry API use: PKCS#1, JCE (Java), CrytopNG (microsoft)
- not native to AWS, can use for client-side encryption
- Like JDE for Oracle

# Config
- Who changed my Config on what/when
- No actual protection
- Region-based, cross-region is possible
- Informs: SNS, EventBridge, Lambda
- Default: S3
- Define rules to mention if Compliant or not Compliant
- Could remediate with Lambda and SSM

# Macie (S3)
- Discover and protect data in S3
- Rules (managed, customer) i.e. Regex
- Multiaccount
- Works with EventBridge
- Policies/Sensitive data
- One time or periodic

# Inspector (EC2)
- OS, containers, reachability, packages (requires agent), CVE, CIS, AWS Security best practices
- Calls out bad practices

# GuardDuty (Account Logs)
- multi-account
- DNS, Flow Log, CloudTrail



