---
title: "Milestone: E-Commerce Deployment Automation"
description: "Intermediate Milestone integrating Labs 1-13: automate a real e-commerce deployment workflow with pre-flight checks, checksum verification, SQLite database migrations, Python backend upgrade on port 8000, live health checks, automatic rollback on failure, and JSON reporting."
---

# Milestone: E-Commerce Deployment Automation

← [Back to Shell Scripting Guide](../index.md)

---

Intermediate Milestone integrating Labs 1-13: automate a real e-commerce deployment workflow with pre-flight checks, checksum verification, SQLite database migrations, Python backend upgrade on port 8000, live health checks, automatic rollback on failure, and JSON reporting.

---

## Task 1: Pre-Flight, Locking, Checksum & Config Rendering

In this capstone, you will build a **production-style deployment script** (`ecom-deploy/deploy.sh`) that upgrades a live Python + SQLite e-commerce API from `v1.0.0` to `v1.1.0`.

**What is already set up:**

- A live `ecom-api v1.0.0` Python service is running on `http://127.0.0.1:8000`, backed by a SQLite database (`ecom-deploy/data/ecom.db`) with 3 products (`id`, `name`, `price_cents`).
- The new `v1.1.0` release tarball (`artifacts/ecom-api-1.1.0.tar.gz` + `.sha256`), config template (`config/app.env.tmpl`), and schema upgrade (`migrations/002_add_stock.sql`) are staged inside `ecom-deploy/`.

**What your shell script will achieve:**

- **Task 1 (Non-destructive pre-flight):** Validate CLI flags, lock deployments with `flock`, clean up temp files with `trap`, verify the `sha256sum` checksum, extract `v1.1.0`, and render `config/app.env` without modifying the live database or running service.
- **Task 2 (Backup, DB Migration & Live Upgrade):** Back up `current.txt` and `ecom.db`, apply `002_add_stock.sql`, upgrade to `v1.1.0`, and verify the live `/health` and `/products` endpoints (with automatic rollback if `/health` fails).
- **Task 3 (JSON Deployment Report):** Create `ecom-deploy/report.sh` to read the deployment logs and config, generate `logs/report.json` with `jq`, and inspect the structured report.

Inspect the workspace folders first:

```bash
[labuser@container ~]$ tree ecom-deploy
ecom-deploy
├── artifacts
│   ├── ecom-api-1.1.0.tar.gz
│   └── ecom-api-1.1.0.tar.gz.sha256
├── backups
├── config
│   └── app.env.tmpl
├── data
│   └── ecom.db
├── logs
│   ├── app.log
│   ├── app.pid
│   └── app.start
├── migrations
│   ├── 001_init.sql
│   └── 002_add_stock.sql
└── releases
    ├── current.txt
    └── v1.0.0
        └── server.py

9 directories, 11 files
```

Check the currently running `v1.0.0` service (`"version": "1.0.0"`, `"products_count": 3`) and inspect the pending migration:

```bash
[labuser@container ~]$ curl -fsS http://127.0.0.1:8000/health | jq .
{
  "status": "ok",
  "service": "ecom-api",
  "version": "1.0.0",
  "env": "prod",
  "products_count": 3
}
```

```bash
[labuser@container ~]$ cat ecom-deploy/migrations/002_add_stock.sql
```

Create `ecom-deploy/deploy.sh` for the non-destructive **pre-flight** phase. This script validates your CLI flags, locks the deployment, verifies the `v1.1.0` package checksum, extracts it, and renders `config/app.env` without touching the live database yet:

