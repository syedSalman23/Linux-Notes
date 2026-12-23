
# Group Management in Linux

## 1. Introduction

A Linux group is a collection of users.

Groups make it easier to manage permissions for multiple users.

### Real-world example

Imagine three developers working on the same application:

```text
developer1
developer2
developer3
```

All three need access to:

```text
/opt/myapp/
```

Instead of configuring access separately for each user, create a group:

```text
developers
```

Add all three users to this group.

Now you can manage shared access using group permissions.

### Why are groups important in DevOps?

- Share application directories between developers.
- Manage Jenkins access to deployment files.
- Control access to log directories.
- Manage Docker group membership.
- Apply permissions to multiple users efficiently.

---

## 2. Types of Groups

Linux groups are generally classified into two categories.

### Primary Group

Every user has a primary group.

It is the default group associated with files created by that user, subject to directory settings and process configuration.

Check your primary group:

```bash
id
```

Example:

```text
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),27(sudo)
```

Here:

- `ubuntu` is the username.
- `1000` is the primary GID.
- `sudo` is a supplementary group.

### Supplementary Groups

A user can belong to additional groups.

Example:

```text
ubuntu
 ├── ubuntu (primary group)
 ├── sudo
 ├── docker
 └── developers
```

Check group membership:

```bash
groups ubuntu
```

---

## 3. Check Existing Groups

### Display all local groups

```bash
cat /etc/group
```

### Display a specific group

```bash
getent group developers
```

### Display your groups

```bash
groups
```

### Display another user's groups

```bash
groups ubuntu
```

### Display detailed identity information

```bash
id ubuntu
```

---

## 4. Create a New Group

Use the `groupadd` command.

### Create a group

```bash
sudo groupadd developers
```

### Verify the group

```bash
getent group developers
```

Example output:

```text
developers:x:1002:
```

Explanation:

| Field | Meaning |
|---|---|
| developers | Group name |
| x | Group password placeholder |
| 1002 | Group ID |
| Empty | No supplementary members listed |

---

## 5. Add Users to a Group

Use the `usermod` command.

### Add one user

```bash
sudo usermod -aG developers developer1
```

### Add another user

```bash
sudo usermod -aG developers developer2
```

### Add multiple users

Run the command separately for each user:

```bash
sudo usermod -aG developers developer3
```

### Verify membership

```bash
groups developer1
```

Or:

```bash
id developer1
```

Important:

Always use `-aG` when adding a supplementary group.

- `-a` means append.
- `-G` specifies supplementary groups.

Using `-G` without `-a` can replace existing supplementary group memberships.

---

## 6. Change a User's Primary Group

Use the `usermod -g` command.

Example:

```bash
sudo usermod -g developers developer1
```

This changes `developer1`'s primary group to `developers`.

Verify:

```bash
id developer1
```

Important:

Changing a user's primary group does not automatically change the group ownership of all existing files.

Review existing file ownership before making this change on a production server.

---

## 7. Remove a User from a Supplementary Group

Use `gpasswd -d`.

Example:

```bash
sudo gpasswd -d developer1 developers
```

This removes `developer1` from the `developers` group.

Verify:

```bash
groups developer1
```

Note: A user's primary group cannot be removed as a supplementary group. Change the primary group first if required.

---

## 8. Modify a Group

Use the `groupmod` command.

### Rename a group

```bash
sudo groupmod -n devops developers
```

This changes the group name from `developers` to `devops`.

Verify:

```bash
getent group devops
```

### Change a group ID

```bash
sudo groupmod -g 2000 devops
```

This changes the group's GID to `2000`.

Important:

Changing a GID does not automatically update ownership of all existing files. Review files that use the old GID before making this change.

---

## 9. Delete a Group

Use the `groupdel` command.

Example:

```bash
sudo groupdel developers
```

Verify:

```bash
getent group developers
```

Important:

- A group cannot normally be deleted while it is the primary group of a user.
- Check users and files associated with the group before deleting it.
- Deleting a group does not automatically remove group ownership from files. Files may retain the old numeric GID.

---

## 10. Important Group Management Commands

| Command | Purpose |
|---|---|
| `groupadd` | Create a group |
| `groupmod` | Modify a group |
| `groupdel` | Delete a group |
| `gpasswd` | Manage group membership and passwords |
| `usermod -aG` | Add a user to supplementary groups |
| `usermod -g` | Change a user's primary group |
| `groups` | Display group membership |
| `id` | Display UID, GID, and groups |
| `getent group` | Retrieve group information |

---

## 11. Practical DevOps Scenario

### Scenario: Shared Application Directory

Three developers need access to the same application directory.

Create a group and give it access to the shared directory.

### Step 1: Create test users

```bash
sudo adduser developer1
sudo adduser developer2
sudo adduser developer3
```

### Step 2: Create a group

```bash
sudo groupadd devteam
```

### Step 3: Add users to the group

```bash
sudo usermod -aG devteam developer1
sudo usermod -aG devteam developer2
sudo usermod -aG devteam developer3
```

### Step 4: Create a shared directory

```bash
sudo mkdir -p /opt/devteam
```

### Step 5: Change group ownership

