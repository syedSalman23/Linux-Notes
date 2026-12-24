
# Linux Application Deployment and Management

## 1. Introduction

Application deployment is the process of transferring an application to a server, configuring it, starting it, and making it available to users.

DevOps engineers commonly deploy applications on Linux servers such as Ubuntu EC2 instances.

Applications may include:

- Java Spring Boot applications.
- Python applications.
- Node.js applications.
- PHP applications.
- Web applications.
- Microservices.
- Background workers.

Linux provides the environment required to run and manage these applications.

This document explains a practical application deployment workflow.

---

## 2. Understand the Application Deployment Process

A typical Linux application deployment involves several stages.

1. Prepare the Linux server.
2. Install application dependencies.
3. Create an application user.
4. Create application directories.
5. Transfer the application artifact.
6. Configure environment variables.
7. Configure permissions.
8. Create a systemd service.
9. Start the application.
10. Verify application health.
11. Configure network access.
12. Monitor application logs.

### Example Deployment Architecture

```text
Developer
    |
    v
Git Repository
    |
    v
CI/CD Pipeline
    |
    v
Application Artifact
    |
    v
Linux Server (EC2)
    |
    v
systemd Service
    |
    v
Application
    |
    v
Nginx Reverse Proxy
    |
    v
Users
```

This is a common deployment architecture. The exact components depend on the application and infrastructure.

---

## 3. Understand Application Artifacts

An application artifact is a packaged output produced by the build process.

Examples:

| Application | Common Artifact |
|---|---|
| Java | JAR or WAR |
| Python | Application source or package |
| Node.js | Application source and dependencies |
| Docker | Container image |
| Static website | HTML, CSS, JavaScript files |

### Example: Java Application

A Spring Boot project can be packaged using Maven:

```bash
mvn clean package
```

The generated JAR may be available under:

```text
target/
```

Example:

```text
target/application.jar
```

Check the artifact:

```bash
ls -lh target/
```

A DevOps engineer normally receives the built artifact from a CI/CD pipeline rather than manually building production software on the server.

### Why Artifacts Matter

Artifacts help separate application development from deployment.

The same tested artifact can be promoted through different environments, such as:

- Development.
- Testing.
- Staging.
- Production.

This improves consistency and traceability.

---

## 4. Prepare the Linux Server

Before deployment, inspect the server.

### Check the operating system

```bash
cat /etc/os-release
```

### Check hostname

```bash
hostname
```

### Check system resources

```bash
free -h
df -h
uptime
```

### Check CPU architecture

```bash
uname -m
```

### Check available network ports

```bash
sudo ss -tulnp
```

### Check running services

```bash
systemctl --type=service --state=running
```

### Why These Checks Matter

They help identify:

- Linux distribution.
- Available memory.
- Available disk space.
- CPU architecture.
- Existing applications.
- Port conflicts.
- Existing service dependencies.

Do not start deployment until you understand the server's available resources and application requirements.

---

## 5. Install Application Dependencies

Applications require specific software to run.

Examples:

| Application | Common Dependencies |
|---|---|
| Java application | JRE or JDK |
| Python application | Python and required packages |
| Node.js application | Node.js and npm |
| Nginx website | Nginx |
| Docker application | Docker Engine |

### Example: Install Java Runtime on Ubuntu

Refresh package information:

```bash
sudo apt update
```

Search for available Java packages:

```bash
apt search openjdk
```

Install a suitable Java runtime. For example:

```bash
sudo apt install openjdk-21-jre
```

The required Java version depends on the application.

### Verify Java Installation

```bash
java -version
```

### Check Java Executable Path

```bash
command -v java
```

Example:

```text
/usr/bin/java
```

Use a Java version compatible with the application build.

---

## 6. Create a Dedicated Application User

Applications should generally run under a dedicated Linux account instead of root.

Example:

```bash
sudo adduser --system --group --no-create-home appuser
```

Verify the account:

```bash
id appuser
```

Check the login shell:

```bash
getent passwd appuser
```

A service account can use a non-interactive shell.

Example:

```text
/usr/sbin/nologin
```

