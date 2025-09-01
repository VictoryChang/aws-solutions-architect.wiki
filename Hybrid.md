# Transit Gateway
- connects VPC, Site-to-Site VPN, Direct Connect
- full mesh
- peering works with other transit gateways

# Directory Services
- aws managed Windows Directory Service
- Deploy multi-AZ to get HA
- Workspaces needs this
- Three types
  - Windows: Join an AWS one with on--prem and establish a trust between them (supports MFA)
  - Connector: Proxy to an AD on-prem
  - Simple: Just create one on AWS

# Data Sync
- Move data: on-prem ↔ AWS, AWS ↔ on-prem,  or AWS ↔ AWS
- Retains metadata
- Has incremental/scheduling
- needs agent on prem (NFS/SMB)
- data validation
- scalable, compression, encryption
- AWS S3, EFS, FSx

# Storage Gateway
- Extending your on-prem storage with AWS

| Gateway Type | Key Features / Notes                                                                 |
|--------------|-------------------------------------------------------------------------------------|
| Volume       | - iSCSI (raw block) <br> - Storage mode is on-prem <br> - Cache mode: extend datacenter because storage is on AWS, cache is on-prem <br> - EBS |
| File         | - Link on-prem to S3 <br> - NFS/SMB <br> - Local cache on-prem                       |
| Tape         | - Sequential <br> - iSCSI <br> - Local cache <br> - Library -> S3, Shelf -> Glacier <br> - Historical backups |



**Transfer Family**: Users (AD, Managed, Custom-APIGW/Lambda) > FTPS, FTP, SFTP > S3/EFS

**Application Discovery**: Get utilization and resource map about you on-prem resources (agent and no agent)

**Application Migration**: lift and shift, continuously replicates to AWS services, can do a cutover to production

**VMWare**: used to extend your VMWare cloud solution with AWS or migrate it to AWS entirely; good for disaster recovery


# Site-to-Site VPN / Direct Connect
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
| Ownership            |                                                                                  | AWS just has equipment at DX |



- Snowball
  - You get a physical device that is storage (have AWS move data for you) or compute optimized (run computations in remote locations
  - Use case: Snowball -> S3 (standard) -> (lifecycle policies) -> S3 Glacier. You cannot go from Snowball to Glacier directly