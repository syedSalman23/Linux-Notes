
# Introduction to Linux Storage and Filesystems

## 1. What Is Linux Storage?

Linux storage is the space used to store operating system files, applications, configuration files, logs, databases, and user data.

Examples:

- Operating system files
- Application files
- Docker images and containers
- Database files
- Application logs
- Backup files

As a DevOps engineer, understanding storage is important because applications and services need sufficient disk space to run properly.

---

## 2. What Is a Disk?

A disk is a storage device used to store data.

Common storage devices include:

- HDD (Hard Disk Drive)
- SSD (Solid State Drive)
- NVMe SSD
- Cloud storage volumes

In AWS, an EBS volume can be attached to an EC2 instance and used as a block storage device.

Example:

An Ubuntu EC2 instance may have:

- Root EBS volume: 20 GB
- Additional EBS volume: 50 GB

The operating system and application files may be stored on the root volume, while application data can be stored on the additional volume.

---

## 3. What Is a Partition?

A partition is a logical division of a physical or virtual disk.

A disk can contain one or multiple partitions.

Example:

```text
Disk: /dev/nvme0n1
|
|-- Partition 1: /dev/nvme0n1p1
|-- Partition 2: /dev/nvme0n1p2
|-- Partition 3: /dev/nvme0n1p3
```

Each partition can be used for a different purpose.

For example:

| Partition | Purpose |
|---|---|
| `/dev/nvme0n1p1` | EFI system partition |
| `/dev/nvme0n1p2` | Root filesystem |
| `/dev/nvme0n1p3` | Additional data |

This is only an example. Actual partition layouts depend on the system.

### View disk partitions

```bash
lsblk
```

Display detailed filesystem information:

```bash
lsblk -f
```

Display partition information:

```bash
sudo fdisk -l
```

---

## 4. What Is a Filesystem?

A filesystem is a method used by an operating system to organize, store, and retrieve files on a storage device.

Without a filesystem, Linux cannot manage files and directories on a normal storage partition in the usual way.

Common Linux filesystems:

| Filesystem | Description |
|---|---|
| ext4 | Common Linux filesystem |
| XFS | High-performance journaling filesystem |
| Btrfs | Copy-on-write filesystem with advanced features |
| FAT32 | Commonly used for removable storage |
| exFAT | Commonly used for removable and cross-platform storage |
| NTFS | Commonly used by Windows |

### Check filesystem types

```bash
lsblk -f
```

Another command:

```bash
df -Th
```

Example output:

```text
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/root      ext4   20G  8.0G   12G  40% /
```

Explanation:

- Filesystem: Storage device or filesystem source.
- Type: Filesystem type.
- Size: Total available filesystem capacity.
- Used: Space currently used.
- Avail: Available space.
- Use%: Percentage of space used.
- Mounted on: Directory where the filesystem is accessible.

---

## 5. What Is Mounting?

Mounting means making a filesystem accessible through a directory in Linux.

The directory used to access a mounted filesystem is called a mount point.

Example:

```text
Additional disk
      |
      v
  /dev/xvdf
      |
      v
   Mounted at
      |
      v
     /data
```

After mounting the disk at `/data`, you can access its files through that directory.

### View mounted filesystems

```bash
findmnt
```

Another command:

```bash
mount
```

Check disk usage:

```bash
df -h
```

Check filesystem type:

```bash
df -Th
```

Important:

A disk being visible in `lsblk` does not necessarily mean it is mounted.

---

## 6. Important Linux Storage Commands

### 1. lsblk

Lists block devices such as disks and partitions.

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

### 2. df

Displays filesystem disk space usage.

```bash
df -h
```

Display filesystem types:

```bash
df -Th
```

### 3. du

Displays disk usage of files and directories.

Check the size of a directory:

```bash
du -sh /var/log
```

Check the size of directories inside the current directory:

```bash
du -sh ./*
```

### 4. fdisk

Displays and manages disk partition tables.

List disks and partitions:

```bash
sudo fdisk -l
```

Important:

Do not use partition creation or deletion commands on a production disk without understanding the consequences.

### 5. findmnt

Displays mounted filesystems.

```bash
findmnt
```

Check a particular mount point:

```bash
findmnt /
```

### 6. blkid

Displays filesystem UUIDs and types.

```bash
sudo blkid
```

### 7. ls -l

Displays files and directories.

```bash
ls -lh
```

This command does not show the total filesystem capacity. Use `df -h` for that.

---

