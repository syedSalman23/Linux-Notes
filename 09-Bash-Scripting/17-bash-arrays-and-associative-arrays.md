
# Bash Arrays and Associative Arrays

## 1. Introduction to Bash Arrays

A normal Bash variable stores one value.

Example:

```bash
name="Linux"

echo "$name"
```

Output:

```text
Linux
```

But sometimes we need to store multiple values.

For example, imagine that a script needs to work with several technologies:

- Linux
- Docker
- Kubernetes
- Terraform
- AWS

Instead of creating separate variables, we can use an array.

Example:

```bash
technologies=("Linux" "Docker" "Kubernetes" "Terraform" "AWS")

echo "${technologies[@]}"
```

Output:

```text
Linux Docker Kubernetes Terraform AWS
```

An array stores multiple values under one variable name.

### Why are arrays useful?

Arrays help you:

- Store multiple values.
- Process lists of servers.
- Manage package names.
- Loop through multiple services.
- Automate deployments.
- Organize configuration values.
- Reduce repetitive code.

Bash supports two main types of arrays:

1. Indexed arrays.
2. Associative arrays.

---

## 2. Indexed Arrays

An indexed array stores values using numeric indexes.

The first element normally has index `0`, the second has index `1`, and so on.

### 2.1 Creating an indexed array

Syntax:

```bash
array_name=("value1" "value2" "value3")
```

Example:

```bash
technologies=("Linux" "Docker" "Kubernetes" "AWS")
```

Here:

| Index | Value |
|---:|---|
| 0 | Linux |
| 1 | Docker |
| 2 | Kubernetes |
| 3 | AWS |

### 2.2 Display the entire array

Use:

```bash
echo "${technologies[@]}"
```

Output:

```text
Linux Docker Kubernetes AWS
```

You can also use:

```bash
printf '%s\n' "${technologies[@]}"
```

Output:

```text
Linux
Docker
Kubernetes
AWS
```

`printf` displays each array element on a separate line in this example.

### 2.3 Access an individual element

Use the index to access a specific value.

Example:

```bash
echo "${technologies[0]}"
```

Output:

```text
Linux
```

Another example:

```bash
echo "${technologies[2]}"
```

Output:

```text
Kubernetes
```

### Important

Bash array indexes start from `0`, not `1`.

---

## 3. Creating Arrays in Different Ways

There are multiple ways to create an indexed array.

### Method 1: Create an array with multiple values

```bash
servers=("server1" "server2" "server3")
```

### Method 2: Create an empty array

```bash
servers=()
```

Add values later:

```bash
servers+=("server1")
servers+=("server2")
servers+=("server3")
```

Display:

```bash
printf '%s\n' "${servers[@]}"
```

### Method 3: Assign values using indexes

```bash
servers[0]="server1"
servers[1]="server2"
servers[2]="server3"
```

Display:

```bash
echo "${servers[@]}"
```

### Method 4: Declare an indexed array

```bash
declare -a servers
```

Assign values:

```bash
servers=("server1" "server2" "server3")
```

The `declare -a` command explicitly declares an indexed array.

---

## 4. Accessing Array Elements

We can access individual elements using their indexes.

Example:

```bash
tools=("Git" "Docker" "Jenkins" "Terraform")

echo "First tool: ${tools[0]}"
echo "Second tool: ${tools[1]}"
echo "Third tool: ${tools[2]}"
echo "Fourth tool: ${tools[3]}"
```

Output:

```text
First tool: Git
Second tool: Docker
Third tool: Jenkins
Fourth tool: Terraform
```

### 4.1 Access the last element

Bash supports negative indexes for indexed arrays.

Example:

```bash
tools=("Git" "Docker" "Jenkins" "Terraform")

echo "${tools[-1]}"
```

Output:

```text
Terraform
```

`-1` refers to the last element.

### 4.2 Access multiple elements

Use array slicing.

Syntax:

```bash
${array_name[@]:start:length}
```

Example:

```bash
tools=("Git" "Docker" "Jenkins" "Terraform" "AWS")

echo "${tools[@]:1:3}"
```

Output:

```text
Docker Jenkins Terraform
```

Explanation:

- `1` is the starting index.
- `3` is the number of elements to select.
- The result contains three elements starting from index `1`.

---

## 5. Finding the Number of Array Elements

Use:

```bash
${#array_name[@]}
```

Example:

```bash
technologies=("Linux" "Docker" "Kubernetes" "AWS")

echo "Total elements: ${#technologies[@]}"
```

Output:

```text
Total elements: 4
```

### Important: Length of an element versus array size

These expressions are different.

Array element count:

```bash
echo "${#technologies[@]}"
```

Length of the first element:

```bash
echo "${#technologies[0]}"
```

Example output:

```text
4
```

The first expression counts array elements.

The second expression counts the characters in `Linux`.

---

## 6. Looping Through an Array

Loops allow us to process each array element.

### 6.1 Using a `for` loop

Example:

```bash
technologies=("Linux" "Docker" "Kubernetes" "AWS")

for technology in "${technologies[@]}"; do
    echo "$technology"
done
```

Output:

```text
Linux
Docker
Kubernetes
AWS
```

Explanation:

- `technologies` contains multiple values.
- `"${technologies[@]}"` expands to the array's individual elements.
- Each element is assigned to `technology`.
- The loop processes one element at a time.

### Important

Prefer:

```bash
"${array[@]}"
```

when iterating through an array.

This preserves each element as a separate item, including elements containing spaces.

### 6.2 Loop using array indexes

Sometimes we need both the index and the value.

Example:

```bash
technologies=("Linux" "Docker" "Kubernetes" "AWS")

for index in "${!technologies[@]}"; do
    echo "Index: $index"
    echo "Value: ${technologies[$index]}"
done
```

Output:

```text
Index: 0
Value: Linux
Index: 1
Value: Docker
Index: 2
Value: Kubernetes
Index: 3
Value: AWS
```

Explanation:

- `${!technologies[@]}` returns the indexes that exist in the array.
- `${technologies[$index]}` accesses the element at that index.

This method is useful when array indexes are not consecutive.

### 6.3 Using a `while` loop

Example:

```bash
services=("nginx" "mysql" "redis")

index=0

while [[ "$index" -lt "${#services[@]}" ]]; do
    echo "${services[$index]}"

    ((index += 1))
done
```

Output:

```text
nginx
mysql
redis
```

Explanation:

- `index=0` initializes the counter.
- `${#services[@]}` gives the number of elements.
- The loop continues while the index is smaller than the array size.
- `((index += 1))` increments the index.

Note: This example uses consecutive indexes starting from zero.

---

## 7. Adding Elements to an Array

Use the `+=` operator to append new elements.

Example:

```bash
servers=("server1" "server2")

servers+=("server3")

echo "${servers[@]}"
```

Output:

```text
server1 server2 server3
```

Add multiple elements:

```bash
servers+=("server4" "server5")
```

Display:

```bash
printf '%s\n' "${servers[@]}"
```

Output:

```text
server1
server2
server3
server4
server5
```

### Important

Use quotes when adding values that contain spaces.

Example:

```bash
names=("Linux Server" "Database Server")

names+=("Application Server")

printf '%s\n' "${names[@]}"
```

Each value remains a separate array element.

---

## 8. Updating Array Elements

You can update an array element by assigning a new value to its index.

Example:

```bash
technologies=("Linux" "Docker" "AWS")

technologies[1]="Kubernetes"

echo "${technologies[@]}"
```

Output:

```text
Linux Kubernetes AWS
```

The value at index `1` changed from `Docker` to `Kubernetes`.

Another example:

```bash
technologies[0]="Ubuntu"

echo "${technologies[@]}"
```

Output:

```text
Ubuntu Kubernetes AWS
```

---

## 9. Removing Array Elements

Use `unset` to remove an element from an array.

Example:

```bash
technologies=("Linux" "Docker" "Kubernetes" "AWS")

unset 'technologies[1]'

echo "${technologies[@]}"
```

Output:

```text
Linux Kubernetes AWS
```

The element at index `1` is removed.

