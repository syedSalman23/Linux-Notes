
# Linux LVM - Logical Volume Management

## 1. What Is LVM?

LVM stands for Logical Volume Management.

LVM is a Linux storage management system that provides flexibility when managing disk space.

With traditional partitions, changing storage sizes can be difficult.

LVM allows us to:
- Combine multiple storage devices into a storage pool.
- Create logical volumes from that pool.
- Extend logical volumes when more storage is needed.
- Move data between physical storage devices.
- Create snapshots for specific storage operations.

### Example without LVM

Suppose a server has:

```text
Disk 1: 50 GB
    |
    v
Partition: 50 GB
    |
    v
Filesystem: ext4
```

Changing the partition size may require additional partition-management steps.

### Example with LVM

```text
Disk 1: 50 GB
Disk 2: 50 GB
      |
      v
Physical Volumes (PV)
      |
      v
Volume Group (VG)
      |
      v
Logical Volumes (LV)
      |
      v
Filesystem
      |
      v
Mount Point
```

LVM combines storage into a pool and allows logical volumes to be created from that pool.

---

## 2. Three Important LVM Components

LVM has three main components:

1. Physical Volume (PV)
2. Volume Group (VG)
3. Logical Volume (LV)

Let's understand each component.

### 1. Physical Volume (PV)

A Physical Volume is a storage device or partition initialized for use by LVM.

Examples:

```text
/dev/sdb1
/dev/sdc1
/dev/nvme1n1
```

A physical volume can be:
- A disk partition.
- An entire disk.
- Another supported block device.

The `pvcreate` command initializes a device for LVM.

Example:

```bash
sudo pvcreate /dev/sdb1
```

This is a destructive storage-management operation. Use it only on a verified device that contains no data you need.

### 2. Volume Group (VG)

A Volume Group is a storage pool created from one or more Physical Volumes.

Example:

```text
PV 1: 50 GB
PV 2: 50 GB
      |
      v
Volume Group: data_vg
      |
      v
Total capacity: Approximately 100 GB
```

The actual usable capacity may be slightly lower because of metadata and allocation requirements.

The `vgcreate` command creates a Volume Group.

Example:

```bash
sudo vgcreate data_vg /dev/sdb1 /dev/sdc1
```

### 3. Logical Volume (LV)

A Logical Volume is a virtual block device created from the available space in a Volume Group.

Example:

```text
Volume Group: data_vg
Total: 100 GB
       |
       |-- Logical Volume: app_lv (40 GB)
       |
       |-- Logical Volume: db_lv  (40 GB)
       |
       |-- Free Space:             20 GB
```

The `lvcreate` command creates a Logical Volume.

Example:

```bash
sudo lvcreate -L 40G -n app_lv data_vg
```

Explanation:

- `lvcreate`: Creates a Logical Volume.
- `-L 40G`: Requests a size of 40 GB.
- `-n app_lv`: Sets its name.
- `data_vg`: Specifies the Volume Group.

The resulting device is commonly accessible through:

```text
/dev/data_vg/app_lv
```

---

## 3. Understand the LVM Architecture

The complete LVM architecture looks like this:

```text
       Physical Disks
       /           \
      v             v
   /dev/sdb      /dev/sdc
      |             |
      v             v
     PV1           PV2
      |             |
      +------|------+
             |
             v
       Volume Group
          data_vg
             |
       +-----+-----+
       |           |
       v           v
      LV1         LV2
     app_lv      db_lv
       |           |
       v           v
     ext4        ext4
       |           |
       v           v
     /app         /db
```

Remember:

| Component | Meaning |
|---|---|
| PV | Physical Volume |
| VG | Volume Group |
| LV | Logical Volume |

Simple explanation:

- PV represents storage devices prepared for LVM.
- VG combines PV storage into a pool.
- LV provides usable virtual block devices from that pool.

---

## 4. Install LVM Tools

Ubuntu provides LVM utilities through the `lvm2` package.

Install it:

```bash
sudo apt update
sudo apt install lvm2
```

Check the installed version:

```bash
lvm version
```

Check the available commands:

```bash
which pvcreate
which vgcreate
which lvcreate
```

---

## 5. Important LVM Commands

### Physical Volume Commands

| Command | Purpose |
|---|---|
| `pvcreate` | Initialize a device for LVM |
| `pvs` | Display Physical Volumes |
| `pvdisplay` | Display detailed PV information |
| `pvscan` | Scan for Physical Volumes |
| `pvremove` | Remove LVM metadata from a PV |

