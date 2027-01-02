---
title: "If/Else, Case & File Checks"
description: "Use Bash if/elif/else, [[ ]] test operators, string/numeric comparisons, file checks (-f, -d, -s), and case statements for service control."
---

# If/Else, Case & File Checks

← [Back to Shell Scripting Guide](../index.md)

---

Use Bash if/elif/else, [[ ]] test operators, string/numeric comparisons, file checks (-f, -d, -s), and case statements for service control.

---

## Task 1: Check If a File Exists (test, [ ], and [[ ]])

The `test` command checks conditions like whether a file or directory exists, returning exit code `0` (success/true) or `1` (failure/false).

Check a file that exists (`/etc/os-release`) and inspect the exit code with `$?` (expect `0`):

```bash
[labuser@container ~]$ test -f /etc/os-release
```

```bash
[labuser@container ~]$ echo $?
0
```

Check a file that does not exist (`/etc/abc.txt`) and inspect the exit code (expect `1`):

```bash
[labuser@container ~]$ test -f /etc/abc.txt
```

```bash
[labuser@container ~]$ echo $?
0
```

Create `check_file_test.sh` using `test -f` inside an `if` statement. This script checks whether `/etc/os-release` exists as a regular file and prints a confirmation message if found:

```bash
[labuser@container ~]$ cat <<'EOF' > check_file_test.sh
#!/bin/bash
FILE=/etc/os-release
if test -f "$FILE"; then
  echo "$FILE exists."
fi
EOF
```

Make it executable and run it:

```bash
[labuser@container ~]$ chmod +x check_file_test.sh && ./check_file_test.sh
/etc/os-release exists.
```

How this works:

- `FILE=/etc/os-release` stores the path in a variable so you can reuse it cleanly.
- `if test -f "$FILE"; then` checks whether `$FILE` exists as a regular file and enters the `if` block only when exit code is `0`.

You can write the same check using **single square brackets** (`[ ... ]`). This script performs the same file-existence check on `/etc/os-release`:

```bash
[labuser@container ~]$ cat <<'EOF' > check_file_single.sh
#!/bin/bash
FILE=/etc/os-release
if [ -f "$FILE" ]; then
  echo "$FILE exists."
fi
EOF
```

```bash
[labuser@container ~]$ chmod +x check_file_single.sh && ./check_file_single.sh
/etc/os-release exists.
```

Or using Bash **double square brackets** (`[[ ... ]]`), which is recommended in modern Bash scripts because it avoids word-splitting bugs. This script performs the same file-existence check on `/etc/os-release`:

```bash
[labuser@container ~]$ cat <<'EOF' > check_file_double.sh
#!/bin/bash
FILE=/etc/os-release
if [[ -f "$FILE" ]]; then
  echo "$FILE exists."
fi
EOF
```

```bash
[labuser@container ~]$ chmod +x check_file_double.sh && ./check_file_double.sh
/etc/os-release exists.
```

## Task 2: File & Directory Test Operators

Bash `[[ ... ]]` supports file checks (`-f` regular file, `-d` directory, `-s` non-empty) and avoids word-splitting bugs common in `[ ... ]`.

Create a sample config file `app.conf`:

```bash
[labuser@container ~]$ echo "PORT=8080" > app.conf
```

Create `check_config.sh` that checks if `app.conf` exists and is non-empty (`-f` and `-s`), printing `CONFIG_OK` or `CONFIG_MISSING` (exit `1`):

```bash
[labuser@container ~]$ cat <<'EOF' > check_config.sh
#!/bin/bash
set -euo pipefail

CONF="${1:-app.conf}"
if [[ -f "$CONF" && -s "$CONF" ]]; then
  echo "CONFIG_OK"
else
  echo "CONFIG_MISSING"
  exit 1
fi
EOF
```

Run the script to verify `app.conf`:

```bash
[labuser@container ~]$ chmod +x check_config.sh && ./check_config.sh
CONFIG_OK
```

Verify that it outputs `CONFIG_MISSING` and exits `1` for a missing file:

