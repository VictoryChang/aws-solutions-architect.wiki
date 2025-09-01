# CloudFormation
- if version, description must come under
- logical (template) -> physical resources
- desired state: init and signal
  - debug: /var/log/fn-init-cmd.log
- Mappings
- Conditions
- Stack Roles (of logged in user or role)
- Nested Stacks: Reuse templates
- Cross-stack Template use a real VPC by reading the output of an existing stack
- Deletion policy: Delete/Retain/Snapshot (then delete) if exists
- StackSets: deploy in many accounts/regions
- Custom: Defined by Lambda


# CloudFormation Templates
- `Instance Scheduler on AWS`: automate the stop/start of EC2, ASG, and RDS services - ie Business Hours only

# Proton
- for containers and serverless: lambda, ECS, EKS, Fargate
- Cloudformation at a management level that can be extended by development teams
- consistent, automated deployments, compliance, observability

# Backups
- purpose: manage/automate backups for many AWS services to S3
- create a backup plan (config), can backup across regions and accounts
- manual/automated
- select resources with tags or physical items (i.e. tables in dynamodb)
- vault lock: WORM on backup (including root)

# EMR
- for processing large amounts of data using Apache tools (in a cluster)