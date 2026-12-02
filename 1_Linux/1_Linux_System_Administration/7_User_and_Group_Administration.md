# Level 2: Linux System Administration

## Module 7 — User and Group Administration

![Level](https://img.shields.io/badge/Level-Intermediate-blue) ![Platform](https://img.shields.io/badge/Platform-Linux-lightgrey) ![Module](https://img.shields.io/badge/Module-07-blue)

> **Module objective:** Understand how Linux manages identities, group membership, authentication, account lifecycle, and administrative privileges.

---

## Table of Contents

1. [Root and regular users](#1-root-and-regular-users)
2. [User IDs and group IDs](#2-user-ids-and-group-ids)
3. [Creating and modifying users](#3-creating-and-modifying-users)
4. [Deleting users](#4-deleting-users)
5. [Group management](#5-group-management)
6. [Password management](#6-password-management)
7. [Password expiration policies](#7-password-expiration-policies)
8. [/etc/passwd](#8-etcpasswd)
9. [/etc/shadow](#9-etcshadow)
10. [/etc/group](#10-etcgroup)
11. [su and sudo](#11-su-and-sudo)
12. [Sudoers configuration](#12-sudoers-configuration)
13. [Hands-on lab](#13-hands-on-lab)
14. [Troubleshooting](#14-troubleshooting)
15. [Security best practices](#15-security-best-practices)
16. [Command cheat sheet](#16-command-cheat-sheet)
17. [Interview and revision questions](#17-interview-and-revision-questions)
18. [Summary and references](#18-summary-and-references)

## Learning outcomes

By the end of this module, you should be able to:

- Distinguish root, regular and service accounts.
- Explain UID, GID, primary groups and supplementary groups.
- Create, modify, disable and remove local accounts safely.
- Interpret Linux account databases and configure password aging.
- Explain privilege delegation using `su`, `sudo` and sudoers policies.
- Verify account configuration and troubleshoot common issues.

**Prerequisites:** Basic shell commands, filesystem navigation, file permissions and access to an authorized Linux virtual machine.

**Environment:** Examples target common GNU/Linux distributions using shadow-utils and sudo. Defaults vary between Ubuntu/Debian and RHEL-family systems. Commands beginning with `sudo` require existing authorization. All names and numeric IDs in sample output are illustrative. Use a disposable VM, not a production machine.

---

## 1. Root and regular users

Linux is a multi-user operating system. Each process runs under an identity that determines its access to files and system resources.

| Account type | Purpose | Typical privileges |
|---|---|---|
| Root | System administration | Broad system privileges; UID 0 |
| Regular user | Interactive work | Access granted by ownership, permissions and policy |
| System/service user | Running services | Restricted to resources required by the service |

Root can normally manage accounts, install packages and change system configuration. Regular users cannot perform privileged operations unless authorized. Service accounts often have a non-interactive shell such as `/usr/sbin/nologin`.

```bash
whoami           # Effective username
id               # UID, GID and group memberships
who              # Logged-in sessions
getent passwd root
```

Example output:

```text
uid=1000(alex) gid=1000(alex) groups=1000(alex),1001(developers)
```

> **Key takeaway:** Use a regular account for daily work and request only the administrative privileges needed for a task.

## 2. User IDs and group IDs

Linux uses numeric identifiers internally rather than relying on names alone.

| Identifier | Meaning |
|---|---|
| UID | User identifier |
| GID | Group identifier |
| Primary GID | Default group associated with a user account |
| Supplementary GIDs | Additional group memberships |

UID 0 identifies root. On many distributions, regular accounts begin at UID 1000, while lower IDs are reserved for system accounts. These ranges are configurable; consult `/etc/login.defs` and distribution policy. Some special accounts fall outside these ranges.

```bash
id alex
id -u alex       # UID
id -g alex       # Primary GID
id -Gn alex      # Group names
groups alex
ls -ln           # Numeric file owner and group IDs
```

```mermaid
flowchart TD
    U[User: alex] --> I[UID: 1000]
    U --> P[Primary group: alex]
    U --> S[Supplementary group: developers]
    P --> G[GID: 1000]
    S --> H[GID: 1001]
```

A new file normally inherits the process's effective group, although a setgid directory can cause inheritance from the directory instead. Changing a username does not automatically change its UID. Changing a UID can leave files outside the home directory associated with the old numeric ID.

## 3. Creating and modifying users

### Creating a user

`useradd` is a low-level account creation utility. On Debian-based systems, `adduser` is also commonly available as a higher-level interactive tool.

```bash
sudo useradd -m -s /bin/bash trainee
sudo passwd trainee
id trainee
getent passwd trainee
```

| Option | Purpose |
|---|---|
| `-m` | Create home directory |
| `-s SHELL` | Set login shell |
| `-c COMMENT` | Set descriptive information |
| `-u UID` | Specify an unused UID |
| `-g GROUP` | Set existing primary group |
| `-G GROUPS` | Set supplementary groups |
| `-d HOME` | Specify home directory path |

Account creation commonly updates `/etc/passwd`, `/etc/shadow` and group databases. Home directory creation may copy default files from `/etc/skel`.

### Modifying an existing user

```bash
sudo usermod -c "Training Account" trainee
sudo usermod -s /bin/bash trainee
sudo groupadd training
sudo usermod -aG training trainee
```

| Option | Purpose |
|---|---|
| `-l NEW_NAME` | Change login name |
| `-d HOME -m` | Change and move home directory |
| `-s SHELL` | Change login shell |
| `-g GROUP` | Change primary group |
| `-aG GROUPS` | Append supplementary groups |
| `-L` / `-U` | Lock / unlock password authentication |

> **Common mistake:** `usermod -G` without `-a` replaces the supplementary group list. Use `-aG` when adding membership without removing existing groups. Existing sessions may need a fresh login to obtain new memberships.

## 4. Deleting users

Account removal should follow an offboarding process: review active sessions, preserve required data, review scheduled jobs and access credentials, and obtain approval before deletion.

```bash
id trainee
sudo passwd -l trainee
```

Password locking is not complete account deactivation: SSH keys, existing sessions and other authentication methods may still work. Full offboarding requires reviewing those access paths separately.

| Command | Effect |
|---|---|
| `sudo userdel trainee` | Removes the local account; normally retains home files |
| `sudo userdel -r trainee` | Also requests removal of the home directory and mail spool |

These commands are alternatives, not sequential steps. The second is destructive. Use it only for an approved disposable account after confirming backups. Files elsewhere may remain owned by the old UID. A matching private group may also be removed depending on configuration.

Verify removal using `getent passwd trainee` (no matching entry is expected for a deleted local-only account).

## 5. Group management

Groups simplify shared resource access and reduce the need to configure permissions separately for every user.

```bash
sudo groupadd developers
sudo usermod -aG developers trainee
getent group developers
id trainee
```

| Command | Purpose |
|---|---|
| `groupadd NAME` | Create a group |
| `groupmod -n NEW OLD` | Rename a group |
| `groupmod -g GID NAME` | Change group ID |
| `gpasswd -a USER GROUP` | Add supplementary membership |
| `gpasswd -d USER GROUP` | Remove supplementary membership |
| `groupdel NAME` | Delete a group |

Administrative changes generally require `sudo`. A group used as a user's primary group cannot normally be deleted until that dependency is resolved. Review file ownership before changing or deleting GIDs.

### Shared directory example

In a disposable VM, with a newly created directory:

```bash
sudo mkdir /srv/training-share
sudo chgrp training /srv/training-share
sudo chmod 2770 /srv/training-share
ls -ld /srv/training-share
```

`2770` enables setgid inheritance on the directory, grants full directory access to owner and group, and denies access to others. Individual file write permissions still depend on the creating process's umask or default ACLs.

## 6. Password management

Linux commonly stores password hashes rather than plaintext passwords. PAM (Pluggable Authentication Modules) often controls authentication and password quality policy.

| Command | Purpose |
|---|---|
| `passwd` | Change your own password |
| `sudo passwd trainee` | Set a password for an authorized managed account |
| `sudo passwd -S trainee` | Display password status |
| `sudo passwd -l trainee` | Lock password authentication |
| `sudo passwd -u trainee` | Unlock password authentication when valid |
| `sudo passwd -e trainee` | Expire password immediately |

Typical `passwd -S` status values are `P` (usable password), `L` (locked) and `NP` (no password); exact output varies.

Use interactive password prompts. Never include real passwords in shell commands, screenshots, Git repositories or documentation. An expired password normally requires a change at the next supported login.

## 7. Password expiration policies

`chage` manages local shadow password aging information.

```bash
sudo chage -l trainee
```

| Option | Purpose |
|---|---|
| `-m DAYS` | Minimum days between password changes |
| `-M DAYS` | Maximum password age |
| `-W DAYS` | Warning period before expiration |
| `-I DAYS` | Inactivity period after password expiration |
| `-E DATE` | Account expiration date (YYYY-MM-DD) |
| `-d 0` | Require a password change at next supported login |

Example training policy:

```bash
sudo chage -m 1 -M 90 -W 14 -I 7 trainee
sudo chage -l trainee
```

```mermaid
flowchart LR
    A[Password changed: day 0] --> B[Warning starts: day 76]
    B --> C[Password expires: day 90]
    C --> D[Inactivity limit: day 97]
```

This example demonstrates aging mechanics, not a universal security recommendation. Modern password guidance generally discourages mandatory periodic changes without evidence of compromise. Follow organizational requirements and prefer strong unique passwords and MFA where available.

`/etc/login.defs` contains defaults such as `PASS_MAX_DAYS`, `PASS_MIN_DAYS` and `PASS_WARN_AGE`. Changes generally affect newly created accounts rather than automatically updating existing users. Password expiration and account expiration are separate concepts.

## 8. /etc/passwd

This generally readable file stores local user identity information. It contains seven colon-separated fields.

```text
trainee:x:1002:1002:Training Account:/home/trainee:/bin/bash
```

| Position | Example | Meaning |
|---|---|---|
| 1 | trainee | Login name |
| 2 | x | Password hash stored separately, normally in shadow |
| 3 | 1002 | UID |
| 4 | 1002 | Primary GID |
| 5 | Training Account | GECOS/comment |
| 6 | /home/trainee | Home directory |
| 7 | /bin/bash | Login shell |

```bash
getent passwd trainee
cut -d: -f1 /etc/passwd
```

`getent` consults configured Name Service Switch (NSS) sources, which may include directory services as well as local files. Prefer account management utilities over manual file edits.

## 9. /etc/shadow

This restricted file stores local password hashes and aging metadata. It contains nine colon-separated fields. The following is a fabricated, nonfunctional teaching record, not a real password hash.

```text
trainee:!REDACTED:20000:1:90:14:7::
```

| Position | Example | Meaning |
|---|---|---|
| 1 | trainee | Login name |
| 2 | !REDACTED | Password hash or lock marker |
| 3 | 20000 | Last password change, days since Unix epoch |
| 4 | 1 | Minimum password age |
| 5 | 90 | Maximum password age |
| 6 | 14 | Warning days |
| 7 | 7 | Inactivity days after password expiry |
| 8 | empty | Account expiration date, days since Unix epoch |
| 9 | empty | Reserved field |

A leading `!` commonly indicates locked password authentication; `*` is also commonly used for accounts without a usable password hash. Empty password fields require careful handling because authentication policy determines whether passwordless login is permitted.

Use `sudo passwd -S trainee` and `sudo chage -l trainee` to inspect relevant status without exposing password hashes. Never publish actual shadow contents or loosen its permissions.

## 10. /etc/group

This file stores local group definitions with four colon-separated fields.

```text
developers:x:1003:trainee,alex
```

| Position | Example | Meaning |
|---|---|---|
| 1 | developers | Group name |
| 2 | x | Group password placeholder |
| 3 | 1003 | GID |
| 4 | trainee,alex | Explicit member list |

```bash
getent group developers
id trainee
```

Primary membership is recorded by the GID in the user's passwd record and need not appear in the explicit group member list. `/etc/gshadow` may hold protected group administration information.

### Relationship between account files

```mermaid
flowchart LR
    P["/etc/passwd: identity"] -->|Username| S["/etc/shadow: authentication and aging"]
    P -->|Primary GID| G["/etc/group: group definitions"]
    G -->|Member names| P
```

## 11. su and sudo

Both utilities can execute commands under another identity, but their authentication and authorization models differ.

| Feature | `su` | `sudo` |
|---|---|---|
| Main purpose | Switch user identity | Execute authorized commands as another user |
| Authentication | Usually target user's password | Usually invoking user's password |
| Authorization | PAM and system policy | Sudo policy and PAM |
| Scope | Often an interactive shell | Individual commands or authorized shells |
| Audit | Depends on system configuration | Command logging commonly available |

Authentication behavior is configurable, so these are typical defaults, not guarantees.

```bash
su - trainee        # Start target user's login shell, if authorized
whoami
exit                # Return to previous shell
sudo -l             # List your authorized sudo privileges
```

`su -` without a username targets root by default; root password authentication may be disabled on some distributions. `sudo` does not grant privileges automatically: the policy must already authorize the caller.

## 12. Sudoers configuration

The sudoers policy commonly resides in `/etc/sudoers`, with additional rules in `/etc/sudoers.d/` when included by the main policy. It defines who may run which commands, on which hosts and as which identities.

General rule structure:

```text
USER_OR_GROUP HOST = (RUNAS_USER:RUNAS_GROUP) COMMANDS
```

Conceptual example: a support group may be authorized to run a specific administrative operation, rather than receiving unrestricted administrative access. Command paths, arguments, environment handling and executable behavior all matter; even a seemingly narrow rule can unintentionally grant broader access.

| Element | Meaning |
|---|---|
| User name | Individual policy subject |
| `%group` | Group policy subject |
| Host | Host or host alias to which rule applies |
| Runas | Permitted target identity |
| Commands | Permitted executable paths and optional arguments |
| `NOPASSWD` | Authentication exemption for matching commands; use with caution |

Ubuntu/Debian commonly use a `sudo` administrative group; RHEL-family distributions commonly use `wheel`. Actual privileges depend on installed policy, not group names alone.

### Safe policy inspection and validation

```bash
sudo -l              # Inspect your current authorization
sudo visudo -c       # Validate installed sudoers syntax, if authorized
man sudoers          # Read the local policy reference
man visudo
```

Administrators should use `visudo` for policy changes because it provides locking and syntax validation. Syntax validation does not establish that a policy is secure. Avoid broad grants, unnecessary password exemptions and commands that can launch shells or modify privileged files. Have a qualified administrator review proposed changes and retain an approved recovery path.

---

## 13. Hands-on lab

**Scenario:** Create a temporary training account, assign it to a project group, configure password aging and verify the result.

Use an authorized disposable VM. Check that the names `module7lab` and `module7team` are unused before proceeding. Stop if any command fails; do not reuse an existing account.

```bash
getent passwd module7lab
getent group module7team
```

No matching entries should appear.

```bash
# Step 1: Create the project group and user
sudo groupadd module7team
sudo useradd -m -s /bin/bash module7lab
sudo passwd module7lab

# Step 2: Assign supplementary membership
sudo usermod -aG module7team module7lab

# Step 3: Configure a demonstration aging policy
sudo chage -m 1 -M 90 -W 14 module7lab

# Step 4: Verify configuration
id module7lab
getent passwd module7lab
getent group module7team
sudo passwd -S module7lab
sudo chage -l module7lab
```

Expected results:

- The account has a unique UID, home directory and Bash shell.
- The supplementary group list includes `module7team`.
- Maximum password age is 90 days and warning period is 14 days.

### Cleanup

After checking that the account is disposable and has no required files or active sessions:

```bash
sudo userdel -r module7lab
sudo groupdel module7team
```

If a deletion fails, investigate the dependency rather than forcing removal. Verify with `getent passwd module7lab` and `getent group module7team`.

## 14. Troubleshooting

| Symptom | Likely cause | Diagnostic or response |
|---|---|---|
| User not found | Typo or NSS issue | `getent passwd USER` |
| Group membership missing | Old session or incorrect assignment | `id USER`; start a fresh login |
| Permission denied | Ownership, mode, ACL or security policy | `id`, `ls -ld PATH`, `getfacl PATH` if installed |
| Password login fails | Locked/expired password or PAM policy | Authorized `passwd -S` and `chage -l` |
| Account cannot be deleted | Active processes or sessions | Review sessions and arrange safe offboarding |
| Group cannot be deleted | Primary group dependency | Review users' primary GIDs |
| Sudo command rejected | Policy does not authorize it | `sudo -l`; contact administrator |
| Sudoers syntax issue | Invalid configuration | Authorized `visudo -c`; follow recovery procedure |

## 15. Security best practices

- Apply least privilege and use separate administrative identities where appropriate.
- Use unique accounts rather than shared root credentials.
- Grant access through reviewed groups and narrowly scoped policies.
- Use strong unique passwords and MFA where supported.
- Protect password hashes, private keys and account databases.
- Review inactive accounts, group memberships and privilege grants regularly.
- Preserve logs and required files during offboarding.
- Use approved account management utilities and validate policy changes.
- Test administrative changes in a VM before deploying them.

## 16. Command cheat sheet

| Command | Function |
|---|---|
| `whoami` | Show effective username |
| `id USER` | Show identity and group IDs |
| `groups USER` | List group memberships |
| `getent passwd USER` | Retrieve account record |
| `getent group GROUP` | Retrieve group record |
| `useradd -m USER` | Create account and home |
| `usermod -aG GROUP USER` | Append group membership |
| `userdel USER` | Remove account |
| `groupadd GROUP` | Create group |
| `groupmod -n NEW OLD` | Rename group |
| `groupdel GROUP` | Remove group |
| `gpasswd -d USER GROUP` | Remove supplementary membership |
| `passwd` | Change own password |
| `passwd -S USER` | Inspect password status |
| `chage -l USER` | Inspect aging policy |
| `su - USER` | Switch to login shell |
| `sudo -l` | List authorized privileges |
| `visudo -c` | Validate sudoers syntax |

Administrative operations require appropriate authorization; placeholders must be replaced with actual approved account or group names.

## 17. Interview and revision questions

<details>
<summary>1. What is the UID of root?</summary>

UID 0.
</details>

<details>
<summary>2. What is the difference between UID and GID?</summary>

UID identifies a user; GID identifies a group.
</details>

<details>
<summary>3. What is the difference between primary and supplementary groups?</summary>

A primary group is associated with the account's default group identity. Supplementary groups provide additional group-based access.
</details>

<details>
<summary>4. Why use usermod -aG instead of -G?</summary>

The append option preserves existing supplementary memberships.
</details>

<details>
<summary>5. Why is /etc/shadow restricted?</summary>

It contains sensitive password hashes and aging information.
</details>

<details>
<summary>6. Does locking a password disable all account access?</summary>

No. Other authentication methods and existing sessions may remain usable.
</details>

<details>
<summary>7. How do password expiration and account expiration differ?</summary>

Password expiration normally requires a password change; account expiration restricts account use according to authentication policy.
</details>

<details>
<summary>8. How do su and sudo differ?</summary>

su switches identity, often to an interactive shell. sudo runs commands according to delegated authorization policy.
</details>

<details>
<summary>9. Why use visudo?</summary>

It provides configuration locking and syntax checking for sudoers edits.
</details>

<details>
<summary>10. Why might a new group membership not work immediately?</summary>

Existing processes retain their group credentials; a fresh login is commonly needed.
</details>

## 18. Summary and references

### Presentation recap

| Concept | Remember |
|---|---|
| Identity | UID identifies users; GID identifies groups |
| Account lifecycle | Create, modify, review, disable and remove |
| Authentication | Protect password hashes and manage aging |
| Authorization | Use groups and least privilege |
| Administrative access | Understand su, sudo and reviewed sudoers policy |

### Suggested presentation flow

| Segment | Time |
|---|---:|
| Users, UID and GID | 5 min |
| Account and group lifecycle | 10 min |
| Passwords and account databases | 10 min |
| Administrative privileges | 5 min |
| Lab demonstration and questions | 10 min |
| **Total** | **40 min** |

### Further reading

Local manual pages are the best reference for the installed versions of these utilities:

```bash
man useradd
man usermod
man userdel
man groupadd
man passwd
man chage
man 5 passwd
man 5 shadow
man 5 group
man 5 login.defs
man su
man sudo
man sudoers
man visudo
```

Online reference starting points:

- [Linux manual pages](https://man7.org/linux/man-pages/)
- [Sudo documentation](https://www.sudo.ws/docs/)
- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)

---

**End of Module 7 — User and Group Administration**

*Level 2 | Linux System Administration*
