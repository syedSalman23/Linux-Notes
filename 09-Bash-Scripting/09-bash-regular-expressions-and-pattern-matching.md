
# Bash Regular Expressions and Pattern Matching

## 1. Introduction to Regular Expressions

A regular expression (Regex) is a pattern used to search, match, and validate text.

Regular expressions help us identify specific text patterns instead of searching for only exact words.

For example, imagine an application log contains:

```text
INFO Application started
ERROR Database connection failed
WARNING Memory usage is high
ERROR Request timeout
INFO Health check successful
```

We can search for all error messages using:

```bash
grep -E "ERROR|WARNING" application.log
```

This searches for lines containing either `ERROR` or `WARNING`.

### Why Are Regular Expressions Important in DevOps?

Regular expressions are useful for:

- Searching application logs.
- Finding specific error patterns.
- Extracting IP addresses from logs.
- Validating usernames and environment names.
- Checking whether a value contains only numbers.
- Filtering monitoring output.
- Processing configuration files.
- Identifying HTTP error responses.
- Automating text validation.

Regular expressions are commonly used with:

| Tool | Purpose |
|---|---|
| `grep` | Searches text using patterns. |
| `grep -E` | Uses extended regular expressions. |
| `sed` | Searches and transforms text. |
| `awk` | Filters and processes text. |
| Bash `[[ =~ ]]` | Matches a string against a regular expression. |

---

# 2. Regular Expressions vs Shell Wildcards

Regular expressions and shell wildcards are different.

Both use special characters, but their meanings are not always the same.

### Shell Wildcard Example

```bash
ls *.log
```

This lists filenames ending in `.log`.

Here, `*` means any sequence of characters.

### Regular Expression Example

```bash
grep -E '.*\.log$' filenames.txt
```

This matches lines ending in `.log`.

Here:

- `.` matches one character.
- `*` means zero or more repetitions of the preceding pattern.
- `\.` matches a literal dot.
- `$` means the end of the line.

### Comparison

| Pattern | Shell wildcard meaning | Regex meaning |
|---|---|---|
| `*` | Any sequence of characters. | Zero or more repetitions of the preceding item. |
| `?` | Exactly one character. | Zero or one occurrence of the preceding item in ERE. |
| `.` | Usually a literal dot. | Any single character. |
| `[abc]` | One character from the set. | One character from the set. |

Example:

Shell wildcard:

```bash
ls server*.log
```

Regular expression:

```bash
grep -E '^server.*\.log$' filenames.txt
```

Remember: Shell wildcards and regular expressions are separate pattern-matching systems.

---

# 3. Basic Regular Expressions and Extended Regular Expressions

There are two commonly used regular expression modes with `grep`.

1. Basic Regular Expressions (BRE).
2. Extended Regular Expressions (ERE).

### 3.1 Basic Regular Expressions (BRE)

By default, `grep` uses Basic Regular Expressions.

Example:

```bash
grep 'Linux' application.log
```

This searches for lines containing `Linux`.

In BRE, some special operators require escaping to use their extended meaning.

For example, in GNU grep:

```bash
grep 'Linux\|Docker' application.log
```

This uses GNU grep's BRE alternation extension.

### 3.2 Extended Regular Expressions (ERE)

Use `grep -E` to enable Extended Regular Expressions.

Example:

```bash
grep -E 'Linux|Docker' application.log
```

This searches for lines containing either `Linux` or `Docker`.

With ERE, operators such as these can be used without escaping:

- `+`
- `?`
- `|`
- `()`
- `{}`

### Difference Between BRE and ERE

| Feature | BRE | ERE |
|---|---|---|
| Basic matching | Supported | Supported |
| `.` | Any character | Any character |
| `*` | Zero or more | Zero or more |
| `+` | Escaped form in GNU grep | `+` |
| `?` | Escaped form in GNU grep | `?` |
| `|` | Escaped form in GNU grep | `|` |
| Grouping | `\(...\)` | `(...)` |
| Repetition count | `\{...\}` | `{...}` |

**Best practice:** Use `grep -E` when writing patterns that need alternation, grouping, or `+` and `?` quantifiers.

---

# 4. Understanding Basic Regex Characters

Regular expressions contain normal characters and special characters.

Special characters have specific meanings.

### 4.1 Dot (.)

The dot matches any single character except a newline in normal line-based grep matching.

Example:

```bash
grep -E 'c.t' application.log
```

This can match:

```text
cat
cut
cot
c9t
```

It does not match:

```text
cart
ct
```

Explanation:

- `c` matches the letter c.
- `.` matches one character.
- `t` matches the letter t.

### 4.2 Asterisk (*)

The `*` means zero or more occurrences of the preceding character or pattern.

Example:

```bash
grep -E 'ab*c' application.log
```

This can match:

```text
ac
abc
abbc
abbbc
```

Explanation:

- `a` must appear first.
- `b*` allows zero or more `b` characters.
- `c` must appear at the end of the matching sequence.

