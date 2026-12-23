
# Access Control Lists (ACL) in Linux

## 1. Introduction

ACL stands for Access Control List.

Linux standard permissions allow access to three main categories:

- Owner
- Group
- Others

But sometimes we need to give access to a specific user or group without changing the file's existing owner or group.

ACL solves this problem.

### Real-world example

Imagine an application directory:

```text
/opt/myapp/
```

The directory has:

```text
Owner: root
Group: developers
```

Now imagine:

- Developer1 needs read and write access.
- Developer2 needs read-only access.
- Developer3 should not receive additional access.

Changing the directory's group permissions might give access to all developers.

ACL allows you to grant additional permissions to individual users.

---

## 2. Why ACL Is Important in DevOps

ACL is useful for:

- Giving Jenkins access to specific files.
- Sharing application logs with selected developers.
- Providing temporary access to troubleshooting teams.
- Managing access without changing file ownership.
- Supporting multiple users with different permission requirements.

---

## 3. Check Whether ACL Is Available

Check the `getfacl` command:

```bash
which getfacl
```

Check the `setfacl` command:

```bash
which setfacl
```

If these commands are unavailable on Ubuntu, install the ACL package:

```bash
sudo apt update
sudo apt install acl
```

Verify:

```bash
getfacl --version
```

---

## 4. Understand Standard Permissions vs ACL

Standard permissions example:

```bash
ls -l app.log
```

Output:

```text
-rw-r----- 1 root developers 1024 Dec 23 10:00 app.log
```

This means:

- Owner (`root`): Read and write.
- Group (`developers`): Read only.
- Others: No access.

Suppose another user named `jenkins` needs read access.

Changing the group could affect every member of the group.

Instead, ACL can grant access directly to `jenkins`.

---

## 5. setfacl Command

`setfacl` is used to add, modify, or remove ACL permissions.

### Give a specific user read permission

```bash
sudo setfacl -m u:jenkins:r app.log
```

Explanation:

| Part | Meaning |
|---|---|
| `setfacl` | ACL management command |
| `-m` | Modify ACL |
| `u` | User |
| `jenkins` | Username |
| `r` | Read permission |
| `app.log` | Target file |

### Give a user read and write permission

```bash
sudo setfacl -m u:jenkins:rw app.log
```

### Give a user full permission

```bash
sudo setfacl -m u:jenkins:rwx app.log
```

Only grant permissions that the user actually needs.

---

## 6. Give ACL Permissions to a Group

You can also assign permissions to a specific group.

Example:

```bash
sudo setfacl -m g:developers:rw app.log
```

This grants read and write permissions to the `developers` group.

---

## 7. Check ACL Permissions

Use the `getfacl` command.

```bash
getfacl app.log
```

Example output:

```text
# file: app.log
# owner: root
# group: developers
user::rw-
user:jenkins:r--
group::r--
mask::r--
other::---
```

Explanation:

| Entry | Meaning |
|---|---|
| `user::rw-` | Owner permissions |
| `user:jenkins:r--` | Named user ACL |
| `group::r--` | Owning group permissions |
| `mask::r--` | Maximum effective permissions for named users and groups |
| `other::---` | Others permissions |

---

## 8. Important Concept: ACL Mask

The ACL mask defines the maximum effective permissions for:

- Named users, except the file owner.
- The owning group.
- Named groups.

The mask does not restrict the file owner or others entry.

Example:

```bash
sudo setfacl -m u:jenkins:rwx,m::r-- app.log
```

The named user entry requests `rwx`, but the mask allows only `r--`.

Therefore, the effective permission for Jenkins is read-only.

Check:

```bash
getfacl app.log
```

You may see:

```text
user:jenkins:rwx              #effective:r--
mask::r--
```

### Change the ACL mask

```bash
sudo setfacl -m m::rw app.log
```

Now the effective permissions can include read and write, subject to the individual ACL entry.

---

## 9. Remove ACL Permissions

### Remove a specific user's ACL

