
# Bash Arrays and String Manipulation

## 1. Introduction to Arrays in Bash

An array is a variable that can store multiple values.

A normal Bash variable stores one value:

```bash
#!/bin/bash

service="docker"

echo "$service"
```

Output:

```text
docker
```

An array can store multiple values in one variable:

```bash
#!/bin/bash

services=("docker" "ssh" "cron" "nginx")

echo "${services[@]}"
```

Output:

```text
docker ssh cron nginx
```

### Why Are Arrays Useful in DevOps?

Arrays are useful when we need to work with multiple values in a script.

Examples:

- Store multiple Linux service names.
- Store multiple server addresses.
- Store application environment names.
- Process multiple files.
- Check multiple URLs.
- Maintain lists of Docker container names.
- Store configuration values.

Bash supports two main types of arrays:

| Array type | Description |
|---|---|
| Indexed array | Stores values using numerical indexes. |
| Associative array | Stores values using named keys. |

---

# 2. Indexed Arrays

An indexed array stores values using numerical indexes.

The first index is `0`, not `1`.

### Example 1: Create an Array

```bash
#!/bin/bash

services=("docker" "ssh" "cron" "nginx")

echo "Array created successfully."
```

Here:

| Index | Value |
|---|---|
| 0 | docker |
| 1 | ssh |
| 2 | cron |
| 3 | nginx |

### Example 2: Access Individual Array Elements

```bash
#!/bin/bash

services=("docker" "ssh" "cron" "nginx")

echo "${services[0]}"
echo "${services[1]}"
echo "${services[2]}"
echo "${services[3]}"
```

Output:

```text
docker
ssh
cron
nginx
```

Explanation:

- `${services[0]}` accesses the first element.
- `${services[1]}` accesses the second element.
- `${services[2]}` accesses the third element.
- `${services[3]}` accesses the fourth element.

### Example 3: Print All Array Elements

```bash
#!/bin/bash

services=("docker" "ssh" "cron" "nginx")

echo "${services[@]}"
```

Output:

```text
docker ssh cron nginx
```

`"${services[@]}"` represents all array elements as separate values when quoted.

### Example 4: Print Array Elements Using a Loop

```bash
#!/bin/bash

services=("docker" "ssh" "cron" "nginx")

for service in "${services[@]}"
do
    echo "Service: $service"
done
```

Output:

```text
Service: docker
Service: ssh
Service: cron
Service: nginx
```

This is one of the most common ways to process arrays in Bash.

---

# 3. Add and Update Array Elements

We can add new values to an existing array.

### Example 1: Add an Element

```bash
#!/bin/bash

services=("docker" "ssh")

services+=("cron")

echo "${services[@]}"
```

Output:

```text
docker ssh cron
```

`+=` appends a new element to the array.

### Example 2: Add Multiple Elements

```bash
#!/bin/bash

services=("docker" "ssh")

services+=("cron" "nginx" "mysql")

echo "${services[@]}"
```

Output:

```text
docker ssh cron nginx mysql
```

### Example 3: Update an Existing Element

```bash
#!/bin/bash

services=("docker" "ssh" "cron")

services[1]="nginx"

echo "${services[@]}"
```

Output:

```text
docker nginx cron
```

Explanation:

- `services[1]` accesses the second element.
- The value is changed from `ssh` to `nginx`.
- Other array elements remain unchanged.

### Example 4: Assign Values to Specific Indexes

```bash
#!/bin/bash

services[0]="docker"
services[2]="cron"
services[5]="nginx"

echo "${services[@]}"
```

Output:

```text
docker cron nginx
```

Notice that indexes `1`, `3`, and `4` are not assigned.

An indexed array can have gaps between its indexes.

---

# 4. Delete Array Elements

Use `unset` to remove an element from an array.

### Example 1: Delete an Element

```bash
#!/bin/bash

services=("docker" "ssh" "cron" "nginx")

unset 'services[1]'

echo "${services[@]}"
```

