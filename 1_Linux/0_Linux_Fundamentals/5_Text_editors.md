# Module 05 — Text Editors

> Linux Fundamentals | Terminal-based editing | Beginner to intermediate

**Prerequisites:** Modules 1–4, a Linux terminal, and basic file navigation.  
**Suggested duration:** 120 minutes  
**Environment:** Ubuntu, Rocky Linux or WSL

## Table of contents

- [Learning objectives](#learning-objectives)
- [1. Nano editor](#1-nano-editor)
- [2. Vi and Vim editors](#2-vi-and-vim-editors)
- [3. Vim modes](#3-vim-modes)
- [4. Inserting and editing text](#4-inserting-and-editing-text)
- [5. Searching and replacing text](#5-searching-and-replacing-text)
- [6. Copying and pasting](#6-copying-and-pasting)
- [7. Saving and exiting](#7-saving-and-exiting)
- [8. Vim configuration](#8-vim-configuration)
- [9. Practical lab](#9-practical-lab)
- [10. Troubleshooting](#10-troubleshooting)
- [11. Interview questions](#11-interview-questions)
- [12. Knowledge assessment](#12-knowledge-assessment)
- [13. Presentation plan](#13-presentation-plan)
- [Summary and references](#summary-and-references)

## Learning objectives

By the end of this module, learners should be able to:

- Create, open, modify and save text files from a terminal.
- Explain the differences between Nano, Vi and Vim.
- Switch confidently between Vim modes and navigate text efficiently.
- Search, replace, copy, paste and undo changes.
- Configure Vim using a personal configuration file.
- Edit practice configuration files without modifying the operating system.

## Lab preparation

Check which editors are installed:

```bash
command -v nano vi vim
vim --version
nano --version
```

If an editor is missing, ask the lab administrator to install the `nano` and `vim` packages on Ubuntu or `nano` and `vim-enhanced` on Rocky Linux. Package availability varies by installation.

Create a dedicated practice workspace. Run the setup once; use a new directory if you already have files with these names.

```bash
mkdir -p ~/linux-module05
cd ~/linux-module05
printf 'Linux training\nserver=lab01\nport=8080\nstatus=active\n' > practice.txt
cp practice.txt original.txt
```

All examples use ordinary files in this workspace. No administrator privileges are needed for the editing exercises.

## 1. Nano editor

GNU Nano is a terminal-based text editor with visible keyboard shortcuts. Unlike Vim, it normally accepts typed text immediately. It is particularly useful for quick notes and small configuration changes.

```bash
nano practice.txt
nano -l practice.txt  # Show line numbers
```

If a file does not exist, Nano opens a new buffer; the file is created when you save it.

### Understanding the interface

```text
+--------------------------------------------------+
| GNU nano                         practice.txt    |
| Linux training                                   |
| server=lab01                                     |
| port=8080                                        |
| status=active                                    |
|                                                  |
| ^G Help   ^O Write Out   ^W Where Is   ^K Cut      |
| ^X Exit   ^R Read File   ^\\ Replace    ^U Paste   |
+--------------------------------------------------+
```

The interface is illustrative; labels vary by Nano version. `^` means Ctrl, and `M-` means Meta (usually Alt; Esc followed by the key may also work).

| Shortcut | Action |
|---|---|
| Arrow keys | Move the cursor |
| Ctrl+A / Ctrl+E | Beginning / end of line |
| Ctrl+O | Write file to disk; confirm filename with Enter |
| Ctrl+X | Exit; respond to the save prompt if modified |
| Ctrl+W | Search forward |
| Ctrl+\\ | Search and replace |
| Ctrl+K | Cut current line or marked selection |
| Ctrl+U | Paste from Nano's cutbuffer |
| Alt+A | Toggle selection mark |
| Alt+6 | Copy current line or marked selection |
| Alt+U / Alt+E | Undo / redo |
| Ctrl+_ | Go to a line and column |
| Ctrl+G | Open help |

### Demonstration

Open `practice.txt`, move to the last line, add `environment=development`, save using Ctrl+O and Enter, then exit using Ctrl+X. Verify with `cat practice.txt`.

## 2. Vi and Vim editors

Vi is a classic Unix screen editor. Vim (Vi IMproved) extends Vi with features such as syntax highlighting, multiple undo levels, visual selection and extensive configuration. On many Linux systems, `vi` invokes a Vim implementation, but this is not guaranteed.

```bash
vi practice.txt
vim practice.txt
vim +3 practice.txt  # Open at line 3
```

| Feature | Nano | Traditional Vi | Vim |
|---|---|---|---|
| Editing model | Direct typing | Modal | Modal |
| Learning curve | Low | Moderate | Moderate to high |
| Visible shortcut hints | Yes | Limited | Optional help |
| Visual selection mode | Not applicable | Not standard | Yes |
| Syntax highlighting | Supported | Not standard | Supported |
| Typical configuration | ~/.nanorc | ~/.exrc | ~/.vimrc |
| Best suited for | Quick edits | Portable basic editing | Efficient, advanced editing |

Vim examples in this module assume standard Vim behavior rather than strict historical Vi compatibility.

## 3. Vim modes

A mode determines how Vim interprets keystrokes. Vim normally starts in Normal mode.

```mermaid
flowchart TD
    N[Normal mode] -->|i, a, o| I[Insert mode]
    I -->|Esc| N
    N -->|v, V, Ctrl+V| V[Visual mode]
    V -->|Esc| N
    N -->|colon or slash| C[Command-line mode]
    C -->|Enter or Esc| N
    N -->|R| R[Replace mode]
    R -->|Esc| N
```

| Mode | Purpose | Enter from Normal mode |
|---|---|---|
| Normal | Navigate and issue editing commands | Esc from most other modes |
| Insert | Type text | `i`, `a`, `o` |
| Visual | Select text | `v`, `V`, Ctrl+V |
| Command-line | Enter Ex commands or searches | `:`, `/`, `?` |
| Replace | Overwrite existing characters | `R` |

**Important:** Press Esc before entering Normal-mode commands. Commands such as `:wq` are not typed into the document itself.

### Basic navigation (Normal mode)

| Key | Action |
|---|---|
| `h`, `j`, `k`, `l` | Left, down, up, right |
| `w`, `b`, `e` | Next word, previous word, word end |
| `0`, `^`, `$` | Line start, first nonblank, line end |
| `gg`, `G` | First line, last line |
| `5G` | Go to line 5 |
| Ctrl+F / Ctrl+B | Page forward / backward |
| `:set number` | Display line numbers |

## 4. Inserting and editing text

### Entering Insert mode

| Command | Action |
|---|---|
| `i` | Insert before cursor |
| `a` | Append after cursor |
| `I` | Insert before first nonblank character |
| `A` | Append at end of line |
| `o` | Open new line below |
| `O` | Open new line above |

### Editing in Normal mode

| Command | Action |
|---|---|
| `x` | Delete character under cursor |
| `dd` | Delete current line |
| `3dd` | Delete three lines |
| `dw` | Delete to next word start (subject to motion rules) |
| `D` | Delete to end of line |
| `cw` | Change word and enter Insert mode |
| `cc` | Change current line |
| `r` followed by a character | Replace one character |
| `u` | Undo |
| Ctrl+R | Redo |
| `.` | Repeat last change |

Vim combines operators, counts and motions. For example, `d2w` deletes across two word motions, and `3yy` yanks three lines.

```mermaid
flowchart LR
    A[Operator: d] --> B[Count: 2] --> C[Motion: w] --> D[Delete across two word motions]
```

### Guided example

Open `vim practice.txt`. Press `gg`, then `o`, type `Editor: Vim`, and press Esc. Use `u` to undo and Ctrl+R to redo. Save with `:w` followed by Enter.

## 5. Searching and replacing text

### Searching in Vim

| Command | Action |
|---|---|
| `/server` | Search forward for server |
| `?server` | Search backward |
| `n` | Repeat in the original search direction |
| `N` | Repeat in the opposite direction |
| `*` | Search forward for word under cursor |
| `:set ignorecase` | Enable case-insensitive searching |
| `:set noignorecase` | Restore case-sensitive searching |
| `:nohlsearch` | Clear current search highlighting |

Press Enter after a search pattern. Search patterns use Vim regular expressions.

### Substitution syntax

```vim
:[range]s/pattern/replacement/[flags]
```

| Example | Meaning |
|---|---|
| `:s/lab01/lab02/` | Replace first match on current line |
| `:s/old/new/g` | Replace every match on current line |
| `:%s/old/new/g` | Replace every match in the file |
| `:%s/old/new/gc` | Confirm each replacement |
| `:2,4s/old/new/g` | Replace matches on lines 2 through 4 |
| `:%s/old/new/gi` | Replace matches ignoring case |
| `:%s/8080/9090/gc` | Confirm port-number changes |

Use confirmation (`c`) when learning. Vim may prompt for `y` (yes), `n` (no), `a` (all) or `q` (quit). The percent sign means all lines; `g` means all matches on each addressed line.

For Nano, use Ctrl+W to search and Ctrl+\\ to replace, following the prompts. Use Ctrl+G if shortcuts differ in your version.

## 6. Copying and pasting

Vim calls copying **yanking**. Its registers store text independently of the operating system clipboard.

| Normal-mode command | Action |
|---|---|
| `yy` | Yank current line |
| `3yy` | Yank three lines |
| `yw` | Yank to next word start |
| `p` | Put after cursor or below current line for linewise text |
| `P` | Put before cursor or above current line for linewise text |
| `dd` | Delete line into a register (similar to cutting) |
| `v` then motion then `y` | Select and yank characters |
| `V` then motion then `y` | Select and yank whole lines |
| `"ayy` | Yank line into named register a |
| `"ap` | Put contents of register a |
| `:registers` | Inspect registers |

System clipboard integration depends on the Vim build and environment. If supported, `"+y` and `"+p` use the clipboard register. Check `vim --version` for clipboard support; WSL and terminal environments may require additional integration.

Nano uses Ctrl+K to cut, Alt+6 to copy and Ctrl+U to paste. These shortcuts use Nano's internal cutbuffer, not necessarily the system clipboard.

## 7. Saving and exiting

Press Esc first in Vim, then type the command and press Enter.

| Vim command | Purpose |
|---|---|
| `:w` | Save current file |
| `:w copy.txt` | Write contents to another file |
| `:q` | Quit if there are no unsaved changes |
| `:wq` | Save and quit |
| `:x` | Save if changed, then quit |
| `ZZ` | Normal-mode equivalent of `:x` |
| `:q!` | Quit and discard unsaved changes |
| `:wqa` | Save changed buffers and quit all windows |

> Warning: `:q!` discards unsaved edits. Use it only when you intend to abandon them. If saving fails because of permissions, save a separate copy in your workspace rather than changing system permissions.

Nano: Ctrl+O, Enter, Ctrl+X saves and exits. Ctrl+X may prompt to save modified text.

## 8. Vim configuration

Vim reads startup configuration from locations that depend on the platform and build. A common personal configuration file on Linux is `~/.vimrc`.

To avoid changing existing settings, first create a standalone lab configuration:

```bash
nano ~/linux-module05/lab.vimrc
```

Add the following:

```vim
" Module 05: beginner-friendly Vim settings
set nocompatible
syntax on
filetype plugin indent on
set number
set ruler
set showmode
set cursorline
set tabstop=4
set shiftwidth=4
set softtabstop=4
set expandtab
set autoindent
set incsearch
set hlsearch
set ignorecase
set smartcase
set wildmenu
```

| Setting | Purpose |
|---|---|
| `number` | Show absolute line numbers |
| `cursorline` | Highlight current line |
| `tabstop=4` | Display tab characters at four-column intervals |
| `shiftwidth=4` | Set indentation shift width |
| `softtabstop=4` | Make Insert-mode Tab and Backspace use four-column steps |
| `expandtab` | Insert spaces instead of tabs when typing Tab |
| `autoindent` | Carry indentation to a new line |
| `incsearch` | Show matches while typing search |
| `hlsearch` | Highlight search matches |
| `ignorecase` + `smartcase` | Ignore case unless the pattern contains uppercase letters |
| `wildmenu` | Improve command-line completion |

Test without replacing your existing personal configuration:

```bash
vim -u ~/linux-module05/lab.vimrc practice.txt
```

Inside Vim, use `:set number?` to inspect a setting and `:set nonumber` to turn it off temporarily. `:help options` opens detailed documentation. To make settings permanent, review and merge the desired lines into `~/.vimrc`, preserving any existing settings. Note that some formats (such as Makefiles) require literal tabs; indentation settings may need file-specific overrides.

## 9. Practical lab

### Exercise A — Nano fundamentals

1. Create `notes.txt` using Nano.
2. Add a heading and three Linux commands with their purposes.
3. Copy a line and paste it below another line.
4. Search for a command and replace it with another.
5. Save, exit and verify with `cat notes.txt`.

### Exercise B — Vim modes and navigation

1. Open `practice.txt` using Vim.
2. Navigate to the last line using `G`.
3. Press `o`, type `owner=student`, then press Esc.
4. Use `yy` and `p` to duplicate the line.
5. Undo the duplicate with `u`, then save.

### Exercise C — Configuration editing project

Create a mock application configuration (not a real system configuration):

```bash
cat > app.conf <<'CONFIG'
app_name=linux-lab
host=localhost
port=8080
environment=development
log_level=info
CONFIG
cp app.conf app.conf.original
vim app.conf
```

Tasks:

1. Replace `8080` with `9090` using `:%s/8080/9090/gc`.
2. Search for `development` and change it to `testing`.
3. Append `enabled=true` on a new line.
4. Save and exit using `:wq`.
5. Compare your changes using `diff -u app.conf.original app.conf`.

Expected final content:

```ini
app_name=linux-lab
host=localhost
port=9090
environment=testing
log_level=info
enabled=true
```

`diff` returns status 1 when files differ; this is expected for this exercise.

### Exercise D — Configuration and built-in tutorial

Open a file using the standalone `lab.vimrc`. Verify line numbers and search highlighting. Then run `vimtutor` from the terminal if installed, and complete its introductory lessons.

### Completion checklist

- [ ] Created and saved a file using Nano.
- [ ] Switched between Normal, Insert and Visual modes.
- [ ] Navigated using Vim motions.
- [ ] Copied, pasted, deleted and undid text changes.
- [ ] Completed a confirmed substitution.
- [ ] Saved and verified the mock configuration file.
- [ ] Tested a custom Vim configuration.

## 10. Troubleshooting

| Problem | Likely cause | Resolution |
|---|---|---|
| `vim: command not found` | Vim is not installed | Check `command -v vi`; ask lab administrator to install Vim |
| Typing commands inserts text | Insert mode is active | Press Esc and retry |
| `E37: No write since last change` | Unsaved edits | Use `:wq` to save or `:q!` only to discard intentionally |
| `E212: Can't open file for writing` | Permissions or invalid path | Check path and save to a writable practice directory |
| `E486: Pattern not found` | Search does not match | Check spelling, case and pattern |
| Swap file warning | Another session or interrupted editing | Check whether another editor is active; preserve changes and consult `:help recovery` before removing anything |
| Clipboard register unavailable | Build or environment limitation | Use internal registers or supported terminal clipboard features |
| Nano shortcut behaves differently | Terminal intercepts key or version differs | Open Ctrl+G help and check terminal key bindings |

## 11. Interview questions

<details><summary>1. What is the difference between Nano and Vim?</summary>

Nano is primarily a direct-entry editor with visible shortcuts; Vim is modal and supports composable editing commands and extensive customization.
</details>

<details><summary>2. What is the difference between Vi and Vim?</summary>

Vim extends classic Vi with additional features including visual selection, syntax highlighting and richer undo and configuration capabilities.
</details>

<details><summary>3. What is Vim's default mode?</summary>

Normal mode, unless startup options or configuration change that behavior.
</details>

<details><summary>4. How do you enter and leave Insert mode?</summary>

Use `i` from Normal mode and Esc to return.
</details>

<details><summary>5. How do you save and exit Vim?</summary>

Use `:wq` and Enter from Normal mode.
</details>

<details><summary>6. How do you exit without saving?</summary>

Use `:q!` to discard unsaved changes in the current buffer when quitting its window.
</details>

<details><summary>7. What do yy, dd and p do?</summary>

Yank a line, delete a line and put register contents after the cursor or below the line, respectively.
</details>

<details><summary>8. How do you replace every occurrence of a word?</summary>

Use `:%s/old/new/g` for all matching substrings, or `:%s/\<old\>/new/g` for whole-word matches. Add `c` for confirmation.
</details>

<details><summary>9. What is the difference between n and N?</summary>

They repeat the last search in the same and opposite directions, respectively.
</details>

<details><summary>10. What is ~/.vimrc?</summary>

A common personal Vim startup configuration file on Linux.
</details>

<details><summary>11. How do you undo and redo in Vim?</summary>

Use `u` and Ctrl+R in Normal mode.
</details>

<details><summary>12. Why might Vim's clipboard not work?</summary>

The Vim build may lack clipboard support or the environment may lack a compatible clipboard provider.
</details>

## 12. Knowledge assessment

| # | Question | A | B | C |
|---|---|---|---|---|
| 1 | Save in Nano? | Ctrl+O | Ctrl+K | Ctrl+W |
| 2 | Vim starts in which mode by default? | Insert | Normal | Visual |
| 3 | Enter Insert mode? | `i` | `dd` | `yy` |
| 4 | Delete a line? | `p` | `dd` | `u` |
| 5 | Yank a line? | `yy` | `cc` | `G` |
| 6 | Search forward? | `:w` | `?` | `/` |
| 7 | Save and quit? | `:q!` | `:wq` | `:set` |
| 8 | Confirm replacements? | `c` flag | `i` flag | `g` flag |
| 9 | Personal Vim configuration? | `~/.bashrc` | `~/.vimrc` | `/etc/hosts` |
| 10 | Undo a change? | `u` | `p` | `w` |

<details><summary>Answer key</summary>

1. A · 2. B · 3. A · 4. B · 5. A · 6. C · 7. B · 8. A · 9. B · 10. A
</details>

## 13. Presentation plan

| Time | Topic | Teaching method |
|---|---|---|
| 10 min | Editor fundamentals and setup | Explanation and demonstration |
| 15 min | Nano | Live editing |
| 10 min | Vi vs Vim | Comparison |
| 15 min | Vim modes and navigation | Mode diagram and demonstration |
| 15 min | Inserting and editing | Guided practice |
| 15 min | Search, replace, copy and paste | Live examples |
| 10 min | Saving and exiting | Demonstration |
| 10 min | Vim configuration | Settings walkthrough |
| 15 min | Practical project | Independent exercise |
| 5 min | Assessment | Discussion |
| **120 min** | **Total** | |

## Summary and references

Nano is a convenient editor for quick terminal edits. Vi provides classic modal editing, while Vim extends it with powerful navigation, text operations and customization. Master the Normal–Insert–Normal workflow first, then practice motions, registers and substitutions. Always verify saved configuration changes.

### Official documentation

- [GNU Nano documentation](https://www.nano-editor.org/docs.php)
- [Vim documentation](https://www.vim.org/docs.php)
- [Vim online help](https://vimhelp.org/)
- Local references: `man nano`, `man vim`, `vimtutor`, `:help`, `:help usr_02.txt`, `:help substitute`, `:help registers`.

---

**End of Module 05 — Text Editors**

Continue practicing in the dedicated workspace before editing real application or system configuration files.
