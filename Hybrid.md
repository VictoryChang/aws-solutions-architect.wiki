# Transit Gateway
- connects VPC, Site-to-Site VPN, Direct Connect
- full mesh
- peering works with other transit gateways

# Site-to-Site VPN
- Connect AWS to On-prem
- HA only if you configure it (need multiple VGW and CGW)
- Less than 1 Hour, all software
- Connects a Virtual Private Gateway with a Customer Gateway
- VPN: 2 tunnels is 1.25GB/s max
- Goes across public internet (hops!)
- backup for (or used with) direct connect
- Types:
  - Static: add static routes for aws and on-prem communicate
  - Dynamic: (requires BGP), let BGP handle this for you
- Route Propagation: if enabled, will modify the route tables for you 

# Direct Connect
- physical connection to connect to most AWS public (public VIF) and private services (private VIF)
- Business -> AWS DX -> 3rd DX -> AWS
- Takes weeks to months
- No internet
- DX is not owned by AWS, they just have equipment there
- Uses BGP

# Directory
- aws managed
- Deploy multi-AZ to get HA
- Workspaces needs this
- Note: Windows Only
- Three types
  - Windows: Join an AWS one with on--prem and establish a trust between them (supports MFA)
  - Connector: Proxy to an AD on-prem
  - Simple: Just create one on AWS

# Data Sync
- move data into OR out of AWS (keeps metadata)
- Has incremental/scheduling
- needs agent on prem (NFS/SMB)
- data validation
- scalable, compression, encryption
- AWS S3, EFS, FSx
- Can schedule and run incremental

# Storage Gateway - Volume
- iSCSI (raw block)
- storage mode is on prem
- cache mode: extend datacenter because storage is on AWS, cache is on prem

# Storage Gateway - File
- link on prem to S3
- NSF/SMB
- local cache on prem

# Storage Gateway - Tape
- Sequential
- iSCSI
- local cache
- library -> S3, shelf -> Glacier
- historical backups

# Transfer Family
- to and from S3/EFS
- FTPS, FTP, SFTP (SSH)
- login: Directory, managed, custom (lambda, api gw)
- public: sftp
- vpc/internet: sftp/ftps, dx/vpn
- vpc internal: sftp, ftp, ftps, cx,vpn

# Application Discovery
- get information about you on-prem resources (agent and no agent)
- utilization and resource map

# Application Migration
- lift and shift
- continuously replicates to AWS services
- can do a cutover to production

# VMWare
- used to extend your VMWare cloud solution with AWS or migrate it to AWS entirely
- good for disaster recovery


# Connecting On-Premise to AWS
| Feature / Aspect     | Site-to-Site VPN                                                                 | Direct Connect                                                                 |
|----------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| Purpose              | Software-based                                                                   | Physical connection                                                             |
| HA                   | Create at least 2 VGW + CGW connections                                          | Create a second direct connect or install a VPN as a backup                     |
| Setup Time           | Less than 1 hour (software)                 | Takes weeks to months                                                           |
| Connection Method    | Connects a Virtual Private Gateway with a Customer Gateway                       | Business > 3rd Party DX > AWS DX > AWS                                             |
| Bandwidth            | VPN: 2 tunnels is 1.25GB/s max                                                   |   1 GiB/10GiB/100GiB                                                                             |
| Network Path         | Public Internet                                           | No internet                                                                     |
| Types                | Static: add static routes<br>Dynamic: (requires BGP), let BGP handle this for you |                                                                                |
| Route Propagation    | If enabled, will modify the route tables for you                                 | Uses BGP                                                                        |
| Ownership            |                                                                                  | AWS just has equipment at DX 