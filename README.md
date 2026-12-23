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

Principle: every identity gets only the permissions it needs, on only the resources it needs.

| Identity | Allowed | Not allowed |
|---|---|---|
| App server role | Read the one DB secret; write its own logs | Any other secret, S3, IAM changes |
| Database | Accept connections from app-sg only | Any internet access |
| Developers | Deploy via a separate role (no standing admin) | Using the app role |

The app role policy is in [`policies/app-role-policy.json`](policies/app-role-policy.json). It has no `*` actions and no `*` resources. Each statement names the exact action and the exact resource ARN.

## 4. Secrets handling

- The DB password is stored in AWS Secrets Manager (`myapp/db`), never in code, config files or this repo.
- The app server gets an IAM role. At startup it calls `GetSecretValue` to fetch the password. No access keys are stored on the server.
- `.env` files are listed in `.gitignore`.
- The secret can be rotated in Secrets Manager without changing or redeploying the code.

## 5. Decisions I made

- **2 AZs:** if one zone fails, the app keeps running.
- **App servers in private subnets:** only the load balancer is exposed to the internet.
- **NAT gateway:** app servers can download updates but nobody can reach them directly.
- **Database has no internet route:** only app-sg can talk to it.
- **Secrets Manager over environment variables:** easier rotation and access is audited.
- **Dummy account ID (`111122223333`):** the policy is a template; replace it with a real account ID before use.



## 6. Architecture diagram

```mermaid
flowchart TB
  U[Internet users] -->|HTTPS 443| ALB
  subgraph VPC["VPC 10.0.0.0/16"]
    subgraph PUB["Public subnets"]
      ALB[Load balancer - alb-sg]
      NAT[NAT gateway]
    end
    subgraph APP["Private app subnets"]
      EC2[App servers - app-sg]
    end
    subgraph DB["Private DB subnets"]
      RDS[(Database - db-sg)]
    end
  end
  ALB -->|8080| EC2
  EC2 -->|3306| RDS
  EC2 -->|outbound only| NAT
  EC2 -.->|GetSecretValue via IAM role| SM[Secrets Manager]
```

## 7. How to read this repo

This is a design-only submission, so there is nothing to run.

1. Read sections 1 and 2 for the network and security groups.
2. Read section 3 and open `policies/app-role-policy.json` for the access policy.
3. Read section 4 for how secrets are kept out of the app.
4. Section 5 explains the decisions I made.
