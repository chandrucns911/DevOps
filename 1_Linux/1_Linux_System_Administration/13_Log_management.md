# Module 13: Log Management

**Level 2 — Linux System Administration** | Intermediate | Theory + practical lab

> Logs turn system activity into evidence. Effective administration depends on collecting, interpreting, protecting and retaining that evidence.

## Table of contents

- [1. Linux system logs](#1-linux-system-logs)
- [2. The /var/log directory](#2-the-varlog-directory)
- [3. Rsyslog configuration](#3-rsyslog-configuration)
- [4. Systemd journal](#4-systemd-journal)
- [5. journalctl](#5-journalctl)
- [6. Log rotation](#6-log-rotation)
- [7. Centralized logging](#7-centralized-logging)
- [8. Log analysis and troubleshooting](#8-log-analysis-and-troubleshooting)
- [9. Practical lab](#9-practical-lab)
- [10. Best practices](#10-best-practices)
- [11. Command cheat sheet](#11-command-cheat-sheet)
- [12. Interview questions](#12-interview-questions)
- [13. Presentation plan](#13-presentation-plan)
- [14. Summary and references](#14-summary-and-references)

## Learning objectives

By the end of this module, learners should be able to explain Linux logging architecture, locate relevant logs, interpret severity levels, read rsyslog rules, query the systemd journal, explain retention and rotation, design centralized logging and diagnose routine service failures.

**Prerequisites:** Basic shell commands, file permissions, systemd services and task scheduling (Modules 8, 11 and 12). Use an authorized practice VM. The lab uses ordinary user permissions; system configuration examples are illustrative and should be reviewed by the administrator before deployment.

## 1. Linux system logs

A log is a record of an event produced by the kernel, an application or a system service. Logs help administrators reconstruct incidents, understand failures, monitor performance and verify maintenance operations. They are evidence, not necessarily proof of a root cause.

```mermaid
flowchart LR
    A[Kernel] --> J[systemd-journald]
    B[Systemd services] --> J
    C[Applications] --> J
    J --> D[Journal storage]
    J -. configured integration .-> R[rsyslog]
    C -. syslog input .-> R
    R --> F[Text log files]
    R -. optional forwarding .-> S[Central collector]
```

The exact path depends on distribution and configuration. Some applications write directly to their own files. Rsyslog is not installed on every system.

### Common log categories

| Category | Typical events |
|---|---|
| Kernel | Device detection, driver messages, memory pressure |
| Authentication | Login outcomes, account-related events |
| Service | Startup, shutdown, application errors |
| Scheduler | Scheduled job execution |
| Package management | Installation and update history |
| Application | Requests, errors and application-specific activity |

### Syslog severity levels

| Number | Name | Meaning |
|---:|---|---|
| 0 | emerg | System unusable |
| 1 | alert | Immediate action required |
| 2 | crit | Critical condition |
| 3 | err | Error condition |
| 4 | warning | Warning condition |
| 5 | notice | Normal but significant event |
| 6 | info | Informational message |
| 7 | debug | Debugging information |

Lower numbers indicate higher severity. Facilities identify the source category, such as `kern`, `authpriv`, `daemon`, `cron`, `user` or `local0` through `local7`.

### Reading a log entry

```text
Dec 02 10:15:20 labhost demo[1234]: Configuration loaded successfully
```

The fields represent timestamp, hostname, program, process ID and message. This is a synthetic example of a traditional syslog format; modern logs may use ISO timestamps or structured fields. Traditional timestamps may omit the year and timezone.

## 2. The /var/log directory

`/var/log` is the conventional location for persistent system and application log files. Not all distributions create every file listed below.

| Path | Typical purpose |
|---|---|
| `/var/log/syslog` | General messages on Debian/Ubuntu with rsyslog |
| `/var/log/messages` | General messages on RHEL-family systems with rsyslog |
| `/var/log/auth.log` | Authentication messages on Debian/Ubuntu |
| `/var/log/secure` | Authentication messages on RHEL-family systems |
| `/var/log/kern.log` | Kernel messages on some systems |
| `/var/log/apt/history.log` | APT transaction history |
| `/var/log/dnf.log` | DNF activity on some releases |
| `/var/log/journal/` | Persistent binary journal files |
| `/var/log/wtmp` | Binary login history, where maintained |

### Basic inspection

```bash
ls -lh /var/log
ls -ld /var/log/journal
```

For a readable text log, use `less`, `head`, `tail` and `grep`. Binary logs require appropriate tools, such as `journalctl` for journal files or `last` for supported login history. Access is restricted for good reason: logs can contain private information. Ask an administrator for authorized access rather than changing permissions.

## 3. Rsyslog configuration

Rsyslog is a logging daemon that receives, filters, formats, stores and optionally forwards messages. It supports traditional syslog selectors and modern RainerScript configuration.

| Component | Purpose |
|---|---|
| Input | Receives messages from a configured source |
| Filter | Selects messages by facility, severity or properties |
| Template | Defines output formatting |
| Action | Writes or forwards selected messages |
| Queue | Buffers messages according to configured policies |

Common configuration locations are `/etc/rsyslog.conf` and `/etc/rsyslog.d/*.conf`. Included files and their ordering depend on the main configuration.

### Traditional selector syntax

```text
facility.priority    action
```

Illustrative rules (not instructions to replace existing system policy):

```text
local0.info          /var/log/training.log
local1.=notice       /var/log/training-notice.log
```

The first matches `local0` messages at info or higher severity. The second matches exactly notice severity. Multiple matching rules can process the same message unless processing is explicitly stopped.

### Modern configuration example

```text
if ($programname == 'training-demo') then {
    action(type="omfile" file="/var/log/training.log")
}
```

This illustrates a property filter and file output action. Administrators must review directory permissions, file ownership, rotation and existing rules before using it.

### Inspection and validation

```bash
systemctl status rsyslog --no-pager
rsyslogd -N1
```

The second command validates configuration syntax where the daemon and readable configuration are available; it does not prove successful runtime delivery. Missing permissions or an absent package may prevent validation.

## 4. Systemd journal

`systemd-journald` collects structured records from services, the kernel and supported logging interfaces. It stores entries in a binary journal with metadata, rather than ordinary text files.

| Field | Meaning |
|---|---|
| `MESSAGE` | Human-readable event |
| `PRIORITY` | Syslog severity |
| `_PID` | Process ID recorded by journald |
| `_SYSTEMD_UNIT` | Associated system service, when available |
| `_BOOT_ID` | Boot session identifier |
| `SYSLOG_IDENTIFIER` | Logging identifier |

### Storage and retention

| Location or setting | Purpose |
|---|---|
| `/run/log/journal/` | Volatile storage, normally lost on reboot |
| `/var/log/journal/` | Persistent storage |
| `/etc/systemd/journald.conf` | Main administrator configuration |
| `/etc/systemd/journald.conf.d/` | Configuration drop-ins |
| `Storage=auto` | Persistent when the relevant persistent directory exists; otherwise volatile |
| `SystemMaxUse=` | Limits persistent journal disk usage |
| `RuntimeMaxUse=` | Limits volatile journal disk usage |
| `MaxRetentionSec=` | Configures maximum retention time |

Journal retention is managed by journald, not by logrotate. Limits, rate limiting and available disk space can affect what evidence remains. A retention setting does not guarantee that all events will be kept for that duration.

## 5. journalctl

`journalctl` reads and filters journal records. The results depend on available boots, retained entries and the caller's access rights.

| Command | Purpose |
|---|---|
| `journalctl -n 20` | Last 20 accessible entries |
| `journalctl -f` | Follow new entries; Ctrl+C exits |
| `journalctl -b` | Current boot |
| `journalctl -b -1` | Previous boot, if retained |
| `journalctl --list-boots` | List available boots |
| `journalctl -k -b` | Current boot kernel messages |
| `journalctl -p warning` | Warning and more severe messages |
| `journalctl -u example.service` | Filter by system service |
| `journalctl --user` | Accessible user journal records |
| `journalctl --disk-usage` | Journal disk usage |

### Combining filters

```bash
journalctl -b -p warning --no-pager
journalctl --since '1 hour ago' --until now --no-pager
journalctl -t module13-demo -n 10 --no-pager
```

Combine a time window, boot identifier and service name to reduce noise. For an actual service, substitute its unit name for `example.service`.

### Output formats

```bash
journalctl -n 5 -o short-iso
journalctl -n 1 -o verbose
journalctl -n 5 -o json-pretty
```

`short-iso` is convenient for timelines, `verbose` exposes metadata and `json-pretty` is useful for structured inspection. Avoid sharing raw output containing sensitive fields.

## 6. Log rotation

Text logs can grow indefinitely unless a retention mechanism is configured. Logrotate manages file rotation, compression and retention according to policy. It is commonly invoked by a systemd timer or cron job.

```mermaid
flowchart LR
    A[Active text log] --> B{Rotation due?}
    B -->|No| A
    B -->|Yes| C[Archive old file]
    C --> D[Create replacement or reopen]
    C --> E[Compress archive if configured]
    E --> F[Apply retention policy]
```

Common configuration paths: `/etc/logrotate.conf` and `/etc/logrotate.d/`.

### Policy directives

| Directive | Meaning |
|---|---|
| `daily`, `weekly` | Time-based rotation frequency |
| `rotate 7` | Retain seven rotated versions |
| `compress` | Compress rotated logs |
| `delaycompress` | Delay compression until the next rotation |
| `missingok` | Do not report an error for a missing log |
| `notifempty` | Skip empty files |
| `create` | Create a replacement file with configured permissions |
| `postrotate` | Run an application-specific action after rotation |

Illustrative policy for a dedicated training application:

```text
/var/log/training-app.log {
    weekly
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
}
```

This is a policy illustration, not a complete production deployment. A long-running application may need a supported reopen mechanism to write to the replacement file. `copytruncate` has a potential data-loss window and should not be a default choice. Retention must follow organizational requirements.

Use debug mode to inspect decisions without rotating files:

```bash
logrotate --debug /etc/logrotate.conf
```

Access restrictions may prevent reading system configuration or state. The practical lab below uses a private configuration instead.

## 7. Centralized logging

Centralized logging collects records from multiple hosts into a managed destination for search, correlation, alerting and retention. It is especially useful when a service spans several machines.

```mermaid
flowchart LR
    A[Application host] --> T[Authenticated encrypted transport]
    B[Database host] --> T
    C[Infrastructure host] --> T
    T --> D[Central collector]
    D --> E[Protected storage and indexing]
    E --> F[Search and alerting]
```

### Transport comparison

| Transport | Consideration |
|---|---|
| UDP syslog | Low overhead; no delivery guarantee or built-in encryption |
| TCP syslog | Ordered byte stream; not proof of durable storage |
| Syslog over TLS | Encryption and peer authentication when correctly configured |
| RELP | Application-level delivery acknowledgments; TLS can protect transport |

A production design should define authenticated endpoints, certificate validation, queue capacity, retry behavior, storage access, clock synchronization, retention and monitoring of delivery failures. Do not forward real logs to an unapproved destination. Avoid exposing collectors directly to untrusted networks.

Common tools include rsyslog, syslog-ng, OpenSearch and Grafana Loki. Selection depends on scale, search needs, supported integrations and operational requirements. This module uses a conceptual architecture rather than deploying a network collector.

## 8. Log analysis and troubleshooting

### Evidence-first workflow

1. Record the symptom, affected service and approximate time.
2. Inspect service status and relevant logs.
3. Narrow the time range and identify the earliest relevant error.
4. Correlate events across components using timestamps and identifiers.
5. Test a plausible explanation in an authorized environment.
6. Verify recovery and document the finding without exposing secrets.

```mermaid
flowchart TD
    A[Observe symptom] --> B[Collect relevant logs]
    B --> C[Filter and correlate]
    C --> D[Form hypothesis]
    D --> E[Validate safely]
    E --> F{Resolved?}
    F -->|Yes| G[Document findings]
    F -->|No| B
```

### Worked example: application startup failure

Synthetic log entries:

```text
10:00:01 training-app: Starting application
10:00:02 training-app: Configuration file not found
10:00:02 training-app: Startup failed
```

The first relevant error concerns the missing configuration file. Verify the expected path and application documentation before proposing a fix. The final startup failure is a symptom, not a separate root cause.

### Troubleshooting reference

| Symptom | Possible cause | Diagnostic approach |
|---|---|---|
| No journal entries | Wrong filter, permissions or retention | Check boot list and accessible entries |
| Missing previous boot | Volatile storage or retention | Review storage policy |
| Service repeatedly fails | Configuration or dependency issue | Inspect status and earliest error |
| Logs grow rapidly | Repeated errors or excessive verbosity | Identify high-volume source; review retention |
| Rotation not occurring | Schedule or policy issue | Inspect timer and debug output |
| Remote logs delayed | Connectivity, queue or collector issue | Review authorized delivery metrics |
| Inconsistent timestamps | Clock or timezone mismatch | Compare timestamps and time settings |

## 9. Practical lab

**Goal:** Generate synthetic logs, filter events, summarize severity and preview a rotation policy without changing system configuration.

**Environment:** Bash, standard GNU utilities, optional `logger`, `journalctl` and `logrotate`. Run in an authorized Linux VM as an ordinary user.

### Exercise 1 — Create a private workspace and sample log

```bash
lab=$(mktemp -d "$HOME/module13.XXXXXX")
printf 'Workspace: %s\n' "$lab"
cat > "$lab/demo.log" <<'LOG'
2026-01-01T10:00:00 INFO Application started
2026-01-01T10:01:00 WARNING Slow response
2026-01-01T10:02:00 ERROR Configuration missing
2026-01-01T10:03:00 INFO Health check completed
2026-01-01T10:04:00 ERROR Request failed
LOG
```

### Exercise 2 — Inspect and summarize

```bash
head -n 2 "$lab/demo.log"
tail -n 2 "$lab/demo.log"
grep -n ' ERROR ' "$lab/demo.log"
awk '{print $2}' "$lab/demo.log" | sort | uniq -c
```

Expected counts: two ERROR, two INFO and one WARNING. The `awk` example assumes the synthetic format above; it is not a universal log parser.

### Exercise 3 — Generate a journal message

```bash
logger -t module13-demo -p user.info 'Training log message'
journalctl -t module13-demo --since '5 minutes ago' --no-pager
```

Expected: a tagged training message if the local logging stack accepts it and your account can read it. If unavailable, continue using the synthetic text log. Do not change system access permissions.

### Exercise 4 — Preview a rotation policy

```bash
cat > "$lab/logrotate.conf" <<CONF
"$lab/demo.log" {
    size 1k
    rotate 3
    compress
    missingok
    notifempty
}
CONF
logrotate --debug --state "$lab/rotation.state" "$lab/logrotate.conf"
```

The sample file is smaller than 1 KiB, so rotation should not be due under this policy. Debug mode makes no changes to logs or state. If logrotate is absent, review the policy conceptually.

### Exercise 5 — Present your findings

Record the error count, first error timestamp, journal query result and rotation decision. Explain why text-log rotation and journal retention are different. Keep the workspace for revision or remove only the generated practice files using your file manager.

## 10. Best practices

- Apply least privilege to log access and configuration changes.
- Never include passwords, tokens or unnecessary personal data in logs.
- Use consistent timestamps and synchronized clocks.
- Define retention based on operational and compliance needs.
- Monitor disk usage, ingestion failures and unexpected gaps.
- Use authenticated encrypted transport for remote logging.
- Preserve relevant evidence during incident investigation.
- Validate configuration and review changes before production deployment.
- Use synthetic or redacted examples in presentations.

## 11. Command cheat sheet

| Task | Command |
|---|---|
| List log directory | `ls -lh /var/log` |
| Read sample log | `less "$lab/demo.log"` |
| Find sample errors | `grep -n ' ERROR ' "$lab/demo.log"` |
| Count sample errors | `grep -c ' ERROR ' "$lab/demo.log"` |
| Latest journal entries | `journalctl -n 20` |
| Current boot | `journalctl -b` |
| Available boots | `journalctl --list-boots` |
| Recent warnings | `journalctl -p warning --since '1 hour ago'` |
| Follow journal | `journalctl -f` |
| Journal storage usage | `journalctl --disk-usage` |
| Rsyslog status | `systemctl status rsyslog` |
| Validate rsyslog syntax | `rsyslogd -N1` |
| Rotation schedule | `systemctl list-timers --all` |
| Preview lab rotation | `logrotate --debug --state "$lab/rotation.state" "$lab/logrotate.conf"` |

## 12. Interview questions

<details><summary>1. Why are logs important?</summary>
They provide time-ordered evidence for troubleshooting, monitoring, auditing and incident investigation.
</details>

<details><summary>2. What is the difference between rsyslog and journald?</summary>
Journald collects structured journal records; rsyslog provides configurable filtering, formatting, storage and forwarding. They can coexist.
</details>

<details><summary>3. What does syslog severity 3 mean?</summary>
Error. Smaller severity numbers represent more urgent conditions.
</details>

<details><summary>4. How do you view logs from the previous boot?</summary>
Use `journalctl -b -1`, provided that boot's entries are retained and accessible.
</details>

<details><summary>5. What is log rotation?</summary>
A lifecycle mechanism that archives active text logs and applies retention and optional compression policies.
</details>

<details><summary>6. Does logrotate manage journal files?</summary>
No. Journald manages its own binary journal storage and retention.
</details>

<details><summary>7. What is centralized logging?</summary>
Collecting logs from multiple systems at a managed destination to enable correlation, search and retention.
</details>

<details><summary>8. Why use TLS for remote logs?</summary>
It protects data in transit and supports peer authentication when configured correctly.
</details>

<details><summary>9. Why might journalctl return no results?</summary>
The filter may not match, the records may not be retained, or the caller may lack access.
</details>

<details><summary>10. How do you identify a root cause from logs?</summary>
Build a timeline, correlate relevant events, identify a plausible cause and validate it independently. A log message alone may not prove causation.
</details>

## 13. Presentation plan

| Time | Topic | Demonstration |
|---:|---|---|
| 5 min | Objectives and logging architecture | Explain data flow |
| 8 min | Log categories, severity and /var/log | Inspect directory |
| 8 min | Rsyslog and journal architecture | Compare configuration and storage |
| 10 min | journalctl | Filter by boot, time and severity |
| 8 min | Log rotation | Explain policy directives |
| 6 min | Centralized logging | Discuss secure collector architecture |
| 10 min | Practical lab | Generate and analyze sample events |
| 5 min | Revision | Interview questions and summary |
| **60 min** | **Total** | |

## 14. Summary and references

Linux log management combines event collection, structured or text storage, querying, retention and analysis. Rsyslog and journald serve complementary roles; journalctl queries the journal, while logrotate manages conventional text logs. Centralized logging supports cross-host correlation. Reliable troubleshooting depends on preserving evidence and validating hypotheses.

### Further reading

- Local manuals: `man journalctl`, `man journald.conf`, `man systemd-journald.service`, `man rsyslog.conf`, `man logrotate`, `man logger`.
- [Systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/)
- [Rsyslog documentation](https://www.rsyslog.com/doc/)
- [Logrotate project](https://github.com/logrotate/logrotate)
- [RFC 5424 — The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424)
- [RFC 5425 — TLS Transport Mapping for Syslog](https://www.rfc-editor.org/rfc/rfc5425)

---

**Module 13 complete — Log Management**

Examples target common systemd-based Linux distributions. File paths, installed utilities and permissions vary. Commands and external links have not been live-tested. Mermaid diagrams require a compatible Markdown renderer, such as GitHub.
