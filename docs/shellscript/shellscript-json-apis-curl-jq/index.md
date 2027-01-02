---
title: "Working with APIs using curl & jq"
description: "Generate valid JSON tool-version inventories with jq and query a local mock HTTP API endpoint safely using curl timeouts and HTTP status handling."
---

# Working with APIs using curl & jq

← [Back to Shell Scripting Guide](../index.md)

---

Generate valid JSON tool-version inventories with jq and query a local mock HTTP API endpoint safely using curl timeouts and HTTP status handling.

---

## Task 1: Build a Tool Version JSON Report with jq

Never hand-build JSON with string concatenation; use `jq -n` so escaping and syntax are guaranteed valid.

Create `tool_versions.sh` that captures `bash`, `jq`, and `curl` versions and writes valid JSON to `tools.json`:

```bash
[labuser@container ~]$ cat <<'EOF' > tool_versions.sh
#!/bin/bash
set -euo pipefail

bash_v=$(bash --version | head -n 1)
jq_v=$(jq --version)
curl_v=$(curl --version | head -n 1 | awk '{print $2}')

jq -n \
  --arg bash "$bash_v" \
  --arg jq "$jq_v" \
  --arg curl "$curl_v" \
  '{bash: $bash, jq: $jq, curl: $curl}' > tools.json
EOF
```

Run the script:

```bash
[labuser@container ~]$ chmod +x tool_versions.sh && ./tool_versions.sh
```

Verify that `tools.json` contains valid formatted JSON:

```bash
[labuser@container ~]$ jq . tools.json
{
  "bash": "GNU bash, version 5.2.21(1)-release (aarch64-unknown-linux-gnu)",
  "jq": "jq-1.7",
  "curl": "8.5.0"
}
```

How this works:

- `$(...)` captures each tool's version string into `bash_v`, `jq_v`, and `curl_v`.
- `jq -n --arg ...` builds a JSON object from scratch without input and safely escapes every string value before writing to `tools.json`.

## Task 2: Query a Service Health API with curl + jq

Always pass `-fsS` (fail on HTTP 4xx/5xx errors, silent progress, show errors) and `--max-time` to `curl` so production API calls never hang or silently treat an error page as valid JSON.

A local service-health API is already running at `http://127.0.0.1:8000/api/v1/services`. Inspect its JSON response first:

```bash
[labuser@container ~]$ curl -fsS http://127.0.0.1:8000/api/v1/services | jq .
{
  "environment": "production",
  "region": "ap-southeast-1",
  "services": [
    {
      "name": "auth-api",
      "status": "healthy",
      "version": "2.4.1"
    },
    {
      "name": "checkout-api",
      "status": "healthy",
      "version": "1.9.0"
    },
    {
      "name": "billing-worker",
      "status": "degraded",
      "version": "1.3.2"
    }
  ]
}
```

Create `check_services.sh` to perform a real health and path sanity check against the API:

- Accepts `BASE_URL` (`$1`, default `http://127.0.0.1:8000`) and `ENDPOINT` (`$2`, default `/api/v1/services`).
- Fetches the endpoint with `curl -fsS --max-time 3` and validates that `.services` is a JSON array.
- Prints every service's status (`&lt;name&gt;: &lt;status&gt; (v&lt;version&gt;)`), then exits `0` if all are `healthy` or prints an alert and exits `1` if any service is degraded.

```bash
[labuser@container ~]$ cat <<'EOF' > check_services.sh
#!/bin/bash
set -euo pipefail

BASE_URL="${1:-http://127.0.0.1:8000}"
ENDPOINT="${2:-/api/v1/services}"
URL="${BASE_URL%/}/${ENDPOINT#/}"

resp=$(curl -fsS --max-time 3 "$URL")
echo "$resp" | jq -e '.services | type == "array"' >/dev/null

echo "$resp" | jq -r '.services[] | "\(.name): \(.status) (v\(.version))"'

unhealthy=$(echo "$resp" | jq '[.services[] | select(.status != "healthy")] | length')
if (( unhealthy > 0 )); then
  echo "ALERT: ${unhealthy} service(s) not healthy" >&2
  exit 1
fi
echo "ALL_SERVICES_HEALTHY"
EOF
```

Make the script executable and run the health check (lists all 3 services and alerts because `billing-worker` is degraded):

```bash
[labuser@container ~]$ chmod +x check_services.sh && ./check_services.sh
auth-api: healthy (v2.4.1)
checkout-api: healthy (v1.9.0)
billing-worker: degraded (v1.3.2)
ALERT: 1 service(s) not healthy
```

Test the path sanity check with a missing endpoint (prints a `404` error and exits non-zero):

```bash
[labuser@container ~]$ ./check_services.sh http://127.0.0.1:8000 /api/v1/missing
curl: (22) The requested URL returned error: 404
```

How this works:

- `URL="${BASE_URL%/}/${ENDPOINT#/}"` strips extra slashes so both `http://127.0.0.1:8000` and `http://127.0.0.1:8000/` build a valid URL.
- `curl -fsS --max-time 3` fails on HTTP 4xx/5xx errors (`-f`), hides progress (`-s`) while showing errors (`-S`), and aborts after 3 seconds.
- `jq -e '.services | type == "array"'` checks that `.services` is a JSON array (`type` returns `"array"`, `"object"`, `"string"`, `"number"`, `"boolean"`, or `"null"`), and `-e` exits non-zero if `false`/`null` so `set -euo pipefail` stops immediately on unexpected payloads.
- Counting non-healthy services (`select(.status != "healthy")`) lets CI/CD pipelines fail fast (`exit 1`) when any service is degraded.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[Traps, Lockfiles & Temp File Cleanup](../shellscript-traps-lockfiles-temp-cleanup/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
