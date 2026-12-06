# Module 06 — Text Processing and Searching

> Linux Fundamentals | Command-line data processing | Beginner to intermediate

**Prerequisites:** Modules 3–5, basic Bash navigation and text editing.  
**Environment:** Ubuntu, Rocky Linux or WSL with GNU command-line utilities.  
**Suggested duration:** 150 minutes, including practical work.

## Table of contents

- [Learning objectives](#learning-objectives)
- [Lab setup](#lab-setup)
- [1. Head and tail](#1-head-and-tail)
- [2. Grep and regular expressions](#2-grep-and-regular-expressions)
- [3. Find and locate](#3-find-and-locate)
- [4. Sort and uniq](#4-sort-and-uniq)
- [5. Cut and paste](#5-cut-and-paste)
- [6. Wc and tr](#6-wc-and-tr)
- [7. Sed stream editor](#7-sed-stream-editor)
- [8. Awk programming](#8-awk-programming)
- [9. Diff and comm](#9-diff-and-comm)
- [10. Pipes and redirection](#10-pipes-and-redirection)
- [11. Standard streams](#11-standard-streams)
- [12. Tee and xargs](#12-tee-and-xargs)
- [Practical project](#practical-project)
- [Quick reference](#quick-reference)
- [Troubleshooting](#troubleshooting)
- [Interview questions](#interview-questions)
- [Knowledge assessment](#knowledge-assessment)
- [Presentation plan](#presentation-plan)
- [Summary and references](#summary-and-references)

## Learning objectives

By the end of this module, learners will be able to:

- Inspect large text files without opening an editor.
- Search file contents using regular expressions and locate files by metadata.
- Extract columns, normalize text, sort records and count occurrences.
- Transform text using `sed` and write small data-processing programs with `awk`.
- Compare files and combine commands through pipes and redirection.
- Distinguish standard input, output and error, and build reproducible reports.

## Lab setup

Run the following in Bash. A fresh temporary directory keeps practice files separate from personal and system files. No administrator privileges are required. Keep the same terminal open throughout the lab.

```bash
lab=$(mktemp -d)
cd "$lab" || exit
pwd
cat > employees.csv <<'DATA'
id,name,department,salary
101,Asha,IT,50000
102,Ravi,HR,40000
103,Meera,IT,60000
104,Arjun,Sales,45000
105,Neha,HR,42000
106,Kiran,IT,55000
DATA
cat > app.log <<'DATA'
2026-01-10 09:00 INFO service started
2026-01-10 09:01 WARN slow response
2026-01-10 09:02 ERROR database unavailable
2026-01-10 09:03 INFO retry started
2026-01-10 09:04 ERROR connection timeout
2026-01-10 09:05 INFO service recovered
DATA
printf '%s\n' IT HR IT Sales HR IT > departments.txt
printf '%s\n' Asha Meera Ravi > old.txt
printf '%s\n' Asha Kiran Meera > new.txt
mkdir reports
```

The CSV is deliberately simple: no quoted commas or multiline fields. The log and employee data are fictional. Examples assume GNU tools and Bash; `locate` may need separate installation by your lab administrator. Use `command -v locate` to check availability.

```mermaid
flowchart LR
    A[Text files] --> B[Search and filter]
    B --> C[Extract and transform]
    C --> D[Sort and aggregate]
    D --> E[Report]
```

## 1. Head and tail

`head` displays the beginning of a file; `tail` displays its end. Both default to ten lines.

| Command | Purpose |
|---|---|
| `head -n 3 app.log` | First three lines |
| `tail -n 2 app.log` | Last two lines |
| `tail -n +2 employees.csv` | All lines starting at line two; skips header |
| `head -c 20 app.log` | First 20 bytes |
| `tail -f app.log` | Follow newly appended data |
| `tail -F app.log` | Follow by name and retry after replacement (GNU) |

```bash
student@linux:~$ head -n 2 app.log
student@linux:~$ tail -n 2 app.log
```

Expected last two lines:

```text
2026-01-10 09:04 ERROR connection timeout
2026-01-10 09:05 INFO service recovered
```

**Demonstration:** Run `tail -f app.log` in a second terminal after navigating to the lab directory. Append a line to a separate copy of the log if experimenting with changes, or simply observe the existing output. Press `Ctrl+C` to stop following. The remaining examples assume the original dataset is unchanged.

## 2. Grep and regular expressions

`grep` selects lines that match a pattern. Syntax: `grep [options] pattern [file...]`.

| Option | Meaning | Example |
|---|---|---|
| `-i` | Ignore case | `grep -i error app.log` |
| `-n` | Show line numbers | `grep -n ERROR app.log` |
| `-v` | Select nonmatching lines | `grep -v INFO app.log` |
| `-c` | Count matching lines | `grep -c ERROR app.log` |
| `-w` | Match whole words | `grep -w IT employees.csv` |
| `-E` | Extended regular expressions | `grep -E 'ERROR|WARN' app.log` |
| `-F` | Literal fixed strings | `grep -F 'database unavailable' app.log` |
| `-r` | Recursively search files | `grep -r -n ERROR .` |
| `-A 1` / `-B 1` | Context after / before | `grep -A 1 ERROR app.log` |
| `-o` | Print matched portions | `grep -o 'ERROR' app.log` |

```bash
student@linux:~$ grep -n ERROR app.log
3:2026-01-10 09:02 ERROR database unavailable
5:2026-01-10 09:04 ERROR connection timeout
```

### Regular expression fundamentals

The following patterns use extended regular expressions (`grep -E`).

| Pattern | Meaning |
|---|---|
| `^INFO` | INFO at start of line |
| `recovered$` | recovered at end of line |
| `.` | Any single character (except newline) |
| `[0-9]` | A digit in the C locale |
| `[^,]` | Any character except comma |
| `[[:digit:]]+` | One or more digits |
| `a*` | Zero or more a characters |
| `a?` | Zero or one a |
| `(ERROR|WARN)` | Either word |
| `[0-9]{4}` | Four digits |
| `\.` | Literal dot |

```bash
grep -E 'ERROR|WARN' app.log
grep -E '^10[1-3],' employees.csv
grep -E 'recovered$' app.log
```

The first command returns three lines; the second returns employee IDs 101–103; the third returns the recovery message.

**Regex vs glob:** A shell glob such as `*.log` selects filenames. A regex such as `.*ERROR.*` matches text. Quote regex patterns so the shell does not expand them. Basic regex is the default in `grep`; `-E` enables unescaped `+`, `?`, grouping and alternation.

**Exit status:** `grep` returns 0 for a match, 1 for no match, and 2 for an error in GNU grep. No match is not necessarily a failure.

## 3. Find and locate

`find` walks a directory tree and evaluates conditions against files. `locate` searches an indexed filename database, which can be stale.

| Task | Command |
|---|---|
| Find log files | `find . -type f -name '*.log'` |
| Case-insensitive name | `find . -iname '*.CSV'` |
| Find directories | `find . -type d` |
| Limit traversal depth | `find . -maxdepth 1 -type f` |
| Files modified within 24 hours | `find . -type f -mtime -1` |
| Files larger than 1 KiB | `find . -type f -size +1k` |
| Search contents of matching files | `find . -name '*.log' -type f -exec grep -nH ERROR {} +` |

```bash
find . -type f -name '*.log'
```

Expected: `./app.log`.

If `locate` is available, try `locate -i bashrc | head -n 5`. Results depend on the installed database and permissions. A newly created lab file may not appear until the database is refreshed. On many distributions, the `plocate` package provides `locate`; database maintenance is normally handled by the system administrator.

| Feature | find | locate |
|---|---|---|
| Data source | Live filesystem | Filename index |
| Search criteria | Name, type, size, time, etc. | Primarily path/name |
| Freshness | Current traversal | Last index update |
| Best use | Precise scoped searches | Fast filename discovery |

## 4. Sort and uniq

`sort` orders lines; `uniq` detects adjacent repeated lines. Sort first when duplicates may be separated.

```bash
LC_ALL=C sort departments.txt | uniq -c
```

```text
      2 HR
      3 IT
      1 Sales
```

| Command | Purpose |
|---|---|
| `sort -r departments.txt` | Reverse order |
| `sort -u departments.txt` | Sort and remove duplicates |
| `sort departments.txt \| uniq -d` | Show repeated values |
| `sort departments.txt \| uniq -u` | Show values occurring once |
| `tail -n +2 employees.csv \| sort -t, -k4,4n` | Sort by numeric salary |
| `tail -n +2 employees.csv \| sort -t, -k4,4nr` | Highest salary first |

`-t,` sets the field separator; `-k4,4n` selects only field four as a numeric key. `LC_ALL=C` gives predictable bytewise collation when comparing or sorting text.

## 5. Cut and paste

`cut` extracts selected fields or positions. `paste` combines corresponding lines horizontally.

```bash
cut -d, -f2,3 employees.csv
```

```text
name,department
Asha,IT
Ravi,HR
Meera,IT
Arjun,Sales
Neha,HR
Kiran,IT
```

| Command | Purpose |
|---|---|
| `cut -d, -f2 employees.csv` | Extract names |
| `cut -d, -f2-4 employees.csv` | Extract fields two through four |
| `cut -c1-10 app.log` | Extract date positions in this ASCII dataset |
| `paste old.txt new.txt` | Combine lines with tabs |
| `paste -d, old.txt new.txt` | Combine with commas |
| `paste -s -d, old.txt` | Join lines into one comma-separated line |

`paste` aligns by line number, not by matching keys. `cut` is not a full CSV parser and does not handle quoted commas correctly.

## 6. Wc and tr

`wc` counts text; `tr` translates, deletes or squeezes characters from standard input.

| Command | Purpose |
|---|---|
| `wc -l app.log` | Count newline characters (six here) |
| `wc -w app.log` | Count words |
| `wc -c app.log` | Count bytes |
| `wc -m app.log` | Count characters |
| `tr '[:lower:]' '[:upper:]' < departments.txt` | Convert case |
| `printf 'a1b2\n' \| tr -d '[:digit:]'` | Delete digits; outputs `ab` |
| `printf 'a   b\n' \| tr -s ' '` | Squeeze repeated spaces |

```bash
grep ERROR app.log | wc -l
```

Expected: `2`. Note that `wc -l` counts newline characters, so an unterminated final line is not counted.

## 7. Sed stream editor

`sed` applies editing instructions to a stream, normally writing results to standard output without changing the source file.

Syntax: `sed [options] 'script' file`.

| Command | Purpose |
|---|---|
| `sed 's/ERROR/FAIL/' app.log` | Replace first match per line |
| `sed 's/ERROR/FAIL/g' app.log` | Replace all matches per line |
| `sed -n '2,4p' app.log` | Print lines two through four |
| `sed '1d' employees.csv` | Omit header from output |
| `sed '/INFO/d' app.log` | Omit INFO lines |
| `sed -E 's/[0-9]{4}/YYYY/' app.log` | Replace first four-digit sequence |

```bash
sed 's/ERROR/FAIL/g' app.log > reports/normalized.log
```

The source remains unchanged. The output file contains `FAIL` instead of `ERROR` on two lines.

### Addresses and substitution

`sed -n '/ERROR/p' app.log` prints only matching lines. In `s/old/new/g`, `s` means substitute, the delimiters separate the pattern and replacement, and `g` applies the substitution to all matches on each line. `&` in a replacement refers to the matched text.

For in-place editing, GNU `sed -i.bak` creates a backup. Practice only on a copy:

```bash
cp app.log reports/editable.log
sed -i.bak 's/WARN/WARNING/g' reports/editable.log
```

The backup is `reports/editable.log.bak`. In-place syntax differs on BSD/macOS; this course uses GNU sed.

## 8. Awk programming

`awk` is a record-oriented programming language. By default, records are lines and fields are whitespace-separated. Use `-F,` for this simple comma-delimited dataset.

```text
awk 'pattern { action }' file
```

| Symbol | Meaning |
|---|---|
| `$0` | Entire current record |
| `$1`, `$2` | First and second fields |
| `NR` | Total record number |
| `NF` | Number of fields in current record |
| `FS` | Input field separator |
| `OFS` | Output field separator |
| `BEGIN` | Action before reading input |
| `END` | Action after reading input |

```bash
awk -F, 'NR > 1 && $3 == "IT" {print $2, $4}' employees.csv
```

```text
Asha 50000
Meera 60000
Kiran 55000
```

### Filtering, formatting and arithmetic

```bash
awk -F, 'NR > 1 && $4 >= 50000 {print $2}' employees.csv
awk -F, 'BEGIN {OFS=","} NR > 1 {print $2,$3}' employees.csv
awk -F, 'NR > 1 {sum += $4; n++} END {if(n) printf "Average: %.2f\n", sum/n}' employees.csv
```

Expected average: `48666.67`.

### Associative arrays and aggregation

```bash
awk -F, 'NR > 1 {count[$3]++} END {for (d in count) print d, count[d]}' employees.csv | LC_ALL=C sort
```

```text
HR 2
IT 3
Sales 1
```

Array iteration order is unspecified, so the final sort makes output predictable. Use single quotes around awk programs to prevent Bash from expanding `$1` and other field references.

**Sed vs awk:** Choose sed for line-based substitutions and simple edits; choose awk for field-aware filtering, calculations and aggregation. Neither example is a general CSV parser.

## 9. Diff and comm

`diff` identifies changes between files. `comm` compares two files sorted using the same collation rules.

```bash
diff -u old.txt new.txt
```

The unified diff includes a removed `Ravi` line and an added `Kiran` line; header timestamps vary. `diff` returns 0 for identical files, 1 for differences and 2 for trouble in GNU diff.

```bash
LC_ALL=C sort old.txt > reports/old.sorted
LC_ALL=C sort new.txt > reports/new.sorted
LC_ALL=C comm -12 reports/old.sorted reports/new.sorted
```

```text
Asha
Meera
```

| Command | Result |
|---|---|
| `comm -23 reports/old.sorted reports/new.sorted` | Only old: Ravi |
| `comm -13 reports/old.sorted reports/new.sorted` | Only new: Kiran |
| `comm -12 reports/old.sorted reports/new.sorted` | Common: Asha, Meera |
| `diff -q old.txt new.txt` | Report whether files differ |

For consistent collation, prefix each `comm` invocation with `LC_ALL=C` as in the example.

## 10. Pipes and redirection

A pipe connects the standard output of one command to the standard input of another. Redirection connects a stream to a file or another descriptor.

```mermaid
flowchart LR
    A[app.log] --> B[grep ERROR]
    B -->|stdout through pipe| C[wc -l]
    C --> D[2]
```

```bash
grep ERROR app.log | wc -l
cut -d, -f3 employees.csv | tail -n +2 | sort | uniq -c
```

| Operator | Purpose | Example |
|---|---|---|
| `\|` | Pipe stdout to next command | `grep ERROR app.log \| wc -l` |
| `>` | Create or truncate output file | `grep ERROR app.log > reports/errors.txt` |
| `>>` | Append output | `printf 'End\n' >> reports/errors.txt` |
| `<` | Read stdin from file | `wc -l < app.log` |
| `2>` | Redirect stderr | `ls missing-file 2> reports/stderr.txt` |
| `2>&1` | Duplicate stderr to current stdout | `ls app.log missing-file > reports/combined.txt 2>&1` |
| `\|&` | Pipe stdout and stderr (Bash) | `ls app.log missing-file \|& cat` |

> **Important:** `>` truncates an existing destination before the command runs. Never redirect a command's output to the same input file. Use a separate report file.

Bash normally reports the last command's exit status for a pipeline. `set -o pipefail` makes a pipeline return the status of the rightmost failing command, if any. `grep` returning 1 for no matches can therefore affect pipeline status. Try `false | true` and inspect `echo $?` before and after enabling `pipefail` in a separate practice shell.

## 11. Standard streams

| Descriptor | Stream | Default interactive destination/source |
|---|---|---|
| 0 | stdin | Terminal input |
| 1 | stdout | Terminal output |
| 2 | stderr | Terminal output |

```mermaid
flowchart LR
    I[stdin / fd 0] --> P[Process]
    P --> O[stdout / fd 1]
    P --> E[stderr / fd 2]
```

```bash
ls app.log missing-file > reports/stdout.txt 2> reports/stderr.txt
cat reports/stdout.txt
cat reports/stderr.txt
```

The first report contains `app.log`; the second contains a diagnostic for the missing file. The `ls` command intentionally returns a nonzero status.

Redirections are processed left to right. `> file 2>&1` sends both streams to the file; `2>&1 > file` sends stderr to the original stdout destination and stdout to the file. A normal pipe carries stdout only.

## 12. Tee and xargs

`tee` copies stdin to stdout and to one or more files. `xargs` builds command arguments from input; it is useful when a command expects filenames as arguments rather than file contents on stdin.

```bash
grep ERROR app.log | tee reports/error-lines.txt | wc -l
```

Expected count: `2`; the two matching lines are also saved in `reports/error-lines.txt`. Use `tee -a` to append instead of replacing a report.

```bash
touch 'reports/sample file.txt'
find reports -type f -name '*.txt' -print0 | xargs -0 -r wc -l
```

`-print0` and `-0` preserve filenames containing spaces or newlines. GNU `xargs -r` avoids running the command when there is no input. Results depend on which reports have been created. An alternative is `find reports -type f -name '*.txt' -exec wc -l {} +`.

```mermaid
flowchart LR
    A[grep ERROR] --> B[tee]
    B --> C[Saved report]
    B --> D[wc -l]
    D --> E[Count]
```

## Practical project

### Scenario: application log and employee reporting

You are preparing a small operations report from the fictional datasets. Work only in the lab directory. Complete each task before checking the solution.

| Task | Expected result |
|---|---|
| 1. Extract ERROR messages | Two lines |
| 2. Count each severity | ERROR 2, INFO 3, WARN 1 |
| 3. Find the highest salary | Meera, 60000 |
| 4. Count employees by department | HR 2, IT 3, Sales 1 |
| 5. Compare old and new lists | Ravi removed, Kiran added |
| 6. Find generated text reports | Paths under reports/ |

<details>
<summary>Reference solution</summary>

```bash
grep -w ERROR app.log | tee reports/errors-final.txt
awk '{print $3}' app.log | LC_ALL=C sort | uniq -c | tee reports/severity.txt
tail -n +2 employees.csv | sort -t, -k4,4nr | head -n 1
awk -F, 'NR>1 {c[$3]++} END {for(d in c) print d,c[d]}' employees.csv | LC_ALL=C sort | tee reports/departments.txt
LC_ALL=C sort old.txt > reports/old.sorted
LC_ALL=C sort new.txt > reports/new.sorted
LC_ALL=C comm -23 reports/old.sorted reports/new.sorted
LC_ALL=C comm -13 reports/old.sorted reports/new.sorted
find reports -type f -name '*.txt' -print
```

</details>

### Lab completion checklist

- [ ] Inspect the first and last lines of a file.
- [ ] Search using literal strings and extended regex.
- [ ] Find files by name and type.
- [ ] Sort numeric fields and count duplicates.
- [ ] Extract columns and normalize text.
- [ ] Transform a copy using sed and calculate an average using awk.
- [ ] Compare sorted lists using comm.
- [ ] Separate stdout and stderr and save a pipeline result using tee.
- [ ] Handle filenames containing spaces with xargs.
- [ ] Complete the operations report and explain each pipeline.

## Quick reference

| Tool | Primary purpose | Example |
|---|---|---|
| head / tail | Inspect file boundaries | `tail -n 5 app.log` |
| grep | Filter matching lines | `grep -n ERROR app.log` |
| find / locate | Discover files | `find . -name '*.log'` |
| sort / uniq | Order and deduplicate | `sort departments.txt \| uniq -c` |
| cut / paste | Extract and combine fields | `cut -d, -f2 employees.csv` |
| wc / tr | Count and translate | `wc -l app.log` |
| sed | Stream editing | `sed 's/ERROR/FAIL/g' app.log` |
| awk | Field processing | `awk '{print $3}' app.log` |
| diff / comm | Compare files | `diff -u old.txt new.txt` |
| tee | Save and forward output | `cat app.log \| tee reports/copy.log` |
| xargs | Construct arguments | `find . -name '*.log' -print0 \| xargs -0 -r wc -l` |

## Troubleshooting

| Symptom | Likely cause and resolution |
|---|---|
| grep prints nothing | Check case, pattern, input and exit status; try `grep -F` for literal text. |
| find misses files | Quote globs, verify starting path and permissions. |
| locate misses new files | Index may be stale; use find for live results. |
| uniq leaves duplicates | Repeated lines are not adjacent; sort first. |
| 100 sorts before 20 | Use numeric sort with `-n`. |
| cut splits quoted CSV incorrectly | Use a CSV-aware parser for complex data. |
| awk fields appear empty | Check delimiter and single quoting. |
| comm reports unsorted input | Sort both files with the same locale. |
| Error messages bypass pipe | Redirect stderr explicitly when appropriate. |
| xargs splits filenames | Use null-delimited input or find `-exec ... {} +`. |
| Command not found | Check `command -v tool`; ask the lab administrator about missing packages. |

## Interview questions

<details><summary>1. What is the difference between head and tail?</summary>

Head reads the beginning; tail reads the end and can follow appended data.
</details>
<details><summary>2. What is the difference between grep -E and grep -F?</summary>

-E uses extended regex; -F treats patterns as literal strings.
</details>
<details><summary>3. Why sort before uniq?</summary>

Uniq compares adjacent lines, so sorting groups equal lines together.
</details>
<details><summary>4. How do find and locate differ?</summary>

Find traverses the live filesystem and supports metadata tests; locate searches an index.
</details>
<details><summary>5. How do you extract the second comma-delimited field?</summary>

Use `cut -d, -f2 file` for simple unquoted records.
</details>
<details><summary>6. What is the difference between sed and awk?</summary>

Sed is primarily a stream editor; awk supports field processing, variables, arrays and arithmetic.
</details>
<details><summary>7. What do NR and NF mean in awk?</summary>

NR is the record number; NF is the number of fields in the current record.
</details>
<details><summary>8. Why must comm inputs be sorted?</summary>

It compares ordered streams; inconsistent ordering can produce incorrect comparisons.
</details>
<details><summary>9. What are file descriptors 0, 1 and 2?</summary>

Standard input, standard output and standard error respectively.
</details>
<details><summary>10. What is the difference between > and >>?</summary>

The first truncates or creates a file; the second appends or creates it.
</details>
<details><summary>11. Why use tee?</summary>

It saves a copy of a stream while forwarding it to the terminal or next command.
</details>
<details><summary>12. Why use find -print0 with xargs -0?</summary>

Null separators preserve filenames containing whitespace and other unusual characters.
</details>

## Knowledge assessment

| # | Question | A | B | C |
|---|---|---|---|---|
| 1 | Follow appended log data? | head | tail -f | sort |
| 2 | Literal pattern search? | grep -F | grep -E | wc |
| 3 | Live filesystem search? | locate | paste | find |
| 4 | Count adjacent duplicates? | uniq -c | cut | tr |
| 5 | Numeric sorting? | sort -r | sort -n | sort -u |
| 6 | Count newline characters? | wc -c | wc -w | wc -l |
| 7 | Substitute text in a stream? | sed | comm | locate |
| 8 | Awk current field count? | NR | NF | FS |
| 9 | Standard error descriptor? | 0 | 1 | 2 |
| 10 | Save and forward a stream? | tee | diff | xargs |
| 11 | Common lines in sorted files? | comm -12 | comm -23 | comm -13 |
| 12 | Null-delimited xargs input? | -n | -0 | -t |

<details><summary>Answer key</summary>

1. B; 2. A; 3. C; 4. A; 5. B; 6. C; 7. A; 8. B; 9. C; 10. A; 11. A; 12. B.

</details>

## Presentation plan

| Time | Topic | Teaching activity |
|---|---|---|
| 10 min | Lab setup and objectives | Create datasets |
| 10 min | Head and tail | Inspect log boundaries |
| 20 min | Grep and regex | Filter errors and warnings |
| 10 min | Find and locate | Discover files |
| 15 min | Sort, uniq, cut, paste | Extract and group fields |
| 10 min | Wc and tr | Count and normalize |
| 15 min | Sed | Transform a log copy |
| 20 min | Awk | Calculate and aggregate |
| 10 min | Diff and comm | Compare lists |
| 15 min | Streams, pipes, tee, xargs | Build a reporting pipeline |
| 10 min | Practical project | Independent or paired work |
| 5 min | Assessment | Review key concepts |
| **150 min** | **Total** | |

## Summary and references

Linux text tools are most powerful when composed: inspect with head or tail, filter with grep, extract with cut or awk, transform with sed or tr, aggregate with sort and uniq, and save with tee or redirection. Use find for live file discovery and diff or comm for comparisons. Keep original data intact and verify intermediate results before combining commands.

### Official documentation

- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [GNU Grep manual](https://www.gnu.org/software/grep/manual/grep.html)
- [GNU Findutils manual](https://www.gnu.org/software/findutils/manual/html_mono/find.html)
- [GNU Sed manual](https://www.gnu.org/software/sed/manual/sed.html)
- [GNU Awk manual](https://www.gnu.org/software/gawk/manual/gawk.html)
- [GNU Diffutils manual](https://www.gnu.org/software/diffutils/manual/diffutils.html)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/bash.html)

Use local documentation such as `man grep`, `man awk`, `info coreutils` and `help set` to explore installed versions.

---

**Next Module: [07 — User and Group Administration](../1_Linux_System_Administration/07_User_and_Group_Administration.md)**