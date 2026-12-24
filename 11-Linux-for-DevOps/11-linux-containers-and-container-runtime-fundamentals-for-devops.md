
# Linux Containers and Container Runtime Fundamentals for DevOps

## 1. Introduction

Containers are one of the most important technologies used in modern DevOps.

They allow applications to run in isolated environments while sharing the host operating system's Linux kernel.

Containers help DevOps engineers:

- Package applications with their dependencies.
- Run applications consistently across environments.
- Deploy applications faster.
- Scale applications more easily.
- Reduce differences between development and production.
- Build CI/CD pipelines.
- Deploy applications using Kubernetes.

Popular container technologies include:

- Docker
- containerd
- Podman
- Kubernetes
- CRI-O

This document explains the Linux fundamentals behind containers and how DevOps engineers work with them.

---

## 2. What Is a Container?

A container is an isolated environment used to run an application and its dependencies.

For example, imagine an application requires:

- Java 17
- Specific application libraries
- Configuration files
- Application code

Instead of manually installing everything on every server, we can package the application and its dependencies into a container image.

We can then run containers from that image.

### Example

Without containers:

```text
Linux Server 1
 ├── Java 17
 ├── Application
 └── Dependencies

Linux Server 2
 ├── Java 17
 ├── Application
 └── Dependencies
```

We must maintain the application environment on both servers.

With containers:

```text
Linux Host
 |
 ├── Container 1
 |    ├── Application
 |    └── Dependencies
 |
 └── Container 2
      ├── Application
      └── Dependencies
```

Both containers share the host kernel but have separate application environments.

---

## 3. Containers vs Virtual Machines

Containers and virtual machines provide isolation, but they work differently.

### Virtual Machines

A virtual machine runs its own guest operating system on virtualized hardware.

```text
Physical Server
 |
 └── Hypervisor
      |
      ├── VM 1
      |    ├── Guest OS
      |    └── Application
      |
      └── VM 2
           ├── Guest OS
           └── Application
```

### Containers

Containers share the host operating system kernel.

```text
Physical Server
 |
 └── Linux Host
      |
      ├── Container 1
      |    └── Application
      |
      └── Container 2
           └── Application
```

### Main Differences

| Feature | Virtual Machine | Container |
|---|---|---|
| Operating system | Separate guest OS | Shares host kernel |
| Startup | Usually slower | Usually faster |
| Resource usage | Generally higher | Generally lower |
| Isolation | Hardware virtualization | OS-level isolation |
| Portability | Depends on VM format and platform | Image-based portability |
| Kernel | Guest kernel | Host kernel |

**Important:** Containers are not automatically more secure than virtual machines. Both require correct security configuration.

---

## 4. Linux Fundamentals Behind Containers

Linux provides several kernel features that make containers possible.

The important concepts are:

1. Namespaces
2. Control groups (cgroups)
3. Capabilities
4. Linux security modules
5. Filesystem isolation

### 4.1 Namespaces

Namespaces isolate what a process can see.

For example, two containers can have separate process views.

Common Linux namespaces include:

| Namespace | Purpose |
|---|---|
| PID | Isolates process IDs |
| NET | Isolates network interfaces and network resources |
| MNT | Isolates mount points |
| UTS | Isolates hostname and domain name |
| IPC | Isolates inter-process communication |
| USER | Isolates user and group IDs |
| CGROUP | Isolates the view of cgroup hierarchy |

Example:

A process inside a container may see itself as PID 1, while the host sees that process with a different PID.

File 13 explains namespaces and cgroups in more detail.

### 4.2 Control Groups (cgroups)

Control groups manage and limit the resources used by processes.

Examples:

- CPU usage
- Memory usage
- Process count
- Disk I/O limits, depending on configuration

For example, a container can be configured with a memory limit of 512 MB.

If its processes exceed the permitted memory, the kernel may invoke the out-of-memory handling mechanism.

### 4.3 Linux Capabilities

Linux capabilities divide traditional root privileges into smaller permissions.

Containers can run with only the capabilities they need.

For example, a web application container usually does not need every Linux administrative privilege.

### 4.4 Filesystem Isolation

