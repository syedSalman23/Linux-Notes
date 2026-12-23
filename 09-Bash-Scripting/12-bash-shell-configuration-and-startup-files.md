
# Bash Shell Configuration and Startup Files

## 1. Introduction to Shell Configuration

Shell configuration means customizing how a Linux shell behaves.

We can configure a shell to:

- Set environment variables.
- Define aliases.
- Create reusable shell functions.
- Configure the PATH variable.
- Set default editors.
- Customize the command prompt.
- Load useful shell settings.
- Configure command history.

Bash uses startup files to load configuration when a shell starts.

Understanding these files is important because different types of shells read different configuration files.

### Why Is Shell Configuration Important in DevOps?

A DevOps engineer may need to:

- Configure environment variables.
- Set paths for development tools.
- Create aliases for frequently used commands.
- Configure command-line utilities.
- Troubleshoot environment differences between terminal sessions and scripts.
- Understand why a command works interactively but fails in automation.

For example, you may add a directory to PATH in `~/.bashrc`.

The command may work in your interactive terminal but fail when executed by a system service or another non-interactive process.

Understanding shell startup behavior helps identify these problems.

---

# 2. What Is a Login Shell?

A login shell is a shell started as part of a login session.

Examples include:

- Logging in through a Linux console.
- Connecting to a server through SSH.
- Starting Bash explicitly as a login shell.

A login shell reads login configuration files.

For Bash, the main login startup files are:

```text
/etc/profile
~/.bash_profile
~/.bash_login
~/.profile
```

The exact file used depends on the user's configuration.

### Example: Start a Login Bash Shell

Run:

```bash
bash --login
```

This starts a login Bash shell.

Check whether the current Bash shell is a login shell:

```bash
shopt -q login_shell && echo "Login shell" || echo "Not a login shell"
```

Output for a login shell:

```text
Login shell
```

Exit the new shell:

```bash
exit
```

### Important

A shell being a login shell does not automatically mean it is interactive.

Login and interactive are two separate shell properties.

A shell can be:

- Interactive login.
- Interactive non-login.
- Non-interactive login.
- Non-interactive non-login.

---

# 3. What Is an Interactive Shell?

An interactive shell is a shell that allows the user to enter commands directly.

For example, when you open an Ubuntu terminal and type:

```bash
pwd
```

You are normally working in an interactive shell.

Interactive shells generally support:

- Command history.
- Command editing.
- Aliases.
- Interactive prompts.
- Tab completion.

### Check Whether Bash Is Interactive

Run:

```bash
echo "$-"
```

Example output:

```text
himBHs
```

The exact output depends on the shell configuration.

If the output contains the letter `i`, Bash is interactive.

You can check it using:

```bash
case "$-" in
    *i*)
        echo "Interactive shell"
        ;;
    *)
        echo "Non-interactive shell"
        ;;
esac
```

### Start an Interactive Bash Shell

```bash
bash -i
```

This starts an interactive Bash shell.

Check:

```bash
echo "$-"
```

The output should contain `i`.

Exit:

```bash
exit
```

---

# 4. What Is a Non-Interactive Shell?

A non-interactive shell does not accept commands from the user through an interactive command prompt.

It is commonly used to execute scripts or commands automatically.

Examples:

```bash
bash script.sh
```

```bash
bash -c 'echo "Hello Linux"'
```

A non-interactive shell is commonly used in:

- Bash scripts.
- CI/CD pipelines.
- Automation tools.
- Scheduled jobs.
- Other applications that execute shell commands.

### Example: Execute a Command Using bash -c

```bash
bash -c 'echo "Running in a non-interactive shell"'
```

Output:

```text
Running in a non-interactive shell
```

### Check Whether the Shell Is Interactive

```bash
case "$-" in
    *i*)
        echo "Interactive"
        ;;
    *)
        echo "Non-interactive"
        ;;
esac
```

When executed through `bash -c`, it normally displays:

```text
Non-interactive
```

### Important DevOps Point

Do not assume that a script will automatically load your interactive terminal configuration.

For example, a variable defined only in `~/.bashrc` may not be available to a non-interactive script started by another process.

A script should explicitly receive its required configuration.

---

# 5. Difference Between Login and Interactive Shells

These terms describe different things.

| Login shell | Interactive shell |
|---|---|
| Started as a login shell. | Started for direct user interaction. |
| Reads login startup configuration. | Reads interactive shell configuration. |
| Can be interactive or non-interactive. | Can be a login or non-login shell. |
| Commonly used during SSH login. | Commonly used in terminal sessions. |

