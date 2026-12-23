
# User Management in Linux

## 1. Introduction

Linux allows administrators to create and manage multiple user accounts.

As a DevOps Engineer, you may need to:

- Create accounts for developers.
- Create service accounts for applications.
- Change user details.
- Reset user passwords.
- Lock or unlock accounts.
- Remove accounts when employees leave.

Most user-management commands require root privileges or `sudo`.

---

## 2. Check Existing Users

Display local user accounts:

```bash
cat /etc/passwd
```

Display a particular user:

```bash
getent passwd ubuntu
```

List usernames only:

```bash
cut -d: -f1 /etc/passwd
```

Explanation:

- `cut` extracts selected fields.
- `-d:` uses a colon as the delimiter.
- `-f1` displays the first field.

Check whether a user exists:

```bash
id developer
```

If the user does not exist, Linux displays an error.

---

## 3. Create a New User

There are two commonly used commands:

- `adduser`
- `useradd`

### Method 1: Using adduser

On Ubuntu:

```bash
sudo adduser developer
```

This interactive command generally:

1. Creates the user.
2. Creates the home directory.
3. Assigns a UID and primary group.
4. Requests a password.
5. Asks for optional user information.

Verify:

```bash
id developer
```

Check the home directory:

```bash
ls -ld /home/developer
```

### Method 2: Using useradd

`useradd` is a lower-level user creation command.

Create a user with a home directory:

```bash
sudo useradd -m developer2
```

Options:

| Option | Meaning |
|---|---|
| `-m` | Create a home directory |
| `-d` | Specify a home directory |
| `-s` | Specify a login shell |
| `-u` | Specify a UID |
| `-g` | Specify a primary group |
| `-G` | Specify supplementary groups |

Example:

```bash
sudo useradd -m -s /bin/bash developer3
```

This creates `developer3` with:

- Home directory: `/home/developer3`
- Login shell: `/bin/bash`

Set a password:

```bash
sudo passwd developer3
```

Important: A newly created account may not be ready for password-based login until a password is configured. SSH login also depends on the server's SSH configuration.

---

## 4. Set or Change a User Password

Use the `passwd` command.

Change your own password:

```bash
passwd
```

Change another user's password:

```bash
sudo passwd developer
```

The administrator can reset a user's password without knowing the old password.

---

## 5. Modify User Information

Linux provides the `usermod` command to modify existing accounts.

### Change a username

```bash
sudo usermod -l newdeveloper developer
```

This changes the username from `developer` to `newdeveloper`.

Note: This does not automatically rename the home directory.

### Change the home directory

```bash
sudo usermod -d /home/newdeveloper -m newdeveloper
```

Options:

- `-d`: Set the new home directory.
- `-m`: Move the existing home directory contents.

### Change the login shell

```bash
sudo usermod -s /bin/bash developer
```

Check the user's shell:

```bash
getent passwd developer
```

### Change the user's UID

```bash
sudo usermod -u 1500 developer
```

Important: Changing a UID does not automatically update ownership of all existing files. Review and handle affected file ownership separately.

### Add a user to a supplementary group

```bash
sudo usermod -aG developers developer
```

Explanation:

- `-a`: Append the group.
- `-G`: Specify supplementary groups.

Important: Always use `-aG` when adding a user to supplementary groups.

Using `-G` without `-a` replaces the existing supplementary group list.

Verify:

```bash
groups developer
```

---

## 6. Lock and Unlock User Accounts

Sometimes administrators need to prevent an account from authenticating.

### Lock an account

```bash
sudo passwd -l developer
```

### Unlock an account

```bash
sudo passwd -u developer
```

Another way to lock an account:

```bash
sudo usermod -L developer
```

Unlock:

```bash
sudo usermod -U developer
```

Verify password status:

```bash
sudo passwd -S developer
```

Important:

- Password locking affects password authentication.
- It does not necessarily disable every possible login method.
- Existing sessions may remain active.
- SSH key authentication may still work.

For a complete access restriction, administrators must review SSH keys, login shells, service access, and active sessions as appropriate.

---

## 7. Set Account Expiration

You can configure an account to expire on a particular date.

Example:

```bash
sudo usermod -e 2027-01-31 developer
```

This sets the account expiration date.

Check account aging information:

```bash
sudo chage -l developer
```

Set an account to have no expiration date:

```bash
sudo usermod -e "" developer
```

Be careful when changing account expiration settings on production servers.

---

## 8. Delete a User

Linux provides the `userdel` command.

### Delete a user account

```bash
sudo userdel developer
```

This removes the account but normally leaves the user's home directory and files behind.

### Delete a user and home directory

```bash
sudo userdel -r developer
```

The `-r` option also removes the user's home directory and mail spool, where applicable.

**Important safety warning:**

- Check whether the account owns application files.
- Check whether the account runs any services.
- Check whether important data exists in its home directory.
- Confirm the correct username before deleting anything.

