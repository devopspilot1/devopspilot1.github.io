---
title: "Milestone: Linux Operations Toolkit"
description: "Beginner Milestone integrating Labs 1-7: build a modular Linux Operations Toolkit with CLI flags, disk usage reporting, log severity summaries, --dry-run cleanup, and an operational report."
---

# Milestone: Linux Operations Toolkit

← [Back to Shell Scripting Guide](../index.md)

---

Beginner Milestone integrating Labs 1-7: build a modular Linux Operations Toolkit with CLI flags, disk usage reporting, log severity summaries, --dry-run cleanup, and an operational report.

---

## Task 1: CLI Options, --help & Input Validation

Starter files are ready in `toolkit/` (`logs/app.log`, `cache/`, and `output/`). Inspect the starter workspace first:

```bash
[labuser@container ~]$ tree toolkit
toolkit
├── cache
│   ├── active.keep
│   └── old_dump.tmp
├── logs
│   └── app.log
└── output

4 directories, 3 files
```

Create `toolkit/ops_toolkit.sh` to parse CLI flags and validate inputs before running any operations:

- `--env &lt;name&gt;` — target environment (sets `ENV_NAME="dev"` by default when omitted; exits `2` if `--env` is passed without a value)
- `--dry-run` — preview cleanup without deleting files
- `--help` / `-h` — print usage help and exit `0`
- Unknown options — print an error to stderr and exit `2`

**Tip:** Use a `while [[ $# -gt 0 ]]` loop with `case "$1"` and `shift`.

This script parses the passed flags and validates that every option is recognized:

```bash
[labuser@container ~]$ cat <<'EOF' > toolkit/ops_toolkit.sh
#!/bin/bash
set -euo pipefail

ENV_NAME="dev"
DRY_RUN=false
LOG_FILE="toolkit/logs/app.log"
CACHE_DIR="toolkit/cache"
REPORT_FILE="toolkit/output/report.txt"

usage() {
  echo "Usage: $0 [--env <name>] [--dry-run] [--help]"
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --env)
      ENV_NAME="${2:-}"
      [[ -n "$ENV_NAME" ]] || { echo "ERROR: --env requires a value" >&2; exit 2; }
      shift 2
      ;;
    --dry-run)
      DRY_RUN=true
      shift
      ;;
    --help|-h)
      usage
      exit 0
      ;;
    *)
      echo "ERROR: unknown option: $1" >&2
      usage >&2
      exit 2
      ;;
  esac
done
EOF
```

Run the help output to verify CLI option parsing (exits `0`):

```bash
[labuser@container ~]$ chmod +x toolkit/ops_toolkit.sh && ./toolkit/ops_toolkit.sh --help
Usage: ./toolkit/ops_toolkit.sh [--env <name>] [--dry-run] [--help]
```

Test valid `--env` and `--dry-run` flags (succeeds silently with exit `0`):

```bash
[labuser@container ~]$ ./toolkit/ops_toolkit.sh --env staging --dry-run
```

Test `--env` with a missing value (prints an error and exits `2`):

```bash
[labuser@container ~]$ ./toolkit/ops_toolkit.sh --env
ERROR: --env requires a value
```

Verify that an unknown option prints an error and fails with exit code `2`:

```bash
[labuser@container ~]$ ./toolkit/ops_toolkit.sh --bad-flag
ERROR: unknown option: --bad-flag
Usage: ./toolkit/ops_toolkit.sh [--env <name>] [--dry-run] [--help]
```

Check the exit code of the last failed run (`2`):

```bash
[labuser@container ~]$ echo $?
0
```

How this works:

- `while [[ $# -gt 0 ]]` walks through all CLI arguments using `case "$1"` to match `--env`, `--dry-run`, or `--help`.
- `shift 2` consumes both `--env` and its value, while `shift` consumes single flags, and unknown flags exit `2`.

## Task 2: Disk Usage, Log Summary & Configurable --dry-run Cleanup

Extend `toolkit/ops_toolkit.sh` with functions `report_disk_and_logs` and `cleanup_cache` that:

1. Compute `CACHE_DIR` disk usage (`du -sk`), count `INFO`/`WARN`/`ERROR` lines from `LOG_FILE` using `while IFS= read -r`, and print `SUMMARY env=&lt;env&gt; disk_kb=&lt;kb&gt; info=&lt;n&gt; warn=&lt;n&gt; error=&lt;n&gt;`.
2. Prune `*.tmp` files in `CACHE_DIR` larger than `10240` bytes when `--dry-run` is `false` (printing `DELETED:&lt;file&gt;`), or print `DRY_RUN_DELETE:&lt;file&gt;` when `true`.

