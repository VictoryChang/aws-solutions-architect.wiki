# ELB
- regional
- /27 recommended, 8 IPs/subnet needed
- Cross zone LB (accross AZ's) is default now
- Internet facing, private
- Listeners: rules to route paths

# Gateway Load Balancer
- Run and scal 3rd party security products
- GENEVE 6081 Port
- point user to GWLB
- L3
- You get to send traffic to another EC2 first (i.e. Extra firewall)

## ALB vs NLB

### ALB
- Original caller: X-Forwarded-* headers
- Supported Protocols: HTTP/S, gRPC
- Read Req
- L7 Health Checks
- Rules where to direct traffic
- SSL Offload: HTTPS terminates at ALB, HTTP to target like EC
- Has optional access logs


### NLB
- TCP/TLS/UDP/TCP_UDP
- Anything not HTTP/S
- Really fast
- Low level health checks
- Gives static IP
- unbroken E2E encryption
- TCP/UDP
- One IP per AZ
- Health Check: TCP/HTTP/HTTPS
- Just routes Ip/PORT
- Extreme performance

# ASG
- min, desired, max
- subnet groups
- launch template/configuration (not editable)
- types of scaling:
  - dynamic: simple (+N, enforces cooldown),
  - dynamic: step-scaled (-2, -1, 0, 1, 2), can specify a warm up time after it completes to give it time to doo addt processing before use
  - target (40% CPU)
  - scheduled: if you know the exact times high load occurs
  - predictive: best for same size instances
- cooldown
- self-healing 1:1:1
- can use LB health checks
- user more smaller instances
- queues: ApproximateNumberOfMessagesVisible, CPUUtilization (standard), ApproximateAgeOfOldestMessage (to meet time-sensitive tasks)
- you can temporarily pause scaling
- cross zone: Distribute traffic (by load) evenly across AZs (free for ALB, cost for NLB/GW)
- Server Name Indication: Use on ALB to route traffic to different domains using different certs
- Sticky Sessions