### Important: Removing an element does not automatically reindex the array

After removing index `1`, the existing indexes are:

| Index | Value |
|---:|---|
| 0 | Linux |
| 2 | Kubernetes |
| 3 | AWS |

Check the indexes:

```bash
echo "${!technologies[@]}"
```

Possible output:

```text
0 2 3
```

Bash does not automatically shift the remaining values to fill the removed index.

### 9.1 Remove the entire array

Use:

```bash
unset technologies
```

This removes the array variable.

### 9.2 Remove and reassign an array

```bash
technologies=("Linux" "Docker" "AWS")

unset 'technologies[1]'

technologies=("Linux" "AWS")

echo "${technologies[@]}"
```

Output:

```text
Linux AWS
```

Here, the array is recreated with consecutive indexes.

---

## 10. Checking Whether an Array Element Exists

You can check whether a particular index is set.

Example:

```bash
technologies=("Linux" "Docker" "AWS")

if [[ -v 'technologies[1]' ]]; then
    echo "Element exists"
else
    echo "Element does not exist"
fi
```

Output:

```text
Element exists
```

Now check an index that has not been assigned:

```bash
if [[ -v 'technologies[5]' ]]; then
    echo "Element exists"
else
    echo "Element does not exist"
fi
```

Output:

```text
Element does not exist
```

The `-v` test checks whether the variable or array element is set.

---

## 11. Associative Arrays

An associative array stores values using named keys instead of numeric indexes.

For example, consider application environments:

| Key | Value |
|---|---|
| development | dev-server |
| testing | test-server |
| production | prod-server |

Using an associative array, we can access a server by its environment name.

### 11.1 Declare an associative array

Use:

```bash
declare -A array_name
```

Example:

```bash
declare -A servers

servers[development]="dev-server"
servers[testing]="test-server"
servers[production]="prod-server"
```

Display one value:

```bash
echo "${servers[production]}"
```

Output:

```text
prod-server
```

### Important

You must declare an associative array using `declare -A` before assigning named keys.

Without that declaration, Bash treats the variable as an indexed array.

### 11.2 Create an associative array with values

Example:

```bash
declare -A environments=(
    [development]="dev-server"
    [testing]="test-server"
    [production]="prod-server"
)
```

Display:

```bash
echo "${environments[development]}"
echo "${environments[production]}"
```

Output:

```text
dev-server
prod-server
```

### 11.3 Associative array keys can be names

Example:

```bash
declare -A application

application[name]="employee-api"
application[port]="8000"
application[environment]="production"

echo "Application: ${application[name]}"
echo "Port: ${application[port]}"
echo "Environment: ${application[environment]}"
```

Output:

```text
Application: employee-api
Port: 8000
Environment: production
```

This is useful when storing application configuration values.

---

## 12. Looping Through Associative Arrays

### 12.1 Display all keys

Use:

```bash
${!array_name[@]}
```

Example:

```bash
declare -A servers

servers[development]="dev-server"
servers[testing]="test-server"
servers[production]="prod-server"

for environment in "${!servers[@]}"; do
    echo "$environment"
done
```

This displays all the keys.

The order of associative array elements is not guaranteed.

### 12.2 Display all values

Use:

```bash
${array_name[@]}
```

Example:

```bash
for server in "${servers[@]}"; do
    echo "$server"
done
```

This displays all the values.

### 12.3 Display both keys and values

Example:

```bash
for environment in "${!servers[@]}"; do
    echo "Environment: $environment"
    echo "Server: ${servers[$environment]}"
done
```

This displays each environment with its corresponding server.

---

## 13. Adding, Updating, and Removing Associative Array Values

### 13.1 Add a key

```bash
declare -A services

services[frontend]="nginx"
services[backend]="employee-api"

services[database]="mysql"
```

### 13.2 Update a value

```bash
services[backend]="payment-api"
```

### 13.3 Remove a key

```bash
unset 'services[database]'
```

### 13.4 Display the array

```bash
for service in "${!services[@]}"; do
    echo "$service: ${services[$service]}"
done
```

### 13.5 Count associative array elements

```bash
echo "${#services[@]}"
```