```bash
sudo setfacl -x u:jenkins app.log
```

### Remove a specific group's ACL

```bash
sudo setfacl -x g:developers app.log
```

### Remove all extended ACL entries

```bash
sudo setfacl -b app.log
```

Important:

`-b` removes extended ACL entries. It preserves the basic owner, group, and others permissions.

---

## 10. Recursive ACL Permissions

You can apply ACL permissions recursively to existing files and directories.

Example:

```bash
sudo setfacl -R -m u:jenkins:rX /opt/myapp/
```

Explanation:

- `-R`: Apply recursively.
- `-m`: Modify ACL.
- `u:jenkins`: Target user.
- `rX`: Read and conditional execute permission.

Uppercase `X` adds execute permission to directories and to files that already have execute permission for someone.

This is useful when granting read access across a directory tree without making every regular file executable.

---

## 11. Default ACL

A default ACL controls permissions inherited by newly created files and directories inside a directory.

Example:

```bash
sudo setfacl -m d:u:jenkins:rwX /opt/myapp/
```

Explanation:

- `d:` means default ACL.
- `u:jenkins` identifies the user.
- `rwX` specifies the requested permissions.

Check:

```bash
getfacl /opt/myapp/
```

You may see:

```text
default:user:jenkins:rwx
```

New files and directories inherit default ACL entries, subject to the permissions requested by the creating application and the ACL mask.

Important:

Default ACLs do not retroactively change existing files. Use recursive ACL modification when existing files also need access.

---

## 12. ACL and chmod Relationship

ACL and chmod work together.

When extended ACL entries exist, the group permission bits displayed by `ls -l` represent the ACL mask rather than necessarily showing the owning group's actual ACL entry.

Example:

```bash
ls -l app.log
```

Output:

```text
-rw-rw----+ 1 root developers 1024 Dec 23 10:00 app.log
```

The `+` symbol indicates that additional ACL information exists.

View the complete permissions:

```bash
getfacl app.log
```

Changing group-class permissions using `chmod` can change the ACL mask and therefore change the effective permissions of named users and groups.

Always verify with `getfacl` after changing permissions.

---

## 13. Practical DevOps Scenario

### Scenario: Give Jenkins Access to Application Logs

Application log directory:

```text
/var/log/myapp/
```

Suppose:

- Root owns the directory.
- Developers are the owning group.
- Jenkins needs read access.
- We do not want to change the existing ownership.

### Step 1: Check existing permissions

```bash
ls -ld /var/log/myapp/
```

### Step 2: Grant Jenkins read and directory traversal access

```bash
sudo setfacl -R -m u:jenkins:rX /var/log/myapp/
```

### Step 3: Verify ACL permissions

```bash
getfacl /var/log/myapp/
```

### Step 4: Test access

```bash
sudo -u jenkins ls /var/log/myapp/
```

If Jenkins needs to read a particular log file:

```bash
sudo -u jenkins cat /var/log/myapp/app.log
```

Important:

The user also needs execute permission on every parent directory in the path.

For example, check:

```bash
namei -l /var/log/myapp/app.log
```

This displays permissions and ownership for each path component.

Do not grant broad access to sensitive logs without authorization.

---

## 14. Backup and Restore ACL Permissions

ACL permissions can be saved and restored.

### Save ACL information

```bash
getfacl -R /opt/myapp/ > myapp-acl-backup.txt
```

### Restore ACL information

```bash
sudo setfacl --restore=myapp-acl-backup.txt
```

Important:

Restore ACLs only when the backup matches the intended files and directory structure.

Review the backup file before restoring it.

---

## 15. Practical Exercises

Use a dedicated practice directory.

### Step 1: Install ACL tools if needed

```bash
sudo apt install acl
```

### Step 2: Create test users

```bash
sudo adduser acluser1
sudo adduser acluser2
```

### Step 3: Create a practice directory

```bash
mkdir -p ~/acl-lab
cd ~/acl-lab
```