Important: `*` does not independently mean any sequence of characters in a regular expression. It repeats the item immediately before it.

### 4.3 Plus (+)

In ERE, `+` means one or more occurrences of the preceding item.

Example:

```bash
grep -E 'ab+c' application.log
```

This can match:

```text
abc
abbc
abbbc
```

It does not match:

```text
ac
```

At least one `b` is required.

### 4.4 Question Mark (?)

In ERE, `?` means zero or one occurrence of the preceding item.

Example:

```bash
grep -E 'colou?r' application.log
```

This can match:

```text
color
colour
```

The letter `u` is optional.

### 4.5 Caret (^)

The `^` symbol matches the beginning of a line.

Example:

```bash
grep -E '^ERROR' application.log
```

This matches lines beginning with `ERROR`.

Example input:

```text
ERROR Database failed
INFO Application started
WARNING Disk usage high
```

Matching output:

```text
ERROR Database failed
```

### 4.6 Dollar Sign ($)

The `$` symbol matches the end of a line.

Example:

```bash
grep -E 'FAILED$' application.log
```

This matches lines ending with `FAILED`.

Example input:

```text
Database FAILED
Application started
Request FAILED
```

Matching output:

```text
Database FAILED
Request FAILED
```

### 4.7 Caret and Dollar Together

Use `^` and `$` to match an entire line.

Example:

```bash
grep -E '^ERROR$' application.log
```

This matches only a line containing exactly:

```text
ERROR
```

It will not match:

```text
ERROR Database failed
```

### Summary

| Symbol | Meaning |
|---|---|
| `.` | Any single character. |
| `*` | Zero or more repetitions of the preceding item. |
| `+` | One or more repetitions in ERE. |
| `?` | Zero or one occurrence in ERE. |
| `^` | Beginning of a line. |
| `$` | End of a line. |

---

# 5. Character Classes

Character classes allow us to match one character from a specific set.

### 5.1 Match Any One of These Characters

Use square brackets:

```text
[abc]
```

This matches one character: `a`, `b`, or `c`.

Example:

```bash
grep -E '[abc]at' words.txt
```

This can match:

```text
cat
bat
```

### 5.2 Match a Range of Lowercase Letters

```text
[a-z]
```

This matches one lowercase English letter from `a` to `z`.

Example:

```bash
grep -E '^[a-z]$' words.txt
```

This matches lines containing exactly one lowercase English letter.

### 5.3 Match a Range of Uppercase Letters

```text
[A-Z]
```

This matches one uppercase English letter.

Example:

```bash
grep -E '^[A-Z]$' words.txt
```

This matches lines containing exactly one uppercase English letter.

### 5.4 Match Numbers

```text
[0-9]
```

This matches one digit from `0` to `9`.

Example:

```bash
grep -E '[0-9]' application.log
```

This finds lines containing at least one digit.

### 5.5 Match Letters and Numbers

```text
[A-Za-z0-9]
```

This matches one uppercase letter, lowercase letter, or digit.

Example:

```bash
grep -E '^[A-Za-z0-9]+$' values.txt
```

This matches lines containing only letters and digits, with at least one character.

### 5.6 Match Multiple Character Types

Example:

```bash
grep -E '^[A-Za-z0-9_-]+$' usernames.txt
```

This matches usernames containing only:

- Uppercase letters.
- Lowercase letters.
- Numbers.
- Underscores.
- Hyphens.

At least one character is required.

### 5.7 Negated Character Class

Use `^` immediately after `[` to match characters that are not in the selected set.

Example:

```text
[^0-9]
```

This matches one character that is not a digit.

Command:

```bash
grep -E '[^0-9]' values.txt
```

This displays lines containing at least one non-digit character.

Important: `^` has a different meaning depending on its position:

- `^ERROR` means the line starts with `ERROR`.
- `[^0-9]` means a character other than a digit.

---

# 6. POSIX Character Classes

POSIX character classes provide predefined character groups.

They are useful when writing portable regular expressions.

| Character class | Meaning |
|---|---|
| `[[:alpha:]]` | Alphabetic characters. |
| `[[:digit:]]` | Digits. |
| `[[:alnum:]]` | Letters and digits. |
| `[[:lower:]]` | Lowercase letters. |
| `[[:upper:]]` | Uppercase letters. |
| `[[:space:]]` | Whitespace characters. |
| `[[:blank:]]` | Space and tab characters. |
| `[[:punct:]]` | Punctuation characters. |
| `[[:xdigit:]]` | Hexadecimal digits. |

### Example 1: Search for Digits

```bash
grep -E '[[:digit:]]' application.log
```

This displays lines containing at least one digit.

### Example 2: Search for Alphabetic Characters

```bash
grep -E '[[:alpha:]]' application.log
```

This displays lines containing at least one alphabetic character.

### Example 3: Match Only Digits

```bash
grep -E '^[[:digit:]]+$' numbers.txt
```

