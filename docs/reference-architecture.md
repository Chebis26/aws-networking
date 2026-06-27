# AWS Networking Reference Architecture

## Enterprise Networking Blueprint

### Guiding Principles

1. **Segment by function** — Public, Private, Data tiers with explicit routing
2. **Defence in depth** — Security Groups + NACLs + Network Firewall + WAF
3. **No public IPs on workloads** — All traffic through load balancers or PrivateLink
4. **Private connectivity to AWS services** — VPC Endpoints eliminate NAT Gateway data charges
5. **Centralised inspection** — All east-west and egress traffic inspected via Network Firewall
6. **DNS as a control plane** — Route 53 Resolver rules control which DNS resolvers are used

### Traffic Flow Patterns

#### Inbound (Internet → App)
```
Internet → Route 53 (latency/failover) → CloudFront (CDN/WAF)
→ ALB (TLS termination) → ECS/EKS (private subnet) → RDS (data subnet)
```

#### Outbound (App → Internet)
```
App (private subnet) → NAT Gateway (public subnet) → Internet Gateway → Internet
Alternative: VPC Endpoint (for AWS services — no NAT required)
```

#### East-West (VPC → VPC)
```
VPC A (private subnet) → TGW attachment → Network Firewall (inspection VPC)
→ TGW → VPC B (private subnet)
```

#### On-Premises → AWS
```
On-prem router → Direct Connect (primary) / VPN (backup)
→ Direct Connect Gateway → Transit Gateway → Target VPC
```

### Security Group Strategy

```
Layer 1: ALB Security Group
  Inbound:  0.0.0.0/0 → 443 (HTTPS)
  Outbound: App-SG → 8080

Layer 2: App Security Group
  Inbound:  ALB-SG → 8080
  Outbound: DB-SG → 5432, VPC endpoints → 443

Layer 3: DB Security Group
  Inbound:  App-SG → 5432
  Outbound: (none)
```

### NACL Strategy

```
Subnet-level (stateless — must allow return traffic explicitly):

Public Subnet NACL:
  Inbound:  Allow 443 from 0.0.0.0/0
            Allow 80 from 0.0.0.0/0
            Allow 1024-65535 from 0.0.0.0/0 (ephemeral ports)
  Outbound: Allow all

Private Subnet NACL:
  Inbound:  Allow from VPC CIDR
            Deny all else
  Outbound: Allow to VPC CIDR, Allow ephemeral ports to internet

Data Subnet NACL:
  Inbound:  Allow 5432/3306 from private subnet CIDR only
  Outbound: Allow ephemeral ports to private subnet CIDR
```

### VPC Endpoint Strategy

Always use VPC endpoints to avoid NAT costs and improve security:

| Service | Endpoint Type | Monthly Savings vs NAT |
|---------|--------------|----------------------|
| S3 | Gateway (free) | $45/TB |
| DynamoDB | Gateway (free) | $45/TB |
| ECR API | Interface ($7.20/AZ) | Breaks even at ~160GB/month |
| SSM | Interface ($7.20/AZ) | Always worth it (security) |
| Secrets Manager | Interface ($7.20/AZ) | Security — always worth it |

### Route 53 Architecture

```
Public Hosted Zone: mycompany.com
  api.mycompany.com → ALB (latency-based, multi-region)
  app.mycompany.com → CloudFront distribution

Private Hosted Zone: internal.mycompany.com (associated with all VPCs)
  db.internal.mycompany.com → RDS endpoint (private)
  cache.internal.mycompany.com → ElastiCache endpoint

Route 53 Resolver Rules:
  corp.mycompany.com → On-premises DNS (10.10.1.53)
  Inbound endpoint: 10.200.1.10 (on-prem can resolve AWS resources)
```
