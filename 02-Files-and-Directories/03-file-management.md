
# Linux File Management and Text Processing

## 1. Introduction

Linux provides powerful commands to manage files and process text.

As a DevOps engineer, you will use these commands to:

- Search application logs.
- Find error messages.
- Read configuration files.
- Modify text files.
- Extract useful information.
- Process large log files.
- Troubleshoot production issues.

## 2. Understanding Standard Input and Output

Linux commands communicate using three standard streams.

| Stream | File Descriptor | Purpose |
|---|---:|---|
| Standard Input (stdin) | 0 | Receives input |
| Standard Output (stdout) | 1 | Displays normal output |
| Standard Error (stderr) | 2 | Displays error messages |

Example:

```bash
ls /home
```

The directory listing is sent to standard output.

Example of an error:

```bash
ls /invalid-directory
```

The error message is sent to standard error.

## 3. Output Redirection

Redirection sends command output to a file instead of displaying it on the terminal.

### 3.1 `>` - Overwrite a File

```bash
echo "Application started" > app.log
```

Creates `app.log` if it does not exist.

If the file already exists, its previous contents are overwritten.

### 3.2 `>>` - Append to a File

```bash
echo "Application running" >> app.log
```

Adds the new message at the end of the file.

Existing content is preserved.

### 3.3 `2>` - Redirect Standard Error

```bash
ls /invalid-directory 2> error.log
```

Saves the error message in `error.log`.

### 3.4 `2>>` - Append Standard Error

```bash
ls /invalid-directory 2>> error.log
```

Appends error messages to the existing file.

### 3.5 `&>` - Redirect Both Output Streams

```bash
ls /home /invalid-directory &> output.log
```

Redirects both standard output and standard error to the same file.

### 3.6 Redirect Output to `/dev/null`

```bash
command > /dev/null
```

Discards standard output.

Discard both standard output and standard error:

```bash
command > /dev/null 2>&1
```

Use this carefully because it hides error messages too.

## 4. Input Redirection

Input redirection sends file content to a command.

Example:

```bash
cat < app.log
```

The contents of `app.log` are provided as standard input to `cat`.

Another example:

```bash
wc -l < app.log
```

Counts the number of lines in the file.

## 5. Pipes (`|`)

A pipe sends the standard output of one command to the standard input of another command.

Example:

```bash
ls -l | less
```

How it works:

1. `ls -l` produces directory information.
2. The pipe sends that output to `less`.
3. `less` displays the information page by page.

Another example:

```bash
ps aux | grep nginx
```

This searches the process listing for lines containing `nginx`.

Important:

A pipe normally connects stdout to the next command's stdin. Standard error is not included unless you explicitly redirect it.

## 6. grep - Search Text

`grep` searches for matching text inside files or command output.

### 6.1 Basic Search

```bash
grep "ERROR" app.log
```

Displays lines containing `ERROR`.

### 6.2 Case-Insensitive Search

```bash
grep -i "error" app.log
```

Matches `error`, `ERROR`, and other capitalization variations.

### 6.3 Display Line Numbers

```bash
grep -n "ERROR" app.log
```

Displays matching lines with their line numbers.

### 6.4 Search Recursively

```bash
grep -r "ERROR" /var/log/
```

Searches files under `/var/log/` recursively.

Some files may require elevated permissions.

### 6.5 Display Non-Matching Lines

```bash
grep -v "INFO" app.log
```

Displays lines that do not contain `INFO`.

### 6.6 Count Matching Lines

```bash
grep -c "ERROR" app.log
```

Displays the number of matching lines.

### 6.7 Match Whole Words

```bash
grep -w "failed" app.log
```

Matches the whole word `failed`, rather than matching it as part of another word.

### 6.8 Show Context Around a Match

Display three lines before and after a match:

```bash
grep -C 3 "ERROR" app.log
```

Display lines before a match:

```bash
grep -B 3 "ERROR" app.log
```

Display lines after a match:

```bash
grep -A 3 "ERROR" app.log
```

## 7. wc - Count Lines, Words and Characters

`wc` stands for word count.

### Count Lines

```bash
wc -l app.log
```

### Count Words

```bash
wc -w app.log
```

### Count Bytes

```bash
wc -c app.log
```

### Count Characters

```bash
wc -m app.log
```

### Count Lines from Command Output

