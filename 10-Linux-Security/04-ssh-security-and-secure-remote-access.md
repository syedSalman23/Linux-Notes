
# SSH Security and Secure Remote Access

## 1. Introduction

SSH stands for Secure Shell.

It is a network protocol used to securely access and manage remote systems.

DevOps engineers commonly use SSH to:

- Connect to Linux servers.
- Manage AWS EC2 instances.
- Transfer files between systems.
- Execute remote commands.
- Access application servers.
- Troubleshoot infrastructure.

SSH encrypts communication between the client and server.

However, an incorrectly configured SSH server can create security risks.

SSH security focuses on protecting authentication credentials, restricting access, and preventing unauthorized connections.

---

## 2. How SSH Works

SSH uses a client-server architecture.

- SSH client: The system from which you connect.
- SSH server: The remote system accepting SSH connections.

Example:

```bash
ssh ubuntu@192.168.1.100
```

Here:

| Component | Meaning |
|---|---|
| `ssh` | SSH client command |
| `ubuntu` | Remote username |
| `192.168.1.100` | Remote server IP address |

The default SSH port is:

```text
22
```

The connection process generally involves:

1. The SSH client connects to the remote server.
2. The server presents its host key.
3. The client verifies the server's identity.
4. The client and server establish encrypted communication.
5. The client authenticates using an accepted authentication method.
6. The server grants access if authentication succeeds.

SSH provides encryption, server authentication, and client authentication.

---

## 3. SSH Authentication Methods

SSH supports multiple authentication methods.

### 3.1 Password Authentication

The user provides a password to authenticate.

Example:

```bash
ssh ubuntu@192.168.1.100
```

The SSH server prompts for the user's password when password authentication is enabled.

Security concerns:

- Weak passwords may be guessed.
- Reused passwords may be compromised.
- Exposed credentials can allow unauthorized access.

Password authentication can be disabled when an alternative authentication method is configured and tested.

### 3.2 Public Key Authentication

Public key authentication uses a key pair.

The key pair contains:

- Private key: Kept securely by the client.
- Public key: Installed on the remote server.

The private key must never be shared.

The public key is commonly stored in:

```text
~/.ssh/authorized_keys
```

The private key remains on the client system.

Example:

```bash
ssh -i ~/.ssh/id_ed25519 ubuntu@192.168.1.100
```

Public key authentication is commonly used for secure server administration.

### 3.3 Which Authentication Method Is Preferred?

For many server administration environments, public key authentication is preferred over password-only authentication.

Organizations may also require:

- Multi-factor authentication.
- Hardware-backed security keys.
- Centralized identity management.
- Short-lived certificates.

The correct approach depends on the organization's security requirements.

---

## 4. Generate an SSH Key Pair

Use `ssh-keygen` to generate an SSH key pair.

### 4.1 Generate an Ed25519 Key

```bash
ssh-keygen -t ed25519 -C "devops-admin"
```

Explanation:

| Option | Meaning |
|---|---|
| `-t ed25519` | Uses the Ed25519 key type |
| `-C` | Adds a comment to identify the key |

The command prompts for a file location and optional passphrase.

The default files are commonly:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

### 4.2 Understand the Generated Files

| File | Purpose |
|---|---|
| `id_ed25519` | Private key |
| `id_ed25519.pub` | Public key |

Never upload or share the private key.

The public key can be installed on servers that the user is authorized to access.

### 4.3 Protect the Private Key

Check permissions:

```bash
ls -l ~/.ssh/id_ed25519
```

Set restrictive permissions if required:

```bash
chmod 600 ~/.ssh/id_ed25519
```

The private key should only be accessible to its owner.

### 4.4 Use a Passphrase

A passphrase adds protection to the private key.

When a passphrase is configured, the user must unlock the key before using it.

A passphrase protects the key if its file is copied or stolen.

---

## 5. Install the Public Key on a Remote Server

The public key must be installed on the remote account.

### 5.1 Using ssh-copy-id

