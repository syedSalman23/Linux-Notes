# Linux Commands -- Complete Revision Notes

Beginner-friendly revision notes covering the Linux command lessons in
this conversation. Examples use Ubuntu on WSL2. Replace example
filenames, usernames, paths, and process names with the values on your
own system.

> **Safety note:** Commands such as `rm`, `userdel -r`, `chmod`,
> `chown`, `apt purge`, and service stop/restart commands can change or
> remove data or affect services. Read the command before running it. Do
> not run destructive examples on important files or production servers.

------------------------------------------------------------------------

## 1. Linux Introduction and Terminal Basics

### `whoami`

**Syntax**

``` bash
whoami
```

**Meaning:** Prints the username of the currently logged-in user.

### `pwd`

**Syntax**

``` bash
pwd
```

**Meaning:** Prints the current working directory (the directory you are
currently in).

### `date`

**Syntax**

``` bash
date
```

**Meaning:** Displays the system's current date and time.

### `uname`

**Syntax**

``` bash
uname
uname -a
```

**Meaning:** Displays system and kernel information.

**Options** 
```
`-a` = Display all available system information, such as
kernel name, hostname, kernel release, version, machine architecture,
and operating-system information where available.
```
### `clear`

**Syntax**

``` bash
clear
```

**Meaning:** Clears the visible terminal screen. It does not delete
command history or files.

------------------------------------------------------------------------

## 2. Navigation: `pwd`, `ls`, `cd`

### `ls`

**Syntax**

``` bash
ls [OPTIONS] [FILE_OR_DIRECTORY...]
```

**Meaning:** Lists files and directories.

**Options** - `-l` = Long listing format, including permissions, owner,
group, size, and modification time. - `-a` = Show hidden entries,
including names beginning with `.`. - `-h` = Show file sizes in
human-readable units when used with a size display such as `-l`. - `-lh`
= Long listing with human-readable sizes. - `-la` = Long listing
including hidden entries. - `-L` = In `tree`, not `ls`, this limits
directory-tree display depth; see the `tree` section.

**Examples**

``` bash
ls
ls -l
ls -a
ls -lh
ls -la
ls /var/log
```

### `cd`

**Syntax**

``` bash
cd [DIRECTORY]
```

**Meaning:** Changes the current working directory.

**Common forms** - `cd /home` = Change to `/home`. - `cd ~` = Change to
the current user's home directory. - `cd` = Also changes to the home
directory. - `cd /` = Change to the filesystem root. - `cd ..` = Move
one directory level up. - `cd -` = Return to the previous working
directory.

**Related paths** - `/` = Filesystem root. - `~` = Current user's home
directory. - `.` = Current directory. - `..` = Parent directory.

------------------------------------------------------------------------

## 3. File and Directory Management

### `touch`

**Syntax**

``` bash
touch FILE
```

**Meaning:** Creates an empty file if it does not exist; if it exists,
updates its access and modification timestamps.

**Example**

``` bash
touch notes.txt
```

### `mkdir`

**Syntax**

``` bash
mkdir [OPTIONS] DIRECTORY...
```

**Meaning:** Creates directories.

**Option** - `-p` = Create parent directories as needed; do not report
an error if the directory already exists.

**Examples**

``` bash
mkdir projects
mkdir -p projects/app/logs
mkdir project1 project2 project3
```

### `cp`

**Syntax**

``` bash
cp [OPTIONS] SOURCE DESTINATION
```

**Meaning:** Copies files or directories.

**Useful option** - `-r` or `-R` = Copy directories recursively,
including their contents.

**Examples**

``` bash
cp file.txt backup.txt
cp file.txt /tmp/
cp -r project/ project-backup/
```

### `mv`

**Syntax**

``` bash
mv [OPTIONS] SOURCE DESTINATION
```

**Meaning:** Moves or renames files and directories.

**Examples**

``` bash
mv oldname.txt newname.txt
mv report.txt /tmp/
mv folder1 folder2
```

### `rm`

**Syntax**

``` bash
rm [OPTIONS] FILE...
```

**Meaning:** Removes files. Directories require an appropriate recursive
option.

**Options** - `-r` or `-R` = Remove directories and their contents
recursively. - `-f` = Force removal; do not prompt for nonexistent files
and suppress certain prompts. - `-rf` = Recursive and force removal;
powerful and potentially destructive.

**Examples**

``` bash
rm old.txt
rm -r old-folder
```

> **Warning:** `rm` normally does not move files to a recycle bin. Check
> the path carefully before using `rm -r` or `rm -rf`. Avoid running
> broad commands such as `rm -rf *` unless you fully understand the
> current directory and the consequences.

------------------------------------------------------------------------

## 4. Reading Files

### `cat`

**Syntax**

``` bash
cat [OPTIONS] FILE...
```

**Meaning:** Displays file contents and can concatenate multiple files.

**Examples**

``` bash
cat test.txt
cat file1.txt file2.txt
```

### `less`

**Syntax**

``` bash
less FILE
```

**Meaning:** Opens a file in a scrollable pager. It is useful for large
files.

**Useful keys** - `Space` or `Page Down` = Move down one page. - `b` or
`Page Up` = Move up one page. - `/word` = Search forward for `word`. -
`n` = Move to the next search match. - `q` = Quit.

### `head`

**Syntax**

``` bash
head [OPTIONS] FILE
```

**Meaning:** Displays the beginning of a file. By default, it displays
the first 10 lines.

**Option** - `-n NUMBER` = Display the first specified number of lines.

**Examples**

``` bash
head test.txt
head -n 1 test.txt
head -n 5 application.log
```

### `tail`

**Syntax**

``` bash
tail [OPTIONS] FILE
```

**Meaning:** Displays the end of a file. By default, it displays the
last 10 lines.

**Options** - `-n NUMBER` = Display the last specified number of
lines. - `-f` = Follow a file as new lines are appended; useful for
monitoring logs.

**Examples**

