
# Linux Security in Containerized Environments

## 1. Introduction

Containers help package and deploy applications, but running an application inside a container does not automatically make it secure.

A container shares the host Linux kernel. A security weakness or incorrect configuration can expose the host or other workloads to risk.

DevOps engineers must understand how to secure:

- Container images.
- Container processes.
- Linux permissions.
- Network communication.
- Filesystem access.
- Runtime privileges.
- Secrets and credentials.
- Docker daemon access.
- Container registries.
- Production deployments.

This document explains Linux security controls used in containerized environments, with practical Docker examples.

---

## 2. Why Container Security Matters

Consider a Linux server running multiple containers:

```text
Linux Host
 |
 +-- Frontend Container
 |
 +-- Backend Container
 |
 +-- Database Container
 |
 +-- Monitoring Container
 |
 +-- Docker Engine
```

If one container is compromised, an attacker may try to:

- Access sensitive data.
- Read application credentials.
- Reach other containers.
- Access host files.
- Gain additional privileges.
- Abuse the Docker daemon.
- Exploit a vulnerable application or kernel.

The actual impact depends on the container configuration, privileges, network design, kernel security, and available vulnerabilities.

### Main Security Goal

Limit what each container can access and what it can do.

Use the principle of least privilege:

> Give an application only the permissions and resources it needs to perform its job.

---

## 3. Common Container Security Risks

| Risk | Explanation |
|---|---|
| Running as root | A process has more privileges than it may need |
| Privileged container | Container receives extensive access to host resources |
| Docker socket exposure | Container can potentially control the Docker daemon |
| Vulnerable image | Image contains outdated or vulnerable software |
| Exposed secrets | Passwords or tokens are accessible to unauthorized users |
| Excessive capabilities | Container has unnecessary Linux privileges |
| Weak network isolation | Containers can communicate with systems they do not need |
| Writable filesystem | Compromised application can modify more files |
| Host filesystem mounts | Container receives access to host directories |
| Missing resource limits | A workload can consume excessive resources |
| Untrusted image source | Image may contain malicious or unexpected content |
| Weak access control | Unauthorized users can manage containers or access data |

Container security requires multiple controls working together.

---

## 4. Root User Inside a Container

Linux uses user IDs (UIDs) and group IDs (GIDs) to manage permissions.

The root user normally has UID 0.

### Check Current User

On the Linux host:

```bash
whoami
```

```bash
id
```

Inside a container:

```bash
docker exec <container-name> id
```

Replace `<container-name>` with the actual container name.

### Why Running as Root Can Be Risky

When an application runs as root inside a container, it has more privileges within that container's environment.

Depending on the configuration, capabilities, user namespace mappings, and access to host resources, those privileges may increase the impact of a compromise.

### Recommended Practice

Run application processes as a non-root user whenever possible.

### Example Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN useradd --create-home appuser

COPY --chown=appuser:appuser . .

USER appuser

CMD ["python", "app.py"]
```

Explanation:

- `useradd`: Creates a Linux user.
- `--create-home`: Creates a home directory.
- `COPY --chown`: Assigns ownership to the application user.
- `USER appuser`: Runs subsequent container instructions and the default application process as this user.

The application must have permission to read its files and write only to the directories it needs.

### Verify the Container User

After building and running the image:

```bash
docker exec <container-name> id
```

The process should run with the configured non-root UID and GID.

**Important:** A non-root container user improves security, but it does not replace other security controls.

---

## 5. Docker Privileged Containers

Docker supports a `--privileged` option.

Example:

```bash
docker run --privileged IMAGE
```

A privileged container receives significantly broader access to host resources and capabilities than a normal container.

The exact privileges depend on Docker, the kernel, and runtime configuration.

### Why Is This Risky?

A privileged container can weaken important isolation boundaries.

Depending on the environment, it may be able to:

- Access additional host devices.
- Perform privileged kernel operations.
- Modify networking configuration.
- Access resources that normal containers cannot access.

### Check Whether a Container Is Privileged

```bash
docker inspect -f '{{.HostConfig.Privileged}}' <container-name>
```

A result of:

```text
true
```

means the container was configured as privileged.

### Recommended Practice

Avoid privileged containers unless a specific workload requires them.

Instead, identify the exact permission needed and grant only that permission.

For example, a workload may require one specific Linux capability rather than full privileged access.

---

## 6. Linux Capabilities

Linux capabilities divide traditional root privileges into smaller permissions.

Instead of granting every administrative privilege, a container can receive only the capabilities it needs.

Examples include:

| Capability | Purpose |
|---|---|
| `CAP_NET_BIND_SERVICE` | Allows binding to network ports below 1024 |
| `CAP_NET_ADMIN` | Allows certain network administration operations |
| `CAP_SYS_ADMIN` | Grants a broad set of system administration privileges |
| `CAP_CHOWN` | Allows changing file ownership |
| `CAP_DAC_OVERRIDE` | Bypasses some discretionary file permission checks |
| `CAP_SETUID` | Allows changing process user IDs under permitted conditions |

### Why Are Capabilities Important?

A container running as root does not necessarily need every Linux capability.

Reducing capabilities can limit what a compromised process can do.

### Drop All Capabilities

Example:

```bash
docker run -d \
  --name secure-web \
  --cap-drop ALL \
  nginx:stable
