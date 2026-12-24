
# Linux File and Directory Security

## 1. Introduction

File and directory security is an important part of Linux system hardening.

Linux uses ownership, permissions, and access control mechanisms to determine who can access or modify files and directories.

Incorrect permissions can expose:

- Application configuration files.
- Database credentials.
- SSH private keys.
- System configuration files.
- Application logs.
- Backup files.
- Sensitive business information.

The goal is to ensure that only authorized users and processes can access sensitive data.

---

## 2. Understanding Linux File Permissions

Linux permissions control three types of access.

| Permission | Meaning | File | Directory |
|---|---|---|---|
| Read (`r`) | Read content | View file contents | List directory entries |
| Write (`w`) | Modify content | Modify file contents | Create, delete, or rename entries, subject to other controls |
| Execute (`x`) | Execute file | Run executable files or scripts | Traverse or access entries by name |

Linux permissions are assigned to three categories:

- Owner: The user who owns the file.
- Group: Members of the file's group.
- Others: Everyone else.

Example:

```bash
ls -l application.conf
```

Example output:

```text
-rw-r----- 1 ubuntu developers 1024 Dec 24 10:00 application.conf
```

Explanation:

| Field | Meaning |
|---|---|
| `-` | Regular file |
| `rw-` | Owner can read and write |
| `r--` | Group can read |
| `---` | Others have no permissions |
| `ubuntu` | Owner |
| `developers` | Group |
| `1024` | File size |

The file owner can modify the file, members of the group can read it, and other users cannot access it through these permissions.

---

## 3. Apply Secure File Permissions

Sensitive files should not have unnecessary access permissions.

### 3.1 Secure a Private Configuration File

Example:

```bash
chmod 600 application.conf
```

This means:

- Owner: Read and write.
- Group: No permissions.
- Others: No permissions.

Check the result:

```bash
ls -l application.conf
```

Expected permission representation:

```text
-rw-------
```

### 3.2 Secure a Directory

Example:

```bash
chmod 700 private-data
```

This means:

- Owner: Read, write, execute.
- Group: No permissions.
- Others: No permissions.

A directory needs execute permission for a user to traverse it.

Check:

```bash
ls -ld private-data
```

### 3.3 Common Secure Permission Patterns

| Permission | Common use |
|---|---|
| `600` | Private files |
| `640` | Files readable by owner and group |
| `644` | Files that can be read by everyone |
| `700` | Private directories and scripts |
| `750` | Directories accessible to owner and group |
| `755` | Publicly readable and traversable directories |

These are common patterns, not universal rules. Choose permissions based on the application's requirements.

For example, a web server may need read access to web files, while sensitive configuration files should have more restrictive access.

---

## 4. Secure File Ownership

Every file and directory has an owner and an associated group.

Check ownership:

```bash
ls -l application.conf
```

Change the owner:

```bash
sudo chown developer application.conf
```

Change the group:

```bash
sudo chown :developers application.conf
```

Change both owner and group:

```bash
sudo chown developer:developers application.conf
```

Change ownership recursively:

```bash
sudo chown -R developer:developers application-data/
```

**Warning:** Recursive ownership changes can affect many files and application services.

Before using `-R`:

1. Confirm the target directory.
2. Check its current ownership.
3. Understand which applications use the files.
4. Avoid applying broad ownership changes to system directories.

---

## 5. Understand Numeric Permissions

Linux numeric permissions use three values:

- Read = 4
- Write = 2
- Execute = 1

Add these values to calculate each permission category.

Example:

```text
7 = 4 + 2 + 1 = read, write, execute
6 = 4 + 2 = read, write
5 = 4 + 1 = read, execute
4 = read only
0 = no permissions
```

Example:

```bash
chmod 640 application.conf
```

Meaning:

| Category | Value | Permissions |
|---|---:|---|
| Owner | 6 | Read + Write |
| Group | 4 | Read |
| Others | 0 | No access |

The resulting permission string is:

```text
-rw-r-----
```

---