If password authentication or another supported setup method is available:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@192.168.1.100
```

This installs the public key in the remote user's authorized keys file.

### 5.2 Check the Remote authorized_keys File

The public keys are commonly stored in:

```text
~/.ssh/authorized_keys
```

For example, for the `ubuntu` user:

```text
/home/ubuntu/.ssh/authorized_keys
```

Check permissions on the remote server:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

Common permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

The ownership should also be correct.

Check ownership:

```bash
ls -ld ~ ~/.ssh
ls -l ~/.ssh/authorized_keys
```

Do not change ownership blindly. Ensure the files belong to the account that uses them.

### 5.3 Connect Using the Private Key

```bash
ssh -i ~/.ssh/id_ed25519 ubuntu@192.168.1.100
```

The server verifies that the client possesses the private key corresponding to an authorized public key.

---

## 6. Understand SSH Host Keys and User Keys

SSH uses different keys for different purposes.

### Host Keys

Host keys identify the SSH server.

They help the client verify that it is connecting to the expected server.

Host public keys are commonly recorded in:

```text
~/.ssh/known_hosts
```

Server host keys are commonly stored under:

```text
/etc/ssh/
```

### User Authentication Keys

User keys authenticate the client to the server.

| Key | Purpose |
|---|---|
| Server host key | Identifies the remote SSH server |
| Client private key | Proves the client's identity |
| Client public key | Stored in the remote authorized keys file |

Do not confuse `known_hosts` with `authorized_keys`.

- `known_hosts` stores server identity information on the client.
- `authorized_keys` stores public keys allowed to authenticate to a user account on the server.

---

## 7. Verify the SSH Server Identity

When connecting to a server for the first time, SSH may display a host authenticity warning.

Example:

```text
The authenticity of host '192.168.1.100' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting?
```

The fingerprint identifies the server's host key.

Before accepting it, verify the fingerprint using a trusted method.

For example, an administrator may obtain the fingerprint directly from the server through a trusted console or configuration channel.

On a server, display host key fingerprints:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

After verification, the client can accept the host key.

SSH records it in:

```text
~/.ssh/known_hosts
```

### Important Security Warning

Do not blindly accept a changed host key.

A changed key may be caused by:

- A server rebuild.
- A legitimate host key rotation.
- A DNS or IP address change.
- A server replacement.
- A possible man-in-the-middle attack.

Verify the new fingerprint before updating the known host entry.

---

## 8. SSH Client Configuration

SSH client configuration allows users to define reusable connection settings.

The per-user configuration file is:

```text
~/.ssh/config
```

Create or edit it:

```bash
nano ~/.ssh/config
```

Example:

```text
Host production-server
    HostName 192.168.1.100
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Now connect using:

```bash
ssh production-server
```

Explanation:

| Option | Purpose |
|---|---|
| `Host` | Defines a shortcut name |
| `HostName` | Remote server address |
| `User` | Remote username |
| `IdentityFile` | Private key location |
| `IdentitiesOnly yes` | Restricts key offering to configured identities |

Protect the client configuration:

```bash
chmod 600 ~/.ssh/config
```

This file should not contain passwords or private key contents.

---

## 9. SSH Agent

SSH Agent stores unlocked private keys temporarily so that users do not need to enter the passphrase for every connection.

Start the agent in a shell when needed:

```bash
eval "$(ssh-agent -s)"
```

Add a private key:

```bash
ssh-add ~/.ssh/id_ed25519
```

List loaded keys:

```bash
ssh-add -l
```

Remove all keys from the current agent:

```bash
ssh-add -D
```

The agent reduces repeated passphrase entry, but it must still be protected.

Do not load private keys into an agent in an environment you do not trust.

---

## 10. SSH Server Configuration

The SSH server configuration file on Ubuntu is commonly:

```text
/etc/ssh/sshd_config
```

Additional configuration files may be loaded from:

```text
/etc/ssh/sshd_config.d/
```

The exact settings depend on the installed OpenSSH version and configuration.

Edit the main configuration carefully:

```bash
sudo nano /etc/ssh/sshd_config
```

Before making changes, back up the configuration:

```bash
sudo cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
```

