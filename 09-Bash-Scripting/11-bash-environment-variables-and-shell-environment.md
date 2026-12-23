
# Bash Environment Variables and Shell Environment

## 1. Introduction to Environment Variables

An environment variable is a named value that provides information or configuration to a process.

Linux applications and scripts use environment variables to access configuration without hardcoding values inside the application.

Examples:

- `PATH` stores directories where the shell searches for commands.
- `HOME` stores the user's home directory.
- `USER` commonly identifies the current username.
- `DB_HOST` can store a database hostname.
- `APP_ENV` can identify an application environment.
- `PORT` can store an application port.

### Why Are Environment Variables Important in DevOps?

Environment variables are useful for:

- Configuring applications.
- Selecting development, staging, or production environments.
- Providing database connection details.
- Configuring application ports.
- Passing configuration to Docker containers.
- Configuring CI/CD pipelines.
- Managing application behavior without changing source code.
- Running the same application with different configurations.

Example:

```bash
export APP_ENV="production"

echo "$APP_ENV"
```

Output:

```text
production
```

The environment variable `APP_ENV` stores the value `production`.

---

# 2. Understanding Shell Variables

A shell variable is a named value available within the current shell.

Example:

```bash
#!/bin/bash

name="Alex"

echo "Name: $name"
```

Output:

```text
Name: Alex
```

Explanation:

- `name` is the variable name.
- `Alex` is its value.
- `$name` accesses the variable's value.

### Important Rules for Variable Assignment

Correct:

```bash
name="Alex"
```

Incorrect:

```bash
name = "Alex"
```

Do not put spaces around `=` when assigning a Bash variable.

### Accessing Variables

You can use either:

```bash
echo "$name"
```

or:

```bash
echo "${name}"
```

Both display the variable value.

Using braces is particularly useful when text appears immediately after a variable name.

Example:

```bash
environment="production"

echo "${environment}_server"
```

Output:

```text
production_server
```

Without braces, Bash may interpret the entire text as a different variable name.

### Naming Conventions

Common conventions:

- Use meaningful variable names.
- Use uppercase names for environment variables by convention.
- Use lowercase names for many local shell variables.
- Do not use spaces in variable names.
- Do not begin variable names with a number.

Examples:

```bash
APP_ENV="production"
DB_HOST="localhost"
server_name="web-server"
```

Uppercase and lowercase variable names are different in Bash.

For example, `APP_ENV` and `app_env` are separate variables.

---

# 3. Shell Variables vs Environment Variables

This is one of the most important concepts in Bash.

A shell variable belongs to the current shell.

An environment variable is exported so that child processes can inherit it.

### Example 1: Create a Shell Variable

```bash
#!/bin/bash

APP_ENV="production"

echo "$APP_ENV"
```

Output:

```text
production
```

The variable is available inside the current shell.

However, it is not automatically passed to child processes.

### Example 2: Create an Environment Variable

```bash
#!/bin/bash

export APP_ENV="production"

echo "$APP_ENV"
```

The `export` command marks the variable for inheritance by child processes.

### Main Difference

| Shell variable | Environment variable |
|---|---|
| Available in the current shell. | Available in the current shell and inherited by child processes. |
| Not automatically inherited by child processes. | Passed to child processes through their environment. |
| Can be created using `VAR=value`. | Can be created using `export VAR=value`. |

### Practical Example: Test Variable Inheritance

Create a parent script:

```bash
vi parent.sh
```

Add:

```bash
#!/bin/bash

APP_ENV="production"

bash child.sh
```

Create a child script:

```bash
vi child.sh
```

Add:

```bash
#!/bin/bash

echo "Environment: ${APP_ENV:-not available}"
```

Run:

```bash
bash parent.sh
```

Output:

```text
Environment: not available
```

Explanation:

- The parent script creates a normal shell variable.
- It starts another Bash process.
- The child process does not automatically inherit that unexported variable.

### Correct the Example Using export

Update `parent.sh`:

```bash
#!/bin/bash

export APP_ENV="production"

bash child.sh
```

Run:

```bash
bash parent.sh
```

Output:

```text
Environment: production
```

Now the child process inherits the exported variable.

This is how environment variables pass configuration between processes.

---

# 4. Using the export Command

The `export` command marks a shell variable for inheritance by child processes.

### Example 1: Create and Export a Variable

```bash
export APP_ENV="production"
```

Display it:

```bash
echo "$APP_ENV"
```

Output:

```text
production
```

### Example 2: Export an Existing Variable

You can assign a variable first and export it separately.

