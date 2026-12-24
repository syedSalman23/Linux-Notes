
# Linux Infrastructure as Code and Configuration Management for DevOps

## 1. Introduction

In DevOps, infrastructure and server configuration should be consistent, repeatable, and automated.

Imagine a company managing 20 Ubuntu servers.

Every server needs:

- The same required packages.
- The same application users.
- The same directory structure.
- The same SSH configuration.
- The same application configuration.
- The same monitoring agents.

Configuring each server manually takes time and can introduce mistakes.

DevOps engineers use Infrastructure as Code (IaC) and configuration management tools to automate these tasks.

Two important concepts are:

1. Infrastructure as Code.
2. Configuration Management.

---

## 2. What Is Infrastructure as Code (IaC)?

Infrastructure as Code means managing infrastructure through machine-readable configuration files instead of manually creating resources.

For example, instead of manually creating an AWS EC2 instance through the AWS Console, an engineer can define the required infrastructure in Terraform configuration files.

Example infrastructure:

- VPC.
- Subnets.
- Internet Gateway.
- Route Tables.
- Security Groups.
- EC2 instances.
- Load Balancers.
- RDS databases.

### Traditional Infrastructure Management

```text
Engineer
   |
   v
AWS Console
   |
   v
Manually Create Resources
   |
   v
Infrastructure
```

### Infrastructure as Code

```text
Engineer
   |
   v
Terraform Configuration
   |
   v
Terraform
   |
   v
Cloud Provider API
   |
   v
Infrastructure
```

### Benefits of IaC

- Repeatable infrastructure creation.
- Consistent environments.
- Version control.
- Easier collaboration.
- Reduced manual errors.
- Infrastructure documentation.
- Easier disaster recovery.
- Reusable configurations.

---

## 3. What Is Configuration Management?

Configuration management is the process of maintaining systems in a defined and consistent state.

For Linux servers, this includes:

- Installing packages.
- Creating users and groups.
- Managing permissions.
- Configuring services.
- Managing configuration files.
- Starting and enabling services.
- Applying security settings.
- Deploying application dependencies.

### Example

Suppose an organization has 10 Ubuntu servers.

Every server requires:

- Nginx.
- Git.
- Python.
- A monitoring agent.

A configuration management tool can install and configure these packages across all servers.

Instead of manually running commands on every server, engineers define the desired configuration once and apply it to multiple machines.

---

## 4. Infrastructure as Code vs Configuration Management

These concepts are related, but they solve different problems.

| Infrastructure as Code | Configuration Management |
|---|---|
| Creates and manages infrastructure | Configures existing systems |
| Defines cloud resources | Defines server settings |
| Manages networks and compute resources | Manages packages, users, files, and services |
| Example: Terraform | Example: Ansible |
| Focuses on infrastructure lifecycle | Focuses on system configuration |

### Example Workflow

A company needs three Ubuntu EC2 instances running Nginx.

Terraform:

1. Creates the VPC.
2. Creates subnets.
3. Creates security groups.
4. Creates EC2 instances.

Ansible:

1. Connects to the EC2 instances.
2. Installs Nginx.
3. Configures Nginx.
4. Starts the service.
5. Verifies the service.

```text
Terraform
    |
    v
Create AWS Infrastructure
    |
    v
Ubuntu EC2 Instances
    |
    v
Ansible
    |
    v
Install and Configure Nginx
    |
    v
Application Ready
```

---

## 5. Introduction to Terraform

Terraform is an Infrastructure as Code tool developed by HashiCorp.

It allows engineers to define and manage infrastructure using configuration files written in HashiCorp Configuration Language (HCL).

Terraform supports many infrastructure providers, including:

- AWS.
- Azure.
- Google Cloud.
- Kubernetes.
- Other supported platforms.

### Important Terraform Concepts

| Concept | Purpose |
|---|---|
| Provider | Connects Terraform to an infrastructure platform |
| Resource | Defines infrastructure to create or manage |
| Variable | Makes configuration reusable |
| Output | Displays selected resource information |
| State | Tracks managed infrastructure |
| Module | Packages reusable Terraform configuration |
| Plan | Shows proposed infrastructure changes |
| Apply | Executes approved changes |

### Example Terraform Configuration

