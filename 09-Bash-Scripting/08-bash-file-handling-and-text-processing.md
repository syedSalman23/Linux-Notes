
# Bash File Handling and Text Processing

## 1. Introduction to File Handling and Text Processing

File handling means creating, reading, writing, updating, and managing files using Linux commands and Bash scripts.

Text processing means searching, filtering, extracting, and modifying text data.

These operations are important in Linux and DevOps because many system activities generate text files and logs.

### Why Are These Topics Important in DevOps?

You may need to:

- Read application log files.
- Search for errors in logs.
- Extract specific fields from command output.
- Count failed login attempts.
- Check application configuration files.
- Process multiple log files.
- Extract information from CSV files.
- Generate reports using Bash scripts.
- Monitor application and system activity.

Common Linux text-processing tools:

| Command | Purpose |
|---|---|
| `cat` | Displays file contents. |
| `less` | Views files page by page. |
| `head` | Displays the beginning of a file. |
| `tail` | Displays the end of a file. |
| `grep` | Searches for matching text. |
| `cut` | Extracts selected fields or characters. |
| `awk` | Processes text using fields and patterns. |
| `sed` | Searches and transforms text streams. |
| `sort` | Sorts lines. |
| `uniq` | Removes or counts adjacent duplicate lines. |
| `wc` | Counts lines, words, and bytes or characters. |
| `tee` | Displays output and writes it to a file. |

---

# 2. Understanding File Redirection

Redirection allows us to control where command input and output go.

Linux provides three standard streams:

| Stream | File descriptor | Purpose |
|---|---:|---|
| Standard input | `0` | Receives input. |
| Standard output | `1` | Displays normal output. |
| Standard error | `2` | Displays error messages. |

### 2.1 Redirect Output Using >

The `>` operator redirects standard output to a file.

Example:

```bash
echo "Hello Linux" > message.txt
```

This creates `message.txt` if it does not exist.

If the file already exists, its previous content is replaced.

Read the file:

```bash
cat message.txt
```

Output:

```text
Hello Linux
```

### 2.2 Append Output Using >>

The `>>` operator adds output to the end of a file.

Example:

```bash
echo "Learning Bash scripting" >> message.txt
```

Read the file:

```bash
cat message.txt
```

Output:

```text
Hello Linux
Learning Bash scripting
```

The existing content is preserved.

### Difference Between > and >>

| Operator | Purpose |
|---|---|
| `>` | Creates a file or replaces its contents. |
| `>>` | Creates a file if needed or appends to existing content. |

**Important:** Be careful with `>`. It can erase the existing contents of a file.

### 2.3 Redirect Input Using <

The `<` operator takes input from a file.

Example:

```bash
sort < names.txt
```

This sends the contents of `names.txt` to the standard input of `sort`.

It is equivalent in purpose to:

```bash
sort names.txt
```

For commands that accept filenames directly, passing the filename is often simpler.

### 2.4 Redirect Standard Error Using 2>

Example:

```bash
ls /invalid-directory 2> error.log
```

The error message is written to `error.log`.

The normal output stream is not redirected.

### 2.5 Redirect Both Standard Output and Standard Error

```bash
ls /etc /invalid-directory > result.log 2>&1
```

Explanation:

- `> result.log` redirects standard output.
- `2>&1` redirects standard error to the same destination as standard output.
- Both streams are written to `result.log`.

### 2.6 Hide Command Output

```bash
command > /dev/null 2>&1
```

This hides both normal output and error messages.

Important: Hiding output does not mean the command succeeded. Check its exit status when success matters.

---

# 3. Creating and Writing Files

Bash provides several ways to create and write files.

### 3.1 Create an Empty File

Use `touch`:

```bash
touch application.log
```

This creates an empty file if it does not exist.

If the file already exists, `touch` normally updates its access and modification timestamps.

### 3.2 Write Content Using echo

```bash
echo "Application started" > application.log
```

This writes one line to the file, replacing existing content.

### 3.3 Write Multiple Lines Using printf

```bash
printf "Linux\nDocker\nKubernetes\n" > tools.txt
```

Read the file:

```bash
cat tools.txt
```

Output:

```text
Linux
Docker
Kubernetes
```

`printf` provides more predictable formatting than `echo` when writing structured text.

### 3.4 Append Content Using printf

```bash
printf "Terraform\nAnsible\n" >> tools.txt
```

This appends two additional lines.

### 3.5 Create a File Using a Here Document

A here document allows us to provide multiple lines of input directly to a command.

Example:

```bash
cat > services.txt <<EOF
ssh
cron
docker
nginx
EOF
```

Explanation:

- `cat` receives the text as input.
- `>` redirects the output into `services.txt`.
- `<<EOF` starts the here document.
- The final `EOF` marks its end.

This is useful when creating configuration files or test data in scripts.

### 3.6 Append Using a Here Document

```bash
cat >> services.txt <<EOF
mysql
redis
EOF
```

This appends the new content without removing existing lines.

---

# 4. Reading File Contents

Linux provides several commands to read files.

## 4.1 cat

The `cat` command displays the entire content of a file.

```bash
cat services.txt
```

It is useful for small files.

For large files, use `less` or `tail` instead of printing everything at once.

