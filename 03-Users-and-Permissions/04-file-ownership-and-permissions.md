
# File Ownership and Permissions in Linux

## 1. Introduction

Linux uses ownership and permissions to control who can access files and directories.

Every file and directory has:

1. An owner (user).
2. A group owner.
3. Permissions for the owner, group, and others.

Example:

```bash
ls -l
```

Sample output:

```text
-rw-r--r-- 1 ubuntu developers 1024 Dec 23 10:00 app.log
```

Explanation:

| Field | Meaning |
|---|---|
| `-` | File type |
| `rw-` | Owner permissions |
| `r--` | Group permissions |
| `r--` | Others permissions |
| `1` | Hard link count |
| `ubuntu` | Owner |
| `developers` | Group owner |
| `1024` | File size in bytes |
| `Dec 23 10:00` | Modification time |
| `app.log` | Filename |

---

## 2. Understanding Linux File Permissions

Linux has three basic permission types.

| Permission | Symbol | Meaning |
|---|---|---|
| Read | `r` | Read file contents |
| Write | `w` | Modify file contents |
| Execute | `x` | Execute a file |

These permissions apply to three categories:

| Category | Symbol | Meaning |
|---|---|---|
| User | `u` | File owner |
| Group | `g` | Group owner |
| Others | `o` | Everyone else |
| All | `a` | User, group, and others |

Example:

```text
-rwxr-xr--
```

Explanation:

- Owner: Read, write, execute.
- Group: Read, execute.
- Others: Read only.

---

## 3. File Permissions vs Directory Permissions

Permissions behave differently for files and directories.

### File permissions

| Permission | Meaning |
|---|---|
| Read (`r`) | Read file contents |
| Write (`w`) | Modify file contents |
| Execute (`x`) | Execute the file, if it is executable |

### Directory permissions

| Permission | Meaning |
|---|---|
| Read (`r`) | List directory entries |
| Write (`w`) | Create, delete, and rename entries, subject to other restrictions |
| Execute (`x`) | Access or traverse the directory |

Important:

To access a file through a directory path, you generally need execute permission on the relevant parent directories.

---

## 4. Understanding Numeric Permissions

Linux represents permissions using numbers.

| Permission | Number |
|---|---|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

Add the numbers to calculate a permission value.

### Examples

| Permission | Calculation | Number |
|---|---|---|
| `rwx` | 4 + 2 + 1 | 7 |
| `rw-` | 4 + 2 | 6 |
| `r-x` | 4 + 1 | 5 |
| `r--` | 4 | 4 |
| `-wx` | 2 + 1 | 3 |
| `-w-` | 2 | 2 |
| `--x` | 1 | 1 |
| `---` | 0 | 0 |

### Common permission examples

| Numeric | Symbolic | Meaning |
|---|---|---|
| `777` | `rwxrwxrwx` | Everyone has full permissions |
| `755` | `rwxr-xr-x` | Owner has full access; others can read and execute |
| `750` | `rwxr-x---` | Owner has full access; group can read and execute |
| `700` | `rwx------` | Only owner has access |
| `644` | `rw-r--r--` | Owner can read/write; others can read |
| `640` | `rw-r-----` | Owner can read/write; group can read |
| `600` | `rw-------` | Only owner can read/write |

---

## 5. chmod Command

`chmod` means Change Mode.

It changes file and directory permissions.

### Method 1: Numeric permissions

Example:

```bash
chmod 755 script.sh
```

This gives:

- Owner: Read, write, execute.
- Group: Read, execute.
- Others: Read, execute.

### More examples

```bash
chmod 644 file.txt
chmod 600 secret.txt
chmod 700 private.sh
chmod 750 application/
```

### Apply permissions recursively

```bash
chmod -R 755 directory/
```

`-R` means recursive.

It applies permissions to the directory and its contents.

Warning: Avoid applying the same permissions recursively to an entire application directory without understanding its contents. Files and directories may need different permissions.

### Method 2: Symbolic permissions

You can also change permissions using symbols.

Add execute permission for the owner:

```bash
chmod u+x script.sh
```