```hcl
provider "aws" {
  region = "ap-south-1"
}

resource "aws_instance" "example" {
  ami           = "ami-REPLACE_WITH_VALID_AMI"
  instance_type = "t3.micro"

  tags = {
    Name = "devops-linux-server"
  }
}
```

This example defines an AWS EC2 instance.

The AMI value is a placeholder. Replace it with a valid AMI ID for the selected region before applying the configuration.

---

## 6. Terraform Workflow

Terraform commonly follows this workflow:

```text
Write Configuration
        |
        v
terraform init
        |
        v
terraform validate
        |
        v
terraform plan
        |
        v
Review Changes
        |
        v
terraform apply
        |
        v
Infrastructure Created or Updated
```

### Step 1: Initialize

```bash
terraform init
```

Downloads the required providers and initializes the working directory.

### Step 2: Validate

```bash
terraform validate
```

Checks whether the configuration is syntactically and structurally valid.

### Step 3: Format

```bash
terraform fmt
```

Formats Terraform configuration files.

### Step 4: Plan

```bash
terraform plan
```

Shows the changes Terraform proposes to make.

### Step 5: Apply

```bash
terraform apply
```

Applies the proposed infrastructure changes after approval.

### Step 6: Inspect State

```bash
terraform show
```

Displays the current state information.

### Important

`terraform plan` does not guarantee that every change is safe.

Review proposed replacements, deletions, networking changes, storage changes, and security group changes carefully before applying.

Never blindly approve infrastructure changes in production.

---

## 7. Introduction to Ansible

Ansible is an automation and configuration management tool.

It is commonly used to automate Linux server administration.

Ansible can:

- Install packages.
- Create users.
- Configure SSH.
- Manage files.
- Configure services.
- Deploy applications.
- Run administrative tasks.
- Configure multiple servers.

### Why Ansible Is Useful

Without Ansible:

```text
Engineer
   |
   +----> Server 1: Install Nginx
   |
   +----> Server 2: Install Nginx
   |
   +----> Server 3: Install Nginx
```

With Ansible:

```text
Engineer
   |
   v
Ansible Control Node
   |
   +----> Server 1
   |
   +----> Server 2
   |
   +----> Server 3
```

One playbook can configure multiple servers.

### Important Ansible Terms

| Term | Meaning |
|---|---|
| Control Node | Machine where Ansible runs |
| Managed Node | Machine Ansible manages |
| Inventory | List of managed hosts |
| Playbook | YAML file describing automation |
| Task | Individual automation operation |
| Module | Tool used to perform a task |
| Role | Reusable structure for automation |
| Handler | Task triggered by a notification |

---

## 8. How Ansible Connects to Linux Servers

Ansible commonly connects to Linux managed nodes using SSH.

The control node needs:

- Ansible installed.
- Network connectivity to managed nodes.
- SSH access.
- A valid remote user.
- Appropriate permissions for the required tasks.

### Architecture

```text
Ansible Control Node
        |
        | SSH
        |
        +------> Ubuntu Server 1
        |
        +------> Ubuntu Server 2
        |
        +------> Ubuntu Server 3
```

Ansible normally does not require an agent on Linux managed nodes.

It uses SSH and executes modules remotely.

### Test SSH Access Manually

```bash
ssh ubuntu@SERVER_IP
```

Replace:

- `ubuntu` with the actual SSH username.
- `SERVER_IP` with the server's address.

### Test Ansible Connectivity

```bash
ansible all -i inventory.ini -m ping
```

The Ansible `ping` module checks whether Ansible can communicate with the managed nodes. It is not an ICMP network ping.

---

## 9. Ansible Inventory

An inventory defines the hosts Ansible manages.

Example file:

`inventory.ini`

```ini
[webservers]
web1 ansible_host=10.0.1.10
web2 ansible_host=10.0.1.11

[databases]
db1 ansible_host=10.0.2.10

[all:vars]
ansible_user=ubuntu
```

### Understand the Inventory

| Entry | Meaning |
|---|---|
| `[webservers]` | Defines a host group |
| `web1` | Inventory hostname |
| `ansible_host` | Actual server IP or hostname |
| `[databases]` | Defines another host group |
| `ansible_user` | SSH username |