## 4.2 less

The `less` command displays a file page by page.

```bash
less /var/log/syslog
```

Useful keyboard shortcuts:

| Key | Purpose |
|---|---|
| `Space` | Move forward one page. |
| `b` | Move backward one page. |
| `/word` | Search for a word. |
| `n` | Move to the next search result. |
| `N` | Move to the previous search result. |
| `g` | Go to the beginning. |
| `G` | Go to the end. |
| `q` | Quit. |

## 4.3 head

The `head` command displays the beginning of a file.

By default, it displays the first ten lines.

```bash
head application.log
```

Display the first five lines:

```bash
head -n 5 application.log
```

Use it when you need to inspect the beginning of a file.

## 4.4 tail

The `tail` command displays the end of a file.

By default, it displays the last ten lines.

```bash
tail application.log
```

Display the last five lines:

```bash
tail -n 5 application.log
```

## 4.5 Monitor Logs in Real Time Using tail -f

```bash
tail -f application.log
```

This displays new lines as they are appended to the file.

To stop following the file, press:

```text
CTRL + C
```

A commonly useful alternative is:

```bash
tail -F application.log
```

`-F` retries if the file is temporarily unavailable and can follow a file again after it is recreated, which is useful with some log rotation setups.

## 4.6 Display Line Numbers Using nl

```bash
nl -ba application.log
```

This displays the file with line numbers, including blank lines.

Another option is:

```bash
cat -n application.log
```

---

# 5. Reading a File Line by Line in Bash

A Bash script can process a file one line at a time.

### Syntax

```bash
while IFS= read -r line
do
    commands
done < filename
```

Explanation:

- `while` repeats the reading operation.
- `read` reads one line.
- `IFS=` preserves leading and trailing whitespace.
- `-r` prevents backslashes from being treated as escape characters.
- `$line` contains the current line.
- `< filename` provides the file as input.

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

Create a script:

```bash
#!/bin/bash

while IFS= read -r server
do
    echo "Server: $server"
done < servers.txt
```

Output:

```text
Server: server1
Server: server2
Server: server3
Server: server4
```

### Handle a File Without a Final Newline

Some files do not end with a newline character.

Use:

```bash
while IFS= read -r line || [[ -n "$line" ]]
do
    echo "$line"
done < servers.txt
```

The additional condition ensures that a final non-empty line is processed even when there is no newline at the end of the file.

### Practical Example: Count Lines in a File

```bash
#!/bin/bash

file="servers.txt"
count=0

while IFS= read -r line || [[ -n "$line" ]]
do
    count=$((count + 1))
done < "$file"

echo "Total lines: $count"
```

This counts the lines read from the file, including a final non-empty line without a newline terminator.

---

# 6. Searching Text Using grep

`grep` searches for lines that match a pattern.

It is commonly used for log analysis and troubleshooting.

### 6.1 Basic Search

Example file:

```bash
cat > application.log <<EOF
INFO: Application started
ERROR: Database connection failed
INFO: User logged in
WARNING: Memory usage is high
ERROR: Request failed
EOF
```

Search for `ERROR`:

```bash
grep "ERROR" application.log
```

Output:

```text
ERROR: Database connection failed
ERROR: Request failed
```

### 6.2 Case-Insensitive Search Using -i

```bash
grep -i "error" application.log
```

This matches `ERROR`, `Error`, and `error`.

### 6.3 Display Matching Line Numbers Using -n

```bash
grep -n "ERROR" application.log
```

Example output:

```text
2:ERROR: Database connection failed
5:ERROR: Request failed
```

### 6.4 Search for a Whole Word Using -w

```bash
grep -w "ERROR" application.log
```

This searches for `ERROR` as a whole word rather than matching it as part of a longer word.

### 6.5 Display Only the Number of Matching Lines Using -c

```bash
grep -c "ERROR" application.log
```

Output:

```text
2
```

This counts the matching lines, not every occurrence of the pattern within those lines.

### 6.6 Display Lines That Do Not Match Using -v

```bash
grep -v "INFO" application.log
```

This displays lines that do not contain `INFO`.

### 6.7 Search Recursively Using -r

```bash
grep -r "ERROR" /var/log
```

This searches files under `/var/log` recursively.

Permission errors may appear when the current user cannot read some files.

Avoid using `sudo` automatically. First check whether elevated access is necessary.

### 6.8 Show Only Matching Text Using -o

```bash
grep -o "ERROR" application.log
```

This prints only the matching text from each matching line.

### 6.9 Show Lines Before and After a Match

Use `-A` to display lines after a match:

```bash
grep -A 2 "ERROR" application.log
```

Use `-B` to display lines before a match:

```bash
grep -B 2 "ERROR" application.log
```

Use `-C` to display lines before and after a match:

```bash
grep -C 2 "ERROR" application.log
```

These options are useful for understanding the context around an error.

### 6.10 Search Multiple Patterns Using -E

```bash
grep -E "ERROR|WARNING" application.log
```

This searches for either `ERROR` or `WARNING`.

The `|` character means OR in the extended regular expression.

### 6.11 Search for a Literal String Using -F

```bash
grep -F "connection refused" application.log
```

