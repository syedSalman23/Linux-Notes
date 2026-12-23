
# Linux Storage Management in DevOps and AWS EBS

## 1. Introduction

Storage management is an important responsibility for DevOps engineers.

Applications need storage for:

- Application files
- Database data
- Log files
- Docker images and containers
- Backup files
- Temporary files
- Monitoring data

In cloud environments, storage must be monitored, maintained, and expanded when required.

Common responsibilities include:

1. Monitoring disk usage.
2. Identifying storage problems.
3. Expanding storage capacity.
4. Managing filesystem mounts.
5. Monitoring disk performance.
6. Managing backups and snapshots.
7. Preventing storage-related application failures.

---

## 2. What Is AWS EBS?

EBS stands for Elastic Block Store.

Amazon EBS provides block storage volumes that can be attached to EC2 instances.

Think of an EBS volume as a virtual disk connected to an EC2 instance.

Example:

```text
AWS Cloud
    |
    v
EC2 Instance
    |
    +----------------+
    |                |
    v                v
Root EBS Volume   Additional EBS Volume
20 GB             100 GB
    |                |
    v                v
Operating System  Application Data
```

The root volume usually contains the operating system.

An additional EBS volume can be used for:
- Application data
- Database storage
- Logs
- Backup staging
- Other persistent application files

Important:

An EBS volume is separate from the EC2 instance's RAM.

EBS provides block storage, not application-level file sharing.

---

## 3. What Is Block Storage?

Block storage divides data into fixed-size blocks that can be accessed and managed by an operating system.

The operating system sees an attached block volume as a storage device.

Examples:
- AWS EBS
- Physical SSDs
- Virtual disks

The Linux operating system can create partitions and filesystems on these devices.

Example:

```text
AWS EBS Volume
      |
      v
Linux Block Device
      |
      v
Partition
      |
      v
Filesystem (ext4)
      |
      v
Mount Point (/data)
      |
      v
Application Files
```

A filesystem can also be created directly on a block device without using a partition.

---

## 4. EBS and Other AWS Storage Services

AWS provides different storage services for different requirements.

| Service | Storage Type | Common Use |
|---|---|---|
| EBS | Block storage | EC2 operating system and application disks |
| EFS | Shared file storage | Shared files across supported compute resources |
| S3 | Object storage | Backups, images, documents, and data archives |
| Instance Store | Temporary block storage | Temporary data on supported EC2 instances |

### EBS

Used as a block device attached to an EC2 instance.

### EFS

Provides shared file storage that can be accessed by multiple supported compute instances.

### S3

Stores objects in buckets. It is not a normal block device that you format with ext4.

### Instance Store

Provides storage physically associated with the host running an EC2 instance.

It is generally temporary and should not be used as the only storage location for important persistent data.

Important:

Choose the storage service based on the application's requirements.

EBS, EFS, and S3 are not interchangeable.

---

## 5. Common AWS EBS Volume Types

EBS offers different volume types for different workloads.

Common categories include:

### General Purpose SSD

General Purpose SSD volumes are commonly used for:
- Application servers
- Root volumes
- General-purpose workloads
- Development and test environments

Examples include gp3 and gp2.

### Provisioned IOPS SSD

Provisioned IOPS volumes are designed for workloads that need more controlled high-performance storage.

Examples include io2 and io1.

Common use cases:
- High-performance databases
- I/O-intensive applications
- Critical transactional workloads

### Throughput Optimized HDD

Throughput Optimized HDD is designed for frequently accessed, throughput-oriented workloads.

Example: st1.

### Cold HDD

Cold HDD is designed for less frequently accessed, throughput-oriented workloads.

Example: sc1.

### Storage type summary

| Volume Category | Example | Common Use |
|---|---|---|
| General Purpose SSD | gp3, gp2 | General application storage |
| Provisioned IOPS SSD | io2, io1 | I/O-intensive workloads |
| Throughput Optimized HDD | st1 | Throughput-oriented workloads |
| Cold HDD | sc1 | Less frequently accessed data |

Note:

Not every volume type is suitable for every EC2 instance or use case. Check the current AWS documentation when selecting a production volume.

---

## 6. Attach an EBS Volume to an EC2 Instance

Scenario:

You have an Ubuntu EC2 instance.

You need an additional 50 GB disk to store application data.

### Step 1: Create an EBS volume

In the AWS Console:

1. Open EC2.
2. Navigate to Elastic Block Store.
3. Select Volumes.
4. Select Create volume.
5. Choose the required volume type.
6. Set the volume size to 50 GB.
7. Select the Availability Zone of the EC2 instance.
8. Create the volume.

Important:

An EBS volume normally needs to be in the same Availability Zone as the EC2 instance to which it is attached.

### Step 2: Attach the EBS volume

1. Select the newly created EBS volume.
2. Choose Actions.
3. Select Attach volume.
4. Select the intended EC2 instance.
5. Complete the attachment.

### Step 3: Connect to Ubuntu

```bash
ssh -i my-key.pem ubuntu@EC2_PUBLIC_IP
```

Replace:
- `my-key.pem` with your private key path.
- `EC2_PUBLIC_IP` with the actual public IP or DNS name.

### Step 4: Identify the new disk

```bash
lsblk
```

Example output:

```text
NAME          SIZE TYPE MOUNTPOINTS
nvme0n1        20G disk
├─nvme0n1p1    19G part /
└─nvme0n1p2     1G part /boot
nvme1n1        50G disk
```

The new volume is shown as `nvme1n1` in this example.

Actual device names depend on the EC2 instance type and operating system.

### Step 5: Check filesystem information

```bash
lsblk -f
```

Check whether the new disk already contains a filesystem or partition.

Important:

Do not format a disk just because it has been newly attached to an instance.

First confirm that it is the correct volume and that any existing data can be preserved or intentionally replaced.

---

## 7. Prepare an EBS Volume for Application Storage

Scenario:

You have attached an empty 50 GB EBS volume.

You want to use it for application data at `/data`.

For this example, assume:

- Device: `/dev/nvme1n1`
- New disk: 50 GB
- Filesystem: ext4
- Mount point: `/data`

These are example values. Verify your actual device layout before running any command.

### Step 1: Identify the disk

```bash
lsblk -f
```

Confirm that the intended device is empty and contains no required data.

### Step 2: Create a partition

If your storage design requires a partition, you can use a partitioning tool.

For example:

```bash
sudo fdisk /dev/nvme1n1
```

Create a suitable partition and write the partition table only after verifying the target.

For this example, assume the resulting partition is:

```text
/dev/nvme1n1p1
```

### Step 3: Verify the partition

```bash
lsblk
```

### Step 4: Create an ext4 filesystem

Only after confirming the partition is new and safe to format:

```bash
sudo mkfs.ext4 /dev/nvme1n1p1
```

This operation creates a new filesystem and can destroy existing data on the selected partition.

### Step 5: Create a mount point

```bash
sudo mkdir -p /data
```

### Step 6: Get the filesystem UUID

```bash
sudo blkid
```

Copy the UUID of the correct partition.

### Step 7: Mount the filesystem

```bash
sudo mount UUID=YOUR-UUID /data
```

Replace `YOUR-UUID` with the actual UUID.

### Step 8: Verify the mount

```bash
findmnt /data
```

Check storage usage:

```bash
df -hT /data
```

The EBS volume is now accessible through `/data`.

### Step 9: Test file access

```bash
sudo touch /data/test-file.txt
ls -l /data
```

This tests basic write access.

Application users may require appropriate ownership and permissions before they can write to this directory.

---

## 8. Configure EBS Mounting After Reboot

A filesystem mounted manually may not be mounted automatically after a reboot.

To make the mount persistent, configure `/etc/fstab`.