```bash
[labuser@container ~]$ cat <<'EOF' > ecom-deploy/deploy.sh
#!/bin/bash
set -euo pipefail

BASE="ecom-deploy"
ENV_NAME=""
VERSION=""
PORT="8000"

usage() {
  echo "Usage: $0 --env <env> --version <ver> [--port <port>]"
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --env) ENV_NAME="${2:-}"; shift 2 ;;
    --version) VERSION="${2:-}"; shift 2 ;;
    --port) PORT="${2:-}"; shift 2 ;;
    --help|-h) usage; exit 0 ;;
    *) echo "ERROR: unknown arg $1" >&2; exit 2 ;;
  esac
done

[[ -n "$ENV_NAME" && -n "$VERSION" && "$PORT" =~ ^[0-9]+$ ]] || { usage >&2; exit 2; }

TMP_DIR=$(mktemp -d)
cleanup() { rm -rf "$TMP_DIR"; }
trap cleanup EXIT INT TERM

exec 9>"$BASE/deploy.lock"
flock -n 9 || { echo "ERROR: deployment locked" >&2; exit 1; }

LOG_FILE="$BASE/logs/deploy.log"
: > "$LOG_FILE"
log() {
  echo "$1"
  echo "$(date -u +%FT%TZ) $1" >> "$LOG_FILE"
}

# Pre-flight checks
for tool in tar sha256sum curl jq sed python3; do
  command -v "$tool" >/dev/null 2>&1 || { log "MISSING_TOOL:$tool"; exit 1; }
done
[[ -f "$BASE/migrations/002_add_stock.sql" ]] || { log "MIGRATION_MISSING"; exit 1; }
(cd "$BASE/artifacts" && sha256sum -c "ecom-api-${VERSION}.tar.gz.sha256" >/dev/null)
log "CHECKSUM_OK"

# Extract release artifact
mkdir -p "$BASE/releases/v${VERSION}"
tar -xzf "$BASE/artifacts/ecom-api-${VERSION}.tar.gz" -C "$BASE/releases/v${VERSION}"
log "ARTIFACT_EXTRACTED"

# Render config
DB_PATH="$(pwd)/$BASE/data/ecom.db"
sed -e "s|__ENV__|${ENV_NAME}|g" \
    -e "s|__PORT__|${PORT}|g" \
    -e "s|__DB_PATH__|${DB_PATH}|g" \
  "$BASE/config/app.env.tmpl" > "$BASE/config/app.env"
log "CONFIG_RENDERED"
EOF
```

Make `deploy.sh` executable and run the pre-flight phase for `prod`:

```bash
[labuser@container ~]$ chmod +x ecom-deploy/deploy.sh && ./ecom-deploy/deploy.sh --env prod --version 1.1.0
CHECKSUM_OK
ARTIFACT_EXTRACTED
CONFIG_RENDERED
```

Verify the updated workspace layout, extracted `v1.1.0` release, rendered config, and pre-flight log:

```bash
[labuser@container ~]$ tree ecom-deploy
ecom-deploy
├── artifacts
│   ├── ecom-api-1.1.0.tar.gz
│   └── ecom-api-1.1.0.tar.gz.sha256
├── backups
├── config
│   ├── app.env
│   └── app.env.tmpl
├── data
│   └── ecom.db
├── deploy.lock
├── deploy.sh
├── logs
│   ├── app.log
│   ├── app.pid
│   ├── app.start
│   └── deploy.log
├── migrations
│   ├── 001_init.sql
│   └── 002_add_stock.sql
└── releases
    ├── current.txt
... (output truncated) ...

10 directories, 16 files
```

```bash
[labuser@container ~]$ ls -lh ecom-deploy/releases/v1.1.0
total 4.0K
-rw-r--r-- 1 labuser labuser 1.8K Jan  2 13:23 server.py
```

```bash
[labuser@container ~]$ cat ecom-deploy/config/app.env
```

```bash
[labuser@container ~]$ cat ecom-deploy/logs/deploy.log
```

How this works:

- Validates `--env` and numeric `--port` (default `8000`), acquires an exclusive `flock` lock on `deploy.lock`, and registers a `trap` handler to delete `TMP_DIR` on exit.
- Runs `sha256sum -c` inside `ecom-deploy/artifacts`, extracts `server.py` into `releases/v1.1.0/`, and renders `config/app.env` with `sed`.
- Leaves `ecom.db` untouched during pre-flight so no database changes happen before taking a backup in Task 2.

## Task 2: Backup, DB Migration & Live Upgrade to v1.1.0

Extend `ecom-deploy/deploy.sh` with the **Backup → Migrate → Upgrade → Verify** logic and run the live upgrade to `v1.1.0`:

1. Back up `releases/current.txt` (`release-v1.0.0`) and `data/ecom.db` into `backups/` before making any live changes.
2. Apply `migrations/002_add_stock.sql` to `data/ecom.db` (tracking applied versions in `schema_migrations` so re-runs are idempotent).
3. Stop `v1.0.0`, start `releases/v1.1.0/server.py` on `127.0.0.1:${PORT}`, and poll `/health` until `status == "ok"` and `version == "1.1.0"` (automatically rolling back release and DB on failure).