``` bash
tail application.log
tail -n 10 application.log
tail -f application.log
```

Press `Ctrl+C` to stop following a file.

### Output redirection preview

-   `>` = Redirect standard output to a file, replacing its previous
    contents.
-   `>>` = Redirect standard output to a file, appending to its previous
    contents.

Full details are in Chapter 13.

------------------------------------------------------------------------

## 5. Searching and Text Processing

### `grep`

**Syntax**

``` bash
grep [OPTIONS] PATTERN [FILE...]
```

**Meaning:** Searches input or files for lines matching a text pattern.

**Options** - `-i` = Ignore uppercase/lowercase differences
(case-insensitive search). - `-n` = Show the line number for each
matching line. - `-v` = Show lines that do **not** match the pattern
(invert the match). - `-r` = Search recursively through directories. -
`-R` = Recursive search that also follows symbolic links (behavior
differs from `-r`). - `-E` = Use extended regular expressions. - `-w` =
Match whole words. - `-c` = Count matching lines in each input file. -
`-l` = Print only names of files containing a match.

**Examples**

``` bash
grep "hello" test.txt
grep -i "error" application.log
grep -in "error" application.log
grep -v "hello" test.txt
grep -vin "hello" test.txt
grep -r "error" .
grep -ri "error" .
grep ' 404 ' /var/log/apache2/access.log
grep -iE 'error|warn' /var/log/apache2/error.log
```

**Notes** - Quote patterns when useful, especially if they contain
spaces or shell-special characters. - `grep -r "error" .` searches
recursively from the current directory. - `grep -i` is useful when log
messages may use `ERROR`, `Error`, or `error`. - `grep -v` reverses the
match; it does not mean "show errors."

### `find`

**Syntax**

``` bash
find [STARTING_PATH] [EXPRESSION]
```

**Meaning:** Searches for files and directories based on names, types,
sizes, and other conditions.

**Expressions and options** - `.` = Start searching in the current
directory. - `-name "PATTERN"` = Match names with case-sensitive pattern
matching. - `-iname "PATTERN"` = Match names without case sensitivity. -
`-type f` = Match regular files. - `-type d` = Match directories. -
`-size +1M` = Match files larger than 1 MiB (GNU `find` size units). -
`-delete` = Delete matched entries; use only after previewing the
matches.

**Examples**

``` bash
find . -name "test.txt"
find . -name "*.sh"
find . -iname "TEST.TXT"
find . -type f
find . -type d
find . -type f -size +1M
find . -type f -size +100k
```

**Safe deletion workflow**

``` bash
find . -name "*.tmp"          # Preview matches first
find . -name "*.tmp" -delete  # Delete only after checking
```

### `locate`

**Syntax**

``` bash
locate PATTERN
```

**Meaning:** Finds paths using a database of filenames. It is often
faster than searching the filesystem with `find`, but results may be out
of date until the database is updated.

**Examples**

``` bash
locate test.txt
locate "*.log"
```

**Note:** `locate` may need to be installed and its database updated. On
Ubuntu, the package and update command depend on which locate
implementation is installed; commonly use `sudo updatedb` when
available. Use `find` when you need a live filesystem search.

### `wc`

**Syntax**

``` bash
wc [OPTIONS] [FILE...]
```

**Meaning:** Counts lines, words, bytes, and (by default) reports all
three.

**Options** - `-l` = Count lines. - `-w` = Count words. - `-c` = Count
bytes.

**Examples**

``` bash
wc names.txt
wc -l names.txt
wc -w names.txt
wc -c names.txt
ps aux | wc -l
```

### `sort`

**Syntax**

``` bash
sort [OPTIONS] [FILE...]
```

**Meaning:** Sorts lines of text.

**Useful options** - `-r` = Reverse the sort order. - `-n` = Sort
numerically rather than lexicographically. - `-u` = Output only unique
lines.

**Examples**

``` bash
sort names.txt
sort -r names.txt
sort -n numbers.txt
```

### `uniq`

**Syntax**

``` bash
uniq [OPTIONS] [INPUT [OUTPUT]]
```

**Meaning:** Removes or counts repeated **adjacent** lines. It does not
automatically find duplicates that are separated by other lines.

**Options** - `-c` = Prefix each output line with its number of
occurrences. - `-d` = Show only repeated lines. - `-u` = Show only lines
that are not repeated.

**Examples**

``` bash
uniq names.txt
sort names.txt | uniq
sort names.txt | uniq -c
sort names.txt | uniq -d
sort names.txt | uniq -u
```

**Important:** `sort names.txt | uniq` is a common way to find unique
lines because sorting places identical lines next to each other first.

### `cut`

**Syntax**

``` bash
cut [OPTIONS] [FILE...]
```

**Meaning:** Extracts selected sections or fields from each line.

**Options** - `-d DELIMITER` = Set the field delimiter; default
delimiter is TAB. - `-f LIST` = Select field numbers. Use commas or
ranges, such as `1,3` or `1-3`. - `-c LIST` = Select character
positions.

**Examples**

``` bash
cut -d ':' -f 1 users.txt
cut -d ':' -f 2 users.txt
cut -d ':' -f 3 users.txt
cut -d ':' -f 1,3 users.txt
cut -c 1-3 users.txt
```

**Important:** Use `-f 1,2`, not `-f 1 2`. Field numbers are supplied as
one comma-separated list.

### `awk`

**Syntax**

``` bash
awk [OPTIONS] 'PATTERN { ACTION }' [FILE...]
```

**Meaning:** A text-processing language that reads input line by line,
splits records into fields, and performs actions.

**Option** - `-F DELIMITER` = Set the input field separator. For
example, `-F ':'` splits each line at colons.

**Important built-in fields** - `$0` = The entire current input line. -
`$1` = First field. - `$2` = Second field. - `$3` = Third field. - `NR`
= Current record (usually line) number. - `NF` = Number of fields in the
current record.

**Examples**