Containers commonly use layered filesystems.

An image contains filesystem layers. A running container adds a writable layer on top of the image.

This allows multiple containers to share image layers without duplicating every file.

---

## 5. Container Images vs Containers

These two terms are important.

### Container Image

An image is a packaged template used to create containers.

It can contain:

- Application code
- Runtime
- Libraries
- Configuration
- Filesystem content
- Startup instructions

Example:

```bash
docker pull nginx:stable
```

This downloads the Nginx image.

### Container

A container is a running or stopped instance created from an image.

Example:

```bash
docker run -d --name my-nginx nginx:stable
```

This creates and starts a container from the image.

### Difference

| Image | Container |
|---|---|
| Template | Instance created from an image |
| Usually read-only layers | Has a writable container layer |
| Can create many containers | Represents one container instance |
| Stored locally or in a registry | Managed by the container runtime |

One image can be used to create multiple containers.

---

## 6. Container Runtime Architecture

A container runtime is responsible for running and managing containers.

In a common Docker installation, the architecture includes:

### Docker Engine

Docker Engine provides the Docker API and manages container operations.

It commonly includes:

- Docker CLI
- Docker daemon (`dockerd`)
- Container runtime components

### containerd

containerd manages important container lifecycle operations, including:

- Image transfer and storage
- Container creation
- Container execution management
- Snapshot management

### runc

runc is a low-level runtime that creates and runs containers according to OCI specifications.

It uses Linux kernel features such as namespaces and cgroups.

### Simplified Architecture

```text
User
 |
Docker CLI
 |
Docker Daemon (dockerd)
 |
containerd
 |
runc
 |
Linux Kernel
 |
Container Process
```

**Important:** This is a simplified view of a common Docker Engine architecture. Exact implementation details can vary by version and configuration.

---

## 7. Open Container Initiative (OCI)

OCI stands for Open Container Initiative.

It defines open standards for container images and runtimes.

Two important specifications are:

### OCI Image Specification

Defines how container images are structured and distributed.

### OCI Runtime Specification

Defines how a container runtime should configure and run a container.

Why OCI matters:

- Improves interoperability.
- Reduces dependence on one vendor.
- Allows different compatible runtimes to work with standard container images and configurations.

---

## 8. Docker Fundamentals

Docker is a popular platform for building, distributing, and running containers.

It provides commands and tools to manage the container lifecycle.

### Check Docker Version

```bash
docker version
```

Displays Docker client and server version information.

If the daemon is unavailable, the command may report a connection error.

### Check Docker Information

```bash
docker info
```

Displays information such as:

- Number of containers
- Number of images
- Storage driver
- Runtime information
- Operating system
- Docker root directory

### List Images

```bash
docker images
```

Displays locally available images.

### List Running Containers

```bash
docker ps
```

Displays running containers.

### List All Containers

```bash
docker ps -a
```

Displays running and stopped containers.

### Download an Image

```bash
docker pull nginx:stable
```

Downloads the Nginx image with the `stable` tag.

### Run a Container

```bash
docker run nginx:stable
```

Creates and starts a container in the foreground.

Press `Ctrl+C` to stop the foreground container process.

### Run in Background

```bash
docker run -d --name my-nginx nginx:stable
```

Explanation:

- `docker run`: Creates and starts a container.
- `-d`: Runs in detached mode.
- `--name`: Assigns a container name.
- `nginx:stable`: Specifies the image and tag.

### Execute a Command Inside a Container

```bash
docker exec -it my-nginx bash
```

Opens an interactive Bash shell if Bash is available in the image.

Some minimal images do not include Bash. In that case, try:

```bash
docker exec -it my-nginx sh
```

### View Container Logs

```bash
docker logs my-nginx
```

Follow logs continuously:

```bash
docker logs -f my-nginx
```

### Inspect a Container

```bash
docker inspect my-nginx
```

Displays detailed container configuration and runtime information.

### View Container Resource Usage

```bash
docker stats
```

Displays live resource usage for running containers.

---

## 9. Container Lifecycle

A container moves through different lifecycle states.

Common states include:

| State | Meaning |
|---|---|
| Created | Container created but not started |
| Running | Main container process is running |
| Paused | Container processes are suspended |
| Restarting | Runtime is restarting the container |
| Exited | Main container process has stopped |
| Dead | Container could not be recovered or removed normally |

### Stop a Container

```bash
docker stop my-nginx
```

Docker normally sends SIGTERM to the main process and waits for the configured timeout.

If the process does not stop in time, Docker sends SIGKILL.

### Start a Stopped Container

```bash
docker start my-nginx
```

### Restart a Container

```bash
docker restart my-nginx
```

This stops and starts the specified container.

### Remove a Stopped Container

```bash
docker rm my-nginx
```

Removes the specified stopped container.

Do not remove containers belonging to existing applications unless you understand the impact.

**DevOps practice:** Always identify the container and its workload before performing lifecycle operations.

---

## 10. Dockerfile Fundamentals

A Dockerfile is a text file containing instructions used to build a container image.

Example:

```dockerfile
FROM nginx:stable

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

Explanation:

| Instruction | Purpose |
|---|---|
| FROM | Selects the base image |
| COPY | Copies files into the image |
| EXPOSE | Documents the port the application uses |

### Build an Image

```bash
docker build -t my-nginx-app:1.0 .
```

Explanation:

- `docker build`: Builds an image.
- `-t`: Assigns a name and tag.
- `my-nginx-app:1.0`: Image name and version.
- `.`: Uses the current directory as the build context.

### View the Image

```bash
docker images
```

### Run the Custom Image

```bash
docker run -d --name my-nginx-app my-nginx-app:1.0
```

The container runs using the image we created.

---

## 11. Image Layers and Caching

Docker images are generally built using multiple filesystem layers.

Each Dockerfile instruction can contribute a layer or build step.

Example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

Docker can reuse previously built layers when the relevant build inputs have not changed.

### Why Layer Caching Matters

- Reduces build time.
- Avoids repeating unchanged steps.
- Makes CI/CD pipelines faster.

### Good Practice

Copy dependency files before frequently changing application source files.

For example:

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
```

If only application source changes, Docker may reuse the dependency installation layer.

---

## 12. Container Image Tags and Digests

Images can be identified using tags or digests.

### Image Tag

Example:

```text
nginx:stable
```

A tag is a human-readable reference.

Tags can be updated to point to a different image version.

### Image Digest

Example format:

```text
nginx@sha256:<image-digest>
```

A digest identifies specific image content.

For production deployments, pinning images by digest can improve reproducibility.

**Important:** A tag such as `latest` does not guarantee that the same image will be downloaded every time.

---

## 13. Container Registries

A container registry stores and distributes container images.

Examples:

- Docker Hub
- Amazon Elastic Container Registry (ECR)
- GitHub Container Registry
- Google Artifact Registry

### Basic Workflow

```text
Developer
   |
Build Docker Image
   |
Tag Image
   |
Push Image to Registry
   |
Deployment Environment
   |
Pull Image
   |
Run Container
```

### Example Commands

Login:

```bash
docker login
```

Tag an image:

```bash
docker tag my-nginx-app:1.0 username/my-nginx-app:1.0
```

Push an image:

```bash
docker push username/my-nginx-app:1.0
```

Pull an image:

```bash
docker pull username/my-nginx-app:1.0
```

Use an appropriate registry account and repository. Never place passwords or access tokens directly in shell commands, scripts, or Dockerfiles.

---

## 14. Container Ports and Environment Variables

Containers are isolated from the host network by default in common Docker bridge-network configurations.

Applications often need port publishing to be reachable from outside the container.

### Publish a Port

```bash
docker run -d --name web-app -p 8080:80 nginx:stable
```

Explanation:

```text
Host Port:      8080
Container Port: 80
```

The application can be accessed through:

```text
http://localhost:8080
```

On a remote server, use the server's reachable address and ensure the required network and firewall rules allow access.

### Environment Variables

Example:

```bash
docker run -d \
  --name my-app \
  -e APP_ENV=production \
  nginx:stable
```

The environment variable is passed to the container.

View configured environment variables:

```bash
docker inspect my-app
```