Check whether additional configuration files exist:

```bash
ls -l /etc/ssh/sshd_config.d/
```

Do not assume that editing the main file will override every setting. OpenSSH configuration order and `Include` directives can affect which value is applied.

Inspect the effective configuration:

```bash
sudo sshd -T
```

For a particular user and connection context, `sshd -T -C` can be used with connection details to evaluate applicable settings.

---

## 11. Important SSH Security Settings

The following are common hardening settings.

### 11.1 Disable Root Login

Configuration:

```text
PermitRootLogin no
```

This prevents direct SSH login as root.

Administrators should use an authorized regular account and obtain elevated privileges through controlled sudo access.

### 11.2 Disable Password Authentication

Configuration:

```text
PasswordAuthentication no
```

This disables password-based SSH authentication.

**Important:** Do not apply this setting until key-based access has been tested successfully using a separate SSH session.

### 11.3 Enable Public Key Authentication

Configuration:

```text
PubkeyAuthentication yes
```

This enables public key authentication.

### 11.4 Disable Empty Passwords

Configuration:

```text
PermitEmptyPasswords no
```

This prevents SSH authentication using an empty password.

### 11.5 Restrict SSH Users

Configuration:

```text
AllowUsers ubuntu developer
```

This permits only the listed users to log in through SSH.

Replace these example names with accounts that are actually authorized.

This setting can lock out users who are not included, so verify the list before applying it.

### 11.6 Disable Unnecessary Features

Example:

```text
X11Forwarding no
```

This disables X11 forwarding when it is not required.

Other SSH features should also be reviewed based on operational requirements.

---

## 12. Validate SSH Configuration Before Applying Changes

Never reload SSH after editing the configuration without validating it.

Check the configuration syntax:

```bash
sudo sshd -t
```

If the command returns no output and exits successfully, the syntax check passed.

Inspect effective settings:

```bash
sudo sshd -T
```

If configuration is valid, reload the service:

```bash
sudo systemctl reload ssh
```

Check service status:

```bash
sudo systemctl status ssh
```

### Critical Remote Server Safety Procedure

When hardening SSH on a remote server:

1. Keep the current SSH session open.
2. Make a backup of the configuration.
3. Make one configuration change at a time.
4. Validate with `sudo sshd -t`.
5. Reload SSH only after validation.
6. Open a second terminal.
7. Test a new SSH connection.
8. Confirm that the new session works.
9. Only then close the original session.

If the new connection fails, keep the original session open and investigate.

For cloud servers, maintain an alternative recovery method such as the AWS EC2 serial console or another supported management channel when available.

Never disable your only working authentication method before confirming the replacement works.

---

## 13. Change the Default SSH Port

SSH commonly uses TCP port 22.

Administrators can configure another port, but changing the port alone is not a strong security control.

Example configuration:

```text
Port 2222
```

If changing the port:

1. Confirm the new port is available.
2. Allow the port in the AWS Security Group or network firewall.
3. Update the Linux firewall if applicable.
4. Update monitoring and automation.
5. Validate the SSH configuration.
6. Test connectivity before closing the existing session.

Connect using the custom port:

```bash
ssh -p 2222 ubuntu@192.168.1.100
```

Port changes can reduce automated noise in some environments, but they do not replace authentication, access control, and patching.

---

## 14. Restrict SSH Access with Firewalls

SSH access should be allowed only from trusted networks where practical.

### 14.1 Check UFW Status

```bash
sudo ufw status verbose
```

### 14.2 Allow SSH

For the default SSH port:

```bash
sudo ufw allow 22/tcp
```

For a custom port:

```bash
sudo ufw allow 2222/tcp
```

Do not blindly enable UFW on a remote server without first checking the existing rules and ensuring your SSH access is allowed.

### 14.3 AWS Security Groups

For an AWS EC2 instance, use an inbound Security Group rule that allows:

| Setting | Example |
|---|---|
| Type | SSH |
| Protocol | TCP |
| Port | 22 |
| Source | Trusted administrator IP or approved network |