### Test One Group

```bash
ansible webservers -i inventory.ini -m ping
```

### Test All Hosts

```bash
ansible all -i inventory.ini -m ping
```

### Important

The example IP addresses are placeholders.

Use actual reachable server addresses in your inventory.

---

## 10. Ansible Ad-Hoc Commands

Ad-hoc commands execute individual tasks without creating a playbook.

They are useful for quick administrative operations.

### Check Host Connectivity

```bash
ansible all -i inventory.ini -m ping
```

### Check Uptime

```bash
ansible all -i inventory.ini -m command -a "uptime"
```

### Check Memory

```bash
ansible all -i inventory.ini -m command -a "free -h"
```

### Check Disk Usage

```bash
ansible all -i inventory.ini -m command -a "df -h"
```

### Check Operating System Information

```bash
ansible all -i inventory.ini -m command -a "cat /etc/os-release"
```

### Check Nginx Status

```bash
ansible webservers -i inventory.ini -m command -a "systemctl is-active nginx"
```

These commands assume the relevant services and tools exist on the managed nodes.

### Important Ansible Modules

| Module | Purpose |
|---|---|
| `ping` | Checks Ansible connectivity |
| `command` | Executes commands without shell processing |
| `shell` | Executes commands through a shell |
| `apt` | Manages Debian/Ubuntu packages |
| `package` | Uses the system package manager |
| `copy` | Copies files |
| `file` | Manages files, directories, and permissions |
| `user` | Manages users |
| `group` | Manages groups |
| `service` | Manages services |
| `systemd_service` | Manages systemd services |

Prefer dedicated Ansible modules over shell commands when an appropriate module exists.

---

## 11. Introduction to Ansible Playbooks

A playbook is a YAML file that defines automation tasks.

It can configure one or more groups of servers.

### Example: Install Nginx

Create a file:

`install-nginx.yml`

```yaml
---
- name: Install and configure Nginx
  hosts: webservers
  become: true

  tasks:
    - name: Update APT package cache
      ansible.builtin.apt:
        update_cache: true

    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Start and enable Nginx
      ansible.builtin.systemd_service:
        name: nginx
        state: started
        enabled: true
```

### Understand the Playbook

| Setting | Purpose |
|---|---|
| `name` | Describes the play or task |
| `hosts` | Selects target machines |
| `become` | Requests privilege escalation |
| `tasks` | Contains automation tasks |
| `apt` | Manages Ubuntu packages |
| `state: present` | Ensures the package is installed |
| `state: started` | Ensures the service is running |
| `enabled: true` | Enables startup at boot |

### Run the Playbook

```bash
ansible-playbook -i inventory.ini install-nginx.yml
```

### Check Syntax

```bash
ansible-playbook -i inventory.ini install-nginx.yml --syntax-check
```

### Preview Supported Changes

```bash
ansible-playbook -i inventory.ini install-nginx.yml --check
```

Check mode is a preview, not a guarantee that all changes can be predicted. Some tasks and modules do not fully support it.

---

## 12. Ansible Idempotency

Idempotency is an important concept in configuration management.

An operation is idempotent when applying it repeatedly produces the same intended final state.

### Example

Consider this Ansible task:

```yaml
- name: Ensure Nginx is installed
  ansible.builtin.apt:
    name: nginx
    state: present
```

First run:

- Nginx is installed if missing.
- Ansible reports a change when installation occurs.

Second run:

- Nginx is already installed.
- No installation change is needed.

### Why Idempotency Matters

- Prevents unnecessary changes.
- Makes automation predictable.
- Supports repeatable deployments.
- Reduces configuration drift.
- Improves operational reliability.

### Important

Not every automation task is automatically idempotent.

For example, a shell command that appends a line to a file every time it runs may create duplicate entries.

Prefer state-based modules and carefully designed tasks.

---

## 13. Ansible Variables

Variables make playbooks reusable.

Example:

```yaml
---
- name: Install a package
  hosts: webservers
  become: true

  vars:
    package_name: nginx

  tasks:
    - name: Install package
      ansible.builtin.apt:
        name: "{{ package_name }}"
        state: present
```

The variable `package_name` stores the package name.

Ansible uses Jinja2-style syntax to reference variables:

