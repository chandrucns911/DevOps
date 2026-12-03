# Level 5: Linux Security

## Module 22 — Linux System Security

> **Purpose:** Understand, configure, and verify layered Linux defenses in an authorized learning environment.

| Module information | Details |
|---|---|
| Level | 5 — Linux Security |
| Module | 22 — Linux System Security |
| Audience | Linux learners and aspiring system administrators |
| Prerequisites | Shell commands, users and groups, permissions, services, networking |
| Environment | Disposable Linux virtual machine with a snapshot |
| Focus | Defensive administration, hardening, monitoring and auditing |

## Table of contents

1. [Linux security fundamentals](#1-linux-security-fundamentals)
2. [Principle of least privilege](#2-principle-of-least-privilege)
3. [Authentication and authorization](#3-authentication-and-authorization)
4. [Password policies](#4-password-policies)
5. [Pluggable Authentication Modules (PAM)](#5-pluggable-authentication-modules-pam)
6. [SELinux modes and contexts](#6-selinux-modes-and-contexts)
7. [AppArmor](#7-apparmor)
8. [Firewalld](#8-firewalld)
9. [UFW](#9-ufw)
10. [Nftables](#10-nftables)
11. [Fail2ban](#11-fail2ban)
12. [Security updates](#12-security-updates)
13. [Auditd](#13-auditd)
14. [System hardening](#14-system-hardening)
15. [Security auditing in authorized lab environments](#15-security-auditing-in-authorized-lab-environments)
16. [Revision and presentation guide](#revision-and-presentation-guide)
17. [References](#references)

## Learning objectives

By the end of this module, learners should be able to explain Linux access controls, distinguish authentication from authorization, interpret PAM configuration, compare mandatory access control frameworks, inspect firewall policies, understand automated login protection, maintain security patches, and document evidence-based hardening findings.

> **Lab safety:** Use only systems you own or have explicit permission to administer. Take a VM snapshot before changing security settings. Keep local console access available. Commands requiring `sudo` need authorized administrator privileges. Do not apply sample configurations blindly to production systems. Package availability and defaults vary by distribution and release.

---

## 1. Linux security fundamentals

Linux security is the combination of policies, kernel mechanisms, administrative practices and monitoring that protects a system against unauthorized access, unwanted modification and disruption.

| CIA triad | Meaning | Linux example |
|---|---|---|
| Confidentiality | Prevent unauthorized disclosure | File permissions and encryption |
| Integrity | Prevent unauthorized modification | Signed packages and access controls |
| Availability | Keep services usable | Updates, backups and resource management |

**Defense in depth** means using multiple independent protections rather than relying on one control.

```mermaid
flowchart TD
    A[Network traffic] --> B[Firewall]
    B --> C[Service and authentication]
    C --> D[User privileges and DAC]
    D --> E[SELinux or AppArmor]
    E --> F[Protected resources]
    G[Logging and auditing] -. monitors .-> C
    G -. monitors .-> E
    H[Updates and hardening] -. supports .-> C
```

- **DAC (Discretionary Access Control):** owners and permissions determine access to resources.
- **MAC (Mandatory Access Control):** centrally enforced policy restricts access even when ordinary permissions allow it.
- **Linux capabilities:** divide traditional root privileges into smaller units.
- **Threat surface:** the exposed services, software and interfaces that could be misused.

```bash
id                     # Current identity and groups
uname -r               # Running kernel version
cat /etc/os-release    # Distribution information
ls -ld /etc /tmp       # Directory permissions
ss -lntu               # Listening TCP and UDP sockets
```

**Key takeaway:** Security is a continuous process, not a single package or command.

## 2. Principle of least privilege

The principle of least privilege (PoLP) grants users, processes and services only the permissions required for their assigned tasks, for only as long as necessary.

| Permission | File | Directory |
|---|---|---|
| Read (`r`, 4) | Read contents | List names |
| Write (`w`, 2) | Modify contents | Create or remove entries, subject to other controls |
| Execute (`x`, 1) | Execute file | Traverse directory |

Permissions are evaluated for owner, group and others. ACLs can provide more granular permissions.

### Practical example: protect a personal lab file

```bash
mkdir -p ~/linux-security-lab
chmod 700 ~/linux-security-lab
touch ~/linux-security-lab/notes.txt
chmod 600 ~/linux-security-lab/notes.txt
ls -ld ~/linux-security-lab
ls -l ~/linux-security-lab/notes.txt
```

Expected file mode: `-rw-------`. Only the owner has ordinary read/write access; privileged processes may still have access.

Use `sudo -l` to inspect permitted administrative commands. Administrators should use `visudo` to validate sudo policy changes. Avoid routine root sessions, broad `NOPASSWD` rules and unnecessarily permissive modes such as `777`.

**Key takeaway:** Give a service account access to its own resources, not the entire system.

## 3. Authentication and authorization

| Concept | Question | Example |
|---|---|---|
| Identification | Who do you claim to be? | Username |
| Authentication | Can you prove it? | Password, SSH key or MFA |
| Authorization | What may you do? | Groups, sudo policy, ACLs, MAC |
| Accounting | What happened? | Logs and audit records |

```mermaid
flowchart LR
    A[Identity claim] --> B[Authentication]
    B --> C[Authorization]
    C --> D[Permitted operation]
    D --> E[Audit evidence]
```

Important identity files: `/etc/passwd` contains account metadata; `/etc/shadow` stores local password hashes and aging information with restricted access; `/etc/group` contains local group definitions. Network identity providers may supply additional accounts.

```bash
whoami
id
getent passwd "$(whoami)"
groups
sudo -l
```

Authentication does not automatically grant administrative access. SSH keys and MFA can strengthen authentication; authorization remains a separate decision.

## 4. Password policies

A password policy defines how passwords are selected, protected and managed. Prefer long, unique passwords or passphrases, password managers, MFA and screening against compromised passwords. Avoid arbitrary periodic resets unless required by policy or compromise is suspected.

| Setting | Purpose |
|---|---|
| Minimum length | Encourage stronger passwords |
| Quality checks | Reject predictable or weak choices |
| Aging | Control expiry where required |
| Failed-login controls | Limit repeated authentication attempts |

Relevant files include `/etc/login.defs` (account defaults) and `/etc/security/pwquality.conf` (when libpwquality is integrated). Changes to defaults do not necessarily affect existing accounts.

```bash
passwd -S "$USER"    # Local password status, where supported
chage -l "$USER"     # Local password aging information
```

Do not publish password hashes, credentials or recovery codes in audit reports.

## 5. Pluggable Authentication Modules (PAM)

PAM provides a configurable framework through which applications such as `login`, `sudo` and `sshd` can perform authentication and account/session management.

| PAM type | Function |
|---|---|
| `auth` | Verify identity and establish credentials |
| `account` | Check account eligibility and restrictions |
| `password` | Manage authentication token changes |
| `session` | Perform session setup and cleanup |

A PAM rule typically follows `type control module arguments`.

| Control | Simplified meaning |
|---|---|
| `required` | Must succeed; processing normally continues on failure |
| `requisite` | Must succeed; failure returns immediately |
| `sufficient` | Success may finish the stack if no prior required failure |
| `optional` | Usually not decisive unless it is the only relevant module |

Examples of modules: `pam_unix.so` for traditional local authentication, `pam_pwquality.so` for password quality, and `pam_faillock.so` for failed-login accounting when configured.

```bash
ls /etc/pam.d/
cat /etc/pam.d/sudo
man pam.d
```

Debian-family systems commonly use `common-*` stacks; RHEL-family systems often manage shared profiles with `authselect`. Incorrect PAM changes can lock out users. Inspect first and follow distribution-supported configuration methods.

## 6. SELinux modes and contexts

Security-Enhanced Linux (SELinux) implements mandatory access control using security labels and policy. It is commonly enabled on Fedora and RHEL-family systems.

| Mode | Behavior |
|---|---|
| Enforcing | Enforces policy and logs relevant denials |
| Permissive | Logs would-be policy denials without enforcing them |
| Disabled | SELinux policy is not active |

A typical file context is `system_u:object_r:httpd_sys_content_t:s0`, representing SELinux user, role, type and level/range. Type enforcement is central to common targeted policies: a process domain can access only resource types permitted by policy.

```bash
getenforce
sestatus
ls -Z /var/www/html
ps -eZ
```

If a service is denied access, examine the relevant audit records and expected labels before making changes. `restorecon` restores policy-defined labels; `semanage fcontext` manages persistent file-context mappings. These tools may require additional packages.

```bash
# Preview label corrections without changing files (if path exists)
sudo restorecon -nv /var/www/html
# Inspect recent SELinux access-vector denials
sudo ausearch -m AVC,USER_AVC -ts recent
```

**Key takeaway:** Correct the underlying labeling or policy issue rather than disabling SELinux.

## 7. AppArmor

AppArmor is a Linux mandatory access control framework that primarily uses path-based application profiles. It is commonly used on Ubuntu and SUSE-family distributions.

| Mode | Behavior |
|---|---|
| Enforce | Applies profile restrictions |
| Complain | Logs most policy violations instead of blocking them; explicit deny rules may still apply |
| Unconfined | No applicable AppArmor confinement for the process |

```bash
sudo aa-status
ls /etc/apparmor.d/
sudo journalctl -k --since today
```

| Feature | SELinux | AppArmor |
|---|---|---|
| Main policy model | Labels and types | Application profiles and paths |
| Diagnostic mode | Permissive | Complain |
| Common distributions | RHEL, Fedora | Ubuntu, SUSE |

Both complement ordinary Linux permissions. Neither should be disabled merely to resolve a service error.

## 8. Firewalld

Firewalld is a dynamic firewall management service commonly used on Fedora and RHEL-family systems. It groups network trust levels into **zones**, with services and ports permitted according to policy.

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --list-all
```

Runtime configuration takes effect immediately but may not survive reload or restart. Permanent configuration is stored for future activation. Compare both before changing a policy.

Examples of predefined services include `ssh`, `http` and `https`. A zone should allow only services needed for its intended network. Confirm the active zone and management access before applying changes.

## 9. UFW

Uncomplicated Firewall (UFW) is a user-friendly firewall frontend commonly used on Ubuntu. It simplifies host firewall administration through readable commands.

```bash
sudo ufw status verbose
sudo ufw status numbered
sudo ufw show added
```

### Example policy for a local-console-only lab VM

The following changes firewall policy. Use only a disposable VM with no required inbound services and a local console, not an SSH-only session.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

Expected result: unsolicited incoming connections are denied by default, subject to existing rules and other firewall behavior. Outgoing traffic is allowed by default. Required services need explicit, narrowly scoped exceptions.

## 10. Nftables

Nftables is the modern Linux packet-filtering framework used through the `nft` command. It supports IPv4, IPv6 and other protocol families and can replace legacy iptables tooling.

```mermaid
flowchart LR
    A[Table] --> B[Chain]
    B --> C[Rule]
    C --> D[Match and verdict]
```

| Term | Meaning |
|---|---|
| Table | Container for chains and other objects |
| Chain | Ordered rules; base chains attach to packet-processing hooks |
| Rule | Matches packet properties and performs actions |
| Hook | Packet-processing point such as input, forward or output |
| Verdict | Decision such as accept or drop |
| Set | Efficient collection of values for matching |

```bash
sudo nft list tables
sudo nft list ruleset
```

Illustrative rule expression: `ct state established,related accept` allows traffic matching established or related connection-tracking states. It is a fragment, not a complete firewall configuration.

| Tool | Abstraction | Typical use |
|---|---|---|
| Firewalld | Zones and services | Dynamic firewall management |
| UFW | Simple allow/deny policy | Host firewall administration |
| Nftables | Tables, chains and rules | Direct packet-filter configuration |

Firewalld and UFW may use nftables or compatibility layers underneath. Avoid managing the same ruleset independently with multiple frontends unless the integration is explicitly designed for it.

## 11. Fail2ban

Fail2ban monitors configured log sources for repeated matching events and can temporarily block offending source addresses through configured actions.

```mermaid
flowchart LR
    A[Service logs] --> B[Filter]
    B --> C[Jail threshold]
    C --> D[Temporary ban action]
    D --> E[Expiry and unban]
```

| Setting | Purpose |
|---|---|
| `maxretry` | Number of matching failures before a ban |
| `findtime` | Time window for counting failures |
| `bantime` | Duration of a ban |
| `backend` | Log-reading mechanism |
| `ignoreip` | Trusted exclusions, used cautiously |

Illustrative `/etc/fail2ban/jail.d/sshd.local` configuration (only where SSH and the appropriate logging backend are available):

```ini
[sshd]
enabled = true
maxretry = 5
findtime = 10m
bantime = 15m
```

```bash
sudo fail2ban-client -t
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

The example thresholds are teaching defaults, not universal recommendations. Validate log sources, firewall actions and legitimate-user access. Fail2ban supplements strong authentication; it does not replace it.

## 12. Security updates

Security updates address known software vulnerabilities. A patch-management process includes inventory, advisory review, testing, deployment, restart assessment and verification.

| Task | Debian / Ubuntu | Fedora / RHEL family |
|---|---|---|
| Refresh/check metadata | `sudo apt update` | `dnf check-update` |
| Review updates | `apt list --upgradable` | `dnf updateinfo list --security` |
| Apply available upgrades | `sudo apt upgrade` | `sudo dnf upgrade` |

DNF security advisory availability depends on repository metadata. APT upgrade commands are not limited to security updates. Review proposed changes before confirming. Kernel and library updates may require rebooting or restarting services.

Use trusted repositories and signed packages. Test changes, maintain backups and verify that the intended version is running afterward. Automatic updates may be managed using `unattended-upgrades` or distribution-supported DNF automation.

## 13. Auditd

The Linux Audit subsystem records selected security-relevant events. The kernel generates audit records, and `auditd` collects them according to system configuration.

| Tool | Purpose |
|---|---|
| `auditd` | Audit userspace daemon |
| `auditctl` | Inspect or manage kernel audit rules |
| `ausearch` | Search audit events |
| `aureport` | Generate summaries |
| `augenrules` | Compile persistent rules on supported systems |

```bash
systemctl status auditd --no-pager
sudo auditctl -s
sudo auditctl -l
sudo ausearch -m USER_LOGIN -ts today
sudo aureport --summary
```

Common log location: `/var/log/audit/audit.log`. Persistent rules are commonly stored in `/etc/audit/rules.d/`.

An illustrative audit rule for a dedicated lab file is `-w /absolute/path/to/lab-file -p wa -k lab_changes`: monitor writes and attribute changes with a searchable key. The watch syntax is legacy; modern syscall-based rules are preferred for new production policies. Use narrowly scoped rules and protect logs from unauthorized access. Audit events can contain sensitive information.

## 14. System hardening

Hardening reduces unnecessary exposure and establishes a secure configuration baseline. It should preserve required functionality.

| Area | Defensive action | Verification |
|---|---|---|
| Accounts | Remove unnecessary privileges | `id`, `sudo -l` |
| Services | Review and disable unneeded services after approval | `systemctl --type=service --state=running` |
| Network | Restrict inbound traffic | `ss -lntu`, firewall status |
| Software | Apply approved security updates | Package manager reports |
| MAC | Maintain active policy | `getenforce` or `aa-status` |
| Logging | Collect and review relevant events | `journalctl`, audit tools |
| Recovery | Maintain tested backups | Documented restore test |
| SSH | Prefer keys and appropriate MFA; restrict administrative access | `sudo sshd -t` if installed |

SSH configuration is usually in `/etc/ssh/sshd_config` and included drop-in files. Validate configuration before reload, verify a second authorized session, and retain console access. Do not disable authentication methods before confirming a working replacement.

## 15. Security auditing in authorized lab environments

A security audit evaluates a system against an agreed baseline using documented evidence. It is not permission to test other systems.

### Lab workflow

1. Define scope: one disposable VM and its local configuration.
2. Record OS, date, expected services and approved baseline.
3. Collect read-only evidence using the commands below.
4. Compare observations with the baseline.
5. Document findings, impact, remediation and verification.
6. Apply approved changes, retest and retain sanitized evidence.

```bash
cat /etc/os-release
id
ss -lntu
systemctl --type=service --state=running --no-pager
stat -c '%a %U %G %n' /etc/passwd /etc/shadow
sudo journalctl -p warning --since today --no-pager
```

Use the relevant firewall and MAC inspection commands from earlier sections. Some commands require systemd, GNU utilities or installed security packages. A missing tool is not proof of an insecure system.

### Example finding (hypothetical)

| Field | Example |
|---|---|
| ID | LINUX-001 |
| Observation | An unnecessary service is listening on a network interface |
| Evidence | Local socket inventory and service configuration |
| Risk | Additional network exposure |
| Severity | Medium, illustrative; adjust for actual reachability and impact |
| Recommendation | Confirm business need and restrict or disable the service if approved |
| Verification | Repeat socket inventory and required service checks |
| Status | Open until verified |

### Final lab checklist

- [ ] Scope and authorization documented; snapshot available.
- [ ] Accounts and administrative privileges reviewed.
- [ ] Password policy and authentication settings reviewed.
- [ ] SELinux or AppArmor status verified where applicable.
- [ ] Firewall policy matches required services.
- [ ] Fail2ban configuration reviewed where applicable.
- [ ] Security update status recorded.
- [ ] Audit and system logs reviewed and protected.
- [ ] Findings prioritized and remediation verified.
- [ ] Sensitive evidence redacted before sharing.

---

## Revision and presentation guide

### Quick revision

| Topic | Remember |
|---|---|
| DAC / MAC | Ordinary permissions / centrally enforced policy |
| Least privilege | Minimum necessary access |
| Authentication / authorization | Prove identity / determine allowed actions |
| PAM | Modular authentication and session framework |
| SELinux / AppArmor | Label-based / primarily path-based confinement |
| Firewalld / UFW / nftables | Zones / simplified policy / direct packet filtering |
| Fail2ban | Log-based temporary blocking |
| Updates | Reduce exposure to known vulnerabilities |
| Auditd | Record selected security-relevant events |
| Hardening / auditing | Reduce exposure / evaluate and verify controls |

### Interview questions and answers

1. **Why is defense in depth important?** One control can fail; independent layers reduce reliance on it.
2. **What is least privilege?** Granting only access needed for a task.
3. **Does authentication imply authorization?** No; verified identity does not determine every allowed operation.
4. **What does PAM do?** Provides modular authentication, account, password and session management.
5. **What is SELinux permissive mode?** Policy denials are recorded without SELinux enforcement.
6. **How does AppArmor differ from SELinux?** It primarily uses application profiles and paths rather than SELinux labels.
7. **What is a Firewalld zone?** A policy grouping associated with a network trust level.
8. **What is a base chain in nftables?** A chain attached to a packet-processing hook.
9. **Does Fail2ban replace MFA?** No; it limits matching repeated events, while MFA strengthens identity verification.
10. **Why use auditd?** To collect selected security events for accountability and investigation.
11. **What is the difference between hardening and auditing?** Hardening changes the security posture; auditing evaluates it against a baseline.
12. **Why verify remediation?** A configuration change alone does not prove that the intended control works.

### Suggested presentation sequence (30 minutes)

| Time | Slide topic | Talking point |
|---|---|---|
| 3 min | Security fundamentals | CIA triad and defense in depth |
| 4 min | Identity and privilege | Authentication, authorization, passwords |
| 3 min | PAM | Four management groups |
| 4 min | Mandatory access control | SELinux versus AppArmor |
| 5 min | Network defense | Firewalld, UFW and nftables |
| 3 min | Fail2ban and updates | Prevention and maintenance |
| 3 min | Auditd and hardening | Evidence and baseline |
| 3 min | Authorized lab demonstration | Read-only inspection and sample finding |
| 2 min | Summary and questions | Layered defense and continuous verification |

### Glossary

| Term | Definition |
|---|---|
| ACL | Access control list |
| AVC | Access vector cache; associated with SELinux access decisions |
| CVE | Common Vulnerabilities and Exposures identifier |
| MFA | Multi-factor authentication |
| LSM | Linux Security Modules framework |
| Baseline | Agreed secure configuration standard |
| Remediation | Corrective action for a finding |

## References

Official documentation and further reading (links provided for reference; not live-verified):

- [Linux kernel security documentation](https://docs.kernel.org/security/)
- [Linux-PAM project](https://github.com/linux-pam/linux-pam)
- [SELinux Project](https://selinuxproject.org/)
- [AppArmor documentation](https://apparmor.net/)
- [Firewalld documentation](https://firewalld.org/documentation/)
- [Ubuntu firewall documentation](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
- [Nftables wiki](https://wiki.nftables.org/)
- [Fail2ban project](https://github.com/fail2ban/fail2ban)
- [Linux Audit userspace project](https://github.com/linux-audit/audit-userspace)
- [NIST digital identity guidelines](https://pages.nist.gov/800-63-4/)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)

Local manuals: `man chmod`, `man sudoers`, `man pam.d`, `man nft`, `man auditctl`, `man ausearch` (where installed).

---

**Module conclusion:** Linux system security depends on layered access control, secure authentication, minimal network exposure, timely maintenance and trustworthy audit evidence. Apply controls deliberately, verify their effectiveness and revisit the baseline as the system changes.

**End of Module 22 — Linux System Security**