```

This removes the container's default capability set.

Whether the application works depends on its requirements.

### Add a Required Capability

For example:

```bash
docker run -d \
  --name secure-web \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  nginx:stable
```

This adds the capability to bind to privileged network ports.

**Important:** This command is an example of capability configuration, not a universal production-ready Nginx configuration. Test the actual image and application before applying capability restrictions.

### Inspect Container Capabilities

```bash
docker inspect <container-name>
```

Look at:

- `CapAdd`
- `CapDrop`
- `HostConfig`

### Best Practice

- Drop unnecessary capabilities.
- Add only required capabilities.
- Avoid `CAP_SYS_ADMIN` unless absolutely necessary.
- Do not use privileged mode as a shortcut for permission problems.

---

## 7. Seccomp

Seccomp stands for Secure Computing Mode.

It is a Linux kernel security feature that restricts which system calls a process can make.

System calls allow applications to request services from the Linux kernel.

Examples include:

- Opening files.
- Creating processes.
- Managing memory.
- Communicating over networks.

### How Seccomp Helps

A containerized application normally does not need every system call available from the kernel.

A seccomp profile can block system calls that the application does not require.

This reduces the system-call attack surface.

### Docker Seccomp

Docker commonly applies a default seccomp profile on supported Linux installations unless configured otherwise.

The exact profile and behavior depend on the Docker version and configuration.

### Check Security Options

```bash
docker info
```

Look for the `Security Options` section.

### Inspect Container Security Configuration

```bash
docker inspect <container-name>
```

Look for:

```text
SecurityOpt
```

### Use the Default Profile

For a normal Docker container, do not disable seccomp unless there is a specific, investigated requirement.

Avoid:

```bash
--security-opt seccomp=unconfined
```

This disables seccomp filtering for the container and reduces protection.

### Best Practice

- Keep the default seccomp profile unless requirements justify a change.
- Use a custom profile only when necessary.
- Test the application with the profile.
- Avoid disabling system-call restrictions to fix an unexplained application error.

---

## 8. AppArmor

AppArmor is a Linux security module that applies mandatory access control policies.

It can restrict what a process can access.

For example, an AppArmor profile may limit:

- Filesystem paths.
- File access.
- Network operations.
- Certain process operations.
- Other system resources.

### Check Whether AppArmor Is Active

```bash
sudo aa-status
```

This command is available when AppArmor tools are installed.

### Check AppArmor Service

On Ubuntu systems using AppArmor:

```bash
sudo systemctl status apparmor
```

### Check Docker Security Options

```bash
docker info
```

Look under:

```text
Security Options
```

### AppArmor and Containers

Docker may use an AppArmor profile for containers on supported Linux systems.

A profile can restrict actions that the container process is allowed to perform.

### Important

Do not disable AppArmor just because an application cannot access a file.

First investigate:

- File ownership.
- File permissions.
- Mount configuration.
- AppArmor policy.
- Application requirements.

Changing security policies without understanding the denial can weaken the host.

---

## 9. SELinux

SELinux stands for Security-Enhanced Linux.

It is a Linux security module that provides mandatory access control.

SELinux can enforce rules based on security labels and policies.

### Check SELinux Status

```bash
getenforce
```

Possible output:

```text
Enforcing
```

Other possible output:

```text
Permissive
```

or:

```text
Disabled
```

### Check SELinux Information

```bash
sestatus
```

These commands are commonly available on distributions such as Red Hat Enterprise Linux and compatible systems.

### SELinux and Container Security

SELinux can assign security labels to container processes and files.

This helps control access between containers and host resources.

### Bind Mount Labels

On SELinux-enabled Docker systems, bind mounts may require appropriate labeling options.

For example:

```bash
docker run -d \
  --name web \
  -v /opt/web-data:/usr/share/nginx/html:Z \
  nginx:stable
