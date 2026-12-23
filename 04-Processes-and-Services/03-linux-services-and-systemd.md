
# Linux Services and systemd

## 1. Introduction

A Linux service is a background component that provides functionality to the operating system or other applications.

Examples:

- SSH service
- Nginx web server
- MySQL database
- Docker service
- Cron service

As a DevOps Engineer, you need to know how to:

- Start services.
- Stop services.
- Restart services.
- Check service status.
- Enable services at boot.
- Troubleshoot service failures.
- Read service logs.

Linux commonly uses **systemd** to manage services.

---

## 2. What Is systemd?

`systemd` is a system and service manager used by many modern Linux distributions.

It is responsible for:

- Starting system services.
- Managing background services.
- Managing service dependencies.
- Starting services during boot.
- Monitoring service states.
- Managing system startup and shutdown.

Check whether systemd is running as PID 1:

```bash
ps -p 1 -o pid,comm,args
```

On a typical Ubuntu system, you should see `systemd` as the process name.

### What Is PID 1?

PID 1 is the first userspace process started by the Linux kernel.

On systems using systemd, systemd normally runs as PID 1.

It manages many system services and processes.

---

## 3. What Is systemctl?

`systemctl` is the command-line tool used to control and inspect systemd.

Using `systemctl`, administrators can:

- Start services.
- Stop services.
- Restart services.
- Reload services.
- Check service status.
- Enable services at boot.
- Disable services at boot.

Basic syntax:

```bash
systemctl COMMAND SERVICE_NAME
```

Example:

```bash
sudo systemctl status ssh
```

---

## 4. Check Service Status

Use:

```bash
sudo systemctl status nginx
```

This displays information such as:

- Service name.
- Loaded state.
- Enabled or disabled status.
- Active state.
- Main PID.
- Recent service logs.

### Understanding service states

| State | Meaning |
|---|---|
| `active (running)` | Service is running |
| `active (exited)` | Service completed its configured startup task and remains considered active |
| `inactive (dead)` | Service is not currently active |
| `failed` | Service failed |
| `activating` | Service is starting |
| `deactivating` | Service is stopping |

**Important:** `active (exited)` is not automatically an error. Some one-shot services perform a task and exit successfully.

---

## 5. Start a Service

To start a stopped service:

```bash
sudo systemctl start nginx
```

Check its status:

```bash
sudo systemctl status nginx
```

The `start` command starts the service now. It does not automatically configure it to start at boot.

---

## 6. Stop a Service

To stop a running service:

```bash
sudo systemctl stop nginx
```

Check its status:

```bash
sudo systemctl status nginx
```

**Warning:** Stopping a production service can interrupt application traffic.

Always understand the impact before stopping a service.

---

## 7. Restart a Service

To stop and start a service again:

```bash
sudo systemctl restart nginx
```

A restart is commonly used after changing application or service configuration.

However, restarting can interrupt active connections.

Check service status afterward:

```bash
sudo systemctl status nginx
```

---

## 8. Reload a Service

Some services support configuration reload without a complete restart.

Example:

```bash
sudo systemctl reload nginx
```

Reloading asks the service to apply its configuration again while avoiding a full service restart when supported.

Not every service supports reload.

Check whether a service supports reload:

```bash
systemctl show nginx -p CanReload
```

### Difference Between Restart and Reload

| Restart | Reload |
|---|---|
| Stops and starts the service | Asks the service to reload configuration |
| May interrupt active connections | Often avoids a full service interruption |
| Reinitializes the service | Usually keeps the main process running |
| Available for most services | Only available when supported |

---

## 9. Enable a Service at Boot

Sometimes you want a service to start automatically whenever Linux boots.

Use:

```bash
sudo systemctl enable nginx
```

This configures the service to start automatically during the appropriate boot target.

Check whether it is enabled:

```bash
systemctl is-enabled nginx
```

Possible results include:

- `enabled`
- `disabled`
- `static`
- `masked`

---

## 10. Disable a Service at Boot

To prevent a service from starting automatically at boot:

```bash
sudo systemctl disable nginx
```

Check:

```bash
systemctl is-enabled nginx
```

**Important:** Disabling a service at boot does not necessarily stop it immediately.

To disable it and stop it now:

```bash
sudo systemctl disable --now nginx
```

Use this carefully on production systems.

---

## 11. Start and Enable a Service Together

You can start a service immediately and enable it for future boots using:

```bash
sudo systemctl enable --now nginx
```

This performs two actions:

1. Starts the service now.
2. Enables the service at boot.

---

## 12. List Running Services

Display active service units:

```bash
systemctl list-units --type=service
```

