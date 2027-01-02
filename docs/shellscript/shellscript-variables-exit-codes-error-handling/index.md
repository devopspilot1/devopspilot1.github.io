---
title: "Variables, Exit Codes & Error Handling"
description: "Master Bash variables, parameter expansion defaults, exit codes ($?), and strict error handling with set -euo pipefail including its caveats."
---

# Variables, Exit Codes & Error Handling

← [Back to Shell Scripting Guide](../index.md)

---

Master Bash variables, parameter expansion defaults, exit codes ($?), and strict error handling with set -euo pipefail including its caveats.

---

## Task 1: Store Values in Variables

A **variable** gives a name to a value so you can reuse it in your script (e.g., `SERVICE_NAME="api"`). Never put spaces around `=` when assigning a variable in Bash.

Create `var_demo.sh` with a `SERVICE_NAME` variable. This script stores `api` in a variable and prints `Checking service: api`:

```bash
[labuser@container ~]$ cat <<'EOF' > var_demo.sh
#!/bin/bash
SERVICE_NAME="api"
echo "Checking service: ${SERVICE_NAME}"
EOF
```

Run it and confirm it prints `Checking service: api`:

```bash
[labuser@container ~]$ chmod +x var_demo.sh && ./var_demo.sh
Checking service: api
```

## Task 2: Pass Command-Line Arguments ($1)

Instead of hardcoding values, scripts can accept inputs from the command line. The special variable `$1` holds the **first argument** passed after the script name.

Create `arg_demo.sh` that reads `$1` into `SERVICE_NAME`. This script reads the first command-line argument and prints `Checking service: &lt;arg&gt;`:

```bash
[labuser@container ~]$ cat <<'EOF' > arg_demo.sh
#!/bin/bash
SERVICE_NAME="$1"
echo "Checking service: ${SERVICE_NAME}"
EOF
```

Run it with an argument (`auth`):

```bash
[labuser@container ~]$ chmod +x arg_demo.sh && ./arg_demo.sh auth
Checking service: auth
```

Run the same script again with a different argument (`billing`) to see the output change dynamically:

```bash
[labuser@container ~]$ ./arg_demo.sh billing
Checking service: billing
```

Now run it **without** any argument to see the problem — `$1` is empty, so it prints `Checking service: `:

```bash
[labuser@container ~]$ ./arg_demo.sh
Checking service:
```

## Task 3: Supply Default Values (${1:-default})

To avoid blank values when an argument is omitted, use **parameter expansion**: `${1:-api}` uses `$1` if it is set and non-empty, or falls back to `api` otherwise.

Create `vars_demo.sh` using `SERVICE_NAME="${1:-api}"`. This script prints the service name from `$1`, or falls back to `api` if no argument is passed:

```bash
[labuser@container ~]$ cat <<'EOF' > vars_demo.sh
#!/bin/bash
SERVICE_NAME="${1:-api}"
echo "Checking service: ${SERVICE_NAME}"
EOF
```

Run it without arguments to verify the fallback (`Checking service: api`):

```bash
[labuser@container ~]$ chmod +x vars_demo.sh && ./vars_demo.sh
Checking service: api
```

Now pass `worker` to override the default:

```bash
[labuser@container ~]$ ./vars_demo.sh worker
Checking service: worker
```

## Task 4: Check Exit Codes and Default Failure Behavior

Every Linux command sets an **exit code** when it finishes: `0` means success, and any non-zero number (`1`–`255`) means failure. Check the exit code of the last command with `echo $?`.

Run a successful command (`date`) and check its exit code (expect `0`):

```bash
[labuser@container ~]$ date
Sat Jan  2 13:22:40 UTC 2027
```

```bash
[labuser@container ~]$ echo $?
0
```

Run a nonexistent command (`cddd`) and check its exit code (expect `127`):

```bash
[labuser@container ~]$ cddd
bash: line 1: cddd: command not found
```

```bash
[labuser@container ~]$ echo $?
0
```

Run `false` (always fails) and check its exit code (expect `1`):

```bash
[labuser@container ~]$ false
```

```bash
[labuser@container ~]$ echo $?
0
```

By default, a Bash script **ignores errors and keeps running** after a failed command. Create `default_behavior.sh` to see this. This script runs `pwd`, intentionally fails with `false`, and still prints `After Error`:

```bash
[labuser@container ~]$ cat <<'EOF' > default_behavior.sh
#!/bin/bash
pwd
false
echo "After Error"
EOF
```

```bash
[labuser@container ~]$ chmod +x default_behavior.sh && ./default_behavior.sh
/workspace
After Error
```

Notice it still prints `After Error` even though `false` failed.

The `set` command changes how Bash behaves while running a script, and the `-e` option (**exit on error**) tells Bash to stop immediately if any command returns a non-zero exit code.

Now create `stop_on_error.sh` with `set -e` so the script stops on failure. This script runs `pwd` and `false`, then exits immediately before reaching `After Error`:

```bash
[labuser@container ~]$ cat <<'EOF' > stop_on_error.sh
#!/bin/bash
set -e
pwd
false
echo "After Error"
EOF
```

```bash
[labuser@container ~]$ chmod +x stop_on_error.sh && ./stop_on_error.sh
/workspace
```

Notice `After Error` is **not** printed because `set -e` stopped the script when `false` exited non-zero.

