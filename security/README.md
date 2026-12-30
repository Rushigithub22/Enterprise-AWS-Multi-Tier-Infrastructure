# AWS Security – Security Groups and Access Control

## 1. Overview

This document explains the security architecture implemented in the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment project.

The infrastructure uses Amazon VPC Security Groups to control network traffic between the Internet, Application Load Balancer, Bastion Host, application EC2 instances, RDS database, and Amazon EFS.

The primary security objective is to expose only the required application entry point while keeping application and database resources inside private subnets.

## 2. Security Architecture

The project uses the following security layers:

- Network isolation through public and private subnets.
- Restricted SSH access through a Bastion Host.
- Application traffic permitted through the Application Load Balancer.
- Database access restricted to the application Security Group.
- EFS access restricted to application instances.
- Encrypted storage for supported resources.

## 3. Security Architecture Diagram

```mermaid
flowchart TB
    Internet((Internet))

    subgraph Public["Public Network"]
        ALB[Application Load Balancer]
        Bastion[Bastion Host]
    end

    subgraph Private["Private Network"]
        AppA[Application EC2 – AZ A]
        AppB[Application EC2 – AZ B]
        RDS[(RDS MySQL)]
        EFS[(Amazon EFS)]
    end

    Internet -->|HTTP 80| ALB
    Internet -->|SSH 22 from administrator IP| Bastion

    ALB -->|HTTP 80| AppA
    ALB -->|HTTP 80| AppB

    Bastion -.->|SSH 22| AppA
    Bastion -.->|SSH 22| AppB

    AppA -->|MySQL 3306| RDS
    AppB -->|MySQL 3306| RDS

    AppA -->|NFS 2049| EFS
    AppB -->|NFS 2049| EFS
```

## 4. Security Groups

Security Groups act as virtual firewalls for AWS resources.

They control inbound and outbound traffic based on configured rules.

The project uses separate Security Groups for different infrastructure layers.

## 5. Bastion Security Group

**Name:** `enterprise-bastion-sg`

Purpose: Control administrative SSH access to the Bastion Host.

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 22 | Administrator's My IP |

SSH access is restricted to the administrator's public IP address instead of allowing connections from all IPv4 addresses.

The Bastion Host is the controlled entry point for administrative access to private application instances.

## 6. Application Security Group

**Name:** `enterprise-app-sg`

Purpose: Protect application EC2 instances running in private subnets.

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 22 | Bastion Security Group |
| Inbound | TCP | 80 | ALB Security Group |

Application instances do not require public SSH access.

HTTP traffic is accepted from the Application Load Balancer Security Group.

SSH traffic is accepted only from the Bastion Security Group.

## 7. Application Load Balancer Security Group

**Name:** `enterprise-alb-sg`

Purpose: Control incoming HTTP requests to the Application Load Balancer.

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 80 | 0.0.0.0/0 |

The Load Balancer is the public entry point for application users.

The application instances remain private and accept HTTP traffic from the Load Balancer Security Group.

## 8. RDS Security Group

**Name:** `enterprise-rds-sg`

Purpose: Restrict database connectivity.

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 3306 | Application Security Group |

The MySQL database does not need to accept connections from the public internet.

Only resources associated with the permitted application Security Group can establish the allowed database connection.

## 9. EFS Security Group

Purpose: Control network access to Amazon EFS.

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 2049 | Application Security Group |

EFS uses NFS on TCP port 2049.

Application EC2 instances require this access to mount and use the shared file system.

## 10. Bastion Host Access Flow

The Bastion Host is deployed in a public subnet.

Administrative access follows this sequence:

1. The administrator connects to the Bastion Host using SSH.
2. The Bastion Security Group permits SSH from the administrator's IP address.
3. The administrator connects from the Bastion Host to an application instance using its private IP address.
4. The Application Security Group permits SSH from the Bastion Security Group.

This avoids exposing application EC2 instances directly to the internet.

## 11. Database Security

The RDS MySQL database is deployed without public accessibility.

Database connectivity follows this path:

1. An application instance initiates a database connection.
2. The connection uses the RDS endpoint.
3. MySQL traffic uses TCP port 3306.
4. The RDS Security Group permits traffic from the Application Security Group.

Database credentials should not be stored in publicly accessible source code or GitHub repositories.

For production environments, use AWS Secrets Manager or another appropriate secrets-management solution.

## 12. Storage Security

The project applies additional security controls to storage resources:

### Amazon EBS
- Encrypted EBS volume.
- Attached to an application EC2 instance.

### Amazon EFS
- Encrypted file system.
- NFS access restricted through its Security Group.

### Amazon S3
- Block Public Access enabled.
- ACLs disabled.
- Versioning enabled.
- Server-side encryption using SSE-S3.

### Amazon RDS
- Storage encryption enabled.
- Public accessibility disabled.
- Database traffic restricted through the RDS Security Group.

## 13. Security Group Design Principles

The project follows these principles:

- Apply least-privilege network access.
- Avoid unrestricted SSH access.
- Use Security Group references for communication between infrastructure layers.
- Keep application and database resources private.
- Expose only required application ports.
- Avoid public access to databases and internal storage.
- Review inbound and outbound rules regularly.

Security Groups are stateful. Return traffic for an allowed connection is automatically permitted.

Network ACLs are stateless and operate at the subnet level.

## 14. Security Validation Checklist

- [ ] Bastion Security Group allows SSH only from the administrator's IP.
- [ ] Application Security Group allows SSH only from the Bastion Security Group.
- [ ] Application Security Group allows HTTP from the ALB Security Group.
- [ ] ALB Security Group allows the intended public HTTP access.
- [ ] RDS Security Group allows MySQL only from the Application Security Group.
- [ ] EFS Security Group allows NFS only from the Application Security Group.
- [ ] Application EC2 instances do not have public IPv4 addresses.
- [ ] RDS is not publicly accessible.
- [ ] S3 Block Public Access is enabled.
- [ ] Storage encryption settings have been checked.
- [ ] No passwords, private keys, or database credentials are committed to GitHub.

## 15. Further Production Security Improvements

The following are possible improvements and should not be considered implemented unless separately configured and validated:

- Use AWS Systems Manager Session Manager to reduce dependence on SSH access.
- Store application secrets in AWS Secrets Manager.
- Use IAM roles for EC2 instead of long-term access keys.
- Enable AWS Config for resource configuration tracking.
- Consider AWS WAF for web application protection.
- Review Security Group rules and CloudTrail events regularly.
- Consider HTTPS with an ACM certificate for encrypted browser traffic.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**AWS Region:** ap-south-1  
**Documentation Status:** In Progress