```

The `:Z` option requests a private SELinux label for the mounted content.

The `:z` option is used for content shared by multiple containers.

Use these options only when appropriate for the host's SELinux configuration.

### Important

Do not disable SELinux to solve an application permission issue without first investigating the denial.

AppArmor and SELinux are different Linux security mechanisms. A system may use one or another depending on its distribution and configuration.

---

## 10. Read-Only Container Filesystems

A read-only root filesystem prevents a container process from modifying files in its root filesystem.

This can reduce the impact of a compromised application.

### Why Use Read-Only Filesystems?

A read-only filesystem can help prevent:

- Unexpected binary modification.
- Unauthorized configuration changes.
- Writing malicious files into the image filesystem.
- Some types of persistence inside a container.

Applications that need writable directories must receive them explicitly.

### Run a Container with a Read-Only Root Filesystem

Example:

```bash
docker run -d \
  --name readonly-web \
  --read-only \
  nginx:stable
```

Some applications will fail if they need writable directories.

### Provide Temporary Writable Storage

A container may need temporary files.

Example:

```bash
docker run -d \
  --name readonly-web \
  --read-only \
  --tmpfs /tmp \
  nginx:stable
```

This provides temporary writable storage at `/tmp`.

The application may need additional writable locations, depending on its design.

### Inspect Read-Only Configuration

```bash
docker inspect -f '{{.HostConfig.ReadonlyRootfs}}' <container-name>
```

A result of `true` means the container root filesystem was configured as read-only.

### Best Practice

Use read-only root filesystems where the application supports them.

Provide writable mounts only for the directories that genuinely require writes.

---

## 11. Host Filesystem Mount Security

Containers can access host files through bind mounts and other mount mechanisms.

Example:

```bash
docker run -d \
  --name web \
  -v /opt/app-data:/app/data \
  nginx:stable
```

The host directory `/opt/app-data` is mounted inside the container.

### Why Can Host Mounts Be Risky?

A container that receives access to sensitive host paths may be able to read or modify host data.

Sensitive paths include:

- System configuration directories.
- SSH directories.
- User home directories.
- Docker-related directories.
- Application secret directories.

The actual impact depends on the mount's read/write mode, permissions, security policies, and container privileges.

### Read-Only Bind Mount

When a container only needs to read host content, use a read-only mount.

```bash
docker run -d \
  --name web \
  --mount type=bind,source=/opt/web-content,target=/usr/share/nginx/html,readonly \
  nginx:stable
```

### Inspect Container Mounts

```bash
docker inspect <container-name>
```

Look at the `Mounts` section.

### Recommended Practices

- Mount only required host paths.
- Prefer read-only mounts where possible.
- Avoid mounting sensitive host directories.
- Check file ownership and permissions.
- Understand SELinux labeling when applicable.
- Avoid exposing the Docker socket to application containers.

---

## 12. Docker Socket Security

The Docker daemon commonly exposes an API through:

```text
/var/run/docker.sock
```

The Docker CLI communicates with the daemon through this socket on many Linux installations.

### Why Is the Docker Socket Sensitive?

Access to a rootful Docker daemon can allow a user or process to create containers with extensive host access.

For example, a user with Docker control may be able to create a privileged container or mount host directories.

This can provide effective root-equivalent control over the host.

### Check Docker Socket Permissions

```bash
ls -l /var/run/docker.sock
```

### Example Output

```text
srw-rw---- 1 root docker ... /var/run/docker.sock
```

The exact owner, group, and permissions depend on the installation.

### Check Docker Group Membership

```bash
getent group docker
```

Check the current user's groups:

```bash
id
```

### Important Security Warning

On a standard rootful Docker installation, membership in the `docker` group normally grants root-equivalent control over the host.

Do not add users to this group without understanding the security implications.

### Avoid Mounting the Docker Socket into Application Containers

Risky example:

```bash
-v /var/run/docker.sock:/var/run/docker.sock
```

A container with access to the Docker socket may be able to control the Docker daemon.

Making the socket mount read-only does not turn Docker API access into a safe read-only API. API requests can still cause state-changing operations.

### Best Practice

- Restrict Docker socket access.
- Limit membership in the Docker group.
- Avoid exposing the Docker API over an unprotected network.
- Do not mount the socket into ordinary application containers.
- Consider rootless container deployments where appropriate.

---

## 13. Rootless Docker

Rootless Docker allows Docker Engine and containers to run without requiring the daemon to run as root.

### Benefits

- Reduces reliance on a root-owned daemon.
- Can reduce the impact of daemon compromise.
- Uses user namespace mechanisms.
- Helps separate container management from host root privileges.

### Check Docker Information

```bash
docker info
```

Look for rootless-related details and security options.

### Important

Rootless Docker has configuration requirements and some feature limitations.

It may also use different networking and storage mechanisms from a conventional rootful Docker installation.

Rootless mode is not a replacement for all container security controls.

Continue to use:

- Least privilege.
- Trusted images.
- Appropriate network isolation.
- Resource limits.
- Secret management.
- Security updates.

---

## 14. Linux User Namespaces

User namespaces provide mappings between user and group IDs inside and outside a namespace.

This allows a process to appear as root inside a namespace while mapping to an unprivileged user ID on the host.

### Inspect Current User Namespace

```bash
readlink /proc/self/ns/user
```

### Check UID Mapping

```bash
cat /proc/self/uid_map
```

### Check GID Mapping

```bash
cat /proc/self/gid_map
```

### Why Are User Namespaces Useful?

They can help reduce the privileges available to container processes on the host.

However, the protection depends on:

- User ID mappings.
- Runtime configuration.
- Kernel behavior.
- Available capabilities.
- Host resource access.

User namespaces should be considered as one part of a broader security design.

---

## 15. Container Network Security

Container networks should allow only the communication that an application needs.

### Example Application Architecture

```text
                  External Users
                        |
                   Public Access
                        |
                  Frontend Network
                        |
                   Frontend
                        |
                  Backend Network
                        |
                    Backend
                        |
                  Database Network
                        |
                    Database