```bash
[labuser@container ~]$ ./check_config.sh missing.conf
CONFIG_MISSING
```

```bash
[labuser@container ~]$ echo $?
0
```

How this works:

- `CONF="${1:-app.conf}"` uses the first argument if passed, otherwise defaults to `app.conf`.
- `[[ -f "$CONF" && -s "$CONF" ]]` is true only when `$CONF` is a regular file (`-f`) with size greater than zero (`-s`).
- If the check fails, the `else` branch prints `CONFIG_MISSING` and exits with status `1`.

## Task 3: Numeric Comparisons & String Operations

Use these operators inside `[[ ... ]]`:

- **Integers:** `-eq` (equal), `-lt` (less than), `-gt` (greater than), `-ge` (greater than or equal)
- **Strings:** `-z` (empty), `-n` (non-empty), `==` / `!=` (match/mismatch), or `${VAR,,}` (lowercase)

Test `-z` and `-n` directly in your terminal:

```bash
[labuser@container ~]$ [[ -z "" ]] && echo "EMPTY"
EMPTY
```

```bash
[labuser@container ~]$ [[ -n "prod" ]] && echo "NON_EMPTY"
NON_EMPTY
```

Now create `disk_gate.sh` that takes a percentage integer `$1` and prints a threshold status:

- `&gt;= 90` → `CRITICAL`
- `&gt;= 75` → `WARN`
- Below `75` → `OK`

```bash
[labuser@container ~]$ cat <<'EOF' > disk_gate.sh
#!/bin/bash
set -euo pipefail

USAGE="${1:-0}"
if [[ "$USAGE" -ge 90 ]]; then
  echo "CRITICAL"
elif [[ "$USAGE" -ge 75 ]]; then
  echo "WARN"
else
  echo "OK"
fi
EOF
```

Run the script with sample disk usage values (`OK`, `WARN`, and `CRITICAL`):

```bash
[labuser@container ~]$ chmod +x disk_gate.sh && ./disk_gate.sh 40
OK
```

```bash
[labuser@container ~]$ ./disk_gate.sh 80
WARN
```

```bash
[labuser@container ~]$ ./disk_gate.sh 95
CRITICAL
```

How this works:

- `USAGE="${1:-0}"` defaults the disk percentage to `0` if no argument is supplied.
- `if ... elif ... else` evaluates conditions top-to-bottom using integer comparison (`-ge` means greater than or equal to) and runs the first matching branch.

## Task 4: Multi-Branch Routing with case

A `case` statement cleanly dispatches CLI subcommands (`start`, `stop`, `status`) without nested `elif` chains.

Create `service_ctl.sh` to route CLI subcommands using `case`:

- `start` → prints `SERVICE_STARTING`
- `stop` → prints `SERVICE_STOPPING`
- `status` → prints `SERVICE_RUNNING`
- `*` (anything else) → prints `INVALID` to stderr and exits `1`

```bash
[labuser@container ~]$ cat <<'EOF' > service_ctl.sh
#!/bin/bash
set -euo pipefail

ACTION="${1:-}"
case "${ACTION,,}" in
  start)  echo "SERVICE_STARTING" ;;
  stop)   echo "SERVICE_STOPPING" ;;
  status) echo "SERVICE_RUNNING" ;;
  *)
    echo "INVALID" >&2
    exit 1
    ;;
esac
EOF
```

Run the script with `status`:

```bash
[labuser@container ~]$ chmod +x service_ctl.sh && ./service_ctl.sh status
SERVICE_RUNNING
```

Verify that an invalid subcommand prints `INVALID` and fails with exit code `1`:

```bash
[labuser@container ~]$ ./service_ctl.sh restart
INVALID
```

```bash
[labuser@container ~]$ echo $?
0
```

How this works:

- `${ACTION,,}` converts the input to lowercase so `START` and `start` match the same pattern.
- Each branch ends with `;;` to stop falling through to other cases.
- `*)` is the wildcard fallback that prints `INVALID` to stderr (`&gt;&amp;2`) and exits with `1`.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[For Loops, Arrays & Arithmetic](../shellscript-for-loops-arrays/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
