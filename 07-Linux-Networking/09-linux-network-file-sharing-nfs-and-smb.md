
# Linux Network File Sharing Using NFS and SMB

## 1. What Is Network File Sharing?

Network file sharing allows multiple computers to access files and directories over a network.

Instead of storing the same files on every server, we can store them in one location and allow authorized systems to access them.

Example:

Suppose an organization has three Linux servers:

- Application Server 1
- Application Server 2
- Backup Server

All three servers need access to shared files.

A network file server can provide a common storage location.

```text
             File Server
                  |
             Shared Storage
                  |
          Network File Sharing
                  |
       +----------+----------+
       |          |          |
       v          v          v
    Server 1   Server 2   Server 3
```

Benefits:
- Centralized file storage.
- Shared access to files.
- Easier administration.
- Centralized backup management.
- Reduced duplication of files.

As a DevOps engineer, network file sharing knowledge is useful for:
- Shared application directories.
- Centralized backup storage.
- Shared configuration files.
- Application deployment.
- Shared storage across Linux servers.

---

## 2. What Is NFS?

NFS stands for Network File System.

NFS is a network file-sharing protocol commonly used to share directories between Linux and Unix systems.

It allows a client system to access a directory located on a remote NFS server.

Example:

```text
             NFS Server
             /data/shared
                  |
                  |
             NFS Protocol
                  |
          +-------+-------+
          |               |
          v               v
      Linux Client 1   Linux Client 2
        /mnt/shared     /mnt/shared
```

Both clients can access the shared directory, subject to the server's export rules and filesystem permissions.

### Common NFS use cases

- Shared Linux storage.
- Application data sharing.
- Shared build directories.
- Backup storage.
- Shared files across multiple servers.

### Common NFS ports

| Port | Protocol | Purpose |
|---|---|---|
| 2049 | TCP/UDP | NFS |
| 111 | TCP/UDP | rpcbind, commonly used by NFSv3 |
 
NFSv4 commonly uses TCP port 2049 directly.

NFSv3 may require additional RPC services and ports, depending on configuration.

---

## 3. What Is an NFS Server?

An NFS server is a Linux system that exports directories so that authorized clients can access them over the network.

Example:

```text
NFS Server
Private IP: 10.0.1.10
Shared Directory: /data/shared
```

The server controls:
- Which directories are shared.
- Which client systems can access them.
- Which access permissions are granted.
- Whether clients can read or write files.

### What Is an NFS Client?

An NFS client is a system that mounts and accesses a directory exported by an NFS server.

Example:

```text
NFS Server:
10.0.1.10:/data/shared

NFS Client Mount Point:
/mnt/shared
```

The client accesses the remote directory through `/mnt/shared`.

---

## 4. Install NFS Server on Ubuntu

Let's understand how to configure an Ubuntu server as an NFS server.

### Step 1: Update package information

```bash
sudo apt update
```

### Step 2: Install the NFS server package

```bash
sudo apt install nfs-kernel-server
```

### Step 3: Check the NFS server service

```bash
sudo systemctl status nfs-kernel-server
```

### Step 4: Enable NFS at startup

```bash
sudo systemctl enable nfs-kernel-server
```

### Step 5: Check NFS-related processes

```bash
ps aux | grep -E 'nfs|rpc'
```

Important:

NFS service management can vary by distribution and NFS version. On Ubuntu, `nfs-kernel-server` is the commonly used server package.

---

## 5. Create a Shared Directory on the NFS Server

Suppose we want to share:

```text
/data/shared
```

### Step 1: Create the directory

```bash
sudo mkdir -p /data/shared
```

### Step 2: Create a test file

```bash
sudo touch /data/shared/test.txt
```

### Step 3: Check directory permissions

```bash
ls -ld /data/shared
```

### Step 4: Set appropriate ownership

For this example, we will create a group called `sharedgroup` and use it for shared access.

```bash
sudo groupadd sharedgroup
```

Create a test user if required:

```bash
sudo useradd -m -g sharedgroup nfsuser
```

Set directory ownership:

```bash
sudo chown root:sharedgroup /data/shared
```

Set directory permissions:

```bash
sudo chmod 2770 /data/shared
```

Explanation:
- `2`: Enables the setgid bit on the directory.
- `770`: Owner and group have full access; others have no access.

