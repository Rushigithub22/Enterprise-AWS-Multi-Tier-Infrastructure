# Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment

## 1. Project Overview

This project demonstrates the design and implementation of an enterprise-grade, highly available, secure, and scalable cloud infrastructure using Amazon Web Services (AWS).

The infrastructure is designed to host a multi-tier web application across multiple Availability Zones, following AWS cloud architecture and networking best practices.

The project covers networking, compute, load balancing, auto scaling, database management, storage, monitoring, logging, and troubleshooting.

## 2. Project Objectives

- Design a custom AWS Virtual Private Cloud (VPC).
- Deploy infrastructure across two Availability Zones.
- Configure public and private subnets.
- Implement secure network connectivity.
- Deploy EC2 instances in private subnets.
- Configure an Application Load Balancer.
- Implement an Auto Scaling Group.
- Deploy a private Amazon RDS MySQL database.
- Configure EBS and EFS storage.
- Store application files and backups in Amazon S3.
- Implement monitoring using Amazon CloudWatch.
- Enable activity logging using AWS CloudTrail.
- Perform infrastructure testing and troubleshooting.

## 3. AWS Services Used

| Category | AWS Services |
|---|---|
| Networking | VPC, Subnets, Internet Gateway, NAT Gateway, Route Tables |
| Compute | Amazon EC2 |
| Security | Security Groups |
| Load Balancing | Application Load Balancer |
| Scaling | Auto Scaling Group |
| Database | Amazon RDS MySQL |
| Block Storage | Amazon EBS |
| Shared Storage | Amazon EFS |
| Object Storage | Amazon S3 |
| Monitoring | Amazon CloudWatch |
| Logging | AWS CloudTrail |

## 4. Architecture Overview

The infrastructure uses a multi-tier architecture deployed across two Availability Zones.

- Public subnets host internet-facing infrastructure.
- Private subnets host application servers.
- An Application Load Balancer distributes incoming traffic.
- An Auto Scaling Group manages application instances.
- Amazon RDS provides private database services.
- EBS and EFS provide storage.
- Amazon S3 stores application files and backups.
- CloudWatch and CloudTrail provide monitoring and auditing.

## 5. Network Configuration

| Resource | Configuration |
|---|---|
| VPC | 10.20.0.0/16 |
| Public Subnet A | 10.20.1.0/24 |
| Public Subnet B | 10.20.2.0/24 |
| Private Subnet A | 10.20.11.0/24 |
| Private Subnet B | 10.20.12.0/24 |
| AWS Region | ap-south-1 |
| Availability Zones | ap-south-1a, ap-south-1b |

## 6. Security Implementation

- Bastion Host for controlled SSH access.
- Private application EC2 instances.
- Security Groups controlling inbound and outbound traffic.
- Private RDS database connectivity.
- S3 Block Public Access.
- Encryption for supported storage services.

## 7. High Availability and Scalability

The application infrastructure uses two Availability Zones.

The Application Load Balancer distributes traffic across healthy application instances.

The Auto Scaling Group maintains the desired application instance capacity and supports scaling based on demand.

## 8. Monitoring and Auditing

Amazon CloudWatch monitors infrastructure metrics and provides alarm notifications.

AWS CloudTrail records account activity and API events for auditing.

## 9. Project Implementation

The implementation is organized into the following stages:

1. VPC and Networking Configuration
2. Security Group Configuration
3. Bastion Host Deployment
4. Application EC2 Configuration
5. Application Load Balancer Deployment
6. Auto Scaling Configuration
7. RDS MySQL Deployment
8. EBS and EFS Configuration
9. S3 Storage Configuration
10. CloudWatch Monitoring
11. CloudTrail Logging
12. Testing and Troubleshooting

## 10. Troubleshooting Scenarios

The project includes investigation of the following scenarios:

- EC2 instance is not reachable.
- ALB target is unhealthy.
- Private EC2 cannot access the internet.
- Application cannot connect to RDS.
- Auto Scaling is not launching instances.
- EFS is not mounting on EC2.

## 11. Project Status

**Implementation:** Completed initial infrastructure deployment.

**Documentation:** In progress.

**Testing and Validation:** In progress.

## 12. Author

**Rushikesh Suryawanshi**

Cloud Computing | AWS | DevOps Learning Projects