### Step 4: Create a test file

```bash
echo "Linux ACL practice" > app.txt
```

### Step 5: Check normal permissions

```bash
ls -l app.txt
```

### Step 6: Give acluser1 read permission

```bash
sudo setfacl -m u:acluser1:r app.txt
```

### Step 7: Verify ACL

```bash
getfacl app.txt
```

### Step 8: Test read access

```bash
sudo -u acluser1 cat app.txt
```

### Step 9: Give acluser2 read and write permission

```bash
sudo setfacl -m u:acluser2:rw app.txt
```

### Step 10: Verify permissions

```bash
getfacl app.txt
```

### Step 11: Test write access

```bash
sudo -u acluser2 sh -c 'echo "ACL write test" >> ~/acl-lab/app.txt'
```

Note: The target user's home directory and shell environment must permit the command to run. If this command fails because of home-directory access, test using an absolute path to the practice file instead.

### Step 12: Remove acluser1 ACL

```bash
sudo setfacl -x u:acluser1 app.txt
```

### Step 13: Remove all extended ACL entries

```bash
sudo setfacl -b app.txt
```

### Step 14: Verify

```bash
getfacl app.txt
```

### Step 15: Clean up test resources

```bash
sudo rm -rf ~/acl-lab
sudo userdel -r acluser1
sudo userdel -r acluser2
```

Only run cleanup commands after verifying that these are your test resources.

---

## 16. Interview Questions and Answers

### Q1. What is ACL in Linux?

ACL stands for Access Control List. It provides additional permissions for specific users and groups beyond standard owner, group, and others permissions.

### Q2. What is the difference between chmod and ACL?

`chmod` manages standard permission bits and the ACL mask. ACL supports additional entries for specific users and groups.

### Q3. What is setfacl?

It is used to create, modify, and remove ACL permissions.

### Q4. What is getfacl?

It displays ACL information for files and directories.

### Q5. How do you give a specific user read permission?

```bash
sudo setfacl -m u:username:r file.txt
```

### Q6. How do you remove a user's ACL?

```bash
sudo setfacl -x u:username file.txt
```

### Q7. What is the ACL mask?

It defines the maximum effective permissions for named users and groups and the owning group.

### Q8. What is a default ACL?

A default ACL defines permissions inherited by newly created files and directories inside a directory.

### Q9. What does the plus (+) symbol in ls -l indicate?

It indicates that additional ACL information is present.

### Q10. How do you back up ACL permissions?

```bash
getfacl -R /directory/ > acl-backup.txt
```

---

## 17. Quick Revision

```bash
# Install ACL tools
sudo apt install acl

# Grant user read permission
sudo setfacl -m u:username:r file.txt

# Grant user read and write permission
sudo setfacl -m u:username:rw file.txt

# Grant group permissions
sudo setfacl -m g:groupname:rw file.txt

# View ACL
getfacl file.txt

# Remove user ACL
sudo setfacl -x u:username file.txt

# Remove group ACL
sudo setfacl -x g:groupname file.txt

# Remove extended ACL entries
sudo setfacl -b file.txt

# Apply ACL recursively
sudo setfacl -R -m u:username:rX directory/

# Set default ACL
sudo setfacl -m d:u:username:rwX directory/

# Back up ACL
getfacl -R directory/ > acl-backup.txt

# Restore ACL
sudo setfacl --restore=acl-backup.txt

# Inspect path permissions
namei -l /path/to/file
```

---

## 18. Completion Checklist

- [ ] Understand what ACL is.
- [ ] Understand standard permissions vs ACL.
- [ ] Install ACL tools.
- [ ] Use setfacl.
- [ ] Use getfacl.
- [ ] Grant permissions to specific users.
- [ ] Grant permissions to groups.
- [ ] Understand the ACL mask.
- [ ] Understand default ACL.
- [ ] Remove ACL entries.
- [ ] Back up and restore ACL permissions.
- [ ] Complete all practical exercises.