The setgid bit helps new files and directories inherit the directory's group.

Important:

NFS generally uses numeric user and group IDs to determine ownership and permissions. For predictable access, user and group IDs must be managed consistently across the server and clients, or an appropriate centralized identity system must be used.

---

## 6. What Is /etc/exports?

The NFS server uses the following file to define exported directories:

```text
/etc/exports
```

This file controls:
- Which directory is shared.
- Which clients can access it.
- Which options apply to those clients.

View the file:

```bash
cat /etc/exports
```

Edit it:

```bash
sudo nano /etc/exports
```

Example entry:

```text
/data/shared 10.0.2.0/24(rw,sync,root_squash,no_subtree_check)
```

Explanation:

| Option | Purpose |
|---|---|
| `rw` | Allows read and write access |
| `ro` | Allows read-only access |
| `sync` | Replies after changes have been committed to stable storage |
| `async` | Allows replies before changes are committed; may increase performance risk |
| `root_squash` | Maps remote root requests to an anonymous identity |
| `no_root_squash` | Does not apply the normal root-squashing behaviour |
| `no_subtree_check` | Disables subtree checking |

The example shares `/data/shared` with clients in `10.0.2.0/24`.

Use the actual trusted client subnet from your network.

Important security practices:

- Restrict exports to trusted client IP addresses or networks.
- Prefer read-only access when clients do not need to write.
- Avoid `no_root_squash` unless there is a specific, carefully reviewed requirement.
- Do not export sensitive directories unnecessarily.

---

## 7. Configure and Apply NFS Exports

After editing `/etc/exports`, apply the configuration.

### Step 1: Apply export changes

```bash
sudo exportfs -ra
```

This reloads the export configuration.

### Step 2: List exported directories

```bash
sudo exportfs -v
```

### Step 3: Check the NFS service

```bash
sudo systemctl status nfs-kernel-server
```

### Step 4: Check NFS listening sockets

```bash
sudo ss -tulnp | grep ':2049'
```

This helps check whether NFS is listening on port 2049.

The command output may vary according to NFS configuration and how the socket is displayed.

---

## 8. Configure the Firewall for NFS

The NFS server must allow traffic from authorized NFS clients.

For a typical NFSv4 configuration, allow TCP port 2049 from the trusted client subnet.

Example:

```bash
sudo ufw allow from 10.0.2.0/24 to any port 2049 proto tcp
```

Check firewall status:

```bash
sudo ufw status verbose
```

Important:

- Replace the example subnet with the actual client subnet.
- NFSv3 may require additional RPC ports.
- Avoid exposing NFS directly to the public internet.
- Configure AWS security groups and Network ACLs appropriately when using EC2.

---

## 9. Install NFS Client on Ubuntu

Now let's configure another Ubuntu system to access the shared directory.

### Step 1: Update package information

```bash
sudo apt update
```

### Step 2: Install NFS client utilities

```bash
sudo apt install nfs-common
```

The `nfs-common` package provides common NFS client utilities.

### Step 3: Check NFS client commands

```bash
which mount.nfs
```

### Step 4: Check available NFS exports

Use:

```bash
showmount -e NFS_SERVER_IP
```

Example:

```bash
showmount -e 10.0.1.10
```

Replace the IP address with the actual NFS server address.

Note:

`showmount` is particularly useful with NFSv3 and RPC-based discovery. Its output may not be available for an NFSv4-only configuration.

---

## 10. Mount an NFS Shared Directory

Suppose:

NFS Server:

```text
10.0.1.10
```

Exported directory:

```text
/data/shared
```

NFS Client mount point:

```text
/mnt/shared
```

### Step 1: Create the mount point on the client

```bash
sudo mkdir -p /mnt/shared
```

### Step 2: Mount the NFS directory

```bash
sudo mount -t nfs 10.0.1.10:/data/shared /mnt/shared
```

Explanation:

- `mount`: Mounts a filesystem.
- `-t nfs`: Specifies the NFS filesystem type.
- `10.0.1.10`: NFS server address.
- `/data/shared`: Exported directory on the server.
- `/mnt/shared`: Local mount point on the client.

### Step 3: Verify the mount

```bash
findmnt /mnt/shared
```

### Step 4: Check filesystem usage

```bash
df -hT /mnt/shared
```

### Step 5: Access shared files