Examples:

```bash
sudo pvs
```

Display detailed information:

```bash
sudo pvdisplay
```

Scan for physical volumes:

```bash
sudo pvscan
```

### Volume Group Commands

| Command | Purpose |
|---|---|
| `vgcreate` | Create a Volume Group |
| `vgs` | Display Volume Groups |
| `vgdisplay` | Display detailed VG information |
| `vgextend` | Add a PV to a VG |
| `vgreduce` | Remove a PV from a VG |
| `vgremove` | Remove a Volume Group |

Examples:

```bash
sudo vgs
```

Detailed information:

```bash
sudo vgdisplay
```

### Logical Volume Commands

| Command | Purpose |
|---|---|
| `lvcreate` | Create a Logical Volume |
| `lvs` | Display Logical Volumes |
| `lvdisplay` | Display detailed LV information |
| `lvextend` | Increase LV size |
| `lvreduce` | Reduce LV size |
| `lvremove` | Remove a Logical Volume |

Examples:

```bash
sudo lvs
```

Detailed information:

```bash
sudo lvdisplay
```

---

## 6. Complete LVM Workflow

Let's understand how to create LVM storage.

### Requirement

Suppose you have two additional 50 GB disks.

You want to combine them into a Volume Group and create a Logical Volume for application storage.

Expected layout:

```text
Disk 1: 50 GB
Disk 2: 50 GB
      |
      v
Physical Volumes
      |
      v
Volume Group: data_vg
      |
      v
Logical Volume: app_lv
      |
      v
Filesystem: ext4
      |
      v
Mount Point: /app
```

The following steps demonstrate the workflow.

**Step 1: Identify the disks**

```bash
lsblk
```

Check filesystem information:

```bash
lsblk -f
```

Identify the correct additional disks.

Do not assume that `/dev/sdb` or `/dev/sdc` is available on your system.

**Step 2: Prepare the devices**

For this example, assume the verified devices are:

```text
/dev/sdb
/dev/sdc
```

You can use whole disks as Physical Volumes.

Alternatively, create partitions and initialize those partitions as Physical Volumes.

**Step 3: Create Physical Volumes**

```bash
sudo pvcreate /dev/sdb /dev/sdc
```

This initializes both devices for LVM.

Warning: This changes storage metadata. Only use it on devices intended for LVM and containing no required data.

**Step 4: Verify Physical Volumes**

```bash
sudo pvs
```

For detailed information:

```bash
sudo pvdisplay
```

**Step 5: Create a Volume Group**

```bash
sudo vgcreate data_vg /dev/sdb /dev/sdc
```

This creates a Volume Group named `data_vg`.

The storage capacity from both Physical Volumes becomes available in the Volume Group.

**Step 6: Verify the Volume Group**

```bash
sudo vgs
```

For detailed information:

```bash
sudo vgdisplay data_vg
```

**Step 7: Create a Logical Volume**

Create a 60 GB Logical Volume:

```bash
sudo lvcreate -L 60G -n app_lv data_vg
```

Explanation:

- `-L 60G`: Logical Volume size.
- `-n app_lv`: Logical Volume name.
- `data_vg`: Volume Group name.

**Step 8: Verify the Logical Volume**

```bash
sudo lvs
```

For detailed information:

```bash
sudo lvdisplay /dev/data_vg/app_lv
```

The Logical Volume device is:

```text
/dev/data_vg/app_lv
```

**Step 9: Create a filesystem**

Create an ext4 filesystem:

```bash
sudo mkfs.ext4 /dev/data_vg/app_lv
```

Warning: Formatting creates a new filesystem and can destroy existing data on the target Logical Volume. Do not run this on an LV containing data you need.

**Step 10: Create a mount point**

```bash
sudo mkdir -p /app
```

**Step 11: Mount the Logical Volume**

```bash
sudo mount /dev/data_vg/app_lv /app
```

**Step 12: Verify the mounted filesystem**

```bash
findmnt /app
```

Check disk usage:

```bash
df -hT /app
```

Check LVM information:

```bash
sudo lvs
```

The Logical Volume is now available through `/app`.

---

## 7. How to Extend a Logical Volume

One of the important benefits of LVM is the ability to increase Logical Volume capacity when free space is available in the Volume Group.

### Scenario

Your Logical Volume currently has:

```text
Logical Volume: app_lv
Current Size: 60 GB
```

You need to increase it to 80 GB.

Assume the Volume Group has at least 20 GB of unallocated space.

**Step 1: Check Volume Group free space**

```bash
sudo vgs
```

Look at the `VFree` column.

**Step 2: Check the Logical Volume size**

```bash
sudo lvs
```

**Step 3: Extend the Logical Volume**

```bash
sudo lvextend -L 80G /dev/data_vg/app_lv
```

This sets the requested Logical Volume size to 80 GB.

Alternatively, increase it by 20 GB:

```bash
sudo lvextend -L +20G /dev/data_vg/app_lv
```

Difference:

| Command | Meaning |
|---|---|
| `-L 80G` | Set the LV size to 80 GB |
| `-L +20G` | Increase the current LV size by 20 GB |

**Step 4: Extend the filesystem**

Increasing the Logical Volume does not always increase the filesystem automatically.

For ext4:

```bash
sudo resize2fs /dev/data_vg/app_lv
```

For XFS:

```bash
sudo xfs_growfs /mount-point
```

Replace `/mount-point` with the actual mounted directory.

For example:

```bash
sudo xfs_growfs /app
```

Important:

- ext4 and XFS use different resizing tools.
- XFS grows while mounted.
- XFS cannot normally be shrunk in place.
- Confirm the filesystem type before resizing.

**Step 5: Verify the result**

```bash
sudo lvs
```

Check the filesystem:

```bash
df -hT /app
```

The LV and filesystem should now reflect the increased capacity.

---

## 8. What Is pvresize?

`pvresize` changes the size LVM recognizes for an existing Physical Volume.

It is useful when the underlying disk or partition has been expanded.

### AWS EC2 example

Suppose:

1. An EBS volume is increased from 50 GB to 100 GB.
2. Linux detects the expanded storage device.
3. LVM needs to recognize the additional capacity.

If the PV uses the entire disk:

```bash
sudo pvresize /dev/sdb
```

If the PV uses a partition:

```bash
sudo pvresize /dev/sdb1
```

The underlying partition must first be expanded when necessary.

Check the result:

```bash
sudo pvs
```

Then:

```bash
sudo vgs
```

If the expanded capacity is available in the Volume Group, you can extend a Logical Volume.

Important:

`pvresize` does not enlarge the underlying EBS volume or partition. Those storage layers must be expanded first.

The complete workflow depends on whether the PV is created on a whole disk or a partition.

---

## 9. How to Add a New Disk to an Existing Volume Group

### Scenario

Your existing Volume Group is:

```text
data_vg
```

A new 50 GB disk is attached to the server.

You want to add it to the existing storage pool.

**Step 1: Identify the new disk**

```bash
lsblk
```

**Step 2: Inspect it**

```bash
lsblk -f
```

**Step 3: Initialize it as a Physical Volume**

Assume `/dev/sdd` is the verified new disk:

```bash
sudo pvcreate /dev/sdd
```

**Step 4: Add it to the existing Volume Group**

```bash
sudo vgextend data_vg /dev/sdd
```

**Step 5: Verify the Volume Group**

```bash
sudo vgs
```

You should now see the additional capacity available in `data_vg`.

**Step 6: Extend an existing Logical Volume if required**

For example:

```bash
sudo lvextend -L +20G /dev/data_vg/app_lv
```

Then resize the filesystem using the correct filesystem tool.

Important:

Adding a disk to a Volume Group does not automatically increase the size of existing Logical Volumes.

You must extend the required Logical Volume separately.

---

## 10. What Is an LVM Snapshot?

An LVM snapshot captures a point-in-time view of a Logical Volume.

Snapshots are useful for certain backup and maintenance workflows.

Example:

```text
Logical Volume: app_lv
       |
       v
Snapshot: app_snapshot
```

A snapshot allows access to the volume's earlier data view while the original volume continues to change.

### Create a snapshot

Example:

```bash
sudo lvcreate -L 5G -s -n app_snapshot /dev/data_vg/app_lv
```

Explanation:

- `-L 5G`: Snapshot copy-on-write storage allocation.
- `-s`: Creates a snapshot.
- `-n app_snapshot`: Snapshot name.
- `/dev/data_vg/app_lv`: Original Logical Volume.

Check snapshots:

```bash
sudo lvs
```

Important:

Traditional LVM snapshots need sufficient space for changes to the original volume. If snapshot capacity is exhausted, the snapshot may become invalid.

