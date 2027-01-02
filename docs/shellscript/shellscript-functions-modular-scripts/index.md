---
title: "Functions, Arguments & Return Values"
description: "Structure reusable Bash functions with local variables, positional arguments, stdout vs return codes, nameref array returns, and ShellCheck best practices."
---

# Functions, Arguments & Return Values

← [Back to Shell Scripting Guide](../index.md)

---

Structure reusable Bash functions with local variables, positional arguments, stdout vs return codes, nameref array returns, and ShellCheck best practices.

---

## Task 1: What Is a Function? (Basic Function & Arguments)

A **function** groups a set of commands under a name so you can reuse them without repeating code. A function definition does **not** run on its own — it only executes when you call its name.

Create `basic_function.sh` with a `greeting` function that accepts a name via `$1` and call it three times. This script prints `Hello &lt;name&gt;` for each of the three names passed in:

```bash
[labuser@container ~]$ cat <<'EOF' > basic_function.sh
#!/bin/bash
set -euo pipefail

greeting() {
  echo "Hello $1"
}

greeting "DevopsPilot"
greeting "Alice"
greeting "Shellscript"
EOF
```

Make it executable and run it:

```bash
[labuser@container ~]$ chmod +x basic_function.sh && ./basic_function.sh
Hello DevopsPilot
Hello Alice
Hello Shellscript
```

How this works:

- `greeting() { ... }` defines the function; inside it, `$1` refers to the first argument passed to that function call (not the script's `$1`).
- Calling `greeting "DevopsPilot"`, `greeting "Alice"`, and `greeting "Shellscript"` runs the same logic three times with different inputs.

## Task 2: Return Numbers (return) and Strings (echo + local)

In Bash, functions pass data back in two ways:

- **Return a number (`0–255`):** Use `return` to send back an exit/status code, then read it with `$?` (`0` = success, `1–255` = error or numeric result).
- **Return text/strings:** Use `echo` inside the function and capture its output with `$(...)` (command substitution).
- **Keep variables safe with `local`:** By default, every variable in Bash is **global** (shared across the whole script). Writing `local var=...` locks that variable inside the function so it cannot accidentally overwrite a variable with the same name outside the function.

Create `return_demo.sh` with an `addition` function (using `return` + `$?`) and a `format_status` function (using `echo` + `$(...)`). This script adds two numbers via an exit status code and formats a service status string via command output:

```bash
[labuser@container ~]$ cat <<'EOF' > return_demo.sh
#!/bin/bash
set -euo pipefail

addition() {
  local num1="$1"
  local num2="$2"
  return $(( num1 + num2 ))
}

format_status() {
  local svc="$1"
  local state="$2"
  echo "[${svc}] ${state}"
}

sum=0
addition 20 5 || sum=$?
echo "The output is ${sum}"

status_msg=$(format_status "nginx" "healthy")
echo "$status_msg"
EOF
```

Run the script:

```bash
[labuser@container ~]$ chmod +x return_demo.sh && ./return_demo.sh
The output is 25
[nginx] healthy
```

How this works:

- `local num1="$1"` and `local svc="$1"` keep variables scoped strictly inside their functions.
- `addition 20 5` returns `25` as an exit code; using `|| sum=$?` captures the non-zero return value without triggering `set -e` to exit early.
- `status_msg=$(format_status "nginx" "healthy")` captures the function's `echo` output as a string.

## Task 3: Return an Array via nameref (local -n)

Because `return` only supports integers (`0–255`), a function cannot `return` an array directly. Instead, Bash 4.3+ lets you pass the **name** of an array into a function and edit it directly using a **nameref** (`local -n`).

Create `collect_ports.sh` using `local -n` to populate an array with `80`, `443`, and `8085` and print `PORTS=3`:

```bash
[labuser@container ~]$ cat <<'EOF' > collect_ports.sh
#!/bin/bash
set -euo pipefail

load_ports() {
  local -n target_ref="$1"
  target_ref=("80" "443" "8085")
}

declare -a my_ports=()
load_ports my_ports
echo "PORTS=${#my_ports[@]}"
EOF
```

Run the script:

```bash
[labuser@container ~]$ chmod +x collect_ports.sh && ./collect_ports.sh
PORTS=3
```

How this works:

- **Why `declare -a my_ports=()` is used:** `declare -a` explicitly creates `my_ports` as an empty **indexed array** before passing it to `load_ports`. While `my_ports=()` also works, `declare -a` makes the type unmistakable and keeps strict mode (`set -u`) happy.
- `load_ports my_ports` passes the **name** `"my_ports"` (notice there is no `$` in front of `my_ports`) into `load_ports`.
- **What `local -n target_ref="$1"` (nameref) does:** `local` keeps `target_ref` scoped inside the function, and `-n` turns it into a **direct alias (nickname)** for `my_ports`. Assigning `target_ref=("80" "443" "8085")` modifies `my_ports` directly in place.
- `${#my_ports[@]}` counts the items in `my_ports` and prints `PORTS=3`.

## Task 4: Modular Real-World Script (Functions Calling Functions)

In real automation scripts, small single-purpose functions call each other — for example, a helper function checks whether a dependency or user exists and returns `0` or `1`, and a runner function acts on that result.

Create `check_tools.sh` with a `has_command` helper called inside `audit_tools`. This script checks whether `bash`, `awk`, and `missing_tool` are installed on the system and prints `OK:&lt;tool&gt;` if found or `MISSING:&lt;tool&gt;` if not:

```bash
[labuser@container ~]$ cat <<'EOF' > check_tools.sh
#!/bin/bash
set -euo pipefail

has_command() {
  local cmd="$1"
  command -v "$cmd" >/dev/null 2>&1
}

audit_tools() {
  local tools=("bash" "awk" "missing_tool")
  for tool in "${tools[@]}"; do
    if has_command "$tool"; then
      echo "OK:${tool}"
    else
      echo "MISSING:${tool}"
    fi
  done
}

audit_tools
EOF
```

Run the modular tool-check script:

```bash
[labuser@container ~]$ chmod +x check_tools.sh && ./check_tools.sh
OK:bash
OK:awk
MISSING:missing_tool
```

How this works:

- `has_command` returns exit status `0` if the tool exists in `$PATH`, or non-zero otherwise.
- `audit_tools` loops over `tools` and calls `if has_command "$tool"; then` directly — cleanly separating the check logic from the reporting loop.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[Milestone: Linux Operations Toolkit](../shellscript-milestone-linux-ops-toolkit/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
