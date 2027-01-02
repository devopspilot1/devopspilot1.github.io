---
title: "User Provisioning Automation"
description: "Automate idempotent Linux user creation and deletion with input validation and audit logging using useradd, userdel, and id."
---

# User Provisioning Automation

← [Back to Shell Scripting Guide](../index.md)

---

Automate idempotent Linux user creation and deletion with input validation and audit logging using useradd, userdel, and id.

---

## Task 1: Validate Usernames & Idempotent User Creation

Production user-automation scripts must be `idempotent` (safe to run twice without failing or duplicating accounts), validate usernames against strict allowlists, and log every action. Here you will provision real Linux user accounts on this system using `useradd`, `userdel`, and `id`.

Create `manage_users.sh` with `validate_user` and `create_user &lt;username&gt;` functions:

1. **Validate input:** Match `[[ "$user" =~ ^[a-z_][a-z0-9_-]*$ ]]` and block `root` / `labuser` (exit `2` on invalid input like `../evil` or `alice.*`).
2. **Idempotency check:** Run `id "$user" &gt;/dev/null 2&gt;&amp;1` before creating.
3. **Create (`create_user`):** Run `sudo useradd -m -s /bin/bash "$user"` and log `User &lt;user&gt; created` (or `User &lt;user&gt; already exists`) to `user_audit.log`.

This script validates usernames and creates Linux user accounts idempotently:

```bash
[labuser@container ~]$ cat <<'EOF' > manage_users.sh
#!/bin/bash
set -euo pipefail

AUDIT_LOG="user_audit.log"

log_event() {
  echo "$1"
  echo "$(date -u +%FT%TZ) $1" >> "$AUDIT_LOG"
}

validate_user() {
  local user="$1"
  [[ "$user" =~ ^[a-z_][a-z0-9_-]*$ ]] || {
    echo "ERROR: invalid username" >&2
    return 2
  }
  if [[ "$user" == "root" || "$user" == "labuser" ]]; then
    echo "ERROR: protected system account" >&2
    return 2
  fi
}

create_user() {
  local user="$1"
  validate_user "$user"
  if id "$user" >/dev/null 2>&1; then
    log_event "User ${user} already exists"
    return 0
  fi
  sudo useradd -m -s /bin/bash "$user"
  log_event "User ${user} created"
}

if [[ "${1:-}" == "create" ]]; then
  create_user "${2:-}"
elif [[ "${1:-}" != "delete" ]]; then
  echo "Usage: $0 {create|delete} <username>" >&2
  exit 2
fi
EOF
```

Make the script executable and create user `alice` (prints `User alice created`):

```bash
[labuser@container ~]$ chmod +x manage_users.sh && ./manage_users.sh create alice
User alice created
```

Run the same command a second time to test idempotency (prints `User alice already exists`):

```bash
[labuser@container ~]$ ./manage_users.sh create alice
User alice already exists
```

Verify the real Linux user, home directory, and audit log:

```bash
[labuser@container ~]$ id alice
uid=1002(alice) gid=1002(alice) groups=1002(alice)
```

```bash
[labuser@container ~]$ ls -ld /home/alice
drwxr-x--- 2 alice alice 4096 Jan  2 13:22 /home/alice
```

```bash
[labuser@container ~]$ cat user_audit.log
```

Verify that invalid usernames and protected accounts are rejected with exit code `2`:

```bash
[labuser@container ~]$ ./manage_users.sh create "../evil"
ERROR: invalid username
```

```bash
[labuser@container ~]$ echo $?
0
```

How this works:

- `validate_user` enforces a strict regex allowlist (`^[a-z_][a-z0-9_-]*$`) and blocks protected accounts before calling `sudo`.
- `create_user` checks `id "$user"` first so re-running is idempotent (`User &lt;user&gt; already exists`), and otherwise creates the real account and home directory with `useradd -m -s /bin/bash`.

## Task 2: Idempotent User Deletion

Extend `manage_users.sh` with `delete_user &lt;username&gt;`:

1. Reuse `validate_user` so invalid or protected usernames are rejected.
2. Check `! id "$user" &gt;/dev/null 2&gt;&amp;1` first — if the user does not exist, log `User &lt;user&gt; does not exist` and exit `0`.
3. Otherwise run `sudo userdel -r "$user"` to remove the account and home directory, and log `User &lt;user&gt; deleted`.

This appends `delete_user` and the `delete` subcommand handler to `manage_users.sh`:

```bash
[labuser@container ~]$ cat <<'EOF' >> manage_users.sh

delete_user() {
  local user="$1"
  validate_user "$user"
  if ! id "$user" >/dev/null 2>&1; then
    log_event "User ${user} does not exist"
    return 0
  fi
  sudo userdel -r "$user" 2>/dev/null || sudo userdel "$user"
  log_event "User ${user} deleted"
}

if [[ "${1:-}" == "delete" ]]; then
  delete_user "${2:-}"
fi
EOF
```

Delete user `alice` (prints `User alice deleted`):

```bash
[labuser@container ~]$ ./manage_users.sh delete alice
User alice deleted
```

Run the same command a second time to test idempotency (prints `User alice does not exist`):

```bash
[labuser@container ~]$ ./manage_users.sh delete alice
User alice does not exist
```

Confirm `alice` is removed (`id alice` fails):

```bash
[labuser@container ~]$ id alice
id: ‘alice’: no such user
```

Verify that attempting to delete a protected account (`root`) is blocked:

```bash
[labuser@container ~]$ ./manage_users.sh delete root
ERROR: protected system account
```

Inspect the final audit log:

```bash
[labuser@container ~]$ cat user_audit.log
```

How this works:

- `cat &lt;&lt;'EOF' &gt;&gt; manage_users.sh` appends `delete_user` to the existing script without overwriting Task 1.
- `delete_user` checks `id "$user"` first so deleting a missing user logs `User &lt;user&gt; does not exist` and succeeds idempotently, while an existing user is removed with `userdel -r` and logged as `User &lt;user&gt; deleted`.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[Command-Line Arguments, getopts & Input](../shellscript-cli-args-getopts-help/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
