
# Bash Loops: for, while, until, break and continue

## 1. What Are Loops in Bash?

A loop allows us to execute a set of commands repeatedly.

Without loops, we may need to write the same command multiple times.

For example, suppose we need to check five Linux services.

Without a loop:

```bash
systemctl is-active ssh
systemctl is-active cron
systemctl is-active docker
systemctl is-active nginx
systemctl is-active mysql
```

Using a loop:

```bash
for service in ssh cron docker nginx mysql
do
    systemctl is-active "$service"
done
```

The loop executes the same command for every service name.

### Why Are Loops Important in DevOps?

Loops are useful for:

- Checking multiple Linux services.
- Monitoring multiple servers.
- Checking disk usage.
- Processing log files.
- Running commands against multiple containers.
- Performing repetitive automation tasks.
- Checking application health endpoints.
- Processing multiple files.

Bash provides three main loop types:

| Loop | Purpose |
|---|---|
| `for` | Iterates over a list or range of values. |
| `while` | Runs while a condition is true. |
| `until` | Runs until a condition becomes true. |

---

# 2. for Loop

A `for` loop executes commands for each item in a list.

### Syntax

```bash
for variable in value1 value2 value3
do
    commands
done
```

Explanation:

- `for` starts the loop.
- `variable` stores the current item.
- `in` introduces the list of values.
- `do` starts the commands to execute.
- `done` ends the loop.

### Example 1: Print Numbers

Create a file:

```bash
vi for-loop.sh
```

Add:

```bash
#!/bin/bash

for number in 1 2 3 4 5
do
    echo "Number: $number"
done
```

Run:

```bash
bash for-loop.sh
```

Output:

```text
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

Explanation:

- The first iteration stores `1` in `number`.
- The second iteration stores `2`.
- The loop continues until all values are processed.
- The loop stops after the last value.

### Example 2: Iterate Over Service Names

```bash
#!/bin/bash

for service in ssh cron docker
do
    echo "Checking service: $service"
    systemctl is-active "$service"
done
```

This example checks the status of three services.

The `systemctl is-active` command checks whether a service is active. It does not start, stop, or restart the service.

Note: Service names and availability depend on the Linux distribution and installed software.

### Example 3: Iterate Over Words

```bash
#!/bin/bash

for tool in Linux Docker Kubernetes AWS
do
    echo "Learning: $tool"
done
```

Output:

```text
Learning: Linux
Learning: Docker
Learning: Kubernetes
Learning: AWS
```

### Example 4: Using a Range

Bash supports brace expansion for simple numeric ranges.

```bash
#!/bin/bash

for number in {1..5}
do
    echo "$number"
done
```

Output:

```text
1
2
3
4
5
```

You can also specify a step:

```bash
for number in {1..10..2}
do
    echo "$number"
done
```

Output:

```text
1
3
5
7
9
```

The format is:

```bash
{START..END..STEP}
```

Important: Brace expansion happens before the loop runs. It is useful for fixed ranges known while writing the script.

### Example 5: C-Style for Loop

Bash also supports C-style loop syntax.

Syntax:

```bash
for ((initialization; condition; increment))
do
    commands
done
```

Example:

```bash
#!/bin/bash

for ((i=1; i<=5; i++))
do
    echo "Count: $i"
done
```

Output:

```text
Count: 1
Count: 2
Count: 3
Count: 4
Count: 5
```

Explanation:

- `i=1`: initializes the counter.
- `i<=5`: continues while the condition is true.
- `i++`: increases the counter by one after each iteration.

---

# 3. while Loop

A `while` loop executes commands as long as its condition is true.

### Syntax

```bash
while condition
do
    commands
done
```

The condition is checked before every iteration.

When the condition becomes false, the loop stops.

### Example 1: Print Numbers

```bash
#!/bin/bash

number=1

while [ "$number" -le 5 ]
do
    echo "Number: $number"
    number=$((number + 1))