`-F` searches for fixed text instead of interpreting the search string as a regular expression.

This is helpful when searching for text containing characters such as `.`, `*`, or `[`.

### 6.12 Check Whether a Pattern Exists Using -q

```bash
if grep -q "ERROR" application.log
then
    echo "Errors found."
else
    echo "No errors found."
fi
```

`-q` suppresses normal matching output.

The script checks the exit status:

- `0`: At least one match was found.
- `1`: No match was found.
- `2` or another error status: A problem occurred.

For more precise error handling, distinguish no matches from an actual search error:

```bash
#!/bin/bash

if grep -q "ERROR" application.log
then
    echo "Errors found."
else
    status=$?

    if [ "$status" -eq 1 ]
    then
        echo "No errors found."
    else
        echo "Unable to search the log file."
        exit 1
    fi
fi
```

---

# 7. Extract Fields Using cut

The `cut` command extracts selected fields or character positions from each line.

It is especially useful for delimited text files.

### 7.1 Extract a Field Using -d and -f

Create a file:

```bash
cat > users.csv <<EOF
name,role,location
Alex,DevOps Engineer,India
John,Cloud Engineer,USA
David,Linux Administrator,UK
EOF
```

Extract the first field:

```bash
cut -d ',' -f 1 users.csv
```

Output:

```text
name
Alex
John
David
```

Explanation:

- `-d ','` sets the delimiter to a comma.
- `-f 1` selects the first field.

### 7.2 Extract Multiple Fields

```bash
cut -d ',' -f 1,2 users.csv
```

This displays the first and second fields.

### 7.3 Extract a Field Range

```bash
cut -d ',' -f 1-2 users.csv
```

This extracts fields one through two.

### 7.4 Extract the Last Field

```bash
cut -d ',' -f 3 users.csv
```

This extracts the third field.

### 7.5 Extract Characters Using -c

```bash
echo "Kubernetes" | cut -c 1-5
```

Output:

```text
Kuber
```

`-c 1-5` selects characters from position one through five.

### Practical Example: Extract Usernames From /etc/passwd

```bash
cut -d ':' -f 1 /etc/passwd
```

Explanation:

- `/etc/passwd` contains colon-separated fields.
- `-d ':'` selects the colon as the delimiter.
- `-f 1` extracts the first field.
- The first field contains the account name.

Important: `cut` works with simple delimiters. It is not a full CSV parser and does not correctly handle every CSV format, especially fields containing quoted commas.

---

# 8. Text Processing Using awk

`awk` is a powerful text-processing tool.

It is commonly used to:

- Extract columns.
- Filter records.
- Perform calculations.
- Process command output.
- Generate reports.
- Analyze log files.

### 8.1 Basic awk Syntax

```bash
awk 'pattern { action }' filename
```

Explanation:

- `awk` processes input line by line.
- `pattern` determines which lines are selected.
- `action` specifies what to do with those lines.
- `filename` is the input file.

### 8.2 Understanding Fields

Create a file:

```bash
cat > employees.txt <<EOF
Alex DevOps 50000
John Cloud 60000
David Linux 45000
EOF
```

Display the first field:

```bash
awk '{print $1}' employees.txt
```

Output:

```text
Alex
John
David
```

By default, awk treats whitespace as the field separator.

Field variables:

| Variable | Meaning |
|---|---|
| `$1` | First field. |
| `$2` | Second field. |
| `$3` | Third field. |
| `$0` | Entire current line. |
| `NF` | Number of fields in the current line. |
| `NR` | Current record number. |
| `FNR` | Record number within the current input file. |
| `FS` | Input field separator. |
| `OFS` | Output field separator. |

### 8.3 Display Multiple Fields

```bash
awk '{print $1, $2}' employees.txt
```

Output:

```text
Alex DevOps
John Cloud
David Linux
```

### 8.4 Display the Entire Line

```bash
awk '{print $0}' employees.txt
```

This displays every complete line.

### 8.5 Display Line Numbers

```bash
awk '{print NR, $0}' employees.txt
```

Output:

```text
1 Alex DevOps 50000
2 John Cloud 60000
3 David Linux 45000
```

### 8.6 Change the Output Separator Using OFS

```bash
awk 'BEGIN {OFS=" | "} {print $1, $2, $3}' employees.txt
```

Output:

```text
Alex | DevOps | 50000
John | Cloud | 60000
David | Linux | 45000
```

`BEGIN` executes before awk processes input records.

`OFS` controls the separator between fields printed with commas.

### 8.7 Extract Fields From a CSV File

For a simple comma-separated file:

```bash
awk -F ',' '{print $1, $2}' users.csv
```

Explanation:

- `-F ','` sets the input field separator to a comma.
- `$1` selects the first field.
- `$2` selects the second field.

### 8.8 Filter Records Using a Condition

Display employees whose salary is greater than `50000`:

```bash
awk '$3 > 50000 {print $1, $3}' employees.txt
```

With the sample data, the output is:

```text
John 60000
```

Explanation:

- `$3` contains the salary.
- `> 50000` checks whether it is greater than 50000.
- `print` displays the selected fields.

### 8.9 Calculate a Total Using awk

```bash
awk '{total += $3} END {print "Total salary:", total}' employees.txt
```