Avoid exposing SSH to all IPv4 addresses (`0.0.0.0/0`) unless there is a specific, justified requirement.

A firewall rule on Linux and an AWS Security Group operate at different network layers. Both may need to permit the connection.

---

## 15. Monitor SSH Login Activity

Monitoring authentication logs helps detect suspicious login attempts.

### 15.1 View SSH Service Logs

On Ubuntu:

```bash
sudo journalctl -u ssh
```

### 15.2 View Recent SSH Logs

```bash
sudo journalctl -u ssh --since "1 hour ago"
```

### 15.3 Follow Logs in Real Time

```bash
sudo journalctl -u ssh -f
```

### 15.4 Search Failed Password Attempts

On systems that use `/var/log/auth.log`:

```bash
sudo grep -i "Failed password" /var/log/auth.log
```

### 15.5 Review Successful Login History

```bash
last -i
```

### 15.6 Review Failed Login History

```bash
sudo lastb
```

The failed-login database may not exist or may not contain records on every system.

Investigate unusual IP addresses, repeated failures, unexpected usernames, and successful logins at unusual times.

---

## 16. Troubleshooting Common SSH Problems

### Problem 1: Permission Denied

Example:

```text
Permission denied (publickey).
```

Possible causes:

- Incorrect username.
- Wrong private key.
- Public key missing from `authorized_keys`.
- Incorrect ownership or permissions.
- Public key authentication disabled.
- SSH server restrictions.

Useful checks:

```bash
ssh -v -i ~/.ssh/id_ed25519 ubuntu@192.168.1.100
```

On the server:

```bash
ls -ld ~ ~/.ssh
ls -l ~/.ssh/authorized_keys
sudo journalctl -u ssh --since "15 minutes ago"
```

Do not immediately use broad permissions such as `chmod 777`.

### Problem 2: Connection Refused

Example:

```text
ssh: connect to host 192.168.1.100 port 22: Connection refused
```

Possible causes:

- SSH service is not listening.
- Incorrect destination port.
- Firewall rejection.
- The server is not accepting connections.

Check on the server through an available management channel:

```bash
sudo systemctl status ssh
```

Check listening ports:

```bash
sudo ss -tlnp | grep ssh
```

### Problem 3: Connection Timed Out

Example:

```text
ssh: connect to host 192.168.1.100 port 22: Connection timed out
```

Possible causes:

- Incorrect IP address.
- Network routing issue.
- AWS Security Group restriction.
- Network ACL restriction.
- Host firewall dropping packets.
- Server unavailable.

Check the network path and access controls before changing SSH authentication settings.

### Problem 4: Host Key Verification Failed

Example:

```text
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

Possible causes:

- The server was rebuilt.
- The SSH host key was rotated.
- The IP address now points to a different server.
- A possible man-in-the-middle attack.

Verify the new fingerprint through a trusted channel before updating the client's known-host information.

Do not automatically remove the old entry without verification.

---

## 17. SSH Security in AWS EC2

SSH is commonly used to administer Linux EC2 instances.

Example:

```bash
ssh -i my-ec2-key.pem ubuntu@EC2_PUBLIC_IP
```

The username depends on the AMI.

For Ubuntu images, `ubuntu` is commonly used.

### Important EC2 Security Practices

1. Keep the private key secure.
2. Use the correct EC2 login username.
3. Restrict Security Group inbound SSH access.
4. Avoid exposing SSH to the entire internet.
5. Use individual administrator accounts where appropriate.
6. Avoid unnecessary root access.
7. Monitor authentication logs.
8. Apply operating system security updates.
9. Review unused accounts and SSH public keys.

### Protect the EC2 Private Key

On a Linux client:

```bash
chmod 400 my-ec2-key.pem
```

Connect:

```bash
ssh -i my-ec2-key.pem ubuntu@EC2_PUBLIC_IP
```

Do not upload the `.pem` private key to GitHub or share it with others.

### Alternative: AWS Systems Manager Session Manager

For supported and properly configured EC2 instances, AWS Systems Manager Session Manager can provide administrative access without requiring inbound SSH from the internet.

It requires appropriate instance configuration, IAM permissions, and connectivity to Systems Manager services.

---

## 18. Practical Lab: Inspect SSH Security

Perform the following read-only checks on your Ubuntu system.

### Step 1: Check SSH Client Version

```bash
ssh -V
```

### Step 2: Check SSH Server Status

```bash
systemctl status ssh
```

The SSH server may not be installed on every Linux machine.

### Step 3: Check Listening SSH Ports

```bash
sudo ss -tlnp | grep ssh
```

If there is no output, SSH may not be listening or the process name may not match the search.

### Step 4: Inspect SSH Server Configuration

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|port'
```