```text
{{ variable_name }}
```

### Why Use Variables?

Without variables, values may be repeated in many places.

With variables, engineers can change a value in one place and reuse it.

### Example Use Cases

- Package names.
- Application versions.
- Directory paths.
- Service names.
- Environment-specific settings.

### Protect Sensitive Variables

Do not store passwords, private keys, or API tokens as plain text in source-controlled playbooks.

Use Ansible Vault or an approved secrets management solution.

---

## 14. Ansible Handlers

Handlers are tasks that run when notified by another task.

They are commonly used to restart or reload a service after a configuration change.

Example:

```yaml
---
- name: Configure Nginx
  hosts: webservers
  become: true

  tasks:
    - name: Copy Nginx configuration
      ansible.builtin.copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: "0644"
      notify: Reload Nginx

  handlers:
    - name: Reload Nginx
      ansible.builtin.systemd_service:
        name: nginx
        state: reloaded
```

### How It Works

1. Ansible copies the configuration file.
2. If the file changes, the task sends a notification.
3. The handler runs.
4. Nginx reloads its configuration.

If the file does not change, the handler is not triggered.

### Important

A service must support the requested reload operation.

Validate the configuration before applying it in production.

For Nginx, a configuration test can be performed with:

```bash
sudo nginx -t
```

---

## 15. Ansible Roles

Roles organize automation into reusable structures.

A role can contain:

- Tasks.
- Variables.
- Handlers.
- Templates.
- Files.
- Defaults.
- Metadata.

### Example Role Structure

```text
ansible-project/
|
+-- inventory.ini
|
+-- site.yml
|
+-- roles/
    |
    +-- nginx/
        |
        +-- tasks/
        |   |
        |   +-- main.yml
        |
        +-- handlers/
        |   |
        |   +-- main.yml
        |
        +-- templates/
        |
        +-- files/
        |
        +-- vars/
        |
        +-- defaults/
```

### Why Use Roles?

- Reuse automation.
- Separate responsibilities.
- Improve project organization.
- Simplify maintenance.
- Support collaboration.

### Example Playbook Using a Role

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: true

  roles:
    - nginx
```

Ansible loads the role's applicable tasks and supporting files.

---

## 16. Cloud-Init

Cloud-init is a tool used to initialize cloud instances during their first boot.

It is commonly used with:

- AWS EC2.
- Azure virtual machines.
- Google Cloud instances.
- Other cloud and virtual machine environments.

### Common Cloud-Init Tasks

- Create users.
- Install packages.
- Write configuration files.
- Configure SSH access.
- Run initialization commands.
- Start services.

### Example User Data

```yaml
#cloud-config

package_update: true

packages:
  - nginx
  - git
  - curl

runcmd:
  - systemctl enable nginx
  - systemctl start nginx
```

This is an illustrative cloud-config document.

### How It Works

```text
Launch EC2 Instance
        |
        v
Provide User Data
        |
        v
Cloud-Init Runs During Boot
        |
        v
Install and Configure Packages
        |
        v
