
# Bash Operators and Conditional Statements

## 1. Introduction

Conditional statements allow a Bash script to make decisions based on specific conditions.

For example:

- If disk usage exceeds 80%, display a warning.
- If a service is running, display its status.
- If a directory exists, continue execution.
- If a command fails, display an error.
- If the user provides incorrect input, stop the script.

Bash provides different operators and conditional statements to implement this logic.

In this document, we will learn:

1. Arithmetic operators.
2. Comparison operators.
3. String operators.
4. File test operators.
5. Logical operators.
6. `if`, `elif`, and `else`.
7. `case` statements.
8. Practical DevOps examples.

## 2. What Is an Operator?

An operator is a symbol or keyword used to perform an operation on values or variables.

Example:

```bash
a=10
b=5

result=$((a + b))

echo "$result"
```

Output:

```text
15
```

Here:

- `a` and `b` are variables.
- `+` is an arithmetic operator.
- `$(( ))` performs arithmetic expansion.
- `result` stores the calculated value.

## 3. Arithmetic Operators

Arithmetic operators perform mathematical calculations.

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition | `10 + 5` |
| `-` | Subtraction | `10 - 5` |
| `*` | Multiplication | `10 * 5` |
| `/` | Division | `10 / 5` |
| `%` | Modulus (remainder) | `10 % 3` |
| `**` | Exponentiation | `2 ** 3` |

### 3.1 Addition

```bash
#!/usr/bin/env bash

a=10
b=5

result=$((a + b))

echo "Addition: $result"
```

Output:

```text
Addition: 15
```

### 3.2 Subtraction

```bash
#!/usr/bin/env bash

a=10
b=5

result=$((a - b))

echo "Subtraction: $result"
```

Output:

```text
Subtraction: 5
```

### 3.3 Multiplication

```bash
#!/usr/bin/env bash

a=10
b=5

result=$((a * b))

echo "Multiplication: $result"
```

Output:

```text
Multiplication: 50
```

### 3.4 Division

```bash
#!/usr/bin/env bash

a=10
b=5

result=$((a / b))

echo "Division: $result"
```

Output:

```text
Division: 2
```

Bash arithmetic uses integer arithmetic by default. It does not directly provide ordinary floating-point calculations.

### 3.5 Modulus

Modulus returns the remainder after division.

```bash
#!/usr/bin/env bash

result=$((10 % 3))

echo "Remainder: $result"
```

Output:

```text
Remainder: 1
```

### 3.6 Exponentiation

```bash
#!/usr/bin/env bash

result=$((2 ** 3))

echo "Result: $result"
```

Output:

```text
Result: 8
```

### Important: Division by Zero

Never divide by zero.

For example:

```bash
result=$((10 / 0))
```

This causes an arithmetic error.

Always validate the divisor before performing division.

## 4. Arithmetic Comparison Operators

Arithmetic comparison operators compare integer values.

These operators are commonly used inside `[[ ]]` and `(( ))`.

| Operator | Meaning |
|---|---|
| `-eq` | Equal to |
| `-ne` | Not equal to |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-ge` | Greater than or equal to |
| `-le` | Less than or equal to |

Example:

```bash
#!/usr/bin/env bash

a=10
b=5

if [[ "$a" -gt "$b" ]]; then
    echo "a is greater than b"
fi
```

Output:

```text
a is greater than b
```

### 4.1 Equal To: -eq

```bash
a=10
b=10

if [[ "$a" -eq "$b" ]]; then
    echo "Both values are equal"
fi
```

### 4.2 Not Equal To: -ne

```bash
a=10
b=5

if [[ "$a" -ne "$b" ]]; then
    echo "Values are different"
fi
```

### 4.3 Greater Than: -gt

```bash
a=20
b=10

if [[ "$a" -gt "$b" ]]; then
    echo "a is greater than b"
fi
```

### 4.4 Less Than: -lt

```bash
a=5
b=10