This matches lines containing one or more digits and nothing else.

### Example 4: Match Alphanumeric Values

```bash
grep -E '^[[:alnum:]]+$' values.txt
```

This matches lines containing only letters and numbers.

Character-class behavior can depend on the current locale.

---

# 7. Quantifiers

Quantifiers specify how many times a character or pattern can appear.

These examples use Extended Regular Expressions.

### 7.1 Zero or More: *

```bash
grep -E 'ab*c' words.txt
```

Matches:

```text
ac
abc
abbc
abbbc
```

### 7.2 One or More: +

```bash
grep -E 'ab+c' words.txt
```

Matches:

```text
abc
abbc
abbbc
```

### 7.3 Zero or One: ?

```bash
grep -E 'colou?r' words.txt
```

Matches:

```text
color
colour
```

### 7.4 Exactly a Specific Number of Occurrences: {n}

```bash
grep -E '[0-9]{4}' values.txt
```

Matches lines containing a sequence of exactly four digits within them.

For example:

```text
2026
12345
```

Both lines match because the pattern can match four consecutive digits inside a longer line.

To require the entire line to contain exactly four digits:

```bash
grep -E '^[0-9]{4}$' values.txt
```

### 7.5 At Least a Specific Number of Occurrences: {n,}

```bash
grep -E '[0-9]{4,}' values.txt
```

Matches sequences containing at least four consecutive digits.

### 7.6 Between a Minimum and Maximum: {n,m}

```bash
grep -E '[0-9]{2,4}' values.txt
```

Matches sequences containing between two and four consecutive digits.

### Quantifier Summary

| Quantifier | Meaning |
|---|---|
| `*` | Zero or more. |
| `+` | One or more. |
| `?` | Zero or one. |
| `{3}` | Exactly three. |
| `{3,}` | At least three. |
| `{2,5}` | Between two and five. |

---

# 8. Grouping and Alternation

Grouping and alternation help us create more complex patterns.

### 8.1 Alternation Using |

The `|` symbol means OR in ERE.

Example:

```bash
grep -E 'ERROR|WARNING' application.log
```

This matches lines containing either `ERROR` or `WARNING`.

### Example: Search Multiple Log Levels

```bash
grep -E 'INFO|WARNING|ERROR|CRITICAL' application.log
```

This finds lines containing any of the four log levels.

### 8.2 Grouping Using Parentheses

Parentheses group parts of a regular expression.

Example:

```bash
grep -E '(Docker|Kubernetes) is useful' notes.txt
```

This matches either:

```text
Docker is useful
Kubernetes is useful
```

### 8.3 Combine Grouping and Quantifiers

Example:

```bash
grep -E '(ab){2}' words.txt
```

This matches two consecutive repetitions of `ab`, such as:

```text
abab
```

Another example:

```bash
grep -E '(ERROR|WARNING):' application.log
```

This matches either `ERROR:` or `WARNING:`.

---

# 9. Escaping Special Characters

Some characters have special meanings in regular expressions.

To search for them literally, escape them with a backslash where required.

### Example 1: Search for a Dot

The dot normally matches any character.

To search for an actual dot:

```bash
grep -E '\.' application.log
```

This matches lines containing a literal period.

### Example 2: Search for a Plus Sign

```bash
grep -E '\+' application.log
```

This searches for a literal plus sign.

### Example 3: Search for Parentheses

```bash
grep -E '\(ERROR\)' application.log
```

This searches for the literal text:

```text
(ERROR)
```

### Common Special Characters

| Character | Regex meaning | Literal search |
|---|---|---|
| `.` | Any character | `\.` |
| `*` | Zero or more | `\*` |
| `+` | One or more in ERE | `\+` |
| `?` | Zero or one in ERE | `\?` |
| `(` | Starts a group in ERE | `\(` |
| `)` | Ends a group in ERE | `\)` |
| `[` | Starts a character class | `\[` |
| `]` | Ends a character class | `\]` |
| `^` | Beginning of line | `\^` |
| `$` | End of line | `\$` |
| `\` | Escape character | `\\` |

For searching exact text without interpreting regular expression characters, use `grep -F`.

Example:

```bash
grep -F 'ERROR: Database connection failed.' application.log
```

This searches for the exact text as a fixed string.

---

# 10. Useful Regular Expression Patterns

The following examples use `grep -E` unless stated otherwise.

### 10.1 Match Lines Beginning With a Word

```bash
grep -E '^ERROR' application.log
```

This finds lines beginning with `ERROR`.

### 10.2 Match Lines Ending With a Word

```bash
grep -E 'FAILED$' application.log
```

This finds lines ending with `FAILED`.

### 10.3 Match Lines Containing Only Numbers

```bash
grep -E '^[0-9]+$' values.txt
```

This matches one or more digits and nothing else.

### 10.4 Match Lines Containing Only Letters

```bash
grep -E '^[A-Za-z]+$' values.txt
```

This matches lines containing only English letters.

### 10.5 Match Alphanumeric Values

```bash
grep -E '^[A-Za-z0-9]+$' values.txt
```

This matches values containing only letters and digits.

### 10.6 Match an Optional Prefix

```bash
grep -E '^https?://' urls.txt
```

This matches lines beginning with either:

```text
http://
https://
```

Explanation:

- `http` is required.
- `s?` makes the letter `s` optional.
- `://` must follow.

