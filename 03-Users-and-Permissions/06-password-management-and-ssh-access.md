
# Linux Password Management and SSH Access

## 1. Introduction

Linux provides tools to manage user passwords and control remote server access.

Two important topics are:

1. Password Management
2. SSH (Secure Shell)

As a DevOps Engineer, you will use these concepts when:

- Managing Linux user accounts.
- Connecting to remote servers.
- Accessing AWS EC2 instances.
- Troubleshooting SSH connection issues.
- Securing server access.

---

## 2. Linux Password Management

Linux stores user account information in different files.

Important files:

| File | Purpose |
|---|---|
| `/etc/passwd` | Stores user account information |
| `/etc/shadow` | Stores password hashes and password aging information |
| `/etc/group` | Stores group information |
| `/etc/gshadow` | Stores secure group information |

### What is `/etc/shadow`?

The `/etc/shadow` file stores password hashes and password expiration information.

A password hash is not the original password. Linux uses it to verify the password entered by a user.

Important:

- Normal users cannot read this file.
- Root or authorized privileged processes can access it.
- Never share or publish its contents.

Check its permissions:

```bash
ls -l /etc/shadow
```

---

## 3. Changing a User Password

### Change your own password

```bash
passwd
```

Linux asks for:

1. Current password
2. New password
3. Confirmation of the new password

### Change another user's password

```bash
sudo passwd username
```

Example:

```bash
sudo passwd devopsuser
```

This allows an administrator to set a new password for `devopsuser`.

---

## 4. Check Password Status

Use:

```bash
sudo passwd -S username
```

Example:

```bash
sudo passwd -S devopsuser
```

This displays the password status for the specified user.

Common status indicators:

| Status | Meaning |
|---|---|
| `P` | Password is set |
| `L` | Password is locked |
| `NP` | No password is set |

The exact output format may vary between Linux distributions.

---

## 5. Password Aging and Expiration

Password aging controls how long a password can be used and when a user must change it.

Linux provides the `chage` command.

### Check password aging information

```bash
sudo chage -l username
```

Example:

```bash
sudo chage -l devopsuser
```

This displays information such as:

- Last password change
- Password expiration date
- Minimum password age
- Maximum password age
- Warning period

### Important chage options

| Option | Purpose |
|---|---|
| `-l` | List password aging information |
| `-m` | Set minimum password age |
| `-M` | Set maximum password age |
| `-W` | Set warning period before expiration |
| `-E` | Set account expiration date |
| `-d` | Set the last password change date |

### Example: Set maximum password age

```bash
sudo chage -M 90 devopsuser
```

The password will expire after the configured maximum age of 90 days.

### Example: Set minimum password age

```bash
sudo chage -m 1 devopsuser
```

The user must wait at least one day before changing the password again.

### Example: Set a warning period

```bash
sudo chage -W 7 devopsuser
```

The user receives a warning seven days before password expiration.

### Example: Force a password change at next login

```bash
sudo chage -d 0 devopsuser
```

The user must change their password at the next applicable login.

**Important:** Password aging policies should follow your organization's security requirements.

---

## 6. Locking and Unlocking Passwords

Linux allows administrators to lock or unlock password authentication.

### Lock a user's password

```bash
sudo passwd -l devopsuser
```

### Unlock a user's password

```bash
sudo passwd -u devopsuser
```

### Check the status

```bash
sudo passwd -S devopsuser
```

**Important security point:**

Locking a password does not necessarily disable every way of accessing an account.

For example:

- SSH key authentication may still work.
- Existing login sessions may remain active.
- Other authentication methods may still be available.

To fully revoke access, administrators must review all authentication methods, authorized SSH keys, active sessions, and other access routes.

---

# 7. Introduction to SSH

SSH stands for **Secure Shell**.

SSH is a network protocol used to securely connect to another computer over a network.

As a DevOps Engineer, SSH is commonly used to:

- Connect to AWS EC2 instances.
- Manage remote Ubuntu servers.
- Execute commands remotely.
- Transfer files securely.
- Troubleshoot production servers.

### Example

```bash
ssh ubuntu@192.168.1.100
```

Here:

| Part | Meaning |
|---|---|
| `ssh` | SSH client command |
| `ubuntu` | Remote username |
| `192.168.1.100` | Remote server IP address |

---

