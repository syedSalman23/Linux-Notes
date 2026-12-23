
# Linux Disk and Filesystem Troubleshooting

## 1. Introduction

Disk and filesystem troubleshooting means identifying and resolving problems related to Linux storage.

Common problems include:

- Disk space running out.
- Filesystem becoming read-only.
- Filesystem failing to mount.
- Incorrect `/etc/fstab` configuration.
- Filesystem errors.
- Missing storage devices.
- Inode exhaustion.
- Applications failing to write files.

As a DevOps engineer, you must investigate storage problems before making changes.

Important:

Do not immediately format a disk, delete files, or run filesystem repair commands. First identify the affected device and understand the problem.

---

## 2. First-Level Storage Troubleshooting Commands

Start by collecting basic storage information.

### Check filesystem usage

```bash
df -hT
```

Displays:
- Filesystem size.
- Used space.
- Available space.
- Usage percentage.
- Filesystem type.

### Check inode usage

```bash
df -i
```

Identifies whether a filesystem is running out of inodes.

### Check disks and partitions

```bash
lsblk -f
```

Displays:
- Disk devices.
- Partitions.
- Filesystem types.
- UUIDs.
- Mount points.

### Check mounted filesystems

```bash
findmnt
```

Displays currently mounted filesystems.

### Check disk usage by directory

```bash
sudo du -xhd1 /
```

Displays the sizes of directories under the root filesystem without crossing into other filesystems.

### Check kernel storage messages

```bash
sudo journalctl -k -b
```

Displays kernel messages from the current boot.

You can also use:

```bash
sudo dmesg -T
```

These commands help identify storage-related errors reported by the kernel.

---

## 3. Problem 1: No Space Left on Device

Example error:

```text
No space left on device
```

This means the application or process cannot allocate the required filesystem resources.

Possible causes:

- Filesystem is full.
- Inodes are exhausted.
- Application logs are growing.
- Temporary files are consuming storage.
- Database files are consuming storage.
- Docker images or volumes are using space.

### Step 1: Check filesystem capacity

```bash
df -hT
```

### Step 2: Check inode usage

```bash
df -i
```

### Step 3: Identify large directories

```bash
sudo du -xhd1 /
```

### Step 4: Investigate large files

```bash
sudo find /var -xdev -type f -size +100M -ls
```

### Step 5: Check Docker usage if Docker is installed

```bash
sudo docker system df
```

### Possible solutions

Depending on the actual cause:

- Configure log rotation.
- Remove confirmed unnecessary temporary files.
- Clean up unused resources safely.
- Increase the storage volume.
- Expand the partition or Logical Volume if required.
- Investigate application or database storage growth.

Important:

Do not delete application data or database files just to free space.

---

## 4. Problem 2: Filesystem Is Read-Only

Example error:

```text
Read-only file system
```

This means the filesystem is mounted or operating in read-only mode.

Possible causes:

- Filesystem errors.
- Disk or storage I/O problems.
- Filesystem mounted with the `ro` option.
- Administrator intentionally mounted the filesystem as read-only.
- Kernel detected errors and changed the filesystem to read-only.