```

A database normally should not need to be exposed directly to the public internet.

### Network Segmentation

Separate networks can help isolate application components.

Example:

```bash
docker network create frontend-network
docker network create backend-network
```

Attach the frontend and application containers to the frontend network.

Attach the application and database containers to the backend network.

This allows the application to communicate with both networks while the database is not directly attached to the frontend network.

### Publish Only Required Ports

Example:

```bash
docker run -d \
  --name internal-web \
  -p 127.0.0.1:8080:80 \
  nginx:stable
```

This example binds the published port to host loopback.

### Check Published Ports

```bash
docker ps
```

```bash
docker port <container-name>
```

### Best Practices

- Do not publish database ports unless necessary.
- Use user-defined networks.
- Separate frontend, backend, and database traffic where appropriate.
- Restrict access using host and cloud firewalls.
- Use TLS where communication requires confidentiality and integrity.
- Avoid putting credentials or secrets into network URLs or logs.

---

## 16. Container Secrets Management

Applications often need sensitive information such as:

- Database passwords.
- API tokens.
- Cloud access credentials.
- Private keys.
- Certificates.

These values must be protected.

### Unsafe Practice: Hardcoding Secrets in Dockerfiles

Avoid:

```dockerfile
ENV DB_PASSWORD=my-password
```

This can expose the password through image configuration and related inspection or build metadata.

### Risk: Passing Secrets as Environment Variables

Example:

```bash
docker run -e DB_PASSWORD=my-password IMAGE
```

Environment variables may be visible through container inspection or to processes with sufficient access.

They are convenient for ordinary configuration, but should not automatically be treated as a secure secrets-management solution.

### Better Approaches

Depending on the environment, use:

- AWS Secrets Manager.
- AWS Systems Manager Parameter Store with appropriate protections.
- Kubernetes Secrets with suitable encryption and access controls.
- Docker Swarm secrets.
- A dedicated secrets-management system.
- Protected secret files mounted at runtime.

### Docker Swarm Secrets

Docker Swarm provides a secrets feature for services.

Example command:

```bash
docker secret ls
```

This command is relevant to a Swarm environment.

Docker Swarm secrets are not a general standalone Docker container feature.

### Secret Management Best Practices

- Never commit secrets to Git.
- Never include passwords in Dockerfiles.
- Avoid printing secrets in logs.
- Restrict who can retrieve secrets.
- Rotate credentials when required.
- Use separate credentials for different environments.
- Audit secret access.
- Remove unused credentials.

---

## 17. Container Image Security

A container image may contain:

- Operating system packages.
- Application runtimes.
- Libraries.
- Application code.
- Configuration.
- Startup commands.

If any component contains a known vulnerability, the image may introduce risk.

### Example

An application image may use an old operating system package with a known security vulnerability.

Even if the application code is correct, the vulnerable dependency can expose the workload.

### Image Security Best Practices

1. Use trusted base images.
2. Keep packages and dependencies updated.
3. Prefer minimal base images when appropriate.
4. Pin important dependencies.
5. Scan images for vulnerabilities.
6. Do not include credentials in images.
7. Run as a non-root user.
8. Remove unnecessary packages.
9. Use multi-stage builds.
10. Verify image provenance and source.

### Check Local Images

```bash
docker images
```

### Inspect an Image

```bash
docker image inspect nginx:stable
```

### Image Scanning

Docker Scout and other vulnerability scanners can identify known vulnerabilities in images.

The exact command and availability depend on the installed tooling and account configuration.

A scan can report known vulnerabilities, but it does not prove that an image is completely secure.

### Important: Image Digests

Tags can change over time.

For more reproducible deployments, images can be referenced by digest.

Example format:

```text
nginx@sha256:<image-digest>
```

Pinning a digest helps identify exact image content.

However, a pinned image still needs a process for reviewing and updating vulnerable versions.

---

## 18. Container Supply Chain Security

Container supply chain security covers the process of creating, distributing, and deploying images.

Example workflow:

```text
Developer
   |
