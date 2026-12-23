
# Creating and Managing Linux Filesystems

## 1. What Is Filesystem Creation?

A filesystem is required to organize and store files on a disk or partition.

Before using a new partition for normal file storage, we generally create a filesystem on it.

Common Linux filesystems include:

- ext4
- XFS
- Btrfs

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

Important:

Creating a filesystem on a device that already contains data can destroy access to that data. Always identify and inspect the device before formatting it.

---

## 2. Common Linux Filesystems

### 1. ext4

ext4 is one of the most commonly used Linux filesystems.

Features:
- Journaling support
- Good general-purpose performance
- Large file and filesystem support
- Commonly used for Linux root and data partitions

### 2. XFS

XFS is a high-performance journaling filesystem.

Features:
- Designed for large filesystems and workloads
- Supports online filesystem expansion
- Commonly used on servers
- Cannot normally be shrunk in place

### 3. Btrfs

Btrfs is a copy-on-write filesystem.

Features:
- Snapshots
- Checksums
- Subvolumes
- Built-in RAID features

It provides advanced storage management capabilities.

### Filesystem comparison

| Filesystem | Common use |
|---|---|
| ext4 | General-purpose Linux storage |
| XFS | Server and large-storage workloads |
| Btrfs | Advanced storage management and snapshots |

The best filesystem depends on the workload and operational requirements.

---

## 3. How to Check the Existing Filesystem

Before formatting or modifying a storage device, inspect it.

### Command 1: lsblk -f

```bash
lsblk -f
```

Displays:
- Device names
- Filesystem types
- UUIDs
- Labels
- Mount points

### Command 2: blkid

```bash
sudo blkid
```

Displays filesystem identification information.

### Command 3: df -Th

```bash
df -Th
```

Displays mounted filesystems and their types.

### Command 4: findmnt

```bash
findmnt
```

Displays mounted filesystems.

### Command 5: file -s

```bash
sudo file -s /dev/DEVICE
```

Replace `DEVICE` with the actual device name.

This command helps identify the contents or filesystem signature of a block device.

Example:

```bash
sudo file -s /dev/nvme1n1p1
```

Do not copy this example device name without verifying it exists.

---

## 4. What Is mkfs?

`mkfs` means Make Filesystem.

It is used to create a filesystem on a storage device or partition.

Common commands:

| Command | Purpose |
|---|---|
| `mkfs.ext4` | Create an ext4 filesystem |
| `mkfs.xfs` | Create an XFS filesystem |
| `mkfs.btrfs` | Create a Btrfs filesystem |

These commands format the selected device.

**Warning:** Running a filesystem creation command on the wrong device can destroy existing data. Never run these commands on your production root disk or an unknown device.

---

## 5. Create an ext4 Filesystem

The command is:

```bash
sudo mkfs.ext4 /dev/DEVICE
```

For example:

```bash
sudo mkfs.ext4 /dev/nvme1n1p1
```

This creates an ext4 filesystem on the selected partition.

Before running it, verify:

1. The device name is correct.
2. The device is intended for new storage.
3. Existing data is not required.
4. The device is not mounted.
5. You have a backup if existing data matters.

Check the result:

```bash
lsblk -f
```

You can also run:

```bash
sudo blkid
```

Both commands help confirm that the filesystem exists.

---

## 6. Create an XFS Filesystem

To create an XFS filesystem:

```bash
sudo mkfs.xfs /dev/DEVICE
```

For example:

```bash
sudo mkfs.xfs /dev/nvme1n1p1
```

Check the filesystem:

```bash
lsblk -f
```

Another command:

```bash
sudo blkid
```

Note:

The `xfsprogs` package provides important XFS management utilities. Install it through APT if required:

```bash
sudo apt update
sudo apt install xfsprogs
```

---

## 7. Difference Between ext4 and XFS

| Feature | ext4 | XFS |
|---|---|---|
| Journaling | Yes | Yes |
| General-purpose use | Yes | Yes |
| Online expansion | Supported | Supported |
| Shrinking | Supported with offline procedures | Not supported in place |
| Common tools | `resize2fs`, `e2fsck` | `xfs_growfs`, `xfs_repair` |

Choose a filesystem based on the application, storage requirements, and operational procedures.

---

## 8. What Is a Filesystem UUID?

UUID means Universally Unique Identifier.

Linux assigns a UUID to a filesystem when it is created.

Example:

```text
UUID="1234abcd-5678-90ef-1234-abcdef123456"
```

A UUID identifies a filesystem independently of its device name.

Device names can change depending on hardware detection and system configuration.

UUIDs are commonly used in `/etc/fstab` to identify filesystems for persistent mounting.

### Display filesystem UUIDs

```bash
sudo blkid
```

### Display UUIDs with lsblk

```bash
lsblk -f
```

---

## 9. What Is a Filesystem Label?

