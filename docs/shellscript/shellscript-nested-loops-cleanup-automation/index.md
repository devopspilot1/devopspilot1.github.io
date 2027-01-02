---
title: "Nested Loops & Cleanup Automation"
description: "Use nested for loops, file-size thresholds, and --dry-run safety flags to clean up temporary and oversized files across multiple directories."
---

# Nested Loops & Cleanup Automation

← [Back to Shell Scripting Guide](../index.md)

---

Use nested for loops, file-size thresholds, and --dry-run safety flags to clean up temporary and oversized files across multiple directories.

---

## Task 1: Basic Nested for Loops

A **nested loop** is a loop inside another loop:

- The **outer loop** picks one item.
- For that single outer item, the **inner loop** runs all of its items from start to finish before the outer loop moves to the next item.

Create `nested_basics.sh` to loop over two environments (`dev`, `prod`) and two services (`api`, `web`). This script prints all four `&lt;env&gt;-&lt;service&gt;` combinations (`dev-api`, `dev-web`, `prod-api`, `prod-web`):

```bash
[labuser@container ~]$ cat <<'EOF' > nested_basics.sh
#!/bin/bash
set -euo pipefail

for env in dev prod; do
  for service in api web; do
    echo "${env}-${service}"
  done
done
EOF
```

Make it executable and run it:

```bash
[labuser@container ~]$ chmod +x nested_basics.sh && ./nested_basics.sh
dev-api
dev-web
prod-api
prod-web
```

How this works:

- First, the outer loop sets `env=dev`, and the inner loop runs completely (`service=api`, then `service=web`), printing `dev-api` and `dev-web`.
- Next, the outer loop moves to `env=prod`, and the inner loop runs completely again, printing `prod-api` and `prod-web`.
- Because `2` outer items × `2` inner items run, the `echo` command executes `4` times total.

## Task 2: Safely Delete Large Log Files (--dry-run)

Always test destructive cleanup scripts with a `--dry-run` mode before removing files.

Sample log files (`logs/huge.log` and `logs/small.log`) have been prepared in `/workspace`. Inspect them first:

```bash
[labuser@container ~]$ ls -lh logs
total 24K
-rw-r--r-- 1 labuser labuser 20K Jan  2 13:22 huge.log
-rw-r--r-- 1 labuser labuser   6 Jan  2 13:22 small.log
```

Create `prune_large.sh` to scan `logs/` for files larger than `10240` bytes (`stat -c '%s'`):

- With `--dry-run`: prints `WOULD_DELETE:&lt;file&gt;` without deleting anything.
- Without `--dry-run`: deletes the oversized file and prints `DELETED:&lt;file&gt;`.

```bash
[labuser@container ~]$ cat <<'EOF' > prune_large.sh
#!/bin/bash
set -euo pipefail

DRY_RUN=false
[[ "${1:-}" == "--dry-run" ]] && DRY_RUN=true

for f in logs/*; do
  [[ -f "$f" ]] || continue
  sz=$(stat -c '%s' "$f")
  if (( sz > 10240 )); then
    if [[ "$DRY_RUN" == true ]]; then
      echo "WOULD_DELETE:${f}"
    else
      rm -f "$f"
      echo "DELETED:${f}"
    fi
  fi
done
EOF
```

Run in dry-run mode first:

```bash
[labuser@container ~]$ chmod +x prune_large.sh && ./prune_large.sh --dry-run
WOULD_DELETE:logs/huge.log
```

Verify that `huge.log` is still intact before live pruning:

```bash
[labuser@container ~]$ ls -lh logs
total 24K
-rw-r--r-- 1 labuser labuser 20K Jan  2 13:22 huge.log
-rw-r--r-- 1 labuser labuser   6 Jan  2 13:22 small.log
```

Now run the script without `--dry-run` to delete `huge.log`:

```bash
[labuser@container ~]$ ./prune_large.sh
DELETED:logs/huge.log
```

Verify that `huge.log` has been removed while `small.log` remains:

```bash
[labuser@container ~]$ ls -lh logs
total 4.0K
-rw-r--r-- 1 labuser labuser 6 Jan  2 13:22 small.log
```

**Tip (`find -size`):** For quick one-liners without a loop, `find` can filter by size and extension directly — e.g. `find logs -type f -name "*.log" -size +10k -delete` (supports `k`, `M`, `G` suffixes).

How this works:

- `[[ "${1:-}" == "--dry-run" ]] && DRY_RUN=true` enables dry-run mode when `--dry-run` is passed.
- `[[ -f "$f" ]] || continue` skips directories or unmatched globs, and `stat -c '%s' "$f"` reads the file size in bytes.
- `if (( sz > 10240 ))` uses arithmetic comparison and either previews (`WOULD_DELETE`) or deletes (`rm -f`) files over 10 KB.

## Task 3: Clean Up Old Files Across Multiple Folders

Nested loops let you iterate over multiple target folders and multiple file extensions (`.log`, `.txt`) in one pass, combining them with `find` time filters:

- `-mtime` — modified time in days (e.g. `-mtime +7`)
- `-ctime` — metadata/change time in days
- `-atime` — accessed time in days
- `-mmin` — modified time in minutes (e.g. `-mmin +1` matches files modified more than 1 minute ago)