```bash
DB_HOST="localhost"

export DB_HOST
```

Both methods work.

### Example 3: Export Multiple Variables

```bash
export APP_ENV="production"
export DB_HOST="localhost"
export DB_PORT="3306"
```

Display:

```bash
echo "$APP_ENV"
echo "$DB_HOST"
echo "$DB_PORT"
```

### Example 4: Display Exported Variables

Use:

```bash
export -p
```

This displays variables marked for export in the current Bash shell.

You can also use:

```bash
printenv
```

This displays the current process environment.

### Important

`export` does not make a variable permanently available after you close the shell.

It normally affects the current shell and processes started from it.

For persistence, configure an appropriate shell startup file or service configuration.

---

# 5. Viewing Environment Variables

Linux provides several commands to inspect variables.

### 5.1 printenv

`printenv` displays environment variables.

Display all environment variables:

```bash
printenv
```

Display one variable:

```bash
printenv HOME
```

Example output:

```text
/home/ubuntu
```

Display multiple variables:

```bash
printenv HOME USER PATH
```

### 5.2 env

The `env` command displays the current environment.

```bash
env
```

Display a selected environment variable:

```bash
env | grep APP_ENV
```

Example output:

```text
APP_ENV=production
```

### 5.3 echo

Use `echo` to display an individual variable.

```bash
echo "$HOME"
echo "$USER"
echo "$PATH"
```

### 5.4 set

The `set` command displays shell variables, functions, and other shell state.

```bash
set
```

Important:

`set` displays more information than `printenv`.

It includes shell variables that may not be exported.

### 5.5 declare -p

Use:

```bash
declare -p APP_ENV
```

This displays the variable declaration and its attributes when the variable exists.

For example, an exported variable may be displayed with the `-x` attribute.

### Comparison

| Command | Purpose |
|---|---|
| `printenv` | Displays environment variables. |
| `env` | Displays or modifies the environment for a command. |
| `echo "$VAR"` | Displays one variable's value. |
| `set` | Displays shell variables, functions, and shell state. |
| `export -p` | Displays exported variables in the current Bash shell. |
| `declare -p VAR` | Displays a variable's declaration and attributes. |

---

# 6. Setting Environment Variables Temporarily

Environment variables created in a terminal session are normally available only during that shell session and its child processes.

Example:

```bash
export APP_ENV="development"
```

Check:

```bash
echo "$APP_ENV"
```

Output:

```text
development
```

Close the shell and open a new session.

The variable will not automatically be available unless it is configured persistently.

### Example: Set a Variable for One Command Only

You can provide an environment variable for a single command.

Syntax:

```bash
VAR=value command
```

Example:

```bash
APP_ENV=production bash -c 'echo "$APP_ENV"'
```

Output:

```text
production
```

Explanation:

- `APP_ENV=production` sets the environment for the command.
- `bash -c` starts Bash and executes the supplied command.
- The child Bash process receives `APP_ENV`.

Check the current shell afterward:

```bash
echo "${APP_ENV:-not set}"
```

The variable was not permanently added to the current shell.

### Practical Example: Run an Application With a Different Environment

```bash
APP_ENV=staging python3 app.py
```

The Python application receives `APP_ENV=staging` for that execution.

This is useful when the same application needs different configurations.

---

# 7. Removing Environment Variables

Use `unset` to remove a variable from the current shell.

### Example

```bash
export APP_ENV="production"

echo "$APP_ENV"
```

Output:

```text
production
```

Remove the variable:

```bash
unset APP_ENV
```

Check:

```bash
echo "${APP_ENV:-not set}"
```

Output:

```text
not set
```

### Important

`unset` removes the variable from the current shell.

It does not remove a variable from an already-running child process.

### Example: Unset a Variable in a Script

```bash
#!/bin/bash

export DB_HOST="localhost"

echo "Before unset: $DB_HOST"

unset DB_HOST

echo "After unset: ${DB_HOST:-not set}"
```

Output:

```text
Before unset: localhost
After unset: not set
```

---

# 8. Understanding the PATH Environment Variable

`PATH` is one of the most important Linux environment variables.

It contains a list of directories where the shell searches for executable commands.

### Example

Display PATH:

```bash
echo "$PATH"
```

Example output:

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

The colon `:` separates directories.

When you type a command such as:

```bash
ls
```

The shell searches the directories listed in `PATH` to find the executable.

### 8.1 Understand PATH Directories

Example:

```text
/usr/local/bin:/usr/bin:/bin
```

The shell searches:

1. `/usr/local/bin`
2. `/usr/bin`
3. `/bin`

