
# Linux User and Account Security

## 1. Introduction

User and account security is an important part of Linux system administration.

Every Linux user has an identity and a set of permissions.

Poor account management can create security risks, such as:

- Unauthorized access.
- Weak passwords.
- Excessive administrative privileges.
- Unused accounts.
- Compromised service accounts.
- Unauthorized access to sensitive files.

The goal is to ensure that every account has only the access it needs.

---

## 2. Linux User Account Types

Linux commonly has three categories of accounts.

### 2.1 Root Account

The root account is the system's superuser.

It has extensive administrative privileges.

Its UID is:

```text
0
```

Check the root account:

```bash
id root
```

Example output:

```text
uid=0(root) gid=0(root) groups=0(root)
```

Root can perform administrative operations such as:

- Installing packages.
- Managing users.
- Changing system configurations.
- Managing services.
- Modifying system files.

Because root has extensive privileges, direct root access should be restricted.

### 2.2 Regular User Accounts

Regular users are created for people who need to access the Linux system.

They generally have fewer privileges than root.

Example:

```bash
id ubuntu
```

A regular user can perform permitted operations without automatically having full administrative access.

### 2.3 System Accounts

System accounts are commonly used by operating system services and applications.

Examples include accounts associated with:

- Web servers.
- Databases.
- Application services.
- Background processes.

System accounts often use non-interactive login shells.

Example:

```bash
getent passwd www-data
```

A system account should generally have only the permissions needed by its service.

---

## 3. Understanding UID and GID

Linux uses numeric identifiers to manage users and groups.

### UID - User ID

UID identifies a user.

### GID - Group ID

GID identifies a group.

Check your current identity:

```bash
id
```

Example output:

```text
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),27(sudo)
```

Explanation:

| Field | Meaning |
|---|---|
| UID 1000 | User ID |
| GID 1000 | Primary group ID |
| ubuntu | Username and group name |
| sudo | Additional group membership |

On many Linux distributions, UID 0 is reserved for root, and regular user IDs commonly start at 1000. Exact allocation rules depend on the distribution and configuration.

---

## 4. Important Linux Account Files

Linux stores user and group information in system files.

### 4.1 /etc/passwd

Contains user account information.

View its contents:

```bash
cat /etc/passwd
```

Example entry:

```text
ubuntu:x:1000:1000:Ubuntu User:/home/ubuntu:/bin/bash
```

The fields are:

| Field | Meaning |
|---|---|
| ubuntu | Username |
| x | Password information is stored separately |
| 1000 | UID |
| 1000 | Primary GID |
| Ubuntu User | User description |
| /home/ubuntu | Home directory |
| /bin/bash | Login shell |

The `x` indicates that password hashes are not stored directly in this entry.

### 4.2 /etc/shadow

Contains password hashes and password-aging information.

Check its permissions:

```bash
ls -l /etc/shadow
```

Typical permissions restrict access to privileged users and an appropriate system group.

Do not display or share the contents of this file.

### 4.3 /etc/group

Contains group information.

View group entries:

```bash
cat /etc/group
```

Example:

```text
sudo:x:27:ubuntu
```

This indicates that `ubuntu` is listed as a supplementary member of the `sudo` group.

### 4.4 /etc/gshadow

Stores protected group password and membership information.

Check its permissions:

```bash
ls -l /etc/gshadow
```

Do not share its contents.

---

## 5. Check Linux User Accounts

### List users from the local passwd file

```bash
cat /etc/passwd
```

### Display usernames only

```bash
cut -d: -f1 /etc/passwd
```

### Find a particular user

```bash
getent passwd ubuntu
```

### Check the current user

```bash
whoami
```

### Check user identity and groups

```bash
id ubuntu
```

### Check supplementary groups

```bash
groups ubuntu
```

**Important:** `getent` can also retrieve account information from configured identity services, not just local files.

---

## 6. Create and Manage User Accounts Securely

### 6.1 Create a User

On Ubuntu, use:

```bash
sudo adduser developer
```

This normally creates the user, home directory, and prompts for a password and account details.

### 6.2 Verify the User

```bash
id developer
```

Check the user's home directory:

```bash
ls -ld /home/developer
```

### 6.3 Set or Change a Password

```bash
sudo passwd developer
```

This prompts for a new password.

Do not put passwords directly into shell commands or scripts because they can be exposed through command history or process information.

### 6.4 Change User Information

Example:

```bash
sudo usermod -c "Application Developer" developer
```

The `-c` option changes the user description.

### 6.5 Delete a User

Delete the account:

```bash
sudo deluser developer
```

Delete the account and its home directory:

```bash
sudo deluser --remove-home developer
```

**Warning:** Removing a home directory permanently deletes its contents. Back up anything important and verify the target account before using this command.

Never delete system accounts without understanding which services depend on them.