``` bash
awk -F ':' '{print $1}' users.txt
awk -F ':' '{print $2}' users.txt
awk -F ':' '{print $2, $1}' users.txt
awk -F ':' '{print $0}' users.txt
awk -F ':' '$2 == "admin" {print $1}' users.txt
awk -F ':' '$3 == 102 {print $1, $2}' users.txt
awk -F ':' '$3 > 101 {print $1, $3}' users.txt
awk -F ':' '$2 != "tester" {print $1}' users.txt
awk -F ':' '$3 > 101 && $2 != "tester" {print $1}' users.txt
awk '/ERROR/ {print}' application.log
```

**Comparison and logical operators in `awk`** - `==` = Equal to. - `!=`
= Not equal to. - `>` = Greater than. - `<` = Less than. - `>=` =
Greater than or equal to. - `<=` = Less than or equal to. - `&&` =
Logical AND; both conditions must be true. - `||` = Logical OR; at least
one condition must be true.

### `sed`

**Syntax**

``` bash
sed [OPTIONS] 'EXPRESSION' FILE
```

**Meaning:** A stream editor used to transform text, commonly for
substitution, deletion, or selecting lines.

**Options and expressions** - `-i` = Edit the file in place instead of
only printing the changed text. - `s/OLD/NEW/` = Substitute the first
matching occurrence on each line. - `s/OLD/NEW/g` = Substitute all
matching occurrences on each line (`g` means global on that line). - `d`
= Delete selected lines from the output. - `p` = Print selected lines;
often used with `-n`.

**Examples**

``` bash
sed 's/firstapp/newapp/' config.txt
sed -i 's/firstapp/newapp/' config.txt
sed -i 's/app/APPLICATION/g' config.txt
sed -i 's/development/production/' config.txt
sed '/pattern/d' file.txt
sed -n '1,5p' file.txt
```

**Important:** Without `-i`, `sed` prints the modified result and leaves
the original file unchanged. With `-i`, it changes the file itself. Make
a backup before applying large or risky substitutions.

------------------------------------------------------------------------

## 6. Permissions and Ownership

### Permission categories

Linux permissions apply to three categories: - `u` = User/owner. - `g` =
Group. - `o` = Others. - `a` = All three categories.

Permission symbols: - `r` = Read. - `w` = Write. - `x` = Execute. - `-`
= Permission not granted.

Numeric values: - Read (`r`) = 4. - Write (`w`) = 2. - Execute (`x`) =
1.

Common combinations: - `rwx` = 7 (4 + 2 + 1). - `rw-` = 6 (4 + 2). -
`r-x` = 5 (4 + 1). - `r--` = 4. - `---` = 0.

### `ls -l` for permissions

**Syntax**

``` bash
ls -l FILE
```

**Meaning:** Shows a long listing. The first characters show the file
type and permissions.

Example:

``` text
-rw-r--r-- 1 salman salman 25 Nov 24 practice.txt
```

-   First character `-` = Regular file (`d` would mean directory).
-   `rw-` = Owner can read and write.
-   `r--` = Group can read.
-   `r--` = Others can read.

### `chmod`

**Syntax**

``` bash
chmod [OPTIONS] MODE FILE...
```

**Meaning:** Changes file or directory permissions.

**Numeric examples**

``` bash
chmod 755 script.sh
chmod 644 file.txt
chmod 600 secret.txt
```

Meaning: - `755` = Owner `rwx` (7), group `r-x` (5), others `r-x` (5). -
`644` = Owner `rw-` (6), group `r--` (4), others `r--` (4). - `600` =
Owner `rw-` (6), group `---` (0), others `---` (0).

**Symbolic mode operators** - `+` = Add permission. - `-` = Remove
permission. - `=` = Set exactly the specified permissions for that
category.

**Symbolic examples**

``` bash
chmod u+x script.sh
chmod a+x script.sh
chmod g+w file.txt
chmod a-x script.sh
chmod o-w file.txt
chmod g-w file.txt
chmod u=rw,g=r,o=r file.txt
```

**Common usage** - `chmod +x script.sh` = Add execute permission to the
file's user, group, and others according to the mode's omitted-who
default (subject to the system umask). - `chmod u+x script.sh` = Add
execute permission for the owner only.

### `chown`

**Syntax**

``` bash
chown [OPTIONS] OWNER[:GROUP] FILE...
```

**Meaning:** Changes file or directory owner and optionally group.
Usually requires `sudo` to change ownership.

**Examples**

``` bash
sudo chown salman permission-test.sh
sudo chown salman:salman permission-test.sh
ls -l permission-test.sh
```

------------------------------------------------------------------------

## 7. Users and Groups

### `whoami`

``` bash
whoami
```

Displays the current username.

### `id`

**Syntax**

``` bash
id [USER]
```

**Meaning:** Displays user ID (UID), primary group ID (GID), and group
memberships.

**Examples**

``` bash
id
id developer
```

### `groups`

**Syntax**

``` bash
groups [USER]
```

**Meaning:** Displays the groups a user belongs to.

**Examples**

``` bash
groups
groups developer
```

### Important account and group files

-   `/etc/passwd` = User account details such as username, UID, primary
    GID, home directory, and login shell. It does not normally contain
    password hashes.
-   `/etc/shadow` = Protected password hashes and password-aging
    information. Do not display or share its contents.
-   `/etc/group` = Group definitions and supplementary group member
    lists.
-   `/etc/gshadow` = Protected group security information.

**Viewing examples**

``` bash
cat /etc/passwd
cat /etc/group
```

### `useradd`

**Syntax**

``` bash
sudo useradd [OPTIONS] USER
```

**Meaning:** Creates a user account.

**Option** - `-m` = Create the user's home directory if it does not
exist.

**Example**

``` bash
sudo useradd -m developer
```

### `passwd`

**Syntax**

``` bash
sudo passwd USER
```

**Meaning:** Sets or changes a user's password.

**Example**

``` bash
sudo passwd developer
```

### `groupadd`

