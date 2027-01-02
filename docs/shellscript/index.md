---
title: "Shell Scripting Tutorial for DevOps"
description: "Master Bash scripting for DevOps with 14 hands-on guided tutorials covering shebangs, variables, conditionals, loops, functions, jq APIs, traps, sed/awk, and production deployment."
---

# Shell Scripting Tutorial for DevOps (Beginner to Advanced)

Shell scripting is the glue that holds DevOps together. From automating deployments to parsing logs and checking service health, **every DevOps engineer needs to master Bash scripting**.

This guide mirrors the **14-lab Shell Scripting Guided Curriculum**, taking you step-by-step from your first shebang script to a production-grade e-commerce deployment pipeline.

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

## 🧭 Shell Scripting Guided Curriculum

| # | Guided Tutorial | Level | Est. Time |
|:---:|---|:---:|:---:|
| 1 | **[Shebang, Permissions & Running Scripts](./shellscript-basics-shebang-execution/index.md)** | Beginner | 15 min |
| 2 | **[Variables, Exit Codes & Error Handling](./shellscript-variables-exit-codes-error-handling/index.md)** | Beginner | 25 min |
| 3 | **[If/Else, Case & File Checks](./shellscript-conditionals-file-checks/index.md)** | Beginner | 20 min |
| 4 | **[For Loops, Arrays & Arithmetic](./shellscript-for-loops-arrays/index.md)** | Beginner | 20 min |
| 5 | **[Nested Loops & Cleanup Automation](./shellscript-nested-loops-cleanup-automation/index.md)** | Beginner | 20 min |
| 6 | **[While Loops & Log Parsing](./shellscript-while-loops-log-parsing/index.md)** | Beginner | 20 min |
| 7 | **[Functions, Arguments & Return Values](./shellscript-functions-modular-scripts/index.md)** | Beginner | 20 min |
| 8 | **[Milestone: Linux Operations Toolkit](./shellscript-milestone-linux-ops-toolkit/index.md)** | Beginner | 30 min |
| 9 | **[User Provisioning Automation](./shellscript-user-lifecycle-automation/index.md)** | Beginner | 20 min |
| 10 | **[Command-Line Arguments, getopts & Input](./shellscript-cli-args-getopts-help/index.md)** | Beginner | 20 min |
| 11 | **[Working with APIs using curl & jq](./shellscript-json-apis-curl-jq/index.md)** | Intermediate | 20 min |
| 12 | **[Traps, Lockfiles & Temp File Cleanup](./shellscript-traps-lockfiles-temp-cleanup/index.md)** | Intermediate | 20 min |
| 13 | **[Text Processing with sed, awk & Cron](./shellscript-text-pipelines-sed-awk-cron/index.md)** | Intermediate | 20 min |
| 14 | **[Milestone: E-Commerce Deployment Automation](./shellscript-milestone-ecommerce-deploy/index.md)** | Intermediate | 35 min |

---

## 📖 Step-by-Step Learning Path

### 👉 [1. Shebang, Permissions & Running Scripts](./shellscript-basics-shebang-execution/index.md)
Learn how to write, save, and run Bash scripts using shebangs, executable permissions, relative and absolute paths, extensionless scripts, and default shell behavior.

---

### 👉 [2. Variables, Exit Codes & Error Handling](./shellscript-variables-exit-codes-error-handling/index.md)
Master Bash variables, parameter expansion defaults, exit codes ($?), and strict error handling with set -euo pipefail including its caveats.

---

### 👉 [3. If/Else, Case & File Checks](./shellscript-conditionals-file-checks/index.md)
Use Bash if/elif/else, [[ ]] test operators, string/numeric comparisons, file checks (-f, -d, -s), and case statements for service control.

---

### 👉 [4. For Loops, Arrays & Arithmetic](./shellscript-for-loops-arrays/index.md)
Iterate over lists, Bash arrays, and directories using for loops while tracking counters and totals with $(( )) arithmetic expansion.

---

### 👉 [5. Nested Loops & Cleanup Automation](./shellscript-nested-loops-cleanup-automation/index.md)
Use nested for loops, file-size thresholds, and --dry-run safety flags to clean up temporary and oversized files across multiple directories.

---

### 👉 [6. While Loops & Log Parsing](./shellscript-while-loops-log-parsing/index.md)
Read files safely line by line with IFS= read -r, route log severities to separate files, avoid subshell variable loss, and break bounded loops.

---

### 👉 [7. Functions, Arguments & Return Values](./shellscript-functions-modular-scripts/index.md)
Structure reusable Bash functions with local variables, positional arguments, stdout vs return codes, nameref array returns, and ShellCheck best practices.

---

### 👉 [8. Milestone: Linux Operations Toolkit](./shellscript-milestone-linux-ops-toolkit/index.md)
Beginner Milestone integrating Labs 1-7: build a modular Linux Operations Toolkit with CLI flags, disk usage reporting, log severity summaries, --dry-run cleanup, and an operational report.

---

### 👉 [9. User Provisioning Automation](./shellscript-user-lifecycle-automation/index.md)
Automate idempotent Linux user creation and deletion with input validation and audit logging using useradd, userdel, and id.

---

### 👉 [10. Command-Line Arguments, getopts & Input](./shellscript-cli-args-getopts-help/index.md)
Build CLI automation wrappers using positional parameters ($0, $1, $@, $#), getopts flags, interactive read -r validation, and here-documents.

---

### 👉 [11. Working with APIs using curl & jq](./shellscript-json-apis-curl-jq/index.md)
Generate valid JSON tool-version inventories with jq and query a local mock HTTP API endpoint safely using curl timeouts and HTTP status handling.

---

### 👉 [12. Traps, Lockfiles & Temp File Cleanup](./shellscript-traps-lockfiles-temp-cleanup/index.md)
Use mktemp, trap EXIT/INT/TERM cleanup handlers, and flock non-blocking file locks to prevent temp-file leaks and overlapping cron runs.

---

### 👉 [13. Text Processing with sed, awk & Cron](./shellscript-text-pipelines-sed-awk-cron/index.md)
Combine grep, cut, sort, uniq, sed, and awk for log and config pipelines, and validate cron schedules with an isolated environment harness.

---

### 👉 [14. Milestone: E-Commerce Deployment Automation](./shellscript-milestone-ecommerce-deploy/index.md)
Intermediate Milestone integrating Labs 1-13: automate a real e-commerce deployment workflow with pre-flight checks, checksum verification, SQLite database migrations, Python backend upgrade on port 8000, live health checks, automatic rollback on failure, and JSON reporting.

---

## 📚 Related DevOps Guides

- [Linux Commands](../linux-commands/index.md)
- [Git for DevOps](../git/index.md)
- [Docker for DevOps](../docker/index.md)
- [Shell Scripting Quizzes](../quiz/shellscript/index.md)

---

{% include-markdown ".partials/subscribe-guides.md" %}
