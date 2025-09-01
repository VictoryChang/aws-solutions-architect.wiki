# CloudWatch
- Metrics, Logs, Alarms
- Collect more with unified agent
  - Download agent, run wizard (parameter store), view metrics
- Targets: S3, Kinesis, Lambda, OpenSearch
- Log Insights: query and visualizations)
- You can aggregate logs from multiple accounts and regions
- Can create a metric alaram based on the content of the alarm
- Live tail
- CloudWatch Agent
  - for AWS and on-prem
  - Logs agent (old)/ Unified agent
  - CPU, Disk, RAM, Netstat, Processes, Swap (disk space)
- Alarms
  - EC2 State: can stop, terminate, reboot
  - Autoscaling
  - SNS
  - Composite: combine alarams (AND, OR)
  - Can aggregate logs?
  - Use cli set-alarm-state to trigger an alarm
- CloudWatch Insights
  - container: get from ECS, EKS, Fargate, and self-hosted K8s on EC2
  - lambda: as a lambda layer
  - contibutors: top-N sources (i.e. IP addresses)
  - application: find potential issues (i.e. with help from SageMaker)

# CloudTrail
- All region (default) or one region
- management (default), data (not), insights (unusual management writes)
- stored for 90 days [alt: S3 -> Athena]