### Step 1: Back up fstab

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
```

### Step 2: Edit fstab

```bash
sudo nano /etc/fstab
```

Add an entry using the actual UUID:

```text
UUID=YOUR-UUID  /data  ext4  defaults,nofail  0  2
```

Explanation:

- UUID: Identifies the filesystem.
- `/data`: Mount point.
- `ext4`: Filesystem type.
- `defaults,nofail`: Mount options.
- `0`: Dump setting.
- `2`: Filesystem check order for a typical ext filesystem.

Use `nofail` only when the volume is genuinely optional during boot.

For critical application storage, ensure that the application does not start and write into the underlying mount-point directory when the required volume is unavailable.

### Step 3: Reload systemd

```bash
sudo systemctl daemon-reload
```

### Step 4: Verify fstab

```bash
sudo findmnt --verify --verbose
```

### Step 5: Test mounting

```bash
sudo mount -a
```

### Step 6: Verify

```bash
findmnt /data
df -hT /data
```

Reboot testing should only be performed after validating the configuration and confirming that the instance can safely be restarted.

---

## 9. Expand an EBS Volume

One important DevOps task is increasing storage capacity when an application needs more disk space.

Scenario:

Your EC2 instance has an EBS volume of 50 GB.

The application needs additional storage.

You decide to increase the volume to 100 GB.

The expansion process has multiple layers:

```text
AWS EBS Volume
      |
      v
Linux Block Device
      |
      v
Partition (if present)
      |
      v
LVM (if used)
      |
      v
Filesystem
      |
      v
Application Mount Point
```

You must expand each applicable layer.

### Step 1: Modify the EBS volume

In the AWS Console:

1. Open EC2.
2. Navigate to Volumes.
3. Select the required EBS volume.
4. Choose Modify volume.
5. Change the size from 50 GB to 100 GB.
6. Review the change.
7. Submit the modification.

Wait until the volume modification has progressed sufficiently for the new capacity to be available.

Check the modification state in the AWS Console.

### Step 2: Verify the new disk size in Linux

```bash
lsblk
```

You should see the expanded block-device size when the change is available to the operating system.

Example:

```text
NAME        SIZE TYPE MOUNTPOINTS
nvme1n1     100G disk
```

The example assumes that the additional volume is a whole 100 GB disk.

### Step 3: Identify the storage layout

```bash
lsblk -f
```

Check whether the filesystem is:

- Directly on the disk.
- On a partition.
- On an LVM Logical Volume.

The next commands depend on this layout.

---

## 10. Expand a Partition and ext4 Filesystem

Suppose the device layout is:

```text
Disk: /dev/nvme1n1       100 GB
Partition: /dev/nvme1n1p1 50 GB
Filesystem: ext4
Mount Point: /data
```

The disk has been expanded, but its partition and filesystem have not yet used the additional space.

### Step 1: Verify the layout

```bash
lsblk -f
```

### Step 2: Install growpart if required

On Ubuntu, `growpart` is provided by the `cloud-guest-utils` package.

```bash
sudo apt update
sudo apt install cloud-guest-utils
```

### Step 3: Expand the partition

```bash
sudo growpart /dev/nvme1n1 1
```

Explanation:

- `/dev/nvme1n1`: Disk device.
- `1`: Partition number.

This example expands partition 1 to use available disk space.

Do not use these example device names without verifying your actual layout.

### Step 4: Verify the partition size

```bash
lsblk
```

### Step 5: Expand the ext4 filesystem

```bash
sudo resize2fs /dev/nvme1n1p1
```

### Step 6: Verify filesystem capacity

```bash
df -hT /data
```

The filesystem should now be able to use the additional capacity.

Important:

Do not run `growpart` if the filesystem is directly on the whole disk without a partition table.

For XFS, expand the partition first if required, then use `xfs_growfs` on the mounted filesystem.

---

## 11. Expand an EBS Volume Using LVM

Suppose the storage layout is:

```text
EBS Volume
     |
     v
Partition
     |
     v
Physical Volume (PV)
     |
     v
Volume Group (VG)
     |
     v
Logical Volume (LV)
     |
     v
Filesystem
     |
     v