Display active and inactive service units known to systemd:

```bash
systemctl list-units --type=service --all
```

Display installed service unit files and their enablement state:

```bash
systemctl list-unit-files --type=service
```

### Show only failed services

```bash
systemctl --failed
```

This is useful when investigating Linux server problems.

---

## 13. Check Service Logs Using journalctl

`journalctl` is used to view logs collected by the systemd journal.

### View all available journal entries

```bash
sudo journalctl
```

### View logs for a specific service

```bash
sudo journalctl -u nginx
```

### View the latest 50 log entries

```bash
sudo journalctl -u nginx -n 50
```

### Follow logs in real time

```bash
sudo journalctl -u nginx -f
```

Press `Ctrl + C` to stop following the logs.

### View logs from the current boot

```bash
sudo journalctl -b
```

### View logs from the previous boot

```bash
sudo journalctl -b -1
```

This is useful when troubleshooting services that failed during startup.

### View logs within a time range

```bash
sudo journalctl -u nginx --since "1 hour ago"
```

Example:

```bash
sudo journalctl -u nginx --since "2026-12-23 10:00:00"
```

Use the date and time appropriate to your investigation.

---

## 14. What Is a systemd Unit?

A unit is a resource that systemd manages.

Examples include:

- Services
- Mount points
- Sockets
- Timers
- Targets
- Devices

Common unit types:

| Unit Type | Purpose |
|---|---|
| `.service` | Manages a service or process |
| `.socket` | Manages socket-based activation |
| `.timer` | Schedules activation of units |
| `.mount` | Manages filesystem mount points |
| `.target` | Groups units for system states |
| `.path` | Activates units when filesystem paths change |

Example:

```bash
systemctl status nginx.service
```

You can often omit `.service`:

```bash
systemctl status nginx
```

---

## 15. Understanding systemd Service Files

A systemd service file defines how a service should be managed.

Service files commonly use the `.service` extension.

Common locations:

| Location | Purpose |
|---|---|
| `/etc/systemd/system/` | Administrator-created or customized unit files |
| `/usr/lib/systemd/system/` | Vendor unit files on many distributions |
| `/lib/systemd/system/` | Vendor unit files on some distributions and Ubuntu installations |

The exact vendor directory can vary by distribution and system configuration.

### View the Nginx service definition

```bash
systemctl cat nginx
```

This displays the service unit and any applicable drop-in configuration.

### Common service file sections

| Section | Purpose |
|---|---|
| `[Unit]` | Description and dependencies |
| `[Service]` | How the service runs |
| `[Install]` | How the service is enabled |

---

## 16. Create a Simple Custom systemd Service

Let's create a basic test service that writes messages to a log file.

This is a learning exercise. Do not use it to replace an existing production service.

### Step 1: Create a script

```bash
sudo nano /usr/local/bin/devops-demo.sh
```

Add:

```bash
#!/bin/bash

while true
do
    echo "DevOps demo service is running: $(date)"
    sleep 10
done
```

Save the file.

### Step 2: Make the script executable

```bash
sudo chmod 755 /usr/local/bin/devops-demo.sh
```

### Step 3: Create a service file

```bash
sudo nano /etc/systemd/system/devops-demo.service
```

Add:

```ini
[Unit]
Description=DevOps Demo Service
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/devops-demo.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Step 4: Understand the service file

`[Unit]`

- `Description`: Describes the service.
- `After`: Specifies an ordering relationship with another unit.

`[Service]`

- `Type=simple`: Runs the configured process as the main service process.
- `ExecStart`: Command used to start the service.
- `Restart=on-failure`: Restarts the service after qualifying failures.
- `RestartSec=5`: Waits five seconds before restarting.

`[Install]`

- `WantedBy=multi-user.target`: Allows the service to be enabled for the normal multi-user system startup target.

### Step 5: Reload systemd configuration

```bash
sudo systemctl daemon-reload
```

This tells systemd to reload its unit configuration.

It does not restart every running service.

### Step 6: Start the service

```bash
sudo systemctl start devops-demo
```

### Step 7: Check service status

```bash
sudo systemctl status devops-demo
```

### Step 8: Enable it at boot

```bash
sudo systemctl enable devops-demo
```

### Step 9: View service logs

```bash
sudo journalctl -u devops-demo -f
```

### Step 10: Stop the service

```bash
sudo systemctl stop devops-demo
```

### Step 11: Disable the service

```bash
sudo systemctl disable devops-demo
```

### Step 12: Remove the test service

Only after stopping and disabling it:

```bash
sudo rm /etc/systemd/system/devops-demo.service
sudo systemctl daemon-reload
```

Remove the test script:

```bash
sudo rm /usr/local/bin/devops-demo.sh
```

This cleanup is only for the test service created in this exercise. Never remove an unfamiliar service file.

---

## 17. Troubleshooting Failed Services

### Scenario

Your Nginx service is not starting.

### Step 1: Check service status

```bash
sudo systemctl status nginx
```

### Step 2: Check detailed service logs

```bash
sudo journalctl -u nginx -n 50
```

### Step 3: Check Nginx configuration syntax

```bash
sudo nginx -t
```

### Step 4: Check whether port 80 is already in use

```bash
sudo ss -ltnp | grep ':80'
```

### Step 5: Investigate the actual error

Possible causes:

- Invalid Nginx configuration.
- Another process is using the required port.
- Missing configuration files.
- Incorrect file permissions.
- Missing dependencies.
- Resource or filesystem problems.

Do not immediately restart or reinstall the service.

Identify the cause first.

---

## 18. Important systemctl Commands Reference

| Command | Purpose |
|---|---|
| `systemctl status nginx` | Check service status |
| `systemctl start nginx` | Start service |
| `systemctl stop nginx` | Stop service |
| `systemctl restart nginx` | Restart service |
| `systemctl reload nginx` | Reload service configuration if supported |
| `systemctl enable nginx` | Enable service at boot |
| `systemctl disable nginx` | Disable service at boot |
| `systemctl enable --now nginx` | Enable and start service |
| `systemctl disable --now nginx` | Disable and stop service |
| `systemctl is-active nginx` | Check whether service is active |
| `systemctl is-enabled nginx` | Check boot enablement state |
| `systemctl list-units --type=service` | List active service units |
| `systemctl --failed` | List failed units |
| `systemctl cat nginx` | Display service unit definition |
| `systemctl daemon-reload` | Reload unit configuration |

---

## 19. Interview Questions and Answers

### Q1. What is systemd?

systemd is a system and service manager used by many modern Linux distributions.

### Q2. What is systemctl?

`systemctl` is the command-line tool used to manage and inspect systemd units.

### Q3. What is the difference between start and enable?

- `start` starts a service immediately.
- `enable` configures a service to start automatically during boot.

### Q4. What is the difference between restart and reload?

- `restart` stops and starts the service.
- `reload` asks the service to reload its configuration without a full restart when supported.

### Q5. What is journalctl?

`journalctl` is used to view logs stored in the systemd journal.

### Q6. How do you check failed services?

```bash
systemctl --failed
```

### Q7. What is a systemd unit?

A unit is a resource managed by systemd, such as a service, timer, socket, or mount point.

### Q8. What is daemon-reload?

It tells systemd to reload unit definitions after unit files have been created or modified.

It does not automatically restart the affected service.

### Q9. Where are custom systemd service files commonly stored?

```text
/etc/systemd/system/
```

### Q10. How do you troubleshoot a failed service?

1. Check service status.
2. Inspect journal logs.
3. Validate application configuration.
4. Check ports and dependencies.
5. Identify the root cause before making changes.

---

## 20. Practical Exercises

Perform these exercises on an Ubuntu test machine.

### Exercise 1: Service Management

1. Check SSH service status.
2. Check whether SSH is enabled at boot.
3. List active services.
4. List failed units.
5. View the latest SSH service logs.

Commands:

```bash
sudo systemctl status ssh
systemctl is-enabled ssh
systemctl list-units --type=service
systemctl --failed
sudo journalctl -u ssh -n 20
```

### Exercise 2: Create a Custom Service

1. Create the demo script.
2. Create the systemd unit file.
3. Reload systemd.
4. Start the service.
5. Check its status.
6. Follow its logs.
7. Stop and disable it.
8. Clean up the test files.

Follow Section 16.

### Exercise 3: Service Troubleshooting

Imagine your Nginx service is failing.

Write down:

1. Which command checks service status?
2. Which command displays service logs?
3. Which command validates Nginx configuration?
4. Which command identifies a process listening on port 80?
5. Why should you investigate before restarting the service?

---

## 21. Key Takeaways

- systemd manages system services and other units.
- `systemctl` manages and inspects services.
- `start` starts a service now.
- `stop` stops a service.
- `restart` stops and starts a service.
- `reload` reloads configuration when supported.
- `enable` configures automatic startup at boot.
- `disable` prevents automatic startup at boot.
- `journalctl` displays systemd journal logs.
- `daemon-reload` reloads unit definitions.
- Service files define how systemd manages services.

**DevOps Best Practice:** Before restarting a production service, check its status, logs, configuration, and dependencies. Always understand the impact of the action.