done
```

Output:

```text
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

Explanation:

- `number=1` initializes the variable.
- `-le` means less than or equal to.
- The loop continues while `number` is less than or equal to `5`.
- `number=$((number + 1))` increases the value by one.
- When the value becomes `6`, the condition becomes false.

### Example 2: Count from 5 to 1

```bash
#!/bin/bash

number=5

while [ "$number" -ge 1 ]
do
    echo "$number"
    number=$((number - 1))
done
```

Output:

```text
5
4
3
2
1
```

The `-ge` operator means greater than or equal to.

### Example 3: Wait Until a File Exists

```bash
#!/bin/bash

file="/tmp/application-ready"

while [ ! -f "$file" ]
do
    echo "Waiting for the file..."
    sleep 2
done

echo "File found!"
```

Explanation:

- `-f` checks whether a regular file exists.
- `!` reverses the condition.
- The loop continues while the file does not exist.
- `sleep 2` waits for two seconds between checks.

Important: This example can run forever if the file is never created. Use a retry limit when an endless wait is not acceptable.

### Example 4: Wait for an HTTP Endpoint With Limited Retries

This is a practical DevOps example.

```bash
#!/bin/bash

url="http://127.0.0.1:8000/health"
max_attempts=5
attempt=1

while [ "$attempt" -le "$max_attempts" ]
do
    echo "Checking application health: attempt $attempt"

    if curl -fsS --max-time 2 "$url" > /dev/null
    then
        echo "Application is healthy."
        exit 0
    fi

    echo "Application is not responding yet."

    attempt=$((attempt + 1))
    sleep 2
done

echo "Application health check failed."
exit 1
```

Explanation:

- `url` contains the application health endpoint.
- `max_attempts=5` allows five attempts.
- `attempt=1` sets the initial attempt number.
- `curl -fsS` checks the HTTP endpoint and treats HTTP error responses as failures.
- `--max-time 2` limits each request to two seconds.
- `> /dev/null` hides successful response output.
- `exit 0` indicates success.
- `exit 1` indicates failure.

This script checks an endpoint. It does not start or restart the application.

---

# 4. until Loop

An `until` loop executes commands while its condition is false.

It stops when the condition becomes true.

### Syntax

```bash
until condition
do
    commands
done
```

### Example 1: Print Numbers

```bash
#!/bin/bash

number=1

until [ "$number" -gt 5 ]
do
    echo "Number: $number"
    number=$((number + 1))
done
```

Output:

```text
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

Explanation:

- `number=1` initializes the counter.
- `-gt` means greater than.
- The loop continues while the condition is false.
- When `number` becomes `6`, the condition becomes true.
- The loop stops.

### Example 2: Wait Until a File Exists

```bash
#!/bin/bash

file="/tmp/application-ready"

until [ -f "$file" ]
do
    echo "Waiting for the file..."
    sleep 2
done

echo "File found!"
```

The loop continues while the file does not exist.

When the file appears, the condition becomes true and the loop stops.

### Difference Between while and until

| while | until |
|---|---|
| Runs while the condition is true. | Runs while the condition is false. |
| Stops when the condition becomes false. | Stops when the condition becomes true. |
| Useful for repeating while something remains true. | Useful for waiting until something happens. |

Example:

```bash
while [ "$number" -le 5 ]
do
    echo "$number"
    number=$((number + 1))
done
```

Equivalent logic using `until`:

```bash
until [ "$number" -gt 5 ]
do
    echo "$number"
    number=$((number + 1))
done
```

Both examples continue until the counter passes `5`.

---

# 5. break Statement

The `break` statement immediately exits the current loop.

### Example

```bash
#!/bin/bash

for number in {1..10}
do
    if [ "$number" -eq 5 ]
    then
        break
    fi

    echo "$number"
done