### Step 1: Check mount options

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
```

Look for the affected mount point.

For example:

```bash
findmnt /data
```

### Step 2: Check filesystem information

```bash
lsblk -f
```

### Step 3: Check kernel logs

```bash
sudo journalctl -k -b
```

Search for relevant errors:

```bash
sudo journalctl -k -b | grep -iE 'read-only|I/O error|filesystem|ext4|xfs'
```

### Step 4: Identify the actual cause

Check whether:
- The filesystem was intentionally mounted read-only.
- The device is experiencing I/O errors.
- The kernel reported filesystem corruption.
- The underlying storage has become unavailable.

### Possible solution

If the filesystem was intentionally mounted read-only and there is no underlying error, an administrator may decide to remount it as read-write.

Example:

```bash
sudo mount -o remount,rw /data
```

Important:

Do not blindly execute this command when the kernel has remounted the filesystem read-only because of errors.

First investigate the logs and filesystem health. Remounting read-write does not repair filesystem corruption.

---

## 5. Problem 3: Filesystem Mount Failure

Example error:

```text
mount: /data: wrong fs type, bad option, bad superblock
```

This error can have multiple causes.

Possible reasons:

- Incorrect device name.
- Incorrect filesystem type.
- Filesystem driver or utility is unavailable.
- Filesystem is damaged.
- Incorrect mount options.
- Filesystem is already mounted elsewhere.

### Step 1: Check available devices

```bash
lsblk
```

### Step 2: Check filesystem information

```bash
lsblk -f
```

### Step 3: Check UUID

```bash
sudo blkid
```

### Step 4: Check existing mounts

```bash
findmnt
```

### Step 5: Check mount-point directory

```bash
ls -ld /data
```

### Step 6: Check kernel logs

```bash
sudo journalctl -k -b
```

### Step 7: Verify filesystem utilities

For ext4:

```bash
which e2fsck
```

For XFS:

```bash
which xfs_repair
```

### Possible solutions

- Correct the device name.
- Use the correct filesystem type.
- Install missing filesystem utilities.
- Correct the mount options.
- Investigate filesystem errors.
- Check whether the device is available.

Do not run `mkfs` to solve a mount failure. Formatting can destroy existing data.

---

## 6. Problem 4: /etc/fstab Mount Failure

Linux uses `/etc/fstab` to configure persistent filesystem mounts.

An incorrect entry can cause mount failures during startup.

Example entry:

```text
UUID=abcd-1234  /data  ext4  defaults  0  2
```

Possible causes:

- Incorrect UUID.
- Incorrect mount-point path.
- Incorrect filesystem type.
- Invalid mount options.
- Missing device.
- Incorrect entry format.

### Step 1: Inspect fstab

```bash
cat /etc/fstab
```

### Step 2: Verify filesystem UUIDs

```bash
sudo blkid
```

### Step 3: Verify filesystem devices

```bash
lsblk -f
```

### Step 4: Validate fstab entries

```bash
sudo findmnt --verify --verbose
```

### Step 5: Review systemd mount units

```bash
systemctl list-units --type=mount --all
```

### Step 6: Check boot logs

```bash
sudo journalctl -b | grep -iE 'mount|fstab'
```

### Step 7: Test mounting

After correcting the configuration:

```bash
sudo systemctl daemon-reload
sudo mount -a
```

Verify:

```bash
findmnt /data
```

Important:

Always back up `/etc/fstab` before editing it.

Do not reboot a production server until the configuration has been checked and the recovery procedure is understood.

---

## 7. Problem 5: Filesystem Errors or Corruption

Filesystem errors can affect the reliability of stored data.

Possible symptoms:

- Files cannot be accessed.
- Filesystem becomes read-only.
- Applications report I/O errors.
- Mount operations fail.
- Kernel logs report filesystem errors.

First identify the filesystem type.

```bash
lsblk -f
```

Different filesystems require different checking and repair tools.

### Check an ext4 filesystem

The `e2fsck` command checks ext2, ext3, and ext4 filesystems.

First make sure the filesystem is unmounted.

Check its mount status:

```bash
findmnt /data
```

If it is mounted, do not run a repair check on it. Use an appropriate maintenance or recovery procedure to unmount it safely.

For an unmounted ext4 filesystem:

```bash
sudo e2fsck -f /dev/DEVICE
```

Replace `DEVICE` with the verified device.

The `-f` option forces a check.

### Check an XFS filesystem

XFS uses the `xfs_repair` utility.

First ensure the filesystem is unmounted.

Perform a read-only check:

```bash
sudo xfs_repair -n /dev/DEVICE
```

The `-n` option checks without making repairs.

If repair is required, investigate the reported problems and follow an appropriate recovery procedure.

### Important safety rules

- Identify the correct device.
- Back up important data when possible.
- Unmount the filesystem before running repair tools.
- Use the correct tool for the filesystem.
- Never run `e2fsck` on XFS.
- Never run `xfs_repair` on ext4.
- For a root filesystem, use a suitable recovery environment.

Do not use filesystem repair commands blindly on production storage.

---

## 8. Problem 6: Disk Device Is Not Visible

Scenario:

You attach an additional storage volume to an EC2 instance, but it is not visible where expected.

Possible causes:

- Volume attachment did not complete.
- Device discovery has not occurred.
- The operating system uses a different device name.
- The volume is attached to a different instance.
- Storage configuration or permissions need investigation.

### Step 1: List block devices

```bash
lsblk
```

### Step 2: Display partition information

```bash
sudo fdisk -l
```

### Step 3: Check device information

```bash
sudo blkid
```

### Step 4: Check kernel messages

```bash
sudo journalctl -k -b
```

You can also inspect recent device messages:

```bash
sudo dmesg -T | tail -50
```

### AWS EC2 investigation

Check:
- EBS volume attachment state in the AWS console.
- Whether the volume is attached to the correct instance.
- Whether the volume is in the same Availability Zone as the instance.
- The actual device name exposed by the guest operating system.

Important:

On Nitro-based EC2 instances, EBS volumes commonly appear as NVMe devices such as `/dev/nvme1n1`. The device name shown during attachment may differ from the Linux device name.

Do not assume that an attached volume will appear as `/dev/sdb`.

---

## 9. Problem 7: Disk I/O Errors

I/O means Input/Output.

Disk I/O errors indicate that a read or write operation could not be completed successfully.

Example kernel message:

```text
I/O error
```

Possible causes:

- Storage device problems.
- Cloud storage connectivity or infrastructure problems.
- Filesystem problems.
- Storage performance or timeout issues.
- Underlying hardware problems.

### Step 1: Check kernel logs

```bash
sudo journalctl -k -b | grep -iE 'I/O error|error|timeout|reset'
```

### Step 2: Check filesystem usage

```bash
df -hT
```

### Step 3: Check block devices

```bash
lsblk -f
```

### Step 4: Check storage performance

If `sysstat` is installed, use:

```bash
iostat -xz 1 5
```

This displays storage I/O statistics over time.

The `iostat` command is provided by the `sysstat` package.

Install it if required:

```bash
sudo apt update
sudo apt install sysstat
```

Useful fields include:

- `r/s`: Read operations per second.
- `w/s`: Write operations per second.
- `rMB/s`: Read throughput.
- `wMB/s`: Write throughput.
- `await`: Average time for I/O requests.
- `%util`: Device utilization indicator.

Interpret these values in the context of the device type and workload. High utilization alone does not prove a storage failure.

### AWS EC2 consideration

For EBS-backed instances, also investigate relevant CloudWatch metrics, such as:
- VolumeReadBytes
- VolumeWriteBytes
- VolumeReadOps
- VolumeWriteOps
- VolumeQueueLength

Check the metrics and limits applicable to the EBS volume type.

Important:

Do not assume every I/O error is a filesystem problem. Investigate the storage device and infrastructure as well.

---

## 10. Problem 8: Disk Is Full but du Does Not Show Large Files

Scenario:

`df -h` reports high filesystem usage, but `du` does not show enough files to explain it.

Possible causes:

- Deleted files still open by processes.
- Filesystem reserved blocks.
- Filesystem snapshots.
- Different mounted filesystem boundaries.

### Step 1: Compare filesystem usage

```bash
df -h
```

### Step 2: Check directory usage

```bash
sudo du -xhd1 /
```

### Step 3: Check deleted files still in use

```bash
sudo lsof +L1
```

### Step 4: Check mount points

```bash
findmnt
```

### Step 5: Investigate the process holding deleted files

```bash
ps -fp PID
```

Replace `PID` with the actual process ID.

Possible solution:

Use the application's supported log rotation or restart procedure after understanding the impact.

Do not kill the process or remove files blindly.

---

## 11. Problem 9: Cannot Create a File

Example error:

```text
Permission denied
```

This is not necessarily a disk-space problem.

Possible causes:

- Incorrect file permissions.
- Incorrect file ownership.
- Missing directory write permission.
- Read-only filesystem.
- Security controls such as ACLs.

### Step 1: Check filesystem usage

```bash
df -h .
```

### Step 2: Check inode usage

```bash
df -i .
```

### Step 3: Check directory permissions

```bash
ls -ld /data
```

### Step 4: Check file ownership

```bash
ls -l /data
```

### Step 5: Check ACLs

```bash
getfacl /data
```

### Step 6: Check mount options

```bash
findmnt /data
```

Identify whether the filesystem is mounted read-only.

Possible solutions depend on the actual cause.

For example:
- Correct directory permissions.
- Correct ownership.
- Review ACL entries.
- Investigate a read-only mount.
- Free filesystem space if it is full.

Important:

Do not use `chmod 777` as a general solution.

---

## 12. Disk Troubleshooting Workflow

A useful troubleshooting workflow is:

```text
Storage Problem
      |
      v