Output:

```text
docker cron nginx
```

Explanation:

- `unset` removes the element at index `1`.
- The other elements remain in the array.
- The remaining indexes are not automatically renumbered.

The quotes around `'services[1]'` ensure Bash treats it as the array element reference.

### Example 2: Delete the Entire Array

```bash
#!/bin/bash

services=("docker" "ssh" "cron")

unset services

echo "${services[@]}"
```

The array is removed.

### Example 3: Check Whether an Element Exists

Use `[[ -v ... ]]` to check whether an indexed array element has been assigned.

```bash
#!/bin/bash

services=("docker" "ssh" "cron")

if [[ -v services[1] ]]
then
    echo "Element exists."
else
    echo "Element does not exist."
fi
```

Output:

```text
Element exists.
```

This syntax is supported by modern Bash versions.

---

# 5. Find the Length of an Array

Use `${#array[@]}` to get the number of assigned array elements.

### Example

```bash
#!/bin/bash

services=("docker" "ssh" "cron" "nginx")

echo "Total services: ${#services[@]}"
```

Output:

```text
Total services: 4
```

Explanation:

- `${#services[@]}` returns the number of elements.
- It does not return the highest index.

### Example: Get Array Indexes

Use `${!array[@]}` to get the assigned indexes.

```bash
#!/bin/bash

services=("docker" "ssh" "cron" "nginx")

echo "${!services[@]}"
```

Output:

```text
0 1 2 3
```

### Example: Array With Missing Indexes

```bash
#!/bin/bash

services[0]="docker"
services[3]="nginx"
services[5]="mysql"

echo "Element count: ${#services[@]}"
echo "Indexes: ${!services[@]}"
```

Output:

```text
Element count: 3
Indexes: 0 3 5
```

There are three assigned elements, but the highest index is five.

---

# 6. Difference Between "${array[@]}" and "${array[*]}"

Both expressions refer to array elements, but they behave differently when quoted.

### "${array[@]}"

Each array element is expanded as a separate word.

```bash
#!/bin/bash

services=("docker" "ssh" "cron")

for service in "${services[@]}"
do
    echo "$service"
done
```

Output:

```text
docker
ssh
cron
```

This is usually the preferred way to iterate through an array.

### "${array[*]}"

When quoted, all elements are combined into one word, separated by the first character of `IFS`.

```bash
#!/bin/bash

services=("docker" "ssh" "cron")

for service in "${services[*]}"
do
    echo "$service"
done
```

Output:

```text
docker ssh cron
```

The loop runs once because all values are combined into one word.

### Comparison

| Expression | Behavior when quoted |
|---|---|
| `"${array[@]}"` | Each element remains a separate word. |
| `"${array[*]}"` | All elements become one combined word. |
| `${array[@]}` | Unquoted expansion can cause word splitting and wildcard expansion. |
| `${array[*]}` | Unquoted expansion can cause word splitting and wildcard expansion. |

**Best practice:** Use `"${array[@]}"` when you want to process each element separately.

---

# 7. Array Slicing

Array slicing allows us to access a portion of an array.

### Syntax

```bash
${array[@]:offset:length}
```

- `offset` identifies where to start.
- `length` specifies the number of elements to retrieve.

### Example

```bash
#!/bin/bash

services=("docker" "ssh" "cron" "nginx" "mysql")

echo "${services[@]:1:3}"
```

Output:

```text
ssh cron nginx
```

Explanation:

- `1` means start at index `1`.
- `3` means return three elements.
- The selected elements are `ssh`, `cron`, and `nginx`.

### Example: Get Elements From an Index to the End

```bash
#!/bin/bash

services=("docker" "ssh" "cron" "nginx" "mysql")

echo "${services[@]:2}"
```

Output:

```text
cron nginx mysql
```

The slice starts at index `2` and includes the remaining elements.

