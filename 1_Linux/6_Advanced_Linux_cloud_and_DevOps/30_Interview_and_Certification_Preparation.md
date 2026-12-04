# Module 30 — Interview and Certification Preparation

> Level 7 · Advanced Linux, Cloud and DevOps · Career readiness

![Level](https://img.shields.io/badge/Level-7-2563eb) ![Module](https://img.shields.io/badge/Module-30-334155) ![Focus](https://img.shields.io/badge/Focus-Linux%20%26%20DevOps-15803d)

This module converts Linux administration knowledge into demonstrable professional skills. Use it as a revision handbook, practical assessment workbook, presentation guide and portfolio development roadmap.

## Table of contents

- [Learning objectives](#learning-objectives)
- [01. Linux interview questions](#01-linux-interview-questions)
- [02. Command-based assessments](#02-command-based-assessments)
- [03. System administration scenarios](#03-system-administration-scenarios)
- [04. Troubleshooting scenarios](#04-troubleshooting-scenarios)
- [05. Shell scripting assessments](#05-shell-scripting-assessments)
- [06. Real-world support tickets](#06-real-world-support-tickets)
- [07. Resume preparation](#07-resume-preparation)
- [08. GitHub portfolio preparation](#08-github-portfolio-preparation)
- [09. Mock interviews](#09-mock-interviews)
- [Certification roadmap](#certification-roadmap)
- [Capstone assessment](#capstone-assessment)
- [Presentation plan](#presentation-plan)
- [Revision checklist](#revision-checklist)
- [References](#references)

## Learning objectives

By the end of this module, you should be able to explain Linux internals clearly, select appropriate diagnostic commands, investigate incidents using evidence, write maintainable Bash scripts, document support work, and present genuine project experience in interviews.

**Prerequisites:** Linux command line, permissions, processes, systemd, networking, Bash, Git and basic cloud/container concepts.

**Lab environment:** A disposable Linux VM with systemd and Bash, a normal user account, and optional administrator access for authorized exercises. Examples assume GNU utilities. Distribution-specific service names and package commands may differ. Never run unfamiliar commands on production systems; do not publish credentials, private logs or customer data.

```mermaid
flowchart LR
    A[Technical revision] --> B[Practical assessment]
    B --> C[Troubleshooting]
    C --> D[Documented projects]
    D --> E[Mock interview]
    E --> F[Feedback and improvement]
    F --> A
```

## 01. Linux interview questions

Answer each question aloud before reading the suggested answer. Aim for a definition, a mechanism, an example and a relevant trade-off.

### Linux fundamentals

**Q1. What is the difference between Linux and a distribution?**

Linux is the kernel. A distribution combines it with user-space utilities, libraries, package management and configuration.

**Q2. What happens during boot?**

Firmware initializes hardware, a bootloader loads the kernel and usually an initramfs, the kernel initializes devices and mounts the root filesystem, and PID 1 starts services.

**Q3. What is a system call?**

A controlled interface through which a user-space process requests kernel operations such as opening a file or creating a process.

**Q4. What is an inode?**

A filesystem metadata structure holding attributes and data references. Directory entries associate names with inode numbers.

**Q5. Hard link versus symbolic link?**

A hard link references the same inode; a symbolic link stores a path and can cross filesystems or become dangling.

**Q6. What does permission 750 mean?**

Owner has read, write and execute; group has read and execute; others have no permissions. Directory execute permits traversal.

**Q7. What is umask?**

A mask that removes permission bits from the mode requested when creating files or directories. It does not change existing files.

**Q8. What is PID 1?**

The initial user-space process in a PID namespace; on many distributions systemd manages services and system lifecycle.

### Processes and resources

**Q9. Process versus thread?**

Processes normally have separate address spaces; threads within a process share memory and resources while retaining execution state.

**Q10. What is a zombie process?**

A terminated process whose parent has not collected its exit status. Investigate the parent rather than trying to kill the zombie.

**Q11. What is load average?**

A smoothed count of runnable and uninterruptible tasks over 1, 5 and 15 minutes. Interpret it with CPU count and I/O evidence.

**Q12. What is virtual memory?**

An address-space abstraction mapping virtual pages to physical memory or other backing storage, providing isolation and flexible allocation.

**Q13. Why can free memory be low on a healthy system?**

Linux uses spare RAM for cache. MemAvailable is often more useful than MemFree when estimating capacity for new workloads.

**Q14. What is swap?**

Backing storage for eligible memory pages. Sustained swapping may indicate memory pressure; its presence alone does not prove a problem.

**Q15. What is the OOM killer?**

A kernel mechanism that selects processes to terminate when memory allocation cannot be satisfied under applicable constraints.

**Q16. SIGTERM versus SIGKILL?**

SIGTERM requests termination and can be handled. SIGKILL cannot be caught or ignored; graceful shutdown should generally be preferred.

### Storage and networking

**Q17. Why might df and du disagree?**

Deleted but open files, filesystem metadata, reserved blocks, sparse files and mount boundaries can produce differences.

**Q18. What is an inode exhaustion incident?**

A filesystem cannot allocate additional inodes even if data blocks remain. Check df -i and investigate directories with many small files.

**Q19. What is LVM?**

A storage abstraction using physical volumes, volume groups and logical volumes, allowing flexible allocation and resizing subject to filesystem constraints.

**Q20. TCP versus UDP?**

TCP offers reliable ordered byte streams with congestion control. UDP provides datagrams without built-in delivery or ordering guarantees.

**Q21. What is DNS?**

A distributed naming system that resolves names and other records. Resolution can involve local configuration, caches and recursive servers.

**Q22. What is a default route?**

A route used when no more specific route matches the destination.

**Q23. What is a listening socket?**

A socket prepared to accept incoming connections, or receive datagrams in the UDP case. Use ss to inspect local sockets.

**Q24. What is TLS?**

A protocol protecting communications through encryption, integrity and peer authentication when certificates are properly validated.

### Administration and DevOps

**Q25. How do you inspect a failed systemd service?**

Check systemctl status, journalctl -u, unit configuration, dependencies, permissions and application logs before changing anything.

**Q26. What is least privilege?**

Grant only the permissions needed for a task, limiting both accidental damage and unauthorized access.

**Q27. What are namespaces and cgroups?**

Namespaces isolate resource views; cgroups account for and constrain resource usage.

**Q28. Container versus virtual machine?**

Containers share a host kernel; virtual machines run guest operating systems on virtualized hardware.

**Q29. What is CI/CD?**

Continuous integration validates changes frequently. Continuous delivery keeps releases deployable; continuous deployment automatically releases qualifying changes.

**Q30. What is Infrastructure as Code?**

Versioned definitions of infrastructure that can be reviewed and applied reproducibly. State, secrets and drift require careful management.

**Q31. What is a Kubernetes Deployment?**

A controller-managed specification for replicated Pods and declarative rollouts, commonly through ReplicaSets.

**Q32. What are RPO and RTO?**

Recovery point objective describes tolerable data loss measured in time; recovery time objective describes the target time to restore service.

## 02. Command-based assessments

**Suggested duration:** 30 minutes. Explain the output, not just the syntax. All examples are local inspection commands unless otherwise stated.

| Task | Reference command | What to verify |
|---|---|---|
| Identify kernel | `uname -r` | Running kernel version |
| Identify distribution | `cat /etc/os-release` | Distribution and release |
| Inspect identity | `id` | UID, GID and groups |
| Find CPU topology | `lscpu` | Logical CPUs and architecture |
| Inspect memory | `free -h` | Available RAM and swap |
| Check disk capacity | `df -hT` | Filesystem type and usage |
| Check inode usage | `df -i` | Inode availability |
| Inspect block devices | `lsblk -f` | Devices, filesystems and mounts |
| Inspect mounts | `findmnt` | Mount sources and targets |
| Inspect directory size | `du -sh "$HOME"` | Accessible directory usage |
| Find CPU-heavy processes | `ps -eo pid,comm,%cpu --sort=-%cpu` | CPU usage and process identity |
| Sample system pressure | `vmstat 1 5` | Runnable tasks, swap and I/O |
| Inspect failed units | `systemctl --failed` | Failed systemd units |
| Inspect current boot errors | `journalctl -b -p err --no-pager` | Error messages visible to your user |
| Inspect network addresses | `ip -br addr` | Interfaces and addresses |
| Inspect routes | `ip route` | Routing decisions |
| Inspect listening sockets | `ss -lntu` | Local listening endpoints |
| Resolve a hostname | `getent hosts localhost` | System resolver result |
| Inspect file metadata | `stat /etc/hosts` | Mode, ownership and timestamps |
| Inspect Git changes | `git status --short` | Working tree and index changes |

### Practical exercise: permissions and files

```bash
lab=$(mktemp -d)
printf 'INFO ready\nERROR sample failure\n' > "$lab/app.log"
chmod 640 "$lab/app.log"
stat -c '%a %n' "$lab/app.log"
grep -n '^ERROR' "$lab/app.log"
find "$lab" -type f -name '*.log'
```

Expected: mode `640`, an error on line 2, and the path to the sample log. Explain why the temporary directory is preferable to editing a system log. Remove the sample file and directory when finished using `rm -- "$lab/app.log"` and `rmdir -- "$lab"`.

## 03. System administration scenarios

| Scenario | Investigation | Proposed resolution and verification |
|---|---|---|
| New employee needs project access | Review approved role, `id`, directory ownership | Administrator grants only approved group access; verify with a test account |
| Service must start after reboot | `systemctl is-enabled NAME.service`; inspect dependencies | Review and enable the approved unit in a lab; verify after a planned reboot |
| Filesystem nearing capacity | `df -hT`, `df -i`, scoped `du` | Apply retention policy or expand storage after backup; recheck capacity |
| Patch maintenance | Inspect installed versions, dependencies and advisories | Test updates in staging, schedule change, verify application health and rollback plan |
| Backup requirement | Identify data, consistency needs, RPO and RTO | Schedule protected backups and perform an isolated restoration test |
| Scheduled job fails | Inspect scheduler, environment, paths and logs | Correct configuration in a lab and verify execution under the intended identity |

### Change management template

Document purpose, scope, owner, risk, prerequisites, backup, implementation steps, validation, rollback and approval. A successful command exit is not proof that the business service works.

## 04. Troubleshooting scenarios

```mermaid
flowchart TD
    A[Confirm symptom and impact] --> B[Collect evidence]
    B --> C[Form a hypothesis]
    C --> D[Test safely]
    D --> E{Hypothesis supported?}
    E -- No --> B
    E -- Yes --> F[Approved remediation]
    F --> G[Verify service and metrics]
    G --> H[Document and prevent recurrence]
```

| Symptom | First checks | Interpretation and next step |
|---|---|---|
| High CPU | `uptime`, `top`, `vmstat 1 5` | Identify sustained CPU use versus blocked tasks; correlate with workload |
| Memory pressure | `free -h`, `vmstat 1 5`, kernel logs | Look for low available memory, sustained swap activity or OOM events |
| Disk full | `df -hT`, `df -i`, scoped `du` | Distinguish block exhaustion, inode exhaustion and deleted open files |
| Slow storage | `vmstat 1 5`, `iostat -xz 1 3` if installed | Compare latency and queueing with baseline; investigate workload and device health |
| Service fails | `systemctl status NAME.service`, `journalctl -u NAME.service -n 50` | Check the first relevant error, configuration and dependencies |
| DNS failure | `getent hosts HOST`, `resolvectl status` if available | Distinguish resolver failure from routing or application failure |
| Connection refused | `ss -lnt`, service status | Check whether a process listens on the intended address and port |
| Permission denied | `id`, `namei -l PATH`, `stat PATH` | Check traversal, ownership, ACLs and mandatory access controls |
| Container restart loop | `docker ps -a`, `docker logs --tail 50 NAME` | Review exit status, configuration and resource limits on an authorized lab host |
| Kubernetes Pod pending | `kubectl describe pod NAME` | Check scheduler events, resources, storage and placement constraints in a lab cluster |

Replace uppercase placeholders with authorized local resources. Some logs require administrator permission; never bypass access controls. Do not restart services, delete files or change firewall rules merely to test a hypothesis.

### Worked incident: disk usage mismatch

Suppose `df` reports 95% usage but `du` accounts for much less. Confirm both commands refer to the same filesystem, check inode usage and ask an authorized administrator to inspect deleted open files using `lsof +L1` if installed. A process may retain an unlinked log file. If confirmed, coordinate a supported log reopen or graceful service restart through change control. Verify disk usage, service health and log rotation afterward. Do not assume every mismatch has this cause.

## 05. Shell scripting assessments

Use Bash, quote expansions, validate inputs, avoid unnecessary privileges and return meaningful exit codes. Test with `bash -n script.sh` and optionally ShellCheck. The following scripts are read-only with respect to system configuration.

### Assessment A — Disk usage threshold

**Task:** Report root filesystem usage and exit 1 if it meets or exceeds a supplied threshold.

```bash
#!/usr/bin/env bash
set -euo pipefail
threshold=${1:-80}
if [[ ! $threshold =~ ^([1-9][0-9]?|100)$ ]]; then
  printf 'Threshold must be an integer from 1 to 100\n' >&2
  exit 2
fi
usage=$(LC_ALL=C df -P / | awk 'NR == 2 {gsub(/%/, "", $5); print $5}')
[[ $usage =~ ^[0-9]+$ ]] || exit 2
printf 'Root filesystem: %s%% used\n' "$usage"
if (( usage >= threshold )); then
  printf 'WARNING: threshold reached\n' >&2
  exit 1
fi
```

Test with `bash disk-check.sh 80`, `bash disk-check.sh 1`, and `bash disk-check.sh invalid`. Expected exit codes depend on actual usage; invalid input returns 2.

### Assessment B — Log summary

**Task:** Count sample log entries beginning with ERROR and report their line numbers.

```bash
#!/usr/bin/env bash
set -euo pipefail
file=${1:-}
if [[ ! -f $file || ! -r $file ]]; then
  printf 'Provide a readable regular file\n' >&2
  exit 2
fi
awk '/^ERROR([[:space:]]|$)/ {print NR ": " $0; n++}
     END {printf "Total errors: %d\n", n+0}' "$file"
```

Test with a synthetic log containing zero, one and several errors. Use fabricated logs in public demonstrations.

### Assessment C — Service health check

```bash
#!/usr/bin/env bash
set -euo pipefail
unit=${1:-}
if [[ ! $unit =~ ^[a-zA-Z0-9_.@-]+\.service$ || $unit == -* ]]; then
  printf 'Provide a service unit name\n' >&2
  exit 2
fi
if systemctl is-active --quiet "$unit"; then
  printf '%s is active\n' "$unit"
else
  printf '%s is not active or could not be queried\n' "$unit" >&2
  exit 1
fi
```

An active unit does not guarantee application health. Extend the assessment with a documented local application health check.

### Independent challenges

1. Write a script that reports hostname, kernel, uptime and available memory.
2. Count regular files in a supplied lab directory using `find` without parsing `ls` output.
3. Build a report from a synthetic CSV containing ticket IDs and statuses; reject malformed rows.
4. Add automated tests for valid inputs, missing inputs and expected failures to one script.

**Scoring (20 points):** correctness 8, input handling 4, readability 3, exit codes 3, tests 2.

## 06. Real-world support tickets

These are fictional training tickets, not claims of professional experience. Record evidence, impact, actions, validation and escalation decisions.

### Ticket lifecycle

```mermaid
flowchart LR
    A[New] --> B[Triage]
    B --> C[Investigating]
    C --> D[Remediation approved]
    D --> E[Validation]
    E --> F[Resolved]
    E --> C
```

| Ticket | Impact | Investigation and expected deliverable |
|---|---|---|
| LAB-101: Web service unavailable | Multiple test users | Check unit, logs and listener; document root cause and health verification |
| LAB-102: Disk alert | Capacity risk | Compare block and inode usage; propose safe retention or expansion |
| LAB-103: Access denied | One user | Review approved access, identity and directory permissions; document least-privilege fix |
| LAB-104: Slow application | Degraded performance | Correlate CPU, memory, I/O and application metrics; explain evidence and uncertainty |
| LAB-105: Backup verification failed | Recovery risk | Inspect job status and restore a synthetic backup in an isolated location |
| LAB-106: Deployment regression | Test release unhealthy | Compare release versions and logs; propose approved rollback and validation |

### Sample completed ticket — LAB-102

- **Summary:** Synthetic lab filesystem reached its warning threshold.
- **Impact:** New test artifacts could eventually fail to write; no current outage observed.
- **Evidence:** Sample `df` output showed 92% block usage and 14% inode usage. A scoped directory report identified old generated test artifacts.
- **Root cause:** Lab artifact retention was not configured.
- **Resolution:** Proposed removal of approved disposable artifacts and a retention policy; in this fictional example the lab owner approved the change.
- **Validation:** Sample post-change usage was 54%; test writes and application health checks passed.
- **Prevention:** Add a capacity alert and review retention periodically.

### Ticket response template

```text
Ticket ID:
Summary and impact:
Environment and scope:
Evidence (timestamps, commands, sanitized output):
Hypothesis / confirmed root cause:
Actions and approvals:
Validation:
Remaining risks / escalation:
Prevention and follow-up:
```

Severity depends on business impact and urgency. Escalate when permissions, expertise, data integrity or incident scope exceed your authority. Never claim a root cause without evidence.

## 07. Resume preparation

A strong entry-level resume emphasizes verifiable skills and completed projects rather than inflated job titles or invented metrics. One page is a useful default for early-career applicants, not a universal rule.

### Suggested structure

| Section | Content |
|---|---|
| Header | Name, professional email, GitHub link, general location if desired |
| Summary | Two or three lines describing target role and demonstrated skills |
| Technical skills | Linux, Bash, Git, networking, containers and cloud tools actually used |
| Projects | Problem, implementation, validation, repository link |
| Education | Relevant studies and qualifications |
| Certifications | Earned credentials; label preparation as in progress |

### Example summary

Linux and DevOps learner with hands-on practice in Linux administration, Bash automation, Git workflows and containerized applications. Interested in entry-level technical support, Linux administration and infrastructure operations roles.

### Example project bullets

- Built a Bash filesystem monitoring script with configurable thresholds, input validation and documented test cases.
- Configured a local containerized application and documented networking, persistent storage and recovery procedures.
- Created a Linux troubleshooting lab with reproducible incidents, diagnostic evidence and incident reports.

Use these examples only when they accurately describe your own completed work. Quantify results only when measured. Avoid publishing personal addresses, identity documents, passwords or private contact details in public repositories.

### Resume quality review

Match relevant job requirements naturally, use readable headings, keep dates consistent, verify links, proofread and be ready to explain every listed technology. Do not list certification preparation as a completed credential.

## 08. GitHub portfolio preparation

A portfolio should demonstrate reproducibility, technical understanding, testing and documentation. A few complete projects are more valuable than many unfinished repositories.

| Repository | Demonstrates | Evidence |
|---|---|---|
| `linux-admin-labs` | Permissions, processes, storage, services | Lab instructions and sanitized output |
| `bash-automation-toolkit` | Scripting and validation | Scripts, tests, exit-code documentation |
| `containerized-web-lab` | Docker/Podman, networking, storage | Compose file, architecture, health checks |
| `devops-ci-lab` | Git, CI, automated testing | Workflow and test results |
| `linux-support-casebook` | Troubleshooting and communication | Fictional ticket reports and runbooks |

### Recommended repository structure

```text
bash-automation-toolkit/
├── README.md
├── scripts/
│   ├── disk-check.sh
│   └── log-summary.sh
├── tests/
├── docs/
│   └── troubleshooting.md
├── .github/
│   └── workflows/
├── .gitignore
└── LICENSE
```

Each README should explain the problem, prerequisites, architecture, usage, expected output, testing, limitations and cleanup. Choose a license intentionally if you own the content and want to permit reuse. Exclude secrets, private logs, Terraform state and personal data; `.gitignore` does not remove previously committed secrets.

### Local Git demonstration

```bash
mkdir -p portfolio-demo
cd portfolio-demo
git init
printf '# Portfolio demo\n' > README.md
git add README.md
git diff --cached
git commit -m "docs: initialize portfolio demo"
git log --oneline
```

Git requires a configured author identity. Use a privacy-preserving email where appropriate. Review all files before publishing; this exercise does not push anything remotely.

## 09. Mock interviews

### Interview A — Linux administrator (30 minutes)

| Time | Question or task | Strong answer indicators |
|---|---|---|
| 0–5 min | Introduce yourself and a project | Clear scope, truthful contribution |
| 5–10 min | Explain permissions, inodes and processes | Accurate mechanisms and examples |
| 10–15 min | Diagnose a full filesystem | `df`, inode checks, scoped evidence, safe remediation |
| 15–20 min | Investigate a failed service | Unit status, logs, dependencies, verification |
| 20–25 min | Explain a Bash script | Inputs, errors, exit codes, tests |
| 25–30 min | Discuss an incident and ask questions | Communication, escalation and learning |

### Interview B — Junior DevOps (30 minutes)

| Time | Question or task | Strong answer indicators |
|---|---|---|
| 0–5 min | Describe a repository | Reproducible setup and documented limitations |
| 5–10 min | Explain Git branching and CI/CD | Review, tests and controlled releases |
| 10–15 min | Compare containers and VMs | Isolation, shared kernel, trade-offs |
| 15–20 min | Diagnose a failed deployment | Logs, health checks, rollback criteria |
| 20–25 min | Explain IaC and monitoring | State, drift, metrics and alerting |
| 25–30 min | Discuss a learning challenge | Specific actions and verified results |

### Behavioral questions and STAR framework

STAR means Situation, Task, Action and Result. Use real coursework, lab work or team projects; identify simulations as such.

- Describe a technical problem you initially misunderstood.
- Explain how you handled a mistake or failed change.
- Describe how you learned an unfamiliar tool.
- Explain how you would communicate an incident to a nontechnical stakeholder.

**Example (adapt only to your actual experience):** In a local lab, a script returned success despite an invalid input. My task was to make failure detectable. I added input validation and tests for exit codes. The revised script rejected invalid inputs in the documented test cases.

When you do not know an answer, state what you know, identify the uncertainty and explain how you would verify it. Avoid guessing or claiming experience you do not have.

### Interview scoring rubric

| Dimension | Points |
|---|---:|
| Technical accuracy | 30 |
| Diagnostic reasoning | 25 |
| Practical command and scripting skills | 20 |
| Communication | 15 |
| Safety, validation and professional judgment | 10 |
| **Total** | **100** |

Suggested practice target: 80/100. This is a learning benchmark, not an employer or certification pass score. Record weak areas and repeat targeted practice.

## Certification roadmap

| Credential | Typical focus | Preparation emphasis |
|---|---|---|
| LFCS | Linux system administration | Hands-on administration and troubleshooting |
| RHCSA (EX200) | Red Hat Enterprise Linux administration | RHEL-specific services, storage and security |
| CompTIA Linux+ | Broad Linux administration | Concepts, operations, security and troubleshooting |
| LPIC-1 | Foundational Linux administration | Command line, architecture, packages and networking |
| CKA | Kubernetes administration | Cluster operations, workloads, networking and troubleshooting |

Choose based on target role and distribution, not the number of credentials. Exam objectives, versions, formats, prices, eligibility and policies can change. Check official provider pages before registering. Use legitimate practice tasks rather than exam dumps. This module is not an official exam blueprint.

### Four-week revision plan

| Week | Focus | Deliverable |
|---|---|---|
| 1 | Linux commands, permissions, processes | Command assessment and notes |
| 2 | Services, storage, networking, troubleshooting | Three documented lab incidents |
| 3 | Bash, Git, containers, CI | Tested scripts and one polished repository |
| 4 | Certification objectives and mock interviews | Two mock interviews and revised resume |

Adjust the schedule to your available time and prior knowledge; allow rest and revisit difficult topics rather than rushing.

## Capstone assessment

**Project:** Linux operations readiness portfolio. Use a disposable local VM and synthetic data; no paid cloud account is required.

Deliver a system inventory, a command assessment, two tested Bash scripts, three fictional support ticket reports, a documented container or CI lab, a truthful resume draft and a mock interview self-assessment.

| Criterion | Points |
|---|---:|
| Linux command accuracy and interpretation | 20 |
| Administration and troubleshooting evidence | 25 |
| Shell scripting and tests | 20 |
| Ticket documentation and safe practices | 15 |
| Portfolio reproducibility | 10 |
| Resume and interview communication | 10 |
| **Total** | **100** |

Suggested completion standard: 80 points and no unresolved critical safety or privacy issues. Include limitations and failed attempts as learning evidence.

## Presentation plan

| Minutes | Topic | Demonstration |
|---:|---|---|
| 5 | Objectives and career pathways | Learning workflow diagram |
| 10 | Linux interview fundamentals | Explain permissions and load average |
| 10 | Command assessment | Run `free`, `df`, `ss` and interpret output |
| 10 | Administration and troubleshooting | Walk through a fictional disk incident |
| 10 | Shell scripting | Demonstrate threshold script and invalid input |
| 5 | Support tickets | Present a sanitized incident report |
| 5 | Resume and portfolio | Show repository structure and project evidence |
| 5 | Mock interview and certification roadmap | Practice one technical question and recap |
| **60** | **Total** | |

For live demonstrations, prepare sample outputs in advance in case the environment differs. Ask the audience to predict command output before revealing it.

## Revision checklist

- [ ] Explain Linux architecture, processes, memory and permissions.
- [ ] Interpret command output without relying on memorized answers.
- [ ] Investigate storage, service and networking problems systematically.
- [ ] Write Bash scripts with input validation and meaningful exit codes.
- [ ] Document fictional support tickets with evidence and verification.
- [ ] Explain Git, CI/CD, containers and cloud fundamentals.
- [ ] Prepare a truthful resume with completed project evidence.
- [ ] Publish only sanitized, reproducible portfolio material.
- [ ] Complete two mock interviews and review feedback.
- [ ] Compare current official certification objectives with your skills.

## References

- [Linux manual pages](https://man7.org/linux/man-pages/)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/)
- [Git documentation](https://git-scm.com/doc)
- [GitHub documentation](https://docs.github.com/)
- [Docker documentation](https://docs.docker.com/)
- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Linux Foundation training and certification](https://training.linuxfoundation.org/)
- [Red Hat RHCSA](https://www.redhat.com/en/services/certification/rhcsa)
- [CompTIA](https://www.comptia.org/)
- [Linux Professional Institute](https://www.lpi.org/)

---

**Module completion:** Demonstrate, explain, validate and document. Professional readiness comes from repeatable practice and sound judgment, not memorization alone.

**Scope and limitations:** Examples target Bash and modern GNU/Linux systems with systemd. Commands, scripts, Mermaid rendering and external links have not been live-tested in the target environment. Certification information is a general orientation, not a verified current exam specification. All ticket measurements are fictional.
