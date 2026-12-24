
# Bash String Manipulation and Text Processing

## 1. Introduction

In Bash scripting, we frequently work with text.

Examples include:

- Application log messages.
- Server names and IP addresses.
- Configuration values.
- File paths.
- Environment variables.
- Command output.
- Error messages.

Bash provides built-in features for manipulating strings.

Linux also provides text-processing commands such as:

- `grep` - Search for matching text.
- `cut` - Extract fields or sections.
- `tr` - Translate or delete characters.
- `sed` - Search and modify text.
- `awk` - Process structured text and columns.

These tools are commonly used in Linux administration and DevOps automation.

---

## 2. Creating String Variables

A string is a sequence of characters.

Example:

```bash
#!/usr/bin/env bash

name="Linux"
message="Welcome to Linux"

echo "$name"
echo "$message"
```

Output:

```text
Linux
Welcome to Linux
```

### Important

There should be no spaces around `=` when assigning a variable.

Correct:

```bash
name="Linux"
```

Incorrect:

```bash
name = "Linux"
```

Use double quotes around strings, especially when they contain spaces.

Example:

```bash
message="Learning Linux and DevOps"
echo "$message"
```

### Single quotes and double quotes

Double quotes allow variable expansion.

```bash
name="Salman"

echo "Hello $name"
```

Output:

```text
Hello Salman
```

Single quotes treat the content literally.

```bash
name="Salman"

echo 'Hello $name'
```

Output:

```text
Hello $name
```

### Difference

| Quotes | Behavior |
|---|---|
| `" "` | Allows variable expansion and command substitution |
| `' '` | Preserves the content literally |
| No quotes | May allow word splitting and pathname expansion |

**Best practice:** Use quotes around variables when displaying or passing strings to commands.

---

## 3. Finding String Length

Use the following syntax:

```bash
${#variable}
```

Example:

```bash
#!/usr/bin/env bash

name="Kubernetes"

echo "String: $name"
echo "Length: ${#name}"
```

Output:

```text
String: Kubernetes
Length: 10
```

Another example:

```bash
application="employee-api"

echo "Length: ${#application}"
```

Output:

```text
Length: 12
```

### Practical example: Validate an input length

```bash
#!/usr/bin/env bash

username="Salman"

if [[ ${#username} -ge 5 ]]; then
    echo "Username length is valid"
else
    echo "Username is too short"
fi
```

Explanation:

- `${#username}` returns the string length.
- `-ge` means greater than or equal to.
- The condition checks whether the username has at least five characters.

Note: Bash string length counts characters according to the current locale. It is not necessarily the number of bytes for non-ASCII text.

---

## 4. Extracting a Part of a String

Bash supports substring extraction using parameter expansion.

Syntax:

```bash
${variable:offset:length}
```

Where:

- `offset` is the starting position.
- `length` is the number of characters to extract.
- String positions start from `0`.

### Example 1: Extract characters

```bash
#!/usr/bin/env bash

text="Kubernetes"

echo "${text:0:4}"
```

Output:

```text
Kube
```

Explanation:

- Starting position is `0`.
- Extract four characters.

### Example 2: Extract from a specific position

```bash
text="Kubernetes"

echo "${text:4:3}"
```

Output:

```text
rne
```

### Example 3: Extract from a position to the end

```bash
text="Kubernetes"

echo "${text:4}"
```

Output:

```text
rnetes
```

### Example 4: Extract the last characters

```bash
text="employee-api"

echo "${text: -3}"
```

Output:

```text
api
```

The space before `-3` is important in this form of substring expansion.

---

## 5. Removing Prefixes and Suffixes

Bash provides pattern-removal operations.

These are useful when extracting filenames, extensions, and parts of paths.

### 5.1 Remove the shortest matching prefix using `#`

Syntax:

```bash
${variable#pattern}
```

Example:

```bash
filename="application.log"

echo "${filename#*.}"
```

Output:

```text
log
```

Explanation:

- `#` removes the shortest matching prefix.
- `*.` matches everything from the beginning through the first dot.
- The remaining value is `log`.

### 5.2 Remove the longest matching prefix using `##`

Syntax:

```bash
${variable##pattern}
```

Example:

```bash
filename="application.backup.log"

echo "${filename##*.}"
```

Output:

```text
log
```

Here, the longest matching prefix ending with a dot is removed.

### 5.3 Remove the shortest matching suffix using `%`

Syntax:

```bash
${variable%pattern}
```

Example:

```bash
filename="application.backup.log"

echo "${filename%.*}"
```

Output:

```text
application.backup
```

### 5.4 Remove the longest matching suffix using `%%`

Syntax:

```bash
${variable%%pattern}
```