Check df -hT
      |
      v
Check df -i
      |
      v
Check lsblk -f
      |
      v
Check findmnt
      |
      v
Investigate with du and find
      |
      v
Check kernel logs
      |
      v
Identify the actual cause
      |
      v
Choose a safe corrective action
      |
      v
Verify the result
```

As a DevOps engineer, follow this sequence:

1. Identify the affected filesystem.
2. Check disk and inode usage.
3. Identify the underlying device.
4. Check whether it is mounted correctly.
5. Investigate application and kernel logs.
6. Confirm the root cause.
7. Apply the appropriate fix.
8. Verify that the application and filesystem are healthy.

---

## 13. Practical DevOps Scenario

### Scenario: Application Cannot Write to /data on Ubuntu EC2

You deployed an application on an Ubuntu EC2 instance.

The application reports:

```text
Error: EROFS: read-only file system, open '/data/app.log'
```

As a DevOps engineer, investigate the issue.

### Step 1: Check the filesystem mount

```bash
findmnt /data
```

### Step 2: Check mount options

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS /data
```

Check whether the filesystem is mounted as read-only.

### Step 3: Check filesystem information

```bash
lsblk -f
```

### Step 4: Check kernel logs

```bash
sudo journalctl -k -b | grep -iE 'read-only|I/O error|ext4|xfs'
```

