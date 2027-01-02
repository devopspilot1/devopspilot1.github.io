---
title: "Shebang, Permissions & Running Scripts"
description: "Learn how to write, save, and run Bash scripts using shebangs, executable permissions, relative and absolute paths, extensionless scripts, and default shell behavior."
---

# Shebang, Permissions & Running Scripts

← [Back to Shell Scripting Guide](../index.md)

---

Learn how to write, save, and run Bash scripts using shebangs, executable permissions, relative and absolute paths, extensionless scripts, and default shell behavior.

---

## Task 1: Create Your First Bash Script

A Bash script is a plain text file containing shell commands, starting with a `shebang` line (`#!/bin/bash`) that tells Linux which interpreter to use.

Create `host_info.sh` with `#!/bin/bash` on line 1, followed by `hostname` and `date +%Y-%m-%d`. This script prints the container's current hostname and today's date:

```bash
[labuser@container ~]$ cat <<'EOF' > host_info.sh
#!/bin/bash
hostname
date +%Y-%m-%d
EOF
```

Run the script explicitly with `bash` (no execute permission needed yet):

```bash
[labuser@container ~]$ bash host_info.sh
35f2204fa5ae
2027-01-02
```

Verify that the output prints the system hostname and today's date (`YYYY-MM-DD`).

How this works:

- `#!/bin/bash` is the shebang telling Linux to execute this file with `/bin/bash`.
- `hostname` prints the container's current hostname.
- `date +%Y-%m-%d` formats the current date as `YYYY-MM-DD`.

## Task 2: Make the Script Directly Executable

To run a script directly as `./host_info.sh`, the file needs execute (`+x`) permission via `chmod`.

Try running `./host_info.sh` directly first — notice it fails with `Permission denied`:

```bash
[labuser@container ~]$ ./host_info.sh
bash: line 1: ./host_info.sh: Permission denied
```

Check the current permissions on `host_info.sh` (the `x` bit is missing):

```bash
[labuser@container ~]$ ls -l host_info.sh
-rw-r--r-- 1 labuser labuser 36 Jan  2 13:22 host_info.sh
```

Add execute permission to `host_info.sh`:

```bash
[labuser@container ~]$ chmod +x host_info.sh
```

Verify that the execute (`x`) permission bit is set:

```bash
[labuser@container ~]$ ls -l host_info.sh
-rwxr-xr-x 1 labuser labuser 36 Jan  2 13:22 host_info.sh
```

Run the script directly without prefixing `bash`:

```bash
[labuser@container ~]$ ./host_info.sh
35f2204fa5ae
2027-01-02
```

## Task 3: Run a Script Using Its Absolute Path

So far you ran `./host_info.sh` using a relative path from inside `/workspace`. You can also run any executable script from **any directory** by specifying its full (absolute) path.

Check your current working directory:

```bash
[labuser@container ~]$ pwd
/workspace
```

Run `host_info.sh` using its full absolute path:

```bash
[labuser@container ~]$ /workspace/host_info.sh
35f2204fa5ae
2027-01-02
```

Now switch to `/tmp`:

```bash
[labuser@container ~]$ cd /tmp
```

Run the script again using its absolute path:

```bash
[labuser@container ~]$ /workspace/host_info.sh
35f2204fa5ae
2027-01-02
```

Return back to `/workspace`:

```bash
[labuser@container ~]$ cd /workspace
```

## Task 4: File Extensions Don't Matter

On Linux, the **file extension does not matter** — a script can have any extension (`.sh`, `.txt`), or no extension at all. Linux relies on the execute permission and the shebang line, not the filename.

Copy `host_info.sh` to a file named `host_info` (no `.sh` extension) so we keep the original file for earlier checks:

```bash
[labuser@container ~]$ cp host_info.sh host_info
```

Check its permissions (the execute bit is preserved):

```bash
[labuser@container ~]$ ls -l host_info
-rwxr-xr-x 1 labuser labuser 36 Jan  2 13:22 host_info
```

Run the extensionless script directly:

```bash
[labuser@container ~]$ ./host_info
35f2204fa5ae
2027-01-02
```

## Task 5: Choosing an Interpreter and Default Shell

In Task 1 we used `bash` as the interpreter (`#!/bin/bash`), but a script's shebang can also point to other interpreters such as `sh` (`#!/bin/sh`), `zsh` (`#!/bin/zsh`), or `python3` (`#!/usr/bin/env python3`) if installed.

If no shebang (`#!`) line is declared in a script, your current shell or system falls back to a default shell interpreter.

You can check your user's default login shell using the `$SHELL` environment variable:

```bash
[labuser@container ~]$ echo $SHELL
/bin/bash
```

Create a simple script named `no_shebang.sh` without any `#!` line. This script prints a short message using your default shell interpreter instead of an explicit shebang:

```bash
[labuser@container ~]$ cat <<'EOF' > no_shebang.sh
echo "Running with default shell"
EOF
```

Make `no_shebang.sh` executable:

```bash
[labuser@container ~]$ chmod +x no_shebang.sh
```

Run it directly:

```bash
[labuser@container ~]$ ./no_shebang.sh
Running with default shell
```

Notice it still runs cleanly, though adding an explicit shebang is always best practice for predictable behavior across environments.

How this works:

- Without a `#!` shebang on line 1, the kernel/shell falls back to the user's default shell (`$SHELL`, usually `/bin/sh` or `/bin/bash`).
- `echo "Running with default shell"` prints the message using that default interpreter.

---

{% include-markdown ".partials/shellscript-labs-callout.md" %}

---

### 📝 Next Step

Continue to **[Variables, Exit Codes & Error Handling](../shellscript-variables-exit-codes-error-handling/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