### Why Use a Dedicated User?

Suppose an application runs as root.

If an application vulnerability is exploited, the attacker may gain access to highly privileged operations.

Running the application with a dedicated account limits the permissions available to the process.

Give the application account access only to the files and resources it needs.

---

## 7. Create Application Directories

A consistent directory structure makes deployments easier to manage.

Example:

```text
/opt/myapp/
├── releases/
│   ├── 1.0/
│   │   └── application.jar
│   └── 1.1/
│       └── application.jar
├── current/
├── config/
└── logs/
```

Directory purposes:

| Directory | Purpose |
|---|---|
| `/opt/myapp/releases/` | Stores application releases |
| `/opt/myapp/current/` | Points to the active release |
| `/opt/myapp/config/` | Stores application configuration |
| `/opt/myapp/logs/` | Stores application logs when file-based logging is used |

Create the directories:

```bash
sudo mkdir -p /opt/myapp/releases
sudo mkdir -p /opt/myapp/config
sudo mkdir -p /opt/myapp/logs
```

Assign ownership:

```bash
sudo chown -R appuser:appuser /opt/myapp
```

Set directory permissions:

```bash
sudo chmod 750 /opt/myapp
```

### Important

Production directory ownership should match the deployment and runtime design.

For example, the application user may need read access to release files but should not necessarily have permission to modify its own deployed executable.

A separate deployment account can own release files while the application account receives read and execute access.

---

## 8. Transfer the Application Artifact

The application artifact must be transferred to the target server.

Common transfer methods include:

- SCP.
- SFTP.
- rsync.
- CI/CD deployment tools.
- Artifact repositories.
- Container registries.

### Example: Transfer a JAR Using SCP

Run this command from the system containing the artifact:

```bash
scp target/application.jar ubuntu@SERVER_IP:/tmp/application.jar
```

Replace:

- `SERVER_IP` with the actual server address.
- The artifact path with the actual JAR path.
- `ubuntu` with the correct remote username.

### Example: Transfer Using rsync

```bash
rsync -avz target/application.jar ubuntu@SERVER_IP:/tmp/
```

### Verify the Transferred File

On the Linux server:

```bash
ls -lh /tmp/application.jar
```

### Compare Checksums

On the source machine:

```bash
sha256sum target/application.jar
```

On the server:

```bash
sha256sum /tmp/application.jar
```

The checksums should match.

This helps verify that the transferred file has the expected contents.

For stronger supply-chain assurance, obtain and verify artifact checksums or signatures through a trusted build and artifact publishing process.

---

## 9. Store the Application in a Release Directory

Create a release directory.

Example:

```bash
sudo mkdir -p /opt/myapp/releases/1.0
```

Move the artifact into the release directory:

```bash
sudo install -o root -g appuser -m 640 \
    /tmp/application.jar \
    /opt/myapp/releases/1.0/application.jar
```

Check the file:

```bash
ls -l /opt/myapp/releases/1.0/application.jar
```

The example uses:

- Owner: root.
- Group: appuser.
- Permissions: 640.

The application user can read the file through group membership, but cannot modify it.

This separates application execution from deployment modification.

The deployment process must be authorized to update release files.

---

## 10. Configure Application Environment Variables

Applications often require environment-specific configuration.

Examples:

- Application port.
- Database host.
- Database port.
- Database name.
- Log level.
- External API endpoint.

Avoid hardcoding environment-specific values inside application code.

### Example: Create an Environment File

```bash
sudo mkdir -p /etc/myapp
sudo nano /etc/myapp/myapp.env
```

Example configuration:

```text
APP_PORT=8080
APP_ENV=production
DB_HOST=database.internal
DB_PORT=3306
DB_NAME=employee
```

These are example values. Replace them with the actual application configuration.

### Set File Permissions

For a file intended to be readable by root and the application group:

```bash
sudo chown root:appuser /etc/myapp/myapp.env
sudo chmod 640 /etc/myapp/myapp.env
```

### Important

An environment file may contain sensitive credentials.

Do not:

- Commit it to Git.
- Share it in public messages.
- Print its contents in deployment logs.
- Give unnecessary users access.

For production secrets, use an approved secret management solution such as AWS Secrets Manager or Systems Manager Parameter Store.

### Environment File Syntax

A systemd `EnvironmentFile` is not the same as a shell script.

Use simple environment assignments:

```text
APP_PORT=8080
APP_ENV=production
```

Do not assume shell features such as command substitution or shell variable expansion will work inside it.

---

## 11. Start an Application Manually

Before creating a systemd service, administrators sometimes test whether an application can start.

Example:

```bash
java -jar /opt/myapp/releases/1.0/application.jar
```

The process runs in the foreground.

Press `Ctrl + C` to stop it.

### Run with an Environment File in a Test Shell

For a simple test where the environment file contains trusted shell-compatible assignments:

```bash
set -a
source /etc/myapp/myapp.env
set +a

java -jar /opt/myapp/releases/1.0/application.jar
```

**Important:** Do not use `source` on an untrusted environment file. This executes shell code.

This manual test is not a replacement for configuring a supervised production service.

---

## 12. Manage the Application Using systemd

systemd can manage the application lifecycle.

It provides:

- Application startup.
- Application shutdown.
- Restart behavior.
- Service status.
- Log collection through journald.
- Startup ordering.

### Step 1: Create a Service File

```bash
sudo nano /etc/systemd/system/myapp.service
```

Add:

```ini
[Unit]
Description=My Java Application
After=network.target

[Service]
Type=simple
User=appuser
Group=appuser
WorkingDirectory=/opt/myapp/current
EnvironmentFile=/etc/myapp/myapp.env
ExecStart=/usr/bin/java -jar /opt/myapp/current/application.jar
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Step 2: Understand the Configuration

| Setting | Purpose |
|---|---|
| `Description` | Describes the service |
| `After` | Defines service startup ordering |
| `Type=simple` | Tracks the process started by systemd |
| `User` | Runs the application as this user |
| `Group` | Runs the application with this group |
| `WorkingDirectory` | Sets the application's working directory |
| `EnvironmentFile` | Loads application environment variables |
| `ExecStart` | Defines the application startup command |
| `Restart=on-failure` | Restarts after eligible failures |
| `RestartSec` | Waits before restarting |
| `WantedBy` | Defines the target used when enabling the service |

`After=network.target` defines ordering. It does not guarantee that a remote database or API is ready.

### Step 3: Reload systemd Configuration

```bash
sudo systemctl daemon-reload
```

### Step 4: Start the Application

```bash
sudo systemctl start myapp
```

### Step 5: Enable Startup at Boot

```bash
sudo systemctl enable myapp
```

### Step 6: Check Service Status

```bash
sudo systemctl status myapp
```

### Step 7: View Application Logs

```bash
sudo journalctl -u myapp -n 100
```

### Step 8: Follow Logs in Real Time

```bash
sudo journalctl -u myapp -f
```

### Important

If the service fails to start, investigate the error before repeatedly restarting it.

Check:

- JAR file path.
- Java executable path.
- Application user permissions.
- Environment file permissions.
- Required environment variables.
- Application port availability.
- Application logs.

---

## 13. Verify Application Health

A successful systemd service status does not necessarily mean the application is ready to serve requests.

Use an application health endpoint where available.

Example:

```bash
curl -i http://127.0.0.1:8080/health
```

For Spring Boot Actuator, the endpoint may be:

```text
/actuator/health
```

The actual endpoint depends on application configuration.

### Check the Listening Port

```bash
sudo ss -tulnp | grep ':8080'
```

### Test HTTP Connectivity

```bash
curl -I http://127.0.0.1:8080
```

### Understand the Results

| Result | Possible Meaning |
|---|---|
| HTTP 200 | Request succeeded |
| HTTP 301 or 302 | Redirect |
| HTTP 401 | Authentication required |
| HTTP 403 | Access forbidden |
| HTTP 404 | Requested path not found |
| HTTP 500 | Application returned a server error |
| Connection refused | Connection was actively rejected |
| Timeout | Connection did not complete in the allowed time |

A response code alone does not always prove that the whole application is healthy.

For example, a health endpoint may only check whether the web process is responding.

---

## 14. Configure Nginx as a Reverse Proxy

A reverse proxy receives client requests and forwards them to an application server.

Example architecture:

```text
User
  |
  v
