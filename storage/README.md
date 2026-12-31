# AWS Storage – EBS, EFS and S3

## 1. Overview

This document explains the storage architecture used in the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment project.

The project uses three AWS storage services:

- Amazon Elastic Block Store (EBS)
- Amazon Elastic File System (EFS)
- Amazon Simple Storage Service (S3)

Each service provides a different storage capability.

| Service | Storage Type | Primary Purpose |
|---|---|---|
| Amazon EBS | Block storage | Storage attached to an EC2 instance |
| Amazon EFS | Shared file storage | Shared files accessible by multiple EC2 instances |
| Amazon S3 | Object storage | Application files and backup-related objects |

## 2. Storage Architecture Diagram

```mermaid id="h4m8k2"
flowchart TB
    subgraph VPC["enterprise-project-vpc"]
        subgraph AZA["Availability Zone – ap-south-1a"]
            AppA[Application EC2 A]
            EBS[(EBS Volume)]
            AppA --- EBS
        end

        subgraph AZB["Availability Zone – ap-south-1b"]
            AppB[Application EC2 B]
        end

        EFS[(Amazon EFS)]
        AppA -->|NFS 2049| EFS
        AppB -->|NFS 2049| EFS
    end

    S3[(Amazon S3 Bucket)]

    AppA -. Application files and backup-related objects .-> S3
    AppB -. Application files and backup-related objects .-> S3
```

## 3. Amazon EBS – Elastic Block Store

### Overview

Amazon EBS provides persistent block-level storage for EC2 instances.

An EBS volume can be attached to an EC2 instance and used as an additional storage device.

### Project Configuration

| Setting | Value |
|---|---|
| Volume type | gp3 |
| Volume size | 5 GiB |
| Encryption | Enabled |
| Attachment | Application EC2 instance |
| Device | Configured as an additional block device |

### EBS Architecture

```mermaid id="q7p3mx"
flowchart TB
    EC2[Application EC2 Instance]
    OS[Root Volume]
    EBS[(Additional EBS Volume)]
    Mount[Linux Mount Point – /data]

    EC2 --> OS
    EC2 --> EBS
    EBS --> Mount
```

### EBS Implementation

The additional EBS volume is attached to an application EC2 instance.

On Linux, a newly attached volume must be identified, formatted if appropriate, and mounted before it can be used as a filesystem.

Example inspection command:

```bash
lsblk
```

Example filesystem inspection:

```bash
df -h
```

Example mount-point inspection:

```bash
mount | grep /data
```

**Important:** Device names shown by AWS and Linux may differ. Always identify the correct device before formatting it. Formatting an existing volume can destroy its data.

### EBS Use Cases

- Application data.
- Persistent block storage.
- Additional filesystem capacity.
- Workloads requiring low-latency block storage.

## 4. Amazon EFS – Elastic File System

### Overview

Amazon EFS provides managed shared file storage that can be mounted by multiple Linux EC2 instances.

Unlike a typical EBS volume, EFS can be accessed concurrently by multiple instances through the network.

### Project Configuration

| Setting | Value |
|---|---|
| Service | Amazon EFS |
| File system | enterprise-project-efs |
| Encryption | Enabled |
| Network | enterprise-project-vpc |
| Mount targets | Private Subnet A and Private Subnet B |
| Protocol | NFS |
| Port | TCP 2049 |
| Security Group | EFS Security Group |

### EFS Architecture

```mermaid id="b2n7wv"
flowchart TB
    subgraph VPC["enterprise-project-vpc"]
        subgraph AZA["Availability Zone A"]
            AppA[Application EC2 A]
            MountA[EFS Mount Target A]
        end

        subgraph AZB["Availability Zone B"]
            AppB[Application EC2 B]
            MountB[EFS Mount Target B]
        end

        EFS[(Amazon EFS File System)]

        AppA -->|NFS 2049| MountA
        AppB -->|NFS 2049| MountB
        MountA --> EFS
        MountB --> EFS
    end
```

### EFS Connectivity

Application instances connect to EFS using NFS over TCP port 2049.

The EFS Security Group permits inbound NFS traffic from the Application Security Group.

### EFS Mounting

The following is an example of a Linux mount command:

```bash
sudo mkdir -p /efs
```

```bash
sudo mount -t efs fs-XXXXXXXX:/ /efs
```

Replace `fs-XXXXXXXX` with the actual EFS file system ID.

### EFS Validation

Check mounted filesystems:

```bash
df -h
```

Check the mount:

```bash
mount | grep efs
```

Create a test file:

```bash
sudo touch /efs/test-file.txt
```

Check the file:

```bash
ls -l /efs
```

### EFS Use Cases

- Shared application files.
- Shared content across EC2 instances.
- Common directories.
- Linux workloads requiring network file storage.

## 5. Amazon S3 – Simple Storage Service

### Overview

Amazon S3 is an object storage service used to store files as objects inside buckets.

The project uses an S3 bucket for application files and backup-related objects.

### Project Configuration

| Setting | Value |
|---|---|
| Bucket | enterprise-project-rushi-2026 |
| AWS Region | ap-south-1 |
| Object ownership | ACLs disabled |
| Block Public Access | Enabled |
| Versioning | Enabled |
| Encryption | SSE-S3 |

### S3 Architecture

```mermaid id="m3k8vp"
flowchart TB
    Application[Application Files]
    Backup[Backup-Related Objects]

    subgraph S3["Amazon S3"]
        Bucket[enterprise-project-rushi-2026]
        Versioning[Object Versioning]
        Encryption[SSE-S3 Encryption]
    end

    Application --> Bucket
    Backup --> Bucket
    Bucket --> Versioning
    Bucket --> Encryption
```

### S3 Features Used

**Block Public Access**

Prevents public access through the configured S3 public-access controls.

**Versioning**

Maintains multiple versions of objects when they are overwritten or deleted.

**SSE-S3**

Provides server-side encryption using Amazon S3-managed encryption keys.

**ACLs Disabled**

Bucket ownership settings use bucket-owner-enforced object ownership, disabling object ACLs.

### S3 Validation

Check bucket contents using the AWS CLI:

```bash
aws s3 ls s3://enterprise-project-rushi-2026/
```

Upload a sample file:

```bash
aws s3 cp index.html s3://enterprise-project-rushi-2026/
```

List uploaded objects:

```bash
aws s3 ls s3://enterprise-project-rushi-2026/
```

These commands require an appropriately configured AWS identity and permissions.

### S3 Use Cases

- Application files.
- Static assets.
- Backup-related objects.
- Versioned object storage.

## 6. Comparing EBS, EFS and S3

| Feature | EBS | EFS | S3 |
|---|---|---|---|
| Storage type | Block | File | Object |
| Primary access | Attached EC2 volume | NFS | API/HTTP |
| Shared access | Generally one instance at a time for standard filesystems | Multiple instances | Multiple clients |
| Typical use | EC2 filesystem | Shared Linux files | Files and objects |
| Network access | Attached to EC2 in same AZ | VPC network | AWS service endpoint/API |

## 7. Storage Security

The project uses these storage controls:

- EBS encryption enabled.
- EFS encryption enabled.
- EFS network access restricted through Security Groups.
- S3 Block Public Access enabled.
- S3 versioning enabled.
- S3 server-side encryption using SSE-S3.
- RDS storage encryption enabled.

Never store private keys, passwords, database credentials, or other secrets in publicly accessible storage or GitHub repositories.

## 8. Storage Validation Checklist

### EBS
- [ ] EBS volume exists.
- [ ] Volume size is correct.
- [ ] Volume type is gp3.
- [ ] Encryption is enabled.
- [ ] Volume is attached to the intended EC2 instance.
- [ ] Correct Linux device is identified.
- [ ] Filesystem is mounted at the intended location.

### EFS
- [ ] EFS file system exists.
- [ ] Encryption is enabled.
- [ ] Mount targets exist in the intended Availability Zones.
- [ ] EFS Security Group permits NFS 2049 from the Application Security Group.
- [ ] EFS is mounted on the application instances.
- [ ] Test file can be created and accessed.

### S3
- [ ] Application S3 bucket exists.
- [ ] Block Public Access is enabled.
- [ ] ACLs are disabled.
- [ ] Versioning is enabled.
- [ ] SSE-S3 encryption is enabled.
- [ ] Sample object has been uploaded.
- [ ] Object listing works with authorized access.

## 9. Possible Production Improvements

The following are possible future improvements, not claims about the current implementation:

- Configure AWS Backup for centralized backup management.
- Define S3 lifecycle policies.
- Enable S3 replication where required.
- Configure EBS snapshot schedules.
- Test EFS recovery and backup procedures.
- Use IAM policies to restrict storage access.
- Consider S3 VPC endpoints for private access from the VPC.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**AWS Region:** ap-south-1  
**Documentation Status:** In Progress