if [[ "$a" -lt "$b" ]]; then
    echo "a is less than b"
fi
```

### 4.5 Greater Than or Equal: -ge

```bash
a=10
b=10

if [[ "$a" -ge "$b" ]]; then
    echo "a is greater than or equal to b"
fi
```

### 4.6 Less Than or Equal: -le

```bash
a=5
b=10

if [[ "$a" -le "$b" ]]; then
    echo "a is less than or equal to b"
fi
```

## 5. String Comparison Operators

String operators compare text values.

| Operator | Meaning |
|---|---|
| `=` | Strings are equal |
| `==` | Strings are equal in Bash |
| `!=` | Strings are different |
| `-z` | String length is zero |
| `-n` | String length is non-zero |

### 5.1 Compare Two Strings

```bash
#!/usr/bin/env bash

name="Linux"

if [[ "$name" == "Linux" ]]; then
    echo "Operating system matched"
fi
```

Output:

```text
Operating system matched
```

### 5.2 Check Whether Strings Are Different

```bash
environment="development"

if [[ "$environment" != "production" ]]; then
    echo "This is not the production environment"
fi
```

### 5.3 Check Whether a String Is Empty

Use `-z`:

```bash
name=""

if [[ -z "$name" ]]; then
    echo "Name is empty"
fi
```

### 5.4 Check Whether a String Is Not Empty

Use `-n`:

```bash
name="Salman"

if [[ -n "$name" ]]; then
    echo "Name is provided"
fi
```

### Important

Use quotes around variable expansions in string comparisons.

Example:

```bash
if [[ "$name" == "Linux" ]]; then
    echo "Matched"
fi
```

This makes the code easier to read and avoids unexpected behavior with empty values or special characters.

## 6. File Test Operators

File test operators check whether files and directories exist and whether they have specific properties.

These are very useful in Linux administration and DevOps automation.

| Operator | Meaning |
|---|---|
| `-e` | Path exists |
| `-f` | Regular file exists |
| `-d` | Directory exists |
| `-r` | Path is readable |
| `-w` | Path is writable |
| `-x` | Path is executable or searchable |
| `-s` | File exists and has a size greater than zero |
| `-L` | Symbolic link exists |

### 6.1 Check Whether a File Exists

```bash
#!/usr/bin/env bash

file="/etc/passwd"

if [[ -e "$file" ]]; then
    echo "Path exists"
fi
```

### 6.2 Check Whether It Is a Regular File

```bash
file="/etc/passwd"

if [[ -f "$file" ]]; then
    echo "Regular file exists"
fi
```

### 6.3 Check Whether a Directory Exists

```bash
directory="/var/log"

if [[ -d "$directory" ]]; then
    echo "Directory exists"
fi
```

### 6.4 Check Read Permission

```bash
file="/etc/passwd"

if [[ -r "$file" ]]; then
    echo "File is readable"
fi
```

### 6.5 Check Write Permission

```bash
file="/tmp/test.txt"

if [[ -w "$file" ]]; then
    echo "File is writable by the current process"
fi
```

### 6.6 Check Execute Permission

```bash
file="/usr/bin/bash"

if [[ -x "$file" ]]; then
    echo "File is executable"
fi
```

For a directory, `-x` checks whether the current process can search or traverse it.

### 6.7 Check Whether a File Is Empty

```bash
file="/tmp/test.txt"

if [[ -s "$file" ]]; then
    echo "File contains data"
else
    echo "File is empty or does not exist"
fi
```

### 6.8 Check Whether a Symbolic Link Exists

```bash
path="/var/log"

if [[ -L "$path" ]]; then
    echo "Path is a symbolic link"
fi
```

`-L` can identify a symbolic link even if its target is missing.

## 7. Logical Operators

Logical operators combine multiple conditions.

| Operator | Meaning |
|---|---|
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |

### 7.1 Logical AND

Both conditions must be true.

Example:

```bash
#!/usr/bin/env bash