Nginx :80 or :443
  |
  v
Application :8080
```

Nginx can provide:

- Reverse proxying.
- TLS termination.
- Request handling.
- Static file serving.
- Access and error logging.

### Step 1: Install Nginx

```bash
sudo apt update
sudo apt install nginx
```

### Step 2: Create an Nginx Configuration

```bash
sudo nano /etc/nginx/sites-available/myapp
```

Add:

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Replace `example.com` with the actual domain.

### Step 3: Enable the Configuration

```bash
sudo ln -s /etc/nginx/sites-available/myapp \
    /etc/nginx/sites-enabled/myapp
```

Check whether an existing site configuration conflicts with this one before enabling it.

### Step 4: Validate Nginx Configuration

```bash
sudo nginx -t
```

### Step 5: Reload Nginx

```bash
sudo systemctl reload nginx
```

### Step 6: Verify Nginx

```bash
sudo systemctl status nginx
```

Test locally:

```bash
curl -I http://127.0.0.1
```

### Important

For a production deployment:

- Configure HTTPS.
- Obtain and renew TLS certificates.
- Restrict direct access to the backend port.
- Configure forwarded headers according to the application.
- Review Nginx access and error logs.
- Confirm the domain points to the correct server.

Do not expose port 8080 publicly when the architecture only requires clients to access Nginx.

---

## 15. Manage Application Configuration Changes

Applications may need configuration changes between environments.

For example:

| Environment | Example Database Host |
|---|---|
| Development | `127.0.0.1` |
| Testing | `test-db.internal` |
| Production | `prod-db.internal` |

The values above are examples.

A DevOps engineer should manage environment-specific configuration separately from the application artifact.

### Recommended Practices

- Store configuration outside the application binary.
- Restrict access to configuration files.
- Keep secrets out of source control.
- Validate configuration before deployment.
- Document required environment variables.
- Avoid exposing sensitive values in logs.

After changing a systemd environment file, restart the application through an approved deployment procedure so the new environment is loaded.

---

## 16. Deploy a New Application Version

A versioned release directory makes it easier to manage deployments and rollbacks.

Example:

```text
/opt/myapp/
├── releases/
│   ├── 1.0/
│   │   └── application.jar
│   └── 1.1/
│       └── application.jar
└── current -> releases/1.1
```

The `current` symbolic link points to the active release.

### Step 1: Create a New Release Directory

```bash
sudo mkdir -p /opt/myapp/releases/1.1
```

### Step 2: Install the New Artifact

```bash
sudo install -o root -g appuser -m 640 \
    /tmp/application.jar \
    /opt/myapp/releases/1.1/application.jar