---

# 8. Associative Arrays

An associative array stores values using named keys instead of numerical indexes.

For example:

| Key | Value |
|---|---|
| web | nginx |
| database | mysql |
| cache | redis |

Associative arrays are useful when we need to associate a name with a value.

### Important

Associative arrays require Bash 4 or later.

Check the Bash version:

```bash
bash --version
```

### Example 1: Create an Associative Array

```bash
#!/bin/bash

declare -A services

services[web]="nginx"
services[database]="mysql"
services[cache]="redis"

echo "${services[web]}"
echo "${services[database]}"
echo "${services[cache]}"
```

Output:

```text
nginx
mysql
redis
```

Explanation:

- `declare -A` creates an associative array.
- `web`, `database`, and `cache` are keys.
- `nginx`, `mysql`, and `redis` are values.

### Example 2: Define an Associative Array Directly

```bash
#!/bin/bash

declare -A ports=(
    [http]=80
    [https]=443
    [ssh]=22
)

echo "HTTP: ${ports[http]}"
echo "HTTPS: ${ports[https]}"
echo "SSH: ${ports[ssh]}"
```

Output:

```text
HTTP: 80
HTTPS: 443
SSH: 22
```

### Example 3: Loop Through Associative Array Keys

```bash
#!/bin/bash

declare -A ports=(
    [http]=80
    [https]=443
    [ssh]=22
)

for service in "${!ports[@]}"
do
    echo "Service: $service"
    echo "Port: ${ports[$service]}"
done
```

Possible output:

```text
Service: http
Port: 80
Service: https
Port: 443
Service: ssh
Port: 22
```

Note: Associative array iteration order is not guaranteed.

### Example 4: Add and Update Values

```bash
#!/bin/bash

declare -A environments

environments[development]="dev.example.com"
environments[staging]="staging.example.com"

environments[production]="prod.example.com"

echo "${environments[production]}"
```

Output:

```text
prod.example.com
```

### Example 5: Delete an Associative Array Element

```bash
#!/bin/bash

declare -A ports=(
    [http]=80
    [https]=443
    [ssh]=22
)

unset 'ports[ssh]'

echo "${!ports[@]}"
```

The `ssh` key is removed.

---

# 9. Read User Input Into an Array

Bash provides the `read` command to accept user input.

Use `-a` to read input into an indexed array.

### Example

```bash
#!/bin/bash

echo "Enter service names separated by spaces:"

read -r -a services

for service in "${services[@]}"
do
    echo "Service: $service"
done
```

Example input:

```text
docker ssh cron nginx
```

Output:

```text
Service: docker
Service: ssh
Service: cron
Service: nginx
```

Explanation:

- `read` accepts input.
- `-r` prevents backslash interpretation.
- `-a services` stores the input words in the `services` array.
- The `for` loop processes each element.

By default, `read -a` uses the characters in `IFS` to split the input.

### Important

This example assumes service names do not contain spaces.

---

# 10. Read a File Into an Array

Bash provides `mapfile` (also called `readarray`) to read lines into an indexed array.

### Example

Create a file:

```bash
cat > servers.txt <<EOF
server1
server2
server3
server4
EOF
```

Read the file:

```bash
#!/bin/bash

mapfile -t servers < servers.txt

for server in "${servers[@]}"
do
    echo "Server: $server"
done
```

Output:

```text
Server: server1
Server: server2
Server: server3
Server: server4
```

Explanation:

- `mapfile` reads lines from standard input into an array.
- `-t` removes the trailing newline character from each line.
- `servers` stores the lines as array elements.
- The loop processes each server.

`mapfile` is a Bash builtin.

Note: This approach loads the entire file into memory. For very large files, reading one line at a time with `while IFS= read -r` may be more appropriate.

---

# 11. String Manipulation in Bash

A string is a sequence of characters.

Examples:

```bash
name="Alex"
environment="Production"
message="Application is healthy"
```