Output:

```text
Total salary: 155000
```

Explanation:

- `total += $3` adds each third field to the running total.
- `END` runs after all input records have been processed.
- `print` displays the result.

### 8.10 Count Lines Using awk

```bash
awk 'END {print NR}' employees.txt
```

Output:

```text
3
```

`NR` counts the input records processed.

---

# 9. Text Editing Using sed

`sed` stands for stream editor.

It can search, replace, delete, and transform text.

It is commonly used in shell scripts and configuration processing.

### 9.1 Basic sed Syntax

```bash
sed 'expression' filename
```

By default, `sed` prints the transformed output to standard output. It does not modify the original file.

### 9.2 Replace the First Match on Each Line

Create a file:

```bash
cat > application.txt <<EOF
Linux is useful
Linux is powerful
Linux is flexible
EOF
```

Replace `Linux` with `Ubuntu`:

```bash
sed 's/Linux/Ubuntu/' application.txt
```

Output:

```text
Ubuntu is useful
Ubuntu is powerful
Ubuntu is flexible
```

Explanation:

- `s` means substitute.
- `Linux` is the search pattern.
- `Ubuntu` is the replacement.
- The final `/` ends the substitution expression.

By default, this replaces the first matching occurrence on each line.

### 9.3 Replace All Matches on Each Line

Use `g`:

```bash
sed 's/Linux/Ubuntu/g' application.txt
```

The `g` flag replaces every matching occurrence on each line.

### 9.4 Replace Text in a Specific File Without Changing the Original

Redirect the transformed output to another file:

```bash
sed 's/Linux/Ubuntu/g' application.txt > application-updated.txt
```

The original file remains unchanged.

### 9.5 Delete a Specific Line

Delete line three from the output:

```bash
sed '3d' application.txt
```

`d` means delete the selected line from the output stream.

The original file remains unchanged.

### 9.6 Delete Lines Matching a Pattern

```bash
sed '/Linux/d' application.txt
```

This removes lines containing `Linux` from the output.

### 9.7 Print a Specific Line

```bash
sed -n '2p' application.txt
```

Output:

```text
Linux is powerful
```

Explanation:

- `-n` disables automatic printing.
- `2p` prints line two.
- `p` means print.

### 9.8 Print a Range of Lines

```bash
sed -n '1,2p' application.txt
```

This displays lines one and two.

### 9.9 Modify a File In Place

The `-i` option modifies the original file.

Example with a backup:

```bash
sed -i.bak 's/Linux/Ubuntu/g' application.txt
```

This:

- Modifies `application.txt`.
- Creates a backup named `application.txt.bak`.
- Replaces all matching occurrences on each line.

Check both files:

```bash
cat application.txt
cat application.txt.bak
```

**Important:** In-place editing changes the original file. Use a backup or test the transformation on a copy before editing important configuration files.

---

# 10. Sorting Data Using sort

The `sort` command sorts lines in a file.

### 10.1 Basic Sorting

Create a file:

```bash
cat > names.txt <<EOF
David
Alex
John
Brian
EOF
```

Run:

```bash
sort names.txt
```

Output:

```text
Alex
Brian
David
John
```

### 10.2 Reverse Sorting

```bash
sort -r names.txt
```

This sorts in reverse order.

### 10.3 Numeric Sorting

Create a file:

```bash
cat > numbers.txt <<EOF
100
20
5
40
```

Normal sorting:

```bash
sort numbers.txt
```

Output:

```text
100
20
40
5
```

This is string-based sorting by default.

Numeric sorting:

```bash
sort -n numbers.txt
```

Output:

```text
5
20
40
100
```

`-n` sorts according to numeric value.

### 10.4 Sort and Save to Another File

```bash
sort names.txt > sorted-names.txt
```

The original file remains unchanged.

### 10.5 Sort by a Specific Field

Create:

```bash
cat > users.csv <<EOF
Alex,DevOps,50000
John,Cloud,60000
David,Linux,45000
EOF
```

Sort by the third field numerically:

```bash
sort -t ',' -k3,3n users.csv
```

Explanation:

- `-t ','` sets the field delimiter to a comma.
- `-k3,3` selects the third field as the sort key.
- `n` requests numeric sorting.

This example assumes a simple CSV file without quoted fields containing commas.

### 10.6 Locale Considerations

Sorting order can depend on the system locale.

Check the current locale:

```bash
locale
```

For predictable byte-oriented sorting in scripts, you may use:

```bash
LC_ALL=C sort names.txt
```

The desired sorting order depends on the data and use case.

---

# 11. Removing Duplicate Lines Using uniq

The `uniq` command identifies or removes adjacent duplicate lines.

An important point: `uniq` does not automatically compare every line in the file.

### 11.1 Example Without Sorting

Create:

```bash
cat > names.txt <<EOF
Alex
John
Alex
David
John
EOF
```

Run:

```bash
uniq names.txt
```

Non-adjacent duplicates may remain because `uniq` only compares neighboring lines.

### 11.2 Remove All Duplicate Lines Using sort and uniq

```bash
sort names.txt | uniq
```

Output:

```text
Alex
David
John
```

Explanation:

- `sort` groups matching lines together.
- `uniq` removes adjacent duplicates.

