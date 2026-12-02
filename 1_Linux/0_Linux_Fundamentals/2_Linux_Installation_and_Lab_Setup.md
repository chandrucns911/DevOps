# Module 02 — Linux Installation and Lab Setup

> A practical guide to installing Linux, configuring virtual machines, and building a reusable learning environment.

![Module](https://img.shields.io/badge/Module-02-blue) ![Level](https://img.shields.io/badge/Level-Beginner-green) ![Focus](https://img.shields.io/badge/Focus-Hands--on-orange)

**Prerequisite:** Module 01 — Introduction to Linux  
**Suggested duration:** 120 minutes, plus installation and download time  
**Learning format:** Theory, demonstration, guided lab and assessment

---

## Table of contents

1. [Learning objectives](#learning-objectives)
2. [Physical machines vs virtual machines](#1-physical-machines-vs-virtual-machines)
3. [VirtualBox and VMware fundamentals](#2-virtualbox-and-vmware-fundamentals)
4. [Installing Ubuntu](#3-installing-ubuntu)
5. [Installing Rocky Linux](#4-installing-rocky-linux)
6. [Windows Subsystem for Linux (WSL)](#5-windows-subsystem-for-linux-wsl)
7. [Disk partitioning during installation](#6-disk-partitioning-during-installation)
8. [Virtual machine snapshots](#7-virtual-machine-snapshots)
9. [Terminal configuration](#8-terminal-configuration)
10. [Hands-on lab](#hands-on-lab)
11. [Troubleshooting](#troubleshooting)
12. [Interview questions](#interview-questions)
13. [Knowledge assessment](#knowledge-assessment)
14. [Presentation plan](#presentation-plan)
15. [Module summary](#module-summary)
16. [Official references](#official-references)

## Learning objectives

By the end of this module, learners should be able to:

- Explain the difference between physical and virtual machines.
- Configure a virtual machine using VirtualBox or VMware.
- Install Ubuntu and Rocky Linux in separate virtual machines.
- Set up and verify a WSL 2 environment on a supported Windows computer.
- Explain partitions, filesystems, mount points and swap.
- Create and restore a virtual machine snapshot.
- Configure a Bash terminal and verify the Linux environment.

## 1. Physical machines vs virtual machines

A **physical machine** is a computer with its own CPU, memory, storage and network hardware. A **virtual machine (VM)** is a software-defined computer that runs a guest operating system using resources provided by a host computer.

```mermaid
flowchart TD
    H[Physical hardware] --> O[Host operating system]
    O --> V[Hosted hypervisor]
    V --> U[Ubuntu guest]
    V --> R[Rocky Linux guest]
    U --> A[Linux applications]
    R --> B[Linux applications]
```

| Feature | Physical machine | Virtual machine |
|---|---|---|
| Hardware | Dedicated physical hardware | Virtual hardware backed by host resources |
| Performance | Direct hardware access | Some virtualization overhead |
| Isolation | Separate physical computer | Logical isolation from other guests |
| Recovery | Backup or reinstallation | Snapshots and backups |
| Resource allocation | Hardware-dependent | Configurable CPU, RAM and disk |
| Typical use | Dedicated servers, workstations | Training, testing, cloud workloads |

### Essential terminology

| Term | Meaning |
|---|---|
| Host | Computer running virtualization software |
| Guest | Operating system inside a VM |
| Hypervisor | Software or platform that manages VMs |
| ISO image | Bootable installation media distributed as a file |
| vCPU | Virtual processor presented to a guest |
| Virtual disk | File or storage volume presented as a guest disk |

Type 1 hypervisors operate directly on hardware (for example, VMware ESXi). Type 2 hypervisors run in a hosted environment (for example, VirtualBox and VMware Workstation). Modern virtualization implementations can blur this distinction.

**Recommended learning approach:** use VMs rather than replacing the host operating system. VMs make it easier to experiment and recover from configuration mistakes.

## 2. VirtualBox and VMware fundamentals

VirtualBox and VMware Workstation provide desktop virtualization. VMware Fusion is an option on supported macOS systems. Choose software compatible with your host OS and processor architecture.

| Feature | VirtualBox | VMware Workstation |
|---|---|---|
| Virtual disk format | VDI by default | VMDK by default |
| Installation media | ISO | ISO |
| Networking | NAT, bridged, host-only and others | NAT, bridged, host-only and others |
| Snapshots | Supported | Supported in Workstation Pro |
| Guest integration | Guest Additions | VMware Tools / open-vm-tools |

### Suggested lab configuration

These are teaching recommendations, not official minimum requirements.

| Resource | Ubuntu Desktop VM | Rocky Linux minimal VM |
|---|---|---|
| vCPU | 2 | 2 |
| RAM | 4 GB | 2–4 GB |
| Virtual disk | 30 GB | 25 GB |
| Networking | NAT | NAT |
| Installation media | Supported Ubuntu LTS Desktop ISO | Supported Rocky Linux DVD ISO |

A host with 8 GB RAM can run one modest VM at a time; 16 GB is preferable for running both together. Leave adequate memory and disk space for the host. On ARM hosts, select compatible ARM guest images and virtualization software rather than assuming x86-64 images will run.

### Create a virtual machine

1. Install the hypervisor from its official website, with the computer owner's permission.
2. Download the appropriate Linux ISO from the official distribution website. Verify its SHA-256 checksum against the published value.
3. Create a new VM and choose Linux as the guest OS family.
4. Assign CPU, memory and a new dynamically allocated virtual disk.
5. Attach the ISO to the virtual optical drive. Choose manual installation if an unattended setup would skip the demonstration.
6. Select NAT networking and start the VM.

A dynamically allocated disk grows as data is written, up to its configured capacity. It does not guarantee that the host will always have enough free space.

### Virtual networking

| Mode | Behavior | Typical use |
|---|---|---|
| NAT | Guest accesses external networks through the host | Beginner lab |
| Bridged | Guest appears as a separate device on the physical network | Authorized network testing |
| Host-only | Communication between host and guests on a private network | Isolated local labs |

Use NAT for this module. NAT is not a complete security boundary; keep guests updated and avoid unnecessary exposed services.

## 3. Installing Ubuntu

Ubuntu is a Debian-based distribution widely used for desktops, servers and development. An LTS release is a suitable choice for a stable training environment.

### Installation procedure

1. Download a supported Ubuntu Desktop LTS ISO from [Ubuntu](https://ubuntu.com/download/desktop).
2. Create the VM using the suggested settings above and boot the ISO.
3. Select the installation option, language, keyboard layout and appropriate network settings.
4. Choose the standard/default software selection unless additional applications are needed.
5. Select guided installation on the **new virtual disk only**. The installer may label this option “Erase disk and install Ubuntu.”
6. Confirm that the selected disk belongs to the VM, not the host or an attached physical drive.
7. Configure the time zone, username, computer name and a strong password.
8. Complete installation, restart and detach the ISO if prompted.
9. Log in and open the terminal (commonly `Ctrl+Alt+T` on Ubuntu Desktop).

> [!WARNING]
> Erasing or repartitioning a disk destroys data on the selected disk. This guide assumes a new, disposable virtual disk. Do not apply these instructions to a physical disk containing personal files or another operating system.

### Post-installation verification

```bash
cat /etc/os-release
uname -r
hostnamectl
whoami
ip addr
lsblk
```

Update installed packages:

```bash
sudo apt update
sudo apt upgrade
```

Review the proposed changes before confirming. Reboot when required by updates.

## 4. Installing Rocky Linux

Rocky Linux is an enterprise-oriented distribution designed for compatibility with the Red Hat Enterprise Linux ecosystem. It is useful for learning server administration, RPM packages and enterprise Linux workflows.

### Installation procedure

1. Download a supported Rocky Linux DVD ISO from [Rocky Linux](https://rockylinux.org/download).
2. Create a separate VM named `rocky-lab` and attach the ISO.
3. Boot the installer and select the installation language.
4. Configure keyboard, time zone and installation destination.
5. Select the new virtual disk and automatic partitioning.
6. In Software Selection, choose Minimal Install for a command-line server lab, if available.
7. Enable the network interface and set the hostname if desired.
8. Create a regular administrative user with the appropriate administrator option. Avoid routine root logins.
9. Begin installation, reboot and detach the ISO.
10. Log in using the account created during setup.

### Post-installation verification

```bash
cat /etc/os-release
uname -r
hostnamectl
ip addr
lsblk
sudo dnf upgrade --refresh
```

### Ubuntu vs Rocky Linux administration

| Task | Ubuntu | Rocky Linux |
|---|---|---|
| Package format | DEB | RPM |
| Refresh package metadata | `sudo apt update` | `sudo dnf makecache` |
| Upgrade packages | `sudo apt upgrade` | `sudo dnf upgrade` |
| Install tree | `sudo apt install tree` | `sudo dnf install tree` |
| Security framework commonly used | AppArmor | SELinux |
| Service management | systemd | systemd |

Installer labels and available selections vary by release. Follow the equivalent options shown in your version.

## 5. Windows Subsystem for Linux (WSL)

WSL allows supported Windows systems to run Linux user-space tools. WSL 2 uses a real Linux kernel inside a managed lightweight virtual machine. WSL 1 uses a compatibility layer rather than a Linux kernel.

```mermaid
flowchart TD
    W[Windows host] --> M[WSL 2 managed VM]
    M --> K[Linux kernel]
    K --> D[Linux distribution environment]
    D --> S[Bash and Linux tools]
```

### Installation on supported Windows systems

Open PowerShell or Windows Terminal as administrator, with permission to change system features:

```powershell
wsl --list --online
wsl --install -d Ubuntu
```

Restart Windows if prompted, launch Ubuntu and create a Linux username and password. On a system where WSL is not yet enabled, `wsl --install` is also the standard starting command.

Verify from PowerShell:

```powershell
wsl --status
wsl --list --verbose
wsl --update
```

Inside Ubuntu:

```bash
cat /etc/os-release
uname -r
pwd
```

### WSL vs a conventional VM

| Feature | WSL 2 | Conventional Linux VM |
|---|---|---|
| Setup | Integrated with Windows | Separate hypervisor and guest installation |
| Linux kernel | Managed WSL kernel | Guest distribution kernel |
| Disk installation practice | Limited | Full installer experience |
| Snapshots | No equivalent built-in desktop VM snapshot workflow | Hypervisor snapshots |
| Best use | Development and command-line practice | OS installation and administration labs |

Keep Linux projects under your Linux home directory for typical Linux tool performance. Windows drives are commonly available under `/mnt/c`, subject to configuration. WSL is optional for learners without Windows and does not replace the VM partitioning exercise.

## 6. Disk partitioning during installation

Partitioning divides a storage device into logical regions. A filesystem organizes files within a partition or logical volume. A mount point is the directory through which a filesystem becomes accessible.

| Concept | Description |
|---|---|
| GPT | Modern partition table format, commonly paired with UEFI |
| MBR | Older partition table format |
| EFI System Partition | FAT-formatted partition containing UEFI boot files |
| `/` | Root filesystem containing the main Linux directory tree |
| `/home` | User home directories; may be separate or part of root |
| `/boot` | Boot files; may be separate depending on layout |
| Swap | Disk-backed memory support, provided by a file or partition |
| LVM | Flexible logical volume management layer |

### Illustrative UEFI layout for a 30 GiB virtual disk

| Region | Example size | Purpose |
|---|---|---|
| EFI System Partition | 512 MiB | UEFI boot files |
| `/` | 20 GiB | Operating system and packages |
| `/home` | Remaining usable space | User files |
| Swap | Optional swap file within root | Memory support |

This is a conceptual example, not a required layout. Installer defaults may differ; Rocky Linux commonly uses XFS and LVM, while Ubuntu commonly uses ext4. A separate `/boot` partition may be needed for some configurations. Use automatic partitioning for the first installation.

```mermaid
flowchart TD
    D[Virtual disk] --> P[Partition table]
    P --> E[EFI partition]
    P --> R[Root filesystem]
    P --> H[Optional home filesystem]
    R --> S[Optional swap file]
```

### Inspect the installed layout safely

```bash
lsblk -f
df -hT
findmnt /
swapon --show
```

These commands inspect storage without repartitioning it. Never format a device based solely on a sample device name: names such as `/dev/sda` and `/dev/vda` vary by environment.

## 7. Virtual machine snapshots

A snapshot records a VM's state at a point in time, usually through disk state and configuration, and optionally memory state. Restoring a snapshot can discard subsequent changes.

```mermaid
flowchart LR
    A[Fresh installation] --> B[Baseline snapshot]
    B --> C[Practice changes]
    C --> D{Successful?}
    D -->|Yes| E[Continue learning]
    D -->|No| F[Restore baseline]
    F --> C
```

### Snapshot workflow

1. Finish installation and updates, then shut down the guest cleanly.
2. Open the VM's snapshot manager in VirtualBox or VMware Workstation Pro.
3. Create a snapshot named `01-clean-install`.
4. Start the guest and make a harmless test file in your home directory.
5. Shut down the guest and restore the snapshot after confirming that no important new files will be lost.
6. Start the guest and verify that the test file is absent.

**Snapshot vs backup:** a snapshot is a rollback mechanism, not an independent backup. Snapshot chains consume storage and may depend on the original virtual disk. Maintain separate backups of important work and avoid accumulating unnecessary snapshots.

## 8. Terminal configuration

A terminal emulator provides a text interface; a shell interprets commands. Bash is commonly available on Ubuntu and Rocky Linux.

### Inspect the environment

```bash
echo "$SHELL"
ps -p $$ -o comm=
echo "$HOME"
echo "$PATH"
```

### Customize Bash safely

Back up the existing configuration before editing:

```bash
cp -i ~/.bashrc ~/.bashrc.module02.bak
nano ~/.bashrc
```

Append the following once:

```bash
# Module 02: personal shell preferences
alias ll='ls -alF'
alias la='ls -A'
export EDITOR=nano
PS1='\u@\h:\w\$ '
```

Save the file, then apply the changes in Bash:

```bash
bash -n ~/.bashrc && source ~/.bashrc
alias ll
ll
```

If `nano` is unavailable, install it using the appropriate package manager or use an existing editor. If `.bashrc` does not exist, create it rather than attempting to back it up. Do not overwrite an existing backup unintentionally.

| Prompt element | Meaning |
|---|---|
| `\u` | Username |
| `\h` | Short hostname |
| `\w` | Current working directory |
| `\$` | Dollar sign for ordinary users, hash for root |

Useful shortcuts: `Ctrl+L` clears the display, `Ctrl+C` interrupts a foreground command, `Ctrl+R` searches command history, and Tab completes names where supported. Configure font size and contrast through the terminal application's preferences. Never store passwords or tokens in shell configuration files.

## Hands-on lab

**Goal:** build two working Linux environments and demonstrate a repeatable recovery workflow.

### Lab tasks

- [ ] Verify host resources and download compatible installation images.
- [ ] Create `ubuntu-lab` and `rocky-lab` using NAT networking.
- [ ] Install Ubuntu and Rocky Linux on their respective virtual disks.
- [ ] Update both systems and verify distribution, kernel and disk information.
- [ ] Install `tree` using the appropriate package manager.
- [ ] Inspect partitions and mounted filesystems.
- [ ] Create a clean snapshot and demonstrate rollback using a disposable file.
- [ ] Configure Bash aliases and prompt.
- [ ] Optionally install WSL 2 on a supported Windows host.

### Practice commands

```bash
mkdir -p ~/linux-lab/module02
printf 'Linux lab verification\n' > ~/linux-lab/module02/notes.txt
cat ~/linux-lab/module02/notes.txt
tree ~/linux-lab
```

Run these after installing `tree`. For the snapshot exercise, create a new disposable file only after taking the baseline snapshot.

### Evidence and acceptance criteria

| Deliverable | Expected result |
|---|---|
| OS verification | `/etc/os-release` identifies the correct distribution |
| Kernel verification | `uname -r` displays the running kernel version |
| Storage verification | `lsblk -f` shows the guest storage layout |
| Package verification | `tree --version` runs successfully |
| Snapshot verification | Disposable post-snapshot file disappears after rollback |
| Terminal verification | `ll` alias works in Bash |
| Optional WSL verification | `wsl --list --verbose` identifies the installed distribution and version |

Record command outputs and screenshots in your own lab notes. Do not include passwords, tokens or other sensitive information.

## Troubleshooting

| Problem | Likely cause | Suggested action |
|---|---|---|
| VM fails to start | Virtualization unavailable or incompatible architecture | Check host requirements and consult the device administrator before firmware changes |
| No bootable medium | ISO not attached or incorrect boot order | Attach the correct ISO and check VM boot settings |
| Installer starts again after reboot | ISO still attached | Detach the ISO and boot the virtual disk |
| Guest has no internet | Network adapter disconnected or guest configuration issue | Verify NAT, adapter connection and `ip addr` |
| VM is slow | Host resource pressure | Close unused applications or run one VM at a time |
| Disk full | Guest or host storage exhausted | Inspect `df -h` and host free space; review snapshots |
| WSL installation fails | Unsupported Windows configuration or missing virtualization support | Check Microsoft's WSL troubleshooting documentation |
| Alias not recognized | Wrong shell or configuration not loaded | Verify Bash and run `source ~/.bashrc` |

Do not disable security protections or delete existing partitions to resolve routine lab issues.

## Interview questions

<details><summary>1. What is the difference between a host and a guest?</summary>

The host provides computing resources and runs virtualization software; the guest is the operating system running inside a VM.
</details>

<details><summary>2. What is a hypervisor?</summary>

A platform that creates and manages virtual machines and allocates physical resources to them.
</details>

<details><summary>3. Why is NAT useful for a beginner lab?</summary>

It normally provides outbound network connectivity without placing the guest directly on the physical network as a separate bridged device.
</details>

<details><summary>4. How do Ubuntu and Rocky Linux differ in package management?</summary>

Ubuntu uses DEB packages and APT; Rocky Linux uses RPM packages and DNF.
</details>

<details><summary>5. What is the difference between WSL 1 and WSL 2?</summary>

WSL 1 uses a compatibility layer; WSL 2 runs a Linux kernel in a managed lightweight VM.
</details>

<details><summary>6. What is a mount point?</summary>

A directory through which a mounted filesystem is accessed.
</details>

<details><summary>7. Is a snapshot a backup?</summary>

No. A snapshot supports rollback but commonly depends on the original VM storage. Independent backups are still necessary.
</details>

<details><summary>8. What is the purpose of .bashrc?</summary>

It configures interactive non-login Bash sessions and commonly defines aliases, shell options and prompts.
</details>

## Knowledge assessment

1. Which component manages virtual machines? A. Shell / B. Hypervisor / C. Filesystem
2. Which network mode is recommended for this lab? A. NAT / B. Bridged / C. Disconnected
3. Which package manager is used on Rocky Linux? A. APT / B. DNF / C. pip
4. Which WSL version uses a Linux kernel in a managed VM? A. WSL 1 / B. WSL 2
5. Which command displays block devices? A. `lsblk` / B. `whoami` / C. `pwd`
6. Which file commonly configures interactive Bash sessions? A. `/etc/os-release` / B. `~/.bashrc`
7. True or false: restoring a snapshot may discard later changes.
8. True or false: a snapshot is a substitute for an independent backup.

<details><summary>Answer key</summary>

1. B — Hypervisor
2. A — NAT
3. B — DNF
4. B — WSL 2
5. A — `lsblk`
6. B — `~/.bashrc`
7. True
8. False
</details>

## Presentation plan

| Time | Topic | Teaching approach |
|---|---|---|
| 0–15 min | Physical vs virtual machines | Architecture diagram and comparison |
| 15–30 min | VirtualBox and VMware | Demonstrate VM creation |
| 30–50 min | Ubuntu installation | Guided walkthrough |
| 50–70 min | Rocky Linux installation | Guided walkthrough |
| 70–80 min | WSL | Windows demonstration |
| 80–95 min | Partitioning | Explain layout and inspect disks |
| 95–105 min | Snapshots | Demonstrate rollback |
| 105–115 min | Terminal configuration | Live Bash practice |
| 115–120 min | Review | Quiz and discussion |

Pre-download ISO files and prepare installed VMs to keep the presentation on schedule. Full installation and updates may require additional time.

## Module summary

Virtualization provides a reusable environment for Linux practice. Ubuntu introduces Debian-based administration, while Rocky Linux introduces enterprise-oriented administration. WSL provides convenient Linux tooling on Windows. Understanding disk layouts, snapshots and terminal configuration prepares learners for everyday Linux system administration.

**Key takeaway:** build a safe, reproducible lab, verify each installation, and preserve a clean recovery point before experimenting.

## Official references

- [Oracle VirtualBox documentation](https://www.virtualbox.org/manual/)
- [VMware documentation portal](https://techdocs.broadcom.com/)
- [Ubuntu Desktop documentation](https://documentation.ubuntu.com/desktop/)
- [Rocky Linux documentation](https://docs.rockylinux.org/)
- [Microsoft WSL installation guide](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Microsoft WSL troubleshooting](https://learn.microsoft.com/en-us/windows/wsl/troubleshooting)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)

---

**End of Module 02 | Linux Installation and Lab Setup**

*Version-neutral training guide. Installer screens, supported releases and hypervisor requirements may change; consult the official documentation for your chosen version.*
