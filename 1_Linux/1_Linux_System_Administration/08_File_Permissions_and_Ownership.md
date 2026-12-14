# Module 8 — File Permissions and Ownership

![Linux](https://img.shields.io/badge/Platform-Linux-333333) ![Level](https://img.shields.io/badge/Level-Intermediate-blue) ![Module](https://img.shields.io/badge/Module-08-green)

> Understand how Linux controls access to files and directories, manages ownership, and protects shared resources.

## Table of contents

1. [Learning objectives](#learning-objectives)
2. [Read, write and execute permissions](#1-read-write-and-execute-permissions)
3. [Symbolic and numeric permissions](#2-symbolic-and-numeric-permissions)
4. [chmod, chown and chgrp](#3-chmod-chown-and-chgrp)
5. [Default permissions and umask](#4-default-permissions-and-umask)
6. [SUID and SGID](#5-suid-and-sgid)
7. [Sticky bit](#6-sticky-bit)
8. [Access Control Lists](#7-access-control-lists-acl)
9. [Hard links and symbolic links](#8-hard-links-and-symbolic-links)
10. [File attributes](#9-file-attributes)
11. [Practical lab](#practical-lab)
12. [Troubleshooting](#troubleshooting)
13. [Security best practices](#security-best-practices)
14. [Command cheat sheet](#command-cheat-sheet)
15. [Interview questions](#interview-questions)
16. [Presentation plan](#presentation-plan)
17. [References](#references)

## Learning objectives

By the end of this module, you should be able to interpret permission strings, assign appropriate permissions, understand ownership and special permission bits, calculate default permissions, inspect ACLs, distinguish link types, and identify filesystem attributes.

**Prerequisites:** Basic shell commands and Module 7 (users, groups, UID and GID). Use an authorized Linux practice VM and ordinary user account. Examples assume GNU/Linux utilities and a POSIX-style filesystem; ACL and attribute support varies. Commands are illustrative and have not been executed on a live Linux system.

## 1. Read, write and execute permissions

Linux discretionary access control (DAC) uses ownership and permission bits to determine access. Every ordinary file has an owning user and an owning group. Permissions are organized into owner, group and others.

```bash
ls -l
ls -ld .
stat example.txt
id
```

Example listing (illustrative):

```text
-rw-r----- 1 alice developers 120 Dec  2 10:00 report.txt
```

```text
-    rw-    r--    ---
│     │      │      └── Others
│     │      └───────── Group
│     └──────────────── Owner
└────────────────────── File type
```

| Symbol | Regular file | Directory |
|---|---|---|
| `r` | Read contents | List entry names |
| `w` | Modify contents | Create, rename or remove entries, normally with execute permission |
| `x` | Execute as a program, subject to other checks | Traverse/search and access known entries |
| `-` | Permission absent | Permission absent |

Directory permissions are especially important: deleting a file normally depends on permissions on its parent directory, not on the file's own write bit. Sticky bits and other controls can impose additional restrictions.

| Type indicator | Meaning |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` / `b` | Character / block device |
| `p` / `s` | Named pipe / socket |

Without extended ACLs, Linux selects the applicable permission class rather than adding all three classes together. If the effective user owns the file, owner bits apply; otherwise matching group membership selects group bits; otherwise others bits apply. Privileged processes and additional security policies can change the result.

## 2. Symbolic and numeric permissions

### Symbolic notation

| Target | Meaning | Operator | Meaning |
|---|---|---|---|
| `u` | Owner | `+` | Add |
| `g` | Group | `-` | Remove |
| `o` | Others | `=` | Set exactly |
| `a` | All classes | | |

```bash
chmod u+w report.txt
chmod g+r report.txt
chmod o-rwx report.txt
chmod u=rw,g=r,o= report.txt
```

### Numeric (octal) notation

Read = 4, write = 2, execute = 1. Add the values separately for each class.

| Octal | Symbolic | Meaning |
|---:|---|---|
| 0 | `---` | None |
| 1 | `--x` | Execute |
| 2 | `-w-` | Write |
| 3 | `-wx` | Write and execute |
| 4 | `r--` | Read |
| 5 | `r-x` | Read and execute |
| 6 | `rw-` | Read and write |
| 7 | `rwx` | All three |

```text
640 = (4+2) (4) (0)
       rw-   r-- ---
```

| Mode | Typical use |
|---|---|
| `600` | Private regular file |
| `640` | Owner-editable, group-readable file |
| `644` | Generally readable document |
| `700` | Private directory or executable |
| `750` | Group-accessible directory or executable |
| `755` | Generally traversable directory or executable |

These are examples, not universal defaults. Avoid granting access beyond the actual requirement.

## 3. chmod, chown and chgrp

| Command | Purpose | Syntax |
|---|---|---|
| `chmod` | Change mode bits | `chmod MODE FILE` |
| `chown` | Change owner and optionally group | `chown OWNER[:GROUP] FILE` |
| `chgrp` | Change owning group | `chgrp GROUP FILE` |

```bash
chmod 640 report.txt
chgrp "$(id -gn)" report.txt
ls -l report.txt
stat -c '%A %a %U %G %n' report.txt
```

Changing ownership to another user generally requires authorized administrative privileges. A file owner can normally change its group to one of their own groups. Administrators use `chown` to assign files to the correct account and group. Ownership changes may clear special permission bits.

`-R` applies changes recursively; use particular care because files and directories often need different modes. Inspect the target tree before changing permissions. Never use broad recursive changes as a generic fix for access errors.

## 4. Default permissions and umask

A process's `umask` removes permission bits from the mode requested when creating a file or directory. Typical requested modes are `0666` for regular files and `0777` for directories.

```text
Result = requested mode AND NOT umask
```

| umask | Typical new file | Typical new directory |
|---|---|---|
| `0022` | `0644` | `0755` |
| `0002` | `0664` | `0775` |
| `0027` | `0640` | `0750` |
| `0077` | `0600` | `0700` |

```bash
umask
umask -S
( umask 027; touch mask-demo.txt; mkdir mask-demo-dir )
stat -c '%a %n' mask-demo.txt mask-demo-dir
```

The subshell keeps the mask change local. Use fresh names for the example. `umask` does not modify existing files or grant execute permission. Applications may request more restrictive modes, and inherited default ACLs can change the creation algorithm. Do not treat octal subtraction as the general rule.

## 5. SUID and SGID

Special mode bits are represented by an additional leading octal digit.

| Bit | Octal contribution | Meaning |
|---|---|---|
| SUID | `4000` | On eligible executables, effective UID becomes file owner's UID |
| SGID | `2000` | On eligible executables, effective GID becomes file group's GID; on directories, group inheritance |
| Sticky | `1000` | Restricts removal and renaming in shared directories |

### SUID (Set User ID)

SUID is used by carefully designed system programs that need a different effective identity for a limited operation. It appears as `s` in the owner execute position, or `S` when that execute bit is absent. Linux ignores set-ID bits on interpreted scripts; mount options and process restrictions can also suppress set-ID behavior.

### SGID (Set Group ID)

On a directory, SGID makes newly created entries inherit the directory's group, and new subdirectories normally inherit SGID. It is useful for authorized team collaboration. On eligible executable files it changes the effective group identity. It appears in the group execute position as `s` or `S`.

```bash
ls -ld /tmp
stat -c '%A %a %n' /tmp
```

Administrators should review special bits carefully and avoid assigning them to arbitrary executables. The module explains privileged executable behavior conceptually rather than creating privileged programs.

## 6. Sticky bit

On a writable shared directory, the sticky bit normally allows removal or renaming of an entry only by the entry owner, directory owner or an appropriately privileged process. It does not prevent reading or editing contents when other permissions allow those operations.

A common example is `/tmp`, often mode `1777` (`drwxrwxrwt`). The final `t` means sticky and others-execute are both set; `T` means sticky is set without others-execute.

```bash
ls -ld /tmp
```

## 7. Access Control Lists (ACL)

POSIX-style ACLs provide permissions for named users and groups beyond the three traditional classes. They require filesystem support and tools such as `getfacl` and `setfacl` (often supplied by the `acl` package).

```bash
getfacl report.txt
```

Example extended ACL (illustrative):

```text
user::rw-
user:bob:r--
group::r--
mask::r--
other::---
```

| Entry | Purpose |
|---|---|
| `user::` | Owning user's permissions |
| `user:bob:` | Named user's permissions |
| `group::` | Owning group's permissions |
| `group:team:` | Named group's permissions |
| `mask::` | Maximum effective access for named users and group entries |
| `other::` | Everyone else |
| `default:` | Inheritance template on directories |

For an authorized practice account named `bob`, an owner can grant read access with `setfacl -m u:bob:r-- report.txt` and remove that entry with `setfacl -x u:bob report.txt`. Verify with `getfacl`. The account must exist and have access through parent directories.

An extended ACL is often indicated by `+` after the mode string in `ls -l`. With an extended ACL, the displayed group bits correspond to the ACL mask. `chmod` may modify that mask, changing effective access. Default ACLs affect newly created children, not existing entries.

## 8. Hard links and symbolic links

A directory entry associates a name with an inode. A hard link is another name for the same inode; a symbolic link is a separate object containing a target path.

```mermaid
flowchart LR
    A[original.txt] --> I[Inode and file data]
    B[hard.txt] --> I
    C[symbolic.txt] --> A
```

| Feature | Hard link | Symbolic link |
|---|---|---|
| Creation | `ln source link` | `ln -s target link` |
| Inode | Same as source | Separate inode |
| Across filesystems | No | Yes |
| Directory targets | Normally prohibited | Supported |
| After original name removed | Data remains accessible through other hard links | May become dangling |
| Permissions | Shared inode permissions | Access generally depends on target and path |

```bash
printf 'Linux permissions\n' > original.txt
ln original.txt hard.txt
ln -s original.txt symbolic.txt
ls -li original.txt hard.txt symbolic.txt
readlink symbolic.txt
```

Relative symlink targets are resolved relative to the directory containing the link, not the current working directory. File data is normally reclaimed only when no hard links and no open references remain.

## 9. File attributes

Filesystem attributes are additional controls, distinct from permission bits and ACLs. On supported filesystems, `lsattr` displays them and `chattr` changes supported flags. Some changes require administrative privileges.

| Flag | Meaning |
|---|---|
| `i` | Immutable: restricts modification, removal and renaming |
| `a` | Append-only: restricts writes to append operations |
| `A` | Suppresses access-time updates where supported |
| `d` | Marks file for exclusion by compatible dump utilities |
| `e` | Indicates extent-based storage on supported filesystems |

```bash
lsattr report.txt
man chattr
man lsattr
```

Not all flags are supported or user-changeable on every filesystem. Extended attributes (xattrs), such as those inspected by `getfattr`, are a separate mechanism for named metadata. SELinux labels and other mandatory access controls may also affect access independently of ordinary permission bits.

## Practical lab

**Goal:** Build a private workspace and observe permission changes, masks and links without modifying system files. Run in an ordinary Bash shell. Each run creates a fresh directory.

```bash
lab=$(mktemp -d "$HOME/permissions-lab.XXXXXX")
cd "$lab" || exit
printf 'Practice report\n' > report.txt
chmod 640 report.txt
stat -c '%A %a %U %G %n' report.txt
chmod u=rw,g=,o= report.txt
stat -c '%a %n' report.txt
( umask 027; touch masked.txt; mkdir shared-demo )
stat -c '%a %n' masked.txt shared-demo
ln report.txt hard.txt
ln -s report.txt symbolic.txt
ls -li report.txt hard.txt symbolic.txt
mv report.txt renamed.txt
cat hard.txt
readlink symbolic.txt
ls -l symbolic.txt
```

| Checkpoint | Expected observation |
|---|---|
| First mode | `640` |
| Second mode | `600` |
| Masked file / directory | `640` / `750` under ordinary creation rules |
| Hard link | Same inode as original |
| Renamed original | Hard link still works; symbolic link is dangling |

Optional inspection: run `getfacl renamed.txt` and `lsattr renamed.txt` if available. Keep the workspace for revision or remove only the files you created when finished.

## Troubleshooting

| Symptom | What to inspect |
|---|---|
| Permission denied | `id`, `ls -l`, `namei -l PATH` and parent directory traversal |
| Unexpected new-file mode | `umask`, application-requested mode, parent default ACL |
| ACL grants access but operation fails | ACL mask, parent directories, mandatory access controls |
| Cannot remove a file | Parent permissions, sticky bit, attributes, read-only mount |
| Broken symlink | `readlink LINK`, target existence and relative path |
| Executable will not run | Execute bits, interpreter, mount options and security policy |
| Attribute command fails | Filesystem support and authorization |

Diagnose the cause before changing permissions. A permission error may be an intentional security boundary.

## Security best practices

- Apply least privilege and grant only the access needed for a task.
- Use groups or carefully scoped ACLs for collaboration rather than making files universally writable.
- Protect private files and directories with restrictive permissions appropriate to their purpose.
- Review special permission bits and ownership changes through authorized administrative processes.
- Avoid blanket recursive changes and do not disable security controls to resolve an unexplained error.
- Verify changes with `stat`, `ls -l` and `getfacl`; document the reason for administrative changes.

## Command cheat sheet

| Command | Purpose |
|---|---|
| `ls -l FILE` | Inspect mode and ownership |
| `ls -ld DIR` | Inspect directory itself |
| `stat FILE` | Inspect metadata |
| `id` | Show identity and groups |
| `chmod 640 FILE` | Set ordinary permission bits |
| `chown` | Manage ownership (see manual) |
| `chgrp GROUP FILE` | Set owning group |
| `umask -S` | Display symbolic creation mask |
| `getfacl FILE` | Inspect ACL |
| `setfacl` | Manage ACL entries |
| `ln FILE LINK` | Create hard link |
| `ln -s TARGET LINK` | Create symbolic link |
| `ls -li` | Display inode numbers |
| `readlink LINK` | Display symlink target |
| `lsattr FILE` | Inspect filesystem flags |
| `chattr` | Manage supported filesystem flags |
| `namei -l PATH` | Inspect path components |

## Interview questions

<details><summary>1. What does chmod 754 mean?</summary>

Owner: read/write/execute; group: read/execute; others: read.
</details>

<details><summary>2. What is the difference between chmod and chown?</summary>

chmod changes permission bits; chown changes ownership.
</details>

<details><summary>3. What does umask 027 normally produce?</summary>

A regular file with 640 and a directory with 750, assuming conventional requested modes and no inherited default ACL.
</details>

<details><summary>4. Why does a directory need execute permission?</summary>

It permits traversal and lookup of known entries, subject to other access checks.
</details>

<details><summary>5. What is the difference between SUID and SGID?</summary>

On eligible executables, SUID changes effective user identity and SGID changes effective group identity. SGID on directories also supports group inheritance.
</details>

<details><summary>6. Why is the sticky bit used on /tmp?</summary>

It limits who can remove or rename entries in a shared writable directory.
</details>

<details><summary>7. What is an ACL mask?</summary>

It limits effective permissions for named users, the owning group and named groups.
</details>

<details><summary>8. What happens when the original name of a hard-linked file is removed?</summary>

Other hard links continue to refer to the same inode and data.
</details>

<details><summary>9. Can a symbolic link cross filesystem boundaries?</summary>

Yes. A hard link cannot normally cross filesystem boundaries.
</details>

<details><summary>10. Why might a writable file still be impossible to delete?</summary>

Parent directory permissions, sticky bit, immutable attributes, read-only mounts or other security policies may prevent deletion.
</details>

## Presentation plan

| Time | Topic | Demonstration |
|---|---|---|
| 5 min | Permission model | Decode `ls -l` |
| 7 min | Symbolic and octal modes | Change a practice file to 640 |
| 5 min | Ownership and umask | Inspect owner/group and create masked files |
| 6 min | Special bits | Explain SUID, SGID and inspect `/tmp` |
| 5 min | ACLs | Interpret sample ACL and mask |
| 6 min | Links and attributes | Compare inode numbers and inspect attributes |
| 6 min | Lab and review | Check results and discuss interview questions |

**Total: 40 minutes.**

## Summary

Linux access control combines identity, ownership, mode bits and optional ACLs. Creation masks determine typical initial permissions, special bits support specific system and collaboration needs, links determine how names refer to files, and filesystem attributes can impose additional restrictions. Effective administration requires understanding all these layers and verifying changes rather than simply granting broader access.

## References

Consult the installed manuals for your distribution: `man chmod`, `man chown`, `man chgrp`, `man 2 umask`, `man 7 inode`, `man 5 acl`, `man getfacl`, `man setfacl`, `man ln`, `man 7 symlink`, `man chattr`, `man lsattr`.

Further reading: [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html) and [Linux manual pages](https://man7.org/linux/man-pages/).

---

**Next Module: [09 — Package Management](../1_Linux_System_Administration/09_Package_Management.md)**