/app
```

The EBS volume has been expanded.

You must make the additional capacity available to LVM.

### Step 1: Check block devices

```bash
lsblk
```

### Step 2: Expand the partition if the PV is on a partition

For example:

```bash
sudo growpart /dev/nvme1n1 1
```

Only do this if partition 1 is the PV device and the underlying disk has been expanded.

### Step 3: Resize the Physical Volume

```bash
sudo pvresize /dev/nvme1n1p1
```

Replace the device with the actual PV device.

### Step 4: Check Volume Group free space

```bash
sudo vgs
```

The additional capacity should now be available in the Volume Group.

### Step 5: Check Logical Volumes

```bash
sudo lvs
```

### Step 6: Extend the Logical Volume

For example, add 20 GB:

```bash
sudo lvextend -L +20G /dev/data_vg/app_lv
```

### Step 7: Expand the filesystem

For ext4:

```bash
sudo resize2fs /dev/data_vg/app_lv
```

For XFS:

```bash
sudo xfs_growfs /app
```

### Step 8: Verify

```bash
sudo pvs
sudo vgs
sudo lvs
df -hT /app
```

Important:

If the LVM Physical Volume is created directly on the whole disk, use the whole-disk device with `pvresize`. Do not run `growpart` for a partition that does not exist.

Always inspect the actual storage layers before expanding them.

---

## 12. What Is an EBS Snapshot?

An EBS snapshot is a point-in-time backup of an EBS volume.

Snapshots are useful for:
- Backup and recovery.
- Creating new EBS volumes.
- Disaster recovery.
- Preserving important storage data.
- Preparing storage before maintenance operations.

### Example

```text
EBS Volume
    |
    v
Snapshot
    |
    v
Snapshot Storage in AWS
```

Snapshots can be used to create new volumes from the saved point-in-time data.

AWS EBS snapshots are incremental after the initial snapshot. AWS manages the underlying snapshot data.

### Create a snapshot using AWS Console

1. Open EC2.
2. Navigate to Volumes.
3. Select the EBS volume.
4. Choose Actions.
5. Select Create snapshot.
6. Enter a description and tags.
7. Create the snapshot.

### Why are snapshots important?

Suppose you need to make a storage configuration change.

A snapshot can provide a recovery point before the operation.

Important:

- A snapshot is not automatically application-consistent.
- For databases and applications with active writes, use an appropriate backup or quiescing procedure.
- A snapshot does not replace testing your restore process.
- Apply retention policies to avoid unnecessary storage costs.

---

## 13. What Is EBS Monitoring?

Monitoring helps identify storage capacity and performance problems.

A DevOps engineer should monitor:

- Disk capacity.
- Filesystem usage.
- Inode usage.
- Read operations.
- Write operations.
- Read throughput.
- Write throughput.
- I/O latency.
- Storage queue length.

### Linux monitoring commands

Check capacity:

```bash
df -hT
```

Check inode usage:

```bash
df -i
```

Check directory sizes:

```bash
sudo du -xhd1 /
```

Check block devices:

```bash
lsblk -f
```

Check disk I/O statistics:

```bash
iostat -xz 1 5
```

Check installed disks and mount points:

```bash
findmnt
```

---

## 14. Monitor EBS with AWS CloudWatch

Amazon CloudWatch provides monitoring metrics for EBS volumes.

Examples include:

| Metric | Purpose |
|---|---|
| VolumeReadBytes | Bytes read from the volume |
| VolumeWriteBytes | Bytes written to the volume |
| VolumeReadOps | Read operations |
| VolumeWriteOps | Write operations |
| VolumeQueueLength | Outstanding I/O requests |
| VolumeIdleTime | Time when the volume is idle |
| VolumeTotalReadTime | Time spent on read operations |
| VolumeTotalWriteTime | Time spent on write operations |

Metric availability and additional metrics depend on the volume type and monitoring configuration.

### Example monitoring workflow

```text
EC2 Instance
     |
     v
EBS Volume
     |
     v
CloudWatch Metrics
     |
     v
CloudWatch Dashboard
     |
     v
CloudWatch Alarm
     |
     v