```bash
ls /etc | wc -l
```

Counts the lines produced by `ls /etc`.

## 8. sort - Sort Text

The `sort` command sorts lines in a file.

### Basic Sorting

```bash
sort names.txt
```

### Reverse Sorting

```bash
sort -r names.txt
```

### Numeric Sorting

```bash
sort -n numbers.txt
```

### Remove Duplicate Lines While Sorting

```bash
sort -u names.txt
```

## 9. uniq - Remove Repeated Lines

`uniq` removes adjacent duplicate lines.

Example:

```bash
cat names.txt
```

Sample content:

```text
ubuntu
docker
docker
linux
linux
linux
```

Run:

```bash
uniq names.txt
```

Output:

```text
ubuntu
docker
linux
```

Important:

`uniq` only removes adjacent duplicates.

To remove duplicates regardless of their original positions:

```bash
sort names.txt | uniq
```

Count repeated lines:

```bash
sort names.txt | uniq -c
```

## 10. cut - Extract Specific Fields

The `cut` command extracts sections from each line.

### Extract a Character Range

```bash
cut -c 1-5 app.log
```

Displays characters 1 through 5 from each line.

### Extract Fields Using a Delimiter

Consider a file named `users.csv`:

```text
name,role,department
John,Developer,IT
David,DevOps,Cloud
```

Extract the first field:

```bash
cut -d ',' -f 1 users.csv
```

Extract the second field:

```bash
cut -d ',' -f 2 users.csv
```

Extract the first and third fields:

```bash
cut -d ',' -f 1,3 users.csv
```

Here:

- `-d` specifies the delimiter.
- `-f` specifies the field number.

## 11. tr - Translate or Delete Characters

The `tr` command translates or deletes characters from standard input.

### Convert Lowercase to Uppercase

```bash
echo "linux devops" | tr 'a-z' 'A-Z'
```

Output:

```text
LINUX DEVOPS
```

### Convert Uppercase to Lowercase

```bash
echo "LINUX DEVOPS" | tr 'A-Z' 'a-z'
```

### Replace Spaces with Underscores

```bash
echo "linux devops engineer" | tr ' ' '_'
```

Output:

```text
linux_devops_engineer
```

### Delete Digits

```bash
echo "server123" | tr -d '0-9'
```

Output:

```text
server
```

## 12. sed - Stream Editor

`sed` is used to search, replace, delete, and modify text.

### Replace the First Match in Each Line

```bash
sed 's/old/new/' file.txt
```

Displays the modified content without changing the original file.

### Replace All Matches in Each Line

```bash
sed 's/old/new/g' file.txt
```

The `g` option replaces all matching occurrences in each line.

### Modify a File Directly

```bash
sed -i 's/old/new/g' file.txt
```

The `-i` option modifies the original file.

Be careful when using `-i` on important configuration files. Create a backup first.

Example with a backup:

```bash
sed -i.bak 's/old/new/g' file.txt
```

This creates a backup named `file.txt.bak`.

### Delete a Specific Line

```bash
sed '3d' file.txt
```

Displays the file without line 3.

### Delete Empty Lines

```bash
sed '/^$/d' file.txt
```

Displays the file without empty lines.

## 13. awk - Text Processing

`awk` is a powerful tool for processing structured text.

It is commonly used for extracting fields and analyzing command output.

### Display the First Field

```bash
awk '{print $1}' file.txt
```

### Display the Second Field

```bash
awk '{print $2}' file.txt
```

### Display Multiple Fields

```bash
awk '{print $1, $3}' file.txt
```

### Specify a Delimiter

Consider `users.csv`:

```text
name,role,department
John,Developer,IT
David,DevOps,Cloud
```

Extract the second field:

```bash
awk -F ',' '{print $2}' users.csv
```

Here:

- `-F` specifies the field separator.
- `$1` means the first field.
- `$2` means the second field.
- `$0` means the complete line.

### Filter Based on a Condition

```bash
awk '$3 > 50 {print $1, $3}' numbers.txt
```

This assumes the file contains whitespace-separated columns and prints the first and third fields when the third field is greater than 50.

## 14. tee - Display and Save Output

The `tee` command reads standard input and sends it to both the terminal and a file.

Example:

```bash
ls -l | tee output.txt
```

Displays the output and saves it to `output.txt`.

Append instead of overwriting:

```bash
ls -l | tee -a output.txt
```

This is useful when you want to see command output while saving it.

## 15. xargs - Build Commands from Input

`xargs` reads items from standard input and passes them as arguments to another command.

Example:

```bash
echo "file1.txt file2.txt" | xargs ls -l
```

It runs the equivalent of:

```bash
ls -l file1.txt file2.txt
```

Another example:

```bash
find . -name "*.log" -print0 | xargs -0 ls -l
```

This safely passes filenames containing spaces or unusual characters to `ls`.

Important:

Be careful when using `xargs` with destructive commands such as `rm`.

## 16. Practical DevOps Log Troubleshooting

Imagine your application produces the following log file.

Create a sample file:

```bash
cat > application.log <<'EOF'
2026-12-23 INFO Application started
2026-12-23 INFO Database connection established
2026-12-23 ERROR Database connection failed
2026-12-23 INFO Request received
2026-12-23 ERROR Connection timeout
2026-12-23 WARN High memory usage
2026-12-23 INFO Application stopped
EOF
```

### Task 1: Display the log file

```bash
cat application.log
```

### Task 2: Find error messages

```bash
grep "ERROR" application.log
```

### Task 3: Display line numbers for errors

```bash
grep -n "ERROR" application.log
```

### Task 4: Count errors

```bash
grep -c "ERROR" application.log
```

### Task 5: Find warnings

```bash
grep "WARN" application.log
```

### Task 6: Display the last three lines

```bash
tail -n 3 application.log
```

### Task 7: Save error messages into another file

```bash
grep "ERROR" application.log > errors.log
```

### Task 8: Count total log lines

```bash
wc -l application.log
```

### Task 9: Display error messages with surrounding context

```bash
grep -C 1 "ERROR" application.log
```

### Task 10: View errors continuously

```bash
tail -f application.log
```

Press `Ctrl + C` to stop.

## 17. Interview Questions

**Q1. What is the difference between `>` and `>>`?**

`>` overwrites a file. `>>` appends content to an existing file.

**Q2. What is a pipe in Linux?**

A pipe sends the standard output of one command to the standard input of another command.

**Q3. What is the purpose of `grep`?**

It searches for matching text in files or command output.

**Q4. What is the difference between `grep -i` and `grep -v`?**

`-i` ignores case while matching. `-v` displays lines that do not match.

**Q5. What is the purpose of `sed`?**

It processes text streams and can perform operations such as substitution and deletion.

**Q6. What is the purpose of `awk`?**

It processes structured text, extracts fields, and performs conditional operations.

**Q7. What is the difference between `sort` and `uniq`?**

`sort` sorts lines. `uniq` removes adjacent duplicate lines.

**Q8. What is the purpose of `cut`?**

It extracts selected characters or fields from each line.

**Q9. What is the purpose of `tee`?**

It displays input and writes the same content to a file.

**Q10. What are stdin, stdout, and stderr?**

They are standard input, standard output, and standard error.

Their file descriptors are 0, 1, and 2 respectively.

**Q11. How do you find all ERROR messages in an application log?**

```bash
grep "ERROR" application.log
```

**Q12. How do you save both normal output and error output into one file?**

```bash
command > output.log 2>&1
```

## 18. Key Takeaways

- `>` overwrites a file.
- `>>` appends to a file.
- `2>` redirects standard error.
- `|` connects commands.
- `grep` searches text.
- `wc` counts lines, words, and characters.
- `sort` sorts lines.
- `uniq` removes adjacent duplicates.
- `cut` extracts fields.
- `tr` translates or deletes characters.
- `sed` modifies text streams.
- `awk` processes structured text.
- `tee` displays and saves output.
- `xargs` builds command arguments from input.

## 19. Completion Checklist

- [ ] Understand stdin, stdout, and stderr.
- [ ] Understand output and input redirection.
- [ ] Understand pipes.
- [ ] Practice `grep`.
- [ ] Practice `wc`, `sort`, and `uniq`.
- [ ] Practice `cut` and `tr`.
- [ ] Understand `sed`.
- [ ] Understand `awk`.
- [ ] Practice `tee` and `xargs`.
- [ ] Complete the DevOps log troubleshooting exercise.
- [ ] Answer the interview questions.

## Next Topic

**Linux Note 07 – File Links: Hard Links and Symbolic Links**