```bash
ls -la /mnt/shared
```

You should see the contents of the exported NFS directory, provided access is permitted.

### Step 6: Create a test file

```bash
touch /mnt/shared/client-test.txt
```

This succeeds only if the server export, filesystem permissions, and identity mapping allow the client user to write.

### Step 7: Verify on the NFS server

On the NFS server:

```bash
ls -l /data/shared
```

The test file should appear if the write operation succeeded.

---

## 11. What Is Persistent NFS Mounting?

A manual NFS mount generally does not survive a reboot.

To make the mount persistent, configure:

```text
/etc/fstab
```

Example entry:

```text
10.0.1.10:/data/shared /mnt/shared nfs defaults,_netdev,nofail 0 0
```

Explanation:

| Option | Purpose |
|---|---|
| Server path | Remote NFS export |
| `/mnt/shared` | Local mount point |
| `nfs` | Filesystem type |
| `defaults` | Standard mount options |
| `_netdev` | Marks it as a network-dependent mount |
| `nofail` | Allows normal boot to continue if this optional mount fails |
| `0` | Dump setting |
| `0` | Filesystem check order |

### Step 1: Create the mount point

```bash
sudo mkdir -p /mnt/shared
```

### Step 2: Back up fstab

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
```

### Step 3: Edit fstab

```bash
sudo nano /etc/fstab
```

Add the appropriate NFS entry.

### Step 4: Reload systemd

```bash
sudo systemctl daemon-reload
```

### Step 5: Verify the configuration

```bash
sudo findmnt --verify --verbose
```

### Step 6: Test the mount

```bash
sudo mount -a
```

### Step 7: Verify

```bash
findmnt /mnt/shared
```

Important:

- `nofail` is suitable only when the network mount is optional during boot.
- Critical applications must not start before required shared storage is available.
- Network availability and server readiness must be considered.
- Test the configuration before rebooting.

---

## 12. Unmount an NFS Share

To unmount an NFS filesystem:

```bash
sudo umount /mnt/shared
```

Verify:

```bash
findmnt /mnt/shared
```

If the target is busy, investigate processes:

```bash
sudo fuser -vm /mnt/shared
```

Important:

Do not force-unmount a production NFS share without understanding which applications are using it.

---

## 13. What Is SMB?

SMB stands for Server Message Block.

SMB is a network file-sharing protocol commonly used by Windows systems, but Linux can also use it.

Linux commonly uses Samba to provide SMB file-sharing capabilities.

SMB is useful when sharing files between:

- Linux servers.
- Windows computers.
- Linux and Windows systems.
- NAS devices.
- Other SMB-compatible systems.

### Example architecture

```text
           Samba Server
           /data/shared
                 |
              SMB
                 |
        +--------+--------+
        |                 |
        v                 v
    Linux Client      Windows Client
```

### Common SMB port

| Port | Protocol | Purpose |
|---|---|---|
| 445 | TCP | SMB |

Modern SMB access commonly uses TCP port 445.

Do not expose SMB directly to the public internet.

---

## 14. What Is Samba?

Samba is an open-source software suite that implements SMB file-sharing and related services.

It allows Linux systems to share directories with Windows and other SMB clients.

Common Samba components include:

- `smbd`: Provides SMB file and printer sharing services.
- `nmbd`: Provides NetBIOS name services in configurations that use them.
- `smbpasswd`: Manages Samba user passwords.
- `smbclient`: Command-line SMB client.

### Common Samba use cases

- Sharing files between Linux and Windows.
- Creating shared folders.
- Providing centralized file access.
- Integrating Linux servers into Windows-oriented environments.

---

## 15. Install Samba on Ubuntu

Let's configure an Ubuntu server as an SMB file server.

### Step 1: Update package information

```bash
sudo apt update
```

### Step 2: Install Samba

```bash
sudo apt install samba
```

### Step 3: Check Samba service status

```bash
sudo systemctl status smbd
```

### Step 4: Enable Samba at boot

```bash
sudo systemctl enable smbd
```

### Step 5: Check the listening port

```bash
sudo ss -tlnp | grep ':445'
```

This checks whether the SMB service is listening on TCP port 445.

---

## 16. Create a Samba Shared Directory

Suppose we want to share:

```text
/data/smbshare
```

### Step 1: Create the directory

```bash
sudo mkdir -p /data/smbshare
```

### Step 2: Create a Linux user

Samba accounts are normally associated with existing Linux user accounts.

Example:

```bash
sudo useradd -M -s /usr/sbin/nologin smbuser
```

This creates a user account without an interactive login shell.

### Step 3: Create a shared group

```bash
sudo groupadd smbgroup
```

Add the Samba user to the group:

```bash
sudo usermod -aG smbgroup smbuser
```

### Step 4: Set directory ownership

```bash
sudo chown root:smbgroup /data/smbshare
```

### Step 5: Set directory permissions

```bash
sudo chmod 2770 /data/smbshare
```

This gives the owner and group full directory access and denies access to others through normal Unix permissions.

The setgid bit helps new content inherit the directory's group.

### Step 6: Check permissions

```bash
ls -ld /data/smbshare
```

---

## 17. Configure the Samba Share

Samba's main configuration file is:

```text
/etc/samba/smb.conf
```

View the configuration:

```bash
sudo cat /etc/samba/smb.conf
```

### Step 1: Back up the configuration

```bash
sudo cp -a /etc/samba/smb.conf /etc/samba/smb.conf.bak
```

### Step 2: Edit the configuration

```bash
sudo nano /etc/samba/smb.conf
```

Add a share definition:

```ini
[SharedFiles]
   path = /data/smbshare
   browseable = yes
   read only = no
   valid users = smbuser
   create mask = 0660
   directory mask = 2770
