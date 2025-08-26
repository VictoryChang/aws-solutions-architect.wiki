# Transit Gateway
- connects VPC, Site-to-Site VPN, Direct Connect
- full mesh
- peering works with other transit gateways

# Site-to-Site VPN
- Connect AWS to On-prem
- HA if you design it
- Less than 1 Hour
- Connects a Virtual Private Gateway with a Customer Gateway
- 2 tunnels is 1.25GB/s max
- Goes across public internet
- backup for (or used with) direct connect

# Direct Connect
- physical connection
- Business -> AWS DX -> 3rd DX -> AWS
- Takes weeks to months
- No internet
- DX is not owned by AWS, they just have equipment there

