# Project Testing and Validation

## 1. Overview

This document describes the testing and validation procedures for the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment project.

The purpose of testing is to verify that AWS resources are configured correctly, network communication works as expected, application components are accessible, and monitoring and auditing services operate correctly.

## 2. Testing Architecture

```mermaid
flowchart TB
    Internet((Internet))
    ALB[Application Load Balancer]

    subgraph VPC["enterprise-project-vpc"]
        Bastion[Bastion Host]

        subgraph AZA["Availability Zone A"]
            AppA[Application EC2 A]
            EBS[(EBS Volume)]
        end

        subgraph AZB["Availability Zone B"]
            AppB[Application EC2 B]
        end

        EFS[(Amazon EFS)]
        RDS[(Amazon RDS MySQL)]
    end

    S3[(Amazon S3)]
    CW[CloudWatch]
    SNS[Amazon SNS]
    CT[AWS CloudTrail]

    Internet --> ALB
    Internet --> Bastion
    ALB --> AppA
    ALB --> AppB
    AppA --- EBS
    AppA --> EFS
    AppB --> EFS
    AppA --> RDS
    AppB --> RDS
    AppA -. Authorized access .-> S3
    CW --> SNS
    CT --> S3
```

**Diagram note:** The S3 application bucket and CloudTrail logging bucket are separate. The dashed application-to-S3 relationship represents intended storage use, not proof of configured EC2 IAM access.

## 3. VPC and Networking Tests

| Test | Validation Procedure | Expected Result |
|---|---|---|
| VPC creation | Inspect VPC details | Correct VPC and CIDR |
| Public subnets | Inspect subnet settings | Two public subnets in separate AZs |
| Private subnets | Inspect subnet settings | Two private subnets in separate AZs |
| Internet Gateway | Inspect VPC attachments | IGW attached |
| Public routing | Inspect public route table | Default route to IGW |
| Private routing | Inspect private route table | Default route to NAT Gateway |
| NAT Gateway | Inspect NAT state | Available |

### Networking Validation Checklist

- [ ] VPC created.
- [ ] Two public subnets created.
- [ ] Two private subnets created.
- [ ] Subnets distributed across two Availability Zones.
- [ ] Internet Gateway attached.
- [ ] Public route table configured.
- [ ] Private route table configured.
- [ ] NAT Gateway available.
- [ ] Correct subnet associations verified.

## 4. Security Group Tests

| Security Group | Expected Inbound Access |
|---|---|
| Bastion Security Group | SSH 22 from administrator's permitted IP |
| Application Security Group | SSH 22 from Bastion Security Group |
| Application Security Group | HTTP 80 from ALB Security Group |
| ALB Security Group | HTTP 80 from permitted internet sources |
| RDS Security Group | MySQL 3306 from Application Security Group |
| EFS Security Group | NFS 2049 from Application Security Group |

### Security Validation Checklist

- [ ] Bastion SSH access restricted.
- [ ] Application instances do not expose public SSH access.
- [ ] Application HTTP access permitted from ALB.
- [ ] RDS access restricted to the application tier.
- [ ] EFS NFS access restricted to the application tier.

## 5. EC2 and Bastion Tests

### Bastion Host

Verify:

- EC2 instance state is Running.
- Public connectivity is configured.
- SSH access works from the permitted administrator IP.
- Bastion Security Group is correctly configured.

### Application EC2 Instances

Verify:

- Instances are running.
- Instances are in private subnets.
- Application instances have no public IP address.
- Application service is running.
- SSH access works through the Bastion Host.

Example commands:

```bash
systemctl status httpd
```

```bash
curl http://localhost
```

### Compute Validation Checklist

- [ ] Bastion instance running.
- [ ] Bastion SSH connection successful.
- [ ] Application instances running.
- [ ] Application instances in private subnets.
- [ ] Application web service running.
- [ ] Application accessible locally.

## 6. Application Load Balancer Tests

Validation procedure:

1. Open EC2 in the AWS Console.
2. Select **Load Balancers**.
3. Open the project ALB.
4. Confirm its state is Active.
5. Inspect the listener configuration.
6. Open its target group.
7. Inspect registered targets.
8. Confirm targets are healthy.
9. Open the ALB DNS name in a browser.

Expected result:

The browser should display the application response served by an application instance.

### ALB Validation Checklist

- [ ] ALB created.
- [ ] ALB is internet-facing.
- [ ] Public subnets configured.
- [ ] HTTP listener configured.
- [ ] Target group attached.
- [ ] Application targets healthy.
- [ ] ALB DNS name responds.

## 7. Auto Scaling Tests

Validation procedure:

1. Open EC2.
2. Select **Auto Scaling Groups**.
3. Open the project Auto Scaling Group.
4. Inspect minimum, desired, and maximum capacity.
5. Review the instance management section.
6. Confirm the intended number of instances are InService.
7. Review scaling policies.
8. Inspect scaling activity history.

Project configuration:

| Setting | Value |
|---|---|
| Minimum capacity | 2 |
| Desired capacity | 2 |
| Maximum capacity | 4 |
| Scaling policy | Target tracking |
| Metric | Average CPU utilization |
| Target | 50% |
| Instance warmup | 300 seconds |

### Auto Scaling Validation Checklist

- [ ] Auto Scaling Group created.
- [ ] Minimum capacity configured.
- [ ] Desired capacity configured.
- [ ] Maximum capacity configured.
- [ ] Application instances launched.
- [ ] Instances registered with target group.
- [ ] Scaling policy configured.
- [ ] Scaling activity reviewed.

## 8. RDS Database Tests

Validation procedure:

1. Open Amazon RDS.
2. Select **Databases**.
3. Open `enterprise-project-mysql`.
4. Confirm database status is Available.
5. Review connectivity settings.
6. Verify public access is disabled.
7. Verify the DB subnet group uses the intended private subnets.
8. Connect from an authorized application instance.

Example SQL commands:

```sql
SHOW DATABASES;
```

```sql
USE enterprise_db;
```

```sql
SHOW TABLES;
```

```sql
SELECT * FROM employees;
```

### Database Validation Checklist

- [ ] RDS instance available.
- [ ] MySQL engine configured.
- [ ] Private connectivity configured.
- [ ] Public access disabled.
- [ ] RDS Security Group restricts database access.
- [ ] Database `enterprise_db` exists.
- [ ] Table `employees` exists.
- [ ] Sample query executes successfully.

## 9. Storage Tests

### EBS

```bash
lsblk
```

```bash
df -h
```

Expected result: the intended additional volume is attached and mounted at `/data`, if that mount was completed and verified.

### EFS

```bash
df -h
```

```bash
mount | grep efs
```

Expected result: EFS is mounted at `/efs` on the intended application instances.

### S3

```bash
aws s3 ls s3://enterprise-project-rushi-2026/
```

Expected result: authorized access lists the bucket objects.

### Storage Validation Checklist

- [ ] EBS volume attached.
- [ ] EBS encryption enabled.
- [ ] EBS mount verified.
- [ ] EFS mount targets configured.
- [ ] EFS mounted on intended instances.
- [ ] EFS shared access tested.
- [ ] S3 bucket created.
- [ ] S3 public access blocked.
- [ ] S3 versioning enabled.
- [ ] S3 encryption enabled.
- [ ] Application object uploaded.

## 10. CloudWatch and SNS Tests

Validation procedure:

1. Open CloudWatch.
2. Inspect the CPU alarm.
3. Confirm the correct EC2 metric is selected.
4. Verify the threshold and evaluation settings.
5. Inspect the SNS notification action.
6. Open SNS and inspect the topic subscription.
7. Confirm the email subscription status.
8. Test notification delivery.

### Monitoring Validation Checklist

- [ ] CloudWatch alarm created.
- [ ] CPU metric configured.
- [ ] Threshold configured.
- [ ] Alarm state reviewed.
- [ ] SNS topic created.
- [ ] Email subscription confirmed.
- [ ] Notification action configured.
- [ ] Email notification delivery tested.

## 11. CloudTrail Tests

Validation procedure:

1. Open AWS CloudTrail.
2. Select **Trails**.
3. Open `enterprise-project-trail`.
4. Verify logging is enabled.
5. Review multi-region settings.
6. Verify management event selectors.
7. Open **Event history**.
8. Inspect recent management events.
9. Open the dedicated S3 logging bucket.
10. Verify log delivery.

### CloudTrail Validation Checklist

- [ ] Trail created.
- [ ] Multi-region logging enabled.
- [ ] Read management events enabled.
- [ ] Write management events enabled.
- [ ] Log file validation enabled.
- [ ] S3 logging destination configured.
- [ ] Event history reviewed.
- [ ] Log delivery verified.

## 12. Final Project Validation

| Component | Validation Goal |
|---|---|
| VPC | Network architecture configured |
| Networking | Public and private routing works |
| Security Groups | Access restricted appropriately |
| Bastion | Administrative access works |
| EC2 | Application instances run |
| ALB | Application reachable through ALB |
| Auto Scaling | Desired capacity maintained |
| RDS | Application-tier database connectivity |
| EBS | Additional storage accessible |
| EFS | Shared filesystem accessible |
| S3 | Authorized object access works |
| CloudWatch | EC2 monitoring alarm configured |
| SNS | Email notification configured |
| CloudTrail | Management events recorded |

## 13. Test Evidence

Add screenshots to the `screenshots/` directory as validation is performed.

Recommended evidence:

- VPC and subnet configuration.
- Route tables and NAT Gateway.
- Security Group rules.
- EC2 instance placement.
- ALB target health.
- Auto Scaling Group capacity.
- RDS connectivity configuration.
- EBS attachment and mount.
- EFS mount verification.
- S3 bucket properties.
- CloudWatch alarm.
- SNS subscription status.
- CloudTrail Event history and S3 logs.

Do not upload private keys, passwords, database credentials, access tokens, or other secrets.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**AWS Region:** ap-south-1  
**Document:** Testing and Validation