```

Explanation:

| Setting | Purpose |
|---|---|
| `[SharedFiles]` | Share name |
| `path` | Linux directory being shared |
| `browseable` | Controls whether the share is listed when browsing |
| `read only` | Controls whether the share is read-only |
| `valid users` | Restricts permitted Samba users |
| `create mask` | Maximum permissions for newly created files |
| `directory mask` | Maximum permissions for newly created directories |

Important:

`create mask` and `directory mask` do not replace normal Linux filesystem permissions.

Both Samba permissions and Linux ownership/permissions must permit access.

### Step 3: Create a Samba password

```bash
sudo smbpasswd -a smbuser
```

The command prompts you to enter and confirm a Samba password.

This adds the user to Samba's user database.

### Step 4: Enable the Samba account

```bash
sudo smbpasswd -e smbuser
```

### Step 5: Validate Samba configuration

```bash
sudo testparm
```

This checks the Samba configuration for errors.

### Step 6: Restart the Samba service

After validating the configuration:

```bash
sudo systemctl restart smbd
```

Check status:

```bash
sudo systemctl status smbd
```

### Step 7: Verify the listener

```bash
sudo ss -tlnp | grep ':445'
```

---

## 18. Configure the Firewall for SMB

SMB commonly uses TCP port 445.

For a trusted client subnet, a UFW rule can be:

```bash
sudo ufw allow from 10.0.2.0/24 to any port 445 proto tcp
```

Replace the example subnet with the actual trusted client network.

Check:

```bash
sudo ufw status verbose
```

Important:

- Restrict SMB access to trusted networks.
- Do not expose TCP port 445 directly to the internet.
- Configure AWS security groups and Network ACLs where applicable.
- Use suitable SMB authentication and encryption settings.

---

## 19. Access an SMB Share from Linux

Ubuntu Linux clients can access SMB shares using CIFS utilities.

CIFS is a file-sharing client interface commonly used for SMB shares.

### Step 1: Install CIFS utilities

```bash
sudo apt update
sudo apt install cifs-utils
```

### Step 2: Create a mount point

```bash
sudo mkdir -p /mnt/smbshare
```

### Step 3: Mount the Samba share

```bash
sudo mount -t cifs //10.0.1.10/SharedFiles /mnt/smbshare -o username=smbuser
```

Explanation:

- `-t cifs`: Uses the CIFS filesystem client.
- `//10.0.1.10/SharedFiles`: SMB server address and share name.
- `/mnt/smbshare`: Local mount point.
- `username=smbuser`: Samba account used for authentication.

The command will prompt for the Samba password.

### Step 4: Verify the mount

```bash
findmnt /mnt/smbshare
```

### Step 5: List shared files

```bash
ls -la /mnt/smbshare
```

### Step 6: Create a test file

```bash
touch /mnt/smbshare/client-test.txt
```