You can also use:

```bash
sort -u names.txt
```

`sort -u` sorts the lines and keeps one copy of each distinct line.

### 11.3 Count Duplicate Lines

```bash
sort names.txt | uniq -c
```

Example output:

```text
2 Alex
1 David
2 John
```

### 11.4 Display Only Duplicate Lines

```bash
sort names.txt | uniq -d
```

This displays lines that occur more than once.

### 11.5 Display Only Unique Lines

```bash
sort names.txt | uniq -u
```

This displays lines that occur exactly once after sorting.

---

# 12. Count Data Using wc

The `wc` command counts lines, words, bytes, and characters.

### 12.1 Count Lines

```bash
wc -l application.log
```

Output example:

```text
25 application.log
```

`-l` counts newline characters.

A final non-empty line without a terminating newline may not be included in this count.

### 12.2 Count Words

```bash
wc -w application.log
```

`-w` counts words separated by whitespace.

### 12.3 Count Bytes

```bash
wc -c application.log
```

`-c` counts bytes.

### 12.4 Count Characters

```bash
wc -m application.log
```

`-m` counts characters according to the current locale.

For text containing multibyte characters, the byte count and character count may differ.

### 12.5 Display All Counts

```bash
wc application.log
```

Output contains:

- Line count.
- Word count.
- Byte count.
- Filename.

### 12.6 Count Matching Error Lines

```bash
grep -c "ERROR" application.log
```

This counts lines containing `ERROR`.

Alternatively:

```bash
grep "ERROR" application.log | wc -l
```

Both approaches count matching lines.

---

# 13. Using tee to Display and Save Output

The `tee` command reads standard input, displays it, and writes it to a file.

### 13.1 Save Command Output and Display It

```bash
df -h | tee disk-usage.txt
```

This:

- Runs `df -h`.
- Displays the output in the terminal.
- Saves the same output in `disk-usage.txt`.

### 13.2 Append Output Using tee -a

```bash
date | tee -a system-report.txt
```

`-a` appends the output instead of replacing the file contents.

### 13.3 Save Pipeline Output

```bash
grep "ERROR" application.log | tee error-report.txt
```

This displays matching log lines and saves them to `error-report.txt`.

### 13.4 Save Both Normal Output and Errors

```bash
command 2>&1 | tee command-output.log
```

This sends both standard output and standard error into the pipeline.

Important: A pipeline normally reports the last command's exit status. Use `set -o pipefail` when you also need failures from earlier commands in the pipeline to affect the pipeline status.

---

# 14. Practical DevOps Log Analysis

Log analysis is one of the most useful applications of Linux text-processing commands.

Common log locations on Ubuntu include:

| Log location | Purpose |
|---|---|
| `/var/log/syslog` | General system messages on systems using rsyslog. |
| `/var/log/auth.log` | Authentication-related messages on systems using rsyslog. |
| `/var/log/kern.log` | Kernel messages when configured and available. |
| `/var/log/dpkg.log` | Package management activity. |
| Application-specific log paths | Application events and errors. |

The exact log files available depend on the Linux distribution and logging configuration.

For systemd-managed services, `journalctl` may be used instead of searching individual log files.

## Example 1: Search for Errors

```bash
grep -i "error" application.log
```

This searches for error messages without case sensitivity.

## Example 2: Count Error Lines

```bash
grep -ci "error" application.log
```

This counts lines containing the word `error`, regardless of case.

## Example 3: Search for Multiple Log Levels

```bash
grep -E "ERROR|WARNING|CRITICAL" application.log
```

This searches for lines containing any of the three log levels.

## Example 4: Display Recent Error Messages

```bash
grep "ERROR" application.log | tail -n 10
```

This displays the last ten matching lines.

## Example 5: Monitor Error Messages in Real Time

```bash
tail -f application.log | grep --line-buffered "ERROR"
```

Explanation:

- `tail -f` follows the file as new lines are appended.
- `grep` filters lines containing `ERROR`.
- `--line-buffered` helps display each matching line without waiting for the usual output buffer to fill.

Press `CTRL + C` to stop monitoring.

## Example 6: Count Different Log Levels

```bash
echo "Errors:"
grep -c "ERROR" application.log

echo "Warnings:"
grep -c "WARNING" application.log

echo "Information:"
grep -c "INFO" application.log
```

This gives a basic count of log lines for each level.

## Example 7: Extract Timestamps and Messages

Assume the application log format is:

```text
2026-12-23 10:00:00 ERROR Database connection failed
2026-12-23 10:01:00 INFO Application started
2026-12-23 10:02:00 WARNING Disk usage is high
```

Use:

```bash
awk '{print $1, $2, $3, $4, $5, $6}' application.log
```

This extracts the first six whitespace-separated fields.

The field positions depend on the actual log format.

## Example 8: Find Repeated Error Messages

```bash
grep "ERROR" application.log |
sort |
uniq -c |
sort -nr
```

Explanation:

1. `grep` selects error lines.
2. `sort` groups identical lines.
3. `uniq -c` counts occurrences.
4. `sort -nr` sorts the counts numerically in descending order.

This helps identify repeated identical log messages.

## Example 9: Check Authentication Failures