Example:

```bash
filename="application.backup.log"

echo "${filename%%.*}"
```

Output:

```text
application
```

### Summary

| Syntax | Purpose |
|---|---|
| `${variable#pattern}` | Remove shortest matching prefix |
| `${variable##pattern}` | Remove longest matching prefix |
| `${variable%pattern}` | Remove shortest matching suffix |
| `${variable%%pattern}` | Remove longest matching suffix |

### DevOps example: Extract a file extension

```bash
filename="nginx.conf"

extension="${filename##*.}"

echo "File extension: $extension"
```

Output:

```text
File extension: conf
```

This simple example assumes the filename has an extension.

---

## 6. Replacing Text in a String

Bash supports string replacement using parameter expansion.

### 6.1 Replace the first matching pattern

Syntax:

```bash
${variable/pattern/replacement}
```

Example:

```bash
text="Linux is useful"

result="${text/Linux/Ubuntu}"

echo "$result"
```

Output:

```text
Ubuntu is useful
```

Only the first matching occurrence is replaced.

### 6.2 Replace all matching occurrences

Use `//`.

Syntax:

```bash
${variable//pattern/replacement}
```

Example:

```bash
text="Linux Linux Linux"

result="${text//Linux/Ubuntu}"

echo "$result"
```

Output:

```text
Ubuntu Ubuntu Ubuntu
```

### 6.3 Remove matching text

Use an empty replacement.

Example:

```bash
text="application.log"

result="${text//.log/}"

echo "$result"
```

Output:

```text
application
```

### 6.4 Replace spaces with underscores

```bash
text="Linux Server Configuration"

result="${text// /_}"

echo "$result"
```

Output:

```text
Linux_Server_Configuration
```

### Important

Bash parameter expansion is useful for simple string transformations.

For more complex text processing, tools such as `sed` and `awk` are often more suitable.

---

## 7. Converting Uppercase and Lowercase

Bash supports case conversion using parameter expansion.

These operators are available in Bash 4 and later.

### 7.1 Convert to lowercase

Use:

```bash
${variable,,}
```

Example:

```bash
text="LINUX DEVOPS"

echo "${text,,}"
```

Output:

```text
linux devops
```

### 7.2 Convert to uppercase

Use:

```bash
${variable^^}
```

Example:

```bash
text="linux devops"

echo "${text^^}"
```

Output:

```text
LINUX DEVOPS
```

### 7.3 Convert only the first matching character

Use:

```bash
${variable,}
```

This converts the first character to lowercase.

Example:

```bash
text="LINUX"

echo "${text,}"
```

Output:

```text
lINUX
```

Use:

```bash
${variable^}
```

This converts the first character to uppercase.

Example:

```bash
text="linux"

echo "${text^}"
```

Output:

```text
Linux
```

### DevOps example: Normalize an environment name

```bash
#!/usr/bin/env bash

environment="PRODUCTION"

environment="${environment,,}"

echo "Environment: $environment"
```

Output:

```text
Environment: production
```

This is useful when you want to compare environment names without worrying about uppercase or lowercase differences.

---

## 8. Checking Whether a String Contains Text

Bash supports pattern matching inside `[[ ... ]]`.

Example:

```bash
#!/usr/bin/env bash

message="Docker is used for containerization"

if [[ "$message" == *Docker* ]]; then
    echo "Docker found"
else
    echo "Docker not found"
fi
```

Output:

```text
Docker found
```

Explanation:

- `[[ ... ]]` evaluates a Bash conditional expression.
- `==` performs pattern matching in this context.
- `*Docker*` matches any text before or after `Docker`.

### Check whether a string starts with specific text

```bash
filename="application.log"

if [[ "$filename" == application* ]]; then
    echo "Filename starts with application"
fi
```

### Check whether a string ends with specific text

```bash
filename="application.log"

if [[ "$filename" == *.log ]]; then
    echo "This is a log file"
fi
```

### Important

The `*` character is a wildcard in this pattern.

It means zero or more characters.

These are Bash patterns, not regular expressions.

---

## 9. Searching Strings with Regular Expressions

Bash supports regular-expression matching through the `=~` operator inside `[[ ... ]]`.

Example:

```bash
#!/usr/bin/env bash

version="2026"

if [[ "$version" =~ ^[0-9]+$ ]]; then
    echo "The value contains only digits"
else
    echo "The value is not numeric"
fi
```

Output:

```text
The value contains only digits
```

Explanation:

- `=~` performs regular-expression matching.
- `^` means the beginning of the string.
- `[0-9]` matches a digit.
- `+` means one or more repetitions.
- `$` means the end of the string.

### Example: Validate an IPv4-like format