DevOps Engineer
```

### Important distinction

EBS volume metrics and guest operating system filesystem metrics are different.

CloudWatch EBS metrics help monitor volume-level activity.

To monitor guest operating system information such as:
- Filesystem usage percentage.
- Free disk space.
- Inode usage.
- Memory usage.

You generally need the Amazon CloudWatch Agent or another monitoring agent.

---

## 15. Monitor Linux Filesystem Usage with Prometheus

Prometheus can collect Linux filesystem metrics through Node Exporter.

### Monitoring architecture

```text
Ubuntu EC2 Instance
        |
        v
Node Exporter
        |
        v
Prometheus
        |
        v
Grafana
        |
        v
Disk Usage Dashboard
        |
        v
Storage Alert
```

### Useful Node Exporter metrics

| Metric | Purpose |
|---|---|
| `node_filesystem_size_bytes` | Filesystem total size |
| `node_filesystem_avail_bytes` | Available space for unprivileged users |
| `node_filesystem_free_bytes` | Free filesystem blocks |
| `node_disk_read_bytes_total` | Total bytes read from disk |
| `node_disk_written_bytes_total` | Total bytes written to disk |

### Example PromQL query: Filesystem Usage Percentage

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{
    fstype!~"tmpfs|overlay"
  }
  /
  node_filesystem_size_bytes{
    fstype!~"tmpfs|overlay"
  }
)
```

This calculates filesystem usage percentage.

You should adjust filters to match the filesystems and mount points you want to monitor.

### Example Prometheus Alert Rule

```yaml
groups:
  - name: disk-alerts
    rules:
      - alert: HighFilesystemUsage
        expr: |
          100 * (
            1 -
            node_filesystem_avail_bytes{
              fstype!~"tmpfs|overlay"
            }
            /
            node_filesystem_size_bytes{
              fstype!~"tmpfs|overlay"
            }
          ) > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Filesystem usage is high"
          description: "Filesystem usage has remained above 85% for 5 minutes."
```

This example triggers an alert when a monitored filesystem remains above 85% usage for five minutes.

In production, filter out filesystems that should not be monitored and include the instance and mount point in your alert message.

---

## 16. What Is Storage Alerting?

Storage alerting notifies the operations team when storage conditions require investigation.

Example alert conditions:

| Condition | Example Threshold |
|---|---|
| Filesystem usage | Above 85% |
| Inode usage | Above 90% |
| Disk I/O latency | Above a workload-specific limit |
| Disk queue length | Above a workload-specific limit |
| Available disk space | Below a defined capacity |

These thresholds are examples, not universal production limits.

The correct values depend on workload, storage type, application behaviour, and expected growth.

### Example alert workflow

```text
Filesystem Usage Increases
         |
         v
Monitoring Detects Threshold
         |
         v
Alert Is Generated
         |
         v
DevOps Team Is Notified
         |
         v
Engineer Investigates
         |
         v
Corrective Action
         |
         v
Verify Storage Health
```

---

## 17. Storage Management Best Practices

As a DevOps engineer, follow these practices.

### 1. Monitor Filesystem Usage

Regularly monitor:

```bash
df -hT
```

### 2. Monitor Inode Usage

```bash
df -i
```

### 3. Monitor Large Directories

```bash
sudo du -xhd1 /
```

### 4. Configure Log Rotation

Ensure logs do not grow indefinitely.

### 5. Separate Application Data

Use suitable storage locations for application and database data.

### 6. Configure Persistent Mounting

Use `/etc/fstab` carefully when automatic mounting is required.

### 7. Back Up Important Data

Use EBS snapshots and application-aware backup procedures as appropriate.

### 8. Test Recovery

Verify that important backups can actually be restored.

### 9. Monitor Storage Performance

Use Linux tools and CloudWatch metrics to identify I/O problems.

### 10. Avoid Blind Cleanup

Do not delete database files, application data, or Docker volumes without understanding their purpose.

### 11. Plan Capacity

Estimate future storage requirements using actual usage trends.

### 12. Review Costs

Unused volumes and snapshots can continue generating storage costs.