**Syntax**

``` bash
sudo groupadd GROUP
```

**Meaning:** Creates a group.

**Example**

``` bash
sudo groupadd devops
```

### `usermod`

**Syntax**

``` bash
sudo usermod [OPTIONS] USER
```

**Meaning:** Modifies an existing user account.

**Options** - `-a` = Append supplementary group membership; normally
used together with `-G`. - `-G GROUPS` = Set the user's supplementary
groups. - `-g GROUP` = Change the user's primary group.

**Examples**

``` bash
sudo usermod -aG devops developer
sudo usermod -g devops developer
```

**Important:** Using `-G` without `-a` replaces the user's supplementary
group list. Use `-aG` when you intend to add a group without removing
existing supplementary memberships.

### `userdel`

**Syntax**

``` bash
sudo userdel [OPTIONS] USER
```

**Meaning:** Deletes a user account.

**Option** - `-r` = Also remove the user's home directory and mail
spool.

**Examples**

``` bash
sudo userdel developer
sudo userdel -r developer
```

### `su`

**Syntax**

``` bash
su [OPTIONS] [USER]
```

**Meaning:** Switches to another user account.

**Example**

``` bash
su - developer
```

-   `-` = Start a login shell and load the target user's login
    environment.
-   `exit` = Leave the switched shell and return to the previous shell.

### `sudo -u`

**Syntax**

``` bash
sudo -u USER COMMAND
```

**Meaning:** Runs a command as another user.

**Example**

``` bash
sudo -u developer whoami
```

### `getent`

**Syntax**

``` bash
getent DATABASE KEY
```

**Meaning:** Retrieves entries from system databases, including user and
group databases.

**Examples**

``` bash
getent passwd developer
getent group devops
```

### `gpasswd`

**Syntax**

``` bash
sudo gpasswd -d USER GROUP
```

**Meaning:** Removes a user from a supplementary group.

**Example**

``` bash
sudo gpasswd -d developer devops
```

### `groupdel`

**Syntax**

``` bash
sudo groupdel GROUP
```

**Meaning:** Deletes a group, provided it is not in use as a user's
primary group.

**Example**

``` bash
sudo groupdel devops
```

------------------------------------------------------------------------

## 8. Process Management

### `ps`

**Syntax**

``` bash
ps [OPTIONS]
```

**Meaning:** Displays information about running processes.

**Commands and options** - `ps` = Show processes associated with the
current terminal. - `ps aux` = Show a detailed snapshot of processes
across the system using BSD-style options. - `ps -ef` = Show a
full-format process listing using Unix-style options. - `-p PID` =
Select a process by process ID. - `-C NAME` = Select processes by
command name.

**Examples**

``` bash
ps
ps aux
ps -ef
ps -p 3574
ps -C apache2
ps aux | grep nginx
ps aux | grep '[a]pache2'
```

**Common `ps aux` columns** - `USER` = Process owner. - `PID` = Process
ID. - `%CPU` = CPU usage. - `%MEM` = Memory usage. - `VSZ` = Virtual
memory size. - `RSS` = Resident memory currently in RAM. - `TTY` =
Controlling terminal. - `STAT` = Process state. - `START` = Start
time/date. - `TIME` = Accumulated CPU time. - `COMMAND` = Command that
started the process.

**Common process states** - `R` = Running or runnable. - `S` =
Interruptible sleep. - `D` = Uninterruptible sleep, often waiting for
I/O. - `T` = Stopped or traced. - `Z` = Zombie process.

### `pgrep`

**Syntax**

``` bash
pgrep [OPTIONS] PATTERN
```

**Meaning:** Finds process IDs matching a process name or pattern.

**Example**

``` bash
pgrep apache2
```

### `top`

**Syntax**

``` bash
top [OPTIONS]
```

**Meaning:** Displays a live, updating view of system processes and
resource usage.

**Examples**

``` bash
top
top -o %CPU
top -o %MEM
```

**Useful interactive keys while `top` is running** - `P` = Sort by CPU
usage. - `M` = Sort by memory usage. - `T` = Sort by accumulated running
time. - `k` = Prompt to send a signal to a process. - `q` = Quit.

### `kill`

**Syntax**

``` bash
kill [OPTIONS] PID
```

**Meaning:** Sends a signal to a process. It does not always mean "force
stop."

**Signals covered** - `kill PID` = Sends the default `SIGTERM` (request
graceful termination). - `kill -9 PID` = Sends `SIGKILL` (force
termination; process cannot catch or ignore it). - `kill -HUP PID` =
Sends `SIGHUP`; some services use it to reload configuration, but
behavior depends on the application.

**Example**

``` bash
sleep 300 &
ps
kill 3574
```

> Prefer the default `SIGTERM` first. Use `kill -9` only when a process
> does not stop normally and you understand the consequences.

### Background and foreground jobs

-   `&` = Start a command in the background.
-   `jobs` = List jobs started from the current shell.
-   `fg` = Bring a job to the foreground.
-   `Ctrl+Z` = Suspend the foreground job.
-   `bg` = Resume a suspended job in the background.
-   `kill %1` = Send the default signal to shell job number 1.

**Examples**

``` bash
sleep 300 &
jobs
fg
```

Press `Ctrl+Z` to suspend a foreground job, then:

``` bash
bg
jobs
kill %1
```

### Sorting process output

``` bash
ps aux --sort=-%cpu | head -n 6
```

-   `--sort=-%cpu` = Sort by CPU usage in descending order.
-   `head -n 6` = Show the first six lines.

------------------------------------------------------------------------

## 9. Disk, Memory, and System Load

### `df`

**Syntax**

``` bash
df [OPTIONS] [FILE...]
```

**Meaning:** Reports filesystem disk space usage.

**Option** - `-h` = Human-readable sizes (such as MiB, GiB).

**Examples**

``` bash
df
df -h
df -h /
```