String manipulation means working with text values.

In DevOps scripts, string operations are useful for:

- Extracting filenames and extensions.
- Processing log messages.
- Handling environment names.
- Formatting application output.
- Comparing configuration values.
- Removing unwanted characters.
- Replacing text in variables.

Bash provides built-in parameter expansion for many common string operations.

---

# 12. Find the Length of a String

Use `${#variable}` to get the number of characters in a string.

### Example

```bash
#!/bin/bash

name="Kubernetes"

echo "String: $name"
echo "Length: ${#name}"
```

Output:

```text
String: Kubernetes
Length: 10
```

Explanation:

- `${#name}` returns the string length.
- The result is the number of characters in the variable.

### Another Example

```bash
#!/bin/bash

message="Hello DevOps"

echo "Length: ${#message}"
```

Output:

```text
Length: 12
```

The space is included in the character count.

---

# 13. Extract a Substring

A substring is a portion of a string.

### Syntax

```bash
${variable:offset:length}
```

- `offset` is the starting position.
- `length` is the number of characters to extract.
- Character positions start at zero.

### Example

```bash
#!/bin/bash

message="Hello DevOps"

echo "${message:0:5}"
```

Output:

```text
Hello
```

Explanation:

- `0` means start from the first character.
- `5` means extract five characters.

### Example 2: Extract Part of an Environment Name

```bash
#!/bin/bash

environment="Production"

echo "${environment:0:4}"
```

Output:

```text
Prod
```

### Example 3: Get Characters From a Position to the End

```bash
#!/bin/bash

message="Hello DevOps"

echo "${message:6}"
```

Output:

```text
DevOps
```

The substring starts at index `6` and includes the remaining characters.

---

# 14. Replace a String

Bash supports pattern-based string replacement.

### Example 1: Replace the First Match

```bash
#!/bin/bash

message="Linux is powerful. Linux is flexible."

result="${message/Linux/Ubuntu}"

echo "$result"
```

Output:

```text
Ubuntu is powerful. Linux is flexible.
```

Explanation:

- `${message/Linux/Ubuntu}` searches for the first matching `Linux`.
- It replaces that match with `Ubuntu`.
- The original variable remains unchanged.

### Example 2: Replace All Matches

```bash
#!/bin/bash

message="Linux is powerful. Linux is flexible."

result="${message//Linux/Ubuntu}"

echo "$result"
```

Output:

```text
Ubuntu is powerful. Ubuntu is flexible.
```

The double slash `//` replaces all matching occurrences.

### Example 3: Store the Replaced Value in the Original Variable

```bash
#!/bin/bash

environment="Production"

environment="${environment/Production/Staging}"

echo "$environment"
```

Output:

```text
Staging
```

---

# 15. Remove a Prefix or Suffix

Bash provides parameter expansion to remove matching patterns from the beginning or end of a string.

### Remove the Shortest Matching Prefix

Syntax:

```bash
${variable#pattern}
```

Example:

```bash
#!/bin/bash

filename="application.log"

echo "${filename#*.}"
```

Output:

```text
log
```

This removes the shortest matching prefix ending with a dot.

### Remove the Longest Matching Prefix

Syntax:

```bash
${variable##pattern}
```

Example:

```bash
#!/bin/bash

filename="application.backup.log"

echo "${filename##*.}"
```

Output:

```text
log
```

This removes the longest matching prefix ending with a dot.

### Remove the Shortest Matching Suffix

Syntax:

```bash
${variable%pattern}
```

Example:

```bash
#!/bin/bash

filename="application.log"

echo "${filename%.*}"
```

Output:

```text
application
```

This removes the shortest matching suffix beginning with a dot.

### Remove the Longest Matching Suffix

Syntax:

```bash
${variable%%pattern}
```

Example:

```bash
#!/bin/bash

filename="application.backup.log"

echo "${filename%%.*}"
```

