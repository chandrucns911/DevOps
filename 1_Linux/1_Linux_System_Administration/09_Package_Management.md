# Module 9 — Package Management

![Level](https://img.shields.io/badge/Level-Intermediate-blue) ![Platform](https://img.shields.io/badge/Platform-Linux-lightgrey) ![Module](https://img.shields.io/badge/Module-09-blue)

> **Objective:** Understand how Linux software is distributed, installed, updated, verified and removed using native package managers, universal packaging systems and source builds.

**Prerequisites:** Basic shell commands, filesystem navigation and an understanding of users and permissions.

**Practice environment:** An authorized, disposable Linux virtual machine. Commands requiring `sudo` must be run only with permission. Review proposed changes before confirming them. Examples use common Ubuntu/Debian and Fedora/RHEL-family conventions; availability varies by release.

## Table of contents

1. [Software repositories](#1-software-repositories)
2. [Installing and removing packages](#2-installing-and-removing-packages)
3. [APT package manager](#3-apt-package-manager)
4. [DPKG package management](#4-dpkg-package-management)
5. [RPM package management](#5-rpm-package-management)
6. [DNF and YUM](#6-dnf-and-yum)
7. [Package dependencies](#7-package-dependencies)
8. [System updates](#8-system-updates)
9. [Snap and Flatpak](#9-snap-and-flatpak)
10. [Compiling software from source](#10-compiling-software-from-source)
11. [Practical lab](#11-practical-lab)
12. [Troubleshooting](#12-troubleshooting)
13. [Security best practices](#13-security-best-practices)
14. [Command cheat sheet](#14-command-cheat-sheet)
15. [Interview questions](#15-interview-questions)
16. [Presentation plan](#16-presentation-plan)
17. [Summary and references](#17-summary-and-references)

---

## 1. Software repositories

A **software package** is a distributable unit containing software files and metadata such as its name, version, architecture and dependencies. A **repository** is an organized collection of packages and metadata made available to package managers.

Package managers use repository metadata to discover versions, resolve dependencies and obtain packages. Trusted signing keys help authenticate repository metadata or packages, depending on the ecosystem. A valid signature does not guarantee that software is free from vulnerabilities.

```mermaid
flowchart TD
    A[User requests software] --> B[Package manager]
    B --> C[Configured repositories]
    C --> D[Metadata and trust verification]
    D --> E[Dependency resolution]
    E --> F[Download and install packages]
    F --> G[Local package database]
```

| Repository type | Purpose |
| --- | --- |
| Official | Distribution-maintained software |
| Updates | Bug fixes and newer supported builds |
| Security | Security fixes; organization varies by distribution |
| Third-party | Software maintained by external publishers |
| Local | Packages hosted within an organization or lab |

### Distribution families

| Distribution | Package format | High-level manager | Low-level manager |
| --- | --- | --- | --- |
| Debian, Ubuntu | `.deb` | APT | dpkg |
| Fedora, RHEL, Rocky Linux, AlmaLinux | `.rpm` | DNF / YUM | RPM |

### Repository configuration

| Family | Typical configuration paths |
| --- | --- |
| Debian / Ubuntu | `/etc/apt/sources.list`, `/etc/apt/sources.list.d/` (`.list` or `.sources`) |
| Fedora / RHEL | `/etc/yum.repos.d/*.repo`, `/etc/dnf/dnf.conf` |

Read-only inspection:

```bash
cat /etc/os-release
apt-cache policy          # Debian family
dnf repolist             # RPM family
```

Use commands appropriate to your distribution. Avoid adding unknown repositories or disabling signature verification.

## 2. Installing and removing packages

Installation is a transaction: the manager selects packages, checks requirements, retrieves files, performs installation and records package state. Removal reverses the managed installation, but user-created files and some configuration may remain.

| Operation | Debian / Ubuntu | Fedora / RHEL |
| --- | --- | --- |
| Search | `apt search tree` | `dnf search tree` |
| Inspect | `apt show tree` | `dnf info tree` |
| Install | `sudo apt install tree` | `sudo dnf install tree` |
| Remove | `sudo apt remove tree` | `sudo dnf remove tree` |
| Verify installed | `dpkg -s tree` | `rpm -q tree` |

`tree` is a small utility that displays directory hierarchies. It is used throughout this module as an illustrative package; it may not be available in every configured repository.

**Before removing software:** inspect the transaction summary, check whether other packages will be removed, and avoid removing essential system components. Do not assume that reinstalling restores personal data.

## 3. APT package manager

APT (Advanced Package Tool) is the high-level package management system used by Debian and Ubuntu. It retrieves packages and resolves dependencies, using dpkg for low-level package operations.

```bash
sudo apt update           # Refresh repository metadata
apt search tree           # Search package names and descriptions
apt show tree             # Display package details
sudo apt install tree     # Install package and required dependencies
apt list --installed      # List installed packages
apt list --upgradable     # List available upgrades
```

### Removing packages

```bash
sudo apt remove tree      # Remove package; may retain managed configuration
sudo apt purge tree       # Also remove package-managed configuration
apt -s autoremove         # Preview removal of unneeded automatic dependencies
```

`purge` does not guarantee removal of files created in users' home directories. Review the autoremove preview before deciding whether to proceed.

### APT versus apt-get

| Command | Typical use |
| --- | --- |
| `apt` | Interactive administration with human-friendly output |
| `apt-get` | Established interface commonly used in scripts |
| `apt-cache` | Query cached metadata and package policies |

```bash
apt-cache policy tree     # Installed version, candidate and origins
apt-cache depends tree    # Declared dependency relationships
apt -s install tree       # Simulate an installation
```

**Key distinction:** `apt update` refreshes metadata; it does not install software updates.

## 4. DPKG package management

`dpkg` manages Debian-format packages and the local package database. Unlike APT, it does not automatically retrieve missing dependencies from repositories.

| Command | Description |
| --- | --- |
| `dpkg -l` | List package states |
| `dpkg -s tree` | Show installed package status |
| `dpkg -L tree` | List files belonging to an installed package |
| `dpkg -S /usr/bin/tree` | Identify the package owning a path |
| `dpkg -I ./example.deb` | Inspect a local package's metadata |
| `dpkg -c ./example.deb` | List files inside a local package |
| `sudo dpkg -i ./example.deb` | Install a trusted local package |
| `sudo dpkg -r tree` | Remove an installed package |

The local file `example.deb` is a placeholder, not a supplied download. For trusted local packages, `sudo apt install ./example.deb` is often preferable because APT can resolve dependencies from configured repositories.

The dpkg status database is typically `/var/lib/dpkg/status`. Do not edit it manually.

## 5. RPM package management

RPM (RPM Package Manager) handles `.rpm` packages and the installed-package database. DNF provides repository access and dependency resolution above RPM.

```bash
rpm -qa                   # List installed packages
rpm -q tree               # Query an installed package
rpm -qi tree              # Display installed package information
rpm -ql tree              # List package files
rpm -qf /usr/bin/tree      # Identify file owner package
rpm -V tree               # Verify installed files against RPM metadata
```

### Local RPM files

| Command | Purpose |
| --- | --- |
| `rpm -qip ./example.rpm` | Inspect package metadata |
| `rpm -qlp ./example.rpm` | List packaged files |
| `rpm -K ./example.rpm` | Check digests and available signatures |
| `sudo rpm -i ./example.rpm` | Install a trusted local RPM |
| `sudo rpm -U ./example.rpm` | Upgrade or install a trusted local RPM |
| `sudo rpm -e tree` | Remove a package |

Prefer `sudo dnf install ./example.rpm` for local installation when dependencies must be resolved. Inspect verification results and ensure the signing key belongs to the expected publisher. RPM verification differences can reflect legitimate configuration changes; investigate rather than assuming compromise.

## 6. DNF and YUM

DNF is a high-level package manager used in modern Fedora and RHEL-family distributions. YUM is the historical high-level RPM manager; on many modern systems `yum` is a compatibility interface to DNF. DNF versions and supported options vary by release.

```bash
dnf repolist             # List enabled repositories
dnf search tree          # Search repositories
dnf info tree            # Show package information
sudo dnf install tree     # Install software
dnf list --installed     # List installed software
sudo dnf remove tree      # Remove software
dnf history              # Inspect transaction history
```

| Task | DNF | Traditional YUM |
| --- | --- | --- |
| Install | `dnf install tree` | `yum install tree` |
| Remove | `dnf remove tree` | `yum remove tree` |
| Update | `dnf upgrade` | `yum update` |
| Repository list | `dnf repolist` | `yum repolist` |

Installation, removal and updates generally require administrative authorization. History is useful for auditing, but transaction reversal is not a substitute for backups and may be limited by package availability or manager version.

## 7. Package dependencies

A dependency is software or a capability required by another package. Dependencies may include shared libraries, runtimes or other utilities.

```mermaid
flowchart TD
    A[Application] --> B[Runtime library]
    A --> C[Utility package]
    B --> D[Common library]
    C --> D
```

This is an illustrative dependency graph, not the actual dependency list of `tree`.

| Relationship | Meaning |
| --- | --- |
| Required dependency | Needed to satisfy package requirements |
| Recommended / weak dependency | Optional functionality commonly installed by default |
| Conflict | Packages or versions cannot coexist under declared rules |
| Virtual capability | A requirement that one or more packages can provide |

```bash
apt-cache depends tree
apt-cache rdepends tree
apt -s install tree
rpm -qR tree             # Requirements of installed RPM package
dnf repoquery --requires tree  # Availability depends on DNF version/plugins
```

High-level managers choose compatible packages from available repositories. Low-level managers can check requirements but do not automatically download missing dependencies. Avoid forcing installations or bypassing dependency checks: doing so can leave applications unusable.

## 8. System updates

Updates deliver security fixes, bug fixes and supported improvements. Distribution release upgrades are separate operations from routine package updates.

### Debian / Ubuntu

```bash
sudo apt update
apt list --upgradable
apt -s upgrade
sudo apt upgrade
```

`apt full-upgrade` may remove installed packages to resolve changes; carefully review its proposed transaction before using it.

### Fedora / RHEL

```bash
dnf check-update
sudo dnf upgrade
```

`dnf check-update` can return exit status 100 when updates are available; this is not necessarily an error.

### Maintenance workflow

```mermaid
flowchart TD
    A[Review advisories and backups] --> B[Refresh or check metadata]
    B --> C[Review proposed updates]
    C --> D[Apply authorized updates]
    D --> E[Verify services and package state]
    E --> F[Schedule reboot if required]
```

On production systems, coordinate maintenance windows, test changes in staging and confirm recovery plans. Kernel and critical library updates may require rebooting or restarting affected services. Do not assume every update requires a reboot.

## 9. Snap and Flatpak

Snap and Flatpak distribute applications across multiple Linux distributions. They use different runtime, confinement and update models from traditional system packages.

| Feature | Native APT / DNF | Snap | Flatpak |
| --- | --- | --- | --- |
| Typical scope | System and applications | Applications and services | Primarily desktop applications |
| Distribution | Distribution repositories | Snap Store by default | Configured remotes, e.g. Flathub |
| Dependencies | Shared system packages | Bundled content and bases | Shared runtimes and bundled libraries |
| Isolation | Not inherent to packaging | Confinement varies by snap and system | Sandbox with configurable permissions |
| Updates | Package manager | Normally automatic refresh | Manual or desktop-managed updates |

### Snap

```bash
snap version
snap find hello-world
snap info hello-world
sudo snap install hello-world
snap list
snap run hello-world
sudo snap refresh hello-world
sudo snap remove hello-world
```

These examples require snapd and access to its configured store. Review publisher and confinement information before installing.

### Flatpak

```bash
flatpak --version
flatpak remotes
flatpak search GIMP
flatpak list
flatpak info --show-permissions org.gimp.GIMP
```

Example lifecycle, assuming a trusted Flathub remote is already configured for the current user:

```bash
flatpak install --user flathub org.gimp.GIMP
flatpak run org.gimp.GIMP
flatpak update --user org.gimp.GIMP
flatpak uninstall --user org.gimp.GIMP
```

A desktop environment is needed to use graphical applications normally. Sandboxing is not absolute: permissions and confinement affect the actual protection provided.

## 10. Compiling software from source

Source code is the human-readable implementation of software. Compilation transforms source into executable code. A build system coordinates compilation, linking and related steps.

| Build tool | Role |
| --- | --- |
| GCC / Clang | Compilers |
| Make | Executes build rules |
| CMake | Generates or configures build systems |
| Meson / Ninja | Common modern build tools |
| Autoconf | Generates configuration scripts |

### Safe local compilation example

Use an ordinary account in a dedicated practice directory. A C compiler must already be installed. On authorized Debian-family lab machines the `build-essential` package provides common build tools; on Fedora-family machines `gcc` and `make` are common starting points.

Create a file named `hello.c` containing:

```c
#include <stdio.h>

int main(void) {
    puts("Hello, Linux package management!");
    return 0;
}
```

Compile and execute your own program:

```bash
gcc -Wall -Wextra hello.c -o hello
./hello
```

Expected output:

```text
Hello, Linux package management!
```

### Typical project build workflow

1. Obtain source from a trusted upstream release and verify its integrity.
2. Read the project's README and build instructions.
3. Install required build dependencies from trusted repositories.
4. Configure the build and compile as an ordinary user.
5. Run the project's tests and inspect the resulting artifacts.
6. Prefer a managed package or a user-local installation when appropriate.

For a trusted Autotools project, the conventional sequence may be `./configure --prefix="$HOME/.local"`, `make`, `make check` (if supported), and `make install`. Not every project supports these commands. Build scripts execute code, so review provenance before running them. Avoid running arbitrary build scripts as root.

| Native package | Source build |
| --- | --- |
| Managed updates and dependency tracking | More control over build options |
| Easier inventory and removal | May require manual tracking and updates |
| Distribution-tested integration | Requires independent compatibility testing |

---

## 11. Practical lab

**Goal:** Inspect repositories, install a small package, identify its files, and remove it safely.

### Task A — Identify your system

```bash
cat /etc/os-release
command -v apt dnf rpm dpkg
```

Choose only the commands for your distribution. Record whether `tree` is already installed before proceeding.

### Task B — Debian-family path

```bash
sudo apt update
apt show tree
apt -s install tree
sudo apt install tree
tree --version
dpkg -s tree
dpkg -L tree
```

### Task C — RPM-family path

```bash
dnf repolist
dnf info tree
sudo dnf install tree
tree --version
rpm -q tree
rpm -ql tree
```

### Task D — Clean up

If you installed `tree` solely for this exercise, use `sudo apt remove tree` or `sudo dnf remove tree`, as appropriate. Review the transaction before confirming. Leave pre-existing software installed.

### Task E — Source compilation

Complete the local C example in Section 10 and explain why the generated executable is not automatically registered in the system package database.

**Success criteria:** You can identify your package ecosystem, distinguish metadata refresh from upgrade, inspect package ownership, explain dependency resolution and verify installation state.

## 12. Troubleshooting

| Symptom | Likely cause | Safe first response |
| --- | --- | --- |
| Unable to locate package | Stale metadata or missing repository | Check package spelling, repository configuration and metadata |
| Package manager lock | Another package transaction is active | Wait for it to finish; do not delete lock files |
| Unmet dependencies | Conflicting versions or incomplete transaction | Inspect package policies and proposed repairs |
| Signature verification failure | Untrusted key, incorrect clock or repository issue | Verify time and official repository/key instructions |
| No space left | Full filesystem or inode exhaustion | Inspect `df -h` and `df -i` |
| Download failure | DNS, network or mirror problem | Check connectivity and repository status |
| Build failure | Missing tools, headers or incompatible source | Read the first compiler error and upstream requirements |

Diagnostic examples:

```bash
apt-cache policy tree
apt -s --fix-broken install
dpkg --audit
dnf repolist
rpm -q tree
df -h
df -i
```

The APT repair command above is a simulation. Actual repair operations can install or remove packages and should be reviewed by an authorized administrator.

## 13. Security best practices

- Prefer official, supported repositories and verify third-party publisher identity.
- Keep security updates current and use supported distribution releases.
- Never bypass signature or dependency checks merely to complete an installation.
- Use least privilege and review transaction summaries.
- Avoid executing unreviewed scripts downloaded from the internet.
- Maintain backups and a recovery plan before major changes.
- Review installed software periodically and remove unused packages carefully.
- Verify application permissions and sandbox settings for universal packages.

## 14. Command cheat sheet

| Operation | APT / dpkg | DNF / RPM |
| --- | --- | --- |
| Repository inspection | `apt-cache policy` | `dnf repolist` |
| Refresh/check | `sudo apt update` | `dnf check-update` |
| Search | `apt search NAME` | `dnf search NAME` |
| Information | `apt show NAME` | `dnf info NAME` |
| Install | `sudo apt install NAME` | `sudo dnf install NAME` |
| Remove | `sudo apt remove NAME` | `sudo dnf remove NAME` |
| Upgrade | `sudo apt upgrade` | `sudo dnf upgrade` |
| Installed status | `dpkg -s NAME` | `rpm -q NAME` |
| Package files | `dpkg -L NAME` | `rpm -ql NAME` |
| File ownership | `dpkg -S PATH` | `rpm -qf PATH` |
| Local package | `sudo apt install ./FILE.deb` | `sudo dnf install ./FILE.rpm` |

`NAME`, `PATH` and `FILE` are placeholders. Note that DNF's check-update operation is not an exact equivalent of APT's metadata refresh.

## 15. Interview questions

<details><summary>1. What is a package manager?</summary>

A tool that manages software installation, removal, updates and package metadata; high-level managers also resolve dependencies.
</details>

<details><summary>2. What is the difference between APT and dpkg?</summary>

APT works with repositories and resolves dependencies. dpkg performs low-level Debian package operations.
</details>

<details><summary>3. What is the difference between RPM and DNF?</summary>

RPM manages individual RPM packages and the local database; DNF handles repositories and dependency-aware transactions.
</details>

<details><summary>4. Does apt update upgrade installed packages?</summary>

No. It refreshes repository metadata. apt upgrade installs eligible upgrades.
</details>

<details><summary>5. How do remove and purge differ?</summary>

APT remove can retain package-managed configuration; purge removes that configuration as well, but not necessarily user data.
</details>

<details><summary>6. What is a dependency?</summary>

A package or capability needed to satisfy another package's requirements.
</details>

<details><summary>7. How do you identify the package owning a file?</summary>

Use dpkg -S PATH on Debian-family systems or rpm -qf PATH on RPM-family systems.
</details>

<details><summary>8. How are YUM and DNF related?</summary>

DNF succeeds traditional YUM; many modern distributions expose yum as a compatibility command.
</details>

<details><summary>9. Why use Flatpak or Snap?</summary>

They offer cross-distribution application delivery with their own runtime and isolation models. Actual permissions and update behavior vary.
</details>

<details><summary>10. What is a disadvantage of installing from source?</summary>

Software may not be tracked by the system package manager, making upgrades, dependency tracking and removal more difficult.
</details>

## 16. Presentation plan

Suggested duration: **40 minutes**.

| Time | Topic | Teaching activity |
| --- | --- | --- |
| 0–5 min | Repositories and package lifecycle | Explain the workflow diagram |
| 5–13 min | APT and dpkg | Demonstrate search, simulation and file listing |
| 13–21 min | RPM, DNF and YUM | Compare commands and package formats |
| 21–27 min | Dependencies and updates | Explain the dependency graph and maintenance workflow |
| 27–32 min | Snap and Flatpak | Compare application delivery models |
| 32–37 min | Source compilation | Build and run the local hello program |
| 37–40 min | Review | Ask interview questions and recap |

## 17. Summary and references

The central principle of package management is to maintain software through trusted, dependency-aware and auditable workflows. Use APT on Debian-family systems and DNF on modern RPM-family systems for routine administration. Understand dpkg and RPM for inspection and low-level operations. Treat universal packaging and source builds as complementary approaches rather than automatic replacements for native system packages.

### Further reading

- [Debian Reference — Package management](https://www.debian.org/doc/manuals/debian-reference/ch02.en.html)
- [Ubuntu Server — Package management](https://documentation.ubuntu.com/server/how-to/software/package-management/)
- [RPM documentation](https://rpm.org/docs/)
- [DNF documentation](https://dnf.readthedocs.io/)
- [Snap documentation](https://snapcraft.io/docs)
- [Flatpak documentation](https://docs.flatpak.org/)
- [GNU Make manual](https://www.gnu.org/software/make/manual/)
- Local manual pages: `man apt`, `man dpkg`, `man rpm`, `man dnf`, `man make`.

**Documentation note:** Commands are illustrative and have not been tested against a live target distribution. Consult the installed tool's manual for release-specific behavior. External reference links have not been checked live.

---

**Next Module: [10 — Process Management](../1_Linux_System_Administration/10_Process_Management.md)**