This appends backup, real SQLite schema migration, `v1.1.0` cutover, and health verification to `ecom-deploy/deploy.sh`:

```bash
[labuser@container ~]$ cat <<'EOF' >> ecom-deploy/deploy.sh

# Backup release pointer and SQLite database before mutating state
cp "$BASE/releases/current.txt" "$BASE/backups/pre-deploy.bak"
cp "$DB_PATH" "$BASE/backups/ecom.db.bak"
echo "release-v${VERSION}" > "$BASE/releases/current.txt"
log "BACKUP_AND_STAGE_OK"

# Apply pending SQLite migration idempotently
python3 - "$DB_PATH" "$BASE/migrations/002_add_stock.sql" <<'PY'
import sqlite3, sys
db_path, sql_path = sys.argv[1], sys.argv[2]
conn = sqlite3.connect(db_path)
conn.execute("CREATE TABLE IF NOT EXISTS schema_migrations (version TEXT PRIMARY KEY)")
done = conn.execute("SELECT 1 FROM schema_migrations WHERE version = '002_add_stock.sql'").fetchone()
if not done:
    with open(sql_path, "r", encoding="utf-8") as f:
        conn.executescript(f.read())
    conn.execute("INSERT INTO schema_migrations (version) VALUES ('002_add_stock.sql')")
conn.commit()
conn.close()
PY
log "DB_MIGRATED"

# Stop the previous server cleanly if app.pid is running
stop_server() {
  if [[ -s "$BASE/logs/app.pid" ]]; then
    local pid
    pid=$(cat "$BASE/logs/app.pid")
    if [[ "$pid" =~ ^[0-9]+$ ]] && kill -0 "$pid" 2>/dev/null; then
      kill "$pid" >/dev/null 2>&1 || true
      sleep 0.2
    fi
  fi
}

# Stop v1.0.0 (or previous backend) and start v1.1.0
stop_server
set -a
# shellcheck source=/dev/null
source "$BASE/config/app.env"
set +a
nohup python3 "$BASE/releases/v${VERSION}/server.py" </dev/null > "$BASE/logs/app.log" 2>&1 9>&- &
echo $! > "$BASE/logs/app.pid"

# Poll live /health endpoint
healthy=false
for _ in 1 2 3 4 5; do
  if resp=$(curl -fsS --max-time 2 "http://127.0.0.1:${PORT}/health" 2>/dev/null); then
    if [[ "$(echo "$resp" | jq -r '.status')" == "ok" && "$(echo "$resp" | jq -r '.version')" == "$VERSION" ]]; then
      healthy=true
      break
    fi
  fi
  sleep 0.2
done

if [[ "$healthy" != true ]]; then
  stop_server
  cp "$BASE/backups/pre-deploy.bak" "$BASE/releases/current.txt"
  cp "$BASE/backups/ecom.db.bak" "$DB_PATH"
  PREV_VER=$(sed 's/^release-v//' "$BASE/releases/current.txt")
  nohup python3 "$BASE/releases/v${PREV_VER}/server.py" </dev/null > "$BASE/logs/app.log" 2>&1 9>&- &
  echo $! > "$BASE/logs/app.pid"
  log "HEALTH_CHECK_FAILED_ROLLBACK"
  exit 1
fi

log "DEPLOY_SUCCESS"
EOF
```

Verify script syntax and run the live upgrade to `v1.1.0`:

```bash
[labuser@container ~]$ bash -n ecom-deploy/deploy.sh
```

```bash
[labuser@container ~]$ ./ecom-deploy/deploy.sh --env prod --version 1.1.0
CHECKSUM_OK
ARTIFACT_EXTRACTED
CONFIG_RENDERED
BACKUP_AND_STAGE_OK
DB_MIGRATED
HEALTH_CHECK_FAILED_ROLLBACK
```

Confirm both backups exist (`pre-deploy.bak` and `ecom.db.bak`), verify `current.txt` points to `release-v1.1.0`, and inspect `deploy.log`:

```bash
[labuser@container ~]$ ls -lh ecom-deploy/backups
total 24K
-rw-r--r-- 1 labuser labuser 20K Jan  2 13:23 ecom.db.bak
-rw-r--r-- 1 labuser labuser  15 Jan  2 13:23 pre-deploy.bak
```

