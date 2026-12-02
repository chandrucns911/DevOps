# Module 03 — Linux Filesystem Hierarchy

> Linux Fundamentals | Beginner | Theory + Practical Lab

**Prerequisites:** Modules 1–2, a working Ubuntu, Rocky Linux or WSL environment, and access to a Bash terminal.

## Table of contents

1. [Learning objectives](#learning-objectives)
2. [Filesystem Hierarchy Standard](#1-filesystem-hierarchy-standard)
3. [Absolute and relative paths](#2-absolute-and-relative-paths)
4. [Hidden files and directories](#3-hidden-files-and-directories)
5. [Types of Linux files](#4-types-of-linux-files)
6. [Important Linux directories](#5-important-linux-directories)
7. [Command reference](#6-command-reference)
8. [Hands-on lab](#7-hands-on-lab)
9. [Troubleshooting](#8-troubleshooting)
10. [Interview questions](#9-interview-questions)
11. [Knowledge assessment](#10-knowledge-assessment)
12. [Presentation plan](#11-presentation-plan)
13. [Summary and references](#12-summary-and-references)

## Learning objectives

By the end of this module, learners will be able to:

- Explain the purpose of the Filesystem Hierarchy Standard (FHS).
- Navigate the Linux directory tree using absolute and relative paths.
- Identify hidden files and distinguish the seven conventional Linux file types.
- Explain the purpose of essential system directories and locate configuration, logs and programs.
- Inspect filesystem mounts and virtual filesystems using read-only commands.
- Create and inspect a small practice directory tree without modifying system files.

---

## 1. Filesystem Hierarchy Standard

The **Filesystem Hierarchy Standard (FHS)** defines conventions for the placement of files and directories on Unix-like systems. It helps administrators, developers and software packages locate resources consistently across distributions.

Linux organizes accessible files into a single hierarchical namespace beginning at `/`, the root directory. Other filesystems can be attached to this tree at mount points. Unlike Windows drive letters such as `C:\\`, Linux typically exposes mounted storage through directories.

### 1.1 Directory tree

```text
/
├── bin       Essential commands (often linked to /usr/bin)
├── boot      Bootloader and kernel files
├── dev       Device nodes and related entries
├── etc       System configuration
├── home      Regular user home directories
│   └── learner
│       ├── Documents
│       └── .bashrc
├── lib       Essential libraries (often linked into /usr)
├── media     Removable media mount points
├── mnt       Temporary mount points
├── opt       Add-on software
├── proc      Virtual process and kernel information
├── root      Root user's home directory
├── run       Runtime state
├── sbin      System administration commands
├── srv       Data served by system services
├── sys       Virtual kernel and device information
├── tmp       Temporary files
├── usr       System programs, libraries and shared data
└── var       Variable data, logs and caches
```

This is a conceptual tree; actual contents vary by distribution and installation.

### 1.2 How filesystems fit together

```mermaid
flowchart TD
    A[Root directory /] --> B[Persistent storage]
    A --> C[Virtual filesystems]
    A --> D[Additional mount points]
    B --> E[/etc, /usr, /home, /var]
    C --> F[/proc, /sys, /dev]
    D --> G[/mnt, /media]
```

The diagram groups directories by typical purpose, not by mandatory disk layout. `/home` and `/var` may be separate filesystems; `/dev` commonly uses devtmpfs with additional runtime management.

### 1.3 Key terminology

| Term | Meaning |
|---|---|
| Root directory | `/`, the starting point of the directory hierarchy |
| Root user | Administrative account, normally UID 0 |
| Home directory | Personal workspace associated with a user account |
| Filesystem | Mechanism for organizing and accessing files; examples include ext4 and XFS |
| Mount point | Directory at which another filesystem is attached |
| Inode | Filesystem metadata structure identifying a file on typical Linux filesystems |
| Directory entry | Association between a filename and a filesystem object |

**Important:** `/`, `/root`, and the root user are three different concepts.

## 2. Absolute and relative paths

A path identifies a location in the filesystem. Linux filenames are generally case-sensitive, so `Notes.txt` and `notes.txt` can be different files.

| Path | Meaning |
|---|---|
| `/etc/hostname` | Absolute path beginning at root |
| `Documents/notes.txt` | Relative path from the current directory |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Shell expansion for the current user's home directory |
| `-` | Previous working directory when used with `cd` |

### 2.1 Absolute paths

An absolute path begins with `/` and identifies a location independently of the current working directory.

```bash
cd /etc
pwd
ls /var/log
```

### 2.2 Relative paths

A relative path is resolved from the current working directory.

```bash
cd "$HOME"
mkdir -p filesystem-lab/notes
cd filesystem-lab
cd notes
cd ..
pwd
```

Both `cd "$HOME/filesystem-lab/notes"` and `cd notes` (when already inside `filesystem-lab`) reach the same directory.

```mermaid
flowchart TD
    A[Enter a path] --> B{Starts with slash?}
    B -->|Yes| C[Resolve from root]
    B -->|No| D[Resolve from current directory]
    C --> E[Target file or directory]
    D --> E
```

Shell expansions such as `~` and `$HOME` happen before the command receives its arguments. Quote paths containing spaces: `cd "$HOME/My Notes"`.

## 3. Hidden files and directories

A name beginning with a dot is conventionally hidden from ordinary directory listings. Hidden files are often used for application settings and user preferences. They are not encrypted or protected merely because they are hidden.

| Example | Typical purpose |
|---|---|
| `~/.bashrc` | Interactive Bash configuration |
| `~/.profile` | Login environment configuration on some systems |
| `~/.bash_profile` | Bash login configuration on some systems |
| `~/.config/` | User application configuration |
| `~/.local/` | User-specific data and software |
| `~/.cache/` | User application caches |

Not every example exists on every installation. Avoid sharing personal configuration files without checking for sensitive information.

```bash
ls -l "$HOME"       # Ordinary listing
ls -la "$HOME"      # Include hidden entries, . and ..
ls -lA "$HOME"      # Include hidden entries, excluding . and ..
```

## 4. Types of Linux files

Linux exposes many resources through file-like interfaces. The common phrase “everything is a file” is a useful approximation, not a literal rule for every kernel object.

| Marker in `ls -l` | Type | Purpose | Example |
|---|---|---|---|
| `-` | Regular file | Text, binary data, executable programs | `/etc/hostname` |
| `d` | Directory | Organizes directory entries | `/etc` |
| `l` | Symbolic link | References another path | `/bin` on merged-/usr systems |
| `c` | Character device | Character-oriented device interface | `/dev/null` |
| `b` | Block device | Block-oriented storage interface | `/dev/sda` if present |
| `p` | FIFO / named pipe | Interprocess communication | A pipe created with `mkfifo` |
| `s` | Unix-domain socket | Local interprocess communication | A service socket under `/run`, if present |

### 4.1 Reading file metadata

```text
-rw-r--r-- 1 learner learner 24 Jan 10 10:00 notes.txt
│          │ │       │       │                └─ Name
│          │ │       │       └─ Size in bytes
│          │ │       └─ Group
│          │ └─ Owner
│          └─ Hard link count
└─ File type and permissions
```

The first character identifies the file type; the following nine characters describe conventional permission bits. Permissions are covered in more depth in later Linux modules.

```bash
ls -ld /etc /dev/null /bin
file /etc/hostname
stat /etc/hostname
```

### 4.2 Hard links vs symbolic links

| Feature | Hard link | Symbolic link |
|---|---|---|
| References | Same inode as original file | Another pathname |
| Across filesystems | Generally no | Yes |
| Original name removed | Other hard link still accesses data | May become dangling |
| Directories | Normally prohibited for ordinary users | Supported |

## 5. Important Linux directories

| Directory | Purpose | Typical examples |
|---|---|---|
| `/` | Root of the filesystem namespace | All accessible paths |
| `/home` | Regular user home directories | `/home/learner` |
| `/root` | Root user's home directory | Administrative account settings |
| `/etc` | Host-specific system configuration | `/etc/hostname`, `/etc/os-release` |
| `/bin` | Essential user commands | `ls`, `cat`, `cp`; often linked to `/usr/bin` |
| `/var` | Variable data | `/var/log`, `/var/cache`, `/var/lib` |
| `/tmp` | Temporary files | Application scratch data |
| `/boot` | Boot-related files | Kernel, initramfs, bootloader files |
| `/dev` | Device nodes and related interfaces | `/dev/null`, `/dev/tty` |
| `/proc` | Virtual process and kernel information | `/proc/cpuinfo`, `/proc/meminfo` |
| `/sys` | Virtual kernel object and device information | `/sys/class`, `/sys/devices` |
| `/opt` | Add-on application software | `/opt/vendor-app` |
| `/usr` | System programs, libraries and shared resources | `/usr/bin`, `/usr/lib`, `/usr/share` |
| `/mnt` | Temporary filesystem mount points | `/mnt/backup` (example) |

### 5.1 User and configuration directories

`/home` usually contains regular users' personal files, while `/root` is normally restricted to the administrator. Home locations can be configured differently. `/etc` contains system-wide settings rather than ordinary application executables.

```bash
printf 'Home: %s\n' "$HOME"
ls -ld /home /root /etc
cat /etc/os-release
cat /etc/hostname
```

Do not change permissions on `/root` to gain access. Restricted access is expected.

### 5.2 Programs and libraries: /bin and /usr

`/bin` historically contains essential commands. `/usr/bin` contains most user commands, `/usr/sbin` administration programs, `/usr/lib` libraries, and `/usr/share` architecture-independent data. Many modern Ubuntu and Rocky Linux installations use a merged `/usr` layout, with `/bin`, `/sbin` and some library directories implemented as symbolic links.

```bash
ls -ld /bin /sbin /usr/bin /usr/sbin
command -v ls
readlink -f /bin
```

`/usr/local` is conventionally reserved for locally installed software. `/opt` is commonly used for self-contained add-on packages. `/usr` is not the normal location for personal user documents.

### 5.3 Variable and temporary data: /var and /tmp

| Location | Purpose |
|---|---|
| `/var/log` | Log files, when stored as files |
| `/var/lib` | Persistent application state |
| `/var/cache` | Regenerable cached data |
| `/var/spool` | Queued work |
| `/var/tmp` | Temporary data intended to survive reboots more often than `/tmp` |

```bash
ls /var
ls /var/log
ls -ld /tmp /var/tmp
```

`/tmp` may be cleaned automatically or at reboot. It is not a reliable place for important documents. System logs may require elevated permissions; this lab does not require them.

### 5.4 Boot files: /boot

The `/boot` directory may contain kernel images, initial RAM filesystem images and bootloader configuration. UEFI systems often mount an EFI System Partition at `/boot/efi`, although other layouts exist. WSL may not expose a conventional boot layout.

```bash
ls -ld /boot
ls /boot
```

Inspect only; modifying boot files can prevent a system from starting.

### 5.5 Device and virtual filesystems: /dev, /proc and /sys

| Directory | Main role | Typical backing |
|---|---|---|
| `/dev` | Device interfaces | devtmpfs and runtime-managed entries |
| `/proc` | Processes and kernel statistics | procfs |
| `/sys` | Kernel objects, devices and drivers | sysfs |

```bash
ls -l /dev/null /dev/zero
head -n 5 /proc/meminfo
head -n 5 /proc/cpuinfo
ls /proc/self
ls /sys/class
```

`/proc/self` refers to the process accessing it. Many virtual files are generated dynamically rather than stored as ordinary disk files. Never write arbitrary data to device nodes or kernel control files.

### 5.6 Mount points: /mnt and /media

A mount connects a filesystem to a directory in the existing tree. `/mnt` is conventionally used for temporary mounts; `/media` is commonly used for removable media. WSL commonly exposes Windows drives under `/mnt/c` and similar paths.

```bash
findmnt
findmnt -T /home
df -hT
lsblk
```

These commands inspect mounts, capacity and block devices without formatting or mounting disks. Results vary in virtual machines and WSL.

### 5.7 Additional directories worth knowing

| Directory | Purpose |
|---|---|
| `/sbin` | Essential system administration commands (often merged into `/usr`) |
| `/lib`, `/lib64` | Essential libraries and loaders where applicable |
| `/run` | Volatile runtime state, commonly cleared at reboot |
| `/srv` | Data provided by system services |
| `/lost+found` | Recovered filesystem objects on some ext-family filesystems |

## 6. Command reference

| Command | Purpose |
|---|---|
| `pwd` | Print working directory |
| `ls -la` | List all entries with metadata |
| `cd ..` | Navigate to parent directory |
| `cd ~` | Navigate to home directory |
| `cd -` | Return to previous working directory |
| `ls -ld /etc` | Inspect the directory itself |
| `file PATH` | Identify content or file type |
| `stat PATH` | Display metadata |
| `readlink -f PATH` | Resolve a path and symbolic links |
| `find . -maxdepth 2 -type f` | Find regular files within two levels |
| `df -hT` | Display filesystem capacity and type |
| `du -sh DIRECTORY` | Estimate directory disk usage |
| `findmnt` | Show mounted filesystems |
| `lsblk` | List block devices |

## 7. Hands-on lab

**Duration:** 25–35 minutes. **Environment:** Ubuntu, Rocky Linux or WSL with Bash and standard GNU utilities. No administrator privileges are required. All file creation occurs inside a new practice directory in your home folder.

### Task 1 — Create an isolated practice tree

```bash
LAB=$(mktemp -d "$HOME/fhs-lab.XXXXXX")
cd "$LAB"
mkdir -p documents/projects config logs
printf 'Linux filesystem practice\n' > documents/notes.txt
printf 'mode=training\n' > config/.settings
pwd
ls -la
```

### Task 2 — Practice navigation

```bash
cd "$LAB/documents/projects"
pwd
cd ..
pwd
cd "$LAB"
ls documents/notes.txt
ls "$LAB/documents/notes.txt"
```

**Expected result:** Both final commands identify the same file, one using a relative path and the other an absolute path.

### Task 3 — Discover hidden files

```bash
ls config
ls -la config
cat config/.settings
```

**Expected result:** `.settings` appears in the second listing, and its content is `mode=training`.

### Task 4 — Create and compare file types

```bash
ln documents/notes.txt notes-hard
ln -s documents/notes.txt notes-link
mkfifo lab-pipe
ls -li documents/notes.txt notes-hard notes-link lab-pipe
file notes-link lab-pipe documents/notes.txt
```

**Expected result:** The regular file and hard link share an inode number; the symbolic link has type `l`, and the FIFO has type `p`. Do not read from the FIFO directly during this exercise; it can block while waiting for another process.

### Task 5 — Explore the system without changing it

```bash
ls -ld / /home /root /etc /bin /var /tmp /boot /dev /proc /sys /opt /usr /mnt
cat /etc/os-release
head -n 3 /proc/meminfo
ls /sys/class
findmnt -T /tmp
df -hT
```

### Task 6 — Review your work

```bash
cd "$LAB"
find . -maxdepth 3 -print
du -sh .
```

Retain the practice directory for later modules. No system files need to be removed or modified.

### Completion checklist

- [ ] Explain the difference between `/` and `/root`.
- [ ] Navigate using absolute and relative paths.
- [ ] Locate a hidden configuration file.
- [ ] Identify regular files, directories, links and FIFOs.
- [ ] Inspect `/proc` and `/sys` without modifying them.
- [ ] Identify filesystem mount points and available space.
- [ ] Explain the purpose of all 14 core directories.

## 8. Troubleshooting

| Symptom | Likely reason | Safe response |
|---|---|---|
| No such file or directory | Wrong path, case or missing file | Check `pwd` and `ls -la` |
| Permission denied | Account lacks access | Inspect permissions with `ls -ld`; respect access restrictions |
| Hidden file not visible | Default listing excludes dotfiles | Use `ls -la` |
| Not a directory | Path component is not a directory | Inspect with `file` or `ls -ld` |
| `/bin` appears as a link | Merged `/usr` layout | Inspect with `readlink -f /bin` |
| Disk usage differs between `df` and `du` | Different accounting, mounts or open deleted files | Compare the same filesystem and investigate without deleting data |
| FIFO command appears stuck | Waiting for a reader or writer | Press `Ctrl+C` to interrupt |

## 9. Interview questions

<details><summary>1. What is FHS?</summary>

A standard defining conventions for filesystem directory organization on Unix-like systems.
</details>

<details><summary>2. What is the difference between / and /root?</summary>

`/` is the root directory of the filesystem namespace; `/root` is normally the root account's home directory.
</details>

<details><summary>3. How do absolute and relative paths differ?</summary>

Absolute paths start at `/`; relative paths are resolved from the current working directory.
</details>

<details><summary>4. How do you display hidden files?</summary>

Use `ls -a` or `ls -la`. A leading dot makes a filename hidden by convention.
</details>

<details><summary>5. What is the difference between /proc and /sys?</summary>

`/proc` exposes process and kernel information; `/sys` exposes kernel objects and device relationships. Both are virtual filesystems.
</details>

<details><summary>6. What is the purpose of /etc and /var?</summary>

`/etc` contains host-specific configuration; `/var` contains variable data such as logs, caches and persistent service state.
</details>

<details><summary>7. Why might /bin be a symbolic link?</summary>

Modern distributions may merge traditional binary directories into `/usr` while preserving compatibility paths.
</details>

<details><summary>8. What is a mount point?</summary>

A directory at which another filesystem is attached to the accessible directory tree.
</details>

<details><summary>9. How do hard links differ from symbolic links?</summary>

Hard links refer to the same inode; symbolic links store a target pathname and may become dangling.
</details>

<details><summary>10. What is the difference between df and du?</summary>

`df` reports filesystem-level capacity and usage; `du` estimates space occupied by files and directories it traverses.
</details>

## 10. Knowledge assessment

| No. | Question | Options |
|---|---|---|
| 1 | Which directory starts the Linux hierarchy? | A. `/home` B. `/` C. `/root` |
| 2 | Where are host-specific configuration files normally stored? | A. `/etc` B. `/tmp` C. `/dev` |
| 3 | Which is an absolute path? | A. `../etc` B. `notes.txt` C. `/etc/hostname` |
| 4 | Which command shows hidden files? | A. `pwd` B. `ls -a` C. `df` |
| 5 | Which marker identifies a symbolic link? | A. `d` B. `l` C. `b` |
| 6 | Where is process information exposed? | A. `/opt` B. `/boot` C. `/proc` |
| 7 | Which directory conventionally holds temporary mount points? | A. `/mnt` B. `/etc` C. `/root` |
| 8 | Which command displays filesystem capacity? | A. `stat` B. `df -h` C. `cd` |
| 9 | Where are boot-related files commonly located? | A. `/boot` B. `/var` C. `/home` |
| 10 | Does a leading dot protect a file from other users? | A. Yes B. No |

<details><summary>Answer key</summary>

1. B — root directory. 2. A — system configuration. 3. C — begins at root. 4. B — includes dotfiles. 5. B — symbolic link. 6. C — procfs. 7. A — temporary mounts. 8. B — filesystem usage. 9. A — boot files. 10. B — visibility is not access control.
</details>

## 11. Presentation plan

| Time | Topic | Teaching activity |
|---|---|---|
| 10 min | FHS and hierarchy | Explain the tree and mount concept |
| 10 min | Paths | Demonstrate `pwd`, `cd`, and path resolution |
| 5 min | Hidden files | Compare `ls` and `ls -la` |
| 10 min | File types | Interpret `ls -l` and demonstrate links |
| 20 min | Important directories | Tour all 14 core directories |
| 25 min | Practical lab | Learners create and inspect practice files |
| 10 min | Assessment | Quiz, interview questions and discussion |
| **90 min** | **Total** | **Theory, demonstration and practice** |

**Instructor tip:** Start with the directory tree, then connect each concept to a live terminal demonstration. Use a non-root account and keep system exploration read-only.

## 12. Summary and references

Linux uses a unified directory hierarchy rooted at `/`. FHS provides conventions for organizing programs, configuration, user data and runtime resources. Absolute paths begin at root, relative paths depend on the working directory, and dotfiles are hidden by convention. Virtual filesystems provide access to live kernel information. Understanding these concepts is foundational for Linux administration, DevOps and troubleshooting.

### Official and primary references

- [Filesystem Hierarchy Standard 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- [Linux manual: hier(7)](https://man7.org/linux/man-pages/man7/hier.7.html)
- [Linux manual: path_resolution(7)](https://man7.org/linux/man-pages/man7/path_resolution.7.html)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/html_node/)
- [Linux kernel procfs documentation](https://docs.kernel.org/filesystems/proc.html)
- [Linux kernel sysfs documentation](https://docs.kernel.org/filesystems/sysfs.html)
- [Microsoft WSL documentation](https://learn.microsoft.com/en-us/windows/wsl/)

---

**End of Module 03** | Linux Fundamentals