### Four Possible Combinations

| Shell type | Login? | Interactive? |
|---|---|---|
| Interactive login | Yes | Yes |
| Interactive non-login | No | Yes |
| Non-interactive login | Yes | No |
| Non-interactive non-login | No | No |

### Example Commands

Start an interactive non-login shell:

```bash
bash -i
```

Start a login shell:

```bash
bash --login
```

Start an interactive login shell:

```bash
bash --login -i
```

Start a non-interactive shell:

```bash
bash -c 'echo "Hello"'
```

These examples are useful for understanding which startup configuration applies.

---

# 6. Understanding Bash Startup Files

Bash uses different startup files depending on how it is started.

Important startup files include:

| File | Purpose |
|---|---|
| `/etc/profile` | System-wide login shell configuration. |
| `/etc/profile.d/*.sh` | Additional system-wide shell configuration scripts commonly loaded by `/etc/profile`. |
| `~/.bash_profile` | User-specific Bash login configuration. |
| `~/.bash_login` | Alternative user-specific login configuration. |
| `~/.profile` | User login configuration, often used when Bash-specific files are absent. |
| `~/.bashrc` | User-specific interactive non-login Bash configuration. |
| `/etc/bash.bashrc` | System-wide interactive Bash configuration on many Debian-based systems, including Ubuntu. |
| `BASH_ENV` | File used by non-interactive Bash shells when this variable is set. |

The `~` symbol represents the current user's home directory.

For example:

```text
~/.bashrc
```

For the user `ubuntu`, this normally refers to:

```text
/home/ubuntu/.bashrc
```

---

# 7. Bash Login Startup File Execution Order

When Bash starts as an interactive login shell, it reads:

1. `/etc/profile`
2. The first readable file from this list:
   - `~/.bash_profile`
   - `~/.bash_login`
   - `~/.profile`

Important: Bash reads only the first available user login file from this list.

It does not automatically read all three.

### Example

Suppose your home directory contains:

```text
~/.bash_profile
~/.bash_login
~/.profile
```

Bash reads `~/.bash_profile` first.

It does not automatically continue to `~/.bash_login` or `~/.profile`.

### Why Is This Important?

On Ubuntu, many users configure environment variables in:

```text
~/.profile
```

But if you create a `~/.bash_profile`, Bash may stop reading `~/.profile` automatically.

As a result, existing configuration may no longer load unless you explicitly connect the files.

### Example: Use .bash_profile to Load .profile

A simple Bash login configuration can contain:

```bash
if [ -f "$HOME/.profile" ]; then
    . "$HOME/.profile"
fi
```

The dot (`.`) command reads the file into the current shell.

This is an example of explicitly loading another startup file.

Do not add this blindly if your existing `.bash_profile` already has appropriate configuration.

---

# 8. Understanding /etc/profile

`/etc/profile` is a system-wide login shell configuration file.

It is used to configure login environments for users.

Common configuration includes:

- System-wide environment variables.
- Default PATH settings.
- Locale settings.
- Loading additional shell configuration.

Check the file:

```bash
cat /etc/profile
```

View it page by page:

```bash
less /etc/profile
```

### Common Ubuntu Behavior

Ubuntu's `/etc/profile` commonly processes scripts under:

```text
/etc/profile.d/
```

These scripts provide additional system-wide shell configuration.

For example:

```bash
ls -l /etc/profile.d/
```

You may see files such as:

```text
locale.sh
```

The exact files depend on your installation.

### Important

`/etc/profile` affects login shell configuration.

Do not assume every Bash script reads this file.

For system-wide changes, consider the impact on all users before modifying it.

---

# 9. Understanding /etc/profile.d/

The `/etc/profile.d/` directory commonly contains additional system-wide shell configuration scripts.

Instead of placing every configuration setting directly inside `/etc/profile`, distributions can keep separate scripts in this directory.

Example structure:

```text
/etc/profile
/etc/profile.d/
    ├── locale.sh
    ├── custom-path.sh
    └── application.sh
```

This is an illustrative structure. Actual files vary between systems.

### Example: View the Directory

```bash
ls -l /etc/profile.d/
```

### Example: Create a System-Wide Environment Configuration

Suppose an administrator wants to configure an application environment for login shells.

A file could contain:

```bash
export APP_ENV="production"
```

For example, the file might be:

```text
/etc/profile.d/application.sh
```

Then the login shell's profile configuration may load it.

### Important Security Considerations

- System-wide configuration can affect multiple users.
- Use appropriate administrator permissions when modifying system files.
- Do not place passwords or access tokens in readable system-wide files.
- Validate changes before applying them.
- Test the behavior in a separate login session.