The order matters. If multiple executable files have the same name, the first matching command found is normally used.

### 8.2 Check Where a Command Is Located

Use:

```bash
command -v python3
```

Example output:

```text
/usr/bin/python3
```

You can also use:

```bash
which python3
```

However, `command -v` is generally preferred in shell scripts because it is a shell builtin.

### 8.3 Display All Matching Commands

Use:

```bash
type -a python3
```

This can show aliases, functions, builtins, and executable locations depending on the command.

### 8.4 Add a Directory to PATH Temporarily

Example:

```bash
export PATH="$HOME/bin:$PATH"
```

Explanation:

- `$HOME/bin` is added to the beginning of PATH.
- The existing PATH is preserved.
- The shell can now search `$HOME/bin` for commands.

Create the directory if it does not exist:

```bash
mkdir -p "$HOME/bin"
```

### 8.5 Check Whether a Directory Is in PATH

```bash
echo "$PATH" | tr ':' '\n'
```

Output example:

```text
/usr/local/sbin
/usr/local/bin
/usr/sbin
/usr/bin
/sbin
/bin
/home/ubuntu/bin
```

`tr` replaces each colon with a newline.

### 8.6 Add a Directory to PATH Without Duplicating It

For a simple Bash setup:

```bash
if [[ ":$PATH:" != *":$HOME/bin:"* ]]
then
    export PATH="$HOME/bin:$PATH"
fi
```

This checks whether the directory is already present before adding it.

### 8.7 Refresh Command Lookup

Bash may remember the location of previously executed commands.

Use:

```bash
hash -r
```

This clears Bash's remembered command locations.

It can be useful after changing PATH or installing a command in a new location.

### Important PATH Security

Avoid adding untrusted or user-writable directories to PATH without understanding the security impact.

For example, placing `.` at the beginning of PATH may allow a malicious executable in the current directory to run when you enter a command.

Prefer trusted directories with appropriate ownership and permissions.

Never overwrite the existing PATH without a specific reason.

---

# 9. Common Linux Environment Variables

Linux and Bash provide several commonly used environment variables.

| Variable | Purpose |
|---|---|
| `HOME` | Current user's home directory. |
| `USER` | Commonly identifies the current username. |
| `LOGNAME` | Commonly identifies the login name. |
| `SHELL` | Usually identifies the user's configured login shell. |
| `PATH` | Directories searched for executable commands. |
| `PWD` | Current working directory. |
| `OLDPWD` | Previous working directory, when available. |
| `TERM` | Terminal type information. |
| `LANG` | Default locale setting. |
| `LC_ALL` | Overrides other locale category settings. |
| `EDITOR` | Preferred editor used by some programs. |
| `TMPDIR` | Temporary directory setting used by some programs. |

Not every variable is guaranteed to be set in every environment.

### Example 1: Check Home Directory

```bash
echo "$HOME"
```

Example output:

```text
/home/ubuntu
```

### Example 2: Check Username

```bash
echo "$USER"
```

Example output:

```text
ubuntu
```

### Example 3: Check Current Working Directory

```bash
echo "$PWD"
```

Example output:

```text
/home/ubuntu
```

You can also use:

```bash
pwd
```

### Example 4: Check Shell Information

```bash
echo "$SHELL"
```

Example output:

```text
/bin/bash
```

`SHELL` normally represents the configured login shell. It does not necessarily identify the shell process currently executing a script.

### Example 5: Check Locale

```bash
echo "$LANG"
```

Example output:

```text
en_US.UTF-8
```

The actual locale depends on system configuration.

---

# 10. Persistent Environment Variables

A variable created with `export` normally lasts only for the current shell session.

To make an environment variable available in future login sessions, configure an appropriate startup file.

The correct file depends on the shell and how the session is started.

### Common Bash Startup Files

| File | Common purpose |
|---|---|
| `/etc/profile` | System-wide login shell configuration. |
| `/etc/profile.d/*.sh` | System-wide scripts commonly loaded by `/etc/profile`. |
| `~/.profile` | User login shell configuration. |
| `~/.bash_profile` | User-specific Bash login configuration, when present. |
| `~/.bash_login` | Alternative Bash login configuration, when present. |
| `~/.bashrc` | User-specific interactive non-login Bash configuration. |

### Important Bash Startup Behavior

For an interactive login Bash shell, Bash reads the first available file in this order:

1. `~/.bash_profile`
2. `~/.bash_login`
3. `~/.profile`

For an interactive non-login Bash shell, Bash reads:

```text
~/.bashrc
```

On typical Ubuntu installations, `~/.profile` may load `~/.bashrc` for interactive sessions.

Non-interactive Bash scripts do not normally read `~/.bashrc` automatically.

### 10.1 Set a Variable in ~/.profile

Open the file:

```bash
vi ~/.profile
```

Add:

```bash
export APP_ENV="development"
export DB_HOST="localhost"
```

Save the file.

These settings are intended for future login sessions.

To apply the changes to the current shell immediately:

```bash
source ~/.profile
```

Check:

```bash
echo "$APP_ENV"
echo "$DB_HOST"
```

Example output:

```text
development
localhost
```

### 10.2 Set an Interactive Shell Variable in ~/.bashrc

Open:

```bash
vi ~/.bashrc
```

Add:

```bash
export APP_ENV="development"
```

Save the file.

Apply it to the current interactive shell:

```bash
source ~/.bashrc
```

Check:

```bash
echo "$APP_ENV"
```

### 10.3 Verify Which Startup Files Exist

Use:

```bash
ls -la ~
```

This displays hidden files in your home directory.

Check the specific files:

```bash
ls -l ~/.profile ~/.bashrc ~/.bash_profile ~/.bash_login 2>/dev/null
```

A missing file is not necessarily a problem.

### Important

Do not add the same configuration to multiple startup files without understanding their loading behavior.

Otherwise, values may be defined or overwritten more than once.

---

# 11. Environment Variables for Bash Scripts

Scripts often use environment variables to receive configuration.

This makes scripts reusable across environments.

### Example 1: Read an Environment Variable

```bash
#!/bin/bash

echo "Application environment: $APP_ENV"
echo "Database host: $DB_HOST"
```

Run:

```bash
export APP_ENV="production"
export DB_HOST="localhost"

bash app-config.sh
```

Output:

```text
Application environment: production
Database host: localhost
```

### Example 2: Use Default Values

Sometimes a variable may not be defined.

Use parameter expansion:

```bash
#!/bin/bash

APP_ENV="${APP_ENV:-development}"
DB_PORT="${DB_PORT:-3306}"

echo "Environment: $APP_ENV"
echo "Database port: $DB_PORT"
```

Run:

```bash
bash app-config.sh
```

Output:

```text
Environment: development
Database port: 3306
```

If variables are provided:

```bash
APP_ENV=production DB_PORT=3307 bash app-config.sh
```

Output:

```text
Environment: production
Database port: 3307
```

### Example 3: Require a Variable

Use `${VARIABLE:?message}` when a configuration value is required.

```bash
#!/bin/bash

DB_HOST="${DB_HOST:?ERROR: DB_HOST is required}"

echo "Database host: $DB_HOST"
```

Run without DB_HOST:

```bash
bash app-config.sh
```

Bash reports an error and stops the script.

Run with DB_HOST:

```bash
DB_HOST="localhost" bash app-config.sh
```

Output:

```text
Database host: localhost
```

This checks whether the variable is configured. It does not check database connectivity.

### Useful Parameter Expansion

| Syntax | Meaning |
|---|---|
| `${VAR}` | Expands the variable. |
| `${VAR:-default}` | Uses a default if the variable is unset or empty. |
| `${VAR-default}` | Uses a default only if the variable is unset. |
| `${VAR:?message}` | Reports an error if the variable is unset or empty. |
| `${VAR?message}` | Reports an error if the variable is unset. |
| `${VAR:+value}` | Uses `value` when the variable is set and non-empty. |

---

# 12. Environment Variables and Application Configuration

Environment variables are commonly used by applications to separate configuration from application code.

For example, an application may need:

```text
APP_ENV=production
DB_HOST=mysql
DB_PORT=3306
APP_PORT=8000
```

The application reads these values during startup.

### Example: Basic Bash Application Configuration

Create:

```bash
vi app-config.sh
```

Add:

```bash
#!/bin/bash

APP_ENV="${APP_ENV:-development}"
DB_HOST="${DB_HOST:-localhost}"
DB_PORT="${DB_PORT:-3306}"
APP_PORT="${APP_PORT:-8000}"

echo "Application Configuration"
echo "--------------------------"
echo "Environment: $APP_ENV"
echo "Database Host: $DB_HOST"
echo "Database Port: $DB_PORT"
echo "Application Port: $APP_PORT"
```

Run:

```bash
bash app-config.sh
```

Output:

```text
Application Configuration
--------------------------
Environment: development
Database Host: localhost
Database Port: 3306
Application Port: 8000
```

