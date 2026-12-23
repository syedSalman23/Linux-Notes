
# Persistent Mounting Using /etc/fstab

## 1. What Is Persistent Mounting?

When we mount a filesystem manually using the `mount` command, that mount normally does not survive a system reboot.

Persistent mounting allows Linux to mount filesystems automatically during system startup.

Linux commonly uses the following configuration file:

```text
/etc/fstab
```

The file contains information about filesystems that should be mounted automatically.

Example:

An additional EBS volume is attached to an Ubuntu EC2 instance.

You mount it at:

```text
/data
```

Without persistent mounting, you may need to mount it again after a reboot.

By configuring `/etc/fstab`, Linux can mount it automatically during startup.

---

## 2. What Is /etc/fstab?

`/etc/fstab` stands for filesystem table.

It contains filesystem mount configuration.

View the file:

```bash
cat /etc/fstab
```

Edit it with:

```bash
sudo nano /etc/fstab
```

A typical entry looks like this:

```text
UUID=abcd-1234  /data  ext4  defaults  0  2
```

This is an example only. Use the actual UUID and filesystem type from your system.

---

## 3. Understanding the Six Fields in /etc/fstab

Each filesystem entry normally contains six fields.

Example:

```text
UUID=abcd-1234  /data  ext4  defaults  0  2
```

| Field | Value | Purpose |
|---|---|---|
| 1 | `UUID=abcd-1234` | Filesystem device or identifier |
| 2 | `/data` | Mount point |
| 3 | `ext4` | Filesystem type |
| 4 | `defaults` | Mount options |
| 5 | `0` | Dump backup setting |
| 6 | `2` | Filesystem check order |

### Field 1: Filesystem source

Identifies the filesystem to mount.

You can use:
- UUID
- LABEL
- Device path

Example:

```text
UUID=abcd-1234
```

UUIDs are generally preferred because device names such as `/dev/sdb1` can change between boots.

### Field 2: Mount point

The directory where the filesystem will be mounted.

Example:

```text
/data
```

The directory should exist before mounting.

Create it:

```bash
sudo mkdir -p /data
```

### Field 3: Filesystem type

Specifies the filesystem type.

Examples:

```text
ext4
xfs
btrfs
vfat
```

Use the actual filesystem type.

Check it with:

```bash
lsblk -f
```

### Field 4: Mount options

Specifies how Linux should mount the filesystem.

Common options:

| Option | Purpose |
|---|---|
| `defaults` | Uses default mount options |
| `ro` | Mounts as read-only |
| `rw` | Requests read-write access |
| `noatime` | Avoids updating file access timestamps during reads |
| `nofail` | Does not treat a missing device as a required mount that must succeed for boot |
| `noexec` | Prevents executing programs from the filesystem |
| `nosuid` | Ignores SUID and SGID permission effects |
| `nodev` | Does not interpret device files on the filesystem |

Use options according to the application's requirements and security policy.

### Field 5: Dump setting

This field is used by the legacy `dump` backup utility.

Common value:

```text
0
```

Most modern Linux systems use `0` here.

### Field 6: Filesystem check order

This field controls the order in which the traditional filesystem check process checks filesystems during boot.

Common values:

| Value | Meaning |
|---|---|
| `0` | Do not check this filesystem using the traditional boot-time fsck process |
| `1` | Check the root filesystem first |
| `2` | Check other filesystems after the root filesystem |

For example:

```text
UUID=abcd-1234  /data  ext4  defaults  0  2
```

For a typical XFS entry, the last field is commonly `0` because XFS uses its own recovery mechanisms rather than the traditional boot-time fsck check.

The correct value depends on the filesystem and system configuration.

---

## 4. Why Use UUID Instead of Device Name?

Linux storage devices can have different device names after reboot or hardware changes.

Example:

```text
/dev/sdb1
/dev/nvme1n1p1
```

A filesystem UUID identifies the filesystem independently of its current device name.

Display UUIDs:

```bash
sudo blkid
```

Another command:

```bash
lsblk -f
```

Example output:

```text
NAME        FSTYPE UUID        MOUNTPOINTS
nvme1n1p1   ext4   abcd-1234
```

The UUID is:

```text
abcd-1234
```

You can use it in `/etc/fstab`:

```text
UUID=abcd-1234  /data  ext4  defaults  0  2
```

Important:

Always copy the actual UUID. Do not use an example UUID from documentation.

---

## 5. Configure Persistent Mounting Step by Step

Scenario:

You have an additional disk with an ext4 filesystem.

You want to mount it automatically at:

```text
/data
```

### Step 1: Identify the storage device

```bash
lsblk
```

### Step 2: Check filesystem information

```bash
lsblk -f
```

Identify:
- Device name
- Filesystem type
- UUID
- Existing mount point

Make sure you identify the correct filesystem.

### Step 3: Get the UUID

```bash
sudo blkid
```

Copy the UUID of the intended filesystem.

### Step 4: Create the mount point

```bash
sudo mkdir -p /data
```

Check the directory:

```bash
ls -ld /data
```

Before mounting, check whether the directory contains existing files.

### Step 5: Back up the fstab file

Before editing system mount configuration, create a backup:

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
```

If the configuration is incorrect, the backup helps you recover the previous file.

### Step 6: Edit /etc/fstab

```bash
sudo nano /etc/fstab
```

Add an entry using your actual UUID.

Example:

```text
UUID=abcd-1234  /data  ext4  defaults  0  2
```

Replace:
- `abcd-1234` with the actual filesystem UUID.
- `/data` with the intended mount point.
- `ext4` with the actual filesystem type.

Save the file and exit the editor.

### Step 7: Reload systemd configuration

On systemd-based Linux systems, run:

```bash
sudo systemctl daemon-reload
```

This makes systemd reload generated mount-unit configuration associated with `/etc/fstab`.

It does not restart services.

### Step 8: Verify the fstab configuration

Run:

```bash
sudo findmnt --verify --verbose
```

This checks the filesystem table entries for configuration problems.

Read the output carefully and correct any errors before proceeding.

### Step 9: Test mounting

Run:

```bash
sudo mount -a
```

This attempts to mount filesystems configured in `/etc/fstab` that are not already mounted and are not marked `noauto`.

If the command reports an error, investigate it before rebooting.

### Step 10: Verify the mount

```bash
findmnt /data
```

Check filesystem usage:

```bash
df -hT /data
```

Check block devices:

```bash
lsblk -f
```

You should see the filesystem mounted at `/data`.

### Step 11: Reboot testing

Only after verifying the configuration and confirming that the system can safely reboot, test persistent mounting:

```bash
sudo reboot
```

After the system starts, reconnect and check:

```bash
findmnt /data
```

Also run:

```bash
df -hT /data
```

If the filesystem is mounted at `/data`, persistent mounting is working.

Important:

Do not test rebooting on a production server without an approved maintenance plan and recovery access.

---

## 6. What Is mount -a?

The command:

```bash
sudo mount -a
```

Attempts to mount all applicable filesystems configured in `/etc/fstab` that are not already mounted.

Why is it useful?

After editing `/etc/fstab`, you can test the configuration without rebooting.

Example:

```bash
sudo nano /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
```

If there is an incorrect UUID, invalid filesystem type, or mount-point problem, the command may report an error.

Important:

A successful `mount -a` does not prove that every possible boot-time condition will work. Check the result with `findmnt` and review system logs when necessary.

---

## 7. What Does nofail Mean?

The `nofail` mount option changes how the system handles a missing filesystem.

Example:

```text
UUID=abcd-1234  /data  ext4  defaults,nofail  0  2
```

If the device is missing or unavailable, the mount is not treated as a required filesystem whose failure must prevent the normal boot process.

Where is it useful?

For example:
- Optional backup disks
- Removable storage
- Additional data volumes that are not required for the operating system to start

Important:

`nofail` does not repair the missing disk or guarantee that an application can work without it.

If an application requires `/data`, it may still fail or write to the underlying directory when the filesystem is absent.

For critical application or database storage, make sure the application starts only after the required filesystem is available.

---

## 8. What Happens If /etc/fstab Is Incorrect?

An incorrect `/etc/fstab` entry can cause a filesystem mount to fail during boot.

Depending on the entry and system configuration, the system may:
- Report a mount failure.
- Enter emergency mode.
- Delay boot while waiting for a device.
- Start without an optional filesystem when `nofail` is configured.

Common mistakes:

1. Incorrect UUID.
2. Incorrect mount-point path.
3. Incorrect filesystem type.
4. Missing mount-point directory.
5. Incorrect mount options.
6. Missing or incorrect fields.
7. Referencing a device that is unavailable during boot.

### How to troubleshoot

Check the configuration:

```bash
cat /etc/fstab
```

Check filesystem UUIDs:

```bash
sudo blkid
```

Check block devices:

```bash
lsblk -f
```

Verify the configuration:

```bash
sudo findmnt --verify --verbose
```

Review system mount units:

```bash
systemctl list-units --type=mount --all
```

Check boot-related logs:

```bash
sudo journalctl -b
```

Search for mount failures:

```bash
sudo journalctl -b | grep -iE 'mount|fstab'
```

Correct the configuration only after identifying the actual problem.

If the system has entered emergency mode, follow the recovery procedure appropriate for the environment. For a cloud server, ensure that you have a supported recovery method before changing its boot configuration.

---

## 9. How to Restore the fstab Backup

Suppose you accidentally add an incorrect entry.

You can restore the backup created earlier:

```bash
sudo cp -a /etc/fstab.bak /etc/fstab
```

Then reload systemd:

```bash
sudo systemctl daemon-reload
```

Verify the restored configuration:

```bash
sudo findmnt --verify --verbose
```

Important:

This restores the copy you created earlier. It will also discard any valid changes made to `/etc/fstab` after that backup.

Do not blindly overwrite an existing configuration on a production system.

---

## 10. Practical DevOps Scenario

### Scenario: An EC2 Instance Must Mount Application Storage After Reboot

You have an Ubuntu EC2 instance.

An additional EBS volume is used to store application data.

Requirement:

The filesystem must automatically mount at:

```text
/data
```

after every reboot.

### Step 1: Inspect the disk

```bash
lsblk -f
```

### Step 2: Identify its UUID

```bash
sudo blkid
```

### Step 3: Create a mount point

```bash
sudo mkdir -p /data
```

### Step 4: Back up fstab

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
```