Output:

```text
application
```

This removes the longest matching suffix beginning with a dot.

### Comparison

| Syntax | Operation |
|---|---|
| `${variable#pattern}` | Removes the shortest matching prefix. |
| `${variable##pattern}` | Removes the longest matching prefix. |
| `${variable%pattern}` | Removes the shortest matching suffix. |
| `${variable%%pattern}` | Removes the longest matching suffix. |

These patterns use Bash filename-style wildcard matching, not regular expressions.

---

# 16. Convert String Case

Bash supports case conversion using parameter expansion.

These features are available in Bash 4 and later.

### Example 1: Convert to Uppercase

```bash
#!/bin/bash

environment="production"

echo "${environment^^}"
```

Output:

```text
PRODUCTION
```

`^^` converts matching lowercase characters to uppercase.

### Example 2: Convert to Lowercase

```bash
#!/bin/bash

environment="PRODUCTION"

echo "${environment,,}"
```

Output:

```text
production
```

`,,` converts matching uppercase characters to lowercase.

### Example 3: Convert the First Character to Uppercase

```bash
#!/bin/bash

environment="production"

echo "${environment^}"
```

Output:

```text
Production
```

`^` converts the first matching character to uppercase.

### Example 4: Convert the First Character to Lowercase

```bash
#!/bin/bash

environment="PRODUCTION"

echo "${environment,}"
```

Output:

```text
pRODUCTION
```

`,` converts the first matching character to lowercase.

---

# 17. Compare Strings in Bash

We can compare two strings using `[[ ]]`.

### Example 1: Check Whether Strings Are Equal

```bash
#!/bin/bash

environment="Production"

if [[ "$environment" == "Production" ]]
then
    echo "Production environment selected."
else
    echo "Different environment selected."
fi
```

Output:

```text
Production environment selected.
```

### Example 2: Check Whether Strings Are Different

```bash
#!/bin/bash

status="Failed"

if [[ "$status" != "Healthy" ]]
then
    echo "Application needs investigation."
fi
```

Output:

```text
Application needs investigation.
```

### Example 3: Check Whether a String Is Empty

Use `-z`.

```bash
#!/bin/bash

environment=""

if [[ -z "$environment" ]]
then
    echo "Environment is empty."
fi
```

Output:

```text
Environment is empty.
```

### Example 4: Check Whether a String Is Not Empty

Use `-n`.

```bash
#!/bin/bash

environment="Production"

if [[ -n "$environment" ]]
then
    echo "Environment is configured."
fi
```

Output:

```text
Environment is configured.
```

### String Comparison Operators

| Operator | Meaning |
|---|---|
| `==` | Strings are equal. |
| `!=` | Strings are different. |
| `-z` | String is empty. |
| `-n` | String is not empty. |

String comparisons are case-sensitive by default.

For example, `Production` and `production` are different strings.

---

# 18. Check Whether a String Contains a Word

Bash supports pattern matching inside `[[ ]]`.

Example:

```bash
#!/bin/bash

message="Application deployment completed successfully"

if [[ "$message" == *"deployment"* ]]
then
    echo "Deployment message found."
else
    echo "Deployment message not found."
fi
```

Output:

```text
Deployment message found.
```

Explanation:

- `*` matches any sequence of characters.
- The pattern checks whether the string contains `deployment`.
- `[[ ]]` supports this pattern matching.

### Example: Check a Log Message

```bash
#!/bin/bash

log_message="ERROR: Database connection failed"

if [[ "$log_message" == *"ERROR"* ]]
then
    echo "Error detected in log message."
fi
```

Output:

```text
Error detected in log message.
```

Note: This is a case-sensitive pattern check. It does not search an entire log file; it checks only the value stored in the variable.

---

# 19. Practical DevOps Examples

## Example 1: Store and Check Multiple Services

