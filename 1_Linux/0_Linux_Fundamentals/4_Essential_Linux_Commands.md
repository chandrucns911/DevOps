# Module 04 — Essential Linux Commands

> Linux Fundamentals | Beginner level | Theory, demonstrations and hands-on practice

**Prerequisites:** Modules 1–3, a working Ubuntu, Rocky Linux or WSL environment, and a Bash terminal.

**Suggested duration:** 120 minutes (including practice).

## Table of contents

1. [Learning objectives](#learning-objectives)
2. [Command fundamentals](#command-fundamentals)
3. [Navigation](#1-navigation)
4. [File creation](#2-file-creation)
5. [File management](#3-file-management)
6. [File viewing](#4-file-viewing)
7. [System information](#5-system-information)
8. [Command documentation](#6-command-documentation)
9. [History and aliases](#7-history-and-aliases)
10. [Tab completion](#8-tab-completion)
11. [Wildcards and globbing](#9-wildcards-and-globbing)
12. [Hands-on lab](#hands-on-lab)
13. [Troubleshooting](#troubleshooting)
14. [Interview questions](#interview-questions)
15. [Knowledge assessment](#knowledge-assessment)
16. [Presentation plan](#presentation-plan)
17. [Summary and references](#summary-and-references)

## Learning objectives

By the end of this module, learners should be able to navigate directories, create and organize files, inspect text and system information, discover command options independently, reuse commands efficiently, and select files with shell patterns safely.

## Command fundamentals

A typical command has a name, optional options, and optional operands:

```text
ls       -lh       /home
command  options   operand
```

Options change behavior; operands identify the objects to operate on. Linux paths and commands are generally case-sensitive. Short options can often be combined (`ls -lh`); long options often start with `--`. Not every command follows the same conventions.

```mermaid
flowchart LR
    A[User types command] --> B[Bash parses input]
    B --> C[Expands variables and globs]
    C --> D[Runs builtin or external program]
    D --> E[Output and exit status]
```

### Prepare a safe practice workspace

Run these commands in Bash. `mktemp` creates a new, unique directory so the examples do not overwrite existing work.

```bash
LAB=$(mktemp -d "$HOME/linux-module4.XXXXXX")
cd "$LAB"
mkdir docs archive
printf 'Linux fundamentals\nCommand practice\n' > docs/notes.txt
printf 'Lab report\n' > docs/report.txt
pwd
```

All modifying examples below assume this workspace and the same shell session. Do not use `sudo`. Before deleting or overwriting anything, check `pwd` and `ls`. Example outputs are illustrative; paths, dates, sizes and system details vary.

## 1. Navigation

| Command | Purpose | Example |
|---|---|---|
| `pwd` | Print working directory | `pwd` |
| `ls` | List directory contents | `ls -lah` |
| `cd` | Change working directory | `cd docs` |

### `pwd` — print working directory

```bash
pwd
pwd -P
```

`pwd -P` resolves symbolic links to show the physical path. The normal logical path may retain symbolic-link components.

### `ls` — list files and directories

| Option | Meaning |
|---|---|
| `-l` | Long listing: type, permissions, owner, size and modification time |
| `-a` | Include hidden entries, including `.` and `..` |
| `-A` | Include hidden entries except `.` and `..` |
| `-h` | Human-readable sizes with `-l` |
| `-t` | Sort by modification time, newest first |
| `-R` | Recursively list subdirectories |
| `-d` | List directory entries themselves, not their contents |

```bash
ls
ls -lah docs
ls -ld docs
```

A long listing might look like:

```text
-rw-r--r-- 1 learner learner 36 Dec  2 10:00 notes.txt
```

The first character identifies the file type; the following nine characters represent permissions. The remaining fields show link count, owner, group, size, timestamp and name.

### `cd` — change directory

```bash
cd "$LAB"
cd docs
pwd
cd ..
cd -
cd "$LAB"
```

| Expression | Meaning |
|---|---|
| `cd /` | Go to filesystem root |
| `cd ~` or `cd` | Go to home directory |
| `cd ..` | Go to parent directory |
| `cd .` | Stay in current directory |
| `cd -` | Return to previous working directory |

Quote paths containing spaces, for example `cd "Project Files"`. `cd` is a shell builtin because it must change the current shell's working directory.

## 2. File creation

### `touch` — create an empty file or update timestamps

```bash
cd "$LAB"
touch docs/todo.txt
touch docs/day1.txt docs/day2.txt
ls -l docs
```

If a file already exists, `touch` normally updates its access and modification timestamps without erasing its contents. `touch -c filename` avoids creating a missing file.

### `mkdir` — create directories

```bash
mkdir projects
mkdir -p projects/linux/week1
mkdir "Project Files"
ls -d projects/linux/week1 "Project Files"
```

`-p` creates missing parent directories and accepts existing directories. Without it, missing parents or an existing destination may cause an error.

## 3. File management

| Command | Function | Important options |
|---|---|---|
| `cp` | Copy files or directories | `-i`, `-r`, `-a` |
| `mv` | Move or rename | `-i` |
| `rm` | Remove files | `-i`, `-r` |
| `rmdir` | Remove empty directories | `-p` |

### `cp` — copy

```bash
cd "$LAB"
cp -i docs/notes.txt archive/notes-copy.txt
cp -r docs archive/docs-backup
ls archive
```

`-i` prompts before overwriting; `-r` copies directories recursively; GNU `cp -a` copies recursively while attempting to preserve metadata and links. Copying creates a separate destination; it does not remove the source.

### `mv` — move or rename

```bash
mv -i docs/todo.txt docs/tasks.txt
mv -i docs/report.txt archive/
ls docs archive
```

The first example renames a file; the second moves it. Existing destinations can be overwritten, so use `-i` when learning. Moving across filesystems may involve copying and removing the original rather than a simple rename.

### `rm` — remove files

> [!CAUTION]
> `rm` normally bypasses the desktop Trash. Recovery is not guaranteed. Never experiment on system directories or personal files. Avoid force and recursive deletion unless you fully understand the target.

```bash
touch "$LAB/disposable.txt"
ls -l "$LAB/disposable.txt"
rm -i -- "$LAB/disposable.txt"
```

Confirm only the disposable practice file. `-i` prompts before removal; `-r` descends into directories; `-f` suppresses prompts and ignores missing operands. `--` ends option parsing in GNU utilities, useful for filenames beginning with a hyphen.

### `rmdir` — remove empty directories

```bash
mkdir "$LAB/empty-demo"
rmdir "$LAB/empty-demo"
```

A nonempty directory is rejected. `rmdir -p` can remove empty parent directories as well, so use it carefully.

```mermaid
flowchart TD
    A[Manage a file or directory] --> B{Goal}
    B -->|Duplicate| C[cp]
    B -->|Rename or relocate| D[mv]
    B -->|Remove a file| E[rm -i]
    B -->|Remove an empty directory| F[rmdir]
```

## 4. File viewing

| Command | Best use | Navigation |
|---|---|---|
| `cat` | Small text files or concatenation | Prints to terminal |
| `less` | Large text files | Forward, backward, search |
| `more` | Basic paged viewing | Mainly forward; behavior varies |

```bash
cd "$LAB"
cat docs/notes.txt
cat -n docs/notes.txt
cat docs/notes.txt archive/report.txt
less docs/notes.txt
more docs/notes.txt
```

Run pager commands individually and press `q` to exit if the pager remains open. `cat -n` numbers output lines; it does not edit the file. `cat` is not appropriate for arbitrary binary files.

### Useful `less` keys

| Key | Action |
|---|---|
| Space / Page Down | Next page |
| `b` / Page Up | Previous page |
| `/Linux` | Search forward for Linux |
| `n` / `N` | Next / previous match relative to search direction |
| `g` / `G` | Beginning / end |
| `q` | Quit |

For `more`, Space generally advances a page, Enter advances a line, and `q` quits. Some implementations exit automatically at the end of a short file.

## 5. System information

### `uname` — kernel and machine information

```bash
uname
uname -r
uname -m
uname -a
```

`-r` shows kernel release, `-m` machine hardware architecture, and `-a` a combined report. To identify the distribution rather than just the kernel, use `cat /etc/os-release`.

### `hostname` — system hostname

```bash
hostname
```

The hostname identifies the machine locally or on a network. It is not necessarily a public DNS name. This example reads it without changing configuration.

### `uptime` — running time and load

```bash
uptime
```

Illustrative output:

```text
10:30:00 up 2 hours, 1 user, load average: 0.15, 0.20, 0.18
```

The three load averages cover 1, 5 and 15 minutes. On Linux, they reflect runnable tasks and tasks in uninterruptible sleep, not CPU percentages. Interpret them in relation to CPU capacity and workload. WSL reports information about its Linux environment, which may differ from the Windows host.

## 6. Command documentation

| Tool | Use | Example |
|---|---|---|
| `man` | Manual pages | `man ls` |
| `info` | GNU hypertext manuals | `info coreutils` |
| `help` | Bash builtin documentation | `help cd` |
| `--help` | Brief usage for many external commands | `ls --help` |

Manual pages commonly contain NAME, SYNOPSIS, DESCRIPTION, OPTIONS and SEE ALSO sections. Square brackets in a synopsis usually indicate optional elements; do not type the brackets literally.

```bash
man 1 ls
man -k directory
help history
type cd
type ls
```

Section 1 covers user commands; section 5 covers file formats and section 8 administration commands. `man -k` searches the manual index, if available. In `info`, use `n` and `p` for next and previous nodes, `u` for up, and `q` to quit. Minimal installations may lack `man`, `info`, `less` or their documentation; use available `--help` output or official manuals instead.

## 7. History and aliases

### Command history

```bash
history 10
```

Use Up/Down arrows to browse commands, and `Ctrl+R` to search backward interactively. Review recalled commands before pressing Enter. `Ctrl+C` cancels an unfinished input line. Bash commonly stores history in `~/.bash_history`, depending on settings. Avoid entering passwords or tokens directly in commands because they may be recorded.

### Aliases

```bash
alias ll='ls -lh'
alias la='ls -lah'
ll
la
alias
unalias ll
```

Aliases are shortcuts expanded by interactive Bash. They are normally session-local. To make one persistent, inspect `~/.bashrc`, then add the desired alias line using a text editor and open a new terminal. Do not overwrite the entire configuration file. Some distributions already define `ll`; choose a different name if needed. Aliases are not a substitute for understanding the original command and are generally not expanded in noninteractive Bash by default.

## 8. Tab completion

Tab completion reduces typing errors and helps discover commands and paths.

1. Run `cd "$LAB"`.
2. Type `cat docs/no` without pressing Enter.
3. Press Tab to complete `docs/notes.txt` if it is the unique match.
4. Press Enter to view the file.
5. Type `ls docs/` and press Tab twice to see possible matches (behavior depends on shell configuration).

Bash can complete command names and paths; programmable completion can also suggest options and arguments. Completion does not execute the command until you submit it.

## 9. Wildcards and globbing

Globbing is shell expansion of filename patterns before the command runs. It is not the same as regular expressions.

| Pattern | Meaning | Example |
|---|---|---|
| `*` | Zero or more characters | `*.txt` |
| `?` | Exactly one character | `day?.txt` |
| `[abc]` | One character from a set | `day[12].txt` |
| `[0-9]` | One character in a range | `day[0-9].txt` |
| `[!abc]` | One character outside the set | `day[!3].txt` |

```bash
cd "$LAB/docs"
ls -- *.txt
ls -- day?.txt
ls -- day[12].txt
printf '%s\n' *.txt
```

The last command previews expanded names without modifying files. Quote a pattern to prevent expansion: `printf '%s\n' '*.txt'` prints the literal pattern. In default Bash, `*` does not match leading dots, and an unmatched glob remains literal. Settings such as `dotglob`, `nullglob` and `failglob` can change behavior. Ordinary `*` does not cross directory separators; recursive `**` requires appropriate shell configuration (`globstar` in Bash).

```mermaid
flowchart LR
    A[ls *.txt] --> B[Bash matches filenames]
    B --> C[ls receives matching names]
    C --> D[Listing displayed]
```

Never combine a broad wildcard with a deletion command without inspecting the exact matches first.

## Hands-on lab

### Challenge: organize a project workspace

Use a new subdirectory within the practice workspace. Complete the tasks before consulting the solution.

- [ ] Create `challenge/incoming` and `challenge/backup`.
- [ ] Create three text files named `task1.txt`, `task2.txt`, `task3.txt`.
- [ ] Add a line of text to the first file.
- [ ] List only the three task files using a wildcard.
- [ ] Copy the first file to backup and rename the second file.
- [ ] View the copied file and inspect system information.
- [ ] Remove only the third disposable file with confirmation.
- [ ] Consult the manual for `cp` and demonstrate tab completion.

<details>
<summary>Reference solution and verification</summary>

```bash
cd "$LAB"
mkdir -p challenge/incoming challenge/backup
cd challenge/incoming
touch task1.txt task2.txt task3.txt
printf 'First task\n' > task1.txt
ls -- task?.txt
cp -i task1.txt ../backup/
mv -i task2.txt task2-done.txt
cat ../backup/task1.txt
uname -r
hostname
uptime
rm -i -- task3.txt
ls -R ..
```

After confirming removal, the expected tree is:

```text
challenge/
├── backup/
│   └── task1.txt
└── incoming/
    ├── task1.txt
    └── task2-done.txt
```

</details>

**Extension:** Create a hidden file with `touch .practice`, compare `ls` with `ls -a`, and explain the difference. Keep the workspace for review; no recursive cleanup is required.

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---|---|---|
| No such file or directory | Incorrect path or spelling | Check `pwd`, `ls` and capitalization |
| Permission denied | Insufficient access | Work in your own lab directory; do not blindly use sudo |
| Is a directory | File-only operation on directory | Check type using `ls -ld` and choose appropriate command |
| Directory not empty | `rmdir` on populated directory | Inspect contents; keep files unless removal is intended |
| Command not found | Typo, missing program or PATH issue | Check spelling and `type command`; consult lab administrator |
| Pager appears stuck | `less` or `more` is active | Press `q` |
| Glob produces no matches | Pattern does not match existing names | Inspect directory and pattern |
| Alias disappears | New shell session | Define it again or configure Bash startup file |

## Interview questions

<details><summary>1. What is the difference between pwd and cd?</summary>pwd displays the current working directory; cd changes it.</details>

<details><summary>2. What is the difference between ls -a and ls -A?</summary>-a includes all hidden entries including dot and dot-dot; -A excludes those two entries.</details>

<details><summary>3. Does touch erase an existing file?</summary>No. It normally updates timestamps without changing content.</details>

<details><summary>4. Why use mkdir -p?</summary>It creates missing parents and accepts existing directories.</details>

<details><summary>5. How do cp and mv differ?</summary>cp duplicates data; mv relocates or renames the source.</details>

<details><summary>6. Why prefer rmdir for empty directories?</summary>It refuses to remove nonempty directories, reducing accidental deletion.</details>

<details><summary>7. Why use less instead of cat for large files?</summary>less allows paging and searching without dumping the entire file into the terminal.</details>

<details><summary>8. Does uname identify the distribution?</summary>Not reliably. It reports kernel and machine information; /etc/os-release identifies the distribution.</details>

<details><summary>9. When should you use help rather than man?</summary>In Bash, help is particularly useful for builtins such as cd and history.</details>

<details><summary>10. What is the difference between * and ? in globbing?</summary>* matches zero or more characters; ? matches exactly one character.</details>

<details><summary>11. Who expands a glob?</summary>The shell normally expands it before executing the command.</details>

<details><summary>12. Are aliases permanent?</summary>Not by default. They must be defined in an appropriate startup configuration to persist.</details>

## Knowledge assessment

Choose one answer per question.

| # | Question | A | B | C |
|---|---|---|---|---|
| 1 | Display current directory | cd | pwd | ls |
| 2 | Include hidden entries | ls -a | ls -t | ls -d |
| 3 | Create missing parents | touch | mkdir -p | rmdir |
| 4 | Copy a directory recursively | cp -r | mv -i | cat -n |
| 5 | Prompt before removing a file | rm -i | rm -f | rmdir -p |
| 6 | Search within a large text file interactively | touch | less | hostname |
| 7 | Show kernel release | uname -r | uptime | hostname |
| 8 | Bash builtin documentation | info only | help | mkdir |
| 9 | Search command history interactively | Ctrl+R | Ctrl+C | Tab |
| 10 | Match exactly one filename character | * | ? | / |

<details><summary>Answer key</summary>

1. B; 2. A; 3. B; 4. A; 5. A; 6. B; 7. A; 8. B; 9. A; 10. B.

Suggested mastery target: 8/10 plus successful completion of the practical lab.

</details>

## Presentation plan

| Time | Topic | Teaching method |
|---|---|---|
| 10 min | Command fundamentals and workspace | Diagram and live setup |
| 15 min | Navigation | Demonstrate paths and listings |
| 10 min | File creation | Create nested directories and files |
| 20 min | File management | Copy, move and safe removal |
| 10 min | File viewing | Demonstrate pager controls |
| 10 min | System information and documentation | Read outputs and manuals |
| 10 min | History, aliases and completion | Interactive terminal demonstration |
| 10 min | Wildcards | Predict and preview matches |
| 20 min | Practical challenge | Independent or paired work |
| 5 min | Assessment and recap | Questions and discussion |
| **120 min** | **Total** | |

Instructor tip: ask learners to predict each command's result before executing it. Keep the terminal font large and show the working directory whenever demonstrating file management.

## Summary and references

### Quick reference

| Task | Command |
|---|---|
| Where am I? | `pwd` |
| What is here? | `ls -lah` |
| Change location | `cd path` |
| Create file or directory | `touch file`, `mkdir directory` |
| Copy or move | `cp -i source destination`, `mv -i source destination` |
| Remove disposable file | `rm -i file` |
| Remove empty directory | `rmdir directory` |
| Read text | `cat file`, `less file`, `more file` |
| Inspect system | `uname -a`, `hostname`, `uptime` |
| Find documentation | `man command`, `info command`, `help builtin` |
| Recall or shorten commands | `history`, `alias` |
| Complete a path | Tab |
| Select matching names | `*.txt`, `file?.txt` |

### Official reading

- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/html_node/)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/html_node/)
- [Linux manual pages](https://man7.org/linux/man-pages/)
- [Ubuntu command-line tutorial](https://ubuntu.com/tutorials/command-line-for-beginners)

---

**Module takeaway:** Effective Linux users understand what a command will do, verify its target, consult documentation when uncertain, and practice in an isolated workspace.

**Compatibility note:** Examples target Bash and GNU utilities on Ubuntu, Rocky Linux and typical WSL distributions. Optional tools, output and completion behavior may vary. Mermaid diagrams require a compatible Markdown renderer. Reference URLs have not been live-verified.