For ordinary user-specific configuration, prefer files inside the user's home directory.

---

# 10. Understanding ~/.profile

`~/.profile` is a user-specific login configuration file.

On Ubuntu, it commonly contains environment configuration for login sessions.

Examples include:

- PATH configuration.
- Environment variables.
- Application-related environment settings.
- Commands needed during login.

Inspect the file:

```bash
cat ~/.profile
```

Open it:

```bash
vi ~/.profile
```

### Example: Add an Environment Variable

Add:

```bash
export APP_ENV="development"
```

Save the file.

Load the changes into the current shell:

```bash
source ~/.profile
```

Check:

```bash
echo "$APP_ENV"
```

Output:

```text
development
```

### Example: Add a Personal Directory to PATH

Add:

```bash
export PATH="$HOME/bin:$PATH"
```

This puts `$HOME/bin` at the beginning of PATH while preserving the existing directories.

Check:

```bash
echo "$PATH"
```

### Important

`~/.profile` is normally read by login shells.

It is not automatically read by every non-interactive Bash script.

Also, on typical Ubuntu installations, the default `~/.profile` may load `~/.bashrc` for interactive Bash sessions.

Inspect your own file rather than assuming every Ubuntu installation has identical configuration.

---

# 11. Understanding ~/.bashrc

`~/.bashrc` is the user's interactive non-login Bash configuration file.

It commonly contains:

- Aliases.
- Shell functions.
- Command prompt configuration.
- Interactive shell settings.
- Command history configuration.

Inspect:

```bash
cat ~/.bashrc
```

Open:

```bash
vi ~/.bashrc
```

### Example 1: Add an Alias

Add:

```bash
alias ll='ls -lah'
```

Save the file.

Reload:

```bash
source ~/.bashrc
```

Now run:

```bash
ll
```

The alias expands to:

```bash
ls -lah
```

### Example 2: Create a Useful Alias

Add:

```bash
alias update-list='sudo apt update'
```

Reload:

```bash
source ~/.bashrc
```

Run:

```bash
update-list
```

This runs `sudo apt update`.

The alias itself does not automatically execute when the shell starts. It only defines a shortcut.

### Example 3: Add an Environment Variable

Add:

```bash
export APP_ENV="development"
```

Reload:

```bash
source ~/.bashrc
```

Check:

```bash
echo "$APP_ENV"
```

### Important

`~/.bashrc` is normally intended for interactive shells.

Do not depend on it for configuration required by:

- systemd services.
- Cron jobs.
- Non-interactive CI/CD scripts.
- Application processes started independently of your terminal.

Configure those processes through their own environment configuration mechanisms.

---

# 12. Understanding /etc/bash.bashrc

On Ubuntu and other Debian-based systems, `/etc/bash.bashrc` commonly provides system-wide configuration for interactive Bash shells.

It is separate from the Bash startup rules themselves.

The user's `~/.bashrc` commonly sources this system-wide file.

Inspect it:

```bash
cat /etc/bash.bashrc
```

Check whether the user's Bash configuration sources it:

```bash
grep -n "bash.bashrc" ~/.bashrc
```

The exact configuration can vary.

### Difference Between /etc/profile and /etc/bash.bashrc

| File | Common purpose |
|---|---|
| `/etc/profile` | System-wide login shell configuration. |
| `/etc/bash.bashrc` | System-wide interactive Bash configuration on Ubuntu and Debian-based systems. |

Do not assume `/etc/bash.bashrc` is a universal Bash startup file on every Linux distribution.

---

# 13. Understanding BASH_ENV

Non-interactive Bash shells do not normally read `~/.bashrc`.

However, when the `BASH_ENV` environment variable is set, Bash uses its value as the name of a file to read before executing a non-interactive script.

### Example

Create:

```bash
vi bash-env.sh
```

Add:

```bash
export SCRIPT_ENV="loaded-from-bash-env"
```

Now set BASH_ENV:

```bash
export BASH_ENV="$PWD/bash-env.sh"
```

Create another script:

```bash
vi check-env.sh
```

Add:

```bash
#!/bin/bash

echo "SCRIPT_ENV: ${SCRIPT_ENV:-not set}"
```

Run:

```bash
bash check-env.sh
```

Output:

```text
SCRIPT_ENV: loaded-from-bash-env
```

Explanation:

- `BASH_ENV` identifies the file Bash reads for non-interactive shell initialization.
- `bash check-env.sh` starts a non-interactive Bash shell.
- Bash reads the file specified by `BASH_ENV`.
- The variable becomes available to the script.