```bash
ip="192.168.1.10"

if [[ "$ip" =~ ^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
    echo "The value has an IPv4-like format"
else
    echo "The value does not match the format"
fi
```

Important:

This checks only the general structure of the string.

It does not validate whether each number is between `0` and `255`.

For complete IP address validation, use a dedicated validation method.

### Example: Check a numeric port value

```bash
port="8080"

if [[ "$port" =~ ^[0-9]+$ ]]; then
    echo "Port contains only digits"
else
    echo "Invalid port format"
fi
```

This checks the format only. It does not confirm that the port is within the valid TCP/UDP port range.

---

## 10. Using Command Substitution to Process Text

Command substitution captures the output of a command.

Syntax:

```bash
result=$(command)
```

Example:

```bash
server_name=$(hostname)

echo "Server: $server_name"
```

Output depends on the system.

### Example: Capture current date

```bash
current_date=$(date +%F)

echo "Date: $current_date"
```

Possible output:

```text
Date: 2026-12-24
```

### Example: Extract root disk usage

```bash
disk_usage=$(df -h / | awk 'NR==2 {print $5}')

echo "Root disk usage: $disk_usage"
```

Possible output:

```text
Root disk usage: 27%
```

### Important

Command substitution removes trailing newline characters from captured output.

It does not preserve every detail of arbitrary command output. Use a file or another method when exact byte-for-byte preservation is required.

---

## 11. Introduction to `grep`

`grep` searches files or input for lines matching a pattern.

Syntax:

```bash
grep "pattern" filename
```

### 11.1 Search for a word

```bash
grep "error" application.log
```

This displays lines containing `error`.

### 11.2 Case-insensitive search

Use `-i`.

```bash
grep -i "error" application.log
```

This matches:

```text
ERROR
Error
error
```

### 11.3 Display line numbers

Use `-n`.

```bash
grep -n "error" application.log
```

Example output:

```text
12:Database connection error
25:Application error
```

The exact line numbers depend on the file.

### 11.4 Search for a word in multiple files

```bash
grep "error" app1.log app2.log
```

### 11.5 Search recursively in directories

Use `-r`.

```bash
grep -r "ERROR" /var/log
```

This searches files under `/var/log` recursively.

You may need elevated permissions to read some log files.

### 11.6 Display only the count of matching lines

Use `-c`.

```bash
grep -c "error" application.log
```

This counts matching lines, not necessarily the total number of occurrences.

### 11.7 Display lines that do not match

Use `-v`.

```bash
grep -v "DEBUG" application.log
```

This displays lines that do not contain `DEBUG`.

### 11.8 Search using extended regular expressions

Use `-E`.

```bash
grep -E "ERROR|FAILED|WARNING" application.log
```

This searches for lines containing any of these alternatives.

### DevOps example: Search application errors

```bash
grep -inE "error|failed|exception" application.log
```

Explanation:

- `-i` ignores case.
- `-n` displays line numbers.
- `-E` enables extended regular expressions.

---

## 12. Introduction to `cut`

The `cut` command extracts sections from each line of text.

It is useful for processing fields separated by delimiters.

Syntax:

```bash
cut OPTION FILE
```

### 12.1 Extract characters by position

Use `-c`.

Example:

```bash
echo "Kubernetes" | cut -c1-4
```

Output:

```text
Kube
```

Explanation:

- `-c` selects character positions.
- `1-4` extracts positions 1 through 4.

### 12.2 Extract fields using a delimiter

Use `-d` and `-f`.

Syntax:

```bash
cut -d'DELIMITER' -fFIELD FILE
```

Example:

```bash
echo "Linux:Docker:AWS" | cut -d':' -f2
```

Output:

```text
Docker
```

Explanation:

- `-d':'` specifies `:` as the delimiter.
- `-f2` selects the second field.

### 12.3 Extract multiple fields

```bash
echo "Linux:Docker:AWS:Kubernetes" | cut -d':' -f1,3
```

Output:

```text
Linux:AWS
```

### 12.4 Extract a range of fields

```bash
echo "Linux:Docker:AWS:Kubernetes" | cut -d':' -f2-4
```

Output:

```text
Docker:AWS:Kubernetes
```

### 12.5 Process `/etc/passwd`

The `/etc/passwd` file uses colon-separated fields.

Display usernames:

```bash
cut -d':' -f1 /etc/passwd
```

Display usernames and login shells:

```bash
cut -d':' -f1,7 /etc/passwd
```

### Important

`cut` works well with simple, fixed delimiters.

It is not a general-purpose CSV parser. CSV files can contain quoted fields, commas inside quoted values, and escaped characters. Use a CSV-aware tool when processing complex CSV data.

---