age=25
country="India"

if [[ "$age" -ge 18 && "$country" == "India" ]]; then
    echo "Both conditions are true"
fi
```

### 7.2 Logical OR

At least one condition must be true.

```bash
#!/usr/bin/env bash

environment="development"

if [[ "$environment" == "development" || "$environment" == "testing" ]]; then
    echo "Non-production environment"
fi
```

### 7.3 Logical NOT

The `!` operator reverses a condition's result.

```bash
#!/usr/bin/env bash

file="/tmp/application.log"

if [[ ! -f "$file" ]]; then
    echo "Application log file does not exist"
fi
```

### Important: Short-Circuit Evaluation

With `&&`, Bash skips the second command if the first command fails.

With `||`, Bash skips the second command if the first command succeeds.

Example:

```bash
mkdir test-directory && echo "Directory created"
```

The message is displayed only if the directory creation succeeds.

## 8. Understanding if Statement

The `if` statement executes commands when a condition is true.

Syntax:

```bash
if [[ condition ]]; then
    commands
fi
```

Example:

```bash
#!/usr/bin/env bash

number=10

if [[ "$number" -gt 5 ]]; then
    echo "Number is greater than 5"
fi
```

Output:

```text
Number is greater than 5
```

### Explanation

- `if` starts the condition.
- `[[ condition ]]` evaluates the condition.
- `then` starts the commands to execute when it is true.
- `fi` ends the conditional block.

## 9. Understanding if-else Statement

The `else` block executes when the `if` condition is false.

Syntax:

```bash
if [[ condition ]]; then
    commands
else
    commands
fi
```

Example:

```bash
#!/usr/bin/env bash

number=3

if [[ "$number" -gt 5 ]]; then
    echo "Number is greater than 5"
else
    echo "Number is not greater than 5"
fi
```

Output:

```text
Number is not greater than 5
```

## 10. Understanding if-elif-else Statement

Use `elif` when you need to check multiple conditions.

Syntax:

```bash
if [[ condition1 ]]; then
    commands
elif [[ condition2 ]]; then
    commands
else
    commands
fi
```

Example:

```bash
#!/usr/bin/env bash

marks=75

if [[ "$marks" -ge 90 ]]; then
    echo "Grade A"

elif [[ "$marks" -ge 70 ]]; then
    echo "Grade B"

elif [[ "$marks" -ge 50 ]]; then
    echo "Grade C"

else
    echo "Fail"
fi
```

Output:

```text
Grade B
```

Bash checks the conditions from top to bottom.

The first matching condition executes, and the remaining branches are skipped.

## 11. Understanding case Statement

The `case` statement is useful when comparing one value against multiple possible patterns.

Syntax:

```bash
case "$variable" in
    pattern1)
        commands
        ;;
    pattern2)
        commands
        ;;
    *)
        default_commands
        ;;
esac
```

Important syntax:

- `case` starts the statement.
- `in` introduces the patterns.
- `)` separates a pattern from its commands.
- `;;` ends a case branch.
- `*` is the default pattern.
- `esac` ends the statement.

### Example: Environment Selection

```bash
#!/usr/bin/env bash

environment="$1"

case "$environment" in
    development)
        echo "Development environment selected"
        ;;
    testing)
        echo "Testing environment selected"
        ;;
    production)
        echo "Production environment selected"
        ;;
    *)
        echo "Invalid environment"
        ;;
esac
```

Execute:

```bash
bash environment.sh development
```

Output:

```text
Development environment selected
```

Execute:

```bash
bash environment.sh production
```

Output:

```text
Production environment selected
```

Execute:

```bash
bash environment.sh staging
```

Output:

```text
Invalid environment
```

### Example: Multiple Patterns

You can match multiple patterns in one branch using `|`.

```bash
#!/usr/bin/env bash

read -r -p "Enter yes or no: " answer

