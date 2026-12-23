# Networking and Access Design: Two-Tier App (AWS)

A two-tier notes app: a web/app tier and a database tier, designed for AWS.

## 1. Network layout

VPC: `10.0.0.0/16`, region `ap-south-1`, 2 Availability Zones.

| Subnet | CIDR | Tier | Internet access |
|---|---|---|---|
| public-a | 10.0.1.0/24 | Load balancer, NAT | Yes (via Internet Gateway) |
| public-b | 10.0.2.0/24 | Load balancer, NAT | Yes (via Internet Gateway) |
| private-app-a | 10.0.11.0/24 | App servers | Outbound only (via NAT) |
| private-app-b | 10.0.12.0/24 | App servers | Outbound only (via NAT) |
| private-db-a | 10.0.21.0/24 | Database | None |
| private-db-b | 10.0.22.0/24 | Database | None |

## 2. Security groups

| Group | Allows inbound | From |
|---|---|---|
| alb-sg | 443 | Internet |
| app-sg | 8080 | alb-sg only |
| db-sg | 3306 | app-sg only |

## 3. Least-privilege access policy
(coming next)

## 4. Secrets handling
(coming next)

## 5. Decisions I made
(coming next)