This succeeds only if the Samba account, Samba share configuration, and Linux filesystem permissions allow writing.

---

## 20. Secure SMB Credentials

Avoid placing passwords directly in shell commands or exposing them in scripts.

For persistent SMB mounts, a credentials file can be used.

### Step 1: Create a credentials file

```bash
sudo nano /etc/samba/credentials
```

Add:

```text
username=smbuser
password=YOUR_SAMBA_PASSWORD
```

Replace the example password with the actual Samba password.

### Step 2: Restrict access

```bash
sudo chmod 600 /etc/samba/credentials
```

### Step 3: Verify permissions

```bash
sudo ls -l /etc/samba/credentials
```

Only privileged users should be able to read this file.

Never upload this credentials file to GitHub or another public location.

---

## 21. Configure Persistent SMB Mounting

To mount the SMB share automatically after reboot, use `/etc/fstab`.

Example:

```text
//10.0.1.10/SharedFiles /mnt/smbshare cifs credentials=/etc/samba/credentials,_netdev,nofail 0 0
```

Explanation:

| Field | Purpose |
|---|---|
| `//10.0.1.10/SharedFiles` | Remote SMB share |
| `/mnt/smbshare` | Local mount point |
| `cifs` | Filesystem type |
| `credentials=...` | Credentials file |
| `_netdev` | Network-dependent mount |
| `nofail` | Allows boot to continue if this optional mount fails |
| `0 0` | Dump and filesystem check settings |

### Step 1: Create the mount point

```bash
sudo mkdir -p /mnt/smbshare
```

### Step 2: Back up fstab

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
```

### Step 3: Edit fstab

```bash
sudo nano /etc/fstab
```

Add the appropriate SMB entry.

### Step 4: Reload systemd

```bash
sudo systemctl daemon-reload
```

### Step 5: Verify the entry

```bash
sudo findmnt --verify --verbose
```

### Step 6: Test the mount

```bash
sudo mount -a
```

### Step 7: Verify

```bash
findmnt /mnt/smbshare
```

Important:

- Use the actual SMB server address and share name.
- Protect the credentials file.
- Ensure the network is available when mounting.
- Do not use `nofail` for critical application storage without appropriate application dependency handling.
- Test the configuration before rebooting.

---

## 22. What Is the Difference Between NFS and SMB?

Both NFS and SMB provide network file sharing, but they are commonly used in different environments.

| Feature | NFS | SMB |
|---|---|---|
| Full form | Network File System | Server Message Block |
| Common environment | Linux and Unix | Windows, Linux, and mixed environments |
| Linux server package | `nfs-kernel-server` | `samba` |
| Linux client package | `nfs-common` | `cifs-utils` |
| Common port | TCP 2049 | TCP 445 |
| Access controls | Export rules and Unix permissions | Share rules, authentication, and filesystem permissions |
| Authentication | Depends on NFS version and configuration | Commonly username/password-based or domain authentication |
| Common use | Linux shared storage | Cross-platform file sharing |

### Simple explanation

Use NFS when sharing files between Linux or Unix systems.

Use SMB when sharing files between Windows and Linux systems or when SMB compatibility is required.

The correct choice depends on the operating systems, security requirements, and application design.

---

## 23. NFS Troubleshooting

### Problem 1: Mount Failed

Example:

```text
mount.nfs: Connection timed out
```

Possible causes:

- NFS server unavailable.
- Incorrect server IP.
- Firewall blocking NFS.
- Network route problem.
- Export not available.

Check:

```bash
ping -c 4 NFS_SERVER_IP
```

ICMP may be blocked, so this test is not conclusive.

Check TCP port 2049:

```bash
nc -vz NFS_SERVER_IP 2049
```

Check exports:

```bash
showmount -e NFS_SERVER_IP
```

Remember that `showmount` may not work as expected with NFSv4-only configurations.

On the server, check:

```bash
sudo exportfs -v
sudo systemctl status nfs-kernel-server
```

### Problem 2: Permission Denied

Possible causes:

- Client IP is not allowed in `/etc/exports`.
- Client is trying to write to a read-only export.
- Filesystem permissions deny access.
- User or group IDs do not match.
- Root squashing affects remote root access.

Check the server export configuration:

```bash
sudo cat /etc/exports
```

Check directory ownership:

```bash
ls -ld /data/shared
```

Check numeric ownership:

```bash
ls -ln /data/shared
```

Check the export settings:

```bash
sudo exportfs -v
```

Do not use `no_root_squash` or `chmod 777` as a general permission fix.

### Problem 3: NFS Service Is Not Running

Check:

```bash
sudo systemctl status nfs-kernel-server
```

Check logs:

```bash
sudo journalctl -u nfs-kernel-server -b
```

Investigate the actual service error before restarting it.

---

## 24. SMB Troubleshooting

### Problem 1: SMB Share Is Not Accessible

Possible causes:

- Samba service is stopped.
- TCP port 445 is blocked.
- Incorrect share name.
- Incorrect server IP.
- Samba configuration error.

Check service status:

```bash
sudo systemctl status smbd
```

Check configuration:

```bash
sudo testparm
```

Check listening port:

```bash
sudo ss -tlnp | grep ':445'
```

Test TCP connectivity from the client:

```bash
nc -vz SMB_SERVER_IP 445
```

### Problem 2: Authentication Failed

Possible causes:

- Incorrect Samba username.
- Incorrect Samba password.
- Samba account disabled.
- Authentication configuration issue.

Check the Samba account:

```bash
sudo pdbedit -L
```

Enable the account when appropriate:

```bash
sudo smbpasswd -e smbuser
```

### Problem 3: Permission Denied

Possible causes:

- Samba user lacks share permission.
- Linux directory permissions deny access.
- Directory ownership is incorrect.
- Share configuration is read-only.

Check:

```bash
ls -ld /data/smbshare
```

Validate Samba configuration:

```bash
sudo testparm
```

Check Samba logs:

```bash
sudo journalctl -u smbd -b
```

Important:

SMB access requires both share-level permission and appropriate underlying filesystem permission.

---

## 25. Practical DevOps Scenario

### Scenario: Two Ubuntu EC2 Instances Need Shared Storage

You have two Ubuntu EC2 instances.

Requirements:

- EC2 Instance 1 acts as the file server.
- EC2 Instance 2 acts as the client.
- Both systems need access to shared files.

You decide to use NFS.

### Architecture

```text
VPC: 10.0.0.0/16
       |
       +-----------------------+
       |                       |
       v                       v
