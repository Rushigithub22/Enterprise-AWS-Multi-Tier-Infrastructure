# Project Screenshots – AWS Implementation Evidence

## 1. Overview

This directory contains screenshots demonstrating the implementation, configuration, and validation of the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment project.

Screenshots provide visual evidence of the AWS resources configured during the project.

## 2. Screenshot Directory Structure

```text
screenshots/
│
├── README.md
│
├── 01-vpc-networking.png
├── 02-public-private-subnets.png
├── 03-internet-gateway.png
├── 04-nat-gateway.png
├── 05-route-tables.png
├── 06-security-groups.png
│
├── 07-bastion-host.png
├── 08-application-ec2.png
├── 09-launch-template.png
│
├── 10-load-balancer.png
├── 11-target-group-healthy.png
├── 12-auto-scaling-group.png
│
├── 13-rds-database.png
├── 14-ebs-volume.png
├── 15-efs-file-system.png
├── 16-s3-bucket.png
│
├── 17-cloudwatch-alarm.png
├── 18-sns-subscription.png
├── 19-cloudtrail-trail.png
└── 20-cloudtrail-event-history.png
```

These are recommended filenames. Add screenshots only after capturing the corresponding AWS configuration.

## 3. Networking Evidence

| Screenshot | Evidence |
|---|---|
| 01-vpc-networking.png | VPC details and CIDR |
| 02-public-private-subnets.png | Four subnets across two Availability Zones |
| 03-internet-gateway.png | Internet Gateway attachment |
| 04-nat-gateway.png | NAT Gateway state and configuration |
| 05-route-tables.png | Public and private routing |
| 06-security-groups.png | Security Group inbound rules |

## 4. Compute Evidence

| Screenshot | Evidence |
|---|---|
| 07-bastion-host.png | Bastion EC2 instance |
| 08-application-ec2.png | Application instances in private subnets |
| 09-launch-template.png | Launch Template configuration |

## 5. Load Balancing and Auto Scaling Evidence

| Screenshot | Evidence |
|---|---|
| 10-load-balancer.png | ALB configuration and DNS |
| 11-target-group-healthy.png | Healthy registered targets |
| 12-auto-scaling-group.png | Desired, minimum, and maximum capacity |

## 6. Database and Storage Evidence

| Screenshot | Evidence |
|---|---|
| 13-rds-database.png | RDS status and connectivity settings |
| 14-ebs-volume.png | EBS volume configuration and attachment |
| 15-efs-file-system.png | EFS file system and mount targets |
| 16-s3-bucket.png | S3 bucket properties and uploaded object |

## 7. Monitoring and Auditing Evidence

| Screenshot | Evidence |
|---|---|
| 17-cloudwatch-alarm.png | EC2 CPU alarm |
| 18-sns-subscription.png | Confirmed SNS subscription |
| 19-cloudtrail-trail.png | CloudTrail trail configuration |
| 20-cloudtrail-event-history.png | Recorded management events |

## 8. How to Capture Screenshots

1. Open the relevant AWS service in the AWS Management Console.
2. Navigate to the resource you want to document.
3. Make sure the important configuration or status is visible.
4. Capture the screenshot.
5. Save it using the recommended filename.
6. Place it inside this `screenshots/` directory.
7. Review the image before uploading it to GitHub.

On Windows, use:

```text
Win + Shift + S
```

Select the required area and save the screenshot.

## 9. Screenshot Quality Guidelines

- Capture readable AWS Console information.
- Include the resource name where useful.
- Show the relevant status or configuration.
- Avoid unnecessary browser and desktop clutter.
- Use PNG format where practical.
- Keep screenshots organized and consistently named.
- Avoid duplicate or unrelated images.

## 10. Security and Privacy

Before uploading screenshots to a public GitHub repository, inspect them carefully.

Never expose:

- AWS access keys or secret keys.
- Private SSH keys.
- Passwords.
- Database credentials.
- Session tokens.
- Sensitive personal email addresses.
- Unnecessary account identifiers.
- Sensitive network or security configuration details.

If sensitive information appears, crop or redact it before uploading.

## 11. Evidence Completion Checklist

- [ ] VPC and subnet screenshots captured.
- [ ] Internet Gateway and NAT Gateway screenshots captured.
- [ ] Route table screenshots captured.
- [ ] Security Group screenshots captured.
- [ ] Bastion and application EC2 screenshots captured.
- [ ] Launch Template screenshot captured.
- [ ] ALB and target health screenshots captured.
- [ ] Auto Scaling screenshot captured.
- [ ] RDS screenshot captured.
- [ ] EBS screenshot captured.
- [ ] EFS screenshot captured.
- [ ] S3 screenshot captured.
- [ ] CloudWatch alarm screenshot captured.
- [ ] SNS subscription screenshot captured.
- [ ] CloudTrail screenshots captured.
- [ ] All screenshots checked for sensitive information.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**Directory:** screenshots/  
**Purpose:** AWS implementation and validation evidence