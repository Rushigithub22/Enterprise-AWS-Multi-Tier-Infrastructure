# AWS Architecture – Enterprise Multi-Tier Application

## 1. Overview

This document describes the architecture of the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment project.

The infrastructure is deployed in the AWS Mumbai Region (`ap-south-1`). It uses a custom Virtual Private Cloud (VPC) with public and private subnets distributed across two Availability Zones.

The architecture is designed to host a web application with controlled network access, load balancing, automatic scaling, managed database storage, shared file storage, object storage, monitoring, and auditing.

## 2. Architecture Diagram

```mermaid
flowchart TB
    Internet((Internet))
    IGW[Internet Gateway]
    User[Application Users]

    subgraph AWS["AWS Cloud – ap-south-1"]
        subgraph VPC["enterprise-project-vpc – 10.20.0.0/16"]

            subgraph AZA["Availability Zone – ap-south-1a"]
                subgraph PUBA["Public Subnet A – 10.20.1.0/24"]
                    ALB_A[Application Load Balancer]
                    Bastion[Bastion Host]
                    NAT[NAT Gateway]
                end

                subgraph PRIA["Private Subnet A – 10.20.11.0/24"]
                    AppA[Application EC2 – AZ A]
                    EBS[EBS Volume]
                end
            end

            subgraph AZB["Availability Zone – ap-south-1b"]
                subgraph PUBB["Public Subnet B – 10.20.2.0/24"]
                    ALB_B[Application Load Balancer]
                end

                subgraph PRIB["Private Subnet B – 10.20.12.0/24"]
                    AppB[Application EC2 – AZ B]
                end
            end

            ALB_A --> AppA
            ALB_B --> AppB
            Bastion -. SSH administration .-> AppA
            Bastion -. SSH administration .-> AppB
            AppA --- EBS

            EFS[(Amazon EFS – Shared Storage)]
            AppA --- EFS
            AppB --- EFS

            RDS[(Amazon RDS – MySQL)]
            AppA --> RDS
            AppB --> RDS
        end

        S3[(Amazon S3 – Application Files and Backups)]
        TrailS3[(S3 – CloudTrail Logs)]
        CW[Amazon CloudWatch]
        SNS[Amazon SNS – Email Notifications]
        Trail[ AWS CloudTrail ]

        AppA -. Application files and backups .-> S3
        AppB -. Application files and backups .-> S3
        CW --> SNS
        Trail --> TrailS3
    end

    User --> Internet
    Internet --> IGW
    IGW --> ALB_A
    IGW --> ALB_B
    IGW --> Bastion
    AppA -. Outbound internet via NAT .-> NAT
    AppB -. Outbound internet via NAT .-> NAT
    NAT --> IGW
```

## 3. AWS Region and VPC Configuration

| Configuration | Value |
|---|---|
| AWS Region | Asia Pacific (Mumbai) |
| Region code | ap-south-1 |
| VPC Name | enterprise-project-vpc |
| VPC CIDR | 10.20.0.0/16 |
| Availability Zones | ap-south-1a and ap-south-1b |

## 4. Subnet Configuration

The VPC contains two public subnets and two private subnets.

| Subnet | Availability Zone | CIDR |
|---|---|---|
| enterprise-public-a | ap-south-1a | 10.20.1.0/24 |
| enterprise-public-b | ap-south-1b | 10.20.2.0/24 |
| enterprise-private-a | ap-south-1a | 10.20.11.0/24 |
| enterprise-private-b | ap-south-1b | 10.20.12.0/24 |

### Public Subnets

Public subnets host resources that require a route to the Internet Gateway, including the Application Load Balancer, Bastion Host, and NAT Gateway.

### Private Subnets

Private subnets host application EC2 instances and the database infrastructure. Application instances do not require public IP addresses for normal operation.

## 5. Internet and Network Routing

### Internet Gateway

The Internet Gateway provides internet connectivity to resources in the public subnets through the public route table.

### NAT Gateway

The NAT Gateway is deployed in Public Subnet A. The private route table uses the NAT Gateway as its default route for outbound internet access.

This allows private application instances to access external services without assigning them public IP addresses.

### Route Tables

**Public route table**
- Associated with both public subnets.
- Contains the default route `0.0.0.0/0` pointing to the Internet Gateway.

**Private route table**
- Associated with both private subnets.
- Contains the default route `0.0.0.0/0` pointing to the NAT Gateway.

## 6. Security Architecture

Security Groups control traffic to the infrastructure resources.

