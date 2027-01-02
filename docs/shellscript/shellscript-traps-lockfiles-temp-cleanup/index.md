---
title: "Traps, Lockfiles & Temp File Cleanup"
description: "Use mktemp, trap EXIT/INT/TERM cleanup handlers, and flock non-blocking file locks to prevent temp-file leaks and overlapping cron runs."
---

# Traps, Lockfiles & Temp File Cleanup

← [Back to Shell Scripting Guide](../index.md)

---

Use mktemp, trap EXIT/INT/TERM cleanup handlers, and flock non-blocking file locks to prevent temp-file leaks and overlapping cron runs.

---

## Task 1: Safe Temp Files with mktemp & trap

Scripts often need temporary folders for scratch work. Hardcoding `/tmp/my_temp` is unsafe because two scripts could overwrite each other or leave junk behind if the script crashes.

Two Bash tools solve this cleanly:

- **`mktemp -d`:** Creates a brand-new, unique temporary directory under `/tmp` (e.g., `/tmp/tmp.AbCdEf1234`) and prints its path.
- **`trap cleanup EXIT INT TERM`:** Registers a cleanup function to run **automatically** whenever the script finishes, fails with an error, or is stopped with `Ctrl+C` (`INT` / `TERM`).

First, try `mktemp -d` directly in your terminal to see the unique directory path it creates:

```bash
[labuser@container ~]$ mktemp -d
/tmp/tmp.H5addNM2sl
```

Now create `safe_temp.sh`. This script creates a unique temp directory, saves its path to `last_tmp_path.txt`, writes a sample file inside it, and automatically deletes the temp directory when the script exits:

```bash
[labuser@container ~]$ cat <<'EOF' > safe_temp.sh
#!/bin/bash
set -euo pipefail

TMP_DIR=$(mktemp -d)
cleanup() {
  rm -rf "$TMP_DIR"
}
trap cleanup EXIT INT TERM

echo "$TMP_DIR" > last_tmp_path.txt
echo "working" > "${TMP_DIR}/work.txt"
EOF
```

Make the script executable and run it:

```bash
[labuser@container ~]$ chmod +x safe_temp.sh && ./safe_temp.sh
```

Check `last_tmp_path.txt` to see the temp directory path that was created:

```bash
[labuser@container ~]$ cat last_tmp_path.txt
```

Verify that `trap` automatically deleted that temp directory when the script exited (expect `No such file or directory`):

```bash
[labuser@container ~]$ ls -d "$(cat last_tmp_path.txt)"
ls: cannot access '/tmp/tmp.fRUD98MsOJ': No such file or directory
```

How this works:

- `TMP_DIR=$(mktemp -d)` creates a unique temp folder and stores its path in `TMP_DIR`.
- `cleanup()` defines what to remove (`rm -rf "$TMP_DIR"`).
- `trap cleanup EXIT INT TERM` tells Bash: *"No matter how this script ends, run `cleanup` before exiting."*

## Task 2: Single-Instance Locking with flock

If a cron job or backup script takes longer than expected, a second copy might start while the first is still running. To prevent two copies from overlapping, we use a **lock file** (`job.lock`) with `flock` to block any second instance from running until the current one finishes and releases the lock.

Why `flock` is better than creating a manual `touch job.lock` file:

- If a script using `touch job.lock` crashes, the file stays behind forever and blocks future runs.
- With `flock`, the **Linux kernel** holds the lock only while the process is alive — if the script exits or crashes, the kernel releases the lock automatically.

Two key pieces in the script:

- **`exec 9&gt;job.lock`:** In Linux, slots `0`, `1`, `2` are stdin, stdout, and stderr. Slots `3–9` are free for scripts to use. This opens `job.lock` on slot `9` for the entire script.
- **`flock -n 9`:** Tries to lock slot `9` in **non-blocking** mode (`-n`). If another copy already holds the lock, it doesn't wait — it immediately runs the `||` fallback, prints `Already locked: another instance is running`, and exits `1`.

Create `locked_job.sh`. It locks `job.lock` (an empty marker file the kernel uses to track the lock), simulates a 10-second job with `sleep "${1:-10}"`, and prints `Job completed successfully`:

```bash
[labuser@container ~]$ cat <<'EOF' > locked_job.sh
#!/bin/bash
set -euo pipefail

exec 9>job.lock
flock -n 9 || { echo "Already locked: another instance is running" >&2; exit 1; }

echo "Running job..."
sleep "${1:-10}"
echo "Job completed successfully"
EOF
```

Run the script normally once (takes 10 seconds, prints `Job completed successfully`, and releases the lock):

```bash
[labuser@container ~]$ chmod +x locked_job.sh && ./locked_job.sh
Running job...
Job completed successfully
```

Now test **two copies running at the same time** step by step:

1. Start the first copy in the background (holds the lock for `10` seconds):

```bash
[labuser@container ~]$ ./locked_job.sh &
Running job...
```

2. Within 10 seconds, try starting a second copy — it immediately prints `Already locked: another instance is running` and exits `1`:

```bash
[labuser@container ~]$ ./locked_job.sh
Already locked: another instance is running
```

3. Wait 10 seconds until the background job prints `Job completed successfully` (releasing the lock). Now run it again — since the lock is free, it acquires the lock and runs the job (press **Enter** first if you want a fresh prompt line):

```bash
[labuser@container ~]$ ./locked_job.sh
Already locked: another instance is running
```

How this works:

- `exec 9&gt;job.lock` keeps `job.lock` open on file descriptor `9` until the script exits.
- `flock -n 9 || { echo "Already locked: another instance is running" &gt;&amp;2; exit 1; }` ensures only one instance can pass this line at a time.
- When the background run finishes, the kernel automatically unlocks `job.lock` so the next run succeeds again.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[Text Processing with sed, awk & Cron](../shellscript-text-pipelines-sed-awk-cron/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
