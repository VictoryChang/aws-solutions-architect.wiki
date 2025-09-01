# VPC
- CIDRS: /28 - /16
- Internet Gateway: maps public IPv4s to Public IPv4 to send data, public IPv4 is not attached to EC2
- Egress-only IG: IPv6 is always public, allow outbound request to internet only
- VPC Peering
  - no overlapping IPs
  - 1:1 only, not transitive (x A > C)
  - cross-region uses AWS network
- Flow logs: metadata (packet data only, no data)
  - monitor ENIs in a VPC, Subnet, or one ENI
  - not real time
  - target: S3, CloudWatch Logs
  - ICMP=1, TCP=6, UDP=17
  - NACL = 2 records (outbound and inbound)
  - SG = 1 record (outbound)
- VPC Endpoint - Gateway
  - S3/DynamoDB private access
  - modifies Route Table
  - HA in a region
  - no public access to internet
- VPC Endpoint - Interface
  - S3 support, no DynamoDB
  - Not HA (ENI)
  - Add per AZ
  - Add Security Group
  - TCP/IPv4
  - Uses PrivateLink
  - You get a DNS
- Network Firewall: VPC level security
- Egress Internet Gateway: NAT Gateway for IPv6 that can only go out
- Traffic Mirroring
  - Capture traffic from a source ENI (ie EC2) and sends it to another ENI or NLB
  - use case: content verification, threat evaluation, and troubleshooting

# Subnets
- Reserved CIDRS
  - 1: network
  - 2: VPC router
  - 3: DNS
  - 4: reserved
  - last: broadcast
- Route Tables: route to the most specific rule
- NACL: allow/deny using the lowest rule number first
- NAT: hide CIDR behind one IP, create one per AZ for high availability



# Route53
- Name servers (NS): point to next DNS server
- A/AAAA: `www.google.com` -> IPv4/IPv6
- MX: Email to DNS
- TXT: Prove you own the domain
- TTL at the local DNS
- CNAME: www.cat.io => cat.io
  - cannot do cat.io to something
- ALIAS:
  - naked APEX and domain to service
- types: public (public & vpc), private (vpc only), split possible
- Health check for public endpoints
- 15 global health checkers
- standard, paren/child health checks
- For private ones, create an alram and failover using this
- Geo proximity: route by the closest region + take into consideration a bias


## Route Policies
  - Simple: www A IP(s), returns all of them
  - Health Check: global checkers
    - endpoint / cw alarams/ calculated 