```

### Step 3: Switch the Current Release

For an initial deployment where `current` does not already exist:

```bash
sudo ln -s /opt/myapp/releases/1.1 /opt/myapp/current
```

For an existing deployment, create a temporary link and rename it:

```bash
sudo ln -s /opt/myapp/releases/1.1 /opt/myapp/current.new
sudo mv -Tf /opt/myapp/current.new /opt/myapp/current
```

This changes the active symbolic link without copying the application contents.

### Step 4: Restart the Application

```bash
sudo systemctl restart myapp
```

### Step 5: Verify the Deployment

```bash
sudo systemctl status myapp
```

```bash
sudo journalctl -u myapp -n 100
```

```bash
curl -i http://127.0.0.1:8080/health
```

### Important

A deployment that uses a symbolic link still needs a controlled application restart or reload.

Also consider:

- Database schema compatibility.
- Active user sessions.
- Background jobs.
- In-flight requests.
- Application startup time.
- Rollback compatibility.

A symbolic link alone does not guarantee zero-downtime deployment.

---

## 17. Understand Application Rollback

Rollback means returning to a previously working application version after a deployment problem.

Example:

Current release:

```text
/opt/myapp/releases/1.1
```

Previous release:

```text
/opt/myapp/releases/1.0
```

If version 1.1 fails, the deployment process may switch back to version 1.0.

### Example Rollback

```bash
sudo ln -s /opt/myapp/releases/1.0 /opt/myapp/current.rollback
sudo mv -Tf /opt/myapp/current.rollback /opt/myapp/current
```

Restart the application:

```bash
sudo systemctl restart myapp
```

Check status:

```bash
sudo systemctl status myapp
```

Check health:

```bash
curl -i http://127.0.0.1:8080/health
```

### Important Rollback Considerations

Application rollback may not be possible by simply restoring an older JAR.

Check:

- Database schema changes.
- Data format compatibility.
- Configuration compatibility.
- External service dependencies.
- Message queue changes.
- Persistent application data.

A rollback process should be tested before it is needed in production.

---

## 18. Troubleshoot Application Deployment Problems

### Scenario 1: Application Service Fails to Start

Check service status:

```bash
sudo systemctl status myapp
```

Check service logs:

```bash
sudo journalctl -u myapp -n 100
```

Possible causes:

- Incorrect JAR path.
- Missing Java runtime.
- Incorrect file permissions.
- Missing environment variables.
- Port already in use.
- Application configuration error.

Do not assume the root cause from the service status alone.

### Scenario 2: Port Already in Use

Example error:

```text
Address already in use
```

Check the port:

```bash
sudo ss -tulnp | grep ':8080'
```

Identify the process and determine whether it is expected.

Do not kill the process until you understand which application owns it.

### Scenario 3: Application Returns HTTP 500

Check application logs:

```bash
sudo journalctl -u myapp -n 100
```

Investigate:

- Application exceptions.
- Database connectivity.
- Missing configuration.
- Dependency failures.
- Application code errors.

HTTP 500 indicates that the server returned an internal error, but it does not identify the root cause.

### Scenario 4: Nginx Returns 502 Bad Gateway

Possible causes include:

- Backend application is not running.
- Wrong upstream address.
- Incorrect application port.
- Backend connection refused.
- Network or permission issue.

Check Nginx:

```bash
sudo systemctl status nginx
```

Check Nginx error logs:

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

Check the backend port:

```bash
sudo ss -tulnp | grep ':8080'
```

Test the backend directly:

```bash
curl -i http://127.0.0.1:8080/health
```

Investigate the actual backend configuration before changing Nginx rules.

### Scenario 5: Application Cannot Connect to Database

Check whether the database port is listening on the database server:

```bash
sudo ss -tulnp | grep ':3306'
```

Check DNS resolution where a hostname is used:

```bash
getent hosts database.internal
```

Test connectivity:

```bash
nc -vz database.internal 3306
```

Investigate:

- Database availability.
- Correct database hostname.
- Port configuration.
- Network connectivity.
- Firewall rules.
- Credentials.
- Database permissions.

A connection failure does not prove the database is stopped.

### Scenario 6: Application Deployment Fails Due to Permissions

Check the application user:

```bash
ps -eo user,pid,cmd | grep java
```

Check the application files:

```bash
ls -ld /opt/myapp
ls -l /opt/myapp/current/application.jar
```

Check the environment file permissions:

```bash
ls -l /etc/myapp/myapp.env
```

Verify that the service account can read required files and access required directories.

Do not use broad permissions such as `chmod 777` to bypass permission problems.

### Scenario 7: Application Cannot Write Logs

Check the logging configuration and destination.

For the application log directory:

```bash
ls -ld /opt/myapp/logs
```

Check available disk space:

```bash
df -h
```

Check the service logs:

```bash
sudo journalctl -u myapp -n 100
```

Investigate directory ownership, permissions, disk capacity, and logging configuration.

---

## 19. Application Deployment in CI/CD

Manual deployment is useful for learning, but production systems commonly automate deployment through CI/CD pipelines.

A typical pipeline:

```text
Developer Push
      |
      v
Git Repository
      |
      v
CI/CD Pipeline
      |
      v