Source Code
   |
Code Review
   |
CI Pipeline
   |
Build Image
   |
Run Tests
   |
Scan Image
   |
Verify Provenance
   |
Push to Registry
   |
Deploy Image
```

### Important Security Controls

**Source code review**

Review code changes before deployment.

**Dependency checking**

Identify vulnerable application libraries and operating system packages.

**Image scanning**

Scan the built image for known vulnerabilities.

**Image signing**

Use signing and verification mechanisms where supported.

**Provenance**

Maintain information about where and how an image was built.

**Registry access control**

Restrict who can push and pull images.

**Deployment verification**

Deploy approved image references rather than arbitrary images.

### Why Does This Matter?

A container image is part of the application supply chain.

Security must be considered before deployment, not only after a container starts running.

---

## 19. Container Logging and Security Monitoring

Logs help identify unusual activity and investigate security incidents.

Important information may include:

- Unexpected application errors.
- Failed authentication attempts.
- Permission denials.
- Unexpected process behavior.
- Network connection failures.
- Container restarts.
- Resource exhaustion.

### View Container Logs

```bash
docker logs <container-name>
```

Follow logs:

```bash
docker logs -f <container-name>
```

Display recent lines:

```bash
docker logs --tail 100 <container-name>
```

### View Docker Service Logs on systemd Hosts

On many Ubuntu installations:

```bash
sudo journalctl -u docker
```

Follow the service logs:

```bash
sudo journalctl -u docker -f
```

### Check Container Status

```bash
docker ps -a
```

### Monitor Resource Usage

```bash
docker stats
```

### Security Monitoring Recommendations

- Centralize logs where appropriate.
- Restrict log access.
- Protect logs from unauthorized modification.
- Monitor unexpected container creation.
- Monitor privileged container use.
- Track image changes.
- Monitor repeated failures and suspicious activity.
- Avoid logging passwords, tokens, and private keys.

---

## 20. Container Security on AWS EC2

Docker containers running on AWS EC2 depend on multiple security layers.

Example:

```text
                     Internet
                        |
                 AWS Security Group
                        |
                    EC2 Instance
                        |
                 Linux Host Security
                        |
                    Docker Engine
                        |
                  Container Security
                        |
                    Application
```

### AWS Security Group

Controls allowed inbound and outbound traffic for the associated network interface.

### Linux Firewall

UFW, nftables, or iptables may provide additional host-level network filtering.

### Linux User Permissions

Control who can access files, services, and Docker management interfaces.

### Docker Security

Use:

- Non-root containers.
- Appropriate capabilities.
- Seccomp.
- AppArmor or SELinux where available.
- Read-only filesystems where possible.
- Resource limits.
- Network isolation.

### AWS Credentials

Do not store long-lived AWS access keys inside container images.

When containers running on EC2 need AWS access, use an appropriate IAM role and a secure credential-delivery mechanism.

For EC2 workloads, the instance profile provides temporary credentials through the EC2 metadata service.

Applications should use the AWS SDK's supported credential provider mechanisms.

Restrict the IAM role to the permissions the workload actually needs.

### Important

A container on an EC2 host may be able to reach the instance metadata service depending on network configuration and security controls.

Do not assume container isolation alone prevents access to instance credentials.

Use appropriate metadata-service protections and workload access controls.

---

## 21. Kubernetes Container Security Connection

Kubernetes uses container runtimes to execute workloads.

The Linux security concepts in this document also apply to Kubernetes.

Important Kubernetes security settings include:

| Setting | Purpose |
|---|---|
| `runAsNonRoot` | Requires the container process to run as a non-root user |
| `runAsUser` | Sets the process UID |
| `allowPrivilegeEscalation` | Controls privilege escalation behavior |
| `readOnlyRootFilesystem` | Makes the container root filesystem read-only |
| `capabilities` | Adds or removes Linux capabilities |
| `seccompProfile` | Configures seccomp behavior |
| `privileged` | Controls privileged container mode |
| `resources.limits` | Sets resource limits |

### Example Kubernetes Security Context

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-demo
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile:
      type: RuntimeDefault

  containers:
    - name: app
      image: nginx:stable
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      resources:
        limits:
          memory: "256Mi"
          cpu: "500m"
```

This is an educational example, not a guarantee that the selected image will run successfully with these settings.

Test the application's user, writable paths, port requirements, and runtime behavior before using a restricted security context in production.

### Important

Kubernetes security configuration builds on Linux security features.

Understanding Linux capabilities, namespaces, cgroups, and filesystem permissions makes Kubernetes security easier to troubleshoot.