This returns the number of assigned key-value pairs.

---

## 14. Reading Array Values from User Input

Arrays can store values entered by a user.

Use `read -a` to read input into an indexed array.

Example:

```bash
#!/usr/bin/env bash

read -r -a technologies -p "Enter technologies separated by spaces: "

echo "Entered technologies:"

for technology in "${technologies[@]}"; do
    echo "$technology"
done
```

Example input:

```text
Linux Docker AWS Kubernetes
```

Output:

```text
Linux
Docker
AWS
Kubernetes
```

Important:

`read -a` splits the input according to the current `IFS` value.

This example is suitable for simple space-separated values. It does not support arbitrary values containing spaces as separate items.

---

## 15. Reading File Contents into an Array

Bash provides `mapfile`, also known as `readarray`, to read lines into an indexed array.

This is useful when processing lists stored in files.

### Step 1: Create a file

```bash
cat <<EOF > servers.txt
server1
server2
server3
EOF
```

### Step 2: Read the file into an array

```bash
mapfile -t servers < servers.txt
```

Explanation:

- `mapfile` reads lines from standard input.
- `-t` removes trailing newline characters.
- `servers` stores the lines as array elements.
- `< servers.txt` provides the file as input.

### Step 3: Display the array

```bash
for server in "${servers[@]}"; do
    echo "$server"
done
```

Output:

```text
server1
server2
server3
```

### Step 4: Check the number of servers

```bash
echo "Total servers: ${#servers[@]}"
```

Output:

```text
Total servers: 3
```

### Important

Avoid this approach when reading arbitrary file contents:

```bash
servers=($(cat servers.txt))
```

It can split lines containing spaces into separate elements and can also expand wildcard characters.

Prefer:

```bash
mapfile -t servers < servers.txt
```

This preserves each line as one array element.

---

## 16. Passing Arrays to Functions

Bash functions can work with arrays.

One practical method is to pass individual array elements as arguments.

Example:

```bash
show_servers() {
    for server in "$@"; do
        echo "Server: $server"
    done
}

servers=("server1" "server2" "server3")

show_servers "${servers[@]}"
```

Output:

```text
Server: server1
Server: server2
Server: server3
```

Explanation:

- `"${servers[@]}"` expands into separate arguments.
- The function receives those arguments.
- `"$@"` preserves the individual arguments.
- The loop processes each server.

### Important

Use quotes around `"${servers[@]}"` when passing array elements to a function.

This preserves values containing spaces.

### Passing an array by name using a nameref

Bash also supports namerefs through `local -n` in Bash 4.3 and later.

Example:

```bash
show_array() {
    local -n array_ref="$1"

    for item in "${array_ref[@]}"; do
        echo "$item"
    done
}

servers=("server1" "server2" "server3")

show_array servers
```

Explanation:

- `servers` is passed as the argument.
- `local -n array_ref="$1"` creates a reference to the original array.
- The function can access the original array through `array_ref`.

This is useful when a function needs to work with an array without copying its elements.

---

## 17. Practical DevOps Example: Manage Application Services

Suppose a server runs several services:

- nginx
- docker
- cron

We can store these services in an array and check their systemd status.

Create:

```text
service-check.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

services=("nginx" "docker" "cron")

check_service() {
    local service="$1"

    if systemctl is-active --quiet "$service"; then
        echo "[RUNNING] $service"
    else
        echo "[NOT RUNNING] $service"
    fi
}

echo "Checking server services"

for service in "${services[@]}"; do
    check_service "$service"
done

echo "Service checks completed"
```

Execute:

```bash
bash service-check.sh
```

### Explanation

- `services` stores service names.
- `check_service` accepts a service name.
- `systemctl is-active --quiet` checks whether the service is active.
- The function prints the status.
- The loop checks every service.

Important:

- Service names depend on your Linux distribution and installed software.
- Some systems may not have all three services.
- This script checks service activity only. It does not verify application functionality.

---

## 18. Practical DevOps Example: Deploy to Multiple Servers

Arrays can store multiple server addresses.

Example:

```bash
#!/usr/bin/env bash

set -u

servers=(
    "192.168.1.10"
    "192.168.1.11"
    "192.168.1.12"
)

for server in "${servers[@]}"; do
    echo "Checking server: $server"

    if ssh -o BatchMode=yes -o ConnectTimeout=5 "$server" "hostname"; then
        echo "[SUCCESS] SSH connection to $server"
    else
        echo "[FAILED] SSH connection to $server"
    fi
done
```

### Explanation

- `servers` stores three server addresses.
- The `for` loop processes each address.
- `ssh` attempts to connect to the server.
- `BatchMode=yes` prevents SSH from prompting for passwords.
- `ConnectTimeout=5` limits the connection timeout to five seconds.
- The remote `hostname` command verifies that the SSH command can execute.

Important:

This example assumes SSH key authentication is configured and the remote username is the same as the local username.

Replace the example IP addresses with your actual server addresses before using it.

This script only checks connectivity and remote command execution. It does not perform a deployment.

---

## 19. Practical DevOps Example: Package Installation List

An array can store package names that a script needs to check.

Example:

```bash
#!/usr/bin/env bash

set -u

packages=("curl" "git" "unzip")

check_package() {
    local package="$1"

    if dpkg -s "$package" > /dev/null 2>&1; then
        echo "[INSTALLED] $package"
    else
        echo "[NOT INSTALLED] $package"
    fi
}

for package in "${packages[@]}"; do
    check_package "$package"
done
```

### Explanation

- `packages` stores package names.
- The loop processes each package.
- `dpkg -s` checks the package status.
- Output shows whether each package is installed.

Important:

This example is intended for Debian-based distributions such as Ubuntu.

It checks package installation status; it does not install missing packages.

---

## 20. Common Mistakes When Using Arrays

### Mistake 1: Forgetting quotes around array expansion

Avoid:

```bash
for item in ${technologies[@]}; do
    echo "$item"
done
```

Prefer:

```bash
for item in "${technologies[@]}"; do
    echo "$item"
done
```

The quoted version preserves elements containing spaces.

### Mistake 2: Using parentheses for a normal variable

Incorrect:

```bash
name=("Linux")
```

This creates an indexed array, not a normal scalar variable.

For one value:

```bash
name="Linux"
```

For multiple values:

```bash
names=("Linux" "Docker")
```

### Mistake 3: Forgetting the array index

Incorrect:

```bash
echo "$technologies"
```

This accesses the scalar variable form of the array, which does not display all elements.

Correct:

```bash
echo "${technologies[@]}"
```

### Mistake 4: Forgetting to declare an associative array

Incorrect:

```bash
servers[production]="prod-server"
```

Without declaring it as associative, Bash treats it as an indexed array.

Correct:

```bash
declare -A servers

servers[production]="prod-server"
```

### Mistake 5: Assuming array indexes are always consecutive

After removing an element:

```bash
technologies=("Linux" "Docker" "AWS")

unset 'technologies[1]'
```

The remaining indexes are `0` and `2`.

Use:

```bash
for index in "${!technologies[@]}"; do
    echo "${technologies[$index]}"
done
```

This works with the indexes that actually exist.

### Mistake 6: Using `"$*"` instead of `"$@"`

When passing array elements to a function, prefer:

```bash
show_servers "${servers[@]}"
```

This preserves separate arguments.

### Mistake 7: Reading files using command substitution

Avoid:

```bash
servers=($(cat servers.txt))
```

This can split values containing spaces and expand wildcard characters.

Prefer:

```bash
mapfile -t servers < servers.txt
```

### Mistake 8: Expecting arrays to be exported to child processes

Bash arrays are shell variables. They are not automatically available as arrays in child processes.

For example:

```bash
servers=("server1" "server2")

export servers
```

This does not export the array as a normal indexed array to another process.

If another script needs the values, pass them as arguments or use another data format such as a file.

---

## 21. Hands-on Lab

Complete these exercises in your Ubuntu environment.

### Step 1: Create a practice directory

```bash
mkdir -p ~/bash-arrays-lab

cd ~/bash-arrays-lab
```