Be careful: inspection output may expose environment variables containing secrets.

---

## 15. Container Volumes and Persistent Data

A container's writable layer is generally temporary from an application data perspective.

When a container is removed, data stored only in that writable layer is lost.

Volumes provide persistent storage managed by Docker.

### Create a Volume

```bash
docker volume create app-data
```

### List Volumes

```bash
docker volume ls
```

### Run a Container with a Volume

```bash
docker run -d \
  --name database \
  -v app-data:/var/lib/mysql \
  mysql:8.4
```

This example shows how a named volume can be mounted into a database container.

A real database deployment also needs suitable database credentials, secure configuration, backups, and appropriate permissions.

### Inspect a Volume

```bash
docker volume inspect app-data
```

### Important Difference

| Storage | Purpose |
|---|---|
| Container writable layer | Temporary container changes |
| Named volume | Persistent Docker-managed data |
| Bind mount | Mounts a host path into a container |

---

## 16. Container Resource Limits

Containers share the host's resources.

Without appropriate limits, one container may consume resources needed by other applications.

Docker supports resource controls through Linux cgroups.

### Memory Limit

```bash
docker run -d \
  --name memory-test \
  --memory=512m \
  nginx:stable
```

This sets a memory limit of 512 MB.

### CPU Limit

```bash
docker run -d \
  --name cpu-test \
  --cpus=1.0 \
  nginx:stable
```

This limits the container to approximately one CPU's worth of processing capacity.

### Monitor Resource Usage

```bash
docker stats
```

### Check Host Memory

```bash
free -h
```

Pay attention to the `available` memory value, not only the `free` value.

---

## 17. Container Health Checks

A container being in the running state does not necessarily mean the application is healthy.

A health check can test whether an application is responding correctly.

Example Dockerfile:

```dockerfile
FROM nginx:stable

HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
```

This example requires the image to contain `curl`. If it does not, use an available health-check utility or a suitable custom check.

Inspect health information:

```bash
docker inspect my-nginx
```

Look for the container's health status when a health check is configured.

Common health states:

- Starting
- Healthy
- Unhealthy

**Important:** A health check reports the result of its configured test. It does not automatically repair an application.

---

## 18. Docker Compose Overview

Docker Compose is used to define and manage multi-container applications.

For example, an application may require:

- Backend application
- MySQL database
- Redis cache

Instead of managing each container separately, Compose allows us to define services in a YAML file.

Example:

```yaml
services:
  app:
    image: nginx:stable
    ports:
      - "8080:80"

  redis:
    image: redis:7
```

Start the services:

```bash
docker compose up -d
```

List services and containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

Follow logs:

```bash
docker compose logs -f
```

Stop the Compose application:

```bash
docker compose down
```

Use `docker compose down` only when you intend to stop and remove the containers and networks belonging to that Compose project. Review volume implications before using options that remove volumes.

### Important Networking Concept

Inside a Compose application, containers can normally communicate using service names.

For example, if the database service is named `mysql`, the application should generally use:

```text
DB_HOST=mysql
```

It should not use `127.0.0.1` to reach a separate MySQL container.

Inside a container, `127.0.0.1` refers to that same container.

This is a common cause of application connectivity problems.

---

## 19. Docker Daemon and Socket Security

Docker Engine commonly uses a daemon called `dockerd`.

The Docker CLI communicates with the daemon through an API.

On many Linux installations, the Docker socket is:

```text
/var/run/docker.sock
```

Check the socket:

```bash
ls -l /var/run/docker.sock
```

### Why Is Docker Socket Security Important?

Access to a rootful Docker daemon can provide effective root-level control over the host.

A user who can control Docker may be able to start privileged containers or mount sensitive host directories.

### Docker Group Warning

On a standard rootful Docker installation, membership in the `docker` group is effectively root-equivalent access.

Do not add users to the Docker group without understanding this security implication.

### Security Recommendations

- Restrict Docker socket access.
- Use trusted images.
- Avoid privileged containers unless required.
- Avoid mounting sensitive host directories.
- Run applications as non-root users where possible.
- Keep Docker and container runtime packages updated.
- Use rootless containers where appropriate.
- Scan images for known vulnerabilities.