A filesystem label is a human-readable name assigned to a filesystem.

Example:

```text
/data
```

A label makes it easier to identify storage.

### Set an ext4 label

```bash
sudo e2label /dev/DEVICE DATA
```

### View an ext4 label

```bash
sudo e2label /dev/DEVICE
```

You can also check labels using:

```bash
lsblk -f
```

Important:

Use the correct device name. Filesystem label changes should be performed carefully, especially when the filesystem is in use.

---

## 10. What Is Filesystem Checking?

Filesystem checking helps identify filesystem errors or inconsistencies.

For ext4, a common tool is:

```bash
e2fsck
```

For XFS, a common repair tool is:

```bash
xfs_repair
```

### Check an ext4 filesystem

First identify the correct device:

```bash
lsblk -f
```

Make sure the filesystem is unmounted.

Then check it:

```bash
sudo e2fsck -f /dev/DEVICE
```

The `-f` option forces a check.

Important:

- Never run filesystem repair commands on a mounted filesystem.
- For a root filesystem, use an appropriate recovery or maintenance environment.
- Review the reported errors before accepting repairs.
- Back up important data before attempting repairs.

### Check an XFS filesystem

For an unmounted XFS filesystem, inspect it using:

```bash
sudo xfs_repair -n /dev/DEVICE
```

The `-n` option performs a read-only check without making repairs.

To repair an XFS filesystem, a different command is used:

```bash
sudo xfs_repair /dev/DEVICE
```

Only run the repair command after confirming the device, ensuring it is unmounted, and reviewing the situation.

Do not use `e2fsck` to repair XFS or `xfs_repair` to repair ext4.

---

## 11. What Is Filesystem Resizing?

Filesystem resizing changes the size of a filesystem.

It may be required when:
- More storage is added.
- An existing storage volume is expanded.
- An application needs additional disk space.

Common tools:

| Filesystem | Tool |
|---|---|
| ext4 | `resize2fs` |
| XFS | `xfs_growfs` |

### Expand an ext4 filesystem

```bash
sudo resize2fs /dev/DEVICE
```

This command can expand an ext4 filesystem to use the available space in its underlying device.

### Expand an XFS filesystem

XFS is expanded while mounted.

Example:

```bash
sudo xfs_growfs /data
```

Here, `/data` is the mount point.

Important:

Filesystem resizing and partition resizing are separate operations.

Before expanding a filesystem, ensure that the underlying partition or device has already been expanded and that the storage layout is correct.

Do not run resize commands blindly on production systems.

---

## 12. Safe Practical Lab: Create an ext4 Filesystem Using a Loop Device

Instead of formatting a real disk, we can practise using a disk-image file attached as a loop device.

This lab creates a temporary 100 MB file and uses it as a virtual block device.

It is safer than experimenting with your system disk, but still requires care.

### Step 1: Create a disk-image file

```bash
fallocate -l 100M /tmp/linux-lab.img
```

This creates a 100 MB file.

Check it:

```bash
ls -lh /tmp/linux-lab.img
```

### Step 2: Attach the file as a loop device

```bash
sudo losetup --find --show /tmp/linux-lab.img
```

Example output:

```text
/dev/loop0
```

Your loop device may have a different number.

### Step 3: Store the loop device name

Copy the exact device returned by the previous command.

For example:

```bash
LOOP_DEV=/dev/loop0
```

Replace `/dev/loop0` if your output was different.

### Step 4: Create an ext4 filesystem

```bash
sudo mkfs.ext4 "$LOOP_DEV"
```

This formats the temporary loop device, not your real system disk.

### Step 5: Verify the filesystem

```bash
lsblk -f "$LOOP_DEV"
```

You should see ext4 as the filesystem type.

### Step 6: Create a mount point

```bash
sudo mkdir -p /mnt/linux-lab
```

### Step 7: Mount the filesystem

```bash
sudo mount "$LOOP_DEV" /mnt/linux-lab
```

### Step 8: Check the mounted filesystem

```bash
df -Th /mnt/linux-lab
```

### Step 9: Create a test file

```bash
sudo touch /mnt/linux-lab/test.txt
```

Check it:

```bash
ls -l /mnt/linux-lab
```

### Step 10: Unmount the filesystem

```bash
sudo umount /mnt/linux-lab
```

### Step 11: Detach the loop device

```bash
sudo losetup -d "$LOOP_DEV"
```

### Step 12: Remove the temporary lab files

Only after confirming that the filesystem is unmounted and the loop device is detached:

```bash
rm /tmp/linux-lab.img
sudo rmdir /mnt/linux-lab
```

The lab is now complete.

---

## 13. Practical DevOps Scenario

### Scenario: Prepare an Additional EBS Volume for Application Data

You attach a new EBS volume to an Ubuntu EC2 instance.

The requirement is to prepare the storage for application data.

