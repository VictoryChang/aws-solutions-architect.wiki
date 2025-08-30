# IAM
- Deny, Allow, Deny
- Users: max 5000/acct, max: 10 Groups
- Role: trust policy, permission policy
  - can be used for external access via assume role
- Password Policies
- Audit: Credential Reports / Last Access
- Policy: [Sid]: [Effect] [Principal] [Action] [Resource] [Condition]
- Policy conditions: aws:SourceIP, aws:RequestedRegion, ec2:ResourceTag, aws:MultifactorAuthPresent, aws:principalOrgID
- Permission Boundaries: Maximum permissions for users and roles
- Assume Role: Gives up your current Role
- Policies: (S3, SQS, SNS, Lambda): A condition to give you permission
- Limits: Users (5000), Group for 1 User (10), Groups (300), Users in one group (infinite)
- Has a certificate store (store SSL/TLS certs for regions that don't have ACM)


# Budgets
- Cost Anomaly Detection (ML) - find outliers

# Organizations
- Management account
- Add/Create accounts and role switch
- Service control policies
- Cloudtrail to S3/CloudWatch Logs

# Resource Access Manager (RAM)
- create resources once at an account or Organization level and share it with other accounts

# Control Tower
- Organizations (Account Factory)
- SSO
- Preventative Guardrail: SCP
- Detective Guardrail: Config (mandatory, recommended, optional)
- CloudTrail
- Drift: set up notifications when a configuration change has occurred
  - Example: Account had moved to another OU
  - Purpose: Compliance/Governance



# Identity Center
- SSO for active directory (cloud, etc), using okta, etc
- log into multiple accounts using a single authn
- permissions to customize access are called `permission sets`

# Directory Services
- Note: Windows Only
- Three types
  - Windows: Join an AWS one with on--prem and establish a trust between them (supports MFA)
  - Connector: Proxy to an AD on-prem
  - Simple: Just create one on AWS