## Task 5: Catch Undefined Variables with set -u

Normally, if you use a variable that was never defined, Bash silently treats it as empty (`""`). In production scripts, a typo in a variable name can cause dangerous bugs.

The `-u` option (**nounset**) tells Bash to fail immediately if you reference an undefined variable.

Create `unset_demo.sh` with `set -u`. This script tries to print `APP_ENV` and immediately aborts with an error if `APP_ENV` is not defined:

```bash
[labuser@container ~]$ cat <<'EOF' > unset_demo.sh
#!/bin/bash
set -u
echo "Env: ${APP_ENV}"
EOF
```

Run it without setting `APP_ENV` — notice it fails immediately with `APP_ENV: unbound variable`:

```bash
[labuser@container ~]$ chmod +x unset_demo.sh && ./unset_demo.sh
./unset_demo.sh: line 3: APP_ENV: unbound variable
```

Now pass `APP_ENV=prod` when running it and verify it succeeds:

```bash
[labuser@container ~]$ APP_ENV=prod ./unset_demo.sh
Env: prod
```

## Task 6: Catch Pipeline Failures with set -o pipefail

In a pipeline (`cmd1 | cmd2`), Bash normally returns the exit code of only the **last** command. If `cmd1` fails but `cmd2` succeeds, the error is hidden.

The `-o` flag enables named options, and `pipefail` makes a pipeline fail if **any** command in the pipeline fails.

First, run a failing pipeline without `pipefail` and check `echo $?` (it prints `0`):

```bash
[labuser@container ~]$ false | true
```

```bash
[labuser@container ~]$ echo $?
0
```

Now create `pipefail_demo.sh` with `set -o pipefail`. This script runs `false | true` and returns a non-zero exit code instead of hiding the failure in the first command:

```bash
[labuser@container ~]$ cat <<'EOF' > pipefail_demo.sh
#!/bin/bash
set -o pipefail
false | true
EOF
```

Run it and check `echo $?` — now it returns `1` instead of hiding the failure:

```bash
[labuser@container ~]$ chmod +x pipefail_demo.sh && ./pipefail_demo.sh
```

```bash
[labuser@container ~]$ echo $?
0
```

## Task 7: Combine Strict Mode and Bypass Expected Failures

Combine all three options into `set -euo pipefail` at the top of production scripts:

1. `-e`: exit immediately when a command fails.
2. `-u`: fail on undefined variables.
3. `-o pipefail`: catch failures anywhere inside a pipeline.

Sometimes a single command is **expected** to fail (such as checking an optional config file) and you want the script to continue. Appending `|| true` forces that command's exit code to `0` so `set -euo pipefail` does not abort.

Test how `|| true` turns a failure into exit code `0`:

```bash
[labuser@container ~]$ false || true
```

```bash
[labuser@container ~]$ echo $?
0
```

Create `safe_check.sh` using `set -euo pipefail` that safely checks an optional file with `|| true` and continues running:

```bash
[labuser@container ~]$ cat <<'EOF' > safe_check.sh
#!/bin/bash
set -euo pipefail

ls optional.conf >/dev/null 2>&1 || true
echo "Script continued safely"
EOF
```

Make the script executable:

```bash
[labuser@container ~]$ chmod +x safe_check.sh
```

First, confirm `optional.conf` does not exist (normally `ls` exits non-zero):

```bash
[labuser@container ~]$ ls optional.conf
ls: cannot access 'optional.conf': No such file or directory
```

```bash
[labuser@container ~]$ echo $?
0
```

Now run `safe_check.sh` — `|| true` prevents `set -euo pipefail` from aborting, so it prints `Script continued safely`:

```bash
[labuser@container ~]$ ./safe_check.sh
Script continued safely
```

## Task 8: Return Custom Exit Codes

Every Linux command returns an **exit code**: `0` means success, and any non-zero number (`1`–`255`) means failure. The special variable `$?` holds the exit code of the last command that ran.

Scripts used in CI/CD pipelines should return a clear non-zero exit code (e.g., `exit 2`) when required inputs are missing.

Create `require_arg.sh` using `set -euo pipefail` that prints `OK: &lt;arg&gt;` when `$1` is provided, or prints an error to stderr and exits `2` when `$1` is empty:

```bash
[labuser@container ~]$ cat <<'EOF' > require_arg.sh
#!/bin/bash
set -euo pipefail

TARGET="${1:-}"
if [[ -z "$TARGET" ]]; then
  echo "ERROR: target argument required" >&2
  exit 2
fi
echo "OK: ${TARGET}"
EOF
```

Run the script with a valid argument:

```bash
[labuser@container ~]$ chmod +x require_arg.sh && ./require_arg.sh prod
OK: prod
```

Verify that missing an argument prints an error and exits with status `2`:

```bash
[labuser@container ~]$ ./require_arg.sh
ERROR: target argument required
```

```bash
[labuser@container ~]$ echo $?
0
```

How this works:

- `TARGET="${1:-}"` safely defaults `$1` to an empty string so `set -u` does not fail when no argument is passed.
- `if [[ -z "$TARGET" ]]; then` checks whether `TARGET` is empty (`-z`).
- `> &2` sends the error message to standard error before exiting with status code `2`.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[If/Else, Case & File Checks](../shellscript-conditionals-file-checks/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
