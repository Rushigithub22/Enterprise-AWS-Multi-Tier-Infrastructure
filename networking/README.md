# AWS Networking – VPC, Subnets and Routing

## 1. Overview

This document explains the networking architecture used in the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment project.

A custom Amazon Virtual Private Cloud (VPC) provides an isolated network environment for the application's infrastructure.

The VPC uses four subnets distributed across two Availability Zones:

- Two public subnets.
- Two private subnets.

An Internet Gateway provides internet connectivity to public resources, while a NAT Gateway allows private resources to initiate outbound internet connections without requiring public IP addresses.

## 2. VPC Configuration

| Setting | Value |
|---|---|
| VPC Name | enterprise-project-vpc |
| IPv4 CIDR | 10.20.0.0/16 |
| AWS Region | ap-south-1 |
| Availability Zones | ap-south-1a, ap-south-1b |
| Tenancy | Default |

The VPC CIDR block provides the private IPv4 address range used by the project resources.

## 3. Subnet Architecture

The VPC is divided into four subnets.

| Subnet Name | Type | Availability Zone | CIDR |
|---|---|---|---|
| enterprise-public-a | Public | ap-south-1a | 10.20.1.0/24 |
| enterprise-public-b | Public | ap-south-1b | 10.20.2.0/24 |
| enterprise-private-a | Private | ap-south-1a | 10.20.11.0/24 |
| enterprise-private-b | Private | ap-south-1b | 10.20.12.0/24 |

### Public Subnets

Public subnets are used for resources that require direct routing through the Internet Gateway.

Project resources include:
- Application Load Balancer.
- Bastion Host.
- NAT Gateway.

Auto-assign public IPv4 addresses is enabled for the public subnets.

### Private Subnets

Private subnets are used for internal application and database resources.

Project resources include:
- Application EC2 instances managed by Auto Scaling.
- Private database infrastructure.
- EFS mount targets.

Auto-assign public IPv4 addresses is disabled for the private subnets.

## 4. Network Architecture Diagram

```mermaid
flowchart TB
    Internet((Internet))

    subgraph AWS["AWS Cloud – ap-south-1"]
        subgraph VPC["enterprise-project-vpc – 10.20.0.0/16"]

            IGW[Internet Gateway]

            subgraph AZA["Availability Zone – ap-south-1a"]
                subgraph PublicA["Public Subnet A – 10.20.1.0/24"]
                    ALB[Internet-facing Application Load Balancer]
                    Bastion[Bastion Host]
                    NAT[NAT Gateway with Elastic IP]
                end

                subgraph PrivateA["Private Subnet A – 10.20.11.0/24"]
                    AppA[Application EC2 – AZ A]
                end
            end

            subgraph AZB["Availability Zone – ap-south-1b"]
                subgraph PublicB["Public Subnet B – 10.20.2.0/24"]
                    PublicResource[Public subnet capacity]
                end

                subgraph PrivateB["Private Subnet B – 10.20.12.0/24"]
                    AppB[Application EC2 – AZ B]
                end
            end

            PublicRT[Public Route Table]
            PrivateRT[Private Route Table]

            PublicRT -->|Associated with| PublicA
            PublicRT -->|Associated with| PublicB
            PrivateRT -->|Associated with| PrivateA
            PrivateRT -->|Associated with| PrivateB

            PublicRT -->|0.0.0.0/0| IGW
            PrivateRT -->|0.0.0.0/0| NAT

            IGW --> ALB
            IGW --> Bastion
            NAT --> IGW

            AppA -. Outbound internet .-> NAT
            AppB -. Outbound internet .-> NAT
            ALB --> AppA
            ALB --> AppB
            Bastion -. SSH administration .-> AppA
            Bastion -. SSH administration .-> AppB
        end
    end

    Internet --> IGW
```

## 5. Internet Gateway

An Internet Gateway (IGW) enables communication between the VPC and the internet.

Configuration:

| Setting | Value |
|---|---|
| Name | enterprise-project-igw |
| Attached VPC | enterprise-project-vpc |
| Purpose | Internet connectivity for public subnet resources |

