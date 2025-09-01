# KMS
- symmetric and assymetric keys
- keys stay FIPS 140-2 (L2) compliant
- encrypts 4KB
- data encryption keys store > 4KB
- keys have resource policies for role separation (granting and encrypt/decrypt)*
- Multiregion Key: Copies a key to another version (primary + replicas)
  - Only for Global Encrypt/Decrypt, Dynamo, Aurora


# Parameter store
- hierarchy and versioning
- Cost effective, free for 10,000?

# Secrets Manager
- secrets/rotation/integration with services
- Has additional costs
- Secrets Manager
  - Store credentials and database access here
  - You can specify a Lambda to autorotate passwords/secrets
  - You can replicate them to other regions (use case: Fail-safe)

# SSM
  - Session Manager: Connect to an EC2 without SSH
  - Run Command: Run a command on EC2 using above
  - Patch Manager: Run a patch using above
  - Maintenance Window: Using above
  - Automation: Restarts, Snapshots, using runbooks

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
- Compliance to view what's happening (just insights, and what's happening)
- Per region
- Example: Get the number of security groups that have SSH open to the public internet
- If triggered, can send to SNS or EventBridge
- Prebuilt rules and custom rules
- Can use SSM Automation to remediate some issues (retries available)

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

# GuardDuty (Account Logs, VPC Flow Logs, CLoudtrail events)
- multi-account
- DNS, Flow Log, CloudTrail, Suspicious S3 activity
- Sends findings to EventBridge

# WAF
- SQL Injection/ Cross-site scripting/
- allow/block geographic locations
- for: CloudFront, ALB, AppSync, APIGW
- can automate and add rules based on what you see
- pick a region or global (if cloudfront)
- max 1500 points compleity to define rules
- rule groups
- rate-based rules: rate-limit the number of calls an IP can make per some time (ex: 100 calls/5 mins)
- Protect Layer 7
- Target: ALB, API Gateway, CloudFront, AppSync GraphQL API, Cognitio User pool
- Use cases: Rules: set IPs (10,000), protect SQL injection, xss- scripting, limit size of messages, block countries, rate-limit (prevent ddos)
- Rule Group: a group of Rules you can reuse
- AWS/3rd party created rules exists


# Shield
- L3/L4
- Standard: R53, CloudFront, Global Accelerator
- Advanced: $3,000/mo/Organization with 1 year lock-in, more sophisticated DDoS prevention/monitoring/team
  - EIP (EC2), Classic/Network LB

# Firewall Manager
- Simplify WAF and maintenance across multiple accounts
- Apply consistently over these accounts
- Works with: WAF/Shield Advanced/Security Groups


# Network Firewall
- Protects L3-L7 of entire VPC level
- Uses Gateway Load Balancer underneath
- use cases: filter traffic, inspect flows (for threats)



