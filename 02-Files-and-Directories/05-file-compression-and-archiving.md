
# File Compression and Archiving in Linux

## 1. Introduction

Linux provides commands to compress files and combine multiple files into a single archive.

These operations are useful for:

- Application backups
- Log file management
- Transferring files between servers
- Packaging application files
- Saving disk space

### Compression vs Archiving

**Compression:**
Reduces the size of a file to save disk space.

**Archiving:**
Combines multiple files and directories into a single file.

Example:

- `gzip` compresses files.
- `tar` combines files and directories into one archive.

Important: `tar` alone does not compress files. It only creates an archive.

---

## 2. Common Linux Compression Formats

| Extension | Description |
|---|---|
| `.tar` | Archive without compression |
| `.gz` | Gzip-compressed file |
| `.tar.gz` | Tar archive compressed with gzip |
| `.tgz` | Alternative extension for `.tar.gz` |
| `.bz2` | Bzip2-compressed file |
| `.tar.bz2` | Tar archive compressed with bzip2 |
| `.xz` | XZ-compressed file |
| `.tar.xz` | Tar archive compressed with xz |
| `.zip` | ZIP archive, commonly used across operating systems |

---

## 3. Create a Practice Directory

Use a separate directory for practice.

```bash
mkdir -p ~/linux-compression-lab
cd ~/linux-compression-lab
```

Create sample files:

```bash
echo "Linux basics" > linux.txt
echo "Docker basics" > docker.txt
echo "AWS basics" > aws.txt
```

Create a directory:

```bash
mkdir documents
echo "DevOps learning notes" > documents/notes.txt
```

Check the files:

```bash
ls -R
```

---

## 4. TAR Command

`tar` stands for Tape Archive.

It combines multiple files and directories into one archive.

### Create an archive

```bash
tar -cvf backup.tar linux.txt docker.txt aws.txt
```

Options:

| Option | Meaning |
|---|---|
| `-c` | Create an archive |
| `-v` | Display files being processed |
| `-f` | Specify archive filename |

### Create an archive of a directory

```bash
tar -cvf documents.tar documents/
```

### List archive contents

```bash
tar -tvf backup.tar
```

Options:

- `-t`: List archive contents.
- `-v`: Display detailed information.
- `-f`: Specify archive filename.

### Extract an archive

```bash
tar -xvf backup.tar
```

Options:

- `-x`: Extract archive.
- `-v`: Display files being extracted.
- `-f`: Specify archive filename.

### Extract into a specific directory

```bash
mkdir extracted
tar -xvf backup.tar -C extracted/
```

`-C` specifies the destination directory.

---

## 5. GZIP Compression

`gzip` compresses files using the gzip format.

### Compress a file

```bash
gzip linux.txt
```

This creates:

```text
linux.txt.gz
```

By default, gzip removes the original file after successful compression.

### Decompress a file

```bash
gunzip linux.txt.gz
```

This restores:

```text
linux.txt
```

### Keep the original file

```bash
gzip -k linux.txt
```

The `-k` option keeps the original file.

### View compressed file information

```bash
gzip -l linux.txt.gz
```

---

## 6. Create a TAR.GZ Archive

This is one of the most commonly used formats in Linux.

It combines archiving and compression.

### Create a compressed archive

```bash
tar -czvf backup.tar.gz linux.txt docker.txt aws.txt
```

Options:

| Option | Meaning |
|---|---|
| `-c` | Create archive |
| `-z` | Compress using gzip |
| `-v` | Display processed files |
| `-f` | Specify archive filename |

### Archive an entire directory

```bash
tar -czvf documents.tar.gz documents/
```

### List archive contents

```bash
tar -tzvf backup.tar.gz
```

### Extract the archive

```bash
tar -xzvf backup.tar.gz
```

### Extract into a specific directory

```bash
mkdir backup-restore
tar -xzvf backup.tar.gz -C backup-restore/
```

---

## 7. BZIP2 Compression

BZIP2 is another compression method.

### Compress a file

```bash
bzip2 linux.txt
```

Output:

```text
linux.txt.bz2
```

By default, the original file is removed after successful compression.

### Decompress

```bash
bunzip2 linux.txt.bz2
```

### Create a TAR.BZ2 archive

```bash
tar -cjvf backup.tar.bz2 documents/
```

The `-j` option uses bzip2 compression.

### Extract TAR.BZ2

```bash
tar -xjvf backup.tar.bz2
```

---

## 8. XZ Compression

XZ is another compression format commonly used in Linux distributions and software packages.

### Compress a file

```bash
xz linux.txt
```

Output:

```text
linux.txt.xz
```

### Decompress

```bash
unxz linux.txt.xz
```

### Create a TAR.XZ archive

```bash
tar -cJvf backup.tar.xz documents/
```

The `-J` option uses xz compression.

### Extract TAR.XZ

```bash
tar -xJvf backup.tar.xz
```

---

## 9. ZIP and UNZIP Commands

ZIP is widely supported across Linux, Windows, and macOS.

### Install ZIP and UNZIP on Ubuntu

```bash
sudo apt update
sudo apt install zip unzip
```

### Compress individual files

```bash
zip files.zip linux.txt docker.txt aws.txt
```

### Compress a directory

```bash
zip -r documents.zip documents/
```

The `-r` option includes files inside directories recursively.

### List ZIP contents

```bash
unzip -l documents.zip
```

### Extract ZIP archive

```bash
unzip documents.zip
```

### Extract into a specific directory