echo "Loop completed."
```

Output:

```text
1
2
3
4
Loop completed.
```

Explanation:

- The loop starts with `1`.
- It prints each number.
- When the number becomes `5`, the `break` statement executes.
- The loop ends immediately.
- The command after the loop executes.

### Practical Example: Stop When a Service Is Active

```bash
#!/bin/bash

for service in ssh cron docker nginx
do
    echo "Checking: $service"

    if systemctl is-active --quiet "$service"
    then
        echo "$service is active."
        break
    fi
done
```

The loop stops after finding the first active service.

`--quiet` suppresses normal status output. The command's exit status is used by the `if` condition.

This is only an example of checking services; it does not modify their state.

---

# 6. continue Statement

The `continue` statement skips the remaining commands in the current iteration and moves to the next iteration.

### Example

```bash
#!/bin/bash

for number in {1..5}
do
    if [ "$number" -eq 3 ]
    then
        continue
    fi

    echo "$number"
done
```

Output:

```text
1
2
4
5
```

Explanation:

- The loop processes numbers from `1` to `5`.
- When the number is `3`, `continue` skips the `echo` command.
- The loop moves to the next number.
- The loop continues normally.

### Example: Skip Empty Values

```bash
#!/bin/bash

for value in Linux "" Docker Kubernetes
do
    if [ -z "$value" ]
    then
        continue
    fi

    echo "Value: $value"
done
```

Output:

```text
Value: Linux
Value: Docker
Value: Kubernetes
```

`-z` checks whether a string is empty.

### Difference Between break and continue

| break | continue |
|---|---|
| Exits the loop completely. | Skips only the current iteration. |
| No more iterations are executed. | The next iteration starts. |
| Useful when the required condition is met. | Useful when an item should be skipped. |

---

# 7. Loop Through Files in a Directory

Loops are useful when we need to process multiple files.

### Example 1: List Files

```bash
#!/bin/bash