case "$answer" in
    yes|YES|y|Y)
        echo "You selected Yes"
        ;;
    no|NO|n|N)
        echo "You selected No"
        ;;
    *)
        echo "Invalid input"
        ;;
esac
```

## 12. Understanding [[ ]] and [ ]

Both forms are used for conditional testing in Bash.

### Single Brackets

```bash
if [ "$a" -eq "$b" ]; then
    echo "Equal"
fi
```

`[` is a command. It requires a closing `]` and proper spacing.

### Double Brackets

```bash
if [[ "$a" -eq "$b" ]]; then
    echo "Equal"
fi
```

`[[ ]]` is a Bash conditional expression.

It supports features such as:

- Logical operators.
- Pattern matching.
- Safer handling of many special characters.
- String and numeric comparisons.

For Bash scripts, `[[ ]]` is generally a good choice for conditions.

### Arithmetic Conditions

You can also use arithmetic evaluation with `(( ))`.

```bash
number=10

if (( number > 5 )); then
    echo "Number is greater than 5"
fi
```

Inside `(( ))`, use arithmetic operators such as:

- `>`
- `<`
- `==`
- `!=`
- `>=`
- `<=`

You do not need `$` before variable names inside arithmetic expressions.

## 13. Practical DevOps Example: Disk Usage Alert

A server's disk usage should be monitored regularly.

Let's create a script that checks root filesystem usage and displays a warning when usage reaches a threshold.

Create:

```bash
nano disk-check.sh
```

Add:

```bash
#!/usr/bin/env bash

threshold=80

usage=$(df -P / | awk 'NR==2 {gsub("%","",$5); print $5}')

if [[ "$usage" -ge "$threshold" ]]; then
    echo "WARNING: Disk usage is ${usage}%"
else
    echo "Disk usage is normal: ${usage}%"
fi
```

Execute:

```bash
bash disk-check.sh
```

Example output:

```text
Disk usage is normal: 25%
```

The actual output depends on your server.

### Explanation

`df -P /`

Displays usage for the root filesystem in a predictable format.

`awk 'NR==2 ...'`

Reads the second output line and extracts the usage percentage.

`gsub("%","",$5)`

Removes the percent symbol from the fifth field.

`threshold=80`

Sets the warning threshold to 80%.

`-ge`

Checks whether usage is greater than or equal to the threshold.

This script only displays a warning. It does not automatically delete files or change disk configuration.

## 14. Practical DevOps Example: Check Whether a Service Is Running

Create:

```bash
nano service-check.sh
```

Add:

```bash
#!/usr/bin/env bash

service_name="ssh"

if systemctl is-active --quiet "$service_name"; then
    echo "$service_name service is running"
else
    echo "$service_name service is not active"
fi
```

Execute:

```bash
bash service-check.sh
```

### Explanation

`systemctl is-active --quiet`

Checks whether the service is active.

- If active, the command returns exit status `0`.
- If not active, it returns a non-zero status.

The `if` statement uses the command's exit status to decide which message to display.

This script checks service status. It does not start, stop, or restart the service.

## 15. Practical DevOps Example: Check Whether a Directory Exists

Create:

```bash
nano directory-check.sh
```

Add:

```bash
#!/usr/bin/env bash

directory="/var/log"

if [[ -d "$directory" ]]; then
    echo "Directory exists: $directory"
else
    echo "Directory does not exist: $directory"
fi
```

Execute:

```bash
bash directory-check.sh
```

This type of check is useful before running backup or log-processing scripts.

## 16. Practical DevOps Example: Validate Deployment Environment

Create:

```bash
nano deploy-check.sh
```

Add:

```bash
#!/usr/bin/env bash

environment="$1"

if [[ -z "$environment" ]]; then
    echo "Usage: $0 <development|testing|production>"
    exit 1
fi

case "$environment" in
    development|testing|production)
        echo "Valid deployment environment: $environment"
        ;;
    *)
        echo "Invalid deployment environment: $environment"
        exit 1
        ;;
