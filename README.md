# AWS Networking — Deep Dive

[![AWS](https://img.shields.io/badge/AWS-Networking-FF9900?logo=amazon-aws)](https://aws.amazon.com/)
[![Terraform](https://img.shields.io/badge/Terraform-1.7+-623CE4?logo=terraform)](https://www.terraform.io/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Comprehensive AWS networking reference covering VPC architecture, routing, security, DNS, and connectivity. Includes production Terraform, architecture diagrams, and operational runbooks for every major AWS networking service.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                         AWS NETWORKING STACK                          │
│                                                                       │
│  EDGE LAYER                                                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │  CloudFront  │  │  Route 53    │  │  Global      │               │
│  │  (CDN/WAF)   │  │  (DNS + HC)  │  │  Accelerator │               │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘               │
│         └─────────────────┼─────────────────┘                        │
│                           ▼                                           │
│  CONNECTIVITY LAYER                                                   │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                   Transit Gateway                             │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │    │
│  │  │ Prod VPC │  │ Dev VPC  │  │Shared SVC│  │Direct Conn │  │    │
│  │  └──────────┘  └──────────┘  └──────────┘  └────────────┘  │    │
│  └──────────────────────────────────────────────────────────────┘    │
│                                                                       │
│  VPC LAYER (per VPC)                                                  │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │  Public Subnet  │  Private Subnet  │  Data Subnet            │    │
│  │  IGW / NAT GW   │  App workloads   │  RDS / ElastiCache      │    │
│  │  ALB / NLB      │  ECS / EKS       │  No internet route      │    │
│  └──────────────────────────────────────────────────────────────┘    │
│                                                                       │
│  SECURITY LAYER                                                       │
│  Security Groups (stateful) → NACLs (stateless) → Network Firewall   │
│                                                                       │
│  PRIVATE CONNECTIVITY                                                 │
│  VPC Endpoints (Gateway/Interface) → PrivateLink → Lattice            │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Topics Covered

| Topic | Description | Files |
|-------|-------------|-------|
| VPC Fundamentals | CIDR, subnets, routing tables, IGW, NAT | `terraform/vpc/` |
| Security Groups | Stateful rules, layered SG patterns | `terraform/security-groups/` |
| NACLs | Stateless subnet-level controls | `terraform/nacls/` |
| Route Tables | Custom routes, propagation, blackhole | `terraform/routing/` |
| VPC Peering | Direct VPC-to-VPC connectivity | `terraform/peering/` |
| Transit Gateway | Hub-and-spoke, route tables | `terraform/tgw/` |
| VPC Endpoints | Gateway (S3/DDB) + Interface endpoints | `terraform/endpoints/` |
| PrivateLink | Expose services privately across VPCs | `terraform/privatelink/` |
| VPC Lattice | Zero-trust service-to-service networking | `terraform/lattice/` |
| Network Firewall | Stateful L7 inspection | `terraform/network-firewall/` |
| DNS (Route 53) | Hosted zones, resolver, private DNS | `terraform/dns/` |
| Flow Logs | VPC traffic capture and analysis | `terraform/flow-logs/` |
| Direct Connect | Dedicated connectivity to on-premises | `docs/direct-connect.md` |
| Site-to-Site VPN | IPSec VPN to on-premises | `terraform/vpn/` |

---

## Key Concepts

### VPC CIDR Design

```
Recommended RFC1918 allocation strategy:
  10.0.0.0/8      → Large enterprise (1000s of VPCs)
  172.16.0.0/12   → Medium enterprise
  192.168.0.0/16  → Small/dev use

Per-VPC sizing:
  /16 (65,536 IPs) → Production VPCs (room to grow)
  /20 (4,096 IPs)  → Dev/test VPCs
  /24 (256 IPs)    → Isolated single-service VPCs

Per-subnet (within a /16):
  /24 per AZ per tier → 253 usable IPs per subnet
  Reserve /24s for future use (don't allocate sequentially)
```

### Routing Decision Order

```
1. Local route (VPC CIDR) — always wins
2. Most specific route wins (longest prefix match)
3. Static routes > propagated routes (same prefix length)
4. Direct Connect > VPN (same prefix, BGP AS path)
```

### Security Group vs NACL

| Feature | Security Group | NACL |
|---------|---------------|------|
| Scope | ENI (instance) | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow + Deny |
| Evaluation | All rules | In order (lowest number first) |
| Use case | Application firewall | Subnet boundary deny rules |

---

## Quick Start

```bash
# Deploy a complete 3-tier VPC
cd terraform/
terraform init
terraform apply -var="environment=prod" -var="cidr=10.1.0.0/16"
```

## Terraform Module Usage

```hcl
module "vpc" {
  source = "./terraform/vpc"

  name               = "production"
  cidr_block         = "10.1.0.0/16"
  availability_zones = ["us-east-1a", "us-east-1b", "us-east-1c"]
  enable_nat_gateway = true
  enable_flow_logs   = true
  enable_dns_firewall = true

  tags = {
    Environment = "production"
    ManagedBy   = "Terraform"
  }
}
```

## Reference Architecture

See [docs/reference-architecture.md](docs/reference-architecture.md) for the full enterprise networking blueprint.

## License

MIT License
