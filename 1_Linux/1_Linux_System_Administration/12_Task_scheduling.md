# Module 12 — Task Scheduling

> Learn to schedule recurring and one-time tasks, manage timers, and build reliable maintenance workflows on Linux.

**Level:** Intermediate | **Prerequisites:** Bash, file permissions, processes, systemd | **Suggested duration:** 60 minutes

## Table of contents

- [1. Cron service](#1-cron-service)
- [2. Crontab syntax](#2-crontab-syntax)
- [3. System-wide cron jobs](#3-system-wide-cron-jobs)
- [4. User-specific cron jobs](#4-user-specific-cron-jobs)
- [5. At and batch](#5-at-and-batch)
- [6. Systemd timers](#6-systemd-timers)
- [7. Automated maintenance tasks](#7-automated-maintenance-tasks)
- [8. Practical lab](#8-practical-lab)
- [9. Troubleshooting](#9-troubleshooting)
- [10. Security and reliability](#10-security-and-reliability)
- [11. Command cheat sheet](#11-command-cheat-sheet)
- [12. Interview questions](#12-interview-questions)
- [13. Presentation plan](#13-presentation-plan)
- [14. Summary and references](#14-summary-and-references)

## Learning objectives

By the end of this module, learners should be able to interpret cron expressions, distinguish user and system schedules, schedule one-time jobs, configure a user-level systemd timer, and verify that automated tasks actually completed.

## 1. Cron service

Cron is a background scheduler that evaluates calendar-based schedules and launches matching commands. A **cron job** is a scheduled command; a **crontab** is a table containing schedules and commands. Cron is useful for periodic reports, routine checks and maintenance.

```mermaid
flowchart LR
    A[Crontab files] --> B[Cron daemon]
    C[System clock] --> B
    B --> D{Schedule matches?}
    D -->|Yes| E[Run command as configured user]
    D -->|No| B
    E --> F[Output or logs]
```

| Distribution family | Common service name | Common package |
|---|---|---|
| Debian / Ubuntu | `cron.service` | `cron` |
| Fedora / RHEL | `crond.service` | `cronie` |

Inspect the service appropriate to your distribution:

```bash
systemctl status cron.service
# OR on Fedora/RHEL:
systemctl status crond.service
```

A service being active does not prove that every scheduled command succeeded. Verify task output independently. Traditional cron generally does not replay jobs missed while the machine was off. Anacron or persistent systemd calendar timers can address some missed-run scenarios.

## 2. Crontab syntax

A standard user crontab contains five time fields followed by a command.

```text
 minute  hour  day-of-month  month  day-of-week  command
   *       *        *          *         *       /path/to/task
```

| Field | Range | Meaning |
|---|---|---|
| Minute | 0–59 | Minute of hour |
| Hour | 0–23 | Hour of day |
| Day of month | 1–31 | Calendar day |
| Month | 1–12 | Calendar month |
| Day of week | 0–7 | Sunday is 0 or 7 on common implementations |

| Operator | Meaning | Example |
|---|---|---|
| `*` | Every allowed value | `*` |
| `,` | List | `1,3,5` |
| `-` | Inclusive range | `1-5` |
| `/` | Step within a range | `*/15` |

### Common expressions

| Expression | Schedule |
|---|---|
| `* * * * *` | Every minute |
| `*/15 * * * *` | At minutes 0, 15, 30 and 45 |
| `0 * * * *` | At the start of every hour |
| `30 6 * * *` | Daily at 06:30 |
| `0 9 * * 1-5` | Weekdays at 09:00 |
| `0 2 * * 0` | Sundays at 02:00 |
| `0 0 1 * *` | First day of every month at midnight |

On common Vixie-derived cron implementations, when both day-of-month and day-of-week are restricted, a match on either day field can trigger execution. For example, `0 9 1 * 1` means the first of each month **or** Mondays, not only Mondays that fall on the first.

A step expression is not a general elapsed-time interval: `*/35` in the minute field runs at minute 0 and 35, not every 35 minutes continuously.

### Special strings

| String | Typical meaning |
|---|---|
| `@reboot` | Once when the cron daemon starts |
| `@hourly` | `0 * * * *` |
| `@daily` | `0 0 * * *` |
| `@weekly` | `0 0 * * 0` |
| `@monthly` | `0 0 1 * *` |
| `@yearly` | `0 0 1 1 *` |

Support varies by implementation. `@reboot` is not a guarantee that networking or other services are ready.

### Execution environment

Cron commonly uses `/bin/sh` and a limited PATH, not your interactive shell environment. Use absolute paths, explicit working directories and a defined PATH when needed. In common cron implementations, unescaped `%` in the command has special meaning; put complex commands in a script instead. Time zone and daylight-saving behavior depend on implementation and configuration.

## 3. System-wide cron jobs

System-wide schedules are maintained by authorized administrators and can specify the account under which each job runs.

| Location | Purpose |
|---|---|
| `/etc/crontab` | Main system crontab |
| `/etc/cron.d/` | Separate system schedule files |
| `/etc/cron.daily/` | Daily scripts, where configured |
| `/etc/cron.weekly/` | Weekly scripts, where configured |
| `/etc/cron.monthly/` | Monthly scripts, where configured |
| `/etc/cron.hourly/` | Hourly scripts, where configured |

System crontab format (illustrative, not a file to install):

```text
# minute hour day month weekday username command
0 8 * * * reportuser /usr/local/bin/example-report
```

Unlike a user crontab, the system format includes a username. Periodic directories are typically invoked by distribution-specific cron or anacron configuration; scripts must satisfy the local runner's naming and permission rules.

Read the local configuration where accessible:

```bash
cat /etc/crontab
ls -l /etc/cron.d/
```

System schedule changes should be reviewed by the responsible administrator. Use the least-privileged account suitable for the task.

## 4. User-specific cron jobs

Each user can maintain a personal crontab where local policy permits. Commands run with that user's permissions.

```bash
crontab -l    # List current user's jobs
crontab -e    # Edit current user's jobs
```

Example entry for a harmless timestamp report:

```cron
*/5 * * * * /usr/bin/date >> "$HOME/module12-cron.log" 2>&1
```

`>>` appends standard output; `2>&1` sends standard error to the same destination. Confirm the executable path using `command -v date`. Do not add a username field in a personal crontab. To remove a single job, edit the crontab and delete only that line. `crontab -r` removes the entire current crontab, so it is not appropriate for routine single-job cleanup.

## 5. At and batch

`at` schedules a command for one future execution. `batch` queues work to run when system load permits, according to the local implementation. Both commonly rely on the `atd` daemon and may be unavailable by default.

```bash
systemctl status atd.service
printf '%s\n' '/usr/bin/date >> "$HOME/module12-at.log"' | at now + 2 minutes
atq
```

The submission prints a job number. Use `atrm JOB_NUMBER` to cancel your own pending job, substituting the actual number.

A small demonstration of batch scheduling:

```bash
printf '%s\n' '/usr/bin/date >> "$HOME/module12-batch.log"' | batch
```

Batch is not a deadline scheduler. Its start time depends on load and daemon policy. Check your queue and output file rather than assuming it ran immediately.

| Feature | Cron | At | Batch |
|---|---|---|---|
| Frequency | Recurring | Once | Once |
| Trigger | Calendar | Requested time | Load conditions |
| Typical use | Daily report | Delayed reminder | Deferrable work |

## 6. Systemd timers

A systemd timer activates another unit, usually a service with the same base name. The timer controls **when**; the service controls **what**.

```mermaid
flowchart LR
    A[Timer unit] -->|Activation| B[Service unit]
    B --> C[Command]
    C --> D[Journal / result]
```

| Directive | Purpose |
|---|---|
| `OnCalendar=` | Wall-clock schedule |
| `OnBootSec=` | Delay relative to boot |
| `OnStartupSec=` | Delay relative to manager startup |
| `OnUnitActiveSec=` | Interval since last activation |
| `OnUnitInactiveSec=` | Interval since last deactivation |
| `Persistent=true` | Catch up a missed calendar activation when timer becomes active |
| `AccuracySec=` | Permitted scheduling accuracy window |
| `RandomizedDelaySec=` | Spread activations over a time window |
| `Unit=` | Explicit target unit |

Persistent calendar timers do not replay every missed occurrence. A timer also does not restart an already active target service merely because another trigger arrives.

### Calendar expressions

```text
hourly
 daily
 Mon..Fri *-*-* 09:00:00
 *-*-01 00:00:00
```

Validate a calendar expression without creating a timer:

```bash
systemd-analyze calendar 'Mon..Fri *-*-* 09:00:00'
systemctl list-timers --all
systemctl --user list-timers --all
```

### User-level service and timer example

Create the directory `~/.config/systemd/user/` if needed. Save the following two files there using a text editor. This demonstration writes a timestamp to the journal only.

**`module12-demo.service`**

```ini
[Unit]
Description=Module 12 timestamp demonstration

[Service]
Type=oneshot
ExecStart=/usr/bin/date
```

**`module12-demo.timer`**

```ini
[Unit]
Description=Run Module 12 timestamp demonstration

[Timer]
OnCalendar=*-*-* *:*:00
AccuracySec=1s
Unit=module12-demo.service

[Install]
WantedBy=timers.target
```

Load and start the timer for the current user:

```bash
systemctl --user daemon-reload
systemctl --user start module12-demo.timer
systemctl --user list-timers --all
journalctl --user -u module12-demo.service --no-pager
```

Wait until the next minute boundary before checking the journal. Stop the demonstration after observing it:

```bash
systemctl --user stop module12-demo.timer
```

`start` activates a unit now; `enable` configures activation through installation links at future manager startup. The example intentionally uses `start` only. User managers may stop after logout, depending on local configuration. System timers are managed separately and require authorized administration.

## 7. Automated maintenance tasks

Scheduling is only one part of automation. A reliable task needs defined inputs, a clear output, appropriate permissions, a predictable exit status and a way to detect failure.

| Maintenance activity | Example outcome | Recommended safeguard |
|---|---|---|
| Disk usage reporting | Filesystem utilization report | Alert or review thresholds |
| Backup verification | Confirm backup readability | Test restoration separately |
| Log maintenance | Manage log growth | Use distribution logrotate policy |
| Update checks | Report available updates | Review changes before installation |
| Health checks | Record service state | Avoid uncontrolled restart loops |
| Temporary file maintenance | Remove approved stale files | Use reviewed retention policy |

### Example: read-only disk usage report

Save as `~/module12-report.sh`:

```bash
#!/bin/sh
set -eu
printf '\nReport time: '
/usr/bin/date -Is
/usr/bin/df -h
```

Test manually with `sh "$HOME/module12-report.sh"`. After verifying paths, an optional personal cron entry is:

```cron
0 9 * * * /bin/sh "$HOME/module12-report.sh" >> "$HOME/module12-report.log" 2>&1
```

The script reads filesystem usage; it does not delete files or change system configuration. Its output log grows over time, so use a reviewed retention plan for long-running deployments.

```mermaid
flowchart TD
    A[Scheduled trigger] --> B[Run maintenance task]
    B --> C{Successful exit?}
    C -->|Yes| D[Record result]
    C -->|No| E[Record error and notify operator]
    D --> F[Review trends]
    E --> G[Diagnose and correct]
```

## 8. Practical lab

**Environment:** An authorized Linux VM, ordinary user account, cron and optionally atd and a working systemd user manager. Do not change existing system schedules.

1. Inspect the relevant cron service and list your personal crontab.
2. Record existing entries before editing. Add the timestamp example from section 4, temporarily using `* * * * *` for a one-minute test.
3. Wait for a minute boundary and inspect `tail -n 5 "$HOME/module12-cron.log"`. Expected: a timestamp appears. Remove only the demonstration entry.
4. Submit the one-time job from section 5. Check `atq`, wait two minutes and inspect the output file. Skip if atd is unavailable.
5. Create the user timer from section 6. Confirm the next activation with `systemctl --user list-timers --all` and inspect its journal after execution.
6. Stop the timer. Remove the two demonstration unit files using your file manager, then run `systemctl --user daemon-reload`.
7. Run the disk report script manually. Explain its output and choose a suitable schedule without installing a permanent job.

**Success criteria:** You can distinguish a queued job from a completed job, identify the execution account, and remove your test schedules without affecting existing tasks.

## 9. Troubleshooting

| Symptom | Possible cause | Diagnostic action |
|---|---|---|
| Cron job never runs | Daemon inactive or invalid schedule | Check service status and crontab |
| Works manually only | PATH or working directory differs | Use absolute paths; inspect output |
| Permission denied | Execution account lacks access | Inspect ownership and permissions |
| Wrong execution time | Time zone or expression mismatch | Check `date` and schedule fields |
| No output | Redirection or mail configuration | Inspect explicit output log |
| At job stays queued | atd inactive or time not reached | Check `atq` and daemon status |
| Timer does not appear | Wrong manager or unloaded unit | Check user/system scope and reload |
| Timer fires but task fails | Service command exits unsuccessfully | Inspect service status and journal |
| Repeated overlapping jobs | Runtime exceeds interval | Design bounded runtime and locking |

Useful read-only diagnostics:

```bash
date
crontab -l
journalctl -u cron.service --since today
# On distributions using crond:
journalctl -u crond.service --since today
systemctl --user status module12-demo.timer
journalctl --user -u module12-demo.service -n 20
```

System journal access may be restricted. Some distributions log cron activity through syslog instead. A completed oneshot service can correctly appear inactive after a successful run.

## 10. Security and reliability

- Run jobs with the minimum necessary permissions; avoid unnecessary root execution.
- Keep scripts and their parent directories protected from unauthorized modification.
- Never embed passwords or tokens in crontab entries or command arguments.
- Test commands manually before scheduling them; review exit codes and logs.
- Use explicit paths and predictable environments.
- Design tasks to be idempotent where possible: repeating them should not cause unintended changes.
- Prevent overlap when needed with reviewed locking, such as `flock`, or appropriate service design.
- Plan log retention, failure notifications and missed-run behavior.
- Avoid scheduling destructive cleanup or unattended system changes without a reviewed policy and recovery plan.

## 11. Command cheat sheet

| Command | Purpose |
|---|---|
| `crontab -l` | List personal schedules |
| `crontab -e` | Edit personal schedules |
| `at now + 2 minutes` | Submit one-time job interactively |
| `atq` | List pending at jobs |
| `atrm JOB_NUMBER` | Cancel a pending job |
| `batch` | Submit load-dependent job |
| `systemctl list-timers --all` | List system timers |
| `systemctl --user list-timers --all` | List user timers |
| `systemd-analyze calendar hourly` | Interpret calendar expression |
| `systemctl --user daemon-reload` | Reload user unit definitions |
| `journalctl --user -u NAME.service` | Inspect user service logs |

## 12. Interview questions

<details><summary>1. What is the difference between cron and crontab?</summary>

Cron is the scheduling daemon; a crontab contains scheduling rules and commands.
</details>

<details><summary>2. What does */15 mean in the minute field?</summary>

It selects minutes 0, 15, 30 and 45 of each hour.
</details>

<details><summary>3. How do system and user crontabs differ?</summary>

System crontabs include an execution username; personal crontabs run as their owner and omit that field.
</details>

<details><summary>4. What is the difference between at and batch?</summary>

At schedules one-time execution for a requested time; batch waits for suitable system load.
</details>

<details><summary>5. Why might a script work manually but fail in cron?</summary>

The environment, shell, PATH, working directory or permissions may differ.
</details>

<details><summary>6. What is the relationship between a systemd timer and service?</summary>

The timer triggers activation; the service defines the executable work.
</details>

<details><summary>7. What does Persistent=true do?</summary>

For calendar timers it can trigger a catch-up activation when the timer becomes active after missing a scheduled occurrence.
</details>

<details><summary>8. Does enabling a timer immediately start it?</summary>

Not necessarily. Enable configures future activation; start activates it now.
</details>

<details><summary>9. How do you verify a scheduled task succeeded?</summary>

Inspect task output, exit status where available, and relevant logs. A schedule listing alone is insufficient.
</details>

<details><summary>10. How can overlapping executions be avoided?</summary>

Use appropriate locking or service design, bound runtime, and choose an interval suitable for the task.
</details>

## 13. Presentation plan

| Time | Topic | Teaching activity |
|---|---|---|
| 0–5 min | Introduction | Discuss recurring and one-time tasks |
| 5–18 min | Cron and syntax | Interpret five-field expressions |
| 18–25 min | System and user jobs | Compare configuration formats |
| 25–32 min | At and batch | Demonstrate one-time scheduling |
| 32–45 min | Systemd timers | Explain and demonstrate unit pair |
| 45–55 min | Maintenance and troubleshooting | Run disk report and inspect logs |
| 55–60 min | Review | Interview questions and recap |

## 14. Summary and references

Use cron for simple recurring calendar jobs, at for one-time execution, batch for load-dependent work, and systemd timers when unit integration, journal visibility or missed-calendar-run handling matters. Always verify results and keep automation scoped to the intended account.

### Further reading

- Local manual pages: `man 5 crontab`, `man 1 crontab`, `man 8 cron` (or `man 8 crond`), `man at`, `man systemd.timer`, `man systemd.time`, `man systemd.service`.
- [systemd timer documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
- [systemd time syntax](https://www.freedesktop.org/software/systemd/man/latest/systemd.time.html)
- [Debian manual pages](https://manpages.debian.org/)

**Compatibility note:** Examples target common Linux cron implementations and systemd-based distributions. Commands have not been live-tested; package availability, paths, logging and scheduling behavior may vary. External links have not been checked live.

---

**Next Module: [13 - Log Management](../1_Linux_System_Administration/13_Log_management.md)**