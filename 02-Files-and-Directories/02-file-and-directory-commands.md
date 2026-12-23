
# Linux File and Directory Commands

## 1. Introduction

Linux provides commands to create, view, copy, move, rename, and delete files and directories.

As a DevOps engineer, you will regularly use these commands to:

- Manage application files.
- Create deployment directories.
- Inspect configuration files.
- Search for files.
- Organize project directories.
- Manage application logs.

## 2. Basic Navigation Commands

### 2.1 pwd – Print Working Directory

Displays your current directory.

```bash
pwd
```

Example output:

```text
/home/ubuntu
```

### 2.2 ls – List Directory Contents

Displays files and directories.

```bash
ls
```

Useful options:

```bash
ls -l       # Detailed listing
ls -a       # Include hidden files
ls -la      # Detailed listing including hidden files
ls -lh      # Human-readable file sizes
ls -lt      # Sort by modification time
ls -ltr     # Oldest modified files first
```

### 2.3 cd – Change Directory

Moves from one directory to another.

```bash
cd /etc
```

Move to your home directory:

```bash
cd ~
```

Move to the parent directory:

```bash
cd ..
```

Move to the previous directory:

```bash
cd -
```

Move to the root directory:

```bash
cd /
```

## 3. Creating Files and Directories

### 3.1 touch – Create an Empty File

Creates an empty file if it does not exist.

```bash
touch app.log
```

Create multiple files:

```bash
touch app.log error.log access.log
```

If a file already exists, `touch` updates its timestamps by default.

### 3.2 mkdir – Create a Directory

Creates a new directory.

```bash
mkdir devops
```

Create multiple directories:

```bash
mkdir logs backups scripts
```

Create nested directories:

```bash
mkdir -p project/backend/logs
```

The `-p` option creates missing parent directories.

## 4. Viewing File Contents

### 4.1 cat – Display File Contents

Displays the contents of a file.

```bash
cat app.log
```

Display multiple files:

```bash
cat file1.txt file2.txt
```

Create a file using redirection:

```bash
cat > notes.txt
```

Type your content and press `Ctrl + D` to finish.

Important: `>` overwrites the existing file.

### 4.2 less – View Large Files

Useful for reading large files without displaying everything at once.

```bash
less app.log
```

Useful keyboard shortcuts:

| Key | Purpose |
|---|---|
| Space | Next page |
| b | Previous page |
| /text | Search forward |
| n | Next search result |
| q | Quit |

### 4.3 head – Display the Beginning of a File

Displays the first 10 lines by default.

```bash
head app.log
```

Display the first 5 lines:

```bash
head -n 5 app.log
```

### 4.4 tail – Display the End of a File

Displays the last 10 lines by default.

```bash
tail app.log
```

Display the last 20 lines:

```bash
tail -n 20 app.log
```

Follow a log file continuously:

```bash
tail -f app.log
```

This is useful for monitoring application logs.

Press `Ctrl + C` to stop following the file.

## 5. Copying Files and Directories

### 5.1 cp – Copy Files

Copy a file:

```bash
cp app.log backup.log
```

Copy a file into another directory:

```bash
cp app.log /home/ubuntu/backups/
```

### 5.2 Copy a Directory

Use the `-r` option for recursive copying.

```bash
cp -r project project-backup
```

Copy a directory and preserve its metadata:

```bash
cp -a project project-backup
```

The `-a` option is useful for preserving permissions, timestamps, and other attributes.

## 6. Moving and Renaming Files

### 6.1 mv – Move a File

Move a file into another directory:

```bash
mv app.log /home/ubuntu/logs/
```

### 6.2 Rename a File

```bash
mv old-name.txt new-name.txt
```

### 6.3 Rename a Directory

```bash
mv old-directory new-directory
```

Note: `mv` is used for both moving and renaming files and directories.

## 7. Removing Files and Directories

### 7.1 rm – Remove a File

```bash
rm app.log
```

Remove multiple files:

```bash
rm file1.txt file2.txt
```

### 7.2 rmdir – Remove an Empty Directory

```bash
rmdir empty-directory
```

This command only removes empty directories.

### 7.3 rm -r – Remove a Directory and Its Contents

```bash
rm -r project-backup
```

This removes the directory and its contents recursively.

**Important safety rules:**

- Always check your current directory using `pwd`.
- Verify the target using `ls` before deleting.
- Avoid using `rm -rf` unless you fully understand the target and consequences.
- Never run destructive commands with broad or unclear paths.

## 8. Searching for Files

### 8.1 find – Search for Files and Directories

Find a file by name:

```bash
find /home/ubuntu -name "app.log"
```

Find all `.log` files:

```bash
find /home/ubuntu -name "*.log"
```

Find directories:

```bash
find /home/ubuntu -type d
```

Find files:

```bash
find /home/ubuntu -type f
```

Find files modified within the last day:

```bash
find /home/ubuntu -type f -mtime -1
```

### 8.2 which – Find a Command Location

Displays the location of an executable found in your PATH.

```bash
which python3
```

Example output:

```text
/usr/bin/python3
```

### 8.3 whereis – Locate a Command