### Important Security Note

Only use trusted files for `BASH_ENV`.

A non-interactive script can execute commands contained in the referenced file during startup.

Also, do not assume every CI/CD tool or service preserves `BASH_ENV`. The environment depends on how the process is launched.

Remove the variable after the demonstration:

```bash
unset BASH_ENV
```

---

# 14. Aliases in Bash

An alias is a shortcut for a command or command sequence.

Aliases are commonly defined in `~/.bashrc`.

### Example 1: Create an Alias

```bash
alias ll='ls -lah'
```

Run:

```bash
ll
```

The shell expands the alias into the corresponding command.

### Example 2: Create Multiple Aliases

```bash
alias cls='clear'
alias ..='cd ..'
alias home='cd ~'
alias ports='ss -tuln'
```

These shortcuts can save typing in interactive terminals.

### Example 3: Display Existing Aliases

```bash
alias
```

Display one alias:

```bash
alias ll
```

### Example 4: Remove an Alias

```bash
unalias ll
```

Check:

```bash
alias ll
```

If the alias has been removed, Bash reports that it is not defined.

### Example 5: Make an Alias Persistent

Open:

```bash
vi ~/.bashrc
```

Add:

```bash
alias ll='ls -lah'
alias ports='ss -tuln'
alias ..='cd ..'
```

Reload:

```bash
source ~/.bashrc
```

### Important Alias Limitations

Aliases are mainly intended for interactive shell use.

They are not generally expanded in non-interactive shell scripts unless alias expansion is explicitly enabled.

For reusable logic in scripts, use functions instead of relying on aliases.

---

# 15. Shell Functions in Startup Files

A shell function is a reusable group of commands.

Functions can be loaded from startup files so that they are available in interactive terminal sessions.

### Example 1: Create a Function

Add this to `~/.bashrc`:

```bash
show_system_info() {
    echo "Hostname: $(hostname)"
    echo "User: $USER"
    echo "Current directory: $PWD"
}
```

Save and reload:

```bash
source ~/.bashrc
```

Run:

```bash
show_system_info
```

Example output:

```text
Hostname: ubuntu
User: ubuntu
Current directory: /home/ubuntu
```

The actual output depends on your system.

### Example 2: Create a Function With Arguments

Add:

```bash
check_path() {
    local path="$1"

    if [ -e "$path" ]
    then
        echo "Path exists: $path"
    else
        echo "Path does not exist: $path"
    fi
}
```

Reload:

```bash
source ~/.bashrc
```

Run:

```bash
check_path /etc/passwd
```

Output:

```text
Path exists: /etc/passwd
```

### Example 3: Create a Useful DevOps Function

Add:

```bash
check_service() {
    local service="$1"

    if [ -z "$service" ]
    then
        echo "Usage: check_service SERVICE_NAME"
        return 1
    fi

    if systemctl is-active --quiet "$service"
    then
        echo "$service is active."
    else
        echo "$service is not active."
        return 1
    fi
}
```

Reload:

```bash
source ~/.bashrc
```

Run:

```bash
check_service ssh
```

This function checks service status only. It does not start, stop, or restart a service.

### Important

Functions defined in `~/.bashrc` are normally available in interactive shells that read that file.

A separately started non-interactive script does not automatically inherit ordinary shell functions.

---

# 16. Command History Configuration

Bash keeps a history of commands entered in interactive sessions.

This is useful when repeatedly working with Linux commands.

### 16.1 Display Command History

```bash
history
```

### 16.2 Display the Last Ten Commands

```bash
history 10
```

### 16.3 Search Command History

Press:

```text
CTRL + R
```

Then type part of a previous command.

Bash searches backward through command history.

### 16.4 Common History Variables

| Variable | Purpose |
|---|---|
| `HISTFILE` | History file location. |
| `HISTSIZE` | Maximum number of commands retained in the current shell's history list. |
| `HISTFILESIZE` | Maximum number of lines stored in the history file. |
| `HISTCONTROL` | Controls which commands are saved in history. |
| `HISTIGNORE` | Defines command patterns to exclude from history. |

### 16.5 Check History Configuration

```bash
echo "$HISTFILE"
echo "$HISTSIZE"
echo "$HISTFILESIZE"
echo "$HISTCONTROL"
```

The history file is commonly:

```text
~/.bash_history
```

### 16.6 Configure History Size

Add to `~/.bashrc`:

```bash
HISTSIZE=10000
HISTFILESIZE=20000
```

Reload:

```bash
source ~/.bashrc
```

