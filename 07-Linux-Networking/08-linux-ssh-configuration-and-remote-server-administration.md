
# Linux SSH Configuration and Remote Server Administration

## 1. What Is SSH?

SSH stands for Secure Shell.

SSH is a network protocol used to securely access and manage remote systems.

It provides encrypted communication between a client and a server.

Example:

You have an Ubuntu EC2 instance running in AWS.

You want to connect to it from your local computer.

You can use SSH.

```text
Local Computer
      |
      | SSH Connection
      |
      v
   Internet
      |
      v
 AWS EC2 Instance
      |
      v
 Ubuntu Linux Server
```

SSH is commonly used for:

- Remote server administration.
- Accessing AWS EC2 instances.
- Executing Linux commands remotely.
- Transferring files between servers.
- Managing application servers.
- Troubleshooting production environments.
- Automating server administration.

The default SSH server port is TCP 22.

The port can be changed through SSH server configuration.

---

## 2. What Are SSH Client and SSH Server?

SSH communication involves two main components.

### SSH Client

The SSH client runs on the computer from which you want to connect.

Examples:

- Ubuntu terminal.
- Windows PowerShell with OpenSSH.
- macOS terminal.
- Linux servers.

The client initiates the SSH connection.

### SSH Server

The SSH server runs on the remote machine.

The SSH server accepts incoming SSH connections when configured and permitted.

On Ubuntu, the OpenSSH server package is commonly used.

### Architecture

```text
SSH Client
    |
    | Encrypted SSH Connection
    |
    v
SSH Server
    |
    v
Remote Linux System
```

### Check whether the SSH client is installed

```bash
ssh -V
```

### Check whether the SSH server is installed on Ubuntu

```bash
dpkg -l openssh-server
```

### Check SSH server service status

```bash
sudo systemctl status ssh
```

Important:

The SSH client and server are separate packages.

A system can have an SSH client installed without running an SSH server.

---

## 3. Install OpenSSH

### Install SSH client on Ubuntu

```bash
sudo apt update
sudo apt install openssh-client
```

### Install SSH server on Ubuntu

```bash
sudo apt update
sudo apt install openssh-server
```

### Check SSH server version

```bash
ssh -V
```

Check the SSH daemon version:

```bash
sudo sshd -V
```

The server command may write version information to standard error.

### Check SSH service

```bash
sudo systemctl status ssh
```

### Start SSH service

```bash
sudo systemctl start ssh
```

### Enable SSH at boot

```bash
sudo systemctl enable ssh
```

### Check whether SSH is listening

```bash
sudo ss -tlnp | grep ':22'
```

Important:

Do not restart or modify the SSH service on a production server without understanding the impact and ensuring an alternative recovery method.

---

## 4. What Is SSH Authentication?

SSH authentication verifies the identity of the user who wants to connect to a remote server.

Common authentication methods include:

1. Password authentication.
2. Public key authentication.
3. Other configured authentication methods.

Public key authentication is commonly preferred for server administration because it avoids repeatedly sending passwords over the SSH connection.

### Password Authentication

The user connects using a username and provides a password when prompted.

Example:

```bash
ssh ubuntu@192.168.1.20
```

The server verifies the user's credentials according to its SSH and account configuration.

### Public Key Authentication

Public key authentication uses a key pair:

- Private key.
- Public key.

The private key stays with the client.

The public key is placed on the remote server.

Example:

```text
SSH Client
   |
   | Private Key
   |
   v
Authentication Process
   |
   v
SSH Server
   |
   | Authorized Public Key
   |
   v
Access Granted if Authentication Succeeds
```

Important:

Never share your private SSH key with other people.

---

## 5. What Is an SSH Key Pair?

An SSH key pair contains two related cryptographic keys.

### Private Key

The private key must remain secret.

Example filename:

```text
id_ed25519
```

It is stored on the client.

### Public Key

The public key can be placed on the remote server.

Example filename:

```text
id_ed25519.pub
```

The remote server uses the authorized public key to verify authentication.

### Common SSH key types

| Key Type | Description |
|---|---|
| Ed25519 | Modern public key cryptography using elliptic curves |
| RSA | Widely supported public key algorithm |
| ECDSA | Elliptic-curve digital signature algorithm |