**Note:** Special mounts, such as snap or virtual filesystem mounts, may
show 100% usage by design. Check the mount and filesystem before
assuming the main disk is full.

### `du`

**Syntax**

``` bash
du [OPTIONS] [FILE_OR_DIRECTORY...]
```

**Meaning:** Estimates disk space used by files and directories.

**Options** - `-s` = Summary; show a total for each argument. - `-h` =
Human-readable sizes. - `-a` = Include files as well as directories. -
`--max-depth=1` = Limit directory summaries to one level below the
starting point.

**Examples**

``` bash
du -sh .
du -sh *
du -h --max-depth=1
du -ah | sort -rh | head -n 5
```

### `free`

**Syntax**

``` bash
free [OPTIONS]
```

**Meaning:** Displays RAM and swap memory usage.

**Options** - `-h` = Human-readable units. - `-m` = Display values in
MiB. - `-g` = Display values in GiB. - `-s SECONDS` = Repeat the display
at the specified interval.

**Examples**

``` bash
free
free -h
free -m
free -g
free -h -s 2
```

Press `Ctrl+C` to stop repeated output.

**Important:** `available` is usually more useful than `free` for
estimating how much memory can be used by new applications, because
Linux uses some RAM for caches.

### `uptime`

**Syntax**

``` bash
uptime
```

**Meaning:** Displays current time, how long the system has been
running, logged-in users, and load averages.

**Load averages** - First number = Average over 1 minute. - Second
number = Average over 5 minutes. - Third number = Average over 15
minutes.

### `nproc` and `lscpu`

``` bash
nproc
lscpu
```

-   `nproc` = Displays the number of processing units available to the
    current process.
-   `lscpu` = Displays CPU architecture and processor details.

------------------------------------------------------------------------

## 10. Networking

### `ip`

**Syntax**

``` bash
ip [OBJECT] [COMMAND]
```

**Meaning:** Displays and manages network interfaces, addresses, and
routes.

**Commands**

``` bash
ip addr
ip link
ip route
```

-   `ip addr` = Show network interfaces and IP addresses.
-   `ip link` = Show network links and their states.
-   `ip route` = Show the routing table, including the default route.

**Common output terms** - `lo` = Loopback interface. - `eth0` = Common
name for a network interface. - `UP` = Interface is administratively
enabled. - `LOWER_UP` = Link layer reports that the link is
operational. - `inet` = IPv4 address. - `inet6` = IPv6 address. - `mtu`
= Maximum transmission unit. - `link/ether` = Ethernet MAC address. -
`default via` = Default gateway route.

### `ping`

**Syntax**

``` bash
ping [OPTIONS] HOST
```

**Meaning:** Sends ICMP echo requests to test reachability and measure
round-trip time.

**Option** - `-c COUNT` = Send the specified number of packets, then
stop.

**Examples**

``` bash
ping google.com
ping -c 4 google.com
ping -c 4 127.0.0.1
ping -c 4 8.8.8.8
```

**Terms** - `packet loss` = Percentage of packets that did not receive
replies. - `time` or RTT = Round-trip time. - `TTL` = Time To Live field
in the IP packet; it is not a direct measure of latency.

**Note:** A failed ping does not always mean a service is down;
firewalls may block ICMP.

### `curl`

**Syntax**

``` bash
curl [OPTIONS] URL
```

**Meaning:** Transfers data to or from a URL. Commonly used to test HTTP
endpoints and APIs.

**Options** - `-I` = Fetch response headers only (HTTP HEAD request). -
`-L` = Follow HTTP redirects. - `-o FILE` = Write response body to a
file. - `-s` = Silent mode; suppress progress and error display. -
`-w FORMAT` = Print specified transfer information after the request.

**Examples**

``` bash
curl https://google.com
curl -I https://google.com
curl -L https://google.com
curl -o page.html https://example.com
curl -o /dev/null -s -w "%{http_code}\\n" https://google.com
curl -I http://localhost
```

**HTTP status examples** - `200` = Success. - `301` or `302` =
Redirect. - `404` = Not found. - `500` = Internal server error.

### `wget`

**Syntax**

``` bash
wget [OPTIONS] URL
```

**Meaning:** Downloads files from the web.

**Options** - `-O FILE` = Save the download using the specified
filename. - `-q` = Quiet mode; reduce output.

**Examples**

``` bash
wget https://example.com
wget -O myfile.html https://example.com
wget -q https://example.com
```

### `ss`

**Syntax**

``` bash
ss [OPTIONS]
```

**Meaning:** Displays socket and network connection information. Useful
for checking listening ports.

**Options** - `-t` = TCP sockets. - `-u` = UDP sockets. - `-l` =
Listening sockets. - `-n` = Show numeric addresses and port numbers
instead of resolving names. - `-a` = Show all sockets, including
listening and non-listening. - `-p` = Show process information where
permitted.

**Examples**

``` bash
ss -tuln
ss -tl
ss -ul
ss -t -a
sudo ss -tulnp
sudo ss -tunlp
ss -tuln | grep ':80'
```

**Common output terms** - `LISTEN` = TCP socket waiting for incoming
connections. - `UNCONN` = Unconnected socket, commonly seen for UDP. -
`127.0.0.1` = IPv4 loopback address. - `::1` = IPv6 loopback address. -
`0.0.0.0` = All local IPv4 interfaces. - `*` = Wildcard address or port,
depending on the column.

**Troubleshooting example**

``` bash
curl -I http://localhost
sudo ss -tulnp | grep ':80'
ps aux | grep '[a]pache2'
```

These check the HTTP response, listening socket, and Apache processes.

------------------------------------------------------------------------

## 11. Package Management

### Identify Ubuntu version

``` bash
lsb_release -a
```

**Meaning:** Displays Linux distribution and release information.

### `apt`

**Syntax**

``` bash
sudo apt COMMAND [PACKAGE...]
```

**Meaning:** Ubuntu/Debian package manager interface for installing,
updating, upgrading, and removing packages.

**Commands**