On Ubuntu systems where `/var/log/auth.log` is available:

```bash
grep -i "failed" /var/log/auth.log
```

This searches authentication log entries containing `failed`.

To count matching lines:

```bash
grep -ic "failed" /var/log/auth.log
```

Authentication logs may contain sensitive information. Do not share them publicly without checking and removing sensitive details.

---

# 15. Practical DevOps Scripts

## Example 1: Generate a Simple Log Summary

```bash
#!/bin/bash

log_file="application.log"

if [ ! -f "$log_file" ]
then
    echo "ERROR: Log file does not exist."
    exit 1
fi

total_lines=$(wc -l < "$log_file")
error_count=$(grep -ci "ERROR" "$log_file" || true)
warning_count=$(grep -ci "WARNING" "$log_file" || true)

echo "Log Summary"
echo "-----------"
echo "Total lines: $total_lines"
echo "Error lines: $error_count"
echo "Warning lines: $warning_count"
```

Explanation:

- `-f` checks whether the log file exists.
- `wc -l` counts lines.
- `grep -ci` counts matching lines without case sensitivity.
- `|| true` prevents a no-match result from making the command substitution fail under common `set -e` configurations.

This is a simple report. It does not distinguish a `grep` file-reading error from the normal no-match result. Production scripts should handle those cases separately.

## Example 2: Extract Failed Requests From an Application Log

Assume the application log contains:

```text
INFO GET /health 200
ERROR GET /login 500
INFO GET /home 200
ERROR POST /api/users 503
INFO GET /profile 200
```

Command:

```bash
grep "ERROR" application.log
```

This displays the failed request entries.

## Example 3: Count HTTP Error Status Codes

Assume the log format is:

```text
GET /health 200
GET /login 500
GET /home 200
POST /api/users 503
GET /profile 404
```

Run:

```bash
awk '$3 >= 400 {count++} END {print "HTTP error responses:", count+0}' access.log
```

Output:

```text
HTTP error responses: 3
```

Explanation:

- `$3` contains the HTTP status code.
- `>= 400` selects error responses.
- `count++` increments the counter.
- `END` prints the result after all lines are processed.
- `count+0` displays zero when no matching records exist.

This assumes the status code is the third whitespace-separated field.

## Example 4: Extract Unique IP Addresses

Assume the first field in `access.log` contains an IP address.

```bash
awk '{print $1}' access.log | sort -u
```

This:

1. Extracts the first field.
2. Sorts the addresses.
3. Removes duplicates.

## Example 5: Count Requests From Each IP Address

```bash
awk '{print $1}' access.log |
sort |
uniq -c |
sort -nr
```

This groups IP addresses and counts how many log lines are associated with each one.

Only use this interpretation if the first field actually contains the client IP address.

## Example 6: Create a Disk Usage Report

```bash
#!/bin/bash

report_file="disk-report.txt"

{
    echo "Disk Usage Report"
    echo "-----------------"
    date
    echo
    df -h
} > "$report_file"

echo "Report saved to $report_file"
```

Explanation:

- `{ ...; }` groups commands.
- `>` redirects the grouped output into one file.
- `df -h` displays filesystem usage in human-readable units.
- The report is replaced each time the script runs.

To preserve older reports, use a unique filename or append with `>>` instead.

## Example 7: Search Logs Across Multiple Files

```bash
#!/bin/bash

log_directory="/var/log"

if [ ! -d "$log_directory" ]
then
    echo "ERROR: Log directory does not exist."
    exit 1
fi

echo "Searching for ERROR messages..."

grep -rni "ERROR" "$log_directory" 2>/dev/null
```

Explanation:

- `-r` searches recursively.
- `-n` displays line numbers.
- `-i` ignores case.
- `2>/dev/null` hides permission and other error messages.

Important: This hides search errors. For accurate reporting, do not discard standard error when you need to know whether all files were successfully searched.

---

# 16. Common Mistakes in File Handling and Text Processing

## Mistake 1: Accidentally Overwriting a File

Dangerous when existing content must be preserved:

```bash
echo "New content" > important.txt
```

This replaces the file's existing content.

Use append redirection when appropriate:

```bash
echo "New content" >> important.txt
```

Always check the destination before using `>`.

## Mistake 2: Forgetting That uniq Only Checks Adjacent Lines

Incorrect for removing all duplicates:

```bash
uniq names.txt
```

Better:

```bash
sort names.txt | uniq
```

Or:

```bash
sort -u names.txt
```

## Mistake 3: Using cut for Complex CSV Files

`cut` works well with simple delimiters.

However, it does not understand quoted CSV fields containing commas.

For complex CSV data, use a proper CSV parser.

## Mistake 4: Confusing awk Field Numbers

Example:

```bash
awk '{print $2}' employees.txt
```

This extracts the second field, not the second line.

Use `NR` to work with line numbers:

```bash
awk 'NR == 2 {print $0}' employees.txt
```

## Mistake 5: Modifying Important Files Without a Backup

Be careful with:

```bash
sed -i 's/old/new/g' application.conf
```

This modifies the original file.

Safer approach:

```bash
sed -i.bak 's/old/new/g' application.conf
```

This creates a backup file.