Run with production configuration:

```bash
APP_ENV=production DB_HOST=database APP_PORT=8080 bash app-config.sh
```

Output:

```text
Application Configuration
--------------------------
Environment: production
Database Host: database
Database Port: 3306
Application Port: 8080
```

Explanation:

- The script uses default values when variables are not supplied.
- Values supplied before the command are passed to that command.
- The same script can work with different environments.

### Important: Configuration Values Are Not Proof of Connectivity

For example:

```bash
DB_HOST="mysql"
```

This only sets a hostname value.

It does not prove that:

- A MySQL server exists.
- DNS resolution works.
- The database is listening.
- Network connectivity is available.
- Authentication succeeds.

Those checks require separate troubleshooting steps.

---

# 13. Environment Variables With Docker

Docker containers can receive environment variables when they are created.

These variables can configure applications running inside containers.

### Example 1: Pass an Environment Variable to a Container

```bash
docker run --rm \
    -e APP_ENV=development \
    ubuntu:latest \
    bash -c 'echo "$APP_ENV"'
```

Output:

```text
development
```

Explanation:

- `docker run` creates and runs a container.
- `--rm` removes the container after it exits.
- `-e` passes an environment variable.
- `ubuntu:latest` is the example image.
- `bash -c` executes the supplied command inside the container.

This is a temporary demonstration container. Docker must be installed, and the image must be available locally or downloadable.

### Example 2: Pass Multiple Environment Variables

```bash
docker run --rm \
    -e APP_ENV=production \
    -e APP_PORT=8000 \
    ubuntu:latest \
    bash -c 'echo "$APP_ENV:$APP_PORT"'
```

Output:

```text
production:8000
```

### Example 3: Environment Variables in Docker Compose

A basic Compose example:

```yaml
services:
  app:
    image: my-app:latest
    environment:
      APP_ENV: production
      DB_HOST: mysql
      DB_PORT: "3306"
```

Explanation:

- `environment` defines variables for the container.
- `APP_ENV` identifies the application environment.
- `DB_HOST` contains the database hostname.
- `DB_PORT` contains the database port.

The value `mysql` is an example Compose service hostname. It is appropriate when the application and database services share a suitable Compose network and the database service is named `mysql`.

### Example 4: Use an Environment File With Docker Compose

Create a file named `.env`:

```text
APP_ENV=production
DB_HOST=mysql
DB_PORT=3306
```

Compose can use these values for variable substitution in its configuration.

Example `compose.yaml`:

```yaml
services:
  app:
    image: my-app:latest
    environment:
      APP_ENV: ${APP_ENV}
      DB_HOST: ${DB_HOST}
      DB_PORT: ${DB_PORT}
```

Important distinction:

- A Compose `.env` file is commonly used for variable substitution in the Compose configuration.
- It does not automatically mean every variable is passed into every container.
- The `environment` section explicitly passes the selected values into the container.

Do not commit real passwords, private keys, or access tokens to GitHub.

---

# 14. Environment Variables in CI/CD Pipelines

CI/CD tools commonly use environment variables to provide build and deployment configuration.

For example, a pipeline may provide:

```text
APP_ENV=staging
APP_PORT=8000
```

A Bash script can read them:

```bash
#!/bin/bash

echo "Environment: $APP_ENV"
echo "Application port: $APP_PORT"
```

This allows the same script to be reused by different pipeline stages.

### Example: Validate Pipeline Configuration

```bash
#!/bin/bash

APP_ENV="${APP_ENV:?ERROR: APP_ENV is required}"
APP_PORT="${APP_PORT:?ERROR: APP_PORT is required}"

case "$APP_ENV" in
    development|staging|production)
        echo "Environment accepted: $APP_ENV"
        ;;
    *)
        echo "ERROR: Invalid environment."
        exit 1
        ;;
esac

if [[ ! "$APP_PORT" =~ ^[0-9]+$ ]]
then
    echo "ERROR: APP_PORT must contain only digits."
    exit 1
fi

if (( APP_PORT < 1 || APP_PORT > 65535 ))
then
    echo "ERROR: APP_PORT is outside the valid range."
    exit 1
fi

echo "Configuration validation successful."
```

Example execution:

```bash
APP_ENV=staging APP_PORT=8000 bash validate-config.sh
```

Output:

```text
Environment accepted: staging
Configuration validation successful.
```

This script validates configuration values. It does not deploy an application or check whether the port is available.

---

# 15. Environment Variables and Sensitive Information

Environment variables are convenient for configuration, but they are not a complete secrets-management solution.