Initialize Server
```

### Check Cloud-Init Status

```bash
cloud-init status
```

### View Cloud-Init Logs

```bash
sudo tail -n 100 /var/log/cloud-init.log
```

```bash
sudo tail -n 100 /var/log/cloud-init-output.log
```

### Important

Cloud-init is commonly used for initial instance configuration.

Ansible is better suited to ongoing configuration management across existing systems.

Cloud-init behavior depends on the cloud image and its configuration.

---

## 17. Configuration Management and Configuration Drift

Configuration drift occurs when systems that should have the same configuration gradually become different.

### Example

An organization has three production servers.

Expected configuration:

| Setting | Server 1 | Server 2 | Server 3 |
|---|---|---|---|
| Nginx | Installed | Installed | Installed |
| SSH configuration | Same | Same | Same |
| Monitoring agent | Installed | Installed | Installed |

Over time, an engineer manually changes the SSH configuration on Server 2.

Now the servers are not consistent.

This is configuration drift.

### Why Configuration Drift Is Dangerous

- Servers behave differently.
- Troubleshooting becomes difficult.
- Security settings may become inconsistent.
- Deployments become unpredictable.
- Production incidents become harder to reproduce.

### How to Reduce Configuration Drift

- Use configuration management.
- Keep configuration in version control.
- Avoid unnecessary manual changes.
- Run regular configuration checks.
- Review changes through code review.
- Maintain a documented desired state.

---

## 18. Infrastructure Automation with Git

Infrastructure configuration should be version-controlled.

Git provides:

- Change history.
- Collaboration.
- Branching.
- Code review.
- Rollback reference.
- Change tracking.

### Example Repository Structure

```text
devops-infrastructure/
|
+-- terraform/
|   |
|   +-- main.tf
|   +-- variables.tf
|   +-- outputs.tf
|   +-- providers.tf
|
+-- ansible/
|   |
|   +-- inventory.ini
|   +-- site.yml
|   +-- roles/
|
+-- README.md
+-- .gitignore
```

### Initialize Git

```bash
git init
```

### Check Files

```bash
git status
```

### Add Files

```bash
git add .
```

### Commit Changes

```bash
git commit -m "Add infrastructure automation"
```

### Push to GitHub

```bash
git push
```

This assumes the repository has already been configured with a remote and authentication.

### Important Security Rules

Never commit:

- SSH private keys.
- AWS secret access keys.
- Passwords.
- Database credentials.
- Terraform state files containing sensitive data.
- Unencrypted secret files.

Use `.gitignore`, secrets management, and secure remote state storage.

---

## 19. Terraform and Ansible in a DevOps CI/CD Pipeline

Terraform and Ansible can be integrated into CI/CD workflows.

### Example Workflow

```text
Developer Pushes Code
        |
        v
GitHub Repository
        |
        v
CI/CD Pipeline
        |
        v
Terraform Format and Validate
        |
        v
Terraform Plan
        |
        v
Review and Approval
        |
        v
Terraform Apply
        |
        v
Infrastructure Created
        |
        v
Ansible Configuration
        |
        v
Application Deployment
        |
        v
Monitoring and Verification
```

### Responsibilities

| Tool | Responsibility |
|---|---|
| Git | Version control |
| GitHub Actions / Jenkins | Pipeline automation |
| Terraform | Infrastructure provisioning |
| Ansible | Server configuration |
| Docker | Application containerization |
| Kubernetes | Container orchestration |
| Prometheus | Metrics monitoring |
| Grafana | Visualization |

### Why Integrate These Tools?

- Repeatable infrastructure.
- Automated server configuration.
- Consistent deployments.
- Reduced manual work.
- Better auditability.
- Faster environment creation.

### Production Considerations

- Review Terraform plans before applying.
- Use protected branches.
- Secure pipeline credentials.
- Use least-privilege IAM roles.
- Protect Terraform state.
- Separate development and production environments.
- Require approval for high-impact changes.
- Keep deployment logs.

---

## 20. Troubleshooting Infrastructure Automation

Automation can fail for several reasons.

### Scenario 1: Ansible Cannot Connect to a Server

Possible causes:

- Incorrect server IP.
- SSH service unavailable.
- Incorrect username.
- Wrong SSH key.
- Network access blocked.
- SSH permissions issue.

Inspect manually:

```bash
ssh ubuntu@SERVER_IP
```

Check network reachability:

```bash
nc -vz SERVER_IP 22
```

The test requires `nc` to be installed.

Check the Ansible inventory:

```bash
ansible-inventory -i inventory.ini --list
```

Do not assume the SSH server is down until connectivity and authentication have been checked.

### Scenario 2: Ansible Reports Permission Denied

Possible causes:

- Remote user lacks permissions.
- SSH authentication failed.
- Incorrect private key.
- Privilege escalation is not configured correctly.

Check SSH access:

```bash
ssh ubuntu@SERVER_IP
```

Check the remote user:

```bash
whoami
```

Check sudo access:

```bash
sudo -l
```

Use Ansible privilege escalation only where required.

Do not solve permission problems by granting unnecessary broad permissions.

### Scenario 3: Terraform Apply Fails

Possible causes:

- Invalid configuration.
- Missing IAM permissions.
- Incorrect AMI ID.
- Resource quota reached.
- Network configuration conflict.
- Provider authentication failure.

Start with:

```bash
terraform validate
```

Then inspect:

```bash
terraform plan
```

Review the complete error message before changing infrastructure.

### Scenario 4: Cloud-Init Does Not Complete Successfully

Inspect:

```bash
cloud-init status --long
```

Check logs:

```bash
sudo tail -n 100 /var/log/cloud-init.log
```

```bash
sudo tail -n 100 /var/log/cloud-init-output.log
```

Possible causes:

- Invalid user-data YAML.
- Package repository connectivity problems.
- Invalid commands.
- Package installation failures.
- Image-specific configuration.

### Scenario 5: Configuration Drift

Compare the current server configuration with the desired configuration.

For example:

```bash
systemctl is-enabled nginx
```

```bash
systemctl is-active nginx
```

```bash
nginx -t
```

Use configuration management to identify and correct differences carefully.

---

## 21. Practical Lab: Ansible on Ubuntu

This lab demonstrates basic Ansible automation on a local Ubuntu machine.

It does not require an AWS server.

### Step 1: Check Python

```bash
python3 --version
```

### Step 2: Check Whether Ansible Is Installed

```bash
ansible --version
```

If Ansible is not installed, follow the official Ansible installation instructions for your Ubuntu version.

### Step 3: Create a Project Directory

```bash
mkdir -p ~/ansible-lab
```

```bash
cd ~/ansible-lab
```

### Step 4: Create Inventory

```bash
nano inventory.ini
```

Add:

```ini
[local]
localhost ansible_connection=local
```

Save the file.

### Step 5: Test Connectivity

```bash
ansible all -i inventory.ini -m ping
```

Expected output includes:

```text
localhost | SUCCESS
```

### Step 6: Create a Playbook

```bash
nano install-packages.yml
```

Add:

```yaml
---
- name: Install common Linux packages
  hosts: local
  become: true

  tasks:
    - name: Install required packages
      ansible.builtin.apt:
        name:
          - curl
          - git
          - nginx
        state: present
        update_cache: true

    - name: Ensure Nginx is running
      ansible.builtin.systemd_service:
        name: nginx
        state: started
        enabled: true