esac

echo "Environment validation completed"
```

Execute:

```bash
bash deploy-check.sh development
```

Output:

```text
Valid deployment environment: development
Environment validation completed
```

Try an invalid environment:

```bash
bash deploy-check.sh staging
```

Output:

```text
Invalid deployment environment: staging
```

This script validates an environment name. It does not perform an actual deployment.

## 17. Common Beginner Mistakes

### Mistake 1: Missing Spaces Inside [[ ]]

Incorrect:

```bash
if [["$a" -gt 5 ]]; then
    echo "Greater"
fi
```

Correct:

```bash
if [[ "$a" -gt 5 ]]; then
    echo "Greater"
fi
```

### Mistake 2: Forgetting fi

Incorrect:

```bash
if [[ "$a" -gt 5 ]]; then
    echo "Greater"
```

Correct:

```bash
if [[ "$a" -gt 5 ]]; then
    echo "Greater"
fi
```

### Mistake 3: Using = for Numeric Comparison

For numeric comparisons, prefer:

```bash
if [[ "$a" -eq "$b" ]]; then
    echo "Equal"
fi
```

Use `==` for string equality.

### Mistake 4: Forgetting ;; in case

Incorrect:

```bash
case "$environment" in
    development)
        echo "Development"
    production)
        echo "Production"
        ;;
esac
```

Correct:

```bash
case "$environment" in
    development)
        echo "Development"
        ;;
    production)
        echo "Production"
        ;;
esac
```

### Mistake 5: Comparing Numbers as Strings

Do not use string comparison when numeric comparison is intended.

For example:

```bash
[[ "10" > "2" ]]
```

This performs a string comparison, not a numeric comparison.

Use:

```bash
[[ 10 -gt 2 ]]
```

### Mistake 6: Not Quoting Variable Expansions

Prefer:

```bash
if [[ -f "$file" ]]; then
    echo "File exists"
fi
```

Quoting helps handle paths containing spaces.

## 18. Practical Exercises

Complete these exercises on your Ubuntu environment.

### Exercise 1: Compare Two Numbers

Create:

```text
compare.sh
```

Requirements:

1. Create two variables.
2. Store two integer values.
3. Compare the values.
4. Display which value is greater.
5. Display a message if both are equal.

### Exercise 2: Check Positive, Negative, or Zero

Create:

```text
number-check.sh
```

Requirements:

1. Read a number from the user.
2. If the number is greater than zero, display `Positive`.
3. If the number is less than zero, display `Negative`.
4. Otherwise, display `Zero`.

### Exercise 3: Check String Input

Create:

```text
input-check.sh
```

Requirements:

1. Ask the user for a name.
2. Check whether the input is empty.
3. If empty, display an error.
4. Otherwise, display a welcome message.

### Exercise 4: Check File and Directory

Create:

```text
file-check.sh
```

Requirements:

1. Accept a path as the first argument.
2. Check whether the path exists.
3. If it is a regular file, display `Regular file`.
4. If it is a directory, display `Directory`.
5. If it does not exist, display `Path not found`.

### Exercise 5: Grade Calculator

Create:

```text
grade.sh
```

Requirements:

1. Read marks from the user.
2. Validate that marks are between 0 and 100.
3. Display Grade A for marks 90 and above.
4. Display Grade B for marks 70–89.
5. Display Grade C for marks 50–69.
6. Display Fail for marks below 50.
7. Reject invalid values.

### Exercise 6: Environment Selection

Create:

```text
environment.sh
```

Requirements:

1. Accept an environment as the first argument.
2. Use a `case` statement.
3. Support `development`, `testing`, and `production`.
4. Display the selected environment.
5. Display an error for unsupported values.

### Exercise 7: Disk Usage Monitoring

Create:

```text
disk-check.sh
```

Requirements:

1. Check root filesystem usage.
2. Extract the percentage.
3. Set a threshold of 80%.
4. Display a warning when usage is 80% or higher.
5. Otherwise, display a normal status.

### Exercise 8: Service Status Check

Create:

```text
service-check.sh
```

Requirements:

1. Accept a service name as an argument.
2. Validate that the argument is provided.
3. Use `systemctl is-active --quiet`.
4. Display whether the service is active.
5. Do not start or restart the service.

Test with:

```bash
bash service-check.sh ssh
```

## 19. Interview Questions and Answers

### Q1. What are operators in Bash?

Operators are symbols or keywords used to perform mathematical calculations, comparisons, and logical operations.

### Q2. What is the difference between -eq and ==?

- `-eq` compares integer values.
- `==` compares strings inside Bash `[[ ]]`.

### Q3. What is the difference between -gt and -lt?

- `-gt` means greater than.
- `-lt` means less than.

### Q4. What is the purpose of -z?

It checks whether a string is empty.

### Q5. What is the purpose of -n?

It checks whether a string is non-empty.

### Q6. How do you check whether a file exists?

```bash
if [[ -e "$file" ]]; then
    echo "Path exists"