![Nested for loops across directories and extensions](assets/for-for-1.png)

Sample folders (`/tmp/log_files`, `/tmp/error_files`, and `/tmp/access_files`) with files modified 5 minutes ago have been prepared. Inspect them before cleanup:

```bash
[labuser@container ~]$ ls -lh /tmp/log_files /tmp/error_files /tmp/access_files
/tmp/access_files:
total 0
-rw-r--r-- 1 root root 0 Jan  2 13:17 access.log
-rw-r--r-- 1 root root 0 Jan  2 13:17 access1.txt
-rw-r--r-- 1 root root 0 Jan  2 13:17 access2.txt
-rw-r--r-- 1 root root 0 Jan  2 13:17 access_new.log
-rw-r--r-- 1 root root 0 Jan  2 13:22 keep.conf
-rw-r--r-- 1 root root 0 Jan  2 13:17 test.txt

/tmp/error_files:
total 0
-rw-r--r-- 1 root root 0 Jan  2 13:17 access.log
-rw-r--r-- 1 root root 0 Jan  2 13:17 access1.txt
-rw-r--r-- 1 root root 0 Jan  2 13:17 access2.txt
-rw-r--r-- 1 root root 0 Jan  2 13:17 access_new.log
-rw-r--r-- 1 root root 0 Jan  2 13:22 keep.conf
-rw-r--r-- 1 root root 0 Jan  2 13:17 test.txt

/tmp/log_files:
total 0
-rw-r--r-- 1 root root 0 Jan  2 13:17 access.log
-rw-r--r-- 1 root root 0 Jan  2 13:17 access1.txt
... (output truncated) ...
-rw-r--r-- 1 root root 0 Jan  2 13:22 keep.conf
-rw-r--r-- 1 root root 0 Jan  2 13:17 test.txt
```

Create `clean_multi.sh` that loops over `TARGET_FOLDERS` and `FILE_EXTENSIONS` and deletes matching `.log` and `.txt` files older than `1` minute:

```bash
[labuser@container ~]$ cat <<'EOF' > clean_multi.sh
#!/bin/bash
set -euo pipefail

TARGET_PATH="/tmp"
TARGET_FOLDERS=("log_files" "error_files" "access_files")
FILE_EXTENSIONS=(".log" ".txt")
TARGET_TIME_IN_MINUTES="1"

for folder in "${TARGET_FOLDERS[@]}"; do
  for extension in "${FILE_EXTENSIONS[@]}"; do
    echo "Deleting file extension ${extension} in folder ${folder}"
    find "${TARGET_PATH}/${folder}" -type f -name "*${extension}" -mmin +"${TARGET_TIME_IN_MINUTES}" -delete
  done
done
EOF
```

Run the cleanup script:

```bash
[labuser@container ~]$ chmod +x clean_multi.sh && ./clean_multi.sh
Deleting file extension .log in folder log_files
find: cannot delete ‘/tmp/log_files/access_new.log’: Permission denied
find: cannot delete ‘/tmp/log_files/access.log’: Permission denied
```

Verify that the old `.log` and `.txt` files were removed while `keep.conf` remains:

```bash
[labuser@container ~]$ ls -lh /tmp/log_files /tmp/error_files /tmp/access_files
/tmp/access_files:
total 0
-rw-r--r-- 1 root root 0 Jan  2 13:17 access.log
-rw-r--r-- 1 root root 0 Jan  2 13:17 access1.txt
-rw-r--r-- 1 root root 0 Jan  2 13:17 access2.txt
-rw-r--r-- 1 root root 0 Jan  2 13:17 access_new.log
-rw-r--r-- 1 root root 0 Jan  2 13:22 keep.conf
-rw-r--r-- 1 root root 0 Jan  2 13:17 test.txt

/tmp/error_files:
total 0
-rw-r--r-- 1 root root 0 Jan  2 13:17 access.log
-rw-r--r-- 1 root root 0 Jan  2 13:17 access1.txt
-rw-r--r-- 1 root root 0 Jan  2 13:17 access2.txt
-rw-r--r-- 1 root root 0 Jan  2 13:17 access_new.log
-rw-r--r-- 1 root root 0 Jan  2 13:22 keep.conf
-rw-r--r-- 1 root root 0 Jan  2 13:17 test.txt

/tmp/log_files:
total 0
-rw-r--r-- 1 root root 0 Jan  2 13:17 access.log
-rw-r--r-- 1 root root 0 Jan  2 13:17 access1.txt
... (output truncated) ...
-rw-r--r-- 1 root root 0 Jan  2 13:22 keep.conf
-rw-r--r-- 1 root root 0 Jan  2 13:17 test.txt
```

How this works:

- The outer loop (`for folder in "${TARGET_FOLDERS[@]}"`) iterates through `log_files`, `error_files`, and `access_files`.
- The inner loop (`for extension in "${FILE_EXTENSIONS[@]}"`) runs for both `.log` and `.txt` inside each folder.
- `find "${TARGET_PATH}/${folder}" -type f -name "*${extension}" -mmin +"${TARGET_TIME_IN_MINUTES}" -delete` removes only matching regular files modified more than 1 minute ago, leaving `keep.conf` untouched.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[While Loops & Log Parsing](../shellscript-while-loops-log-parsing/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