This configures the history limits for the current interactive shell and future shells that read the file.

### 16.7 Ignore Consecutive Duplicate Commands

Add:

```bash
HISTCONTROL=ignoredups
```

This prevents consecutive duplicate commands from being added to history.

Another option is:

```bash
HISTCONTROL=ignoreboth
```

This combines ignoring consecutive duplicates and commands beginning with a space.

### Important Security Note

Do not treat shell history as a secure storage system.

Avoid typing passwords, tokens, or other secrets directly into commands because they may be stored in history or exposed elsewhere.

---

# 17. Understanding the Bash Prompt

The command prompt is the text displayed before you enter a command.

Example:

```text
ubuntu@ip-172-31-9-210:~$
```

This commonly includes:

- Username.
- Hostname.
- Current directory.
- Prompt symbol.

Bash uses the `PS1` variable to configure the primary interactive prompt.

### Common PS1 Escape Sequences

| Escape sequence | Meaning |
|---|---|
| `\u` | Current username. |
| `\h` | Short hostname. |
| `\H` | Full hostname. |
| `\w` | Current working directory. |
| `\W` | Current directory's basename. |
| `\d` | Date. |
| `\t` | Current time. |
| `\$` | Displays `$` for a normal user and `#` for root. |

### Example: Display a Simple Prompt

Run:

```bash
PS1='\u@\h:\w\$ '
```

The prompt changes to show the username, hostname, current directory, and prompt symbol.

This change applies only to the current shell unless saved in a startup file.

### Make the Prompt Persistent

Add this to `~/.bashrc`:

```bash
PS1='\u@\h:\w\$ '
```

Reload:

```bash
source ~/.bashrc
```

### Important

Be careful when modifying the prompt. Existing prompts may contain color codes and other settings.

Inspect the current value before replacing it:

```bash
echo "$PS1"
```

---

# 18. Bash Startup File Execution Summary

The following table summarizes common startup behavior.

| Bash invocation | Startup behavior |
|---|---|
| Interactive login Bash | Reads `/etc/profile`, then the first available user login file. |
| Interactive non-login Bash | Reads `~/.bashrc`. |
| Non-interactive Bash | Reads the file named by `BASH_ENV`, if set. |
| `bash -c 'command'` | Normally non-interactive; reads `BASH_ENV` if set. |
| `bash --login` | Starts as a login shell. |
| `bash -i` | Starts as an interactive shell. |
| `bash --login -i` | Starts as an interactive login shell. |

Important details:

- Interactive login shells read the login startup files.
- Interactive non-login shells read `~/.bashrc`.
- Non-interactive Bash uses `BASH_ENV` when configured.
- Bash invoked under the name `sh` follows different startup rules.
- Distributions may add system-specific configuration.

---

# 19. Common Shell Configuration Problems

## Problem 1: Environment Variable Not Available in a New Terminal

Possible reason:

The variable may have been defined only in the current shell.

Example:

```bash
export APP_ENV="production"
```

This does not automatically make the variable persistent.

For user login configuration, consider adding it to:

```text
~/.profile
```

For interactive non-login Bash configuration, consider:

```text
~/.bashrc
```

Choose the file based on how the environment needs to be available.

## Problem 2: Alias Works in Terminal but Not in Script

Possible reason:

Aliases are generally intended for interactive shells.

They are not normally expanded in non-interactive Bash scripts.

Instead of:

```bash
alias ll='ls -lah'
```

Use the full command in scripts:

```bash
ls -lah
```

For reusable logic, create a function inside the script or source a trusted function library.

## Problem 3: Command Works in Terminal but Fails in Automation

Possible reason:

The interactive terminal may have a different PATH or environment from the automation process.

Check PATH:

```bash
echo "$PATH"
```

Check the command location:

```bash
command -v python3
```

Check the environment in the script:

```bash
#!/bin/bash

echo "PATH=$PATH"
command -v python3
```

Do not assume automation tools use the same startup files as your interactive terminal.

Use explicit command paths or configure the automation environment appropriately.

## Problem 4: Changes to ~/.bashrc Are Not Applied

Possible reason:

The current shell has not loaded the updated file.

Run:

```bash
source ~/.bashrc
```

Then verify the configuration.

For example:

```bash
alias ll
```

## Problem 5: Login Configuration Is Not Loading

Inspect the files:

```bash
ls -la ~
```

Check:

```bash
cat ~/.profile
cat ~/.bash_profile
cat ~/.bash_login
```

Remember that Bash reads only the first available user login file from the login-file list.

