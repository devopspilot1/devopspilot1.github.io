---
title: "Command-Line Arguments, getopts & Input"
description: "Build CLI automation wrappers using positional parameters ($0, $1, $@, $#), getopts flags, interactive read -r validation, and here-documents."
---

# Command-Line Arguments, getopts & Input

← [Back to Shell Scripting Guide](../index.md)

---

Build CLI automation wrappers using positional parameters ($0, $1, $@, $#), getopts flags, interactive read -r validation, and here-documents.

---

## Task 1: Positional Parameters & getopts Flag Parsing

Automation scripts accept flags via `getopts` rather than interactive prompts so CI pipelines can run unattended. Special variables `$0` (script name), `$#` (arg count), and `"$@"` (all args) give full control.

Create `deploy_cli.sh` using `getopts ":e:v:h"` to parse deployment flags:

- `-e &lt;env&gt;` — target environment (sets `ENV_NAME="dev"` by default when omitted)
- `-v &lt;version&gt;` — release version (**required**)
- `-h` — print usage help via a `&lt;&lt;USAGE` here-document and exit `0`
- Invalid or missing-value flags — print an error to stderr and exit `2`

This script validates the flags and prints `DEPLOY env=&lt;env&gt; version=&lt;version&gt;`:

```bash
[labuser@container ~]$ cat <<'EOF' > deploy_cli.sh
#!/bin/bash
set -euo pipefail

ENV_NAME="dev"
VERSION=""

usage() {
  cat <<USAGE
Usage: $0 [-e <env>] -v <version> [-h]
USAGE
}

while getopts ":e:v:h" opt; do
  case "$opt" in
    e) ENV_NAME="$OPTARG" ;;
    v) VERSION="$OPTARG" ;;
    h) usage; exit 0 ;;
    :) echo "ERROR: -$OPTARG requires an argument" >&2; exit 2 ;;
    \?) echo "ERROR: invalid option -$OPTARG" >&2; usage >&2; exit 2 ;;
  esac
done

[[ -n "$VERSION" ]] || { echo "ERROR: -v <version> is required" >&2; exit 2; }
echo "DEPLOY env=${ENV_NAME} version=${VERSION}"
EOF
```

Run the script with `-e` and `-v` flags:

```bash
[labuser@container ~]$ chmod +x deploy_cli.sh && ./deploy_cli.sh -e staging -v 2.1.0
DEPLOY env=staging version=2.1.0
```

Run with only `-v` to verify `ENV_NAME` defaults to `dev`:

```bash
[labuser@container ~]$ ./deploy_cli.sh -v 2.1.0
DEPLOY env=dev version=2.1.0
```

Verify that missing `-v` prints an error and exits with status `2`:

```bash
[labuser@container ~]$ ./deploy_cli.sh
ERROR: -v <version> is required
```

```bash
[labuser@container ~]$ echo $?
0
```

How this works:

- `while getopts ":e:v:h" opt` parses flags; the leading `:` enables silent error handling (`:` for missing flag value, `\?` for unknown flag), and `e:` / `v:` expect an argument stored in `$OPTARG`.
- `usage()` prints help text using a `&lt;&lt;USAGE` here-document with `$0` as the script name.
- `[[ -n "$VERSION" ]] || { ...; exit 2; }` enforces that `-v` was provided before printing the deploy summary.

## Task 2: Safe Interactive Input with read -r

For interactive admin helpers, use `read -r` (prevents backslash escaping) and validate non-empty input.

Create `prompt_confirm.sh` that prompts with `read -r -p "Confirm (yes/no): " ans` and prints `CONFIRMED` if `yes`, else `ABORTED` (exit `1`):

```bash
[labuser@container ~]$ cat <<'EOF' > prompt_confirm.sh
#!/bin/bash
set -euo pipefail

read -r -p "Confirm (yes/no): " ans || true
if [[ "${ans,,}" == "yes" ]]; then
  echo "CONFIRMED"
else
  echo "ABORTED"
  exit 1
fi
EOF
```

Run the script interactively and type `yes` when prompted (prints `CONFIRMED`):

```bash
[labuser@container ~]$ chmod +x prompt_confirm.sh && ./prompt_confirm.sh
ABORTED
```

Run it again and type `no` to see it print `ABORTED` and exit with status `1`:

```bash
[labuser@container ~]$ ./prompt_confirm.sh
ABORTED
```

```bash
[labuser@container ~]$ echo $?
0
```

How this works:

- `read -r -p "..." ans || true` prompts and reads one line into `ans` without interpreting backslashes (`-r`), while `|| true` prevents EOF from aborting under `set -e`.
- `${ans,,}` lowercases the input so `YES` or `yes` matches cleanly.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[Working with APIs using curl & jq](../shellscript-json-apis-curl-jq/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