## 6. Understand umask

`umask` controls which permission bits are removed when new files and directories are created.

It helps establish default permissions.

Check the current umask:

```bash
umask
```

Example:

```text
0022
```

Display symbolic permissions:

```bash
umask -S
```

Example output:

```text
u=rwx,g=rx,o=rx
```

### 6.1 How umask Works

The usual starting permissions are:

| Object | Starting permissions |
|---|---|
| Files | `666` |
| Directories | `777` |

The umask removes permission bits from these starting values.

For example, with:

```bash
umask 027
```

Typical resulting permissions are:

| Object | Result |
|---|---|
| Files | `640` |
| Directories | `750` |

This gives:

- Owner: Full directory access or read/write file access.
- Group: Read and traverse directory access, or read-only file access.
- Others: No access.

### 6.2 Change umask Temporarily

```bash
umask 027
```

This changes the umask for the current shell and processes started from it, subject to application behavior.

Verify:

```bash
umask
```

### 6.3 Important umask Detail

A umask does not grant permissions.

It only removes permissions from the permissions requested by the application when creating an object.

It also does not automatically change permissions of existing files.

For production systems, choose a umask that matches application and operational requirements.

---

## 7. Understand Special File Permissions

Linux provides three special permission bits:

1. SUID.
2. SGID.
3. Sticky bit.

These permissions have security implications and should be understood carefully.

### 7.1 SUID - Set User ID

SUID is a special permission generally used on executable files.

When an executable has SUID enabled, it runs with the effective user ID of the file owner.

Example:

```bash
ls -l /usr/bin/passwd
```

Example permission representation:

```text
-rwsr-xr-x
```

The `s` in the owner's execute position represents SUID.

This allows the `passwd` program to perform operations that require controlled access to protected password information.

Check SUID files:

```bash
find /usr/bin -type f -perm -4000 -ls
```

Security concern:

An improperly configured or vulnerable SUID executable may provide an opportunity for privilege escalation.

Do not remove SUID permissions from system programs without understanding their purpose.

### 7.2 SGID - Set Group ID

SGID has two common behaviors.

**On executable files:**

The executable runs with the effective group ID of the file's group.

**On directories:**

New files and subdirectories generally inherit the directory's group.

Example:

```bash
sudo mkdir -p /shared/development
sudo chgrp developers /shared/development
sudo chmod 2770 /shared/development
```

The leading `2` enables SGID.

Check:

```bash
ls -ld /shared/development
```

Example permission representation:

```text
drwxrws---
```

This is useful when multiple team members need to collaborate through a shared directory.

### 7.3 Sticky Bit

The sticky bit is commonly used on shared directories.

It restricts deletion and renaming of directory entries so that, in general, only the file owner, directory owner, or a privileged process can remove or rename an entry.

Example:

```bash
ls -ld /tmp
```

Typical permissions:

```text
drwxrwxrwt
```

The final `t` indicates the sticky bit.

Set the sticky bit on a test directory:

```bash
chmod 1777 shared-temp
```

Remove it:

```bash
chmod -t shared-temp
```

Do not change the permissions of `/tmp` on a production server without understanding the consequences.

---

## 8. Identify Special Permission Files

Security reviews should include special permission checks.

### Find SUID Files

```bash
sudo find / -xdev -type f -perm -4000 -print 2>/dev/null
```

### Find SGID Files

```bash
sudo find / -xdev -type f -perm -2000 -print 2>/dev/null
```

### Find Files with Either SUID or SGID

```bash
sudo find / -xdev -type f -perm /6000 -print 2>/dev/null
```

Explanation:

| Option | Meaning |
|---|---|
| `/` | Search from the root directory |
| `-xdev` | Do not descend into other mounted filesystems |
| `-type f` | Search regular files |
| `-perm -4000` | Find files with SUID enabled |
| `-perm -2000` | Find files with SGID enabled |
| `-perm /6000` | Find files with either special bit |
| `2>/dev/null` | Hide permission-related error messages |