``` bash
sudo apt update
sudo apt upgrade
apt list --upgradable
apt show git
sudo apt install tree
sudo apt remove tree
sudo apt purge tree
sudo apt autoremove
```

**Meanings** - `apt update` = Refresh the local package index; it does
not itself upgrade installed packages. - `apt upgrade` = Upgrade
installed packages where possible. - `apt list --upgradable` = List
packages with available upgrades. - `apt show PACKAGE` = Show package
information. - `apt install PACKAGE` = Install a package. -
`apt remove PACKAGE` = Remove a package but generally keep system-wide
configuration files. - `apt purge PACKAGE` = Remove a package and its
system-wide configuration files. - `apt autoremove` = Remove
automatically installed packages that are no longer needed.

### `dpkg`

**Syntax**

``` bash
dpkg [OPTIONS] [PACKAGE]
```

**Meaning:** Lower-level Debian package tool. `apt` uses `dpkg` to
perform package installation and removal.

**Commands and options** - `-l` = List packages known to dpkg. -
`-s PACKAGE` = Show installed package status. - `-L PACKAGE` = List
files installed by a package. - `-S PATH` = Find which installed package
owns a path. - `-i FILE.deb` = Install a local Debian package file. -
`-r PACKAGE` = Remove an installed package but keep configuration
files. - `-P PACKAGE` = Purge an installed package and its configuration
files.

**Examples**

``` bash
dpkg -l
dpkg -s tree
dpkg -L tree
dpkg -S /usr/bin/tree
sudo dpkg -i package.deb
sudo dpkg -r package
sudo dpkg -P package
sudo apt --fix-broken install
```

`sudo apt --fix-broken install` attempts to fix unmet dependencies or
incomplete package states.

### `tree`

**Syntax**

``` bash
tree [OPTIONS] [DIRECTORY]
```

**Meaning:** Displays directories and files in a tree-like structure.

**Options** - `-L NUMBER` = Limit display to the specified directory
depth. - `-d` = Display directories only. - `-a` = Include hidden files
and directories.

**Examples**

``` bash
tree ~
tree -L 1 ~
tree -d ~
tree -a ~
```

------------------------------------------------------------------------

## 12. Logs and System Monitoring

### `/var/log`

**Meaning:** Common directory for system and application log files.

**Useful commands**

``` bash
ls -lh /var/log
sudo cat /var/log/dpkg.log
sudo less /var/log/dpkg.log
sudo tail /var/log/dpkg.log
sudo tail -n 20 /var/log/dpkg.log
sudo tail -f /var/log/dpkg.log
```

**Common log locations** - `/var/log/syslog` = General system messages
on systems that use this file. - `/var/log/auth.log` = Authentication
and authorization events on systems that use this file. -
`/var/log/kern.log` = Kernel messages on systems that use this file. -
`/var/log/dpkg.log` = Package installation and removal activity. -
`/var/log/apt/history.log` = APT transaction history. -
`/var/log/apache2/` = Apache web server logs on Ubuntu/Debian.

**APT history fields** - `Start-Date` = Start of package operation. -
`Commandline` = Command that initiated the operation. - `Requested-By` =
User who requested it. - `Install` = Packages installed. - `Upgrade` =
Packages upgraded. - `End-Date` = End of the operation.

### Apache access and error logs

Common Ubuntu paths: - `/var/log/apache2/access.log` = Records HTTP
requests handled by Apache. - `/var/log/apache2/error.log` = Records
Apache errors, warnings, and operational messages.

**Commands**

``` bash
sudo tail -n 10 /var/log/apache2/access.log
sudo tail -n 10 /var/log/apache2/error.log
sudo grep ' 404 ' /var/log/apache2/access.log
sudo grep ' 500 ' /var/log/apache2/access.log
sudo grep -iE 'error|warn' /var/log/apache2/error.log
sudo tail -f /var/log/apache2/access.log
```

**Common access log fields** - Client IP address. - Identity and
authenticated user fields (often `-`). - Timestamp. - Request method and
path, such as `HEAD /`. - HTTP protocol version. - HTTP status code,
such as `200`. - Response size. - Referrer. - User-agent, such as
`curl`.

### `systemctl`

**Syntax**

``` bash
systemctl [OPTIONS] COMMAND [UNIT]
```

**Meaning:** Controls and checks systemd services and other systemd
units.

**Commands**

``` bash
sudo systemctl status apache2
systemctl is-active apache2
systemctl is-enabled apache2
sudo systemctl start apache2
sudo systemctl stop apache2
sudo systemctl restart apache2
sudo systemctl reload apache2
sudo systemctl enable apache2
sudo systemctl disable apache2
```

**Meanings** - `status` = Show service state and recent status
information. - `is-active` = Check whether the service is currently
active. - `is-enabled` = Check whether the service is configured to
start automatically at boot. - `start` = Start the service now. - `stop`
= Stop the service now. - `restart` = Stop and start the service. -
`reload` = Ask the service to reload configuration, if supported. -
`enable` = Configure automatic startup at boot. - `disable` = Disable
automatic startup at boot.

**Important distinction** - `active` = Running now. - `enabled` =
Configured to start automatically at boot. A service can be active but
disabled, or enabled but currently inactive.

### `journalctl`

**Syntax**

``` bash
journalctl [OPTIONS]
```

**Meaning:** Reads logs stored in the systemd journal.

**Options and examples** - `-u UNIT` = Show logs for a unit/service. -
`-n NUMBER` = Show the latest specified number of entries. - `-f` =
Follow new journal entries live. - `-b` = Show entries from the current
boot. - `-p PRIORITY` = Filter by priority. - `--since TIME` = Show
entries since a time.

``` bash
sudo journalctl
sudo journalctl -n 20
sudo journalctl -u apache2
sudo journalctl -u apache2 -n 10
sudo journalctl -u apache2 -f
sudo journalctl -b
sudo journalctl -p err
sudo journalctl -u apache2 --since today
sudo journalctl --since "30 minutes ago"
sudo journalctl -n 50
```