Examples of sensitive values include:

- Database passwords.
- API tokens.
- Cloud access keys.
- Private credentials.
- Application signing keys.

### Important Security Considerations

1. Avoid hardcoding passwords and access tokens inside scripts.
2. Do not commit secrets to GitHub.
3. Do not print secrets using `echo` or debug commands.
4. Do not assume environment variables are hidden from other processes or privileged users.
5. Use an appropriate secret manager or CI/CD secret facility for sensitive credentials.
6. Restrict access to configuration files containing sensitive data.
7. Avoid placing secrets in command-line arguments because they may be exposed through process listings or logs.

### Example: Do Not Print a Secret

Avoid:

```bash
echo "$DB_PASSWORD"
```

Better:

```bash
if [ -n "${DB_PASSWORD:-}" ]
then
    echo "Database password is configured."
else
    echo "Database password is not configured."
fi
```

This checks whether a value is present without displaying it.

### Example: Use a Secret Through an Environment Variable

```bash
#!/bin/bash

DB_PASSWORD="${DB_PASSWORD:?ERROR: DB_PASSWORD is required}"

echo "Database password is configured."
```

The script does not display the password.

This is a basic example, not a recommendation to use environment variables as the only protection for production secrets.

---

# 16. Understanding Environment Configuration Files

Different Linux components use different configuration files.

Do not assume every file containing environment variables is a Bash script.

### Common Examples

| File | Purpose |
|---|---|
| `~/.profile` | User login shell configuration. |
| `~/.bashrc` | Interactive non-login Bash configuration. |
| `/etc/profile` | System-wide login shell configuration. |
| `/etc/environment` | System-wide environment assignments commonly read through PAM. |
| `/etc/profile.d/*.sh` | Additional system-wide shell profile scripts. |
| `.env` | Common application or Compose configuration file. |
| systemd `EnvironmentFile=` file | Environment settings supplied to a systemd service. |

### Important Difference: /etc/environment

A common example:

```text
APP_ENV=production
```

`/etc/environment` is not a Bash script.

Do not use Bash commands such as:

```bash
export APP_ENV=production
```

inside this file.

It is generally read through PAM when a new login session is created.

Changes normally apply to new login sessions, not automatically to existing sessions.

### Important Difference: .env Files

A `.env` file is commonly used by applications and tools.

However, there is no single universal `.env` format.

For example:

```text
APP_ENV=production
DB_HOST=localhost
```

Some tools support additional syntax, quoting rules, comments, or variable substitution.

Do not automatically assume you can safely load any `.env` file using:

```bash
source .env
```

`source` executes a shell file. Only source files you trust and know contain valid Bash-compatible syntax.

### Important Difference: systemd EnvironmentFile

A systemd service can receive environment variables through an `EnvironmentFile=` setting.

Example service configuration:

```ini
[Service]
EnvironmentFile=/etc/my-app/app.env
ExecStart=/usr/bin/python3 /opt/my-app/app.py
```

The referenced file provides environment settings to the service.

Systemd's environment-file syntax is not a complete Bash script. Do not assume that shell commands, command substitutions, or `export` statements will work there.

---

# 17. Practical Exercises

Complete these exercises in your Ubuntu environment.

## Exercise 1: Create a Shell Variable

Requirements:

- Create a variable named `APP_ENV`.
- Store `development`.
- Display the value.
- Change the value to `production`.
- Display it again.

## Exercise 2: Export an Environment Variable

Requirements:

- Create a variable named `DB_HOST`.
- Export it.
- Display its value.
- Check whether it appears in `printenv`.

## Exercise 3: Understand Variable Inheritance

Create two files:

```text
parent.sh
child.sh
```

Requirements:

- Create an unexported variable in `parent.sh`.
- Run `child.sh` from the parent.
- Check whether the child receives the variable.
- Export the variable.
- Run the child script again.
- Explain the difference.

## Exercise 4: Display Environment Variables

Run:

```bash
printenv
```

Requirements:

- Find `HOME`.
- Find `USER`.
- Find `PATH`.
- Find `SHELL`.
- Display each variable separately.

## Exercise 5: Use env

Requirements:

- Display the current environment using `env`.
- Search for `HOME` using `grep`.
- Run a command with a temporary `APP_ENV` value.
- Check whether that temporary variable remains in your current shell.

## Exercise 6: Remove an Environment Variable

Requirements:

- Export `APP_ENV=production`.
- Display the variable.
- Remove it using `unset`.
- Confirm that it is no longer set.

## Exercise 7: Understand PATH

Requirements:

- Display the current PATH.
- Split PATH into separate lines using `tr`.
- Check where `python3` is located using `command -v`.
- Display all known locations or command definitions using `type -a`.
- Explain why PATH contains multiple directories.

## Exercise 8: Add a Directory to PATH

Requirements:

- Create `$HOME/bin`.
- Add it to the beginning of PATH.
- Display the updated PATH.
- Verify that the directory is present.
- Do not overwrite the existing PATH.

## Exercise 9: Use Default Values

Create a script that uses:

```bash
APP_ENV="${APP_ENV:-development}"
DB_PORT="${DB_PORT:-3306}"
```

Requirements:

- Run without environment variables.
- Run with `APP_ENV=production`.
- Run with both variables supplied.
- Compare the output.

## Exercise 10: Require an Environment Variable

Create a script that requires:

```text
DB_HOST
```

Requirements:

- Use `${DB_HOST:?message}`.
- Run without DB_HOST.
- Run with DB_HOST configured.
- Explain the result.

## Exercise 11: Configure a Persistent User Variable

Requirements:

- Inspect `~/.profile`.
- Add a harmless variable such as `APP_ENV=development`.
- Apply it using `source`.
- Open a new login session and verify the variable.
- Do not overwrite existing profile configuration.

## Exercise 12: Build an Application Configuration Script

Create:

```text
app-config.sh
```

Requirements:

- Read `APP_ENV`.
- Read `DB_HOST`.
- Read `DB_PORT`.
- Read `APP_PORT`.
- Provide sensible default values.
- Display the configuration.
- Validate the environment name.
- Validate that port values contain valid numbers in the range 1–65535.
- Do not display passwords or other secrets.

Example:

```bash
APP_ENV=production \
DB_HOST=mysql \
DB_PORT=3306 \
APP_PORT=8000 \
bash app-config.sh
```

## Exercise 13: Use Docker Environment Variables

Run a temporary container using an available Ubuntu image.

Requirements:

- Pass `APP_ENV=development` using `-e`.
- Display the value inside the container.
- Pass a second variable such as `APP_PORT`.
- Explain how the container receives environment variables.

Do not change or restart existing application containers.

## Exercise 14: Build a DevOps Configuration Validation Script

Create:

```text
validate-environment.sh
```

Requirements:

- Require `APP_ENV`.
- Require `DB_HOST`.
- Allow `DB_PORT` to default to `3306`.
- Validate the environment name.
- Validate the database port.
- Display whether each required value is configured.
- Exit with a non-zero status if configuration is invalid.
- Do not print sensitive values.

---

# 18. Common Environment Variable Mistakes

## Mistake 1: Using Spaces Around Assignment

Incorrect:

```bash
APP_ENV = production
```

Correct:

```bash
APP_ENV="production"
```

Bash does not allow spaces around the assignment operator in a variable assignment.

## Mistake 2: Forgetting export

Example:

```bash
APP_ENV="production"
bash child.sh
```

The variable is not automatically inherited by the child process.

Correct:

```bash
export APP_ENV="production"
bash child.sh
```

## Mistake 3: Overwriting PATH

Dangerous:

```bash
export PATH="/home/ubuntu/bin"
```

This removes the existing directories from PATH.

The shell may no longer find standard commands.

Better:

```bash
export PATH="$HOME/bin:$PATH"
```

This adds a directory while preserving the existing PATH.

## Mistake 4: Expecting Temporary Variables to Be Persistent

Example:

```bash
export APP_ENV="production"
```

This does not automatically save the variable for future login sessions.

Use an appropriate startup file when persistence is required.

## Mistake 5: Confusing Shell Variables and Environment Variables

A variable created without `export` is not automatically inherited by child processes.

Use:

```bash
export APP_ENV="production"
```

when a child process needs it.

## Mistake 6: Assuming /etc/environment Is a Bash Script

Do not place shell commands or `export` statements in `/etc/environment`.

Use the syntax supported by that configuration file.

## Mistake 7: Assuming All .env Files Can Be Sourced

Different tools may use different `.env` file formats.

Only use `source` for trusted, valid shell-compatible files.

## Mistake 8: Printing Secrets

Avoid:

```bash
echo "$DB_PASSWORD"
```

This exposes sensitive information in terminal output and potentially logs.

Check only whether the variable is configured when that is all you need.

---

# 19. Useful Environment Variable Commands