---

## 22. Practical Lab 1: Inspect Container Security Configuration

This lab uses inspection commands and does not modify running containers.

### Step 1: List Containers

```bash
docker ps -a
```

### Step 2: Inspect a Container

```bash
docker inspect <container-name>
```

### Step 3: Check Whether It Is Privileged

```bash
docker inspect -f '{{.HostConfig.Privileged}}' <container-name>
```

### Step 4: Check Whether Root Filesystem Is Read-Only

```bash
docker inspect -f '{{.HostConfig.ReadonlyRootfs}}' <container-name>
```

### Step 5: Check Added Capabilities

```bash
docker inspect -f '{{json .HostConfig.CapAdd}}' <container-name>
```

### Step 6: Check Dropped Capabilities

```bash
docker inspect -f '{{json .HostConfig.CapDrop}}' <container-name>
```

### Step 7: Check Security Options

```bash
docker inspect -f '{{json .HostConfig.SecurityOpt}}' <container-name>
```

### Step 8: Inspect Mounts

```bash
docker inspect -f '{{json .Mounts}}' <container-name>
```

### Step 9: Check Container User

```bash
docker exec <container-name> id
```

The container must be running and contain the required command.

### Step 10: Check Docker Information

```bash
docker info
```

Review the security-related information.

---

## 23. Practical Lab 2: Run a Non-Root Container

This lab creates a disposable container using a non-root user.

**Safety:** The container is named `linux-notes-nonroot`. It does not require restarting Docker or modifying existing application containers.

### Step 1: Run a Container as a Non-Root User

```bash
docker run -d \
  --name linux-notes-nonroot \
  --user 10001:10001 \
  nginx:stable
```

This example overrides the image's configured user.

Nginx may fail to start because the selected user may not have the required permissions or access to its configured ports and directories.

The purpose is to observe user configuration, not to provide a production-ready Nginx deployment.

### Step 2: Check Container Status

```bash
docker ps -a
```

### Step 3: If the Container Is Running, Check Its User

```bash
docker exec linux-notes-nonroot id
```

### Step 4: Inspect the Container

```bash
docker inspect linux-notes-nonroot
```

### Step 5: Check Logs

```bash
docker logs linux-notes-nonroot
```

### Step 6: Clean Up

```bash
docker stop linux-notes-nonroot
```

If it has already exited, Docker may report that it is not running.

Remove the test container:

```bash
docker rm linux-notes-nonroot
```

### Learning Point

Running a container as non-root is useful, but the application must be configured for that user.

Check:

- File ownership.
- Directory permissions.
- Writable paths.
- Listening port requirements.
- Application runtime configuration.

---

## 24. Practical Lab 3: Run a Read-Only Container

This lab demonstrates a read-only container root filesystem.

**Safety:** The container is named `linux-notes-readonly`. It is a disposable test container.

### Step 1: Run Nginx with a Read-Only Root Filesystem

```bash
docker run -d \
  --name linux-notes-readonly \
  --read-only \
  --tmpfs /var/cache/nginx \
  --tmpfs /var/run \
  -p 127.0.0.1:8089:80 \
  nginx:stable
```

This example provides temporary writable locations commonly needed by Nginx.

The exact writable paths required depend on the image version and configuration.

### Step 2: Check Container Status

```bash
docker ps -a
```

### Step 3: Inspect Read-Only Configuration

```bash
docker inspect -f '{{.HostConfig.ReadonlyRootfs}}' linux-notes-readonly
```

Expected result:

```text
true
```

### Step 4: Test the Application

```bash
curl -i http://127.0.0.1:8089
```

A successful HTTP response indicates that the test application is responding through the published host port.

### Step 5: Inspect Mounts

```bash
docker inspect -f '{{json .Mounts}}' linux-notes-readonly
```

### Step 6: Clean Up

```bash
docker stop linux-notes-readonly
docker rm linux-notes-readonly
```

### Learning Point

A read-only root filesystem can reduce the places where a compromised application can write data.

However, applications may need writable temporary directories, caches, sockets, or application data paths.

---

## 25. Practical Lab 4: Inspect Linux Security Controls

These commands inspect host security settings.

They do not intentionally change host security configuration.

### Step 1: Check Current User

```bash
id
```

### Step 2: Check Docker Group Membership

```bash
getent group docker
```

### Step 3: Check Docker Socket Permissions

```bash
ls -l /var/run/docker.sock
```

### Step 4: Check AppArmor Status

```bash
sudo aa-status
```

This command may not exist if AppArmor tools are not installed.

### Step 5: Check SELinux Status

```bash
getenforce
```

This command may not exist on Ubuntu systems where SELinux tools are not installed.

### Step 6: Check Kernel Information

```bash
uname -r
```