Monitor snapshot usage and remove snapshots when they are no longer required.

LVM snapshots are not a replacement for independent backups.

Application-consistent backups may require pausing writes, filesystem freezing, or application/database-specific backup procedures.

---

## 11. Important LVM Safety Rules

LVM is powerful, but incorrect commands can cause data loss.

Follow these rules:

1. Always inspect the disk before running `pvcreate`.
2. Never assume a device name belongs to a new disk.
3. Check the available free space in a Volume Group before extending an LV.
4. Do not remove a PV until its allocated data has been moved or otherwise safely handled.
5. Never run `mkfs` on an LV containing data you need.
6. Do not reduce an LV without understanding the filesystem shrinking requirements.
7. Remember that XFS cannot normally be shrunk in place.
8. Monitor LVM snapshot capacity.
9. Back up important data before storage changes.
10. Test storage changes before performing them on production systems.

### Important: Reducing a Logical Volume

The `lvreduce` command decreases the size of an LV.

Example:

```bash
sudo lvreduce -L 40G /dev/data_vg/app_lv
```

**Do not run this command just to practise.**

If the filesystem is larger than the new LV size, data can be lost.

For ext4, the filesystem must be safely shrunk before reducing the LV.

XFS does not support normal in-place shrinking.

For beginners, focus on extending Logical Volumes first.

---

## 12. Practical DevOps Scenario

### Scenario: Application Storage Is Running Out of Space

You manage an Ubuntu EC2 instance.

An application uses this storage:

```text
Volume Group: data_vg
Logical Volume: app_lv
Mount Point: /app
Filesystem: ext4
```

Current size:

```text
Logical Volume: 50 GB
Filesystem: 50 GB
```

Monitoring reports that the application storage is nearly full.

You need to increase the storage by 20 GB.

### Step 1: Check filesystem usage

```bash
df -hT /app
```

### Step 2: Check the Logical Volume

```bash
sudo lvs
```

### Step 3: Check Volume Group free space

```bash
sudo vgs
```

If at least 20 GB is available, continue.

### Step 4: Extend the Logical Volume

```bash
sudo lvextend -L +20G /dev/data_vg/app_lv
```

### Step 5: Extend the ext4 filesystem

```bash
sudo resize2fs /dev/data_vg/app_lv
```

### Step 6: Verify the Logical Volume

```bash
sudo lvs
```

### Step 7: Verify filesystem capacity

```bash
df -hT /app
```

Expected result:

The Logical Volume and filesystem should now have approximately 70 GB of capacity, subject to filesystem metadata and reporting differences.

### Step 8: Monitor application storage

```bash
df -h /app
du -sh /app/*
```

This workflow demonstrates how LVM helps increase application storage without manually recreating the Logical Volume.

Important:

Always verify the underlying free capacity before extending storage. If the Volume Group does not have enough free space, an additional disk or expanded Physical Volume may be required.

---

## 13. LVM Commands Summary

### Physical Volume Commands

| Command | Purpose |
|---|---|
| `sudo pvcreate DEVICE` | Initialize a Physical Volume |
| `sudo pvs` | List Physical Volumes |
| `sudo pvdisplay` | Show PV details |
| `sudo pvscan` | Scan for PVs |
| `sudo pvresize DEVICE` | Resize an existing PV |
| `sudo pvremove DEVICE` | Remove PV metadata |

### Volume Group Commands

| Command | Purpose |
|---|---|
| `sudo vgcreate VG_NAME DEVICE` | Create a Volume Group |
| `sudo vgs` | List Volume Groups |
| `sudo vgdisplay` | Show VG details |
| `sudo vgextend VG_NAME DEVICE` | Add a PV to a VG |
| `sudo vgreduce VG_NAME DEVICE` | Remove a PV from a VG |
| `sudo vgremove VG_NAME` | Remove a Volume Group |

### Logical Volume Commands

| Command | Purpose |
|---|---|
| `sudo lvcreate -L SIZE -n NAME VG` | Create a Logical Volume |
| `sudo lvs` | List Logical Volumes |
| `sudo lvdisplay` | Show LV details |
| `sudo lvextend -L +SIZE LV_PATH` | Extend an LV |
| `sudo lvreduce -L SIZE LV_PATH` | Reduce an LV |
| `sudo lvremove LV_PATH` | Remove an LV |
| `sudo lvcreate -L SIZE -s -n SNAPSHOT LV_PATH` | Create a snapshot |

