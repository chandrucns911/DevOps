# Module 01 — Introduction to Linux

> **Linux Fundamentals | Beginner Level | Theory and Practical Learning**

![Level](https://img.shields.io/badge/Level-Beginner-blue) ![Module](https://img.shields.io/badge/Module-01-informational) ![Topic](https://img.shields.io/badge/Topic-Linux-FCC624)

Linux powers servers, cloud infrastructure, supercomputers, embedded devices and many developer environments. This module introduces the foundations needed to understand Linux and begin working confidently with it.

## Table of contents

1. [Learning objectives](#learning-objectives)
2. [History and evolution of Linux](#1-history-and-evolution-of-linux)
3. [Unix vs Linux vs Windows](#2-unix-vs-linux-vs-windows)
4. [Open-source software and licensing](#3-open-source-software-and-licensing)
5. [Linux architecture](#4-linux-architecture)
6. [Kernel, shell and terminal](#5-kernel-shell-and-terminal)
7. [Linux distributions](#6-linux-distributions)
8. [Popular Linux distributions](#7-popular-linux-distributions)
9. [Linux career opportunities](#8-linux-career-opportunities)
10. [Hands-on lab](#hands-on-lab)
11. [Interview questions](#interview-questions)
12. [Knowledge assessment](#knowledge-assessment)
13. [Module summary](#module-summary)
14. [References](#references)

## Learning objectives

By the end of this module, learners should be able to:

- Explain the origins of Unix, GNU and Linux.
- Compare Linux, Unix and Windows.
- Understand open-source principles and common licenses.
- Describe Linux architecture and the responsibilities of the kernel.
- Distinguish a shell from a terminal.
- Identify major Linux distributions and their use cases.
- Execute basic read-only Linux commands.
- Identify career paths that require Linux skills.

**Prerequisites:** Basic computer knowledge. No previous Linux experience is required.

---

## 1. History and evolution of Linux

Linux is an open-source, Unix-like operating system kernel. In everyday usage, Linux also refers to complete operating systems built around that kernel, commonly combined with GNU tools and other software.

| Year | Milestone | Significance |
| --- | --- | --- |
| 1969 | Unix development begins at Bell Labs | Introduces influential operating system concepts |
| 1973 | Unix is rewritten largely in C | Improves portability across hardware |
| 1983 | Richard Stallman announces the GNU Project | Aims to create a free Unix-like operating system |
| 1991 | Linus Torvalds announces Linux | Begins development of the Linux kernel |
| 1992 | Linux adopts GNU GPL version 2 | Enables redistribution and collaborative development under the license |
| 1993 | Debian project begins | Establishes a community-driven distribution |
| 2004 | Ubuntu is first released | Makes Linux more accessible to many desktop users |
| 2010s onward | Cloud, containers and modern infrastructure expand | Linux becomes a foundational platform for many workloads |

### Why Linux matters

Linux is valued for flexibility, automation, portability, community collaboration and its extensive software ecosystem. It is widely used in web hosting, networking, cloud computing, Android (which uses the Linux kernel), scientific computing and embedded systems.

**Presentation takeaway:** Unix inspired Linux; GNU supplied many important user-space tools; Linux supplied the kernel. Together with other software, these form many modern Linux distributions.

---

## 2. Unix vs Linux vs Windows

Unix is a family and standards-based trademark associated with operating systems originating from the original Unix. Linux is independently developed and Unix-like. Windows is Microsoft's operating system family, with modern versions based on Windows NT.

| Feature | Unix | Linux | Windows |
| --- | --- | --- | --- |
| Origin | Bell Labs | Linus Torvalds and contributors | Microsoft |
| Licensing | Varies by implementation | Kernel is GPL-2.0-only; other components vary | Primarily proprietary |
| Examples | AIX, HP-UX, certified Unix systems | Ubuntu, Debian, RHEL | Windows 11, Windows Server |
| Kernel | Varies by system | Modular monolithic kernel | NT hybrid kernel |
| Interfaces | CLI and GUI, depending on system | CLI and GUI | GUI and CLI |
| Software installation | System-specific tools | Distribution package managers | Installers, Microsoft Store, winget and others |
| Typical uses | Enterprise and specialized systems | Servers, cloud, desktops, embedded devices | Desktops, enterprise and servers |
| File paths | `/home/user` (example) | `/home/user` | `C:\Users\user` |

Linux is not simply a free copy of Unix. It implements many Unix-like concepts but has its own kernel and development history. All three platforms can support automation, networking and graphical interfaces; security and reliability depend on configuration, maintenance and workload.

---

## 3. Open-source software and licensing

Open-source software provides source code under a license that permits use, modification and redistribution subject to its terms. Open source does not necessarily mean zero cost or absence of copyright.

### Common licenses

| License | Type | Key idea |
| --- | --- | --- |
| GPLv2 | Strong copyleft | Distribution of covered modified works generally requires corresponding source availability and GPL terms |
| GPLv3 | Strong copyleft | Similar principles with additional provisions, including patent-related protections |
| LGPL | Weak copyleft | Allows certain linking arrangements with non-LGPL applications, subject to conditions |
| MIT | Permissive | Allows broad reuse with copyright and license notices retained |
| Apache 2.0 | Permissive | Includes an explicit patent grant and notice requirements |
| BSD | Permissive | Allows broad reuse subject to applicable notice and other conditions |

The Linux kernel as a whole is licensed under GPL version 2 only, with specific exceptions and compatible licensing arrangements for some files. A Linux distribution contains many separately licensed components.

**Example:** A company may sell a Linux-based product. Open-source licensing does not prohibit commercial use, but the company must comply with the applicable licenses when distributing software.

**Key distinction:** Copyleft licenses generally require certain distributed derivative works to preserve licensing freedoms; permissive licenses generally allow broader relicensing of derivative works while retaining required notices. Always consult the actual license for specific obligations.

---

## 4. Linux architecture

Linux separates user-space applications from privileged kernel-space operations. This separation helps manage resources and isolate processes.

```mermaid
flowchart TD
    A[Users] --> B[Applications / Shell / GUI]
    B --> C[System libraries and user-space services]
    B --> D[System call interface]
    C --> D
    subgraph K[Kernel space]
      D --> E[Linux kernel]
      E --> F[Process / Memory / Filesystem / Network management]
      E --> G[Device drivers]
    end
    G --> H[Hardware: CPU / RAM / Storage / Network]
```

| Layer | Responsibility |
| --- | --- |
| Hardware | Physical CPU, memory, storage and devices |
| Kernel | Manages resources, processes, memory, filesystems and devices |
| System call interface | Provides controlled entry points into the kernel |
| System libraries | Provide reusable APIs, often wrapping system calls |
| User-space services | Provide background functionality such as logging and networking |
| Applications and shells | Provide interfaces and tools for users |

### How a command works

When a user runs `ls`, the shell resolves and launches the program. The program requests directory information through operating system interfaces. The kernel provides the information, and the program writes its output to the terminal.

```text
User → Terminal → Shell → ls program → Kernel → Filesystem
          ↑                 │
          └──── output ─────┘
```

The kernel also handles scheduling, virtual memory, permissions, networking and device communication. Linux is called a modular monolithic kernel because many core services execute in kernel space while loadable modules can extend its functionality.

---

## 5. Kernel, shell and terminal

| Component | Meaning | Examples |
| --- | --- | --- |
| Kernel | Privileged core of the operating system | Linux kernel |
| Shell | Command interpreter and scripting environment | Bash, Zsh, Fish, Dash |
| Terminal | Text input/output interface, often a terminal emulator | GNOME Terminal, Konsole, Windows Terminal |

A terminal is not a shell. A terminal provides the interface through which a user can interact with a shell or another text-based program.

### Understanding the prompt

```text
student@linux:~$ pwd
/home/student
```

- `student`: username
- `linux`: hostname
- `~`: home directory
- `$`: conventional non-root shell prompt (customizable)
- `pwd`: command that prints the current working directory

### Basic commands

| Command | Purpose |
| --- | --- |
| `whoami` | Show current effective username |
| `pwd` | Show current working directory |
| `ls` | List directory contents |
| `uname -r` | Show kernel release |
| `cat /etc/os-release` | Show distribution information |
| `echo "$SHELL"` | Show the configured login shell, when the variable is set |
| `ps -p $$ -o comm=` | Identify the current shell process in a typical Bash session |

---

## 6. Linux distributions

A Linux distribution (distro) packages the Linux kernel with user-space tools, libraries, package management, configuration and optional desktop software to create a usable operating system.

```mermaid
flowchart LR
    A[Linux kernel] --> E[Linux distribution]
    B[System tools and libraries] --> E
    C[Package manager and repositories] --> E
    D[Services and optional desktop] --> E
```

Distributions differ in release schedules, support policies, package formats, default software and target audiences. They share the Linux kernel foundation, but may ship different kernel versions and patches.

---

## 7. Popular Linux distributions

| Distribution | Ecosystem | Package tools | Typical use |
| --- | --- | --- | --- |
| [Ubuntu](https://ubuntu.com/) | Debian-based | APT, dpkg | Learning, desktop, cloud and servers |
| [Debian](https://www.debian.org/) | Independent | APT, dpkg | Stable servers and general-purpose systems |
| [Fedora](https://fedoraproject.org/) | Fedora / RPM | DNF, RPM | Development and newer technologies |
| [RHEL](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux) | Red Hat enterprise | DNF, RPM | Supported enterprise infrastructure |
| [Rocky Linux](https://rockylinux.org/) | Enterprise Linux compatible | DNF, RPM | Community-supported enterprise-style servers |

### Distribution profiles

- **Ubuntu:** Developed by Canonical and its community. Offers desktop and server editions and long-term support releases. A practical starting point for beginners.
- **Debian:** Community-driven distribution known for its stable release branch and extensive package repositories. It is the foundation for Ubuntu and many other distributions.
- **Fedora:** Community project sponsored by Red Hat. Often introduces newer technologies and contributes to the broader enterprise Linux ecosystem.
- **RHEL (Red Hat Enterprise Linux):** Commercial enterprise distribution with subscription-based support offerings, lifecycle management and certifications. Some access options are available without charge under specific terms.
- **Rocky Linux:** Community enterprise Linux distribution aiming for compatibility with RHEL. Useful for practicing enterprise-style administration without purchasing a RHEL subscription.

```mermaid
flowchart TD
    L[Linux kernel ecosystem] --> D[Debian family]
    D --> U[Ubuntu]
    L --> F[Fedora ecosystem]
    F --> C[CentOS Stream]
    C --> R[RHEL]
    R -. compatibility target .-> K[Rocky Linux]
```

*Simplified ecosystem diagram; arrows represent relationships, not an exhaustive source-code or release pipeline.*

### Which distribution should I learn first?

Start with Ubuntu for general Linux fundamentals. For enterprise administration, also practice with Rocky Linux or RHEL. Fedora is a useful choice for exploring newer technologies, while Debian is valuable for understanding stable server environments.

---

## 8. Linux career opportunities

| Career role | Typical responsibilities | Skills to develop |
| --- | --- | --- |
| Linux system administrator | Manage users, services, storage and updates | Shell, permissions, systemd, networking |
| Cloud engineer | Deploy and operate cloud infrastructure | Linux, cloud platforms, infrastructure as code |
| DevOps engineer | Automate builds, deployments and operations | Git, CI/CD, Bash, containers |
| Site reliability engineer | Improve availability and operational reliability | Monitoring, automation, troubleshooting |
| Cybersecurity analyst | Investigate alerts and secure systems | Logs, permissions, networking, hardening |
| Platform engineer | Build shared infrastructure and developer tooling | Kubernetes, automation, observability |
| Linux software engineer | Develop and debug Linux-based applications | Programming, APIs, debugging, Git |

### Suggested learning roadmap

```mermaid
flowchart TD
    A[Linux fundamentals] --> B[Filesystem and commands]
    B --> C[Users, permissions and packages]
    C --> D[Processes, services and networking]
    D --> E[Shell scripting and Git]
    E --> F[System administration and troubleshooting]
    F --> G[Cloud / DevOps / Security / Platform engineering]
```

Optional certification paths include Linux Essentials, CompTIA Linux+, LFCS and RHCSA. Certifications can complement hands-on experience but do not guarantee employment.

---

## Hands-on lab

**Goal:** Identify the operating system, kernel, user and shell environment.

**Environment:** An existing Linux machine, a Linux virtual machine or Windows Subsystem for Linux (WSL). Use a normal user account; administrator privileges are not needed.

Run each command separately in a Bash terminal:

```bash
cat /etc/os-release
uname -r
whoami
pwd
ls
echo "$SHELL"
ps -p $$ -o comm=
```

Record your distribution name, kernel release, username, working directory and shell. Output will vary depending on your environment.

### Lab completion checklist

- [ ] Identified my Linux distribution.
- [ ] Identified my kernel release.
- [ ] Identified my current user and working directory.
- [ ] Identified my shell.
- [ ] Explained the difference between a shell and a terminal.

---

## Interview questions

<details>
<summary><strong>1. What is Linux?</strong></summary>

Linux is an open-source Unix-like kernel. The term also commonly refers to operating systems built around it.
</details>

<details>
<summary><strong>2. Who created Linux and when?</strong></summary>

Linus Torvalds began developing Linux in 1991. It has since grown through contributions from individuals and organizations worldwide.
</details>

<details>
<summary><strong>3. What is the difference between Unix and Linux?</strong></summary>

Unix originated at Bell Labs. Linux is an independently developed Unix-like kernel, not the original Unix source code.
</details>

<details>
<summary><strong>4. What is the role of the kernel?</strong></summary>

It manages hardware resources, processes, memory, filesystems, networking and controlled access to system resources.
</details>

<details>
<summary><strong>5. What is the difference between a shell and a terminal?</strong></summary>

A shell interprets commands; a terminal provides a text input/output interface.
</details>

<details>
<summary><strong>6. What is a Linux distribution?</strong></summary>

A packaged operating system combining the Linux kernel with tools, libraries, package management and other software.
</details>

<details>
<summary><strong>7. Which license governs the Linux kernel?</strong></summary>

GPL version 2 only, with specific exceptions and file-level licensing arrangements.
</details>

<details>
<summary><strong>8. How do you check the kernel and distribution versions?</strong></summary>

Use `uname -r` for the kernel release and `cat /etc/os-release` for distribution information.
</details>

---

## Knowledge assessment

1. Which project was announced in 1983: GNU, Debian or Linux?
2. Which component manages memory and process scheduling: terminal, shell or kernel?
3. Which package tool is commonly used on Ubuntu: DNF or APT?
4. Is all open-source software necessarily free of charge?
5. Which distribution aims for RHEL compatibility: Ubuntu or Rocky Linux?
6. What is the difference between `uname -r` and `cat /etc/os-release`?

<details>
<summary><strong>View answer key</strong></summary>

1. GNU.
2. Kernel.
3. APT.
4. No. Open source permits commercial use and sale subject to license terms.
5. Rocky Linux.
6. The first reports the kernel release; the second reports distribution information.
</details>

---

## Module summary

| Concept | Remember |
| --- | --- |
| Linux | Open-source Unix-like kernel |
| GNU | Project providing many foundational free software tools |
| Kernel | Manages system resources |
| Shell | Interprets commands |
| Terminal | Provides text input and output |
| Distribution | Complete packaged Linux-based operating system |
| GPLv2 | Main license of the Linux kernel |
| Careers | Linux skills support administration, cloud, DevOps and more |

### Presentation guide

Suggested teaching duration: **60 minutes** (adjust to learner experience).

| Time | Topic |
| --- | --- |
| 5 min | Introduction and objectives |
| 10 min | History and operating system comparison |
| 8 min | Open source and licensing |
| 12 min | Architecture, kernel, shell and terminal |
| 10 min | Distributions and careers |
| 10 min | Live command demonstration |
| 5 min | Assessment and recap |

## References

- [Linux kernel documentation](https://docs.kernel.org/)
- [Linux kernel licensing rules](https://docs.kernel.org/process/license-rules.html)
- [GNU Project](https://www.gnu.org/)
- [Open Source Definition](https://opensource.org/osd)
- [SPDX License List](https://spdx.org/licenses/)
- [The Open Group — UNIX](https://www.opengroup.org/unix)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [Linux Foundation training](https://training.linuxfoundation.org/)
- [Microsoft WSL documentation](https://learn.microsoft.com/en-us/windows/wsl/)

---

**End of Module 01 — Introduction to Linux**

*Suggested next topic: Linux filesystem hierarchy and essential commands.*