## 8. SSH Client and SSH Server

SSH communication involves two main components.

### SSH Client

The SSH client runs on the computer from which you connect.

Example:

```bash
ssh ubuntu@server-ip
```

### SSH Server

The SSH server runs on the remote Linux machine.

It accepts and handles SSH connections.

On Ubuntu, the server package is commonly:

```bash
openssh-server
```

Check the SSH service:

```bash
sudo systemctl status ssh
```

Some Linux distributions use the service name `sshd` instead.

---

## 9. SSH Authentication Methods

SSH supports different authentication methods.

Two commonly discussed methods are:

1. Password Authentication
2. Public Key Authentication

### Password Authentication

The server asks the user to enter their account password.

### Public Key Authentication

SSH uses a key pair:

- Public Key
- Private Key

The public key is placed on the remote server.

The private key stays with the client.

**Never share your private key.**

---

## 10. Understanding SSH Key Pairs

An SSH key pair contains two files.

Example:

```text
id_ed25519
id_ed25519.pub
```

| File | Purpose |
|---|---|
| `id_ed25519` | Private key |
| `id_ed25519.pub` | Public key |

### Private Key

- Kept securely on your local machine.
- Used to prove your identity.
- Must not be shared with others.

### Public Key

- Can be copied to the remote server.
- Stored in the user's `authorized_keys` file.
- Used by the server to verify authentication.

---

## 11. Generate an SSH Key Pair

Use:

```bash
ssh-keygen -t ed25519
```

Explanation:

| Option | Meaning |
|---|---|
| `ssh-keygen` | Generates SSH keys |
| `-t` | Specifies key type |
| `ed25519` | Modern SSH key algorithm |

The command asks where to save the key.

Default location:

```text
~/.ssh/id_ed25519
```

You can also configure a passphrase to protect the private key.

Check generated files:

```bash
ls -la ~/.ssh/
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Do not display or share the private key.

---

## 12. Important SSH Files and Directories

SSH uses several files to manage authentication and server identity.

| File | Purpose |
|---|---|
| `~/.ssh/` | User's SSH configuration directory |
| `~/.ssh/id_ed25519` | Private key |
| `~/.ssh/id_ed25519.pub` | Public key |
| `~/.ssh/authorized_keys` | Public keys allowed to access this account |
| `~/.ssh/known_hosts` | Previously trusted server host keys |
| `~/.ssh/config` | Client-side SSH configuration |
| `/etc/ssh/sshd_config` | SSH server configuration |

### What is authorized_keys?

The `authorized_keys` file contains public keys that are allowed to authenticate as that user.

Example:

```bash
cat ~/.ssh/authorized_keys
```

Do not share its contents unnecessarily.

### What is known_hosts?

The `known_hosts` file stores host keys of servers you have connected to before.

SSH checks these keys to help detect unexpected server identity changes.

If a server's host key changes unexpectedly, investigate before accepting the new key.

---

## 13. SSH File Permissions

SSH expects restrictive permissions for private keys and SSH configuration files.

Common permissions:

| Path | Permission |
|---|---|
| `~/.ssh/` | `700` |
| `~/.ssh/authorized_keys` | `600` |
| Private key | `600` |
| Public key | `644` |

### Set SSH directory permissions

```bash
chmod 700 ~/.ssh
```

### Set authorized_keys permissions

```bash
chmod 600 ~/.ssh/authorized_keys
```

### Set private key permissions

```bash
chmod 600 ~/.ssh/id_ed25519
```

**Security warning:**

Never use `chmod 777` on SSH files.

Private keys must remain private and accessible only to their owner.

---

# 14. Connect to a Remote Server Using SSH

Basic syntax:

```bash
ssh username@server-ip
```

Example:

```bash
ssh ubuntu@192.168.1.100
```

### Connect using a specific private key

```bash
ssh -i ~/.ssh/id_ed25519 ubuntu@192.168.1.100
```

The `-i` option specifies the private key file.

### Connect using a custom port

```bash
ssh -p 2222 ubuntu@192.168.1.100
```

The `-p` option specifies the SSH server port.

The default SSH port is TCP 22.

### Enable detailed troubleshooting output

```bash
ssh -v ubuntu@192.168.1.100
```

For more detailed output:

```bash
ssh -vvv ubuntu@192.168.1.100
```

This helps investigate connection and authentication problems.

---

## 15. Copy a Public Key to a Remote Server

The `ssh-copy-id` command helps install your public key on a remote account.

Example:

```bash
ssh-copy-id ubuntu@192.168.1.100
```

After successful setup, try:

```bash
ssh ubuntu@192.168.1.100
```

The server can now authenticate you using the installed public key, provided the SSH server allows that authentication method.

---

# 16. SSH Configuration File

The SSH client configuration file is:

```text
~/.ssh/config
```

It allows you to save connection settings.

Example:

```sshconfig
Host my-server
    HostName 192.168.1.100
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
    Port 22