Press `q` to exit the pager and `Ctrl+C` to stop live following.

### `dmesg`

**Syntax**

``` bash
dmesg [OPTIONS]
```

**Meaning:** Displays kernel ring-buffer messages, useful for
investigating hardware, drivers, storage, and kernel events.

**Options and examples** - `-T` = Display human-readable timestamps
where supported.

``` bash
sudo dmesg
sudo dmesg | tail -n 20
sudo dmesg -T | tail -n 20
sudo dmesg -T | grep -i error
sudo dmesg -T | grep -i warning
sudo dmesg -T | grep -iE 'disk|sda|sdb|sdc|sdd'
```

------------------------------------------------------------------------

## 13. Pipes, Redirection, and Command Chaining

### Pipe: `|`

**Meaning:** Sends the standard output of one command as the standard
input of the next command.

**Examples**

``` bash
ps aux | grep apache2
ps aux | head -n 5
ps aux | wc -l
ps aux | grep '[a]pache2' | wc -l
sudo cat /var/log/apache2/error.log | grep -i error
sudo cat /var/log/apache2/access.log | grep ' 200 '
```

**Important:** Many commands can read files directly, so
`head -n 1 test.txt` is simpler than `cat test.txt | head -n 1`.

### Standard streams and file descriptors

-   `0` = Standard input (`stdin`).
-   `1` = Standard output (`stdout`).
-   `2` = Standard error (`stderr`).

### `>`: Redirect and overwrite standard output

**Meaning:** Writes standard output to a file, replacing existing file
contents.

``` bash
ps aux > processes.txt
ps aux | grep '[a]pache2' > apache.txt
echo "Hello" > test.txt
echo "Welcome" > test.txt
```

The last command replaces `Hello` with `Welcome`.

### `>>`: Append standard output

**Meaning:** Adds standard output to the end of a file without replacing
existing contents.

``` bash
echo "Linux learning" > practice.txt
echo "DevOps learning" >> practice.txt
cat practice.txt
```

### `2>`: Redirect standard error

**Meaning:** Sends error output (file descriptor 2) to a file.

``` bash
ls /unknownfolder 2> error.log
cat error.log
```

### `2>>`: Append standard error

**Meaning:** Appends error output to a file.

``` bash
ls /unknownfolder 2>> error.log
```

### Separate normal output and errors

``` bash
ls /home/salman > output.log 2> error.log
```

-   `output.log` receives standard output.
-   `error.log` receives standard error.

### `/dev/null`

**Meaning:** Special device that discards data written to it.

``` bash
ls /unknownfolder 2> /dev/null
```

This hides the error message by discarding standard error.

### `2>&1`: Redirect standard error to standard output's destination

**Meaning:** Makes file descriptor 2 go to the destination currently
used by file descriptor 1.

``` bash
ls /home/salman /unknownfolder > combined.log 2>&1
cat combined.log
```

**Order matters.** Redirections are processed from left to right:

``` bash
command > result.log 2>&1
```

sends both output streams to `result.log`.

``` bash
command 2>&1 > result.log
```

first sends stderr to the original stdout, then sends stdout to the
file. These are not equivalent.

### `&>` in Bash

**Meaning:** Bash shorthand to redirect both standard output and
standard error to the same file.

``` bash
ls /home/salman /unknownfolder &> result.log
```

### Command chaining: `&&`

**Meaning:** Runs the next command only if the previous command succeeds
(exit status 0).

``` bash
mkdir testdir && cd testdir
sudo apt update && sudo apt upgrade
mkdir project && cd project && touch app.txt
```

### Command chaining: `||`

**Meaning:** Runs the next command only if the previous command fails
(non-zero exit status).

``` bash
ls /wrongfolder || echo "Directory not found"
ping -c 1 google.com || echo "Network problem"
```

### Command chaining: `;`

**Meaning:** Runs commands sequentially regardless of whether earlier
commands succeed or fail.

``` bash
date ; pwd ; whoami
```

### Quick comparison

  Operator   Meaning
  ---------- ----------------------------------------------------------
  `|`        Pass stdout from one command to the next command's stdin
  `>`        Redirect stdout; overwrite destination
  `>>`       Redirect stdout; append to destination
  `2>`       Redirect stderr; overwrite destination
  `2>>`      Redirect stderr; append to destination
  `2>&1`     Send stderr to stdout's current destination
  `&>`       Bash: send stdout and stderr to one destination
  `&&`       Run next command if previous succeeds
  `||`       Run next command if previous fails
  `;`        Run next command regardless of previous status

------------------------------------------------------------------------

## 14. Environment Variables and Command-Line Arguments

### Environment variables

**Meaning:** Named values that a shell and its child processes can
access. They are commonly used for configuration.

### `printenv`

**Syntax**

``` bash
printenv
printenv VARIABLE
```

**Meaning:** Displays environment variables, or the value of a specified
variable.

**Example**

``` bash
printenv
```

### `echo`

**Syntax**

``` bash
echo [TEXT...]
```

**Meaning:** Prints text or expanded variable values.

**Examples**

``` bash
echo $HOME
echo $USER
echo $PATH
echo $SHELL
echo $PWD
```

Common variables: - `$HOME` = Current user's home directory. - `$USER` =
Current username in the environment. - `$PATH` = Directories searched by
the shell when locating commands. - `$SHELL` = User's configured login
shell value. - `$PWD` = Current working directory maintained by the
shell.

### Create and update a shell variable

``` bash
APP_NAME="myapp"
echo "$APP_NAME"
APP_NAME="website"
echo "$APP_NAME"
```

**Important:** Do not put spaces around the `=` in a shell variable
assignment.

### `export`

**Syntax**

``` bash
export VARIABLE=VALUE
```

**Meaning:** Exports a shell variable so child processes inherit it as
an environment variable.

**Examples**

