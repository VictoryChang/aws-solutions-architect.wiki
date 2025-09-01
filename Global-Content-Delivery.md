# Global Accelerator
- you > public internet, edge -> aws netword > service
- only supports TCP/UDP
- no cache
- hide everything behind two static IPs
- Health checks can be used to route to healthy

# CloudFront
- Caches static and dynamic (?name=jeff) content
- Origin S3 or anything with IPv4
- Regional endpoint
- Default TTL (24hr)- you can set
- Cache-Control
- Invalidation: takes time
- Behaviors: watch a request ... 
- *.cloudfront.net
- server name indication (different routes)
- Origin Access Identity: ie lock S3 bucket so only cloudfront can access the content
  - Optional: signed Cookie/URL to expose private content
- CDN
- Edge cache with TTL - Global
- DDoS protection
- Geo-restriction: you can allow or deny a list of countries
- Cost: different based on where you are pulling out data
- Selecting edge locations:
  - all
  - 200: remove most expensive
  - 100: only use least expensive
- Cache invalidation
- Can connect to S3, VPC, HTTP (using something called OAC)
- use case: front a S3 bucket website with no access to the web

## Lambda@Edge
- lightweight python/Node.JS
- can apply in 4 locations by hooking it into the CloudFront path
- use case: A/B testing (inject), defining what origin to send it to based on content

# ACM
- HTTP[S]
- public and private (on laptop)
- autorenewal if in ACM, otherwise you rotate it
- for CloudFront/ACM, not EC@
- regional
- for CloudFront, this must be us-east-1
- Will inform eventbridge when certs are about to expire (i.e. 30 days)
- TLS Certs for In-Flight (HTTPS)
- Has auto renewal
- Free to use public, also has private
- Applies to All ELB, CloudFront, and API Gateway
- Does not apply to EC2
- Validate with DNS (needs a CNAME) (Email other option)
- Ourside public has not automated rotation
- Daily checks:  Config, 45 Day as well
- Edge-Optimized API GW -> TLS Cert must be in the same region as CloudFront
- Regional: TLS cert myst be on the same region as the API stage

# Local Zones:
- for low latency
- ie us-west-2-lax-1a
- built closer to the customer
- 1 zone only
- highest performance
