# AWS Network Essentials — The Production Guide

> Plain-language concepts · real-world examples · **step-by-step production setups** · on-prem router configs · interview questions pitched at the 10+ years level
> Companion to the *AWS One-Stop Guide*. Last reviewed: December 2026. Quotas and limits change often, so confirm numbers in the AWS docs before a design review.

---

## How to use this guide

Every topic follows the same shape:

| Block | What you get |
|---|---|
| **In plain words** | What it is, with an everyday analogy |
| **Real-world example** | Where you would actually use it |
| **Key concepts** | The things you must know cold |
| 🛠️ **Setup runbook** | Ordered, production-grade steps with verification at each stage |
| 🧪 **Practical** | CLI / Terraform / router config you can run |
| ⚠️ **Gotchas** | What bites you in production |
| 🎯 **Interview questions** | Questions asked in real senior network/cloud interviews, with model answers |

**One reference design is used throughout**, so every runbook builds on the previous one. The IP plan and ASNs are in [Part 0](#part-0--the-reference-architecture-used-in-this-guide).

---

## Table of Contents

- [Part 0 — The reference architecture used in this guide](#part-0--the-reference-architecture-used-in-this-guide)
- [Part 1 — Networking fundamentals refresher](#part-1--networking-fundamentals-refresher)
- [Part 2 — Production VPC design & IP address management (IPAM)](#part-2--production-vpc-design--ip-address-management-ipam)
- [Part 3 — BGP essentials for AWS engineers](#part-3--bgp-essentials-for-aws-engineers)
- [Part 4 — Site-to-Site VPN (with BGP)](#part-4--site-to-site-vpn-with-bgp)
- [Part 5 — Direct Connect](#part-5--direct-connect)
- [Part 6 — Transit Gateway: concepts](#part-6--transit-gateway-concepts)
- [Part 7 — Runbook: Transit Gateway in production, start to finish](#part-7--runbook-transit-gateway-in-production-start-to-finish)
- [Part 8 — Hybrid redundancy with multiple BGP connections](#part-8--hybrid-redundancy-with-multiple-bgp-connections)
- [Part 9 — Multi-region: TGW peering & Cloud WAN](#part-9--multi-region-tgw-peering--cloud-wan)
- [Part 10 — Centralised egress & traffic inspection](#part-10--centralised-egress--traffic-inspection)
- [Part 11 — Hybrid DNS with Route 53 Resolver](#part-11--hybrid-dns-with-route-53-resolver)
- [Part 12 — PrivateLink, VPC Lattice & overlapping IPs](#part-12--privatelink-vpc-lattice--overlapping-ips)
- [Part 13 — Network performance & data transfer cost](#part-13--network-performance--data-transfer-cost)
- [Part 14 — Monitoring, troubleshooting & operational runbooks](#part-14--monitoring-troubleshooting--operational-runbooks)
- [Part 15 — Scenario-based design questions](#part-15--scenario-based-design-questions)
- [Appendix A — Numbers & quotas worth remembering](#appendix-a--numbers--quotas-worth-remembering)
- [Appendix B — AWS BGP communities & route preference cheat sheet](#appendix-b--aws-bgp-communities--route-preference-cheat-sheet)
- [Appendix C — Command cheat sheet (AWS CLI, Cisco, Junos, FRR, Linux)](#appendix-c--command-cheat-sheet-aws-cli-cisco-junos-frr-linux)
- [Appendix D — Hybrid network go-live checklist](#appendix-d--hybrid-network-go-live-checklist)
- [Appendix E — Glossary](#appendix-e--glossary)

---

# Part 0 — The reference architecture used in this guide

"Acme" has two data centres in India (Mumbai primary, Pune DR), a multi-account AWS organisation in **ap-south-1 (Mumbai)** with a second region **ap-southeast-1 (Singapore)**, and needs private, redundant, inspected connectivity between all of them.

```
        ON-PREMISES                                         AWS  (network account owns the hubs)
 ┌───────────────────────────┐
 │ Mumbai DC  172.16.0.0/16  │  DX 10G  (DX location A) ──┐
 │ ASN 65010  2 edge routers │  DX 10G  (DX location B) ──┤      ┌──────────────────────┐
 │                           │  VPN (ISP-1, ISP-2) ───────┼──┐   │ DX Gateway  ASN 64700│
 └───────────────────────────┘                            │  │   └─────────┬────────────┘
 ┌───────────────────────────┐                            │  │             │ transit VIFs
 │ Pune DC    172.17.0.0/16  │  DX 10G  (DX location B) ──┘  │   ┌─────────▼───────────────────────────────┐
 │ ASN 65020  2 edge routers │  VPN backup ──────────────────┴──►│ TGW  tgw-aps1  ASN 64600  (ap-south-1)  │
 └───────────────────────────┘                                   │  RT: prod | nonprod | shared | edge |   │
                                                                 │      inspection                         │
                                                                 └──┬────────┬────────┬────────┬───────────┘
                                                                    │        │        │        │ peering
                                    Prod VPCs 10.16.0.0/13 ─────────┘        │        │        ▼
                                    NonProd VPCs 10.24.0.0/13 ───────────────┘        │   TGW tgw-apse1 ASN 64610
                                    Shared services / Inspection / Egress VPCs ───────┘   (ap-southeast-1, 10.32.0.0/12)
```

### IP and ASN plan (memorise this, every runbook uses it)

| Block | CIDR | Notes |
|---|---|---|
| All of AWS | `10.0.0.0/8` | Never used on-prem |
| ap-south-1 (Mumbai) | `10.16.0.0/12` | Summarised to on-prem as one route |
| ├ Prod VPCs | `10.16.0.0/13` | |
| └ NonProd VPCs | `10.24.0.0/13` | |
| ap-southeast-1 (Singapore) | `10.32.0.0/12` | |
| Shared services VPC | `10.16.0.0/20` | DNS resolvers, AD, tooling (carved from prod range) |
| Inspection VPC | `10.16.16.0/22` | Network Firewall |
| Egress VPC | `10.16.20.0/22` | NAT Gateways |
| Mumbai DC | `172.16.0.0/16` | |
| Pune DC | `172.17.0.0/16` | |
| EKS pod secondary CIDR | `100.64.0.0/16` | Non-routable, reused in every VPC, never leaves the VPC |
| TGW Connect CIDR | `10.255.0.0/24` | Only if using SD-WAN Connect attachments |

| Device | ASN |
|---|---|
| Mumbai DC routers | 65010 |
| Pune DC routers | 65020 |
| TGW ap-south-1 | 64600 |
| TGW ap-southeast-1 | 64610 |
| Direct Connect gateway | 64700 |

> **Rule:** every BGP speaker you own gets a planned, documented ASN. The TGW and the DX gateway it associates with **must have different ASNs**.

---

# Part 1 — Networking fundamentals refresher

You know this, but interviews for senior network roles still open here and expect crisp, precise answers.

## 1.1 CIDR and subnet maths

**In plain words:** a CIDR like `10.16.0.0/16` says "the first 16 bits are the network, the rest are hosts". Every extra bit in the prefix halves the block.

| Prefix | Addresses | Usable in an AWS subnet (−5) | Typical use |
|---|---|---|---|
| /16 | 65,536 | — | Large VPC |
| /19 | 8,192 | 8,187 | EKS node/pod subnet per AZ |
| /20 | 4,096 | 4,091 | App subnet per AZ |
| /22 | 1,024 | 1,019 | Small VPC / public subnet |
| /24 | 256 | 251 | Small subnet |
| /27 | 32 | 27 | Endpoints, firewalls |
| /28 | 16 | 11 | **TGW attachment subnets**, smallest AWS subnet |

**AWS reserves 5 IPs per subnet:** network address, `.1` VPC router, `.2` DNS (VPC base + 2), `.3` future use, and the broadcast address.

**Summarisation (supernetting):** `10.16.0.0/13` + `10.24.0.0/13` = `10.16.0.0/12`. Summaries keep route tables small and survive individual VPC changes — essential with BGP route limits on DX and VPN.

**Quick check in Python:**

```python
import ipaddress
net = ipaddress.ip_network("10.16.0.0/12")
print(net.num_addresses, net[0], net[-1])                   # 1048576 10.16.0.0 10.31.255.255
print(list(net.subnets(new_prefix=13)))                     # [10.16.0.0/13, 10.24.0.0/13]
print(ipaddress.ip_network("10.20.5.0/24").subnet_of(net))  # True
print(list(ipaddress.collapse_addresses(
    [ipaddress.ip_network("10.16.0.0/13"), ipaddress.ip_network("10.24.0.0/13")])))  # [10.16.0.0/12]
```

## 1.2 Routing basics that decide every AWS packet

1. **Longest prefix match wins.** A `/24` beats a `/16` beats `0.0.0.0/0`, regardless of where routes came from. This one rule explains most "why did traffic go *there*?" incidents.
2. **Routing is per hop and per direction.** The forward and return paths are decided independently, which is how **asymmetric routing** happens (and stateful firewalls drop asymmetric flows).
3. **VPC route tables** are evaluated per subnet (or per gateway, for ingress routing). The `local` route covers the VPC CIDR and you can now point *more specific* routes inside the VPC at a firewall endpoint (middlebox routing).
4. **ECMP (equal-cost multi-path):** multiple equal routes load-share by flow hash (5-tuple), so one TCP flow always takes one path — a single flow can't exceed one path's bandwidth.

## 1.3 NAT

- **SNAT/PAT:** many private IPs share one public IP by rewriting source IP + port (NAT Gateway, home router).
- **DNAT:** rewrite destination (load balancers, port forwarding).
- **Private NAT Gateway:** NAT between private networks — the standard fix for overlapping CIDRs (Part 12).
- **NAT Gateway limits:** up to 55,000 simultaneous connections per unique destination (IP, port, protocol) per NAT IP; add secondary IPs to scale. Watch `ErrorPortAllocation`.

## 1.4 MTU, MSS and fragmentation

| Path | MTU |
|---|---|
| Inside a VPC (most current instance types) | 9001 (jumbo) |
| Internet / IGW / NAT GW | 1500 |
| Through a Transit Gateway (VPC, DX, peering attachments) | 8500 |
| Site-to-Site VPN tunnel | 1446 max (AWS sample configs clamp TCP MSS to 1379) |
| DX private VIF | 1500 or 9001 |
| DX transit VIF | 1500 or 8500 |

**Why it matters:** a server sends 9001-byte packets, they hit a 1500-byte link, the `DF` bit is set, an ICMP "fragmentation needed" message should come back — but a security group/NACL/firewall drops ICMP, so Path MTU Discovery silently fails. **Symptom:** SSH connects and small pings work, but large transfers, TLS handshakes with big certificates, or `git clone` hang. **Fix:** MSS clamping on the router/tunnel, allow ICMP type 3 code 4, or lower the instance MTU.

```bash
ip link show eth0 | grep mtu
tracepath 172.16.10.20                       # discovers path MTU hop by hop
ping -M do -s 1418 172.16.10.20              # 1418 + 28 header = 1446: should pass over VPN
ping -M do -s 1472 172.16.10.20              # 1500 test: fails over VPN if PMTUD works
```

## 1.5 TCP, UDP and what "connection" means to AWS devices

- Security groups, NAT Gateways, Network Firewall and NLBs are **stateful**: they track flows by 5-tuple and have **idle timeouts** (NAT GW 350 s, NLB TCP 350 s by default, configurable). Long-idle database or SSH connections get silently dropped → use TCP keepalives below the timeout.
- **NACLs are stateless**: return traffic needs its own rule (ephemeral ports 1024–65535).

## 🎯 Interview questions — fundamentals

**Q1. A VPC route table has `10.0.0.0/8 → TGW`, `10.16.4.0/22 → pcx-peering`, and `0.0.0.0/0 → NAT`. Where does traffic to 10.16.5.10 go?**
To the peering connection: `/22` is the longest match. If the peering is deleted, the route becomes blackholed — it does **not** fall back to the TGW route automatically until the blackholed route is removed. (Blackhole routes in VPC route tables still "match".)

**Q2. Large file transfers to on-prem over VPN hang, but ping and small HTTP requests work. Why?**
Classic MTU/PMTUD black hole. Packets above the tunnel MTU (1446 bytes minus overhead) need fragmentation; DF is set; the ICMP "fragmentation needed" reply is filtered somewhere. Fix with TCP MSS clamping (~1379) on the customer gateway tunnel interface and allow ICMP type 3/4 through firewalls.

**Q3. Why can't a single TCP flow use the combined bandwidth of four ECMP VPN tunnels?**
ECMP hashes each flow (5-tuple) to one path to avoid reordering. One flow = one tunnel = ~1.25 Gbps. Aggregate throughput needs many flows (parallel streams, multiple clients).

**Q4. How do you summarise 10.16.0.0/13 and 10.24.0.0/13, and why would you?**
`10.16.0.0/12`. One advertisement instead of dozens: stays under DX/VPN prefix limits, insulates on-prem from AWS churn, smaller and faster-converging routing tables. Trade-off: a summary can attract traffic for ranges that don't exist yet — add blackhole routes for unused space so it's dropped near the source, not bounced around.

---

# Part 2 — Production VPC design & IP address management (IPAM)

### In plain words
Before you build a single network, you need an **address plan** that never overlaps (with on-prem, with partners, between VPCs) and leaves room to grow. **Amazon VPC IPAM** is the central register that hands out CIDRs to accounts automatically, so two teams can never pick the same range.

**Analogy:** A city planning office that allocates plot numbers. Without it, two builders both claim "Plot 42" and the post never arrives.

### Real-world example
A bank had 60 VPCs, all `10.0.0.0/16` because "that's the default". When they needed connectivity to on-prem and between VPCs, they had to re-IP half of them. With IPAM, every new account's VPC gets a unique `/20` from the right regional, environment-specific pool.

### Key concepts
- **VPC tiers** (per AZ): public (ALB, NAT), private app, private data, and small dedicated **TGW attachment subnets** (/28) and **endpoint/firewall subnets**.
- **3 AZs** for production; consistent subnet layout across all VPCs makes automation easy.
- **Secondary CIDRs:** add more ranges later (including `100.64.0.0/10` space for EKS pods).
- **Shared VPCs (RAM subnet sharing):** a central network account owns the VPC; app accounts launch resources into shared subnets. Fewer VPCs and TGW attachments, but shared blast radius and quotas.
- **IPv6 / dual-stack:** each VPC gets a /56; subnets /64. Plenty of addresses; egress-only IGW for outbound-only. IPAM can manage IPv6 pools too, including your own BYOIP.
- **IPAM building blocks:** IPAM → scope (private/public) → **pools** (hierarchical: top → region → environment) → **allocations**. Allocation rules (min/max/default netmask, required tags) and compliance monitoring (unmanaged, overlapping CIDRs).

## 🛠️ Setup runbook — IPAM for the whole organisation

| Step | Action | Verify |
|---|---|---|
| 1 | In the management account, delegate IPAM administration to the **network account**: `aws ec2 enable-ipam-organization-admin-account --delegated-admin-account-id <network-acct>` | `aws organizations list-delegated-administrators` |
| 2 | In the network account, create IPAM with operating regions ap-south-1 and ap-southeast-1 | IPAM visible, private scope created |
| 3 | Create top-level pool `10.0.0.0/8` (locale none) | Pool state `create-complete` |
| 4 | Create regional pools `10.16.0.0/12` (ap-south-1), `10.32.0.0/12` (ap-southeast-1) | |
| 5 | Create environment pools under each region: prod `10.16.0.0/13`, nonprod `10.24.0.0/13`; set allocation rules (default /20, min /24, max /16) | |
| 6 | Share environment pools via RAM to the right OUs (Prod OU gets prod pools only) | App accounts see the pool when creating a VPC |
| 7 | Change VPC creation (Terraform/AFT) to request CIDRs from the pool instead of hard-coding | New VPCs show as *managed* in IPAM |
| 8 | Import existing VPCs; review IPAM *compliance* for overlapping/unmanaged CIDRs | Overlaps listed and remediation planned |

### 🧪 Practical — IPAM hierarchy and a VPC that asks it for a CIDR (Terraform)

```hcl
# ---------- Network account ----------
resource "aws_vpc_ipam" "org" {
  description = "acme-org-ipam"
  operating_regions { region_name = "ap-south-1" }
  operating_regions { region_name = "ap-southeast-1" }
}

resource "aws_vpc_ipam_pool" "top" {
  address_family = "ipv4"
  ipam_scope_id  = aws_vpc_ipam.org.private_default_scope_id
  description    = "all-aws-10/8"
}
resource "aws_vpc_ipam_pool_cidr" "top" {
  ipam_pool_id = aws_vpc_ipam_pool.top.id
  cidr         = "10.0.0.0/8"
}

resource "aws_vpc_ipam_pool" "aps1" {
  address_family      = "ipv4"
  ipam_scope_id       = aws_vpc_ipam.org.private_default_scope_id
  source_ipam_pool_id = aws_vpc_ipam_pool.top.id
  locale              = "ap-south-1"
  description         = "ap-south-1"
}
resource "aws_vpc_ipam_pool_cidr" "aps1" {
  ipam_pool_id = aws_vpc_ipam_pool.aps1.id
  cidr         = "10.16.0.0/12"
  depends_on   = [aws_vpc_ipam_pool_cidr.top]
}

resource "aws_vpc_ipam_pool" "aps1_prod" {
  address_family                    = "ipv4"
  ipam_scope_id                     = aws_vpc_ipam.org.private_default_scope_id
  source_ipam_pool_id               = aws_vpc_ipam_pool.aps1.id
  locale                            = "ap-south-1"
  description                       = "ap-south-1-prod"
  allocation_default_netmask_length = 20
  allocation_min_netmask_length     = 24
  allocation_max_netmask_length     = 16
  allocation_resource_tags          = { env = "prod" }   # VPCs must carry this tag
  auto_import                       = true
}
resource "aws_vpc_ipam_pool_cidr" "aps1_prod" {
  ipam_pool_id = aws_vpc_ipam_pool.aps1_prod.id
  cidr         = "10.16.0.0/13"
  depends_on   = [aws_vpc_ipam_pool_cidr.aps1]
}

resource "aws_ram_resource_share" "prod_pool" {
  name                      = "ipam-aps1-prod"
  allow_external_principals = false
}
resource "aws_ram_resource_association" "prod_pool" {
  resource_arn       = aws_vpc_ipam_pool.aps1_prod.arn
  resource_share_arn = aws_ram_resource_share.prod_pool.arn
}
resource "aws_ram_principal_association" "prod_ou" {
  principal          = var.prod_ou_arn
  resource_share_arn = aws_ram_resource_share.prod_pool.arn
}

# ---------- Any prod app account ----------
resource "aws_vpc" "app" {
  ipv4_ipam_pool_id   = var.prod_pool_id        # from SSM parameter / AFT output
  ipv4_netmask_length = 20
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags = { Name = "payments-prod", env = "prod" }
}
```

```bash
aws ec2 get-ipam-pool-allocations --ipam-pool-id ipam-pool-0abc --query 'IpamPoolAllocations[].[Cidr,ResourceId]' -o table
aws ec2 get-ipam-resource-cidrs --ipam-scope-id ipam-scope-0abc \
  --filters Name=management-state,Values=unmanaged
```

### Standard subnet layout for a /20 prod VPC (3 AZs)

| Tier | Per AZ | Example AZ-a | Route table |
|---|---|---|---|
| Public | /25 | 10.16.32.0/25 | `0/0 → IGW` (only in VPCs with internet ingress; most spokes have none) |
| Private app | /23 | 10.16.34.0/23 | `0/0 → TGW`, `10.0.0.0/8 → TGW`, `172.16.0.0/12 → TGW` |
| Private data | /25 | 10.16.40.0/25 | `10.0.0.0/8 → TGW` only |
| Endpoints | /27 | 10.16.42.0/27 | local only |
| TGW attachment | /28 | 10.16.47.0/28 | local only (or firewall endpoint) |

> **Spoke VPCs in a centralised-egress design have no IGW and no NAT.** Their default route points at the TGW; egress happens in the egress VPC (Part 10).

### ⚠️ Gotchas
- You can't change a VPC's primary CIDR; plan generously or rely on secondary CIDRs.
- Secondary CIDRs must not overlap and some ranges are restricted relative to the primary (e.g. a `10.x` VPC can't add `172.16/12` or `192.168/16` secondary ranges in some cases — check the docs' "CIDR block association restrictions").
- Shared VPC participants can't change route tables or NACLs they don't own — make sure the network team owns that workflow.
- IPAM pools shared too broadly let a dev account consume prod ranges. Share per OU and enforce tags.

## 🎯 Interview questions — VPC design & IPAM

**Q1. How do you choose CIDR sizes for a new landing zone of ~300 accounts?**
Work back from growth: accounts × VPCs per account × size, per region and environment, with 2–4× headroom. Reserve non-routable space for EKS pods. Keep regions on clean summary boundaries (/12 per region) so on-prem gets one route per region. Enforce through IPAM pools per region/environment with allocation rules, and plan IPv6 for future-proofing.

**Q2. Why give TGW attachments their own /28 subnets?**
TGW places an ENI in each attachment subnet, and the subnet's route table controls what happens to traffic *arriving from* the TGW. Dedicated subnets let you apply a separate route table and NACL (e.g. send traffic from the TGW to a firewall endpoint first) without affecting workloads, and keep workload subnet IPs free.

**Q3. Shared VPC vs VPC-per-account?**
Shared VPC: fewer VPCs/TGW attachments, central network control, simpler IP use; but shared quotas (ENIs, IPs), shared blast radius, and app teams can't customise routing. VPC-per-account: stronger isolation and ownership, more attachments and cost. Common hybrid: VPC per account for prod, shared VPCs for sandboxes or small workloads.

**Q4. How do you discover and fix overlapping CIDRs in an existing estate?**
IPAM compliance/overlap reports (and import of existing VPCs), CMDB comparison with on-prem IPAM (Infoblox etc.). Fix by re-IP for small VPCs, PrivateLink for service-level access, or private NAT gateways to translate overlapping ranges into a routable range.

---

# Part 3 — BGP essentials for AWS engineers

### In plain words
**BGP (Border Gateway Protocol)** is how independent networks tell each other "these IP ranges are reachable through me". Every Direct Connect link, every dynamic VPN, every TGW Connect (SD-WAN) attachment and the whole internet use it.

**Analogy:** Courier companies exchanging coverage maps. Each says "I can deliver to these PIN codes, and the route goes through these companies" (the AS path). Each company then applies its own business rules (policy) to choose which courier to hand parcels to.

### Key concepts

| Concept | What it means |
|---|---|
| **AS / ASN** | Autonomous System — a network under one admin, identified by an ASN. Private ranges: **64512–65534** (2-byte) and **4200000000–4294967294** (4-byte) |
| **eBGP vs iBGP** | eBGP between different ASNs (you ↔ AWS). iBGP inside your AS (your two DC routers) |
| **Session** | TCP port **179** between peers. States: Idle → Connect → Active → OpenSent → OpenConfirm → **Established** |
| **Timers** | Keepalive / hold time. AWS VPN uses 10 s / 30 s. DX supports **BFD** for sub-second detection |
| **MD5 authentication** | Shared key on the TCP session (DX supports it; set a strong one) |
| **Prefix / NLRI** | A route being advertised (`172.16.0.0/16`) |
| **Path attributes** | Data attached to a route that policy uses to choose the best path |
| **Communities** | Tags on routes (`7224:7300`) that the receiver acts on — AWS uses them to let you steer traffic |

### The best-path selection order you must know (simplified, Cisco-style)

| # | Attribute | Higher/lower wins | Scope | Who controls |
|---|---|---|---|---|
| 1 | Weight | Higher | Local router only (Cisco) | You, on your router |
| 2 | **Local preference** | **Higher** | Whole AS | You — **controls traffic leaving your network (outbound)** |
| 3 | Locally originated | Prefer | | |
| 4 | **AS path length** | **Shorter** | Travels with the route | Sender prepends to make a path less attractive — **influences inbound traffic** |
| 5 | Origin | IGP < EGP < incomplete | | |
| 6 | **MED** | **Lower** | Hint to a neighbour AS | Sender — influences how the neighbour enters you |
| 7 | eBGP over iBGP | | | |
| 8 | Lowest IGP metric to next hop | | | |
| 9 | Oldest path / lowest router ID | | | Tie-breakers |

**The golden rule of traffic engineering:**
- To control **where your traffic goes out** → set **local preference** on routes you *receive*.
- To control **where traffic comes in to you** → change what you *advertise*: **AS-path prepending**, **MED**, **more specific prefixes**, or **communities** the neighbour honours.

### How AWS chooses between paths (the bit most people get wrong)

**1. Inside a VPC route table** — longest prefix first; static beats propagated. If a VGW propagates the same prefix from several sources: **Direct Connect BGP routes → VPN static routes → VPN BGP routes** (then shortest AS path, then lowest MED among VPN BGP routes).

**2. Inside a Transit Gateway route table** — longest prefix first; static beats propagated; for the same propagated prefix: **VPC → Direct Connect gateway → TGW Connect → Site-to-Site VPN** (then AS path length / MED among VPN routes; equal routes ECMP if enabled).

**3. Direct Connect (AWS → on-prem over multiple VIFs/connections)** — longest prefix; then the **local preference community** you attached when advertising to AWS; then **AS path length**. If all equal → ECMP across the connections.

| Community you send to AWS (private/transit VIF) | Meaning |
|---|---|
| `7224:7100` | Low preference |
| `7224:7200` | Medium preference |
| `7224:7300` | High preference |

**Public VIF scope communities** (you → AWS): `7224:9100` local region, `7224:9200` all regions on the continent, `7224:9300` global. AWS tags routes it sends you on a public VIF with `7224:8100` (same region), `7224:8200` (same continent), or no tag (global).

### 🧪 Practical — Read BGP like an engineer (Cisco IOS-XE / FRR)

```text
router# show ip bgp summary
Neighbor        V    AS  MsgRcvd MsgSent  Up/Down  State/PfxRcd
169.254.10.1    4 64600     1201    1199 03:20:11        2      <- Established, 2 prefixes received
169.254.10.5    4 64600     1198    1197 03:20:09        2
169.254.100.1   4 64700     5402    5398 15:02:44        3

router# show ip bgp 10.16.0.0/12
  Path 1: 64700                <- via DX, local-pref 200  (best: highest local-pref)
  Path 2: 64600                <- via VPN tunnel 1, local-pref 100
  Path 3: 64600                <- via VPN tunnel 2, local-pref 100

router# show ip bgp neighbors 169.254.100.1 advertised-routes
router# show ip bgp neighbors 169.254.100.1 received-routes   (needs soft-reconfiguration inbound)
```

```bash
# FRR (Linux) equivalents
vtysh -c "show bgp summary"
vtysh -c "show bgp ipv4 unicast 10.16.0.0/12"
vtysh -c "show bgp neighbors 169.254.10.1 advertised-routes"
```

### ⚠️ Gotchas
- **Max-prefix limits:** AWS accepts a limited number of prefixes from you per BGP session (100 on a DX private/transit VIF; 100 per VGW VPN connection; 1,000 per TGW VPN connection). **Exceed it on DX and the session goes down** — taking all traffic with it. Always summarise and filter outbound.
- Forgetting `send-community` on Cisco means AWS never sees your local-preference communities.
- Modern FRR enforces `bgp ebgp-requires-policy` — no routes are exchanged with an eBGP peer until you attach in/out route-maps (or disable the check).
- Never advertise a default route or AWS's own prefixes back to AWS. Filter both directions with prefix-lists.
- iBGP between your two DC routers is needed so each knows about the other's AWS paths; without it, failover from one router's DX to the other's is impossible.

## 🎯 Interview questions — BGP

**Q1. You have two DX connections. How do you make one primary and one standby in *both* directions?**
On-prem → AWS (your outbound): set a higher **local preference** on routes received over the primary. AWS → on-prem (your inbound): attach `7224:7300` to prefixes advertised over the primary and `7224:7100` over the secondary (or prepend the AS path on the secondary, but communities are evaluated first on DX). Verify both directions, otherwise you get asymmetric routing.

**Q2. Local preference vs AS-path prepend vs MED?**
Local pref: your own outbound choice, shared via iBGP, highest wins. AS-path prepend: makes your advertisement look longer to others, influencing their choice of path into you; widely honoured. MED: a hint to one directly connected neighbour AS about which of several links to use into you; lower wins; neighbours may ignore it, and it's only compared between routes from the same AS by default.

**Q3. Your DX BGP session flaps every few minutes. What do you check?**
Physical layer (light levels `ConnectionLightLevelRx/Tx`, CRC errors), BFD timers too aggressive for a noisy link, prefix count exceeding 100 (session resets with "maximum prefix" message), MD5 key mismatch, MTU mismatch on the VIF (jumbo on one side only — large BGP updates fail), CPU on the router, or a misconfigured VLAN. Look at the router's BGP notification messages (`show ip bgp neighbors` last reset reason).

**Q4. Why does AWS prefer Direct Connect over VPN automatically?**
By design, for identical prefixes, propagated DX routes beat VPN routes in both VGW and TGW route evaluation. So VPN acts as a natural backup. But a **more specific** prefix over VPN still wins (longest prefix first) — a common cause of "traffic unexpectedly going over the VPN".

**Q5. What's BFD and why use it with Direct Connect?**
Bidirectional Forwarding Detection: lightweight hellos (e.g. 300 ms × 3) independent of BGP timers. Detects a dead path in under a second and tears down BGP immediately, instead of waiting for the BGP hold timer (90 s default). AWS enables async BFD on DX VIFs; you enable it on your router.

**Q6. iBGP vs eBGP — what changes with next-hop and AS path?**
eBGP changes the next-hop to itself and prepends its ASN. iBGP doesn't change next-hop by default (use `next-hop-self` towards iBGP peers at the edge) and doesn't add the ASN. iBGP routes aren't re-advertised to other iBGP peers (full mesh or route reflectors needed).

---

# Part 4 — Site-to-Site VPN (with BGP)

### In plain words
An encrypted **IPsec tunnel over the internet** between your router and AWS. Quick to set up (hours, not weeks), cheap, and the standard **backup** for Direct Connect — or the primary link for small offices.

**Analogy:** An armoured van on public roads. Safe cargo, but the road (internet) can be congested and unpredictable.

### Real-world example
Acme's Pune DR site uses two VPN connections (one per ISP) to the Mumbai TGW as its only link until its DX is delivered; after that, VPN remains as backup for both DCs.

### Key concepts

| Concept | Detail |
|---|---|
| **Customer gateway (CGW)** | AWS resource describing *your* device: public IP (or private IP for VPN over DX), ASN, optional certificate |
| **AWS side** | A **Virtual Private Gateway** (one VPC) or a **Transit Gateway** (many VPCs, ECMP, accelerated VPN) — or Cloud WAN |
| **Tunnels** | **Every VPN connection has two tunnels**, terminating on different AWS endpoints in different AZs. AWS does maintenance on one at a time — **configure both** |
| **Bandwidth** | ~1.25 Gbps per tunnel (standard tunnels). TGW + ECMP aggregates across tunnels/connections. Newer large-bandwidth tunnel options exist for TGW/Cloud WAN — check availability in your region |
| **Routing** | Static or **dynamic (BGP)**. Use BGP: automatic failover between tunnels and with DX |
| **Inside tunnel CIDR** | A /30 from `169.254.0.0/16` per tunnel for the BGP peering addresses (some /30s are reserved) |
| **IKE** | IKEv2 recommended; choose AES-256-GCM / SHA2-256+ / DH group 19–21; PSK in Secrets Manager or certificate-based auth |
| **DPD** | Dead peer detection; default 30 s timeout; action restart/clear/none |
| **Accelerated VPN** | TGW only: tunnels enter AWS at the nearest Global Accelerator edge |
| **Private IP VPN** | IPsec over a DX transit VIF (encryption over DX without MACsec) |
| **Logs & monitoring** | Tunnel logs to CloudWatch Logs; metrics `TunnelState`, `TunnelDataIn/Out` |

**VGW vs TGW for VPN**

| | Virtual Private Gateway | Transit Gateway |
|---|---|---|
| VPCs reachable | One | Many |
| ECMP across tunnels | No (one active path per connection) | **Yes** (enable `VpnEcmpSupport`) |
| Routes from CGW | 100 per connection | 1,000 per connection |
| Accelerated VPN | No | Yes |
| Use when | Single VPC, small setups | Anything enterprise |

## 🛠️ Setup runbook — Dynamic (BGP) VPN from Mumbai DC to the production TGW

**Prerequisites:** TGW exists (Part 7 steps 1–4), on-prem router with a static public IP, ASN 65010, firewall allowing **UDP 500, UDP 4500 and IP protocol 50 (ESP)** to/from the AWS tunnel IPs.

| Step | Action | Verify |
|---|---|---|
| 1 | Create customer gateway: IP `203.0.113.10`, BGP ASN 65010 | CGW `available` |
| 2 | Create VPN connection to the TGW: routing **dynamic**, set tunnel options (inside CIDRs, IKEv2, strong ciphers, DPD restart, logging on) | VPN `available`; TGW shows a new **VPN attachment** |
| 3 | Associate the VPN attachment with the **edge** TGW route table; propagate it into prod/nonprod/shared route tables (Part 7, step 9) | `get-transit-gateway-route-table-associations` |
| 4 | Download the device-specific config (`get-vpn-connection-device-sample-configuration`) | File has both tunnels' outside IPs, PSKs, inside IPs |
| 5 | Configure **both tunnels** on the router: IKE/IPsec, VTI interfaces, MSS clamp 1379, BGP to both AWS inside IPs | `show crypto ikev2 sa` → READY |
| 6 | Advertise **only** on-prem summaries (`172.16.0.0/16`) with an outbound prefix-list; accept only AWS summaries inbound | `show ip bgp neighbors … advertised-routes` |
| 7 | Check AWS side: both tunnels `UP`, BGP routes accepted (`AcceptedRouteCount`) | `describe-vpn-connections` |
| 8 | Check TGW route tables show `172.16.0.0/16` propagated from the VPN attachment | `search-transit-gateway-routes` |
| 9 | Test from an EC2 in a prod VPC to an on-prem host (ping, TCP, large transfer for MTU) | Works; `tracepath` shows sane MTU |
| 10 | Failover test: shut tunnel 1 → traffic continues over tunnel 2 | Loss limited to BGP/DPD detection time |
| 11 | CloudWatch alarms on `TunnelState` < 1 for each tunnel, and on tunnel logs for IKE errors | Alarm fires during the step-10 test |

### 🧪 Practical 1 — VPN to TGW in Terraform

```hcl
resource "aws_customer_gateway" "mumbai_dc_r1" {
  bgp_asn    = 65010
  ip_address = "203.0.113.10"
  type       = "ipsec.1"
  tags       = { Name = "cgw-mumbai-dc-r1-isp1" }
}

resource "aws_cloudwatch_log_group" "vpn" {
  name              = "/aws/vpn/mumbai-dc"
  retention_in_days = 90
}

resource "aws_vpn_connection" "mumbai_dc_r1" {
  customer_gateway_id = aws_customer_gateway.mumbai_dc_r1.id
  transit_gateway_id  = aws_ec2_transit_gateway.hub.id
  type                = "ipsec.1"
  static_routes_only  = false

  tunnel1_inside_cidr   = "169.254.10.0/30"
  tunnel2_inside_cidr   = "169.254.10.4/30"
  tunnel1_preshared_key = var.psk_t1          # from Secrets Manager; avoid literals in code
  tunnel2_preshared_key = var.psk_t2

  tunnel1_ike_versions                 = ["ikev2"]
  tunnel1_phase1_encryption_algorithms = ["AES256-GCM-16"]
  tunnel1_phase1_integrity_algorithms  = ["SHA2-256"]
  tunnel1_phase1_dh_group_numbers      = [20]
  tunnel1_phase2_encryption_algorithms = ["AES256-GCM-16"]
  tunnel1_phase2_integrity_algorithms  = ["SHA2-256"]
  tunnel1_phase2_dh_group_numbers      = [20]
  tunnel1_dpd_timeout_action           = "restart"
  tunnel1_startup_action               = "start"      # AWS initiates IKE too
  tunnel1_log_options {
    cloudwatch_log_options {
      log_enabled       = true
      log_group_arn     = aws_cloudwatch_log_group.vpn.arn
      log_output_format = "json"
    }
  }

  # repeat the same tunnel2_* options
  tunnel2_ike_versions                 = ["ikev2"]
  tunnel2_phase1_encryption_algorithms = ["AES256-GCM-16"]
  tunnel2_phase1_integrity_algorithms  = ["SHA2-256"]
  tunnel2_phase1_dh_group_numbers      = [20]
  tunnel2_phase2_encryption_algorithms = ["AES256-GCM-16"]
  tunnel2_phase2_integrity_algorithms  = ["SHA2-256"]
  tunnel2_phase2_dh_group_numbers      = [20]
  tunnel2_dpd_timeout_action           = "restart"
  tunnel2_startup_action               = "start"
  tunnel2_log_options {
    cloudwatch_log_options {
      log_enabled       = true
      log_group_arn     = aws_cloudwatch_log_group.vpn.arn
      log_output_format = "json"
    }
  }

  tags = { Name = "vpn-mumbai-dc-r1-isp1" }
}

# The TGW creates the attachment automatically; wire it into our custom route tables
resource "aws_ec2_transit_gateway_route_table_association" "vpn_r1" {
  transit_gateway_attachment_id  = aws_vpn_connection.mumbai_dc_r1.transit_gateway_attachment_id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.edge.id
}

resource "aws_ec2_transit_gateway_route_table_propagation" "vpn_r1_to_prod" {
  transit_gateway_attachment_id  = aws_vpn_connection.mumbai_dc_r1.transit_gateway_attachment_id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.prod.id
}
# ...and propagate into nonprod, shared, inspection as your design requires

output "tunnel_ips" {
  value = {
    t1_outside = aws_vpn_connection.mumbai_dc_r1.tunnel1_address
    t1_aws_bgp = aws_vpn_connection.mumbai_dc_r1.tunnel1_vgw_inside_address   # 169.254.10.1
    t1_cgw_bgp = aws_vpn_connection.mumbai_dc_r1.tunnel1_cgw_inside_address   # 169.254.10.2
    t2_outside = aws_vpn_connection.mumbai_dc_r1.tunnel2_address
  }
}
```

```bash
# Vendor config for your device
aws ec2 get-vpn-connection-device-types --query 'VpnConnectionDeviceTypes[?Vendor==`Cisco Systems, Inc.`]'
aws ec2 get-vpn-connection-device-sample-configuration --vpn-connection-id vpn-0abc \
  --vpn-connection-device-type-id <id> --internet-key-exchange-version ikev2 --output text > vpn-config.txt

# Health
aws ec2 describe-vpn-connections --vpn-connection-ids vpn-0abc \
  --query 'VpnConnections[0].VgwTelemetry[].[OutsideIpAddress,Status,StatusMessage,AcceptedRouteCount]' -o table
```

### 🧪 Practical 2 — Cisco IOS-XE customer gateway (route-based, IKEv2, BGP)

```text
! ---------- IKEv2 ----------
crypto ikev2 proposal AWS-PROP
 encryption aes-gcm-256
 prf sha256
 group 20
crypto ikev2 policy AWS-POL
 proposal AWS-PROP
crypto ikev2 keyring AWS-KEYS
 peer AWS-T1
  address 52.66.10.11
  pre-shared-key <PSK-T1>
 peer AWS-T2
  address 13.234.20.22
  pre-shared-key <PSK-T2>
crypto ikev2 profile AWS-PROF
 match identity remote address 52.66.10.11 255.255.255.255
 match identity remote address 13.234.20.22 255.255.255.255
 identity local address 203.0.113.10
 authentication remote pre-share
 authentication local pre-share
 keyring local AWS-KEYS
 dpd 10 3 periodic
! ---------- IPsec ----------
crypto ipsec transform-set AWS-TS esp-gcm 256
 mode tunnel
crypto ipsec profile AWS-IPSEC
 set transform-set AWS-TS
 set pfs group20
 set ikev2-profile AWS-PROF
! ---------- Tunnels (VTI) ----------
interface Tunnel1
 description AWS tunnel 1
 ip address 169.254.10.2 255.255.255.252
 ip tcp adjust-mss 1379
 tunnel source GigabitEthernet0/0/0
 tunnel destination 52.66.10.11
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile AWS-IPSEC
interface Tunnel2
 description AWS tunnel 2
 ip address 169.254.10.6 255.255.255.252
 ip tcp adjust-mss 1379
 tunnel source GigabitEthernet0/0/0
 tunnel destination 13.234.20.22
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile AWS-IPSEC
! ---------- Route filters ----------
ip prefix-list ONPREM-OUT seq 10 permit 172.16.0.0/16
ip prefix-list AWS-IN     seq 10 permit 10.16.0.0/12 le 24
ip prefix-list AWS-IN     seq 20 permit 10.32.0.0/12 le 24
route-map VPN-OUT permit 10
 match ip address prefix-list ONPREM-OUT
route-map VPN-IN permit 10
 match ip address prefix-list AWS-IN
 set local-preference 100
! ---------- BGP ----------
router bgp 65010
 bgp log-neighbor-changes
 neighbor 169.254.10.1 remote-as 64600
 neighbor 169.254.10.1 timers 10 30 30
 neighbor 169.254.10.5 remote-as 64600
 neighbor 169.254.10.5 timers 10 30 30
 address-family ipv4
  network 172.16.0.0 mask 255.255.0.0
  neighbor 169.254.10.1 activate
  neighbor 169.254.10.1 route-map VPN-IN in
  neighbor 169.254.10.1 route-map VPN-OUT out
  neighbor 169.254.10.5 activate
  neighbor 169.254.10.5 route-map VPN-IN in
  neighbor 169.254.10.5 route-map VPN-OUT out
  maximum-paths 2                      ! use both tunnels (ECMP) on-prem side too
 exit-address-family
!
ip route 172.16.0.0 255.255.0.0 Null0  ! anchor the summary so BGP can advertise it
```

> Always start from the AWS-generated config for your exact model and OS version; the above shows the moving parts you need to understand and review.

### 🧪 Practical 3 — Build a full lab: "on-prem" = a VPC in another region running strongSwan + FRR

This is the best way to learn hybrid networking without a physical router. Cost: one small EC2 instance, one Elastic IP, and the VPN connection hours — **delete it after the lab**.

1. In **ap-southeast-1**, create a VPC `172.16.0.0/16` ("Mumbai DC") with a public subnet and an Ubuntu EC2 (`t3.small`) with an **Elastic IP**; **disable source/destination check**; security group allows UDP 500/4500 from AWS tunnel IPs (fill in after step 2) and all traffic from `172.16.0.0/16`.
2. In ap-south-1, create a CGW with that EIP and ASN 65010, and a dynamic VPN to the TGW (Practical 1).
3. On the EC2:

```bash
sudo apt-get update && sudo apt-get install -y strongswan-swanctl charon-systemd frr
sudo sed -i 's/^bgpd=no/bgpd=yes/' /etc/frr/daemons
echo -e "net.ipv4.ip_forward=1\nnet.ipv4.conf.all.rp_filter=2" | sudo tee /etc/sysctl.d/99-vpn.conf && sudo sysctl --system
```

`/etc/swanctl/conf.d/aws.conf` (route-based with XFRM interfaces):

```text
connections {
  aws-t1 {
    version = 2
    local_addrs  = 172.16.1.10            # instance private IP (EC2 sits behind 1:1 NAT of the EIP)
    remote_addrs = <TUNNEL1_OUTSIDE_IP>
    proposals = aes256gcm16-prfsha256-ecp384
    dpd_delay = 10s
    local  { auth = psk  id = <ELASTIC_IP> }
    remote { auth = psk  id = <TUNNEL1_OUTSIDE_IP> }
    children {
      t1 {
        local_ts  = 0.0.0.0/0
        remote_ts = 0.0.0.0/0
        if_id_in  = 1
        if_id_out = 1
        esp_proposals = aes256gcm16-ecp384
        start_action = start
        dpd_action   = restart
      }
    }
  }
  aws-t2 {
    version = 2
    local_addrs  = 172.16.1.10
    remote_addrs = <TUNNEL2_OUTSIDE_IP>
    proposals = aes256gcm16-prfsha256-ecp384
    dpd_delay = 10s
    local  { auth = psk  id = <ELASTIC_IP> }
    remote { auth = psk  id = <TUNNEL2_OUTSIDE_IP> }
    children {
      t2 {
        local_ts  = 0.0.0.0/0
        remote_ts = 0.0.0.0/0
        if_id_in  = 2
        if_id_out = 2
        esp_proposals = aes256gcm16-ecp384
        start_action = start
        dpd_action   = restart
      }
    }
  }
}
secrets {
  ike-t1 { id = <TUNNEL1_OUTSIDE_IP>  secret = "<PSK-T1>" }
  ike-t2 { id = <TUNNEL2_OUTSIDE_IP>  secret = "<PSK-T2>" }
}
```

> Proposals must match the AWS tunnel options exactly. Here: AES256-GCM, PRF SHA2-256 (AWS's "integrity" setting acts as the PRF with GCM) and DH group 20 (= `ecp384` in strongSwan) — the same as the Terraform in Practical 1.

```bash
# Tunnel interfaces carrying the BGP inside IPs
sudo ip link add xfrm1 type xfrm dev ens5 if_id 1 && sudo ip addr add 169.254.10.2/30 dev xfrm1 && sudo ip link set xfrm1 up mtu 1436
sudo ip link add xfrm2 type xfrm dev ens5 if_id 2 && sudo ip addr add 169.254.10.6/30 dev xfrm2 && sudo ip link set xfrm2 up mtu 1436
sudo iptables -t mangle -A FORWARD -o xfrm+ -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss 1379
sudo swanctl --load-all && sudo swanctl --list-sas
```

`/etc/frr/frr.conf`:

```text
ip prefix-list ONPREM-OUT seq 10 permit 172.16.0.0/16
ip prefix-list AWS-IN seq 10 permit 10.0.0.0/8 le 24
route-map OUT permit 10
 match ip address prefix-list ONPREM-OUT
route-map IN permit 10
 match ip address prefix-list AWS-IN
!
router bgp 65010
 bgp router-id 172.16.1.10
 neighbor 169.254.10.1 remote-as 64600
 neighbor 169.254.10.1 timers 10 30
 neighbor 169.254.10.5 remote-as 64600
 neighbor 169.254.10.5 timers 10 30
 address-family ipv4 unicast
  network 172.16.0.0/16
  neighbor 169.254.10.1 route-map IN in
  neighbor 169.254.10.1 route-map OUT out
  neighbor 169.254.10.5 route-map IN in
  neighbor 169.254.10.5 route-map OUT out
  maximum-paths 2
 exit-address-family
!
ip route 172.16.0.0/16 blackhole
```

```bash
sudo systemctl restart frr
sudo vtysh -c "show bgp summary"            # both neighbours Established
sudo vtysh -c "show ip route bgp"           # 10.16.0.0/x via 169.254.10.1 and .5
```

4. In the "on-prem" VPC route table, send `10.0.0.0/8` to the strongSwan instance's ENI. Test ping/curl from another instance in `172.16.0.0/16` to an EC2 in a prod VPC.
5. Failure drills: `sudo swanctl --terminate --ike aws-t1` and watch traffic move to tunnel 2; stop FRR and watch TGW routes withdraw.

### ⚠️ Gotchas
- **Only one tunnel configured** → outage during AWS tunnel endpoint maintenance (AWS notifies, then updates one tunnel at a time).
- NAT-T: if the CGW is behind NAT, IKE/ESP move to UDP 4500, and the CGW's IKE identity must be its public IP.
- With **static** VPN to a TGW, you must add static routes in the TGW route table yourself and there's no automatic failover between connections.
- **Asymmetric routing**: tunnel 1 up for outbound but AWS returns via tunnel 2 → a stateful on-prem firewall drops the replies. Either ECMP on both sides with a firewall that tolerates it, or make one tunnel clearly preferred in both directions (local-pref inbound, AS-path prepend outbound).
- AWS initiates IKE only if `startup_action = start`; otherwise the CGW must initiate (send interesting traffic or configure always-on).
- Rekey or DPD mismatches cause tunnels flapping every hour — compare lifetimes on both sides.

## 🎯 Interview questions — VPN

**Q1. Why does every AWS VPN connection have two tunnels, and how should you use them?**
For resilience: the tunnels terminate on different AWS endpoints in different AZs, and AWS patches one at a time. Configure both with BGP. Run active/active with ECMP (TGW + on-prem `maximum-paths`) if your firewalls handle asymmetric flows; otherwise active/standby by AS-path prepending on the standby tunnel (influences AWS) and local preference (influences on-prem).

**Q2. You need 4 Gbps of encrypted bandwidth to AWS but have no Direct Connect yet. How?**
TGW with ECMP enabled, multiple VPN connections (e.g. two CGWs/ISPs × 2 tunnels = 4 tunnels ≈ 5 Gbps aggregate), BGP with equal AS paths, `maximum-paths` on-prem, and many parallel flows since a single flow is limited to one tunnel. Check the newer large-bandwidth tunnel option if supported for your setup. Long term: DX with MACsec or private IP VPN.

**Q3. Static vs dynamic VPN — when would you ever pick static?**
Only when the customer device can't run BGP (some old firewalls) or for tiny sites with one prefix. Dynamic gives automatic tunnel failover, DX/VPN failover, and route updates without tickets.

**Q4. Tunnel shows UP but no traffic passes. Debug it.**
IKE/IPsec up but: BGP not established (check TCP 179 over the tunnel, inside IPs, ASN), no routes advertised/accepted (prefix filters, `ebgp-requires-policy`, `AcceptedRouteCount` = 0), TGW route table association/propagation missing, VPC route table lacks a route to on-prem via TGW, security groups/NACLs, on-prem firewall policy, or source/dest check on a Linux CGW. Work layer by layer: IKE → IPsec SA counters → BGP → routes in TGW → VPC routes → SGs.

**Q5. How is Accelerated VPN different, and when is it worth it?**
Tunnels terminate on Global Accelerator edge locations near the CGW, so traffic rides the AWS backbone sooner — useful for distant branches over poor internet paths. TGW only, costs extra, and both tunnels use GA anycast IPs. Not compatible with every option (e.g. VPN over DX).

---

# Part 5 — Direct Connect

### In plain words
**AWS Direct Connect (DX)** is a **private, dedicated network link** from your data centre (or a colocation facility) into AWS, not over the internet. You get consistent latency, high bandwidth and lower data-transfer-out pricing.

**Analogy:** VPN is an armoured van on public roads. Direct Connect is your own private railway line into the AWS station — predictable, fast, but it takes weeks to lay the track.

### Real-world example
Acme's core banking system in the Mumbai DC replicates 3 TB/night to AWS for analytics and serves APIs to apps in EKS. Over the internet VPN, latency jitter broke the replication window. With 2 × 10G DX at two DX locations, latency is stable and transfer costs dropped.

### Key concepts

**Building blocks**

```
Your router ── cross-connect (fibre in the colo) ── AWS DX router (at a DX location)
                    │
                    └─ Connection (physical port, 1/10/100/400G dedicated or 50M–25G hosted)
                         └─ Virtual interfaces (VIFs) = 802.1Q VLAN + BGP session
                              ├─ Private VIF  → VGW or DX gateway → VPCs
                              ├─ Transit VIF  → DX gateway → Transit Gateway(s) / Cloud WAN
                              └─ Public VIF   → AWS public endpoints (S3, DynamoDB public IPs…)
```

| Concept | Detail |
|---|---|
| **DX location** | A colocation facility where AWS has routers (e.g. in Mumbai, Chennai, Delhi). Not an AWS region |
| **Dedicated connection** | Your own physical port: 1, 10, 100 or 400 Gbps. Ordered from AWS; you arrange the cross-connect |
| **Hosted connection** | Provisioned by an AWS DX Partner from their port: 50 Mbps–25 Gbps. Only one VIF per hosted connection |
| **LAG** | Bundle several identical dedicated connections at the same location (LACP) for capacity. **Not** resilience across locations |
| **LOA-CFA** | Letter of Authorisation – Connecting Facility Assignment. You download it and hand it to the colo provider to build the cross-connect |
| **DX gateway (DXGW)** | Global object that connects VIFs to VGWs/TGWs in **any region** (except China). It does **not** route between its own attachments (no VIF↔VIF or VPC↔VPC through it) unless SiteLink is enabled |
| **Allowed prefixes** | On a DXGW ↔ TGW association, the list of prefixes **advertised to on-prem**. This, not the TGW route table, decides what on-prem learns over DX |
| **MTU** | Private VIF 1500/9001; transit VIF 1500/8500 |
| **BFD** | Enabled on the AWS side (300 ms × 3); enable on your router for fast failover |
| **MACsec** | Layer-2 encryption on supported 10/100/400G dedicated connections |
| **SiteLink** | Send traffic between your own sites over the AWS backbone via DX |
| **Route limits** | 100 prefixes from you per BGP session on private/transit VIFs (exceeding it drops the session); a capped number of allowed prefixes per TGW association (check current quota — it has been raised over time) |

### Resiliency models (AWS Direct Connect Resiliency Toolkit)

| Model | Topology | Use |
|---|---|---|
| **Maximum resiliency** | 2 DX locations × 2 connections each (on separate AWS devices) | Critical production — highest SLA |
| **High resiliency** | 1 connection at each of 2 DX locations | Most production workloads |
| **Development & test** | 2 connections at 1 location on separate devices | Non-critical |
| + **VPN backup** | Any of the above plus Site-to-Site VPN over the internet | Cheap extra path for total DX failure |

> SLAs apply only when you build the recommended topology. Always confirm current SLA terms with AWS.

## 🛠️ Setup runbook — Dedicated DX with transit VIFs to the production TGW

Expect **4–12 weeks** end to end for dedicated connections (port provisioning, cross-connects, carrier circuits). Start early.

| # | Step | Owner | Verify |
|---|---|---|---|
| 1 | **Choose locations & capacity.** Two DX locations in the same metro (or nearby) for high resiliency; size for peak + failover (each link must carry 100% of traffic alone) | Network architect | Design doc signed off |
| 2 | **Order connections** in the network account (or a dedicated connectivity account): `create-connection` per location, optionally request MACsec | AWS console/CLI | State `requested` |
| 3 | **Download LOA-CFA** (`describe-loa`) for each connection; valid ~90 days | Network team | PDF per connection |
| 4 | **Cross-connect / carrier circuit:** colo provider connects your cage (or carrier's) to the AWS port listed on the LOA. If your router is in your DC, a carrier/partner extends the circuit to the DX location | Colo / carrier | Connection state → `available`; light levels OK |
| 5 | **Physical config on your router:** single-mode fibre, correct optic (10GBASE-LR for 10G), **auto-negotiation off** for 10G+, 802.1Q trunk | DC network team | Interface up/up, no CRC errors |
| 6 | **Create the DX gateway** with ASN 64700 (once, global) | Network account | DXGW `available` |
| 7 | **Associate DXGW with the TGW** and set **allowed prefixes** = AWS summaries (`10.16.0.0/12`) | Network account | Association `associated`; TGW gets a **DX gateway attachment** |
| 8 | **Create a transit VIF on each connection** → DXGW: VLAN, your ASN 65010, /30 or /31 peering IPs (or auto-assigned 169.254.x.x), MD5 key, MTU 8500 | Network account | VIF state `pending` → `available` once BGP is up |
| 9 | **Configure the VLAN sub-interface + BGP + BFD** on your router for each VIF (config below) | DC network team | BGP Established, BFD up |
| 10 | **Route policy:** advertise on-prem summaries only; tag communities for primary/secondary; set local-pref inbound (Part 8) | DC network team | `advertised-routes` shows correct prefixes + communities |
| 11 | **TGW routing:** associate the DXGW attachment with the **edge** route table; propagate it into prod/nonprod/shared (Part 7) | Network account | `172.16.0.0/16` propagated in TGW RTs |
| 12 | **Test** connectivity, latency, MTU 8500 end to end, and **failover** (Resiliency Toolkit failover test or shutting BGP on one VIF) | Both teams | Measured failover time recorded |
| 13 | **Monitoring:** CloudWatch alarms on `ConnectionState`, `VirtualInterfaceBpsEgress/Ingress` (>70% sustained), light levels, BGP status (via EventBridge / periodic `describe-virtual-interfaces`), AWS Health DX maintenance events | Network ops | Alarms routed to on-call |
| 14 | **Add VPN backup** (Part 4 runbook) and verify DX → VPN failover | Network team | |

### 🧪 Practical 1 — DX objects in Terraform

```hcl
data "aws_dx_location" "loc_a" { location_code = var.dx_location_a }   # e.g. from describe-locations
data "aws_dx_location" "loc_b" { location_code = var.dx_location_b }

resource "aws_dx_connection" "loc_a" {
  name      = "dx-mumbai-dc-locA-10g"
  bandwidth = "10Gbps"
  location  = data.aws_dx_location.loc_a.location_code
  tags      = { site = "mumbai-dc", role = "primary" }
}

resource "aws_dx_connection" "loc_b" {
  name      = "dx-mumbai-dc-locB-10g"
  bandwidth = "10Gbps"
  location  = data.aws_dx_location.loc_b.location_code
  tags      = { site = "mumbai-dc", role = "secondary" }
}

resource "aws_dx_gateway" "main" {
  name            = "dxgw-acme"
  amazon_side_asn = "64700"
}

resource "aws_dx_gateway_association" "tgw_aps1" {
  dx_gateway_id         = aws_dx_gateway.main.id
  associated_gateway_id = aws_ec2_transit_gateway.hub.id
  allowed_prefixes      = ["10.16.0.0/12"]          # what on-prem learns over DX from this TGW
}

resource "aws_dx_transit_virtual_interface" "loc_a" {
  name             = "tvif-mumbai-dc-locA"
  connection_id    = aws_dx_connection.loc_a.id
  dx_gateway_id    = aws_dx_gateway.main.id
  vlan             = 101
  address_family   = "ipv4"
  bgp_asn          = 65010
  amazon_address   = "169.254.100.1/30"
  customer_address = "169.254.100.2/30"
  bgp_auth_key     = var.bgp_md5_loc_a
  mtu              = 8500
}

resource "aws_dx_transit_virtual_interface" "loc_b" {
  name             = "tvif-mumbai-dc-locB"
  connection_id    = aws_dx_connection.loc_b.id
  dx_gateway_id    = aws_dx_gateway.main.id
  vlan             = 102
  address_family   = "ipv4"
  bgp_asn          = 65010
  amazon_address   = "169.254.100.5/30"
  customer_address = "169.254.100.6/30"
  bgp_auth_key     = var.bgp_md5_loc_b
  mtu              = 8500
}

# The DX gateway attachment that appears on the TGW
data "aws_ec2_transit_gateway_dx_gateway_attachment" "dxgw" {
  transit_gateway_id = aws_ec2_transit_gateway.hub.id
  dx_gateway_id      = aws_dx_gateway.main.id
  depends_on         = [aws_dx_gateway_association.tgw_aps1]
}

resource "aws_ec2_transit_gateway_route_table_association" "dxgw" {
  transit_gateway_attachment_id  = data.aws_ec2_transit_gateway_dx_gateway_attachment.dxgw.id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.edge.id
}
```

> For a **hosted connection** from a partner: the partner creates it in your account; you accept it (`confirm-connection`) and then create the VIF yourself — or the partner creates a hosted VIF that you accept with `confirm-transit-virtual-interface` (Terraform: `aws_dx_hosted_transit_virtual_interface_accepter`).

```bash
aws directconnect describe-locations --query 'locations[?region==`ap-south-1`].[locationCode,locationName]' -o table
aws directconnect describe-loa --connection-id dxcon-abc123 --output text --query loaContent | base64 -d > loa-locA.pdf
aws directconnect describe-connections --query 'connections[].[connectionName,connectionState,bandwidth,location]' -o table
aws directconnect describe-virtual-interfaces \
  --query 'virtualInterfaces[].[virtualInterfaceName,virtualInterfaceState,bgpPeers[0].bgpStatus,bgpPeers[0].bgpPeerState]' -o table
aws directconnect describe-direct-connect-gateway-associations --direct-connect-gateway-id <dxgw-id>
```

### 🧪 Practical 2 — Router side for one transit VIF (Cisco IOS-XE)

```text
interface TenGigabitEthernet0/1/0
 description DX locA dxcon-abc123
 no ip address
 no negotiation auto
 mtu 8504
!
interface TenGigabitEthernet0/1/0.101
 description tvif-mumbai-dc-locA
 encapsulation dot1Q 101
 ip address 169.254.100.2 255.255.255.252
 ip mtu 8500
 bfd interval 300 min_rx 300 multiplier 3
!
router bgp 65010
 neighbor 169.254.100.1 remote-as 64700
 neighbor 169.254.100.1 password <MD5-KEY>
 neighbor 169.254.100.1 fall-over bfd
 address-family ipv4
  neighbor 169.254.100.1 activate
  neighbor 169.254.100.1 send-community
  neighbor 169.254.100.1 soft-reconfiguration inbound
  neighbor 169.254.100.1 maximum-prefix 50 80 warning-only     ! what we accept FROM AWS
  neighbor 169.254.100.1 route-map DX-PRIMARY-IN in
  neighbor 169.254.100.1 route-map DX-PRIMARY-OUT out
```

(The route-maps implementing primary/secondary behaviour are in [Part 8](#part-8--hybrid-redundancy-with-multiple-bgp-connections).)

### ⚠️ Gotchas
- **A LAG is not redundancy.** Two ports in a LAG at one location share the location, the AWS device pair and often the same fibre path.
- **Allowed prefixes, not TGW routes, decide what on-prem learns over DX.** Add a new region range and forget the allowed prefix list → on-prem can't reach it over DX (it may silently go over VPN instead).
- Over 100 prefixes from on-prem on a VIF → **BGP session goes down**. Summarise; filter outbound with prefix-lists and set a local outbound limit.
- The DXGW doesn't provide transit between two of your sites or between two TGWs attached to it. Use SiteLink (site-to-site) or TGW peering (TGW-to-TGW).
- MTU mismatch (8500 on AWS, 1500 on your sub-interface) → BGP up but large packets dropped.
- AWS performs DX maintenance — subscribe to AWS Health events; plan so one location can carry all traffic.
- Public VIF advertises AWS public ranges to you — don't redistribute them into your internal network blindly.

## 🎯 Interview questions — Direct Connect

**Q1. Private VIF vs transit VIF vs public VIF?**
Private VIF: reach VPCs through a VGW (one VPC) or a DXGW (many VGWs across regions). Transit VIF: reach Transit Gateways (and Cloud WAN) through a DXGW — the enterprise standard. Public VIF: reach AWS public service endpoints (S3, etc.) privately over DX; you receive AWS public prefixes and must own public IPs to advertise.

**Q2. Why can't two of your data centres talk to each other through the same DX gateway?**
A DXGW only passes traffic between VIFs and VGW/TGW associations, not between VIFs — unless you enable **SiteLink** on the VIFs (extra charge). Without it, use your WAN, or route DC→AWS→DC through a TGW with VPN attachments (not recommended).

**Q3. How do you encrypt traffic over DX?**
MACsec on supported dedicated connections (line-rate, Layer 2, hop between your router and AWS DX router), or **private IP VPN** (IPsec over a transit VIF to the TGW), or application-level TLS. Regulated industries usually require one of the first two plus TLS.

**Q4. Walk me through how a packet from an EC2 instance reaches the Mumbai DC over DX.**
Instance → subnet route table `172.16.0.0/12 → TGW` → TGW attachment ENI in the TGW subnet → TGW route table associated with that VPC attachment has `172.16.0.0/16` propagated from the DXGW attachment → DXGW → best transit VIF per BGP (local-pref communities, AS path) → AWS DX router → cross-connect → your router → DC network. Return: DC router learns `10.16.0.0/12` via BGP (from allowed prefixes) with local-pref → back over the chosen VIF.

**Q5. Your DX has been ordered for 6 weeks and is still not live. What usually blocks it?**
LOA expired or wrong cage details, the colo cross-connect not ordered or patched to the wrong port, carrier last-mile delays, wrong optics/fibre type, auto-negotiation enabled, VLAN mismatch, or BGP IP/ASN/MD5 mismatches once Layer 1 is up. Check `ConnectionState`, light levels, then VIF BGP status step by step.

**Q6. You need to connect TGWs in Mumbai and Singapore to the same DCs over DX. How?**
One DXGW associated with both TGWs (DXGW is global), allowed prefixes per association (`10.16.0.0/12` and `10.32.0.0/12`), transit VIFs from both DX locations to the DXGW. On-prem learns both summaries; AWS picks the path per prefix. Traffic between the two TGWs still uses TGW peering, not the DXGW.

---

# Part 6 — Transit Gateway: concepts

### In plain words
A **Transit Gateway (TGW)** is a regional **cloud router** that connects VPCs, VPNs, Direct Connect, SD-WAN appliances and other TGWs in a **hub-and-spoke** model. Instead of a mesh of peering links, every network connects once to the hub, and route tables on the hub decide who can talk to whom.

**Analogy:** A metro interchange station. Every line (VPC, VPN, DX) stops there once; route tables are the signboards that decide which platform connects to which.

### Real-world example
Acme had 40 VPCs with ~300 peering connections and three VPNs per VPC. After moving to one TGW per region: 40 VPC attachments, one DXGW attachment, two VPN attachments, five route tables enforcing prod/nonprod isolation — and on-prem connectivity for any new VPC in minutes.

### Key concepts

**Attachments** (what plugs into the TGW)

| Attachment | Connects | Routing |
|---|---|---|
| **VPC** | A VPC, via ENIs in one subnet per AZ | Propagates the VPC CIDRs |
| **VPN** | Site-to-Site VPN connection | Static or BGP |
| **Direct Connect gateway** | DX transit VIFs via a DXGW | BGP; AWS → on-prem advertisement controlled by allowed prefixes |
| **Connect** | SD-WAN/virtual appliances over **GRE + BGP**, riding a VPC or DX attachment | BGP; up to 4 Connect peers per attachment, ~5 Gbps per peer |
| **Peering** | Another TGW (same or different region/account) | **Static routes only** |

**Route tables, associations and propagations** — the three words that explain everything:

| Term | Meaning | Rule |
|---|---|---|
| **Route table** | A routing table *on the TGW* | Up to 20 per TGW by default |
| **Association** | "Traffic **arriving from** this attachment is routed using *this* table" | **Exactly one** table per attachment |
| **Propagation** | "This attachment's routes are **installed into** that table" | Any number of tables |
| **Static route** | Manually added route to an attachment or **blackhole** | Beats propagated routes for the same prefix |
| **Prefix list reference** | Static route that uses a managed prefix list | Easier to maintain summaries |

**Mental model:** *association decides which table I read; propagation decides which tables know about me.* Segmentation = careful choice of associations and propagations.

**Other must-know features**

| Feature | What it does |
|---|---|
| **Default route table association/propagation** | Turn **off** in production; otherwise every new attachment can talk to everything |
| **Auto-accept shared attachments** | Keep **off**; accept attachments deliberately (or via automation) |
| **Appliance mode** (per VPC attachment) | Keeps both directions of a flow on the **same AZ** in an inspection VPC → essential for stateful firewalls |
| **AZ affinity** | TGW keeps traffic in the source AZ when the destination attachment has an ENI in that AZ — attach every AZ you use |
| **DNS support** | Resolve public DNS names of instances to private IPs across attachments |
| **Security group referencing** | Reference SGs across VPCs attached to the same TGW (opt-in feature; check support for your setup) |
| **ECMP for VPN** | Load-share across VPN tunnels/connections with equal BGP routes |
| **Multicast** | TGW multicast domains (rare, but some trading/media apps) |
| **Flow logs** | TGW-level flow logs, including attachment and AZ details |
| **Network Manager** | Topology view, route analyzer, events (in us-west-2 home region) |
| **Cost** | Per attachment-hour + per GB processed (data sent *through* the TGW); inter-region peering adds data transfer |

### Three common route-table designs

| Design | Route tables | Good for |
|---|---|---|
| **Flat** | One table, everything propagates and associates | Small labs only |
| **Segmented** | prod / nonprod / shared / edge (on-prem) | Most enterprises: isolation without inspecting everything |
| **Inspect-everything** | spoke table → `0/0` to inspection VPC; firewall table knows all routes | Regulated environments: all east-west and north-south inspected |

### 🎯 Interview questions — TGW concepts

**Q1. Explain association vs propagation with an example.**
A prod VPC attachment is *associated* with the `prod` table, so traffic from it uses prod routes. It *propagates* its CIDR into `prod`, `shared` and `edge`, so those tables can return traffic to it. It does **not** propagate into `nonprod`, so nonprod can't reach it. Isolation comes from what's missing.

**Q2. Why must appliance mode be enabled on an inspection VPC attachment?**
Without it, the TGW picks the AZ for each direction independently (based on the source attachment's AZ). A flow from AZ-a to AZ-b and its reply could hit different firewall endpoints, and a stateful firewall drops the reply as it never saw the SYN. Appliance mode uses a flow hash to pin both directions to one AZ for the life of the flow.

**Q3. TGW vs VPC peering — when is peering still the right answer?**
Peering: no hourly or per-GB processing charge (only data transfer), no bandwidth bottleneck, lowest latency, simple for a few high-volume VPC pairs (e.g. a data lake VPC and an analytics VPC). TGW: transitive routing, segmentation, hybrid connectivity, scale. Many estates use TGW for everything plus a couple of peerings for heavy point-to-point flows.

**Q4. Two attachments propagate the same prefix into a TGW route table — what happens?**
Same prefix length: TGW applies its preference order (VPC > DXGW > Connect > VPN). If two VPN attachments advertise it with equal AS paths and ECMP is enabled, it load-shares. Two VPCs can't propagate the same CIDR into one table — the second propagation is ignored (you'll see only one), which is a sign of overlapping CIDRs.

**Q5. What does a blackhole route do and when would you add one?**
Drops traffic for that prefix at the TGW. Use it to enforce isolation as a safety net (e.g. `10.24.0.0/13` blackhole in the prod table, so a mistaken propagation or a summary route can't leak prod→nonprod), and for unused summary space so packets die at the TGW instead of looping or leaving via a default route.

---

# Part 7 — Runbook: Transit Gateway in production, start to finish

This is the end-to-end build Acme used. It is written as phases with an explicit **verification gate** after each one. Don't move on until the gate passes.

## Phase 0 — Design and prerequisites

| Item | Decision for Acme |
|---|---|
| Owner account | Dedicated **network** account (Infrastructure OU) |
| Regions | ap-south-1 now, ap-southeast-1 next (Part 9) |
| TGW ASN | 64600 (ap-south-1), 64610 (ap-southeast-1) |
| Route tables | `prod`, `nonprod`, `shared`, `edge` (on-prem), `inspection` |
| Isolation rules | prod ↔ nonprod **blocked**; both ↔ shared and on-prem **allowed**; all internet via central egress with inspection |
| Attachment subnets | Dedicated /28 per AZ in every VPC |
| Sharing | RAM to the organisation (Workloads and Infrastructure OUs) |
| Accept model | `auto_accept = disable`; network team (or automation) accepts, associates, propagates based on tag `segment` |
| Default RT behaviour | Association and propagation **disabled** |
| IaC | Terraform; network account pipeline owns the TGW and route tables; spoke pipelines own their attachment + VPC routes |

**Prerequisites checklist**
- [ ] RAM sharing with Organizations enabled: `aws ram enable-sharing-with-aws-organization` (management account)
- [ ] Service quotas checked: TGWs per region, attachments per TGW, routes per route table, VPN connections
- [ ] IPAM pools in place (Part 2) — no overlaps between any spoke, shared, on-prem range
- [ ] Change approval: TGW changes are production network changes — peer review + maintenance window for anything touching existing routes
- [ ] Naming/tagging standard: `tgw-<region>`, `tgw-rt-<segment>`, attachment tags `segment`, `env`, `owner`

## Phase 1 — Create the Transit Gateway (network account)

```hcl
resource "aws_ec2_transit_gateway" "hub" {
  description                        = "tgw-aps1-prod-hub"
  amazon_side_asn                    = 64600
  auto_accept_shared_attachments     = "disable"
  default_route_table_association    = "disable"
  default_route_table_propagation    = "disable"
  dns_support                        = "enable"
  vpn_ecmp_support                   = "enable"
  multicast_support                  = "disable"
  security_group_referencing_support = "enable"     # requires a recent AWS provider version
  transit_gateway_cidr_blocks        = ["10.255.0.0/24"]   # only needed for Connect (GRE) peers
  tags = { Name = "tgw-aps1" }
}
```

**Gate 1:** `aws ec2 describe-transit-gateways --query 'TransitGateways[].[TransitGatewayId,State,Options.AmazonSideAsn,Options.DefaultRouteTableAssociation]'` → `available`, `64600`, `disable`.

## Phase 2 — Create route tables

```hcl
locals {
  segments = ["prod", "nonprod", "shared", "edge", "inspection"]
}

resource "aws_ec2_transit_gateway_route_table" "rt" {
  for_each           = toset(local.segments)
  transit_gateway_id = aws_ec2_transit_gateway.hub.id
  tags               = { Name = "tgw-rt-${each.key}" }
}

# convenient aliases used elsewhere in this guide
locals {
  rt_prod       = aws_ec2_transit_gateway_route_table.rt["prod"].id
  rt_nonprod    = aws_ec2_transit_gateway_route_table.rt["nonprod"].id
  rt_shared     = aws_ec2_transit_gateway_route_table.rt["shared"].id
  rt_edge       = aws_ec2_transit_gateway_route_table.rt["edge"].id
  rt_inspection = aws_ec2_transit_gateway_route_table.rt["inspection"].id
}
```

> In earlier snippets this guide refers to `aws_ec2_transit_gateway_route_table.prod` / `.edge`; with `for_each` those become `aws_ec2_transit_gateway_route_table.rt["prod"]` etc.

**The routing matrix (segmented model with central egress):**

| TGW route table | Associated with | Propagations in (who it can reach) | Static routes |
|---|---|---|---|
| `prod` | prod VPC attachments | prod VPCs*, shared VPC, edge (DXGW + VPNs) | `0.0.0.0/0 → inspection VPC attachment`; **blackhole** `10.24.0.0/13` |
| `nonprod` | nonprod VPC attachments | nonprod VPCs, shared VPC, edge | `0.0.0.0/0 → inspection`; **blackhole** `10.16.0.0/13` |
| `shared` | shared-services VPC | prod, nonprod, edge | `0.0.0.0/0 → inspection` |
| `edge` | DXGW attachment, VPN attachments | prod, nonprod, shared | — |
| `inspection` | inspection/egress VPC | prod, nonprod, shared, edge | — |

\* Remove "prod VPCs" propagation into `prod` if prod VPCs shouldn't talk to each other without inspection.

> **Longest-prefix trick:** the shared-services VPC (`10.16.0.0/20`) sits inside the prod range. In the `nonprod` table, its propagated `/20` is more specific than the `10.16.0.0/13` blackhole, so nonprod can still reach shared services while every other prod address is dropped.

**Gate 2:** five route tables, all `available`, no associations yet.

## Phase 3 — Share the TGW with the organisation (RAM)

```hcl
resource "aws_ram_resource_share" "tgw" {
  name                      = "tgw-aps1"
  allow_external_principals = false
  tags                      = { Name = "tgw-aps1-share" }
}

resource "aws_ram_resource_association" "tgw" {
  resource_arn       = aws_ec2_transit_gateway.hub.arn
  resource_share_arn = aws_ram_resource_share.tgw.arn
}

resource "aws_ram_principal_association" "workloads_ou" {
  principal          = var.workloads_ou_arn          # arn:aws:organizations::<mgmt>:ou/o-xxxx/ou-xxxx
  resource_share_arn = aws_ram_resource_share.tgw.arn
}

resource "aws_ram_principal_association" "infra_ou" {
  principal          = var.infrastructure_ou_arn
  resource_share_arn = aws_ram_resource_share.tgw.arn
}

# Publish the TGW ID and the "corporate networks" prefix list for spokes to consume
resource "aws_ec2_managed_prefix_list" "corp" {
  name           = "pl-corp-networks"
  address_family = "IPv4"
  max_entries    = 10
  entry {
    cidr        = "10.0.0.0/8"
    description = "All AWS"
  }
  entry {
    cidr        = "172.16.0.0/12"
    description = "On-prem DCs"
  }
}

resource "aws_ram_resource_association" "corp_pl" {
  resource_arn       = aws_ec2_managed_prefix_list.corp.arn
  resource_share_arn = aws_ram_resource_share.tgw.arn
}
```

**Gate 3:** from a workload account, `aws ec2 describe-transit-gateways` shows `tgw-aps1` (owner = network account) and `aws ec2 describe-managed-prefix-lists` shows `pl-corp-networks`.

## Phase 4 — Attach the first spoke VPC (spoke account) and accept it (network account)

**Spoke account (part of the standard VPC module / AFT customization):**

```hcl
resource "aws_subnet" "tgw" {
  for_each          = var.tgw_subnet_cidrs          # { "ap-south-1a" = "10.16.47.0/28", ... }
  vpc_id            = aws_vpc.app.id
  availability_zone = each.key
  cidr_block        = each.value
  tags              = { Name = "tgw-${each.key}" }
}

resource "aws_ec2_transit_gateway_vpc_attachment" "this" {
  transit_gateway_id                 = var.tgw_id
  vpc_id                             = aws_vpc.app.id
  subnet_ids                         = [for s in aws_subnet.tgw : s.id]   # one per AZ you use
  dns_support                        = "enable"
  security_group_referencing_support = "enable"
  appliance_mode_support             = "disable"
  tags = {
    Name    = "tgwa-payments-prod"
    segment = "prod"                                # drives association/propagation
    owner   = "payments"
  }
}
```

**Network account (accept + wire into route tables):**

```hcl
variable "spokes" {
  # filled by pipeline / automation; one entry per spoke attachment
  type = map(object({ attachment_id = string, segment = string }))
  default = {
    payments-prod = { attachment_id = "tgw-attach-0aaa", segment = "prod" }
    payments-dev  = { attachment_id = "tgw-attach-0bbb", segment = "nonprod" }
  }
}

locals {
  # which route tables each segment propagates INTO
  propagate_into = {
    prod    = ["prod", "shared", "edge", "inspection"]
    nonprod = ["nonprod", "shared", "edge", "inspection"]
    shared  = ["prod", "nonprod", "edge", "inspection"]
  }
  propagations = merge([
    for name, s in var.spokes : {
      for rt in local.propagate_into[s.segment] : "${name}-${rt}" => { attachment_id = s.attachment_id, rt = rt }
    }
  ]...)
}

resource "aws_ec2_transit_gateway_vpc_attachment_accepter" "spoke" {
  for_each                                        = var.spokes
  transit_gateway_attachment_id                   = each.value.attachment_id
  transit_gateway_default_route_table_association = false
  transit_gateway_default_route_table_propagation = false
  tags                                            = { Name = "tgwa-${each.key}", segment = each.value.segment }
}

resource "aws_ec2_transit_gateway_route_table_association" "spoke" {
  for_each                       = var.spokes
  transit_gateway_attachment_id  = each.value.attachment_id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.rt[each.value.segment].id
  depends_on                     = [aws_ec2_transit_gateway_vpc_attachment_accepter.spoke]
}

resource "aws_ec2_transit_gateway_route_table_propagation" "spoke" {
  for_each                       = local.propagations
  transit_gateway_attachment_id  = each.value.attachment_id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.rt[each.value.rt].id
  depends_on                     = [aws_ec2_transit_gateway_vpc_attachment_accepter.spoke]
}
```

> **Automating at scale:** instead of editing a map, many teams let spokes attach with a `segment` tag, and an EventBridge rule on TGW attachment events (from Network Manager, or a scheduled reconciler Lambda) accepts the attachment, validates the CIDR against IPAM, and associates/propagates by tag. Keep a human approval for `prod`.

**Gate 4:**

```bash
aws ec2 describe-transit-gateway-vpc-attachments --filters Name=transit-gateway-id,Values=$TGW \
  --query 'TransitGatewayVpcAttachments[].[TransitGatewayAttachmentId,State,Tags[?Key==`segment`]|[0].Value]' -o table
aws ec2 get-transit-gateway-route-table-associations --transit-gateway-route-table-id $RT_PROD
aws ec2 search-transit-gateway-routes --transit-gateway-route-table-id $RT_SHARED \
  --filters Name=type,Values=propagated --query 'Routes[].[DestinationCidrBlock,TransitGatewayAttachments[0].ResourceId]' -o table
```

Attachment `available`, associated with the right table, its CIDR visible in the expected tables only.

## Phase 5 — Spoke VPC routing

```hcl
# Private app/data subnets: corporate networks and the internet both go to the TGW
resource "aws_route" "corp_to_tgw" {
  for_each                   = toset(var.private_route_table_ids)
  route_table_id             = each.value
  destination_prefix_list_id = var.corp_prefix_list_id      # pl-corp-networks (10/8, 172.16/12)
  transit_gateway_id         = var.tgw_id
  depends_on                 = [aws_ec2_transit_gateway_vpc_attachment.this]
}

resource "aws_route" "default_to_tgw" {
  for_each               = toset(var.private_route_table_ids)
  route_table_id         = each.value
  destination_cidr_block = "0.0.0.0/0"
  transit_gateway_id     = var.tgw_id                        # central egress (Phase 8)
  depends_on             = [aws_ec2_transit_gateway_vpc_attachment.this]
}
```

> Prefix-list routes count against the route table quota by their **max entries**, not actual entries — keep `max_entries` small.

Also update **security groups** in the spoke to allow the needed traffic from on-prem/shared ranges (reference `pl-corp-networks` or specific CIDRs), and NACLs if used.

**Gate 5:** `aws ec2 describe-route-tables --route-table-ids rtb-... --query 'RouteTables[].Routes[]'` shows routes `active` (not `blackhole`) to the TGW.

## Phase 6 — Shared services and segmentation guardrails

```hcl
resource "aws_ec2_transit_gateway_route" "prod_blackhole_nonprod" {
  destination_cidr_block         = "10.24.0.0/13"
  blackhole                      = true
  transit_gateway_route_table_id = local.rt_prod
}

resource "aws_ec2_transit_gateway_route" "nonprod_blackhole_prod" {
  destination_cidr_block         = "10.16.0.0/13"
  blackhole                      = true
  transit_gateway_route_table_id = local.rt_nonprod
}

resource "aws_ec2_transit_gateway_route" "default_to_inspection" {
  for_each                       = toset(["prod", "nonprod", "shared"])
  destination_cidr_block         = "0.0.0.0/0"
  transit_gateway_attachment_id  = var.inspection_attachment_id   # Phase 8
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.rt[each.key].id
}
```

**Gate 6 — Reachability Analyzer matrix (automate this as a test suite):**

```bash
# Should SUCCEED: prod instance -> shared-services DNS resolver
aws ec2 create-network-insights-path --source eni-prod-app --destination eni-shared-dns \
  --protocol tcp --destination-port 53 --query NetworkInsightsPath.NetworkInsightsPathId --output text
aws ec2 start-network-insights-analysis --network-insights-path-id nip-0aaa
aws ec2 describe-network-insights-analyses --network-insights-path-id nip-0aaa \
  --query 'NetworkInsightsAnalyses[0].[Status,NetworkPathFound]'

# Should FAIL (NetworkPathFound=false): prod instance -> nonprod instance
# The "Explanations" field shows the blackhole route that blocked it — keep that as evidence for auditors.
```

| Test | Expected |
|---|---|
| prod → shared (tcp 53, 443) | ✅ path found |
| nonprod → shared | ✅ |
| prod → nonprod | ❌ blackhole in `tgw-rt-prod` |
| nonprod → prod (non-shared range) | ❌ blackhole in `tgw-rt-nonprod` |
| prod → on-prem 172.16.x.x | ✅ via DXGW attachment (after Phase 7) |
| prod → internet | ✅ via inspection → egress (after Phase 8) |

## Phase 7 — Connect on-premises

1. **Direct Connect:** follow the Part 5 runbook; associate the DXGW attachment with `edge`; propagate it into `prod`, `nonprod`, `shared`, `inspection`. Allowed prefixes on the DXGW association: `10.16.0.0/12`.
2. **VPN backup:** follow the Part 4 runbook; associate each VPN attachment with `edge`; propagate into the same tables.
3. **Redundancy policy:** apply the communities/local-pref in Part 8 so DX location A is primary, B secondary, VPN last.

```hcl
resource "aws_ec2_transit_gateway_route_table_propagation" "edge_into" {
  for_each = {
    for pair in setproduct(var.edge_attachment_ids, ["prod", "nonprod", "shared", "inspection"]) :
    "${pair[0]}-${pair[1]}" => { att = pair[0], rt = pair[1] }
  }
  transit_gateway_attachment_id  = each.value.att
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.rt[each.value.rt].id
}
```

> **What does on-prem learn?** Over DX: only the DXGW **allowed prefixes**. Over VPN: the routes in the **route table associated with the VPN attachment** (`edge`), i.e. every individual VPC CIDR propagated there. That's an asymmetry: over DX your router learns `10.16.0.0/12`, over VPN it learns several individual /20s — and the routing table always prefers the **longest prefix**, so traffic to those /20s would go over the **VPN even while DX is healthy**. Local preference can't fix this, because BGP only compares attributes between paths for the *same* prefix. The reliable fix is an **inbound filter on the VPN BGP sessions** that accepts only the region summaries (exact `/12` matches) and, if the TGW doesn't send a summary over VPN, an on-prem aggregate/static summary pointing at the tunnels with a worse administrative distance. Config in Part 8.

**Gate 7:** on-prem routers show `10.16.0.0/12` via DX (best) and via VPN (backup); TGW `prod` table shows `172.16.0.0/16` via the DXGW attachment.

## Phase 8 — Central egress & inspection

Build the inspection VPC (Part 10), attach it with **appliance mode enabled**, associate with `inspection`, and point `0.0.0.0/0` in spoke tables at it (Phase 6). Optionally route east-west traffic through it too by replacing propagations in spoke tables with a single `0/0 → inspection` route (inspect-everything model).

**Gate 8:** from a prod instance, `curl -I https://aws.amazon.com` works; the Network Firewall flow log shows the flow; a request to a non-allowlisted domain is blocked.

## Phase 9 — Observability

```hcl
resource "aws_flow_log" "tgw" {
  transit_gateway_id       = aws_ec2_transit_gateway.hub.id
  log_destination_type     = "s3"
  log_destination          = var.flowlog_bucket_arn            # log archive bucket
  traffic_type             = "ALL"
  max_aggregation_interval = 60
}

resource "aws_cloudwatch_metric_alarm" "tgw_blackhole_drops" {
  alarm_name          = "tgw-aps1-blackhole-drops"
  namespace           = "AWS/TransitGateway"
  metric_name         = "PacketDropCountBlackhole"
  dimensions          = { TransitGateway = aws_ec2_transit_gateway.hub.id }
  statistic           = "Sum"
  period              = 300
  evaluation_periods  = 1
  threshold           = 1000
  comparison_operator = "GreaterThanThreshold"
  alarm_actions       = [var.sns_network_oncall]
}
```

Also: register the TGW in **AWS Network Manager** (global network) for topology, route analysis and events; alarms on `PacketDropCountNoRoute`, VPN `TunnelState`, DX `ConnectionState`; dashboard of `BytesIn/Out` per attachment.

**Gate 9:** flow logs landing in S3, Network Manager shows the topology, test alarm fires.

## Phase 10 — Migrating existing VPC peering / VPNs to the TGW

1. Attach the VPC to the TGW (no route changes yet) — zero impact.
2. Confirm TGW tables already contain the right routes for the VPC (gate 4).
3. Per VPC, in a change window: remove the peering route (more specific) **or** keep it and add the TGW summary route; traffic shifts when the more specific peering routes are deleted. Do one VPC at a time, test, then remove the peering connection.
4. For per-VPC VPNs to on-prem: once DX/VPN on the TGW is live, withdraw on-prem advertisements on the old VGW VPN (or delete it) — traffic moves to the TGW path.
5. Keep rollback simple: re-adding the peering route restores the old path instantly.

## Phase 11 — Day-2 operations

| Task | How |
|---|---|
| New spoke VPC | AFT/VPC module creates it with IPAM CIDR, TGW subnets, attachment + tags; automation or PR in network repo associates/propagates |
| New segment | New route table + matrix update + Reachability tests |
| Remove a VPC | Delete routes in the spoke, delete attachment; propagations disappear automatically |
| Quarterly | Review route table sizes vs quotas, unused attachments (cost), blackhole drops, DX/VPN failover drill |
| Audit evidence | Reachability Analyzer results, Terraform plans, flow logs, Network Access Analyzer scopes (e.g. "no path from nonprod to prod") |

## 🎯 Interview questions — production TGW

**Q1. A new VPC was attached to the TGW, but can't reach on-prem. What do you check?**
Attachment accepted and `available`; associated with the correct table (which must contain `172.16.0.0/16` from the DXGW/VPN); VPC CIDR propagated into `edge` so the return path exists; **DXGW allowed prefixes** include the new range if it's outside the existing summary; spoke VPC route tables point on-prem ranges to the TGW; SGs/NACLs; on-prem firewall rules. Reachability Analyzer and TGW route analyzer (Network Manager) find most of these in minutes.

**Q2. How do you guarantee prod and nonprod can never talk, even if someone makes a mistake?**
Defence in depth: no cross-propagation, blackhole routes for the other environment's summary in each table, separate accounts with SCPs preventing TGW route/association changes except from the network pipeline role, Network Access Analyzer scope that alerts on any path, and periodic Reachability tests in CI.

**Q3. Why disable default route table association/propagation?**
With defaults on, every new attachment joins one table and propagates into it, creating a flat any-to-any network — any accepted attachment (including a misconfigured or compromised one) can reach everything. Explicit association/propagation is how segmentation is enforced.

**Q4. How would you let 500 accounts attach without the network team becoming a bottleneck?**
Self-service with guardrails: RAM share to OUs, standard VPC module that creates the attachment with a `segment` tag, automation that validates CIDR (IPAM), environment (account's OU matches tag) and then associates/propagates; human approval only for exceptions. Everything as code with audit logs.

**Q5. What's the impact if the TGW fails?**
TGW is a highly available regional service spread across AZs, but it's a shared dependency: misconfiguration has a big blast radius. Mitigate with change control, staged rollouts (test in a nonprod TGW first), and for the most critical paths consider separate TGWs per environment or cell-based designs.

**Q6. TGW costs are high. How do you reduce them?**
TGW charges per attachment-hour and per GB processed. Use VPC peering for heavy point-to-point flows, keep chatty services in the same VPC, use VPC endpoints locally (don't centralise endpoints if traffic volume is huge — compare endpoint cost vs TGW processing), consolidate tiny VPCs via shared VPCs, and remove idle attachments.

---

# Part 8 — Hybrid redundancy with multiple BGP connections

### In plain words
Redundancy means **no single failure takes you offline**: not a router, an ISP, a fibre cut, a DX location, or an AWS device. Multiple BGP sessions give you multiple paths; **BGP policy decides which path is used and how fast you fail over**.

**Analogy:** A hospital has two power feeds from different substations, plus a diesel generator. Having them isn't enough: the switchover has to be automatic, tested, and the generator must be able to carry the full load.

### Design principles
1. **Eliminate single points of failure in layers:** on-prem router → carrier/ISP → DX location → AWS device → AWS service. Count failures per layer.
2. **Capacity N+1:** every remaining path must carry 100% of production traffic when one fails. Two 10G links running at 70% each is *not* redundant.
3. **Decide active/active or active/standby — per direction.** And make both directions agree (symmetric) if stateful firewalls sit in the path.
4. **Fast detection:** BFD on DX (sub-second), DPD + BGP timers 10/30 on VPN.
5. **Filter everything:** prefix-lists in and out on every session; max-prefix protection.
6. **Test it:** scheduled failover drills, not just at go-live.

### The control knobs (recap)

| Want to control… | Knob | Where |
|---|---|---|
| Which link **AWS** uses to send traffic **to on-prem** | `7224:7x00` communities, then AS-path prepend | Outbound route-map on your router towards AWS |
| Which link **on-prem** uses to send traffic **to AWS** | Local preference | Inbound route-map on your router from AWS |
| DX vs VPN preference inside AWS | Automatic: DX preferred over VPN for the same prefix | — (just keep prefixes identical!) |
| ECMP across VPN tunnels/connections | Equal AS path + TGW `vpn_ecmp_support` | TGW + your `maximum-paths` |
| Failure detection speed | BFD (DX), DPD + BGP timers (VPN) | Router + AWS VPN tunnel options |

---

## 8.1 Pattern A — One VPN connection, two tunnels

```
DC router ══ tunnel 1 ══╗
          ══ tunnel 2 ══╩══ TGW
```

**Active/active (ECMP):** both tunnels advertise identical prefixes with the same AS path; TGW load-shares across them; on-prem uses `maximum-paths 2`. Use when there's no stateful device that would break on asymmetric return paths (or it's the router itself, which sees both tunnels).

**Active/standby:** make tunnel 2 unattractive in both directions:

```text
route-map VPN-T2-OUT permit 10
 match ip address prefix-list ONPREM-OUT
 set as-path prepend 65010 65010 65010      ! AWS prefers tunnel 1 (shorter AS path)
route-map VPN-T1-IN permit 10
 match ip address prefix-list AWS-IN
 set local-preference 120                   ! on-prem prefers tunnel 1
route-map VPN-T2-IN permit 10
 match ip address prefix-list AWS-IN
 set local-preference 100
!
router bgp 65010
 address-family ipv4
  neighbor 169.254.10.1 route-map VPN-T1-IN in
  neighbor 169.254.10.1 route-map VPN-OUT out
  neighbor 169.254.10.5 route-map VPN-T2-IN in
  neighbor 169.254.10.5 route-map VPN-T2-OUT out
```

**Protects against:** one AWS tunnel endpoint failing or being patched. **Doesn't protect against:** router or ISP failure.

---

## 8.2 Pattern B — Two routers, two ISPs, two VPN connections (4 tunnels, ECMP)

```
           ┌─ R1 (ISP-1, 203.0.113.10) ═ VPN-1 (2 tunnels) ═╗
 DC core ──┤      iBGP                                       ╠══ TGW (ECMP on)
           └─ R2 (ISP-2, 198.51.100.20) ═ VPN-2 (2 tunnels) ═╝
```

### 🛠️ Setup steps
1. Create **two customer gateways** (one per router public IP, same ASN 65010).
2. Create **two VPN connections** to the TGW (dynamic). TGW `vpn_ecmp_support = enable`.
3. Associate both VPN attachments with `edge`; propagate both into prod/nonprod/shared/inspection.
4. Configure each router with its two tunnels and BGP (Part 4 config).
5. **iBGP between R1 and R2** (on loopbacks, `next-hop-self`) so each router can reach AWS through the other if its own ISP dies.
6. Advertise identical on-prem prefixes with identical AS paths from both routers → TGW ECMP across 4 tunnels.
7. On-prem, run the core with ECMP to both routers (or HSRP/VRRP + local-pref if your firewalls need symmetry).
8. Verify TGW route `172.16.0.0/16` shows **4 next-hops** (ECMP), and aggregate throughput with parallel flows (`iperf3 -P 16`).

```text
! R1 — iBGP to R2 and eBGP to its two tunnels
router bgp 65010
 neighbor 172.16.255.2 remote-as 65010
 neighbor 172.16.255.2 update-source Loopback0
 address-family ipv4
  neighbor 172.16.255.2 activate
  neighbor 172.16.255.2 next-hop-self
  maximum-paths 2
  maximum-paths ibgp 2
```

```bash
aws ec2 search-transit-gateway-routes --transit-gateway-route-table-id $RT_PROD \
  --filters Name=route-search.exact-match,Values=172.16.0.0/16 \
  --query 'Routes[0].TransitGatewayAttachments[].[TransitGatewayAttachmentId,ResourceType]' -o table
```

**Protects against:** one router, one ISP, one tunnel endpoint. **Throughput:** ~4 × 1.25 Gbps aggregate (multi-flow).

---

## 8.3 Pattern C — Direct Connect primary, VPN backup

```
 DC router ── DX (transit VIF) ── DXGW ──╗
     │                                   ╠══ TGW
     └──── VPN (2 tunnels, internet) ────╝
```

**AWS → on-prem:** automatic. For the same prefix (`172.16.0.0/16`) the TGW prefers the DXGW route over VPN. **Advertise exactly the same prefixes on both** (never more specific on VPN).

**On-prem → AWS:** the trap explained in Part 7, Phase 7. Over DX you receive the allowed-prefix summary `10.16.0.0/12`; over VPN you receive individual VPC CIDRs (more specific) → VPN wins. Fix with filters and a floating summary:

```text
ip prefix-list AWS-SUMMARIES seq 10 permit 10.16.0.0/12
ip prefix-list AWS-SUMMARIES seq 20 permit 10.32.0.0/12
!
route-map DX-IN permit 10
 match ip address prefix-list AWS-SUMMARIES
 set local-preference 200
!
route-map VPN-IN permit 10
 match ip address prefix-list AWS-SUMMARIES     ! accept only summaries from VPN (if sent)…
 set local-preference 100
route-map VPN-IN deny 20                          ! …drop the more specific /20s
!
! Floating static summaries via the tunnels (AD 250) – used only when the DX BGP route disappears
ip route 10.16.0.0 255.240.0.0 Tunnel1 250
ip route 10.16.0.0 255.240.0.0 Tunnel2 250
```

> The floating statics only become active when the DX-learned `10.16.0.0/12` disappears (AD 20 for eBGP beats AD 250). Make sure the tunnel interfaces go down when IPsec is down (they do on VTI), otherwise the static would point into a dead tunnel.

**Verify:**

```text
router# show ip route 10.16.5.10
  Routing entry for 10.16.0.0/12
  Known via "bgp 65010", distance 20      <- via DX while healthy
router# (simulate DX failure: shutdown the DX sub-interface)
router# show ip route 10.16.5.10
  Routing entry for 10.16.0.0/12
  Known via "static", distance 250        <- via tunnels
```

---

## 8.4 Pattern D — Dual Direct Connect at two locations (high resiliency)

```
           ┌─ R1 ── DX location A (10G) ── tVIF-A ──╗
 DC core ──┤  iBGP                                   ╠══ DXGW (64700) ══ TGW (64600)
           └─ R2 ── DX location B (10G) ── tVIF-B ──╝
                └── VPN backup (Pattern C) ─────────────────────────────── TGW
```

### Option 1: Active/standby (deterministic, firewall-friendly)

| Direction | Primary (location A, R1) | Secondary (location B, R2) |
|---|---|---|
| AWS → on-prem | Advertise `172.16.0.0/16` with **`7224:7300`** | Advertise with **`7224:7100`** |
| On-prem → AWS | Local-pref **200** on routes from tVIF-A | Local-pref **150** on routes from tVIF-B |
| VPN (backup) | — | Local-pref 100 / floating static |

```text
! ---------- R1 (primary, DX location A) ----------
ip prefix-list ONPREM-OUT seq 10 permit 172.16.0.0/16
ip prefix-list AWS-SUMMARIES seq 10 permit 10.16.0.0/12
ip prefix-list AWS-SUMMARIES seq 20 permit 10.32.0.0/12
!
route-map DX-A-OUT permit 10
 match ip address prefix-list ONPREM-OUT
 set community 7224:7300
route-map DX-A-IN permit 10
 match ip address prefix-list AWS-SUMMARIES
 set local-preference 200
!
bfd-template single-hop DX
 interval min-tx 300 min-rx 300 multiplier 3
interface TenGigabitEthernet0/1/0.101
 bfd template DX
!
router bgp 65010
 neighbor 169.254.100.1 remote-as 64700
 neighbor 169.254.100.1 password <MD5-A>
 neighbor 169.254.100.1 fall-over bfd
 neighbor 172.16.255.2 remote-as 65010           ! iBGP to R2
 neighbor 172.16.255.2 update-source Loopback0
 address-family ipv4
  network 172.16.0.0 mask 255.255.0.0
  neighbor 169.254.100.1 activate
  neighbor 169.254.100.1 send-community
  neighbor 169.254.100.1 route-map DX-A-IN in
  neighbor 169.254.100.1 route-map DX-A-OUT out
  neighbor 172.16.255.2 activate
  neighbor 172.16.255.2 next-hop-self
  neighbor 172.16.255.2 send-community
!
ip route 172.16.0.0 255.255.0.0 Null0

! ---------- R2 (secondary, DX location B) ----------
route-map DX-B-OUT permit 10
 match ip address prefix-list ONPREM-OUT
 set community 7224:7100
route-map DX-B-IN permit 10
 match ip address prefix-list AWS-SUMMARIES
 set local-preference 150
!
router bgp 65010
 neighbor 169.254.100.5 remote-as 64700
 neighbor 169.254.100.5 password <MD5-B>
 neighbor 169.254.100.5 fall-over bfd
 neighbor 172.16.255.1 remote-as 65010
 neighbor 172.16.255.1 update-source Loopback0
 address-family ipv4
  network 172.16.0.0 mask 255.255.0.0
  neighbor 169.254.100.5 activate
  neighbor 169.254.100.5 send-community
  neighbor 169.254.100.5 route-map DX-B-IN in
  neighbor 169.254.100.5 route-map DX-B-OUT out
  neighbor 172.16.255.1 activate
  neighbor 172.16.255.1 next-hop-self
```

Because local preference is shared over iBGP, **R2 also prefers R1's DX path** while it's up, so the whole DC uses location A. If R1 or DX-A fails, BFD drops the session in ~1 s, R1's routes are withdrawn, and R2's DX-B path (local-pref 150) takes over; AWS sees only the `7224:7100` advertisement left and uses it.

> **Junos equivalent (communities and local-pref):**
> ```text
> set policy-options community AWS-HIGH members 7224:7300
> set policy-options policy-statement DX-A-OUT term 1 from route-filter 172.16.0.0/16 exact
> set policy-options policy-statement DX-A-OUT term 1 then community set AWS-HIGH accept
> set policy-options policy-statement DX-A-IN term 1 from route-filter 10.16.0.0/12 exact
> set policy-options policy-statement DX-A-IN term 1 then local-preference 200 accept
> set protocols bgp group AWS-DX-A neighbor 169.254.100.1 peer-as 64700 export DX-A-OUT import DX-A-IN
> set protocols bgp group AWS-DX-A bfd-liveness-detection minimum-interval 300 multiplier 3
> ```

### Option 2: Active/active (ECMP across both DX)
Send identical prefixes with **the same community (or none) and the same AS path** on both VIFs, and the same local-pref inbound. AWS ECMPs across both links; on-prem uses `maximum-paths 2` (or iBGP multipath). Doubles usable bandwidth **but** each link must still carry 100% alone during failure, and stateful firewalls must see both directions (place them behind both routers, or keep flows symmetric with policy).

### 🛠️ Setup & cut-over steps for Pattern D
1. Bring up tVIF-A and tVIF-B with **no prefixes advertised** from on-prem yet (outbound route-map deny all) — verify BGP + BFD up, AWS summaries received.
2. Apply inbound local-pref policy; verify on-prem best path is DX-A.
3. Advertise on-prem prefixes on DX-A with `7224:7300`, then DX-B with `7224:7100`.
4. In AWS, verify TGW `prod` table: `172.16.0.0/16` via DXGW attachment. (TGW shows one DXGW attachment; path selection across VIFs happens inside the DXGW/DX layer.)
5. Verify actual path: traceroute from EC2 to on-prem shows R1's interface; `VirtualInterfaceBpsEgress` rising on tVIF-A only.
6. Run failover tests (8.7) in both directions; record convergence times.
7. Only then withdraw the old path (e.g. VPN-only or legacy VGW).

---

## 8.5 Pattern E — Two data centres, maximum resiliency

```
 Mumbai DC (172.16/16)  R1 ── DX loc A ─┐                      ┌─ TGW Mumbai  (10.16/12)
                        R2 ── DX loc B ─┼── DXGW 64700 ────────┤
 Pune DC   (172.17/16)  R3 ── DX loc B ─┤   (allowed prefixes) └─ TGW Singapore (10.32/12)
                        R4 ── DX loc A ─┘
          DC-to-DC WAN between Mumbai and Pune
```

**Goal:** traffic to Mumbai's range should use Mumbai's DX links; traffic to Pune's range should use Pune's; each DC can be a backup for the other over the DC WAN.

| Router | Advertises 172.16.0.0/16 (Mumbai) | Advertises 172.17.0.0/16 (Pune) |
|---|---|---|
| R1 (Mumbai, loc A) | `7224:7300` | `7224:7100` (backup via DC WAN) |
| R2 (Mumbai, loc B) | `7224:7200` | `7224:7100` |
| R3 (Pune, loc B) | `7224:7100` | `7224:7300` |
| R4 (Pune, loc A) | `7224:7100` | `7224:7200` |

**Caution:** advertising the other DC's prefix makes your DC a **transit path** for it. Only do it deliberately (the DC WAN must have capacity and firewall policy for it), otherwise advertise only local prefixes and accept that a DC loses AWS access only if *all* its links fail.

**ASN choice:** using different ASNs per DC (65010/65020) keeps AS-path loop detection meaningful. If both DCs use the **same** ASN, routes from one DC learned via AWS would be rejected by the other DC as loops (`allowas-in` needed) — design this consciously.

---

## 8.6 Pattern F — SD-WAN with TGW Connect (GRE + BGP)

Use when branches connect through an SD-WAN fabric (Cisco Catalyst SD-WAN, Fortinet, Aruba, etc.) with virtual appliances in an AWS "transit VPC".

### 🛠️ Setup steps
1. Deploy SD-WAN appliances (2+, different AZs) in a transit VPC attached to the TGW (VPC attachment = the **transport**).
2. Ensure the TGW has a `transit_gateway_cidr_blocks` range (e.g. `10.255.0.0/24`) — TGW-side GRE addresses come from it.
3. Create a **Connect attachment** on top of the VPC attachment (protocol GRE).
4. Create **Connect peers** (up to 4) — one per appliance: peer address = appliance IP, TGW GRE address from the TGW CIDR, BGP inside CIDR from `169.254.x.x/29`, appliance ASN.
5. Route from the transit VPC to the TGW GRE addresses (`10.255.0.0/24 → TGW`).
6. Configure GRE tunnels + BGP on each appliance to **both** TGW BGP addresses per peer.
7. Associate/propagate the Connect attachment like any edge attachment.

```hcl
resource "aws_ec2_transit_gateway_connect" "sdwan" {
  transport_attachment_id = aws_ec2_transit_gateway_vpc_attachment.sdwan_transport.id
  transit_gateway_id      = aws_ec2_transit_gateway.hub.id
  protocol                = "gre"
  transit_gateway_default_route_table_association = false
  transit_gateway_default_route_table_propagation = false
}

resource "aws_ec2_transit_gateway_connect_peer" "sdwan_a" {
  transit_gateway_attachment_id = aws_ec2_transit_gateway_connect.sdwan.id
  peer_address                  = "10.16.60.10"          # appliance in AZ-a
  transit_gateway_address       = "10.255.0.10"
  inside_cidr_blocks            = ["169.254.200.0/29"]
  bgp_asn                       = 65100
}
```

**Benefits over IPsec VPN attachments:** higher bandwidth per peer (~5 Gbps), no IPsec overhead inside AWS, dynamic BGP with the SD-WAN fabric.

---

## 8.7 Failure scenarios and failover testing

### What should happen (Pattern D + VPN backup)

| Failure | Detection | Expected result | Typical convergence |
|---|---|---|---|
| DX location A fibre cut | BFD (~1 s) | All traffic via DX-B | Seconds |
| R1 reboots | BFD + iBGP | DX-B via R2 | Seconds |
| Both DX down | BFD | VPN (ECMP tunnels) | Seconds to ~30 s (DPD/BGP on VPN) |
| One VPN tunnel patched by AWS | DPD/BGP hold | Other tunnel | ~30 s |
| AWS DX router maintenance at loc A | AWS Health notice; BGP down | DX-B | Seconds |
| TGW route table misconfiguration | Alarms on `PacketDropCountNoRoute` | **Outage — not covered by link redundancy!** | Rollback time |

### 🛠️ Failover test runbook
1. **Announce** a test window; check both paths are healthy and capacity on the backup path is sufficient.
2. Start a continuous test from AWS → on-prem and on-prem → AWS: `mtr`, `ping -i 0.2`, and an `iperf3` stream.
3. Use the **DX BGP failover test** (brings the BGP session down from the AWS side for a set time):

```bash
aws directconnect start-bgp-failover-test --virtual-interface-id dxvif-A --test-duration-in-minutes 30
aws directconnect list-virtual-interface-test-history --virtual-interface-id dxvif-A
aws directconnect stop-bgp-failover-test --virtual-interface-id dxvif-A     # end early if needed
```

4. Observe: BGP state on R1 drops; routes switch to DX-B on both sides; `VirtualInterfaceBpsEgress` moves to tVIF-B; packet loss duration recorded.
5. Restore and check traffic **fails back** to A (and whether you want automatic failback — some teams prefer a manual, controlled failback).
6. Repeat for DX-B, then both DX (VPN path), then a router.
7. Record results (loss, duration, path) in the runbook; fix anything that surprised you.

## 🎯 Interview questions — redundancy & BGP design

**Q1. Design hybrid connectivity for a bank that needs 99.99% availability to AWS.**
Maximum resiliency DX: two DX locations, two connections per location on separate AWS devices, two (or four) customer routers, diverse carriers and physical paths, transit VIFs to a DXGW, BFD, deterministic BGP policy with communities/local-pref, MACsec or private IP VPN for encryption, plus internet VPN as a last resort. Capacity: any single failure leaves 100% capacity. Quarterly failover drills, monitoring of BGP/light levels, AWS Health integration.

**Q2. After failing over to the backup DX, some applications broke even though routing looked fine. Why?**
Asymmetric routing through stateful firewalls (one direction failed over, the other didn't), MTU differences between paths (jumbo on primary, 1500 on backup), firewall rules or NAT tied to the primary path's interfaces, or the backup link was saturated. Test both directions and keep path attributes symmetric.

**Q3. How do you force AWS to send traffic for one specific on-prem subnet over the backup link (e.g. for testing)?**
Advertise that subnet as a more specific prefix only over the backup VIF (longest prefix wins), or tag it with `7224:7300` on the backup and `7224:7100` on the primary. Remember to stay within the 100-prefix limit and remove it afterwards.

**Q4. When would you avoid ECMP across two DX links?**
When stateful devices sit behind different routers and can't share state, when links have different latency (reordering affects some apps), or when you need deterministic paths for compliance or troubleshooting. Active/standby is simpler to reason about; active/active is better for cost/bandwidth use.

**Q5. What's the risk of advertising your other data centre's prefixes over your DX?**
Your DC becomes transit for the other DC's traffic, possibly bypassing security controls, saturating the DC WAN, and creating unexpected paths. Only advertise them deliberately with low preference, filtered, and with capacity planned.

**Q6. AWS keeps sending traffic over DX-B though you tagged DX-A with `7224:7300`. Why?**
You forgot `send-community` on R1 (AWS never saw the tag), DX-B advertises a more specific prefix, the community is applied to a different prefix than you think (route-map match), or the BGP session on A is down/flapping. Check `show ip bgp neighbors 169.254.100.1 advertised-routes` and the community attached.

---

# Part 9 — Multi-region: TGW peering & Cloud WAN

## 9.1 TGW inter-region peering

### In plain words
Connect the Mumbai TGW to the Singapore TGW over the AWS backbone (encrypted). Peering uses **static routes only** — no BGP between TGWs.

### 🛠️ Setup runbook
| Step | Action | Verify |
|---|---|---|
| 1 | Create Singapore TGW (ASN 64610) with its own route tables (same Phase 1–6 pattern) | |
| 2 | From Mumbai, create a **peering attachment** to the Singapore TGW (same or different account) | State `pendingAcceptance` |
| 3 | Accept in Singapore | Both sides `available` |
| 4 | Create a dedicated `peering` route table on each TGW and **associate** the peering attachment with it (traffic arriving from the peer uses it) | |
| 5 | In `peering` tables, propagate local VPC/edge attachments that the other region may reach | |
| 6 | Add **static routes** to the remote region's summaries in local tables, per segment: Mumbai `prod` → `10.32.0.0/13 → peering`; Mumbai `nonprod` → `10.40.0.0/13 → peering` | `search-transit-gateway-routes` |
| 7 | Mirror on the Singapore side (`10.16.0.0/13`, `10.24.0.0/13` → peering) | |
| 8 | Update security groups and DXGW allowed prefixes (Singapore TGW association: `10.32.0.0/12`) | |
| 9 | Test cross-region paths and segmentation (prod-Mumbai → nonprod-Singapore must fail) | Reachability Analyzer works within a region; use flow logs/tests across regions |

```hcl
resource "aws_ec2_transit_gateway_peering_attachment" "aps1_to_apse1" {
  transit_gateway_id      = aws_ec2_transit_gateway.hub.id               # Mumbai
  peer_transit_gateway_id = var.tgw_apse1_id
  peer_region             = "ap-southeast-1"
  peer_account_id         = var.network_account_id
  tags                    = { Name = "tgw-peer-aps1-apse1" }
}

resource "aws_ec2_transit_gateway_peering_attachment_accepter" "apse1" {
  provider                      = aws.apse1
  transit_gateway_attachment_id = aws_ec2_transit_gateway_peering_attachment.aps1_to_apse1.id
  tags                          = { Name = "tgw-peer-aps1-apse1" }
}

resource "aws_ec2_transit_gateway_route" "prod_to_sg_prod" {
  destination_cidr_block         = "10.32.0.0/13"
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_peering_attachment.aps1_to_apse1.id
  transit_gateway_route_table_id = local.rt_prod
  depends_on                     = [aws_ec2_transit_gateway_peering_attachment_accepter.apse1]
}
```

### ⚠️ Gotchas
- Segmentation across regions is enforced by **which static routes each spoke table has** — the peering attachment's own table usually contains both prod and nonprod routes.
- No transitive peering: A↔B and B↔C does not give A↔C.
- Inter-region data transfer charges apply on top of TGW processing.
- Using on-prem as a transit between regions (Mumbai TGW → DX → DC → DX → Singapore TGW) is slow and fragile — avoid; peer the TGWs.

## 9.2 AWS Cloud WAN

### In plain words
A **global network managed by a policy document**. You declare segments (prod, nonprod, shared), the regions (edge locations) you operate in, and rules for which attachments join which segment (by tag). AWS builds the TGW-like routers ("core network edges") and the routing between regions for you, with BGP between them.

### When Cloud WAN vs TGW

| | Transit Gateway + peering | Cloud WAN |
|---|---|---|
| Scope | Regional hubs you peer yourself (static routes) | Global network, dynamic routing between regions |
| Config | Per-TGW route tables, associations, propagations | One JSON policy with versions and change sets |
| Segmentation across regions | Manual static routes per segment | Native segments spanning regions |
| Service insertion (inspection) | Manual routing to inspection VPCs | Policy-driven `send-via` / `send-to` |
| Best for | 1–3 regions, maximum control, mature tooling | Many regions, global WAN replacement, policy-as-code networks |

### 🧪 Practical — Minimal Cloud WAN core network policy

```json
{
  "version": "2021.12",
  "core-network-configuration": {
    "asn-ranges": ["64520-64530"],
    "edge-locations": [
      { "location": "ap-south-1" },
      { "location": "ap-southeast-1" }
    ]
  },
  "segments": [
    { "name": "prod",    "require-attachment-acceptance": true },
    { "name": "nonprod", "require-attachment-acceptance": false },
    { "name": "shared",  "require-attachment-acceptance": true }
  ],
  "segment-actions": [
    { "action": "share", "mode": "attachment-route", "segment": "shared", "share-with": ["prod", "nonprod"] }
  ],
  "attachment-policies": [
    {
      "rule-number": 100,
      "conditions": [{ "type": "tag-value", "operator": "equals", "key": "segment", "value": "prod" }],
      "action": { "association-method": "constant", "segment": "prod" }
    },
    {
      "rule-number": 200,
      "conditions": [{ "type": "tag-value", "operator": "equals", "key": "segment", "value": "nonprod" }],
      "action": { "association-method": "constant", "segment": "nonprod" }
    }
  ]
}
```

A VPC attachment tagged `segment=prod` in either region joins the `prod` segment automatically; `shared` routes are shared into both; prod and nonprod stay isolated globally.

## 🎯 Interview questions — multi-region

**Q1. Why doesn't TGW peering support BGP, and what does that mean operationally?**
Peering attachments only take static routes, so every new region range must be added as static routes in the right tables on both sides — automate it (Terraform from IPAM summaries). Cloud WAN removes this by running dynamic routing between its edges.

**Q2. Would you migrate from TGW to Cloud WAN?**
If you operate many regions, want global segmentation from one policy, and the static-route sprawl of TGW peering is hurting, yes — Cloud WAN can peer with existing TGWs for a gradual migration. For one or two regions with mature TGW automation, the benefit is smaller; weigh cost, feature parity and team familiarity.

**Q3. How do you keep cross-region traffic inspected?**
TGW: route inter-region traffic in each region through its inspection VPC (static routes to inspection, appliance mode) — careful to avoid double inspection or asymmetric paths. Cloud WAN: service insertion with `send-via` segment actions to a network function group, defined in the policy.

---

# Part 10 — Centralised egress & traffic inspection

### In plain words
Instead of every VPC having its own NAT Gateway and firewall, all internet-bound (and optionally east-west) traffic flows through **one inspection VPC** with AWS Network Firewall (or third-party firewalls via Gateway Load Balancer), then out through **one egress VPC/NAT layer**.

**Analogy:** One security checkpoint at the airport for all gates, instead of a separate checkpoint at every gate.

### Real-world example
Acme's auditors require that all outbound internet traffic is restricted to an allowlist of domains and logged. 120 VPCs route `0/0` to the TGW → inspection VPC (Network Firewall with domain allowlist + Suricata IPS) → NAT Gateways → IGW.

### Architecture (combined inspection + egress VPC, per AZ)

```
 Spoke VPC (0/0 → TGW)
        │
        ▼
 TGW  (spoke RT: 0/0 → inspection attachment)
        │
        ▼  appliance mode ON
 Inspection/Egress VPC 10.16.16.0/22
   ┌───────────────────────────────────────────────────────────────────────┐
   │ TGW subnet (AZ-a)     RT: 0/0 → firewall endpoint (AZ-a)                │
   │ Firewall subnet (AZ-a) RT: 0/0 → NAT GW (AZ-a);  10.0.0.0/8 → TGW       │
   │ Public subnet (AZ-a)   RT: 0/0 → IGW;  10.0.0.0/8 → firewall endpoint (AZ-a) │
   └───────────────────────────────────────────────────────────────────────┘
        │
        ▼
   NAT GW → IGW → Internet
```

**Return path:** Internet → IGW → NAT GW (public subnet) → `10/8 → firewall endpoint` → firewall subnet → `10/8 → TGW` → TGW `inspection` RT (all spokes propagated) → spoke.

## 🛠️ Setup runbook

| Step | Action | Verify |
|---|---|---|
| 1 | Create the inspection VPC (no IPAM conflicts) with 3 subnet tiers × 3 AZs: TGW (/28), firewall (/28), public (/27) | |
| 2 | IGW + one **NAT Gateway per AZ** in public subnets | NAT `available` |
| 3 | Create **Network Firewall** with subnets in each AZ's firewall subnet; policy with stateful domain allowlist + IPS rules, **strict order**, default action `drop_established` + `alert_established` | Endpoints per AZ `READY` |
| 4 | Route tables exactly as in the diagram (each AZ uses its **own** firewall endpoint and NAT) | |
| 5 | Attach the VPC to the TGW using the TGW subnets, **appliance mode enabled**; associate with `inspection`; propagate it nowhere (spokes reach it via static `0/0`) | |
| 6 | `inspection` RT: propagations from all spokes and edge (return path) | |
| 7 | Spoke RTs on the TGW: `0.0.0.0/0 → inspection attachment` (Part 7 Phase 6) | |
| 8 | Firewall logging (alert + flow) to S3/CloudWatch | Logs arriving |
| 9 | Test allowed and blocked domains from a spoke instance; check logs | ✅ / ❌ as expected |
| 10 | Alarms: NAT `ErrorPortAllocation`, `PacketsDropCount`, firewall `DroppedPackets`, TGW drops | |

### 🧪 Practical — Network Firewall with domain allowlist (Terraform, trimmed)

```hcl
resource "aws_networkfirewall_rule_group" "allow_domains" {
  name     = "egress-allow-domains"
  type     = "STATEFUL"
  capacity = 200
  rule_group {
    stateful_rule_options { rule_order = "STRICT_ORDER" }
    rules_source {
      rules_source_list {
        generated_rules_type = "ALLOWLIST"
        target_types         = ["TLS_SNI", "HTTP_HOST"]
        targets              = [".amazonaws.com", ".github.com", ".githubusercontent.com",
                                ".docker.io", "login.microsoftonline.com", ".ubuntu.com"]
      }
    }
  }
}

resource "aws_networkfirewall_firewall_policy" "egress" {
  name = "egress-policy"
  firewall_policy {
    stateless_default_actions          = ["aws:forward_to_sfe"]
    stateless_fragment_default_actions = ["aws:forward_to_sfe"]
    stateful_engine_options { rule_order = "STRICT_ORDER" }
    stateful_default_actions = ["aws:drop_established", "aws:alert_established"]
    stateful_rule_group_reference {
      priority     = 10
      resource_arn = aws_networkfirewall_rule_group.allow_domains.arn
    }
  }
}

resource "aws_networkfirewall_firewall" "egress" {
  name                = "nfw-egress-aps1"
  vpc_id              = aws_vpc.inspection.id
  firewall_policy_arn = aws_networkfirewall_firewall_policy.egress.arn
  dynamic "subnet_mapping" {
    for_each = aws_subnet.firewall
    content { subnet_id = subnet_mapping.value.id }
  }
}

# Find the firewall endpoint ID per AZ for route tables
locals {
  fw_endpoint_by_az = {
    for s in aws_networkfirewall_firewall.egress.firewall_status[0].sync_states :
    s.availability_zone => s.attachment[0].endpoint_id
  }
}

resource "aws_route" "tgw_subnet_to_fw" {
  for_each               = aws_route_table.tgw_subnet          # one RT per AZ
  route_table_id         = each.value.id
  destination_cidr_block = "0.0.0.0/0"
  vpc_endpoint_id        = local.fw_endpoint_by_az[each.key]
}

resource "aws_ec2_transit_gateway_vpc_attachment" "inspection" {
  transit_gateway_id     = aws_ec2_transit_gateway.hub.id
  vpc_id                 = aws_vpc.inspection.id
  subnet_ids             = [for s in aws_subnet.tgw : s.id]
  appliance_mode_support = "enable"
  transit_gateway_default_route_table_association = false
  transit_gateway_default_route_table_propagation = false
  tags = { Name = "tgwa-inspection" }
}
```

```bash
# From a spoke instance
curl -sI https://github.com | head -1          # HTTP/2 200  (allowed)
curl -sI https://example.org --max-time 5      # times out   (blocked; alert in firewall logs)
```

### Alternatives
- **Gateway Load Balancer + third-party firewalls** (Palo Alto, Fortinet, Check Point): GWLB endpoints replace the Network Firewall endpoints in the routing; GENEVE encapsulation preserves packets; appliances scale behind GWLB.
- **Distributed inspection:** firewall endpoints inside each VPC (no TGW hop for internet traffic) — better for very high-volume VPCs; more endpoints to pay for and manage.
- **Centralised ingress:** a public ALB/NLB in an ingress VPC forwarding to private targets in spokes, with inspection in between — more common: keep ingress distributed with CloudFront + WAF and only egress centralised.

### ⚠️ Gotchas
- **Appliance mode off** → intermittent failures for cross-AZ flows (stateful firewall sees half a flow).
- Cross-AZ hops: always route each AZ's subnets to the **same-AZ** firewall endpoint and NAT, or you pay cross-AZ charges and create AZ dependencies.
- Domain allowlists only work for TLS SNI/HTTP Host; clients using raw IPs or ECH/encrypted SNI bypass name-based rules — combine with IP rules or TLS inspection.
- The default `drop_established` blocks anything not explicitly allowed — including DNS to on-prem resolvers and NTP if routed this way. Allow them deliberately.
- Central NAT means **55k connections per destination per NAT IP** limit is shared by everyone — add secondary IPs.

## 🎯 Interview questions — egress & inspection

**Q1. Walk through the full path of an HTTPS request from a spoke EC2 to github.com and back.**
EC2 → subnet RT `0/0 → TGW` → TGW spoke RT `0/0 → inspection attachment` (appliance mode picks an AZ by flow hash) → TGW subnet RT `0/0 → firewall endpoint` → Network Firewall checks SNI `github.com` against allowlist → firewall subnet RT `0/0 → NAT GW` → SNAT to NAT EIP → IGW. Return: IGW → NAT → public subnet RT `10/8 → firewall endpoint` (same AZ) → firewall subnet RT `10/8 → TGW` → TGW inspection RT (spoke CIDR propagated) → spoke attachment → EC2.

**Q2. Centralised vs distributed egress — trade-offs?**
Centralised: fewer NAT GWs/firewalls, single policy and logging point, easier audits; but TGW processing cost per GB, shared NAT limits, bigger blast radius. Distributed: no TGW data processing for internet traffic, isolation per VPC; but more cost and policy sprawl (mitigate with Firewall Manager). Large enterprises often centralise by default and carve out high-volume VPCs.

**Q3. Some flows through the firewall work, others randomly time out. Why?**
Appliance mode disabled (asymmetric AZ paths), route tables sending return traffic to a different AZ's endpoint, NAT port exhaustion for popular destinations, or `drop_established` blocking unexpected protocols. Check firewall flow/alert logs and TGW flow logs for the AZ of each direction.

**Q4. How do you inspect east-west (VPC-to-VPC) traffic as well?**
Use the inspect-everything TGW model: spoke tables contain only `0/0 → inspection`; the inspection table has all propagations; the firewall policy has rules for internal flows. Watch for double-inspection with cross-region traffic and the extra TGW processing cost (each flow crosses the TGW twice).

---

# Part 11 — Hybrid DNS with Route 53 Resolver

### In plain words
VPCs use the **Route 53 Resolver** (`VPC base +2`, e.g. `10.16.32.2`, also `169.254.169.253`). On-prem uses its own DNS (AD DNS, Infoblox, BIND). **Resolver endpoints** bridge them:
- **Inbound endpoint:** IP addresses in your VPC that **on-prem DNS forwards to** in order to resolve AWS private zones.
- **Outbound endpoint + forwarding rules:** let VPCs resolve **on-prem domains** by forwarding queries to on-prem DNS servers.

### Real-world example
EC2 instances must resolve `ad.corp.acme.local` (on-prem AD), while on-prem apps must resolve `orders.aws.acme.internal` (a Route 53 private hosted zone) and S3/ECR interface endpoints.

## 🛠️ Setup runbook (centralised in the shared-services VPC)

| Step | Action | Verify |
|---|---|---|
| 1 | Security group for endpoints: allow TCP/UDP 53 from `10.0.0.0/8` and `172.16.0.0/12` | |
| 2 | Create **inbound endpoint** in shared-services VPC, 2+ IPs in different AZs (e.g. `10.16.1.10`, `10.16.2.10`) | Status `OPERATIONAL` |
| 3 | Create **outbound endpoint** in the same VPC, 2+ AZs | `OPERATIONAL` |
| 4 | Create **forwarding rule** `corp.acme.local` → on-prem DNS `172.16.10.53`, `172.17.10.53` via the outbound endpoint | |
| 5 | **Share the rule** via RAM to the organisation; each spoke account **associates** it with its VPC(s) (automate in the VPC module) | `dig ad.corp.acme.local` from a spoke works |
| 6 | Private hosted zone `aws.acme.internal` in the shared/network account; associate with spoke VPCs (cross-account: authorise + associate) — or use **Route 53 Profiles** to share PHZs, rules and DNS Firewall settings to many VPCs at once | |
| 7 | On-prem DNS: **conditional forwarders** for `aws.acme.internal` (and AWS endpoint zones you centralise, e.g. `ap-south-1.amazonaws.com` if you use centralised interface endpoints) → inbound endpoint IPs | `nslookup orders.aws.acme.internal` from on-prem |
| 8 | Optional: Route 53 Resolver **DNS Firewall** (block lists, allow lists) and query logging | Blocked domain returns NXDOMAIN/NODATA |

### 🧪 Practical (Terraform)

```hcl
resource "aws_route53_resolver_endpoint" "inbound" {
  name               = "rslvr-in-aps1"
  direction          = "INBOUND"
  security_group_ids = [aws_security_group.dns_endpoints.id]
  ip_address {
    subnet_id = var.shared_private_subnet_ids[0]
    ip        = "10.16.1.10"
  }
  ip_address {
    subnet_id = var.shared_private_subnet_ids[1]
    ip        = "10.16.2.10"
  }
}

resource "aws_route53_resolver_endpoint" "outbound" {
  name               = "rslvr-out-aps1"
  direction          = "OUTBOUND"
  security_group_ids = [aws_security_group.dns_endpoints.id]
  ip_address { subnet_id = var.shared_private_subnet_ids[0] }
  ip_address { subnet_id = var.shared_private_subnet_ids[1] }
}

resource "aws_route53_resolver_rule" "corp" {
  domain_name          = "corp.acme.local"
  name                 = "fwd-corp"
  rule_type            = "FORWARD"
  resolver_endpoint_id = aws_route53_resolver_endpoint.outbound.id
  target_ip { ip = "172.16.10.53" }
  target_ip { ip = "172.17.10.53" }
}

resource "aws_ram_resource_share" "dns" {
  name                      = "resolver-rules"
  allow_external_principals = false
}
resource "aws_ram_resource_association" "corp_rule" {
  resource_arn       = aws_route53_resolver_rule.corp.arn
  resource_share_arn = aws_ram_resource_share.dns.arn
}

# In each spoke account
resource "aws_route53_resolver_rule_association" "corp" {
  resolver_rule_id = var.corp_rule_id
  vpc_id           = aws_vpc.app.id
}
```

```bash
# Cross-account PHZ association (zone in network acct, VPC in app acct)
aws route53 create-vpc-association-authorization --hosted-zone-id Z0123 --vpc VPCRegion=ap-south-1,VPCId=vpc-0app   # network acct
aws route53 associate-vpc-with-hosted-zone --hosted-zone-id Z0123 --vpc VPCRegion=ap-south-1,VPCId=vpc-0app          # app acct

# Tests
dig +short ad.corp.acme.local                          # from EC2
dig +short orders.aws.acme.internal @10.16.1.10        # from on-prem (via inbound endpoint)
```

### ⚠️ Gotchas
- Resolver endpoint ENIs need routes + SGs allowing **both UDP and TCP 53** (large responses use TCP).
- Forwarding loops: on-prem forwards `aws.acme.internal` to the inbound endpoint, and a resolver rule forwards the same zone back to on-prem → SERVFAIL. Keep zones' ownership clear.
- Interface endpoints with "private DNS" create hidden private zones **only in their own VPC**. Centralised endpoints need your own PHZs (e.g. `ecr.api.ap-south-1.amazonaws.com`) associated with all spokes — and on-prem conditional forwarders if on-prem uses them.
- Each endpoint IP has a query-per-second limit (around 10,000 QPS per ENI) — add IPs for busy estates.

## 🎯 Interview questions — hybrid DNS

**Q1. On-prem can't resolve an AWS private hosted zone. Debug.**
Conditional forwarder on on-prem DNS points to the inbound endpoint IPs? Network path from on-prem DNS servers to those IPs (TGW/DX routing, SG allows UDP+TCP 53 from on-prem)? PHZ associated with the VPC containing the inbound endpoint? Query `dig @<inbound-ip>` directly from on-prem to isolate DNS vs network.

**Q2. How do you share DNS configuration to 300 VPCs?**
Resolver rules shared via RAM and associated by the VPC module, PHZs associated via automation or **Route 53 Profiles** (one profile with zones, rules and DNS Firewall associated to many VPCs), all from a central network account.

**Q3. Why might you centralise interface VPC endpoints, and what's the DNS impact?**
To cut cost (one set of endpoints instead of per VPC) and centrally control access. You disable private DNS on the central endpoints, create PHZs for each service name pointing to the endpoint, and associate them with every spoke. Traffic then crosses the TGW (processing cost) — compare costs at high volumes.

---

# Part 12 — PrivateLink, VPC Lattice & overlapping IPs

## 12.1 PrivateLink endpoint services

### In plain words
Expose **one service** (behind an NLB or GWLB) privately to other VPCs/accounts. Consumers create an **interface endpoint** (ENIs with private IPs in their own subnets). No routing between networks, so **overlapping CIDRs don't matter**, and only that service is reachable — not the whole VPC.

### 🛠️ Setup runbook (provider → consumer)
1. **Provider:** put the service behind an internal NLB across AZs.
2. Create a **VPC endpoint service** for the NLB; require acceptance; set **allowed principals** (consumer account/role ARNs or the org).
3. Optional: **private DNS name** (`api.payments.acme.com`) — verify domain ownership with a TXT record.
4. **Consumer:** create an interface endpoint to the service name in each AZ subnet, with a security group allowing the consumer's clients.
5. **Provider:** accept the connection request (or automate via notifications to SNS).
6. Consumer tests via the endpoint DNS name (or the private DNS name).
7. Monitor `ActiveConnections`, `BytesProcessed`, and NLB target health.

```hcl
resource "aws_vpc_endpoint_service" "payments_api" {
  acceptance_required        = true
  network_load_balancer_arns = [aws_lb.payments_internal.arn]
  allowed_principals         = ["arn:aws:iam::222233334444:root"]
  private_dns_name           = "api.payments.acme.com"
  supported_ip_address_types = ["ipv4"]
}

# Consumer account
resource "aws_vpc_endpoint" "payments_api" {
  vpc_id              = aws_vpc.consumer.id
  service_name        = var.payments_service_name     # com.amazonaws.vpce.ap-south-1.vpce-svc-0abc...
  vpc_endpoint_type   = "Interface"
  subnet_ids          = var.private_subnet_ids
  security_group_ids  = [aws_security_group.payments_client.id]
  private_dns_enabled = true
}
```

## 12.2 VPC Lattice (application networking)

A managed **service-to-service networking layer**: create a **service network**, register **services** (targets: instances, IPs, Lambda, ALB, EKS pods via the Gateway API controller), associate VPCs with the service network, and control access with **IAM auth policies**. Works across VPCs and accounts without TGW routes or peering, and tolerates overlapping CIDRs. Good for microservices spread across many accounts; not a replacement for general L3 connectivity (databases, on-prem flows, arbitrary protocols — though TCP resources are supported via resource configurations).

## 12.3 Overlapping CIDRs — your options

| Option | How | Use when |
|---|---|---|
| **Re-IP** | Change the smaller network | Small / new environments |
| **PrivateLink / Lattice** | Expose specific services | You need a few services, not full connectivity |
| **Private NAT Gateway** | Translate overlapping source IPs to a unique routable range | Many-to-one connectivity (e.g. acquired company VPC → shared services) |
| **IPv6** | Unique addresses for new connectivity | Greenfield, dual-stack apps |

### 🛠️ Private NAT gateway pattern (overlapping VPC reaching shared services)

```
 Overlapping VPC: 10.0.0.0/16 (also used elsewhere) + secondary routable 100.68.10.0/24 (unique)
   app subnet (10.0.1.0/24)   RT: 10.16.0.0/12 → private NAT GW
   NAT subnet (100.68.10.0/28) private NAT GW (no EIP)   RT: 10.16.0.0/12 → TGW
   TGW attachment uses subnets in 100.68.10.0/24; only 100.68.10.0/24 is propagated
```

1. Add a **unique, routable secondary CIDR** (from IPAM) to the overlapping VPC.
2. Create subnets for the TGW attachment and the private NAT GW in the routable range.
3. Create a **private** NAT gateway (`connectivity_type = "private"`).
4. Route destination ranges from app subnets to the private NAT; from the NAT subnet to the TGW.
5. Attach to the TGW but **don't enable propagation** for this attachment (a VPC attachment propagates *all* VPC CIDRs, including the overlapping one). Instead add a **static route** `100.68.10.0/24 → this attachment` in the TGW tables that need to return traffic to it.
6. Return traffic comes back to the NAT IP, and the NAT translates it back.

> Limitation: it's **outbound-initiated** only. For inbound access to services in the overlapping VPC, put an internal NLB in the routable range (or use PrivateLink).

## 🎯 Interview questions

**Q1. PrivateLink vs TGW for sharing a service with 200 consumer VPCs?**
PrivateLink: only the service is exposed, no routing or CIDR coordination, consumers pay for their endpoints, scales to many consumers; NLB in front. TGW: full L3 reachability, needs non-overlapping CIDRs and segmentation. For "one API to many teams/customers", PrivateLink (or Lattice). For general connectivity, TGW.

**Q2. We acquired a company whose 30 VPCs all overlap with ours. Plan the integration.**
Short term: PrivateLink for the handful of critical services and private NAT gateways (with unique secondary CIDRs) for their access to our shared services. Medium term: new workloads in IPAM-allocated ranges, Lattice for service-to-service. Long term: re-IP or migrate workloads. Separate TGW route tables to keep their ranges from leaking into ours.

**Q3. Why does PrivateLink need an NLB rather than an ALB?**
Endpoint services are built on NLB (L4, static per-AZ IPs, high scale) or GWLB. You can put an ALB *behind* the NLB (ALB-type target group) when you need L7 features.

---

# Part 13 — Network performance & data transfer cost

### Performance facts that come up in design reviews

| Topic | What to know |
|---|---|
| Instance bandwidth | Depends on instance type/size; smaller sizes have a **baseline** with burst credits ("up to 10 Gbps") |
| Single flow limit | ~5 Gbps per flow outside a cluster placement group; up to ~10 Gbps within one (higher with ENA Express on supported types) |
| ENA Express | Uses SRD to improve single-flow bandwidth and tail latency between supported instances in the same AZ |
| Jumbo frames | 9001 MTU inside a VPC; 8500 through TGW; 1500 to internet |
| Placement groups | Cluster = low latency/high throughput; spread/partition = failure isolation |
| VPN | ~1.25 Gbps per tunnel; use ECMP or DX for more |
| DX | Port speed (1/10/100/400G); hosted connections are rate-limited at the purchased speed |
| NAT GW | Scales to tens of Gbps; connection limits per destination per IP |
| Latency | Same AZ < cross-AZ (single-digit ms at most, usually ~1 ms or less) < cross-region |

```bash
# Measure, don't guess
iperf3 -s                                     # server
iperf3 -c 10.16.34.20 -P 8 -t 30              # client, 8 parallel flows
iperf3 -c 10.16.34.20 -P 1 -t 30              # single flow — compare
ethtool -S ens5 | grep -E 'bw_in_allowance_exceeded|bw_out_allowance_exceeded|pps_allowance_exceeded|conntrack_allowance_exceeded'
```

> The ENA `*_allowance_exceeded` counters show when the **instance** (not the network) is the bottleneck — a favourite senior troubleshooting point.

### Data transfer cost map (directionally; check current pricing)

| Path | Cost driver |
|---|---|
| Same AZ, private IP | Free |
| **Cross-AZ** (same region) | Charged in **each direction** |
| Through **NAT Gateway** | Per-GB processing + hourly |
| Through **Transit Gateway** | Per-GB processing (+ attachment hours) |
| **Interface VPC endpoint** | Per-GB processing + hourly per AZ |
| **Gateway endpoint** (S3, DynamoDB) | Free |
| Inter-region | Per-GB transfer (plus TGW peering processing) |
| Internet egress | Highest per-GB; lower via **CloudFront** and **DX** |
| DX | Port hours + lower data-transfer-out rates |

### Cost-reduction checklist
- S3/DynamoDB **gateway endpoints** in every VPC (removes NAT processing for the biggest traffic types).
- Keep chatty services and their databases **AZ-aligned**; enable topology-aware routing in Kubernetes.
- Use **VPC peering** for very high-volume VPC pairs instead of TGW.
- Pull container images through **ECR pull-through cache** + VPC endpoints, not NAT.
- Serve internet users via **CloudFront**, and move bulk on-prem transfers to **DX**.
- Find top talkers with flow logs (Part 14) before optimising.

## 🎯 Interview questions

**Q1. An EC2 instance can't exceed 5 Gbps to another instance even though both are "25 Gbps" types. Why?**
Single-flow limit outside a cluster placement group. Use multiple flows, a cluster placement group, or ENA Express (if supported). Also check `bw_*_allowance_exceeded` counters and whether the instance size actually has 25 Gbps sustained (not "up to").

**Q2. Your NAT Gateway bill is larger than your EC2 bill. How do you find and fix it?**
Flow logs (with `pkt-dstaddr`, `flow-direction`, `traffic-path`) → Athena → top destinations through the NAT. Usually S3 (add gateway endpoint), ECR/CloudWatch/STS (interface endpoints or pull-through cache), or a chatty external API. Fix the top 3 and the bill drops dramatically.

**Q3. Why is cross-AZ traffic a hidden cost in Kubernetes?**
Services spread pods across AZs, and kube-proxy load-balances randomly, so most calls cross AZs (charged each way). Use topology-aware routing / traffic distribution preferences, AZ-local replicas for chatty paths, and watch it in Cost Explorer (`DataTransfer-Regional-Bytes`).

---

# Part 14 — Monitoring, troubleshooting & operational runbooks

## 14.1 The toolkit

| Tool | Answers the question |
|---|---|
| **VPC Reachability Analyzer** | "Is there a configured path from A to B, and if not, which hop blocks it?" (static analysis of routes, SGs, NACLs, TGW, firewalls) |
| **Network Access Analyzer** | "Does *any* path exist that violates my policy?" (e.g. nonprod → prod, internet → database) |
| **VPC Flow Logs** | "What traffic actually flowed, accepted or rejected?" |
| **TGW Flow Logs** | Flows through the TGW per attachment and AZ |
| **Network Firewall logs** | Alerts and flows through the firewall |
| **Traffic Mirroring** | Full packet capture copied to an analysis appliance (Zeek, Suricata, Wireshark) |
| **Network Manager** | Global topology, TGW route analyzer, events (route changes, VPN/DX state) |
| **CloudWatch metrics** | DX, VPN, TGW, NAT, NLB, Network Firewall health and throughput |
| **AWS Health** | Planned DX maintenance, VPN tunnel endpoint replacements |
| **On-box tools** | `mtr`, `traceroute -T`, `tcpdump`, `ss`, `curl -v`, `dig`, `ethtool -S` |
| **Router CLI** | BGP state, received/advertised routes, BFD, IPsec SAs |

## 14.2 Flow logs you can actually troubleshoot with

```hcl
resource "aws_flow_log" "vpc" {
  vpc_id                   = aws_vpc.app.id
  log_destination_type     = "s3"
  log_destination          = var.flowlog_bucket_arn
  traffic_type             = "ALL"
  max_aggregation_interval = 60
  log_format = "$${version} $${account-id} $${vpc-id} $${subnet-id} $${instance-id} $${interface-id} $${srcaddr} $${dstaddr} $${srcport} $${dstport} $${protocol} $${packets} $${bytes} $${start} $${end} $${action} $${log-status} $${pkt-srcaddr} $${pkt-dstaddr} $${flow-direction} $${traffic-path} $${az-id} $${tcp-flags}"
  destination_options {
    file_format                = "parquet"
    per_hour_partition         = true
    hive_compatible_partitions = true
  }
}
```

**Athena: top destinations leaving through NAT in the last day**

```sql
SELECT pkt_dstaddr, SUM(bytes)/1024/1024/1024 AS gb
FROM vpc_flow_logs
WHERE action = 'ACCEPT'
  AND flow_direction = 'egress'
  AND traffic_path = 8          -- 8 = through an internet gateway (via NAT here)
  AND day = '2026/12/19'
GROUP BY pkt_dstaddr
ORDER BY gb DESC
LIMIT 20;
```

**Athena: who is being rejected on the database port**

```sql
SELECT srcaddr, dstaddr, COUNT(*) AS hits
FROM vpc_flow_logs
WHERE action = 'REJECT' AND dstport = 5432
GROUP BY srcaddr, dstaddr ORDER BY hits DESC LIMIT 20;
```

> Flow logs don't capture traffic to the Amazon DNS server, the instance metadata service, Amazon Time Sync, DHCP, or the Windows license activation server.

## 14.3 Alarms every hybrid network should have

| Metric / event | Namespace | Alarm when |
|---|---|---|
| `ConnectionState` | AWS/DX | = 0 (down) |
| `VirtualInterfaceBpsEgress/Ingress` | AWS/DX | > 70% of port speed for 15 min (backup must carry it all) |
| `ConnectionLightLevelRx` | AWS/DX | Outside optic spec (early warning of fibre issues) |
| `ConnectionErrorCount` | AWS/DX | > 0 sustained |
| BGP status of each VIF | `describe-virtual-interfaces` via scheduled Lambda / Network Manager events | `down` |
| `TunnelState` | AWS/VPN | < 1 per tunnel |
| `PacketDropCountBlackhole`, `PacketDropCountNoRoute` | AWS/TransitGateway | Spike above baseline |
| `ErrorPortAllocation` | AWS/NATGateway | > 0 |
| `DroppedPackets` | AWS/NetworkFirewall | Spike above baseline |
| Route 53 Resolver endpoint query volume / health | AWS/Route53Resolver | Near ENI QPS limits |
| AWS Health: `AWS_DIRECTCONNECT_MAINTENANCE_SCHEDULED`, VPN tunnel endpoint updates | EventBridge | Any → ticket + on-call notice |

## 14.4 Troubleshooting decision tree: "A can't reach B"

```
1. DNS: does A resolve B to the expected IP?            dig / nslookup
        └─ no → Part 11 (resolver rules, PHZ association, conditional forwarders)
2. Run Reachability Analyzer A → B (port/protocol)       (AWS-side paths)
        └─ path not found → explanation names the blocking SG/NACL/route/TGW table
3. Path found but still failing → check runtime:
   a. Flow logs at A's ENI: is traffic leaving? REJECT?
   b. TGW flow logs: did it enter/leave the TGW, which attachment/AZ?
   c. Hybrid: are on-prem routes present? (BGP received/advertised, TGW route table)
   d. Firewall logs (Network Firewall / on-prem firewall): dropped? asymmetric?
4. Works for small packets, fails for big → MTU/PMTUD (Part 1.4)
5. Works sometimes → asymmetric routing, appliance mode, ECMP + stateful firewall,
   NAT port exhaustion, flapping BGP/tunnel, one bad AZ/endpoint
6. Works but slow → instance limits (ethtool allowances), single-flow limits,
   VPN tunnel saturation, DX utilisation, cross-region path
```

### Hybrid-specific checklist (on-prem ↔ AWS)

| Layer | AWS side | On-prem side |
|---|---|---|
| Physical / tunnel | DX `ConnectionState`, light levels; VPN `TunnelState`, tunnel logs | Interface status, optics, IKE/IPsec SAs |
| BGP | VIF `bgpStatus`, VPN `AcceptedRouteCount` | `show ip bgp summary`, received/advertised routes |
| Routes in AWS | TGW route tables (`search-transit-gateway-routes`), DXGW allowed prefixes | — |
| Routes on-prem | — | `show ip route 10.16.x.x` → which path, which AD |
| Filters | SGs, NACLs, Network Firewall | Firewalls, ACLs, prefix-lists |
| Return path | TGW table associated with the *edge* attachment knows the VPC? | On-prem knows the AWS summary via the same link? |

## 14.5 Operational runbooks

### Runbook: DX connection down (unplanned)
1. Confirm scope: which connection/VIF (`describe-connections`, `describe-virtual-interfaces`), AWS Health events, light levels (zero light = physical).
2. Verify traffic has failed over (other DX or VPN): utilisation on the backup, application health.
3. If backup is near capacity: apply traffic shaping/QoS, defer bulk transfers (replication, backups).
4. Physical layer: open tickets with the colo/carrier (cross-connect, optics) and AWS Support (include connection ID, timestamps, light levels).
5. When restored: confirm BGP up, BFD up, routes and communities as expected, then decide on automatic or controlled failback.
6. Post-incident: timeline, detection time, failover time, capacity headroom, action items.

### Runbook: planned BGP policy change (e.g. swap primary/secondary DX)
1. Write the intended state for **both directions** (communities out, local-pref in) and expected path per prefix.
2. Peer review; schedule a window; confirm backup path capacity.
3. Take a baseline: `show ip bgp` best paths, TGW routes, VIF utilisation, traceroutes both ways.
4. Change one direction at a time (on-prem → AWS local-pref first, then AWS → on-prem communities). Use soft reset (`clear ip bgp <neighbor> soft out`) — never a hard reset in production.
5. Verify after each step; roll back immediately if paths differ from plan.
6. Update documentation and the failover test record.

### Runbook: AWS VPN tunnel endpoint maintenance
1. AWS sends a Health notification before replacing a tunnel endpoint.
2. Verify **both tunnels are UP** and BGP established on both; if only one is up, fix the other *before* the window.
3. During maintenance, watch `TunnelState`; traffic should move to the other tunnel within DPD/BGP time.
4. After maintenance, confirm the replaced tunnel re-establishes (check that your device didn't hit IKE rekey/DPD issues).

### Runbook: onboarding a new on-prem prefix (e.g. new DC subnet 172.16.200.0/24)
1. Covered by an existing summary (`172.16.0.0/16`)? Then nothing to advertise — just firewall rules.
2. If not: add to outbound prefix-lists on **all** BGP sessions with the **same** communities/prepends as the existing primary/secondary policy; check you stay under the 100-prefix limit.
3. Verify the TGW tables learn it from the DXGW (and VPN as backup).
4. Update SGs/NACLs/Network Firewall rules in AWS; test from both ends.

## 🎯 Interview questions — operations

**Q1. Reachability Analyzer says the path exists, but the connection fails. What's next?**
Reachability Analyzer checks configuration, not runtime. Check that the target is listening (`ss -lntp`), OS firewall (iptables/Windows Firewall), application-level allowlists, on-prem side (not analysed beyond the AWS edge), MTU, TLS/SNI issues, and flow logs for actual REJECTs or missing return traffic.

**Q2. How do you detect a BGP route leak (wrong prefixes advertised from on-prem)?**
TGW route table monitoring (Network Manager route change events, or a scheduled job diffing `search-transit-gateway-routes` against an approved list), `AcceptedRouteCount` jumps on VPN, DX session resets from max-prefix, and on-prem outbound prefix-lists as prevention.

**Q3. What would you put on a network operations dashboard for a hybrid estate?**
Per-link utilisation vs capacity (DX VIFs, VPN tunnels), BGP/tunnel state, TGW drops per attachment, NAT errors, firewall drops/alerts, DNS endpoint query volume, top talkers, and recent route changes — with SLO-style indicators (availability of on-prem ↔ AWS synthetic checks every minute in both directions).

---

# Part 15 — Scenario-based design questions

Answer with: **requirements → constraints (bandwidth, latency, compliance, budget) → design → failure modes → operations → cost → evolution.**

**S1. Connect 3 data centres and 120 branches to AWS in two regions with segmentation and inspection.**
DCs: dual DX (high/maximum resiliency) with transit VIFs to one DXGW associated to TGWs in both regions; VPN backup. Branches: SD-WAN into a transit VPC via TGW Connect (or Cloud WAN with SD-WAN integration). TGW route tables per segment, inspection VPC with appliance mode per region, TGW peering (or Cloud WAN) between regions with static/dynamic routing per segment. Hybrid DNS via resolver endpoints. IPAM for all ranges. Monitoring and failover drills.

**S2. A trading app needs < 2 ms from on-prem to AWS and must never traverse the internet.**
DX at the closest DX location with private VIF/transit VIF, maximum resiliency, no VPN fallback over the internet (or a policy-approved one only for degraded mode), jumbo frames, workloads in the nearest AZ, avoid TGW hops if latency budget is very tight (private VIF via DXGW to VGW on that VPC, or VPC sharing), cluster placement groups, measure continuously.

**S3. Your company is moving from 200 VPC peerings + per-VPC VPNs to a TGW. Plan the migration without downtime.**
Build TGW with segmented route tables (Part 7), connect DX/VPN to TGW first with on-prem advertisements controlled, attach VPCs with no route changes, then VPC by VPC remove more specific peering routes and old VGW VPN advertisements, validate with Reachability tests and synthetic checks, delete old links. Rollback = re-add routes.

**S4. Design egress for an organisation that must log and restrict all internet access, at 20 Gbps aggregate.**
Central inspection + egress VPC per region, Network Firewall (scales automatically per endpoint) or GWLB with third-party firewalls, NAT GW per AZ with multiple IPs, appliance mode, domain allowlists + IPS, logs to S3 with Athena/SIEM. Carve out high-volume, low-risk flows (S3 via gateway endpoints, ECR via endpoints). Capacity test with load generators.

**S5. DX went down and the VPN backup couldn't carry the load. What would you change?**
Capacity planning (backup must carry 100%, or define degraded-mode QoS/traffic priorities), add a second DX at another location instead of relying on VPN, ECMP across more VPN tunnels/connections or large-bandwidth tunnels as interim, application-level throttling for bulk jobs, and regular failover drills under realistic load.

**S6. An acquired company has overlapping IP ranges and must access 5 internal services within two weeks.**
PrivateLink endpoint services for the five services (NLB in front), shared with the acquired company's accounts; their apps use interface endpoints. If they need access to many shared services, add private NAT gateways in their VPCs with unique secondary CIDRs. Long term: IPAM-managed re-IP.

**S7. Security asks you to prove that the PCI environment can't be reached from anything except two jump hosts and the payment gateway.**
Separate account and TGW segment for PCI, explicit propagations only from approved attachments, blackhole routes, SGs restricting to specific sources, Network Firewall rules, **Network Access Analyzer** scopes as continuous proof, Reachability tests in CI, flow logs to SIEM, change control on TGW route tables via SCPs.

**S8. You must add a new AWS region in 4 weeks, fully connected to on-prem and existing regions.**
IPAM region pool (`/12`), TGW with standard route tables via the same Terraform modules, TGW peering (static routes per segment) or join the Cloud WAN, add the new TGW association to the existing DXGW with allowed prefixes for the new summary, update on-prem prefix-lists to accept it, deploy inspection/egress and resolver endpoints from templates, run the validation suite.

---

# Appendix A — Numbers & quotas worth remembering

> Quotas change often and many are adjustable. Always say "by default" or "around" in interviews and check Service Quotas before designing to a limit.

| Area | Number |
|---|---|
| Subnet reserved IPs | 5 per subnet |
| VPC CIDR size | /16 to /28 |
| VPN tunnel bandwidth | ~1.25 Gbps per standard tunnel |
| VPN BGP timers (AWS) | Keepalive 10 s, hold 30 s |
| VPN DPD timeout | 30 s default |
| VPN MTU / MSS | 1446 max MTU; AWS sample configs clamp MSS to 1379 |
| Routes from CGW per VPN connection | 100 (VGW), 1,000 (TGW) |
| DX dedicated speeds | 1, 10, 100, 400 Gbps |
| DX hosted speeds | 50 Mbps – 25 Gbps |
| Routes from on-prem per BGP session (private/transit VIF) | 100 (exceeding drops the session) |
| DX BFD (AWS side) | 300 ms interval, multiplier 3 |
| DX MTU | Private VIF 1500/9001; transit VIF 1500/8500 |
| TGW MTU | 8500 (VPC, DX, peering, Connect); 1500 for VPN |
| TGW Connect | Up to 4 peers per Connect attachment, ~5 Gbps per peer |
| TGW route tables | 20 per TGW (default) |
| TGW peering | Static routes only |
| NAT Gateway | 55,000 simultaneous connections per unique destination per NAT IP; idle timeout 350 s |
| Route 53 Resolver endpoint | Around 10,000 queries/second per endpoint IP |
| Private ASN ranges | 64512–65534, 4200000000–4294967294 |
| BGP port | TCP 179 |
| IPsec | UDP 500 (IKE), UDP 4500 (NAT-T), IP protocol 50 (ESP) |
| GRE | IP protocol 47 |
| GENEVE (GWLB) | UDP 6081 |

---

# Appendix B — AWS BGP communities & route preference cheat sheet

### Communities you send to AWS

| Community | VIF type | Effect |
|---|---|---|
| `7224:7100` | Private / transit | Low preference for AWS → on-prem traffic |
| `7224:7200` | Private / transit | Medium preference |
| `7224:7300` | Private / transit | High preference |
| `7224:9100` | Public | Propagate your prefix to the local region only |
| `7224:9200` | Public | Propagate to all regions on the continent |
| `7224:9300` | Public | Propagate globally |
| `no-export` | Public | Keep your prefix within AWS (not advertised further) |

### Communities AWS sends you (public VIF)

| Community | Meaning |
|---|---|
| `7224:8100` | Prefix from the same region as the DX location |
| `7224:8200` | Prefix from the same continent |
| (none) | Global |

### How AWS picks a path

| Where | Order |
|---|---|
| **VPC route table** | Longest prefix → static over propagated → (propagated) DX BGP → VPN static → VPN BGP (AS path, then MED) |
| **TGW route table** | Longest prefix → static over propagated → (propagated) VPC → DX gateway → Connect → VPN; equal VPN routes ECMP if enabled |
| **DX, AWS → on-prem across VIFs** | Longest prefix → local-pref community (`7224:7x00`) → AS path length → ECMP if equal |

### How *you* pick a path (on-prem router)

| Goal | Tool |
|---|---|
| Prefer one link for traffic **to AWS** | Local preference inbound (higher wins) |
| Prefer one link for traffic **from AWS** | Communities (DX) / AS-path prepend (VPN, DX tiebreaker) outbound |
| Use links equally | Same attributes both sides + `maximum-paths` |
| Make VPN backup-only | Accept only summaries over VPN + lower local-pref + floating static |

---

# Appendix C — Command cheat sheet (AWS CLI, Cisco, Junos, FRR, Linux)

### AWS CLI

```bash
# Transit Gateway
aws ec2 describe-transit-gateways
aws ec2 describe-transit-gateway-attachments --filters Name=transit-gateway-id,Values=$TGW
aws ec2 get-transit-gateway-route-table-associations --transit-gateway-route-table-id $RT
aws ec2 get-transit-gateway-route-table-propagations --transit-gateway-route-table-id $RT
aws ec2 search-transit-gateway-routes --transit-gateway-route-table-id $RT --filters Name=state,Values=active,blackhole
aws ec2 export-transit-gateway-routes --transit-gateway-route-table-id $RT --s3-bucket my-bucket   # audit snapshot

# VPN
aws ec2 describe-vpn-connections --query 'VpnConnections[].[VpnConnectionId,State,VgwTelemetry[].Status]'
aws ec2 modify-vpn-tunnel-options ...          # change ciphers/DPD per tunnel (one at a time!)
aws ec2 replace-vpn-tunnel --vpn-connection-id vpn-0abc --vpn-tunnel-outside-ip-address 52.66.10.11

# Direct Connect
aws directconnect describe-connections
aws directconnect describe-virtual-interfaces
aws directconnect describe-direct-connect-gateway-associations --direct-connect-gateway-id $DXGW
aws directconnect start-bgp-failover-test --virtual-interface-id dxvif-A --test-duration-in-minutes 30

# Reachability
aws ec2 create-network-insights-path --source eni-a --destination eni-b --protocol tcp --destination-port 443
aws ec2 start-network-insights-analysis --network-insights-path-id nip-0abc
```

### Cisco IOS-XE

```text
show crypto ikev2 sa
show crypto ipsec sa peer 52.66.10.11
show interface Tunnel1
show ip bgp summary
show ip bgp neighbors 169.254.100.1 advertised-routes
show ip bgp neighbors 169.254.100.1 received-routes
show ip bgp 10.16.0.0/12
show bfd neighbors details
show ip route 10.16.5.10
clear ip bgp 169.254.100.1 soft out          ! re-send policy without dropping the session
```

### Junos

```text
show bgp summary
show route receive-protocol bgp 169.254.100.1
show route advertising-protocol bgp 169.254.100.1 extensive     # shows communities
show route 10.16.0.0/12 detail
show bfd session
show security ike security-associations
show security ipsec security-associations
```

### FRR (vtysh)

```text
show bgp summary
show bgp ipv4 unicast 10.16.0.0/12
show bgp neighbors 169.254.10.1 advertised-routes
show bgp neighbors 169.254.10.1 received-routes
show ip route bgp
clear bgp 169.254.10.1 soft
```

### Linux

```bash
ip route get 10.16.5.10                       # which route/interface the kernel will use
mtr -rwc 50 10.16.5.10                        # loss/latency per hop
traceroute -T -p 443 10.16.5.10               # TCP traceroute through firewalls
tracepath 10.16.5.10                          # path MTU
sudo tcpdump -ni ens5 host 10.16.5.10 and port 443
ss -tnp state established '( dport = :443 )'
dig +trace example.com ; dig @10.16.1.10 orders.aws.acme.internal
sudo swanctl --list-sas
```

---

# Appendix D — Hybrid network go-live checklist

**Design**
- [ ] IPAM plan with region summaries; no overlaps with on-prem, partners, other clouds
- [ ] ASN plan documented (TGW ≠ DXGW; DC ASNs)
- [ ] TGW route table matrix approved (segments, propagations, blackholes)
- [ ] Redundancy model chosen and documented per direction (active/standby or active/active)
- [ ] Capacity: each surviving path carries 100% of peak

**Build**
- [ ] Defaults disabled on TGW; auto-accept off; RAM shared to OUs only
- [ ] Dedicated /28 TGW subnets in every AZ of every attached VPC
- [ ] Appliance mode on inspection attachments
- [ ] DXGW allowed prefixes cover every AWS summary
- [ ] Prefix-lists in **and** out on every BGP session; max-prefix protections
- [ ] `send-community` enabled where communities are used
- [ ] BFD on DX; both VPN tunnels configured with matching ciphers/lifetimes
- [ ] MSS clamping on VPN; MTU consistent on DX sub-interfaces
- [ ] Hybrid DNS rules shared and associated; on-prem conditional forwarders in place

**Validate**
- [ ] Reachability matrix (allowed and denied paths) automated and passing
- [ ] MTU tests (large ping, file transfer) both directions on every path
- [ ] Failover tests: each DX, each router, all DX → VPN, each VPN tunnel — with measured loss
- [ ] Failback behaviour verified
- [ ] Throughput tests with realistic parallel flows

**Operate**
- [ ] Alarms (Part 14.3) routed to on-call
- [ ] Flow logs (VPC, TGW, firewall) to the log archive; Athena tables ready
- [ ] AWS Health notifications for DX/VPN maintenance wired to tickets
- [ ] Runbooks published: DX down, BGP change, VPN maintenance, new prefix, new VPC
- [ ] Network changes only via IaC pipelines; SCPs restrict manual TGW/route changes
- [ ] Quarterly failover drill scheduled

---

# Appendix E — Glossary

| Term | Meaning |
|---|---|
| **AD (administrative distance)** | Router's trust in a route source (connected 0, static 1, eBGP 20, iBGP 200); lower wins between protocols |
| **Appliance mode** | TGW option keeping both directions of a flow in one AZ for stateful appliances |
| **ASN** | Autonomous System Number identifying a BGP network |
| **Association (TGW)** | The route table used for traffic arriving from an attachment |
| **BFD** | Bidirectional Forwarding Detection; fast link-failure detection |
| **Blackhole route** | A route that drops matching traffic |
| **CGW** | Customer gateway: AWS's record of your VPN device |
| **Community** | BGP tag used for routing policy |
| **DPD** | Dead peer detection for IPsec |
| **DXGW** | Direct Connect gateway: global object linking VIFs to VGWs/TGWs |
| **ECMP** | Equal-cost multi-path load sharing |
| **GWLB** | Gateway Load Balancer for third-party appliances (GENEVE) |
| **IPAM** | IP address management (Amazon VPC IPAM) |
| **LAG** | Link aggregation group (bundled DX ports at one location) |
| **LOA-CFA** | Letter of authorisation for the DX cross-connect |
| **Local preference** | BGP attribute controlling outbound path choice within your AS (higher wins) |
| **MACsec** | Layer-2 encryption on DX |
| **MED** | Multi-exit discriminator; hint to a neighbour AS (lower wins) |
| **MSS clamping** | Rewriting TCP MSS to avoid fragmentation in tunnels |
| **PMTUD** | Path MTU discovery via ICMP "fragmentation needed" |
| **Prepending** | Adding your ASN multiple times to make a path less preferred |
| **Propagation (TGW)** | Installing an attachment's routes into a route table |
| **RAM** | Resource Access Manager, for sharing TGWs, subnets, resolver rules, IPAM pools |
| **SiteLink** | DX feature for site-to-site traffic over the AWS backbone |
| **Transit VIF** | DX virtual interface to a DXGW that is associated with TGWs |
| **VGW** | Virtual private gateway: VPN/DX endpoint for a single VPC |
| **VTI** | Virtual tunnel interface (route-based IPsec) |

---

*End of guide. Build the lab in Part 4, then walk through Parts 7 and 8 out loud — that's the core of most senior networking interviews.*