| Command / Syntax | Purpose |
|---|---|
| `VAR=value` | Creates or updates a shell variable. |
| `export VAR=value` | Creates and exports a variable. |
| `export VAR` | Exports an existing shell variable. |
| `printenv` | Displays environment variables. |
| `env` | Displays or modifies a command's environment. |
| `set` | Displays shell variables, functions, and shell state. |
| `export -p` | Displays exported variables in Bash. |
| `declare -p VAR` | Displays a variable declaration. |
| `unset VAR` | Removes a variable from the current shell. |
| `echo "$VAR"` | Displays a variable's value. |
| `command -v command` | Checks command availability. |
| `type -a command` | Displays how a command is interpreted or located. |
| `echo "$PATH"` | Displays the PATH variable. |
| `export PATH="$HOME/bin:$PATH"` | Adds a directory to PATH. |
| `hash -r` | Clears Bash's remembered command locations. |
| `source ~/.profile` | Reads a profile file into the current shell. |
| `source ~/.bashrc` | Reads Bash interactive configuration into the current shell. |
| `VAR=value command` | Runs a command with a temporary environment value. |

---

# 20. Bash Environment Variables Interview Questions

### 1. What is an environment variable?

An environment variable is a named value provided to a process for configuration or runtime information.

### 2. What is the difference between a shell variable and an environment variable?

A shell variable belongs to the current shell.

An environment variable is exported so child processes can inherit it.

### 3. What is the purpose of export?

`export` marks a shell variable for inheritance by child processes.

### 4. What does printenv do?

It displays environment variables.

### 5. What does env do?

It displays the current environment or runs a command with a modified environment.

### 6. What is PATH?

PATH is an environment variable containing directories that the shell searches for executable commands.

### 7. What is the purpose of HOME?

It identifies the current user's home directory.

### 8. What is the purpose of USER?

It commonly identifies the current username.

### 9. How do you remove an environment variable?

```bash
unset APP_ENV
```

### 10. Are environment variables persistent?

Not automatically. Variables created in a shell session normally disappear when that session ends.

They can be configured persistently using suitable startup or service configuration files.

### 11. How do you set a variable for only one command?

```bash
APP_ENV=production bash app.sh
```

### 12. What is the difference between ~/.profile and ~/.bashrc?

`~/.profile` is commonly used for user login shell configuration.

`~/.bashrc` is used for interactive non-login Bash configuration.

### 13. What is /etc/environment?

It is a system-wide environment configuration file commonly read through PAM. It is not a Bash script.

### 14. What is the purpose of command -v?

It checks whether a command can be found by the shell.

### 15. Why should we avoid overwriting PATH?

Replacing PATH can remove standard command directories and make normal system commands unavailable.

### 16. How do environment variables help in DevOps?

They allow applications and automation scripts to receive configuration without hardcoding values.

### 17. Are environment variables suitable for storing secrets?

They can carry secrets, but they are not a complete secrets-management solution. Use appropriate secret-management facilities and restrict access.

### 18. How do you provide a default environment variable value?

```bash
APP_ENV="${APP_ENV:-development}"
```

### 19. How can a child process access an environment variable?

The parent process must export the variable before starting the child process.

### 20. Does setting DB_HOST prove that the database is reachable?

No. It only sets a configuration value. Network connectivity and database availability must be checked separately.

---

# 21. Important Points to Remember

- Shell variables are available in the current shell.
- Environment variables are exported for child processes.
- Use `export` to export a variable.
- Use `printenv` to display environment variables.
- Use `env` to inspect or modify a command's environment.
- Use `unset` to remove a variable from the current shell.
- PATH contains directories searched for executable commands.
- Use `command -v` to check command availability.
- Preserve the existing PATH when adding directories.
- Use `${VAR:-default}` to provide a default value.
- Use `${VAR:?message}` to require a configuration value.
- Use appropriate startup files for persistent user configuration.
- Understand the difference between login and interactive non-login shells.
- `/etc/environment` is not a Bash script.
- `.env` formats depend on the tool that reads them.
- Docker can pass environment variables to containers.
- CI/CD pipelines commonly provide application configuration through environment variables.
- Do not expose secrets in terminal output or logs.
- Environment variables provide configuration; they do not prove that a service is available.

---

## Next Topic

**Bash Shell Configuration and Startup Files**

You will learn:

- What is a login shell?
- What is an interactive shell?
- What is a non-interactive shell?
- Bash startup file execution order.
- Understanding `/etc/profile` and `~/.profile`.
- Understanding `~/.bashrc`.
- Using `/etc/profile.d/`.
- Aliases and shell functions.
- Configuring environment variables.
- Troubleshooting shell startup issues.
- Practical Ubuntu examples.
