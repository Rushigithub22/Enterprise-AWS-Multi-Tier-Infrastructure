# AWS Infrastructure – Troubleshooting Guide

## 1. Overview

This document describes common issues that may occur while deploying and managing the Enterprise AWS Cloud Infrastructure and Multi-Tier Application.

It includes troubleshooting procedures for:

1. EC2 instance connectivity.
2. Application Load Balancer unhealthy targets.
3. Private EC2 internet connectivity.
4. Application-to-RDS database connectivity.
5. Auto Scaling Group instance launch failures.
6. Amazon EFS mounting failures.

## 2. Troubleshooting Workflow

```mermaid
flowchart TD
    A[Issue Detected]
    B[Identify Affected AWS Service]
    C[Inspect Configuration]
    D[Check Logs and Metrics]
    E{Root Cause Identified?}
    F[Apply Corrective Action]
    G[Retest the Service]
    H{Issue Resolved?}
    I[Document Findings]
    J[Continue Investigation]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|Yes| F
    E -->|No| J
    J --> C
    F --> G
    G --> H
    H -->|Yes| I
    H -->|No| J
```

## 3. Issue 1 – EC2 Instance Not Reachable

### Symptoms

- SSH connection fails.
- Connection times out.
- Instance cannot be reached from the administrator's computer.
- Application instance cannot be reached through the Bastion Host.

### Possible Causes

- Incorrect Security Group rules.
- Incorrect SSH username.
- Wrong private key.
- Instance is stopped.
- Incorrect public or private IP address.
- Network ACL restrictions.
- Route table misconfiguration.

### Troubleshooting Procedure

**Step 1 – Check EC2 instance state**

1. Open EC2.
2. Select Instances.
3. Locate the affected instance.
4. Confirm its state is Running.
5. Check instance status checks.

**Step 2 – Check Security Group rules**

For the Bastion Host:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | Administrator's permitted IP |

For application instances:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | Bastion Security Group |

**Step 3 – Check the route table**

- Confirm the public subnet has a default route to the Internet Gateway.
- Confirm the private subnet has the intended route for its network design.

**Step 4 – Verify the SSH username and key**

For Amazon Linux:

```bash
ssh -i "key.pem" ec2-user@PUBLIC_IP
```

For a private application instance through a Bastion Host:

```bash
ssh -i "key.pem" ec2-user@PRIVATE_IP
```

Use the appropriate private-key forwarding or proxy configuration when connecting through the Bastion Host.

### Expected Resolution

The administrator should be able to connect to the Bastion Host, and authorized access to private application instances should work through it.

## 4. Issue 2 – ALB Target Unhealthy

### Symptoms

- Target group reports Unhealthy.
- ALB returns HTTP 503.
- Application cannot be accessed through the ALB DNS name.

### Possible Causes

- Apache or another web server is stopped.
- Incorrect health check path.
- Application Security Group blocks ALB traffic.
- Wrong target port.
- Application returns an unsuccessful health-check response.
- Instance has not finished starting.

### Troubleshooting Procedure

**Step 1 – Check target health**

1. Open EC2.
2. Select Target Groups.
3. Open the application target group.
4. Select Targets.
5. Inspect each target's health status and reason.

**Step 2 – Check the application service**

Connect to the affected EC2 instance and run:

```bash
sudo systemctl status httpd
```

If the service is stopped:

```bash
sudo systemctl start httpd
```

**Step 3 – Test the local application**

```bash
curl -I http://localhost
```

**Step 4 – Check Security Group rules**

The Application Security Group should permit:

| Type | Port | Source |
|---|---|---|
| HTTP | 80 | ALB Security Group |

**Step 5 – Verify target group health checks**

Review:

- Protocol: HTTP
- Port: Traffic port
- Path: `/`
- Success codes: Appropriate expected HTTP response codes

### Expected Resolution

The application returns a successful health-check response, and the target group reports Healthy.

## 5. Issue 3 – Private EC2 Cannot Access the Internet

### Symptoms

- Package installation fails.
- `dnf update` cannot download packages.
- External websites cannot be reached from a private EC2 instance.

### Possible Causes

- NAT Gateway unavailable.
- Incorrect private route table.
- NAT Gateway located in an incorrect subnet.
- NAT Gateway has no Elastic IP.
- Public subnet lacks a route to the Internet Gateway.
- Network ACL or DNS configuration problem.

### Troubleshooting Procedure

**Step 1 – Check NAT Gateway**

1. Open VPC.
2. Select NAT Gateways.
3. Locate the project NAT Gateway.
4. Confirm its state is Available.
5. Check its subnet and Elastic IP.

**Step 2 – Check the public route table**

The public route table should contain:

| Destination | Target |
|---|---|
| VPC CIDR | local |
| 0.0.0.0/0 | Internet Gateway |

**Step 3 – Check the private route table**

The private route table should contain:

| Destination | Target |
|---|---|
| VPC CIDR | local |
| 0.0.0.0/0 | NAT Gateway |

**Step 4 – Test connectivity**

From the private EC2 instance:

```bash
curl -I https://aws.amazon.com
```

Check DNS resolution:

```bash
getent hosts aws.amazon.com
```

### Expected Resolution

The private instance should be able to access required external services through the NAT Gateway without receiving direct inbound internet connectivity.

## 6. Issue 4 – Application Cannot Connect to RDS

### Symptoms

- Database connection timeout.
- Access denied errors.
- Application cannot execute SQL queries.
- Database hostname cannot be resolved.

### Possible Causes

- Incorrect RDS endpoint.
- Incorrect database credentials.
- Incorrect database port.
- RDS Security Group does not permit application traffic.
- Database instance is unavailable.
- Incorrect database name.
- DNS or routing problem.

### Troubleshooting Procedure

