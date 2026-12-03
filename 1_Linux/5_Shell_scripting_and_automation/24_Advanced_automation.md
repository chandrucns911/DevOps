# Module 25: Advanced Automation

> Linux Administration | Bash | Python | Ansible | DevOps

Advanced automation turns repetitive administrative tasks into consistent, repeatable and auditable workflows. This module builds on Bash scripting and introduces structured data, configuration management and infrastructure automation.

## Table of contents

1. [Learning objectives](#learning-objectives)
2. [Prerequisites](#prerequisites)
3. [Automated user management](#1-automated-user-management)
4. [Automated backup scripts](#2-automated-backup-scripts)
5. [Disk usage reporting](#3-disk-usage-reporting)
6. [System health checks](#4-system-health-checks)
7. [Service monitoring](#5-service-monitoring)
8. [Log analysis automation](#6-log-analysis-automation)
9. [Automated software installation](#7-automated-software-installation)
10. [Configuration management](#8-configuration-management)
11. [Python fundamentals](#9-python-fundamentals-for-linux-administrators)
12. [JSON and YAML](#10-working-with-json-and-yaml)
13. [Ansible fundamentals](#11-ansible-fundamentals)
14. [Inventories, playbooks and roles](#12-inventories-playbooks-and-roles)
15. [Ansible Vault](#13-ansible-vault)
16. [Idempotent automation](#14-idempotent-automation)
17. [Mini-project](#mini-project-linux-health-report)
18. [Best practices](#best-practices)
19. [Interview questions](#interview-questions)
20. [Presentation roadmap](#presentation-roadmap)
21. [References](#references)

## Learning objectives

- Automate routine Linux administration with Bash and Python.
- Build backups, monitoring checks and structured reports.
- Understand declarative configuration and Ansible architecture.
- Organize inventories, playbooks and reusable roles.
- Protect secrets and design idempotent workflows.

## Prerequisites

Basic Linux commands, file permissions, Bash scripting (Module 24), Python 3 and familiarity with SSH. Use a disposable Linux VM or an authorized lab. Examples assume GNU/Linux, Bash and, where applicable, systemd. Package examples target Debian/Ubuntu unless noted. Administrative changes require appropriate authorization; inspect examples before running them.

```bash
bash --version
python3 --version
ansible --version
```

## Automation workflow

```mermaid
flowchart LR
    A[Define desired outcome] --> B[Collect current state]
    B --> C[Validate inputs]
    C --> D[Apply required changes]
    D --> E[Verify results]
    E --> F[Report and log]
```

| Tool | Best suited for |
|---|---|
| Bash | Command orchestration and local maintenance |
| Python | Structured data, complex logic and reporting |
| Ansible | Consistent configuration across multiple hosts |
| cron / systemd timers | Scheduled execution |

---

## 1. Automated user management

User management automation standardizes account provisioning, group membership and account auditing. Linux stores local account information in `/etc/passwd` and group information in `/etc/group`; `getent` also consults configured identity sources.

| Command | Purpose |
|---|---|
| `getent passwd` | Query account records |
| `id username` | Inspect identity and groups |
| `useradd` | Create a local account |
| `usermod` | Modify an existing account |
| `groupadd` | Create a group |

### Example: preview account provisioning

```bash
#!/usr/bin/env bash
set -euo pipefail
user=${1:?Usage: bash users.sh USERNAME}
[[ $user =~ ^[a-z_][a-z0-9_-]*$ ]] || { echo 'Invalid username' >&2; exit 2; }
if getent passwd "$user" >/dev/null; then
    printf 'Account already exists: %s\n' "$user"
else
    printf 'Planned action: create account %s\n' "$user"
fi
```

Example output: `Planned action: create account trainee01` (if absent).

For authorized provisioning, administrators can use `sudo useradd -m -s /bin/bash trainee01` after checking identity policy. Ansible's `user` module offers a declarative alternative. Never embed passwords or automatically delete accounts based solely on inactivity.

**Presentation takeaway:** Check existing state before making account changes.

## 2. Automated backup scripts

Backups preserve recoverable copies of data. A successful archive is not proof that restoration will work: test recovery, retain independent copies and protect sensitive data.

| Type | Description |
|---|---|
| Full | Copies all selected data |
| Incremental | Copies changes since the previous backup |
| Differential | Copies changes since the last full backup |

### Example: timestamped full backup

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077
source_dir=${1:?Usage: bash backup.sh SOURCE DESTINATION}
backup_dir=${2:?Destination required}
source_dir=$(realpath -e -- "$source_dir")
[[ -d $source_dir ]] || exit 2
mkdir -p -- "$backup_dir"
backup_dir=$(realpath -e -- "$backup_dir")
if [[ $source_dir == / || $backup_dir == "$source_dir" || $backup_dir == "$source_dir/"* ]]; then
    echo 'Destination must be outside source' >&2; exit 2
fi
archive=$(mktemp -- "$backup_dir/backup-$(date +%Y%m%d-%H%M%S)-XXXXXX.tar.gz")
trap 'rm -f -- "$archive"' EXIT
tar -czf "$archive" -C "$source_dir" .
tar -tzf "$archive" >/dev/null
trap - EXIT
printf 'Backup verified for readability: %s\n' "$archive"
```

Lab: `bash backup.sh ./sample-data ./backups` (create sample-data first). Inspect with `tar -tzf ARCHIVE`. Restore only into a separate test directory. Live databases require application-consistent backup methods.

**Scheduling example:** `0 2 * * * /bin/bash /home/trainee/backup.sh /home/trainee/sample-data /home/trainee/backups` in the authorized user's crontab. Adapt paths, capture logs and prevent overlapping runs in production.

## 3. Disk usage reporting

`df` reports filesystem capacity; `du` estimates space occupied by files and directories. Inode exhaustion can prevent file creation even when free bytes remain.

```bash
df -h
df -i
du -sh -- "$HOME"
```

### Example: threshold report

```bash
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C
df -P | awk 'NR > 1 {p=$5; sub(/%$/, "", p); if (p+0 >= 80) print "WARNING:", $0}'
```

Illustrative output: `WARNING: /dev/sda1 100000 85000 15000 85% /`

The 80% threshold is an example, not a universal policy. Monitor trends and inode usage; do not automatically delete files to reclaim space.

## 4. System health checks

A health check collects indicators of resource pressure and operational state.

| Command | Indicator |
|---|---|
| `uptime` | Uptime and load averages |
| `free -h` | Memory and swap |
| `df -h` | Filesystem capacity |
| `vmstat 1 3` | CPU, memory and I/O samples |
| `systemctl --failed` | Failed systemd units |

```bash
#!/usr/bin/env bash
set -euo pipefail
printf 'Host: %s\nTime: %s\n' "$(hostname)" "$(date -Is)"
uptime
free -h
df -h /
```

Load average is not CPU utilization percentage; interpret it alongside CPU count and I/O activity. Available memory is often more useful than free memory alone.

## 5. Service monitoring

Service monitoring checks whether required applications are operating. A running process does not necessarily mean the application is healthy.

```bash
#!/usr/bin/env bash
set -u
service=${1:-ssh.service}
if systemctl is-active --quiet -- "$service"; then
    printf 'OK: %s is active\n' "$service"
else
    printf 'ALERT: %s is not active or could not be checked\n' "$service" >&2
    exit 1
fi
```

Use `sshd.service` instead of `ssh.service` on distributions that use that unit name. Inspect details with `systemctl status ssh.service` and `journalctl -u ssh.service --since today`. Application-level checks may include an authorized HTTP health endpoint. Avoid unconditional restart loops; investigate dependencies and use controlled recovery policies.

## 6. Log analysis automation

Logs support troubleshooting, trend detection and auditing. systemd systems commonly expose logs through `journalctl`; traditional log files vary by distribution.

```bash
journalctl -p err --since '1 hour ago' --no-pager
```

### Example: count error records in a sample log

```bash
#!/usr/bin/env bash
set -euo pipefail
log=${1:?Usage: bash analyze.sh LOGFILE}
[[ -r $log ]] || { echo 'Cannot read log' >&2; exit 2; }
awk '/ERROR/ {count++} END {printf "Error records: %d\n", count+0}' "$log"
```

Sample input:

```text
INFO Application started
ERROR Connection timed out
ERROR Request failed
```

Expected output: `Error records: 2`.

Use structured severity fields where available, account for rotated logs and avoid exposing credentials or personal data in reports.

## 7. Automated software installation

Package managers resolve dependencies and track installed software.

| Distribution | Package manager |
|---|---|
| Debian / Ubuntu | `apt-get` |
| Fedora / RHEL family | `dnf` |
| Arch Linux | `pacman` |

### Example: authorized Debian/Ubuntu lab installation

```bash
#!/usr/bin/env bash
set -euo pipefail
sudo apt-get update
sudo apt-get install -y jq tree
jq --version
tree --version
```

Use trusted repositories, review package changes, and pin versions where reproducibility requires it. Package installation can be repeatable, but updating repository metadata and installing the latest available version do not guarantee identical results over time.

## 8. Configuration management

Configuration management maintains systems in a defined desired state. It reduces configuration drift and makes changes reviewable.

| Imperative approach | Declarative approach |
|---|---|
| Specifies steps to execute | Specifies desired outcome |
| Often requires explicit state checks | Modules commonly handle state checks |
| Example: Bash commands | Example: Ansible `package` module |

Typical workflow: version configuration in Git, review changes, test in staging, deploy in batches, verify results and maintain a recovery plan.

## 9. Python fundamentals for Linux administrators

Python is useful for parsing data, handling files, calling commands and producing reports.

```python
from pathlib import Path
import shutil

path = Path('/')
usage = shutil.disk_usage(path)
percent = usage.used / usage.total * 100
print(f'{path}: {percent:.1f}% used')
if percent >= 80:
    print('WARNING: disk usage above threshold')
```

Illustrative output: `/: 42.5% used`.

### Running Linux commands safely

```python
import subprocess

try:
    result = subprocess.run(
        ['df', '-h', '/'], check=True,
        capture_output=True, text=True, timeout=10
    )
    print(result.stdout)
except (subprocess.SubprocessError, OSError) as exc:
    raise SystemExit(f'Command failed: {exc}')
```

Use argument lists instead of constructing shell commands from input. Prefer standard library APIs when possible. Learn lists, dictionaries, loops, functions, exceptions and context managers.

## 10. Working with JSON and YAML

JSON and YAML represent structured configuration and report data.

**JSON (`config.json`):**

```json
{
  "service": "ssh",
  "disk_threshold": 80,
  "monitoring": true
}
```

**Equivalent YAML (`config.yml`):**

```yaml
service: ssh
disk_threshold: 80
monitoring: true
```

| JSON | YAML |
|---|---|
| Braces and brackets | Indentation-based structure |
| Strict syntax | Supports comments |
| Common in APIs | Common in Ansible configuration |

```python
import json
with open('config.json', encoding='utf-8') as file:
    config = json.load(file)
print(config['disk_threshold'])
```

Expected output: `80`. For YAML, install PyYAML in a virtual environment and use `yaml.safe_load(file)`. Validate expected keys, types and ranges; use spaces rather than tabs for YAML indentation.

```bash
jq '.disk_threshold' config.json
python3 -m json.tool config.json
```

## 11. Ansible fundamentals

Ansible is an automation tool that commonly manages Linux hosts through SSH without requiring a persistent Ansible agent on each target. Most Linux modules require Python on managed hosts.

```mermaid
flowchart TD
    A[Control node] -->|SSH| B[Managed host A]
    A -->|SSH| C[Managed host B]
    D[Inventory and playbooks] --> A
```

| Term | Meaning |
|---|---|
| Control node | Runs Ansible |
| Managed node | Target system |
| Inventory | Hosts and groups |
| Module | Unit of automation functionality |
| Task | Invocation of a module |
| Playbook | YAML file containing plays |
| Handler | Task triggered by notification |
| Role | Reusable organization of automation |

Install in a lab virtual environment (requires Python venv support):

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install ansible-core
ansible --version
```

Local connectivity test: `ansible localhost -i localhost, -c local -m ansible.builtin.ping`. Ansible ping tests module execution, not ICMP connectivity.

## 12. Inventories, playbooks and roles

### Inventory

```ini
[lab]
localhost ansible_connection=local
```

Save as `inventory.ini`. For remote hosts, replace localhost with authorized hostnames and configure SSH authentication. Keep host-key verification enabled.

### Playbook (`site.yml`)

```yaml
---
- name: Configure lab workspace
  hosts: lab
  gather_facts: false
  tasks:
    - name: Ensure workspace exists
      ansible.builtin.file:
        path: "{{ ansible_env_path }}"
        state: directory
        mode: '0700'
      vars:
        ansible_env_path: "{{ lookup('ansible.builtin.env', 'HOME') }}/automation-lab"
    - name: Ensure configuration is present
      ansible.builtin.copy:
        dest: "{{ lookup('ansible.builtin.env', 'HOME') }}/automation-lab/settings.conf"
        content: "monitoring=true\n"
        mode: '0600'
```

This example is intentionally local: the environment lookup reads the control node's HOME, not a remote user's home.

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --check --diff
ansible-playbook -i inventory.ini site.yml
```

Check mode is a preview, not a guarantee; dependent tasks may behave differently when preceding changes are simulated. Avoid `--diff` on secret-bearing tasks.

### Roles

```text
project/
├── inventory.ini
├── site.yml
└── roles/
    └── baseline/
        ├── tasks/main.yml
        ├── handlers/main.yml
        ├── defaults/main.yml
        ├── templates/
        └── files/
```

Create a skeleton using `ansible-galaxy role init roles/baseline`. Move reusable tasks into `tasks/main.yml` and invoke with `roles: [baseline]` inside a play. Handlers are useful for restarting services only when configuration changes; validate configurations before notifying a restart.

## 13. Ansible Vault

Ansible Vault encrypts sensitive variables and files at rest, allowing encrypted content to be version-controlled. It does not automatically prevent disclosure during execution.

```bash
ansible-vault create secrets.yml
ansible-vault edit secrets.yml
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

To load an encrypted variables file, add `vars_files: [secrets.yml]` to the play. Use `no_log: true` on tasks that handle secrets. Keep vault passwords outside Git, restrict access and rotate exposed credentials. Do not put real secrets into demonstrations or screenshots.

## 14. Idempotent automation

An operation is idempotent when repeating it produces the same intended state without unnecessary changes.

```bash
mkdir -p "$HOME/automation-lab"
```

Unlike blindly appending a configuration line on every run, this command ensures a directory exists without creating duplicates.

```yaml
- name: Ensure monitoring configuration
  ansible.builtin.lineinfile:
    path: /tmp/automation-demo.conf
    regexp: '^monitoring='
    line: monitoring=true
    create: true
    mode: '0600'
```

Use a private lab directory instead of shared `/tmp` in production. Prefer state-aware modules over arbitrary shell commands.

| Run | Illustrative Ansible result |
|---|---|
| First run, file absent | `changed=1` |
| Second run, state unchanged | `changed=0` |
| Configuration drifts | `changed=1` |

Idempotency is distinct from scheduling, reliability and reproducibility. Not every Ansible module or task is automatically idempotent.

---

## Mini-project: Linux health report

**Goal:** Produce a timestamped, machine-readable disk health report without privileged changes.

Save as `health_report.py`:

```python
import argparse
import json
import shutil
import socket
from datetime import datetime, timezone
from pathlib import Path


def main():
    parser = argparse.ArgumentParser(description='Linux disk health report')
    parser.add_argument('--path', default='/')
    parser.add_argument('--threshold', type=float, default=80)
    args = parser.parse_args()
    if not 0 <= args.threshold <= 100:
        parser.error('threshold must be between 0 and 100')
    try:
        path = Path(args.path).resolve(strict=True)
        usage = shutil.disk_usage(path)
    except OSError as exc:
        parser.exit(2, f'Health check failed: {exc}\n')
    percent = usage.used / usage.total * 100
    warning = percent >= args.threshold
    report = {
        'timestamp': datetime.now(timezone.utc).isoformat(),
        'hostname': socket.gethostname(),
        'path': str(path),
        'used_percent': round(percent, 2),
        'threshold': args.threshold,
        'status': 'WARNING' if warning else 'OK'
    }
    print(json.dumps(report, indent=2))
    return 1 if warning else 0


if __name__ == '__main__':
    raise SystemExit(main())
```

Run `python3 health_report.py --path / --threshold 80`. Redirect stdout to a report file if required. Exit codes: 0 healthy, 1 threshold reached, 2 invalid input or collection failure.

### Lab exercises

1. Run the report with thresholds 0 and 100 and inspect exit codes with `echo $?`.
2. Back up a sample directory and restore it into a separate directory; compare files.
3. Analyze a synthetic log containing three ERROR records.
4. Run the local Ansible playbook twice and compare changed counts.
5. Encrypt a dummy variables file with Vault and verify that plaintext is not visible in the encrypted file.

## Best practices

- Use least privilege, authorized targets and isolated test environments.
- Validate inputs, quote Bash variables and handle errors explicitly.
- Keep scripts and playbooks under version control; exclude secrets.
- Use `bash -n`, ShellCheck, Python tests and Ansible syntax checks.
- Use timeouts, meaningful exit codes, logs and concurrency controls.
- Test restore procedures, not just backup creation.
- Prefer declarative modules and verify repeated runs.
- Review changes before deployment; maintain rollback procedures.

## Interview questions

| Question | Answer |
|---|---|
| What is automation? | Executing repeatable tasks with reduced manual intervention. |
| How do df and du differ? | df reports filesystem capacity; du estimates file space usage. |
| What is configuration drift? | Divergence between actual and intended configuration. |
| Why use Python over Bash? | Structured data, richer libraries and complex logic. |
| What is an Ansible inventory? | A definition of managed hosts and groups. |
| What is a playbook? | YAML describing plays and their tasks. |
| What is a role? | A reusable structure for tasks, variables and related files. |
| What is a handler? | A task normally run when notified by a changed task. |
| What does Vault protect? | Encrypted data at rest, not all runtime disclosure. |
| What is idempotency? | Repeated execution maintains the intended state without unnecessary changes. |
| Does check mode guarantee success? | No; module support and simulated dependencies vary. |
| How do you verify a backup? | Check integrity and perform a test restoration. |

## Presentation roadmap

Suggested duration: 45–55 minutes. Demonstrate in a disposable lab.

| Segment | Time | Demonstration |
|---|---:|---|
| Automation concepts | 5 min | Workflow diagram |
| Linux administration | 12 min | User preview, backup, disk and logs |
| Python and structured data | 8 min | JSON health report |
| Ansible architecture | 5 min | Inventory and ping |
| Playbooks, roles and Vault | 10 min | Local playbook and dummy secret |
| Idempotency and project | 8 min | Repeat playbook and inspect report |
| Questions | 5 min | Review key concepts |

## Quick revision

**Bash** orchestrates commands. **Python** handles structured logic. **Ansible** manages desired state. **Vault** protects secrets at rest. **Idempotency** avoids unnecessary changes. Reliable automation includes validation, verification, monitoring and recovery.

## References

- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [Python documentation](https://docs.python.org/3/)
- [Ansible documentation](https://docs.ansible.com/)
- [YAML specification](https://yaml.org/spec/1.2.2/)
- [JSON specification](https://www.rfc-editor.org/rfc/rfc8259)
- [ShellCheck](https://www.shellcheck.net/)
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/)

---

**Module 25 complete — Advanced Automation**