### Step 7: Check Docker Security Information

```bash
docker info
```

### Step 8: Review Results

Identify:

- Who can control Docker.
- Whether the host uses AppArmor or SELinux.
- Whether Docker reports security options.
- Which kernel version is running.
- Whether container workloads use the expected security settings.

Do not enable or disable host security controls solely to match a lab example.

---

## 26. Container Security Troubleshooting

### Scenario 1: Application Cannot Write to a Directory

Example error:

```text
Permission denied
```

Check the container user:

```bash
docker exec <container-name> id
```

Check directory permissions:

```bash
docker exec <container-name> ls -ld /app/data
```

Check mount configuration:

```bash
docker inspect <container-name>
```

Possible causes:

- Incorrect file ownership.
- Missing write permission.
- Read-only root filesystem.
- Read-only bind mount.
- SELinux denial.
- AppArmor policy restriction.

Do not solve every permission problem by running the container as root.

### Scenario 2: Container Fails After Dropping Capabilities

Check logs:

```bash
docker logs <container-name>
```

Inspect capabilities:

```bash
docker inspect <container-name>
```

Possible causes:

- Application requires a capability that was removed.
- Application needs a privileged operation.
- Application configuration is incorrect.
- File or socket permissions are insufficient.

Identify the required capability instead of adding every capability back.

### Scenario 3: Container Cannot Access a Host Directory

Check mounts:

```bash
docker inspect <container-name>
```

Check host permissions:

```bash
ls -ld /host/path
```

Check container path:

```bash
docker exec <container-name> ls -ld /container/path
```

Possible causes:

- Missing mount.
- Incorrect source or destination path.
- File ownership issue.
- SELinux labeling issue.
- AppArmor restriction.

### Scenario 4: Container Cannot Access the Docker Daemon

Check socket permissions:

```bash
ls -l /var/run/docker.sock
```

Check group membership:

```bash
id
```

Check daemon status on systemd-based installations:

```bash
sudo systemctl status docker
```

Possible causes:

- User lacks socket permissions.
- Docker daemon is unavailable.
- Incorrect socket path.
- Container cannot access the socket.

**Security warning:** Do not expose the Docker socket to an application container merely to avoid permission errors. Docker daemon access can provide extensive control over the host.

### Scenario 5: Container Fails Under a Read-Only Root Filesystem

Check logs:

```bash
docker logs <container-name>
```

Inspect read-only configuration:

```bash
docker inspect -f '{{.HostConfig.ReadonlyRootfs}}' <container-name>
```

Possible causes:

- Application needs a writable temporary directory.
- Application needs a writable cache directory.
- Application needs to create a PID file.
- Application attempts to modify its installation directory.

Identify the exact writable paths and provide appropriate temporary storage or volumes.

### Scenario 6: Container Has a Security Policy Denial

Check application logs:

```bash
docker logs <container-name>
```

On AppArmor systems, inspect relevant kernel messages:

```bash
sudo journalctl -k
```

On SELinux systems, inspect audit logs where available:

```bash
sudo ausearch -m AVC -ts recent
```

Possible causes:

- AppArmor policy denied access.
- SELinux policy denied access.
- Incorrect file labels.
- Unexpected filesystem access.
- Application requires an operation blocked by policy.

Do not disable security enforcement as the first troubleshooting step.

### Scenario 7: Vulnerability Scanner Reports an Image Issue

Check the image:

```bash
docker image inspect <image-name>
```

Identify:

- Affected package.
- Vulnerability identifier.
- Installed package version.
- Fixed package version, if available.
- Image base version.
- Whether the vulnerable component is actually included in the deployed image.

Possible actions:

- Update the base image.
- Update affected packages.
- Rebuild the image.
- Run tests.
- Scan the rebuilt image.
- Deploy through the normal release process.

A scanner finding should be investigated and prioritized. Not every finding has the same severity or exploitability.

---

## 27. Container Security Best Practices Checklist

### Image Security

- [ ] Use trusted base images.
- [ ] Keep operating system packages updated.
- [ ] Scan images for known vulnerabilities.
- [ ] Pin important image versions or digests.
- [ ] Avoid unnecessary packages.
- [ ] Do not store secrets in images.
- [ ] Review image source and provenance.

### Runtime Security

- [ ] Run as a non-root user where possible.
- [ ] Avoid privileged containers.
- [ ] Drop unnecessary Linux capabilities.
- [ ] Keep seccomp enabled.
- [ ] Use AppArmor or SELinux where supported.
- [ ] Prevent unnecessary privilege escalation.
- [ ] Use read-only root filesystems where practical.

### Filesystem Security

- [ ] Mount only required directories.
- [ ] Use read-only mounts where possible.
- [ ] Check file ownership and permissions.
- [ ] Protect host system directories.
- [ ] Avoid unnecessary Docker socket mounts.

