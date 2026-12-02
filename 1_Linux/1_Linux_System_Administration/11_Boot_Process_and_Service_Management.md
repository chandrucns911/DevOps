# Level 2: Linux System Administration

## Module 11 — Boot Process and Service Management

![Level](https://img.shields.io/badge/Level-Intermediate-blue) ![Platform](https://img.shields.io/badge/Platform-Linux-lightgrey)

> Understand how Linux starts, how systemd manages services, and how administrators diagnose startup failures.

**Prerequisites:** Linux command line, file permissions, package management and process management (Modules 7–10).  
**Environment:** A systemd-based Linux practice VM, Bash and standard Linux utilities.  
**Suggested duration:** 60–75 minutes.

## Table of contents

- [1. Linux system boot sequence](#1-linux-system-boot-sequence)
- [2. BIOS and UEFI](#2-bios-and-uefi)
- [3. GRUB2 configuration](#3-grub2-configuration)
- [4. Kernel initialization](#4-kernel-initialization)
- [5. initramfs](#5-initramfs)
- [6. Systemd architecture](#6-systemd-architecture)
- [7. Systemd targets](#7-systemd-targets)
- [8. systemctl commands](#8-systemctl-commands)
- [9. Creating custom services](#9-creating-custom-services)
- [10. Service dependencies](#10-service-dependencies)
- [11. Rescue and emergency modes](#11-rescue-and-emergency-modes)
- [12. Boot troubleshooting](#12-boot-troubleshooting)
- [13. Hands-on lab](#13-hands-on-lab)
- [14. Best practices](#14-best-practices)
- [15. Command cheat sheet](#15-command-cheat-sheet)
- [16. Interview questions](#16-interview-questions)
- [17. Presentation plan](#17-presentation-plan)
- [18. Summary and references](#18-summary-and-references)

## Learning objectives

By the end of this module, learners should be able to explain each boot stage, distinguish BIOS from UEFI, interpret GRUB2 configuration, describe initramfs, inspect systemd units and dependencies, create a simple user service, and diagnose boot problems using logs.

## 1. Linux system boot sequence

Booting is the process of initializing hardware, loading the operating system and starting the services required to make the system usable.

```mermaid
flowchart TD
    A[Power on] --> B[BIOS or UEFI firmware]
    B --> C[Bootloader: GRUB2]
    C --> D[Linux kernel]
    D --> E[Early userspace: initramfs]
    E --> F[Real root filesystem]
    F --> G[systemd: PID 1]
    G --> H[Targets and services]
    H --> I[Login or graphical session]
```

This is a typical GRUB-based boot path; some systems boot a kernel directly through UEFI, and some do not require an initramfs. An initramfs may itself use systemd during early userspace.

| Stage | Responsibility |
|---|---|
| Firmware | Initialize hardware and select a boot option |
| Bootloader | Select and load the kernel and initial RAM filesystem |
| Kernel | Initialize memory, scheduling and device drivers |
| initramfs | Prepare access to the real root filesystem |
| PID 1 | Coordinate userspace initialization |
| Targets and services | Provide networking, login and application functionality |

Inspect the running system:

```bash
uname -r
cat /proc/cmdline
ps -p 1 -o pid,comm,args
uptime
```

The kernel command line describes parameters passed at boot. PID 1 is normally systemd on modern general-purpose distributions, but containers and alternative init systems may differ.

## 2. BIOS and UEFI

BIOS (Basic Input/Output System) and UEFI (Unified Extensible Firmware Interface) are firmware interfaces that run before the operating system.

| Feature | Legacy BIOS | UEFI |
|---|---|---|
| Boot mechanism | Executes initial boot code from a selected device | Loads an EFI executable |
| Typical partition scheme | MBR, although GPT is possible | GPT, although other layouts may be supported |
| Boot files | Boot code and subsequent loader stages | EFI System Partition (ESP) |
| Secure Boot | Not a standard BIOS feature | Supported on compatible systems |
| Boot selection | Firmware device order | Firmware boot entries and device order |

```bash
if [ -d /sys/firmware/efi ]; then
    echo 'UEFI boot detected'
else
    echo 'EFI interface not visible'
fi
lsblk -f
findmnt /boot
findmnt /boot/efi
```

A missing EFI directory usually indicates legacy boot on a physical Linux installation, but containers may hide firmware information. Separate `/boot` and `/boot/efi` mounts are not universal.

**Secure Boot:** A firmware feature that verifies trusted signatures in the boot chain. It is distinct from disk encryption and should not be disabled as a routine troubleshooting step.

## 3. GRUB2 configuration

GRUB (GNU GRand Unified Bootloader) provides a boot menu, selects kernels and passes boot parameters to the selected kernel.

| Location | Purpose |
|---|---|
| `/etc/default/grub` | Common administrator-facing defaults |
| `/etc/grub.d/` | Scripts used to generate configuration on many distributions |
| `/boot/grub/grub.cfg` | Typical Debian/Ubuntu generated configuration |
| `/boot/grub2/grub.cfg` | Typical modern Fedora/RHEL configuration |
| `/boot/loader/entries/` | Boot Loader Specification entries on supported systems |

Typical settings, shown for interpretation rather than as a required change:

```ini
GRUB_TIMEOUT=5
GRUB_DEFAULT=0
GRUB_CMDLINE_LINUX_DEFAULT="quiet"
```

`GRUB_TIMEOUT` controls menu timeout, `GRUB_DEFAULT` selects the default entry, and command-line settings influence kernel startup. Exact support and defaults vary; the first entry is not necessarily the desired kernel.

On Debian/Ubuntu, `update-grub` is commonly used to regenerate configuration. On Fedora/RHEL-family systems, `grub2-mkconfig` and sometimes `grubby` are relevant; output paths and Boot Loader Specification integration depend on the release. Generated configuration should not normally be edited directly. Use distribution documentation and an approved maintenance plan before modifying boot settings.

Read-only inspection:

```bash
cat /proc/cmdline
ls -l /etc/default/grub /etc/grub.d/ 2>/dev/null
```

## 4. Kernel initialization

The kernel is the core of the operating system. After loading, it decompresses as applicable, initializes CPU and memory management, establishes interrupt handling and scheduling, initializes available drivers, and starts early userspace.

```bash
uname -a
cat /proc/version
lsmod
journalctl -k -b --no-pager -n 30
```

`lsmod` lists loaded modules, not drivers compiled directly into the kernel. Kernel messages can reveal storage detection, driver errors and hardware initialization. Log visibility depends on permissions.

## 5. initramfs

The initial RAM filesystem is an archive unpacked into memory by the kernel. Its early userspace tools prepare the real root filesystem, including storage drivers, LVM, RAID or authorized encrypted-volume activation where applicable. Control then transfers to the real root filesystem and its init process.

```mermaid
flowchart LR
    A[Kernel] --> B[Unpack initramfs]
    B --> C[Discover storage]
    C --> D[Prepare root filesystem]
    D --> E[Switch root]
    E --> F[Real userspace]
```

| Distribution family | Common tooling |
|---|---|
| Debian / Ubuntu | `initramfs-tools`, `update-initramfs`, `lsinitramfs` |
| Fedora / RHEL | `dracut`, `lsinitrd` |
| Arch Linux | `mkinitcpio` or alternative configured tooling |

```bash
ls -lh /boot
findmnt /
lsblk -f
```

A missing storage driver or incorrect root identifier can prevent mounting the real root filesystem. Rebuilding an initramfs is a privileged maintenance operation; the correct kernel version, free space and distribution-specific procedure must be verified first.

## 6. Systemd architecture

Systemd is a system and service manager. As PID 1, it coordinates startup, tracks processes, manages units and supervises services. A separate per-user manager can run user services.

| Unit type | Purpose |
|---|---|
| `.service` | Processes and services |
| `.target` | Groups units and synchronization points |
| `.socket` | Socket-based activation |
| `.timer` | Scheduled activation |
| `.mount` | Filesystem mounts |
| `.automount` | On-demand mounts |
| `.path` | Path-based activation |
| `.device` | Devices represented by systemd |
| `.slice` | Resource-control hierarchy |
| `.scope` | Externally started processes grouped by systemd |

Common system unit locations are `/etc/systemd/system/` (administrator configuration), `/run/systemd/system/` (runtime configuration), and `/usr/lib/systemd/system/` or `/lib/systemd/system/` (vendor units). User units may be stored in `~/.config/systemd/user/`.

```bash
systemctl list-units --type=service
systemctl list-unit-files --type=service
systemctl --failed
```

Systemd uses Linux control groups to track and manage resources. Journald collects structured logs. Socket activation and dependency-aware scheduling allow independent units to start concurrently.

## 7. Systemd targets

Targets group units into meaningful operating states. They are not necessarily mutually exclusive.

| Target | Purpose |
|---|---|
| `default.target` | Default boot target alias |
| `multi-user.target` | Multi-user, normally non-graphical operation |
| `graphical.target` | Graphical login environment |
| `rescue.target` | Restricted maintenance environment with basic services |
| `emergency.target` | Minimal maintenance environment |
| `reboot.target` | System reboot |
| `poweroff.target` | System shutdown |

```bash
systemctl get-default
systemctl list-units --type=target
systemctl list-dependencies default.target
```

Historical SysV runlevels 3 and 5 roughly correspond to multi-user and graphical targets, respectively. This is a compatibility analogy, not an exact architectural equivalence. Changing the default target or isolating a target can interrupt access and should be planned by an authorized administrator.

## 8. systemctl commands

`systemctl` communicates with the systemd manager. Use `--user` for the current user's manager.

| Command pattern | Purpose |
|---|---|
| `systemctl status UNIT` | Human-readable status and recent logs |
| `systemctl is-active UNIT` | Current activation state |
| `systemctl is-enabled UNIT` | Enablement state |
| `systemctl cat UNIT` | Display unit definition and drop-ins |
| `systemctl show UNIT` | Display manager properties |
| `systemctl start UNIT` | Activate a unit now |
| `systemctl stop UNIT` | Deactivate a unit |
| `systemctl restart UNIT` | Stop and start a unit |
| `systemctl reload UNIT` | Request service-specific configuration reload |
| `systemctl enable UNIT` | Configure activation through install links |
| `systemctl disable UNIT` | Remove enablement links |
| `systemctl daemon-reload` | Reload unit definitions and dependencies |

System-wide changes require appropriate authorization. Practice state-changing commands only on your own demonstration user unit in section 9.

**Active is not the same as enabled.** A service can be running without being enabled, or enabled without currently running. Static units may be activated by dependencies despite not having an enablement configuration. A successful `oneshot` service may become inactive immediately after completing its work.

## 9. Creating custom services

A unit file is declarative configuration. `[Unit]` describes the unit and relationships; `[Service]` defines execution behavior; `[Install]` describes enablement links.

### Safe demonstration: a user-level oneshot service

This exercise writes a message to the journal and exits. It does not need root privileges or alter system startup. Use a systemd-based VM with a working user manager. Choose a different filename if the demonstration unit already exists.

```bash
mkdir -p ~/.config/systemd/user
```

Save the following as `~/.config/systemd/user/module11-demo.service`:

```ini
[Unit]
Description=Module 11 demonstration service

[Service]
Type=oneshot
ExecStart=/usr/bin/echo Linux service demonstration completed

[Install]
WantedBy=default.target
```

Check that `/usr/bin/echo` exists on your distribution. Then validate and run:

```bash
systemd-analyze --user verify ~/.config/systemd/user/module11-demo.service
systemctl --user daemon-reload
systemctl --user start module11-demo.service
systemctl --user status module11-demo.service
journalctl --user -u module11-demo.service --no-pager -n 10
```

Expected result: a successful exit and a journal message. `inactive (dead)` after a successful oneshot is normal. If the user bus is unavailable, use a normal logged-in systemd VM session instead of modifying system-wide services.

| Service type | Meaning |
|---|---|
| `simple` | Main process is started; readiness is not confirmed |
| `exec` | Startup waits for successful execution of the program |
| `oneshot` | Performs a finite task |
| `notify` | Application explicitly reports readiness |
| `forking` | Supports traditional daemonizing programs |

`ExecStart=` is not interpreted by a shell by default. Use absolute executable paths for clarity. Long-running applications should use an appropriate service type and a dedicated least-privilege identity.

## 10. Service dependencies

Dependencies determine what units are pulled into a transaction and how they are ordered. Requirement and ordering relationships are independent.

| Directive | Meaning |
|---|---|
| `Wants=` | Weak requirement; pulls in another unit |
| `Requires=` | Stronger requirement; failure and deactivation can affect the requiring unit |
| `After=` | Orders startup after another unit if both are started |
| `Before=` | Orders startup before another unit if both are started |
| `Conflicts=` | Prevents simultaneous activation |
| `WantedBy=` | Creates reverse wants links when enabled |

```mermaid
flowchart TD
    A[Application service] -->|Wants| B[Supporting service]
    B -.->|Startup ordering: After| A
```

Illustrative unit fragment:

```ini
[Unit]
Wants=network-online.target
After=network-online.target
```

This requests and orders startup after the network-online target, but does not guarantee internet connectivity or ongoing network availability. Its usefulness depends on the network manager and wait-online configuration.

```bash
systemctl list-dependencies default.target
systemctl show default.target -p Wants -p Requires -p After
```

## 11. Rescue and emergency modes

These are maintenance environments used when normal startup cannot complete. They are intended for authorized recovery, not routine operation.

| Feature | Rescue | Emergency |
|---|---|---|
| Environment | Basic system initialization and maintenance shell | Minimal shell environment |
| Mounts | Typically attempts local filesystem mounts | Root may be read-only; other mounts may be absent |
| Services | Limited basic services | Very few services |
| Networking | Not guaranteed | Not guaranteed |
| Typical use | Diagnose service or configuration problems | Diagnose serious mount or early startup failures |

Authentication and exact behavior depend on distribution and configuration. Use an approved recovery procedure, preserve data, and involve the system owner before changing boot modes or filesystems. Do not test recovery modes on production systems or remote systems without console access.

## 12. Boot troubleshooting

Start with observation, identify the failing stage, then choose a targeted repair rather than making several unrelated changes.

```mermaid
flowchart TD
    A[Startup problem] --> B{Firmware or boot menu visible?}
    B -->|No| C[Check firmware and hardware with administrator]
    B -->|Yes| D{Kernel reaches userspace?}
    D -->|No| E[Inspect kernel and root storage diagnostics]
    D -->|Yes| F[Inspect failed units and journal]
    F --> G[Identify cause and validate approved repair]
```

```bash
systemctl --failed
journalctl -b -p err --no-pager
journalctl --list-boots
journalctl -b -1 --no-pager -n 50
systemd-analyze time
systemd-analyze blame
systemd-analyze critical-chain
lsblk -f
findmnt /
df -h
```

Previous-boot logs require retained journal data. `blame` reports unit activation durations, not necessarily the cause of a slow boot; parallel activation and dependencies matter. Timing commands may be unavailable in containers.

| Symptom | Possible cause | First diagnostic action |
|---|---|---|
| No boot device | Storage or firmware boot selection issue | Check firmware diagnostics with owner |
| GRUB menu missing | Bootloader configuration or firmware issue | Review distribution boot documentation |
| Root filesystem unavailable | Missing driver or incorrect root identifier | Compare storage identifiers and boot logs |
| Dependency failed | Mount or required unit failed | Inspect failed units and dependency tree |
| Service exits immediately | Invalid configuration or executable | Inspect status and service journal |
| Slow boot | Device timeout or wait-online delay | Inspect critical chain and journal |
| Disk full | Insufficient storage for logs or updates | Inspect `df -h` and mount layout |

Never run filesystem repair on a mounted filesystem unless the filesystem's documented procedure explicitly supports it. Back up data and use a maintenance window for bootloader, kernel or storage repairs.

## 13. Hands-on lab

**Goal:** Observe the boot chain and demonstrate service lifecycle without modifying system-wide boot configuration.

1. Identify firmware mode using section 2.
2. Record kernel version, PID 1 and the current default target.
3. Inspect mounted filesystems and the boot directory.
4. List failed units and inspect the current boot journal.
5. Create and verify the demonstration user service in section 9.
6. Start it and confirm its successful exit and journal output.
7. Inspect its dependencies with `systemctl --user list-dependencies module11-demo.service`.
8. Compare `systemd-analyze blame` with `systemd-analyze critical-chain` and explain the difference.

Clean up only the demonstration file you created:

```bash
systemctl --user stop module11-demo.service
rm ~/.config/systemd/user/module11-demo.service
systemctl --user daemon-reload
```

**Assessment:** Explain why the oneshot service is inactive after success, why `After=` alone does not activate another unit, and why previous boot logs might be missing.

## 14. Best practices

- Use a disposable VM and snapshots for boot-related training.
- Maintain backups and authorized console access before boot maintenance.
- Prefer distribution-supported configuration procedures over editing generated files.
- Use least-privilege service accounts and avoid embedding secrets in unit files.
- Validate unit definitions before activation and review logs afterward.
- Distinguish service reload from manager daemon-reload.
- Document changes, expected outcomes and rollback procedures.
- Preserve logs and verify dependencies before restarting critical services.

## 15. Command cheat sheet

| Task | Command |
|---|---|
| Kernel version | `uname -r` |
| Boot parameters | `cat /proc/cmdline` |
| PID 1 | `ps -p 1 -o comm=` |
| Storage overview | `lsblk -f` |
| Root mount | `findmnt /` |
| Default target | `systemctl get-default` |
| Failed units | `systemctl --failed` |
| Service status | `systemctl status UNIT` |
| Unit configuration | `systemctl cat UNIT` |
| Dependency tree | `systemctl list-dependencies UNIT` |
| Current boot logs | `journalctl -b` |
| Kernel logs | `journalctl -k -b` |
| Service logs | `journalctl -u UNIT -b` |
| Previous boot | `journalctl -b -1` |
| Startup timing | `systemd-analyze time` |
| Critical chain | `systemd-analyze critical-chain` |
| User service start | `systemctl --user start module11-demo.service` |
| User manager reload | `systemctl --user daemon-reload` |

## 16. Interview questions

<details><summary>1. What are the main Linux boot stages?</summary>

Firmware, bootloader, kernel, early userspace, real root filesystem, init manager and services.

</details>
<details><summary>2. How does UEFI differ from BIOS?</summary>

UEFI can load EFI executables and supports standardized boot entries and Secure Boot; legacy BIOS typically executes initial boot code from a selected device.

</details>
<details><summary>3. What is the role of GRUB2?</summary>

It selects and loads an operating system kernel and associated boot data.

</details>
<details><summary>4. Why is initramfs needed?</summary>

It provides early userspace tools and drivers needed to access the real root filesystem before normal userspace starts.

</details>
<details><summary>5. What is PID 1?</summary>

The first userspace process in a PID namespace; on typical systemd Linux hosts it is the system service manager.

</details>
<details><summary>6. What is the difference between start and enable?</summary>

Start activates a unit now. Enable configures install links for future activation; neither inherently implies the other.

</details>
<details><summary>7. What is daemon-reload?</summary>

It tells systemd to reload unit definitions, rerun generators and rebuild its dependency tree; it does not automatically restart services.

</details>
<details><summary>8. How do Wants and After differ?</summary>

Wants pulls another unit into the transaction; After establishes ordering if both units are activated.

</details>
<details><summary>9. How do rescue and emergency targets differ?</summary>

Rescue normally provides more basic system initialization; emergency provides a more minimal maintenance environment.

</details>
<details><summary>10. How would you diagnose a slow boot?</summary>

Review boot logs, failed units, activation durations and the critical dependency chain, then investigate the specific delay.

</details>

## 17. Presentation plan

| Time | Topic | Teaching approach |
|---|---|---|
| 0–10 min | Boot sequence and firmware | Walk through boot diagram |
| 10–20 min | GRUB2, kernel and initramfs | Explain configuration and inspect kernel |
| 20–30 min | Systemd architecture and targets | Compare unit types and targets |
| 30–40 min | systemctl | Demonstrate status and inspection |
| 40–55 min | Custom service and dependencies | Run user-level lab |
| 55–65 min | Recovery and troubleshooting | Discuss symptoms and journal evidence |
| 65–75 min | Revision | Interview questions and discussion |

## 18. Summary and references

Firmware starts the boot chain; the bootloader loads the kernel; initramfs prepares storage; systemd coordinates userspace. Targets group units, services define managed workloads, and dependency relationships control activation and ordering. Logs and read-only diagnostics provide the foundation for reliable troubleshooting.

### Further reading

- [GNU GRUB manual](https://www.gnu.org/software/grub/manual/grub/grub.html)
- [Linux kernel documentation](https://docs.kernel.org/)
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/)
- [Ubuntu documentation](https://documentation.ubuntu.com/)
- [Fedora documentation](https://docs.fedoraproject.org/)

Local manuals: `man systemctl`, `man systemd.unit`, `man systemd.service`, `man systemd.special`, `man journalctl`, `man systemd-analyze`.

---

**End of Module 11 — Boot Process and Service Management**

*Examples target modern systemd-based Linux distributions. Commands and external links have not been live-tested; verify distribution-specific paths and behavior before maintenance. Mermaid diagrams and expandable answers require a compatible Markdown renderer.*
