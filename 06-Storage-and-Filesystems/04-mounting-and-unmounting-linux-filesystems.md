
# Mounting and Unmounting Linux Filesystems

## 1. What Is Mounting?

Mounting is the process of making a filesystem accessible through a directory in Linux.

The directory used to access the filesystem is called a **mount point**.

Example:

```text
Additional Disk
      |
      v
/dev/nvme1n1p1
      |
      v
   Filesystem
      |
      v
 Mounted at
      |
      v
     /data
```

After mounting the filesystem at `/data`, you can access its files through that directory.

---

## 2. What Is a Mount Point?

A mount point is an existing directory where a filesystem is attached.

Common mount points:

| Mount Point | Purpose |
|---|---|
| `/` | Root filesystem |
| `/home` | User files |
| `/boot` | Boot-related files |
| `/var` | Variable data |
| `/mnt` | Commonly used for temporary mounts |
| `/media` | Commonly used for removable media |
| `/data` | Often used for application data |

A mount point must exist before mounting a filesystem.

Create a directory:

```bash
sudo mkdir -p /data
```

The `-p` option creates missing parent directories and does not report an error if the directory already exists.

---

## 3. How to Check Existing Mounts

Before mounting a filesystem, inspect the current storage layout.

### Command 1: findmnt

```bash
findmnt
```

Displays mounted filesystems in a tree-like format.

Check a specific mount point:

```bash
findmnt /
```

### Command 2: df -h

```bash
df -h
```

Displays filesystem space usage in a human-readable format.

### Command 3: df -Th

```bash
df -Th
```

Displays filesystem usage and filesystem types.

### Command 4: lsblk -f

```bash
lsblk -f
```

Displays:
- Disks
- Partitions
- Filesystem types
- UUIDs
- Labels
- Mount points

These commands help identify whether a filesystem is already mounted.

---

## 4. What Is the mount Command?

The `mount` command attaches a filesystem to a directory.

General syntax:

```bash
sudo mount DEVICE MOUNT_POINT
```

Example:

```bash
sudo mount /dev/nvme1n1p1 /data
```

This mounts the filesystem on `/dev/nvme1n1p1` at `/data`.

Important:

Replace the device name with the correct device from your system. Do not assume that `/dev/nvme1n1p1` exists or is unused.

### Verify the mount

```bash
findmnt /data
```

Check filesystem usage:

```bash
df -hT /data
```

Check the directory:

```bash
ls -la /data
```

---

## 5. Mount a Filesystem by UUID

Linux assigns a UUID to a filesystem.

Using a UUID can be more reliable than relying on a device name that may change.

### Step 1: Find the UUID

```bash
sudo blkid
```

Example output:

```text
/dev/nvme1n1p1: UUID="abcd-1234" TYPE="ext4"
```

The UUID above is only an example.

### Step 2: Create a mount point

```bash
sudo mkdir -p /data
```

### Step 3: Mount using the UUID

```bash
sudo mount UUID=abcd-1234 /data
```

Replace `abcd-1234` with the actual UUID.

### Step 4: Verify

```bash
findmnt /data
```

Using UUIDs is especially useful when configuring persistent mounts through `/etc/fstab`.

We will cover persistent mounting in a separate document.

---

## 6. Common Mount Options

Linux supports different mount options to control how a filesystem is accessed.

| Option | Purpose |
|---|---|
| `ro` | Mount as read-only |
| `rw` | Mount as read-write |
| `noexec` | Prevent execution of programs from the mounted filesystem |
| `nosuid` | Ignore set-user-ID and set-group-ID permissions |
| `nodev` | Do not interpret device files on the filesystem |
| `defaults` | Use the default mount options |

### Mount as read-only

```bash
sudo mount -o ro /dev/DEVICE /data
```

The filesystem is mounted as read-only.

### Mount as read-write

```bash
sudo mount -o rw /dev/DEVICE /data
```

This requests read-write access.

Whether read-write access is possible also depends on the filesystem state and other restrictions.