---

## 20. Rootless Containers

Rootless Docker runs the Docker daemon and containers without requiring the daemon to run as root.

Benefits can include:

- Reduced impact of daemon compromise.
- Less dependence on root privileges.
- Improved isolation from the host's root account.

However, rootless mode has configuration and feature limitations that depend on the environment.

Check Docker information:

```bash
docker info
```

Look for security options and rootless-related information when available.

Do not assume every Docker installation is rootless.

---

## 21. Container Image Security Best Practices

Container images should be built with security in mind.

### 1. Use Trusted Base Images

Prefer official or trusted images.

### 2. Avoid Unnecessary Packages

Smaller images generally reduce the number of components that need maintenance.

### 3. Pin Versions

Avoid depending on mutable tags when reproducibility matters.

### 4. Run as a Non-Root User

Where possible, configure the application to run as a non-root user.

Example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN useradd --create-home appuser

COPY --chown=appuser:appuser . .

USER appuser

CMD ["python", "app.py"]
```

### 5. Do Not Store Secrets in Images

Never hardcode:

- Database passwords
- AWS access keys
- API tokens
- Private keys

Use an appropriate secrets-management solution.

### 6. Scan Images

Use image scanning tools to identify known vulnerabilities.

### 7. Use Multi-Stage Builds

Multi-stage builds help separate build dependencies from the final runtime image.

This can reduce the size and attack surface of the final image.

---

## 22. Container Troubleshooting

DevOps engineers frequently troubleshoot container issues.

### Scenario 1: Container Is Not Running

Check:

```bash
docker ps -a
```

Inspect logs:

```bash
docker logs <container-name>
```

Inspect container details:

```bash
docker inspect <container-name>
```

Possible causes:

- Application error
- Missing environment variable
- Incorrect startup command
- Dependency failure
- Permission issue

Do not assume the Docker daemon is stopped just because an application container exited.

### Scenario 2: Container Cannot Start Because a Port Is Already Allocated

Example error:

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Check the host port:

```bash
sudo ss -lntp | grep ':8080'
```

Check existing containers:

```bash
docker ps
```

Possible solutions:

- Use another available host port.
- Identify the process already using the port.
- Review existing container port mappings.

Do not stop an unknown process just to free the port.

### Scenario 3: Application Cannot Connect to MySQL

Example:

```text
ECONNREFUSED 127.0.0.1:3306
```

Do not immediately conclude that MySQL is stopped.

First identify where the application and database are running.

If the application and MySQL are separate containers on the same Compose network, the application should generally use the MySQL service name.

Example:

```text
DB_HOST=mysql
DB_PORT=3306
```

Inspect Compose services:

```bash
docker compose ps
```

Inspect application logs:

```bash
docker compose logs app
```

Inspect database logs:

```bash
docker compose logs mysql
```

Check network configuration:

```bash
docker network ls
```

Possible causes include:

- Incorrect database hostname.
- Database not ready to accept connections.
- Containers are not connected to the same network.
- Incorrect database port.
- Database listener or application configuration issue.
- Network policy or firewall restrictions.

### Scenario 4: Container Is Using Too Much Memory

Check:

```bash
docker stats
```

Check host memory:

```bash
free -h
```

Inspect container configuration:

```bash
docker inspect <container-name>
```

Possible causes:

- Memory leak.
- Large workload.
- Excessive application concurrency.
- Incorrect memory limit.
- Memory-intensive startup process.

### Scenario 5: Image Pull Failed

Example:

```text
Error response from daemon: pull access denied
```

Check:

```bash
docker images
```

Verify:

- Image name.
- Image tag.
- Registry URL.
- Repository permissions.
- Authentication.
- Network connectivity.

For private registries, authenticate using the appropriate secure method.

### Scenario 6: Container Is Running but Application Is Not Accessible

Check container status:

```bash
docker ps
```

Check published ports:

```bash
docker port <container-name>
```

Check logs:

```bash
docker logs <container-name>
```

Check host listening ports:

```bash
sudo ss -lntp
```

Check application response locally:

```bash
curl -i http://localhost:8080
```

For remote access, also verify:

- AWS Security Group rules.
- Host firewall rules.
- Network ACLs where applicable.
- Application listening address.
- Correct host and container port mapping.

---

## 23. Containers in CI/CD Pipelines

Containers are commonly used in CI/CD workflows.

Example:

```text
Developer
   |