### Step 5: Check SSH Client Files

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/
```

### Step 6: Check Known Hosts

```bash
ls -l ~/.ssh/known_hosts
```

### Step 7: Inspect Recent SSH Logs

```bash
sudo journalctl -u ssh --since "1 hour ago"
```

### Step 8: Check Firewall Status

```bash
sudo ufw status verbose
```

These are inspection commands. Do not modify SSH configuration, firewall rules, or authentication methods during this lab.

---

## 19. Best Practices for Secure SSH

Follow these practices when managing Linux servers:

- Prefer public key authentication where appropriate.
- Use strong passphrases for private keys.
- Never share private keys.
- Disable direct root SSH login when the administrative workflow supports it.
- Restrict SSH access to trusted networks.
- Keep OpenSSH updated.
- Remove obsolete public keys.
- Review SSH logs regularly.
- Verify server host keys.
- Use individual accounts instead of shared accounts.
- Avoid unnecessary SSH features.
- Validate configuration before reloading SSH.
- Keep an alternative recovery method for remote servers.

---

## 20. Interview Questions

**1. What is SSH?**

SSH is a protocol used to securely access and manage remote systems over an encrypted connection.

**2. What is the default SSH port?**

The default SSH port is TCP 22.

**3. What is the difference between public key and private key?**

The public key is installed on the remote server. The private key remains with the client and is used to prove possession of the corresponding key.

**4. What is authorized_keys?**

It is a file that contains public keys allowed to authenticate to a particular user account.

**5. What is known_hosts?**

It is a client-side file that stores information about SSH server host keys.

**6. Why should root SSH login be disabled?**

It reduces direct remote access to the most privileged account. Administrators can use authorized regular accounts and controlled sudo access.

**7. What is ssh-keygen?**

It is a command used to generate and manage SSH keys.

**8. What is ssh-agent?**

It is a program that temporarily manages unlocked SSH private keys.

**9. How do you validate SSH server configuration?**

```bash
sudo sshd -t
```

**10. How do you check SSH service status on Ubuntu?**

```bash
sudo systemctl status ssh
```

**11. What is the purpose of `/etc/ssh/sshd_config`?**

It contains SSH server configuration settings.

**12. What is the difference between connection refused and connection timed out?**

Connection refused usually means a connection was actively rejected. A timeout means the connection did not complete within the allowed time. Both require further investigation to identify the actual cause.

**13. Why should you keep an existing SSH session open while changing SSH configuration?**

It provides a recovery path if the new configuration prevents new connections.

**14. Does changing the SSH port provide complete security?**

No. It may reduce automated connection noise but does not replace strong authentication and access restrictions.

**15. What is AWS Systems Manager Session Manager?**

It is an AWS service that can provide managed access to supported EC2 instances without requiring inbound SSH access.

---

## 21. Key Takeaways

- SSH provides secure remote administration.
- Public key authentication uses a key pair.
- Private keys must remain confidential.
- `authorized_keys` stores permitted client public keys.
- `known_hosts` stores server identity information.
- `ssh-keygen` generates SSH keys.
- `ssh-agent` manages unlocked keys.
- `sshd_config` controls SSH server behavior.
- `sshd -t` validates SSH server configuration.
- Restrict SSH access using network security controls.
- Monitor SSH authentication logs.
- Test new access before closing an existing remote session.
- AWS Systems Manager Session Manager is an alternative for supported EC2 administration.