### Network Security

- [ ] Use private networks for internal services.
- [ ] Avoid exposing database ports publicly.
- [ ] Publish only required ports.
- [ ] Review host firewall rules.
- [ ] Review AWS Security Group rules.
- [ ] Monitor unexpected connections.

### Secrets Security

- [ ] Never commit secrets to Git.
- [ ] Use a secrets-management solution.
- [ ] Restrict access to credentials.
- [ ] Rotate credentials when required.
- [ ] Avoid logging secrets.

### Monitoring and Operations

- [ ] Monitor container logs.
- [ ] Monitor resource usage.
- [ ] Review privileged container usage.
- [ ] Monitor unexpected restarts.
- [ ] Keep the host kernel updated.
- [ ] Keep Docker and container runtime packages updated.
- [ ] Review security configuration regularly.

---

## 28. Important Interview Questions

### Q1. What is container security?

Container security protects container images, runtime environments, application processes, data, and the underlying host.

### Q2. Why should containers run as non-root?

Running as non-root reduces the privileges available to an application and can limit the impact of a compromise.

### Q3. What is a privileged container?

A privileged container receives significantly broader access to host resources and capabilities than a normal container.

### Q4. What are Linux capabilities?

Capabilities divide traditional root privileges into smaller permissions that can be granted individually.

### Q5. What is seccomp?

Seccomp is a Linux kernel feature that restricts the system calls a process can make.

### Q6. What is AppArmor?

AppArmor is a Linux security module that uses profiles to restrict process access to system resources.

### Q7. What is SELinux?

SELinux is a Linux security module that enforces mandatory access control through security policies and labels.

### Q8. What is a read-only root filesystem?

It prevents normal writes to the container's root filesystem while allowing explicitly configured writable mounts or temporary filesystems.

### Q9. Why is Docker socket access dangerous?

Access to a rootful Docker daemon can allow a user or container to create workloads with extensive host access.

### Q10. What is rootless Docker?

Rootless Docker runs the daemon and containers without requiring the daemon to run as root.

### Q11. What is the difference between namespaces and capabilities?

Namespaces isolate views of system resources. Capabilities control which privileged operations a process is allowed to perform.

### Q12. What is the purpose of dropping Linux capabilities?

It reduces unnecessary privileges and limits what a process can do if compromised.

### Q13. Why should secrets not be stored in Dockerfiles?

Secrets stored in images or image build metadata can be exposed to people who have access to the image or its related artifacts.

### Q14. What is container image scanning?

Image scanning checks container images for known vulnerabilities and other security issues.

### Q15. What is container supply chain security?

It protects the process of building, verifying, distributing, and deploying container images.

### Q16. Why should host directories be mounted carefully?

A container may gain access to sensitive host data or files depending on the mount and permission configuration.

### Q17. What is the principle of least privilege?

Give each application, user, or process only the permissions required to perform its job.

### Q18. Is running a container as non-root enough to secure it?

No. Security also requires appropriate capabilities, seccomp, filesystem restrictions, network controls, trusted images, and other protections.

### Q19. Why should database containers not be exposed publicly?

Exposing a database increases its attack surface. Internal applications should normally access it over an appropriate private network.

### Q20. How do you investigate a container permission error?

Check the process user, file ownership, directory permissions, mounts, read-only settings, and applicable security policies.

---

## 29. Key Takeaways

- Containers are not automatically secure.
- Container security depends on both host and container configuration.
- Use the principle of least privilege.
- Run containers as non-root where possible.
- Avoid privileged containers unless required.
- Linux capabilities provide fine-grained privileges.
- Seccomp restricts system calls.
- AppArmor and SELinux enforce additional access controls.
- Read-only root filesystems reduce writable locations.
- Host filesystem mounts must be restricted.
- Access to a rootful Docker socket can provide effective root-equivalent control.
- Rootless Docker can reduce reliance on host root privileges.
- User namespaces help isolate user and group IDs.
- Use trusted and updated container images.
- Scan images for known vulnerabilities.
- Never embed secrets in images or source code.
- Restrict network exposure.
- Monitor container logs and resource usage.
- Use multiple security layers instead of relying on one control.
- Linux security fundamentals also apply to Kubernetes workloads.

---

## 30. Next Topic

Next file:

**Linux DevOps Practical Labs and Interview Scenarios**

Topics will include:

- Linux administration practical exercises.
- Process and service troubleshooting.
- Storage and filesystem scenarios.
- Linux networking scenarios.
- Bash and automation exercises.
- Docker and container troubleshooting.
- AWS EC2 Linux scenarios.
- Production incident investigation.
- DevOps interview questions.
- Final Linux revision checklist.