### Step 5: Check disk usage

```bash
df -hT /data
```

### Step 6: Check inode usage

```bash
df -i /data
```

### Step 7: Identify possible causes

Possible causes:
- Filesystem was intentionally mounted read-only.
- Filesystem encountered errors.
- Underlying EBS storage has an I/O problem.
- Mount configuration specifies read-only access.

The error alone does not identify the root cause.

### Step 8: Decide on the solution

If it was intentionally mounted read-only, review the configuration.

If the kernel detected filesystem errors, investigate and repair the filesystem using the correct recovery procedure.

If storage I/O errors appear, investigate the underlying EBS volume and system logs.

### Step 9: Verify

After the issue is safely resolved:

```bash
findmnt /data
```

Check write access through the application or a controlled test.

```bash
df -hT /data
```

Confirm the application can write successfully.

Important:

Do not immediately execute `mount -o remount,rw /data`. First establish why the filesystem became read-only.

---

## 14. Important Commands Summary

| Command | Purpose |
|---|---|
| `df -hT` | Check filesystem usage and type |
| `df -i` | Check inode usage |
| `lsblk -f` | Inspect disks and filesystems |
| `findmnt` | Inspect mounted filesystems |
| `sudo blkid` | Display filesystem UUIDs |
| `sudo du -xhd1 /` | Find large directories on the root filesystem |
| `sudo find /var -type f -size +100M -ls` | Find large files |
| `sudo journalctl -k -b` | Inspect current-boot kernel logs |
| `sudo dmesg -T` | Display kernel messages |
| `sudo findmnt --verify --verbose` | Validate fstab configuration |
| `sudo mount -a` | Mount applicable fstab entries |
| `sudo lsof +L1` | Find open deleted files |
| `sudo fuser -vm /data` | Identify processes using a mount |
| `sudo e2fsck -f /dev/DEVICE` | Check an unmounted ext filesystem |
| `sudo xfs_repair -n /dev/DEVICE` | Check an unmounted XFS filesystem without modifying it |
| `iostat -xz 1 5` | Monitor disk I/O statistics |

