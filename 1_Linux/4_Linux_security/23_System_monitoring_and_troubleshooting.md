# Level 5 — Linux Security
# Module 23: System Monitoring and Troubleshooting

> Study guide | Practical command reference | Presentation resource

## Overview

Monitoring measures resource usage and service health. Troubleshooting identifies and resolves faults through evidence. Performance tuning improves measurable outcomes without compromising reliability or security.

**Prerequisites:** Linux shell, processes, filesystems, networking and systemd.

**Learning objectives:** Interpret CPU, memory, storage and network metrics; diagnose boot and service failures; correlate logs; evaluate kernel parameters and performance changes.

## Table of contents

1. [CPU utilization](#1-cpu-utilization)
2. [Memory and swap utilization](#2-memory-and-swap-utilization)
3. [Disk I/O monitoring](#3-disk-io-monitoring)
4. [Network performance](#4-network-performance)
5. [Load averages](#5-load-averages)
6. [free, vmstat, iostat](#6-free-vmstat-iostat)
7. [sar, lsof, strace](#7-sar-lsof-strace)
8. [Out-of-memory events](#8-out-of-memory-events)
9. [Kernel messages using dmesg](#9-kernel-messages-using-dmesg)
10. [Troubleshooting boot failures](#10-troubleshooting-boot-failures)
11. [Troubleshooting network failures](#11-troubleshooting-network-failures)
12. [Troubleshooting disk space issues](#12-troubleshooting-disk-space-issues)
13. [Troubleshooting failed services](#13-troubleshooting-failed-services)
14. [Performance tuning](#14-performance-tuning)
15. [Kernel parameters using sysctl](#15-kernel-parameters-using-sysctl)
16. [Practical labs](#practical-labs)
17. [Quick reference](#quick-reference)
18. [Interview questions](#interview-questions)
19. [Presentation plan](#presentation-plan)
20. [References](#references)

## Monitoring architecture

```mermaid
flowchart TD
 A[Linux system] --> B[CPU and memory]
 A --> C[Storage and network]
 A --> D[Kernel and services]
 B --> E[Collect metrics]
 C --> E
 D --> E
 E --> F[Correlate evidence]
 F --> G[Identify root cause]
 G --> H[Validate corrective action]
```

Use the **USE method**: utilization, saturation and errors. Compare measurements with a healthy baseline rather than relying on universal thresholds.

### Lab preparation

Use an authorized Linux VM. Install missing tools with approval. Most examples are observational; some require elevated privileges.

```bash
# Ubuntu / Debian
sudo apt install sysstat procps iproute2 lsof strace
# Fedora / RHEL family
sudo dnf install sysstat procps-ng iproute lsof strace
```

## 1. CPU utilization

CPU utilization measures how processor time is allocated. Multicore systems can execute several tasks simultaneously.

```bash
lscpu
nproc
top
mpstat -P ALL 1 5
pidstat -u 1 5
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head -n 11
```

| Metric | Meaning |
|---|---|
| us | User-space execution |
| sy | Kernel execution |
| ni | User execution with adjusted nice value |
| id | Idle time |
| wa | Idle time associated with outstanding I/O |
| hi / si | Hardware / software interrupts |
| st | CPU time taken by the hypervisor from a guest |

Illustrative output:

```text
%Cpu(s): 35.0 us, 10.0 sy, 0.0 ni, 50.0 id, 5.0 wa, 0.0 hi, 0.0 si, 0.0 st
```

Here 45% is user and kernel execution. High CPU usage is not automatically a fault. Check latency and runnable queues. One busy thread can saturate one core while overall utilization remains low. Process CPU percentages may exceed 100% for multithreaded workloads; ps reports lifetime averages rather than instantaneous samples.

## 2. Memory and swap utilization

RAM holds active data and filesystem cache. Linux uses spare memory for caching and reclaims much of it when needed. Swap provides backing storage for eligible pages.

```bash
free -h
swapon --show
cat /proc/meminfo
vmstat 1 5
ps -eo pid,comm,rss --sort=-rss | head
cat /proc/pressure/memory
```

| Metric | Meaning |
|---|---|
| MemAvailable | Estimated memory usable without swapping |
| RSS | Resident memory; shared pages may be counted repeatedly |
| buff/cache | Buffers and caches, not necessarily wasted RAM |
| si / so | Swap-in / swap-out activity |

Illustrative output:

```text
               total   used   free   shared   buff/cache   available
Mem:           7.7Gi  2.1Gi  1.0Gi    120Mi        4.6Gi       5.2Gi
Swap:          2.0Gi  128Mi  1.9Gi
```

Available memory is substantial despite low free memory. Occupied swap alone does not prove pressure. Look for sustained swapping, memory stalls and application latency. Avoid routinely clearing caches or disabling swap.

## 3. Disk I/O monitoring

Capacity, throughput, IOPS and latency measure different storage properties.

```bash
lsblk -f
iostat -xz 1 5
pidstat -d 1 5
cat /proc/pressure/io
```

| Metric | Meaning |
|---|---|
| r/s, w/s | Read/write requests per second |
| rkB/s, wkB/s | Read/write throughput |
| r_await, w_await | Average completion time including queueing, in ms |
| aqu-sz | Average outstanding request queue size |
| %util | Fraction of time with I/O activity |

High latency and growing queues may indicate contention. Near-100% utilization alone does not establish saturation on parallel SSDs or RAID. Compare against baseline. The first iostat report generally covers time since boot; subsequent reports cover intervals.

## 4. Network performance

Monitor throughput, round-trip latency, packet loss, retransmissions and interface errors.

```bash
ip -br link
ip -br addr
ip route
ip -s link
ss -s
ss -lnt
sar -n DEV 1 5
sar -n TCP,ETCP 1 5
ping -c 4 127.0.0.1
```

RX/TX counters measure traffic volume; differences over time estimate throughput. Errors and drops can indicate congestion or link issues. Retransmissions can indicate transport problems. Loopback ping tests the local stack, not the physical network. Successful ping does not prove application health; ICMP may also be filtered.

## 5. Load averages

Linux load average measures runnable tasks plus tasks in uninterruptible sleep, often associated with I/O. It is not CPU utilization.

```bash
uptime
cat /proc/loadavg
nproc
vmstat 1 5
```

Example on a four-logical-CPU system: `load average: 6.00, 4.00, 2.00`.

| Window | Value | Interpretation |
|---|---:|---|
| 1 minute | 6.00 | Recent load elevated |
| 5 minutes | 4.00 | Equals logical CPU count |
| 15 minutes | 2.00 | Lower earlier load |

These are exponentially weighted averages. Sustained load above available CPU count may suggest queueing for CPU-bound workloads. Blocked I/O tasks can also raise load while CPU is idle. Container quotas can make host CPU counts misleading.

## 6. free, vmstat, iostat

| Utility | Purpose | Example |
|---|---|---|
| free | Memory and swap snapshot | `free -h` |
| vmstat | Scheduler, memory, swap, I/O and CPU | `vmstat 1 5` |
| iostat | CPU and block device statistics | `iostat -xz 1 5` |

Illustrative vmstat output:

```text
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0 131072 900000  60000 400000    0    0    10    20  200  400 10  5 85  0  0
```

- `r`: runnable tasks; `b`: tasks blocked waiting for I/O.
- `si/so`: swap traffic; `bi/bo`: block I/O rates.
- `in/cs`: interrupts and context switches per second.
- `us/sy/id/wa/st`: CPU accounting categories.

The first vmstat line includes since-boot averages for rate fields; later lines represent intervals. Memory and process counts are snapshots.

## 7. sar, lsof, strace

### sar — system activity reporting

```bash
sar -u 1 5
sar -r 1 5
sar -q 1 5
sar -d 1 5
sar -n DEV 1 5
sar -u
```

Historical data requires sysstat collection to be configured. Common archive locations are `/var/log/sysstat/` and `/var/log/sa/`. Live sampling does not require historical archives.

### lsof — open files and sockets

```bash
lsof -p $$
lsof -iTCP -sTCP:LISTEN -nP
lsof +L1
```

Deleted files held open by a process may continue consuming disk space. Visibility depends on permissions. Protect sensitive paths and socket information in reports.

### strace — system call tracing

```bash
strace -c /bin/true
strace -e trace=openat,close /bin/ls /tmp
```

Common syscall errors: ENOENT (missing path), EACCES (permission denied), ENOSPC (no space left). Not every failed syscall is a fault; applications may probe optional paths. Tracing adds overhead and can expose sensitive data. Trace only authorized processes.

## 8. Out-of-memory events

When memory cannot be reclaimed sufficiently, the kernel may invoke the OOM killer. A memory-limited cgroup can experience OOM even when host RAM is available.

```bash
journalctl -k -b --no-pager | grep -Ei 'out of memory|oom-kill|killed process'
journalctl -u systemd-oomd -b --no-pager
free -h
ps -eo pid,comm,rss --sort=-rss | head
```

Illustrative log: `Out of memory: Killed process 1234 (example-app)`.

Investigate timestamps, memory growth, service limits and swap activity. A killed process is not necessarily the original cause. Correct leaks or unsuitable workload limits and validate with monitoring. Do not intentionally exhaust memory on shared systems.

## 9. Kernel messages using dmesg

The kernel ring buffer contains hardware, driver, filesystem and kernel events.

```bash
dmesg --level=err,warn
dmesg | tail -n 40
journalctl -k -b --no-pager
journalctl -k -b -1 --no-pager
```

Access may require administrator privileges. The ring buffer can wrap. Previous-boot journal data is available only if retained. Converted dmesg wall-clock timestamps can be inaccurate after suspend or clock changes; prefer journal timestamps for correlation.

## 10. Troubleshooting boot failures

```mermaid
flowchart LR
 A[Firmware] --> B[Bootloader]
 B --> C[Kernel and initramfs]
 C --> D[Root filesystem]
 D --> E[systemd]
 E --> F[Login and services]
```

Identify the last successful stage. Common causes include incorrect mounts, missing devices, boot file problems, driver failures and failed units.

```bash
journalctl --list-boots
journalctl -b -1 -p warning --no-pager
systemctl --failed
systemd-analyze time
systemd-analyze critical-chain
lsblk -f
findmnt --verify
```

These commands require a usable shell. For an unbootable system, use the distribution's documented recovery environment with an authorized administrator. Back up data before repair. Do not run filesystem repair on a mounted writable filesystem unless explicitly supported. A slow boot is not necessarily a failed boot.

## 11. Troubleshooting network failures

Follow the layers: interface → addressing → routing → DNS → transport → application.

```bash
ip -br link
ip -br addr
ip route
ip route get 192.0.2.10
getent hosts localhost
ss -lnt
journalctl -u NetworkManager -b --no-pager
```

The documentation address above is used only for a route lookup. On systems using systemd-resolved, `resolvectl status` shows resolver configuration. Test approved gateways and internal hostnames.

| Symptom | Investigate |
|---|---|
| Interface down | Link state, adapter, network manager |
| Missing address | DHCP or static configuration |
| No route | Routing table and gateway |
| IP works, name fails | DNS configuration |
| Connection refused | Service listener and policy |
| Timeout | Routing, filtering, congestion or remote service |

Do not disable firewalls as a default diagnostic step. Preserve remote access during approved changes.

## 12. Troubleshooting disk space issues

```bash
df -hT
df -i
findmnt -T /var
sudo du -xhd1 /var | sort -h
sudo lsof +L1
journalctl --disk-usage
```

`df` reports filesystem allocation; `du` reports traversed file usage. Differences may arise from deleted-open files, reserved blocks, snapshots, metadata or inaccessible paths. Inode exhaustion can prevent file creation even with free bytes. Quotas and read-only mounts can also prevent writes.

Identify the affected filesystem, verify ownership and retention policies, archive only approved data and recheck capacity. Coordinate supported log reopening or service restarts for deleted-open files. Never blindly delete logs or databases.

## 13. Troubleshooting failed services

```bash
systemctl --failed
systemctl status example.service --no-pager
journalctl -u example.service -b -n 50 --no-pager
systemctl cat example.service
systemctl show example.service -p Result -p ExecMainStatus
systemctl list-dependencies example.service
```

Replace the example unit with an authorized service. Check configuration syntax using the application's documented validator, then permissions, dependencies, limits and listening ports. After an approved correction, use the supported reload or restart procedure and verify functionality. Active status does not guarantee application health. `daemon-reload` reloads systemd unit definitions, not application configuration.

## 14. Performance tuning

```mermaid
flowchart TD
 A[Define target and baseline] --> B[Collect metrics]
 B --> C[Identify bottleneck]
 C --> D[Test one justified change]
 D --> E{Improvement without regression?}
 E -->|Yes| F[Document and monitor]
 E -->|No| G[Roll back]
 G --> B
```

| Bottleneck | Potential response after diagnosis |
|---|---|
| CPU | Improve application efficiency or review concurrency |
| Memory | Correct leaks and right-size limits |
| Storage | Optimize access patterns and evaluate capacity |
| Network | Investigate loss, congestion and protocol behavior |
| Services | Review dependencies and workload configuration |

Measure throughput, tail latency, errors and pressure under comparable workloads. Avoid generic tuning scripts or changes that weaken security. A better average can conceal worse tail latency.

## 15. Kernel parameters using sysctl

`sysctl` reads and, with suitable privileges, modifies exposed runtime kernel parameters through `/proc/sys`.

```bash
sysctl vm.swappiness
sysctl fs.file-max
sysctl net.ipv4.tcp_syncookies
sysctl kernel.pid_max
cat /proc/sys/vm/swappiness
```

| Parameter | Purpose |
|---|---|
| vm.swappiness | Relative preference for swapping versus reclaiming filesystem pages |
| fs.file-max | System-wide file handle limit |
| net.ipv4.tcp_syncookies | TCP SYN cookie behavior |
| kernel.pid_max | Upper limit for PID allocation |

Runtime changes generally do not survive reboot. Persistent settings commonly use `/etc/sysctl.d/*.conf`. Precedence and supported parameters vary. Record original values, consult kernel documentation, test in an isolated VM and define rollback before approved changes. This guide uses read-only examples rather than arbitrary tuning values.

## Practical labs

| Lab | Exercise | Expected learning |
|---|---|---|
| Baseline | Run uptime, free, vmstat, mpstat | Compare CPU, memory and load |
| Storage | Run df, lsblk, iostat | Distinguish capacity from I/O |
| Network | Inspect ip, ss and loopback ping | Separate network layers |
| Logs | Inspect journalctl and failed units | Correlate timestamps |
| Tracing | Run strace -c /bin/true | Interpret syscall summary |
| Kernel | Read sysctl values | Identify tunable parameters |

### Case study: slow application

1. Record the symptom, time window, affected service and recent changes.
2. Run uptime, vmstat and free to assess pressure.
3. Run iostat and sar to examine storage and network.
4. Review service and kernel logs for the same window.
5. Form a hypothesis and collect confirming evidence.
6. Propose a reversible correction and verify the result.

**Hypothetical finding:** High load, idle CPU, elevated I/O latency and blocked tasks suggest storage contention rather than CPU saturation. Confirm with per-process I/O and application latency.

## Quick reference

| Goal | Command |
|---|---|
| CPU overview | `top` |
| Per-core CPU | `mpstat -P ALL 1 5` |
| Memory | `free -h` |
| Swap activity | `vmstat 1 5` |
| Disk latency | `iostat -xz 1 5` |
| Network statistics | `ip -s link` |
| Load | `uptime` |
| Historical activity | `sar -u` |
| Open files | `lsof` |
| System calls | `strace -c /bin/true` |
| Kernel logs | `journalctl -k -b` |
| Failed services | `systemctl --failed` |
| Capacity | `df -hT` |
| Inodes | `df -i` |
| Kernel parameters | `sysctl vm.swappiness` |

### Troubleshooting checklist

- [ ] Confirm authorization, impact and time window.
- [ ] Record recent changes and baseline.
- [ ] Collect repeated resource samples.
- [ ] Correlate kernel and service logs.
- [ ] Distinguish symptoms from root cause.
- [ ] Obtain approval for changes and prepare rollback.
- [ ] Validate functionality and document findings.

## Interview questions

| Question | Answer |
|---|---|
| Is load average CPU utilization? | No; it includes runnable and uninterruptible tasks. |
| Why can free RAM be low on a healthy system? | Linux uses reclaimable caches. |
| Does occupied swap imply thrashing? | No; check swap traffic and latency. |
| What does await measure? | I/O completion time including queueing. |
| Does 100% disk utilization always mean saturation? | No, particularly for parallel storage. |
| What is CPU steal time? | Guest CPU time taken by the hypervisor. |
| How do sar and vmstat differ? | sar supports historical collection; vmstat provides compact live samples. |
| Why can df and du disagree? | Deleted-open files, metadata, snapshots and permissions. |
| What does strace inspect? | System calls and signals. |
| Can OOM occur with available host RAM? | Yes, a cgroup may reach its own limit. |
| How do you view previous-boot logs? | journalctl -b -1, if retained. |
| Does ping prove a service works? | No; application checks are separate. |
| Does daemon-reload restart services? | No; it reloads unit definitions. |
| What is sysctl used for? | Reading and modifying exposed kernel parameters. |
| What is the first step in tuning? | Define a measurable target and baseline. |

## Presentation plan

| Time | Topic | Demonstration |
|---|---|---|
| 0–3 min | Monitoring fundamentals | Architecture and USE method |
| 3–8 min | CPU, memory, load | uptime, free, vmstat |
| 8–12 min | Storage and network | iostat, ip, ss |
| 12–16 min | Diagnostic utilities | sar, lsof, strace |
| 16–20 min | OOM and kernel logs | journalctl, dmesg |
| 20–25 min | Failure diagnosis | Case study |
| 25–28 min | Tuning and sysctl | Tuning workflow |
| 28–30 min | Recap and questions | Quick reference |

## Glossary

| Term | Definition |
|---|---|
| IOPS | Input/output operations per second |
| Latency | Time required to complete an operation |
| Throughput | Work completed per unit time |
| Saturation | Demand exceeding immediately available capacity |
| PSI | Pressure Stall Information: time lost to resource contention |
| OOM | Out of memory |
| RSS | Resident set size |
| Inode | Filesystem metadata structure identifying a file |
| Cgroup | Kernel mechanism for grouping and controlling resources |
| Initramfs | Early userspace filesystem used during boot |
| RTT | Round-trip time |

## References

- [Linux kernel documentation](https://docs.kernel.org/)
- [Kernel sysctl documentation](https://docs.kernel.org/admin-guide/sysctl/index.html)
- [Pressure Stall Information](https://docs.kernel.org/accounting/psi.html)
- [Linux manual pages](https://man7.org/linux/man-pages/)
- [Sysstat project](https://github.com/sysstat/sysstat)
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/)
- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [Red Hat documentation](https://docs.redhat.com/)

---

**Key takeaway:** Observe first, correlate evidence, identify the limiting resource, make justified and reversible changes, and verify the result.

*Examples are illustrative, not captured from a live lab. Commands and links have not been live-tested. Verify distribution-specific behavior with local manuals. Mermaid diagrams require a compatible Markdown viewer such as GitHub.*