## 13. Introduction to `tr`

The `tr` command translates, deletes, or squeezes characters.

It reads from standard input and writes to standard output.

### 13.1 Convert lowercase to uppercase

```bash
echo "linux devops" | tr 'a-z' 'A-Z'
```

Output:

```text
LINUX DEVOPS
```

### 13.2 Convert uppercase to lowercase

```bash
echo "LINUX DEVOPS" | tr 'A-Z' 'a-z'
```

Output:

```text
linux devops
```

### 13.3 Replace one character with another

```bash
echo "Linux Server" | tr ' ' '_'
```

Output:

```text
Linux_Server
```

### 13.4 Delete characters

Use `-d`.

Example:

```bash
echo "Linux123" | tr -d '0-9'
```

Output:

```text
Linux
```

Explanation:

- `-d` deletes matching characters.
- `0-9` represents digits.

### 13.5 Remove selected characters

```bash
echo "Linux@123!" | tr -d '@!'
```

Output:

```text
Linux123
```

### 13.6 Squeeze repeated characters

Use `-s`.

Example:

```bash
echo "Linux     DevOps" | tr -s ' '
```

Output:

```text
Linux DevOps
```

Explanation:

`-s` replaces repeated consecutive occurrences of a character with one occurrence.

### 13.7 Replace newlines with spaces

```bash
printf 'Linux\nDocker\nAWS\n' | tr '\n' ' '
```

Output:

```text
Linux Docker AWS
```

### Common character sets

| Character Set | Meaning |
|---|---|
| `a-z` | Lowercase letters |
| `A-Z` | Uppercase letters |
| `0-9` | Digits |
| `[:lower:]` | Lowercase characters |
| `[:upper:]` | Uppercase characters |
| `[:digit:]` | Digits |
| `[:space:]` | Whitespace characters |

Example:

```bash
echo "Linux123" | tr -cd '[:alpha:]'
```

Output:

```text
Linux
```

`-c` complements the selected character set, and `-d` deletes characters outside that set.

---

## 14. Introduction to `sed`

`sed` is a stream editor.

It is commonly used to search, replace, delete, and transform text.

Syntax:

```bash
sed 'COMMAND' filename
```

### 14.1 Replace the first occurrence on each line

Use the `s` command.

Syntax:

```bash
sed 's/OLD/NEW/' filename
```

Example:

```bash
echo "Linux is useful" | sed 's/Linux/Ubuntu/'
```

Output:

```text
Ubuntu is useful
```

### 14.2 Replace all occurrences on each line

Use the `g` flag.

```bash
echo "Linux Linux Linux" | sed 's/Linux/Ubuntu/g'
```

Output:

```text
Ubuntu Ubuntu Ubuntu
```

### 14.3 Case-insensitive replacement

Use the `I` flag with GNU sed.

```bash
echo "Linux linux LINUX" | sed 's/linux/Ubuntu/gI'
```

Output:

```text
Ubuntu Ubuntu Ubuntu
```

Note: The `I` flag is supported by GNU sed but is not part of every sed implementation.

### 14.4 Delete lines containing a pattern

```bash
sed '/DEBUG/d' application.log
```

This displays the file without lines containing `DEBUG`.

It does not modify the original file.

### 14.5 Display a specific line

```bash
sed -n '5p' application.log
```

This displays line 5.

### 14.6 Display a range of lines

```bash
sed -n '5,10p' application.log
```

This displays lines 5 through 10.

### 14.7 Replace text in a file

To modify a file with GNU sed:

```bash
sed -i.bak 's/old-value/new-value/g' config.txt
```

Explanation:

- `-i` modifies the file.
- `.bak` creates a backup named `config.txt.bak`.
- `s/old-value/new-value/g` replaces all matching occurrences on each line.

Important:

Always inspect the file and backup before making configuration changes.

Use a copy of a file for practice instead of testing directly on production configuration files.

### 14.8 Use a different delimiter

If the text contains `/`, use another delimiter.

Example:

```bash
echo "/var/www/html" | sed 's#/var/www#/srv/www#'
```

Output:

```text
/srv/www/html
```

The `#` character is used as the delimiter here instead of `/`.

---

## 15. Introduction to `awk`

`awk` is a text-processing tool that is especially useful for working with columns and structured text.

It processes input line by line and can select fields.

### 15.1 Print an entire line

```bash
awk '{print $0}' application.log
```

`$0` represents the entire current line.

### 15.2 Print the first field

```bash
echo "Linux Docker AWS" | awk '{print $1}'
```

Output:

```text
Linux
```

### 15.3 Print multiple fields

```bash
echo "Linux Docker AWS" | awk '{print $1, $3}'
```

