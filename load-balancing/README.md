# AWS Load Balancing – Application Load Balancer

## 1. Overview

This document explains the load-balancing architecture used in the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment project.

An Application Load Balancer (ALB) distributes incoming HTTP requests across multiple application EC2 instances.

The ALB is internet-facing and deployed across two public subnets in separate Availability Zones. The application instances are hosted in private subnets.

This design separates public application entry traffic from the internal application infrastructure.

## 2. Load Balancing Architecture

```mermaid
flowchart TB
    User[Application Users]
    Internet((Internet))
    IGW[Internet Gateway]

    subgraph AWS["AWS Cloud – ap-south-1"]
        subgraph VPC["enterprise-project-vpc"]
            subgraph PublicA["Public Subnet A – ap-south-1a"]
                ALB_A[ALB Node – AZ A]
            end

            subgraph PublicB["Public Subnet B – ap-south-1b"]
                ALB_B[ALB Node – AZ B]
            end

            subgraph PrivateA["Private Subnet A"]
                AppA[Application EC2 – AZ A]
            end

            subgraph PrivateB["Private Subnet B"]
                AppB[Application EC2 – AZ B]
            end

            TG[Application Target Group]
            ALB[Application Load Balancer]

            ALB_A --> ALB
            ALB_B --> ALB
            ALB --> TG
            TG --> AppA
            TG --> AppB
        end
    end

    User --> Internet
    Internet --> IGW
    IGW --> ALB
```

## 3. Application Load Balancer

The Application Load Balancer operates at the application layer (Layer 7) and supports HTTP and HTTPS traffic.

### ALB Configuration

| Setting | Value |
|---|---|
| Name | enterprise-project-alb |
| Load balancer type | Application Load Balancer |
| Scheme | Internet-facing |
| IP address type | IPv4 |
| VPC | enterprise-project-vpc |
| Availability Zones | ap-south-1a and ap-south-1b |
| Listener protocol | HTTP |
| Listener port | 80 |
| Security Group | enterprise-alb-sg |
| Target Group | enterprise-app-tg |

The ALB provides a single public entry point for application users.

## 4. ALB Subnet Configuration

The ALB is associated with both public subnets.

| Subnet | Availability Zone | CIDR |
|---|---|---|
| enterprise-public-a | ap-south-1a | 10.20.1.0/24 |
| enterprise-public-b | ap-south-1b | 10.20.2.0/24 |

Using multiple Availability Zones helps maintain access to the load-balancing service during an Availability Zone disruption, subject to AWS service availability and the health of the remaining targets.

## 5. Target Group

A target group defines the destinations that receive traffic forwarded by the ALB.

**Target Group Name:** `enterprise-app-tg`

### Target Group Configuration

| Setting | Value |
|---|---|
| Name | enterprise-app-tg |
| Target type | Instances |
| Protocol | HTTP |
| Port | 80 |
| VPC | enterprise-project-vpc |
| Health check protocol | HTTP |
| Health check path | / |

The target group contains application EC2 instances managed by the Auto Scaling Group.

The Auto Scaling Group automatically registers newly launched instances and deregisters instances that are removed.

## 6. Listener Configuration

A listener checks incoming connection requests using the configured protocol and port.

The project uses the following listener:

| Setting | Value |
|---|---|
| Protocol | HTTP |
| Port | 80 |
| Default action | Forward to enterprise-app-tg |

When a user accesses the ALB DNS name, the listener receives the HTTP request and forwards it to the configured target group.

## 7. Health Checks

The ALB uses health checks to determine whether registered application instances can receive traffic.

### Health Check Configuration

| Setting | Value |
|---|---|
| Protocol | HTTP |
| Port | Traffic port |
| Path | / |
| Success code | Default successful HTTP response range |

The health check requests the application's root path.

If an instance responds successfully according to the configured health-check settings, it can be marked healthy.

Unhealthy instances are not normally selected for new requests while healthy targets remain available.

## 8. Traffic Flow

1. A user opens the application using the ALB DNS name.
2. The request reaches the internet-facing ALB.
3. The ALB listener receives the HTTP request on port 80.
4. The listener forwards the request to `enterprise-app-tg`.
5. The target group selects a healthy registered application instance.
6. The application instance processes the request.
7. The response returns through the ALB to the user.

## 9. Security Configuration

The ALB uses `enterprise-alb-sg`.

The Application Security Group allows HTTP traffic from the ALB Security Group.

This creates a controlled traffic path:

Internet → ALB → Private Application EC2

The application instances do not need to allow public HTTP access directly.

## 10. DNS Access

AWS provides a DNS name for the Application Load Balancer.

The ALB DNS name can be used to test application availability from a web browser.

Example command:

```bash
curl http://YOUR-ALB-DNS-NAME
```

Replace the placeholder with the DNS name displayed in the EC2 Load Balancers console.

The application test page should be returned when the listener and healthy application targets are configured correctly.

## 11. Load Balancer Validation Checklist

- [ ] ALB exists and is active.
- [ ] ALB scheme is internet-facing.
- [ ] ALB is associated with both public subnets.
- [ ] Correct VPC is selected.
- [ ] ALB Security Group permits intended inbound traffic.
- [ ] HTTP listener exists on port 80.
- [ ] Listener forwards requests to enterprise-app-tg.
- [ ] Target group uses HTTP on port 80.
- [ ] Health check path is configured as `/`.
- [ ] Application instances are registered as targets.
- [ ] Application targets show healthy status.
- [ ] ALB DNS name returns the application test page.

## 12. Possible Production Improvements

The following are future improvements, not claims about the current configuration:

- Configure HTTPS using an AWS Certificate Manager certificate.
- Redirect HTTP requests to HTTPS.
- Consider AWS WAF for web application protection.
- Configure access logs for the ALB.
- Use application-specific health-check endpoints.
- Review ALB metrics and request patterns in CloudWatch.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**AWS Region:** ap-south-1  
**Load Balancer:** enterprise-project-alb  
**Target Group:** enterprise-app-tg  
**Documentation Status:** In Progress