```

Now connect using:

```bash
ssh my-server
```

This avoids typing the complete connection command every time.

Set appropriate permissions:

```bash
chmod 600 ~/.ssh/config
```

---

# 17. Check the SSH Server

### Check SSH service status

On Ubuntu:

```bash
sudo systemctl status ssh
```

### Check whether SSH is listening on port 22

```bash
sudo ss -tlnp | grep ':22'
```

Explanation:

| Option | Meaning |
|---|---|
| `-t` | TCP sockets |
| `-l` | Listening sockets |
| `-n` | Show numeric addresses and ports |
| `-p` | Show process information when permitted |

### Check SSH server configuration syntax

```bash
sudo sshd -t
```

No output generally means the configuration syntax check passed.

This command checks syntax; it does not prove that every authentication or network setting is correct.

**Important:** Do not modify production SSH configuration without understanding the impact and maintaining a safe recovery path.

---

# 18. SSH Troubleshooting

A DevOps Engineer should distinguish network connectivity problems from authentication problems.

## Problem 1: Permission denied (publickey)

Example:

```text
Permission denied (publickey).
```

Possible causes:

- Incorrect username.
- Wrong private key.
- Public key is missing from `authorized_keys`.
- Incorrect SSH file permissions.
- Server does not allow the authentication method being used.

Useful checks:

```bash
ls -l ~/.ssh/
```

```bash
ssh -v -i ~/.ssh/id_ed25519 ubuntu@SERVER_IP
```

On the remote server, if you have another authorized way to access it:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

Verify the correct public key is installed for the intended user.

## Problem 2: Connection timed out

Example:

```text
ssh: connect to host SERVER_IP port 22: Connection timed out
```

Possible causes:

- Server is unreachable.
- Security group blocks TCP port 22.
- Firewall blocks the connection.
- Routing or network ACL problem.
- Incorrect IP address.

Useful checks:

```bash
ping SERVER_IP
```

```bash
nc -vz SERVER_IP 22
```

Note: A server may block ICMP, so a failed ping does not prove that SSH is unreachable.

## Problem 3: Connection refused

Example:

```text
ssh: connect to host SERVER_IP port 22: Connection refused
```

Possible causes:

- SSH server is not running.
- SSH server is not listening on the expected port.
- The destination host is reachable, but nothing accepts the connection on that port.
- A firewall or network device actively rejects the connection.

If you have server access through another method, check:

```bash
sudo systemctl status ssh
```

```bash
sudo ss -tlnp | grep ':22'
```

Do not restart SSH or change firewall rules without first confirming the cause and ensuring you have an alternative way to access the server.

---

# 19. SSH Access to AWS EC2

SSH is commonly used to connect to Ubuntu EC2 instances.

Example:

```bash
ssh -i my-key.pem ubuntu@EC2_PUBLIC_IP
```

Here:

| Part | Meaning |
|---|---|
| `-i` | Specifies the private key |
| `my-key.pem` | EC2 private key file |
| `ubuntu` | Common Ubuntu AMI username |
| `EC2_PUBLIC_IP` | EC2 instance public IP |

For Amazon Linux, the common username is:

```text
ec2-user
```

For Ubuntu AMIs, the common username is:

```text
ubuntu
```

Always confirm the correct username for the AMI you selected.

### EC2 SSH connection checklist

Before connecting, check:

1. EC2 instance is running.
2. Correct public IP or DNS name is used.
3. Correct private key is selected.
4. Correct username is used.
5. Security group allows inbound TCP port 22 from your trusted public IP.
6. Network routing and network ACLs permit the connection.
7. SSH server is running inside the instance.

**Security best practice:**

Do not expose SSH port 22 to `0.0.0.0/0` unless there is a specific, justified requirement and appropriate safeguards.

Prefer allowing access only from trusted IP addresses or using a managed access solution such as AWS Systems Manager Session Manager.

Do not share your EC2 private key.

---

# 20. Practical Exercise

Perform these exercises on a local test machine or a disposable Linux environment.

Do not experiment with account or SSH settings on a production server.

### Exercise 1: Password Management

1. Create a test user.
2. Set a password for the user.
3. Check the password status.
4. Display password aging information.
5. Set a password warning period.
6. Lock the test user's password.
7. Check the status again.
8. Unlock the password.

Useful commands:

```bash
sudo adduser testuser
sudo passwd testuser
sudo passwd -S testuser
sudo chage -l testuser
sudo chage -W 7 testuser
sudo passwd -l testuser
sudo passwd -S testuser
sudo passwd -u testuser
```

### Exercise 2: SSH Key Generation

1. Generate an Ed25519 SSH key pair.
2. List the SSH directory.
3. Display the public key.
4. Check the private key permissions.
5. Set the correct SSH directory and private key permissions.

Commands:

```bash
ssh-keygen -t ed25519
ls -la ~/.ssh/
cat ~/.ssh/id_ed25519.pub
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
```

If you already have a key with that filename, choose a different filename rather than overwriting it.

### Exercise 3: SSH Troubleshooting

Explain the difference between:

```text
Permission denied (publickey)
```

```text
Connection timed out
```

```text
Connection refused
```

For each error, identify whether the likely problem is authentication, network connectivity, or the SSH service/listening port.

---

# 21. Common SSH Commands Reference

| Command | Purpose |
|---|---|
| `ssh user@host` | Connect to remote server |
| `ssh -i key.pem user@host` | Connect using a private key |
| `ssh -p 2222 user@host` | Connect using a custom port |
| `ssh -v user@host` | Enable verbose output |
| `ssh-keygen -t ed25519` | Generate an SSH key pair |
| `ssh-copy-id user@host` | Install public key on remote account |
| `ssh-keygen -lf key.pub` | Display public key fingerprint |
| `ssh-add key` | Add a private key to the SSH agent |
| `ssh-agent` | Start an SSH authentication agent |
| `ss -tlnp` | Display listening TCP sockets |
| `sudo sshd -t` | Check SSH server configuration syntax |

---

# 22. Interview Questions and Answers

### Q1. What is SSH?

SSH stands for Secure Shell. It is a protocol used to securely connect to and manage remote systems over a network.

### Q2. What is the default SSH port?

The default SSH port is TCP 22.

### Q3. What is the difference between a public key and a private key?

The public key is installed on the remote server. The private key stays securely with the client and is used to prove identity.

### Q4. What is the purpose of authorized_keys?

It stores public keys that are allowed to authenticate to a particular Linux user account.

### Q5. What is the purpose of known_hosts?

It stores the host keys of servers previously contacted by the SSH client. SSH uses these to help verify server identity.

### Q6. How do you connect to an EC2 instance?

For an Ubuntu EC2 instance:

```bash
ssh -i my-key.pem ubuntu@EC2_PUBLIC_IP
```

### Q7. How do you check SSH service status in Ubuntu?

```bash
sudo systemctl status ssh
```

### Q8. What does Permission denied (publickey) mean?

It means public key authentication was not accepted. Possible causes include an incorrect username, incorrect key, missing public key, or incorrect permissions.

### Q9. What is the difference between Connection timed out and Connection refused?

- Timed out: The connection attempt did not receive a response within the timeout period.
- Refused: The connection was actively rejected, often because no service is listening on the destination port.

### Q10. Why should we avoid chmod 777 on SSH files?

It grants excessive permissions and can expose sensitive SSH files. SSH requires restrictive permissions for private keys and configuration files.

---

# 23. Important DevOps Takeaways

As a DevOps Engineer, understand these concepts:

- Linux user and password management.
- Password aging and expiration.
- SSH public and private keys.
- SSH authentication.
- SSH file permissions.
- SSH client and server configuration.
- Remote server access.
- AWS EC2 SSH connectivity.
- Troubleshooting authentication and network errors.

**Remember:** Always identify whether an SSH issue is caused by authentication, network connectivity, or the SSH service before changing server configuration.