| Security Group | Traffic | Source |
|---|---|---|
| enterprise-bastion-sg | SSH – 22 | My IP |
| enterprise-app-sg | SSH – 22 | Bastion Security Group |
| enterprise-app-sg | HTTP – 80 | ALB Security Group |
| enterprise-alb-sg | HTTP – 80 | Internet – 0.0.0.0/0 |
| enterprise-rds-sg | MySQL – 3306 | Application Security Group |
| EFS Security Group | NFS – 2049 | Application Security Group |

The application EC2 instances are placed in private subnets and are not directly exposed to public internet traffic.

The database security group permits MySQL traffic from the application security group rather than from all internet addresses.

## 7. Bastion Host

The Bastion Host is deployed in a public subnet.

It provides an administrative entry point for connecting to application EC2 instances in private subnets using SSH.

The Bastion Host security group restricts SSH access to the administrator's IP address.

## 8. Application Layer – EC2 and Auto Scaling

Application EC2 instances run in private subnets across two Availability Zones.

The Auto Scaling Group manages the application instances using a Launch Template.

The configured Auto Scaling Group settings are:

| Setting | Value |
|---|---|
| Minimum capacity | 2 |
| Desired capacity | 2 |
| Maximum capacity | 4 |
| Availability Zones | ap-south-1a and ap-south-1b |
| Health check | Elastic Load Balancing |
| Scaling policy | Target tracking – Average CPU utilization |
| CPU target | 50% |

The Application Load Balancer distributes incoming HTTP requests to healthy application instances.

## 9. Load Balancing

The Application Load Balancer is internet-facing and deployed across both public subnets.

It forwards HTTP traffic on port 80 to the application target group.

The target group uses HTTP health checks to verify the availability of application instances.

Only healthy registered targets receive application traffic.

## 10. Database Layer – Amazon RDS

Amazon RDS for MySQL provides managed relational database services.

The database is configured with:
- Private database subnets.
- No public accessibility.
- MySQL database engine.
- Encrypted storage.
- Application Security Group as the permitted database traffic source.
- Database name: `enterprise_db`.

The application instances connect to the database using the RDS endpoint and MySQL port 3306.

## 11. Storage Architecture

### Amazon EBS

An encrypted EBS volume is attached to an application EC2 instance for block-level storage.

### Amazon EFS

Amazon EFS provides shared file storage for application instances.

The EFS file system has mount targets in the private subnets. Application instances access it using NFS on port 2049.

### Amazon S3

An S3 bucket stores application files and backup-related objects.

The application bucket has Block Public Access enabled, versioning enabled, and server-side encryption using SSE-S3.

A separate S3 bucket is used for CloudTrail log storage.

## 12. Monitoring and Auditing

### Amazon CloudWatch

CloudWatch monitors EC2 CPU utilization through an alarm configured to detect high CPU usage.

The alarm threshold is greater than 80% Average CPU utilization over a five-minute period.

### Amazon SNS

The SNS topic `enterprise-project-alerts` is used for email notifications from the monitoring alarm.

### AWS CloudTrail

CloudTrail records account activity and management events.

The configured trail uses multi-region logging and log file validation, with logs delivered to an S3 bucket.

## 13. Main Traffic Flow

1. Users send HTTP requests through the internet.
2. The Internet Gateway provides connectivity to the public-facing Application Load Balancer.
3. The Load Balancer forwards requests to healthy application EC2 instances in private subnets.
4. Application instances communicate with the private RDS MySQL database.
5. Application instances use EFS for shared file storage and EBS for attached block storage.
6. Private instances use the NAT Gateway for outbound internet connectivity.
7. S3 stores application files and backup-related objects.
8. CloudWatch monitors EC2 metrics and sends configured notifications through SNS.
9. CloudTrail records AWS account activity and stores logs in S3.

## 14. Project Design Goals

- Separate public-facing and private infrastructure.
- Distribute application resources across two Availability Zones.
- Restrict administrative access through a Bastion Host.
- Control application and database traffic through Security Groups.
- Distribute requests using an Application Load Balancer.
- Support application capacity changes through Auto Scaling.
- Use managed database and storage services.
- Monitor infrastructure health and record account activity.

## 15. Related Documentation

- [Networking](../networking/README.md)
- [Security](../security/README.md)
- [Compute](../compute/README.md)
- [Load Balancing](../load-balancing/README.md)
- [Auto Scaling](../autoscaling/README.md)
- [Database](../database/README.md)
- [Storage](../storage/README.md)
- [Monitoring](../monitoring/README.md)
- [Testing](../testing/README.md)
- [Troubleshooting](../troubleshooting/README.md)

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**AWS Region:** ap-south-1  
**Documentation Status:** In Progress