This checks only a URL prefix, not whether the entire URL is valid.

### 10.7 Match a Four-Digit Year

```bash
grep -E '^[0-9]{4}$' years.txt
```

This matches lines containing exactly four digits.

### 10.8 Match a Basic Date Shape

```bash
grep -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}$' dates.txt
```

This matches values shaped like:

```text
2026-12-23
2025-01-15
```

Important: This validates the text format only. It does not prove that the date is a real calendar date.

### 10.9 Match a Basic IP Address Shape

```bash
grep -E '^([0-9]{1,3}\.){3}[0-9]{1,3}$' ips.txt
```

This matches values shaped like:

```text
192.168.1.10
10.0.0.1
172.16.0.5
```

Explanation:

- `[0-9]{1,3}` matches one to three digits.
- `\.` matches a literal dot.
- `(...)` groups the address section.
- `{3}` repeats that section three times.
- The final `[0-9]{1,3}` matches the last section.
- `^` and `$` require the complete line to match.

Important: This pattern checks the basic shape only. It does not validate that each octet is between 0 and 255. For production IP validation, use a dedicated parser or validation tool.

### 10.10 Match Common HTTP Error Status Codes

Assume the third field contains the HTTP status code:

```text
GET /health 200
GET /login 500
POST /api/users 503
GET /profile 404
```

Command:

```bash
grep -E ' [45][0-9]{2}$' access.log
```

This matches lines ending with a three-digit status code beginning with `4` or `5`.

It is suitable for this example log format. Real access logs may need a different pattern.

---

# 11. Searching Regular Expressions With grep

`grep` is one of the most commonly used regular expression tools in Linux.

### 11.1 Basic grep

```bash
grep 'ERROR' application.log
```

Searches for lines containing `ERROR`.

### 11.2 Extended Regular Expressions

```bash
grep -E 'ERROR|WARNING' application.log
```

Supports extended operators such as `|`, `+`, `?`, and grouping.

### 11.3 Case-Insensitive Search

```bash
grep -i 'error' application.log
```

Matches uppercase and lowercase variations.

### 11.4 Search for Whole Words

```bash
grep -w 'error' application.log
```

Matches `error` as a whole word rather than part of a longer word.

### 11.5 Search for a Fixed String

```bash
grep -F 'database.connection' application.log
```

Searches for the literal text, including the dot.

### 11.6 Show Only Matching Text

```bash
grep -E -o '[0-9]{3}' application.log
```

Displays matching three-digit sequences rather than entire lines.

### 11.7 Count Matching Lines

```bash
grep -E -c 'ERROR|WARNING' application.log
```

Counts lines containing either pattern.

### 11.8 Search Multiple Files

```bash
grep -E 'ERROR|CRITICAL' *.log
```

Searches matching log files in the current directory.

### 11.9 Search Recursively

```bash
grep -rE 'ERROR|CRITICAL' /var/log
```

Searches recursively under `/var/log`.

### 11.10 Exclude Specific Files

```bash
grep -rE 'ERROR' /var/log --exclude='*.gz'
```

This excludes files ending in `.gz`.

---

# 12. Regular Expressions in Bash Using =~

Bash supports regular expression matching directly inside `[[ ]]`.

The operator `=~` checks whether a string matches a regular expression.

### Basic Syntax

```bash
if [[ "$variable" =~ regex ]]
then
    commands
else
    commands
fi
```

Bash uses Extended Regular Expression syntax for `=~`.

### Example 1: Check Whether a Value Contains Only Numbers

```bash
#!/bin/bash

value="12345"

if [[ "$value" =~ ^[0-9]+$ ]]
then
    echo "Value contains only numbers."
else
    echo "Value is not numeric."
fi
```

Output:

```text
Value contains only numbers.
```

Explanation:

- `[[ ]]` performs the test.
- `=~` compares the value against the regular expression.
- `^` requires the match to start at the beginning.
- `[0-9]+` matches one or more digits.
- `$` requires the match to end at the end of the string.

Together, the pattern checks the entire string.

### Example 2: Validate a Username

```bash
#!/bin/bash

username="devops_user01"

if [[ "$username" =~ ^[a-zA-Z][a-zA-Z0-9_-]*$ ]]
then
    echo "Username format is valid."
else
    echo "Username format is invalid."
fi
```

This pattern requires:

- The first character to be a letter.
- Remaining characters to be letters, digits, underscores, or hyphens.
- At least one character.

This is an example validation rule, not a universal Linux username policy.