Output:

```text
Linux AWS
```

### 15.4 Print the number of fields

Use `NF`.

```bash
echo "Linux Docker AWS" | awk '{print NF}'
```

Output:

```text
3
```

`NF` represents the number of fields in the current line.

### 15.5 Print the line number

Use `NR`.

```bash
printf 'Linux\nDocker\nAWS\n' | awk '{print NR, $0}'
```

Output:

```text
1 Linux
2 Docker
3 AWS
```

`NR` represents the current record number, usually the line number for ordinary text input.

### 15.6 Use a custom field separator

Use `-F`.

Example:

```bash
echo "Linux:Docker:AWS" | awk -F':' '{print $1, $3}'
```

Output:

```text
Linux AWS
```

### 15.7 Process `/etc/passwd`

Display usernames:

```bash
awk -F':' '{print $1}' /etc/passwd
```

Display usernames and login shells:

```bash
awk -F':' '{print $1, $7}' /etc/passwd
```

### 15.8 Filter rows based on a field

Example:

```bash
printf 'nginx active\nmysql inactive\nredis active\n' |
awk '$2 == "active" {print $1}'
```

Output:

```text
nginx
redis
```

Explanation:

- `$2` refers to the second field.
- `== "active"` checks its value.
- `print $1` displays the first field for matching lines.

### 15.9 Perform calculations

Example:

```bash
printf '10\n20\n30\n' | awk '{total += $1} END {print total}'
```

Output:

```text
60
```

Explanation:

- `total += $1` adds each input value to `total`.
- `END` runs after all input has been processed.
- `print total` displays the final result.

---

## 16. Difference Between `grep`, `cut`, `tr`, `sed`, and `awk`

These commands are often used together, but each has a different purpose.

| Command | Main Purpose | Example |
|---|---|---|
| `grep` | Search matching lines | `grep "ERROR" app.log` |
| `cut` | Extract fields or positions | `cut -d':' -f1 file.txt` |
| `tr` | Translate or delete characters | `tr 'a-z' 'A-Z'` |
| `sed` | Replace or edit text | `sed 's/old/new/g' file.txt` |
| `awk` | Process fields and records | `awk '{print $1}' file.txt` |

### When should you use each command?

Use `grep` when you need to find matching lines.

Use `cut` when the input has simple, consistent delimiters and you need specific fields.

Use `tr` when you need character-level transformations.

Use `sed` when you need to replace or remove text.

Use `awk` when you need to process columns, apply conditions, or perform calculations.

---

## 17. Combining Text-Processing Commands

Linux allows you to combine commands using pipes.

This is especially useful in log analysis.

### Example 1: Search for errors and count them

```bash
grep -i "error" application.log | wc -l
```

Explanation:

1. `grep` finds lines containing `error`.
2. `-i` ignores uppercase and lowercase differences.
3. `wc -l` counts the matching lines.

### Example 2: Extract usernames and sort them

```bash
cut -d':' -f1 /etc/passwd | sort
```

Explanation:

1. `cut` extracts the first field.
2. `sort` sorts the usernames.

### Example 3: Convert text to uppercase

```bash
cat application.log | tr 'a-z' 'A-Z'
```

A simpler version is:

```bash
tr 'a-z' 'A-Z' < application.log
```

The second version avoids using `cat` unnecessarily.

### Example 4: Search for multiple error types

```bash
grep -iE "error|failed|exception" application.log
```

This searches for any of the specified patterns.

### Example 5: Extract IP addresses from a simple log format

Suppose a log contains:

```text
192.168.1.10 GET /index.html
192.168.1.20 POST /login
192.168.1.30 GET /health
```

Command:

```bash
awk '{print $1}' access.log
```

Output:

```text
192.168.1.10
192.168.1.20
192.168.1.30
```

This assumes the first field contains the IP address.

### Example 6: Count requests by HTTP method

Suppose the file contains:

```text
192.168.1.10 GET /index.html
192.168.1.20 POST /login
192.168.1.30 GET /health
192.168.1.40 GET /home
```

Command:

```bash
awk '{print $2}' access.log | sort | uniq -c
```

Possible output:

```text
      3 GET
      1 POST
```

Explanation:

- `awk` extracts the second field.
- `sort` groups matching values together.
- `uniq -c` counts consecutive repeated lines.

`uniq -c` generally requires sorted input to count all identical values correctly.

---

## 18. Practical DevOps Example: Analyze Application Logs

Suppose an application log contains:

```text
2026-12-24 10:00:00 INFO Application started
2026-12-24 10:01:00 ERROR Database connection failed
2026-12-24 10:02:00 INFO Health check passed
2026-12-24 10:03:00 ERROR Redis connection failed
2026-12-24 10:04:00 WARNING High memory usage
```