For new general-purpose SSH keys, Ed25519 is commonly a good choice when supported by both systems and organizational policies.

---

## 6. Generate an SSH Key Pair

Use the `ssh-keygen` command to create an SSH key pair.

### Generate an Ed25519 key

```bash
ssh-keygen -t ed25519
```

The command asks for:

1. File location.
2. Passphrase.

The default location is:

```text
~/.ssh/id_ed25519
```

The public key is saved as:

```text
~/.ssh/id_ed25519.pub
```

### Generate a key with a custom filename

```bash
ssh-keygen -t ed25519 -f ~/.ssh/devops_key
```

This creates:

```text
~/.ssh/devops_key
~/.ssh/devops_key.pub
```

### What is a passphrase?

A passphrase protects the private key with an additional layer of security.

You may be asked for this passphrase when using the key.

Using a passphrase is recommended for private keys used for interactive administration.

### List generated keys

```bash
ls -l ~/.ssh/
```

### Display the public key

```bash
cat ~/.ssh/devops_key.pub
```

Important:

You can share a public key when configuring SSH access.

Never share or upload the corresponding private key.

---

## 7. What Is the SSH Directory?

Linux stores user-specific SSH configuration and key files in:

```text
~/.ssh/
```

Example directory structure:

```text
/home/ubuntu/.ssh/
|
|-- authorized_keys
|-- known_hosts
|-- config
|-- id_ed25519
|-- id_ed25519.pub
```

Explanation:

| File | Purpose |
|---|---|
| `authorized_keys` | Public keys allowed to authenticate to the account |
| `known_hosts` | Host identities recorded by the SSH client |
| `config` | Client-side SSH configuration |
| `id_ed25519` | Private key |
| `id_ed25519.pub` | Public key |

Some files may not exist until you create or use them.

### Check SSH directory

```bash
ls -la ~/.ssh/
```

### Create SSH directory

```bash
mkdir -p ~/.ssh
```

### Set secure directory permissions

```bash
chmod 700 ~/.ssh
```

This allows only the owner to access the directory.

---

## 8. What Is authorized_keys?

The `authorized_keys` file stores public keys that are permitted to authenticate to a particular user account.

The file is commonly located at:

```text
~/.ssh/authorized_keys
```

Example:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... user@computer
```

Each public key normally occupies a separate line.

### View authorized keys

```bash
cat ~/.ssh/authorized_keys
```

### Create the file if required

```bash
touch ~/.ssh/authorized_keys
```

### Set secure permissions

```bash
chmod 600 ~/.ssh/authorized_keys
```

### Set ownership

```bash
sudo chown -R ubuntu:ubuntu /home/ubuntu/.ssh
```

Replace `ubuntu` with the actual account name when necessary.

Important:

- Only add public keys from trusted users.
- Do not place private keys in `authorized_keys`.
- Incorrect ownership or permissions can cause SSH public key authentication to fail.
- Never use `chmod 777` to resolve SSH permission problems.

---

## 9. Configure Public Key Authentication

Suppose you have:

Client public key:

```text
~/.ssh/id_ed25519.pub
```

Remote server account:

```text
ubuntu
```

Remote server address:

```text
192.168.1.20
```

### Step 1: Generate a key on the client

```bash
ssh-keygen -t ed25519
```

### Step 2: Display the public key

```bash
cat ~/.ssh/id_ed25519.pub
```

### Step 3: Copy the public key to the remote server

A convenient method is `ssh-copy-id`.

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@192.168.1.20
```

You may need to authenticate using an already permitted method.

The command adds the public key to the remote account's `authorized_keys` file.

### Step 4: Connect using the key

```bash
ssh -i ~/.ssh/id_ed25519 ubuntu@192.168.1.20
```

### Step 5: Verify authentication

If the connection succeeds using your key, public key authentication is working.

Important:

`ssh-copy-id` requires initial access to the remote account through an existing authentication method.

It does not bypass server authentication controls.

If the command is unavailable, the public key can be added manually through an authorized administrative process.

---

## 10. What Is the known_hosts File?

The `known_hosts` file stores host identity information recorded by the SSH client.

It helps the client recognize the remote SSH server on future connections.

Location:

```text
~/.ssh/known_hosts
```

### What happens during the first SSH connection?

The SSH server presents its host key.

The SSH client checks whether it already recognizes that host.