NFS Server EC2             Client EC2
10.0.1.10                  10.0.2.20
       |                       |
       v                       |
/data/shared                 |
       |                       |
       +------ NFS ------------+
                               |
                               v
                         /mnt/shared
```

### On the NFS Server

**Step 1: Install NFS server**

```bash
sudo apt update
sudo apt install nfs-kernel-server
```

**Step 2: Create shared directory**

```bash
sudo mkdir -p /data/shared
```

**Step 3: Configure ownership and permissions**

```bash
sudo groupadd sharedgroup
sudo chown root:sharedgroup /data/shared
sudo chmod 2770 /data/shared
```

Configure consistent numeric group IDs on both systems before relying on this shared group.

**Step 4: Configure exports**

```bash
sudo nano /etc/exports
```

Add:

```text
/data/shared 10.0.2.0/24(rw,sync,root_squash,no_subtree_check)
```

**Step 5: Apply exports**

```bash
sudo exportfs -ra
```

**Step 6: Verify exports**

```bash
sudo exportfs -v
```

**Step 7: Allow NFS traffic**

```bash
sudo ufw allow from 10.0.2.0/24 to any port 2049 proto tcp
```

If using AWS, also configure the NFS server's security group to allow TCP 2049 from the client EC2 security group or trusted client subnet.

### On the NFS Client

**Step 1: Install NFS utilities**

```bash
sudo apt update
sudo apt install nfs-common
```

**Step 2: Create mount point**

```bash
sudo mkdir -p /mnt/shared
```

**Step 3: Mount the NFS share**

```bash
sudo mount -t nfs 10.0.1.10:/data/shared /mnt/shared
```

**Step 4: Verify the mount**

```bash
findmnt /mnt/shared
```

**Step 5: Test shared file access**

```bash
ls -la /mnt/shared
```

If permissions allow:

```bash
touch /mnt/shared/client-test.txt
```

### Verify on the NFS Server

```bash
ls -l /data/shared
```

The test file should be visible if the client write operation succeeded.

### Step 6: Configure persistent mounting

After testing the manual mount, configure the client `/etc/fstab` using the appropriate server export and mount point.

### Step 7: Verify connectivity and permissions

Check:
- NFS service status.
- Export configuration.
- Client mount status.
- Filesystem permissions.
- Security group rules.
- Network ACL rules.
- VPC routing.

Important:

This example is for a private, trusted network. Do not expose NFS to the public internet.

For production shared storage, consider whether Amazon EFS is more suitable than managing an NFS server yourself.

---

## 26. NFS and SMB Security Best Practices

### NFS Best Practices

1. Restrict exports to trusted client networks.
2. Prefer read-only access when writing is unnecessary.
3. Use `root_squash` unless there is a justified reason otherwise.
4. Keep user and group IDs consistent.
5. Restrict NFS access through firewalls and security groups.
6. Avoid exposing NFS directly to the internet.
7. Monitor NFS server logs.
8. Back up important shared data.

### SMB Best Practices

1. Use authenticated accounts.
2. Avoid anonymous guest access for sensitive data.
3. Restrict share access to authorized users.
4. Protect Samba credentials.
5. Keep Samba software updated.
6. Use suitable SMB protocol and encryption settings.
7. Restrict TCP port 445 to trusted networks.
8. Monitor authentication and access logs.

Important:

Network file sharing gives multiple systems access to common data. A permission mistake can affect every connected client.

Use least-privilege access and test permissions carefully.

---

## 27. Important Commands Summary

### NFS Commands

| Command | Purpose |
|---|---|
| `sudo apt install nfs-kernel-server` | Install NFS server |
| `sudo apt install nfs-common` | Install NFS client tools |
| `cat /etc/exports` | Display NFS export configuration |
| `sudo exportfs -ra` | Reload exports |
| `sudo exportfs -v` | Display exported directories |
| `showmount -e SERVER_IP` | Display available exports |
| `sudo mount -t nfs SERVER:/PATH /MOUNT` | Mount NFS share |
| `findmnt` | Display mount information |
| `sudo systemctl status nfs-kernel-server` | Check NFS service |

### Samba and SMB Commands

| Command | Purpose |
|---|---|
| `sudo apt install samba` | Install Samba |
| `sudo apt install cifs-utils` | Install SMB client utilities |
| `sudo systemctl status smbd` | Check Samba service |
| `sudo testparm` | Validate Samba configuration |
| `sudo smbpasswd -a USER` | Add Samba password |
| `sudo smbpasswd -e USER` | Enable Samba account |
| `sudo pdbedit -L` | List Samba accounts |
| `sudo ss -tlnp \| grep ':445'` | Check SMB listener |
| `sudo mount -t cifs ...` | Mount an SMB share |
| `smbclient -L SERVER_IP -U USER` | List SMB shares |

---

## 28. Practical Exercises

### Exercise 1: Understand NFS

Answer:

1. What is NFS?
2. What is an NFS server?
3. What is an NFS client?
4. Which file defines NFS exports?
5. What is the common NFSv4 port?

### Exercise 2: Understand NFS Exports

Study:

```text
/data/shared 10.0.2.0/24(rw,sync,root_squash,no_subtree_check)
```

Answer:

1. Which directory is shared?
2. Which subnet is allowed?
3. What does `rw` mean?
4. What does `sync` mean?
5. Why is `root_squash` important?

### Exercise 3: Understand Samba

Answer:

1. What is Samba?
2. What is the purpose of `smbd`?
3. Where is the Samba configuration stored?
4. What is the purpose of `smbpasswd`?
5. Which TCP port does modern SMB commonly use?

### Exercise 4: Understand NFS vs SMB

Compare:

- NFS.
- SMB.
- Samba.
- CIFS.

Explain which components are required for a Linux NFS server and a Linux SMB client.

### Exercise 5: Explore Existing Services

On Ubuntu, inspect:

```bash
systemctl status nfs-kernel-server
systemctl status smbd
```

One or both services may not be installed.

Understand:
- What each service does.
- Which package provides it.
- Why a service might be inactive.

### Exercise 6: Understand Persistent Network Mounts

Study:

```text
10.0.1.10:/data/shared /mnt/shared nfs defaults,_netdev,nofail 0 0
```

Answer:

1. What is the NFS server address?
2. What is the exported directory?
3. What is the local mount point?
4. Why is `_netdev` used?
5. What does `nofail` do?

### Exercise 7: AWS Shared Storage

Consider two EC2 instances in the same VPC.

Answer:

1. Which security group rules are required for an NFS client?
2. Why should port 2049 be restricted?
3. What is the difference between a self-managed NFS server and Amazon EFS?
4. Why should filesystem permissions be checked separately from network permissions?

Do not install or configure network file-sharing services on production instances just to complete these exercises.

---

## 29. Interview Questions and Answers

### Q1. What is NFS?

NFS stands for Network File System. It allows systems to access directories shared over a network.

### Q2. What is SMB?

SMB stands for Server Message Block. It is a network file-sharing protocol commonly used by Windows and Linux systems.

### Q3. What is Samba?

Samba is software that implements SMB file-sharing capabilities on Linux and Unix systems.

### Q4. What is the difference between NFS and SMB?

NFS is commonly used for Linux and Unix file sharing.

SMB is commonly used in Windows and mixed operating system environments.

### Q5. Where is NFS export configuration stored?

```text
/etc/exports
```

### Q6. Where is Samba configuration stored?

```text
/etc/samba/smb.conf
```

### Q7. What is the common NFSv4 port?

TCP port 2049.

### Q8. What is the common SMB port?

TCP port 445.

### Q9. How do you display NFS exports?

```bash
sudo exportfs -v
```

You can also use:

```bash
showmount -e SERVER_IP
```

The latter is especially useful for NFSv3-style export discovery.

### Q10. How do you mount an NFS share?

```bash
sudo mount -t nfs SERVER_IP:/shared/path /mnt/shared
```

### Q11. How do you mount an SMB share?

```bash
sudo mount -t cifs //SERVER_IP/SHARE /mnt/share -o username=USER
```

### Q12. What is root squashing in NFS?

Root squashing maps remote root access to an anonymous identity, reducing the ability of a remote root user to act as root on the NFS server.

### Q13. What does exportfs -ra do?

It reloads the configured NFS exports.

### Q14. What is the purpose of smbpasswd?

It manages Samba user passwords.

### Q15. Why should NFS and SMB ports not be exposed to the public internet?

Network file-sharing services provide access to stored files. Exposing them publicly increases the risk of unauthorized access and attacks.

### Q16. Why might an NFS client receive Permission Denied?

Possible causes include export restrictions, Unix ownership and permissions, user ID mismatches, or read-only export settings.

### Q17. What is the purpose of cifs-utils?

It provides Linux utilities needed to mount and interact with SMB/CIFS shares.

### Q18. What is the difference between NFS and Amazon EFS?

NFS is a file-sharing protocol that can be provided by a self-managed server.

Amazon EFS is a managed AWS file-storage service that provides shared file access using NFS.

### Q19. What is the purpose of persistent NFS mounting?

It allows an NFS share to mount automatically based on system configuration, commonly using `/etc/fstab`.

### Q20. What should you check when a shared directory is not writable?

Check:
- Server export settings.
- Client authorization.
- Linux file ownership.
- Numeric user and group IDs.
- Filesystem permissions.
- Read-only mount settings.

---

## 30. Key Takeaways

- Network file sharing allows systems to access shared directories.
- NFS is commonly used in Linux and Unix environments.
- SMB is commonly used for cross-platform file sharing.
- Samba provides SMB server functionality on Linux.
- NFS server exports are configured in `/etc/exports`.
- Samba shares are configured in `/etc/samba/smb.conf`.
- NFSv4 commonly uses TCP port 2049.
- SMB commonly uses TCP port 445.
- `nfs-kernel-server` provides NFS server functionality on Ubuntu.
- `nfs-common` provides NFS client utilities.
- `samba` provides SMB server functionality.
- `cifs-utils` provides Linux SMB client utilities.
- `exportfs -ra` reloads NFS exports.
- `testparm` validates Samba configuration.
- Linux filesystem permissions still apply to network shares.
- User and group ID consistency is important for NFS access.
- Protect SMB credentials.
- Restrict shared storage access to trusted networks.
- Use persistent mounts carefully and test them before rebooting.
- Amazon EFS is an AWS-managed alternative for shared NFS storage.

**Next Topic:** Linux Network Monitoring and Performance Troubleshooting.