## Problem 6: Bash Reports a Syntax Error in a Startup File

Check the syntax:

```bash
bash -n ~/.bashrc
```

Check another file:

```bash
bash -n ~/.profile
```

Remember that `bash -n` checks Bash syntax. It does not guarantee that every command in the file will work correctly.

## Problem 7: A Script Cannot Find a Command

Check whether the command exists:

```bash
command -v docker
```

Check PATH:

```bash
echo "$PATH"
```

Check the command definitions and locations:

```bash
type -a docker
```

Possible causes include:

- The command is not installed.
- The command's directory is missing from PATH.
- The script runs under a different user.
- The script runs with a different environment.
- The command is available only through an interactive shell configuration.

Do not automatically modify global PATH settings without identifying the actual cause.

---

# 20. Important DevOps Point: systemd Services Do Not Normally Read Your .bashrc

A common misconception is that every Linux process automatically loads the user's Bash startup files.

This is incorrect.

A systemd service normally does not start an interactive Bash login session.

Therefore, it does not automatically read:

```text
~/.bashrc
~/.profile
```

If a service requires environment variables, configure them through its service configuration.

### Example: systemd Environment Setting

A service unit can contain:

```ini
[Service]
Environment="APP_ENV=production"
Environment="APP_PORT=8000"
ExecStart=/usr/bin/python3 /opt/my-app/app.py
```

These values are provided to the service process.

### Example: EnvironmentFile

```ini
[Service]
EnvironmentFile=/etc/my-app/app.env
ExecStart=/usr/bin/python3 /opt/my-app/app.py
```

Example environment file:

```text
APP_ENV=production
APP_PORT=8000
DB_HOST=localhost
```

The file must follow systemd's environment-file syntax. It is not a Bash script.

### Important

These are configuration examples only.

Changing a service unit requires administrator permissions and should be reviewed carefully. A systemd service generally needs to be reloaded and restarted for relevant configuration changes to take effect. Do not make those changes on a production server without understanding the impact.

---

# 21. Practical DevOps Examples

## Example 1: Configure a Personal PATH

Create the directory:

```bash
mkdir -p "$HOME/bin"
```

Edit:

```bash
vi ~/.profile
```

Add:

```bash
export PATH="$HOME/bin:$PATH"
```

Reload:

```bash
source ~/.profile
```

Verify:

```bash
echo "$PATH"
```

This makes the directory available through PATH in shells that receive the updated configuration.

## Example 2: Create Useful Linux Aliases

Edit:

```bash
vi ~/.bashrc
```

Add:

```bash
alias ll='ls -lah'
alias ports='ss -tuln'
alias disk='df -h'
alias memory='free -h'
alias myip='hostname -I'
```

Reload:

```bash
source ~/.bashrc
```

Run:

```bash
ll
ports
disk
memory
myip
```

These aliases are intended for interactive terminal use.

## Example 3: Create a System Information Function

Add to `~/.bashrc`:

```bash
system_info() {
    echo "System Information"
    echo "------------------"
    echo "Hostname: $(hostname)"
    echo "Username: $USER"
    echo "Current directory: $PWD"
    echo "Kernel: $(uname -r)"
    echo "Uptime: $(uptime -p)"
}
```

Reload:

```bash
source ~/.bashrc
```

Run:

```bash
system_info
```

Example output:

```text
System Information
------------------
Hostname: ubuntu
Username: ubuntu
Current directory: /home/ubuntu
Kernel: 6.x.x
Uptime: up 2 hours
```

The actual output depends on the system.

## Example 4: Configure a Development Environment Variable

Edit:

```bash
vi ~/.profile
```

Add:

```bash
export APP_ENV="development"
export APP_PORT="8000"
```

Apply:

```bash
source ~/.profile
```

Check:

```bash
printenv APP_ENV
printenv APP_PORT
```

This configures values for suitable future login sessions and the current shell after sourcing the file.

## Example 5: Check Your Shell Type

Run:

```bash
echo "Shell flags: $-"

if [[ "$-" == *i* ]]
then
    echo "Interactive shell"
else
    echo "Non-interactive shell"
fi

if shopt -q login_shell
then
    echo "Login shell"
else
    echo "Non-login shell"
fi
```

This checks the two shell properties independently.

## Example 6: Debug PATH Differences

Create:

```bash
vi path-check.sh
```

Add:

```bash
#!/bin/bash

echo "Current user: $(id -un)"
echo "Current PATH: $PATH"

echo "Python location:"
command -v python3 || echo "python3 not found"

echo "Docker location:"
command -v docker || echo "docker not found"
```