The Internet Gateway is attached to the custom VPC.

The public route table contains a default route pointing to this Internet Gateway.

## 6. Public Route Table

The public route table controls routing for both public subnets.

| Destination | Target |
|---|---|
| 10.20.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway |

The local route enables communication between resources inside the VPC.

The default route sends internet-bound traffic through the Internet Gateway.

Both public subnets are associated with the public route table.

## 7. NAT Gateway

The NAT Gateway allows resources in private subnets to initiate outbound internet connections.

Configuration:

| Setting | Value |
|---|---|
| Name | enterprise-project-nat |
| Type | Public |
| Subnet | enterprise-public-a |
| Elastic IP | Allocated |
| Purpose | Outbound internet access for private resources |

The NAT Gateway is deployed in Public Subnet A.

Private EC2 instances can use it to access external package repositories and other internet services without having public IPv4 addresses.

A NAT Gateway does not allow unsolicited internet connections to be initiated directly to private instances.

## 8. Private Route Table

The private route table controls routing for the two private subnets.

| Destination | Target |
|---|---|
| 10.20.0.0/16 | local |
| 0.0.0.0/0 | NAT Gateway |

Both private subnets are associated with this route table.

Traffic destined for resources within the VPC uses the local route. Other IPv4 traffic uses the NAT Gateway.

## 9. Network Traffic Flow

### Incoming application traffic

1. A user sends an HTTP request from the internet.
2. The request reaches the Internet Gateway.
3. The internet-facing Application Load Balancer receives the request.
4. The Load Balancer forwards it to a healthy application EC2 instance in a private subnet.

### Administrative SSH access

1. An administrator connects to the Bastion Host using SSH.
2. The Bastion Host is accessed through its public IP address.
3. The administrator uses the Bastion Host to connect to an application EC2 instance through its private IP address.
4. The application Security Group allows SSH from the Bastion Security Group.

### Outbound internet traffic

1. A private EC2 instance initiates an outbound connection.
2. Its subnet route table sends the traffic to the NAT Gateway.
3. The NAT Gateway forwards the traffic through the Internet Gateway.
4. The response returns through the NAT Gateway to the private instance.

## 10. Network Security Considerations

- Application EC2 instances are placed in private subnets.
- Private application instances do not require public IP addresses.
- SSH access to the Bastion Host is restricted to the administrator's IP address.
- Application SSH access is restricted to the Bastion Security Group.
- Application HTTP access is permitted from the ALB Security Group.
- Database access is restricted through its own Security Group.
- NAT Gateway provides outbound connectivity without exposing private instances to direct inbound internet connections.

Security Groups and Network ACLs serve different purposes. Security Groups are stateful, while Network ACLs are stateless.

## 11. Networking Validation Checklist

The following checks should be completed when validating the network:

- [ ] Custom VPC exists with the expected CIDR block.
- [ ] Four subnets exist in the intended Availability Zones.
- [ ] Public subnet auto-assign public IPv4 setting is enabled.
- [ ] Private subnet auto-assign public IPv4 setting is disabled.
- [ ] Internet Gateway is attached to the VPC.
- [ ] Public route table has a default route to the Internet Gateway.
- [ ] Both public subnets are associated with the public route table.
- [ ] NAT Gateway is available and has an Elastic IP.
- [ ] Private route table has a default route to the NAT Gateway.
- [ ] Both private subnets are associated with the private route table.
- [ ] Application EC2 instances have no public IPv4 addresses.
- [ ] Private instances can reach required external services through the NAT Gateway.

## 12. Important Design Consideration

This project uses one NAT Gateway in Public Subnet A for both private subnets.

This provides outbound internet access, but it introduces an Availability Zone dependency and potential cross-AZ data transfer costs for resources in the other Availability Zone.

For a more resilient production design, separate NAT Gateways can be deployed in each Availability Zone, with each private subnet routing through its local NAT Gateway. This is a possible improvement rather than the configuration documented for this project.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**AWS Region:** ap-south-1  
**VPC:** enterprise-project-vpc  
**Documentation Status:** In Progress