# Module 26 — Advanced Linux Internals

> **Level 7 | Advanced Linux, Cloud and DevOps**  
> Understand the operating system beneath containers, cloud infrastructure and production workloads.

![Level](https://img.shields.io/badge/Level-Advanced-334155) ![Platform](https://img.shields.io/badge/Platform-Linux-475569) ![Focus](https://img.shields.io/badge/Focus-DevOps%20%26%20Cloud-2563eb)

## Overview

Linux internals explain how applications interact with hardware, how resources are allocated, and how workloads are isolated. This module connects kernel mechanisms to everyday infrastructure engineering: diagnosing latency, memory pressure, container limits, device events and system failures.

**Prerequisites:** Linux shell, processes, permissions, filesystems, basic networking and familiarity with virtual machines. Examples assume a modern Linux distribution with a 6.x-series kernel where applicable; interfaces vary by architecture, distribution and configuration. Use a disposable VM for experiments. Commands are primarily observational and do not require root unless explicitly noted.

## Learning objectives

- Explain kernel architecture, privilege boundaries and system calls.
- Interpret process, memory, scheduler and interrupt statistics.
- Understand modules, device discovery and virtual filesystems.
- Distinguish resource control from namespace isolation.
- Describe the kernel build lifecycle and safe testing practices.
- Apply kernel-level evidence to cloud and container troubleshooting.

## Table of contents

| # | Topic |
|---|---|
| 01 | [Linux kernel architecture](#01-linux-kernel-architecture) |
| 02 | [Kernel modules](#02-kernel-modules) |
| 03 | [System calls](#03-system-calls) |
| 04 | [User space vs kernel space](#04-user-space-vs-kernel-space) |
| 05 | [Memory management](#05-memory-management) |
| 06 | [Virtual memory and paging](#06-virtual-memory-and-paging) |
| 07 | [CPU scheduling](#07-cpu-scheduling) |
| 08 | [Interrupts](#08-interrupts) |
| 09 | [/proc and /sys filesystems](#09-proc-and-sys-filesystems) |
| 10 | [Device management and udev](#10-device-management-and-udev) |
| 11 | [Control groups](#11-control-groups-cgroups) |
| 12 | [Linux namespaces](#12-linux-namespaces) |
| 13 | [Kernel compilation fundamentals](#13-kernel-compilation-fundamentals) |
| — | [Practical labs](#practical-labs) · [Troubleshooting](#production-troubleshooting) · [Interview preparation](#interview-preparation) · [References](#references) |

---

## 01. Linux kernel architecture

The kernel is the privileged core of Linux. It manages hardware, provides abstractions for applications and enforces access controls. Linux uses a **monolithic, modular architecture**: core services execute in kernel space, while optional functionality can be loaded as modules.

```mermaid
flowchart TD
    A[Applications and services] --> B[Libraries and runtimes]
    B --> C[System call interface]
    subgraph K[Kernel space]
      C --> D[Process scheduler]
      C --> E[Memory manager]
      C --> F[VFS and filesystems]
      C --> G[Networking stack]
      D --> H[Device drivers and architecture code]
      E --> H
      F --> H
      G --> H
    end
    H --> I[CPU, RAM, storage and network devices]
```

| Subsystem | Responsibility |
|---|---|
| Scheduler | Allocates CPU execution time to runnable tasks |
| Memory manager | Allocates memory, maps address spaces and reclaims pages |
| VFS | Provides a common interface to different filesystems |
| Networking | Implements sockets, protocols and packet processing |
| Device drivers | Communicate with hardware and virtual devices |
| Security | Enforces permissions, capabilities and security policies |

```bash
uname -r                 # Running kernel release
uname -m                 # Machine architecture
cat /proc/version        # Kernel build information
```

**DevOps connection:** Containers share the host kernel, while conventional VMs run separate guest kernels. Kernel compatibility matters for drivers, security features and container workloads.

## 02. Kernel modules

Loadable kernel modules (LKMs) extend the running kernel without rebuilding it. Examples include drivers, filesystems and networking features. Modules normally execute with kernel privileges, so faulty or untrusted modules can compromise stability and security.

| Command | Purpose |
|---|---|
| `lsmod` | List loaded modules and usage counts |
| `modinfo MODULE` | Inspect metadata, dependencies and parameters |
| `modprobe MODULE` | Load a module and resolve dependencies (privileged) |
| `modprobe -r MODULE` | Request module removal (privileged) |
| `depmod` | Generate module dependency metadata |

```bash
lsmod | head
modinfo ext4            # Availability depends on kernel configuration
ls /lib/modules/$(uname -r)
```

Modules are typically stored under `/lib/modules/<release>/`. Built-in features may not appear in `lsmod`. Module signatures, Secure Boot and kernel configuration can restrict loading. Avoid loading or removing modules on production systems merely to experiment.

**DevOps connection:** Missing storage or network drivers can prevent workloads from starting; module metadata helps identify compatibility issues.

## 03. System calls

A system call is a controlled entry point through which user-space software requests a kernel service. Libraries often wrap system calls, but not every library function invokes one.

```mermaid
sequenceDiagram
    participant A as Application
    participant L as Library wrapper
    participant K as Kernel
    A->>L: read(fd, buffer, size)
    L->>K: System call instruction
    K->>K: Validate arguments and perform operation
    K-->>L: Return result or error
    L-->>A: Return to application
```

| Category | Examples |
|---|---|
| Process | `clone`, `execve`, `wait4` |
| File I/O | `openat`, `read`, `write`, `close` |
| Memory | `mmap`, `munmap`, `brk` |
| Network | `socket`, `connect`, `accept` |
| Synchronization | `futex` |

```bash
strace -e trace=openat,read,close cat /etc/hostname
strace -c ls /tmp
```

`strace` may require installation. The first example filters calls; the second summarizes call counts and timings. Tracing adds overhead. Errors such as `ENOENT`, `EACCES` and `ENOMEM` indicate missing paths, denied access and memory allocation failures respectively.

**DevOps connection:** System call tracing helps diagnose file permissions, missing dependencies and blocked operations. Seccomp can restrict the system calls available to a process.

## 04. User space vs kernel space

| Property | User space | Kernel space |
|---|---|---|
| Privilege | Restricted | Privileged |
| Examples | Shell, web server, database | Scheduler, drivers, memory manager |
| Hardware access | Mediated by kernel | Direct or architecture-mediated |
| Typical failure scope | Process | Potentially entire system |
| Memory | Per-process virtual mappings | Protected kernel mappings |

On x86, user code typically executes in ring 3 and kernel code in ring 0. Other architectures use different privilege mechanisms. A transition into kernel mode does not necessarily cause a process context switch. A context switch changes the task being executed.

```bash
ps -eo pid,comm,utime,stime | head
```

`utime` and `stime` represent CPU time spent in user and kernel execution respectively on implementations supporting these fields. High system CPU can indicate heavy I/O, networking or kernel work; it is not proof of a fault.

## 05. Memory management

Linux manages physical memory using page-based allocation. The buddy allocator manages blocks of physical pages; slab-family allocators (commonly SLUB) efficiently allocate kernel objects. User-space allocators such as `malloc` obtain memory through mechanisms including `brk` and `mmap`.

| Concept | Meaning |
|---|---|
| Anonymous memory | Memory not directly backed by a regular file, e.g. heap |
| Page cache | Cached file contents, often reclaimable |
| RSS | Resident memory mapped into a process; shared pages may be counted repeatedly |
| PSS | Shared resident pages apportioned among processes |
| Swap | Optional backing for eligible memory pages |
| OOM killer | Selects tasks for termination when applicable memory constraints cannot be satisfied |

```bash
free -h
head -20 /proc/meminfo
vmstat 1 5
cat /proc/self/smaps_rollup  # If supported
```

Focus on `MemAvailable`, not just `MemFree`. Reclaim can evict clean cached pages or write back dirty data; anonymous memory may be swapped when configured. Persistent reclaim and swapping can increase latency.

**DevOps connection:** A container can encounter a memory-cgroup OOM even when the host has available memory.

## 06. Virtual memory and paging

Each process sees a virtual address space. Page tables map virtual pages to physical frames and encode access permissions. The MMU performs translation; the TLB caches recent translations. Page sizes depend on architecture and configuration (4 KiB is common).

```mermaid
flowchart LR
    A[Virtual address] --> B{TLB hit?}
    B -->|Yes| E[Physical frame and offset]
    B -->|No| C[Page table walk]
    C -->|Valid mapping| E
    C -->|Fault| D[Kernel fault handler]
    D -->|Resolvable| C
    D -->|Invalid access| F[Signal to process]
```

- **Demand paging:** Populate mappings or pages when accessed.
- **Minor fault:** Resolved without storage I/O for the page.
- **Major fault:** Requires I/O to obtain the page.
- **Copy-on-write:** Share pages until a write requires a private copy.
- **Huge pages:** Larger mappings that may reduce TLB overhead, with allocation trade-offs.

```bash
getconf PAGESIZE
head /proc/self/maps
ps -o pid,min_flt,maj_flt,comm -p $$
```

A page fault is a normal mechanism, not automatically an error. Invalid accesses may produce `SIGSEGV`. Sustained major faults can contribute to latency.

## 07. CPU scheduling

The scheduler chooses runnable tasks for CPUs. Linux supports multiple scheduling policies. Modern kernels use EEVDF-based selection in the fair scheduling class (introduced in Linux 6.6); older kernels primarily use CFS selection. Fair scheduling aims to allocate CPU time according to task weights while balancing responsiveness.

| Policy | Typical use |
|---|---|
| `SCHED_OTHER` | Ordinary workloads |
| `SCHED_BATCH` | Non-interactive batch work |
| `SCHED_IDLE` | Very low-priority work |
| `SCHED_FIFO` / `SCHED_RR` | Fixed-priority real-time tasks |
| `SCHED_DEADLINE` | Deadline-based scheduling with runtime constraints |

Nice values normally range from -20 to 19; lower values give ordinary fair-class tasks greater weight. CPU affinity restricts eligible CPUs. Context switches incur overhead, and excessive runnable tasks can increase waiting time.

```bash
uptime
nproc
ps -eo pid,comm,ni,psr,pcpu --sort=-pcpu | head
chrt -p $$
vmstat 1 5
```

Linux load average includes runnable tasks and tasks in uninterruptible sleep, not just CPU usage. Compare load with available CPUs, I/O behavior and cgroup limits. Avoid experimenting with real-time priority on a shared system.

## 08. Interrupts

Interrupts notify CPUs of events requiring attention. Hardware interrupts can signal device activity; software mechanisms defer or coordinate processing. Exceptions are synchronous events associated with instruction execution.

```mermaid
flowchart LR
    A[Device event] --> B[Interrupt controller]
    B --> C[CPU interrupt handler]
    C --> D[Deferred or threaded processing when needed]
    D --> E[Driver or subsystem completes work]
```

| Mechanism | Role |
|---|---|
| Hard IRQ | Immediate hardware interrupt handling |
| Softirq | Deferred kernel work, including network processing |
| Threaded IRQ | Handler work executed in a kernel thread |
| NAPI | Network polling mechanism that helps manage packet processing under load |

```bash
head -20 /proc/interrupts
head -20 /proc/softirqs
```

Compare counters over time and across CPUs. These files may be restricted or unavailable inside containers. High network softirq activity can consume CPU even when application CPU appears modest.

## 09. /proc and /sys filesystems

These are virtual filesystems exposing kernel-generated information rather than ordinary persistent disk files.

| Path | Purpose |
|---|---|
| `/proc/cpuinfo` | CPU information |
| `/proc/meminfo` | Memory statistics |
| `/proc/PID/status` | Process attributes |
| `/proc/PID/fd` | Process file descriptors |
| `/proc/sys` | Kernel tunables |
| `/sys/class/net` | Network device class |
| `/sys/block` | Block device objects |
| `/sys/fs/cgroup` | Common cgroup mount location |

```bash
cat /proc/self/status | head -20
ls /proc/$$/fd
ls /sys/class/net
ls /sys/block
sysctl kernel.hostname
```

`procfs` focuses on process and system information; `sysfs` exposes kernel objects, devices and attributes. Some entries are writable control interfaces. Read them for this module rather than changing live settings.

## 10. Device management and udev

The kernel detects devices, represents them in sysfs and emits uevents. On typical systemd-based distributions, `systemd-udevd` processes these events and applies rules for permissions, metadata and stable device symlinks. `devtmpfs` commonly supplies initial device nodes.

```mermaid
flowchart LR
    A[Device discovery] --> B[Kernel driver and sysfs]
    B --> C[Kernel uevent]
    C --> D[udev daemon and rules]
    D --> E[Device properties and stable symlinks]
```

Block devices support block-oriented storage access; character devices expose character-oriented or stream-like interfaces. Major and minor numbers identify device interfaces to the kernel.

```bash
lsblk -o NAME,TYPE,SIZE,MAJ:MIN
ls -l /dev/null
udevadm info --query=all --name=/dev/null
udevadm monitor --kernel --udev  # Stop with Ctrl+C
```

Common rule directories include `/usr/lib/udev/rules.d/` and `/etc/udev/rules.d/`. Stable identifiers such as `/dev/disk/by-id/` can be preferable to discovery-order names such as `/dev/sdb`.

**DevOps connection:** Device naming and permissions affect persistent storage, VM disk attachment and hardware-dependent services.

## 11. Control groups (cgroups)

Cgroups organize processes into hierarchical groups for resource accounting and control. Cgroup v2 provides a unified hierarchy; v1 uses controller-specific hierarchies. Actual controller availability depends on kernel configuration and delegation.

| v2 interface | Function |
|---|---|
| `cpu.max` | CPU bandwidth quota and period |
| `cpu.weight` | Relative CPU allocation under contention |
| `memory.current` | Current memory usage |
| `memory.high` | Memory pressure and reclaim threshold |
| `memory.max` | Hard memory limit |
| `memory.events` | Memory pressure and OOM counters |
| `io.max` | I/O bandwidth or operation limits |
| `pids.max` | Task count limit |

```bash
stat -fc %T /sys/fs/cgroup
cat /proc/self/cgroup
cat /sys/fs/cgroup/cgroup.controllers  # v2 only
```

For a non-root cgroup with the CPU controller enabled, `cpu.max` containing `50000 100000` represents a quota of 50 ms per 100 ms period, equivalent to half of one CPU's bandwidth. It does not pin a task to a particular CPU.

**DevOps connection:** Docker, Kubernetes and systemd use cgroups to manage resources. CPU limits may cause throttling; memory limits can cause cgroup OOM events. Kubernetes requests also influence scheduling and resource allocation, but are not generally equivalent to hard limits.

## 12. Linux namespaces

Namespaces isolate a process's view of selected system resources. They are a central building block of containers.

| Namespace | Isolates |
|---|---|
| PID | Process ID visibility |
| Mount | Mount table |
| Network | Network devices, routing and sockets |
| UTS | Hostname and NIS domain name |
| IPC | System V IPC and POSIX message queues |
| User | User and group ID mappings |
| Cgroup | View of cgroup paths |
| Time | Offsets for selected clocks |

```bash
lsns
ls -l /proc/$$/ns
readlink /proc/$$/ns/pid
```

```mermaid
flowchart TD
    subgraph A[Container A]
      A1[Processes and isolated resource views]
    end
    subgraph B[Container B]
      B1[Processes and isolated resource views]
    end
    A1 --> C[Shared Linux kernel]
    B1 --> C
    C --> D[Hardware]
```

| Mechanism | Main purpose |
|---|---|
| Namespaces | Isolate resource views |
| Cgroups | Account for and control resource consumption |
| Capabilities | Divide privileged operations into smaller permissions |
| Seccomp | Restrict system calls |
| SELinux / AppArmor | Enforce additional security policies |

Namespaces alone are not a complete security boundary. Containers require layered controls and a maintained host kernel.

## 13. Kernel compilation fundamentals

Kernel compilation transforms source code and configuration into a bootable kernel image and optional modules. Build only in a disposable VM with sufficient disk space, memory and an existing working kernel.

```mermaid
flowchart LR
    A[Verified source] --> B[Configuration]
    B --> C[Compile kernel and modules]
    C --> D[Inspect build artifacts]
    D --> E[Package and test in VM]
    E --> F[Validate and retain rollback]
```

Common build dependencies include a C toolchain, GNU Make, binutils, flex, bison and development libraries; exact requirements depend on the release and configuration. Obtain verified source from kernel.org or your distribution.

From an extracted kernel source directory:

```bash
make defconfig          # Architecture default configuration
make menuconfig         # Optional interactive configuration; requires ncurses
make -j2                # Compile with two parallel jobs; adjust for VM capacity
make kernelrelease      # Display configured release
```

`make defconfig` is a starting point, not necessarily a suitable configuration for a particular machine. Distribution configurations may require additional dependencies or changes. Build artifacts vary by architecture; on x86 the image is commonly `arch/x86/boot/bzImage`. Modules are generally `.ko` files before packaging or compression.

| Stage | Purpose |
|---|---|
| Configuration | Select built-in features, modules and disabled features |
| Compilation | Compile and link kernel and modules |
| Packaging | Prepare distribution-compatible artifacts |
| Boot integration | Coordinate modules, initramfs, bootloader and signing |
| Validation | Test boot, devices, networking and workload compatibility |

Installation and bootloader modification are deliberately excluded from the lab because they are distribution-specific and can render a system unbootable. Keep a known-good kernel and VM snapshot before testing a custom build.

---

## Practical labs

Run these in a Linux VM. `strace`, `udevadm` and some diagnostic tools may need to be installed through the distribution package manager.

| Lab | Task | Evidence of completion |
|---|---|---|
| 1 | Run `uname -r`, `lsmod`, `modinfo` on an available module | Record release, module purpose and dependencies |
| 2 | Trace `cat /etc/hostname` with `strace` | Identify file open, read and close calls |
| 3 | Compare `free -h`, `/proc/meminfo` and `vmstat 1 5` | Explain available memory and swap activity |
| 4 | Inspect `/proc/$$/maps` and process fault counters | Identify executable, heap or stack mappings where present |
| 5 | Compare `uptime`, `nproc` and `vmstat` | Explain load versus CPU saturation |
| 6 | Read `/proc/interrupts` twice | Identify changing counters if visible |
| 7 | Inspect `/sys/class/net` and `udevadm info` | Explain sysfs objects and device metadata |
| 8 | Inspect `/proc/self/cgroup` and `/proc/$$/ns` | Distinguish resource grouping and isolation |
| 9 | Configure and compile verified kernel source in a VM | Record kernel release and build artifacts without installing |

### Capstone — Linux internals diagnostic report

Collect a baseline from an idle VM and compare it with normal application activity. Use the following observational commands:

```bash
uname -r
uptime
free -h
vmstat 1 5
ps -eo pid,comm,pcpu,pmem --sort=-pcpu | head
cat /proc/self/cgroup
ls -l /proc/$$/ns
```

Document the kernel release, CPU and memory observations, cgroup version, visible namespaces, two plausible bottlenecks and the evidence needed to confirm them. Do not infer a bottleneck solely from a single metric. Redact sensitive paths, process arguments and identifiers before publishing reports.

## Production troubleshooting

| Symptom | First checks | Interpretation |
|---|---|---|
| High load average | `uptime`, `vmstat`, CPU count | Runnable tasks or uninterruptible waits |
| High memory usage | `free -h`, `/proc/meminfo` | Distinguish reclaimable cache from pressure |
| Container terminated | Cgroup `memory.events`, service logs | Investigate OOM or other termination causes |
| CPU latency under limits | Relevant cgroup `cpu.stat` | Check throttling counters and quota |
| Slow file access | `vmstat`, targeted `strace` | Investigate storage waits and syscall behavior |
| Device missing | `lsblk`, sysfs, udev metadata | Check discovery, driver and device properties |
| Network CPU overhead | `/proc/softirqs`, interrupt counters | Investigate packet processing distribution |

### Diagnostic workflow

```mermaid
flowchart TD
    A[Define symptom and time window] --> B[Collect baseline and workload metrics]
    B --> C[Identify CPU, memory, I/O or isolation hypothesis]
    C --> D[Inspect relevant kernel counters]
    D --> E{Evidence supports hypothesis?}
    E -->|No| C
    E -->|Yes| F[Plan controlled remediation]
    F --> G[Validate and document results]
```

## Interview preparation

| Question | Model answer |
|---|---|
| Why is Linux monolithic but modular? | Core services share privileged kernel space; optional modules extend functionality dynamically. |
| Is a system call a context switch? | Not necessarily. It changes privilege mode; task switching is a separate operation. |
| What is the difference between RSS and PSS? | RSS counts mapped resident pages; PSS apportions shared pages. |
| What is a TLB? | A cache of virtual-to-physical address translations. |
| Are page faults always errors? | No. Demand paging and copy-on-write commonly produce normal faults. |
| Why can load exceed CPU utilization? | Load includes tasks in uninterruptible sleep as well as runnable tasks. |
| What distinguishes hard IRQs and softirqs? | Hard IRQs handle immediate hardware notifications; softirqs perform deferred kernel work. |
| How do procfs and sysfs differ? | Procfs exposes process/system information; sysfs represents kernel objects and attributes. |
| What does udev do? | Processes device events and applies rules for properties, permissions and symlinks. |
| Cgroups vs namespaces? | Cgroups control/account for resources; namespaces isolate views. |
| Can a container OOM while host memory is free? | Yes, if its memory cgroup cannot satisfy allocations within its limit. |
| Why retain an older kernel after an upgrade? | It provides a fallback if the new kernel fails to boot or operate correctly. |

## Presentation guide

Suggested duration: **45–60 minutes**, adjustable to the audience.

| Segment | Time | Focus |
|---|---:|---|
| Introduction | 5 min | Why kernel internals matter |
| Architecture and system calls | 10 min | Privilege boundaries and tracing |
| Memory and scheduling | 12 min | Paging, CPU time and diagnostic metrics |
| Interrupts and devices | 8 min | Kernel events, procfs, sysfs and udev |
| Containers | 10 min | Cgroups, namespaces and security layers |
| Compilation and recap | 5 min | Build lifecycle and interview questions |

Use the architecture diagrams as visual anchors. Demonstrate `strace`, `free`, `vmstat` and namespace inspection rather than modifying production settings.

## Revision checklist

- [ ] Explain the kernel's major subsystems and privilege boundaries.
- [ ] Distinguish modules from built-in kernel features.
- [ ] Trace and interpret a simple system call sequence.
- [ ] Explain virtual memory, page faults, TLBs and copy-on-write.
- [ ] Interpret CPU load, scheduling policies and interrupt counters.
- [ ] Navigate procfs, sysfs and device metadata.
- [ ] Explain cgroup limits and all major namespace types.
- [ ] Describe kernel compilation, validation and rollback.
- [ ] Complete the diagnostic capstone using observable evidence.

## References

Authoritative starting points for further study (external links are provided for reference and have not been live-verified):

- [Linux kernel documentation](https://docs.kernel.org/)
- [Kernel administration guide](https://docs.kernel.org/admin-guide/index.html)
- [Memory management documentation](https://docs.kernel.org/mm/index.html)
- [Scheduler documentation](https://docs.kernel.org/scheduler/index.html)
- [Cgroup v2 documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Linux system call manual](https://man7.org/linux/man-pages/man2/syscalls.2.html)
- [Linux namespaces manual](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [udev manual](https://www.freedesktop.org/software/systemd/man/latest/udev.html)
- [Kernel source releases](https://www.kernel.org/)

---

**Key takeaway:** Linux internals connect application behavior to kernel mechanisms. Effective DevOps engineering depends on understanding these mechanisms, collecting evidence and making controlled, reversible changes.

*End of Module 26 — Advanced Linux Internals*