If it is a new host, the client may ask you to verify and trust its fingerprint.

Example prompt:

```text
The authenticity of host '192.168.1.20' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting?
```

Before accepting the fingerprint, verify it through a trusted channel, such as your administrator or the server console.

### Display recorded host keys

```bash
ssh-keygen -F 192.168.1.20
```

### Display fingerprints of known hosts

```bash
ssh-keygen -lf ~/.ssh/known_hosts
```

### Remove a host entry

If a host key has legitimately changed and its new fingerprint has been independently verified:

```bash
ssh-keygen -R 192.168.1.20
```

Important:

An SSH host key warning can indicate a legitimate server replacement, but it can also indicate a security problem such as a possible man-in-the-middle attack.

Never ignore the warning or remove the old key before verifying the new fingerprint.

---

## 11. Connect to a Remote Linux Server

General SSH syntax:

```bash
ssh USERNAME@SERVER_IP
```

Example:

```bash
ssh ubuntu@192.168.1.20
```

### Connect using a specific private key

```bash
ssh -i ~/.ssh/devops_key ubuntu@192.168.1.20
```

### Connect using a custom SSH port

```bash
ssh -p 2222 ubuntu@192.168.1.20
```

### Connect using a specific private key and custom port

```bash
ssh -i ~/.ssh/devops_key -p 2222 ubuntu@192.168.1.20
```

### Connect to an AWS EC2 Ubuntu instance

```bash
ssh -i my-key.pem ubuntu@EC2_PUBLIC_IP
```

Common default usernames depend on the AMI.

Examples:

| Linux Image | Common Username |
|---|---|
| Ubuntu | `ubuntu` |
| Amazon Linux | `ec2-user` |
| Debian | `admin` or image-specific user |
| RHEL | `ec2-user` or image-specific user |

Always confirm the correct username for the instance image.

---

## 12. What Is SSH Agent?

An SSH agent stores private-key credentials in memory so you do not have to repeatedly enter the private-key passphrase.

It is useful when managing multiple servers.

### Start an SSH agent

```bash
eval "$(ssh-agent -s)"
```

### Add a private key

```bash
ssh-add ~/.ssh/id_ed25519
```

If the key has a passphrase, the agent asks for it.

### List loaded keys

```bash
ssh-add -l
```

### Display public keys from the agent

```bash
ssh-add -L
```

### Remove all keys from the agent

```bash
ssh-add -D
```

Important:

An SSH agent does not replace private-key security.

Protect access to your local account and agent socket.

---

## 13. What Is SSH Client Configuration?

SSH client configuration helps simplify connections to frequently used servers.

The per-user configuration file is:

```text
~/.ssh/config
```

### Create or edit the configuration

```bash
nano ~/.ssh/config
```

### Example configuration

```sshconfig
Host app-server
    HostName 192.168.1.20
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/devops_key

Host database-server
    HostName 192.168.1.30
    User ubuntu
    Port 2222
    IdentityFile ~/.ssh/database_key
```

Explanation:

| Setting | Purpose |
|---|---|
| `Host` | Alias used by the client |
| `HostName` | Actual server hostname or IP |
| `User` | Remote username |
| `Port` | SSH server port |
| `IdentityFile` | Private key to use |

### Set secure permissions

```bash
chmod 600 ~/.ssh/config
```

### Connect using an alias

```bash
ssh app-server
```

Instead of typing:

```bash
ssh -i ~/.ssh/devops_key ubuntu@192.168.1.20
```

The SSH client uses the stored configuration.

### Inspect effective client configuration

```bash
ssh -G app-server
```

This displays the configuration that SSH will use for the alias.

Important:

SSH client configuration is different from the SSH server configuration.

---

## 14. SSH Server Configuration

The SSH server configuration is commonly stored in:

```text
/etc/ssh/sshd_config
```

Additional configuration files can be included from:

```text
/etc/ssh/sshd_config.d/
```

Inspect the main configuration:

```bash
sudo cat /etc/ssh/sshd_config
```

List additional configuration files:

```bash
sudo ls -l /etc/ssh/sshd_config.d/
```

### Important SSH server settings