Create the practice file:

```bash
cat <<EOF > application.log
2026-12-24 10:00:00 INFO Application started
2026-12-24 10:01:00 ERROR Database connection failed
2026-12-24 10:02:00 INFO Health check passed
2026-12-24 10:03:00 ERROR Redis connection failed
2026-12-24 10:04:00 WARNING High memory usage
EOF
```

### Task 1: Display error messages

```bash
grep "ERROR" application.log
```

### Task 2: Count error messages

```bash
grep -c "ERROR" application.log
```

Output:

```text
2
```

### Task 3: Display timestamps and error messages

```bash
awk '$3 == "ERROR" {print $1, $2, $4, $5, $6, $7}' application.log
```

This extracts the date, time, log level, and remaining message fields for error lines.

### Task 4: Display only log levels

```bash
awk '{print $3}' application.log
```

Output:

```text
INFO
ERROR
INFO
ERROR
WARNING
```

### Task 5: Count messages by log level

```bash
awk '{print $3}' application.log | sort | uniq -c
```

Possible output:

```text
      2 ERROR
      2 INFO
      1 WARNING
```

### Task 6: Remove INFO messages from the displayed output

```bash
sed '/INFO/d' application.log
```

The original file is not modified.

### Task 7: Display all log messages in uppercase

```bash
tr 'a-z' 'A-Z' < application.log
```

### Task 8: Search for errors and show line numbers

```bash
grep -in "error" application.log
```

This is a basic log-analysis workflow.

---

## 19. Practical DevOps Example: Process Configuration Values

Suppose an application uses a simple configuration file.

Create:

```text
application.conf
```

Example content:

```text
APP_NAME=employee-api
APP_PORT=8000
APP_ENV=production
```

### Task 1: Display the configuration

```bash
cat application.conf
```

### Task 2: Extract the application name

```bash
grep '^APP_NAME=' application.conf | cut -d'=' -f2-
```

Output:

```text
employee-api
```

Explanation:

- `grep '^APP_NAME='` selects the matching configuration line.
- `cut -d'=' -f2-` extracts everything after the first `=`.

### Task 3: Extract the port

```bash
grep '^APP_PORT=' application.conf | cut -d'=' -f2-
```

Output:

```text
8000
```

### Task 4: Change the environment value in the displayed output

```bash
sed 's/APP_ENV=production/APP_ENV=development/' application.conf
```

The command displays the modified text but does not change the file.

### Important

These examples assume a simple configuration format.

For complex configuration files containing quoted values, escaped delimiters, comments, or multiline values, use a parser designed for that format rather than relying on basic `grep`, `cut`, or `sed` commands.

Do not print sensitive configuration values such as passwords or API tokens into terminal logs.

---

## 20. Common Mistakes in String Manipulation

### Mistake 1: Forgetting to quote variables

Avoid:

```bash
echo $message
```

Prefer:

```bash
echo "$message"
```

Quoting prevents unwanted word splitting and pathname expansion.

### Mistake 2: Using spaces around `=`

Incorrect:

```bash
name = "Linux"
```

Correct:

```bash
name="Linux"
```

### Mistake 3: Confusing Bash patterns with regular expressions

This is Bash pattern matching:

```bash
[[ "$filename" == *.log ]]
```

This is regular-expression matching:

```bash
[[ "$version" =~ ^[0-9]+$ ]]
```

The operators have different purposes.

### Mistake 4: Confusing `#` and `%`

Remember:

- `#` removes a prefix.
- `%` removes a suffix.
- `##` removes the longest matching prefix.
- `%%` removes the longest matching suffix.

### Mistake 5: Forgetting the global replacement flag

```bash
sed 's/Linux/Ubuntu/' file.txt
```

Replaces only the first match on each line.

Use:

```bash
sed 's/Linux/Ubuntu/g' file.txt
```

to replace all matches on each line.

### Mistake 6: Assuming `cut` understands complex CSV

`cut -d','` does not understand quoted commas in CSV fields.

Use a proper CSV parser when the file has complex CSV formatting.

### Mistake 7: Forgetting that `uniq` needs sorted input

Avoid relying on:

```bash
uniq -c file.txt
```

to count values that may appear in different positions.

Use:

```bash
sort file.txt | uniq -c
```

when you need to count all occurrences.

### Mistake 8: Modifying production files directly

Avoid experimenting with commands such as:

```bash
sed -i 's/old/new/g' /etc/application.conf
```

without understanding the effect.

For practice, copy the file first:

```bash
cp application.conf application.conf.backup
```

Then test on the practice copy.

### Mistake 9: Forgetting that `tr` reads standard input