Remove write permission from others:

```bash
chmod o-w file.txt
```

Add read permission for the group:

```bash
chmod g+r file.txt
```

Give everyone read permission:

```bash
chmod a+r file.txt
```

Give the owner full permissions:

```bash
chmod u=rwx file.txt
```

Remove all permissions from others:

```bash
chmod o= file.txt
```

---

## 6. chown Command

`chown` means Change Owner.

It changes the owner and optionally the group owner of a file or directory.

### Change file owner

```bash
sudo chown developer file.txt
```

The owner becomes `developer`.

### Change owner and group

```bash
sudo chown developer:developers file.txt
```

The owner becomes `developer`, and the group becomes `developers`.

### Change only group ownership

```bash
sudo chown :developers file.txt
```

### Change directory ownership

```bash
sudo chown developer:developers application/
```

### Change ownership recursively

```bash
sudo chown -R developer:developers application/
```

Warning: Recursive ownership changes can affect many files. Verify the target directory before running this command.

---

## 7. chgrp Command

`chgrp` means Change Group.

It changes the group ownership of files and directories.

### Change group ownership

```bash
sudo chgrp developers file.txt
```

### Change directory group ownership

```bash
sudo chgrp developers application/
```

### Change group ownership recursively

```bash
sudo chgrp -R developers application/
```

Verify ownership:

```bash
ls -l
```

---

## 8. Check File Permissions

### Using ls -l

```bash
ls -l file.txt
```

### Using stat

```bash
stat file.txt
```

Display only numeric permissions:

```bash
stat -c '%a %n' file.txt
```

Example:

```text
644 file.txt
```

Display owner and group:

```bash
stat -c '%U %G' file.txt
```

---

## 9. Special Permissions

Linux also supports special permission bits.

### 1. SUID – Set User ID

Numeric value: `4`

When set on an executable file, it causes the program to run with the effective user ID of the file owner, subject to system and filesystem behavior.

Example:

```bash
chmod u+s program
```

Check:

```bash
ls -l program
```

An `s` may appear in the owner's execute position.

Security note: SUID executables require careful security review because they can provide elevated privileges.

### 2. SGID – Set Group ID

Numeric value: `2`

On a directory, newly created files and subdirectories normally inherit the directory's group ownership.

Example:

```bash
chmod g+s shared/
```

Or:

```bash
chmod 2770 shared/
```

This is useful for shared development directories.

### 3. Sticky Bit

Numeric value: `1`

On a directory, it restricts deletion and renaming of entries so that normally only the file owner, directory owner, or a privileged user can do so.

Example:

```bash
chmod +t shared/
```

Common example:

```bash
ls -ld /tmp
```

The `/tmp` directory commonly has sticky-bit permissions.

Example permissions:

```text
drwxrwxrwt
```

---

## 10. Default Permissions: umask

`umask` controls which permission bits are removed when new files and directories are created.

Check the current umask:

```bash
umask
```

A common value is:

```text
0022
```

Typical default permissions before applying umask:

- Files: `666`
- Directories: `777`

With umask `022`:

- Files: `644`
- Directories: `755`

Example:

```bash
umask 027
```

This changes the current shell's umask.

With umask `027`:

- New files typically get `640`.
- New directories typically get `750`.

The umask removes permission bits; it does not grant permissions.

---

## 11. Practical DevOps Scenario

### Scenario: Jenkins Cannot Access an Application Directory

Imagine an application deployment directory:

```text
/opt/myapp/
```

The directory is owned by root, but the Jenkins service needs controlled access.

First, inspect the current ownership:

```bash
ls -ld /opt/myapp
```

Check the Jenkins user:

```bash
id jenkins
```

Check the Jenkins service configuration before changing ownership or permissions.

If an approved deployment group is used, you might configure:

```bash
sudo chown -R root:devops /opt/myapp
sudo chmod -R 750 /opt/myapp
```

These commands are examples, not universal fixes.

Before applying them, confirm:

1. Which files Jenkins needs to read.
2. Which directories Jenkins needs to traverse.
3. Which files Jenkins needs to modify.
4. Whether other application services depend on existing ownership.
5. Whether every file and directory should have the same permissions.

For production deployments, use the minimum required permissions.

Do not use `chmod 777` as a general solution to permission errors.

---

## 12. Practical Exercises

Use a practice directory.

### Step 1: Create a directory

```bash
mkdir -p ~/permission-lab
cd ~/permission-lab
```

### Step 2: Create a file

```bash
touch app.txt
```

### Step 3: Check current permissions

```bash
ls -l app.txt
```

### Step 4: Set permission to 644

```bash
chmod 644 app.txt
```

Verify:

```bash
stat -c '%a %n' app.txt
```

### Step 5: Set permission to 600

```bash
chmod 600 app.txt
```

### Step 6: Add execute permission

```bash
chmod u+x app.txt
```

### Step 7: Create a script

```bash
echo '#!/bin/bash' > script.sh
echo 'echo "Linux permissions practice"' >> script.sh
```

### Step 8: Make the script executable

```bash
chmod 755 script.sh
```

### Step 9: Execute the script

```bash
./script.sh
```

### Step 10: Create a directory

```bash
mkdir shared
```

### Step 11: Set directory permissions

```bash
chmod 750 shared/
```

### Step 12: Check directory permissions

```bash
ls -ld shared/
```

### Step 13: Check ownership

```bash
stat shared/
```

### Step 14: Practice umask

```bash
umask 027
touch private.txt
mkdir private-dir
```

Check:

```bash
stat -c '%a %n' private.txt private-dir
```

Expected typical permissions:

```text
640 private.txt
750 private-dir
```

### Step 15: Restore the shell's original umask

Check the value you had before changing it and restore that value.

---

## 13. Interview Questions and Answers

### Q1. What is chmod?

`chmod` changes file and directory permissions.

### Q2. What is chown?

`chown` changes file ownership.

### Q3. What is chgrp?

`chgrp` changes group ownership.

### Q4. What does chmod 755 mean?

Owner has read, write, and execute permissions. Group and others have read and execute permissions.

### Q5. What does chmod 644 mean?

Owner has read and write permissions. Group and others have read-only permissions.

### Q6. What does chmod 777 mean?

Everyone has read, write, and execute permissions. It is generally unsafe for application files.

### Q7. What is the difference between chmod and chown?

`chmod` changes permissions. `chown` changes ownership.

### Q8. What is SUID?

SUID allows an executable to run with the effective user ID of its owner.

### Q9. What is SGID?

SGID on a directory causes new files and subdirectories to inherit its group ownership.

### Q10. What is the sticky bit?

On a shared directory, it restricts users from deleting or renaming entries belonging to other users.

### Q11. What is umask?

Umask controls which permission bits are removed from default permissions when files and directories are created.

### Q12. How do you check file permissions?

```bash
ls -l file.txt
```

Or:

```bash
stat file.txt
```

---

## 14. Quick Revision

```bash
# Check permissions
ls -l file.txt

# Check detailed information
stat file.txt

# Check numeric permissions
stat -c '%a %n' file.txt

# Change permissions
chmod 755 file.txt

# Add execute permission
chmod u+x file.txt

# Remove write permission from others
chmod o-w file.txt

# Change owner
sudo chown developer file.txt

# Change owner and group
sudo chown developer:developers file.txt

# Change group
sudo chgrp developers file.txt

# Recursive ownership change
sudo chown -R developer:developers directory/

# Set SGID on directory
chmod 2770 shared/

# Set sticky bit
chmod +t shared/

# Check umask
umask
```

---

## 15. Completion Checklist

- [ ] Understand Linux file ownership.
- [ ] Understand user, group, and others permissions.
- [ ] Understand read, write, and execute permissions.
- [ ] Understand numeric permissions.
- [ ] Practice chmod.
- [ ] Practice chown.
- [ ] Practice chgrp.
- [ ] Understand SUID, SGID, and sticky bit.
- [ ] Understand umask.
- [ ] Understand how to troubleshoot permission errors.
- [ ] Complete all practical exercises.