Build Application
      |
      v
Run Tests
      |
      v
Package Artifact
      |
      v
Publish Artifact
      |
      v
Deploy to Linux Server
      |
      v
Restart or Reload Service
      |
      v
Health Check
      |
      v
Deployment Result
```

### Example Deployment Tasks

A CI/CD pipeline may:

1. Connect to the target deployment environment.
2. Transfer the application artifact.
3. Create a versioned release directory.
4. Set appropriate file ownership and permissions.
5. Update the active release.
6. Restart or reload the application.
7. Run health checks.
8. Trigger rollback if required by the deployment process.

### Important Practices

- Use controlled deployment credentials.
- Do not store private keys in source code.
- Protect CI/CD secrets.
- Record application versions.
- Verify artifacts before deployment.
- Keep deployment logs.
- Implement tested rollback procedures.

The exact deployment process depends on the CI/CD platform and application architecture.

---

## 20. Production Deployment Checklist

Before deploying an application, review the following.

### Server Preparation

- [ ] Correct Linux server selected.
- [ ] Operating system supported.
- [ ] Required dependencies installed.
- [ ] Available memory and disk checked.
- [ ] Required network access verified.

### Application Preparation

- [ ] Correct application artifact selected.
- [ ] Artifact integrity verified.
- [ ] Required runtime version confirmed.
- [ ] Environment variables documented.
- [ ] Configuration reviewed.

### Access and Security

- [ ] Dedicated application user created.
- [ ] Application directory permissions configured.
- [ ] Secrets protected.
- [ ] Application does not unnecessarily run as root.
- [ ] Network ports restricted.

### Service Configuration

- [ ] systemd unit validated.
- [ ] Correct working directory configured.
- [ ] Environment file accessible.
- [ ] Restart behavior reviewed.
- [ ] Startup dependencies considered.

### Deployment Verification

- [ ] Application service running.
- [ ] Expected port listening.
- [ ] Health endpoint responds.
- [ ] Application logs reviewed.
- [ ] Reverse proxy works if used.
- [ ] External connectivity verified where required.

### Rollback and Monitoring

- [ ] Previous release preserved.
- [ ] Rollback steps documented.
- [ ] Backup requirements considered.
- [ ] Logs monitored.
- [ ] Resource usage monitored.
- [ ] Deployment recorded.

---

## 21. Practical Lab: Deploy a Java Application Using systemd

This lab demonstrates the deployment workflow.

It assumes:

- Ubuntu Linux server.
- Java application packaged as a JAR.
- Java runtime compatible with the application.
- A sample JAR available at `/tmp/application.jar`.
- Application uses port 8080.

The JAR path and port are examples. Replace them with the actual application details.

### Step 1: Check Java

```bash
java -version
```

### Step 2: Create an Application User

```bash
sudo adduser --system --group --no-create-home appuser
```

### Step 3: Create Application Directories

```bash
sudo mkdir -p /opt/myapp/releases/1.0
sudo mkdir -p /etc/myapp
```

### Step 4: Install the Application Artifact

```bash
sudo install -o root -g appuser -m 640 \
    /tmp/application.jar \
    /opt/myapp/releases/1.0/application.jar
```

### Step 5: Create the Active Release Link

```bash
sudo ln -s /opt/myapp/releases/1.0 /opt/myapp/current
```

### Step 6: Create the Environment File

```bash
sudo nano /etc/myapp/myapp.env
```

Add:

```text
APP_PORT=8080
APP_ENV=production
```

Set permissions:

```bash
sudo chown root:appuser /etc/myapp/myapp.env
sudo chmod 640 /etc/myapp/myapp.env
```

### Step 7: Create the systemd Service

```bash
sudo nano /etc/systemd/system/myapp.service
```

Add:

```ini
[Unit]
Description=My Java Application
After=network.target

[Service]
Type=simple
User=appuser
Group=appuser
WorkingDirectory=/opt/myapp/current
EnvironmentFile=/etc/myapp/myapp.env
ExecStart=/usr/bin/java -jar /opt/myapp/current/application.jar
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Step 8: Reload systemd

