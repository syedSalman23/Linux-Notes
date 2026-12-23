
# Linux Disk Usage Monitoring and Troubleshooting

## 1. What Is Disk Usage Monitoring?

Disk usage monitoring means checking how much storage space is used and how much is available on a Linux system.

Linux servers store:

- Operating system files
- Application files
- Database files
- Application logs
- Docker images and containers
- Backup files
- Temporary files

When storage becomes full, applications may fail to write data, databases may encounter errors, and services may become unavailable.

As a DevOps engineer, monitoring disk usage is important for maintaining server availability.

---

## 2. What Happens When a Disk Becomes Full?

When a filesystem runs out of available space, possible problems include:

- Applications cannot create or update files.
- Log files cannot grow.
- Databases may fail to write data.
- Package installations and updates may fail.
- Applications may return errors.
- Services may fail to start.
- System operations may become unstable.

Example:

An application is running on an Ubuntu EC2 instance.

Its logs are stored under:

```text
/var/log/myapp/
```

If the filesystem becomes full, the application may fail when trying to write new log entries.

Important:

A full filesystem does not automatically mean the physical disk is damaged. It may simply have no available storage space.

---

## 3. Check Filesystem Disk Usage Using df

The `df` command displays filesystem-level disk usage.

### Display disk usage

```bash
df -h
```

The `-h` option displays sizes in a human-readable format.

