
# Introduction to Linux Users and Groups

## 1. Introduction

Linux is a multi-user operating system.

This means multiple users can access the same Linux server, and each user can have different permissions.

For example, an AWS EC2 Ubuntu server might have:

- `ubuntu` – Server administration user.
- `jenkins` – CI/CD service account.
- `www-data` – Web server service account.
- `root` – System administrator account.

Linux uses users and groups to control access to files, directories, and system resources.

### Why are users and groups important in DevOps?

As a DevOps Engineer, you may need to:

- Create users for developers.
- Manage SSH access.
- Configure Jenkins service permissions.
- Give applications access to required directories.
- Restrict unauthorized access.
- Manage file ownership.

---

## 2. Types of Linux Users

Linux users are generally classified into three categories.

### 1. Root User

The root user is the superuser in Linux.

- Has UID 0.
- Has administrative privileges.
- Can manage system configurations.
- Can create and delete users.
- Can install and remove packages.

Check the current user:

```bash
whoami
```

Switch to a root login shell when authorized:

```bash
sudo -i
```

Return to the previous user:

```bash
exit
```

Be careful when working as root because commands can affect the entire system.

### 2. Regular User

A regular user is created for normal system access.

Examples:

```text
ubuntu
developer
admin
```

Regular users normally have limited permissions.

They can perform operations allowed by their file permissions and group memberships.

### 3. System User

System users are commonly created for running services and applications.

Examples:

```text
www-data
sshd
systemd-network
```

These accounts help services run without using the root account.

A system user may not have an interactive login shell.

---

## 3. UID – User ID

UID stands for User ID.

Linux identifies each user using a numeric UID.

Example:

```bash
id
```

Sample output:

```text
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),27(sudo)
```

Explanation:

- `uid=1000` – User ID.
- `gid=1000` – Primary Group ID.
- `groups` – Groups to which the user belongs.

Check a specific user:

```bash
id ubuntu
```

Check the current username:

```bash
whoami
```

Display user identity information:

```bash
id
```

### Important UID values

| UID | Meaning |
|---|---|
| 0 | Root user |
| 1–999 | Commonly system/service accounts |
| 1000 and above | Commonly regular users |

Note: UID allocation ranges can differ between Linux distributions and configurations. Always check the actual system.

---

## 4. GID – Group ID

GID stands for Group ID.

Linux uses groups to manage permissions for multiple users.

Example:

Suppose three developers need access to the same application directory.

Instead of assigning permissions individually, create one group:

```text
developers
```

Add all three developers to that group.

Now group permissions can control their shared access.

Check your groups:

```bash
groups
```

Check another user's groups:

```bash
groups ubuntu
```

Display detailed user and group information:

```bash
id ubuntu
```

---

## 5. Important Linux User and Group Files

Linux stores local account information in specific files.

### /etc/passwd

Stores user account information.

View the file:

```bash
cat /etc/passwd
```

Example entry:

```text
ubuntu:x:1000:1000:Ubuntu:/home/ubuntu:/bin/bash
```

The fields are separated by colons (`:`).

| Field | Meaning |
|---|---|
| ubuntu | Username |
| x | Password information is stored separately |
| 1000 | UID |
| 1000 | Primary GID |
| Ubuntu | User description |
| /home/ubuntu | Home directory |
| /bin/bash | Login shell |

### /etc/shadow

Stores password hashes and password-aging information.

View it with administrative privileges:

```bash
sudo cat /etc/shadow
```

Important:

- Password hashes are stored here.
- Ordinary users normally cannot read this file.
- Never share its contents.

### /etc/group

Stores group information.

View the file:

```bash
cat /etc/group
```

Example:

```text
developers:x:1002:ubuntu
```

Explanation:

| Field | Meaning |
|---|---|
| developers | Group name |
| x | Group password placeholder |
| 1002 | GID |
| ubuntu | Supplementary group member |

### /etc/gshadow

Stores protected group authentication information.

View it with administrative privileges:

```bash
sudo cat /etc/gshadow
```

---

## 6. Important Commands for User Information

### whoami

Displays the current username.

```bash
whoami
```

### id

Displays UID, GID, and group membership.

```bash
id
```

### who

Displays users currently logged in.

```bash
who
```

### w

Displays logged-in users and their current activity.

```bash
w
```

### users

Displays usernames currently logged in.

```bash
users
```

### getent

Retrieves account information from the configured account databases.

Display a user:

```bash
getent passwd ubuntu
```

Display a group:

```bash
getent group sudo
```

`getent` can retrieve accounts from sources beyond local files, depending on system configuration.

---

## 7. Practical Exercises

Run these commands on your Ubuntu system:

### Exercise 1: Check your current user

```bash
whoami
```

### Exercise 2: Check UID and GID

```bash
id
```

### Exercise 3: Check all groups

```bash
groups
```

### Exercise 4: Check logged-in users

```bash
who
```

### Exercise 5: View user account information

```bash
getent passwd ubuntu
```

If your username is different, replace `ubuntu` with your actual username.

### Exercise 6: Find the root account entry

```bash
getent passwd root
```

### Exercise 7: Check the sudo group

```bash
getent group sudo
```

### Exercise 8: Understand the passwd fields

```bash
grep '^root:' /etc/passwd
```

Identify the UID, GID, home directory, and login shell.

---

## 8. DevOps Real-World Scenario

### Scenario: Application Service User

Imagine you deploy a web application on an Ubuntu EC2 instance.

Running every application as root is not a good security practice.

A better approach is to use a dedicated service account.

Example:

```text
Application: myapp
Service user: myapp
```

Benefits:

1. Limits unnecessary root privileges.
2. Separates application access from administrator access.
3. Makes ownership easier to manage.
4. Helps improve server security.

In the next notes, we will learn how to create users and groups and manage their permissions.

---

## 9. Interview Questions and Answers

### Q1. What is a Linux user?

A Linux user is an account used to access and interact with a Linux system.

### Q2. What is UID?

UID stands for User ID. Linux uses it to identify users.

### Q3. What is GID?

GID stands for Group ID. Linux uses it to identify groups.

### Q4. What is the root user?

The root user is the superuser with UID 0 and administrative privileges.

### Q5. What is the difference between a regular user and a system user?

A regular user is generally intended for human access. A system user is commonly used to run services and applications.

### Q6. What is /etc/passwd?

It stores local user account information, such as username, UID, GID, home directory, and login shell.

### Q7. What is /etc/shadow?

It stores password hashes and password-aging information.

### Q8. What is /etc/group?

It stores local group information, including group names, GIDs, and supplementary members.

### Q9. What is the purpose of the id command?

It displays a user's UID, primary GID, and group memberships.

### Q10. Why should applications not normally run as root?

Running applications as root gives them unnecessary administrative privileges. A dedicated service account follows the principle of least privilege.

---

## 10. Completion Checklist

- [ ] Understand Linux users.
- [ ] Understand root, regular, and system users.
- [ ] Understand UID and GID.
- [ ] Understand Linux groups.
- [ ] Understand `/etc/passwd`.
- [ ] Understand `/etc/shadow`.
- [ ] Understand `/etc/group`.
- [ ] Practice `whoami`, `id`, `groups`, `who`, and `getent`.