### Step 2: Create your first array

Create `array-basic.sh`:

```bash
#!/usr/bin/env bash

technologies=("Linux" "Docker" "Kubernetes" "AWS")

echo "All technologies:"
printf '%s\n' "${technologies[@]}"

echo "First technology:"
echo "${technologies[0]}"
```

Execute:

```bash
bash array-basic.sh
```

### Step 3: Find array length

Create `array-length.sh`:

```bash
#!/usr/bin/env bash

servers=("server1" "server2" "server3")

echo "Total servers: ${#servers[@]}"
```

Execute:

```bash
bash array-length.sh
```

### Step 4: Loop through an array

Create `array-loop.sh`:

```bash
#!/usr/bin/env bash

services=("nginx" "docker" "cron")

for service in "${services[@]}"; do
    echo "Service: $service"
done
```

Execute:

```bash
bash array-loop.sh
```

### Step 5: Add and update elements

Create `array-update.sh`:

```bash
#!/usr/bin/env bash

technologies=("Linux" "Docker")

technologies+=("AWS")

technologies[1]="Kubernetes"

printf '%s\n' "${technologies[@]}"
```

Execute:

```bash
bash array-update.sh
```

Expected output:

```text
Linux
Kubernetes
AWS
```

### Step 6: Remove an element

Create `array-remove.sh`:

```bash
#!/usr/bin/env bash

technologies=("Linux" "Docker" "AWS")

unset 'technologies[1]'

echo "Remaining values:"

for index in "${!technologies[@]}"; do
    echo "Index: $index"
    echo "Value: ${technologies[$index]}"
done
```

Execute:

```bash
bash array-remove.sh
```

### Step 7: Create an associative array

Create `associative-array.sh`:

```bash
#!/usr/bin/env bash

declare -A environments

environments[development]="dev-server"
environments[testing]="test-server"
environments[production]="prod-server"

echo "Development: ${environments[development]}"
echo "Testing: ${environments[testing]}"
echo "Production: ${environments[production]}"
```

Execute:

```bash
bash associative-array.sh
```

### Step 8: Loop through associative array values

Add this example to a separate file:

```bash
#!/usr/bin/env bash

declare -A services

services[frontend]="nginx"
services[backend]="employee-api"
services[database]="mysql"

for component in "${!services[@]}"; do
    echo "$component: ${services[$component]}"
done
```

Execute:

```bash
bash associative-services.sh
```

The order of the output is not guaranteed.

### Step 9: Read file contents into an array

Create a file:

```bash
cat <<EOF > servers.txt
server1
server2
server3
EOF
```

Create `read-servers.sh`:

```bash
#!/usr/bin/env bash

mapfile -t servers < servers.txt

echo "Total servers: ${#servers[@]}"

for server in "${servers[@]}"; do
    echo "Server: $server"
done
```

Execute:

```bash
bash read-servers.sh
```

### Step 10: Pass an array to a function

Create `function-array.sh`:

```bash
#!/usr/bin/env bash

show_servers() {
    for server in "$@"; do
        echo "Server: $server"
    done
}

servers=("server1" "server2" "server3")

show_servers "${servers[@]}"
```

Execute:

```bash
bash function-array.sh
```

### Step 11: Inspect your practice files

```bash
ls -l
```

You have now practiced indexed arrays, associative arrays, loops, array updates, and functions that process arrays.

---

## 22. Interview Questions and Answers

### Q1. What is an array in Bash?

An array is a variable that stores multiple values under one variable name.

### Q2. What are the two main types of Bash arrays?

1. Indexed arrays.
2. Associative arrays.

### Q3. What is an indexed array?

An indexed array stores values using numeric indexes.

Example:

```bash
servers=("server1" "server2" "server3")
```

### Q4. What is an associative array?

An associative array stores values using named keys.

Example:

```bash
declare -A servers

servers[production]="prod-server"
```

### Q5. What is the starting index of a Bash indexed array?

The first element normally has index `0`.

### Q6. How do you display all array elements?

```bash
echo "${array[@]}"
```

### Q7. How do you access a specific array element?

Use its index:

```bash
echo "${array[0]}"
```

### Q8. How do you find the number of array elements?

```bash
echo "${#array[@]}"
```

### Q9. How do you find all array indexes?

```bash
echo "${!array[@]}"
```

### Q10. How do you add an element to an array?

Use `+=`:

```bash
servers+=("server4")
```

### Q11. How do you remove an array element?

Use `unset`:

```bash
unset 'servers[1]'
```

### Q12. Does Bash automatically reindex an array after removing an element?

No. The remaining indexes stay unchanged.

### Q13. How do you loop through an array?

```bash
for item in "${array[@]}"; do
    echo "$item"
done
```

### Q14. What is the difference between `"${array[@]}"` and `"${array[*]}"`?

When quoted:

- `"${array[@]}"` preserves each element as a separate item.
- `"${array[*]}"` combines all elements into one string separated by the first character of `IFS`.

### Q15. How do you declare an associative array?

```bash
declare -A array_name
```

### Q16. How do you display all associative array keys?

```bash
echo "${!array_name[@]}"
```

### Q17. How do you display associative array values?

```bash
echo "${array_name[@]}"
```

### Q18. How do you read a file into an array?

Use:

```bash
mapfile -t array_name < file.txt
```

This reads each line into a separate element.

### Q19. Can Bash arrays be passed to functions?

Yes. You can pass the individual elements as arguments:

```bash
function_name "${array[@]}"
```

### Q20. Can Bash arrays be exported to another process using `export`?

No. Bash arrays are not exported as arrays to child processes. Pass their values as arguments or use a file or another data format.

### Q21. Why are arrays useful in DevOps?

They help manage lists of:

- Servers.
- Services.
- Packages.
- Environments.
- Deployment targets.
- Configuration values.

---

## 23. Important Commands and Concepts Summary

| Command / Syntax | Purpose |
|---|---|
| `array=("a" "b")` | Create an indexed array |
| `array=()` | Create an empty indexed array |
| `declare -a array` | Declare an indexed array |
| `declare -A array` | Declare an associative array |
| `${array[@]}` | Access all array values |
| `${array[0]}` | Access an element by index |
| `${array[-1]}` | Access the last indexed element |
| `${#array[@]}` | Count array elements |
| `${#array[0]}` | Get the length of one element |
| `${!array[@]}` | Get existing array indexes or associative keys |
| `array+=("value")` | Append an element |
| `array[1]="value"` | Update an element |
| `unset 'array[1]'` | Remove an element |
| `unset array` | Remove the entire array |
| `${array[@]:1:2}` | Get a slice of an indexed array |
| `read -a array` | Read input into an indexed array |
| `mapfile -t array < file` | Read file lines into an array |
| `for item in "${array[@]}"` | Loop through array values |
| `for key in "${!array[@]}"` | Loop through indexes or associative keys |
| `local -n ref="$1"` | Create a nameref inside a function |

---

## 24. Key Takeaways

1. Arrays store multiple values in one variable.
2. Indexed arrays use numeric indexes.
3. Associative arrays use named keys.
4. Bash indexed arrays normally start at index `0`.
5. Use `${array[@]}` to access all elements.
6. Use `${#array[@]}` to count elements.
7. Use `${!array[@]}` to access existing indexes or keys.
8. Use `+=` to add elements.
9. Use `unset` to remove elements.
10. Use loops to process array values.
11. Use `declare -A` to create associative arrays.
12. Use `mapfile -t` to read file lines into an array.
13. Use `"${array[@]}"` to preserve individual array elements.
14. Arrays are useful for server lists, service checks, and deployment automation.

**Arrays are an important Bash concept for managing multiple resources and building reusable DevOps automation scripts.**

---

## 25. Next Topic

**Bash String Manipulation and Text Processing**

In the next document, we will learn:

- String variables and operations.
- Finding string length.
- Extracting parts of a string.
- Replacing text.
- Removing prefixes and suffixes.
- Changing uppercase and lowercase.
- Searching strings with patterns.
- Using `cut`, `tr`, `sed`, and `awk`.
- Practical DevOps log and configuration processing.
