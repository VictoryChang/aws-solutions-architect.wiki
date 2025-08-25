# VPC
- CIDRS: /28 - /16
- Internet Gateway: maps public IPv4s to Public IPv4 to send data, public IPv4 is not attached to EC2

# Subnets
- Reserved CIDRS
  - 1: network
  - 2: VPC router
  - 3: DNS
  - 4: reserved
  - last: broadcast
- Route Tables: route to the most specific rule
- NACL: allow/deny using the first matching rule number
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

## Route Policies
  - Simple: www A IP(s), returns all of them
  - Health Check: global checkers
    - endpoint / cw alarams/ calculated 