For critical production configuration, review the proposed change before applying it.

## Mistake 6: Searching Large Logs Without Filtering

Running:

```bash
cat /var/log/syslog
```

may display a large amount of output.

Use targeted commands:

```bash
grep -i "error" /var/log/syslog
```

Or:

```bash
tail -n 100 /var/log/syslog
```

## Mistake 7: Ignoring grep Exit Status

A `grep` exit status of `1` normally means no matching lines were found.

It does not necessarily mean that the file could not be read.

A status of `2` indicates an error.

Account for these differences in scripts.

## Mistake 8: Parsing Filenames With for and Command Substitution

Avoid:

```bash
for file in $(ls /var/log)
do
    echo "$file"
done
```

This can break when filenames contain spaces or unusual characters.

For ordinary filename processing, use shell globbing:

```bash
shopt -s nullglob

files=(/var/log/*.log)

for file in "${files[@]}"
do
    echo "$file"
done
```

## Mistake 9: Forgetting Quotes Around File Paths

Less safe:

```bash
cat $file
```

Better:

```bash
cat "$file"
```

Quoting helps handle filenames containing spaces.

---

# 17. Useful Text Processing Commands

| Command | Purpose |
|---|---|
| `cat file.txt` | Displays the file. |
| `less file.txt` | Views a file page by page. |
| `head -n 5 file.txt` | Displays the first five lines. |
| `tail -n 5 file.txt` | Displays the last five lines. |
| `tail -f file.txt` | Follows new log entries. |
| `touch file.txt` | Creates an empty file if needed. |
| `grep "ERROR" file.txt` | Searches for matching lines. |
| `grep -i "error" file.txt` | Searches without case sensitivity. |
| `grep -n "ERROR" file.txt` | Displays matching line numbers. |
| `grep -v "INFO" file.txt` | Displays non-matching lines. |
| `grep -E "ERROR\|WARNING" file.txt` | Searches using extended regular expressions. |
| `cut -d ',' -f 1 file.csv` | Extracts the first comma-separated field. |
| `awk '{print $1}' file.txt` | Displays the first field. |
| `sed 's/old/new/g' file.txt` | Replaces matching text in output. |
| `sort file.txt` | Sorts lines. |
| `sort -n numbers.txt` | Sorts numbers numerically. |
| `sort -u file.txt` | Sorts and removes duplicate lines. |
| `uniq -c file.txt` | Counts adjacent duplicate lines. |
| `wc -l file.txt` | Counts newline characters. |
| `wc -w file.txt` | Counts words. |
| `wc -c file.txt` | Counts bytes. |
| `wc -m file.txt` | Counts characters. |
| `tee output.txt` | Displays input and writes it to a file. |

---

# 18. Practical Exercises

Complete these exercises in your Ubuntu environment.

## Exercise 1: Create and Read a File

Create a file named:

```text
linux-tools.txt
```

Add these values:

```text
Linux
Docker
Kubernetes
Terraform
Ansible
```

Requirements:

- Use `cat` with a here document.
- Display the file contents.
- Display the first three lines.
- Display the last two lines.

## Exercise 2: Append Content

Use the file from Exercise 1.

Requirements:

- Append `Jenkins`.
- Append `Prometheus`.
- Display the complete file.
- Verify that the original lines remain.

## Exercise 3: Read a File Line by Line

Create a script that reads `linux-tools.txt`.

Requirements:

- Use `while IFS= read -r`.
- Print every line.
- Count the total number of lines.

## Exercise 4: Search Text With grep

Create a file named `application.log`:

```text
INFO Application started
ERROR Database connection failed
WARNING Memory usage is high
INFO User logged in
ERROR Request failed
```

Requirements:

- Display all error lines.
- Display all warning lines.
- Search without case sensitivity.
- Display line numbers for errors.
- Count the error lines.

## Exercise 5: Extract Fields Using cut

Create `employees.csv`:

```text
name,role,location
Alex,DevOps Engineer,India
John,Cloud Engineer,USA
David,Linux Administrator,UK
```

Requirements:

- Extract the first field.
- Extract the second field.
- Extract the first and third fields.
- Explain the delimiter used.

## Exercise 6: Process Data Using awk

Use `employees.csv`.

Requirements:

- Display employee names.
- Display names and roles.
- Display line numbers.
- Display the total number of records, excluding the header.
- Use `-F ','` to set the field separator.

Hint: Use `NR`, `$1`, `$2`, and `END`.

## Exercise 7: Replace Text Using sed

Create `application.txt`:

```text
Linux is powerful
Linux is flexible
Linux is useful
```

Requirements:

- Replace `Linux` with `Ubuntu`.
- Replace all occurrences of a word on each line.
- Delete the second line from the output.
- Print only the first two lines.
- Save the updated output to another file without modifying the original.

## Exercise 8: Sort and Remove Duplicates

Create `servers.txt`:

```text
server3
server1
server2
server1
server3
server4
```

Requirements:

- Sort the file.
- Sort in reverse order.
- Remove duplicate lines.
- Count duplicate occurrences.
- Display only values that occur more than once.

## Exercise 9: Count File Information

Use `application.log`.

Requirements:

- Count lines.
- Count words.
- Count bytes.
- Count characters.
- Explain why bytes and characters can differ.