### Verify mount options

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS /data
```

This displays the mount point, source device, filesystem type, and active mount options.

Important:

Mount options should be selected according to application and security requirements. Do not blindly apply options to production storage.

---

## 7. What Is Remounting?

Remounting means changing the mount options of a filesystem that is already mounted.

For example, to request a read-only remount:

```bash
sudo mount -o remount,ro /data
```

To request a read-write remount:

```bash
sudo mount -o remount,rw /data
```

Verify the result:

```bash
findmnt -o TARGET,OPTIONS /data
```

Important:

A remount does not repair a damaged filesystem. The operation can fail if the filesystem is unhealthy or the requested mode is not supported.

Be careful when changing mount options on production systems because applications may depend on the existing access mode.

---

## 8. What Is the umount Command?

The `umount` command detaches a mounted filesystem from its mount point.

The command is spelled `umount`, with one `n`.

General syntax:

```bash
sudo umount MOUNT_POINT
```

Example:

```bash
sudo umount /data
```

You can also unmount using the device name:

```bash
sudo umount /dev/nvme1n1p1
```

Before unmounting, verify that the correct filesystem is being detached.

### Verify unmounting

```bash
findmnt /data
```

If the filesystem is no longer mounted there, the command should not show a mounted filesystem at that target.

Also check:

```bash
lsblk -f
```

The mount point should no longer be listed for that filesystem.

Important:

Unmounting a filesystem does not delete the filesystem or its files. It only detaches it from the directory.

---

## 9. What Does "Target Is Busy" Mean?

Sometimes you may receive this error:

```text
umount: /data: target is busy.
```

This means a process is still using the mounted filesystem.

Possible reasons:
- A terminal is currently inside `/data`.
- An application is accessing files under `/data`.
- A process has an open file on the filesystem.
- A service is using that mount point.

### Step 1: Identify processes using the mount

```bash
sudo fuser -vm /data
```

This displays processes using the mount point.

### Step 2: Find open files

```bash
sudo lsof +f -- /data
```

This lists open files associated with the filesystem.

The `lsof` command may need to be installed:

```bash
sudo apt update
sudo apt install lsof
```

### Step 3: Investigate the process

Check a process using its PID:

```bash
ps -fp PID
```

Replace `PID` with the actual process ID.

### Step 4: Stop using the filesystem safely

- Close terminals whose current directory is under `/data`.
- Stop or reconfigure applications that are using it, following the appropriate maintenance procedure.
- Make sure important writes have finished.

### Step 5: Try unmounting again

```bash
sudo umount /data
```

Important:

Do not immediately kill processes or force an unmount. First identify what is using the filesystem and understand the impact.

---

## 10. Difference Between Normal, Lazy and Forced Unmounting

### Normal unmount

```bash
sudo umount /data
```

Detaches the filesystem after active usage allows it.

This should be the normal method.

### Lazy unmount

```bash
sudo umount -l /data
```

The `-l` option performs a lazy unmount.

It detaches the filesystem from the directory hierarchy immediately and completes cleanup when references are no longer in use.

This is not a routine solution for a busy filesystem.

### Forced unmount

```bash
sudo umount -f /data
```

The `-f` option requests a forced unmount where supported, commonly in certain network filesystem situations.

It is not a general solution for local filesystem problems.

Important:

For production systems, investigate the cause of a busy mount and use a normal unmount whenever possible.

---

## 11. What Happens to Files in a Mount Point?

Suppose `/data` already contains a directory or files.

You mount another filesystem at `/data`.

The existing contents of the underlying directory become hidden while the filesystem is mounted.

They are not deleted.

Example:

Before mounting:

```text
/data/
|
|-- old-file.txt
|-- backup/
```

After mounting another filesystem at `/data`:

```text
/data/
|
|-- new-disk-file.txt
|-- application/
```

The old contents are hidden until the filesystem is unmounted.

When you unmount it, the original underlying contents become visible again.

Important:

Use an empty mount-point directory whenever possible. Check its contents before mounting.

---

## 12. What Is a Bind Mount?

A bind mount makes an existing directory accessible at another location.

It does not create a new filesystem.

Example:

```bash
sudo mkdir -p /mnt/app-data
sudo mount --bind /var/www /mnt/app-data
```

Now the contents of `/var/www` are also accessible through `/mnt/app-data`.

Verify:

```bash
findmnt /mnt/app-data
```

Unmount the bind mount:

```bash
sudo umount /mnt/app-data
```

A bind mount is useful when an application or service needs to access an existing directory through another path.

---

## 13. What Is Persistent Mounting?

A normal mount created using the `mount` command generally does not survive a reboot unless it is configured for automatic mounting.

Linux commonly uses this file:

```text
/etc/fstab
```

It contains filesystem mount configuration.

You can inspect it using:

```bash
cat /etc/fstab
```

An entry typically contains:

1. Filesystem source, often a UUID.
2. Mount point.
3. Filesystem type.
4. Mount options.
5. Dump setting.
6. Filesystem check order.

Example format:

```text
UUID=abcd-1234  /data  ext4  defaults  0  2
```

This is an example only. Do not copy it into your system without using the correct UUID and configuration.

We will study `/etc/fstab`, persistent mounts, and safe testing in the next document.

---

## 14. Practical DevOps Scenario

### Scenario: Mount an Additional EBS Volume on Ubuntu EC2

You attach a new EBS volume to an Ubuntu EC2 instance.

The requirement is to mount the filesystem at `/data` for application storage.

Assume the disk has already been partitioned and formatted.

### Step 1: Identify the new disk

```bash
lsblk
```

### Step 2: Check its filesystem

```bash
lsblk -f
```

### Step 3: Identify its UUID

```bash
sudo blkid
```

### Step 4: Create the mount-point directory

```bash
sudo mkdir -p /data
```

Check whether it contains existing files:

```bash
sudo ls -la /data
```

### Step 5: Mount the filesystem

Use the actual device or UUID.

Example using UUID:

```bash
sudo mount UUID=YOUR-UUID /data
```

Replace `YOUR-UUID` with the real UUID.

### Step 6: Verify the mount

```bash
findmnt /data
```

### Step 7: Check available storage

```bash
df -hT /data
```

### Step 8: Test file access

```bash
sudo touch /data/devops-test.txt
sudo ls -l /data
```

This confirms that the filesystem is accessible and that the current user context can write to it.

The file's ownership and permissions may need to be configured for the application that will use the directory.

### Step 9: Unmount when safe

For a maintenance test, first make sure no application or terminal is using `/data`.

Then run:

```bash
sudo umount /data
```

Verify:

```bash
findmnt /data
```

This example covers temporary mounting. For automatic mounting after reboot, configure `/etc/fstab`.

---

## 15. Important Commands Summary

| Command | Purpose |
|---|---|
| `sudo mkdir -p /data` | Create a mount-point directory |
| `findmnt` | Display mounted filesystems |
| `lsblk -f` | Display devices and filesystem details |
| `df -hT` | Display filesystem usage and type |
| `sudo blkid` | Display filesystem UUIDs and types |
| `sudo mount DEVICE /data` | Mount a filesystem |
| `sudo mount UUID=UUID /data` | Mount using a filesystem UUID |
| `sudo mount -o ro DEVICE /data` | Mount as read-only |
| `sudo mount -o remount,rw /data` | Request a read-write remount |
| `sudo umount /data` | Unmount a filesystem |
| `sudo fuser -vm /data` | Identify processes using a mount |
| `sudo lsof +f -- /data` | Find open files on a filesystem |
| `sudo mount --bind SOURCE TARGET` | Create a bind mount |

---

## 16. Practical Exercises

### Exercise 1: Explore Existing Mounts

Run:

```bash
findmnt
df -hT
lsblk -f
```

Answer:

1. Which filesystem is mounted at `/`?
2. Which filesystem is mounted at `/home`, if separate?
3. What are the filesystem types?
4. How much free space is available?

### Exercise 2: Inspect UUIDs

Run:

```bash
sudo blkid
```

Answer:

1. Which device has a UUID?
2. What filesystem type does it use?
3. Why are UUIDs useful?

### Exercise 3: Practise a Bind Mount

Create a temporary directory and bind mount:

```bash
sudo mkdir -p /tmp/source-lab
sudo mkdir -p /mnt/bind-lab
sudo touch /tmp/source-lab/test.txt
sudo mount --bind /tmp/source-lab /mnt/bind-lab
```

Check the result:

```bash
findmnt /mnt/bind-lab
ls -l /mnt/bind-lab
```

Unmount it:

```bash
sudo umount /mnt/bind-lab
```

Remove the test directories:

```bash
sudo rmdir /mnt/bind-lab
sudo rm -r /tmp/source-lab
```

Only use these cleanup commands for the temporary lab directories created above.

### Exercise 4: Explore a Busy Mount

Read the command documentation:

```bash
man umount
man mount
man findmnt
```

Understand:
1. Why can a filesystem be busy?
2. What does lazy unmount mean?
3. Why should normal unmounting be preferred?

---

## 17. Interview Questions and Answers

### Q1. What is mounting in Linux?

Mounting makes a filesystem accessible through a directory called a mount point.

### Q2. What is a mount point?

A mount point is a directory where a filesystem is attached.

### Q3. Which command is used to mount a filesystem?

```bash
sudo mount DEVICE /data
```

### Q4. Which command is used to unmount a filesystem?

```bash
sudo umount /data
```

### Q5. What is the difference between mount and umount?

`mount` attaches a filesystem to a directory.

`umount` detaches a mounted filesystem.

### Q6. Why does Linux show "target is busy" during unmounting?

A process may still be accessing files or directories on that filesystem.

### Q7. How do you identify processes using a mount point?

```bash
sudo fuser -vm /data
```

### Q8. How do you mount a filesystem using a UUID?

```bash
sudo mount UUID=YOUR-UUID /data
```

### Q9. What is a bind mount?

A bind mount makes an existing directory accessible through another directory.

### Q10. Does a normal mount command survive a reboot?

Not generally. Persistent mounting must be configured, commonly through `/etc/fstab`.

### Q11. What is a lazy unmount?

A lazy unmount detaches a filesystem from the directory hierarchy and completes cleanup when references are no longer in use.

### Q12. What happens to existing files in a mount-point directory?

They become hidden while another filesystem is mounted there. They are visible again after unmounting.

---

## 18. Key Takeaways

- Mounting makes a filesystem accessible through a directory.
- A mount point must exist before mounting.
- `mount` attaches a filesystem.
- `umount` detaches a filesystem.
- UUIDs can be used to identify filesystems.
- `findmnt` helps inspect mounted filesystems.
- `df -hT` displays filesystem usage and types.
- A busy mount usually means a process is still using it.
- Investigate processes before unmounting a busy filesystem.
- Bind mounts expose an existing directory at another path.
- `/etc/fstab` is commonly used for persistent mounting.
- Always verify the correct device before mounting or unmounting.

**Next Topic:** Persistent Mounting Using `/etc/fstab`.