---

## 18. Practical DevOps Scenario

### Scenario: Application Storage Is Running Out of Space on AWS EC2

You manage an Ubuntu EC2 instance.

The application stores data under:

```text
/data/application
```

Monitoring reports:

```text
Filesystem Usage: 92%
```

Your task is to investigate and expand storage if required.

### Step 1: Check filesystem capacity

```bash
df -hT
```

Identify the affected filesystem.

### Step 2: Check inode usage

```bash
df -i
```

Confirm whether the problem is capacity exhaustion or inode exhaustion.

### Step 3: Find large directories

```bash
sudo du -xhd1 /data
```

### Step 4: Find large files

```bash
sudo find /data -xdev -type f -size +100M -ls
```

### Step 5: Check EBS volume details

In AWS:

1. Open EC2.
2. Navigate to Volumes.
3. Identify the volume attached to the instance.
4. Check its size and status.
5. Check its performance configuration.

### Step 6: Decide on the solution

Possible actions:

- Remove confirmed unnecessary files.
- Configure application log rotation.
- Archive old data according to retention requirements.
- Expand the EBS volume.
- Add another EBS volume.
- Extend the partition, LVM, and filesystem as required.

### Step 7: Back up important data

Create an appropriate EBS snapshot or application-consistent backup before storage changes, according to the recovery requirements.

### Step 8: Expand storage if required

Follow the appropriate procedure:

```text
Modify EBS Volume
       |
       v
Verify Linux Disk Size
       |
       v
Expand Partition (if present)
       |
       v
Expand PV (if using LVM)
       |
       v
Expand LV (if required)
       |
       v
Expand Filesystem
       |
       v
Verify Capacity
```

### Step 9: Verify filesystem capacity

```bash
df -hT /data
```

### Step 10: Verify application health

Check:

- Application logs.
- Application write operations.
- Database health if applicable.
- Filesystem mount status.
- Monitoring alerts.

The storage change is complete only after the application works correctly and monitoring confirms that storage is healthy.

---

## 19. Important Commands Summary

| Command | Purpose |
|---|---|
| `lsblk` | Display disks and partitions |
| `lsblk -f` | Display filesystem information |
| `df -hT` | Check filesystem capacity |
| `df -i` | Check inode usage |
| `findmnt` | Display mounted filesystems |
| `sudo blkid` | Display filesystem UUIDs |
| `sudo du -xhd1 /` | Identify large directories |
| `sudo growpart DEVICE PARTITION` | Expand a supported partition |
| `sudo resize2fs DEVICE` | Expand an ext filesystem |
| `sudo xfs_growfs /data` | Expand a mounted XFS filesystem |
| `sudo pvresize DEVICE` | Resize an LVM Physical Volume |
| `sudo vgs` | Check Volume Group capacity |
| `sudo lvextend -L +SIZE LV_PATH` | Extend a Logical Volume |
| `sudo lvs` | Display Logical Volumes |
| `iostat -xz 1 5` | Monitor disk I/O |
| `sudo journalctl -k -b` | Inspect current-boot kernel messages |
| `sudo docker system df` | Check Docker storage usage |

---

## 20. Practical Exercises

### Exercise 1: Inspect EC2 Storage

On an Ubuntu EC2 instance, run:

```bash
lsblk
lsblk -f
df -hT
```

Answer:

1. How many storage devices are visible?
2. Which device contains the root filesystem?
3. What filesystem type is used?
4. Which additional disks are attached?
5. Which filesystems are mounted?

### Exercise 2: Check Disk Usage

Run:

```bash
df -hT
df -i
sudo du -xhd1 /
```

Answer:

1. Which filesystem uses the most storage?
2. Is inode usage high?
3. Which directory consumes the most space?

### Exercise 3: Understand EBS Expansion

Suppose:

```text
EBS Volume: 50 GB
New EBS Size: 100 GB
Partition Size: 50 GB
Filesystem: ext4
```

Answer:

1. Why is the filesystem still showing 50 GB?
2. What does `growpart` do?
3. What does `resize2fs` do?
4. Why must each storage layer be checked?