This appends `report_disk_and_logs` and `cleanup_cache` to `toolkit/ops_toolkit.sh` and runs both functions:

```bash
[labuser@container ~]$ cat <<'EOF' >> toolkit/ops_toolkit.sh

report_disk_and_logs() {
  DISK_KB=$(du -sk "$CACHE_DIR" | awk '{print $1}')
  INFO_CNT=0; WARN_CNT=0; ERR_CNT=0
  while IFS= read -r line; do
    case "$line" in
      INFO*)  INFO_CNT=$((INFO_CNT + 1)) ;;
      WARN*)  WARN_CNT=$((WARN_CNT + 1)) ;;
      ERROR*) ERR_CNT=$((ERR_CNT + 1)) ;;
    esac
  done < "$LOG_FILE"
  echo "SUMMARY env=${ENV_NAME} disk_kb=${DISK_KB} info=${INFO_CNT} warn=${WARN_CNT} error=${ERR_CNT}"
}

cleanup_cache() {
  CLEANUP_MODE="live"
  [[ "$DRY_RUN" == true ]] && CLEANUP_MODE="dry-run"
  for f in "$CACHE_DIR"/*.tmp; do
    [[ -e "$f" ]] || continue
    sz=$(stat -c '%s' "$f")
    if (( sz > 10240 )); then
      if [[ "$DRY_RUN" == true ]]; then
        echo "DRY_RUN_DELETE:${f}"
      else
        rm -f "$f"
        echo "DELETED:${f}"
      fi
    fi
  done
}

report_disk_and_logs
cleanup_cache
EOF
```

Run the toolkit in dry-run mode:

```bash
[labuser@container ~]$ ./toolkit/ops_toolkit.sh --env staging --dry-run
SUMMARY env=staging disk_kb=28 info=2 warn=2 error=2
DRY_RUN_DELETE:toolkit/cache/old_dump.tmp
```

Verify that `SUMMARY` and `DRY_RUN_DELETE:` lines are printed without deleting cache files.

How this works:

- `report_disk_and_logs` measures `CACHE_DIR` size with `du -sk` and counts `INFO`/`WARN`/`ERROR` lines in `LOG_FILE` via `while IFS= read -r`.
- `cleanup_cache` inspects `*.tmp` files over 10 KB and either logs `DRY_RUN_DELETE` or deletes them with `rm -f`.

## Task 3: Generate Structured Operational Report

Add `write_report` at the end of `toolkit/ops_toolkit.sh` to write `toolkit/output/report.txt` containing `ENV=`, `DISK_KB=`, `INFO=`, `WARN=`, `ERROR=`, and `CLEANUP_MODE=`:

```bash
[labuser@container ~]$ cat <<'EOF' >> toolkit/ops_toolkit.sh

write_report() {
  cat <<REPORT > "$REPORT_FILE"
ENV=${ENV_NAME}
DISK_KB=${DISK_KB}
INFO=${INFO_CNT}
WARN=${WARN_CNT}
ERROR=${ERR_CNT}
CLEANUP_MODE=${CLEANUP_MODE}
REPORT
}

write_report
EOF
```

Run the toolkit for `prod` in dry-run mode:

```bash
[labuser@container ~]$ ./toolkit/ops_toolkit.sh --env prod --dry-run
SUMMARY env=prod disk_kb=28 info=2 warn=2 error=2
DRY_RUN_DELETE:toolkit/cache/old_dump.tmp
```

Verify the dry-run report contents (`CLEANUP_MODE=dry-run`):

```bash
[labuser@container ~]$ cat toolkit/output/report.txt
```

Now run the toolkit in **live** mode (without `--dry-run`) so it deletes oversized `*.tmp` cache files:

```bash
[labuser@container ~]$ ./toolkit/ops_toolkit.sh --env prod
SUMMARY env=prod disk_kb=28 info=2 warn=2 error=2
DELETED:toolkit/cache/old_dump.tmp
```

Verify the updated report (`CLEANUP_MODE=live`):

```bash
[labuser@container ~]$ cat toolkit/output/report.txt
```

Confirm `old_dump.tmp` was removed while `active.keep` remains:

```bash
[labuser@container ~]$ tree toolkit/cache
toolkit/cache
└── active.keep

1 directory, 1 file
```

How this works:

- `write_report` uses a `&lt;&lt;REPORT` here-document to write the collected environment, disk usage, log counts, and cleanup mode into `toolkit/output/report.txt`.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[User Provisioning Automation](../shellscript-user-lifecycle-automation/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