These commands identify files for review. They do not prove that a file is vulnerable.

Compare results against expected software packages and system configuration.

---

## 9. Identify World-Writable Files and Directories

World-writable means that the others category has write permission.

This can allow any local user to modify an object, subject to other security controls.

### Find World-Writable Directories

```bash
sudo find / -xdev -type d -perm -0002 -print 2>/dev/null
```

### Find World-Writable Files

```bash
sudo find / -xdev -type f -perm -0002 -print 2>/dev/null
```

Review every result.

Some world-writable directories are intentional.

For example, `/tmp` is normally world-writable and uses the sticky bit.

Do not automatically remove write permissions from every result.

---

## 10. Protect Sensitive Linux Files

Some Linux files contain sensitive system information.

Examples:

| File | Purpose |
|---|---|
| `/etc/shadow` | Protected password information |
| `/etc/gshadow` | Protected group information |
| `/etc/sudoers` | sudo configuration |
| `/etc/ssh/sshd_config` | SSH server configuration |
| Application `.env` files | May contain application secrets |
| SSH private keys | Private authentication credentials |

Check file permissions:

```bash
ls -l /etc/shadow
ls -l /etc/gshadow
ls -l /etc/sudoers
ls -l /etc/ssh/sshd_config
```

Do not assume that every system has identical ownership and permission settings.

Use the operating system's package defaults and security requirements as a reference.

Avoid displaying sensitive file contents in shared terminals or logs.

---

## 11. Protect SSH Key Files

SSH private keys must be protected from access by other users.

Common permission expectations:

| Path | Common permission |
|---|---|
| `~/.ssh` | `700` |
| Private key | `600` |
| `authorized_keys` | `600` |
| `known_hosts` | `644` |
| Public key | `644` |

Check permissions:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/
```

Example:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_ed25519
```

Only change files that exist and belong to the current user.

Do not apply private-key permissions to every file in `.ssh` without checking what each file does.

Never share private keys or display their contents in public logs.

---

## 12. Use ACLs for Additional Access Control

ACL stands for Access Control List.

ACLs provide more detailed access rules than the traditional owner-group-others permission model.

Example:

A file belongs to `ubuntu`, but a specific user named `developer` also needs read access.

Check existing ACLs:

```bash
getfacl application.conf
```

Grant read access:

```bash
sudo setfacl -m u:developer:r application.conf
```

Verify:

```bash
getfacl application.conf
```

Remove a user's ACL entry:

```bash
sudo setfacl -x u:developer application.conf
```

ACLs are useful when access requirements do not fit neatly into traditional Linux ownership and permission categories.

Remember that the ACL mask can limit the effective permissions of named users and groups.

---

## 13. Audit Permissions Regularly

Regular permission reviews help identify unexpected access.

Useful commands:

### Check a file

```bash
stat application.conf
```

### Check a directory

```bash
ls -ld /etc
```

### Check ownership

```bash
find /var/www -maxdepth 2 -printf '%u:%g %m %p\n'
```

This displays owner, group, numeric permissions, and path for entries within the selected depth.

### Check files owned by a specific user

```bash
sudo find /home -user developer -print
```

### Check directories with suspiciously broad permissions

```bash
sudo find /var/www -type d -perm -0002 -print
```

Always review results before changing permissions.

Avoid automated permission changes across important system directories without a tested policy.

---

## 14. Practical Lab: Secure a Test Directory

Use a test directory rather than modifying important system files.

### Step 1: Create a test directory

```bash
mkdir -p ~/linux-security-lab
```

### Step 2: Create a test file

```bash
touch ~/linux-security-lab/application.conf
```

### Step 3: Check the initial permissions

```bash
ls -l ~/linux-security-lab/
```

### Step 4: Restrict file permissions

```bash
chmod 600 ~/linux-security-lab/application.conf
```

### Step 5: Restrict directory permissions

```bash
chmod 700 ~/linux-security-lab
```

### Step 6: Check the permissions

```bash
ls -ld ~/linux-security-lab
ls -l ~/linux-security-lab/application.conf
```