### Example 3: Validate an Environment Name

```bash
#!/bin/bash

environment="production"

if [[ "$environment" =~ ^(development|staging|production)$ ]]
then
    echo "Valid environment."
else
    echo "Invalid environment."
fi
```

The allowed values are:

- development
- staging
- production

The `|` operator provides the OR condition.

### Example 4: Store the Regular Expression in a Variable

```bash
#!/bin/bash

value="12345"
pattern='^[0-9]+$'

if [[ "$value" =~ $pattern ]]
then
    echo "Valid numeric value."
else
    echo "Invalid numeric value."
fi
```

Important:

Do not quote the regular expression variable on the right side of `=~` when you want Bash to interpret it as a regular expression.

For example:

```bash
[[ "$value" =~ $pattern ]]
```

Using:

```bash
[[ "$value" =~ "$pattern" ]]
```

makes the quoted pattern behave as a literal string in Bash rather than as the intended regular expression.

### Example 5: Capture Groups Using BASH_REMATCH

Bash can store matched groups in the `BASH_REMATCH` array.

```bash
#!/bin/bash

date_value="2026-12-23"

pattern='^([0-9]{4})-([0-9]{2})-([0-9]{2})$'

if [[ "$date_value" =~ $pattern ]]
then
    echo "Year: ${BASH_REMATCH[1]}"
    echo "Month: ${BASH_REMATCH[2]}"
    echo "Day: ${BASH_REMATCH[3]}"
else
    echo "Invalid date format."
fi
```

Output:

```text
Year: 2026
Month: 12
Day: 23
```

Explanation:

- `BASH_REMATCH[0]` contains the complete match.
- `BASH_REMATCH[1]` contains the first captured group.
- `BASH_REMATCH[2]` contains the second captured group.
- `BASH_REMATCH[3]` contains the third captured group.

The array is updated by a successful `=~` match.

---

# 13. Understanding Regex in sed

`sed` supports regular expressions for searching and text replacement.

### Example 1: Replace Lines Starting With ERROR

```bash
sed 's/^ERROR/PROBLEM/' application.log
```

This replaces `ERROR` only when it appears at the beginning of a line.

### Example 2: Replace Lines Ending With FAILED

```bash
sed 's/FAILED$/UNSUCCESSFUL/' application.log
```

This replaces `FAILED` only when it appears at the end of a line.

### Example 3: Remove Lines Containing Numbers Only

```bash
sed '/^[0-9][0-9]*$/d' values.txt
```

This deletes lines containing only one or more digits from the output.

This is written using Basic Regular Expression syntax.

### Example 4: Use Extended Regular Expressions With sed

```bash
sed -E 's/(ERROR|WARNING)/ALERT/g' application.log
```

This replaces both `ERROR` and `WARNING` with `ALERT`.

`-E` enables extended regular expressions.

By default, sed prints the transformed output. It does not modify the original file unless an in-place editing option such as `-i` is used.

---

# 14. Regex in awk

`awk` also supports regular expressions.

It is useful when you need to filter records based on patterns.

### Example 1: Search for Error Records

```bash
awk '/ERROR/ {print}' application.log
```

This displays lines containing `ERROR`.

### Example 2: Match Lines Starting With ERROR

```bash
awk '/^ERROR/ {print}' application.log
```

This selects lines starting with `ERROR`.

### Example 3: Match Lines Ending With FAILED

```bash
awk '/FAILED$/ {print}' application.log
```

This selects lines ending with `FAILED`.

### Example 4: Match Numeric Fields

Create a file:

```text
Alex 50000
John 60000
David 45000
```

Run:

```bash
awk '$2 ~ /^[0-9]+$/ {print $1, $2}' employees.txt
```

Explanation:

- `$2` refers to the second field.
- `~` checks whether a field matches a regular expression.
- `^[0-9]+$` matches a string containing only digits.
- `print` displays the selected fields.

### Example 5: Select Records Not Matching a Pattern

```bash
awk '$0 !~ /ERROR/ {print}' application.log
```

This displays lines that do not contain `ERROR`.

---

# 15. Practical DevOps Examples

## Example 1: Find All Error and Warning Messages

Create `application.log`:

```bash
cat > application.log <<EOF
INFO Application started
ERROR Database connection failed
WARNING Memory usage is high
INFO Request completed
CRITICAL Application unavailable
ERROR Connection timeout
EOF
```

Command:

```bash
grep -E 'ERROR|WARNING|CRITICAL' application.log
```

This finds lines containing any of the three log levels.

## Example 2: Find Lines Starting With a Timestamp

Assume the log format is:

```text
2026-12-23 10:00:00 INFO Application started
2026-12-23 10:01:00 ERROR Database failed
```

Command:

```bash
grep -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}' application.log
```

This identifies lines beginning with a date-shaped value.

It does not validate whether the date is a real calendar date.

## Example 3: Extract IPv4-Like Values From Logs

