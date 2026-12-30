# AWS CloudTrail – Account Activity and Auditing

## 1. Overview

AWS CloudTrail is a monitoring and auditing service that records activity within an AWS account.

It captures API activity performed through:

- AWS Management Console
- AWS Command Line Interface (CLI)
- AWS SDKs
- AWS services

In this project, CloudTrail is configured to record management events and deliver log files to a dedicated Amazon S3 bucket.

## 2. CloudTrail Architecture

```mermaid
flowchart TB
    Admin[Administrator]
    IAM[IAM User or Role]
    Console[AWS Console / CLI / SDK]

    subgraph AWS["AWS Account"]
        Trail[AWS CloudTrail]
        Events[Management Events]
    end

    S3[(Dedicated S3 Logging Bucket)]

    Admin --> Console
    IAM --> Console
    Console --> Events
    Events --> Trail
    Trail -->|Deliver Audit Logs| S3
```

## 3. Project Configuration

| Configuration | Project Setting |
|---|---|
| Service | AWS CloudTrail |
| Trail name | enterprise-project-trail |
| AWS Region | ap-south-1 |
| Multi-region trail | Enabled |
| Management events | Read and write |
| Log file validation | Enabled |
| Log destination | Amazon S3 |
| S3 logging bucket | enterprise-project-cloudtrail-yash-2026-11 |
| SSE-KMS | Not enabled during initial setup |

## 4. Implementation Process

### Step 1 – Open CloudTrail

1. Sign in to the AWS Management Console.
2. Search for **CloudTrail**.
3. Open AWS CloudTrail.
4. Select **Trails**.
5. Review the existing trail or create a new trail.

### Step 2 – Configure the trail

1. Select **Create trail** if a trail does not already exist.
2. Enter `enterprise-project-trail` as the trail name.
3. Configure the trail to apply to all AWS Regions.
4. Select the option to enable log file validation.
5. Continue to the storage configuration.

### Step 3 – Configure S3 log storage

1. Choose an existing dedicated logging bucket or create a new one.
2. Use the bucket `enterprise-project-cloudtrail-yash-2026-11` if it matches the existing configuration.
3. Review the bucket permissions.
4. Ensure CloudTrail can deliver logs to the bucket.
5. Save the configuration.

### Step 4 – Configure management events

Enable management event logging for:

- Read events
- Write events

Management events help record control-plane operations such as resource creation, modification, and deletion.

### Step 5 – Create the trail

1. Review the trail configuration.
2. Confirm the S3 destination.
3. Confirm multi-region logging.
4. Confirm log file validation.
5. Create the trail.
6. Verify that logging is enabled.

## 5. CloudTrail Event Types

| Event Type | Description | Example |
|---|---|---|
| Read management event | Records read-oriented API activity | DescribeInstances |
| Write management event | Records changes to AWS resources | RunInstances |
| Data event | Records supported data-plane activity | S3 object-level operations |

**Project scope:** The documented implementation enables read and write management events. Do not assume S3 object-level data events are enabled unless separately configured.

## 6. CloudTrail Event Flow

```mermaid
sequenceDiagram
    participant User as AWS User
    participant AWS as AWS Service
    participant CT as CloudTrail
    participant S3 as S3 Logging Bucket

    User->>AWS: Perform API operation
    AWS->>CT: Record management event
    CT->>S3: Deliver log file
    User->>CT: Review Event History
    CT-->>User: Display recorded events
```

## 7. Log File Validation

CloudTrail log file validation helps verify the integrity of delivered log files.

When enabled, CloudTrail delivers digest files that can be used to validate log file integrity.

This provides an additional layer of confidence when reviewing audit records.

## 8. Validation Process

### Verify trail status

1. Open AWS CloudTrail.
2. Select **Trails**.
3. Open `enterprise-project-trail`.
4. Confirm that logging is enabled.
5. Review the configured S3 bucket.
6. Verify multi-region configuration.

### Verify Event History

1. Open CloudTrail.
2. Select **Event history**.
3. Select a suitable time range.
4. Review recent management events.
5. Open an event to inspect its details.

### Verify S3 log delivery

1. Open Amazon S3.
2. Open `enterprise-project-cloudtrail-yash-2026-11`.
3. Inspect the objects and prefixes.
4. Look for CloudTrail log files and digest files.

Log delivery may take time after an event occurs.

## 9. Validation Checklist

- [ ] CloudTrail trail created.
- [ ] Trail name is correct.
- [ ] Multi-region logging enabled.
- [ ] Read management events enabled.
- [ ] Write management events enabled.
- [ ] Log file validation enabled.
- [ ] Dedicated S3 bucket configured.
- [ ] Trail logging enabled.
- [ ] Events visible in Event history.
- [ ] Log files delivered to S3.

## 10. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| No events visible | Incorrect time range or region | Review Event history filters |
| Logs not delivered | S3 bucket permissions issue | Inspect bucket policy |
| Trail not logging | Logging disabled | Check trail status |
| S3 bucket unavailable | Incorrect bucket configuration | Verify bucket name and region |
| No data events | Data event selectors not configured | Review event selectors |
| Validation fails | Missing or altered log files | Inspect digest and validation process |

## 11. Security Best Practices

- Restrict access to CloudTrail logs.
- Keep logging buckets private.
- Enable appropriate S3 encryption.
- Prevent unauthorized modification or deletion of audit logs.
- Apply appropriate lifecycle and retention policies.
- Use least-privilege IAM permissions.
- Consider additional log protection for production environments.

## 12. Future Improvements

- Configure S3 lifecycle policies.
- Consider SSE-KMS encryption.
- Enable relevant data events.
- Configure centralized multi-account logging.
- Integrate CloudTrail with CloudWatch Logs.
- Consider AWS CloudTrail Lake for advanced event analysis.
- Establish an audit-log retention and recovery strategy.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**Service:** AWS CloudTrail  
**AWS Region:** ap-south-1