Example output:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        20G   18G  2.0G  90% /
tmpfs           3.8G     0  3.8G   0% /dev/shm
```

This is example output.

### Understand the columns

| Column | Meaning |
|---|---|
| Filesystem | Filesystem or storage source |
| Size | Total filesystem capacity |
| Used | Space used |
| Avail | Available space for normal users |
| Use% | Percentage of space used |
| Mounted on | Mount point |

Example:

```text
/dev/root  20G  18G  2G  90% /
```

The root filesystem is 20 GB, with 18 GB used.

Its usage is 90%.

### Display filesystem types

```bash
df -Th
```

### Check a particular filesystem

```bash
df -h /
```

Check the filesystem containing application data:

```bash
df -h /var
```

### Check all mounted filesystems

```bash
df -hT
```

---

## 4. Understand the du Command

The `du` command displays disk usage of files and directories.

### Check the size of a directory

```bash
du -sh /var/log
```

Explanation:

- `du`: Displays disk usage.
- `-s`: Displays a summary.
- `-h`: Displays human-readable sizes.

### Check the size of directories inside /var

```bash
sudo du -sh /var/*
```

### Check the size of directories in the current location

```bash
du -sh ./*
```

### Display sizes of directories one level deep

```bash
sudo du -h --max-depth=1 /var
```

This helps identify which subdirectories consume the most space.

### Display disk usage for a particular application directory

```bash
sudo du -sh /opt/myapp
```

The `du` command helps investigate storage consumption at the directory and file level.

---

## 5. Difference Between df and du

Both commands are used for disk monitoring, but they provide different information.

| Feature | df | du |
|---|---|---|
| Full name | Disk Free | Disk Usage |
| Purpose | Filesystem space usage | File and directory space usage |
| Shows total filesystem capacity | Yes | No |
| Shows available filesystem space | Yes | No |
| Investigates large directories | No | Yes |
| Common command | `df -h` | `du -sh` |

### Example

First, check filesystem usage:

```bash
df -h
```

Suppose the root filesystem shows 90% usage.

Now investigate directories:

```bash
sudo du -h --max-depth=1 /
```

This helps identify which directories consume the most space.

**Simple explanation:**

- Use `df` to identify which filesystem is running out of space.
- Use `du` to investigate which directories are consuming space.

---

## 6. Find Large Files in Linux

Sometimes a single large file consumes significant storage.

The `find` command can identify large files.

### Find files larger than 100 MB

```bash
sudo find /var -type f -size +100M -ls
```

Explanation:

- `find`: Searches for files and directories.
- `/var`: Search location.
- `-type f`: Searches regular files.
- `-size +100M`: Finds files larger than 100 MB.
- `-ls`: Displays file details.

### Find files larger than 1 GB

```bash
sudo find /var -type f -size +1G -ls
```

### Find large files under the root filesystem

```bash
sudo find / -xdev -type f -size +100M -ls
```

The `-xdev` option prevents the search from crossing into other mounted filesystems.

This can help isolate the filesystem you are investigating.

### Find recently modified files

```bash
sudo find /var/log -type f -mtime -1 -ls
```

This finds regular files modified within approximately the last 24 hours.

### Find files by name

```bash
sudo find /var/log -type f -name "*.log"
```

Important:

Identifying a large file does not mean it is safe to delete. First determine which application owns it and whether it is required.

---

## 7. Find the Largest Directories and Files

You can combine `du`, `sort`, and `head` to identify large directories.

### Find the largest directories under /var

```bash
sudo du -h --max-depth=1 /var | sort -hr | head -10
```

Explanation:

- `du -h --max-depth=1 /var`: Displays directory sizes one level deep.
- `sort -hr`: Sorts human-readable sizes in descending order.
- `head -10`: Displays the first ten results.

### Find the largest files under /var

```bash
sudo find /var -xdev -type f -printf '%s %p\n' | sort -nr | head -10
```

This displays the ten largest regular files, with their sizes in bytes.

The `-printf` option is supported by GNU `find`, which is available on Ubuntu.

### Human-readable output for large files

You can inspect an individual file with:

```bash
ls -lh /path/to/file
```

---

## 8. What Are Linux Inodes?

An inode is a filesystem data structure that stores information about a file.

It contains information such as:

- File type
- File permissions
- Owner
- Group
- File size
- Timestamps
- Pointers to file data blocks

Each filesystem has a limited number of inodes.

A system can run out of inodes even when storage space is still available.

### Example

Suppose a filesystem has:

```text
Disk usage:   40%
Inode usage: 100%
```

The filesystem still has storage capacity, but it cannot create more files because there are no free inodes.

### Check inode usage

```bash
df -i
```

Example output:

```text
Filesystem      Inodes   IUsed   IFree IUse% Mounted on
/dev/root      1310720 1310720       0  100% /
```

This is example output.

### Check inode usage of a specific filesystem

```bash
df -i /
```

### Find directories containing many files

For example:

```bash
sudo find /var -xdev -type f | wc -l
```

This counts regular files under `/var` on the same filesystem.

To investigate a directory with many files:

```bash
sudo find /var/cache -xdev -type f | wc -l
```

Important:

A directory containing many small files may consume a large number of inodes without consuming much disk space.

---

## 9. What Is the Difference Between Disk Space and Inode Exhaustion?

| Feature | Disk Space Exhaustion | Inode Exhaustion |
|---|---|---|
| Meaning | No usable storage space remains | No free inodes remain |
| Check command | `df -h` | `df -i` |
| Possible cause | Large files or logs | Too many small files |
| Common symptom | Cannot write more data | Cannot create new files |

Both conditions can prevent applications from creating files.

Always check both disk space and inode usage when troubleshooting storage problems.

---

## 10. Why Do df and du Sometimes Show Different Usage?

Sometimes `df` reports high filesystem usage, but `du` cannot identify enough files to explain it.

There are several possible reasons.

### Reason 1: Deleted Files Still in Use

A process can continue holding an open file even after the file has been deleted from its directory.

The storage blocks may not be released until the process closes the file.

Example:

An application writes to a large log file.

The file is deleted, but the application still has it open.

`df` may continue to report that the storage is in use.

### Identify deleted files held open by processes

```bash
sudo lsof +L1
```

This lists open files that have been unlinked.

Inspect:
- Process name
- PID
- File name
- File size

Do not immediately terminate the process.

Investigate the application and use its supported log rotation or restart procedure when appropriate.

### Reason 2: Different Mounted Filesystems

`df` and `du` may be examining different filesystem boundaries.

Use:

```bash
findmnt
```

To limit directory usage calculations to one filesystem:

```bash
sudo du -xhd1 /
```

The `-x` option prevents crossing filesystem boundaries.

### Reason 3: Filesystem Reserved Space

Some filesystems, such as ext4, reserve a portion of their blocks for privileged processes and filesystem operation.

This means the available space reported to normal users may be smaller than the total unused space.

Inspect filesystem details:

```bash
sudo tune2fs -l /dev/DEVICE
```

This command is for ext2/ext3/ext4 filesystems.

Replace `DEVICE` with the correct filesystem device.

Do not change reserved-block settings without understanding the system's requirements.

### Reason 4: Filesystem Snapshots

Some storage systems use snapshots that retain older data blocks.

These blocks may continue consuming storage even when files are deleted from the current filesystem view.

Examples include:
- LVM snapshots
- Btrfs snapshots
- Storage-provider snapshots

Use the appropriate storage tools to inspect snapshot usage.

---

## 11. What Is ncdu?

`ncdu` stands for NCurses Disk Usage.

It is an interactive tool for exploring disk usage.

Install it on Ubuntu:

```bash
sudo apt update
sudo apt install ncdu
```

Check the version:

```bash
ncdu --version
```

Analyze a directory:

```bash
sudo ncdu /var
```

Analyze the root filesystem without crossing into other filesystems:

```bash
sudo ncdu -x /
```

The tool displays directories and files based on their disk usage.

You can navigate through directories and identify storage-heavy locations.

Important:

Use it for inspection first. Do not delete files until you have confirmed their purpose and ownership.

---

## 12. Common Directories to Monitor

Linux servers store different types of data in different directories.

| Directory | What to Monitor |
|---|---|
| `/var/log` | System and application logs |
| `/var/cache` | Cached data |
| `/tmp` | Temporary files |
| `/var/tmp` | Temporary files that may persist longer |
| `/var/lib` | Application and service data |
| `/var/lib/docker` | Docker-managed storage, when using the default data root |
| `/home` | User files |
| `/opt` | Optional application software |
| `/` | Overall root filesystem |

Example:

Check log usage:

```bash
sudo du -sh /var/log
```

Check Docker storage usage:

```bash
sudo docker system df
```

Check Docker's configured data-root location:

```bash
sudo docker info --format '{{.DockerRootDir}}'
```

Important:

Do not assume all Docker storage is under `/var/lib/docker`. The Docker data root can be configured differently.

Do not remove Docker data manually to solve a disk-space problem. First identify which images, containers, volumes, or build cache consume space and determine whether they are still required.

---

## 13. How to Troubleshoot a Full Disk

### Scenario: An Ubuntu EC2 Instance Has 95% Disk Usage

You receive a disk-space alert:

```text
Root filesystem usage: 95%
```

As a DevOps engineer, investigate step by step.

### Step 1: Identify the full filesystem

```bash
df -hT
```

Identify the filesystem with high usage.

### Step 2: Check inode usage

```bash
df -i
```

Determine whether the issue is disk capacity or inode exhaustion.

### Step 3: Investigate large directories

Suppose the root filesystem is full:

```bash
sudo du -xhd1 /
```

Identify the largest directories.

### Step 4: Investigate the largest directory

Suppose `/var` is consuming significant storage:

```bash
sudo du -h --max-depth=1 /var | sort -hr
```

### Step 5: Check log storage

```bash
sudo du -sh /var/log
```

Find large log files:

```bash
sudo find /var/log -type f -size +100M -ls
```

### Step 6: Check for deleted files still in use

```bash
sudo lsof +L1
```

Investigate any large deleted files held open by processes.

### Step 7: Check Docker usage if Docker is installed

```bash
sudo docker system df
```

Review the output before considering any cleanup.

### Step 8: Decide on the correct solution

Possible actions include:

- Configure log rotation.
- Remove confirmed unnecessary temporary files.
- Clean package caches using appropriate package-management commands.
- Remove unused Docker resources after verifying they are not required.
- Expand the filesystem or storage volume.
- Investigate application logs or memory/disk leaks.
- Review backup and retention policies.

### Step 9: Verify disk usage again

```bash
df -hT
```

Check the affected directory:

```bash
sudo du -sh /var/log
```

Important:

Do not blindly delete files under `/var`, `/var/lib`, or application directories.

Do not delete database files, active logs, Docker volumes, or application data without understanding their purpose.

---

## 14. Disk Usage Monitoring for DevOps

Disk usage can be monitored using several tools.

### Linux Commands

```bash
df -h
du -sh /var/log
df -i
```

These commands are useful for manual troubleshooting.

### Monitoring Tools

Examples:

- Prometheus
- Node Exporter
- Grafana
- AWS CloudWatch

Node Exporter provides filesystem metrics that Prometheus can collect.

Grafana can display these metrics in dashboards and help detect storage trends.

AWS CloudWatch can monitor relevant EC2 and EBS metrics. Guest filesystem usage generally requires an agent or another collection method.

### Example Monitoring Workflow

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
Grafana Dashboard
        |
        v
Disk Usage Alert
        |
        v
DevOps Engineer Investigation
```

Example:

You configure an alert when root filesystem usage crosses a chosen threshold.

The alert notifies the operations team.

The team investigates using `df`, `du`, and other diagnostic commands before deciding on corrective action.

---

## 15. Important Commands Summary

| Command | Purpose |
|---|---|
| `df -h` | Display filesystem usage |
| `df -Th` | Display filesystem usage and type |
| `df -i` | Display inode usage |
| `du -sh /var/log` | Display directory size |
| `du -h --max-depth=1 /var` | Display sizes of immediate subdirectories |
| `find /var -type f -size +100M -ls` | Find large files |
| `sort -hr` | Sort human-readable sizes |
| `head -10` | Display the first ten results |
| `findmnt` | Display mounted filesystems |
| `sudo lsof +L1` | Find open deleted files |
| `sudo ncdu /var` | Explore directory usage interactively |
| `sudo docker system df` | Display Docker storage usage |
| `free -h` | Display memory usage |

---

## 16. Practical Exercises

### Exercise 1: Check Filesystem Usage

Run:

```bash
df -h
df -Th
```

Answer:

1. Which filesystem has the highest usage?
2. How much space is available?
3. What is the filesystem type?
4. Which directory is its mount point?

### Exercise 2: Check Directory Usage

Run:

```bash
sudo du -sh /var/log
sudo du -sh /tmp
sudo du -sh /home
```

Answer:

1. Which directory uses the most storage?
2. Why might log directories become large?
3. Which command displays subdirectory sizes?

### Exercise 3: Find Large Files

Run:

```bash
sudo find /var -type f -size +100M -ls
```

Answer:

1. How many large files were found?
2. What are their locations?
3. Which applications might have created them?

Do not delete anything during this exercise.

### Exercise 4: Check Inode Usage

Run:

```bash
df -i
```

Answer:

1. What is an inode?
2. Which filesystem has the highest inode usage?
3. Can a system run out of inodes when disk space is still available?

### Exercise 5: Understand Disk Usage Differences

Read about:

```bash
sudo lsof +L1
```

Answer:

1. What is a deleted file held open by a process?
2. Why can `df` show more usage than `du`?
3. How can you investigate the process holding the file?

---

## 17. Interview Questions and Answers

### Q1. How do you check disk usage in Linux?

```bash
df -h
```

### Q2. What is the difference between df and du?

`df` displays filesystem-level usage.

`du` displays file and directory usage.

### Q3. How do you find large files?

```bash
sudo find /var -type f -size +100M -ls
```

### Q4. How do you identify the largest directories?

```bash
sudo du -h --max-depth=1 /var | sort -hr | head -10
```

### Q5. What is inode exhaustion?

Inode exhaustion occurs when a filesystem runs out of available inodes, preventing the creation of new files even if disk space remains.

### Q6. How do you check inode usage?

```bash
df -i
```

### Q7. Why can df and du show different disk usage?

Possible reasons include:
- Deleted files still held open by processes.
- Filesystem reserved blocks.
- Different filesystem boundaries.
- Filesystem snapshots.

### Q8. How do you identify deleted files still using storage?

```bash
sudo lsof +L1
```

### Q9. What is ncdu?

`ncdu` is an interactive disk-usage analysis tool that helps identify large files and directories.

### Q10. What should you do when a Linux disk is full?

First identify the affected filesystem using `df -h`.

Then investigate directories and files using `du`, `find`, and other tools.

Take corrective action only after identifying the cause.

### Q11. Can a filesystem have free disk space but no free inodes?

Yes. A filesystem can have available storage blocks but no available inodes, preventing the creation of new files.

### Q12. How do you check Docker storage usage?

```bash
sudo docker system df
```

This displays Docker's storage usage summary.

---

## 18. Key Takeaways

- Disk usage monitoring helps prevent storage-related application failures.
- `df -h` checks filesystem capacity and available space.
- `du -sh` checks directory usage.
- `find` helps identify large files.
- `df -i` checks inode usage.
- Inode exhaustion is different from disk-space exhaustion.
- Deleted files held open by processes can continue consuming storage.
- `lsof +L1` helps investigate these files.
- `ncdu` provides interactive disk-usage analysis.
- Docker storage should be investigated before removing resources.
- Monitoring tools such as Prometheus, Node Exporter, Grafana, and CloudWatch help track storage usage.
- Always investigate before deleting application or system files.

**Next Topic:** Linux Disk and Filesystem Troubleshooting.
