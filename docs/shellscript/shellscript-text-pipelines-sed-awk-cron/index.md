---
title: "Text Processing with sed, awk & Cron"
description: "Combine grep, cut, sort, uniq, sed, and awk for log and config pipelines, and validate cron schedules with an isolated environment harness."
---

# Text Processing with sed, awk & Cron

← [Back to Shell Scripting Guide](../index.md)

---

Combine grep, cut, sort, uniq, sed, and awk for log and config pipelines, and validate cron schedules with an isolated environment harness.

---

## Task 1: SRE Log Analyzer Script (cut, sort, uniq & awk)

In real DevOps scripts, small Unix text tools work together in a pipeline to turn raw log files into actionable metrics:

- **`cut -d' ' -f2`:** Splits each line by spaces and extracts column 2 (the client IP after the timestamp).
- **`sort | uniq -c`:** Sorts lines so identical items sit next to each other, then counts duplicates.
- **`awk`:** Reads structured columns (`$1` = timestamp, `$2` = IP, `$5` = HTTP status, `$6` = latency) to filter errors and calculate averages.

First, inspect the 15-line access log in `app_ops/access.log`:

```bash
[labuser@container ~]$ cat app_ops/access.log
```

Create `app_ops/analyze.sh`. This script reads `app_ops/access.log`, computes unique IPs, HTTP `500` errors, average latency (`ms`), and the top requesting IP, prints the summary, and saves it to `app_ops/metrics.txt`:

```bash
[labuser@container ~]$ cat <<'EOF' > app_ops/analyze.sh
#!/bin/bash
set -euo pipefail

LOG="app_ops/access.log"

uniq_ips=$(cut -d' ' -f2 "$LOG" | sort -u | wc -l)
err_500=$(awk '$5 == 500 {c++} END {print c+0}' "$LOG")
avg_ms=$(awk '{gsub(/ms/, "", $6); sum+=$6; n++} END {printf "%.1f", (n>0 ? sum/n : 0)}' "$LOG")
top_ip=$(cut -d' ' -f2 "$LOG" | sort | uniq -c | sort -nr | awk 'NR==1 {print $2}')

cat <<OUT > app_ops/metrics.txt
UNIQUE_IPS=${uniq_ips}
ERR_500=${err_500}
AVG_LATENCY_MS=${avg_ms}
TOP_IP=${top_ip}
OUT

cat app_ops/metrics.txt
EOF
```

Make the script executable and run it:

```bash
[labuser@container ~]$ chmod +x app_ops/analyze.sh && ./app_ops/analyze.sh
UNIQUE_IPS=5
ERR_500=3
AVG_LATENCY_MS=71.3
TOP_IP=10.0.0.1
```

How this works:

- `cut -d' ' -f2 "$LOG" | sort -u | wc -l` grabs column 2 (IPs), removes duplicates (`sort -u`), and counts unique IPs (`wc -l`).
- `awk '$5 == 500 {c++} END {print c+0}'` counts lines where column 5 (HTTP status) equals `500` (`c+0` prints `0` if none match).
- `gsub(/ms/, "", $6)` strips `ms` from column 6 (e.g., `12ms` → `12`), sums all latencies, and divides by line count `n` for `AVG_LATENCY_MS`.
- `sort | uniq -c | sort -nr | awk 'NR==1 {print $2}'` counts occurrences of each IP, sorts highest-first (`-nr`), and prints the top IP from row 1.

## Task 2: Config Templating & In-Place Patching with sed

Instead of editing config files by hand, automation scripts use `sed` to:

- **Render templates:** Replace placeholders like `__ENV__` and `__PORT__` and strip comment lines (`/^#/d`).
- **Patch configs safely in place:** Use `sed -i.bak` to update a setting in place while automatically saving a `.bak` backup for rollback.

First, inspect the starter template `app_ops/app.conf.tmpl`:

```bash
[labuser@container ~]$ cat app_ops/app.conf.tmpl
```

Create `app_ops/render_config.sh`. This script accepts `&lt;env&gt;`, `&lt;port&gt;`, and an optional `&lt;log_level&gt;` (defaults to `info`), validates that `&lt;port&gt;` is numeric, renders `app_ops/app.conf` without comments, and patches `LOG_LEVEL` in place with a `.bak` backup:

```bash
[labuser@container ~]$ cat <<'EOF' > app_ops/render_config.sh
#!/bin/bash
set -euo pipefail

ENV_NAME="${1:-}"
PORT="${2:-}"
LOG_LEVEL="${3:-info}"

if [[ -z "$ENV_NAME" || ! "$PORT" =~ ^[0-9]+$ ]]; then
  echo "Usage: $0 <env> <numeric_port> [log_level]" >&2
  exit 2
fi

sed -e '/^#/d' \
    -e "s/__ENV__/${ENV_NAME}/g" \
    -e "s/__PORT__/${PORT}/g" \
    app_ops/app.conf.tmpl > app_ops/app.conf

sed -i.bak "s/^LOG_LEVEL=.*/LOG_LEVEL=${LOG_LEVEL}/" app_ops/app.conf

echo "Rendered app.conf for ${ENV_NAME}:${PORT} (LOG_LEVEL=${LOG_LEVEL})"
EOF
```

Make the script executable and render the `prod` config on port `8085` with `LOG_LEVEL=warn`:

```bash
[labuser@container ~]$ chmod +x app_ops/render_config.sh && ./app_ops/render_config.sh prod 8085 warn
Rendered app.conf for prod:8085 (LOG_LEVEL=warn)
```

Verify that invalid input (non-numeric port) is rejected with exit code `2`:

```bash
[labuser@container ~]$ ./app_ops/render_config.sh prod abc
Usage: ./app_ops/render_config.sh <env> <numeric_port> [log_level]
```

Compare the `.bak` backup (before the in-place patch) with the final `app_ops/app.conf`:

```bash
[labuser@container ~]$ cat app_ops/app.conf.bak
```

```bash
[labuser@container ~]$ cat app_ops/app.conf
```

How this works:

- `[[ -z "$ENV_NAME" || ! "$PORT" =~ ^[0-9]+$ ]]` validates inputs before touching config files, exiting `2` if invalid.
- `-e '/^#/d'` deletes comment lines starting with `#`, while `s/__ENV__/.../g` and `s/__PORT__/.../g` substitute placeholders into `app_ops/app.conf`.
- `sed -i.bak "s/^LOG_LEVEL=.*/LOG_LEVEL=${LOG_LEVEL}/"` saves the pre-patch file to `app_ops/app.conf.bak` and updates `LOG_LEVEL` in place.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[Milestone: E-Commerce Deployment Automation](../shellscript-milestone-ecommerce-deploy/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