Assume the log contains:

```text
Client connected from 192.168.1.10
Request received from 10.0.0.25
Application started successfully
```

Command:

```bash
grep -E -o '([0-9]{1,3}\.){3}[0-9]{1,3}' application.log
```

This extracts values with the basic IPv4 address shape.

Remember that the pattern does not enforce the valid range of each octet.

## Example 4: Find HTTP Error Responses

Assume `access.log` contains:

```text
GET /health 200
GET /login 500
POST /api/users 503
GET /profile 404
GET /home 200
```

Command:

```bash
grep -E ' [45][0-9]{2}$' access.log
```

This identifies lines ending with HTTP status codes in the 400 or 500 ranges.

## Example 5: Validate a Port Number's Basic Format

```bash
#!/bin/bash

port="8080"

if [[ "$port" =~ ^[0-9]{1,5}$ ]]
then
    echo "Port has a numeric format."
else
    echo "Invalid port format."
fi
```

This checks that the value contains between one and five digits.

It does not check whether the number is within the usable TCP/UDP port range.

For a simple range check as well:

```bash
#!/bin/bash

port="8080"

if [[ "$port" =~ ^[0-9]{1,5}$ ]] &&
   (( 10#$port >= 1 && 10#$port <= 65535 ))
then
    echo "Port number is within the valid range."
else
    echo "Invalid port number."
fi
```

The `10#` prefix tells Bash to interpret the value as decimal, including values with leading zeroes.

## Example 6: Validate an Environment Name

```bash
#!/bin/bash

environment="staging"

if [[ "$environment" =~ ^(development|staging|production)$ ]]
then
    echo "Environment accepted."
else
    echo "Invalid environment."
    exit 1
fi
```

This ensures that only the three defined environment names are accepted.

## Example 7: Find Lines Containing a Database Error

```bash
grep -Ei 'database.*(failed|error|refused)' application.log
```

Explanation:

- `-E` enables extended regular expressions.
- `-i` ignores case.
- `database` must appear before the matching error term.
- `.*` allows any sequence of characters between them.
- `(failed|error|refused)` matches one of the listed words.

This is useful when searching for different database-related failure messages.

It is a text pattern search, not proof of the underlying database failure cause.

## Example 8: Create a Script to Validate an Input Value

```bash
#!/bin/bash

value="$1"

if [ "$#" -ne 1 ]
then
    echo "Usage: bash validate-number.sh VALUE"
    exit 1
fi

if [[ "$value" =~ ^[0-9]+$ ]]
then
    echo "Valid numeric input."
else
    echo "Invalid numeric input."
    exit 1
fi
```

Run:

```bash
bash validate-number.sh 12345
```

Output:

```text
Valid numeric input.
```

Invalid example:

```bash
bash validate-number.sh abc123
```

Output:

```text
Invalid numeric input.
```

The script checks that exactly one argument is provided and that it contains only digits.

## Example 9: Count Error Levels Using Regex

```bash
#!/bin/bash

log_file="application.log"

if [ ! -r "$log_file" ]
then
    echo "ERROR: Log file is missing or unreadable."
    exit 1
fi

error_count=$(grep -E -c 'ERROR|CRITICAL' "$log_file" || true)
warning_count=$(grep -c 'WARNING' "$log_file" || true)

echo "Critical and error lines: $error_count"
echo "Warning lines: $warning_count"
```

This provides a basic count of matching log lines.

For production use, distinguish normal no-match results from actual grep errors rather than treating all failures as zero.

---

# 16. Common Regex Mistakes

## Mistake 1: Confusing * With Any Sequence of Characters

Incorrect assumption:

```text
*
```

means any sequence of characters in a regular expression.

Correct:

- `*` repeats the preceding item zero or more times.
- `.*` matches any sequence of characters, including an empty sequence.

Example:

```bash
grep -E '^ERROR.*FAILED$' application.log
```

This matches lines that start with `ERROR` and end with `FAILED`.

## Mistake 2: Forgetting the Anchors

Pattern:

```bash
grep -E '[0-9]+' values.txt
```

This matches lines containing at least one digit.

It may match:

```text
abc123xyz
```

To require the entire line to contain only digits:

```bash
grep -E '^[0-9]+$' values.txt
```

## Mistake 3: Using ERE Operators Without grep -E

Example:

```bash
grep 'ERROR|WARNING' application.log
```

In standard BRE syntax, the unescaped `|` is not alternation.

Correct:

```bash
grep -E 'ERROR|WARNING' application.log
```

## Mistake 4: Forgetting to Escape a Dot

Incorrect:

```bash
grep -E '192.168.1.10' application.log
```

The dots match any character.

Correct:

```bash
grep -E '192\.168\.1\.10' application.log
```

For a literal IP string, you can also use:

```bash
grep -F '192.168.1.10' application.log
```

## Mistake 5: Quoting the Regex Variable in Bash =~

Incorrect for regex matching:

```bash
[[ "$value" =~ "$pattern" ]]
```

Correct:

```bash
[[ "$value" =~ $pattern ]]
```

The right side needs to remain an unquoted regular expression.

## Mistake 6: Assuming a Pattern Validates Real-World Data

Example:

```bash
grep -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}$' dates.txt
```

This checks the date format, not whether the date exists.

Similarly, a basic IPv4 pattern does not validate the range of each octet.

Always distinguish format matching from complete data validation.

## Mistake 7: Using [A-z] for Letters

Avoid:

```text
[A-z]
```

This range can include punctuation characters between uppercase and lowercase letters in character ordering.

Use:

```text
[A-Za-z]
```

This clearly specifies uppercase and lowercase English letters.

---

# 17. Useful Regular Expression Reference

| Pattern | Meaning |
|---|---|
| `.` | Any single character. |
| `*` | Zero or more of the preceding item. |
| `+` | One or more in ERE. |
| `?` | Zero or one in ERE. |
| `^` | Beginning of a line. |
| `$` | End of a line. |
| `[abc]` | One of the listed characters. |
| `[a-z]` | One lowercase letter in the selected range. |
| `[A-Z]` | One uppercase letter in the selected range. |
| `[0-9]` | One digit. |
| `[^0-9]` | One non-digit character. |
| `[[:alpha:]]` | One alphabetic character. |
| `[[:digit:]]` | One digit. |
| `[[:alnum:]]` | One letter or digit. |
| `{3}` | Exactly three repetitions. |
| `{3,}` | At least three repetitions. |
| `{2,5}` | Between two and five repetitions. |
| `(abc)` | Groups a pattern in ERE. |
| `a\|b` | Alternation in GNU grep BRE. |
| `a\|b` | In a quoted Markdown table this may be a literal; use `a|b` as the ERE alternation pattern in commands. |
| `a|b` | Alternation in ERE. |
| `\.` | Literal dot. |
| `\\` | Literal backslash. |

---

# 18. Practical Exercises

Complete these exercises in your Ubuntu environment.

## Exercise 1: Find Error Messages

Create `application.log`:

```text
INFO Application started
ERROR Database connection failed
WARNING Memory usage is high
INFO Request completed
ERROR Application timeout
CRITICAL Application unavailable
```

Requirements:

- Find all `ERROR` lines.
- Find all `WARNING` lines.
- Find both `ERROR` and `CRITICAL`.
- Ignore case when searching for errors.

## Exercise 2: Use Beginning and Ending Anchors

Create `values.txt`:

```text
ERROR Database failed
INFO Application started
Request FAILED
ERROR
WARNING
```

Requirements:

- Find lines beginning with `ERROR`.
- Find lines ending with `FAILED`.
- Find lines containing exactly `ERROR`.

## Exercise 3: Match Numbers

Create `numbers.txt`:

```text
123
12345
abc123
98765
hello
```

Requirements:

- Find lines containing digits.
- Find lines containing only digits.
- Find lines containing exactly five digits.
- Explain the use of `^` and `$`.

## Exercise 4: Use Character Classes

Create `usernames.txt`:

```text
alex
devops_user
user123
123user
admin-user
user@123
```

Requirements:

- Match values containing only letters.
- Match values containing only letters and numbers.
- Match values allowing letters, numbers, underscores, and hyphens.
- Require the username to start with a letter.

## Exercise 5: Use Quantifiers

Create `values.txt`:

```text
a
ab
abb
abbb
ac
```

Requirements:

- Use `*` to match zero or more `b` characters.
- Use `+` to match one or more `b` characters.
- Use `?` to make a character optional.

## Exercise 6: Use Alternation

Create a log file with:

```text
INFO Application started
ERROR Database failed
WARNING Memory high
CRITICAL Application unavailable
INFO Request completed
```

Requirements:

- Search for `ERROR` or `WARNING`.
- Search for `ERROR`, `WARNING`, or `CRITICAL`.
- Count matching lines.

## Exercise 7: Search for Literal Special Characters

Create a file containing:

```text
Application version 2.0
CPU usage is 90%
Path: /var/log/application.log
Price: $100
```

Requirements:

- Search for a literal dot.
- Search for a literal percentage sign.
- Search for a literal dollar sign.
- Use `grep -F` for at least one search.

## Exercise 8: Match Date Formats

Create `dates.txt`:

```text
2026-12-23
2025-01-15
23-12-2026
2026/12/23
2026-1-23
```

Requirements:

- Match lines in `YYYY-MM-DD` format.
- Explain what the regex validates.
- Explain why this does not prove a calendar date is valid.

## Exercise 9: Match IP Address Shapes

Create `ips.txt`:

```text
192.168.1.10
10.0.0.1
999.999.999.999
192.168.1
abc.def.ghi.jkl
```

Requirements:

- Find values that match the basic four-part numeric pattern.
- Explain why `999.999.999.999` also matches.
- Explain the difference between pattern shape and actual IP validation.