### Exercise 4: Understand LVM Expansion

Suppose:

```text
EBS Volume: 100 GB
Partition: 100 GB
PV: 100 GB
VG: 100 GB
LV: 60 GB
Filesystem: ext4
```

Answer:

1. How much space is available in the Volume Group?
2. Which command checks VG free space?
3. Which command expands the LV by 20 GB?
4. Which command expands the ext4 filesystem?

### Exercise 5: Monitoring and Alerting

Understand these tools:

- Node Exporter
- Prometheus
- Grafana
- AWS CloudWatch

Answer:

1. Which tool collects Linux filesystem metrics?
2. Which tool stores and evaluates Prometheus metrics?
3. Which tool displays monitoring dashboards?
4. Which AWS service provides EBS monitoring metrics?
5. Why are storage alerts important?

---

## 21. Interview Questions and Answers

### Q1. What is AWS EBS?

EBS stands for Elastic Block Store. It provides persistent block storage volumes for EC2 instances.

### Q2. What is the difference between EBS and S3?

EBS provides block storage for EC2 instances.

S3 provides object storage through buckets.

### Q3. What is the difference between EBS and EFS?

EBS provides block storage volumes.

EFS provides shared file storage that can be accessed by multiple supported compute resources.

### Q4. How do you identify an attached EBS volume in Ubuntu?

```bash
lsblk
```

### Q5. How do you check filesystem usage?

```bash
df -hT
```

### Q6. How do you expand an EBS volume?

Modify the EBS volume size in AWS, then expand the applicable Linux storage layers:

1. Block device.
2. Partition, if present.
3. LVM, if used.
4. Filesystem.

### Q7. What is an EBS snapshot?

An EBS snapshot is a point-in-time backup of an EBS volume.

### Q8. What is the purpose of growpart?

`growpart` expands a supported partition to use additional available disk space.

### Q9. What is the difference between resize2fs and xfs_growfs?

`resize2fs` is used to resize ext filesystems such as ext4.

`xfs_growfs` expands an XFS filesystem while it is mounted.

### Q10. How do you monitor EBS volume performance?

Use relevant EBS metrics in AWS CloudWatch, such as read/write operations, throughput, and queue length.

### Q11. How do you monitor Linux filesystem usage?

Use commands such as:

```bash
df -hT
df -i
```

Monitoring tools such as Node Exporter, Prometheus, and Grafana can automate filesystem monitoring.

### Q12. What is the difference between EBS metrics and filesystem metrics?

EBS metrics provide volume-level activity and performance information.

Filesystem metrics provide operating system information such as total size and available filesystem space.

### Q13. Why should you take a snapshot before storage maintenance?

A snapshot can provide a recovery point if a storage change causes an unexpected problem. Application-consistent backups may require additional preparation.

### Q14. What happens if an EBS volume is full?

Applications may fail to write data if the filesystem has no available space. The correct response is to investigate storage usage and expand or clean up storage safely.

### Q15. Why should you monitor inodes?

A filesystem can run out of inodes even when disk capacity is available, preventing applications from creating new files.

---

## 22. Key Takeaways

- AWS EBS provides block storage for EC2 instances.
- EFS provides shared file storage.
- S3 provides object storage.
- Linux identifies EBS volumes as block devices.
- Always inspect a newly attached volume before formatting it.
- Filesystems can be mounted using UUIDs.
- `/etc/fstab` configures persistent mounts.
- Expanding EBS storage requires expanding the applicable Linux storage layers.
- `growpart` expands supported partitions.
- `pvresize` updates LVM Physical Volume capacity.
- `lvextend` expands Logical Volumes.
- `resize2fs` and `xfs_growfs` expand filesystems.
- EBS snapshots support backup and recovery workflows.
- CloudWatch monitors EBS volume-level metrics.
- Node Exporter and Prometheus can monitor guest filesystem usage.
- Grafana helps visualize storage metrics.
- Always verify application health after storage changes.

**Next Section:** Linux Networking.