Push Code to GitHub
   |
CI Pipeline
   |
Build Docker Image
   |
Run Tests
   |
Scan Image
   |
Push Image to Registry
   |
Deployment
   |
Run Container
```

Example commands:

Build:

```bash
docker build -t employee-api:1.0 .
```

Test:

```bash
docker run --rm employee-api:1.0
```

Tag:

```bash
docker tag employee-api:1.0 username/employee-api:1.0
```

Push:

```bash
docker push username/employee-api:1.0
```

In a real pipeline, testing commands must match the application's behavior. A long-running server container may need a separate test strategy rather than simply running it and expecting it to exit successfully.

---

## 24. Containers and Kubernetes

Kubernetes is a container orchestration platform.

It manages containerized applications across a cluster of machines.

Important Kubernetes concepts:

| Kubernetes Concept | Purpose |
|---|---|
| Pod | Smallest deployable unit |
| Deployment | Manages application replicas and updates |
| Service | Provides stable network access |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration data |
| Namespace | Organizes cluster resources |
| Node | Machine that runs workloads |

Kubernetes commonly uses a Container Runtime Interface (CRI) to communicate with compatible container runtimes.

Examples include:

- containerd
- CRI-O

Docker Engine itself is not the default Kubernetes runtime interface in modern Kubernetes installations. Kubernetes commonly uses containerd directly.

### Relationship

```text
Kubernetes
    |
Kubelet
    |
Container Runtime Interface (CRI)
    |
containerd / CRI-O
    |
OCI Runtime
    |
Linux Kernel
    |
Container Processes
```

Understanding Linux containers helps DevOps engineers troubleshoot Kubernetes workloads.

---

## 25. Practical Lab: Run and Inspect an Nginx Container

This lab uses a disposable test container.

**Safety:** The commands below create a container named `linux-notes-nginx`. They do not require restarting Docker or modifying existing application containers. Run the cleanup commands only for this named test container.

### Step 1: Check Docker

```bash
docker version
```

If Docker is installed but the command cannot access the daemon, investigate the permission or daemon connection error before proceeding.

### Step 2: Check Existing Containers

```bash
docker ps
```

### Step 3: Check Whether Port 8080 Is Available

```bash
sudo ss -lntp | grep ':8080'
```

If another service is already using port 8080, choose another unused host port for this lab.

### Step 4: Download Nginx Image

```bash
docker pull nginx:stable
```

### Step 5: Start Nginx Container

```bash
docker run -d \
  --name linux-notes-nginx \
  -p 8080:80 \
  nginx:stable
```

### Step 6: Verify Container

```bash
docker ps
```

### Step 7: Check Application Response

```bash
curl -i http://localhost:8080
```

You should receive an HTTP response from Nginx if the container and port mapping are working.

### Step 8: Check Container Logs

```bash
docker logs linux-notes-nginx
```

### Step 9: Inspect Container

```bash
docker inspect linux-notes-nginx
```

### Step 10: Monitor Resources

```bash
docker stats linux-notes-nginx
```

Press `Ctrl+C` to exit the live statistics view.

### Step 11: Stop the Test Container

```bash
docker stop linux-notes-nginx
```

### Step 12: Remove the Test Container

```bash
docker rm linux-notes-nginx
```

The image remains available locally.

### Step 13: Verify Cleanup

```bash
docker ps -a
```

The named test container should no longer appear.

---

## 26. Important Docker Commands Reference

| Command | Purpose |
|---|---|
| `docker version` | Display client and server versions |
| `docker info` | Display Docker system information |
| `docker images` | List images |
| `docker pull IMAGE` | Download an image |
| `docker build -t NAME .` | Build an image |
| `docker run IMAGE` | Create and start a container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker start NAME` | Start a stopped container |
| `docker stop NAME` | Stop a container |
| `docker restart NAME` | Restart a container |
| `docker rm NAME` | Remove a stopped container |
| `docker rmi IMAGE` | Remove an image when safe and unused |
| `docker logs NAME` | View container logs |
| `docker exec -it NAME sh` | Open a shell inside a container |
| `docker inspect NAME` | Display detailed container information |
| `docker stats` | Monitor container resource usage |
| `docker port NAME` | Display published ports |
| `docker volume ls` | List volumes |
| `docker network ls` | List Docker networks |