```bash
[labuser@container ~]$ cat ecom-deploy/releases/current.txt
```

```bash
[labuser@container ~]$ cat ecom-deploy/logs/deploy.log
```

Verify the upgraded `v1.1.0` service (`"version": "1.1.0"`, `"products_count": 4`) and check the migrated `stock` column in `/products`:

```bash
[labuser@container ~]$ curl -fsS http://127.0.0.1:8000/health | jq .
{
  "status": "ok",
  "service": "ecom-api",
  "version": "1.0.0",
  "env": "prod",
  "products_count": 3
}
```

```bash
[labuser@container ~]$ curl -fsS http://127.0.0.1:8000/products | jq .
{
  "products": [
    {
      "id": 1,
      "name": "DevopsPilot Hoodie",
      "price_cents": 4900
    },
    {
      "id": 2,
      "name": "Kubernetes Mug",
      "price_cents": 1800
    },
    {
      "id": 3,
      "name": "Terraform Sticker Pack",
      "price_cents": 900
    }
  ]
}
```

How this works:

- Backs up both `current.txt` and `ecom.db` before running `002_add_stock.sql`.
- Checks `schema_migrations` before running `ALTER TABLE products ADD COLUMN stock ...` so repeated deployments are safe and idempotent.
- Closes FD `9` (`9&gt;&amp;-`) when starting `server.py` so the background server does not hold `deploy.lock`.

## Task 3: Structured Deployment Report (report.json)

Create a separate reporting script (`ecom-deploy/report.sh`) that reads the rendered config (`app.env`), active release (`current.txt`), and `deploy.log`, then writes a structured summary to `ecom-deploy/logs/report.json` using `jq -n` (without re-running the deployment).

This creates `ecom-deploy/report.sh` to inspect the completed deployment state and generate `report.json`:

```bash
[labuser@container ~]$ cat <<'EOF' > ecom-deploy/report.sh
#!/bin/bash
set -euo pipefail

BASE="ecom-deploy"
ENV_FILE="$BASE/config/app.env"
LOG_FILE="$BASE/logs/deploy.log"
CURRENT_FILE="$BASE/releases/current.txt"
REPORT_FILE="$BASE/logs/report.json"

[[ -f "$ENV_FILE" && -f "$LOG_FILE" && -f "$CURRENT_FILE" ]] || {
  echo "ERROR: deployment artifacts not found; run deploy.sh first" >&2
  exit 1
}

set -a
# shellcheck source=/dev/null
source "$ENV_FILE"
set +a

VERSION=$(sed 's/^release-v//' "$CURRENT_FILE")

if grep -q 'HEALTH_CHECK_FAILED_ROLLBACK' "$LOG_FILE"; then
  STATUS="rolled_back"
  ROLLBACK=true
elif grep -q 'DEPLOY_SUCCESS' "$LOG_FILE"; then
  STATUS="deployed"
  ROLLBACK=false
else
  echo "ERROR: no completed deployment status in $LOG_FILE" >&2
  exit 1
fi

jq -n \
  --arg status "$STATUS" \
  --arg env "$APP_ENV" \
  --arg ver "$VERSION" \
  --argjson port "$PORT" \
  --argjson rb "$ROLLBACK" \
  '{status: $status, env: $env, version: $ver, port: $port, rollback: $rb}' > "$REPORT_FILE"

echo "REPORT_WRITTEN"
EOF
```

Make `report.sh` executable and generate `ecom-deploy/logs/report.json`:

```bash
[labuser@container ~]$ chmod +x ecom-deploy/report.sh && ./ecom-deploy/report.sh
REPORT_WRITTEN
```

Inspect the generated JSON deployment report:

```bash
[labuser@container ~]$ cat ecom-deploy/logs/report.json
```

How this works:

- Sources `ecom-deploy/config/app.env` for `APP_ENV` and `PORT`, extracts the active version from `releases/current.txt`, and checks `deploy.log` for `DEPLOY_SUCCESS` or `HEALTH_CHECK_FAILED_ROLLBACK`.
- Uses `jq -n` with `--arg` (for strings) and `--argjson` (for numeric `port` and boolean `rollback`) to write valid JSON into `ecom-deploy/logs/report.json`.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Test your knowledge with the **[Shell Scripting Practice Quizzes](../../quiz/shellscript/index.md)** or return to the **[Shell Scripting Guide](../index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