Run:

```bash
bash path-check.sh
```

This helps compare the script's environment with the environment of an interactive terminal.

It does not modify PATH or install any software.

---

# 22. Useful Shell Configuration Commands

| Command | Purpose |
|---|---|
| `bash --login` | Starts a login Bash shell. |
| `bash -i` | Starts an interactive Bash shell. |
| `bash -c 'command'` | Executes a command in a non-interactive Bash shell. |
| `echo "$-"` | Displays current shell flags. |
| `shopt -q login_shell` | Checks whether Bash is a login shell. |
| `source ~/.bashrc` | Loads the Bash configuration into the current shell. |
| `. ~/.profile` | Loads the profile file into the current shell. |
| `cat ~/.bashrc` | Displays the user's Bash configuration. |
| `cat ~/.profile` | Displays the user's login configuration. |
| `cat /etc/profile` | Displays the system-wide login profile. |
| `ls /etc/profile.d/` | Lists additional profile scripts. |
| `alias` | Displays defined aliases. |
| `unalias name` | Removes an alias. |
| `type function_name` | Displays information about a command or function. |
| `declare -F` | Lists defined shell functions. |
| `history` | Displays command history. |
| `echo "$PS1"` | Displays the current primary prompt setting. |
| `bash -n ~/.bashrc` | Checks Bash syntax in the configuration file. |

---

# 23. Practical Exercises

Complete these exercises in your Ubuntu environment.

## Exercise 1: Identify Your Shell Type

Run:

```bash
echo "$-"
shopt -q login_shell
```

Requirements:

- Identify whether the current shell is interactive.
- Identify whether it is a login shell.
- Explain the difference.

## Exercise 2: Start Different Bash Shells

Try:

```bash
bash -i
```

```bash
bash --login
```

```bash
bash --login -i
```

```bash
bash -c 'echo "Hello"'
```

Requirements:

- Check the interactive status.
- Check the login status.
- Record the differences.

Exit each child shell using:

```bash
exit
```

## Exercise 3: Inspect Bash Startup Files

Run:

```bash
ls -la ~
```

Then inspect:

```bash
cat ~/.profile
cat ~/.bashrc
```

Requirements:

- Identify the files that exist.
- Find whether `.profile` loads `.bashrc`.
- Find whether `.bashrc` loads `/etc/bash.bashrc`.
- Explain the purpose of each file.

## Exercise 4: Create an Alias

Add:

```bash
alias ll='ls -lah'
```

Requirements:

- Add it to `~/.bashrc`.
- Reload the file.
- Execute `ll`.
- Display the alias using `alias ll`.
- Remove the alias using `unalias ll`.

## Exercise 5: Create a Function in ~/.bashrc

Create a function named:

```text
system_info
```

Requirements:

- Display hostname.
- Display username.
- Display current directory.
- Display kernel version.
- Reload the configuration.
- Run the function.

## Exercise 6: Configure PATH

Requirements:

- Create `$HOME/bin`.
- Add it to PATH using `~/.profile`.
- Preserve the existing PATH.
- Verify the directory is present.
- Check the result using `command -v` for an available command.

Do not overwrite the existing PATH.

## Exercise 7: Use BASH_ENV

Requirements:

- Create a file containing an exported variable.
- Set `BASH_ENV` to the file path.
- Run a non-interactive Bash script.
- Verify that the variable is available.
- Unset `BASH_ENV` after testing.

Only use a configuration file that you created and trust.

## Exercise 8: Check Startup File Syntax

Run:

```bash
bash -n ~/.bashrc
```

And:

```bash
bash -n ~/.profile
```

Requirements:

- Check whether syntax errors are reported.
- Understand that these commands check syntax without executing the files.

## Exercise 9: Create a DevOps Alias Collection

Add these aliases to `~/.bashrc`:

```bash
alias disk='df -h'
alias memory='free -h'
alias ports='ss -tuln'
alias processes='ps aux'
alias logs='journalctl -n 50 --no-pager'
```

Requirements:

- Reload the configuration.
- Run each alias.
- Explain what each underlying command does.

These aliases only display system information; they do not change service or system state.

## Exercise 10: Troubleshoot a Missing Environment Variable

Create a variable only in `~/.bashrc`.

Requirements:

- Start an interactive Bash shell.
- Verify the variable.
- Run a separate non-interactive Bash script.
- Check whether the variable is available there.
- Explain why the environments may differ.

## Exercise 11: Compare Interactive and systemd Environments

Requirements:

- Display PATH in your interactive terminal.
- Display environment information from a simple systemd service or another controlled service environment.
- Compare the results.
- Explain why they may be different.

Do not modify or restart an existing production service for this exercise.

## Exercise 12: Build a Shell Configuration Reference

Create a short summary for yourself containing:

- Login shell.
- Interactive shell.
- Non-interactive shell.
- `~/.profile`.
- `~/.bashrc`.
- `/etc/profile`.
- `/etc/profile.d/`.
- `BASH_ENV`.
- PATH.
- Aliases and functions.

---

# 24. Bash Shell Configuration Interview Questions

### 1. What is a login shell?

A login shell is started as part of a login session and reads login startup configuration.

### 2. What is an interactive shell?

An interactive shell accepts commands directly from a user and typically provides command history and a prompt.

### 3. What is a non-interactive shell?

A non-interactive shell executes commands or scripts without an interactive command prompt.

### 4. What is the difference between a login shell and an interactive shell?

Login describes how a shell starts.

Interactive describes whether the user interacts with the shell directly.

They are independent properties.

### 5. What is ~/.bashrc?

It is the user's Bash configuration file commonly read by interactive non-login Bash shells.

### 6. What is ~/.profile?

It is a user-specific login configuration file commonly used for environment variables and PATH settings.

### 7. What is /etc/profile?

It is a system-wide login shell configuration file.

### 8. What is /etc/profile.d?

It is a directory commonly used for additional system-wide profile scripts.

### 9. What is /etc/bash.bashrc?

On Ubuntu and Debian-based systems, it commonly provides system-wide configuration for interactive Bash shells.

### 10. What is BASH_ENV?

It specifies a file that non-interactive Bash shells read before executing scripts, when the variable is set.

### 11. What is an alias?

An alias is a shortcut for a command or command sequence.

### 12. What is a shell function?

A shell function is a reusable group of commands.

### 13. What is PS1?

PS1 is the primary Bash prompt variable used to configure the interactive command prompt.

### 14. What is HISTFILE?

It identifies the file used to store Bash command history.

### 15. What does source do?

It reads and executes a file in the current shell.

### 16. Why does an alias work in the terminal but not in a script?

Aliases are primarily intended for interactive use and are not normally expanded in non-interactive scripts.

### 17. Why might PATH be different in a CI/CD job?

The job may run under a different user, shell type, environment, or startup configuration.

### 18. Do systemd services automatically read ~/.bashrc?

No. systemd services normally do not start interactive Bash shells and do not automatically read the user's `.bashrc`.

### 19. Why should we avoid putting secrets in ~/.bashrc?

The file may be readable by other processes or users depending on permissions, and secrets may accidentally appear in command output, logs, or backups.

### 20. How do you check whether a Bash shell is interactive?

```bash
case "$-" in
    *i*) echo "Interactive" ;;
    *) echo "Non-interactive" ;;
esac
```

### 21. How do you check whether Bash is a login shell?

```bash
shopt -q login_shell
```

A successful exit status means it is a login shell.

---

# 25. Important Points to Remember

- A login shell and an interactive shell are different concepts.
- A shell can be login, interactive, both, or neither.
- Interactive login Bash reads `/etc/profile` and the first available user login file.
- Bash reads only one of `~/.bash_profile`, `~/.bash_login`, or `~/.profile` automatically.
- Interactive non-login Bash normally reads `~/.bashrc`.
- Non-interactive Bash can read the file specified by `BASH_ENV`.
- Ubuntu commonly uses `/etc/bash.bashrc` for system-wide interactive Bash configuration.
- `/etc/profile.d/` commonly contains additional system-wide login configuration scripts.
- Use `~/.profile` for suitable user login configuration.
- Use `~/.bashrc` for interactive shell configuration.
- Use aliases for simple interactive shortcuts.
- Use functions for reusable shell logic.
- Use `source` to reload a configuration file into the current shell.
- Use `bash -n` to check configuration file syntax.
- Do not assume services or CI/CD jobs read interactive shell files.
- Configure systemd service environments through appropriate service settings.
- Avoid exposing secrets in shell configuration files.
- Preserve the existing PATH when adding new directories.

---

## Next Topic

**Bash Process Management and Job Control**

You will learn:

- Understanding foreground and background processes.
- Running commands in the background using `&`.
- Using `jobs`, `bg`, and `fg`.
- Understanding process IDs and `$!`.
- Using `wait` in Bash scripts.
- Sending signals using `kill`.
- Understanding SIGTERM and SIGKILL.
- Running multiple tasks in parallel.
- Monitoring background jobs.
- Practical DevOps automation examples.