for file in /var/log/*.log
do
    echo "Log file: $file"
done
```

This loop processes paths matching the `*.log` pattern.

Important: If no files match, Bash normally leaves the unmatched pattern unchanged. The loop may then process the literal text `/var/log/*.log`.

### Example 2: Handle Directories With No Matching Files

Use Bash's `nullglob` option.

```bash
#!/bin/bash

shopt -s nullglob

files=(/var/log/*.log)

if [ "${#files[@]}" -eq 0 ]
then
    echo "No log files found."
    exit 0
fi

for file in "${files[@]}"
do
    echo "Found: $file"
done
```

Explanation:

- `shopt -s nullglob` makes an unmatched wildcard expand to nothing.
- `files=(...)` stores matching paths in an array.
- `${#files[@]}` gives the number of array elements.
- `"${files[@]}"` expands each array element as a separate item.

Using an array and quoting its expansion helps handle filenames containing spaces.

### Example 3: Check File Information

```bash
#!/bin/bash

shopt -s nullglob

files=(/var/log/*.log)

for file in "${files[@]}"
do
    if [ -f "$file" ]
    then
        echo "File: $file"
        ls -lh "$file"
    fi
done
```

This checks each matching regular file and displays its details.

---

# 8. Read a File Line by Line

A common Bash task is reading a file one line at a time.

Use:

```bash
while IFS= read -r line
do
    commands
done < filename
```

Explanation:

- `while` repeats the reading operation.
- `read` reads one line.
- `IFS=` prevents leading and trailing whitespace from being removed.
- `-r` prevents backslashes from being treated as escape characters.
- `$line` contains the current line.
- `< filename` redirects the file into the loop.

### Example

Create a sample file:

```bash
cat > services.txt <<EOF
ssh
cron
docker
nginx
EOF
```

Create the script:

```bash
#!/bin/bash

while IFS= read -r service
do
    echo "Service name: $service"
done < services.txt
```

Output:

```text
Service name: ssh
Service name: cron
Service name: docker
Service name: nginx
```

This approach is useful for reading configuration files, lists of servers, and other text files.

### Important: Handle the Last Line Without a Newline

A text file may not end with a newline character.

Use this slightly more robust form:

```bash
while IFS= read -r line || [ -n "$line" ]
do
    echo "$line"
done < services.txt
```

The extra condition processes the final non-empty line even when the file does not end with a newline.

---

# 9. Loop Through Command Output Safely

You may need to process the output of a Linux command.

A common but risky approach is:

```bash
for item in $(some_command)
do
    echo "$item"
done
```

Why should you avoid this for general text or filenames?

- Shell word splitting may split values containing spaces.
- Wildcard expansion may change values.
- The original line boundaries may be lost.

For line-oriented output, use `while IFS= read -r`.

### Example: Read Command Output

```bash
#!/bin/bash

while IFS= read -r username
do
    echo "User: $username"
done < <(cut -d: -f1 /etc/passwd)
```

Explanation:

- `cut -d: -f1 /etc/passwd` extracts the first colon-separated field from each line.
- In `/etc/passwd`, the first field contains the username.
- `< <(command)` uses Bash process substitution to provide command output to the loop.
- The loop reads one line at a time.

This syntax is Bash-specific.

### Why Not Always Use a Pipeline?

Consider:

```bash
count=0

printf '%s\n' one two three |
while IFS= read -r item
do
    count=$((count + 1))
done

echo "Count: $count"
```

In common Bash configurations, a loop that is the last command in a pipeline executes in a subshell.

Therefore, changes to `count` inside the loop may not be available after the pipeline.

Use process substitution when you need to preserve changes to variables in the current shell:

```bash
count=0

while IFS= read -r item
do
    count=$((count + 1))
done < <(printf '%s\n' one two three)

echo "Count: $count"
```

Output:

```text
Count: 3
```

---

# 10. Practical DevOps Examples

## Example 1: Check Multiple Services

```bash
#!/bin/bash

services=("ssh" "cron" "docker")

for service in "${services[@]}"
do
    if systemctl is-active --quiet "$service"
    then
        echo "$service: ACTIVE"
    else
        echo "$service: NOT ACTIVE"
    fi
done
```

Explanation:

- `services=(...)` defines a Bash array.
- `"${services[@]}"` iterates over every array element.
- `systemctl is-active --quiet` checks the service state.
- `if` handles the command's success or failure.

This is a read-only status check.

## Example 2: Check Disk Usage for Multiple Filesystems

```bash
#!/bin/bash

df -P -x tmpfs -x devtmpfs |
while read -r filesystem size used available usage mountpoint
do
    case "$usage" in
        Use%) continue ;;
    esac

    percentage=${usage%\%}

    if [ "$percentage" -ge 80 ]
    then
        echo "WARNING: $mountpoint is at ${percentage}% usage."
    else
        echo "OK: $mountpoint is at ${percentage}% usage."
    fi
done
```

Explanation:

- `df -P` displays filesystem usage in a predictable format.
- `-x tmpfs -x devtmpfs` excludes those virtual filesystem types.
- `read` stores each output field in a variable.
- `case` skips the header row.
- `${usage%\%}` removes the `%` character from the usage value.
- `-ge 80` checks whether usage is at least 80%.

Note: This simple example assumes mount paths do not contain whitespace. It is intended as a basic monitoring demonstration, not a complete production monitoring solution.

## Example 3: Check Multiple URLs

```bash
#!/bin/bash

urls=(
    "http://127.0.0.1:8000/health"
    "http://127.0.0.1:8080/health"
)

for url in "${urls[@]}"
do
    echo "Checking: $url"

    if curl -fsS --max-time 3 "$url" > /dev/null
    then
        echo "Status: HEALTHY"
    else
        echo "Status: NOT HEALTHY"
    fi

    echo "----------------------"
done
```

Explanation:

- The array contains multiple health-check URLs.
- The loop checks each URL separately.
- `curl -fsS` returns a failure status for connection failures and HTTP error responses.
- `--max-time 3` limits each request to three seconds.
- The script reports the result for each endpoint.

The addresses are examples. Replace them with endpoints that are actually available in your environment.

## Example 4: Process Multiple Log Files

```bash
#!/bin/bash

shopt -s nullglob

log_files=(/var/log/*.log)

if [ "${#log_files[@]}" -eq 0 ]
then
    echo "No log files found."
    exit 0
fi

for file in "${log_files[@]}"
do
    echo "Checking file: $file"

    grep -i "error" "$file" || echo "No matching error lines found."

    echo "----------------------"
done
```

Explanation:

- Finds matching `.log` files.
- Processes each file individually.
- `grep -i` searches without case sensitivity.
- `||` runs the message command when `grep` returns a non-zero status.

Note: A non-zero `grep` status can mean no matches were found, but it can also indicate an error. For production scripts, distinguish these cases by checking the exit status explicitly.

---

# 11. Infinite Loops

An infinite loop continues forever unless something stops it.

Example:

```bash
while true
do
    echo "Running..."
    sleep 5
done
```

Explanation:

- `true` always returns success.
- Therefore, the loop condition remains true.
- `sleep 5` pauses for five seconds between iterations.

Without `sleep`, the loop may consume unnecessary CPU resources.

### Stop an Infinite Loop

Press:

```text
CTRL + C
```

This sends an interrupt signal to the foreground process.

Infinite loops are sometimes used in monitoring scripts and long-running automation, but they should have appropriate logging, error handling, and shutdown behavior.

---

# 12. Common Mistakes in Bash Loops

### Mistake 1: Forgetting to Increment a Counter

Incorrect:

```bash
number=1

while [ "$number" -le 5 ]
do
    echo "$number"
done
```

Problem:

The value never changes, so the condition stays true.

Correct:

```bash
number=1

while [ "$number" -le 5 ]
do
    echo "$number"
    number=$((number + 1))
done
```

### Mistake 2: Missing `do` or `done`

Incorrect:

```bash
for number in 1 2 3
    echo "$number"
```

Correct:

```bash
for number in 1 2 3
do
    echo "$number"
done
```

### Mistake 3: Forgetting Quotes Around Variables

Less safe:

```bash
echo $filename
```

Better:

```bash
echo "$filename"
```

Quotes help prevent unwanted word splitting and wildcard expansion.

### Mistake 4: Using `for` to Read Arbitrary File Contents

Avoid:

```bash
for line in $(cat file.txt)
do
    echo "$line"
done
```

This can split lines at spaces and tabs.

Better:

```bash
while IFS= read -r line
do
    echo "$line"
done < file.txt
```

### Mistake 5: Creating an Endless Loop Accidentally

Example:

```bash
number=1

while [ "$number" -le 5 ]
do
    echo "$number"
done
```

The counter never changes.

Always verify that a loop has a condition that can eventually become false, or provide a deliberate exit mechanism.

### Mistake 6: Forgetting the Difference Between break and continue

- `break` exits the loop.
- `continue` skips the current iteration.

---

# 13. Useful Loop-Related Commands and Concepts

| Command / Syntax | Purpose |
|---|---|
| `for` | Iterates over values. |
| `while` | Repeats while a condition is true. |
| `until` | Repeats while a condition is false. |
| `break` | Exits the current loop. |
| `continue` | Skips the current iteration. |
| `sleep 5` | Waits for five seconds. |
| `read` | Reads input or a line of text. |
| `seq 1 5` | Generates numbers from 1 to 5. |
| `{1..5}` | Bash brace expansion for a fixed range. |
| `((i++))` | Increments an arithmetic variable. |
| `$(command)` | Performs command substitution. |
| `< <(command)` | Provides command output through process substitution in Bash. |

### Using seq

Example:

```bash
for number in $(seq 1 5)
do
    echo "$number"
done
```

Output:

```text
1
2
3
4
5
```

`seq` generates a sequence of numbers.

For simple fixed ranges in Bash, brace expansion is usually more direct:

```bash
for number in {1..5}
do
    echo "$number"
done
```

---

# 14. Practical Exercises

Try these exercises in your Ubuntu environment.

## Exercise 1: Print Numbers

Write a script that prints numbers from 1 to 10 using a `for` loop.

Expected output:

```text
1
2
3
4
5
6
7
8
9
10
```

## Exercise 2: Print Even Numbers

Write a script that prints even numbers from 2 to 20.

Hint: Use a C-style `for` loop with an increment of 2.

## Exercise 3: Countdown

Write a script that prints numbers from 10 to 1 using a `while` loop.

## Exercise 4: Check Services

Write a script that checks these services:

```text
ssh
cron
docker
```

Display whether each service is active or not active.

Do not start, stop, or restart any service.

## Exercise 5: Read a File

Create a file named:

```text
servers.txt
```

Add:

```text
server1
server2
server3
server4
```

Write a script to read the file line by line and print each server name.

## Exercise 6: Use break

Write a `for` loop from 1 to 10.

Stop the loop when the number reaches 7.

Expected output:

```text
1
2
3
4
5
6
```

## Exercise 7: Use continue

Write a loop from 1 to 10.

Skip number 5 and print all other numbers.

## Exercise 8: Health Check

Write a script that checks:

```text
http://127.0.0.1:8000/health
```

Requirements:

- Try a maximum of five times.
- Wait two seconds between failed attempts.
- Print a success message when the endpoint responds successfully.
- Print a failure message after all attempts fail.

Do not restart the application.

---

# 15. Bash Loop Interview Questions

### 1. What is a loop in Bash?

A loop executes a set of commands repeatedly based on a condition or a list of values.

### 2. What are the three main types of loops in Bash?

- `for`
- `while`
- `until`

### 3. What is the difference between for and while?

A `for` loop is commonly used to iterate through a list or range of values.

A `while` loop is used to repeat commands as long as a condition is true.

### 4. What is the difference between while and until?

`while` runs while its condition is true.

`until` runs while its condition is false.

### 5. What is the purpose of break?

It immediately exits the current loop.

### 6. What is the purpose of continue?

It skips the remaining commands in the current iteration and moves to the next iteration.

### 7. How do you create an infinite loop?

Example:

```bash
while true
do
    echo "Running"
    sleep 5
done
```

### 8. How do you read a file line by line in Bash?

```bash
while IFS= read -r line
do
    echo "$line"
done < file.txt
```

### 9. What happens if you forget to increment a counter in a while loop?

The loop condition may remain true forever, resulting in an infinite loop.

### 10. Why should you use sleep in monitoring loops?

It introduces a delay between checks and prevents the script from continuously consuming CPU resources.

### 11. What is a C-style for loop?

It is a loop syntax that provides initialization, a condition, and an increment expression.

Example:

```bash
for ((i=1; i<=5; i++))
do
    echo "$i"
done
```

### 12. How can you stop a running foreground script?

Press `CTRL + C` to send an interrupt signal.

---

# 16. Important Points to Remember

- Use `for` when iterating over a list or range.
- Use `while` when repeating commands while a condition is true.
- Use `until` when repeating commands until a condition becomes true.
- Use `break` to exit a loop.
- Use `continue` to skip the current iteration.
- Use `while IFS= read -r` to read files line by line safely.
- Quote variables, especially filenames and paths.
- Add retry limits to health checks and wait loops.
- Use `sleep` in periodic monitoring loops to avoid unnecessary CPU usage.
- Test scripts with harmless examples before using them in production.

---

## Next Topic

**Bash Functions and Script Reusability**

You will learn:

- What are functions?
- Function syntax.
- Passing arguments to functions.
- Returning values and exit statuses.
- Local and global variables.
- Reusing functions in automation scripts.
- Practical DevOps examples.
