
# Linux Disk Partitioning

## 1. What Is Disk Partitioning?

Disk partitioning is the process of dividing a storage disk into separate logical sections called partitions.

Each partition can be used for a specific purpose.

For example:

```text
Disk: /dev/nvme1n1
|
|-- Partition 1: /dev/nvme1n1p1
|-- Partition 2: /dev/nvme1n1p2
|-- Partition 3: /dev/nvme1n1p3
```

A Linux system may use different partitions for:

- Root filesystem (`/`)
- Boot files (`/boot`)
- EFI boot files (`/boot/efi`)
- Application data (`/data`)
- Database storage

Disk partitioning helps organize storage and separate different types of data.

---

## 2. Disk Device Naming in Linux

Linux represents storage devices as files under `/dev`.

Common disk device names include:

| Device | Description |
|---|---|
| `/dev/sda` | First SCSI/SATA-style disk |
| `/dev/sdb` | Second SCSI/SATA-style disk |
| `/dev/nvme0n1` | First NVMe disk |
| `/dev/nvme1n1` | Second NVMe disk |
| `/dev/xvda` | Common virtual disk name on AWS |
| `/dev/vda` | Common virtual disk name in virtual machines |

Partition names depend on the disk naming format.

Examples:

```text
/dev/sda
/dev/sda1
/dev/sda2

/dev/nvme0n1
/dev/nvme0n1p1
/dev/nvme0n1p2
```

Notice:

- `/dev/sda1` is a partition of `/dev/sda`.
- `/dev/nvme0n1p1` is a partition of `/dev/nvme0n1`.

The `p` separates the disk name from the partition number in NVMe naming.

---

## 3. What Is a Partition Table?

A partition table stores information about how a disk is divided into partitions.

Two common partition table formats are:

### MBR (Master Boot Record)

- Older partition table format.
- Commonly limited to four primary partitions.
- Uses extended and logical partitions to work around this limit.
- Commonly limited to approximately 2 TiB disk capacity with 512-byte logical sectors.

### GPT (GUID Partition Table)

- Modern partition table format.
- Supports many partitions.
- Supports large disks.
- Includes backup partition table information.
- Commonly used with modern UEFI systems.

### MBR vs GPT

| Feature | MBR | GPT |
|---|---|---|
| Age | Older | Modern |
| Partition limit | Four primary partitions | Commonly 128 in standard implementations |
| Large disk support | Limited | Supports very large disks |
| Backup partition table | No | Yes |
| Modern UEFI systems | Not the usual choice | Common choice |

The actual partition limit can depend on the operating system and partitioning tools.

---

## 4. Check Disks and Partitions

Before working with partitions, inspect the disk layout.

### Command 1: lsblk

```bash
lsblk
```

Displays:
- Disk names
- Disk sizes
- Partitions
- Mount points

### Command 2: lsblk -f

```bash
lsblk -f
```

Displays:
- Filesystem type
- Filesystem UUID
- Labels
- Mount points

### Command 3: fdisk

```bash
sudo fdisk -l
```

Displays partition table information for available disks.

### Command 4: parted

```bash
sudo parted -l
```

Displays partition information using the `parted` utility.

### Command 5: blkid

```bash
sudo blkid
```

Displays filesystem UUIDs, labels, and types.

---

## 5. What Is fdisk?

`fdisk` is a Linux command-line utility used to inspect and manage disk partition tables.

It supports partition management for common MBR and GPT disks.

Display available disks and partitions:

```bash
sudo fdisk -l
```

Open an interactive partitioning session:

```bash
sudo fdisk /dev/sdb
```

Important:

The second command opens an interactive partition editor. Do not make changes to a production disk without a verified backup and a clear maintenance plan.

### Common fdisk options

| Option | Purpose |
|---|---|
| `m` | Display help |
| `p` | Print partition table |
| `n` | Create a partition |
| `d` | Delete a partition |
| `t` | Change partition type |
| `w` | Write changes to disk |
| `q` | Quit without saving changes |

Important:

- `w` writes the partition table changes.
- `q` exits without saving pending changes.
- Creating or deleting partitions can make data inaccessible.
- Always verify the target disk before changing anything.

---

## 6. What Is parted?

`parted` is another Linux utility used to create, inspect, and manage disk partitions.

Display partition information:

```bash
sudo parted -l
```

Open a disk for inspection:

```bash
sudo parted /dev/sdb
```

Inside the interactive prompt, you can use:

```text
print
help
quit
```

`parted` supports both MBR and GPT partition tables.

Use it carefully when making changes to existing disks.

---

## 7. What Is a Partition Type?

A partition type identifies the intended role of a partition.

Examples include:

- Linux filesystem
- Linux swap
- EFI System Partition
- Linux LVM

The partition type does not itself create a filesystem.

For example:

A partition can have a Linux filesystem partition type, but it still needs a filesystem such as ext4 before it can be used to store normal files.

---

## 8. Practical Lab: Inspect an Existing Disk