Do not run deletion commands against real production users without an approved process and backup.

On Ubuntu, you can also use:

```bash
sudo deluser developer
```

To remove the account and its home directory:

```bash
sudo deluser --remove-home developer
```

---

## 9. Useful User Management Commands

| Command | Purpose |
|---|---|
| `adduser` | Create a user interactively on Ubuntu |
| `useradd` | Create a user account |
| `passwd` | Set or change a password |
| `usermod` | Modify a user |
| `userdel` | Delete a user |
| `deluser` | Ubuntu user deletion utility |
| `id` | Display UID, GID, and groups |
| `whoami` | Display current username |
| `chage` | Manage password and account aging |
| `getent passwd` | Retrieve user account information |

---

## 10. Practical DevOps Scenario

### Scenario: Create a Developer Account

A developer needs access to an Ubuntu EC2 server.

As an administrator, you need to create an account and provide access to a shared development group.

### Step 1: Create a group

```bash
sudo groupadd developers
```

### Step 2: Create a developer account

```bash
sudo adduser developer
```

### Step 3: Add the developer to the group

```bash
sudo usermod -aG developers developer
```

### Step 4: Verify group membership

```bash
id developer
```

### Step 5: Check the home directory

```bash
ls -ld /home/developer
```

### Step 6: Check account information

```bash
getent passwd developer
```

Now the developer has a Linux account and membership in the `developers` group.

Note: This does not automatically configure SSH access. SSH authentication and authorization must be configured separately.

---

## 11. Practical Exercises

Perform these exercises in your Ubuntu environment.

Use test accounts only.

### Exercise 1: Create a user

```bash
sudo adduser testuser
```

### Exercise 2: Verify the user

```bash
id testuser
```

### Exercise 3: Check the home directory

```bash
ls -ld /home/testuser
```

### Exercise 4: Change the password

```bash
sudo passwd testuser
```

### Exercise 5: Create another user

```bash
sudo useradd -m -s /bin/bash testuser2
```

Set a password:

```bash
sudo passwd testuser2
```

### Exercise 6: Lock the account

```bash
sudo passwd -l testuser2
```

Check its status:

```bash
sudo passwd -S testuser2
```

### Exercise 7: Unlock the account

```bash
sudo passwd -u testuser2
```

### Exercise 8: Modify the login shell

```bash
sudo usermod -s /bin/bash testuser
```

### Exercise 9: Check account expiration information

```bash
sudo chage -l testuser
```

### Exercise 10: Delete the test accounts

```bash
sudo userdel -r testuser
sudo userdel -r testuser2
```

Verify:

```bash
id testuser
id testuser2
```

The users should no longer exist.

---

## 12. Interview Questions and Answers

### Q1. What is the difference between adduser and useradd?

`adduser` is an interactive, higher-level utility commonly available on Ubuntu. `useradd` is a lower-level command that creates user accounts using specified options.

### Q2. How do you create a user with a home directory?

```bash
sudo useradd -m username
```

### Q3. How do you change a user's password?

```bash
sudo passwd username
```

### Q4. What is the purpose of usermod?

It modifies an existing user account.

### Q5. What is the difference between -G and -aG?

`-G` specifies supplementary groups and can replace existing supplementary group memberships.

`-aG` appends the specified groups while preserving existing supplementary memberships.

### Q6. How do you lock a user account?

```bash
sudo passwd -l username
```

### Q7. How do you delete a user and their home directory?

```bash
sudo userdel -r username
```

### Q8. How do you check a user's UID and groups?

```bash
id username
```

### Q9. Does locking a password completely disable SSH access?

Not necessarily. SSH key authentication and other authentication methods may still work.

### Q10. Why should applications use dedicated service accounts?

Dedicated accounts help limit privileges and isolate application access from administrator accounts.

---

## 13. Quick Revision

```bash
# Create a user
sudo adduser username

# Create a user with a home directory
sudo useradd -m username

# Set password
sudo passwd username

# Modify username
sudo usermod -l newname oldname

# Change home directory
sudo usermod -d /home/newname -m username

# Change login shell
sudo usermod -s /bin/bash username

# Add user to a supplementary group
sudo usermod -aG developers username

# Lock account password
sudo passwd -l username

# Unlock account password
sudo passwd -u username

# Check account status
sudo passwd -S username

# Check account expiration
sudo chage -l username

# Delete user
sudo userdel username

# Delete user and home directory
sudo userdel -r username

# Check user information
id username
```

---

## 14. Completion Checklist

- [ ] Understand adduser and useradd.
- [ ] Create Linux users.
- [ ] Set and change passwords.
- [ ] Understand usermod.
- [ ] Change usernames and login shells.
- [ ] Add users to supplementary groups.
- [ ] Lock and unlock accounts.
- [ ] Understand account expiration.
- [ ] Delete test users safely.