| Setting | Purpose |
|---|---|
| `Port` | Configures the listening port |
| `PermitRootLogin` | Controls direct root login |
| `PasswordAuthentication` | Controls password authentication |
| `PubkeyAuthentication` | Controls public key authentication |
| `AllowUsers` | Restricts login to specified users |
| `AllowGroups` | Restricts login to specified groups |
| `MaxAuthTries` | Limits authentication attempts per connection |

The actual effective settings depend on the complete configuration, including included files and command-line options.

### Check effective SSH server configuration

```bash
sudo sshd -T
```

Check a specific setting:

```bash
sudo sshd -T | grep -i passwordauthentication
```

This is useful because the setting shown in one configuration file may not represent the final effective configuration.

Important:

Do not change SSH server security settings without understanding the effect on existing access methods.

---

## 15. How to Secure SSH Access

As a DevOps engineer, follow these SSH security practices.

### 1. Prefer Public Key Authentication

Use secure SSH key pairs rather than relying only on passwords.

### 2. Protect Private Keys

Never:
- Share private keys.
- Upload private keys to GitHub.
- Send private keys through chat.
- Store private keys in public repositories.

### 3. Use Secure Permissions

Example:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/authorized_keys
```

The public key can generally be readable by other users. The private key must remain restricted.

### 4. Restrict SSH Access

Allow SSH from trusted administration networks wherever practical.

### 5. Avoid Unnecessary Root Login

Use a normal administrative account with controlled privilege escalation through sudo.

### 6. Remove Old Authorized Keys

Remove public keys when users or systems no longer need access.

### 7. Verify Server Host Keys

Check host fingerprints through a trusted channel.

### 8. Keep OpenSSH Updated

Install security updates according to the server maintenance process.

### 9. Monitor SSH Logs

Investigate suspicious or unexpected login activity.

### 10. Use Alternative Recovery Methods

For AWS instances, consider Systems Manager Session Manager when appropriate.

Important:

Changing the SSH port alone does not provide strong security. Access restrictions, authentication, patching, and monitoring are more important.

---

## 16. Troubleshooting SSH Connection Problems

SSH connections can fail for several reasons.

Common errors include:

- Connection timed out.
- Connection refused.
- Permission denied.
- Host key verification failed.
- No route to host.
- Connection closed by remote host.

Let's investigate each category.

### Problem 1: Connection Timed Out

Example:

```text
ssh: connect to host 192.168.1.20 port 22: Connection timed out
```

Possible causes:

- Destination is unreachable.
- Firewall silently drops packets.
- AWS security group blocks TCP 22.
- Network ACL blocks traffic.
- Routing is incorrect.
- Remote server is unavailable.

Troubleshooting:

```bash
ip route get 192.168.1.20
```

Check TCP connectivity:

```bash
nc -vz 192.168.1.20 22
```

For an AWS EC2 instance, inspect the security group, Network ACL, subnet route table, and instance status.

A timeout alone does not identify which component is blocking the connection.

### Problem 2: Connection Refused

Example:

```text
ssh: connect to host 192.168.1.20 port 22: Connection refused
```

Possible causes:

- SSH server is not running.
- SSH server is not listening on port 22.
- SSH is listening on another address or port.
- A firewall actively rejects the connection.

If you have console or alternative access to the remote server, check:

```bash
sudo systemctl status ssh
```

Check the listener:

```bash
sudo ss -tlnp | grep ':22'
```

Inspect the SSH server configuration and firewall rules.

### Problem 3: Permission Denied

Example:

```text
Permission denied (publickey).
```

Possible causes:

- Incorrect username.
- Wrong private key.
- Public key missing from `authorized_keys`.
- Incorrect SSH file permissions.
- Incorrect ownership.
- Public key authentication disabled.
- Account login restrictions.

Check the client-side private key permissions:

```bash
ls -l ~/.ssh/
```

Check the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

When you have authorized access to the server, check:

```bash
sudo ls -ld /home/ubuntu/.ssh
sudo ls -l /home/ubuntu/.ssh/authorized_keys
```

Replace `ubuntu` with the relevant account.

### Problem 4: Host Key Verification Failed

Example:

```text
Host key verification failed.
```

Possible causes:

- The server host key changed.
- A server was rebuilt.
- The same IP now points to a different server.
- The connection could be subject to a man-in-the-middle attack.

Check the stored key:

```bash
ssh-keygen -F 192.168.1.20
```

Verify the new host fingerprint through a trusted source before updating `known_hosts`.

Do not automatically remove the old key to silence the warning.

### Problem 5: No Route to Host

Example:

```text
No route to host
```

Check:

```bash
ip addr show
```

```bash
ip route show
```

Check the destination route:

```bash
ip route get 192.168.1.20
```

Investigate routing, gateways, and firewall rules.

### Problem 6: SSH Configuration Error

If you modify the SSH server configuration, validate it before applying changes.

```bash
sudo sshd -t
```

No output generally indicates that the configuration passed the syntax test.

For more information:

```bash
sudo sshd -T
```

Do not restart or reload SSH until the configuration is validated and recovery access is available.

---

## 17. Enable SSH Debugging

SSH provides verbose debugging options.

These are useful when the connection fails.

### Basic verbose output

```bash
ssh -v ubuntu@192.168.1.20
```

### More detailed output

```bash
ssh -vv ubuntu@192.168.1.20
```

### Maximum common verbosity

```bash
ssh -vvv ubuntu@192.168.1.20
```

Verbose output helps investigate:

- Client configuration.
- DNS and hostname handling.
- Connection attempts.
- Server host key verification.
- Authentication methods.
- Private key selection.
- Authentication failures.

### Debug using a particular key

```bash
ssh -vvv -i ~/.ssh/devops_key ubuntu@192.168.1.20
```

Important:

Verbose SSH logs may contain sensitive operational information. Do not publish them without reviewing and removing sensitive data.

---

## 18. Check SSH Logs on Ubuntu

SSH server logs help investigate authentication and connection problems.

### Check the SSH service journal

```bash
sudo journalctl -u ssh -b
```

### Follow SSH logs in real time

```bash
sudo journalctl -u ssh -f
```

Press `Ctrl+C` to stop following the logs.

### Check authentication logs

```bash
sudo tail -50 /var/log/auth.log
```

### Search for failed login messages

```bash
sudo grep -i "failed password" /var/log/auth.log
```

### Search for accepted authentication messages

```bash
sudo grep -i "accepted" /var/log/auth.log
```

These log locations and messages depend on the operating system and logging configuration.

Important:

Check server logs only when you have legitimate access to the remote system.

---

## 19. What Is SSH Port Forwarding?

SSH port forwarding securely transports network connections through an SSH connection.

It is also called SSH tunneling.

Three common types:

1. Local port forwarding.
2. Remote port forwarding.
3. Dynamic port forwarding.

### 1. Local Port Forwarding

Suppose a database server is accessible from an SSH server but is not directly accessible from your local machine.

You can create a local tunnel.

```bash
ssh -L 3307:127.0.0.1:3306 ubuntu@BASTION_IP
```

Explanation:

- `-L`: Local port forwarding.
- `3307`: Local port on your computer.
- `127.0.0.1`: Database destination as seen from the SSH server.
- `3306`: Database port.
- `BASTION_IP`: SSH server address.

Your local database client can then connect to:

```text
127.0.0.1:3307
```

Traffic is forwarded through the SSH connection.

### 2. Remote Port Forwarding

Remote forwarding exposes a local service through a port on the remote SSH server.

Example:

```bash
ssh -R 8081:127.0.0.1:8080 ubuntu@REMOTE_SERVER
```

This requests forwarding of connections arriving at the remote server's port 8081 to the local computer's port 8080.

The actual accessibility depends on SSH server forwarding policy and bind settings.

### 3. Dynamic Port Forwarding

Dynamic forwarding creates a local SOCKS proxy.

Example:

```bash
ssh -D 1080 ubuntu@REMOTE_SERVER
```

A compatible client can use:

```text
SOCKS Proxy: 127.0.0.1
Port: 1080
```

Important:

Use SSH forwarding only for authorized administration and troubleshooting. Forwarding permissions may be restricted by server policy.

---

## 20. Transfer Files Using SCP

SCP stands for Secure Copy Protocol.

It is used to copy files between systems over SSH.

### Copy a local file to a remote server

```bash
scp app.log ubuntu@192.168.1.20:/home/ubuntu/
```

### Copy a remote file to the local system

```bash
scp ubuntu@192.168.1.20:/home/ubuntu/app.log .
```

### Copy a directory recursively

```bash
scp -r ./myapp ubuntu@192.168.1.20:/home/ubuntu/
```

### Use a custom SSH key

```bash
scp -i ~/.ssh/devops_key app.log ubuntu@192.168.1.20:/home/ubuntu/
```

### Use a custom port

```bash
scp -P 2222 app.log ubuntu@192.168.1.20:/home/ubuntu/
```

Important:

SCP uses SSH authentication and network access.

Do not copy private keys to remote systems unnecessarily.

---

## 21. Transfer Files Using SFTP

SFTP stands for SSH File Transfer Protocol.

It provides secure file transfer and file-management operations through SSH.

Connect:

```bash
sftp ubuntu@192.168.1.20
```

Common SFTP commands:

| Command | Purpose |
|---|---|
| `pwd` | Display remote working directory |
| `lpwd` | Display local working directory |
| `ls` | List remote files |
| `lls` | List local files |
| `cd` | Change remote directory |
| `lcd` | Change local directory |
| `get` | Download a remote file |
| `put` | Upload a local file |
| `mkdir` | Create a remote directory |
| `exit` | Close the SFTP session |

Example SFTP session:

```text
sftp> pwd
sftp> ls
sftp> put app.log
sftp> get remote.log
sftp> exit
```

SFTP is useful for securely transferring files between Linux systems.

---

## 22. What Is the Difference Between SSH, SCP, and SFTP?

| Tool | Purpose |
|---|---|
| SSH | Remote login and command execution |
| SCP | File copying over SSH |
| SFTP | Secure file transfer and remote file management |

All three use SSH transport and authentication.

Modern OpenSSH implementations provide SCP using SFTP-based transfer internally by default, while retaining the familiar `scp` command syntax.

---

## 23. SSH in AWS EC2

SSH is commonly used to access Ubuntu EC2 instances.

Example:

```bash
ssh -i my-key.pem ubuntu@EC2_PUBLIC_IP
```

### Important EC2 SSH requirements

1. EC2 instance must be running.
2. Correct public IP or accessible private address.
3. Correct SSH username.
4. Correct private key.
5. Appropriate security group rules.
6. Suitable subnet routing and network access.
7. SSH service must be available.
8. Host firewall must permit SSH.

### EC2 security group example

Inbound rule:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| SSH | TCP | 22 | Trusted administration IP |

Avoid allowing SSH from `0.0.0.0/0` unless there is a justified and controlled requirement.

### Check private key permissions on Linux

```bash
chmod 400 my-key.pem
```

This makes the private key readable only by its owner.

### Common EC2 usernames

| AMI | Username |
|---|---|
| Ubuntu | `ubuntu` |
| Amazon Linux | `ec2-user` |
| Debian | Image-specific; commonly `admin` |
| RHEL | `ec2-user` or image-specific user |

Always check the actual AMI documentation.

---

## 24. Practical DevOps Scenario

### Scenario: SSH Connection to an Ubuntu EC2 Instance Fails

You try connecting:

```bash
ssh -i my-key.pem ubuntu@EC2_PUBLIC_IP
```

But the connection fails.

Follow a structured investigation.

### Step 1: Check the EC2 instance state

In AWS Console, confirm that the instance is running and its status checks are healthy.

### Step 2: Verify the public IP

Confirm the correct public IPv4 address or Elastic IP.

### Step 3: Check the private key file

On your local machine:

```bash
ls -l my-key.pem
```

For Linux or macOS:

```bash
chmod 400 my-key.pem
```

### Step 4: Check the username

For an Ubuntu AMI:

```text
ubuntu
```

### Step 5: Check security group rules

Verify that inbound TCP port 22 is permitted from your trusted source IP.

### Step 6: Check network routing

Verify the public subnet's Internet Gateway route and the instance's public IP configuration for direct internet SSH access.

### Step 7: Test TCP connectivity

From your local machine:

```bash
nc -vz EC2_PUBLIC_IP 22
```

### Step 8: Enable SSH debugging

```bash
ssh -vvv -i my-key.pem ubuntu@EC2_PUBLIC_IP
```

Inspect where the connection fails.

### Step 9: Use alternative access when available

If SSH is unavailable, consider an authorized recovery option such as:

- AWS Systems Manager Session Manager.
- EC2 Serial Console, where supported and configured.
- A documented instance recovery procedure.

### Step 10: Check the SSH server from alternate access

If you gain console or management access:

```bash
sudo systemctl status ssh
```

Check port 22:

```bash
sudo ss -tlnp | grep ':22'
```

Check SSH logs:

```bash
sudo journalctl -u ssh -b
```

### Step 11: Identify the actual cause

Possible causes:

- Incorrect private key.
- Incorrect username.
- Security group restriction.
- Network ACL restriction.
- Routing problem.
- SSH server unavailable.
- Host firewall restriction.

### Step 12: Verify access

After resolving the problem:

```bash
ssh -i my-key.pem ubuntu@EC2_PUBLIC_IP
```

Confirm that you can execute remote Linux commands.

Important:

Do not disable SSH authentication controls or the firewall as a quick fix.

---

## 25. Important SSH Commands Summary

| Command | Purpose |
|---|---|
| `ssh -V` | Check SSH client version |
| `sudo systemctl status ssh` | Check SSH server status |
| `sudo ss -tlnp | grep ':22'` | Check SSH listening port |
| `ssh-keygen -t ed25519` | Generate an SSH key pair |
| `cat ~/.ssh/id_ed25519.pub` | Display public key |
| `ssh-copy-id USER@HOST` | Copy a public key to a remote account |
| `ssh -i KEY USER@HOST` | Connect using a specific private key |
| `ssh -v USER@HOST` | Enable verbose SSH output |
| `ssh -vvv USER@HOST` | Enable detailed SSH debugging |
| `ssh-add KEY` | Add a key to the SSH agent |
| `ssh-add -l` | List loaded keys |
| `ssh-keygen -F HOST` | Search known host entries |
| `ssh-keygen -R HOST` | Remove a known host entry after verification |
| `sudo sshd -t` | Validate SSH server configuration |
| `sudo sshd -T` | Display effective SSH server settings |
| `sudo journalctl -u ssh -b` | Inspect SSH service logs |
| `scp FILE USER@HOST:PATH` | Copy files using SSH |
| `sftp USER@HOST` | Start an SFTP session |
| `ssh -L ...` | Configure local port forwarding |
| `ssh -R ...` | Configure remote port forwarding |
| `ssh -D ...` | Configure dynamic port forwarding |

---

## 26. Practical Exercises

### Exercise 1: Explore SSH

Run:

```bash
ssh -V
which ssh
which ssh-keygen
```

Answer:

1. What is SSH?
2. What is the difference between an SSH client and server?
3. Which command displays the SSH version?

### Exercise 2: Generate an SSH Key Pair

On your local Linux machine or WSL:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/linux-lab-key
```