```bash
sudo chown root:devteam /opt/devteam
```

### Step 6: Set directory permissions

```bash
sudo chmod 2770 /opt/devteam
```

Explanation:

- `2` enables the setgid bit on the directory.
- `7` gives the owner read, write, and execute permissions.
- `7` gives the group read, write, and execute permissions.
- `0` gives others no permissions.

The setgid bit helps new files and directories inherit the parent directory's group.

### Step 7: Verify ownership and permissions

```bash
ls -ld /opt/devteam
```

Example:

```text
drwxrws--- root devteam /opt/devteam
```

### Step 8: Test access

You can test access as a developer:

```bash
sudo -u developer1 touch /opt/devteam/test.txt
```

Check the file:

```bash
ls -l /opt/devteam/
```

The file should normally inherit the `devteam` group.

Important:

Users may need to start a new login session to receive updated supplementary group membership. For an immediate test, `sudo -u` generally initializes the target user's group credentials.

---

## 12. Important Concept: The Docker Group

On many Linux systems, Docker uses a group named `docker`.

Check whether the group exists:

```bash
getent group docker
```

Check its members:

```bash
groups ubuntu
```

Add a user to the Docker group:

```bash
sudo usermod -aG docker ubuntu
```

Verify:

```bash
id ubuntu
```

Important security warning:

Membership in the Docker group effectively grants root-level privileges on many Docker installations.

A user who can control the Docker daemon can often access the host filesystem and obtain powerful privileges.

Do not add users to this group unless they are trusted and authorized.

---

## 13. Practical Exercises

Use test accounts only.

### Exercise 1: Create a group

```bash
sudo groupadd testgroup
```

### Exercise 2: Verify the group

```bash
getent group testgroup
```

### Exercise 3: Create two test users

```bash
sudo adduser testuser1
sudo adduser testuser2
```

### Exercise 4: Add users to the group

```bash
sudo usermod -aG testgroup testuser1
sudo usermod -aG testgroup testuser2
```

### Exercise 5: Verify membership

```bash
groups testuser1
groups testuser2
```

### Exercise 6: Create a shared directory

```bash
sudo mkdir -p /tmp/test-shared
```

### Exercise 7: Change group ownership

```bash
sudo chown root:testgroup /tmp/test-shared
```

### Exercise 8: Set group permissions and setgid

```bash
sudo chmod 2770 /tmp/test-shared
```

### Exercise 9: Test user access

```bash
sudo -u testuser1 touch /tmp/test-shared/file1.txt
```

```bash
sudo -u testuser2 touch /tmp/test-shared/file2.txt
```

### Exercise 10: Verify files

```bash
ls -l /tmp/test-shared/
```

### Exercise 11: Remove one user from the group

```bash
sudo gpasswd -d testuser1 testgroup
```

### Exercise 12: Clean up test resources

```bash
sudo userdel -r testuser1
sudo userdel -r testuser2
sudo groupdel testgroup
sudo rm -r /tmp/test-shared
```

Only run the cleanup commands after verifying that these are the test resources you created.

---

## 14. Interview Questions and Answers

### Q1. What is a Linux group?

A group is a collection of users used to manage permissions for multiple users.

### Q2. What is the difference between primary and supplementary groups?

A primary group is the default group associated with a user's files and processes. Supplementary groups provide additional access permissions.

### Q3. How do you create a group?

```bash
sudo groupadd developers
```

### Q4. How do you add a user to a group?

```bash
sudo usermod -aG developers username
```

### Q5. What is the difference between groupadd and groupmod?

`groupadd` creates a group. `groupmod` modifies an existing group.

### Q6. How do you remove a user from a group?

```bash
sudo gpasswd -d username groupname
```

### Q7. How do you delete a group?

```bash
sudo groupdel groupname
```

### Q8. What is the purpose of /etc/group?

It stores local group account information.

### Q9. What is the purpose of the setgid bit on a directory?

It causes newly created files and subdirectories to inherit the directory's group ownership.

### Q10. Why is the Docker group considered sensitive?

Because access to the Docker daemon can provide capabilities equivalent to root access on the host.

---

## 15. Quick Revision

```bash
# Create group
sudo groupadd developers

# Add user to group
sudo usermod -aG developers username

# Change primary group
sudo usermod -g developers username

# Remove user from group
sudo gpasswd -d username developers

# Rename group
sudo groupmod -n devops developers

# Change GID
sudo groupmod -g 2000 devops

# Delete group
sudo groupdel developers

# Check group membership
groups username

# Check user and group IDs
id username

# View group information
getent group developers

# Change directory group ownership
sudo chown root:developers /opt/myapp

# Set group permissions and setgid
sudo chmod 2770 /opt/myapp
```

---

## 16. Completion Checklist

- [ ] Understand primary and supplementary groups.
- [ ] Create Linux groups.
- [ ] Add users to groups.
- [ ] Change primary groups.
- [ ] Remove users from groups.
- [ ] Rename groups.
- [ ] Change group IDs.
- [ ] Delete groups.
- [ ] Understand shared directory access.
- [ ] Understand the Docker group security risk.
- [ ] Complete all practical exercises.