fi
```

### Q7. What is the difference between -f and -d?

- `-f` checks for a regular file.
- `-d` checks for a directory.

### Q8. What is the difference between && and ||?

- `&&` requires both conditions to succeed.
- `||` requires at least one condition to succeed.

### Q9. What is an if statement?

It executes commands when a condition evaluates to true.

### Q10. What is the difference between if and if-else?

- `if` executes a block when a condition is true.
- `if-else` provides an alternative block when the condition is false.

### Q11. What is elif?

`elif` allows a script to check additional conditions when earlier conditions are false.

### Q12. What is a case statement?

A `case` statement compares a value against multiple patterns and executes the matching branch.

### Q13. What is the difference between [ ] and [[ ]]?

`[ ]` is a command used for conditional testing. `[[ ]]` is a Bash conditional expression with additional features.

### Q14. What is the purpose of fi?

`fi` marks the end of an `if` conditional block.

### Q15. How do you check whether a systemd service is active?

```bash
systemctl is-active SERVICE_NAME
```

### Q16. How do you check disk usage in a Bash script?

Use `df` to retrieve filesystem usage and conditions to compare the usage against a threshold.

### Q17. What does exit 1 do?

It terminates the script and returns exit status `1`, conventionally indicating failure.

## 20. Important Operators Reference

### Arithmetic Operators

| Operator | Purpose |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Remainder |
| `**` | Exponentiation |

### Numeric Comparison

| Operator | Purpose |
|---|---|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-ge` | Greater than or equal |
| `-le` | Less than or equal |

### String Comparison

| Operator | Purpose |
|---|---|
| `=` | Equal strings |
| `==` | Equal strings in Bash |
| `!=` | Different strings |
| `-z` | Empty string |
| `-n` | Non-empty string |

### File Test Operators

| Operator | Purpose |
|---|---|
| `-e` | Path exists |
| `-f` | Regular file |
| `-d` | Directory |
| `-r` | Readable |
| `-w` | Writable |
| `-x` | Executable or searchable |
| `-s` | File has non-zero size |
| `-L` | Symbolic link |

### Logical Operators

| Operator | Purpose |
|---|---|
| `&&` | AND |
| `||` | OR |
| `!` | NOT |

## 21. Key Takeaways

- Operators perform calculations and comparisons.
- Arithmetic operators work with integer values.
- Numeric comparison uses `-eq`, `-gt`, `-lt`, and related operators.
- String comparison uses `==` and `!=`.
- File test operators check files and directories.
- Logical operators combine conditions.
- `if` executes commands when a condition is true.
- `elif` checks additional conditions.
- `else` handles the remaining case.
- `case` is useful for multiple pattern-based choices.
- `[[ ]]` is generally preferred for conditions in Bash scripts.
- Conditional statements are essential for DevOps automation.
