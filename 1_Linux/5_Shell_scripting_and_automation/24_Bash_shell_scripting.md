# Module 24: Bash Shell Scripting

> A practical guide to writing reliable, readable and maintainable Bash scripts for Linux, system administration and DevOps.

![Bash](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white) ![Level](https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-blue) ![Module](https://img.shields.io/badge/Module-24-informational)

## Overview

A shell is a command interpreter that provides an interface to an operating system. Bash (Bourne Again SHell) is both an interactive shell and a scripting language. Shell scripting combines commands, variables and control structures into reusable programs that automate repetitive work.

**Applications:** file processing, build automation, CI/CD, configuration checks, reporting and routine system administration.

## Learning objectives

By the end of this module, you should be able to write and execute Bash scripts, process input and arguments, use control flow and functions, handle failures and signals, and validate scripts using ShellCheck.

**Prerequisites:** basic Linux commands, file permissions, a terminal, and Bash 4 or later for all examples. Most examples also work with Bash 3.2. Examples assume a Linux-like environment; GNU-specific commands are identified where relevant.

## Table of contents

| Foundations | Control flow | Reliability |
|---|---|---|
| [01. Shell types](#01-shell-types) | [09. Conditional statements](#09-conditional-statements) | [16. Quoting and escaping](#16-quoting-and-escaping) |
| [02. Bash scripting fundamentals](#02-bash-scripting-fundamentals) | [10. if, elif, else](#10-if-elif-else) | [17. Error handling](#17-error-handling) |
| [03. Shebang](#03-shebang) | [11. Case statements](#11-case-statements) | [18. Script debugging](#18-script-debugging) |
| [04. Variables and constants](#04-variables-and-constants) | [12. Loops](#12-loops) | [19. Signals and traps](#19-signals-and-traps) |
| [05. Environment variables](#05-environment-variables) | [13. Arrays](#13-arrays) | [20. ShellCheck](#20-shellcheck) |
| [06. User input](#06-user-input) | [14. Functions](#14-functions) | [Mini-project](#mini-project-file-report-generator) |
| [07. Command-line arguments](#07-command-line-arguments) | [15. Exit codes](#15-exit-codes) | [Revision and interview questions](#revision-and-interview-questions) |
| [08. Arithmetic operations](#08-arithmetic-operations) | [Command substitution](#command-substitution) | [Presentation roadmap](#presentation-roadmap) |

---

## 01. Shell types

| Shell | Description |
|---|---|
| `sh` | Traditional Bourne shell interface; commonly a POSIX-compatible implementation |
| `bash` | Bourne Again Shell; widely used for Linux automation |
| `dash` | Lightweight POSIX shell, often used for system scripts |
| `zsh` | Feature-rich interactive shell |
| `ksh` | Korn shell; combines scripting and interactive features |
| `fish` | User-friendly interactive shell with non-POSIX syntax |
| `csh` / `tcsh` | Shells with C-like syntax |

```bash
printf '%s\n' "$SHELL"  # Configured login shell, not necessarily current shell
bash --version          # Installed Bash version
cat /etc/shells         # Listed login shells, where available
```

Bash-specific syntax such as arrays and `[[ ... ]]` should not be assumed to work in `sh`.

## 02. Bash scripting fundamentals

A script is a text file containing commands executed by an interpreter.

Create `hello.sh`:

```bash
#!/usr/bin/env bash
# Display a greeting
printf 'Hello, Bash!\n'
```

Run it:

```bash
bash hello.sh
# Or make it executable and run directly:
chmod u+x hello.sh
./hello.sh
```

**Output:** `Hello, Bash!`

| Syntax | Purpose |
|---|---|
| `# comment` | Comment |
| `command1; command2` | Execute sequentially |
| `command1 && command2` | Run second command on success |
| `command1 \|\| command2` | Run second command on failure |
| `command1 \| command2` | Pipe standard output to another command |
| `>` / `>>` | Overwrite / append output to a file |
| `2>` | Redirect standard error |

Standard streams: stdin (`0`), stdout (`1`), stderr (`2`).

## 03. Shebang

The shebang identifies the interpreter when an executable script is launched directly. It must be the first line.

```bash
#!/bin/bash
```

Alternatively, `#!/usr/bin/env bash` finds Bash through `PATH`. An absolute path is more predictable in controlled environments; `env` is useful across installations with different Bash locations. Running `bash script.sh` explicitly selects Bash regardless of the shebang.

## 04. Variables and constants

```bash
name="Linux"
version=24
readonly COURSE="DevOps"
printf '%s - Module %s - %s\n' "$name" "$version" "$COURSE"
```

**Output:** `Linux - Module 24 - DevOps`

Assignments have no spaces around `=`. Use descriptive names, quote expansions, and use `readonly` for values that must not change. Bash variables generally hold strings unless used in arithmetic or declared with special attributes.

```bash
unset optional_value
printf '%s\n' "${optional_value:-default}"
```

## 05. Environment variables

Environment variables are values passed to child processes. Ordinary shell variables are not inherited unless exported.

```bash
export APP_ENV=development
bash -c 'printf "%s\n" "$APP_ENV"'
printf 'Home: %s\n' "$HOME"
```

| Variable | Meaning |
|---|---|
| `HOME` | Home directory |
| `PATH` | Directories searched for executable commands |
| `USER` | Typically the login username |
| `PWD` | Current working directory |
| `SHELL` | Configured login shell |

Use `APP_ENV=test bash script.sh` to supply a variable to a single command. Avoid storing secrets directly in scripts or printing sensitive environment values.

## 06. User input

```bash
#!/usr/bin/env bash
if read -r -p 'Enter your name: ' name; then
    printf 'Welcome, %s!\n' "$name"
else
    printf 'No input received.\n' >&2
    exit 1
fi
```

Example: entering `Alex` prints `Welcome, Alex!`. The `-r` option preserves literal backslashes; `-p` displays a prompt on an interactive terminal. Validate input before using it in calculations or file operations.

## 07. Command-line arguments

```bash
#!/usr/bin/env bash
if (( $# != 2 )); then
    printf 'Usage: %s NAME COURSE\n' "$0" >&2
    exit 2
fi
printf 'Name: %s\nCourse: %s\n' "$1" "$2"
```

Run: `bash args.sh Alex DevOps`

| Parameter | Meaning |
|---|---|
| `$0` | Script invocation name |
| `$1`, `$2` | Positional arguments |
| `$#` | Number of arguments |
| `"$@"` | All arguments, preserving individual boundaries |
| `"$*"` | Arguments joined into one string |
| `$$` | Shell process ID |
| `$?` | Previous command's exit status |

Use `${10}` for argument ten and `shift` to consume positional arguments. Prefer `"$@"` when forwarding arguments.

## 08. Arithmetic operations

```bash
a=10
b=3
printf 'Sum: %d\n' "$((a + b))"
printf 'Difference: %d\n' "$((a - b))"
printf 'Product: %d\n' "$((a * b))"
printf 'Quotient: %d\n' "$((a / b))"
printf 'Remainder: %d\n' "$((a % b))"
```

**Output:**

```text
Sum: 13
Difference: 7
Product: 30
Quotient: 3
Remainder: 1
```

Bash arithmetic uses integers. Use `awk` or another suitable tool for decimals. Validate external numeric input and check for division by zero. Leading zeroes can indicate octal numbers.

## 09. Conditional statements

Conditions evaluate command exit statuses: zero means success (true); nonzero means failure (false).

| Test | Meaning |
|---|---|
| `[[ -f $file ]]` | Regular file exists |
| `[[ -d $dir ]]` | Directory exists |
| `[[ -r $file ]]` | File is readable |
| `[[ -z $value ]]` | String is empty |
| `[[ -n $value ]]` | String is nonempty |
| `[[ $a == "$b" ]]` | Literal string equality |
| `[[ $a != "$b" ]]` | String inequality |
| `(( a > b ))` | Numeric comparison |
| `[[ $a -eq $b ]]` | Numeric equality |

`[ ... ]` is a portable test command; `[[ ... ]]` is Bash syntax that avoids word splitting and pathname expansion on ordinary variable operands. Use `&&`, `||` and `!` for logical AND, OR and NOT. Quote the right-hand operand of `==` for literal matching.

## 10. if, elif, else

```bash
score=75
if (( score >= 90 )); then
    printf 'Grade A\n'
elif (( score >= 60 )); then
    printf 'Grade B\n'
else
    printf 'Needs improvement\n'
fi
```

**Output:** `Grade B`

Conditions are evaluated from top to bottom. Only the first matching branch executes. An `else` branch is optional.

## 11. Case statements

Use `case` when matching a value against several patterns.

```bash
action=${1:-help}
case "$action" in
    start) printf 'Starting task\n' ;;
    stop)  printf 'Stopping task\n' ;;
    help|-h|--help) printf 'Options: start, stop, help\n' ;;
    *) printf 'Unknown option\n' >&2; exit 2 ;;
esac
```

These branches demonstrate dispatch; they do not start or stop a real service. `*` is the fallback pattern and `;;` ends a branch.

## 12. Loops

### For loop

```bash
for item in Linux Git Bash; do
    printf '%s\n' "$item"
done
```

Output: `Linux`, `Git`, `Bash` on separate lines.

### While loop

```bash
count=1
while (( count <= 3 )); do
    printf '%d\n' "$count"
    count=$((count + 1))
done
```

### Until loop

```bash
count=1
until (( count > 3 )); do
    printf '%d\n' "$count"
    count=$((count + 1))
done
```

Both counting loops print `1`, `2`, `3`. `while` continues while a condition succeeds; `until` continues while it fails. `break` exits a loop; `continue` skips to its next iteration.

Read a text file line by line:

```bash
while IFS= read -r line || [[ -n $line ]]; do
    printf '%s\n' "$line"
done < input.txt
```

Create `input.txt` before running this example.

## 13. Arrays

```bash
tools=(Git Docker Bash)
tools+=(Linux)
printf 'First: %s\n' "${tools[0]}"
printf 'Count: %s\n' "${#tools[@]}"
for tool in "${tools[@]}"; do
    printf '%s\n' "$tool"
done
```

Indexed arrays start at zero. Quoted `"${tools[@]}"` preserves each element, including elements containing spaces.

Associative arrays (Bash 4+):

```bash
declare -A ports=([http]=80 [https]=443)
printf '%s\n' "${ports[https]}"
```

Output: `443`. Associative arrays use string keys and do not guarantee insertion order.

## 14. Functions

```bash
greet() {
    local name=${1:-Guest}
    printf 'Hello, %s!\n' "$name"
}
greet Alex
```

Output: `Hello, Alex!`. Functions receive their own positional arguments. Use `local` to avoid accidentally modifying global variables. `return` supplies an exit status; print data to stdout when a caller needs to capture it.

## 15. Exit codes

```bash
if grep -q 'Bash' README.md; then
    printf 'Match found\n'
else
    status=$?
    printf 'grep status: %d\n' "$status" >&2
fi
```

| Status | Typical meaning |
|---|---|
| `0` | Success |
| `1` | General failure or false condition; command-specific |
| `2` | Often invalid usage; command-specific |
| `126` | Command found but not executable |
| `127` | Command not found |
| `128 + N` | Bash convention for termination by signal N |

Capture `$?` immediately. `exit` ends the script; `return` ends a function or sourced script. Consult each command's documentation for its exact status meanings.

## Command substitution

Command substitution captures standard output as a string.

```bash
current_dir=$(pwd)
today=$(date +%F)
printf 'Directory: %s\nDate: %s\n' "$current_dir" "$today"
```

Prefer `$(command)` over legacy backticks because it is easier to read and nest. Trailing newlines are removed. Standard error is not captured by default.

## 16. Quoting and escaping

```bash
name=Bash
printf '%s\n' '$name'    # Literal $name
printf '%s\n' "$name"    # Bash
printf '%s\n' "\$name"   # Literal $name
file='my report.txt'
printf '%s\n' "$file"    # One argument
```

| Form | Behavior |
|---|---|
| Single quotes | Preserve literal characters |
| Double quotes | Allow parameter and command substitution while preventing ordinary word splitting and globbing |
| Backslash | Escapes the next character in applicable contexts |
| Unquoted expansion | May undergo word splitting and pathname expansion |

Use `printf '%s\n' "$value"` rather than treating user-provided data as a format string. Avoid `eval` with external input.

## 17. Error handling

```bash
#!/usr/bin/env bash
set -euo pipefail
file=${1:-input.txt}
if [[ ! -r $file ]]; then
    printf 'Error: cannot read %s\n' "$file" >&2
    exit 1
fi
wc -l < "$file"
```

| Option | Purpose |
|---|---|
| `set -e` | Exit on certain unhandled command failures |
| `set -u` | Treat many unset variable expansions as errors |
| `set -o pipefail` | Pipeline fails if any component fails; status is the rightmost nonzero status |

These options are useful but not a substitute for explicit checks. `errexit` has exceptions, including commands tested by `if` and certain AND/OR lists. A standalone `((count++))` can return status 1 when the old value is zero. Use explicit error handling for expected failures.

## 18. Script debugging

```bash
bash -n script.sh   # Syntax check without execution
bash -x script.sh   # Execute and trace expanded commands
bash -v script.sh   # Print input lines as they are read
```

Trace a selected section with `set -x` and disable it with `set +x`. Tracing executes commands and may expose secrets. Use harmless test inputs and avoid tracing credentials.

A useful diagnostic format:

```bash
printf 'DEBUG: line=%s\n' "$LINENO" >&2
```

## 19. Signals and traps

Signals notify a process of events such as interruption or termination. `trap` registers commands to run when selected signals or shell events occur.

| Signal/event | Meaning |
|---|---|
| `INT` | Interactive interrupt, commonly Ctrl+C |
| `TERM` | Termination request |
| `HUP` | Hangup notification |
| `EXIT` | Bash event when the shell exits |
| `KILL` / `STOP` | Cannot be caught or ignored |

```bash
#!/usr/bin/env bash
set -euo pipefail
tmp_file=$(mktemp)
cleanup() {
    rm -f -- "$tmp_file"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
printf 'Temporary data\n' > "$tmp_file"
cat -- "$tmp_file"
```

The cleanup removes only the temporary file created by this script. Traps cannot guarantee cleanup after forced termination or system failure.

## 20. ShellCheck

[ShellCheck](https://www.shellcheck.net/) is a static analysis tool that identifies common shell scripting mistakes without executing the script.

On Debian/Ubuntu, installation can be performed with `sudo apt install shellcheck` if you have administrator permission. On macOS with Homebrew, use `brew install shellcheck`.

```bash
shellcheck script.sh
```

Example issue (SC2086):

```bash
# Avoid:
cat $file
# Prefer:
cat -- "$file"
```

Quoting prevents unintended splitting and globbing. ShellCheck also detects unused variables, portability issues and suspicious syntax. It does not prove that a script is logically correct; combine it with testing.

---

## Mini-project: File report generator

**Objective:** create a read-only report of regular, non-hidden files in a supplied directory, including their byte sizes and total count. This combines arguments, validation, functions, arrays, loops, substitution and error handling.

Save as `file_report.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
    printf 'Usage: %s DIRECTORY\n' "$0"
}

main() {
    if (( $# != 1 )); then
        usage >&2
        return 2
    fi

    local dir=$1 file bytes count=0 total=0
    if [[ ! -d $dir || ! -r $dir || ! -x $dir ]]; then
        printf 'Error: inaccessible directory: %s\n' "$dir" >&2
        return 1
    fi

    shopt -s nullglob
    local -a files=("$dir"/*)
    printf 'File report: %s\n' "$dir"
    for file in "${files[@]}"; do
        [[ -f $file && ! -L $file ]] || continue
        if ! bytes=$(wc -c < "$file"); then
            printf 'Error reading: %s\n' "$file" >&2
            return 1
        fi
        printf '%q: %s bytes\n' "${file##*/}" "$bytes"
        count=$((count + 1))
        total=$((total + bytes))
    done
    printf 'Files: %d\nTotal: %d bytes\n' "$count" "$total"
}

main "$@"
```

### Demonstration

```bash
sample=$(mktemp -d)
printf 'hello\n' > "$sample/a.txt"
printf 'bash\n' > "$sample/b.txt"
bash -n file_report.sh
shellcheck file_report.sh  # If installed
bash file_report.sh "$sample"
```

Expected output (temporary directory path varies):

```text
File report: /tmp/tmp.example
a.txt: 6 bytes
b.txt: 5 bytes
Files: 2
Total: 11 bytes
```

The report is non-recursive, excludes hidden files and symbolic links, and counts bytes rather than disk allocation. The demonstration creates a temporary directory containing two sample files.

### Suggested tests

| Scenario | Expected result |
|---|---|
| Two sample files | 2 files, 11 bytes |
| Empty directory | 0 files, 0 bytes |
| Missing argument | Usage message, status 2 |
| Nonexistent directory | Error message, status 1 |
| Filename containing spaces | One correctly processed file |
| Subdirectory or symbolic link | Skipped |

## Real-world applications

| Area | Example |
|---|---|
| DevOps | Validate configuration before deployment |
| CI/CD | Run linting and test commands, propagate failure statuses |
| System administration | Generate filesystem and service status reports |
| Development | Automate repeatable build and test workflows |
| Monitoring | Collect diagnostic information for review |

## Best practices

- Use a suitable shebang and descriptive names.
- Quote variable expansions and preserve argument boundaries.
- Validate inputs and check command failures.
- Send diagnostics to stderr and meaningful data to stdout.
- Use functions for reusable logic and `local` variables where appropriate.
- Avoid unnecessary elevated privileges and hardcoded credentials.
- Test empty inputs, spaces in filenames and failure paths.
- Run `bash -n` and ShellCheck before sharing scripts.
- Document requirements, arguments and expected exit statuses.

## Revision and interview questions

| Question | Short answer |
|---|---|
| What is Bash? | A shell and scripting language. |
| What is a shebang? | An interpreter directive for direct script execution. |
| What does `export` do? | Makes a variable available to child processes. |
| What is the difference between `$@` and `$*`? | Quoted `$@` preserves arguments; quoted `$*` joins them. |
| What is the difference between `while` and `until`? | They loop on success and failure respectively. |
| What is command substitution? | Capturing stdout using `$(...)`. |
| What does exit status zero mean? | Success. |
| What does `pipefail` do? | Reports the rightmost failing pipeline command's status. |
| How do functions return data? | Typically via stdout; `return` supplies a status. |
| Why use double quotes? | To prevent unintended splitting and globbing. |
| What does `trap` do? | Registers handlers for signals or shell events. |
| What is ShellCheck? | A static shell script analyzer. |

## Presentation roadmap

Suggested duration: 35–45 minutes, adjustable to the audience.

| Segment | Topics | Time |
|---|---|---:|
| Introduction | Shell types, fundamentals, shebang | 5 min |
| Data and input | Variables, environment, arguments, arithmetic | 8 min |
| Control flow | Conditions, case, loops, arrays, functions | 10 min |
| Reliability | Exit codes, substitution, quoting, errors, debugging, traps, ShellCheck | 10 min |
| Live demonstration | File report generator and tests | 7 min |
| Recap | Interview questions and discussion | 5 min |

## Practice exercises

1. Write a script that greets a user using a command-line argument.
2. Check whether a supplied path is a regular file or directory.
3. Print a multiplication table using a loop.
4. Store five tool names in an array and print them using a function.
5. Extend the mini-project to report the largest regular file.
6. Test your scripts with invalid arguments and run ShellCheck.

## Further reading

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/html_node/)
- [ShellCheck documentation and source](https://github.com/koalaman/shellcheck)
- [POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html)

## Conclusion

Bash scripting turns manual command sequences into repeatable automation. Reliable scripts combine clear control flow, careful quoting, validated inputs, explicit error handling and systematic testing. Mastering these foundations prepares you for more advanced Linux and DevOps workflows.