This works:

```bash
echo "linux" | tr 'a-z' 'A-Z'
```

This also works:

```bash
tr 'a-z' 'A-Z' < input.txt
```

`tr` does not normally accept a filename as a positional input argument.

---

## 21. Hands-on Lab

Complete these exercises in your Ubuntu environment.

### Step 1: Create a practice directory

```bash
mkdir -p ~/bash-text-processing-lab

cd ~/bash-text-processing-lab
```

### Step 2: Practice string length

Create `string-length.sh`:

```bash
#!/usr/bin/env bash

text="Linux DevOps"

echo "Text: $text"
echo "Length: ${#text}"
```

Execute:

```bash
bash string-length.sh
```

### Step 3: Practice substring extraction

Create `substring.sh`:

```bash
#!/usr/bin/env bash

text="Kubernetes"

echo "Original: $text"
echo "First four characters: ${text:0:4}"
echo "From position four: ${text:4}"
echo "Last three characters: ${text: -3}"
```

Execute:

```bash
bash substring.sh
```

### Step 4: Practice prefix and suffix removal

Create `filename.sh`:

```bash
#!/usr/bin/env bash

filename="application.backup.log"

echo "Original: $filename"
echo "Extension: ${filename##*.}"
echo "Without extension: ${filename%.*}"
echo "First part: ${filename%%.*}"
```

Execute:

```bash
bash filename.sh
```

### Step 5: Practice string replacement

Create `replace.sh`:

```bash
#!/usr/bin/env bash

text="Linux Linux Docker"

echo "Original: $text"
echo "First replacement: ${text/Linux/Ubuntu}"
echo "All replacements: ${text//Linux/Ubuntu}"
```

Execute:

```bash
bash replace.sh
```

### Step 6: Practice uppercase and lowercase

Create `case-conversion.sh`:

```bash
#!/usr/bin/env bash

text="Linux DevOps"

echo "Original: $text"
echo "Uppercase: ${text^^}"
echo "Lowercase: ${text,,}"
```

Execute:

```bash
bash case-conversion.sh
```

### Step 7: Practice `grep`

Create a log file:

```bash
cat <<EOF > application.log
INFO Application started
ERROR Database connection failed
INFO Health check passed
WARNING High memory usage
ERROR Redis connection failed
EOF
```

Search for errors:

```bash
grep -i "error" application.log
```

Count the errors:

```bash
grep -ic "error" application.log
```

### Step 8: Practice `cut`

```bash
echo "Linux:Docker:AWS:Kubernetes" | cut -d':' -f1,3
```

### Step 9: Practice `tr`

Convert to uppercase:

```bash
echo "linux docker aws" | tr 'a-z' 'A-Z'
```

Remove digits:

```bash
echo "Linux123Docker456" | tr -d '0-9'
```

### Step 10: Practice `sed`

Replace text:

```bash
echo "Linux is useful" | sed 's/Linux/Ubuntu/'
```

Replace all occurrences:

```bash
echo "Linux Linux Linux" | sed 's/Linux/Ubuntu/g'
```

### Step 11: Practice `awk`

Extract the first field:

```bash
echo "Linux Docker AWS" | awk '{print $1}'
```

Count fields:

```bash
echo "Linux Docker AWS" | awk '{print NF}'
```

### Step 12: Combine commands

Count error messages:

```bash
grep -i "error" application.log | wc -l
```

Display error messages in uppercase:

```bash
grep -i "error" application.log | tr 'a-z' 'A-Z'
```

### Step 13: Inspect your practice files

```bash
ls -l
```

You have now practiced Bash string operations and Linux text-processing commands.

---

## 22. Interview Questions and Answers

### Q1. What is string manipulation in Bash?

String manipulation means extracting, searching, replacing, and transforming text stored in variables.

### Q2. How do you find the length of a string?

Use:

```bash
echo "${#variable}"
```

### Q3. How do you extract part of a string?

Use substring expansion:

```bash
${variable:offset:length}
```

### Q4. What is the difference between `#` and `%` in parameter expansion?

`#` removes a matching prefix.

`%` removes a matching suffix.

### Q5. What is the difference between `#` and `##`?

`#` removes the shortest matching prefix.

`##` removes the longest matching prefix.

### Q6. What is the difference between `%` and `%%`?

`%` removes the shortest matching suffix.

`%%` removes the longest matching suffix.

### Q7. How do you replace the first matching string?

```bash
${variable/pattern/replacement}
```

### Q8. How do you replace all matching strings?

```bash
${variable//pattern/replacement}
```

### Q9. How do you convert a string to uppercase?

```bash
echo "${variable^^}"
```

