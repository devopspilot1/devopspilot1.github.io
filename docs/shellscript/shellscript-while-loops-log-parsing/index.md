---
title: "While Loops & Log Parsing"
description: "Read files safely line by line with IFS= read -r, route log severities to separate files, avoid subshell variable loss, and break bounded loops."
---

# While Loops & Log Parsing

← [Back to Shell Scripting Guide](../index.md)

---

Read files safely line by line with IFS= read -r, route log severities to separate files, avoid subshell variable loss, and break bounded loops.

---

## Task 1: Basic while Loop & Single-Line Loop

A `while` loop repeats a block of commands **as long as its condition is true**, and stops as soon as the condition becomes false.

Common comparison operators used in conditions:

1. `-eq` — equal (numbers)
2. `-ne` — not equal (numbers)
3. `-lt` — less than (numbers)
4. `-le` — less than or equal (numbers)
5. `-gt` — greater than (numbers)
6. `-ge` — greater than or equal (numbers)
7. `==` — equal (strings)
8. `!=` — not equal (strings)

![Bash while loop flow](assets/while.png)

Create `basic_while.sh` to print a counter from `1` to `4` (using `-lt 5`):

```bash
[labuser@container ~]$ cat <<'EOF' > basic_while.sh
#!/bin/bash
set -euo pipefail

count=1
while [ "$count" -lt 5 ]; do
  echo "The count value is ${count}"
  count=$((count + 1))
done
EOF
```

Make it executable and run it:

```bash
[labuser@container ~]$ chmod +x basic_while.sh && ./basic_while.sh
The count value is 1
The count value is 2
The count value is 3
The count value is 4
```

How this works:

- `count=1` initializes the loop counter before the loop starts.
- `while [ "$count" -lt 5 ]; do` keeps looping while `count` is strictly less than `5` (values `1` through `4`).
- `count=$((count + 1))` increments `count` on each pass so the loop stops when `count` reaches `5`.

You can also write the same `while` loop on a **single line** using semicolons (`;`). Create `single_line_while.sh`. This script prints the same `1` through `4` counter output as `basic_while.sh`, written on a single line:

```bash
[labuser@container ~]$ cat <<'EOF' > single_line_while.sh
#!/bin/bash
set -euo pipefail

count=1
while [ "$count" -lt 5 ]; do echo "The count value is ${count}"; count=$((count + 1)); done
EOF
```

Run the single-line loop script:

```bash
[labuser@container ~]$ chmod +x single_line_while.sh && ./single_line_while.sh
The count value is 1
The count value is 2
The count value is 3
The count value is 4
```

How this works:

- `;` separates statements on one line (`while ...; do ...; count=$((...)); done`).
- It produces the exact same output (`1` through `4`) as `basic_while.sh`, just written on one line.

## Task 2: Read a File Line-by-Line

You can pass a file into a `while read` loop with `&lt; filename` at the end (`done &lt; /etc/os-release`) to process it one line at a time.

Create `read_file.sh` to read and print `/etc/os-release` line by line:

```bash
[labuser@container ~]$ cat <<'EOF' > read_file.sh
#!/bin/bash
set -euo pipefail

FILE_NAME="/etc/os-release"
while IFS= read -r line; do
  echo "$line"
done < "$FILE_NAME"
EOF
```

Make it executable and run it:

```bash
[labuser@container ~]$ chmod +x read_file.sh && ./read_file.sh
PRETTY_NAME="Ubuntu 24.04.5 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
VERSION="24.04.5 LTS (Noble Numbat)"
VERSION_CODENAME=noble
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=noble
LOGO=ubuntu-logo
```

How this works:

- `IFS` (**Internal Field Separator**) tells Bash which characters act as word delimiters (by default: space, tab, and newline). Setting `IFS=` (empty) right before `read` stops `read` from trimming leading/trailing spaces so the full line is kept intact, and `-r` prevents backslashes (`\`) from being treated as escape characters.
- `done &lt; "$FILE_NAME"` redirects `/etc/os-release` into the loop so `read` stops automatically at end-of-file.

## Task 3: Filter a Log File into Separate Files

Use `while IFS= read -r line` with `&lt; app.log` redirection (instead of `cat file | while ...`) so counter updates stay in the main shell rather than disappearing in a pipe subshell.

A sample log file `app.log` has been prepared in `/workspace`. Inspect it first:

```bash
[labuser@container ~]$ cat app.log
```

Create `split_logs.sh` that reads `app.log`, writes `ERROR` lines to `errors.log`, `WARN` lines to `warnings.log`, and writes `ERROR_COUNT=&lt;n&gt;` to `summary.txt`:

```bash
[labuser@container ~]$ cat <<'EOF' > split_logs.sh
#!/bin/bash
set -euo pipefail

: > errors.log
: > warnings.log
err_count=0

while IFS= read -r line; do
  if [[ "$line" == ERROR* ]]; then
    echo "$line" >> errors.log
    err_count=$((err_count + 1))
  elif [[ "$line" == WARN* ]]; then
    echo "$line" >> warnings.log
  fi
done < app.log

echo "ERROR_COUNT=${err_count}" > summary.txt
EOF
```

Run the script:

```bash
[labuser@container ~]$ chmod +x split_logs.sh && ./split_logs.sh
```

Verify the error count in `summary.txt`:

```bash
[labuser@container ~]$ cat summary.txt
```

Inspect the filtered `ERROR` lines in `errors.log`:

```bash
[labuser@container ~]$ cat errors.log
```

How this works:

- `: &gt; errors.log` and `: &gt; warnings.log` initialize empty output files before the loop starts.
- `while IFS= read -r line; do ... done &lt; app.log` reads each line verbatim in the current shell so `err_count` persists after the loop.
- `[[ "$line" == ERROR* ]]` and `[[ "$line" == WARN* ]]` match line prefixes and append matching lines to their respective files.

## Task 4: Infinite while true Loop with break

A `while true` loop runs forever until an explicit `break` statement stops it.

![Breaking out of a while true loop](assets/while-infinite-loop.png)

Create `wait_for_ready.sh` that keeps checking for a file named `ready.txt` every second, and exits with `break` as soon as `ready.txt` is created:

```bash
[labuser@container ~]$ cat <<'EOF' > wait_for_ready.sh
#!/bin/bash
set -euo pipefail

while true; do
  if [[ -f "ready.txt" ]]; then
    echo "ready.txt found! Exiting loop."
    break
  fi
  sleep 1
done
EOF
```

Make the script executable and run it in the background (`&amp;`), redirecting output to `wait.log` so it does not interrupt your terminal prompt:

```bash
[labuser@container ~]$ chmod +x wait_for_ready.sh && ./wait_for_ready.sh > wait.log 2>&1 &
```

Check running processes to confirm `wait_for_ready.sh` is still running in the background while waiting for `ready.txt`:

```bash
[labuser@container ~]$ ps -ef | grep wait_for_ready.sh | grep -v grep
labuser      114       1  0 13:22 ?        00:00:00 bash -c cd /workspace && chmod +x wait_for_ready.sh && ./wait_for_ready.sh > wait.log 2>&1 &
labuser      116     114  0 13:22 ?        00:00:00 /bin/bash ./wait_for_ready.sh
```

Now create `ready.txt` so the loop detects the file and hits `break`:

```bash
[labuser@container ~]$ touch ready.txt
```

Check the running processes again (wait a second if needed) to confirm the script has stopped:

```bash
[labuser@container ~]$ ps -ef | grep wait_for_ready.sh | grep -v grep
labuser      114       1  0 13:22 ?        00:00:00 bash -c cd /workspace && chmod +x wait_for_ready.sh && ./wait_for_ready.sh > wait.log 2>&1 &
labuser      116     114  0 13:22 ?        00:00:00 /bin/bash ./wait_for_ready.sh
```

Inspect `wait.log` to see the script's exit message:

```bash
[labuser@container ~]$ cat wait.log
```

How this works:

- `while true` loops infinitely, sleeping `1` second between checks while `ready.txt` is missing.
- Appending `&amp;` starts the script in the background so you do not need a second terminal to inspect its process ID (`ps -ef`) or create `ready.txt`.
- Once `touch ready.txt` creates the file, `[[ -f "ready.txt" ]]` becomes true and `break` exits the loop cleanly.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[Functions, Arguments & Return Values](../shellscript-functions-modular-scripts/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