## 7. Difference Between Disk, Partition, Filesystem and Mount Point

These terms are related but different.

| Term | Meaning |
|---|---|
| Disk | Physical or virtual storage device |
| Partition | Logical division of a disk |
| Filesystem | Structure used to organize files |
| Mount point | Directory where a filesystem is accessed |

Example:

```text
Disk: /dev/nvme1n1
       |
       v
Partition: /dev/nvme1n1p1
       |
       v
Filesystem: ext4
       |
       v
Mount point: /data
```

A filesystem can also be created directly on a disk without a partition table, depending on the storage design.

---

## 8. Linux Storage Directory Examples

Linux uses different directories for different purposes.

| Directory | Purpose |
|---|---|
| `/` | Root filesystem |
| `/home` | User files |
| `/var` | Variable data and logs |
| `/var/log` | System and application logs |
| `/tmp` | Temporary files |
| `/opt` | Optional application software |
| `/mnt` | Temporary mount points |
| `/media` | Removable media mount points |
| `/boot` | Boot-related files |

As a DevOps engineer, monitor these directories because storage usage can affect application availability.

---

## 9. Practical DevOps Scenario

### Scenario: Disk Space Is Increasing on an Ubuntu EC2 Instance

You receive an alert that an EC2 instance is running low on disk space.

As a DevOps engineer, investigate the issue before deleting anything.

**Step 1: Check filesystem usage**

```bash
df -h
```

Identify which filesystem has high usage.

**Step 2: Check filesystem types**

```bash
df -Th
```

**Step 3: Check block devices**

```bash
lsblk -f
```

**Step 4: Find large directories**

For example, if `/var` is using significant space:

```bash
sudo du -sh /var/*
```

**Step 5: Investigate log directory usage**

```bash
sudo du -sh /var/log
```

**Step 6: Check large files**

```bash
sudo find /var/log -type f -size +100M -ls
```

Do not immediately delete large files.

First identify:
- Which application created the files?
- Are the files still in use?
- Are they required for troubleshooting or auditing?
- Is log rotation configured?

Important:

Never delete application data or database files just because disk usage is high. Investigate the cause and follow the appropriate cleanup or storage expansion procedure.

---

## 10. Practical Exercises

### Exercise 1: Explore Your Disks

Run:

```bash
lsblk
lsblk -f
sudo fdisk -l
```

Identify:
1. How many disks are visible?
2. How many partitions are present?
3. Which filesystem types are used?
4. Which devices are mounted?

### Exercise 2: Check Disk Usage

Run:

```bash
df -h
df -Th
```

Identify:
1. Total filesystem size.
2. Used space.
3. Available space.
4. Filesystem usage percentage.
5. Mount points.

### Exercise 3: Check Directory Usage

Run:

```bash
du -sh /var/log
du -sh /tmp
du -sh /home
```

Compare the directory sizes.

### Exercise 4: Understand Mount Points

Run:

```bash
findmnt
findmnt /
```

Identify which device or filesystem is mounted at `/`.

---

## 11. Interview Questions and Answers

### Q1. What is Linux storage?

Linux storage is the space used to store operating system files, applications, logs, databases, and user data.

### Q2. What is a partition?

A partition is a logical division of a storage disk.

### Q3. What is a filesystem?

A filesystem organizes and manages how data is stored and retrieved.

### Q4. What is mounting?

Mounting makes a filesystem accessible through a directory called a mount point.

### Q5. What is the difference between `df` and `du`?

`df` displays filesystem-level disk space usage.

`du` displays the space used by files and directories.

### Q6. How do you check available disk space?

```bash
df -h
```

### Q7. How do you check disk partitions?

```bash
lsblk
```

### Q8. How do you check filesystem types?

```bash
lsblk -f
```

### Q9. What is an ext4 filesystem?

ext4 is a commonly used Linux filesystem that supports journaling.

### Q10. What is a mount point?

A mount point is a directory through which a mounted filesystem can be accessed.

---

## 12. Key Takeaways

- A disk is a storage device.
- A partition is a logical division of a disk.
- A filesystem organizes data.
- A mount point provides access to a mounted filesystem.
- `lsblk` displays block devices.
- `df -h` displays filesystem usage.
- `du -sh` displays directory usage.
- `findmnt` displays mounted filesystems.
- `blkid` displays filesystem UUIDs and types.
- Storage monitoring is important for DevOps and production systems.

**Next Topic:** Linux Disk Partitioning.
