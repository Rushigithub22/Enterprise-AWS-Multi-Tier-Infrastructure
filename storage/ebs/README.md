# Amazon EBS – Elastic Block Store

## 1. Overview

Amazon Elastic Block Store (EBS) provides persistent block-level storage for Amazon EC2 instances.

In this project, an additional EBS volume is attached to an application EC2 instance to provide storage separate from the root volume.

## 2. Architecture

```mermaid
flowchart TB
    EC2[Application EC2 Instance]
    Root[(Root EBS Volume)]
    Data[(Additional EBS Volume)]
    Mount["Linux Mount Point: /data"]

    EC2 --> Root
    EC2 --> Data
    Data --> Mount
```

## 3. EBS Configuration

| Configuration | Project Value |
|---|---|
| Service | Amazon EBS |
| Volume type | General Purpose SSD (gp3) |
| Capacity | 5 GiB |
| Encryption | Enabled |
| Attachment | Application EC2 instance |
| AWS device name | Configured as `/dev/sdf` |
| Intended Linux mount point | `/data` |

**Note:** On Nitro-based EC2 instances, the Linux device name may appear as `/dev/nvme1n1` rather than `/dev/sdf`. The actual device must be identified on the instance.

## 4. Implementation Process

### Step 1 – Create the EBS volume

1. Open the AWS Management Console.
2. Search for **EC2**.
3. Open **Elastic Block Store → Volumes**.
4. Select **Create volume**.
5. Select `gp3` as the volume type.
6. Enter `5 GiB` as the size.
7. Select the Availability Zone of the intended EC2 instance.
8. Enable encryption.
9. Review the configuration.
10. Create the volume.

### Step 2 – Attach the volume

1. Select the newly created EBS volume.
2. Choose **Actions → Attach volume**.
3. Select the intended application EC2 instance.
4. Specify the device name `/dev/sdf`.
5. Select **Attach volume**.
6. Wait until the volume shows the `In-use` state.

**Important:** An EBS volume must be in the same Availability Zone as the EC2 instance to which it is attached.

### Step 3 – Identify the Linux device

Connect to the EC2 instance and run:

```bash
lsblk
```

Inspect filesystem information:

```bash
sudo blkid
```

Identify the newly attached volume by checking its size and existing filesystem information.

Do not assume that `/dev/nvme1n1` is always the correct device.

### Step 4 – Create a filesystem if required

Only if the volume is confirmed to be a new, empty volume with no filesystem, create one.

Example:

```bash
sudo mkfs -t xfs /dev/nvme1n1
```

**Warning:** Formatting destroys existing filesystem data. Never run this command on a device containing data you need to preserve.

### Step 5 – Create a mount directory

```bash
sudo mkdir -p /data
```

### Step 6 – Mount the volume

```bash
sudo mount /dev/nvme1n1 /data
```

Use the actual verified device name in place of the example.

### Step 7 – Verify the mount

```bash
df -h
```

```bash
lsblk
```

```bash
mount | grep /data
```

### Step 8 – Test storage access

```bash
sudo touch /data/ebs-test.txt
```

```bash
ls -l /data
```

If the test file appears, basic filesystem write access is working.

## 5. EBS Security and Reliability

- Enable EBS encryption.
- Restrict EC2 access through Security Groups and IAM permissions.
- Take EBS snapshots when backups are required.
- Monitor volume performance and usage.
- Avoid formatting or deleting volumes without confirming their contents.
- Consider automated backup policies for production workloads.

## 6. EBS Validation Checklist

- [ ] Volume created successfully.
- [ ] Volume type is gp3.
- [ ] Volume capacity is 5 GiB.
- [ ] Encryption is enabled.
- [ ] Volume is in the same Availability Zone as the target EC2 instance.
- [ ] Volume is attached successfully.
- [ ] Linux device is correctly identified.
- [ ] Filesystem exists.
- [ ] Volume is mounted at `/data`.
- [ ] Test file can be created.

## 7. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| Volume not visible | Attachment or device issue | Run `lsblk` |
| Mount fails | Incorrect device or filesystem | Run `blkid` |
| Permission denied | Linux ownership or permissions | Check `ls -ld /data` |
| Volume unavailable | AZ mismatch or attachment state | Inspect EC2 volume details |
| Data disappears after reboot | Mount not configured persistently | Review `/etc/fstab` |

For persistent mounting, use the filesystem UUID in `/etc/fstab` rather than relying on an unstable device name. Test the configuration carefully before rebooting.

## 8. Future Improvements

- Configure scheduled EBS snapshots.
- Use AWS Backup for centralized backup management.
- Monitor volume performance through CloudWatch.
- Document recovery and restore procedures.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**Service:** Amazon EBS  
**AWS Region:** ap-south-1