### Step 5: Edit fstab

```bash
sudo nano /etc/fstab
```

Add the appropriate entry:

```text
UUID=YOUR-UUID  /data  ext4  defaults  0  2
```

Replace the example values with the actual UUID, mount point, and filesystem type.

### Step 6: Reload systemd

```bash
sudo systemctl daemon-reload
```

### Step 7: Verify the configuration

```bash
sudo findmnt --verify --verbose
```

### Step 8: Test mounting

```bash
sudo mount -a
```

### Step 9: Verify the mount

```bash
findmnt /data
df -hT /data
```

### Step 10: Confirm data directory access

```bash
sudo touch /data/application-test.txt
ls -l /data
```

This confirms that the mounted filesystem is accessible.

### Step 11: Reboot testing

After verifying the configuration and confirming that reboot is safe:

```bash
sudo reboot
```

Reconnect and verify:

```bash
findmnt /data
```

The filesystem should be mounted automatically.

### DevOps takeaway

Persistent mounting is important for:
- Application data
- Database storage
- Backup directories
- Shared storage
- Additional EC2 EBS volumes

For critical applications, also configure service dependencies so the application does not start before its required storage is mounted.

---

## 11. Important Commands Summary

| Command | Purpose |
|---|---|
| `cat /etc/fstab` | Display filesystem table |
| `sudo nano /etc/fstab` | Edit filesystem table |
| `sudo blkid` | Display filesystem UUIDs |
| `lsblk -f` | Display device and filesystem information |
| `sudo cp -a /etc/fstab /etc/fstab.bak` | Back up fstab |
| `sudo systemctl daemon-reload` | Reload systemd configuration |
| `sudo findmnt --verify --verbose` | Verify fstab configuration |
| `sudo mount -a` | Mount applicable fstab entries |
| `findmnt /data` | Check a specific mount |
| `df -hT` | Check filesystem usage and type |
| `systemctl list-units --type=mount --all` | List mount units |
| `sudo journalctl -b` | Inspect current boot logs |

