---
title: "For Loops, Arrays & Arithmetic"
description: "Iterate over lists, Bash arrays, and directories using for loops while tracking counters and totals with $(( )) arithmetic expansion."
---

# For Loops, Arrays & Arithmetic

← [Back to Shell Scripting Guide](../index.md)

---

Iterate over lists, Bash arrays, and directories using for loops while tracking counters and totals with $(( )) arithmetic expansion.

---

## Task 1: Write Your First for Loop

A Bash `for` loop repeats a block for each item in a sequence (e.g. `{1..5}` or `"$@"`).

![Bash for loop execution flow](assets/for.png)

Create `for_loop.sh` to print the numbers `1` through `5`:

```bash
[labuser@container ~]$ cat <<'EOF' > for_loop.sh
#!/bin/bash

for number in {1..5}
do
    echo "The value is $number"
done
EOF
```

Make it executable and run it:

```bash
[labuser@container ~]$ chmod +x for_loop.sh && ./for_loop.sh
The value is 1
The value is 2
The value is 3
The value is 4
The value is 5
```

How this works:

- `for number in {1..5}` loops through the numbers `1`, `2`, `3`, `4`, `5` using brace expansion.
- `do ... done` wraps the block of commands that runs once for each value of `number`.
- `echo "The value is $number"` prints the current loop value on each iteration.

## Task 2: Create Multiple Files with a for Loop

Now use a `for` loop to automate file creation. Create `create_files.sh` to generate `batch/file_1.txt` through `batch/file_5.txt`:

```bash
[labuser@container ~]$ cat <<'EOF' > create_files.sh
#!/bin/bash
set -euo pipefail

mkdir -p batch
for i in {1..5}; do
  echo "item-${i}" > "batch/file_${i}.txt"
done
EOF
```

Run the script:

```bash
[labuser@container ~]$ chmod +x create_files.sh && ./create_files.sh
```

Verify that all 5 files were created in `batch/`:

```bash
[labuser@container ~]$ ls -l batch
total 20
-rw-r--r-- 1 labuser labuser 7 Jan  2 13:22 file_1.txt
-rw-r--r-- 1 labuser labuser 7 Jan  2 13:22 file_2.txt
-rw-r--r-- 1 labuser labuser 7 Jan  2 13:22 file_3.txt
-rw-r--r-- 1 labuser labuser 7 Jan  2 13:22 file_4.txt
-rw-r--r-- 1 labuser labuser 7 Jan  2 13:22 file_5.txt
```

How this works:

- `mkdir -p batch` creates the `batch` directory if it does not already exist.
- `for i in {1..5}; do` iterates `i` from `1` to `5` (using `;` lets you write `do` on the same line).
- `echo "item-${i}" > "batch/file_${i}.txt"` writes `item-1` through `item-5` into separate files inside `batch/`.

## Task 3: Store and Access Lists with Arrays

Bash `arrays` store ordered lists of values (`fruits=("apple" "banana" "orange")`) indexed starting at `0`.

![Bash array indexing diagram](assets/array.png)

Create `fruits.sh` to practice accessing array elements by index and looping over all items with `${fruits[@]}`:

```bash
[labuser@container ~]$ cat <<'EOF' > fruits.sh
#!/bin/bash
set -euo pipefail

fruits=("apple" "banana" "orange")
echo "First: ${fruits[0]}"
echo "Second: ${fruits[1]}"
echo "Third: ${fruits[2]}"
echo "All fruits: ${fruits[@]}"
EOF
```

Run the script:

```bash
[labuser@container ~]$ chmod +x fruits.sh && ./fruits.sh
First: apple
Second: banana
Third: orange
All fruits: apple banana orange
```

How this works:

- `fruits=("apple" "banana" "orange")` creates an array with elements at index `0`, `1`, and `2` (separated by spaces, not commas).
- `${fruits[0]}`, `${fruits[1]}`, and `${fruits[2]}` read individual items by their 0-based index.
- `${fruits[@]}` expands to all elements in the array.

Now create `fruits_loop.sh` to iterate through each element in the `fruits` array using a `for` loop:

```bash
[labuser@container ~]$ cat <<'EOF' > fruits_loop.sh
#!/bin/bash
set -euo pipefail

fruits=("apple" "banana" "orange")
for fruit in "${fruits[@]}"; do
  echo "Fruit: ${fruit}"
done
EOF
```

Run the loop script:

```bash
[labuser@container ~]$ chmod +x fruits_loop.sh && ./fruits_loop.sh
Fruit: apple
Fruit: banana
Fruit: orange
```

How this works:

- `for fruit in "${fruits[@]}"; do` loops once per element in the array, preserving any spaces inside quoted items.
- `echo "Fruit: ${fruit}"` prints each fruit on its own line.

## Task 4: Arithmetic Expansion ($(( ))) & Directory Auditing

In Bash, `$(( ... ))` evaluates integer math expressions such as `$((2 + 3))` or incrementing a counter with `count=$((count + 1))`.

Try a quick arithmetic check directly in your terminal first:

```bash
[labuser@container ~]$ count=0 && count=$((count + 1)) && echo "Count is: $count"
Count is: 1
```

Sample directories `svc_a` and `svc_b` have been prepared in `/workspace`. Inspect the existing files first:

```bash
[labuser@container ~]$ ls -lh svc_a svc_b
svc_a:
total 16K
-rw-r--r-- 1 labuser labuser 16K Jan  2 13:22 a.bin

svc_b:
total 32K
-rw-r--r-- 1 labuser labuser 32K Jan  2 13:22 b.bin
```

The `du` command checks the disk usage of a file or directory (`-s` for summary, `-h` for human-readable, `-k` for kilobytes). Try checking a file and directory size directly:

```bash
[labuser@container ~]$ du -sh svc_a/a.bin
16K	svc_a/a.bin
```

```bash
[labuser@container ~]$ du -sh svc_a
20K	svc_a
```

```bash
[labuser@container ~]$ du -sk svc_a
20	svc_a
```

Now create `audit_dirs.sh` combining an array of `svc_a` and `svc_b` with an arithmetic counter `$((count + 1))` to print each directory's `du -sk` size:

```bash
[labuser@container ~]$ cat <<'EOF' > audit_dirs.sh
#!/bin/bash
set -euo pipefail

DIRS=("svc_a" "svc_b")
count=0

for d in "${DIRS[@]}"; do
  size_kb=$(du -sk "$d" | awk '{print $1}')
  echo "${d}:${size_kb}KB"
  count=$((count + 1))
done
echo "TOTAL_DIRS=${count}"
EOF
```

Run the script:

```bash
[labuser@container ~]$ chmod +x audit_dirs.sh && ./audit_dirs.sh
svc_a:20KB
svc_b:36KB
TOTAL_DIRS=2
```

How this works:

- `DIRS=("svc_a" "svc_b")` defines a Bash array holding the two directory names.
- `for d in "${DIRS[@]}"; do` iterates safely over every element in the array.
- `$(du -sk "$d" | awk '{print $1}')` captures the directory size in KB and prints each result with `echo`.
- `count=$((count + 1))` increments the counter using arithmetic expansion before printing `TOTAL_DIRS`.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[Nested Loops & Cleanup Automation](../shellscript-nested-loops-cleanup-automation/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