## Exercise 10: Use Bash =~

Create a script named:

```text
validate-input.sh
```

Requirements:

- Accept one argument.
- Check whether the argument contains only digits.
- Display a success or failure message.
- Return a non-zero exit status for invalid input.
- Test with numeric and non-numeric values.

## Exercise 11: Use BASH_REMATCH

Create a script that accepts a date in:

```text
YYYY-MM-DD
```

format.

Requirements:

- Use `=~`.
- Capture the year.
- Capture the month.
- Capture the day.
- Display the three captured values separately.

Remember: This validates the date's text structure only.

## Exercise 12: Build a Log Filtering Script

Create a script named:

```text
filter-application-logs.sh
```

Requirements:

1. Accept a log file path as an argument.
2. Check that the argument was provided.
3. Check that the file exists and is readable.
4. Search for `ERROR`, `WARNING`, and `CRITICAL`.
5. Display matching line numbers.
6. Count matching lines.
7. Save matching lines to a separate report file.
8. Do not modify the original log file.
9. Handle a file with no matching lines separately from an actual search error.

---

# 19. Regular Expressions Interview Questions

### 1. What is a regular expression?

A regular expression is a pattern used to search, match, and validate text.

### 2. Why are regular expressions useful in DevOps?

They are useful for searching logs, extracting values, validating input, filtering data, and automating text-processing tasks.

### 3. What is the difference between BRE and ERE?

BRE means Basic Regular Expressions.

ERE means Extended Regular Expressions.

ERE supports operators such as `+`, `?`, `|`, and grouping parentheses without requiring the additional escaping used in BRE.

### 4. What does the dot symbol mean?

The dot matches any single character except a newline in normal line-based grep matching.

### 5. What does the asterisk symbol mean?

The asterisk matches zero or more repetitions of the preceding item.

### 6. What does the plus symbol mean?

In ERE, plus matches one or more repetitions of the preceding item.

### 7. What does the question mark mean?

In ERE, question mark matches zero or one occurrence of the preceding item.

### 8. What is the purpose of ^?

It matches the beginning of a line.

### 9. What is the purpose of $?

It matches the end of a line.

### 10. What is a character class?

A character class matches one character from a selected set or range.

Example:

```text
[0-9]
```

### 11. What does [^0-9] mean?

It matches one character that is not a digit.

### 12. What is the purpose of alternation?

Alternation allows matching one pattern or another.

Example:

```bash
grep -E 'ERROR|WARNING' application.log
```

### 13. What is the purpose of grep -E?

It enables Extended Regular Expressions.

### 14. What is the purpose of grep -F?

It searches for fixed strings instead of interpreting the search text as a regular expression.

### 15. What does =~ do in Bash?

It checks whether a string matches a regular expression inside `[[ ]]`.

### 16. What is BASH_REMATCH?

It is a Bash array containing the complete match and captured groups from a successful `=~` regular expression match.

### 17. Why do we use ^ and $ together?

They ensure the pattern matches the entire line instead of matching only a portion.

### 18. What is the difference between .* and *?

`*` repeats the preceding item zero or more times.

`.*` matches any sequence of characters.

### 19. Can regular expressions validate an IP address?

They can check an IP address's text format. A complete validation must also verify that each IPv4 octet is in the range 0 to 255.

### 20. What is the difference between regex and shell wildcards?

Shell wildcards are mainly used for matching filenames and shell patterns.

Regular expressions are used for searching and matching text according to more detailed pattern rules.

---

# 20. Important Points to Remember

- Regular expressions are patterns used for searching and matching text.
- `grep` uses Basic Regular Expressions by default.
- Use `grep -E` for Extended Regular Expressions.
- `.` matches one character.
- `*` means zero or more repetitions of the preceding item.
- `+` means one or more repetitions in ERE.
- `?` means zero or one occurrence in ERE.
- `^` matches the beginning of a line.
- `$` matches the end of a line.
- `[0-9]` matches one digit.
- `[A-Za-z]` matches an English letter.
- `{n}` specifies an exact repetition count.
- `|` provides alternation in ERE.
- Parentheses provide grouping in ERE.
- Use a backslash to escape special characters when needed.
- Use `grep -F` for literal text searches.
- Use Bash `[[ =~ ]]` for regular expression matching inside scripts.
- Use `BASH_REMATCH` to access captured groups.
- Pattern matching does not always equal complete data validation.
- Test regular expressions with sample input before using them in production scripts.

---

## Next Topic

**Bash Command-Line Arguments and Script Usage**

You will learn:

- What are command-line arguments?
- Positional parameters: `$0`, `$1`, `$2`.
- `$#`, `$@`, and `$*`.
- Reading arguments safely.
- Handling missing arguments.
- Using default values.
- Processing multiple arguments.
- The `shift` command.
- Using `getopts` for command options.
- Building practical DevOps scripts with arguments.