---

## 12. Practical Exercises

### Exercise 1: Understand fstab

Run:

```bash
cat /etc/fstab
```

Identify:

1. How many filesystem entries are present?
2. Which filesystem is mounted at `/`?
3. Which filesystem type is used?
4. What are the mount options?
5. What are the last two field values?

Do not modify the file for this exercise.

### Exercise 2: Explore UUIDs

Run:

```bash
sudo blkid
lsblk -f
```

Answer:

1. What is a filesystem UUID?
2. Why is UUID commonly preferred over a device name?
3. How can you identify which UUID belongs to a particular filesystem?

### Exercise 3: Verify fstab

Run:

```bash
sudo findmnt --verify --verbose
```

Understand:

1. What does this command check?
2. Why should you verify fstab before rebooting?
3. What can happen if an entry is incorrect?

### Exercise 4: Understand mount -a

Read the manual:

```bash
man mount
```

Find the explanation of the `-a` option.

Answer:

1. What does `mount -a` do?
2. Why is it useful after editing fstab?
3. Does it unmount existing filesystems?

### Exercise 5: Understand nofail

Find the `nofail` option in the mount documentation.

Answer:

1. What happens if an optional device is missing?
2. Why might `nofail` be useful for an optional backup volume?
3. Why should critical application storage not be treated as optional without a plan?

---

## 13. Interview Questions and Answers

### Q1. What is /etc/fstab?

`/etc/fstab` is a Linux configuration file that defines filesystems and their mount settings.

### Q2. What is persistent mounting?

Persistent mounting configures filesystems to mount automatically during system startup.

### Q3. What are the six fields in /etc/fstab?

1. Filesystem source.
2. Mount point.
3. Filesystem type.
4. Mount options.
5. Dump setting.
6. Filesystem check order.

### Q4. Why do we use UUID in fstab?

UUID identifies a filesystem independently of its current device name.

### Q5. What does mount -a do?

It attempts to mount all applicable filesystems configured in `/etc/fstab` that are not already mounted.

### Q6. What is the purpose of nofail?

It allows an optional filesystem mount failure without treating that failure as a condition that must prevent normal boot.

### Q7. Why should we back up fstab before editing?

An incorrect configuration can cause mount failures during boot. A backup helps restore the previous configuration.

### Q8. How do you verify fstab configuration?

```bash
sudo findmnt --verify --verbose
```

### Q9. What happens if the UUID in fstab is incorrect?

Linux cannot identify the intended filesystem using that UUID, so the mount may fail.

### Q10. Does mount -a require a reboot?

No. It can test and mount applicable fstab entries without rebooting.

### Q11. What is the difference between temporary and persistent mounting?

Temporary mounting is performed manually and normally does not survive reboot.

Persistent mounting is configured so that Linux mounts the filesystem automatically during startup.

### Q12. Why should we test fstab before rebooting?

An incorrect entry can cause boot-time mount failures or delays. Testing helps identify problems before restarting the system.

---

## 14. Key Takeaways

- `/etc/fstab` stores persistent filesystem mount configuration.
- Persistent mounts survive normal system reboots when configured correctly.
- UUIDs are commonly used to identify filesystems.
- The fstab format contains six fields.
- `mount -a` tests and mounts applicable fstab entries.
- `findmnt --verify --verbose` helps verify fstab configuration.
- `nofail` is useful for optional storage, but it does not solve storage availability problems.
- Always back up fstab before editing it.
- Always verify the configuration before rebooting.
- Critical applications should not start before their required storage is available.

**Next Topic:** Linux Swap Space and Memory Management.