``` bash
export APP_NAME="myapp"
export ENVIRONMENT="development"
bash -c 'echo "$ENVIRONMENT"'
```

-   `bash -c 'COMMAND'` = Starts Bash to execute the command string
    supplied after `-c`.

### `unset`

**Syntax**

``` bash
unset VARIABLE
```

**Meaning:** Removes a shell variable or exported variable from the
current shell environment.

**Example**

``` bash
unset APP_NAME
echo "$APP_NAME"
```

### Command-line arguments in scripts

**Meaning:** Values supplied after a script name when executing it.

Example:

``` bash
./greet.sh Salman
```

In the script: - `$0` = Script name/path used to run the script. - `$1`
= First positional argument. - `$2` = Second positional argument. - `$3`
= Third positional argument. - `$#` = Number of positional arguments. -
`$@` = All positional arguments as separate words when quoted as
`"$@"`. - `$*` = All positional arguments; when quoted as `"$*"`, they
are combined into one word separated by the first character of `IFS`.

**Example script**

``` bash
#!/bin/bash

echo "Script name: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "Total arguments: $#"
echo "All arguments: $@"
```

Run:

``` bash
./greet.sh Salman DevOps
```

Another example:

``` bash
#!/bin/bash

echo "Employee Name: $1"
echo "Department: $2"
echo "Employee ID: $3"
```

Run:

``` bash
./employee.sh Salman DevOps 101
```

------------------------------------------------------------------------

## 15. Handy Combined Troubleshooting Examples

### Check Apache service, processes, port, and HTTP response

``` bash
sudo systemctl status apache2
ps aux | grep '[a]pache2'
sudo ss -tulnp | grep ':80'
curl -I http://localhost
```

### Follow Apache access logs

``` bash
sudo tail -f /var/log/apache2/access.log
```

### Search Apache logs for HTTP errors

``` bash
sudo grep ' 404 ' /var/log/apache2/access.log
sudo grep ' 500 ' /var/log/apache2/access.log
sudo grep -iE 'error|warn' /var/log/apache2/error.log
```

### Find the largest items in the current directory

``` bash
du -ah | sort -rh | head -n 5
```

### Check disk and memory

``` bash
df -h
free -h
uptime
```

### Check listening TCP and UDP ports

``` bash
sudo ss -tulnp
```

------------------------------------------------------------------------

## 16. Quick Command Index

  Command         Main purpose
  --------------- -------------------------------------------------
  `whoami`        Show current username
  `pwd`           Show current directory
  `date`          Show date and time
  `uname`         Show kernel/system information
  `clear`         Clear terminal display
  `ls`            List files and directories
  `cd`            Change directory
  `touch`         Create empty file/update timestamp
  `mkdir`         Create directory
  `cp`            Copy files/directories
  `mv`            Move or rename
  `rm`            Remove files/directories
  `cat`           Display/concatenate files
  `less`          Read files interactively
  `head`          Display beginning of file
  `tail`          Display end/follow file
  `grep`          Search matching lines
  `find`          Search filesystem
  `locate`        Search filename database
  `wc`            Count lines, words, bytes
  `sort`          Sort lines
  `uniq`          Handle adjacent duplicate lines
  `cut`           Extract fields/characters
  `awk`           Process text by records and fields
  `sed`           Transform text streams/files
  `chmod`         Change permissions
  `chown`         Change owner/group
  `id`            Show UID/GID/group membership
  `groups`        Show group memberships
  `useradd`       Create user
  `passwd`        Set/change password
  `groupadd`      Create group
  `usermod`       Modify user
  `userdel`       Delete user
  `su`            Switch user
  `sudo`          Run command with elevated/other-user privileges
  `getent`        Query system databases
  `gpasswd`       Manage group membership/password
  `groupdel`      Delete group
  `ps`            Show process snapshot
  `pgrep`         Find process IDs by name/pattern
  `top`           Live process/resource monitor
  `kill`          Send signal to process
  `jobs`          List shell jobs
  `fg`            Bring job to foreground
  `bg`            Resume job in background
  `df`            Show filesystem space
  `du`            Estimate file/directory space
  `free`          Show RAM/swap
  `uptime`        Show uptime and load average
  `nproc`         Show available processing units
  `lscpu`         Show CPU details
  `ip`            Show/manage network information
  `ping`          Test ICMP reachability
  `curl`          Transfer/test URL and HTTP endpoints
  `wget`          Download files
  `ss`            Show sockets/listening ports
  `lsb_release`   Show distribution release
  `apt`           Manage packages
  `dpkg`          Manage/query Debian packages
  `tree`          Display directory tree
  `systemctl`     Manage systemd services
  `journalctl`    Read systemd journal
  `dmesg`         Read kernel messages
  `printenv`      Display environment variables
  `echo`          Print text/variable values
  `export`        Export shell variables
  `unset`         Remove variables

------------------------------------------------------------------------

## 17. Important Reminders

1.  Linux commands are generally case-sensitive: `File.txt` and
    `file.txt` can be different files.
2.  A command's exit status is `0` for success and usually non-zero for
    failure. This is what `&&` and `||` test.
3.  `>` overwrites; `>>` appends.
4.  `grep -v` shows non-matching lines.
5.  `uniq` detects adjacent duplicates; combine it with `sort` to group
    duplicate lines.
6.  `find` searches the live filesystem; `locate` searches a filename
    database.
7.  `apt update` refreshes package information; `apt upgrade` upgrades
    installed packages.
8.  `active` and `enabled` mean different things for services.
9.  `chmod` changes permissions; `chown` changes ownership.
10. `kill` sends a signal; use graceful termination before
    force-killing.
11. `df` reports filesystem space; `du` estimates space used by files
    and directories.
12. `curl` is useful for HTTP/API checks; `wget` is commonly used for
    downloads.
13. Always inspect paths and matches before deleting files or changing
    permissions.
14. Examples involving `/var/log`, service management, package
    management, users, and ownership may require `sudo`.

**End of Linux command revision notes.**
