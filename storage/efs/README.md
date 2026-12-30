# Amazon EFS – Elastic File System

## 1. Overview

Amazon Elastic File System (EFS) is a fully managed, scalable network file storage service provided by AWS.

In this project, EFS provides shared file storage that can be accessed by multiple application EC2 instances.

Unlike EBS, which is attached to an EC2 instance, EFS can be mounted by multiple Linux instances simultaneously.

## 2. Architecture

```mermaid
flowchart TB
    subgraph VPC["enterprise-project-vpc"]
        subgraph AZA["Availability Zone A – ap-south-1a"]
            AppA[Application EC2 A]
            MountA[EFS Mount Target A]
        end

        subgraph AZB["Availability Zone B – ap-south-1b"]
            AppB[Application EC2 B]
            MountB[EFS Mount Target B]
        end

        EFS[(Amazon EFS File System)]

        AppA -->|NFS TCP 2049| MountA
        AppB -->|NFS TCP 2049| MountB
        MountA --> EFS
        MountB --> EFS
    end
```

## 3. EFS Configuration

| Configuration | Project Value |
|---|---|
| Service | Amazon EFS |
| File system | enterprise-project-efs |
| Region | ap-south-1 |
| VPC | enterprise-project-vpc |
| Encryption | Enabled |
| Mount targets | Private Subnet A and Private Subnet B |
| Network protocol | NFS |
| Port | TCP 2049 |
| Mount directory | `/efs` |
| Security Group | EFS Security Group |

## 4. Implementation Process

### Step 1 – Create the EFS file system

1. Open the AWS Management Console.
2. Search for **EFS**.
3. Open **Amazon Elastic File System**.
4. Select **Create file system**.
5. Choose the appropriate VPC.
6. Configure encryption at rest.
7. Create the file system.
8. Record its actual file system ID.

### Step 2 – Configure mount targets

1. Open the newly created EFS file system.
2. Open the **Network** section.
3. Select the appropriate VPC.
4. Configure mount targets in the two private Availability Zones.
5. Select the appropriate private subnets.
6. Attach the EFS Security Group.
7. Save the configuration.

Mount targets provide network access to EFS from the selected Availability Zones.

### Step 3 – Configure the EFS Security Group

Create or select the EFS Security Group.

Configure this inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| NFS | TCP | 2049 | Application Security Group |

This permits application instances associated with the Application Security Group to access EFS.

### Step 4 – Install EFS utilities

Connect to an application EC2 instance.

On Amazon Linux 2023:

```bash
sudo dnf install -y amazon-efs-utils
```

### Step 5 – Create the mount directory

```bash
sudo mkdir -p /efs
```

### Step 6 – Mount the EFS file system

Use the actual EFS file system ID:

```bash
sudo mount -t efs fs-XXXXXXXX:/ /efs
```

Replace `fs-XXXXXXXX` with the actual file system ID.

### Step 7 – Verify the mount

```bash
df -h
```

```bash
mount | grep efs
```

### Step 8 – Test shared file access

Create a test file:

```bash
sudo touch /efs/efs-test.txt
```

List the directory:

```bash
ls -l /efs
```

To verify shared access, mount the same EFS file system on the second application instance and check whether the test file is visible there.

## 5. EFS Security

The project uses the following controls:

- Encryption at rest enabled.
- Private subnet mount targets.
- NFS access restricted through the EFS Security Group.
- TCP port 2049 permitted only from the Application Security Group.

Additional production improvements:

- Use IAM authorization for EFS where appropriate.
- Consider encryption in transit.
- Configure backups using AWS Backup.
- Apply appropriate POSIX ownership and permissions.
- Monitor storage usage and client connections.

## 6. EFS Validation Checklist

- [ ] EFS file system created.
- [ ] Encryption enabled.
- [ ] Correct VPC selected.
- [ ] Mount targets configured in both intended Availability Zones.
- [ ] Mount targets use private subnets.
- [ ] EFS Security Group allows TCP 2049 from the Application Security Group.
- [ ] EFS utilities installed on application instances.
- [ ] EFS mounted at `/efs`.
- [ ] Test file created successfully.
- [ ] Test file accessible from the second application instance.

## 7. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| EFS mount fails | Incorrect file system ID | Verify the EFS ID |
| Connection timeout | Security Group blocks NFS | Check TCP 2049 |
| DNS resolution fails | Missing mount target or DNS issue | Inspect EFS network configuration |
| Mount command unavailable | EFS utilities missing | Install `amazon-efs-utils` |
| Permission denied | Linux ownership or permissions | Check directory permissions |
| File not visible on second instance | Different file system mounted | Verify both mount commands use the same EFS ID |

## 8. EFS vs EBS

| Feature | EFS | EBS |
|---|---|---|
| Storage type | Network file storage | Block storage |
| Shared access | Multiple EC2 instances | Normally one instance for standard filesystems |
| Availability | Regional file system with mount targets | Volume is AZ-specific |
| Protocol | NFS | Block device |
| Example mount point | `/efs` | `/data` |
| Primary use | Shared application files | Instance-attached storage |

## 9. Future Improvements

- Configure automated EFS backups.
- Enable encryption in transit.
- Configure lifecycle management.
- Test recovery procedures.
- Monitor performance and throughput.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**Service:** Amazon EFS  
**AWS Region:** ap-south-1