```bash
mkdir zip-restore
unzip documents.zip -d zip-restore/
```

---

## 10. Compare Archive and Compression Commands

| Command | Purpose |
|---|---|
| `tar` | Create and extract archives |
| `gzip` | Compress files |
| `gunzip` | Decompress gzip files |
| `bzip2` | Compress files using bzip2 |
| `bunzip2` | Decompress bzip2 files |
| `xz` | Compress files using xz |
| `unxz` | Decompress xz files |
| `zip` | Create ZIP archives |
| `unzip` | Extract ZIP archives |

---

## 11. Check File Sizes

Use `ls -lh` to check file sizes:

```bash
ls -lh
```

Use `du -sh` to check the size of a directory:

```bash
du -sh documents/
```

Use `du -h` to check individual file sizes:

```bash
du -h *
```

These commands help compare original and compressed file sizes.

---

## 12. Practical DevOps Scenario

### Scenario: Application Backup

Assume an application is deployed on an Ubuntu EC2 instance.

Application directory:

```text
/opt/myapp/
```

You need to create a backup before deploying a new application version.

### Step 1: Create a backup directory

```bash
mkdir -p ~/backups
```

### Step 2: Create a compressed archive

```bash
tar -czvf ~/backups/myapp-backup.tar.gz -C /opt myapp/
```

Here:

- `-c`: Create archive.
- `-z`: Compress using gzip.
- `-v`: Show processed files.
- `-f`: Set archive filename.
- `-C /opt`: Change to `/opt` before archiving `myapp/`.

### Step 3: Verify the archive

```bash
tar -tzf ~/backups/myapp-backup.tar.gz
```

### Step 4: Check backup size

```bash
ls -lh ~/backups/myapp-backup.tar.gz
```

### Step 5: Restore into a separate test directory

```bash
mkdir -p ~/restore-test
tar -xzf ~/backups/myapp-backup.tar.gz -C ~/restore-test/
```

Check the restored files:

```bash
ls -R ~/restore-test/
```

The restored directory will be:

```text
~/restore-test/myapp/
```

Important: A backup archive is not proof that an application can be restored successfully. Test restoration and verify the application before relying on the backup.

---

## 13. Important Safety Practices

Before extracting an archive, inspect its contents:

```bash
tar -tzf backup.tar.gz
```

For ZIP:

```bash
unzip -l backup.zip
```

Recommended practices:

1. Inspect archives before extracting them.
2. Extract untrusted archives into a separate directory.
3. Avoid extracting unknown archives directly into system directories.
4. Check available disk space before extracting large archives.
5. Keep backups in a separate location from the original application.
6. Test restoration periodically.

Check available disk space:

```bash
df -h
```

---

## 14. Interview Questions and Answers

### Q1. What is the difference between compression and archiving?

Archiving combines multiple files into one file. Compression reduces file size.

### Q2. What is the purpose of the tar command?

`tar` combines files and directories into a single archive and can extract them later.

### Q3. How do you create a tar archive?

```bash
tar -cvf backup.tar directory/
```

### Q4. How do you create a compressed tar archive?

```bash
tar -czvf backup.tar.gz directory/
```

### Q5. How do you extract a tar.gz file?

```bash
tar -xzvf backup.tar.gz
```

### Q6. What is the difference between `.tar` and `.tar.gz`?

`.tar` is an archive without compression. `.tar.gz` is a tar archive compressed using gzip.

### Q7. What is the purpose of the gzip command?

It compresses files using the gzip format.

### Q8. How do you check the contents of a tar.gz archive without extracting it?

```bash
tar -tzf backup.tar.gz
```

### Q9. How do you create a ZIP archive?

```bash
zip -r backup.zip directory/
```

### Q10. Why is compression useful in DevOps?

It helps reduce backup sizes, manage logs, package application files, and transfer data efficiently.

---

## 15. Practical Exercises

Complete these exercises in your practice directory.

- [ ] Create three sample text files.
- [ ] Create a directory containing two files.
- [ ] Create a `.tar` archive.
- [ ] List the contents of the `.tar` archive.
- [ ] Extract the archive into another directory.
- [ ] Compress a file using `gzip`.
- [ ] Decompress the gzip file.
- [ ] Create a `.tar.gz` archive.
- [ ] List the contents without extracting.
- [ ] Create a `.zip` archive.
- [ ] Extract the ZIP archive into a separate directory.
- [ ] Compare the sizes of the original and compressed files.

## 16. Quick Revision

```bash
# Create tar archive
tar -cvf backup.tar directory/

# Extract tar archive
tar -xvf backup.tar

# List tar archive contents
tar -tvf backup.tar

# Create tar.gz archive
tar -czvf backup.tar.gz directory/

# Extract tar.gz archive
tar -xzvf backup.tar.gz

# List tar.gz contents
tar -tzf backup.tar.gz

# Compress a file
gzip file.txt

# Decompress a file
gunzip file.txt.gz

# Create ZIP archive
zip -r backup.zip directory/

# Extract ZIP archive
unzip backup.zip

# Check file size
ls -lh

# Check directory size
du -sh directory/

# Check disk space
df -h
```

---

## 17. Completion Checklist

- [ ] Understand archiving and compression.
- [ ] Understand the tar command.
- [ ] Understand gzip, bzip2, and xz.
- [ ] Understand ZIP and UNZIP.
- [ ] Create and extract compressed archives.
- [ ] Understand how backups are used in DevOps.
- [ ] Complete all practical exercises.
