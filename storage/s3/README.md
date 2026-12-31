# Amazon S3 – Simple Storage Service

## 1. Overview

Amazon Simple Storage Service (S3) is a scalable object storage service provided by AWS.

It stores data as objects inside buckets and is commonly used for application files, static assets, backups, and data storage.

In this project, an S3 bucket was configured to store application-related files and backup-related objects.

## 2. S3 Architecture

```mermaid
flowchart TB
    Files[Application Files]
    Backup[Backup-Related Objects]

    subgraph S3["Amazon S3"]
        Bucket["enterprise-project-rushi-2026"]
        Versioning[Object Versioning]
        Encryption[SSE-S3 Encryption]
        Objects[Stored Objects]
    end

    Files --> Bucket
    Backup --> Bucket
    Bucket --> Objects
    Objects --> Versioning
    Objects --> Encryption
```

## 3. Bucket Configuration

| Configuration | Project Value |
|---|---|
| Service | Amazon S3 |
| Bucket name | enterprise-project-rushi-2026 |
| AWS Region | ap-south-1 |
| Object ownership | Bucket owner enforced |
| ACLs | Disabled |
| Block Public Access | Enabled |
| Versioning | Enabled |
| Encryption | SSE-S3 |

## 4. Implementation Process

### Step 1 – Create the S3 bucket

1. Open the AWS Management Console.
2. Search for **S3**.
3. Open Amazon S3.
4. Select **Create bucket**.
5. Enter a globally unique bucket name.
6. Select `ap-south-1` as the AWS Region.
7. Keep ACLs disabled using bucket-owner-enforced object ownership.
8. Keep all Block Public Access settings enabled.
9. Create the bucket.

### Step 2 – Enable versioning

1. Open the created bucket.
2. Navigate to the **Properties** tab.
3. Find **Bucket Versioning**.
4. Select **Edit**.
5. Enable versioning.
6. Save the changes.

Versioning preserves multiple versions of an object when it is overwritten or deleted.

### Step 3 – Configure encryption

1. Open the bucket's **Properties** tab.
2. Locate **Default encryption**.
3. Select **Edit**.
4. Choose server-side encryption with Amazon S3 managed keys (SSE-S3).
5. Save the configuration.

SSE-S3 encrypts objects at rest using keys managed by Amazon S3.

### Step 4 – Upload an application file

1. Open the bucket.
2. Select the **Objects** tab.
3. Choose **Upload**.
4. Select **Add files**.
5. Choose the application file, such as `index.html`.
6. Review the upload settings.
7. Select **Upload**.
8. Verify that the object appears in the bucket.

## 5. S3 Validation

### List bucket objects

Using the AWS CLI:

```bash
aws s3 ls s3://enterprise-project-rushi-2026/
```

### Upload an object

```bash
aws s3 cp index.html s3://enterprise-project-rushi-2026/
```

### Download an object

```bash
aws s3 cp s3://enterprise-project-rushi-2026/index.html ./downloaded-index.html
```

### List bucket versioning

```bash
aws s3api get-bucket-versioning \
  --bucket enterprise-project-rushi-2026
```

### Check bucket encryption

```bash
aws s3api get-bucket-encryption \
  --bucket enterprise-project-rushi-2026
```

These AWS CLI commands require an appropriately configured AWS identity and permissions.

## 6. S3 Security

The project uses the following security controls:

### Block Public Access

All S3 Block Public Access settings are enabled to prevent unintended public access.

### Bucket Owner Enforced

ACLs are disabled and bucket ownership is enforced.

### Versioning

Object versioning helps recover earlier versions of files after accidental overwrites.

### SSE-S3

Server-side encryption protects stored objects at rest.

### Additional production recommendations

- Apply least-privilege IAM policies.
- Enable access logging where required.
- Configure lifecycle rules.
- Consider cross-region replication for disaster recovery.
- Use S3 VPC endpoints when private VPC access is required.
- Avoid storing credentials and private keys in S3 without appropriate controls.

## 7. S3 Validation Checklist

- [ ] Bucket created successfully.
- [ ] Bucket is in ap-south-1.
- [ ] Bucket name is correct.
- [ ] ACLs are disabled.
- [ ] Block Public Access is enabled.
- [ ] Versioning is enabled.
- [ ] SSE-S3 encryption is enabled.
- [ ] Application file uploaded successfully.
- [ ] Uploaded object is visible.
- [ ] Authorized CLI access works.

## 8. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| Bucket creation fails | Bucket name already exists | Choose a globally unique name |
| Upload denied | Missing IAM permissions | Check S3 permissions |
| Object not visible | Wrong bucket or prefix | Verify bucket and object path |
| CLI access denied | Incorrect identity or policy | Check `aws sts get-caller-identity` and IAM permissions |
| Versioning not working | Versioning not enabled | Inspect bucket Properties |
| Encryption setting incorrect | Default encryption configuration | Inspect bucket Properties |

## 9. Storage Services Comparison

| Feature | S3 | EBS | EFS |
|---|---|---|---|
| Storage type | Object | Block | File |
| Access method | API/HTTP | EC2 attachment | NFS |
| Shared access | Multiple clients | Normally one instance for standard filesystems | Multiple instances |
| Main purpose | Objects and files | EC2 storage | Shared application files |
| Example | Application assets | `/data` | `/efs` |

## 10. Future Improvements

- Configure lifecycle policies to reduce storage costs.
- Configure automated backup and recovery processes.
- Consider replication for disaster recovery.
- Implement least-privilege access policies.
- Monitor bucket access and object activity.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**Service:** Amazon S3  
**AWS Region:** ap-south-1