## Exercise 10: Use tee

Run:

```bash
df -h
```

Requirements:

- Display the output.
- Save the output to `disk-report.txt`.
- Append a timestamp to `disk-report.txt`.
- Verify the contents.

## Exercise 11: Analyze Application Logs

Create an application log containing:

```text
INFO Application started
ERROR Database connection failed
INFO Request completed
WARNING Disk usage is high
ERROR Connection timeout
INFO Health check successful
ERROR Database connection failed
```

Requirements:

- Count total lines.
- Count error lines.
- Count warning lines.
- Display the last two error lines.
- Find repeated error messages.
- Save the error report in a separate file.

## Exercise 12: Build a Log Analysis Script

Create a script named:

```text
log-analysis.sh
```

Requirements:

1. Accept a log file path as an argument.
2. Check whether the argument was provided.
3. Check whether the file exists and is readable.
4. Count the total lines.
5. Count `ERROR` lines.
6. Count `WARNING` lines.
7. Display the last five lines.
8. Print a clear summary.
9. Return a non-zero status if the required input is invalid.

Example execution:

```bash
bash log-analysis.sh application.log
```

Do not modify the original log file.

---

# 19. Bash File Handling and Text Processing Interview Questions

### 1. What is file handling in Linux?

File handling means creating, reading, writing, modifying, and managing files.

### 2. What is text processing?

Text processing means searching, filtering, extracting, and transforming text.

### 3. What is the difference between > and >>?

`>` replaces existing file content.

`>>` appends new content to the end of a file.

### 4. What is the purpose of grep?

`grep` searches for matching text in files or input streams.

### 5. How do you search without case sensitivity?

```bash
grep -i "error" application.log
```

### 6. How do you display matching line numbers?

```bash
grep -n "ERROR" application.log
```

### 7. What is the purpose of grep -v?

It displays lines that do not match the given pattern.

### 8. What is the purpose of cut?

`cut` extracts selected fields or character positions from text.

### 9. What is the purpose of awk?

`awk` processes structured text using fields, patterns, conditions, and actions.

### 10. What is the purpose of sed?

`sed` is a stream editor used to search, replace, delete, and transform text.

### 11. What is the difference between sed and awk?

`sed` is commonly used for stream transformations such as substitution and deletion.

`awk` is commonly used for field extraction, filtering, calculations, and reporting.

Both tools can perform more advanced operations than these basic examples.

### 12. What is the purpose of sort?

It sorts lines in a file or input stream.

### 13. What is the purpose of uniq?

It identifies or removes adjacent duplicate lines.

### 14. Why do we use sort before uniq?

Sorting groups identical lines together, allowing `uniq` to identify all duplicates in the data.

### 15. What is the purpose of wc?

It counts lines, words, bytes, or characters.

### 16. What is the purpose of tail -f?

It follows a file and displays new content as it is appended.

### 17. What is the purpose of tee?

It displays input and writes the same input to a file.

### 18. How do you read a file line by line in Bash?

```bash
while IFS= read -r line
do
    echo "$line"
done < file.txt
```

### 19. How do you count error messages in a log file?

```bash
grep -c "ERROR" application.log
```

This counts matching lines, not every occurrence within each line.

### 20. How do you extract the first field using awk?

```bash
awk '{print $1}' file.txt
```

### 21. How do you replace text using sed?

```bash
sed 's/old/new/g' file.txt
```

### 22. How do you display the last ten lines of a file?

```bash
tail -n 10 file.txt
```

### 23. How do you monitor a log file in real time?

```bash
tail -f application.log
```

### 24. What is the difference between bytes and characters?

Bytes measure storage size. Characters represent text symbols. A character may use more than one byte depending on its encoding.

### 25. Why is log analysis important in DevOps?

Log analysis helps identify application errors, failed requests, service problems, and other events that support troubleshooting.

---

# 20. Important Points to Remember

- Use `>` to replace file content.
- Use `>>` to append content.
- Use `<` to redirect input.
- Use `2>` to redirect standard error.
- Use `less` for large files.
- Use `head` to inspect the beginning of a file.
- Use `tail` to inspect recent log entries.
- Use `tail -f` to monitor new log entries.
- Use `while IFS= read -r` to process a file line by line.
- Use `grep` to search for text.
- Use `cut` to extract simple delimited fields.
- Use `awk` to filter and process structured text.
- Use `sed` to transform text streams.
- Use `sort` to sort lines.
- Use `uniq` to identify adjacent duplicates.
- Use `wc` to count lines, words, bytes, and characters.
- Use `tee` to display and save command output.
- Quote filenames and variables.
- Be careful with commands that modify original files.
- Check command exit statuses when building automation.
- Never expose passwords, tokens, or private keys in logs.

---

## Next Topic

**Bash Regular Expressions and Pattern Matching**

You will learn:

- What are regular expressions?
- Basic and extended regular expressions.
- Matching letters, numbers, and special characters.
- Using `grep` with regular expressions.
- Anchors: `^` and `$`.
- Character classes and ranges.
- Quantifiers such as `*`, `+`, `?`, and `{}`.
- Grouping and alternation.
- Practical log filtering and validation examples.