Displays locations associated with a command, such as its binary and manual page.

```bash
whereis nginx
```

## 9. Comparing Files

### 9.1 diff – Compare Two Files

Create two sample files:

```bash
echo "Hello Linux" > file1.txt
echo "Hello DevOps" > file2.txt
```

Compare them:

```bash
diff file1.txt file2.txt
```

`diff` displays the differences between the files.

### 9.2 cmp – Compare Files Byte by Byte

```bash
cmp file1.txt file2.txt
```

Useful when you want to know whether two files differ.

## 10. File Information Commands

### 10.1 file – Identify File Type

```bash
file app.log
```

Displays information about the file type.

### 10.2 stat – Display File Metadata

```bash
stat app.log
```

Displays information such as:

- File size
- Permissions
- Owner
- Modification time
- Access time
- Inode number

### 10.3 du – Check Directory Size

```bash
du -sh /var/log
```

Displays the total disk usage of the directory.

### 10.4 df – Check Filesystem Space

```bash
df -h
```

Displays filesystem space usage.

Remember:

- `du` checks space used by files and directories.
- `df` checks filesystem space usage.

## 11. Wildcards in Linux

Wildcards help match multiple files.

### 11.1 Asterisk (*)

Matches zero or more characters.

```bash
ls *.log
```

Displays files ending with `.log`.

### 11.2 Question Mark (?)

Matches exactly one character.

```bash
ls file?.txt
```

Can match:

```text
file1.txt
file2.txt
fileA.txt
```

It does not match `file10.txt` because that has two characters after `file`.

### 11.3 Character Range

Matches one character from a specified range.

```bash
ls file[1-3].txt
```

Can match:

```text
file1.txt
file2.txt
file3.txt
```

## 12. Useful Command Combinations

### List only log files

```bash
ls *.log
```

### Find all configuration files ending in .conf

```bash
find /etc -type f -name "*.conf"
```

### Display the last 20 lines of a log

```bash
tail -n 20 app.log
```

### Find large files under your home directory

```bash
find "$HOME" -type f -size +100M
```

### Count files in the current directory

```bash
find . -maxdepth 1 -type f | wc -l
```

## 13. Practical DevOps Scenario

Imagine you are managing an application on an Ubuntu EC2 instance.

Your application directory is:

```text
/home/ubuntu/employee-api/
```

You need to:

1. Create a logs directory.
2. Create an application log file.
3. Add a sample log message.
4. Read the log file.
5. Create a backup.
6. Compare the original and backup.

Commands:

```bash
mkdir -p ~/employee-api/logs

touch ~/employee-api/logs/app.log

echo "Application started successfully" >> ~/employee-api/logs/app.log

cat ~/employee-api/logs/app.log

cp ~/employee-api/logs/app.log ~/employee-api/logs/app-backup.log

diff ~/employee-api/logs/app.log ~/employee-api/logs/app-backup.log
```

Expected result:

- The logs directory is created.
- The application log file is created.
- A sample message is written.
- The log is displayed.
- A backup file is created.
- `diff` produces no output because both files have the same contents.

## 14. Interview Questions

**Q1. What is the difference between `cat` and `less`?**

`cat` displays file contents directly. `less` allows you to navigate through large files page by page.

**Q2. What is the difference between `head` and `tail`?**

`head` displays the beginning of a file. `tail` displays the end of a file.

**Q3. How do you monitor a log file continuously?**

```bash
tail -f app.log
```

**Q4. How do you create nested directories?**

```bash
mkdir -p project/backend/logs
```

**Q5. What is the difference between `cp` and `mv`?**

`cp` copies files or directories. `mv` moves or renames them.

**Q6. How do you find all `.log` files?**

```bash
find /home/ubuntu -type f -name "*.log"
```

**Q7. What is the difference between `rm` and `rmdir`?**

`rm` removes files and can recursively remove directories. `rmdir` removes empty directories only.

**Q8. What is the difference between `du` and `df`?**

`du` reports file and directory disk usage. `df` reports filesystem space usage.

**Q9. What does `ls -la` do?**

It displays detailed information about files, including hidden files.

**Q10. What is the purpose of `find`?**

It searches for files and directories based on conditions such as name, type, and modification time.

## 15. Key Takeaways

- `pwd` displays the current directory.
- `ls` lists files and directories.
- `cd` changes directories.
- `touch` creates an empty file.
- `mkdir` creates directories.
- `cat`, `less`, `head`, and `tail` display file contents.
- `cp` copies files and directories.
- `mv` moves and renames files.
- `rm` removes files and directories.
- `find` searches for files and directories.
- `du` reports directory usage.
- `df` reports filesystem usage.

## 16. Completion Checklist

- [ ] Understand Linux navigation commands.
- [ ] Create files and directories.
- [ ] View file contents.
- [ ] Copy and move files.
- [ ] Rename files and directories.
- [ ] Remove files and empty directories safely.
- [ ] Search for files using `find`.
- [ ] Understand wildcards.
- [ ] Practice the DevOps scenario.
- [ ] Answer the interview questions.

## Next Topic

**Linux Note 06 – File Management and Text Processing**
