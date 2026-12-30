# AWS Monitoring and Auditing

## 1. Overview

Monitoring and auditing are important parts of the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment project.

This project uses three AWS services:

- Amazon CloudWatch
- Amazon Simple Notification Service (SNS)
- AWS CloudTrail

These services help monitor infrastructure performance, notify administrators about important events, and maintain records of AWS account activity.

## 2. Monitoring Architecture

```mermaid
flowchart TB
    EC2[Application EC2 Instances]
    CW[Amazon CloudWatch]
    Alarm[High CPU Alarm]
    SNS[Amazon SNS Topic]
    Email[Email Notification]

    EC2 -->|CPU Metrics| CW
    CW --> Alarm
    Alarm -->|Alarm Notification| SNS
    SNS --> Email
```

## 3. Amazon CloudWatch

### Overview

Amazon CloudWatch is a monitoring and observability service used to collect metrics, create alarms, and monitor AWS resources.

### Project Implementation

A CloudWatch alarm was configured to monitor EC2 CPU utilization.

| Configuration | Project Setting |
|---|---|
| Service | Amazon CloudWatch |
| Alarm | enterprise-project-high-cpu |
| Metric | CPUUtilization |
| Resource | EC2 instance |
| Statistic | Average |
| Period | 5 minutes |
| Threshold | Greater than 80% |

### Purpose

The alarm helps identify high CPU utilization on monitored EC2 instances.

### Validation Checklist

- [ ] CloudWatch alarm created.
- [ ] EC2 CPUUtilization metric selected.
- [ ] Average statistic configured.
- [ ] Five-minute period configured.
- [ ] Threshold configured above 80%.
- [ ] Alarm state visible in CloudWatch.

## 4. Amazon SNS – Simple Notification Service

### Overview

Amazon SNS is a messaging service used to deliver notifications to subscribed endpoints.

In this project, SNS is used to deliver email notifications associated with CloudWatch alarm events.

### Project Configuration

| Configuration | Project Setting |
|---|---|
| Service | Amazon SNS |
| Topic | enterprise-project-alerts |
| Subscription | Email |
| Purpose | CloudWatch alarm notifications |

### Notification Flow

```mermaid
flowchart TB
    CW[Amazon CloudWatch]
    Alarm[High CPU Alarm]
    SNS[enterprise-project-alerts]
    Email[Subscribed Email Address]

    CW --> Alarm
    Alarm --> SNS
    SNS --> Email
```

### Validation Checklist

- [ ] SNS topic created.
- [ ] Email subscription configured.
- [ ] Subscription confirmation completed.
- [ ] CloudWatch alarm notification action configured.
- [ ] Notification delivery tested.

## 5. AWS CloudTrail

### Overview

AWS CloudTrail records AWS account activity and API events.

It helps administrators investigate actions performed through the AWS Management Console, CLI, SDKs, and AWS services.

### Project Configuration

| Configuration | Project Setting |
|---|---|
| Service | AWS CloudTrail |
| Trail | enterprise-project-trail |
| Multi-region | Enabled |
| Management events | Read and write |
| Log file validation | Enabled |
| Log destination | Dedicated S3 logging bucket |
| Logging bucket | enterprise-project-cloudtrail-yash-2026-11 |

### CloudTrail Architecture

```mermaid
flowchart TB
    User[Administrator or IAM User]
    Console[AWS Console / CLI / SDK]
    Trail[AWS CloudTrail]
    Events[Management Events]
    S3[(CloudTrail S3 Logging Bucket)]

    User --> Console
    Console --> Events
    Events --> Trail
    Trail --> S3
```

### Purpose

CloudTrail helps with:

- Tracking AWS API activity.
- Investigating configuration changes.
- Reviewing administrative actions.
- Supporting security investigations.
- Maintaining an audit history.

### Validation Checklist

- [ ] CloudTrail trail created.
- [ ] Multi-region trail enabled.
- [ ] Read management events enabled.
- [ ] Write management events enabled.
- [ ] Log file validation enabled.
- [ ] Dedicated S3 logging bucket configured.
- [ ] Trail logging verified.
- [ ] Events visible in Event history.

## 6. Monitoring vs Auditing

| Feature | CloudWatch | SNS | CloudTrail |
|---|---|---|---|
| Primary purpose | Monitoring | Notifications | Auditing |
| Metrics | Yes | No | No |
| Alarms | Yes | Receives notifications | No |
| Email alerts | Through SNS integration | Yes | Not its primary function |
| API activity history | No | No | Yes |

## 7. Security Recommendations

- Restrict CloudWatch and CloudTrail permissions through IAM.
- Protect CloudTrail log storage.
- Avoid exposing sensitive information in logs.
- Use appropriate SNS topic access policies.
- Review alarm thresholds regularly.
- Consider log retention and centralized monitoring requirements.

## 8. Future Improvements

- Create additional CPU, memory, and disk monitoring.
- Configure CloudWatch dashboards.
- Add application-level monitoring.
- Configure CloudTrail log retention policies.
- Consider CloudTrail log encryption and stronger log protection.
- Integrate monitoring with an incident-management process.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**AWS Region:** ap-south-1  
**Documentation Status:** In Progress