For beginners, start by inspecting your existing system rather than modifying partitions.

Run:

```bash
lsblk
```

Then:

```bash
lsblk -f
```

Check partition table details:

```bash
sudo fdisk -l
```

Check filesystem UUIDs:

```bash
sudo blkid
```

Identify:

1. Your root disk.
2. Its partitions.
3. The partition mounted at `/`.
4. The filesystem type.
5. Whether the disk uses GPT or MBR.

To inspect a particular disk's partition table:

```bash
sudo parted /dev/DISK_NAME print
```

Replace `DISK_NAME` with the actual disk device, such as `sda` or `nvme0n1`.

This is an inspection command. Do not copy an example disk name without verifying that it exists on your system.

---

## 9. Practical DevOps Scenario

### Scenario: An EC2 Instance Has an Additional EBS Volume

You have an Ubuntu EC2 instance.

The root disk contains the operating system and application.

You attach an additional EBS volume to store application data.

Your first task is to identify the new disk.

**Step 1: List block devices**

```bash
lsblk
```

**Step 2: Identify the additional disk**

Look for a disk that has appeared after attaching the EBS volume.

For example:

```text
NAME          SIZE TYPE MOUNTPOINTS
nvme0n1        20G disk
├─nvme0n1p1    19G part /
└─nvme0n1p2     1G part /boot
nvme1n1        50G disk
```

This is an illustrative layout. Actual device names and partition layouts vary.

**Step 3: Inspect the disk**

```bash
sudo fdisk -l
```

**Step 4: Check whether it already has a filesystem**

```bash
lsblk -f
```

Do not create a new partition or filesystem until you confirm that the disk is new or that its existing data can safely be replaced.

The next steps in a complete storage workflow are:

1. Create a partition if required.
2. Create a filesystem if required.
3. Create a mount point.
4. Mount the filesystem.
5. Configure persistent mounting.

We will cover these steps in the upcoming documents.

---

## 10. Important Safety Rules

Disk partitioning can cause data loss.

Follow these rules:

1. Always identify the correct disk before making changes.
2. Never assume `/dev/sdb` is the new disk.
3. Inspect existing partitions and filesystems.
4. Back up important data before modifying a disk.
5. Do not format a disk containing required data.
6. Avoid partition changes on production systems without a maintenance plan.
7. Verify the partition table after making changes.

**Important distinction:**

A partitioning command does not automatically create a filesystem.

Partitioning and filesystem creation are separate operations.

---

## 11. Practical Exercises

### Exercise 1: Identify Storage Devices

Run:

```bash
lsblk
```

Answer:

1. How many disks are visible?
2. What are their device names?
3. What is the size of each disk?
4. Which partitions are mounted?

### Exercise 2: Identify Filesystems

Run:

```bash
lsblk -f
```

Answer:

1. Which filesystem is used for `/`?
2. What is its UUID?
3. Are any partitions not mounted?

### Exercise 3: Inspect Partition Tables

Run:

```bash
sudo fdisk -l
```

Answer:

1. Does your root disk use GPT or MBR?
2. How many partitions are present?
3. What is the size of each partition?

### Exercise 4: Explore parted

Run:

```bash
sudo parted -l
```

Compare its output with:

```bash
sudo fdisk -l
```

Do not make any partition changes during these exercises.

---

## 12. Interview Questions and Answers

### Q1. What is disk partitioning?

Disk partitioning divides a storage disk into logical sections called partitions.

### Q2. What is the difference between MBR and GPT?

MBR is an older partition table format with more limited partition and disk-size support.

GPT is a modern format that supports large disks and more partitions.

### Q3. What is fdisk?

`fdisk` is a Linux command-line tool used to inspect and manage disk partition tables.

### Q4. What is parted?

`parted` is a disk partition management utility that supports MBR and GPT.

### Q5. How do you list all disks and partitions?

```bash
lsblk
```

### Q6. How do you inspect the partition table?

```bash
sudo fdisk -l
```

### Q7. What is the difference between a partition and a filesystem?

A partition is a logical section of a disk.

A filesystem organizes files and data inside a storage device or partition.

### Q8. Does creating a partition automatically create a filesystem?

No. Filesystem creation is a separate operation.

### Q9. What is GPT?

GPT stands for GUID Partition Table. It is a modern disk partitioning format.

### Q10. Why should we inspect a disk before formatting it?

Formatting can destroy access to existing data. Inspecting the disk helps prevent accidental data loss.

---

## 13. Key Takeaways

- Disk partitioning divides a disk into logical sections.
- Linux disk devices are represented under `/dev`.
- MBR and GPT are partition table formats.
- `lsblk` displays disks and partitions.
- `fdisk -l` displays partition table information.
- `parted -l` displays partition information.
- `blkid` displays filesystem UUIDs and types.
- Partition creation and filesystem creation are different operations.
- Always inspect and verify a disk before modifying it.

**Next Topic:** Creating and Managing Linux Filesystems.
