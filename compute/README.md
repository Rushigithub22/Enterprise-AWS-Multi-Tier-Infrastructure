# AWS Compute – EC2 and Launch Template

## 1. Overview

This document explains the compute layer of the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment project.

Amazon Elastic Compute Cloud (EC2) provides the virtual servers required to run the application and support administrative access.

The project uses two types of EC2 infrastructure:

- Bastion Host in a public subnet for controlled administrative access.
- Application EC2 instances in private subnets, managed through an Auto Scaling Group.

A Launch Template defines the configuration used to create application instances consistently.

## 2. Compute Architecture

```mermaid
flowchart TB
    Admin[Administrator]
    Internet((Internet))

    subgraph AWS["AWS Cloud – ap-south-1"]
        subgraph VPC["enterprise-project-vpc"]
            subgraph Public["Public Subnet A"]
                Bastion[Bastion Host]
            end

            subgraph PrivateA["Private Subnet A – ap-south-1a"]
                AppA[Application EC2 – AZ A]
            end

            subgraph PrivateB["Private Subnet B – ap-south-1b"]
                AppB[Application EC2 – AZ B]
            end

            LT[Launch Template]
            ASG[Auto Scaling Group]

            LT --> ASG
            ASG --> AppA
            ASG --> AppB

            Bastion -. SSH via private IP .-> AppA
            Bastion -. SSH via private IP .-> AppB
        end
    end

    Admin --> Internet
    Internet --> Bastion
```

## 3. Amazon EC2

Amazon EC2 provides resizable virtual computing capacity in AWS.

The project uses Amazon Linux 2023 instances.

### EC2 Instance Roles

| Instance | Subnet | Purpose |
|---|---|---|
| enterprise-bastion | Public Subnet A | Administrative SSH access |
| Application instance A | Private Subnet A | Application workload |
| Application instance B | Private Subnet B | Application workload |

Application instances are managed by the Auto Scaling Group rather than manually maintained as permanent servers.

## 4. Bastion Host

The Bastion Host provides a controlled administrative entry point into the private network.

Configuration:

| Setting | Value |
|---|---|
| Name | enterprise-bastion |
| Operating system | Amazon Linux 2023 |
| Subnet | enterprise-public-a |
| Security Group | enterprise-bastion-sg |
| Access method | SSH |
| SSH port | 22 |

The Bastion Host is assigned public connectivity through its public subnet.

SSH access is restricted to the administrator's public IP address.

### Bastion Connection Flow

1. Connect to the Bastion Host using its public IP address.
2. Authenticate using the configured EC2 key pair.
3. Connect from the Bastion Host to a private application instance using its private IP address.
4. The application Security Group permits SSH from the Bastion Security Group.

## 5. Application EC2 Instances

Application EC2 instances are deployed in private subnets across two Availability Zones.

Configuration:

| Setting | Value |
|---|---|
| Operating system | Amazon Linux 2023 |
| Instance type | t2.micro |
| Public IP | Disabled |
| Security Group | enterprise-app-sg |
| Deployment method | Auto Scaling Group |
| Application server | Apache HTTP Server |

The application instances receive incoming HTTP requests from the Application Load Balancer.

They do not require direct public internet access for inbound application traffic.

## 6. Launch Template

A Launch Template defines the configuration used by Auto Scaling when launching application EC2 instances.

**Launch Template Name:** `enterprise-app-template`

The template provides consistent instance configuration.

### Launch Template Configuration

| Setting | Value |
|---|---|
| Name | enterprise-app-template |
| Operating system | Amazon Linux 2023 |
| Instance type | t2.micro |
| Key pair | Configured EC2 key pair |
| Security Group | enterprise-app-sg |
| Public IP assignment | Disabled |
| User Data | Apache installation and startup script |

### Purpose of Launch Templates

- Maintain consistent instance configurations.
- Simplify instance replacement.
- Support Auto Scaling.
- Provide versioned configurations.
- Reduce manual EC2 configuration.

## 7. EC2 User Data

User Data allows initialization commands to execute when an instance launches.

The project uses a Bash script to install and start Apache HTTP Server.

### User Data Script

```bash
#!/bin/bash

dnf update -y

dnf install -y httpd

systemctl enable httpd

systemctl start httpd

echo "<h1>Enterprise AWS Project</h1><p>Application Server Running</p>" > /var/www/html/index.html
```

### Script Explanation

| Command | Purpose |
|---|---|
| `#!/bin/bash` | Runs the script using Bash |
| `dnf update -y` | Updates installed packages |
| `dnf install -y httpd` | Installs Apache |
| `systemctl enable httpd` | Enables Apache at startup |
| `systemctl start httpd` | Starts Apache |
| `echo ...` | Creates the application test page |

The script provides a basic web server environment for validating application connectivity through the Load Balancer.

## 8. Application Instance Initialization Flow

1. The Auto Scaling Group requests a new EC2 instance.
2. AWS uses the configured Launch Template.
3. Amazon EC2 launches an Amazon Linux 2023 instance in a private subnet.
4. User Data installs Apache.
5. Apache is enabled and started.
6. The instance registers with the configured target group through the Auto Scaling Group.
7. The Load Balancer performs health checks.

## 9. Administrative Access and SSH

SSH is used for administrative access to Linux instances.

### SSH to Bastion Host

```bash
ssh -i "your-key.pem" ec2-user@BASTION_PUBLIC_IP
```

### SSH from Bastion to Application Instance

```bash
ssh ec2-user@PRIVATE_INSTANCE_IP
```

Replace the example IP values with the actual addresses assigned to the instances.

Never upload private `.pem` key files to GitHub.

## 10. Compute Security

The compute architecture follows these rules:

- Bastion Host is placed in a public subnet.
- Application instances are placed in private subnets.
- Application instances do not receive public IP addresses.
- SSH access to application instances is restricted to the Bastion Security Group.
- HTTP access to application instances is restricted to the ALB Security Group.
- Application instances are launched using a consistent Launch Template.
- Instance health is monitored through the Load Balancer and Auto Scaling Group.

## 11. Compute Validation Checklist

- [ ] Bastion Host is running.
- [ ] Bastion Host is in the intended public subnet.
- [ ] SSH connection to Bastion Host works.
- [ ] Application EC2 instances are in private subnets.
- [ ] Application instances do not have public IP addresses.
- [ ] Application instances use the intended Security Group.
- [ ] Launch Template configuration is correct.
- [ ] User Data script is configured correctly.
- [ ] Apache is installed and running.
- [ ] Application instances are registered with the target group.
- [ ] Application instances pass target group health checks.
- [ ] Private application instances are accessible through the Bastion Host.

## 12. Possible Production Improvements

The following are possible future improvements, not claims about the current implementation:

- Use Systems Manager Session Manager for administrative access.
- Use IAM instance profiles for AWS service access.
- Store application configuration in AWS Systems Manager Parameter Store.
- Use a more secure and repeatable application deployment process.
- Use a hardened Amazon Machine Image.
- Enable detailed EC2 monitoring where required.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**AWS Region:** ap-south-1  
**Documentation Status:** In Progress