---

## 7. Secure Administrative Access with sudo

`sudo` allows authorized users to execute commands with elevated privileges.

Check whether your user can use sudo:

```bash
sudo -l
```

This displays the commands the current user is permitted to run through sudo.

### 7.1 Add a User to the sudo Group

On Ubuntu:

```bash
sudo usermod -aG sudo developer
```

Explanation:

| Option | Meaning |
|---|---|
| `-a` | Append the new group |
| `-G` | Specify supplementary groups |
| `sudo` | Administrative group |
| `developer` | Target username |

The user may need to start a new login session for the group membership to take effect.

Verify group membership:

```bash
id developer
```

**Security recommendation:** Give sudo access only to users who require administrative privileges.

### 7.2 Configure sudo Securely

The sudo configuration is commonly stored in:

```text
/etc/sudoers
```

To edit it safely:

```bash
sudo visudo
```

`visudo` checks the syntax before accepting changes.

Avoid editing `/etc/sudoers` directly with a normal text editor.

For individual configuration files, administrators commonly use:

```text
/etc/sudoers.d/
```

Example configuration:

```text
developer ALL=(ALL:ALL) /usr/bin/systemctl status nginx
```

This grants the user permission to run the specified command through sudo, subject to the system's sudo configuration.

Do not use broad rules such as unrestricted `NOPASSWD: ALL` without a carefully justified requirement.

---

## 8. Password Security and Aging Policies

Password aging controls how long a password remains valid and when users are warned about expiration.

### 8.1 Check Password Aging Information

Use:

```bash
sudo chage -l developer
```

This displays information such as:

- Last password change.
- Password expiration date.
- Minimum password age.
- Maximum password age.
- Warning period.
- Account expiration date.

### 8.2 Set Maximum Password Age

Example:

```bash
sudo chage -M 90 developer
```

This sets a maximum password age of 90 days.

### 8.3 Set Minimum Password Age

Example:

```bash
sudo chage -m 1 developer
```

This requires the configured minimum period before the password can be changed again.

### 8.4 Set Password Expiration Warning

Example:

```bash
sudo chage -W 7 developer
```

This configures a warning period of 7 days before password expiration.

### 8.5 Require a Password Change at Next Login

```bash
sudo chage -d 0 developer
```

This sets the last password change date to zero, requiring a password change at the next applicable login.

Password-aging requirements should follow the organization's security policy. Frequent forced changes are not automatically safer; strong unique passwords and multi-factor authentication are also important.

---

## 9. Lock and Unlock User Passwords

Locking a user's password prevents password-based login using that password.

### Lock a Password

```bash
sudo passwd -l developer
```

### Unlock a Password

```bash
sudo passwd -u developer
```

Check password status:

```bash
sudo passwd -S developer
```

**Important security detail:**

Locking a password does not necessarily disable every way of accessing the account.

For example, SSH key authentication or other authentication methods may still be possible depending on the system configuration.

For a complete account-disable procedure, consider all access methods, running processes, scheduled jobs, and service dependencies.

---

## 10. Set a Non-Interactive Login Shell

Service accounts normally do not need interactive shell access.

A non-interactive shell can reduce unnecessary login opportunities.

Check the available shell:

```bash
cat /etc/shells
```

Example:

```bash
sudo usermod -s /usr/sbin/nologin serviceuser
```

Check the configured shell:

```bash
getent passwd serviceuser
```

The final field should show:

```text
/usr/sbin/nologin
```

**Important:**

- Use a non-interactive shell for service accounts when appropriate.
- Do not change the shell of a normal user without confirming the impact.
- Some services have specific account requirements.

---

## 11. Identify Accounts That May Need Security Review

Administrators should periodically review accounts.

### 11.1 Find Accounts with UID 0

```bash
awk -F: '$3 == 0 {print $1}' /etc/passwd
```

Normally, only `root` should have UID 0.

Investigate any additional accounts because UID 0 provides root-level identity.

### 11.2 Find Accounts with Interactive Shells

```bash
awk -F: '$7 !~ /(nologin|false)$/ {print $1, $7}' /etc/passwd
```

This lists accounts whose configured shell does not end in `nologin` or `false`.

An interactive shell does not automatically mean an account is unsafe. Review whether the account needs interactive access.

### 11.3 Find Accounts with Expired Passwords

For a specific account:

```bash
sudo chage -l developer
```

Review the password expiration information.

### 11.4 Review sudo Group Membership

On Ubuntu:

```bash
getent group sudo
```

Check whether every listed user requires administrative access.

---

## 12. Monitor Account Activity

Account monitoring helps identify unexpected login activity.

### 12.1 Show Currently Logged-In Users

```bash
who
```

### 12.2 Show Recent Login History

```bash
last
```

### 12.3 Show Failed Login Attempts

On many Ubuntu systems:

```bash
sudo lastb
```

This reads the failed-login database when it is available and populated.

### 12.4 Review SSH Authentication Logs

```bash
sudo journalctl -u ssh --since "1 hour ago"
```

For systems using a traditional authentication log:

```bash
sudo grep -i "failed password" /var/log/auth.log
```

Log locations and available records depend on the system's logging configuration.

Do not assume that every failed login indicates an attack. Review source addresses, timing, account names, and other evidence.

---

## 13. Common Account Security Problems

| Problem | Security risk | Recommended action |
|---|---|---|
| Weak passwords | Account compromise | Use strong, unique credentials |
| Unused accounts | Unnecessary access | Review and disable accounts safely |
| Too many sudo users | Excessive privileges | Apply least privilege |
| Shared user accounts | Poor accountability | Use individual accounts |
| Interactive service accounts | Unnecessary login access | Use non-interactive shells where appropriate |
| Unmonitored login activity | Suspicious activity may go unnoticed | Review authentication logs |
| Incorrect file permissions | Unauthorized data access | Apply appropriate ownership and permissions |

---

## 14. Practical Lab: Review a Linux User Account

Perform these checks on your Ubuntu system.

### Step 1: Identify the Current User

```bash
whoami
```

### Step 2: Check UID and GID

```bash
id
```

### Step 3: Check Account Information

```bash
getent passwd "$(whoami)"
```

### Step 4: Check Group Membership

```bash
groups
```

### Step 5: Check Administrative Privileges

```bash
sudo -l
```

### Step 6: Check Password Aging

```bash
sudo chage -l "$(whoami)"
```

### Step 7: Review Logged-In Users

```bash
who
```

### Step 8: Review Recent Login History

```bash
last -n 10
```

### Lab Questions

1. What is your current username?
2. What is your UID?
3. Which is your primary group?
4. Are you a member of the sudo group?
5. Does your account have an interactive shell?
6. When was your password last changed?
7. Are there any other currently logged-in users?

These commands are intended for account inspection. Do not change passwords, lock accounts, or modify sudo permissions during this read-only exercise.

---

## 15. Linux User Security in DevOps

User security is important when managing cloud servers and deployment infrastructure.

### Example: AWS EC2

A secure administrative setup may include:

- Separate Linux accounts for administrators.
- SSH key-based authentication.
- Restricted SSH access through AWS Security Groups.
- Controlled sudo access.
- Regular account reviews.
- Monitoring authentication logs.

### Example: Jenkins Server

A Jenkins server may run its service under a dedicated Linux account.

Security practices include:

- Avoid running Jenkins as root.
- Restrict access to Jenkins configuration files.
- Protect credentials.
- Grant only the required filesystem permissions.
- Monitor service account activity.

### Example: Docker Host

Docker access can provide powerful control over the host.

Adding a user to the Docker group is not equivalent to granting ordinary limited access. On a conventional rootful Docker installation, membership can effectively provide root-level control over the host.

Only grant Docker access to trusted users who require it.

---

## 16. Interview Questions

**1. What is UID in Linux?**

UID is the numeric identifier assigned to a Linux user.

**2. What is GID?**

GID is the numeric identifier assigned to a Linux group.

**3. What is the root account?**

The root account is the Linux superuser with UID 0 and extensive administrative privileges.

**4. What is the difference between regular users and system users?**

Regular users are generally intended for human interaction. System users are commonly used by services and applications.

**5. What is the purpose of `/etc/passwd`?**

It stores user account information such as username, UID, GID, home directory, and login shell.

**6. What is the purpose of `/etc/shadow`?**

It stores protected password hashes and password-aging information.

**7. What is sudo?**

sudo allows authorized users to execute permitted commands with elevated privileges.

**8. Why should we use visudo?**

It edits sudo configuration and checks syntax before saving changes.

**9. What is the purpose of chage?**

It manages password-aging and account-expiration settings.

**10. What is the difference between locking a password and disabling an account?**

Locking a password restricts password-based authentication. Disabling an account requires considering other authentication methods and access paths too.

**11. Why should service accounts use non-interactive shells?**

It reduces unnecessary interactive login access for accounts intended to run services.

**12. Why should we avoid shared Linux accounts?**

Shared accounts make it difficult to identify which individual performed an action.

---

## 17. Key Takeaways

- Every Linux account has a UID and primary GID.
- Root has UID 0 and extensive administrative privileges.
- System accounts are commonly used by services.
- `/etc/passwd` contains account information.
- `/etc/shadow` stores protected password information.
- sudo provides controlled administrative access.
- visudo safely edits sudo configuration.
- chage manages password-aging policies.
- Password locking does not necessarily disable every authentication method.
- Service accounts should have only the permissions they require.
- Authentication logs help investigate account activity.
- Regular account reviews are important for Linux security.