---

## 15. Practical Exercises

### Exercise 1: Basic Storage Investigation

Run:

```bash
df -hT
df -i
lsblk -f
findmnt
```

Answer:

1. Which filesystem has the highest usage?
2. Is inode usage high?
3. Which device contains the root filesystem?
4. Which filesystems are mounted?

### Exercise 2: Investigate Large Directories

Run:

```bash
sudo du -xhd1 /
sudo du -h --max-depth=1 /var | sort -hr
```

Answer:

1. Which directory consumes the most space?
2. What might be stored there?
3. How would you investigate it safely?

### Exercise 3: Read Kernel Logs

Run:

```bash
sudo journalctl -k -b
```

Search for:

```text
I/O error
read-only
ext4
xfs
```

Understand how the kernel reports storage-related problems.

### Exercise 4: Troubleshoot Mount Configuration

Run:

```bash
cat /etc/fstab
sudo findmnt --verify --verbose
```

Answer:

1. Which filesystems are configured for persistent mounting?
2. Why is UUID useful?
3. What can happen when an fstab entry is incorrect?

Do not modify your system configuration during this exercise.

### Exercise 5: Compare Filesystem Repair Tools

Understand:

```bash
e2fsck
xfs_repair
```

Answer:

1. Which tool is used for ext4?
2. Which tool is used for XFS?
3. Why should repair commands be run on unmounted filesystems?

Do not run repair commands on your system just for practice.

---

## 16. Interview Questions and Answers

### Q1. How do you troubleshoot a full disk?

Check filesystem usage using:

```bash
df -h
```

Then investigate directories using:

```bash
sudo du -xhd1 /
```

Identify the actual cause before cleaning up or expanding storage.

### Q2. What does "Read-only file system" mean?

It means the filesystem is mounted or operating in read-only mode, so normal write operations are not permitted.

### Q3. How do you check which filesystem is mounted?

```bash
findmnt
```

### Q4. How do you troubleshoot an fstab issue?

Inspect `/etc/fstab`, verify UUIDs using `blkid`, and validate the entries using:

```bash
sudo findmnt --verify --verbose
```

### Q5. What is the difference between e2fsck and xfs_repair?

`e2fsck` checks ext filesystems such as ext4.

`xfs_repair` checks and repairs XFS filesystems.

### Q6. Why should filesystem repair commands not be run on mounted filesystems?

Running repair operations on a mounted filesystem can cause further corruption or inconsistent data.

### Q7. What does an I/O error indicate?

An I/O error indicates that a read or write operation could not be completed. Possible causes include storage, device, and filesystem problems.

### Q8. How do you find deleted files still consuming storage?

```bash
sudo lsof +L1
```

### Q9. Why might a filesystem become read-only?

Possible reasons include intentional read-only mounting or filesystem and storage errors.

### Q10. How do you check disk I/O statistics?

```bash
iostat -xz 1 5
```

### Q11. Is "Permission denied" always a disk problem?

No. It may be caused by incorrect ownership, permissions, ACLs, or other security controls.

### Q12. What should you do before formatting a disk?

Identify the correct device, inspect its existing data and filesystem, verify that formatting is intended, and ensure a suitable backup exists.

---

## 17. Key Takeaways

- Always identify the affected filesystem before troubleshooting.
- `df -hT` checks filesystem capacity.
- `df -i` checks inode usage.
- `lsblk -f` displays storage devices and filesystems.
- `findmnt` displays mount information.
- `journalctl -k` helps investigate kernel storage errors.
- Read-only filesystems require investigation before remounting.
- `/etc/fstab` errors can cause mount failures during startup.
- ext4 and XFS require different filesystem tools.
- Filesystem repair should be performed carefully on unmounted filesystems.
- I/O errors may involve the underlying storage device.
- Never format, delete, or repair storage without identifying the correct target.
- Always verify the application and filesystem after troubleshooting.

**Next Topic:** Linux Disk Monitoring and Storage Management in DevOps.