```bash
#!/bin/bash

services=("ssh" "cron" "docker" "nginx")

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

- The array stores service names.
- The `for` loop processes each service.
- `systemctl is-active --quiet` checks the current service state.
- The `if` statement displays the result.

This script only checks service status.

## Example 2: Store Server Details in an Associative Array

```bash
#!/bin/bash

declare -A servers

servers[development]="10.0.1.10"
servers[staging]="10.0.2.10"
servers[production]="10.0.3.10"

for environment in "${!servers[@]}"
do
    echo "Environment: $environment"
    echo "Server IP: ${servers[$environment]}"
    echo "----------------------"
done
```

The IP addresses are examples from a private network. Replace them with actual server addresses when using this in a lab.

Explanation:

- Environment names are used as keys.
- Each key stores a server IP address.
- The loop reads the keys and displays their corresponding values.

Associative array order is not guaranteed.

## Example 3: Extract a Log File Extension

```bash
#!/bin/bash

filename="application.log"

extension="${filename##*.}"

echo "File: $filename"
echo "Extension: $extension"
```

Output:

```text
File: application.log
Extension: log
```

Explanation:

- `${filename##*.}` removes everything up to the last dot.
- The remaining value is the extension.

Note: This simple example assumes the filename has an extension.

## Example 4: Convert Environment Name to Uppercase

```bash
#!/bin/bash

environment="production"

environment="${environment^^}"

echo "Environment: $environment"
```

Output:

```text
Environment: PRODUCTION
```

This is useful when a script needs to display environment names consistently.

## Example 5: Validate a Required Variable

```bash
#!/bin/bash

if [[ -z "${DB_HOST:-}" ]]
then
    echo "ERROR: DB_HOST is not configured."
    exit 1
fi

echo "Database host is configured: $DB_HOST"
```

Explanation:

- `${DB_HOST:-}` expands to an empty string if `DB_HOST` is unset or empty.
- `-z` checks whether the resulting value is empty.
- `exit 1` stops the script with a failure status.
- If the variable has a value, the script continues.

This checks whether a variable is configured. It does not prove that the database server is reachable.

## Example 6: Replace Text in a Log Message

```bash
#!/bin/bash

message="Application status: FAILED"

message="${message/FAILED/NEEDS INVESTIGATION}"

echo "$message"
```

Output:

```text
Application status: NEEDS INVESTIGATION
```

This changes the text stored in the variable. It does not modify a log file.

---

# 20. Common Mistakes in Arrays and Strings

## Mistake 1: Forgetting That Array Indexes Start at Zero

Incorrect assumption:

```bash
services=("docker" "ssh" "cron")

echo "${services[1]}"
```

Output:

```text
ssh
```

The first element is at index `0`.

Correct index mapping:

```text
0 = docker
1 = ssh
2 = cron
```

## Mistake 2: Not Quoting Array Expansion

Less safe:

```bash
for service in ${services[@]}
do
    echo "$service"
done
```

Better:

```bash
for service in "${services[@]}"
do
    echo "$service"
done
```

Quoting preserves each array element as a separate value, including values containing spaces.

## Mistake 3: Confusing Array Length With Highest Index

Example:

```bash
#!/bin/bash

services[0]="docker"
services[5]="nginx"

echo "${#services[@]}"
```

Output:

```text
2
```

There are two assigned elements, not six.

## Mistake 4: Using an Indexed Array as an Associative Array

Incorrect:

```bash
#!/bin/bash

services[web]="nginx"
```

For named keys, declare an associative array:

```bash
#!/bin/bash

declare -A services

services[web]="nginx"
```

## Mistake 5: Forgetting the Associative Array Declaration

Always declare an associative array with:

```bash
declare -A array_name
```

Do this before assigning its named keys.

## Mistake 6: Confusing # and % in String Removal

Remember:

- `#` removes a prefix.
- `%` removes a suffix.
- `##` removes the longest matching prefix.
- `%%` removes the longest matching suffix.

## Mistake 7: Expecting String Replacement to Modify the Original Variable

Example:

```bash
message="Linux is useful"

result="${message/Linux/Ubuntu}"

echo "$message"
echo "$result"
```

Output:

```text
Linux is useful
Ubuntu is useful
```

The original variable does not change unless the result is assigned back to it.

---

# 21. Useful Bash Array and String Syntax

| Syntax | Purpose |
|---|---|
| `array=(one two three)` | Creates an indexed array. |
| `declare -A array` | Declares an associative array. |
| `${array[0]}` | Accesses an array element. |
| `"${array[@]}"` | Expands all elements separately. |
| `"${array[*]}"` | Combines all elements into one word when quoted. |
| `${#array[@]}` | Gets the number of assigned elements. |
| `${!array[@]}` | Gets assigned array indexes or associative keys. |
| `array+=("value")` | Appends an element. |
| `unset 'array[0]'` | Removes an array element. |
| `${array[@]:1:2}` | Extracts an array slice. |
| `read -r -a array` | Reads input into an indexed array. |
| `mapfile -t array < file` | Reads file lines into an array. |
| `${#variable}` | Gets string length. |
| `${variable:0:5}` | Extracts a substring. |
| `${variable/old/new}` | Replaces the first matching pattern. |
| `${variable//old/new}` | Replaces all matching patterns. |
| `${variable#pattern}` | Removes the shortest matching prefix. |
| `${variable##pattern}` | Removes the longest matching prefix. |
| `${variable%pattern}` | Removes the shortest matching suffix. |
| `${variable%%pattern}` | Removes the longest matching suffix. |
| `${variable^^}` | Converts the string to uppercase. |
| `${variable,,}` | Converts the string to lowercase. |

---

# 22. Practical Exercises

Complete these exercises in your Ubuntu environment.

## Exercise 1: Create a Service Array

Create an array containing:

```text
docker
ssh
cron
nginx
mysql
```

Requirements:

- Print all array elements.
- Print the first element.
- Print the total number of elements.
- Print each service using a `for` loop.

## Exercise 2: Add and Update Array Elements

Create an array containing:

```text
Linux
Docker
AWS
```

Requirements:

- Add `Kubernetes`.
- Change `AWS` to `Terraform`.
- Print the final array.

Expected values:

```text
Linux
Docker
Terraform
Kubernetes
```

## Exercise 3: Delete an Array Element

Create an array:

```text
Ubuntu
Debian
CentOS
Amazon Linux
```

Requirements:

- Delete the element at index `1`.
- Print the remaining elements.
- Display the number of remaining elements.

## Exercise 4: Create an Associative Array

Create an associative array containing:

| Environment | Server |
|---|---|
| development | dev-server |
| staging | staging-server |
| production | prod-server |

Requirements:

- Use `declare -A`.
- Print all environment names.
- Print each environment and its server.

## Exercise 5: Read User Input Into an Array

Create a script that accepts multiple service names from the user.

Example input:

```text
docker ssh cron nginx
```

Requirements:

- Store the values in an array.
- Print each value separately.
- Display the total number of elements.

## Exercise 6: Read a File Into an Array

Create `servers.txt`:

```text
server1
server2
server3
server4
```

Requirements:

- Use `mapfile -t`.
- Store all lines in an array.
- Print every server.
- Display the number of servers.

## Exercise 7: Find String Length

Create a variable:

```bash
message="Linux for DevOps"
```

Requirements:

- Print the message.
- Display its length.

## Exercise 8: Extract a Substring

Create a variable:

```bash
environment="Production"
```

Requirements:

- Extract the first four characters.
- Extract the last part starting at index `4`.

## Exercise 9: Replace a String

Create:

```bash
message="Linux is useful"
```

Requirements:

- Replace `Linux` with `Ubuntu`.
- Display the original message.
- Display the updated message.

## Exercise 10: Convert String Case

Create:

```bash
environment="production"
```

Requirements:

- Convert it to uppercase.
- Convert it to lowercase.
- Display both results.

## Exercise 11: Extract a File Extension

Create:

```bash
filename="application.backup.log"
```

Requirements:

- Extract the extension.
- Extract the filename without the last extension.
- Display both results.

Expected output:

```text
Extension: log
Filename: application.backup
```

## Exercise 12: Validate an Environment Variable

Write a script that checks whether `DB_HOST` is configured.

Requirements:

- Use `${DB_HOST:-}`.
- Check whether the value is empty.
- Print an error if it is empty.
- Print the configured value if it is present.

Do not assume that a configured hostname is reachable.

---

# 23. Bash Arrays and Strings Interview Questions

### 1. What is an array in Bash?

An array is a variable that stores multiple values.

### 2. What are the two types of arrays in Bash?

- Indexed arrays.
- Associative arrays.

### 3. What is an indexed array?

An indexed array stores values using numerical indexes, starting from zero.

### 4. What is an associative array?

An associative array stores values using named keys.

### 5. How do you declare an associative array?

```bash
declare -A services
```

### 6. How do you access the first element of an indexed array?

```bash
echo "${services[0]}"
```

### 7. How do you print all array elements?

```bash
echo "${services[@]}"
```

For reliable element-by-element processing, use:

```bash
for service in "${services[@]}"
do
    echo "$service"
done
```

### 8. How do you find the number of array elements?

```bash
echo "${#services[@]}"
```

### 9. What is the difference between "${array[@]}" and "${array[*]}"?

When quoted, `"${array[@]}"` expands elements separately, while `"${array[*]}"` combines them into one word.

### 10. How do you add an element to an array?

```bash
services+=("nginx")
```

### 11. How do you remove an array element?

```bash
unset 'services[1]'
```

### 12. How do you get the length of a string?

```bash
echo "${#message}"
```

### 13. How do you extract a substring?

```bash
echo "${message:0:5}"
```

### 14. How do you replace a string?

```bash
echo "${message/Linux/Ubuntu}"
```

### 15. How do you replace all matching occurrences?

```bash
echo "${message//Linux/Ubuntu}"
```

### 16. How do you convert a string to uppercase?

```bash
echo "${message^^}"
```

### 17. How do you convert a string to lowercase?

```bash
echo "${message,,}"
```

### 18. What is the purpose of mapfile?

`mapfile` reads lines from standard input into an indexed array.

### 19. How do you check whether a string is empty?

```bash
if [[ -z "$message" ]]
then
    echo "String is empty."
fi
```

### 20. Why should we quote array expansions?

Quoting helps preserve each array element separately and prevents unwanted word splitting and wildcard expansion.

---

# 24. Important Points to Remember

- Arrays store multiple values in one variable.
- Indexed arrays use numerical indexes starting at zero.
- Associative arrays use named keys.
- Use `declare -A` for associative arrays.
- Use `"${array[@]}"` to process elements separately.
- Use `${#array[@]}` to get the number of assigned elements.
- Use `unset` to delete an array element.
- Use `mapfile -t` to read file lines into an array.
- Use `${#variable}` to get string length.
- Use `${variable:offset:length}` to extract a substring.
- Use `${variable/old/new}` for the first matching replacement.
- Use `${variable//old/new}` for all matching replacements.
- Use `^^` for uppercase and `,,` for lowercase.
- Quote variables and array expansions to avoid unexpected shell behavior.

---

## Next Topic

**Bash Script Error Handling and Debugging**

You will learn:

- Understanding exit codes.
- Using `$?` correctly.
- Handling command failures.
- `exit` and `return`.
- `set -e`, `set -u`, and `set -o pipefail`.
- `trap` and signal handling.
- Bash debugging with `bash -x`.
- Error messages and logging.
- Practical DevOps troubleshooting scripts.