```

### Step 7: Validate Syntax

```bash
ansible-playbook -i inventory.ini install-packages.yml --syntax-check
```

### Step 8: Preview Changes

```bash
ansible-playbook -i inventory.ini install-packages.yml --check
```

### Step 9: Run the Playbook

```bash
ansible-playbook -i inventory.ini install-packages.yml
```

Ansible will request privilege escalation if necessary and not already configured.

### Step 10: Verify Nginx

```bash
systemctl status nginx
```

### Step 11: Test HTTP Response

```bash
curl -I http://localhost
```

If the server responds successfully, Nginx is serving an HTTP response.

### Step 12: Run the Playbook Again

```bash
ansible-playbook -i inventory.ini install-packages.yml
```

Observe the task results.

If the desired state is already achieved, the playbook should not need to make the same installation changes again.

### Lab Learning

You have practiced:

- Creating an Ansible inventory.
- Testing Ansible connectivity.
- Writing a playbook.
- Installing packages.
- Managing a systemd service.
- Checking syntax.
- Running check mode.
- Applying configuration.
- Verifying the result.
- Understanding idempotency.

---

## 22. Important Commands Reference

### Terraform

| Command | Purpose |
|---|---|
| `terraform init` | Initialize Terraform |
| `terraform fmt` | Format configuration |
| `terraform validate` | Validate configuration |
| `terraform plan` | Preview changes |
| `terraform apply` | Apply changes |
| `terraform show` | Display state information |
| `terraform output` | Display outputs |
| `terraform state list` | List resources in state |

### Ansible

| Command | Purpose |
|---|---|
| `ansible --version` | Show Ansible version |
| `ansible-inventory` | Inspect inventory |
| `ansible all -m ping` | Test managed-node connectivity |
| `ansible-playbook` | Run a playbook |
| `--syntax-check` | Check playbook syntax |
| `--check` | Run supported check-mode operations |
| `--list-hosts` | Show selected hosts |
| `--list-tasks` | Show tasks in a playbook |

### Linux Administration

| Command | Purpose |
|---|---|
| `systemctl status nginx` | Check Nginx status |
| `systemctl is-active nginx` | Check whether Nginx is active |
| `systemctl is-enabled nginx` | Check whether Nginx is enabled |
| `df -h` | Check filesystem usage |
| `free -h` | Check memory |
| `uptime` | Check system uptime and load |
| `ss -tulnp` | Inspect listening sockets |
| `journalctl -u nginx` | View Nginx service logs |

---

## 23. Interview Questions

**1. What is Infrastructure as Code?**

Infrastructure as Code is the practice of defining and managing infrastructure through configuration files instead of manual operations.

**2. What is configuration management?**

Configuration management maintains systems in a consistent and defined state by automating packages, users, files, permissions, and services.

**3. What is Terraform?**

Terraform is an Infrastructure as Code tool used to provision and manage infrastructure.

**4. What is Ansible?**

Ansible is an automation and configuration management tool commonly used to configure Linux servers.

**5. What is the difference between Terraform and Ansible?**

Terraform primarily manages infrastructure resources, while Ansible commonly manages operating system and application configuration.

**6. What is an Ansible inventory?**

An inventory defines the hosts and groups of hosts that Ansible manages.

**7. What is an Ansible playbook?**

A playbook is a YAML file that defines automation tasks.

**8. What is an Ansible module?**

A module performs a specific operation, such as installing a package or managing a service.

**9. What is idempotency?**

Idempotency means repeated execution produces the same intended final state without unnecessary changes.

**10. What is Ansible ad-hoc execution?**

It runs an individual Ansible task without requiring a playbook.

**11. What is an Ansible handler?**

A handler is a task triggered by a notification, often used to reload or restart a service after a configuration change.

**12. What is an Ansible role?**

A role organizes reusable automation into directories for tasks, handlers, variables, templates, and other supporting files.

**13. What is cloud-init?**

Cloud-init initializes cloud instances during boot and can perform tasks such as creating users, installing packages, and configuring services.

**14. What is configuration drift?**

Configuration drift occurs when systems that should have consistent configurations gradually become different.

**15. Why is Git important for IaC?**

Git tracks infrastructure code changes, supports collaboration, and provides an auditable history.

**16. What is Terraform state?**

Terraform state records information about resources Terraform manages and helps it compare configuration with tracked infrastructure.

**17. What does `terraform plan` do?**

It previews the changes Terraform proposes to make.

**18. What does `terraform apply` do?**

It applies the planned infrastructure changes after the required approval.

**19. How does Ansible connect to Linux servers?**

Ansible commonly uses SSH to connect to managed Linux nodes.

**20. Does Ansible require an agent on Linux managed nodes?**

Normally, no. Ansible commonly uses SSH and remote execution instead.

**21. What is privilege escalation in Ansible?**

It allows Ansible to execute tasks with elevated privileges, commonly using sudo through `become`.

**22. Why should secrets not be committed to GitHub?**

Secrets can be exposed to unauthorized users and used to access systems or services.

**23. How do Terraform and Ansible work together?**

Terraform provisions infrastructure, and Ansible configures the created servers.

**24. What is the purpose of cloud-init user data?**

It provides initialization instructions that can be executed when a cloud instance starts.

**25. How can configuration drift be reduced?**

Use version-controlled configuration, automation, regular validation, and controlled change management.

---

## 24. Key Takeaways

- Infrastructure as Code defines infrastructure using configuration files.
- Configuration management maintains consistent server configurations.
- Terraform provisions and manages infrastructure.
- Ansible automates Linux server configuration.
- Terraform uses HCL.
- Ansible commonly uses YAML playbooks.
- Ansible uses SSH for Linux managed nodes.
- Ansible inventory defines managed hosts.
- Ansible modules perform individual operations.
- Ansible handlers respond to notifications.
- Ansible roles organize reusable automation.
- Idempotency makes repeated automation more predictable.
- Cloud-init initializes cloud instances.
- Configuration drift causes differences between systems.
- Git tracks infrastructure configuration changes.
- CI/CD pipelines can automate infrastructure and server configuration.
- Secrets must be protected.
- Infrastructure changes should be reviewed before production deployment.

**Final takeaway:** A DevOps engineer should understand how to provision infrastructure with Terraform, configure Linux servers with Ansible, initialize cloud instances with cloud-init, and maintain consistent infrastructure through version-controlled automation.
