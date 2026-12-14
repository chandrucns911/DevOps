# Module 10 — Process Management

> **Core principle:** Observe processes, understand their relationships and resource usage, and intervene only when necessary.

**Level:** Intermediate | **Format:** Theory + practical lab | **Suggested duration:** 60 minutes

---

## Table of Contents

1. [Linux process lifecycle](#1-linux-process-lifecycle)
2. [Process IDs and parent processes](#2-process-ids-and-parent-processes)
3. [Foreground and background processes](#3-foreground-and-background-processes)
4. [Process monitoring: ps, top and htop](#4-process-monitoring-ps-top-and-htop)
5. [Job control: jobs, fg and bg](#5-job-control-jobs-fg-and-bg)
6. [Process signals](#6-process-signals)
7. [Process termination: kill and pkill](#7-process-termination-kill-and-pkill)
8. [Process priorities: nice and renice](#8-process-priorities-nice-and-renice)
9. [Zombie and orphan processes](#9-zombie-and-orphan-processes)
10. [Resource limits](#10-resource-limits)
11. [Hands-on practical lab](#11-hands-on-practical-lab)
12. [Troubleshooting](#12-troubleshooting)
13. [Best practices](#13-best-practices)
14. [Command cheat sheet](#14-command-cheat-sheet)
15. [Interview questions](#15-interview-questions)
16. [Presentation plan](#16-presentation-plan)
17. [Summary and references](#17-summary-and-references)

## Learning objectives

By the end of this module, learners should be able to:

- Explain how Linux creates, schedules and terminates processes.
- Identify processes using PID, PPID, ownership and state.
- Monitor CPU and memory usage using standard Linux utilities.
- Manage foreground and background jobs in an interactive shell.
- Select appropriate signals and adjust scheduling priorities.
- Distinguish zombie processes from orphan processes.
- Inspect and understand soft and hard resource limits.

**Practice environment:** Use an authorized Linux virtual machine with Bash and standard GNU/Linux utilities. All active exercises use short-lived processes owned by your own account. No root access is required. Do not experiment on production services.

---

## 1. Linux process lifecycle

A **program** is executable code stored on disk. A **process** is a running instance of a program, with its own execution context, virtual address space, credentials and resources. Multiple processes can execute the same program independently. A process may contain multiple threads that share its address space.

### Lifecycle stages

| Stage | Description |
|---|---|
| Creation | A parent creates a child, commonly through `fork()` or related system calls. |
| Program loading | `execve()` replaces the current program image without creating a new PID. |
| Runnable | The task is executing or waiting for CPU time. |
| Sleeping | The task waits for an event, timer or I/O operation. |
| Stopped | Execution is suspended by job control or another stop signal. |
| Exit | The process finishes or is terminated. |
| Reaping | The parent collects the exit status using a wait operation. |

```mermaid
flowchart TD
    A[Process creation] --> B[Runnable / Running]
    B --> C[Sleeping]
    C --> B
    B --> D[Stopped]
    D --> B
    B --> E[Exit]
    E --> F[Zombie until reaped]
    F --> G[Parent collects exit status]
```

This is a simplified conceptual model, not a complete kernel state machine.

### Common Linux process states

| Code | State | Meaning |
|---|---|---|
| R | Running or runnable | Executing or ready to execute |
| S | Interruptible sleep | Waiting for an event; can respond to signals |
| D | Uninterruptible sleep | Usually waiting for kernel I/O |
| T | Stopped | Suspended by job control |
| t | Tracing stop | Stopped by a debugger or tracer |
| Z | Zombie | Exited but not yet reaped |
| I | Idle | Idle kernel thread on supported kernels |

The `STAT` field in `ps` may contain additional characters such as `+` (foreground process group), `s` (session leader), or `N` (lower scheduling priority).

---

## 2. Process IDs and parent processes

| Identifier | Meaning |
|---|---|
| PID | Process identifier within a PID namespace |
| PPID | Parent process identifier |
| PGID | Process group identifier, useful for job control |
| SID | Session identifier |
| UID | User identity associated with the process |

On most modern Linux distributions, PID 1 is `systemd`. Containers and other Linux environments may use a different init process. PIDs can be reused after a process exits.

```mermaid
flowchart TD
    A[PID 1: init or systemd] --> B[Login or session service]
    B --> C[Interactive shell]
    C --> D[Command process]
    C --> E[Background job]
```

### Inspect process relationships

```bash
ps -p 1 -o pid,ppid,comm
echo $$
ps -p "$$" -o pid,ppid,pgid,sid,comm
ps -eo pid,ppid,user,stat,comm --forest
```

`$$` identifies the shell in this interactive example. `pstree -p` provides another view when installed. The `/proc/PID/` virtual filesystem exposes process information, subject to access restrictions.

```bash
cat /proc/$$/status
```

---

## 3. Foreground and background processes

A foreground job normally owns the terminal's foreground process group and the shell waits for it. A background job runs while the shell remains available for other commands. Background execution does not necessarily detach a process from its terminal.

| Feature | Foreground | Background |
|---|---|---|
| Shell prompt | Waits for job | Returns immediately |
| Start syntax | `sleep 5` | `sleep 30 &` |
| Terminal input | Normally available | May cause job to stop if attempted |
| Output | May appear on terminal | May also appear on terminal |

```bash
sleep 5
sleep 30 &
echo "$!"
wait "$!"
```

`$!` holds the PID of the most recent asynchronous command in this simple example. `wait` waits for a child and returns its exit status. A shell job can contain several processes, such as a pipeline.

---

## 4. Process monitoring: ps, top and htop

### ps — snapshot of process information

```bash
ps
ps -ef
ps aux
ps -eo pid,ppid,user,stat,ni,%cpu,%mem,comm --sort=-%cpu
ps -u "$(id -un)" -o pid,ppid,stat,comm
```

| Field | Interpretation |
|---|---|
| PID / PPID | Process and parent identifiers |
| USER | Effective user in common output formats |
| %CPU | CPU usage; `ps` commonly reports a lifetime average |
| %MEM | Resident memory as a percentage of physical memory |
| VSZ | Virtual memory size, usually KiB |
| RSS | Resident memory size, usually KiB |
| NI | Nice value |
| STAT | State and supplementary flags |
| COMMAND | Command name or command line, depending on format |

### top — live monitoring

```bash
top
```

Common keys: `P` sorts by CPU, `M` sorts by memory, `1` toggles individual CPU display, and `q` exits. The header shows load averages, task counts, CPU activity and memory statistics.

Load average is not CPU percentage. Linux load includes runnable tasks and tasks in uninterruptible sleep, averaged over 1, 5 and 15 minutes. Interpret it in relation to CPU count and workload.

### htop — interactive process viewer

```bash
htop
```

If installed, `htop` offers scrolling, tree views and interactive sorting. Common keys include F5 (tree), F6 (sort) and F10 (quit). Key bindings can vary. Use observation features during training.

| Tool | Display | Typical use |
|---|---|---|
| `ps` | Snapshot | Scripts and precise filtering |
| `top` | Live | System-wide resource diagnosis |
| `htop` | Live, interactive | Visual exploration of process trees |

Memory marked as used is not necessarily unavailable: Linux uses memory for reclaimable caches. Consult `free -h` and its available column alongside process metrics. RSS values may include shared pages, so summing them can overstate physical usage.

---

## 5. Job control: jobs, fg and bg

Job control is a shell feature. The job number (for example `%1`) is not a system-wide PID. Run this exercise in a fresh interactive Bash session.

```bash
sleep 60 &
jobs -l
fg %1
```

While `sleep` is in the foreground, press **Ctrl+Z** to suspend it. Then run:

```bash
jobs -l
bg %1
jobs -l
fg %1
```

Press **Ctrl+C** to end the practice job, or let it finish naturally. If the job number differs, use the number shown by `jobs`.

| Command / key | Purpose |
|---|---|
| `jobs -l` | List jobs in the current shell with PIDs |
| `fg %1` | Bring job 1 to the foreground |
| `bg %1` | Resume a stopped job in the background |
| Ctrl+Z | Normally sends SIGTSTP to foreground process group |
| Ctrl+C | Normally sends SIGINT to foreground process group |
| `wait` | Wait for child processes |

```mermaid
flowchart LR
    A[Foreground] -->|Ctrl+Z| B[Stopped]
    B -->|bg| C[Background]
    B -->|fg| A
    C -->|fg| A
    A -->|Completion or interrupt| D[Finished]
    C -->|Completion| D
```

---

## 6. Process signals

A signal is a notification delivered to a process or thread. Signals can request termination, suspend execution, resume execution or report events. Applications may install handlers for many signals, but SIGKILL and SIGSTOP cannot be caught, blocked or ignored.

| Signal | Common Linux number | Purpose |
|---|---:|---|
| SIGHUP | 1 | Terminal hangup; some services use it to reload configuration |
| SIGINT | 2 | Interactive interrupt |
| SIGKILL | 9 | Forced termination |
| SIGTERM | 15 | Request termination, allowing application cleanup |
| SIGCONT | 18 | Resume a stopped process |
| SIGSTOP | 19 | Unconditional stop |
| SIGTSTP | 20 | Terminal stop request |
| SIGCHLD | 17 | Notification of child state changes |

Numbers may vary by architecture; prefer symbolic signal names. SIGHUP reload behavior is application-specific. SIGTERM is a request, not a guarantee of immediate termination.

```bash
kill -l
```

---

## 7. Process termination: kill and pkill

`kill` sends a signal to a specified PID or, in appropriate shell contexts, a job. Despite its name, it can send non-termination signals too. `pkill` selects processes by matching names and optional filters, and can affect multiple processes. `pgrep` performs matching without sending signals.

### Safe PID-based demonstration

```bash
sleep 60 &
practice_pid=$!
ps -p "$practice_pid" -o pid,stat,comm
kill -TERM "$practice_pid"
wait "$practice_pid"
```

The `wait` command may return a nonzero status because the child was terminated by a signal. The example targets only the newly created practice process.

### Name-based matching

```bash
pgrep -a -u "$(id -un)" -x sleep
```

`-x` requests an exact process-name match; `-u` restricts effective user. The corresponding `pkill` interface accepts a signal and matching criteria. Because several processes can share a name, preview matches and prefer a known PID for individual tasks. Do not terminate unrelated processes.

### Signal selection

Start with a normal application shutdown or SIGTERM when appropriate. SIGKILL is a last resort because it prevents user-space cleanup and may cause lost work. A task in uninterruptible sleep may not exit until its kernel wait completes, even after a termination signal is pending.

---

## 8. Process priorities: nice and renice

Nice values influence CPU scheduling for normal time-sharing tasks. They are not CPU usage limits and do not guarantee a specific execution order.

| Nice value | Relative scheduling preference |
|---:|---|
| -20 | Highest preference within the normal nice range |
| 0 | Typical default, inherited from parent |
| 19 | Lowest preference |

`nice` starts a command with an adjusted nice value; `renice` changes an existing process's nice value. Ordinary users can generally increase the nice value of their own processes (lower their scheduling preference). Decreasing it normally requires suitable privileges or resource-limit configuration.

```bash
nice -n 5 sleep 30 &
practice_pid=$!
ps -p "$practice_pid" -o pid,ni,stat,comm
renice -n 15 -p "$practice_pid"
ps -p "$practice_pid" -o pid,ni,stat,comm
wait "$practice_pid"
```

This assumes the initial shell has nice value 0. GNU `nice -n 5` adds 5 to the inherited value; common Linux `renice -n 15` sets the value to 15. `sleep` is used to inspect the value, not to demonstrate CPU performance. Real-time scheduling policies and cgroups introduce additional scheduling considerations.

---

## 9. Zombie and orphan processes

| Feature | Zombie | Orphan |
|---|---|---|
| Execution | Already exited | May still be running |
| Cause | Parent has not collected exit status | Parent exits before child |
| State | Z | Any applicable live state |
| Handling | Parent or adopter must reap it | Adopted by a subreaper or namespace init |

A zombie retains a small kernel record, including exit information, but does not execute or consume normal process CPU time. Large numbers of persistent zombies can exhaust process table resources. Sending signals to a zombie does not reap it.

An orphan is not inherently a fault. Linux reparents orphaned children to an appropriate child subreaper or PID namespace init, which is often PID 1.

```bash
ps -eo pid,ppid,stat,comm | awk '$3 ~ /^Z/'
```

No output means no matching zombie was visible in this snapshot. Investigate persistent zombies by identifying the parent and consulting application logs; coordinate any service restart with the responsible administrator.

---

## 10. Resource limits

Resource limits restrict certain resources available to a process. Children inherit limits, and limits generally survive program replacement through `exec`.

| Type | Meaning |
|---|---|
| Soft limit | Currently enforced limit |
| Hard limit | Ceiling for the soft limit; raising it generally requires privilege |

### Inspect limits in Bash

```bash
ulimit -a
ulimit -Sn
ulimit -Hn
cat /proc/$$/limits
```

| Bash option | Resource |
|---|---|
| `-n` | Open file descriptors |
| `-u` | User process/thread limit on Linux |
| `-s` | Stack size (KiB in Bash) |
| `-c` | Core dump size (shell-dependent units) |
| `-t` | CPU time in seconds |
| `-v` | Virtual memory size (KiB in Bash) |

### Temporary, isolated example

```bash
(
    ulimit -Sn 64
    ulimit -Sn
)
ulimit -Sn
```

The subshell confines the change to itself and its children. The example assumes the hard limit permits 64 descriptors. Avoid applying arbitrary limits to production workloads.

### Persistent configuration concepts

- PAM-based login sessions may use `/etc/security/limits.conf` and `/etc/security/limits.d/` when `pam_limits` is enabled.
- systemd services may define limits such as `LimitNOFILE=` and cgroup controls such as `TasksMax=` and `MemoryMax=`.
- Resource limits and cgroups are distinct mechanisms: cgroups can control or account for groups of processes, while rlimits apply according to the semantics of each resource.

---

## 11. Hands-on practical lab

**Goal:** Observe, control and clean up a process without administrative privileges.

| Task | Command or action | Expected observation |
|---|---|---|
| Start a job | `sleep 60 &` | Shell returns immediately |
| Save its PID | `lab_pid=$!` | PID stored in shell variable |
| Inspect | `ps -p "$lab_pid" -o pid,ppid,stat,ni,comm` | Process details; usually sleeping |
| List jobs | `jobs -l` | Background job shown |
| Lower preference | `renice -n 19 -p "$lab_pid"` | Nice value becomes 19 |
| Verify | `ps -p "$lab_pid" -o pid,ni,comm` | Updated nice value |
| Finish | `kill -TERM "$lab_pid"` | Practice process receives termination request |
| Reap | `wait "$lab_pid"` | Child status collected |
| Inspect limits | `ulimit -a` | Current shell limits displayed |

Run tasks in the same interactive Bash session before the timer expires. If it has already exited, start a new practice job rather than using an old PID. Expected results are illustrative, not captured terminal output.

**Review challenge:** Explain why the shell can continue accepting commands while the background job sleeps, and why changing its nice value does not make the sleep timer run faster.

---

## 12. Troubleshooting

| Symptom | Possible cause | Diagnostic approach |
|---|---|---|
| High CPU usage | Busy workload or inefficient application | Inspect `top` and CPU-sorted `ps` output |
| High load but low CPU usage | I/O waits or blocked tasks | Inspect process states and system I/O metrics |
| Process not found | Process exited or PID changed | Refresh process listing |
| Operation not permitted | Ownership or privilege restriction | Check process owner and authorized access |
| Persistent Z state | Parent is not reaping children | Inspect PPID and application logs |
| Persistent D state | Kernel or I/O wait | Investigate storage and kernel diagnostics with administrator |
| Too many open files | Descriptor limit or application leak | Inspect limits and application behavior |
| Job not found | Different shell or completed job | Run `jobs -l` in the original shell |

---

## 13. Best practices

- Observe and verify process identity before sending signals; PIDs can be reused.
- Prefer graceful application shutdown over forced termination.
- Avoid broad process-name matches and indiscriminate termination.
- Use least privilege and practice on disposable, authorized environments.
- Investigate root causes rather than repeatedly restarting processes.
- Measure resource usage over time instead of relying on a single snapshot.
- Treat process command lines and environment data as potentially sensitive.
- Document resource-limit changes and validate them against workload requirements.

---

## 14. Command cheat sheet

| Command | Purpose |
|---|---|
| `ps -ef` | List processes in full format |
| `ps aux` | BSD-style detailed process listing |
| `ps -eo pid,ppid,stat,comm --forest` | Display process hierarchy |
| `top` / `htop` | Live monitoring |
| `pstree -p` | Process tree with PIDs |
| `jobs -l` | Current shell jobs |
| `fg %1` / `bg %1` | Foreground / background job control |
| `kill -l` | List signal names |
| `kill -TERM "$lab_pid"` | Request termination of known practice process |
| `pgrep -a -x sleep` | Preview matching processes |
| `pkill` | Send a signal to matching processes |
| `nice -n 5 sleep 10` | Start a low-preference practice command |
| `renice` | Adjust existing process nice value |
| `ulimit -a` | Show shell resource limits |
| `cat /proc/$$/limits` | Inspect shell process limits |
| `wait` | Wait for child completion |

---

## 15. Interview questions

<details>
<summary>1. What is the difference between a program and a process?</summary>

A program is stored executable code; a process is an executing instance with its own runtime context.
</details>

<details>
<summary>2. What is the difference between PID and PPID?</summary>

PID identifies a process; PPID identifies its current parent within the relevant namespace.
</details>

<details>
<summary>3. How do ps and top differ?</summary>

`ps` provides a snapshot, while `top` refreshes process and system statistics continuously.
</details>

<details>
<summary>4. What is the difference between a job ID and a PID?</summary>

A job ID is local to a shell and may refer to a pipeline. A PID identifies an individual process in a PID namespace.
</details>

<details>
<summary>5. What is the difference between SIGTERM and SIGKILL?</summary>

SIGTERM allows an application to handle the termination request. SIGKILL cannot be handled and prevents normal user-space cleanup.
</details>

<details>
<summary>6. How do kill and pkill differ?</summary>

`kill` targets specified process identifiers or shell jobs, while `pkill` selects processes by matching criteria.
</details>

<details>
<summary>7. How does nice affect a process?</summary>

A higher nice value generally lowers its relative CPU scheduling preference under normal scheduling policies.
</details>

<details>
<summary>8. What is a zombie process?</summary>

An exited process whose parent has not yet collected its exit status.
</details>

<details>
<summary>9. What happens to an orphan process?</summary>

It is reparented to an appropriate subreaper or namespace init and may continue executing.
</details>

<details>
<summary>10. What is the difference between soft and hard limits?</summary>

The soft limit is enforced; the hard limit bounds how high the soft limit can normally be raised.
</details>

---

## 16. Presentation plan

| Time | Topic | Teaching activity |
|---|---|---|
| 0–8 min | Lifecycle and process states | Explain lifecycle diagram |
| 8–15 min | PID and PPID | Display process tree |
| 15–25 min | Monitoring | Demonstrate ps and top |
| 25–35 min | Job control | Demonstrate foreground/background transitions |
| 35–43 min | Signals and termination | End a practice sleep process |
| 43–50 min | Priorities and zombie/orphan concepts | Compare nice values and process states |
| 50–56 min | Resource limits | Inspect soft and hard limits |
| 56–60 min | Revision | Interview questions and recap |

**Opening question:** What happens inside Linux when you type a command and press Enter?

**Closing takeaway:** Effective process administration combines observation, precise identification, appropriate intervention and verification.

---

## 17. Summary and references

Process management is fundamental to Linux reliability and performance. Understanding lifecycle states, parent-child relationships, monitoring tools, signals, scheduling preferences and resource limits enables administrators to diagnose problems and manage workloads responsibly.

### Further reading

- [Linux man-pages: signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html)
- [Linux man-pages: ps(1)](https://man7.org/linux/man-pages/man1/ps.1.html)
- [Linux man-pages: wait(2)](https://man7.org/linux/man-pages/man2/wait.2.html)
- [Linux man-pages: getrlimit(2)](https://man7.org/linux/man-pages/man2/getrlimit.2.html)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/)
- Local manual pages: `man top`, `man pgrep`, `man nice`, `man renice`, `man proc_pid_status`.

---

**Next Module: [11 - Boot Process and Service Management](../1_Linux_System_Administration/11_Boot_Process_and_Service_Management.md)**