### Q10. How do you convert a string to lowercase?

```bash
echo "${variable,,}"
```

### Q11. What is the purpose of `grep`?

`grep` searches input or files for lines that match a pattern.

### Q12. What is the purpose of `cut`?

`cut` extracts selected characters or fields from each line.

### Q13. What is the purpose of `tr`?

`tr` translates, deletes, or squeezes characters.

### Q14. What is the purpose of `sed`?

`sed` is a stream editor used to search, replace, delete, and transform text.

### Q15. What is the purpose of `awk`?

`awk` processes text line by line and is useful for extracting fields, filtering records, and performing calculations.

### Q16. What is the difference between `grep` and `awk`?

`grep` is mainly used to find matching lines.

`awk` is designed for processing records and fields, applying conditions, and performing calculations.

### Q17. What does `NF` mean in awk?

`NF` represents the number of fields in the current record.

### Q18. What does `NR` mean in awk?

`NR` represents the current record number, normally the input line number.

### Q19. What is the difference between `sed` and `tr`?

`sed` performs stream editing using patterns and commands.

`tr` performs character-level translation, deletion, and squeezing.

### Q20. How do you search for multiple patterns using grep?

Use `-E`:

```bash
grep -E "ERROR|FAILED|WARNING" application.log
```

### Q21. How do you count matching lines using grep?

Use:

```bash
grep -c "ERROR" application.log
```

### Q22. Why is text processing important in DevOps?

It helps analyze logs, extract configuration values, filter command output, identify errors, and automate server administration tasks.

---

## 23. Important Commands and Concepts Summary

| Command / Syntax | Purpose |
|---|---|
| `${#variable}` | Find string length |
| `${variable:0:4}` | Extract a substring |
| `${variable#pattern}` | Remove shortest matching prefix |
| `${variable##pattern}` | Remove longest matching prefix |
| `${variable%pattern}` | Remove shortest matching suffix |
| `${variable%%pattern}` | Remove longest matching suffix |
| `${variable/pattern/replacement}` | Replace first matching pattern |
| `${variable//pattern/replacement}` | Replace all matching patterns |
| `${variable^^}` | Convert to uppercase |
| `${variable,,}` | Convert to lowercase |
| `[[ "$text" == *word* ]]` | Check Bash pattern match |
| `[[ "$text" =~ regex ]]` | Check regular-expression match |
| `grep "pattern" file` | Search matching lines |
| `grep -i "pattern" file` | Search without case sensitivity |
| `grep -n "pattern" file` | Display matching line numbers |
| `grep -c "pattern" file` | Count matching lines |
| `grep -v "pattern" file` | Display non-matching lines |
| `cut -d':' -f1 file` | Extract a field |
| `cut -c1-5 file` | Extract character positions |
| `tr 'a-z' 'A-Z'` | Convert lowercase to uppercase |
| `tr -d '0-9'` | Delete digits |
| `tr -s ' '` | Squeeze repeated spaces |
| `sed 's/old/new/g' file` | Replace matching text |
| `sed -n '5p' file` | Display a specific line |
| `sed '/pattern/d' file` | Remove matching lines from displayed output |
| `awk '{print $1}' file` | Print first field |
| `awk '{print NF}' file` | Count fields in a record |
| `awk '{print NR, $0}' file` | Display record number and line |
| `awk -F':' '{print $1}' file` | Use a custom field separator |

---

## 24. Key Takeaways

1. Strings store text in Bash variables.
2. Use `${#variable}` to find string length.
3. Use `${variable:offset:length}` to extract a substring.
4. Use `#`, `##`, `%`, and `%%` to remove matching prefixes or suffixes.
5. Use `/` and `//` for string replacement.
6. Use `^^` and `,,` for uppercase and lowercase conversion.
7. Use `[[ ... ]]` for Bash pattern matching.
8. Use `=~` for regular-expression matching.
9. Use `grep` to search text.
10. Use `cut` to extract fields.
11. Use `tr` to translate or delete characters.
12. Use `sed` to edit and transform text.
13. Use `awk` to process fields and records.
14. Combine commands with pipes to build practical text-processing workflows.

**String manipulation and text-processing commands are essential for Linux log analysis, configuration processing, and DevOps automation.**

---

## 25. Next Topic

**Bash Command-Line Arguments, Getopts, and Script Options**

In the next document, we will learn:

- Passing arguments to Bash scripts.
- Positional parameters such as `$1`, `$2`, and `$@`.
- Difference between script arguments and function arguments.
- Using `$#` to count arguments.
- Using `shift` to process arguments.
- Handling optional arguments.
- Using `getopts` for short options.
- Building command-line tools with options such as `-f`, `-v`, and `-h`.