Expected permissions:

Directory:

```text
drwx------
```

File:

```text
-rw-------
```

### Step 7: Check ownership

```bash
stat ~/linux-security-lab/application.conf
```

### Step 8: Explore umask

```bash
umask 027
touch ~/linux-security-lab/new-file.txt
mkdir ~/linux-security-lab/new-directory
```

Check:

```bash
ls -ld ~/linux-security-lab/new-directory
ls -l ~/linux-security-lab/new-file.txt
```

Typical expected permissions:

```text
drwxr-x--- new-directory
-rw-r----- new-file.txt
```

Exact output can vary if default ACLs or other security settings are configured.

---

## 15. Common File Security Mistakes

| Mistake | Risk | Better approach |
|---|---|---|
| Using `chmod 777` unnecessarily | Gives all users broad access | Apply minimum required permissions |
| Leaving private keys readable by others | Exposes authentication credentials | Restrict private-key access |
| Making configuration files world-readable | May expose secrets | Restrict permissions according to application needs |
| Unnecessary SUID files | Can increase privilege escalation risk | Review and minimize special permissions |
| Incorrect recursive ownership changes | Can break services or expose files | Verify target paths and ownership first |
| Ignoring ACLs | Unexpected users may have access | Review with `getfacl` |
| Using an overly permissive umask | New files may receive unnecessary access | Set a suitable umask |

---

## 16. Linux File Security in DevOps

File security is important when managing application servers and CI/CD infrastructure.

### AWS EC2

Protect:

- SSH private keys.
- Application configuration.
- Database credentials.
- Backup files.
- System configuration.

### Jenkins

Protect:

- Jenkins configuration files.
- Credential-related files.
- Build workspace contents.
- Job configuration.
- SSH keys used by pipelines.

### Docker

Protect:

- Docker daemon configuration.
- Application configuration files.
- Mounted host directories.
- Secrets used by containers.

A container's filesystem permissions do not replace host-level security.

### Kubernetes

Protect:

- Configuration files.
- Secret data.
- Mounted volumes.
- Service account credentials.
- Container filesystem access.

Apply appropriate ownership, permissions, and workload security controls.

---

## 17. Interview Questions

**1. What are Linux file permissions?**

They define which users can read, write, or execute files and access directories.

**2. What is the difference between file permissions and ownership?**

Ownership identifies the owner and group. Permissions determine the access allowed to users in each category.

**3. What is umask?**

umask removes permission bits from the default permissions requested when new files and directories are created.

**4. What does chmod 600 mean?**

The owner can read and write. Group and others have no permissions.

**5. What does chmod 755 mean?**

The owner has full permissions. Group and others have read and execute permissions.

**6. What is SUID?**

SUID is a special permission that allows an executable to run with the effective user ID of its owner.

**7. What is SGID?**

SGID is a special permission that affects group identity on executable files and group inheritance on directories.

**8. What is the sticky bit?**

It restricts deletion and renaming of entries in a shared directory to authorized owners and privileged users.

**9. Why is chmod 777 risky?**

It gives read, write, and execute permissions to the owner, group, and others.

**10. How can you find SUID files?**

```bash
sudo find / -xdev -type f -perm -4000 -print 2>/dev/null
```

**11. What is an ACL?**

An Access Control List provides additional permissions for specific users and groups.

**12. Why should SSH private keys have restricted permissions?**

To prevent unauthorized users from accessing the keys and potentially authenticating as their owner.

---

## 18. Key Takeaways

- Linux permissions control access to files and directories.
- Ownership identifies the file owner and group.
- `chmod` changes permissions.
- `chown` changes ownership.
- `umask` controls default permission restrictions.
- SUID and SGID have security implications.
- The sticky bit helps protect shared directories.
- World-writable files and directories should be reviewed.
- Sensitive configuration files require restricted access.
- SSH private keys must be protected.
- ACLs provide additional access control.
- Permission reviews are an important part of Linux hardening.