**Step 1 – Check RDS status**

1. Open Amazon RDS.
2. Select Databases.
3. Open the project MySQL instance.
4. Confirm its state is Available.
5. Check connectivity and endpoint details.

**Step 2 – Verify the database Security Group**

Expected inbound rule:

| Type | Port | Source |
|---|---|---|
| MySQL/Aurora | 3306 | Application Security Group |

**Step 3 – Check DNS resolution**

From the application instance:

```bash
getent hosts YOUR_RDS_ENDPOINT
```

Replace `YOUR_RDS_ENDPOINT` with the actual RDS endpoint.

**Step 4 – Test the database port**

```bash
nc -vz YOUR_RDS_ENDPOINT 3306
```

**Step 5 – Test MySQL connectivity**

```bash
mysql -h YOUR_RDS_ENDPOINT -P 3306 -u YOUR_DB_USER -p
```

Replace the placeholders with the actual endpoint and database username. Enter the password securely when prompted.

**Step 6 – Verify the database**

```sql
SHOW DATABASES;
```

```sql
USE enterprise_db;
```

```sql
SHOW TABLES;
```

### Expected Resolution

The application EC2 instance should establish an authorized connection to the private RDS database and execute the required SQL queries.

## 7. Issue 5 – Auto Scaling Group Not Launching Instances

### Symptoms

- Desired capacity is not reached.
- New instances fail to launch.
- Instances repeatedly terminate.
- Scaling activities show errors.

### Possible Causes

- Incorrect Launch Template.
- Invalid AMI.
- Instance type unavailable.
- Insufficient EC2 quota.
- Invalid subnet or Security Group configuration.
- Missing permissions for required launch operations.
- Launch template user data failure.

### Troubleshooting Procedure

**Step 1 – Check Auto Scaling activities**

1. Open EC2.
2. Select Auto Scaling Groups.
3. Open the project Auto Scaling Group.
4. Select Activity.
5. Review failed launch activities and their error messages.

**Step 2 – Check Launch Template**

Verify:

- AMI selection.
- Instance type.
- Key pair.
- Security Group.
- User data.
- Launch Template version.

**Step 3 – Check subnet configuration**

Confirm that the Auto Scaling Group uses the intended private subnets across the two Availability Zones.

**Step 4 – Check instance capacity**

Review EC2 quotas and instance availability in the selected Availability Zones.

**Step 5 – Check instance startup**

If an instance launches but the application is unhealthy, inspect:

```bash
sudo systemctl status httpd
```

Review startup logs:

```bash
sudo journalctl -u httpd
```

Review cloud-init output:

```bash
sudo tail -n 100 /var/log/cloud-init-output.log
```

### Expected Resolution

The Auto Scaling Group should launch instances successfully and maintain its configured capacity.

## 8. Issue 6 – EFS Not Mounting on EC2

### Symptoms

- EFS mount command fails.
- Connection timeout.
- Mount directory is empty.
- Application instances cannot access shared files.

### Possible Causes

- Incorrect EFS file system ID.
- Missing EFS mount targets.
- NFS port 2049 blocked.
- EFS utilities not installed.
- Incorrect VPC or subnet selection.
- DNS resolution problem.

### Troubleshooting Procedure

**Step 1 – Verify EFS status**

1. Open Amazon EFS.
2. Select the project file system.
3. Confirm it exists and is available.
4. Inspect its network configuration.
5. Verify mount targets in the intended Availability Zones.

**Step 2 – Check Security Group**

Expected inbound rule:

| Type | Port | Source |
|---|---|---|
| NFS | 2049 | Application Security Group |

**Step 3 – Verify EFS utilities**

```bash
rpm -q amazon-efs-utils
```

Install if missing:

```bash
sudo dnf install -y amazon-efs-utils
```

**Step 4 – Verify mount directory**

```bash
sudo mkdir -p /efs
```

**Step 5 – Mount EFS**

```bash
sudo mount -t efs fs-XXXXXXXX:/ /efs
```

Replace the example file system ID with the actual ID.

**Step 6 – Verify mount**

```bash
df -h
```

```bash
mount | grep efs
```

**Step 7 – Test file access**

```bash
sudo touch /efs/efs-test.txt
```

Check:

```bash
ls -l /efs
```

### Expected Resolution

The application instance should mount the EFS file system and access shared files.

## 9. General Troubleshooting Commands

| Purpose | Command |
|---|---|
| List block devices | `lsblk` |
| Check disk usage | `df -h` |
| Check network interfaces | `ip addr` |
| Check routing | `ip route` |
| Test DNS resolution | `getent hosts example.com` |
| Test network connection | `nc -vz HOST PORT` |
| Check Apache | `sudo systemctl status httpd` |
| Check Apache logs | `sudo journalctl -u httpd` |
| Check cloud-init logs | `sudo tail -n 100 /var/log/cloud-init-output.log` |
| Check AWS identity | `aws sts get-caller-identity` |

## 10. Troubleshooting Best Practices

- Identify the affected AWS service before changing configuration.
- Inspect resource states and error messages first.
- Check Security Groups, Network ACLs, and route tables.
- Review CloudWatch metrics and relevant logs.
- Avoid changing multiple settings simultaneously.
- Do not expose SSH or database ports publicly as a quick fix.
- Never share private keys or credentials in troubleshooting logs.
- Verify the fix after applying a change.
- Document the root cause and corrective action.

## 11. Troubleshooting Record Template

Use this template when recording an actual incident:

| Field | Details |
|---|---|
| Issue | |
| Affected resource | |
| Date and time | |
| Observed error | |
| Root cause | |
| Corrective action | |
| Validation performed | |
| Final status | |

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**Document:** AWS Troubleshooting Guide  
**AWS Region:** ap-south-1