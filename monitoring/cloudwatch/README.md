# Amazon CloudWatch and SNS – Monitoring and Notifications

## 1. Overview

Amazon CloudWatch is an AWS monitoring service used to collect metrics, create alarms, and monitor AWS infrastructure.

Amazon Simple Notification Service (SNS) is a messaging service used to deliver notifications to subscribed endpoints.

In this project, CloudWatch monitors EC2 CPU utilization and SNS provides email notifications associated with alarm events.

## 2. Monitoring Architecture

```mermaid
flowchart TB
    EC2A[Application EC2 A]
    EC2B[Application EC2 B]
    CW[Amazon CloudWatch]
    Alarm[High CPU Alarm]
    SNS[enterprise-project-alerts]
    Email[Confirmed Email Subscription]

    EC2A -->|CPU Metrics| CW
    EC2B -->|CPU Metrics| CW
    CW --> Alarm
    Alarm -->|Notification Action| SNS
    SNS --> Email
```

## 3. CloudWatch Configuration

| Configuration | Project Setting |
|---|---|
| Service | Amazon CloudWatch |
| Alarm name | enterprise-project-high-cpu |
| Metric | CPUUtilization |
| Namespace | AWS/EC2 |
| Statistic | Average |
| Period | 5 minutes |
| Condition | Greater than 80% |
| Resource | Monitored EC2 instance |

## 4. CloudWatch Implementation

### Step 1 – Open CloudWatch

1. Sign in to the AWS Management Console.
2. Search for **CloudWatch**.
3. Open Amazon CloudWatch.
4. Select **Alarms → All alarms**.

### Step 2 – Create the alarm

1. Select **Create alarm**.
2. Choose **Select metric**.
3. Open **EC2 metrics**.
4. Select **Per-Instance Metrics**.
5. Locate the intended EC2 instance.
6. Select `CPUUtilization`.
7. Choose **Select metric**.

### Step 3 – Configure the metric

Configure:

| Setting | Value |
|---|---|
| Statistic | Average |
| Period | 5 minutes |
| Threshold type | Static |
| Condition | Greater than |
| Threshold | 80 |

Continue to the next configuration page.

### Step 4 – Configure notifications

1. Select the notification option for an alarm state.
2. Choose the existing SNS topic `enterprise-project-alerts`.
3. Review the notification configuration.
4. Continue to the next page.

### Step 5 – Name and create the alarm

1. Enter `enterprise-project-high-cpu`.
2. Review the metric and threshold.
3. Confirm the SNS notification action.
4. Create the alarm.

## 5. CloudWatch Alarm States

| State | Meaning |
|---|---|
| OK | Metric is within the configured threshold |
| ALARM | Metric has breached the configured threshold |
| INSUFFICIENT_DATA | Not enough metric data is available |

The alarm state depends on the metric data and evaluation configuration.

## 6. Amazon SNS Configuration

### Overview

Amazon SNS delivers messages from publishers to subscribed endpoints.

The project uses SNS to send email notifications when the CloudWatch alarm triggers its configured notification action.

### SNS Configuration

| Configuration | Project Setting |
|---|---|
| Service | Amazon SNS |
| Topic name | enterprise-project-alerts |
| Protocol | Email |
| Endpoint | Confirmed email subscription |

### SNS Implementation

1. Open the AWS Management Console.
2. Search for **Simple Notification Service**.
3. Open Amazon SNS.
4. Select **Topics**.
5. Open `enterprise-project-alerts`.
6. Review the subscription list.
7. Confirm that the email subscription is in the confirmed state.

An email subscription must be confirmed before SNS can deliver messages to it.

## 7. Notification Workflow

```mermaid
sequenceDiagram
    participant EC2 as EC2 Instance
    participant CW as CloudWatch
    participant Alarm as CloudWatch Alarm
    participant SNS as Amazon SNS
    participant User as Email Subscriber

    EC2->>CW: Publish CPU metrics
    CW->>Alarm: Evaluate CPU threshold
    Alarm->>SNS: Send notification
    SNS->>User: Deliver email notification
```

## 8. Validation and Testing

### Check alarm status

1. Open CloudWatch.
2. Select **Alarms → All alarms**.
3. Find `enterprise-project-high-cpu`.
4. Review its current state.

### Check SNS subscription

1. Open Amazon SNS.
2. Select **Topics**.
3. Open `enterprise-project-alerts`.
4. Review the subscription status.

### Test notification delivery

Use a controlled test where possible:

- Verify that the alarm has the correct SNS action.
- Confirm the subscription is active.
- Use CloudWatch's alarm test or state-setting functionality if available and appropriate.
- Check the subscribed email inbox.

Do not assume that an alarm notification was delivered merely because the alarm exists.

## 9. Validation Checklist

### CloudWatch

- [ ] CloudWatch alarm created.
- [ ] Correct EC2 instance selected.
- [ ] CPUUtilization metric selected.
- [ ] Average statistic configured.
- [ ] Five-minute period configured.
- [ ] Threshold configured above 80%.
- [ ] Alarm state visible.
- [ ] SNS notification action configured.

### SNS

- [ ] SNS topic created.
- [ ] Email subscription configured.
- [ ] Email subscription confirmed.
- [ ] Correct SNS topic attached to the alarm.
- [ ] Notification delivery tested.

## 10. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| Alarm shows INSUFFICIENT_DATA | Missing or delayed metrics | Inspect metric data |
| Alarm does not trigger | Threshold or evaluation settings incorrect | Review alarm configuration |
| Email not received | Subscription unconfirmed | Check SNS subscription status |
| SNS notification not sent | Incorrect alarm action | Inspect alarm notification actions |
| Wrong instance monitored | Incorrect metric selection | Verify EC2 instance ID |
| Alarm remains in OK | CPU has not crossed threshold | Review metric graph |

## 11. Security and Best Practices

- Use least-privilege IAM permissions.
- Protect SNS topics with appropriate access policies.
- Monitor important EC2 resources.
- Use meaningful alarm names.
- Review notification subscriptions periodically.
- Avoid unnecessary high-frequency alarms.
- Consider CloudWatch dashboards for centralized visibility.

## 12. Future Improvements

- Configure memory monitoring using the CloudWatch Agent.
- Add disk utilization monitoring.
- Create application health alarms.
- Build CloudWatch dashboards.
- Add alarms for ALB target health.
- Develop an incident-response workflow.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**Services:** Amazon CloudWatch and Amazon SNS  
**AWS Region:** ap-south-1