---

## 27. Important Interview Questions

### Q1. What is a container?

A container is an isolated environment that runs an application and its dependencies while sharing the host operating system kernel.

### Q2. What is the difference between an image and a container?

An image is a template used to create containers. A container is an instance created from an image.

### Q3. What is Docker?

Docker is a platform used to build, distribute, and run containerized applications.

### Q4. What is a Dockerfile?

A Dockerfile is a text file containing instructions used to build a Docker image.

### Q5. What is a container runtime?

A container runtime is software responsible for creating and managing container execution.

Examples include containerd and CRI-O.

### Q6. What is containerd?

containerd is a container runtime component that manages container lifecycle operations, image handling, and related tasks.

### Q7. What is runc?

runc is a low-level OCI runtime used to create and run containers.

### Q8. What is OCI?

OCI stands for Open Container Initiative. It defines standards for container images and runtimes.

### Q9. What are Linux namespaces?

Namespaces isolate system resources and views, such as process IDs, network interfaces, mount points, and hostnames.

### Q10. What are cgroups?

Control groups manage and limit resource usage by processes, including CPU and memory.

### Q11. Why do containers use less resources than virtual machines in many workloads?

Containers share the host kernel and do not need a separate guest operating system for every container.

### Q12. What happens when a container is removed?

The container instance and its writable layer are removed. Data stored in separate volumes generally remains unless those volumes are also removed.

### Q13. What is a container registry?

A container registry stores and distributes container images.

Examples include Docker Hub and Amazon ECR.

### Q14. What is the difference between a Docker tag and digest?

A tag is a human-readable reference that can change. A digest identifies specific image content.

### Q15. Why should containers run as non-root?

Running as non-root reduces the privileges available to the application if it is compromised.

### Q16. What is Docker Compose?

Docker Compose defines and manages multi-container applications using a YAML configuration file.

### Q17. What is the purpose of Docker volumes?

Volumes provide persistent storage that can exist independently of a container's writable layer.

### Q18. What is the Docker daemon?

The Docker daemon manages Docker objects and handles requests from Docker clients.

### Q19. What is the difference between `docker stop` and `docker kill`?

`docker stop` normally sends SIGTERM and waits for a configured timeout before sending SIGKILL.

`docker kill` sends a signal directly, SIGKILL by default.

### Q20. Why might a container be running but the application is unavailable?

The application may not be listening on the expected port, may be bound to the wrong address, may have an internal error, or may have incorrect port publishing or network configuration.

---

## 28. Key Takeaways

- Containers package applications and their dependencies.
- Containers share the host Linux kernel.
- Virtual machines run separate guest operating systems.
- Linux namespaces provide isolation.
- cgroups manage resource usage.
- Container images are templates; containers are instances.
- Docker is a popular container platform.
- containerd manages important container lifecycle operations.
- runc is a low-level OCI runtime.
- OCI defines open container standards.
- Dockerfiles define image build instructions.
- Image layers support caching and reuse.
- Registries store and distribute images.
- Volumes provide persistent storage.
- Resource limits help control CPU and memory usage.
- Docker socket access must be protected.
- Running containers as non-root improves security.
- Docker Compose manages multi-container applications.
- Kubernetes uses compatible container runtimes through CRI.
- Always inspect logs, configuration, networking, and resource usage before assuming the root cause of a container problem.

---

## 29. Next Topic

Next file:

**Linux and Docker Container Networking**

Topics will include:

- Docker bridge networking
- Host networking
- Container-to-container communication
- Port publishing
- Docker DNS
- Docker Compose networking
- Linux bridges and virtual Ethernet pairs
- Container network troubleshooting
- Practical networking labs