A typical workflow is:

**Step 1: Identify the new storage device**

```bash
lsblk
```

**Step 2: Inspect existing filesystem information**

```bash
lsblk -f
```

**Step 3: Inspect the device**

```bash
sudo blkid
```

**Step 4: Decide whether partitioning is required**

The storage design may use a partition or a filesystem directly on the disk.

**Step 5: Create the required filesystem**

For a new, verified, empty partition:

```bash
sudo mkfs.ext4 /dev/DEVICE
```

This is a destructive operation on the selected device. Do not run it until you have confirmed that formatting is intended.

**Step 6: Verify the filesystem**

```bash
lsblk -f
```

**Step 7: Continue with mounting**

The filesystem can then be mounted at a suitable directory such as `/data`.

We will cover mounting and persistent mounts in the next topics.

---

## 14. Important Commands Summary

| Command | Purpose |
|---|---|
| `lsblk -f` | Display devices and filesystem details |
| `sudo blkid` | Display filesystem UUIDs and types |
| `df -Th` | Display mounted filesystem usage and types |
| `findmnt` | Display mounted filesystems |
| `sudo file -s /dev/DEVICE` | Inspect a block device |
| `sudo mkfs.ext4 /dev/DEVICE` | Create an ext4 filesystem |
| `sudo mkfs.xfs /dev/DEVICE` | Create an XFS filesystem |
| `sudo e2label /dev/DEVICE DATA` | Set an ext4 filesystem label |
| `sudo e2fsck -f /dev/DEVICE` | Check an unmounted ext filesystem |
| `sudo xfs_repair -n /dev/DEVICE` | Check an unmounted XFS filesystem without modifying it |
| `sudo resize2fs /dev/DEVICE` | Resize an ext filesystem |
| `sudo xfs_growfs /data` | Expand a mounted XFS filesystem |

---

## 15. Practical Exercises

### Exercise 1: Identify Filesystems

Run:

```bash
lsblk -f
sudo blkid
df -Th
```

Answer:

1. Which filesystem is used by your root partition?
2. What is its UUID?
3. Are there any filesystems that are not mounted?

### Exercise 2: Explore Filesystem Tools

Check whether these commands are available:

```bash
which mkfs.ext4
which mkfs.xfs
which e2fsck
which xfs_repair
```

Identify which packages provide the tools if any are missing.

### Exercise 3: Complete the Loop Device Lab

Follow Section 12.

Answer:

1. What is a loop device?
2. Which command creates an ext4 filesystem?
3. How do you verify the filesystem?
4. Why must you unmount before detaching the loop device?

### Exercise 4: Compare ext4 and XFS

Explain:

1. What is ext4?
2. What is XFS?
3. Which filesystem supports online expansion?
4. Which filesystem cannot normally be shrunk in place?

---

## 16. Interview Questions and Answers

### Q1. What is mkfs?

`mkfs` is a Linux utility used to create a filesystem on a disk or partition.

### Q2. How do you create an ext4 filesystem?

```bash
sudo mkfs.ext4 /dev/DEVICE
```

### Q3. How do you create an XFS filesystem?

```bash
sudo mkfs.xfs /dev/DEVICE
```

### Q4. What is a filesystem UUID?

A UUID is a unique identifier assigned to a filesystem. It is commonly used to identify storage devices in `/etc/fstab`.

### Q5. What is the difference between ext4 and XFS?

Both are journaling filesystems. ext4 is a common general-purpose filesystem, while XFS is designed for high-performance and large-storage workloads.

### Q6. How do you check filesystem information?

```bash
lsblk -f
```

You can also use:

```bash
sudo blkid
```

### Q7. What is e2fsck?

`e2fsck` checks and repairs ext2, ext3, and ext4 filesystems.

### Q8. What is xfs_repair?

`xfs_repair` is used to inspect and repair XFS filesystems.

### Q9. Can you run filesystem repair on a mounted filesystem?

Filesystem repair tools should not be run on a mounted filesystem. Unmount it first, or use an appropriate recovery environment for the root filesystem.

### Q10. What is a loop device?

A loop device allows a regular file to be accessed as a block device.

It is useful for storage testing and filesystem labs.

---

## 17. Key Takeaways

- A filesystem organizes data on a storage device.
- `mkfs.ext4` creates an ext4 filesystem.
- `mkfs.xfs` creates an XFS filesystem.
- UUIDs identify filesystems.
- Labels provide human-readable filesystem names.
- `e2fsck` checks ext filesystems.
- `xfs_repair` checks and repairs XFS filesystems.
- `resize2fs` is used to resize ext filesystems.
- `xfs_growfs` expands mounted XFS filesystems.
- Filesystem creation and repair must be performed carefully.
- Always inspect the device before formatting it.

**Next Topic:** Mounting and Unmounting Linux Filesystems.
