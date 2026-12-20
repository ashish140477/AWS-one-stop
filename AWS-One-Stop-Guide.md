# AWS One-Stop Guide for Senior Engineers

> Plain-language concepts · real-world examples · hands-on practicals · interview questions pitched at the 10+ years level
> Last reviewed: December 2026. Service limits and quotas change often, so confirm numbers in the AWS docs before quoting them in a design review.

---

## How to use this guide

Every topic follows the same shape:

| Block | What you get |
|---|---|
| **In plain words** | What it is, with an everyday analogy |
| **Real-world example** | Where you would actually use it |
| **Key concepts** | The things you must know cold |
| 🧪 **Practical** | CLI / Terraform / YAML you can run |
| ⚠️ **Gotchas** | What bites you in production |
| 🎯 **Interview questions** | Questions asked in real senior interviews, with model answers |

**A note on senior interviews.** With 11 years of experience, nobody will ask "What is SQS?". They ask *"Why SQS and not Kinesis?"*, *"What broke and how did you fix it?"*, *"Design this for 10x traffic."* The answers below are written in that style: trade-offs first, then numbers, then a war story angle.

Topics marked ➕ were added because they come up in almost every senior AWS/DevOps interview.

---

## Table of Contents

- [Part 0 — The 60-second mental model](#part-0--the-60-second-mental-model)
- [Part 1 — Edge & CDN](#part-1--edge--cdn)
  - [1.1 CloudFront](#11-cloudfront)
  - [1.2 Route 53](#12-route-53)
  - [1.3 Global Accelerator](#13-global-accelerator)
  - [1.4 Edge services compared](#14-edge-services-compared)
- [Part 2 ➕ — Load Balancing & API Gateway](#part-2---load-balancing--api-gateway)
- [Part 3 — Async Messaging](#part-3--async-messaging)
  - [3.1 SQS](#31-sqs) · [3.2 SNS](#32-sns) · [3.3 EventBridge](#33-eventbridge) · [3.4 Kinesis](#34-kinesis) · [3.5 MSK](#35-msk-managed-kafka) · [3.6 Choosing](#36-choosing-the-right-messaging-service)
- [Part 4 — Compute](#part-4--compute)
  - [4.1 EC2](#41-ec2) · [4.2 ECS & EKS](#42-containers-ecs--eks) · [4.3 Lambda](#43-lambda-serverless) · [4.4 Choosing](#44-choosing-compute)
- [Part 5 — Databases](#part-5--databases)
  - [5.1 RDS](#51-rds) · [5.2 Aurora](#52-aurora) · [5.3 DynamoDB](#53-dynamodb) · [5.4 ElastiCache](#54-elasticache) · [5.5 Redshift](#55-redshift) · [5.6 Choosing](#56-choosing-a-database)
- [Part 6 — Network Security](#part-6--network-security)
  - [6.1 VPC](#61-vpc) · [6.2 Security Groups & NACLs](#62-security-groups--nacls) · [6.3 ➕ VPC Connectivity](#63--vpc-connectivity-endpoints-peering-transit-gateway-privatelink) · [6.4 WAF](#64-waf) · [6.5 Shield](#65-shield) · [6.6 Network Firewall](#66-network-firewall)
- [Part 7 ➕ — IAM Foundations & Policy Evaluation](#part-7---iam-foundations--policy-evaluation)
- [Part 8 — AWS Organizations: SCP, RCP, Permission Boundary, Trust, Permission Sets](#part-8--aws-organizations)
- [Part 9 — AWS Control Tower](#part-9--aws-control-tower)
- [Part 10 — OIDC & SAML with AWS](#part-10--oidc--saml-with-aws)
- [Part 11 ➕ — KMS, Secrets, Observability & Disaster Recovery](#part-11---kms-secrets-observability--disaster-recovery)
- [Part 12 — Capstone: Production-ready platform on EKS](#part-12--capstone-production-ready-platform-on-eks)
- [Part 13 — Scenario-based system design questions](#part-13--scenario-based-system-design-questions)
- [Appendix A — Numbers worth remembering](#appendix-a--numbers-worth-remembering)
- [Appendix B — 30-day revision plan](#appendix-b--30-day-revision-plan)

---

## Part 0 — The 60-second mental model

Before diving in, picture one request travelling through a typical production stack. Almost every topic in this guide sits somewhere on this path.

```
                ┌───────────── EDGE (global) ─────────────┐
 User ──► Route 53 (DNS) ──► CloudFront + WAF + Shield ──┐
                └─────────────────────────────────────────┘ │
                                                            ▼
   ┌──────────────────────── REGION (e.g. ap-south-1) ─────────────────────────┐
   │  VPC                                                                       │
   │   Public subnets:   ALB / NLB, NAT Gateway                                 │
   │   Private subnets:  EKS pods / ECS tasks / EC2 / Lambda (in VPC)           │
   │   Data subnets:     Aurora, RDS, ElastiCache, (DynamoDB via endpoint)      │
   │                                                                            │
   │   Async:     SQS · SNS · EventBridge · Kinesis · MSK                       │
   │   Analytics: Kinesis/Firehose ──► S3 ──► Redshift / Athena                 │
   │   Security:  Security Groups · NACLs · Network Firewall · KMS · IAM        │
   └────────────────────────────────────────────────────────────────────────────┘
   Governance over all accounts: Organizations (SCP/RCP) · Control Tower · Identity Center (SSO via SAML/OIDC)
```

Keep this picture in mind: **DNS finds you → the edge protects and speeds you up → the network isolates you → compute runs you → data stores remember you → messaging decouples you → governance keeps everyone honest.**

---

# Part 1 — Edge & CDN

## 1.1 CloudFront

### In plain words
CloudFront is AWS's **Content Delivery Network (CDN)**: hundreds of edge locations around the world that keep copies of your content close to users.

**Analogy:** A biscuit company with one factory in Mumbai. Shipping every packet from Mumbai to a shop in Delhi is slow. So they open small warehouses in every big city and stock the popular items there. CloudFront edge locations are those warehouses; your S3 bucket or ALB is the factory (the **origin**).

### Real-world examples
- **E-commerce sale day:** product images, CSS and JS are served from the edge. The origin barely notices the traffic spike.
- **OTT streaming:** video segments (HLS/DASH) are cached at the edge, so millions of viewers don't hit the origin.
- **Dynamic APIs:** even uncacheable API calls get faster, because TLS is terminated near the user and CloudFront keeps warm, reused connections to your origin over the AWS backbone.

### Key concepts

| Concept | What it means |
|---|---|
| **Distribution** | Your CloudFront "site" with a domain like `d111.cloudfront.net` |
| **Origin** | Where the real content lives: S3, ALB, API Gateway, MediaPackage, any HTTP server |
| **Behavior** | Path pattern → origin + cache rules. E.g. `/api/*` → ALB (no caching), `/static/*` → S3 (cache 1 year) |
| **Cache key** | What makes two requests "the same object". Controlled by a **cache policy** (which headers/cookies/query strings are part of the key) |
| **Origin request policy** | Extra headers/cookies/query strings sent to the origin *without* being in the cache key |
| **Response headers policy** | Adds CORS and security headers (HSTS, CSP, X-Frame-Options) at the edge |
| **TTL** | Min/default/max time to cache. Origin `Cache-Control` is honoured within these bounds |
| **OAC (Origin Access Control)** | Locks an S3 bucket so only your distribution can read it. Replaces the legacy OAI and supports SSE-KMS |
| **VPC origins** | Lets CloudFront reach an ALB/NLB/EC2 in **private subnets**, so the origin is never exposed to the internet |
| **Origin groups** | Primary + secondary origin for failover (GET/HEAD/OPTIONS only) |
| **Origin Shield** | An extra regional cache layer in front of the origin that collapses requests from many edges |
| **Signed URLs / signed cookies** | Private content. Signed URL = one file; signed cookies = many files (e.g. a whole course) |
| **CloudFront Functions** | Tiny JavaScript at the edge, viewer request/response only, sub-millisecond, very cheap. URL rewrites, redirects, header changes, token checks |
| **Lambda@Edge** | Node.js/Python, all four events (viewer + origin request/response), can make network calls, longer timeouts. Deployed from us-east-1 |
| **Continuous deployment** | A staging distribution that receives a % of traffic (or requests with a header) for safe config changes |

> TLS certificates for CloudFront must be created in **ACM in us-east-1**, regardless of where your origin lives.

### 🧪 Practical 1 — Private S3 website behind CloudFront with OAC (Terraform)

```hcl
resource "aws_s3_bucket" "site" {
  bucket = "acme-frontend-prod"
}

resource "aws_s3_bucket_public_access_block" "site" {
  bucket                  = aws_s3_bucket.site.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_cloudfront_origin_access_control" "oac" {
  name                              = "acme-frontend-oac"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}

data "aws_cloudfront_cache_policy" "optimized" {
  name = "Managed-CachingOptimized"
}

data "aws_cloudfront_response_headers_policy" "security" {
  name = "Managed-SecurityHeadersPolicy"
}

resource "aws_cloudfront_distribution" "site" {
  enabled             = true
  default_root_object = "index.html"
  aliases             = ["www.acme.com"]
  price_class         = "PriceClass_200"

  origin {
    domain_name              = aws_s3_bucket.site.bucket_regional_domain_name
    origin_id                = "s3-site"
    origin_access_control_id = aws_cloudfront_origin_access_control.oac.id
  }

  default_cache_behavior {
    target_origin_id           = "s3-site"
    viewer_protocol_policy     = "redirect-to-https"
    allowed_methods            = ["GET", "HEAD"]
    cached_methods             = ["GET", "HEAD"]
    cache_policy_id            = data.aws_cloudfront_cache_policy.optimized.id
    response_headers_policy_id = data.aws_cloudfront_response_headers_policy.security.id
    compress                   = true
  }

  # SPA routing: send unknown paths to index.html
  custom_error_response {
    error_code         = 403
    response_code      = 200
    response_page_path = "/index.html"
  }

  restrictions {
    geo_restriction { restriction_type = "none" }
  }

  viewer_certificate {
    acm_certificate_arn      = var.acm_cert_arn_us_east_1
    ssl_support_method       = "sni-only"
    minimum_protocol_version = "TLSv1.2_2021"
  }
}

# Only this distribution may read the bucket
resource "aws_s3_bucket_policy" "site" {
  bucket = aws_s3_bucket.site.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "cloudfront.amazonaws.com" }
      Action    = "s3:GetObject"
      Resource  = "${aws_s3_bucket.site.arn}/*"
      Condition = {
        StringEquals = { "AWS:SourceArn" = aws_cloudfront_distribution.site.arn }
      }
    }]
  })
}
```

### 🧪 Practical 2 — CloudFront Function: redirect old URLs and enforce lowercase

```javascript
function handler(event) {
  var req = event.request;
  if (req.uri.startsWith('/old-shop/')) {
    return {
      statusCode: 301,
      statusDescription: 'Moved Permanently',
      headers: { location: { value: req.uri.replace('/old-shop/', '/shop/') } }
    };
  }
  req.uri = req.uri.toLowerCase();
  return req;
}
```

### 🧪 Practical 3 — Everyday commands

```bash
# Is it served from cache?  Look for "x-cache: Hit from cloudfront"
curl -sI https://www.acme.com/static/app.js | grep -i -E 'x-cache|age|cache-control'

# Invalidate (prefer versioned filenames like app.3f9a1c.js instead)
aws cloudfront create-invalidation --distribution-id E123ABC --paths "/index.html"

# Get the CloudFront managed prefix list (use in ALB security group so only CloudFront can reach the ALB)
aws ec2 describe-managed-prefix-lists \
  --filters Name=prefix-list-name,Values=com.amazonaws.global.cloudfront.origin-facing
```

### ⚠️ Gotchas
- **Forwarding all headers or cookies destroys the cache hit ratio.** Every unique value creates a new cache entry.
- OAC works with the **S3 REST endpoint**, not the S3 *website* endpoint.
- The SPA `403 → /index.html` trick also hides real errors from an `/api/*` behaviour on the same distribution. Scope it with a CloudFront Function instead if you mix static and API.
- `Cache-Control: private` or `no-store` from the origin silently disables caching.
- Marketing parameters (`utm_source`, `fbclid`) in the cache key fragment the cache. Exclude them.

### 🎯 Interview questions

**Q1. After a release, the CloudFront cache hit ratio dropped from 92% to 40%. How do you debug it?**
Start with what changed in the cache key: a new header, cookie or query string added to the cache policy, or an origin that now returns `Vary: *`, `Set-Cookie` or `Cache-Control: no-cache`. Check the CloudFront cache statistics and standard logs (`x-edge-result-type` = Hit/Miss/RefreshHit). Look for random query strings (tracking params, cache-busters on every request). Fix by trimming the cache key, normalising query strings with a CloudFront Function, and enabling Origin Shield to collapse misses.

**Q2. CloudFront Functions vs Lambda@Edge — how do you choose?**
CloudFront Functions for lightweight, high-volume viewer-side logic: redirects, header rewrites, URL normalisation, simple token checks (with CloudFront KeyValueStore for lookup data). Lambda@Edge when you need origin-side events, network calls, request body access, or heavier logic like dynamic origin selection or image transformation. Functions are much cheaper and faster; Lambda@Edge is more capable.

**Q3. How do you stop users bypassing CloudFront and hitting the ALB directly?**
Three layers: (1) ALB security group allows only the CloudFront origin-facing managed prefix list; (2) CloudFront adds a secret custom header and an ALB listener rule or WAF rule rejects requests without it (rotate the secret); (3) better still, use **VPC origins** so the ALB is internal and unreachable from the internet.

**Q4. How would you serve paid video courses to logged-in users only?**
Signed cookies with a trusted key group (one cookie set covers all segments of a course), short expiry, and the bucket locked with OAC. For token-based apps, validate a JWT at the edge with a CloudFront Function. Add WAF rate limiting to stop link sharing at scale.

**Q5. Does CloudFront help an API that can't be cached at all?**
Yes. Use `CachingDisabled` plus an origin request policy that forwards what the API needs. Users get faster TLS handshakes at a nearby edge, connection reuse to the origin, AWS backbone routing, and WAF + Shield protection at the edge.

**Q6. How do you roll out a risky CloudFront config change safely?**
CloudFront continuous deployment: create a staging distribution, send 5% of traffic (or only requests with a test header) to it, watch error rates, then promote. Alternatively, test on a separate distribution with a test hostname.

**Q7. What are the limits of origin failover?**
It works only for GET, HEAD and OPTIONS, and triggers on configured status codes or connection failures/timeouts. Writes (POST/PUT) need application-level or DNS-level failover.

---

## 1.2 Route 53

### In plain words
Route 53 is AWS's **DNS service**. It turns `shop.acme.com` into an IP address, and it can be smart about *which* IP it returns: the nearest region, the healthy one, or a percentage split.

**Analogy:** A telephone operator who not only looks up a number but says "the Delhi branch is closed today, let me connect you to Mumbai."

### Real-world examples
- **Blue/green release:** send 10% of users to the new stack via weighted records, then 50%, then 100%.
- **Active-passive DR:** primary in Mumbai, standby in Singapore; failover records switch automatically when the health check fails.
- **Hybrid DNS:** on-prem servers resolve `db.internal.acme` hosted in a private hosted zone through Route 53 Resolver endpoints.

### Key concepts

**Record types to know:** A, AAAA, CNAME, ALIAS, MX, TXT, NS, SOA, CAA, SRV.

**Alias vs CNAME:**

| | Alias | CNAME |
|---|---|---|
| Works at zone apex (`acme.com`) | ✅ Yes | ❌ No |
| Targets | AWS resources (ALB, CloudFront, S3 website, API GW, another record) | Any hostname |
| Query cost | Free for AWS targets | Charged |
| Health-aware | `evaluate_target_health` | No |

**Routing policies:**

| Policy | Use it for |
|---|---|
| Simple | One record, no logic |
| Weighted | Canary / blue-green (e.g. 90/10) |
| Latency | Send users to the region with lowest latency |
| Failover | Active-passive DR |
| Geolocation | Based on user's country/continent (compliance, language) |
| Geoproximity | Based on distance with a "bias" to shift traffic (Traffic Flow) |
| Multivalue answer | Up to 8 healthy IPs returned, simple client-side load spreading |
| IP-based | Route by the client's source CIDR (e.g. a specific ISP) |

**Other essentials:**
- **Health checks:** endpoint (HTTP/HTTPS/TCP), calculated (combine others), or CloudWatch-alarm based (for private resources, since health checkers live on the internet).
- **Private hosted zones:** DNS visible only inside associated VPCs.
- **Resolver endpoints:** *Inbound* (on-prem → AWS DNS) and *Outbound* with forwarding rules (AWS → on-prem DNS).
- **DNSSEC signing**, **Resolver DNS Firewall** (block malicious domains from VPCs), **Route 53 ARC** (Application Recovery Controller: readiness checks and routing controls for controlled regional failover).

### 🧪 Practical 1 — Weighted canary between two ALBs

```hcl
resource "aws_route53_record" "api_blue" {
  zone_id        = var.zone_id
  name           = "api.acme.com"
  type           = "A"
  set_identifier = "blue"
  weighted_routing_policy { weight = 90 }
  alias {
    name                   = aws_lb.blue.dns_name
    zone_id                = aws_lb.blue.zone_id
    evaluate_target_health = true
  }
}

resource "aws_route53_record" "api_green" {
  zone_id        = var.zone_id
  name           = "api.acme.com"
  type           = "A"
  set_identifier = "green"
  weighted_routing_policy { weight = 10 }
  alias {
    name                   = aws_lb.green.dns_name
    zone_id                = aws_lb.green.zone_id
    evaluate_target_health = true
  }
}
```

### 🧪 Practical 2 — Active-passive failover with a health check

```hcl
resource "aws_route53_health_check" "primary" {
  fqdn              = aws_lb.mumbai.dns_name
  port              = 443
  type              = "HTTPS"
  resource_path     = "/healthz"
  failure_threshold = 3
  request_interval  = 10
}

resource "aws_route53_record" "primary" {
  zone_id         = var.zone_id
  name            = "app.acme.com"
  type            = "A"
  set_identifier  = "primary-mumbai"
  health_check_id = aws_route53_health_check.primary.id
  failover_routing_policy { type = "PRIMARY" }
  alias {
    name                   = aws_lb.mumbai.dns_name
    zone_id                = aws_lb.mumbai.zone_id
    evaluate_target_health = true
  }
}

resource "aws_route53_record" "secondary" {
  zone_id        = var.zone_id
  name           = "app.acme.com"
  type           = "A"
  set_identifier = "secondary-singapore"
  failover_routing_policy { type = "SECONDARY" }
  alias {
    name                   = aws_lb.singapore.dns_name
    zone_id                = aws_lb.singapore.zone_id
    evaluate_target_health = true
  }
}
```

### 🧪 Practical 3 — Debugging DNS

```bash
dig +short app.acme.com
dig app.acme.com @8.8.8.8 +noall +answer      # see TTL counting down
dig NS acme.com +short                         # which name servers are authoritative?
aws route53 test-dns-answer --hosted-zone-id Z123 --record-name app.acme.com --record-type A
```

### ⚠️ Gotchas
- **DNS failover is not instant.** Health check detection (~30s) + record TTL + resolvers and clients that cache longer than the TTL (JVMs historically cached forever; set `networkaddress.cache.ttl`).
- A private hosted zone with the same name as a public one "shadows" it inside the VPC. Missing records there cause NXDOMAIN internally.
- Health checkers can't reach private IPs. Use CloudWatch-alarm-based health checks.
- Don't rely on Route 53 **control plane** APIs (changing records) during a regional outage. Pre-build failover that runs on the **data plane** (health checks, ARC routing controls).

### 🎯 Interview questions

**Q1. How do you migrate DNS for a live domain from GoDaddy to Route 53 with zero downtime?**
Create the public hosted zone, replicate every record (export the zone file), lower the TTL on the old provider's NS and key records to 300s a day or two ahead, verify answers with `dig @<route53-ns>`, then change the NS records at the registrar. Keep the old zone alive until the old NS TTL (often 48h) expires. Transfer domain registration later, separately.

**Q2. Latency vs geolocation vs geoproximity routing?**
Latency picks the region with the best measured network latency — performance. Geolocation picks by user's location — compliance, licensing, language ("EU users must hit EU"). Geoproximity is distance-based with a bias you can tune to shift traffic between regions gradually.

**Q3. Why might failover take 5 minutes when your TTL is 60 seconds?**
Health check interval × failure threshold, plus resolver caching, plus clients ignoring TTL (JVM DNS cache, connection pooling that keeps old connections alive). Long-lived keep-alive connections to the old ALB never re-resolve DNS. Fix: short TTLs, connection max-age, and Global Accelerator if you need sub-minute failover without DNS.

**Q4. On-prem apps must resolve names in an AWS private hosted zone, and EC2 must resolve on-prem `corp.local`. Design it.**
Route 53 Resolver inbound endpoint (ENIs in the VPC) that on-prem DNS forwards `aws.acme.internal` to. Outbound endpoint with a forwarding rule for `corp.local` pointing to on-prem DNS servers. Share the rules across accounts with RAM, and centralise both endpoints in a shared-services/networking VPC reachable over Transit Gateway.

**Q5. What's an alias record and why can't you use CNAME at the apex?**
The DNS RFC forbids a CNAME at the apex because the apex must hold SOA and NS records, and a CNAME can't co-exist with other records. Alias is a Route 53 extension that resolves the target internally and returns A/AAAA records, so it works at the apex, is free for AWS targets and can be health-aware.

**Q6. How would you build a controlled regional failover for a payment platform?**
Route 53 ARC: readiness checks confirm the standby region has matching capacity and quotas; routing controls (simple on/off switches backed by a highly available data plane) flip traffic. Combine with Aurora Global Database switchover and pre-scaled compute in the standby region. Practice it with game days.

---

## 1.3 Global Accelerator

### In plain words
Global Accelerator gives you **two static anycast IP addresses** that are announced from AWS edge locations worldwide. User traffic enters the AWS backbone at the nearest edge and rides it to your application in one or more regions.

**Analogy:** Instead of driving on crowded public roads all the way to the airport, you get onto a private expressway at the nearest on-ramp.

### Real-world examples
- **Multiplayer gaming / VoIP:** UDP traffic, needs low jitter and fast failover.
- **Banking partners that whitelist IPs:** two fixed IPs that never change, even if you replace load balancers or add regions.
- **Multi-region active-active API** with failover in seconds, not dependent on DNS TTL.

### Key concepts
- **Accelerator** → **Listener** (TCP/UDP + ports) → **Endpoint groups** (one per region, with a *traffic dial* 0–100%) → **Endpoints** (ALB, NLB, EC2, Elastic IP) with *weights*.
- **Health checks** and failover happen at the edge within seconds. Clients keep the same IP, so no DNS caching issue.
- **Client IP preservation** for ALB and EC2 endpoints.
- **Custom routing accelerators** map users to specific EC2 instances/ports (game sessions).
- Not a cache: it does **not** store content. It improves the network path.

### 🧪 Practical — UDP game server accelerator (the API lives in us-west-2)

```bash
ACC_ARN=$(aws globalaccelerator create-accelerator --name game-accel \
  --ip-address-type IPV4 --enabled --region us-west-2 \
  --query 'Accelerator.AcceleratorArn' --output text)

LST_ARN=$(aws globalaccelerator create-listener --accelerator-arn $ACC_ARN \
  --protocol UDP --port-ranges FromPort=7000,ToPort=7100 --region us-west-2 \
  --query 'Listener.ListenerArn' --output text)

aws globalaccelerator create-endpoint-group --listener-arn $LST_ARN \
  --endpoint-group-region ap-south-1 --traffic-dial-percentage 100 \
  --endpoint-configurations EndpointId=$NLB_ARN,Weight=128 \
  --region us-west-2

# Drain Mumbai for maintenance: set its traffic dial to 0
aws globalaccelerator update-endpoint-group --endpoint-group-arn $EG_ARN \
  --traffic-dial-percentage 0 --region us-west-2
```

### 🎯 Interview questions

**Q1. Global Accelerator vs CloudFront?**
CloudFront caches HTTP(S) content at the edge and runs edge logic. Global Accelerator doesn't cache; it accelerates any TCP/UDP traffic and gives static IPs with fast, non-DNS failover. Use CloudFront for web content and HTTP APIs; GA for gaming, IoT, VoIP, non-HTTP protocols, IP-whitelisting needs, or deterministic multi-region failover.

**Q2. Global Accelerator vs Route 53 latency routing for multi-region?**
Route 53 depends on DNS caching and client behaviour; failover can take minutes. GA keeps the same IPs and shifts traffic at the edge in seconds, and traffic rides the AWS backbone from the nearest edge. Trade-off: GA costs a fixed hourly fee plus data transfer premium.

**Q3. A partner needs to whitelist your API's IPs, but your ALB's IPs keep changing. Options?**
Global Accelerator in front of the ALB (two static anycast IPs, keeps client IP), or an NLB with Elastic IPs per AZ forwarding to the ALB (ALB-type target group). GA also adds multi-region flexibility later.

---

## 1.4 Edge services compared

| Need | Best fit |
|---|---|
| Cache static/media content globally | CloudFront |
| Protect web apps at the edge (WAF, DDoS) | CloudFront + WAF + Shield |
| Map names to endpoints, health-based DNS routing | Route 53 |
| Static IPs, TCP/UDP acceleration, second-level failover | Global Accelerator |
| Edge code for redirects/headers | CloudFront Functions |
| Edge code with network calls | Lambda@Edge |

---

# Part 2 ➕ — Load Balancing & API Gateway

### In plain words
A load balancer is the receptionist that spreads visitors across many desks. API Gateway is a front desk *with rules*: it checks IDs, enforces quotas and can talk directly to Lambda.

### Elastic Load Balancing

| | **ALB** (Layer 7) | **NLB** (Layer 4) | **GWLB** (Layer 3) |
|---|---|---|---|
| Protocols | HTTP, HTTPS, gRPC, WebSocket | TCP, UDP, TLS | IP packets (GENEVE, port 6081) |
| Routing | Host, path, header, query, method | Port-based | Sends traffic through appliances |
| Static IP | No (use GA or NLB in front) | Yes, one per AZ (Elastic IP) | — |
| Client IP | `X-Forwarded-For` header | Preserved natively | Preserved |
| Extras | OIDC/Cognito auth, WAF, Lambda targets, weighted target groups | TLS pass-through, PrivateLink, extreme scale | 3rd-party firewalls (Palo Alto, Fortinet) |
| Typical use | Web apps, microservices | Gaming, IoT, non-HTTP, PrivateLink services | Centralised inspection |

**Must-know knobs:** deregistration delay (connection draining), slow start, health check thresholds, cross-zone load balancing (on by default for ALB, off for NLB), stickiness, target types (`instance`, `ip`, `lambda`, `alb`).

### API Gateway

| | REST API | HTTP API | WebSocket API |
|---|---|---|---|
| Cost / latency | Higher | Lower (cheaper, faster) | Per message + connection minutes |
| Features | Usage plans & API keys, request validation, caching, WAF, private APIs, transformations | JWT authorizers, simpler, Lambda/HTTP proxy | Bi-directional real-time |
| Auth | IAM, Cognito, Lambda authorizer | IAM, JWT (any OIDC issuer), Lambda authorizer | IAM, Lambda authorizer |

Integration timeout defaults to **29 seconds** (can be raised for Regional/private REST APIs via a quota request). Long-running work should become async (return 202, process via SQS/Step Functions).

### 🧪 Practical — ALB that authenticates users with an OIDC provider (e.g. Entra ID) before forwarding

```hcl
resource "aws_lb_listener_rule" "app" {
  listener_arn = aws_lb_listener.https.arn
  priority     = 10

  action {
    type = "authenticate-oidc"
    authenticate_oidc {
      issuer                 = "https://login.microsoftonline.com/${var.tenant_id}/v2.0"
      authorization_endpoint = "https://login.microsoftonline.com/${var.tenant_id}/oauth2/v2.0/authorize"
      token_endpoint         = "https://login.microsoftonline.com/${var.tenant_id}/oauth2/v2.0/token"
      user_info_endpoint     = "https://graph.microsoft.com/oidc/userinfo"
      client_id              = var.client_id
      client_secret          = var.client_secret
      on_unauthenticated_request = "authenticate"
    }
  }

  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }

  condition {
    host_header { values = ["internal-tool.acme.com"] }
  }
}
```

### 🎯 Interview questions

**Q1. Users see intermittent 502s from the ALB during deployments. Why?**
Usually the target closes connections the ALB still considers alive: app keep-alive timeout shorter than the ALB idle timeout (60s default) — set app keep-alive higher than the ALB's. Or pods/instances are killed before deregistration finishes — add a `preStop` sleep, align `terminationGracePeriodSeconds` with deregistration delay, and use readiness gates (AWS LB Controller `pod-readiness-gate`). 504 means the target took too long; 503 means no healthy targets.

**Q2. When NLB over ALB?**
Non-HTTP protocols, need for static IPs, millions of connections with ultra-low latency, TLS pass-through for end-to-end encryption, or exposing a service via PrivateLink (endpoint services need NLB or GWLB).

**Q3. API Gateway vs ALB in front of Lambda or containers?**
API Gateway gives per-client throttling, usage plans, API keys, request validation, JWT authorizers and is pay-per-request (good at low/spiky volume). ALB is cheaper at sustained high volume, supports long-lived connections and has no 29s default limit. Many teams use ALB for internal microservices and API Gateway for partner-facing APIs.

**Q4. How do you do a canary release with an ALB alone?**
Weighted target groups on a listener rule (e.g. 95/5), with target group stickiness if sessions matter. Argo Rollouts or CodeDeploy can automate shifting weights based on CloudWatch metrics.

---

# Part 3 — Async Messaging

**Why async at all?** If service A calls service B synchronously and B is slow or down, A is slow or down too. Putting a message broker in between lets each side scale, fail and deploy independently.

Four shapes of messaging, and AWS has a service for each:

| Shape | Analogy | AWS service |
|---|---|---|
| **Queue** (one message → one consumer) | A token system at a bank counter | SQS |
| **Pub/Sub** (one message → many subscribers) | A WhatsApp broadcast list | SNS |
| **Event bus** (route events by content) | A post office sorting letters by PIN code | EventBridge |
| **Stream** (ordered, replayable log) | A CCTV recording you can rewind | Kinesis, MSK (Kafka) |

## 3.1 SQS

### In plain words
A fully managed **queue**. Producers drop messages in; consumers pull them out, process and delete. If a consumer crashes, the message reappears for someone else.

### Real-world example
On an e-commerce site, "Place order" writes to an `orders` queue and returns instantly. Workers pick orders up to charge the card, reserve stock and send the email. On sale day the queue grows; you add workers. Nothing is lost if a worker crashes.

### Key concepts

| Concept | Detail |
|---|---|
| **Standard queue** | Nearly unlimited throughput, *at-least-once* delivery, *best-effort* ordering |
| **FIFO queue** | Strict ordering per **message group ID**, exactly-once *processing* via deduplication (5-minute dedup window), lower but high throughput in high-throughput mode |
| **Visibility timeout** | After a consumer receives a message it's hidden for N seconds (default 30s). Not deleted in time → visible again |
| **Long polling** | `WaitTimeSeconds` up to 20s. Fewer empty responses, lower cost |
| **DLQ** | After `maxReceiveCount` failed receives, the message moves to a dead-letter queue. **Redrive** sends it back after a fix |
| **Retention** | 1 minute to 14 days (default 4 days) |
| **Message size** | Up to 1 MiB today (historically 256 KB). For bigger payloads, store in S3 and send a pointer (Extended Client library) |
| **Delay queues / message timers** | Delay delivery up to 15 minutes |

### 🧪 Practical 1 — Queue with DLQ (CLI)

```bash
DLQ_URL=$(aws sqs create-queue --queue-name orders-dlq --query QueueUrl --output text)
DLQ_ARN=$(aws sqs get-queue-attributes --queue-url $DLQ_URL \
  --attribute-names QueueArn --query 'Attributes.QueueArn' --output text)

aws sqs create-queue --queue-name orders --attributes "{
  \"VisibilityTimeout\": \"180\",
  \"ReceiveMessageWaitTimeSeconds\": \"20\",
  \"RedrivePolicy\": \"{\\\"deadLetterTargetArn\\\":\\\"$DLQ_ARN\\\",\\\"maxReceiveCount\\\":\\\"5\\\"}\"
}"

Q=$(aws sqs get-queue-url --queue-name orders --query QueueUrl --output text)
aws sqs send-message --queue-url $Q --message-body '{"orderId":"A-1001","amount":499}'
aws sqs receive-message --queue-url $Q --wait-time-seconds 20 --max-number-of-messages 10
# Process, then delete using the ReceiptHandle
aws sqs delete-message --queue-url $Q --receipt-handle "<handle>"
```

### 🧪 Practical 2 — Lambda consumer with partial batch failure (Python)

Enable `ReportBatchItemFailures` on the event source mapping, so one bad message doesn't make the whole batch retry.

```python
import json

def handler(event, context):
    failures = []
    for record in event["Records"]:
        try:
            order = json.loads(record["body"])
            process(order)                      # must be idempotent!
        except Exception:
            failures.append({"itemIdentifier": record["messageId"]})
    return {"batchItemFailures": failures}
```

Rule of thumb: queue **visibility timeout ≥ 6 × Lambda timeout**, otherwise messages reappear while still being processed.

### ⚠️ Gotchas
- Standard queues **can deliver duplicates**. Consumers must be idempotent (dedupe on order ID in DynamoDB with a conditional write).
- A FIFO queue with a single message group ID processes one message at a time. Use a group per customer/order for parallelism.
- Visibility timeout too short → duplicate processing; too long → slow retries after crashes.
- A DLQ nobody watches is a black hole. Alarm on `ApproximateNumberOfMessagesVisible` on the DLQ.

### 🎯 Interview questions

**Q1. How do you guarantee an order is charged exactly once?**
You can't get end-to-end exactly-once from the broker alone. Use FIFO dedup to reduce duplicates, but make the consumer idempotent: a conditional `PutItem` on an idempotency key (orderId) in DynamoDB before charging, plus an idempotency key on the payment provider call. AWS Lambda Powertools has an idempotency utility for this.

**Q2. How do you autoscale workers on SQS?**
Scale on **backlog per worker**, not raw queue length: `ApproximateNumberOfMessagesVisible / running tasks`, compared to an acceptable backlog (e.g. if each task does 10 msg/s and you accept 60s latency, target 600 per task). On EKS, KEDA's SQS scaler does this; on ECS/EC2, target tracking with a custom metric. Lambda scales automatically (use *maximum concurrency* on the event source mapping to protect downstream).

**Q3. A poison message keeps crashing consumers. What happens and how do you design for it?**
Without a DLQ it loops until retention expires, wasting capacity and (in FIFO) blocking its message group. Configure `maxReceiveCount` (3–5) with a DLQ, alarm on the DLQ, log the message ID and error, fix, then redrive.

**Q4. SQS vs Kinesis for a clickstream of 50k events/second?**
Kinesis (or MSK): ordered per key, multiple independent consumers (analytics, fraud, archive) each reading the same data, replay possible. SQS deletes messages once processed and has no replay or multi-consumer fan-out without SNS.

**Q5. When FIFO, when Standard?**
FIFO when ordering per entity matters (bank account ledger updates, inventory per SKU) and throughput fits. Standard for everything else, with idempotent consumers and ordering handled by version numbers if needed.

---

## 3.2 SNS

### In plain words
**Publish once, deliver to many.** A topic pushes each message to all subscribers: SQS queues, Lambda, HTTP endpoints, email, SMS, mobile push, Firehose.

### Real-world example
`OrderPlaced` is published to an SNS topic. The **billing queue**, **inventory queue**, **analytics Firehose** and a **notification Lambda** all receive a copy. Adding a new consumer means adding a subscription, with no change to the producer.

### Key concepts
- **Fan-out pattern:** SNS → multiple SQS queues. Each consumer gets its own durable buffer and retry/DLQ.
- **Message filtering:** filter policies on message attributes *or* message body, so a subscriber only gets what it cares about (e.g. only `country = IN`).
- **FIFO topics** (deliver to FIFO SQS queues) for ordered fan-out.
- **Delivery retries** and **subscription-level DLQs**.
- **Message archiving & replay** for FIFO topics.

### 🧪 Practical — Fan-out with filtering (Terraform)

```hcl
resource "aws_sns_topic" "orders" { name = "order-events" }

resource "aws_sqs_queue" "billing" { name = "billing" }

resource "aws_sns_topic_subscription" "billing" {
  topic_arn            = aws_sns_topic.orders.arn
  protocol             = "sqs"
  endpoint             = aws_sqs_queue.billing.arn
  raw_message_delivery = true
  filter_policy_scope  = "MessageBody"
  filter_policy = jsonencode({
    eventType = ["OrderPlaced", "OrderCancelled"]
    amount    = [{ numeric = [">", 0] }]
  })
}

resource "aws_sqs_queue_policy" "billing" {
  queue_url = aws_sqs_queue.billing.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "sns.amazonaws.com" }
      Action    = "sqs:SendMessage"
      Resource  = aws_sqs_queue.billing.arn
      Condition = { ArnEquals = { "aws:SourceArn" = aws_sns_topic.orders.arn } }
    }]
  })
}
```

### 🎯 Interview questions

**Q1. Why SNS → SQS instead of SNS → Lambda directly?**
The queue gives each consumer a durable buffer, independent retries, a DLQ, batching and back-pressure. If the consumer is down or throttled, messages wait instead of exhausting SNS retries.

**Q2. SNS vs EventBridge?**
SNS: very high throughput, low latency, simple fan-out, mobile/SMS/email. EventBridge: content-based routing with rich patterns, many AWS and SaaS sources, schema registry, archive/replay, cross-account buses, input transformation. Rough rule: SNS for high-volume fan-out, EventBridge for routing domain events between teams and accounts.

**Q3. Message attributes filter vs payload filter?**
Attribute filtering needs the producer to set attributes; payload-based filtering works on the JSON body itself (no producer changes) and supports nested keys. Both reduce cost by not delivering irrelevant messages.

---

## 3.3 EventBridge

### In plain words
A **serverless event router**. Events come in (from your apps, AWS services, SaaS like Zendesk or Datadog), rules match them by content, and matched events go to targets.

### Real-world example
The `orders` team publishes `OrderShipped` to a central event bus. The loyalty team's rule (in another account) matches `detail.amount > 1000` and awards points. The data team archives all events for replay. No team calls another team's API.

### Key concepts
- **Event buses:** default (AWS service events), custom, partner (SaaS).
- **Rules & event patterns:** match on any field, prefix/suffix, numeric ranges, `anything-but`, `exists`.
- **Targets:** Lambda, SQS, SNS, Step Functions, ECS tasks, API destinations (any HTTPS API), another bus (cross-account/region), and more (up to 5 targets per rule).
- **Archive & replay:** reprocess past events after a bug fix.
- **Schema registry:** discover event shapes, generate code bindings.
- **EventBridge Pipes:** point-to-point source → filter → enrich → target (e.g. DynamoDB Stream → filter → Step Functions) without glue Lambdas.
- **EventBridge Scheduler:** one-time or recurring schedules at scale (replaces many cron Lambdas).

### 🧪 Practical — Rule for big orders + cross-account target

```json
{
  "source": ["com.acme.orders"],
  "detail-type": ["OrderShipped"],
  "detail": {
    "amount": [{ "numeric": [">", 1000] }],
    "country": ["IN", "AE"]
  }
}
```

```bash
aws events put-events --entries '[{
  "Source": "com.acme.orders",
  "DetailType": "OrderShipped",
  "EventBusName": "commerce",
  "Detail": "{\"orderId\":\"A-1001\",\"amount\":2500,\"country\":\"IN\"}"
}]'
```

Cross-account: the receiving account's bus needs a resource policy allowing `events:PutEvents` from the sender (ideally scoped with `aws:PrincipalOrgID`), and the sender's rule targets the receiving bus ARN with an IAM role.

### 🎯 Interview questions

**Q1. Choreography (EventBridge) vs orchestration (Step Functions)?**
Choreography: services react to events; loosely coupled, but the end-to-end flow is invisible and hard to debug. Orchestration: a central workflow controls steps, retries and compensation (sagas); clear visibility, more coupling. Use choreography *between* bounded contexts and orchestration *within* one business process like order checkout.

**Q2. EventBridge delivered an event twice. Is that a bug?**
No, delivery is at-least-once. Targets must be idempotent. Include a unique event ID and dedupe at the consumer.

**Q3. How do you design events for a multi-team event-driven platform?**
Central bus per environment in a shared account, domain-owned event schemas with versioning (`detail-type` + `version` field), schema registry, backward-compatible changes only, archive enabled, and per-team rules routing to the team's own queue in its own account.

---

## 3.4 Kinesis

### In plain words
**Kinesis Data Streams** is an ordered, replayable log of records split into **shards**. Many consumers can read the same data at their own pace. **Amazon Data Firehose** (formerly Kinesis Data Firehose) is a zero-admin pipe that batches and loads stream data into S3, Redshift, OpenSearch, Splunk and others.

### Real-world example
A ride-hailing app streams driver GPS pings. One consumer updates live maps, another runs surge pricing, Firehose archives everything to S3 in Parquet for analytics. Each reads the same stream independently.

### Key concepts

| Concept | Detail |
|---|---|
| **Shard** (provisioned mode) | 1 MB/s or 1,000 records/s **in**; 2 MB/s **out** (shared across standard consumers) |
| **On-demand mode** | Auto-scales shards; pay per GB; good for unknown traffic |
| **Partition key** | Decides the shard. Same key → same shard → **ordered** |
| **Retention** | 24 hours default, up to 365 days |
| **Enhanced fan-out (EFO)** | Each registered consumer gets its own 2 MB/s per shard via push |
| **Metrics** | `GetRecords.IteratorAgeMilliseconds` (how far behind consumers are), `WriteProvisionedThroughputExceeded` |
| **Lambda ESM knobs** | Batch size, parallelization factor (up to 10 per shard), bisect on error, max retries, max record age, on-failure destination |

**Shard math example:** 5,000 events/s × 2 KB = 10 MB/s in → needs at least 10 shards (by MB) and 5 shards (by records) → choose ~12–15 for headroom.

### 🧪 Practical

```bash
aws kinesis create-stream --stream-name gps-pings --stream-mode-details StreamMode=ON_DEMAND

aws kinesis put-record --stream-name gps-pings --partition-key driver-42 \
  --cli-binary-format raw-in-base64-out \
  --data '{"driver":"driver-42","lat":18.52,"lng":73.85,"ts":1734680000}'

SHARD=$(aws kinesis list-shards --stream-name gps-pings --query 'Shards[0].ShardId' --output text)
IT=$(aws kinesis get-shard-iterator --stream-name gps-pings --shard-id $SHARD \
  --shard-iterator-type TRIM_HORIZON --query ShardIterator --output text)
aws kinesis get-records --shard-iterator $IT
```

### 🎯 Interview questions

**Q1. One shard is throttled while others are idle. Why and how do you fix it?**
Hot partition key (e.g. one big tenant or a constant key like `"default"`). Fix the key design: add a random suffix or use a higher-cardinality key (accept that ordering is then per sub-key), or split the hot shard. On-demand mode helps capacity but doesn't fix a single hot key.

**Q2. Consumers are hours behind. What do you check?**
`IteratorAgeMilliseconds`. Causes: slow processing, failing batches retrying forever (a poison record blocks the shard — set bisect, max retries, max record age, on-failure destination), too few consumers (increase Lambda parallelization factor), or shared read throughput (switch to enhanced fan-out).

**Q3. Kinesis Data Streams vs MSK?**
Kinesis: fully serverless, native AWS integrations, simple. MSK: Kafka API compatibility, huge ecosystem (Kafka Connect, Streams, ksqlDB, Schema Registry), finer control, often cheaper at very high steady volume, portable. Pick MSK when you're migrating Kafka or need its ecosystem; Kinesis for AWS-native simplicity.

**Q4. Firehose vs writing your own consumer to S3?**
Firehose handles batching, compression, Parquet/ORC conversion, dynamic partitioning, retries and backups with zero servers. Write your own only for complex per-record logic or sub-minute latency into custom sinks.

---

## 3.5 MSK (Managed Kafka)

### In plain words
Amazon MSK runs **Apache Kafka** for you: brokers, ZooKeeper/KRaft, patching, multi-AZ replication. You still design topics, partitions and consumers.

### Real-world example
A bank migrates its on-prem Kafka (core banking events, CDC from Oracle via Debezium) to MSK. Existing producers and consumers just change the bootstrap servers.

### Key concepts
- **Topic → partitions** (unit of parallelism and ordering) → **replicas** (replication factor 3 across 3 AZs).
- **Consumer groups:** each partition is read by one consumer in a group. Max useful consumers = number of partitions.
- **Durability settings:** `acks=all` + `min.insync.replicas=2` with RF=3 survives one broker/AZ loss without data loss.
- **Deployment options:** MSK Provisioned (you choose broker size/count; Standard or Express brokers), MSK Serverless (auto capacity, limited configuration).
- **Auth:** IAM access control (no passwords), SASL/SCRAM (Secrets Manager), mTLS.
- **MSK Connect** (managed Kafka Connect), **tiered storage** (cheap long retention), **MSK Replicator** (cross-cluster/region replication).

### 🧪 Practical — Topic with safe durability settings

```bash
kafka-topics.sh --bootstrap-server $BROKERS --command-config client.properties \
  --create --topic payments --partitions 12 --replication-factor 3 \
  --config min.insync.replicas=2 --config retention.ms=604800000

# Consumer lag per partition
kafka-consumer-groups.sh --bootstrap-server $BROKERS --command-config client.properties \
  --describe --group fraud-detector
```

### 🎯 Interview questions

**Q1. How many partitions should a topic have?**
Based on target throughput ÷ per-partition throughput (measure, often a few MB/s per partition), and max consumer parallelism. Over-partitioning increases broker metadata, file handles and rebalance time. Increasing partitions later breaks key→partition mapping, so plan for growth up front.

**Q2. How do you migrate self-managed Kafka to MSK with minimal downtime?**
Create MSK with matching topic configs, replicate with MirrorMaker 2 (or MSK Replicator if the source is also MSK), migrate consumers first (translating offsets via MM2 checkpoints), then producers, validate lag and counts, then decommission. Have a rollback path by keeping replication running in reverse.

**Q3. Consumer lag keeps growing. What do you do?**
Check consumer processing time, rebalance storms (long `max.poll.interval.ms` violations, unstable pods), partition skew from hot keys, and broker health. Scale consumers up to the partition count; beyond that, add partitions or optimise processing (batch writes downstream).

**Q4. How does Kafka achieve exactly-once?**
Idempotent producers (`enable.idempotence=true`) plus transactions for atomic writes across partitions, and consumers reading with `isolation.level=read_committed`. It's exactly-once *within Kafka*; external side effects still need idempotency.

---

## 3.6 Choosing the right messaging service

| Question | Answer |
|---|---|
| One task, one worker, buffer spikes | **SQS** |
| Same message to many consumers | **SNS → SQS** fan-out |
| Route events by content across teams/accounts, SaaS sources | **EventBridge** |
| Ordered, replayable, many readers, real-time analytics | **Kinesis Data Streams** |
| Kafka ecosystem / migration | **MSK** |
| Just land streaming data in S3/Redshift | **Firehose** |
| Multi-step business workflow with retries and compensation | **Step Functions** (orchestration) |

---

# Part 4 — Compute

## 4.1 EC2

### In plain words
Virtual servers you rent by the second. You pick the size (CPU/RAM), the OS image (AMI), the disk (EBS) and the network.

### Real-world example
A legacy Java monolith that can't be containerised yet runs on EC2 in an Auto Scaling Group behind an ALB, using a mix of On-Demand and Spot instances to cut cost.

### Key concepts

**Instance families:** `t` (burstable), `m` (general), `c` (compute), `r`/`x` (memory), `i`/`d` (storage), `p`/`g`/`inf`/`trn` (GPU/ML). **Graviton** (`g` suffix, e.g. `m7g`) is ARM-based and typically ~20–40% better price-performance.

**Purchase options:**

| Option | Discount | Commitment | Use for |
|---|---|---|---|
| On-Demand | — | None | Unpredictable, short-lived |
| Savings Plans (Compute / EC2 Instance) | Up to ~66–72% | 1 or 3 yr $/hr spend | Steady baseline. Compute SP also covers Fargate and Lambda |
| Reserved Instances | Up to ~72% | 1 or 3 yr specific instance | Mostly replaced by Savings Plans; still used for RDS, ElastiCache, etc. |
| Spot | Up to ~90% | None, can be reclaimed with 2-minute notice | Stateless, fault-tolerant, batch, CI, K8s workers |
| Dedicated Hosts/Instances | — | — | Licensing (BYOL), compliance |

**Auto Scaling Groups:** launch templates, mixed instance policies (multiple types + Spot), scaling policies (target tracking, step, scheduled, predictive), lifecycle hooks, warm pools, instance refresh for rolling AMI updates, capacity rebalancing for Spot.

**Storage:** EBS `gp3` (3,000 IOPS and 125 MB/s baseline included, tune independently of size), `io2` Block Express (high IOPS, durability), instance store (ephemeral, fast). Snapshots are incremental and stored in S3.

**Security:** enforce **IMDSv2** (stops SSRF credential theft), instance profiles (never access keys on boxes), SSM Session Manager instead of SSH/bastions.

**Placement groups:** cluster (low latency HPC), spread (max 7 instances per AZ, isolation), partition (Kafka/HDFS/Cassandra rack awareness).

### 🧪 Practical — ASG with mixed On-Demand + Spot and IMDSv2 (Terraform)

```hcl
resource "aws_launch_template" "app" {
  name_prefix   = "app-"
  image_id      = data.aws_ssm_parameter.al2023.value
  instance_type = "m7g.large"

  iam_instance_profile { name = aws_iam_instance_profile.app.name }

  metadata_options {
    http_tokens                 = "required"   # IMDSv2 only
    http_put_response_hop_limit = 1
  }

  user_data = base64encode(<<-EOF
    #!/bin/bash
    dnf install -y amazon-cloudwatch-agent
    systemctl enable --now myapp
  EOF
  )
}

resource "aws_autoscaling_group" "app" {
  name                = "app-asg"
  min_size            = 3
  max_size            = 30
  vpc_zone_identifier = var.private_subnet_ids
  target_group_arns   = [aws_lb_target_group.app.arn]
  health_check_type   = "ELB"
  capacity_rebalance  = true

  mixed_instances_policy {
    instances_distribution {
      on_demand_base_capacity                  = 3
      on_demand_percentage_above_base_capacity = 20
      spot_allocation_strategy                 = "price-capacity-optimized"
    }
    launch_template {
      launch_template_specification {
        launch_template_id = aws_launch_template.app.id
        version            = "$Latest"
      }
      override { instance_type = "m7g.large" }
      override { instance_type = "m6g.large" }
      override { instance_type = "c7g.xlarge" }
    }
  }

  instance_refresh {
    strategy = "Rolling"
    preferences { min_healthy_percentage = 90 }
  }
}

resource "aws_autoscaling_policy" "cpu" {
  name                   = "cpu-target-50"
  autoscaling_group_name = aws_autoscaling_group.app.name
  policy_type            = "TargetTrackingScaling"
  target_tracking_configuration {
    predefined_metric_specification { predefined_metric_type = "ASGAverageCPUUtilization" }
    target_value = 50
  }
}
```

```bash
# Connect without SSH or bastion
aws ssm start-session --target i-0abc123
# Check IMDSv2 from inside the instance
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
```

### 🎯 Interview questions

**Q1. How do you run production workloads on Spot safely?**
Diversify across many instance types and AZs, use `price-capacity-optimized`, enable capacity rebalancing, keep an On-Demand base for critical capacity, handle the 2-minute interruption notice (drain connections, checkpoint work — on K8s via Karpenter or the Node Termination Handler), and keep workloads stateless.

**Q2. An instance fails its status check. What's the difference between system and instance status checks?**
System status check = AWS-side problem (host hardware, network) → stop/start moves it to new hardware (or use auto-recovery). Instance status check = your OS (kernel panic, full disk, bad network config) → check the system log/screenshot, fix via SSM or by detaching the root volume.

**Q3. Savings Plans vs Reserved Instances?**
Compute Savings Plans apply automatically across instance families, sizes, regions, OS, and also Fargate and Lambda — flexible for modernising estates. EC2 Instance SPs/RIs give slightly deeper discounts but lock family/region. Buy coverage for the steady baseline (look at the lowest 24×7 usage), not peaks.

**Q4. How do you roll out a new AMI to 200 instances without downtime?**
Bake the AMI (EC2 Image Builder/Packer), update the launch template, run ASG instance refresh with min healthy % and checkpoints, ELB health checks so bad instances are replaced, and auto-rollback on alarms. Or blue/green with two ASGs and weighted target groups.

**Q5. Why gp3 over gp2?**
gp2 IOPS are tied to size (3 IOPS/GB) with burst credits, so small volumes run out. gp3 gives 3,000 IOPS and 125 MB/s baseline regardless of size, lets you buy IOPS/throughput separately, and is ~20% cheaper per GB. Migration is online with `modify-volume`.

---

## 4.2 Containers: ECS & EKS

### In plain words
Containers package your app with everything it needs. **ECS** is AWS's own, simpler orchestrator. **EKS** is managed Kubernetes. Both can run on EC2 instances you manage or on **Fargate** (serverless — no nodes to see).

**Analogy:** ECS is an automatic car: fewer controls, easy to drive. EKS is a manual sports car with every knob exposed: more power and portability, more to learn and maintain.

### ECS essentials
- **Task definition** (what to run: image, CPU/memory, env, IAM task role, logging) → **Task** (running instance) → **Service** (keeps N tasks running behind a load balancer).
- **Launch types / capacity providers:** Fargate, Fargate Spot, EC2 ASG capacity providers.
- **Networking:** `awsvpc` mode gives every task its own ENI and security group.
- **IAM:** *task execution role* (pull image, write logs) vs *task role* (what your app can call).
- **Deployments:** rolling with circuit breaker + rollback, or blue/green via CodeDeploy; **Service Connect** for service-to-service discovery and traffic metrics.

### EKS essentials

| Area | What to know |
|---|---|
| Control plane | Managed by AWS across 3 AZs. You pay per cluster-hour |
| Data plane | Managed node groups, self-managed nodes, Fargate profiles, **Karpenter**, or **EKS Auto Mode** (AWS manages nodes, Karpenter-style scaling, core add-ons) |
| Networking | **Amazon VPC CNI** gives pods real VPC IPs. Watch IP exhaustion: use **prefix delegation**, larger subnets, or a secondary CIDR (e.g. 100.64.0.0/16) with custom networking |
| Pod → AWS auth | **EKS Pod Identity** (simpler, newer) or **IRSA** (OIDC-based, older, works everywhere) |
| Human → cluster auth | **Access entries** + access policies (replaces the old `aws-auth` ConfigMap) |
| Add-ons | VPC CNI, CoreDNS, kube-proxy, Pod Identity Agent, EBS CSI, AWS Load Balancer Controller (Helm) |
| Upgrades | One minor version at a time. Control plane first, then add-ons, then nodes. Check deprecated APIs first |
| Ingress | AWS Load Balancer Controller creates ALBs from Ingress and NLBs from Services |

### 🧪 Practical — Quick EKS cluster and first workload

```bash
eksctl create cluster --name demo --region ap-south-1 --version 1.33 \
  --nodegroup-name system --node-type m7g.large --nodes 2 --managed

kubectl get nodes -o wide
kubectl create deployment web --image=public.ecr.aws/nginx/nginx:stable --replicas=3
kubectl expose deployment web --port 80 --type ClusterIP
kubectl get pods -o wide        # note pods get VPC IPs

# Why is a pod Pending?
kubectl describe pod <pod>      # look at Events: Insufficient cpu? no IPs? taints?
kubectl get events -A --sort-by=.lastTimestamp | tail -20

# Turn on prefix delegation to fit more pods per node
kubectl set env daemonset aws-node -n kube-system ENABLE_PREFIX_DELEGATION=true
```

```bash
# Give a pod AWS permissions with EKS Pod Identity
aws eks create-pod-identity-association --cluster-name demo \
  --namespace orders --service-account orders-sa \
  --role-arn arn:aws:iam::111122223333:role/orders-s3-reader
```

### ⚠️ Gotchas
- Running out of IPs in small subnets is the #1 EKS networking surprise. Plan /19 or larger for pod subnets, or use secondary CIDRs.
- Fargate pods: no DaemonSets, no privileged containers, no host networking — logging/monitoring agents must run as sidecars or use the built-in Fluent Bit.
- Upgrading the control plane without checking removed APIs (`kubectl convert`, `pluto`, EKS upgrade insights) breaks Helm releases.
- Without PodDisruptionBudgets, node upgrades/consolidation can drain all replicas at once.

### 🎯 Interview questions

**Q1. ECS or EKS for a new platform? Defend your choice.**
ECS if the team is small, AWS-only, wants low operational overhead and deep AWS integration. EKS if you need portability, the CNCF ecosystem (Istio, ArgoCD, KEDA, operators), multi-tenancy patterns, or already have Kubernetes skills. Cost of EKS is less the $0.10/hr control plane and more the people-time for upgrades and add-ons.

**Q2. IRSA vs EKS Pod Identity?**
IRSA: each cluster's OIDC provider is registered in IAM; role trust policies reference that provider and the `system:serviceaccount:ns:sa` subject; per-cluster trust updates, OIDC provider limits per account. Pod Identity: an agent DaemonSet on nodes; roles trust a single service principal `pods.eks.amazonaws.com`; associations are managed via the EKS API; same role reusable across clusters; supports session tags for ABAC. Pod Identity is simpler for new EKS clusters; IRSA still needed for some cases (e.g. Fargate historically, non-EKS clusters).

**Q3. Pods are stuck in Pending. Walk me through it.**
`kubectl describe pod` events: insufficient CPU/memory (autoscaler not adding nodes → check Karpenter/CA logs, NodePool limits, instance quotas), taints/tolerations or node affinity mismatch, PVC bound to a volume in another AZ, no free IPs in subnet (VPC CNI errors in `aws-node` logs), or `ResourceQuota` in the namespace.

**Q4. Karpenter vs Cluster Autoscaler?**
Cluster Autoscaler scales pre-defined node groups (ASGs) and is slower and less flexible. Karpenter provisions right-sized EC2 directly from pending pod requirements in seconds, picks from many instance types, handles Spot interruptions, and consolidates underused nodes to save cost. Karpenter needs careful disruption budgets and PDBs.

**Q5. How do you upgrade EKS from 1.31 to 1.33 in production?**
One minor at a time (1.31 → 1.32 → 1.33). For each hop: check upgrade insights and deprecated APIs, upgrade in lower envs first, upgrade control plane, upgrade add-ons to compatible versions, roll nodes (managed node group update or Karpenter drift with new AMI), with PDBs in place. Many teams prefer blue/green clusters for big jumps, shifting traffic via DNS or weighted target groups, with ArgoCD re-syncing everything to the new cluster.

**Q6. How do you handle multi-tenancy in one EKS cluster?**
Namespace per team, RBAC bound to IdP groups, ResourceQuotas and LimitRanges, NetworkPolicies (default deny), Pod Security Admission (restricted), policy engine (Kyverno/Gatekeeper), separate node pools for noisy/regulated tenants, and per-tenant Pod Identity roles. Hard isolation still means separate clusters or accounts.

---

## 4.3 Lambda (Serverless)

### In plain words
You upload a function; AWS runs it when something happens (HTTP request, file upload, message in a queue, schedule). You pay per request and per millisecond. No servers to patch.

**Analogy:** A taxi instead of owning a car. You pay only when riding; but the first taxi of the morning may take a minute to arrive (cold start).

### Real-world example
A user uploads a profile photo to S3 → Lambda creates thumbnails → writes metadata to DynamoDB → publishes `PhotoProcessed` to EventBridge.

### Key concepts

| Concept | Detail |
|---|---|
| Limits | Max timeout 15 minutes, memory 128 MB–10 GB (CPU scales with memory), `/tmp` up to 10 GB, container images up to 10 GB |
| Invocation types | **Synchronous** (API Gateway, ALB), **Asynchronous** (S3, SNS, EventBridge — 2 automatic retries, then DLQ/on-failure destination), **Event source mapping / poll-based** (SQS, Kinesis, DynamoDB Streams, MSK) |
| Concurrency | Account default 1,000 per region (soft limit). **Reserved concurrency** caps or guarantees a function's share. **Provisioned concurrency** keeps environments warm |
| Cold starts | Init of runtime + your code. Reduce with smaller packages, lazy init, SnapStart (Java, Python, .NET), provisioned concurrency, Graviton |
| VPC access | Uses shared Hyperplane ENIs, so the old VPC cold-start penalty is mostly gone. Needs NAT or VPC endpoints for AWS APIs/internet |
| Other | Layers, Lambda extensions, function URLs, response streaming, destinations, Powertools (logging, tracing, idempotency) |

### 🧪 Practical — Minimal SAM app: API → Lambda → DynamoDB

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Resources:
  OrdersTable:
    Type: AWS::DynamoDB::Table
    Properties:
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions: [{ AttributeName: pk, AttributeType: S }]
      KeySchema: [{ AttributeName: pk, KeyType: HASH }]

  CreateOrderFn:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: python3.12
      Handler: app.handler
      Architectures: [arm64]
      MemorySize: 512
      Timeout: 10
      Environment:
        Variables: { TABLE: !Ref OrdersTable }
      Policies:
        - DynamoDBCrudPolicy: { TableName: !Ref OrdersTable }
      Events:
        Api:
          Type: HttpApi
          Properties: { Path: /orders, Method: post }
```

```python
# app.py
import json, os, uuid, boto3
table = boto3.resource("dynamodb").Table(os.environ["TABLE"])   # init outside handler = reused across invocations

def handler(event, context):
    body = json.loads(event["body"])
    order_id = str(uuid.uuid4())
    table.put_item(Item={"pk": f"ORDER#{order_id}", **body})
    return {"statusCode": 201, "body": json.dumps({"orderId": order_id})}
```

```bash
sam build && sam deploy --guided
sam logs -n CreateOrderFn --tail
```

### 🎯 Interview questions

**Q1. Lambda is overwhelming your RDS database with connections. Fix it.**
Each concurrent execution opens its own connection. Use **RDS Proxy** (connection pooling, faster failover, IAM auth), cap with reserved concurrency or SQS ESM *maximum concurrency*, reuse connections outside the handler, or move that path to DynamoDB.

**Q2. How do you handle a poison record in a Kinesis-triggered Lambda?**
By default a failing batch retries until the record expires and blocks the shard. Configure bisect batch on error, max retry attempts, max record age, and an on-failure destination (SQS/SNS/S3), and return `batchItemFailures` for partial success.

**Q3. Lambda vs Fargate — when would you move off Lambda?**
Sustained high, steady throughput (Lambda gets expensive), runs longer than 15 minutes, needs long-lived connections (WebSockets to clients, gRPC streaming), large in-memory state, special hardware (GPU), or you want to control the runtime and concurrency model. Lambda wins for spiky, event-driven, short tasks.

**Q4. How do you reduce cold starts for a latency-sensitive Java API?**
SnapStart (snapshot of initialised environment), provisioned concurrency with auto scaling on schedule/utilisation, lighter frameworks (Quarkus/Micronaut native or tuned Spring), more memory (more CPU for init), arm64, avoid heavy init in the handler path.

**Q5. How does Lambda scale and what limits it?**
Each function can add up to 1,000 concurrent executions every 10 seconds until account concurrency is reached. Limits: account concurrency quota, reserved concurrency, downstream capacity (DB connections, third-party rate limits). Throttled sync calls return 429; async events are retried for up to 6 hours.

---

## 4.4 Choosing compute

| Situation | Choose |
|---|---|
| Event-driven, spiky, short tasks | Lambda |
| Containers, small team, AWS-native | ECS on Fargate |
| Containers, Kubernetes ecosystem, portability, platform team | EKS (Karpenter or Auto Mode) |
| Legacy apps, special OS/licensing, GPUs with full control | EC2 |
| Batch jobs | AWS Batch on Spot, or Step Functions + Fargate |

---

# Part 5 — Databases

## 5.1 RDS

### In plain words
Managed relational databases — **MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Db2**. AWS handles installation, patching, backups and failover; you handle schema, queries and tuning.

### Real-world example
A banking app's customer and account data lives in RDS PostgreSQL with Multi-AZ for HA, a read replica for reporting, and automated backups for point-in-time recovery.

### Key concepts

| Feature | What it does | Sync? | Readable? |
|---|---|---|---|
| **Multi-AZ (instance)** | Standby in another AZ, automatic failover (~1–2 min) | Synchronous | ❌ Standby not readable |
| **Multi-AZ DB cluster** (MySQL/PG) | 1 writer + 2 readable standbys in 3 AZs, faster failover (~35s) | Semi-sync | ✅ |
| **Read replicas** | Scale reads, can be cross-region, can be promoted | Asynchronous | ✅ |

- **Backups:** automated (retention up to 35 days, PITR to the second within the window) + manual snapshots (kept until deleted, can be copied cross-region/account).
- **RDS Proxy:** connection pooling, faster failover, IAM auth; essential with Lambda.
- **Parameter groups** (engine config) and **option groups** (Oracle/SQL Server features).
- **Blue/green deployments:** staging copy kept in sync, switchover in about a minute for major version upgrades.
- **Performance Insights / Database Insights**, Enhanced Monitoring, encryption at rest via KMS (must be enabled at creation — to encrypt an existing DB, snapshot → copy encrypted → restore).

### 🧪 Practical

```bash
# Force a failover to test application reconnect behaviour
aws rds reboot-db-instance --db-instance-identifier prod-pg --force-failover

# Point-in-time restore to 10 minutes before a bad deploy (creates a NEW instance)
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier prod-pg \
  --target-db-instance-identifier prod-pg-restore-1350 \
  --restore-time 2026-12-20T08:20:00Z

# Connect with IAM auth (no stored password)
TOKEN=$(aws rds generate-db-auth-token --hostname $HOST --port 5432 --username app_user)
PGPASSWORD=$TOKEN psql "host=$HOST user=app_user dbname=app sslmode=require"
```

### 🎯 Interview questions

**Q1. Multi-AZ vs read replica — which solves what?**
Multi-AZ is for **availability** (automatic failover, synchronous, standby not readable in classic mode). Read replicas are for **read scaling** and cross-region DR (asynchronous, can lag, manual promotion). They're complementary.

**Q2. Someone ran `DELETE` without `WHERE` in production at 2:10 PM. How do you recover?**
PITR to 2:09 PM into a new instance, extract the affected rows, and merge them back into production (or swap endpoints if a full rollback is acceptable). On Aurora MySQL, *Backtrack* rewinds in place in minutes. Then fix the process: least-privilege DB users, peer-reviewed migrations, no direct prod access.

**Q3. How do you do a major version upgrade (PostgreSQL 14 → 16) with minimal downtime?**
RDS Blue/Green Deployments: create a green environment on the new version kept in sync via logical replication, test it, then switch over (typically under a minute of write downtime). Check extension compatibility and run `ANALYZE` after.

**Q4. Your app has 30–60s errors during Multi-AZ failover. How do you shorten it?**
Failover changes the DNS of the endpoint; apps caching DNS or holding stale pooled connections suffer. Lower DNS cache TTL, use connection validation/retries, use RDS Proxy (keeps client connections and reconnects to the new primary), or Multi-AZ DB cluster / Aurora for faster failover.

---

## 5.2 Aurora

### In plain words
AWS's cloud-native MySQL- and PostgreSQL-compatible database. The big idea: **storage is separated from compute**. One distributed storage volume keeps 6 copies of your data across 3 AZs; compute instances (1 writer + up to 15 readers) all share it.

### Real-world example
A fintech app with heavy reads uses Aurora PostgreSQL with 1 writer and 3 readers behind the reader endpoint, Aurora Global Database for a DR copy in another region, and Serverless v2 readers that scale up during month-end reporting.

### Key concepts
- **Storage:** auto-grows, 6 copies across 3 AZs, tolerates losing 2 copies for writes and 3 for reads.
- **Endpoints:** cluster (writer), reader (load-balances *connections* across readers), custom endpoints (e.g. a group of large readers for analytics), instance endpoints.
- **Failover:** a reader is promoted, typically in under ~30s. Control order with failover priority tiers.
- **Aurora Serverless v2:** capacity scales in fine-grained ACUs, can mix with provisioned instances.
- **Global Database:** storage-level replication to secondary regions with typically ~1s lag; managed switchover (planned, no data loss) and failover (unplanned).
- **Fast cloning:** copy-on-write clones in minutes — great for testing against prod-size data.
- **Backtrack** (Aurora MySQL only), **I/O-Optimized** storage pricing for I/O-heavy workloads, **zero-ETL** to Redshift.
- **Aurora DSQL:** a separate, distributed, serverless PostgreSQL-compatible service for active-active multi-region — mention it when asked about multi-region writes.

### 🧪 Practical — Aurora PostgreSQL cluster (Terraform, trimmed)

```hcl
resource "aws_rds_cluster" "app" {
  cluster_identifier          = "app-aurora"
  engine                      = "aurora-postgresql"
  engine_version              = "16.4"
  database_name               = "app"
  master_username             = "app_admin"
  manage_master_user_password = true            # password stored and rotated in Secrets Manager
  db_subnet_group_name        = aws_db_subnet_group.data.name
  vpc_security_group_ids      = [aws_security_group.db.id]
  storage_encrypted           = true
  kms_key_id                  = aws_kms_key.db.arn
  backup_retention_period     = 14
  deletion_protection         = true
  iam_database_authentication_enabled = true

  serverlessv2_scaling_configuration {
    min_capacity = 0.5
    max_capacity = 32
  }
}

resource "aws_rds_cluster_instance" "writer" {
  cluster_identifier = aws_rds_cluster.app.id
  instance_class     = "db.r7g.large"
  engine             = aws_rds_cluster.app.engine
  promotion_tier     = 0
}

resource "aws_rds_cluster_instance" "reader" {
  count              = 2
  cluster_identifier = aws_rds_cluster.app.id
  instance_class     = "db.serverless"
  engine             = aws_rds_cluster.app.engine
  promotion_tier     = 1
}
```

```bash
# Test failover and measure app impact
aws rds failover-db-cluster --db-cluster-identifier app-aurora
# Clone prod for a load test
aws rds restore-db-cluster-to-point-in-time --source-db-cluster-identifier app-aurora \
  --db-cluster-identifier app-aurora-clone --restore-type copy-on-write --use-latest-restorable-time
```

### 🎯 Interview questions

**Q1. Aurora vs RDS PostgreSQL — when is Aurora worth it?**
Aurora: faster failover, up to 15 low-lag readers sharing storage, auto-growing storage, Global Database with ~1s replication, cloning, Serverless v2. RDS: cheaper for small/steady workloads, more engine versions/extensions, more predictable pricing. Aurora's I/O charges can surprise you for write-heavy workloads; evaluate I/O-Optimized.

**Q2. Your reader endpoint is unbalanced — one reader at 90% CPU, others idle. Why?**
The reader endpoint balances **connections** via DNS round-robin, not queries. Long-lived connection pools stick to one reader. Fix: connection max-lifetime in the pool, smart drivers (AWS Advanced JDBC Wrapper), RDS Proxy reader endpoint, or custom endpoints.

**Q3. Design DR for an Aurora-backed app with RPO < 5s and RTO < 5 minutes.**
Aurora Global Database (secondary region, typical lag ~1s) + pre-provisioned or quickly scalable compute in the secondary region (warm standby), infra deployed via the same Terraform/ArgoCD, Route 53 ARC or Global Accelerator for traffic shift. Use managed switchover for drills, failover for real disasters, and monitor `AuroraGlobalDBReplicationLag`.

**Q4. How does Aurora handle writes so fast with 6 copies?**
Only redo log records are sent to storage (not full pages), and a write needs acknowledgement from 4 of 6 copies (quorum). Storage nodes apply logs and build pages in the background.

---

## 5.3 DynamoDB

### In plain words
A fully managed **key-value and document NoSQL database** with single-digit millisecond latency at any scale. No servers, no connections to manage, no maintenance windows.

**The mindset shift:** in SQL you design tables first and write any query later. In DynamoDB you list your **access patterns first**, then design keys to serve them.

### Real-world example
A food delivery app stores orders: `pk = CUSTOMER#123`, `sk = ORDER#2026-12-20#A-1001`. "Get all orders for a customer, newest first" is a single Query. A GSI on `restaurantId + status` powers the restaurant's live dashboard.

### Key concepts

| Concept | Detail |
|---|---|
| **Primary key** | Partition key (PK) alone, or PK + sort key (SK) |
| **Item size** | Max 400 KB |
| **Capacity modes** | On-demand (pay per request, instant scaling) or provisioned (RCU/WCU, auto scaling, cheaper when steady) |
| **RCU / WCU** | 1 RCU = one strongly consistent 4 KB read/s (or two eventually consistent). 1 WCU = one 1 KB write/s |
| **Partition limits** | ~3,000 RCU and 1,000 WCU per partition; adaptive capacity helps but can't fix one ultra-hot key |
| **GSI** | Different PK/SK, can be added anytime, eventually consistent, own capacity |
| **LSI** | Same PK, different SK, must be created with the table, strongly consistent option, 10 GB per PK limit |
| **Streams** | Change log for 24h → Lambda/Pipes (event-driven, CDC, aggregations) |
| **TTL** | Auto-delete expired items for free (sessions, carts) |
| **Transactions** | ACID across up to 100 items |
| **Global tables** | Multi-region, multi-active replication (last-writer-wins by default; a strongly consistent multi-region option also exists) |
| **DAX** | In-memory cache for microsecond reads |
| **PITR & backups** | Continuous backups for 35 days |

### 🧪 Practical — Model and query an orders table

```bash
aws dynamodb create-table --table-name Orders \
  --attribute-definitions AttributeName=pk,AttributeType=S AttributeName=sk,AttributeType=S \
                          AttributeName=gsi1pk,AttributeType=S AttributeName=gsi1sk,AttributeType=S \
  --key-schema AttributeName=pk,KeyType=HASH AttributeName=sk,KeyType=RANGE \
  --global-secondary-indexes '[{"IndexName":"GSI1",
     "KeySchema":[{"AttributeName":"gsi1pk","KeyType":"HASH"},{"AttributeName":"gsi1sk","KeyType":"RANGE"}],
     "Projection":{"ProjectionType":"ALL"}}]' \
  --billing-mode PAY_PER_REQUEST

# Write an order (idempotent: fail if it already exists)
aws dynamodb put-item --table-name Orders --condition-expression "attribute_not_exists(pk)" --item '{
  "pk":{"S":"CUSTOMER#123"}, "sk":{"S":"ORDER#2026-12-20#A-1001"},
  "gsi1pk":{"S":"RESTAURANT#77#PREPARING"}, "gsi1sk":{"S":"2026-12-20T13:05:00Z"},
  "amount":{"N":"499"}
}'

# All orders for customer 123 in December, newest first
aws dynamodb query --table-name Orders \
  --key-condition-expression "pk = :c AND begins_with(sk, :p)" \
  --expression-attribute-values '{":c":{"S":"CUSTOMER#123"},":p":{"S":"ORDER#2026-12"}}' \
  --no-scan-index-forward

# Restaurant 77 dashboard: orders currently preparing
aws dynamodb query --table-name Orders --index-name GSI1 \
  --key-condition-expression "gsi1pk = :r" \
  --expression-attribute-values '{":r":{"S":"RESTAURANT#77#PREPARING"}}'
```

### ⚠️ Gotchas
- `Scan` on a big table is slow and expensive. If you need it regularly, your model is wrong (or export to S3 and use Athena).
- Hot keys (a celebrity's profile, a single "global counter") throttle regardless of table capacity. Use write sharding (`COUNTER#<0-9>`) or caching.
- GSI throttling back-pressures the base table's writes.
- Filters apply *after* reading — you still pay for the items read.

### 🎯 Interview questions

**Q1. How do you design a DynamoDB table? Walk me through it.**
List every access pattern with its frequency and latency needs. Pick PK for even distribution and SK for range/sort queries. Add GSIs for secondary patterns (often overloaded generic `gsi1pk/gsi1sk`). Decide single-table vs multiple tables (single-table reduces round-trips; multiple tables are easier to reason about and to stream separately). Estimate item sizes and capacity, then validate with a load test.

**Q2. You're getting `ProvisionedThroughputExceededException` though the table is at 30% of capacity. Why?**
Hot partition: traffic concentrated on a few keys exceeding per-partition limits, or a GSI with low-cardinality keys (e.g. `status`). Use CloudWatch Contributor Insights to find top keys; fix with better keys, write sharding, caching (DAX/ElastiCache), or on-demand mode for bursty traffic.

**Q3. DynamoDB or Aurora for a new microservice?**
DynamoDB when access patterns are known and key-based, you need predictable latency at massive scale, serverless ops, and global tables. Aurora when you need ad-hoc queries, joins, complex transactions, reporting, or the access patterns aren't known yet.

**Q4. How do you keep a search index (OpenSearch) in sync with DynamoDB?**
DynamoDB Streams → Lambda (or EventBridge Pipes / the zero-ETL integration) → OpenSearch, with idempotent upserts keyed by item ID and a DLQ for failures. For a full rebuild, export to S3 and bulk-load.

**Q5. How does conditional writing help with concurrency?**
Optimistic locking: store a `version` attribute and update with `ConditionExpression: version = :expected`. If another writer changed it, the write fails and you retry — no locks needed.

---

## 5.4 ElastiCache

### In plain words
Managed in-memory data stores — **Valkey, Redis OSS, Memcached** — for microsecond reads. Used as a cache, session store, leaderboard, rate limiter or pub/sub.

### Real-world example
The product catalogue page queries Aurora (40 ms). With ElastiCache in front, 95% of requests are served from memory in under 1 ms and the database load drops tenfold.

### Key concepts
- **Valkey/Redis:** rich data types (strings, hashes, sorted sets, streams), replication, Multi-AZ automatic failover, persistence options, **cluster mode** (shard data across many node groups for scale).
- **Memcached:** simple, multi-threaded, no replication or persistence — pure cache.
- **ElastiCache Serverless:** no node sizing; scales automatically.
- **Caching patterns:**
  - *Lazy loading (cache-aside):* read cache → miss → read DB → write cache with TTL. Simple, but first request is slow and data can be stale.
  - *Write-through:* write DB and cache together. Fresh data, but caches things never read.
  - Always set **TTLs**; add jitter to TTLs to avoid mass expiry.
- **Eviction policies:** `allkeys-lru`, `volatile-lru`, `volatile-ttl`, etc. Watch `Evictions` and memory metrics.

### 🧪 Practical — Cache-aside in Python

```python
import json, random, redis
r = redis.Redis(host=CACHE_HOST, port=6379, ssl=True)

def get_product(pid):
    key = f"product:{pid}"
    cached = r.get(key)
    if cached:
        return json.loads(cached)
    product = db.fetch_product(pid)                    # slow path
    r.setex(key, 3600 + random.randint(0, 300), json.dumps(product))   # TTL with jitter
    return product

def update_product(pid, data):
    db.update_product(pid, data)
    r.delete(f"product:{pid}")                         # invalidate, let next read repopulate
```

```bash
redis-cli -h $CACHE_HOST --tls INFO stats | grep -E 'keyspace_hits|keyspace_misses|evicted_keys'
```

### 🎯 Interview questions

**Q1. A popular key expires and 10,000 requests hit the database at once. What is this and how do you prevent it?**
Cache stampede / thundering herd. Use a short lock (`SET key:lock NX EX 5`) so one request refreshes while others serve stale data or wait; refresh ahead of expiry (probabilistic early expiration); TTL jitter; never let hot keys expire (background refresh).

**Q2. How do you keep cache and database consistent?**
Perfect consistency is hard. Common approach: write DB, then delete the cache key (not update), short TTLs as a safety net, and for strict needs use CDC (DB stream → invalidate) to catch writes from other paths. Avoid "update cache then DB" (failed DB write leaves the cache wrong).

**Q3. Redis cluster mode enabled vs disabled?**
Disabled: one primary + up to 5 replicas, all data on one shard — simple, limited by one node's memory/write throughput. Enabled: data sharded across many shards by hash slot — horizontal scale for memory and writes; multi-key operations must share a hash slot (use hash tags `{user123}`).

**Q4. Valkey vs Redis OSS on ElastiCache?**
Valkey is the open-source fork of Redis (after Redis changed its licence), API-compatible, and AWS prices it lower on ElastiCache. For most apps it's a drop-in upgrade.

---

## 5.5 Redshift

### In plain words
A **data warehouse**: a columnar, massively parallel database built for analytics — scanning billions of rows to answer "revenue by city by week" — not for app transactions.

### Real-world example
Orders from Aurora (zero-ETL), clickstream from Kinesis → Firehose → S3, and marketing data land in Redshift. Analysts run dashboards in QuickSight; data scientists query S3 data directly through Redshift Spectrum.

### Key concepts
- **Architecture:** leader node (plans queries) + compute nodes (slices run in parallel). **RA3** nodes separate compute from managed storage (S3-backed). **Redshift Serverless** bills by RPU-hours.
- **Columnar storage + compression:** reads only the columns a query needs.
- **Distribution style:** how rows spread across nodes — `AUTO`, `EVEN`, `KEY` (co-locate join keys to avoid shuffling), `ALL` (copy small dimension tables to every node).
- **Sort keys:** let Redshift skip blocks (zone maps) — usually the timestamp column.
- **Loading:** `COPY` from S3 in parallel (never row-by-row `INSERT`).
- **Spectrum** (query S3 data in place), **data sharing** (live data across clusters/accounts), **concurrency scaling**, **materialized views**, **WLM** (query queues and priorities), zero-ETL from Aurora/RDS/DynamoDB.

### 🧪 Practical

```sql
CREATE TABLE sales (
  sale_id     BIGINT,
  customer_id BIGINT,
  city        VARCHAR(64),
  amount      DECIMAL(12,2),
  sold_at     TIMESTAMP
)
DISTSTYLE KEY DISTKEY (customer_id)
SORTKEY (sold_at);

COPY sales
FROM 's3://acme-datalake/sales/2026/12/'
IAM_ROLE 'arn:aws:iam::111122223333:role/RedshiftCopyRole'
FORMAT AS PARQUET;

SELECT city, DATE_TRUNC('week', sold_at) AS wk, SUM(amount) AS revenue
FROM sales
WHERE sold_at >= '2026-10-01'
GROUP BY 1, 2
ORDER BY 2, 3 DESC;

-- Check table skew and unsorted data
SELECT "table", diststyle, skew_rows, unsorted FROM svv_table_info ORDER BY skew_rows DESC;
```

### 🎯 Interview questions

**Q1. A dashboard query that took 10s now takes 3 minutes. How do you troubleshoot?**
Check `EXPLAIN` for broadcasts/redistribution (`DS_BCAST_INNER`, `DS_DIST_BOTH` = poor distribution keys for joins), table skew and unsorted percentage (`svv_table_info`), stale statistics, queue wait time in WLM (concurrency), disk spill, and whether data volume grew. Fixes: better DISTKEY/SORTKEY, materialized views, concurrency scaling, WLM queue tuning.

**Q2. Redshift vs Athena?**
Athena: serverless SQL on S3, pay per TB scanned, great for ad-hoc and infrequent queries. Redshift: consistent fast performance for heavy, concurrent BI workloads, complex joins, materialized views. Many lakehouses use both (Redshift Spectrum/Athena over the same Glue catalog and Iceberg tables).

**Q3. How do you choose a distribution key?**
The column most often used in large joins, with high cardinality and even distribution (avoid skew). Small dimension tables → `ALL`. If unsure → `AUTO` and let Redshift adapt.

---

## 5.6 Choosing a database

| Need | Choose |
|---|---|
| Relational, standard engine, moderate scale | RDS |
| Relational, high availability, many readers, global DR | Aurora |
| Key-value at any scale, serverless, known access patterns | DynamoDB |
| Microsecond reads, sessions, leaderboards, rate limiting | ElastiCache (Valkey/Redis) |
| Analytics / BI over large data | Redshift (or Athena on S3) |
| Full-text search, log analytics | OpenSearch |
| Graph relationships | Neptune |
| Time series | Timestream |
| Document DB with MongoDB API | DocumentDB |

---

# Part 6 — Network Security

## 6.1 VPC

### In plain words
A **VPC (Virtual Private Cloud)** is your own private, isolated network inside AWS. You choose the IP range, cut it into subnets, and decide which parts can talk to the internet.

**Analogy:** A gated housing society. The VPC is the compound wall; subnets are the buildings; route tables are the internal roads; the Internet Gateway is the main gate; the NAT Gateway is a back gate where residents can go out but outsiders can't come in.

### Real-world example — the classic 3-tier, 3-AZ layout

```
VPC 10.20.0.0/16 (ap-south-1)
├── Public subnets   (one per AZ)  10.20.0.0/22, 10.20.4.0/22, 10.20.8.0/22   → ALB, NAT GW   → route 0.0.0.0/0 → IGW
├── Private subnets  (one per AZ)  10.20.32.0/19 ...                            → EKS nodes/pods → route 0.0.0.0/0 → NAT GW (same AZ)
└── Data subnets     (one per AZ)  10.20.128.0/22 ...                           → Aurora, Redis  → no internet route
```

### Key concepts
- **CIDR planning:** VPC can be /16 to /28. Avoid overlapping with on-prem and other VPCs (use IPAM). AWS reserves 5 IPs per subnet.
- **Subnets** live in one AZ. "Public" just means its route table has a route to an Internet Gateway.
- **Internet Gateway** (two-way internet for public IPs), **NAT Gateway** (outbound-only for private subnets; one per AZ for HA; charges per hour and per GB), **Egress-only IGW** (IPv6 outbound).
- **Route tables:** most specific route wins.
- **VPC Flow Logs:** accepted/rejected traffic metadata to CloudWatch Logs or S3 — essential for troubleshooting and forensics.
- **VPC endpoints:** private access to AWS services without NAT (see 6.3).

### 🧪 Practical — Production VPC with the community module

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "prod"
  cidr = "10.20.0.0/16"
  azs  = ["ap-south-1a", "ap-south-1b", "ap-south-1c"]

  public_subnets   = ["10.20.0.0/22", "10.20.4.0/22", "10.20.8.0/22"]
  private_subnets  = ["10.20.32.0/19", "10.20.64.0/19", "10.20.96.0/19"]
  database_subnets = ["10.20.128.0/22", "10.20.132.0/22", "10.20.136.0/22"]

  enable_nat_gateway     = true
  one_nat_gateway_per_az = true          # HA; single_nat_gateway = true for dev to save cost

  enable_flow_log                      = true
  create_flow_log_cloudwatch_log_group = true
  create_flow_log_cloudwatch_iam_role  = true

  public_subnet_tags  = { "kubernetes.io/role/elb" = 1 }
  private_subnet_tags = { "kubernetes.io/role/internal-elb" = 1 }
}
```

### 🧪 Practical — Find who's being blocked (Flow Logs in CloudWatch Logs Insights)

```
fields @timestamp, srcAddr, dstAddr, dstPort, action
| filter action = "REJECT" and dstPort = 5432
| stats count(*) as hits by srcAddr
| sort hits desc
| limit 20
```

### 🎯 Interview questions

**Q1. An EC2 instance in a private subnet can't reach the internet. Debug it.**
Check, in order: route table of the subnet has `0.0.0.0/0 → NAT GW`; NAT GW is in a *public* subnet whose route table points to the IGW; NAT has an Elastic IP; security group outbound rules; NACL outbound **and** inbound ephemeral ports (1024–65535) for return traffic; DNS resolution (`enableDnsSupport`); a Network Firewall in the path. Reachability Analyzer automates this check.

**Q2. NAT Gateway costs are huge. How do you reduce them?**
Add gateway endpoints for S3 and DynamoDB (free), interface endpoints for heavy AWS API traffic (ECR, CloudWatch, STS, Secrets Manager), pull container images via ECR pull-through cache, avoid cross-AZ NAT traffic (one NAT per AZ with AZ-local routes), and inspect flow logs to find the top talkers.

**Q3. How do you plan CIDRs for 200 VPCs across an enterprise?**
Central IP plan with AWS VPC IPAM (pools per region/environment), non-overlapping with on-prem, sized for growth (EKS needs lots of IPs — consider secondary non-routable CIDRs like 100.64.0.0/10 for pods), and allocation automated in the account vending process.

---

## 6.2 Security Groups & NACLs

### In plain words
- **Security group** = a bodyguard for each resource (attached to the ENI). It remembers who it let in and automatically lets the reply out (**stateful**). Only *allow* rules.
- **NACL** = a checkpoint at the subnet boundary. It checks every packet both ways independently (**stateless**). Allow *and* deny rules, evaluated by rule number.

| | Security Group | NACL |
|---|---|---|
| Level | ENI / instance | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and deny, numbered order |
| Default | Deny all inbound, allow all outbound | Default NACL allows all |
| Best use | Primary micro-segmentation | Coarse subnet guardrails, quick IP blocks |

**Pro pattern:** reference security groups instead of CIDRs — "DB accepts 5432 only from the app SG". Instances can come and go without rule changes.

### 🧪 Practical — SG chaining (ALB → app → DB)

```hcl
resource "aws_security_group" "alb" {
  name   = "alb"
  vpc_id = module.vpc.vpc_id
  ingress {
    from_port       = 443
    to_port         = 443
    protocol        = "tcp"
    prefix_list_ids = [data.aws_ec2_managed_prefix_list.cloudfront.id]   # only CloudFront
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_security_group" "app" {
  name   = "app"
  vpc_id = module.vpc.vpc_id
  ingress {
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_security_group" "db" {
  name   = "db"
  vpc_id = module.vpc.vpc_id
  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id]
  }
}
```

### 🎯 Interview questions

**Q1. You need to block one malicious IP hitting your ALB right now. SG or NACL?**
Security groups can't deny. Use a NACL deny rule on the public subnets (quick), or better a WAF IP set block rule on the ALB/CloudFront (layer 7, logged, central). Long term, WAF managed IP reputation lists and rate-based rules.

**Q2. Traffic works one way but replies are dropped. What's likely?**
A NACL missing the ephemeral port range for return traffic (stateless), or asymmetric routing through a firewall/NAT path.

**Q3. How do you manage security groups at scale across 100 accounts?**
AWS Firewall Manager to enforce baseline SGs and audit over-permissive rules (e.g. `0.0.0.0/0` on 22), shared SGs via RAM in shared VPCs, IaC only (no console edits), Config rules for drift.

---

## 6.3 ➕ VPC Connectivity: Endpoints, Peering, Transit Gateway, PrivateLink

| Option | What it does | Key points |
|---|---|---|
| **Gateway endpoint** | Private route to **S3 and DynamoDB** | Free, route table entry, endpoint policies |
| **Interface endpoint** (PrivateLink) | ENI with private IP for an AWS service (STS, ECR, SQS, Secrets Manager…) | Hourly + per-GB cost, private DNS, SG on endpoint |
| **PrivateLink endpoint service** | Expose *your* service (behind NLB/GWLB) to other VPCs/accounts privately | One-way, no CIDR overlap issues, scales to many consumers |
| **VPC peering** | Direct 1:1 VPC link | Non-transitive, no overlapping CIDRs, no bandwidth bottleneck |
| **Transit Gateway** | Regional hub for many VPCs and on-prem | Transitive routing via TGW route tables, segmentation, inter-region peering |
| **Site-to-Site VPN** | IPsec over internet to on-prem | Quick, ~1.25 Gbps per tunnel |
| **Direct Connect** | Dedicated private line to AWS | Consistent latency, high bandwidth; pair with VPN or second DX for HA |
| **Cloud WAN** | Global network managed by policy | For large multi-region networks |

### 🎯 Interview questions

**Q1. 50 VPCs need to talk to each other and to on-prem. Peering or Transit Gateway?**
Transit Gateway: hub-and-spoke, transitive routing, route tables for segmentation (prod can't reach dev, all can reach shared services), one DX/VPN attachment shared by all. Peering would need up to n(n−1)/2 connections and isn't transitive.

**Q2. A SaaS vendor wants to consume your API privately, and their CIDR overlaps yours.**
PrivateLink endpoint service behind an NLB. The consumer creates an interface endpoint in their VPC; traffic never routes between the networks, so overlapping CIDRs don't matter.

**Q3. How do you stop data exfiltration to personal S3 buckets from your VPC?**
S3 gateway endpoint with an endpoint policy allowing only your org's buckets (`aws:ResourceOrgID`), no direct internet path (egress via Network Firewall with domain allowlist), plus an RCP/bucket policies restricting access to your org's principals.

---

## 6.4 WAF

### In plain words
A **web application firewall** that inspects HTTP(S) requests at layer 7 and blocks attacks like SQL injection, XSS, bad bots and floods. Attach a **Web ACL** to CloudFront, ALB, API Gateway, AppSync, Cognito user pools, App Runner or Verified Access.

### Real-world example
On Diwali sale day, a bot army hammers the login API with credential stuffing. A rate-based rule blocks IPs above 300 requests per 5 minutes on `/login`, Bot Control challenges suspicious clients, and Account Takeover Prevention checks for stolen credentials.

### Key concepts
- **Web ACL → rules → actions** (Allow, Block, Count, CAPTCHA, Challenge). Default action Allow or Block.
- **AWS Managed Rules:** Core rule set (OWASP-style), Known bad inputs, SQLi, Linux/Windows/PHP, Amazon IP reputation, Anonymous IP list, Bot Control, Account Takeover Prevention (ATP), Account Creation Fraud Prevention (ACFP).
- **Custom rules:** IP sets, geo match, regex, size constraints, header/label matching.
- **Rate-based rules:** limit per IP (or per header, country, etc.) over a time window.
- **Labels:** one rule adds a label, later rules act on it.
- **Capacity (WCU)** per Web ACL. **Logging** to CloudWatch, S3 or Firehose.
- Always roll out new rules in **Count** mode first.

### 🧪 Practical — Web ACL with managed rules and a login rate limit (Terraform)

```hcl
resource "aws_wafv2_web_acl" "main" {
  name  = "prod-web-acl"
  scope = "CLOUDFRONT"            # CloudFront WAF must be created in us-east-1; use "REGIONAL" for ALB/API GW

  default_action { allow {} }

  rule {
    name     = "AWSCommon"
    priority = 10
    override_action { none {} }
    statement {
      managed_rule_group_statement {
        vendor_name = "AWS"
        name        = "AWSManagedRulesCommonRuleSet"
        rule_action_override {           # body size rule often breaks file uploads
          name = "SizeRestrictions_BODY"
          action_to_use { count {} }
        }
      }
    }
    visibility_config {
      sampled_requests_enabled   = true
      cloudwatch_metrics_enabled = true
      metric_name                = "common"
    }
  }

  rule {
    name     = "IPReputation"
    priority = 20
    override_action { none {} }
    statement {
      managed_rule_group_statement {
        vendor_name = "AWS"
        name        = "AWSManagedRulesAmazonIpReputationList"
      }
    }
    visibility_config {
      sampled_requests_enabled   = true
      cloudwatch_metrics_enabled = true
      metric_name                = "iprep"
    }
  }

  rule {
    name     = "LoginRateLimit"
    priority = 30
    action { block {} }
    statement {
      rate_based_statement {
        limit              = 300
        aggregate_key_type = "IP"
        scope_down_statement {
          byte_match_statement {
            search_string         = "/login"
            positional_constraint = "STARTS_WITH"
            field_to_match { uri_path {} }
            text_transformation {
              priority = 0
              type     = "LOWERCASE"
            }
          }
        }
      }
    }
    visibility_config {
      sampled_requests_enabled   = true
      cloudwatch_metrics_enabled = true
      metric_name                = "loginrate"
    }
  }

  visibility_config {
    sampled_requests_enabled   = true
    cloudwatch_metrics_enabled = true
    metric_name                = "prod-web-acl"
  }
}
```

### 🎯 Interview questions

**Q1. After enabling WAF, legitimate file uploads are blocked. What do you do?**
Check WAF logs/sampled requests for the terminating rule (often `SizeRestrictions_BODY` or a SQLi/XSS false positive on rich text). Override that specific rule to Count, or scope it down to exclude the upload path, then add a narrower custom rule. Always deploy new managed groups in Count mode first and review a few days of logs.

**Q2. WAF on CloudFront or on the ALB?**
CloudFront when you have it: blocks at the edge before traffic reaches your region, absorbs volume, cheaper origin load. ALB-level WAF for internal apps or when there's no CloudFront. Some teams run both (edge for volume, regional for app-specific rules).

**Q3. How would you protect an API from a scraping bot that rotates IPs?**
Rate limiting by a custom key (API key header, session cookie, JA3/JA4 fingerprint), Bot Control (targeted level) with Challenge/CAPTCHA, token-based client verification, and application-level anomaly detection. Pure IP-based rate limits fail against rotating residential proxies.

---

## 6.5 Shield

### In plain words
DDoS protection. **Shield Standard** is free and automatic for everyone, covering common network/transport-layer attacks (SYN floods, UDP reflection). **Shield Advanced** is a paid service (roughly $3,000/month per organisation with a 1-year commitment) adding enhanced detection, the **Shield Response Team (SRT)**, automatic application-layer mitigation with WAF, cost protection for scaling charges during attacks, and health-based detection.

### When to buy Shield Advanced
Public-facing, revenue-critical apps (banking, e-commerce, gaming, media) that would lose significant money per minute of downtime, or regulated businesses that need DDoS SLAs and expert support.

### 🎯 Interview questions

**Q1. How do you design an app to survive a large DDoS attack?**
Minimise attack surface (only CloudFront/GA public; everything else private), absorb at the edge (CloudFront, Route 53, GA all have huge capacity and Shield), WAF rate-based rules and managed rules for L7 floods, auto scaling behind the edge, Shield Advanced with SRT engagement and proactive health-based detection, and a tested runbook.

**Q2. What does Shield Advanced give you that WAF doesn't?**
Attack visibility and detection tuned to your traffic baseline, 24×7 SRT that can write WAF rules for you during an attack, automatic L7 mitigation, cost protection credits, and WAF included at no extra charge for protected resources.

---

## 6.6 Network Firewall

### In plain words
A managed, stateful **network firewall** for your VPCs that inspects traffic at layers 3–7: allow/deny by IP and port, filter by domain name (SNI/Host), and run **Suricata-compatible** IDS/IPS rules. It's where you control **egress** ("pods may only call `*.stripe.com` and `*.amazonaws.com`") and east-west traffic between VPCs.

### Real-world example
A bank must prove that workloads can only reach approved external domains. All VPCs route internet-bound traffic through a central **inspection VPC** (via Transit Gateway) where Network Firewall enforces a domain allowlist and logs every flow.

### Key concepts
- **Firewall → firewall policy → rule groups** (stateless first, then stateful).
- **Stateful rule types:** domain lists, 5-tuple rules, Suricata rules. Strict rule ordering recommended.
- **Deployment models:** distributed (firewall in each VPC) or centralised inspection VPC with TGW (enable **appliance mode** on the TGW attachment to keep flows symmetric).
- **TLS inspection** (decrypt/re-encrypt) when you need payload visibility.
- Logging: alert and flow logs to S3, CloudWatch or Firehose.

| | Security Group | NACL | Network Firewall | WAF |
|---|---|---|---|---|
| Layer | 3–4 | 3–4 | 3–7 | 7 (HTTP) |
| Scope | ENI | Subnet | VPC / central | CloudFront/ALB/API GW |
| Domain filtering | ❌ | ❌ | ✅ | Host header only |
| IDS/IPS | ❌ | ❌ | ✅ | ❌ |

### 🧪 Practical — Egress domain allowlist (Terraform)

```hcl
resource "aws_networkfirewall_rule_group" "egress_allow" {
  name     = "egress-domain-allowlist"
  type     = "STATEFUL"
  capacity = 100
  rule_group {
    rules_source {
      rules_source_list {
        generated_rules_type = "ALLOWLIST"
        target_types         = ["TLS_SNI", "HTTP_HOST"]
        targets              = [".amazonaws.com", ".stripe.com", ".github.com", "login.microsoftonline.com"]
      }
    }
  }
}
```

A Suricata rule example (alert on outbound SSH to anywhere):

```
alert tcp $HOME_NET any -> $EXTERNAL_NET 22 (msg:"Outbound SSH detected"; flow:to_server,established; sid:1000001; rev:1;)
```

### 🎯 Interview questions

**Q1. How do you implement centralised egress inspection for 80 VPCs?**
Spoke VPCs have default routes to Transit Gateway. TGW routes `0.0.0.0/0` to an inspection VPC attachment (appliance mode on). Inspection VPC routes traffic through Network Firewall endpoints in each AZ, then to NAT Gateways and the IGW in an egress VPC. Return traffic follows the same path. Policies managed centrally via Firewall Manager.

**Q2. Network Firewall vs WAF vs Security Groups — how do they fit together?**
Defence in depth: WAF filters HTTP attacks at the edge/ALB; security groups micro-segment each resource; Network Firewall controls VPC-level egress/east-west with domain filtering and IDS/IPS. They're layers, not alternatives.

**Q3. Why does Network Firewall need symmetric routing?**
It's stateful — it must see both directions of a flow. If the return path takes a different AZ's firewall endpoint, the flow is dropped. TGW appliance mode and AZ-aware route tables keep flows symmetric.

---

# Part 7 ➕ — IAM Foundations & Policy Evaluation

You can't reason about SCPs, permission boundaries or trust policies without a crisp model of how AWS decides "allow" or "deny". Interviewers love this.

### In plain words
- **Principal** = who (user, role, AWS service, federated identity).
- **Action** = what (`s3:GetObject`).
- **Resource** = on what (`arn:aws:s3:::invoices/*`).
- **Condition** = when/how (`aws:SourceIp`, `aws:PrincipalOrgID`, MFA present, tags match).

**Roles over users:** humans federate via SSO into roles; workloads use roles (instance profiles, task roles, Pod Identity, Lambda execution roles). Long-lived access keys are a last resort.

### The policy types

| Policy | Attached to | Grants? | Purpose |
|---|---|---|---|
| Identity-based | User, group, role | ✅ | What this identity can do |
| Resource-based | S3 bucket, KMS key, SQS queue, role trust policy… | ✅ | Who can access this resource (can be cross-account) |
| **Permission boundary** | User or role | ❌ (limits only) | Maximum permissions an identity can ever have |
| **SCP** (Organizations) | Root, OU, account | ❌ (limits only) | Maximum permissions for **principals** in member accounts |
| **RCP** (Organizations) | Root, OU, account | ❌ (limits only) | Maximum permissions on **resources** in member accounts |
| Session policy | Passed in AssumeRole | ❌ (limits only) | Narrow a single session |
| ACLs | S3 (legacy) | ✅ | Avoid; disable with Object Ownership |

### Evaluation logic (single account)

```
1. Is there an explicit DENY anywhere (any policy type)?           → DENY
2. Does an SCP allow it? (and RCP for supported services)          → if not, DENY
3. Does a resource-based policy allow it?                          → can ALLOW (same account)
4. Does an identity-based policy allow it?                         → needed otherwise
5. Does the permission boundary (if set) allow it?                 → if not, DENY
6. Does the session policy (if used) allow it?                     → if not, DENY
Default                                                             → implicit DENY
```

**Effective permissions = intersection** of identity policy ∩ boundary ∩ SCP ∩ session policy (∩ RCP on the resource side), unless a resource policy grants directly within the same account.

**Cross-account:** both sides must allow — the caller's identity policy (and its SCPs/boundary) **and** the resource policy (or the target role's trust policy).

### 🧪 Practical — Check what a principal can really do

```bash
aws sts get-caller-identity
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/app-role \
  --action-names s3:GetObject s3:PutObject \
  --resource-arns arn:aws:s3:::invoices/2026/report.pdf
# IAM Access Analyzer: find resources shared outside your org, unused permissions, and generate least-privilege policies from CloudTrail
aws accessanalyzer list-findings --analyzer-arn $ANALYZER_ARN
```

### 🎯 Interview questions

**Q1. A user has `AdministratorAccess` but gets AccessDenied on `s3:PutObject`. List the possible causes.**
An SCP or RCP denying it (region restriction, required encryption), a permission boundary not including S3, an explicit deny in the bucket policy (e.g. requires `aws:SecureTransport` or KMS encryption header), a KMS key policy that doesn't allow the role, S3 Block Public Access/Object Ownership settings, a session policy, or a VPC endpoint policy. The error message often now says which policy type denied it.

**Q2. How do you give developers freedom to create IAM roles for their Lambdas without letting them escalate privileges?**
Allow `iam:CreateRole`/`iam:PutRolePolicy` only with the condition `iam:PermissionsBoundary = arn:...:policy/DevBoundary`, deny removing or changing the boundary, and deny editing the boundary policy itself. See Part 8 for the full policy.

**Q3. What's the confused deputy problem and how does AWS solve it?**
A third party (the deputy) with access to many customers' accounts is tricked into acting on your account by another customer. Fix: an `sts:ExternalId` condition in the trust policy for third parties, and `aws:SourceArn` / `aws:SourceAccount` conditions in resource policies for AWS services.

**Q4. How do you implement ABAC?**
Tag principals (e.g. `team=payments` as a session tag from the IdP or Pod Identity) and resources, then write policies with conditions like `aws:ResourceTag/team = ${aws:PrincipalTag/team}`. One policy scales across teams without per-team policies.

---

# Part 8 — AWS Organizations

### In plain words
AWS Organizations groups many AWS accounts under one **management account** so you can apply **guardrails, consolidated billing and central services** to all of them.

**Analogy:** A company HQ with many branch offices. HQ sets rules every branch must follow (SCPs), every branch keeps its own staff and budget (accounts), and departments are grouped into divisions (OUs).

**Why multi-account?** The AWS account is the strongest isolation boundary: blast radius, separate quotas, clean billing per team/environment, simpler IAM.

### Recommended OU structure

```
Root
├── Security        (Log Archive, Audit/Security Tooling)
├── Infrastructure  (Network hub, Shared Services, CI/CD)
├── Workloads
│   ├── Prod
│   └── NonProd    (Dev, QA, Staging)
├── Sandbox         (experiments, budget limits)
├── Policy Staging  (test SCPs before rollout)
└── Suspended       (closed / quarantined accounts, deny-all SCP)
```

### Organization policy types
- **SCPs** — max permissions for IAM principals in member accounts.
- **RCPs** — max permissions on resources in member accounts (S3, STS, KMS, SQS, Secrets Manager, and a growing list).
- **Declarative policies** — enforce service configuration baselines (e.g. block public AMI sharing, enforce IMDSv2 defaults) that persist even as APIs change.
- **Tag policies, backup policies, AI services opt-out policies, chatbot policies.**
- **Delegated administrator** — let a security account run GuardDuty, Security Hub, Config, IAM Access Analyzer, Identity Center for the whole org instead of the management account.

---

## 8.1 Service Control Policies (SCPs)

### In plain words
An SCP is a **fence**. It never grants permissions; it defines the maximum that IAM policies inside an account can grant. Even the account's root user is fenced.

### Rules to remember
- SCPs **don't affect the management account**. (So run no workloads there.)
- They don't restrict **service-linked roles**.
- `FullAWSAccess` is attached by default; removing it without an allow-list makes everything denied.
- Two strategies: **deny list** (keep FullAWSAccess, add targeted denies — most common) vs **allow list** (replace FullAWSAccess with explicit allows — strict but high maintenance).
- Inheritance: an action must be allowed at **every level** from root to account; a deny anywhere wins.
- Limits: up to 5 SCPs attached per root/OU/account, max ~5,120 characters per policy.

### 🧪 Practical — A baseline SCP set

**1. Deny regions outside India/Singapore, except global services**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyOutsideApprovedRegions",
    "Effect": "Deny",
    "NotAction": [
      "iam:*", "organizations:*", "sts:*", "route53:*", "route53domains:*",
      "cloudfront:*", "waf:*", "wafv2:*", "shield:*", "globalaccelerator:*",
      "support:*", "budgets:*", "ce:*", "health:*", "sso:*", "identitystore:*",
      "account:*", "trustedadvisor:*", "acm:*", "kms:*"
    ],
    "Resource": "*",
    "Condition": {
      "StringNotEquals": { "aws:RequestedRegion": ["ap-south-1", "ap-southeast-1"] },
      "ArnNotLike": { "aws:PrincipalArn": ["arn:aws:iam::*:role/OrgBreakGlassRole"] }
    }
  }]
}
```

> `acm` and `kms` are in the exemption list because CloudFront needs certificates (and sometimes keys) in us-east-1. Tune the list to your needs and test in the Policy Staging OU first.

**2. Protect security services and the org itself**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtectSecurityServices",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging", "cloudtrail:DeleteTrail", "cloudtrail:UpdateTrail",
        "config:StopConfigurationRecorder", "config:DeleteConfigurationRecorder",
        "guardduty:DeleteDetector", "guardduty:DisassociateFromMasterAccount",
        "securityhub:DisableSecurityHub", "access-analyzer:DeleteAnalyzer"
      ],
      "Resource": "*",
      "Condition": { "ArnNotLike": { "aws:PrincipalArn": "arn:aws:iam::*:role/SecurityAdminRole" } }
    },
    {
      "Sid": "DenyLeavingOrg",
      "Effect": "Deny",
      "Action": "organizations:LeaveOrganization",
      "Resource": "*"
    },
    {
      "Sid": "DenyRootUser",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": { "StringLike": { "aws:PrincipalArn": "arn:aws:iam::*:root" } }
    }
  ]
}
```

**3. Prevent creating long-lived IAM users and access keys (force SSO)**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "NoIamUsersOrKeys",
    "Effect": "Deny",
    "Action": ["iam:CreateUser", "iam:CreateAccessKey", "iam:CreateLoginProfile"],
    "Resource": "*",
    "Condition": { "ArnNotLike": { "aws:PrincipalArn": "arn:aws:iam::*:role/OrgBreakGlassRole" } }
  }]
}
```

```bash
aws organizations create-policy --name deny-regions --type SERVICE_CONTROL_POLICY \
  --description "Allow only ap-south-1 and ap-southeast-1" --content file://deny-regions.json
aws organizations attach-policy --policy-id p-abc123 --target-id ou-xxxx-workloads
```

---

## 8.2 Resource Control Policies (RCPs)

### In plain words
SCPs fence **who inside your org** can do what. RCPs fence **your resources** — what *anyone*, including outsiders, can do to them. Together they build a **data perimeter**.

### 🧪 Practical — Only principals from my org can access my S3 buckets

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "EnforceOrgIdentities",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": "*",
    "Condition": {
      "StringNotEqualsIfExists": { "aws:PrincipalOrgID": "o-abc123xyz" },
      "BoolIfExists": { "aws:PrincipalIsAWSService": "false" }
    }
  }]
}
```

> RCPs apply even if someone accidentally writes a public bucket policy. Test carefully: legitimate third parties (a vendor's account, CloudFront via OAC) need explicit exceptions.

---

## 8.3 Permission Boundaries

### In plain words
A permission boundary is a **ceiling attached to one IAM user or role**. Whatever policies that role gets, it can never exceed the boundary.

**Analogy:** A company credit card with a spending limit. Your manager can approve any expense, but the card simply won't go above ₹50,000.

### SCP vs Permission Boundary

| | SCP | Permission boundary |
|---|---|---|
| Scope | Whole account/OU | One user or role |
| Managed by | Org/cloud platform team | Account admins / platform team |
| Typical use | Org-wide guardrails | Safe delegation of IAM to developers |

### 🧪 Practical — Let developers create roles safely

**The boundary policy (`DevBoundary`)** — the ceiling for any role developers create:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAppServices",
      "Effect": "Allow",
      "Action": ["s3:*", "dynamodb:*", "sqs:*", "sns:*", "logs:*", "xray:*", "lambda:*", "events:*"],
      "Resource": "*"
    },
    {
      "Sid": "NoIamEscalation",
      "Effect": "Deny",
      "Action": ["iam:*", "organizations:*", "account:*"],
      "Resource": "*"
    }
  ]
}
```

**The developer's own policy** — they can create roles *only* with the boundary attached and can't remove it:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CreateRolesOnlyWithBoundary",
      "Effect": "Allow",
      "Action": ["iam:CreateRole", "iam:PutRolePolicy", "iam:AttachRolePolicy", "iam:PutRolePermissionsBoundary"],
      "Resource": "arn:aws:iam::111122223333:role/app-*",
      "Condition": {
        "StringEquals": { "iam:PermissionsBoundary": "arn:aws:iam::111122223333:policy/DevBoundary" }
      }
    },
    {
      "Sid": "ManageAppRolesWithoutChangingBoundary",
      "Effect": "Allow",
      "Action": ["iam:GetRole", "iam:ListRolePolicies", "iam:DeleteRole", "iam:DeleteRolePolicy", "iam:DetachRolePolicy", "iam:TagRole", "iam:PassRole"],
      "Resource": "arn:aws:iam::111122223333:role/app-*"
    },
    {
      "Sid": "NeverRemoveOrEditBoundary",
      "Effect": "Deny",
      "Action": ["iam:DeleteRolePermissionsBoundary", "iam:CreatePolicyVersion", "iam:DeletePolicy", "iam:SetDefaultPolicyVersion"],
      "Resource": [
        "arn:aws:iam::111122223333:role/*",
        "arn:aws:iam::111122223333:policy/DevBoundary"
      ]
    }
  ]
}
```

---

## 8.4 Trust Policies

### In plain words
Every IAM role has two sides:
- **Trust policy** — *who is allowed to become this role* (`sts:AssumeRole*`).
- **Permission policies** — *what the role can do once assumed*.

**Analogy:** A hotel room. The trust policy is the guest list at reception (who gets a key card). The permission policy is which floors that key card opens.

### 🧪 Practical — The trust policies you will write most often

**1. AWS service (Lambda) assuming a role**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "lambda.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

**2. Cross-account: CI/CD account deploys into prod account (restricted to the org)**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::222233334444:role/cicd-deployer" },
    "Action": ["sts:AssumeRole", "sts:TagSession"],
    "Condition": { "StringEquals": { "aws:PrincipalOrgID": "o-abc123xyz" } }
  }]
}
```

**3. Third-party SaaS (e.g. monitoring vendor) with External ID**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::999988887777:root" },
    "Action": "sts:AssumeRole",
    "Condition": { "StringEquals": { "sts:ExternalId": "acme-7f3c9a1e" } }
  }]
}
```

**4. GitHub Actions via OIDC (only main branch of one repo)**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
      "StringLike":   { "token.actions.githubusercontent.com:sub": "repo:acme/orders-service:ref:refs/heads/main" }
    }
  }]
}
```

**5. EKS Pod Identity**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "pods.eks.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession"]
  }]
}
```

**6. EKS IRSA (OIDC per cluster)**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::111122223333:oidc-provider/oidc.eks.ap-south-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "oidc.eks.ap-south-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE:sub": "system:serviceaccount:orders:orders-sa",
        "oidc.eks.ap-south-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE:aud": "sts.amazonaws.com"
      }
    }
  }]
}
```

```bash
# Test a cross-account assume
aws sts assume-role --role-arn arn:aws:iam::333344445555:role/deployer --role-session-name test
```

> ⚠️ A trust policy with `"Principal": {"AWS": "arn:aws:iam::<acct>:root"}` means "any principal in that account **whose own IAM policies allow it**" — not just the root user.

---

## 8.5 Permission Sets (IAM Identity Center)

### In plain words
**IAM Identity Center** (formerly AWS SSO) is the front door for humans: one login (usually through your corporate IdP like Entra ID or Okta) into many AWS accounts.

A **permission set** is a **template of permissions**. When you assign "group `platform-admins` + permission set `AdminAccess` + account `prod-123`", Identity Center creates an IAM role in that account (named like `AWSReservedSSO_AdminAccess_abc123`) with the template's policies, and a trust policy that only Identity Center can use.

**Analogy:** Permission sets are job descriptions ("Read-only auditor", "Developer", "DBA"). Assignments say "Priya's team holds the Developer job in the payments-dev account".

### What a permission set can contain
- AWS managed policies, customer managed policy *references* (policy must exist with the same name in each target account), inline policy, a permissions boundary, and session duration (1–12 hours).

### 🧪 Practical — Permission set + assignment (Terraform)

```hcl
data "aws_ssoadmin_instances" "this" {}

locals {
  sso_instance_arn  = tolist(data.aws_ssoadmin_instances.this.arns)[0]
  identity_store_id = tolist(data.aws_ssoadmin_instances.this.identity_store_ids)[0]
}

resource "aws_ssoadmin_permission_set" "developer" {
  name             = "Developer"
  instance_arn     = local.sso_instance_arn
  session_duration = "PT8H"
}

resource "aws_ssoadmin_managed_policy_attachment" "dev_poweruser" {
  instance_arn       = local.sso_instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.developer.arn
  managed_policy_arn = "arn:aws:iam::aws:policy/PowerUserAccess"
}

resource "aws_ssoadmin_permission_set_inline_policy" "dev_deny" {
  instance_arn       = local.sso_instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.developer.arn
  inline_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Deny"
      Action   = ["rds:DeleteDBCluster", "rds:DeleteDBInstance", "dynamodb:DeleteTable"]
      Resource = "*"
    }]
  })
}

# The group is synced from Entra ID via SCIM
data "aws_identitystore_group" "payments_devs" {
  identity_store_id = local.identity_store_id
  alternate_identifier {
    unique_attribute {
      attribute_path  = "DisplayName"
      attribute_value = "aws-payments-developers"
    }
  }
}

resource "aws_ssoadmin_account_assignment" "payments_dev" {
  instance_arn       = local.sso_instance_arn
  permission_set_arn = aws_ssoadmin_permission_set.developer.arn
  principal_id       = data.aws_identitystore_group.payments_devs.group_id
  principal_type     = "GROUP"
  target_id          = "123456789012"     # payments-dev account
  target_type        = "AWS_ACCOUNT"
}
```

```bash
aws configure sso          # one-time profile setup
aws sso login --profile payments-dev
aws s3 ls --profile payments-dev
```

### 🎯 Interview questions — Organizations, SCP, boundaries, trust, permission sets

**Q1. Explain the difference between SCP, RCP, permission boundary, identity policy and trust policy in one minute.**
Identity policy: what an identity *can* do. Trust policy: who can *become* a role. Permission boundary: the max one identity can ever do (delegation safety). SCP: the max any principal in an account/OU can do (org guardrail). RCP: the max anyone can do to resources in an account/OU (data perimeter). Only identity and resource policies grant; boundaries, SCPs and RCPs only restrict.

**Q2. An SCP denies `ec2:RunInstances` outside ap-south-1, but someone launched an instance in us-east-1. How?**
They did it from the **management account** (SCPs don't apply there), or the principal matched an exemption condition (break-glass role), or the SCP was attached to a different OU than the account, or the action was performed by a service-linked role. Check CloudTrail for the principal and account.

**Q3. Does an SCP `Allow` grant permissions?**
No. SCPs only define what's *available*. A principal still needs an identity-based (or resource-based) policy granting the action.

**Q4. How do you safely roll out a new SCP to 300 accounts?**
Write it as code, run IAM Access Analyzer policy validation, attach to a Policy Staging OU with test accounts, check CloudTrail for `AccessDenied` events from the new policy for a few days, then attach to lower OUs, then prod. Keep a break-glass role exemption and a documented rollback.

**Q5. What happens to permission sets when you add a new account?**
Nothing automatically. You must create an account assignment (group + permission set + account), ideally automated in your account vending (AFT customizations or a Terraform module triggered on account creation). Customer-managed policies referenced by the permission set must exist in that new account first.

**Q6. How do you give the security team read-only access to all 300 accounts without managing 300 assignments manually?**
Assign the `SecurityAudit`/`ReadOnly` permission set to the security group for all accounts via Terraform `for_each` over `aws_organizations_organization.accounts`, or at OU level via automation. Combine with a delegated admin security account for GuardDuty/Security Hub aggregation.

**Q7. A developer can't assume a cross-account role. What do you check?**
Target role's trust policy (correct principal ARN, conditions like ExternalId/PrincipalOrgID/MFA), the caller's identity policy allows `sts:AssumeRole` on that ARN, SCPs on *both* accounts, permission boundary on the caller, and session duration limits (role chaining caps sessions at 1 hour).

---

# Part 9 — AWS Control Tower

### In plain words
Control Tower is an **opinionated, automated way to set up and govern a multi-account AWS environment** (a *landing zone*) following AWS best practices. It sits on top of Organizations, IAM Identity Center, CloudTrail, Config, Service Catalog and CloudFormation StackSets.

**Analogy:** Organizations gives you land and fences. Control Tower is a builder who lays out the township: roads, CCTV, gates, building rules and a form to request a new house — built the same way every time.

### What it sets up
- **Management account** (where Control Tower runs).
- **Log Archive account** — central, immutable CloudTrail and Config logs.
- **Audit account** — security team's cross-account access, notifications, often the delegated admin for security services.
- **OUs** (Security + one or more workload OUs), org-level CloudTrail, Config aggregation, optional IAM Identity Center setup, region deny settings.

### Controls (formerly "guardrails")

| Type | How it's implemented | Example |
|---|---|---|
| **Preventive** | SCPs / RCPs / declarative policies | Disallow changes to CloudTrail; deny regions |
| **Detective** | AWS Config rules | Detect S3 buckets without encryption, unrestricted SSH |
| **Proactive** | CloudFormation Hooks (block before resources are created) | Require encryption on new RDS instances |

Guidance levels: **mandatory** (always on), **strongly recommended**, **elective**. Controls are enabled per OU.

### Account Factory options

| Option | How | Best for |
|---|---|---|
| Console Account Factory | Service Catalog product | Small orgs |
| **AFT (Account Factory for Terraform)** | GitOps: commit an account request to a repo → pipeline creates the account and applies Terraform customizations | Terraform shops (most enterprises) |
| **CfCT (Customizations for Control Tower)** | CloudFormation/SCP baselines applied via pipeline on lifecycle events | CloudFormation shops |
| Account Factory Customization (AFC) | Service Catalog blueprints applied at creation | Light customization |

### 🧪 Practical — AFT account request

AFT uses four repositories: `aft-account-request`, `aft-global-customizations` (applied to every account), `aft-account-customizations` (per account type) and `aft-account-provisioning-customizations`.

```hcl
# aft-account-request/terraform/payments-prod.tf
module "payments_prod" {
  source = "./modules/aft-account-request"

  control_tower_parameters = {
    AccountEmail              = "aws+payments-prod@acme.com"
    AccountName               = "payments-prod"
    ManagedOrganizationalUnit = "Workloads/Prod"
    SSOUserEmail              = "cloud-platform@acme.com"
    SSOUserFirstName          = "Cloud"
    SSOUserLastName           = "Platform"
  }

  account_tags = {
    team        = "payments"
    environment = "prod"
    cost-center = "CC-1042"
  }

  account_customizations_name = "prod-baseline"   # folder in aft-account-customizations
  change_management_parameters = {
    change_requested_by = "Platform Team"
    change_reason       = "New payments production account"
  }
}
```

Merge the PR → AFT pipeline vends the account into `Workloads/Prod`, applies global baselines (e.g. IAM password policy, default EBS encryption, VPC from IPAM, SSO assignments) and the `prod-baseline` customizations.

### Landing zone setup — high-level steps
1. Use a fresh management account (no workloads), enable MFA on root, set billing alerts.
2. Choose home region and governed regions; enable region deny.
3. Provide emails for Log Archive and Audit accounts; set log retention; choose KMS encryption.
4. Decide on Identity Center (or bring your own IdP setup) and connect Entra ID (Part 10).
5. Create OUs and enable controls per OU.
6. Set up AFT in a dedicated AFT management account.
7. Enroll existing accounts (they need the `AWSControlTowerExecution` role; fix conflicting Config recorders/trails first).

### ⚠️ Gotchas
- **Drift:** moving accounts between OUs outside Control Tower, editing Control Tower–managed SCPs, or deleting its roles causes drift. Fix via "Re-register OU" or landing zone repair.
- Control Tower–managed SCPs count towards the 5-SCPs-per-target limit.
- Updating the landing zone version can update baseline stacks in all accounts — plan it like a change.
- Enrolling an account that already has its own Config recorder or org-conflicting trail fails until cleaned up.

### 🎯 Interview questions

**Q1. Control Tower vs plain Organizations with your own Terraform?**
Control Tower gives a supported, best-practice baseline quickly (log archive, audit, controls library, account vending, drift detection) and AWS keeps evolving it. Plain Organizations + Terraform gives full control but you build and maintain everything (Config aggregation, trails, controls, vending). Many enterprises use Control Tower for the foundation and AFT/Terraform for everything on top.

**Q2. Preventive vs detective vs proactive controls — give an example of each.**
Preventive: SCP denying CloudTrail deletion. Detective: Config rule flagging security groups with `0.0.0.0/0` on port 22. Proactive: CloudFormation Hook rejecting an S3 bucket without encryption before it's created.

**Q3. How does AFT work end to end?**
A Git commit to the account-request repo triggers a pipeline in the AFT management account. It calls Control Tower Account Factory to vend the account, then runs Terraform pipelines per account for provisioning customizations (e.g. Step Functions to register in CMDB), global customizations, and account-specific customizations, storing state per account.

**Q4. What problems have you seen running Control Tower at scale?**
Drift from manual OU moves; SCP limits per target; slow landing zone updates across many accounts; enrolment failures due to existing Config/CloudTrail; Account Factory quotas (accounts are provisioned serially); and the need for clear ownership between the platform team and Control Tower-managed resources.

**Q5. How do you give each new account a VPC that's connected to the network hub automatically?**
In AFT global/account customizations: allocate a CIDR from VPC IPAM, create the VPC with standard subnets, attach to the shared Transit Gateway (shared via RAM, auto-accept or approval Lambda), associate Route 53 Resolver rules and private hosted zones, and propagate routes in the right TGW route table for the account's environment.

---

# Part 10 — OIDC & SAML with AWS

### In plain words
Both are standards for **federation**: logging in with an identity from somewhere else (Entra ID, Okta, Google, GitHub) instead of creating users in AWS.

| | **SAML 2.0** | **OpenID Connect (OIDC)** |
|---|---|---|
| Built on | XML, signed assertions | OAuth 2.0, JSON Web Tokens (JWT) |
| Born for | Enterprise browser SSO | Modern web, mobile, APIs, machine-to-machine |
| Token | SAML assertion (XML) via browser POST | ID token (JWT) + access token |
| Typical AWS use | Workforce SSO into console/CLI (Identity Center or IAM SAML provider) | CI/CD (GitHub Actions, GitLab, Azure DevOps), EKS IRSA, customer apps via Cognito, ALB auth, API Gateway JWT authorizers |
| STS API | `AssumeRoleWithSAML` | `AssumeRoleWithWebIdentity` |

**Analogy:** Both are like showing a government ID card issued by someone else. SAML is the old laminated card checked at the office reception. OIDC is the digital ID on your phone that apps can scan.

**Key terms:**
- **IdP (Identity Provider):** who authenticates the user (Entra ID).
- **SP / RP (Service Provider / Relying Party):** who trusts the IdP (AWS).
- **Claims / attributes:** facts in the token (email, groups, roles).
- **SCIM:** a separate protocol to **provision** users and groups automatically (SAML/OIDC handle *login*, SCIM handles *sync*).

### How SAML login to AWS works

```
User ──► AWS access portal (Identity Center)  or  IdP-initiated app tile
     ──► redirected to Entra ID (login + MFA + Conditional Access)
     ──► Entra posts a signed SAML assertion back to AWS
     ──► AWS validates signature → user picks account + permission set
     ──► STS issues temporary credentials (role session) → Console / CLI
```

### How OIDC federation from GitHub Actions works

```
GitHub workflow (permissions: id-token: write)
  ──► GitHub OIDC provider issues a JWT (iss = token.actions.githubusercontent.com,
       aud = sts.amazonaws.com, sub = repo:acme/orders:ref:refs/heads/main)
  ──► AWS STS AssumeRoleWithWebIdentity checks: issuer registered as IAM OIDC provider?
       aud/sub match the role's trust policy?
  ──► Temporary credentials (≤ 1 hour by default) → deploy. No stored AWS keys.
```

### Where you'll see each in AWS

| Scenario | Mechanism |
|---|---|
| Employees log into AWS console/CLI | Identity Center + Entra ID (SAML for login, SCIM for user/group sync) |
| Legacy: direct federation per account | IAM SAML identity provider + roles with `AssumeRoleWithSAML` |
| GitHub/GitLab/Azure DevOps pipelines deploy to AWS | IAM OIDC provider + role trust policy |
| Pods access AWS (IRSA) | Cluster's OIDC issuer registered in IAM |
| Customers log into your app | Amazon Cognito (supports SAML and OIDC IdPs) or your own OIDC IdP |
| Protect an internal web app without code changes | ALB `authenticate-oidc` action |
| API authorization | API Gateway HTTP API JWT authorizer, or Istio `RequestAuthentication` (Part 12) |
| `kubectl` with corporate identity | Identity Center role → EKS access entry, or EKS OIDC identity provider config |

### 🧪 Practical 1 — Connect Entra ID to IAM Identity Center (SAML + SCIM)

1. **AWS:** Identity Center → Settings → Identity source → *Change to External identity provider*. Download the **AWS SAML metadata** (ACS URL + issuer URL).
2. **Entra:** Enterprise applications → New → gallery app **"AWS IAM Identity Center"** → Single sign-on → SAML → upload the AWS metadata. Download Entra's **Federation Metadata XML**.
3. **AWS:** upload Entra's metadata as the IdP metadata. Save.
4. **AWS:** Identity Center → Settings → *Enable automatic provisioning* → copy the **SCIM endpoint** and **access token**.
5. **Entra:** the same enterprise app → Provisioning → Automatic → paste tenant URL + secret token → test → set scope to *assigned users and groups* → start provisioning.
6. **Entra:** assign groups (e.g. `aws-payments-developers`) to the app. They appear in Identity Center within minutes.
7. **AWS:** assign groups to accounts with permission sets (Terraform in Part 8.5).
8. Test: user opens the AWS access portal URL → Entra login with MFA → sees allowed accounts and roles.

> Tips: SCIM token expires (typically after one year) — set a reminder or provisioning silently stops. Nested groups aren't synced by SCIM; use flat groups. Use Entra Conditional Access to enforce MFA/compliant devices for AWS.

### 🧪 Practical 2 — GitHub Actions → AWS with OIDC (Terraform + workflow)

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
  # thumbprint_list is optional with recent AWS provider versions; AWS validates GitHub's certificate via its trusted CA store
}

resource "aws_iam_role" "gha_deploy" {
  name = "gha-orders-deploy"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = aws_iam_openid_connect_provider.github.arn }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = { "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com" }
        StringLike   = { "token.actions.githubusercontent.com:sub" = "repo:acme/orders-service:ref:refs/heads/main" }
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ecr_push" {
  role       = aws_iam_role.gha_deploy.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPowerUser"
}
```

```yaml
# .github/workflows/deploy.yml
name: build
on: { push: { branches: [main] } }
permissions:
  id-token: write      # required to request the OIDC token
  contents: read
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111122223333:role/gha-orders-deploy
          aws-region: ap-south-1
      - run: aws sts get-caller-identity
```

### 🧪 Practical 3 — Look inside a JWT

```bash
# Decode the payload of an ID/access token (header.payload.signature)
echo "$TOKEN" | cut -d. -f2 | tr '_-' '/+' | base64 -d 2>/dev/null | jq .
# Check: iss, aud, sub, exp, groups/roles claims
```

### ⚠️ Gotchas
- A GitHub OIDC trust policy with `sub` = `repo:acme/*` lets **any repo and branch in the org** (including forks' PR workflows in some setups) assume the role. Pin repo + branch or environment (`repo:acme/orders:environment:prod`).
- Entra v1 vs v2 tokens have different issuers (`https://sts.windows.net/<tenant>/` vs `https://login.microsoftonline.com/<tenant>/v2.0`). Mismatched issuer = every token rejected.
- Clock skew breaks SAML and JWT validation.
- Group claims can overflow in Entra when a user is in too many groups (the token then carries a link instead of groups). Use app roles or filter groups assigned to the application.

### 🎯 Interview questions

**Q1. SAML vs OIDC — when would you pick each?**
SAML for enterprise workforce SSO into SaaS/AWS console where it's the established standard and the IdP app exists in the gallery. OIDC for modern apps, mobile, APIs, single-page apps, and machine identities (CI/CD, Kubernetes). OIDC is lighter (JSON/JWT), works natively with OAuth 2.0 access tokens for APIs.

**Q2. How do you remove all long-lived AWS keys from CI/CD?**
Register the CI system's OIDC issuer as an IAM OIDC provider, create per-repo/per-environment roles with tight `sub` conditions, configure workflows to request ID tokens, delete stored access keys, and enforce with an SCP denying `iam:CreateAccessKey`. Use IAM Access Analyzer to right-size role permissions from CloudTrail.

**Q3. What's the difference between authentication federation (SAML/OIDC) and SCIM?**
SAML/OIDC prove *who you are at login time*. SCIM *provisions and deprovisions* users and groups ahead of time so that AWS knows them for assignments, and removes access when someone leaves.

**Q4. Walk me through what happens when a pod using IRSA calls S3.**
The kubelet mounts a projected service account token (a JWT signed by the cluster's OIDC issuer) into the pod. The AWS SDK reads `AWS_WEB_IDENTITY_TOKEN_FILE` and `AWS_ROLE_ARN` (injected by the EKS pod identity webhook), calls `AssumeRoleWithWebIdentity`. STS fetches the issuer's public keys from its discovery endpoint, validates signature, `aud` and `sub` against the role trust policy, and returns temporary credentials. The SDK refreshes them before expiry.

**Q5. A SAML login to AWS fails with "Your request included an invalid SAML response". What do you check?**
Expired/rotated IdP signing certificate not updated in AWS, clock skew, wrong ACS URL or audience, missing required attributes (`Role` and `RoleSessionName` for IAM SAML federation; `Subject` mapping for Identity Center), or a user not assigned to the enterprise app.

---

# Part 11 ➕ — KMS, Secrets, Observability & Disaster Recovery

## 11.1 KMS & Secrets Manager

- **KMS:** managed encryption keys. **Envelope encryption**: KMS encrypts a data key; the data key encrypts your data. Customer managed keys have **key policies** (a resource policy — the key policy must allow access, IAM alone isn't enough), grants, automatic rotation, multi-region keys.
- **Secrets Manager:** stores secrets with automatic rotation (RDS/Aurora native), cross-region replication, resource policies. **SSM Parameter Store:** cheaper for config and simple secrets (SecureString), no built-in rotation.

🎯 **Q. A Lambda gets `AccessDeniedException` from KMS while reading an encrypted S3 object, though its role has `s3:GetObject`.**
It also needs `kms:Decrypt` on the key, *and* the key policy must allow it (directly or by delegating to IAM with the account root statement). Cross-account access needs both the key policy and the caller's IAM policy.

🎯 **Q. How do you rotate a database password with zero downtime?**
Secrets Manager rotation using the alternating-users strategy (two DB users, rotate the inactive one, then switch), apps fetching the secret at runtime with caching and retry on auth failure — or IAM database authentication to avoid passwords entirely.

## 11.2 Observability & security monitoring

| Need | Service |
|---|---|
| Metrics, alarms, dashboards, logs | CloudWatch (Logs Insights, Container Insights, Application Signals) |
| Distributed tracing | X-Ray / OpenTelemetry (ADOT) |
| Managed Prometheus / Grafana | Amazon Managed Service for Prometheus, Amazon Managed Grafana |
| Who did what (API audit) | CloudTrail (org trail to Log Archive) |
| Resource configuration history & compliance | AWS Config |
| Threat detection | GuardDuty (incl. EKS, runtime, S3, RDS protection) |
| Findings aggregation | Security Hub |
| Investigations | Amazon Detective |

🎯 **Q. Your API p99 latency doubled but averages look fine. How do you investigate?**
Averages hide tail latency. Look at p99 by endpoint/route, traces for slow spans (DB, downstream calls), GC pauses, connection pool saturation, noisy neighbours (CPU throttling in containers — check `cpu.cfs_throttled`), cache miss spikes, and AZ-specific issues (compare per-AZ metrics).

## 11.3 Disaster recovery strategies

| Strategy | RTO / RPO | Cost | How |
|---|---|---|---|
| Backup & restore | Hours / hours | $ | AWS Backup cross-region copies, IaC to rebuild |
| Pilot light | 10s of minutes / minutes | $$ | Data replicated (Aurora Global, S3 CRR), core infra off or minimal |
| Warm standby | Minutes / seconds | $$$ | Scaled-down full stack running in DR region |
| Multi-site active-active | Near zero / near zero | $$$$ | Both regions serve traffic; DynamoDB global tables, Aurora DSQL, conflict handling |

🎯 **Q. How do you prove your DR works?**
Regular game days with real failover (Route 53 ARC / GA traffic dial / Aurora switchover), measured RTO/RPO against targets, runbooks automated as code, AWS Resilience Hub assessments, and fault injection with AWS FIS (AZ power interruption, instance termination, network latency).

🎯 **Q. What's static stability?**
Designing so that the system keeps working during an impairment *without* needing to make changes (e.g. pre-provisioned capacity in each AZ so losing one AZ doesn't require launching new instances, data plane–only failover).

---

# Part 12 — Capstone: Production-ready platform on EKS

> **Goal:** build "ShopNow", an e-commerce backend on EKS with **Entra ID authentication**, **pod and node autoscaling**, **Istio service mesh**, **GitOps with Argo CD**, and **everything provisioned by Terraform**. This is the project you can walk an interviewer through end to end.

## 12.1 Architecture

```
                         ┌──────────────── Microsoft Entra ID ────────────────┐
                         │  App regs: shopnow-api (app roles), shopnow-spa,    │
                         │  argocd; Enterprise app: AWS IAM Identity Center    │
                         └───────┬───────────────────────┬───────────────────┬─┘
             OIDC (Auth code+PKCE)│        SAML + SCIM    │       OIDC (SSO)   │
                                 ▼                       ▼                    ▼
 Browser/SPA ──► Route 53 ──► CloudFront + WAF ──► ALB (AWS LB Controller, ACM TLS)
                                                        │
                       ┌──────────── EKS cluster (private subnets, 3 AZs) ───────────────┐
                       │  istio-ingressgateway ── RequestAuthentication (Entra JWT)      │
                       │        │                 AuthorizationPolicy (roles claim)      │
                       │        ▼                                                        │
                       │  orders ◄──mTLS──► payments ◄──mTLS──► catalog   (Istio mesh)   │
                       │     │  HPA (CPU)          order-worker  KEDA (SQS depth)        │
                       │     │                                                           │
                       │  Karpenter (nodes: Spot + On-Demand, Graviton + x86)            │
                       │  Argo CD · External Secrets · Prometheus/Grafana · Kiali · OTel │
                       └─────┬──────────────┬──────────────┬─────────────────────────────┘
                             ▼              ▼              ▼
                     Aurora PostgreSQL  ElastiCache     SQS (orders queue)
                     (Secrets Manager)  (Valkey)

 Delivery:  GitHub Actions ──(OIDC→AWS)──► ECR ──► bump image tag in platform-gitops repo ──► Argo CD syncs
 Infra:     Terraform (VPC, EKS, Karpenter IAM, Aurora, SQS, IAM, Pod Identity, Argo CD bootstrap) → S3 state
 Humans:    Entra ID ─SAML/SCIM─► IAM Identity Center ─permission set role─► EKS access entry ─► kubectl
```

### Design decisions you should be able to defend

| Decision | Why |
|---|---|
| **TLS at ALB, ALB → Istio gateway** | ACM certificates are free and auto-renew; WAF attaches to CloudFront/ALB; Istio handles mTLS inside |
| **JWT validation at the Istio gateway** | One central place to reject unauthenticated traffic; services still get the token to make fine-grained decisions |
| **Entra app roles instead of groups in tokens** | App roles are scoped to the API, avoid group overage, are readable (`Orders.Write`) |
| **EKS Pod Identity** for AWS access | No per-cluster OIDC trust updates; role reuse across clusters |
| **External Secrets Operator** | Secrets live in Secrets Manager (rotation, audit), never in Git |
| **Karpenter** | Fast, right-sized nodes, Spot diversity, consolidation for cost |
| **HPA for APIs, KEDA for workers** | APIs scale on CPU/RPS; queue workers scale on backlog, down to zero |
| **Argo CD app-of-apps** | Git is the source of truth; drift is auto-corrected; easy cluster rebuild |
| **Terraform for AWS, Argo CD for in-cluster** | Clear boundary: Terraform stops at "cluster + IAM + bootstrap Argo CD"; everything inside the cluster is GitOps |

## 12.2 Repository layout

```
infra-terraform/                    # AWS infrastructure (Terraform)
├── modules/
│   ├── network/                    # VPC, subnets, endpoints
│   ├── eks/                        # EKS, add-ons, access entries, Karpenter IAM
│   ├── data/                       # Aurora, ElastiCache, SQS
│   └── workload-iam/               # Pod Identity roles per service
└── envs/
    ├── dev/   (main.tf, backend.tf, terraform.tfvars)
    └── prod/

orders-service/                     # Application source (one repo per service)
├── src/ · Dockerfile · .github/workflows/ci.yml

platform-gitops/                    # Everything Argo CD deploys
├── bootstrap/root-app.yaml         # app-of-apps entry point
├── platform/                       # cluster add-ons (Helm via Argo CD)
│   ├── istio-base.yaml  istiod.yaml  istio-gateway.yaml
│   ├── karpenter-nodepools/        # NodePool + EC2NodeClass
│   ├── keda.yaml  external-secrets.yaml  metrics-server.yaml
│   ├── aws-load-balancer-controller.yaml
│   └── monitoring.yaml             # kube-prometheus-stack, kiali
└── apps/
    └── orders/
        ├── base/                   # Deployment, Service, HPA, PDB, VirtualService, ...
        └── overlays/{dev,prod}/    # kustomization.yaml with image tags, replicas
```

## 12.3 Step 1 — Terraform foundation

### Backend (S3 native locking, no DynamoDB table needed on Terraform ≥ 1.10)

```hcl
# envs/prod/backend.tf
terraform {
  required_version = ">= 1.10"
  backend "s3" {
    bucket       = "acme-tfstate-prod"
    key          = "shopnow/eks/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
  required_providers {
    aws        = { source = "hashicorp/aws", version = "~> 5.0" }
    helm       = { source = "hashicorp/helm", version = "~> 2.12" }
    kubernetes = { source = "hashicorp/kubernetes", version = "~> 2.30" }
  }
}

provider "aws" {
  region = "ap-south-1"
  default_tags { tags = { project = "shopnow", env = "prod", managed-by = "terraform" } }
}
```

> Module versions below are pinned to major versions whose input names are shown. Newer majors (e.g. EKS module v21, VPC v6) rename some inputs — check the upgrade guide before bumping.

### Network

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "shopnow-prod"
  cidr = "10.30.0.0/16"
  azs  = ["ap-south-1a", "ap-south-1b", "ap-south-1c"]

  public_subnets   = ["10.30.0.0/22", "10.30.4.0/22", "10.30.8.0/22"]
  private_subnets  = ["10.30.32.0/19", "10.30.64.0/19", "10.30.96.0/19"]
  database_subnets = ["10.30.128.0/22", "10.30.132.0/22", "10.30.136.0/22"]

  enable_nat_gateway     = true
  one_nat_gateway_per_az = true
  enable_dns_hostnames   = true

  public_subnet_tags  = { "kubernetes.io/role/elb" = 1 }
  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = 1
    "karpenter.sh/discovery"          = "shopnow-prod"
  }
}

# Free gateway endpoint for S3; interface endpoints for ECR/STS cut NAT costs
module "endpoints" {
  source  = "terraform-aws-modules/vpc/aws//modules/vpc-endpoints"
  version = "~> 5.0"
  vpc_id  = module.vpc.vpc_id
  security_group_ids = [aws_security_group.endpoints.id]
  endpoints = {
    s3      = { service = "s3", service_type = "Gateway", route_table_ids = module.vpc.private_route_table_ids }
    ecr_api = { service = "ecr.api", private_dns_enabled = true, subnet_ids = module.vpc.private_subnets }
    ecr_dkr = { service = "ecr.dkr", private_dns_enabled = true, subnet_ids = module.vpc.private_subnets }
    sts     = { service = "sts", private_dns_enabled = true, subnet_ids = module.vpc.private_subnets }
  }
}
```

### EKS cluster

```hcl
# Identity Center creates this role in the account for the "EKSAdmin" permission set
data "aws_iam_roles" "sso_eks_admin" {
  name_regex  = "AWSReservedSSO_EKSAdmin_.*"
  path_prefix = "/aws-reserved/sso.amazonaws.com/"
}

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = "shopnow-prod"
  cluster_version = var.cluster_version          # e.g. the latest version EKS supports

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  cluster_endpoint_public_access       = true            # or false + VPN/bastion for stricter setups
  cluster_endpoint_public_access_cidrs = var.admin_cidrs # restrict who can reach the API
  enable_irsa                          = false           # using Pod Identity instead

  authentication_mode = "API"                            # access entries only, no aws-auth ConfigMap

  cluster_addons = {
    coredns                = {}
    kube-proxy             = {}
    eks-pod-identity-agent = {}
    vpc-cni = {
      before_compute = true
      configuration_values = jsonencode({
        env = { ENABLE_PREFIX_DELEGATION = "true", WARM_PREFIX_TARGET = "1" }
      })
    }
    aws-ebs-csi-driver = {
      pod_identity_association = [{
        role_arn        = aws_iam_role.ebs_csi.arn
        service_account = "ebs-csi-controller-sa"
      }]
    }
  }

  # Small, stable node group for Karpenter, CoreDNS and other critical add-ons
  eks_managed_node_groups = {
    system = {
      ami_type       = "AL2023_ARM_64_STANDARD"
      instance_types = ["m7g.large"]
      min_size       = 2
      max_size       = 3
      desired_size   = 2
      labels         = { role = "system" }
      taints = {
        critical = { key = "CriticalAddonsOnly", value = "true", effect = "NO_SCHEDULE" }
      }
    }
  }

  # Humans from Entra → Identity Center → this role → cluster-admin
  access_entries = {
    platform_admins = {
      principal_arn = one(data.aws_iam_roles.sso_eks_admin.arns)
      policy_associations = {
        admin = {
          policy_arn   = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy"
          access_scope = { type = "cluster" }
        }
      }
    }
  }

  node_security_group_tags = { "karpenter.sh/discovery" = "shopnow-prod" }
}
```

> Verify the exact principal ARN with `aws eks list-access-entries --cluster-name shopnow-prod` after apply. Read-only and namespace-scoped access for developers follows the same pattern with `AmazonEKSViewPolicy` / `AmazonEKSEditPolicy` and `access_scope = { type = "namespace", namespaces = ["orders"] }`.

### Karpenter IAM (controller role via Pod Identity, node role, interruption queue)

```hcl
module "karpenter" {
  source  = "terraform-aws-modules/eks/aws//modules/karpenter"
  version = "~> 20.0"

  cluster_name                    = module.eks.cluster_name
  enable_v1_permissions           = true
  enable_pod_identity             = true
  create_pod_identity_association = true

  node_iam_role_additional_policies = {
    ssm = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
  }
}

resource "helm_release" "karpenter" {
  name       = "karpenter"
  namespace  = "kube-system"
  repository = "oci://public.ecr.aws/karpenter"
  chart      = "karpenter"
  version    = var.karpenter_version
  values = [yamlencode({
    settings = {
      clusterName       = module.eks.cluster_name
      interruptionQueue = module.karpenter.queue_name
    }
    tolerations = [{ key = "CriticalAddonsOnly", operator = "Exists" }]
    nodeSelector = { role = "system" }
  })]
}
```

> Karpenter is installed by Terraform (not Argo CD) because it must exist before workload nodes exist — a chicken-and-egg item. Its NodePools are managed by Argo CD.

### Data layer and workload IAM

```hcl
resource "aws_sqs_queue" "orders_dlq" { name = "shopnow-orders-dlq" }

resource "aws_sqs_queue" "orders" {
  name                       = "shopnow-orders"
  visibility_timeout_seconds = 120
  receive_wait_time_seconds  = 20
  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_dlq.arn
    maxReceiveCount     = 5
  })
}

# Role for the orders service pods
resource "aws_iam_role" "orders" {
  name = "shopnow-orders-pod"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "pods.eks.amazonaws.com" }
      Action    = ["sts:AssumeRole", "sts:TagSession"]
    }]
  })
}

resource "aws_iam_role_policy" "orders" {
  role = aws_iam_role.orders.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      { Effect = "Allow", Action = ["sqs:SendMessage", "sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:GetQueueAttributes"], Resource = aws_sqs_queue.orders.arn },
      { Effect = "Allow", Action = ["rds-db:connect"], Resource = "arn:aws:rds-db:ap-south-1:${data.aws_caller_identity.current.account_id}:dbuser:${aws_rds_cluster.app.cluster_resource_id}/orders_app" }
    ]
  })
}

resource "aws_eks_pod_identity_association" "orders" {
  cluster_name    = module.eks.cluster_name
  namespace       = "orders"
  service_account = "orders"
  role_arn        = aws_iam_role.orders.arn
}

# Same pattern for: external-secrets (secretsmanager:GetSecretValue on shopnow/*),
# keda-operator (sqs:GetQueueAttributes), aws-load-balancer-controller (its published IAM policy)
```

(Aurora and ElastiCache follow the Terraform shown in Parts 5.2 and 5.4, placed in `module.vpc.database_subnets`, with security groups allowing only the EKS node/pod security group.)

### Bootstrap Argo CD (the last thing Terraform does inside the cluster)

```hcl
resource "helm_release" "argocd" {
  name             = "argocd"
  namespace        = "argocd"
  create_namespace = true
  repository       = "https://argoproj.github.io/argo-helm"
  chart            = "argo-cd"
  version          = var.argocd_chart_version
  values           = [file("${path.module}/argocd-values.yaml")]   # SSO config, see 12.7
}

resource "kubernetes_manifest" "root_app" {
  manifest   = yamldecode(file("${path.module}/../../platform-gitops/bootstrap/root-app.yaml"))
  depends_on = [helm_release.argocd]
}
```

```bash
cd infra-terraform/envs/prod
terraform init
terraform plan -out tf.plan
terraform apply tf.plan
aws eks update-kubeconfig --name shopnow-prod --region ap-south-1 --profile prod-eksadmin
kubectl get nodes
```

## 12.4 Step 2 — Entra ID setup (authentication)

You'll create three app registrations and one enterprise app.

**A. `shopnow-api` (the resource / API)**
1. Entra admin center → App registrations → New registration → `shopnow-api` (single tenant).
2. *Expose an API* → set Application ID URI (`api://shopnow-api`) → add scope `access_as_user`.
3. *App roles* → create `Orders.Read` and `Orders.Write` (allowed member types: Users/Groups, and Applications for service-to-service).
4. *Manifest* → set the access token version to **2** (`requestedAccessTokenVersion: 2`, shown as `accessTokenAcceptedVersion` in older manifests). With v2 tokens, `iss = https://login.microsoftonline.com/<TENANT_ID>/v2.0` and `aud = <shopnow-api client ID>`.
5. Enterprise applications → `shopnow-api` → *Users and groups* → assign Entra groups to the app roles (e.g. `shop-ops` → `Orders.Write`). Optionally turn on *Assignment required*.

**B. `shopnow-spa` (the front end)**
1. New registration → platform **Single-page application** → redirect URI `https://shop.acme.com/auth/callback` (auth code flow with PKCE, no secret).
2. *API permissions* → My APIs → `shopnow-api` → `access_as_user` → grant admin consent.
3. The SPA (MSAL.js) requests `api://shopnow-api/access_as_user` and sends `Authorization: Bearer <access_token>`.

**C. `argocd` (SSO for the Argo CD UI)** — see 12.7.

**D. Enterprise app "AWS IAM Identity Center"** — SAML + SCIM for human AWS/kubectl access (Part 10, Practical 1). Create an `EKSAdmin` permission set and assign it to the `platform-admins` group on the prod account.

```bash
# Optional: get a token for testing with the Azure CLI (user must be assigned to the API)
az login --tenant $TENANT_ID
TOKEN=$(az account get-access-token --scope api://shopnow-api/access_as_user --query accessToken -o tsv)
echo $TOKEN | cut -d. -f2 | tr '_-' '/+' | base64 -d 2>/dev/null | jq '{iss, aud, roles, oid, exp}'
```

> For `az` to request this scope you may need to add the Azure CLI as an authorized client application on the API (Expose an API → Authorized client applications), or test with the SPA instead.

## 12.5 Step 3 — Platform add-ons with Argo CD (app-of-apps)

```yaml
# platform-gitops/bootstrap/root-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/acme/platform-gitops.git
    targetRevision: main
    path: platform
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated: { prune: true, selfHeal: true }
```

Each file in `platform/` is itself an Argo CD `Application`. Order is controlled with **sync waves** (lower numbers first).

```yaml
# platform-gitops/platform/istiod.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: istiod
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "1"        # istio-base is wave 0, gateway wave 2, apps wave 5+
spec:
  project: platform
  source:
    repoURL: https://istio-release.storage.googleapis.com/charts
    chart: istiod
    targetRevision: 1.27.0                   # pin; upgrade deliberately (revision-based canary upgrades)
    helm:
      valuesObject:
        meshConfig:
          accessLogFile: /dev/stdout
          enableTracing: true
        pilot:
          autoscaleMin: 2
  destination:
    server: https://kubernetes.default.svc
    namespace: istio-system
  syncPolicy:
    automated: { prune: true, selfHeal: true }
    syncOptions: [CreateNamespace=true, ServerSideApply=true]
```

Repeat the pattern for `istio-base` (wave 0), `istio-gateway` (wave 2, namespace `istio-ingress`), `aws-load-balancer-controller`, `external-secrets`, `keda`, `metrics-server`, `kube-prometheus-stack`, `kiali`, and the `karpenter-nodepools` folder.

### Karpenter NodePool and EC2NodeClass (v1 API)

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: kubernetes.io/arch
          operator: In
          values: ["arm64", "amd64"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["5"]
      expireAfter: 720h                 # recycle nodes every 30 days (fresh AMIs, patched)
  limits:
    cpu: "400"
    memory: 1600Gi
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 2m
    budgets:
      - nodes: "10%"                    # never disrupt more than 10% of nodes at once
---
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  role: "<karpenter node role name from Terraform output>"
  amiSelectorTerms:
    - alias: al2023@latest              # pin a specific version in prod and bump via Git
  subnetSelectorTerms:
    - tags: { karpenter.sh/discovery: shopnow-prod }
  securityGroupSelectorTerms:
    - tags: { karpenter.sh/discovery: shopnow-prod }
  metadataOptions:
    httpTokens: required
    httpPutResponseHopLimit: 1          # pods can't reach node IMDS credentials
  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs: { volumeSize: 50Gi, volumeType: gp3, encrypted: true }
```

### Secrets from AWS Secrets Manager

```yaml
apiVersion: external-secrets.io/v1          # older ESO releases use v1beta1
kind: ClusterSecretStore
metadata:
  name: aws-secrets-manager
spec:
  provider:
    aws:
      service: SecretsManager
      region: ap-south-1                    # ESO controller uses its Pod Identity role
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: orders-db
  namespace: orders
spec:
  refreshInterval: 1h
  secretStoreRef: { kind: ClusterSecretStore, name: aws-secrets-manager }
  target: { name: orders-db }
  data:
    - secretKey: DB_PASSWORD
      remoteRef: { key: shopnow/prod/orders-db, property: password }
```

## 12.6 Step 4 — The application: Deployment, scaling, mesh, auth

### Namespace with sidecar injection

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: orders
  labels:
    istio-injection: enabled            # sidecar mode; for ambient mode use istio.io/dataplane-mode: ambient
```

### Deployment built for production

```yaml
apiVersion: v1
kind: ServiceAccount
metadata: { name: orders, namespace: orders }   # matches the Pod Identity association
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-v1
  namespace: orders
  labels: { app: orders, version: v1 }
spec:
  replicas: 3
  selector: { matchLabels: { app: orders, version: v1 } }
  template:
    metadata:
      labels: { app: orders, version: v1 }
    spec:
      serviceAccountName: orders
      terminationGracePeriodSeconds: 45
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector: { matchLabels: { app: orders } }
      securityContext:
        runAsNonRoot: true
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: orders
          image: 111122223333.dkr.ecr.ap-south-1.amazonaws.com/orders:1.4.2
          ports: [{ containerPort: 8080, name: http }]
          envFrom: [{ secretRef: { name: orders-db } }]
          env:
            - { name: ORDERS_QUEUE_URL, value: "https://sqs.ap-south-1.amazonaws.com/111122223333/shopnow-orders" }
          resources:
            requests: { cpu: 250m, memory: 384Mi }
            limits:   { memory: 512Mi }            # memory limit yes, CPU limit usually no (avoid throttling)
          readinessProbe: { httpGet: { path: /ready, port: http }, periodSeconds: 5 }
          livenessProbe:  { httpGet: { path: /live,  port: http }, initialDelaySeconds: 20, periodSeconds: 10 }
          lifecycle:
            preStop: { exec: { command: ["sh", "-c", "sleep 10"] } }   # let LB/mesh stop sending traffic
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
---
apiVersion: v1
kind: Service
metadata: { name: orders, namespace: orders, labels: { app: orders } }
spec:
  selector: { app: orders }
  ports: [{ name: http, port: 80, targetPort: http }]
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: orders, namespace: orders }
spec:
  minAvailable: 2
  selector: { matchLabels: { app: orders } }
```

### Pod scaling: HPA for the API

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: orders-v1, namespace: orders }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: orders-v1 }
  minReplicas: 3
  maxReplicas: 40
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 60 } }
  behavior:
    scaleUp:
      policies: [{ type: Percent, value: 100, periodSeconds: 30 }]     # double quickly on spikes
    scaleDown:
      stabilizationWindowSeconds: 300                                    # scale down slowly
      policies: [{ type: Percent, value: 20, periodSeconds: 60 }]
```

> HPA on CPU needs metrics-server. To scale on requests per second, expose Istio/Prometheus metrics through prometheus-adapter or use KEDA's Prometheus scaler.

### Pod scaling: KEDA for the queue worker (scale to zero)

```yaml
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata: { name: aws-pod-identity, namespace: orders }
spec:
  podIdentity:
    provider: aws                  # uses the KEDA operator's Pod Identity role (needs sqs:GetQueueAttributes)
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata: { name: order-worker, namespace: orders }
spec:
  scaleTargetRef: { name: order-worker }
  minReplicaCount: 0
  maxReplicaCount: 60
  cooldownPeriod: 120
  triggers:
    - type: aws-sqs-queue
      authenticationRef: { name: aws-pod-identity }
      metadata:
        queueURL: https://sqs.ap-south-1.amazonaws.com/111122223333/shopnow-orders
        queueLength: "20"           # target messages per replica
        awsRegion: ap-south-1
```

> Never put an HPA *and* a KEDA ScaledObject on the same Deployment — KEDA creates and owns its own HPA.

**How the layers work together:** traffic spike → HPA/KEDA add pods → pods go Pending → Karpenter launches the cheapest fitting nodes in ~1 minute → traffic drops → pods scale in → Karpenter consolidates and removes nodes.

### Service mesh: mTLS, ingress, canary, resilience

```yaml
# Mesh-wide strict mTLS
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata: { name: default, namespace: istio-system }
spec:
  mtls: { mode: STRICT }
---
# Public gateway (TLS already terminated at the ALB)
apiVersion: networking.istio.io/v1
kind: Gateway
metadata: { name: public, namespace: istio-ingress }
spec:
  selector: { istio: ingressgateway }        # match the labels your gateway chart release sets
  servers:
    - port: { number: 80, name: http, protocol: HTTP }
      hosts: ["api.shop.acme.com"]
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata: { name: orders, namespace: orders }
spec:
  host: orders.orders.svc.cluster.local
  trafficPolicy:
    connectionPool:
      http: { http1MaxPendingRequests: 100, maxRequestsPerConnection: 0 }
    outlierDetection:                         # eject bad pods (circuit breaking)
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
  subsets:
    - { name: v1, labels: { version: v1 } }
    - { name: v2, labels: { version: v2 } }
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata: { name: orders, namespace: orders }
spec:
  hosts: ["api.shop.acme.com"]
  gateways: ["istio-ingress/public"]
  http:
    - match: [{ uri: { prefix: /api/orders } }]
      retries: { attempts: 2, perTryTimeout: 2s, retryOn: "5xx,reset,connect-failure" }
      timeout: 5s
      route:
        - destination: { host: orders.orders.svc.cluster.local, subset: v1 }
          weight: 90
        - destination: { host: orders.orders.svc.cluster.local, subset: v2 }
          weight: 10                          # canary; automate with Argo Rollouts + Prometheus analysis
```

### Exposing the gateway through the ALB

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: public-alb
  namespace: istio-ingress
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:ap-south-1:111122223333:certificate/abcd-1234
    alb.ingress.kubernetes.io/ssl-policy: ELBSecurityPolicy-TLS13-1-2-2021-06
    alb.ingress.kubernetes.io/healthcheck-port: "15021"
    alb.ingress.kubernetes.io/healthcheck-path: /healthz/ready
    alb.ingress.kubernetes.io/wafv2-acl-arn: arn:aws:wafv2:ap-south-1:111122223333:regional/webacl/prod/xyz
spec:
  ingressClassName: alb
  rules:
    - host: api.shop.acme.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: { service: { name: istio-ingressgateway, port: { number: 80 } } }
```

> Use the Service name your Istio gateway Helm release actually creates. If CloudFront sits in front, attach WAF there (scope CLOUDFRONT) and restrict the ALB to the CloudFront prefix list.

### Authentication with Entra ID at the gateway

```yaml
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata: { name: entra-jwt, namespace: istio-ingress }
spec:
  selector: { matchLabels: { istio: ingressgateway } }
  jwtRules:
    - issuer: "https://login.microsoftonline.com/<TENANT_ID>/v2.0"
      jwksUri: "https://login.microsoftonline.com/<TENANT_ID>/discovery/v2.0/keys"
      audiences: ["<SHOPNOW_API_CLIENT_ID>"]     # v2 tokens carry the API's client ID as aud
      forwardOriginalToken: true
      outputClaimToHeaders:
        - { header: x-user-oid, claim: oid }
---
# RequestAuthentication only REJECTS invalid tokens. Requests WITHOUT a token still pass
# unless an AuthorizationPolicy requires a principal:
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: { name: require-entra, namespace: istio-ingress }
spec:
  selector: { matchLabels: { istio: ingressgateway } }
  action: ALLOW
  rules:
    - to: [{ operation: { paths: ["/healthz", "/public/*"] } }]          # anonymous paths
    - from: [{ source: { requestPrincipals: ["https://login.microsoftonline.com/<TENANT_ID>/v2.0/*"] } }]
      to:   [{ operation: { methods: ["GET"], paths: ["/api/*"] } }]
      when: [{ key: request.auth.claims[roles], values: ["Orders.Read", "Orders.Write"] }]
    - from: [{ source: { requestPrincipals: ["https://login.microsoftonline.com/<TENANT_ID>/v2.0/*"] } }]
      to:   [{ operation: { methods: ["POST", "PUT", "DELETE"], paths: ["/api/*"] } }]
      when: [{ key: request.auth.claims[roles], values: ["Orders.Write"] }]
---
# Service-to-service: only the orders service account may call payments
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: { name: payments-allow-orders, namespace: payments }
spec:
  selector: { matchLabels: { app: payments } }
  action: ALLOW
  rules:
    - from: [{ source: { principals: ["cluster.local/ns/orders/sa/orders"] } }]
```

```bash
# Test it
curl -i https://api.shop.acme.com/api/orders                                  # 403 (no token)
curl -i -H "Authorization: Bearer $TOKEN" https://api.shop.acme.com/api/orders  # 200 if role assigned
curl -i -H "Authorization: Bearer bad.token.here" https://api.shop.acme.com/api/orders   # 401
```

## 12.7 Step 5 — Argo CD SSO with Entra ID and RBAC

Entra app registration `argocd`: Web redirect URI `https://argocd.acme.com/auth/callback`, create a client secret, *Token configuration* → add **groups claim** (security groups, or "groups assigned to the application" to avoid overage), assign groups.

```yaml
# argocd-values.yaml (Helm values used by Terraform bootstrap)
configs:
  cm:
    url: https://argocd.acme.com
    admin.enabled: "false"                       # disable local admin after SSO works
    oidc.config: |
      name: Entra ID
      issuer: https://login.microsoftonline.com/<TENANT_ID>/v2.0
      clientID: <ARGOCD_APP_CLIENT_ID>
      clientSecret: $oidc.azure.clientSecret
      requestedScopes: ["openid", "profile", "email"]
      requestedIDTokenClaims:
        groups:
          essential: true
  rbac:
    policy.default: role:readonly
    policy.csv: |
      g, <platform-admins-group-object-id>, role:admin
      p, role:orders-dev, applications, get,  orders/*, allow
      p, role:orders-dev, applications, sync, orders/*, allow
      g, <orders-devs-group-object-id>, role:orders-dev
  secret:
    extra:
      oidc.azure.clientSecret: "<injected from Secrets Manager via ESO or set at bootstrap>"
```

### Apps per environment with an ApplicationSet

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata: { name: orders, namespace: argocd }
spec:
  generators:
    - list:
        elements:
          - { env: dev,  cluster: https://kubernetes.default.svc, autoSync: "true" }
          - { env: prod, cluster: https://kubernetes.default.svc, autoSync: "true" }
  template:
    metadata:
      name: 'orders-{{env}}'
      annotations: { argocd.argoproj.io/sync-wave: "5" }
    spec:
      project: orders
      source:
        repoURL: https://github.com/acme/platform-gitops.git
        targetRevision: main
        path: 'apps/orders/overlays/{{env}}'
      destination: { server: '{{cluster}}', namespace: orders }
      syncPolicy:
        automated: { prune: true, selfHeal: true }
        syncOptions: [CreateNamespace=true]
```

> In real life, dev and prod are usually **separate clusters in separate AWS accounts**; register each cluster in Argo CD (or run one Argo CD per environment) and change the `cluster` values accordingly.

## 12.8 Step 6 — CI: build, push, promote through Git

```yaml
# orders-service/.github/workflows/ci.yml
name: ci
on:
  push: { branches: [main] }
permissions: { id-token: write, contents: read }
env:
  AWS_REGION: ap-south-1
  ECR_REPO: orders
jobs:
  build-push:
    runs-on: ubuntu-latest
    outputs: { tag: ${{ steps.meta.outputs.tag }} }
    steps:
      - uses: actions/checkout@v4
      - id: meta
        run: echo "tag=$(git rev-parse --short HEAD)" >> "$GITHUB_OUTPUT"
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111122223333:role/gha-orders-deploy
          aws-region: ${{ env.AWS_REGION }}
      - id: ecr
        uses: aws-actions/amazon-ecr-login@v2
      - name: Build and push (multi-arch for Graviton + x86)
        run: |
          docker buildx create --use
          docker buildx build --platform linux/amd64,linux/arm64 \
            -t ${{ steps.ecr.outputs.registry }}/${ECR_REPO}:${{ steps.meta.outputs.tag }} --push .
      - name: Scan image
        run: |
          aws ecr wait image-scan-complete --repository-name $ECR_REPO --image-id imageTag=${{ steps.meta.outputs.tag }} || true
          aws ecr describe-image-scan-findings --repository-name $ECR_REPO --image-id imageTag=${{ steps.meta.outputs.tag }} \
            --query 'imageScanFindings.findingSeverityCounts'

  promote-dev:
    needs: build-push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          repository: acme/platform-gitops
          token: ${{ secrets.GITOPS_BOT_TOKEN }}       # or a GitHub App token
      - name: Bump image tag in dev overlay
        run: |
          cd apps/orders/overlays/dev
          kustomize edit set image orders=111122223333.dkr.ecr.ap-south-1.amazonaws.com/orders:${{ needs.build-push.outputs.tag }}
          git config user.name "ci-bot"; git config user.email "ci-bot@acme.com"
          git commit -am "orders: dev -> ${{ needs.build-push.outputs.tag }}"
          git push
```

**Promotion to prod** = a pull request that changes the tag in `overlays/prod`, reviewed and merged (audit trail in Git). Argo CD syncs it; Argo Rollouts (optional) runs the canary with automated analysis on Prometheus error rate and latency.

## 12.9 Step 7 — Observability

| Signal | Tooling |
|---|---|
| Metrics | kube-prometheus-stack (or Amazon Managed Prometheus) + Grafana dashboards: golden signals per service, Karpenter, Istio |
| Mesh view | Kiali (service graph, mTLS status, traffic split) |
| Traces | OpenTelemetry Collector → X-Ray or Tempo; Istio propagates trace headers (apps must forward them) |
| Logs | Fluent Bit DaemonSet → CloudWatch Logs or OpenSearch/Loki; JSON logs with trace IDs |
| Alerts | Alertmanager / CloudWatch alarms → PagerDuty/Slack: SLO burn rate, pod restarts, Pending pods, SQS DLQ depth, Aurora CPU/replica lag |
| Security | GuardDuty EKS + runtime monitoring, ECR scanning, CloudTrail, Kyverno policy reports |

## 12.10 Production readiness checklist

**Security**
- [ ] Private nodes, API endpoint restricted (or private), access entries mapped to SSO roles only
- [ ] Pod Identity per service, least privilege; IMDS hop limit 1 on nodes
- [ ] Secrets in Secrets Manager via ESO; envelope encryption of K8s secrets with KMS
- [ ] Istio STRICT mTLS, AuthorizationPolicies (deny by default), NetworkPolicies as a second layer
- [ ] Pod Security Admission `restricted`, Kyverno: signed images only, no `latest` tags, required requests/limits
- [ ] WAF on CloudFront/ALB; ALB reachable only from CloudFront

**Reliability**
- [ ] ≥ 3 replicas spread across AZs, PDBs, readiness/liveness probes, `preStop` hooks
- [ ] Karpenter disruption budgets; system node group for critical add-ons
- [ ] Timeouts, retries with budgets, circuit breaking (outlier detection)
- [ ] Aurora Multi-AZ + backups + tested restore; SQS DLQs with alarms
- [ ] Load test to 2–3× expected peak; chaos test (kill pods, AZ failure with FIS)

**Operations**
- [ ] Everything in Git: Terraform plans reviewed in PRs, Argo CD self-heal on
- [ ] Runbooks for: cluster upgrade, Istio upgrade (revision-based canary), Argo CD outage, rollback
- [ ] Cost: Spot + Graviton via Karpenter, consolidation, VPC endpoints, rightsizing via requests vs usage
- [ ] DR: second region or cluster rebuild from Git + Terraform in < N hours, verified by drill

## 12.11 Failure drills to practise (great interview stories)

| Drill | Expected behaviour |
|---|---|
| `kubectl delete pod -l app=orders` repeatedly | No user errors (PDB, readiness, retries) |
| Cordon/drain a node | Pods reschedule; Karpenter replaces capacity |
| Send 10k messages to SQS | KEDA scales workers 0 → N; Karpenter adds nodes; scale back to 0 afterwards |
| Deploy a v2 that returns 500s at 10% weight | Outlier detection ejects pods; Argo Rollouts aborts canary |
| Expired/invalid Entra token | 401 at the gateway, never reaches the service |
| Remove a user from the Entra app role | Next token lacks the role → 403 |
| `kubectl edit deployment` manually in prod | Argo CD self-heal reverts it within minutes |
| Aurora failover | Brief connection errors, app reconnects (< 30–60s) |

## 12.12 🎯 Interview questions on this project

**Q1. Walk me through a request from the browser to the database.**
Browser gets an Entra access token via MSAL (auth code + PKCE) → calls `api.shop.acme.com` → Route 53 → CloudFront/WAF → ALB terminates TLS → Istio ingress gateway validates the JWT (issuer, audience, signature via JWKS, expiry) and checks the `roles` claim → routes by VirtualService (90/10 canary) over mTLS → orders pod → reads a cached product from Valkey or queries Aurora using IAM auth → publishes to SQS for async processing by the worker.

**Q2. Why validate JWT at the gateway and not only in the app?**
Defence in depth and consistency: invalid traffic is rejected before reaching any service, policy is centralised and auditable, and new services are protected by default. Apps still receive the token (`forwardOriginalToken`) for fine-grained, data-level authorization (e.g. "user can only see their own orders").

**Q3. A request with no Authorization header reached your service. How?**
`RequestAuthentication` only rejects *invalid* tokens; requests with no token pass unless an `AuthorizationPolicy` requires `requestPrincipals`. Also check the policy selector matches the gateway labels and that no broader ALLOW rule (like a `/*` anonymous path) matches.

**Q4. How do humans get `kubectl` access, and how do you revoke it?**
Entra group → SCIM sync to Identity Center → permission set → `AWSReservedSSO_*` role in the account → EKS access entry with an access policy (cluster or namespace scope). Revoke by removing the user from the Entra group: SCIM deprovisions, existing sessions expire at the permission set session duration (keep it short for admin).

**Q5. Why Terraform *and* Argo CD? Where's the boundary?**
Terraform owns AWS resources with lifecycle and dependencies (VPC, EKS, IAM, Aurora, SQS) and bootstraps the cluster minimum (Karpenter, Argo CD). Argo CD owns everything inside the cluster, continuously reconciling Git to the cluster. This avoids Terraform's Helm/Kubernetes provider pain (CRD ordering, drift) and gives self-healing deployments.

**Q6. How do you handle secrets in GitOps?**
Never commit plaintext. Store in AWS Secrets Manager, sync with External Secrets Operator using Pod Identity; Git holds only the `ExternalSecret` reference. Alternatives: Sealed Secrets or SOPS with KMS — but those put ciphertext in Git and make rotation harder.

**Q7. HPA, KEDA, Karpenter — explain how they interact and what can go wrong.**
HPA/KEDA decide *how many pods*; Karpenter decides *which nodes* to run them on. Failure modes: no resource requests (HPA can't compute utilisation, Karpenter can't bin-pack), HPA + KEDA fighting over one Deployment, NodePool limits or EC2 quotas blocking scale-out, aggressive consolidation disrupting pods without PDBs, slow image pulls delaying readiness (use smaller images, ECR pull-through cache, SOCI).

**Q8. How do you upgrade Istio safely?**
Revision-based canary upgrade: install the new istiod with a revision label alongside the old, move namespaces gradually by switching `istio.io/rev`, restart workloads to pick up new sidecars, validate, then remove the old control plane. Check the Kubernetes version compatibility matrix first.

**Q9. Sidecar vs ambient mesh — which and why?**
Sidecar: mature, per-pod L7 features everywhere, higher resource overhead and restarts needed for upgrades. Ambient: node-level ztunnel for L4 mTLS plus optional waypoint proxies for L7, lower overhead and no app restarts for upgrades. For a new platform, ambient is attractive; for workloads relying on per-pod L7 features everywhere, sidecars remain simpler to reason about.

**Q10. Your Karpenter nodes keep churning every few minutes. Why?**
Consolidation too aggressive (`consolidateAfter` too short) with fluctuating load, pods without PDBs being moved, drift from an `al2023@latest` alias picking up new AMIs, or overlapping NodePools. Tune consolidation, add disruption budgets/schedules, pin AMIs, and use `karpenter.sh/do-not-disrupt` for sensitive pods.

**Q11. How would you make this multi-region?**
Second EKS cluster in another region bootstrapped by the same Terraform + Argo CD (ApplicationSet with cluster generator), Aurora Global Database (or DynamoDB global tables for parts that need active-active), ECR replication, Secrets Manager replication, Route 53 latency/failover or Global Accelerator in front, and Entra (global) unaffected. Decide active-passive vs active-active based on data consistency needs.

**Q12. What's your rollback strategy?**
Application: revert the image tag commit in Git (Argo CD syncs back) or abort the Argo Rollout canary. Infra: Terraform state is versioned in S3; roll forward with a fix rather than applying an old plan. Database: backward-compatible migrations (expand/contract) so app rollbacks don't need DB rollbacks.

**Q13. How do you control cost on this platform?**
Karpenter with Spot + Graviton and consolidation, right-size requests using actual usage (VPA recommendations, Kubecost/Split Cost Allocation Data for EKS), scale workers to zero with KEDA, VPC endpoints to reduce NAT costs, Savings Plans for the baseline, log retention policies, and per-namespace cost visibility.

**Q14. How do you prevent a developer from deploying a privileged container?**
Pod Security Admission `restricted` on namespaces, Kyverno/Gatekeeper policies (deny privileged, hostPath, root user), Argo CD project restrictions (allowed namespaces, cluster-scoped resources denied), and RBAC that removes direct `kubectl apply` in prod.

**Q15. The ALB shows targets unhealthy for the Istio gateway. Debug it.**
Check the target group health check port/path (15021 `/healthz/ready`), security groups allowing ALB → pod IPs on 15021 and 80, gateway pods ready, `target-type: ip` with VPC CNI pod IPs, and that the Ingress backend points to the right Service name/port.

---

# Part 13 — Scenario-based system design questions

These are the open-ended questions that decide senior/lead/architect rounds. Use the structure: **clarify requirements → numbers → high-level design → deep dive on 2–3 risky parts → failure modes → cost → what you'd do differently at 10×.**

**S1. Design a flash-sale system for 1 million users hitting "Buy" at 12:00:00.**
CloudFront + WAF (bot control, rate limits) → static page from S3 with a countdown; a virtual waiting room (token issued at the edge, admitted in batches); "Buy" writes a reservation request to SQS (FIFO per SKU or standard with idempotency key) and returns 202; workers decrement stock in DynamoDB with conditional writes (`stock > 0`) to prevent overselling; ElastiCache for stock display (eventually consistent); payment orchestrated by Step Functions with compensation if payment fails; pre-warm/scale capacity ahead (scheduled scaling, Lambda provisioned concurrency, ALB pre-warming via AWS support for extreme spikes). Key risks: hot partition on one SKU (shard the counter), duplicate orders (idempotency), thundering herd at 12:00:00 (waiting room).

**S2. Your company has 150 AWS accounts created ad hoc over 8 years. Bring governance in without breaking production.**
Discovery (Config aggregator, inventory, who owns what), design target OU structure, deploy Control Tower in the management account (if it has workloads, plan to move them out), enroll accounts in waves starting with non-prod (clean up conflicting Config/CloudTrail first), apply detective controls first, then preventive SCPs in staging OU → non-prod → prod, migrate humans to Identity Center with Entra, retire IAM users and access keys, centralise logs and security services with delegated admin, set up AFT for all new accounts.

**S3. Design a multi-tenant SaaS on AWS. Tenants range from 10 users to 50,000 users.**
Tiered isolation: pooled (shared EKS namespace/DynamoDB with tenant ID in partition key and ABAC via session tags) for small tenants; silo (dedicated account via AFT, dedicated database) for large/regulated tenants. Tenant context from the JWT (custom claim) propagated through services; per-tenant throttling at API Gateway/WAF; per-tenant cost attribution with tags and split cost allocation; noisy-neighbour protection with quotas and separate node pools; onboarding automated end to end.

**S4. A payment service must achieve 99.99% availability. What does that mean and how do you get there?**
~52 minutes downtime per year. Multi-AZ everything with static stability (enough capacity to lose an AZ without scaling), no single points (NAT per AZ, multiple replicas), dependencies with equal or better availability (or graceful degradation), cell-based architecture to limit blast radius, safe deployments (canary, automatic rollback, one AZ/cell at a time), multi-region warm standby for regional failures, rigorous observability and on-call. Be honest that 99.99% across regions is about process as much as architecture.

**S5. Migrate a 20 TB Oracle database with 2-hour maximum downtime to AWS.**
Assess with AWS Schema Conversion Tool (to Aurora PostgreSQL if feasible; else RDS for Oracle). Full load + CDC with AWS DMS (or native tools like Data Guard/GoldenGate for Oracle-to-Oracle), Direct Connect for bandwidth, possibly Snowball for initial bulk. Validate with DMS data validation, run apps against the target in parallel, cut over during a window: stop writes, let CDC catch up, switch connection strings via DNS, keep reverse replication for rollback.

**S6. Design a real-time fraud detection pipeline for card transactions (20k TPS, decision < 100 ms).**
Synchronous path: API → scoring service on EKS with features from ElastiCache/DynamoDB (precomputed) and a model endpoint (SageMaker or in-process); decision in the request path. Asynchronous path: transactions to Kinesis/MSK → stream processing (Managed Service for Apache Flink) computes rolling features (velocity, geo jumps) → writes to the feature store; Firehose to S3 for training and Redshift for analytics. Key risks: tail latency (keep feature lookups in memory), hot keys per merchant, model fallbacks (rules engine) when the model is slow.

**S7. Leadership wants to cut the AWS bill by 30% in a quarter. What do you do?**
Visibility first (Cost Explorer, CUR with Athena, tags, per-team showback). Quick wins: delete idle resources (unattached EBS, old snapshots, idle load balancers, dev environments at night via schedules), gp2 → gp3, S3 lifecycle and Intelligent-Tiering, log retention, NAT → VPC endpoints. Medium: rightsizing (Compute Optimizer), Graviton migration, Spot for stateless/K8s via Karpenter, Savings Plans on the steady baseline. Structural: architecture changes (caching, async, serverless for spiky loads), data transfer review (cross-AZ chatter, egress via CloudFront).

**S8. An engineer accidentally pushed AWS access keys to a public GitHub repo. What do you do in the next 30 minutes and afterwards?**
Immediately deactivate and delete the key, check CloudTrail for activity by that key (and GuardDuty findings), revoke active sessions of related roles (`AWSRevokeOlderSessions`), check for created users/roles/keys/instances (crypto mining), check billing spikes, rotate any secrets the key could read. Afterwards: root cause, enforce OIDC for CI/CD, SCP to block access key creation, secret scanning (GitHub push protection), and a blameless post-mortem.

**S9. Design centralised logging for 200 accounts with 2 years of retention for audit.**
Org CloudTrail trail to the Log Archive account S3 bucket (Object Lock in compliance mode, KMS, lifecycle to Glacier), Config delivery to the same, VPC Flow Logs and ALB/WAF logs to S3 with partitioning, CloudWatch Logs cross-account observability or subscription to Firehose → S3/OpenSearch for operational search, Security Lake (OCSF) for security analytics, Athena for ad-hoc queries. Access only via break-glass and audited roles.

**S10. You have 2 EKS clusters per environment and 40 microservices. How do you standardise deployments across 10+ teams?**
Platform team owns a golden path: shared Helm chart or Kustomize base with sane defaults (probes, PDBs, security context, HPA), Argo CD ApplicationSets generated from a service catalogue (Backstage), per-team Argo CD projects and namespaces, policy-as-code guardrails (Kyverno), standard CI templates (reusable GitHub workflows with OIDC), and scorecards for production readiness.

---

# Appendix A — Numbers worth remembering

> Quotas change; these are the commonly quoted values. Always say "around" or "by default" in interviews.

| Service | Number |
|---|---|
| SQS | Retention 1 min–14 days (default 4 days); visibility timeout up to 12 hours; long poll 20 s; delay up to 15 min; FIFO dedup window 5 min; message up to 1 MiB (was 256 KB) |
| SNS | 256 KB message payload (use the Extended Client Library with S3 for larger) |
| EventBridge | Up to 5 targets per rule; at-least-once delivery; retries for up to 24 hours by default |
| Kinesis (provisioned) | Per shard 1 MB/s or 1,000 records/s in, 2 MB/s out; retention 24 h–365 days |
| Lambda | 15 min timeout; 128 MB–10 GB memory; 10 GB `/tmp`; default 1,000 concurrency per region; async retries 2; 6 MB sync payload |
| API Gateway | 29 s default integration timeout; 10 MB payload |
| DynamoDB | 400 KB item; ~3,000 RCU / 1,000 WCU per partition; transactions up to 100 items; GSIs 20 per table (default) |
| Aurora | Up to 15 replicas; 6 copies across 3 AZs; Global Database typical lag ~1 s |
| RDS | Backup retention up to 35 days; Multi-AZ failover ~1–2 min (instance), ~35 s (DB cluster) |
| EBS gp3 | 3,000 IOPS and 125 MB/s baseline, up to 16,000 IOPS / 1,000 MB/s |
| VPC | /16 to /28; 5 reserved IPs per subnet; default 5 VPCs per region (soft) |
| Security groups | Default 60 inbound + 60 outbound rules per SG; 5 SGs per ENI (adjustable) |
| Spot | 2-minute interruption notice |
| Organizations | 5 SCPs per target; ~5,120 characters per SCP |
| Identity Center | Permission set session 1–12 hours |
| STS | Role chaining limits sessions to 1 hour |
| CloudFront | ACM cert must be in us-east-1; 1,000 free invalidation paths/month |
| Global Accelerator | 2 static anycast IPv4 addresses per accelerator |

---

# Appendix B — 30-day revision plan

| Week | Focus | Hands-on goal |
|---|---|---|
| **1** | Parts 1–4: Edge, load balancing, messaging, compute | Static site on S3 + CloudFront + OAC; SNS→SQS fan-out with DLQ; Lambda consumer with partial batch failures; EKS cluster with Pod Identity |
| **2** | Parts 5–6: Databases and network security | Aurora with failover test; DynamoDB single-table model for an orders app; VPC with endpoints and flow logs; WAF in Count → Block mode |
| **3** | Parts 7–11: IAM, Organizations, Control Tower, federation, DR | SCP region deny in a sandbox org; permission boundary delegation; Entra ↔ Identity Center SAML + SCIM; GitHub Actions OIDC deploy |
| **4** | Part 12–13: Capstone and system design | Build the ShopNow platform in a dev account; run every failure drill in 12.11; practise 5 scenario questions out loud, 20 minutes each |

**Interview tips for an 11-year profile:**
1. Lead with trade-offs and numbers, not definitions.
2. Have three war stories ready: an outage you led, a cost saving you drove, a migration you delivered. Use situation → action → measurable result.
3. When you don't know a limit, say how you'd find it and design around uncertainty — that's what seniors do.
4. Draw: edge → network → compute → data → async → governance. Interviewers remember candidates who structure their answers.
5. Always end a design with failure modes, security and cost — those three separate senior answers from mid-level ones.

---

*End of guide. Good luck with your interviews!*