```bash
sudo systemctl daemon-reload
```

### Step 9: Start the Application

```bash
sudo systemctl start myapp
```

### Step 10: Enable Startup at Boot

```bash
sudo systemctl enable myapp
```

### Step 11: Check Service Status

```bash
sudo systemctl status myapp
```

### Step 12: Check Application Logs

```bash
sudo journalctl -u myapp -n 100
```

### Step 13: Check Listening Port

```bash
sudo ss -tulnp | grep ':8080'
```

### Step 14: Test the Application

```bash
curl -i http://127.0.0.1:8080/health
```

The health path must exist in the application. Use the actual configured endpoint.

### Step 15: Verify Service Startup Configuration

```bash
systemctl is-enabled myapp
```

Expected output:

```text
enabled
```

### Lab Questions

1. Which Java version is installed?
2. Which Linux user runs the application?
3. Where is the application JAR stored?
4. Where is the application environment file stored?
5. Which port does the application use?
6. Is the application managed by systemd?
7. Does the application service start successfully?
8. Which command displays application logs?
9. Is the expected port listening?
10. Does the health endpoint respond successfully?

---

## 22. Interview Questions

**1. What is application deployment?**

Application deployment is the process of preparing an application, transferring it to an environment, configuring it, starting it, and verifying that it works.

**2. What is an application artifact?**

It is the packaged output produced by a build process, such as a JAR file, WAR file, or container image.

**3. Why should applications run under dedicated Linux users?**

It limits application privileges and reduces the impact of application compromise.

**4. Why do we use `/opt` for applications?**

`/opt` is commonly used for optional application software installed outside the operating system's core package-managed directories.

**5. What is systemd?**

systemd is a Linux system and service manager used to manage application and system services.

**6. What is the purpose of a systemd service file?**

It defines how a service is started, stopped, configured, and managed by systemd.

**7. What does `systemctl daemon-reload` do?**

It reloads systemd unit-file configuration after unit files are added or changed.

**8. What is the difference between restart and reload?**

Restart stops and starts a service. Reload asks a service to reload its configuration without a full restart, when supported.

**9. Why use an environment file?**

It keeps environment-specific configuration separate from the application artifact.

**10. What is a reverse proxy?**

A reverse proxy receives client requests and forwards them to backend application servers.

**11. What is Nginx commonly used for in application deployment?**

It can serve as a web server, reverse proxy, and TLS termination point.

**12. How do you check whether a Java application is running?**

Use process inspection, systemd service status, logs, and application health checks.

**13. How do you troubleshoot a 502 Bad Gateway error?**

Check the reverse proxy, backend service status, upstream address, listening port, connectivity, and relevant logs.

**14. What is application rollback?**

Rollback is the process of restoring a previously working application version after a failed deployment.

**15. Why should application health checks be performed after deployment?**

They verify that the application responds as expected rather than relying only on deployment command success.

**16. Why should the application artifact be verified after transfer?**

To confirm that the deployed file matches the expected artifact and was not corrupted during transfer.

**17. Why should production deployments use versioned releases?**

Versioned releases make deployment history clearer and can make rollback easier.

**18. What is the role of CI/CD in application deployment?**

CI/CD automates the process of building, testing, packaging, publishing, and deploying applications.

---

## 23. Key Takeaways

- Application deployment means preparing, configuring, starting, and verifying software on a server.
- A build artifact is the packaged application output.
- Linux servers require suitable runtime dependencies.
- Dedicated application users reduce unnecessary privileges.
- Organized release directories simplify application management.
- Environment-specific configuration should be separated from application code.
- systemd manages application services.
- Nginx can act as a reverse proxy.
- Health checks help verify application availability.
- Application logs help troubleshoot deployment failures.
- Versioned releases make rollback easier.
- CI/CD pipelines automate deployment workflows.
- Production deployments require verification, monitoring, and documented recovery procedures.

**Final takeaway:** A DevOps engineer should understand how to deploy an application on Linux, manage it as a service, verify its health, investigate failures, and safely roll back unsuccessful deployments.