Warning:

Commands such as `pvcreate`, `pvremove`, `vgremove`, `lvremove`, `lvreduce`, and `mkfs` can destroy data or make storage inaccessible. Verify every target before executing them.

---

## 14. Practical Exercises

### Exercise 1: Understand LVM Components

Answer:

1. What is a Physical Volume?
2. What is a Volume Group?
3. What is a Logical Volume?
4. What is the relationship between PV, VG, and LV?

### Exercise 2: Explore LVM Commands

Install LVM tools if they are not already installed:

```bash
sudo apt update
sudo apt install lvm2
```

Run:

```bash
sudo pvs
sudo vgs
sudo lvs
```

Identify:

1. Are any Physical Volumes configured?
2. Are any Volume Groups present?
3. Are any Logical Volumes present?

Your system may not have LVM configured. Empty output is normal in that case.

### Exercise 3: Understand the LVM Architecture

Draw this architecture in your notes:

```text
Physical Disks
      |
      v
Physical Volumes
      |
      v
Volume Group
      |
      v
Logical Volumes
      |
      v
Filesystem
      |
      v
Mount Point
```

Explain each layer in your own words.

### Exercise 4: Understand Storage Expansion

A server has:

```text
Volume Group: 100 GB
Logical Volume: 60 GB
Free Space in VG: 40 GB
```

Answer:

1. Can you extend the Logical Volume by 20 GB?
2. Which command would you use?
3. After extending the LV, what must you do to increase the filesystem?
4. Which tool would you use for ext4?
5. Which tool would you use for XFS?

Do not run storage-modifying commands on your system just to answer these questions.

---

## 15. Interview Questions and Answers

### Q1. What is LVM?

LVM stands for Logical Volume Management. It provides flexible management of Linux storage.

### Q2. What are the three main components of LVM?

1. Physical Volume (PV)
2. Volume Group (VG)
3. Logical Volume (LV)

### Q3. What is a Physical Volume?

A Physical Volume is a disk, partition, or supported block device initialized for LVM.

### Q4. What is a Volume Group?

A Volume Group combines storage from one or more Physical Volumes into a storage pool.

### Q5. What is a Logical Volume?

A Logical Volume is a virtual block device created from the free space in a Volume Group.

### Q6. What is the purpose of pvcreate?

`pvcreate` initializes a device for use as an LVM Physical Volume.

### Q7. What is the purpose of vgcreate?

`vgcreate` creates a Volume Group from one or more Physical Volumes.

### Q8. What is the purpose of lvcreate?

`lvcreate` creates a Logical Volume from available Volume Group space.

### Q9. How do you check LVM information?

```bash
sudo pvs
sudo vgs
sudo lvs
```

### Q10. How do you extend a Logical Volume?

```bash
sudo lvextend -L +20G /dev/data_vg/app_lv
```

The filesystem must also be expanded when required.

### Q11. What is the difference between lvextend and lvreduce?

`lvextend` increases Logical Volume size.

`lvreduce` decreases Logical Volume size and can cause data loss if the filesystem is not safely reduced first.

### Q12. What is pvresize?

`pvresize` changes the size LVM recognizes for an existing Physical Volume.

### Q13. What is an LVM snapshot?

An LVM snapshot provides a point-in-time view of a Logical Volume and can support certain backup workflows.

### Q14. Can LVM combine multiple disks?

Yes. Multiple Physical Volumes can be combined into one Volume Group.

### Q15. Does extending an LV automatically resize its filesystem?

Not always. The filesystem must also be expanded using its appropriate resizing tool.

---

## 16. Key Takeaways

- LVM stands for Logical Volume Management.
- LVM provides flexible Linux storage management.
- PV means Physical Volume.
- VG means Volume Group.
- LV means Logical Volume.
- `pvcreate` initializes storage for LVM.
- `vgcreate` creates a storage pool.
- `lvcreate` creates a Logical Volume.
- `pvs`, `vgs`, and `lvs` display LVM information.
- `vgextend` adds storage to an existing Volume Group.
- `pvresize` updates the size recognized for a Physical Volume.
- `lvextend` increases Logical Volume capacity.
- The filesystem must also be expanded.
- LVM snapshots are not a replacement for independent backups.
- Always verify storage targets before modifying them.

**Next Topic:** Linux Disk Usage Monitoring and Troubleshooting.