List the files:

```bash
ls -l ~/.ssh/linux-lab-key*
```

Display the public key:

```bash
cat ~/.ssh/linux-lab-key.pub
```

Answer:

1. Which file is the private key?
2. Which file is the public key?
3. Why must the private key remain secret?

You do not need to upload or share these keys.

### Exercise 3: Understand SSH Permissions

Inspect:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/
```

Understand these permission settings:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

Answer:

1. Why should the private key have restricted permissions?
2. Why is the public key different?
3. What is the purpose of the `.ssh` directory?

### Exercise 4: Explore SSH Configuration

Run:

```bash
ls -l ~/.ssh/
```

If you have an SSH client configuration file:

```bash
cat ~/.ssh/config
```

Understand:
- Host.
- HostName.
- User.
- Port.
- IdentityFile.

Do not modify a working production configuration for practice.

### Exercise 5: Explore SSH Server Configuration

On an Ubuntu system where you have administrative access:

```bash
sudo cat /etc/ssh/sshd_config
sudo ls -l /etc/ssh/sshd_config.d/
```

Check the effective configuration:

```bash
sudo sshd -T | grep -E 'port|pubkeyauthentication|passwordauthentication'
```

Answer:

1. Where is the SSH server configuration stored?
2. What does `Port` control?
3. What does `PubkeyAuthentication` control?
4. What is the difference between ssh and sshd?

Do not change server authentication settings during this exercise.

### Exercise 6: Explore SSH Logs

Run:

```bash
sudo journalctl -u ssh -b
```

Answer:

1. What type of information appears in SSH logs?
2. How can logs help investigate authentication failures?
3. What does Permission denied usually indicate?

### Exercise 7: Understand File Transfer

Read the command documentation:

```bash
man scp
man sftp
```

Answer:

1. What is SCP?
2. What is SFTP?
3. What is the difference between SSH and SCP?

### Exercise 8: Explore SSH Debugging

Read the SSH client manual:

```bash
man ssh
```

Understand:

```bash
ssh -v USER@HOST
ssh -vvv USER@HOST
```

Answer:

1. What does verbose mode display?
2. How can it help investigate public key authentication?
3. Why should debugging output be treated carefully?

---

## 27. Interview Questions and Answers

### Q1. What is SSH?

SSH stands for Secure Shell. It is a protocol used for secure remote access and communication.

### Q2. What is the default SSH port?

The default SSH server port is TCP 22.

### Q3. What is the difference between SSH client and SSH server?

The SSH client initiates a connection.

The SSH server accepts and handles incoming SSH connections.

### Q4. What is an SSH key pair?

An SSH key pair consists of a private key and a public key used for public key authentication.

### Q5. What is authorized_keys?

It is a file containing public keys permitted to authenticate to a specific user account.

### Q6. What is known_hosts?

It is a client-side file containing previously recorded SSH server host keys.

### Q7. What is the purpose of ssh-keygen?

It generates and manages SSH key pairs.

### Q8. What is the purpose of ssh-copy-id?

It copies a client's public key to a remote user's authorized_keys file.

### Q9. What is the purpose of ssh-agent?

It holds unlocked private-key credentials in memory to simplify authentication.

### Q10. What is the difference between private and public keys?

The private key is kept secret by the client.

The public key is installed on the server for authentication.

### Q11. What is the purpose of ~/.ssh/config?

It stores per-user SSH client configuration for frequently accessed servers.

### Q12. Where is the SSH server configuration stored on Ubuntu?

Common locations are:

```text
/etc/ssh/sshd_config
/etc/ssh/sshd_config.d/
```

### Q13. How do you validate SSH server configuration?

```bash
sudo sshd -t
```

### Q14. How do you troubleshoot SSH authentication problems?

Check:

- Username.
- Private key.
- Public key in authorized_keys.
- File permissions.
- File ownership.
- Authentication configuration.
- SSH server logs.

### Q15. What does Permission denied (publickey) mean?

The server did not accept the public key authentication attempt. The username, key, account configuration, or permissions may be incorrect.

### Q16. What is SSH port forwarding?

SSH port forwarding securely transports network connections through an SSH connection.

### Q17. What is the difference between SSH, SCP, and SFTP?

SSH provides remote access and command execution.

SCP copies files over SSH.

SFTP provides secure remote file transfer and file management.

### Q18. Why should private keys not be uploaded to GitHub?

A private key can provide access to systems. Exposing it may allow unauthorized access.

### Q19. How do you check whether SSH is listening on port 22?

```bash
sudo ss -tlnp | grep ':22'
```

### Q20. How do you troubleshoot an SSH connection timeout?

Check the destination IP, routing, TCP port connectivity, security groups, Network ACLs, and host firewall rules.

### Q21. What is the purpose of SSH host key verification?

It helps the client verify that it is connecting to the expected SSH server rather than an impersonating server.

### Q22. Why should you be careful when changing sshd_config?

An incorrect configuration can prevent new SSH connections and potentially lock administrators out of the server.

---

## 28. Key Takeaways

- SSH stands for Secure Shell.
- SSH provides encrypted remote communication.
- TCP port 22 is the default SSH port.
- OpenSSH provides SSH client and server tools.
- Public key authentication uses a private key and public key.
- The private key must remain secret.
- authorized_keys stores permitted public keys.
- known_hosts stores recorded SSH host identities.
- ssh-keygen generates SSH keys.
- ssh-copy-id installs a public key on a remote account.
- ssh-agent manages unlocked keys in memory.
- ~/.ssh/config simplifies client connections.
- sshd_config controls SSH server configuration.
- sshd -t validates server configuration.
- ssh -vvv provides detailed connection diagnostics.
- SCP and SFTP provide secure file-transfer capabilities.
- SSH port forwarding creates secure network tunnels.
- Always verify host fingerprints before trusting a server.
- Avoid changing SSH authentication or firewall settings without recovery access.

**Next Topic:** Linux Network File Sharing Using NFS and SMB.
