# EC2
- **Golden AMI & Bootstrap**
- Ephemeral (temp): Instance store (more IOPS/throughput than EBS)
- Persistent: like EBS
- Block Size * IOPS = Throughput (if supported end-to-end)
- Restart: same host, Start/Stop: new host/dynamic IP
- Storage Types:
  - Block: mount/boot (address blocks)
  - File: mount
  - Object: neither
- Choosing storage
  - EBS: persistent, resilient, isolated from EC2
  - Instance Store: high performance
- Choosing a storage class
  - Cheap: st1/sc1
  - throughput/stream: st1
  - boot: not st1/sc1
  - gp2/3 max: 16K IOPS
  - io1/2: max 64K IOPS (256K)
  - Raid0 + EBS: 260K IOPS
  - Instance Store: > 260K IOPS
- ENI: MAC, IPs, BGS, Security Groups
  - EC2s can have another ENI
  - * secondary AMIs are for moveable licenses
  - * different SGS? can use different ENI
  - * public DNS: private IP in VPC, public elsewhere
- AMI
  - Regional
  - Bake golden AMIs
  - Not editable
  - Can share with others
  - Can just copy it to another region
- Instance Checks
  - checks system/instance
  - fail? set alarm, notifications, recover
- Termination protection
- Instance metadata: 169.254.169.254/latest/meta-data
- User Data: for automation (best practice: bake and boostrap)
  - debug logs: /var/log/cloud-init-output.log
- Instance profile: wraps a role
  - meta-data/iam/security-credentials/role-name
  - auto-rotated, so the crdentials are always valid
- Dedicated: you pay for whole host, no instance charges
  - One size: # socket, # cores
  - Nitro: you can mix sizes
  - No some AMIs, no RDS, no placement groups
  - Can share with Organization using "Resource Access Manager"
- Enhanced Networking:
  - Host knows multiple ENIs are talking to it
  - Up I/O, lower host CPU, Up bandwidth, Up packets/sec, Lower latency
- Session stickiness
- Launch Config (v1): ASG only, Launch Template(v2): versions, placement groups, ASG and directly
  - both not modifiable
- Metrics:
  - Default: CPU, Disk Read/Write, Network In/Out
  - Agent: Memory, Disk Swap, Disk Space, Page File, Log Collection 
- Capacity Reservations: reserved compute capacity in an AZ to ensure that it is available for a critical workload/migration
- Limits: On-Demand vCPU/region (submit request)
- Can set EBS don't delete on the root volume itself (directly on EBS)
- Hibernation can only be turned on during creation
  - < 60 days, RAM < 150GB
- Pay for Hibernating time and Reserved Instances (even when terminated)
- Sizes: general, compute, memory, storage
- Important Ports: 21 (ftp), 22 (ssh, sftp), 80, 443, and 3389 (rdp, for windows ssh)

- Fleets: combination of spot and on-demand
- Use SSL/TLS Certs on ALB (in-transit) using ACM
- Connection Draining: Time for EC2 before it actually terminates (1 to 3600 secs), give enough time your instance needs

- Spot Block: Save for 1-6 Hours
- You can request this for one time, or persistent (terminate will auto bring back)
- To terminate: state must be in open, active, or disabled -> close request -> terminate instance
- dedicated host: you get a physical server
- Placement Groups
  - cluster: same server
  - spread different server, diff az
  - partition: different rack?
- capacity reservation: taxi at your door (you pay)

## Enhanced Networking
- Elastic Network Adapter
  -  Higher bandwidth, higher packets per second, lower latency
  - default for newer instances
- Elastic File Adapter
  - ENA for High Performance Compute

# ECS
- container def -> task def (task role) -> service def
- Types: EC2 or Fargate
  - EC2: you manage
  - Fargate: serverless, an ENI is placed in your VPC
- Task Definition: define
- ALB/NLB
- Use EFS for multi-az persistence
- service: long-running
- task: short-running

# EC2 vs ECS (EC2) vs Fargate
- containers > ECS
- large and cost-aware: EC2 spot
- fully managed: Fargate
- small/burst/batch/periodic: Fargate

# ECR
- Basic/inspector scanning


# EKS
- EC2/Fargate
- Cloud Agnostic
- ASG -> Nodes -> Pods
- can use add-ons like adding/configuring an ALB

