# Level 4: Linux Networking and Servers

# Module 20 — SSH and Remote Administration

![Level](https://img.shields.io/badge/Level-04-blue) ![Module](https://img.shields.io/badge/Module-20-blue) ![Platform](https://img.shields.io/badge/Platform-Linux-lightgrey)

> Learn how to administer Linux systems remotely using encrypted connections, verified identities, least privilege and reproducible configuration.

**Audience:** Beginner to intermediate Linux learners  
**Prerequisites:** Linux shell, permissions, networking fundamentals and Module 19  
**Lab environment:** Two personally controlled Linux virtual machines on an isolated network

## Table of contents

1. [SSH architecture](#1-ssh-architecture)
2. [OpenSSH server and client](#2-openssh-server-and-client)
3. [Password and key-based authentication](#3-password-and-key-based-authentication)
4. [SSH key management](#4-ssh-key-management)
5. [SSH configuration](#5-ssh-configuration)
6. [SCP and SFTP](#6-scp-and-sftp)
7. [Secure remote administration](#7-secure-remote-administration)
8. [SSH tunneling fundamentals](#8-ssh-tunneling-fundamentals)
9. [SSH server hardening](#9-ssh-server-hardening)
10. [Troubleshooting](#10-troubleshooting)
11. [Practical lab](#11-practical-lab)
12. [Command reference](#12-command-reference)
13. [Interview questions](#13-interview-questions)
14. [Presentation plan](#14-presentation-plan)
15. [Learning checklist](#15-learning-checklist)
16. [References](#16-references)

## Learning objectives

By the end of this module, you should be able to explain the SSH protocol, establish verified remote sessions, manage authentication keys, transfer files securely, understand forwarding, apply defensive configuration and diagnose common connection failures.

---

## 1. SSH architecture

Secure Shell (SSH) is a protocol for secure remote login and other network services over an untrusted network. It provides confidentiality, integrity and authentication. SSH normally runs over TCP port 22, although administrators can configure another port.

```mermaid
flowchart LR
    A[SSH client] -->|Encrypted SSH connection over TCP| B[SSH server: sshd]
    B --> C[Remote shell]
    B --> D[SFTP subsystem]
    B --> E[Authorized forwarding]
```

### 1.1 Protocol layers

| Layer | Responsibility |
|---|---|
| Transport | Algorithm negotiation, key exchange, server authentication, encryption and integrity |
| User authentication | Verifies the identity of the connecting user |
| Connection | Multiplexes logical channels over the secure transport |

### 1.2 Connection lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Establish TCP connection
    C<<->>S: Exchange protocol versions and negotiate algorithms
    C<<->>S: Key exchange and server host authentication
    Note over C,S: Encrypted transport established
    C->>S: User authentication request
    S-->>C: Authentication result
    C<<->>S: Open session and exchange protected data
```

The server proves its identity using a host key. The client checks that identity against a trusted fingerprint or previously recorded key. The server then authenticates the user. These are separate checks.

### 1.3 SSH versus Telnet

| Feature | SSH | Traditional Telnet |
|---|---|---|
| Default TCP port | 22 | 23 |
| Confidentiality | Encrypted | Generally plaintext |
| Integrity protection | Yes | No comparable built-in protection |
| Typical use | Secure remote administration | Legacy systems and historical study |

**Key takeaway:** Encryption alone does not establish trust. Verify the server identity before authenticating.

## 2. OpenSSH server and client

OpenSSH is a widely used implementation of SSH. The client initiates connections; the server daemon (`sshd`) accepts them.

| Component | Purpose |
|---|---|
| `ssh` | Remote login and command execution |
| `sshd` | SSH server daemon |
| `ssh-keygen` | Generate and inspect keys |
| `ssh-copy-id` | Install a public key for an authorized account |
| `ssh-agent` / `ssh-add` | Manage keys for client authentication |
| `scp` | Secure file copying |
| `sftp` | Interactive secure file transfer |

### 2.1 Installation in a lab VM

Ubuntu / Debian:

```bash
sudo apt update
sudo apt install openssh-client openssh-server
sudo systemctl enable --now ssh
systemctl status ssh --no-pager
```

Fedora:

```bash
sudo dnf install openssh-clients openssh-server
sudo systemctl enable --now sshd
systemctl status sshd --no-pager
```

Service names vary by distribution. Keep the VM on an isolated network; do not expose it to the public internet for this exercise.

### 2.2 Connecting to a server

Throughout this guide, `192.168.56.20` is an illustrative private address for your own lab server and `student` is an existing unprivileged account. Replace both with your lab values.

```bash
ssh -V
ssh student@192.168.56.20
ssh student@192.168.56.20 hostname
```

For a non-default port, the client syntax is `ssh -p PORT user@host`.

Before accepting a first-time host key, compare its fingerprint with the server's fingerprint obtained through a trusted VM console:

```bash
# On the server console
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Do not accept an unexpected key change without investigating it.

## 3. Password and key-based authentication

| Property | Password | Public-key authentication |
|---|---|---|
| Proof | Knowledge of a password | Possession of a private key |
| Server stores | Account password verifier (normally a hash) | Authorized public key |
| Main concern | Weak or reused passwords | Theft or misuse of private keys |
| Recommended practice | Unique strong password, MFA where supported | Passphrase-protected key, MFA where appropriate |

In public-key authentication, the client signs authentication data using its private key. The server verifies the signature using the corresponding public key. The private key is not transmitted to the server.

```mermaid
flowchart LR
    A[Client private key] --> B[Digital signature]
    B --> C[Server verification]
    D[Authorized public key] --> C
    C --> E[Authentication decision]
```

A key passphrase protects the local private-key file; it is not the remote account password. SSH may also support keyboard-interactive authentication, certificates and multifactor authentication depending on configuration.

## 4. SSH key management

### 4.1 Generate a dedicated lab key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_lab -C "linux-lab"
```

Choose a strong passphrase when prompted. Do not overwrite an existing key. Ed25519 is a modern default where supported; environments with specific compliance requirements may require a different algorithm.

| File | Meaning | Share? |
|---|---|---|
| `~/.ssh/id_ed25519_lab` | Private key | Never share |
| `~/.ssh/id_ed25519_lab.pub` | Public key | May be installed on authorized servers |
| `~/.ssh/authorized_keys` | Public keys permitted for an account | Manage on server |
| `~/.ssh/known_hosts` | Trusted server host identities | Manage on client |

### 4.2 Install and test the public key

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_lab.pub student@192.168.56.20
ssh -i ~/.ssh/id_ed25519_lab -o IdentitiesOnly=yes student@192.168.56.20
```

This assumes the server already permits an authorized initial login. Verify key-based access before changing any server authentication settings.

### 4.3 Permissions and agent

```bash
# Client
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519_lab
# Server, as the target user
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

If your desktop does not already provide an agent, start one for the current shell:

```bash
eval "$(ssh-agent -s)"
ssh-add -t 1h ~/.ssh/id_ed25519_lab
ssh-add -l
ssh-add -d ~/.ssh/id_ed25519_lab
```

Use separate keys for separate trust contexts, maintain an inventory, revoke lost keys from authorized accounts, and protect backups. Avoid agent forwarding unless explicitly required and approved.

## 5. SSH configuration

### 5.1 Configuration locations

| Path | Scope |
|---|---|
| `~/.ssh/config` | Per-user client configuration |
| `/etc/ssh/ssh_config` | System-wide client configuration |
| `/etc/ssh/sshd_config` | Server configuration |
| `/etc/ssh/sshd_config.d/` | Server drop-ins, when included by main configuration |

### 5.2 Client configuration example

Add this to `~/.ssh/config` on the client:

```sshconfig
Host linux-lab
    HostName 192.168.56.20
    User student
    Port 22
    IdentityFile ~/.ssh/id_ed25519_lab
    IdentitiesOnly yes
    ForwardAgent no
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

```bash
chmod 600 ~/.ssh/config
ssh -G linux-lab
ssh linux-lab
```

`ssh -G` prints the effective client configuration. The keepalive options detect an unresponsive connection; they are not a substitute for server-side idle-session policy.

### 5.3 Server configuration workflow

Before changing the server, keep a working console and existing SSH session available. Back up configuration, review included files, validate syntax, reload the service, and test a separate session before closing the original one.

```bash
sudo sshd -t
sudo sshd -T
# Ubuntu/Debian, if the service supports reload
sudo systemctl reload ssh
# Fedora alternative: sudo systemctl reload sshd
```

OpenSSH generally uses the first obtained value for most directives. Include ordering and conditional `Match` blocks matter. Do not assume a later drop-in overrides an earlier setting. For connection-specific evaluation, consult `sshd -T -C` in the manual.

## 6. SCP and SFTP

Both tools use SSH for protected file transfer. Modern OpenSSH `scp` uses SFTP by default (since OpenSSH 9.0); older versions may use the legacy SCP protocol.

### 6.1 SCP examples

```bash
printf 'Module 20 lab\n' > notes.txt
scp notes.txt linux-lab:~/notes.txt
scp linux-lab:~/notes.txt ./notes-copy.txt
sha256sum notes.txt notes-copy.txt
```

The hashes should match if the file contents are identical. Check destination paths to avoid overwriting files. `scp -P PORT` specifies a port (uppercase P), unlike `ssh -p`.

### 6.2 SFTP interactive session

```bash
sftp linux-lab
```

```text
sftp> pwd
sftp> lpwd
sftp> ls
sftp> put notes.txt notes-sftp.txt
sftp> get notes-sftp.txt notes-sftp-copy.txt
sftp> bye
```

| Command | Meaning |
|---|---|
| `pwd` / `lpwd` | Remote / local working directory |
| `cd` / `lcd` | Change remote / local directory |
| `ls` / `lls` | List remote / local files |
| `put` / `get` | Upload / download |
| `bye` | End session |

SFTP is not FTP or FTPS. It is a distinct file-transfer protocol commonly carried by SSH.

## 7. Secure remote administration

Use a named unprivileged account and elevate privileges only for necessary administrative tasks. Verify the destination before executing commands.

```bash
ssh linux-lab
whoami
hostname
uptime
free -h
df -h
exit
```

For a single read-only remote command:

```bash
ssh linux-lab 'hostname; uptime; df -h'
```

The single quotes prevent the local shell from interpreting the command before it is sent. Be especially careful with variable expansion, scripts and commands that modify files.

### Operational practices

- Use only systems and accounts you own or are authorized to administer.
- Keep OpenSSH and the operating system updated.
- Verify host keys through a trusted channel.
- Apply least privilege and keep auditable named accounts.
- Avoid storing credentials in scripts, repositories or command-line arguments.
- Maintain a recovery console and tested backups.
- Review authentication logs and revoke access when no longer needed.

## 8. SSH tunneling fundamentals

SSH forwarding carries application connections through an encrypted SSH channel. It is useful for approved access to internal services without directly publishing those services to the internet.

| Forwarding type | Listener location | Concept |
|---|---|---|
| Local (`-L`) | Client side | Reach an approved destination through the server |
| Remote (`-R`) | Server side | Reach an approved destination through the client |
| Dynamic (`-D`) | Client side | Provides a SOCKS proxy for compatible applications |

```mermaid
flowchart LR
    A[Local application] --> B[Client loopback listener]
    B -->|Encrypted SSH channel| C[SSH server]
    C --> D[Approved internal application]
```

### Local forwarding lab

On your own lab server, create a temporary HTTP service containing only a harmless test file:

```bash
mkdir -p ~/ssh-lab-web
printf 'SSH forwarding lab\n' > ~/ssh-lab-web/index.html
python3 -m http.server 8000 --bind 127.0.0.1 --directory ~/ssh-lab-web
```

On your client, in a separate terminal:

```bash
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:8080:127.0.0.1:8000 linux-lab
```

From another client terminal:

```bash
curl http://127.0.0.1:8080/
```

Expected body: `SSH forwarding lab`. Stop both foreground processes with Ctrl+C when finished. The local listener is explicitly bound to loopback. This example requires server policy to permit local forwarding. SSH protects the tunnel segment, not necessarily traffic beyond the tunnel endpoint. Forwarding must never be used to circumvent organizational access controls.

## 9. SSH server hardening

Hardening reduces unnecessary access and features while preserving authorized administration. Apply changes in a disposable VM first.

### 9.1 Example policy

The following is an illustrative server policy for a key-only lab where the `student` account has already been tested. Integrate it with the existing configuration rather than blindly appending it.

```sshconfig
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30
AllowUsers student
AllowAgentForwarding no
X11Forwarding no
AllowTcpForwarding no
```

| Directive | Purpose |
|---|---|
| `PermitRootLogin no` | Disallow direct root SSH login |
| `PasswordAuthentication no` | Disable SSH password authentication |
| `KbdInteractiveAuthentication no` | Disable keyboard-interactive authentication |
| `AllowUsers` | Restrict permitted account names |
| `MaxAuthTries` | Limit authentication attempts per connection |
| `LoginGraceTime` | Limit time allowed to authenticate |
| `AllowTcpForwarding no` | Disable TCP forwarding features |

This policy disables the forwarding lab in Section 8 and may be incompatible with MFA implementations using keyboard-interactive authentication. Complete that lab first. Disabling forwarding alone does not fully prevent an unrestricted shell user from running other networking programs.

### 9.2 Deployment and verification

1. Confirm console recovery and a working key-based login.
2. Back up existing configuration and any relevant drop-ins.
3. Review the effective settings with `sudo sshd -T`.
4. Validate changes with `sudo sshd -t`.
5. Reload the correct service only after validation succeeds.
6. Open a new connection and verify authorized access before closing the original session.
7. Restore the backup through the console if access fails.

Restrict network access using an appropriate firewall or private management network. A non-default port may reduce background noise but is not a replacement for strong authentication or access control.

## 10. Troubleshooting

```mermaid
flowchart TD
    A[SSH connection fails] --> B{Network and TCP reachable?}
    B -->|No| C[Check address, route, firewall and listener]
    B -->|Yes| D{Host identity verified?}
    D -->|No| E[Verify fingerprint through trusted console]
    D -->|Yes| F{User authentication succeeds?}
    F -->|No| G[Check account, key, permissions and logs]
    F -->|Yes| H[Check session or subsystem configuration]
```

| Symptom | Possible cause | Diagnostic action |
|---|---|---|
| Connection timed out | Routing or firewall issue | Check `ip route` and approved firewall rules |
| Connection refused | No listener or active rejection | Check service and `ss -ltn` on server |
| Permission denied | Wrong user, key or policy | Inspect client debug output and server logs |
| Host identification changed | Rebuilt server or possible impersonation | Verify new fingerprint independently |
| Too many authentication failures | Too many agent identities offered | Select intended key with `IdentitiesOnly yes` |
| SFTP fails after login | Subsystem or account restrictions | Review effective configuration and logs |

```bash
# Client diagnostics
ssh -v linux-lab
ssh -G linux-lab
ip route get 192.168.56.20
# Server diagnostics
sudo sshd -t
sudo ss -ltnp
sudo journalctl -u ssh -n 50 --no-pager
# Fedora: use -u sshd instead
```

Never bypass host verification to silence a warning. Debug logs can contain sensitive environment details; redact them before sharing.

## 11. Practical lab

Use two isolated VMs with snapshots and a working console. All outputs are illustrative, not captured from a live environment.

| Exercise | Task | Success criterion |
|---|---|---|
| 1 | Install OpenSSH and inspect service | Service is active and listening |
| 2 | Verify host fingerprint and log in | Correct server identity and account |
| 3 | Generate and install a dedicated key | Key-based login succeeds |
| 4 | Configure a client alias | `ssh linux-lab` works |
| 5 | Copy a test file using SCP | Original and copied hashes match |
| 6 | Upload and retrieve using SFTP | File contents preserved |
| 7 | Run read-only remote commands | Output identifies the lab server |
| 8 | Test loopback-only local forwarding | Test HTTP response received |
| 9 | Apply and verify hardening policy | New authorized key login succeeds |
| 10 | Diagnose a wrong username in the lab | Authentication error explained using logs |

**Lab deliverables:** A network diagram, redacted configuration excerpts, a command transcript, verification results and a short explanation of the security controls. Never include private keys or passwords in your submission.

## 12. Command reference

| Command | Purpose |
|---|---|
| `ssh -V` | Show client version |
| `ssh user@host` | Connect to a remote account |
| `ssh -v host` | Debug connection |
| `ssh -G host` | Display effective client settings |
| `ssh-keygen -t ed25519` | Generate a key (choose a safe filename) |
| `ssh-keygen -lf file.pub` | Inspect public-key fingerprint |
| `ssh-copy-id -i file.pub user@host` | Install authorized public key |
| `ssh-add -l` | List agent identities |
| `scp source destination` | Copy files securely |
| `sftp host` | Open interactive transfer session |
| `sudo sshd -t` | Validate server configuration |
| `sudo sshd -T` | Display effective server configuration |
| `ss -ltn` | Inspect listening TCP sockets |
| `journalctl -u ssh` | Inspect service logs (Debian/Ubuntu) |

## 13. Interview questions

<details><summary>1. What is SSH?</summary>
An encrypted protocol for remote login and other secure network services.
</details>
<details><summary>2. What is the default SSH port?</summary>
TCP 22, although it is configurable.
</details>
<details><summary>3. What is the difference between ssh and sshd?</summary>
ssh is the client; sshd is the server daemon.
</details>
<details><summary>4. What are the three SSH protocol layers?</summary>
Transport, user authentication and connection.
</details>
<details><summary>5. Does a private key travel to the server?</summary>
No. The client proves possession by producing a digital signature.
</details>
<details><summary>6. What is known_hosts?</summary>
A client-side record of trusted server host identities.
</details>
<details><summary>7. What is authorized_keys?</summary>
A server-side account file listing permitted public keys, subject to server policy.
</details>
<details><summary>8. Why protect a private key with a passphrase?</summary>
It adds protection if the private-key file is stolen.
</details>
<details><summary>9. What is ssh-agent?</summary>
A process that holds authentication identities and performs signing operations for clients.
</details>
<details><summary>10. How do SCP and SFTP differ?</summary>
SCP provides a copying interface; SFTP provides interactive and scripted file management. Modern SCP uses SFTP by default.
</details>
<details><summary>11. What is SSH forwarding?</summary>
Transporting application connections through an SSH channel, subject to access policy.
</details>
<details><summary>12. Why disable direct root login?</summary>
To reduce direct privileged access and encourage accountable named-user administration.
</details>
<details><summary>13. How do you validate sshd configuration?</summary>
Run sudo sshd -t before reloading and inspect effective settings with sudo sshd -T.
</details>
<details><summary>14. How should you handle a changed host key?</summary>
Investigate and verify the new fingerprint independently before updating trust records.
</details>
<details><summary>15. Does changing the SSH port make it secure?</summary>
No. Strong authentication, patching, network restrictions and least privilege remain necessary.
</details>

## 14. Presentation plan

Suggested duration: **45 minutes**.

| Time | Topic | Demonstration |
|---|---|---|
| 0–5 min | SSH purpose and architecture | Protocol diagram |
| 5–10 min | OpenSSH components | Service and client inspection |
| 10–20 min | Authentication and key management | Verified key login |
| 20–27 min | Configuration and transfers | Alias, SCP and SFTP |
| 27–33 min | Remote administration and forwarding | Read-only commands and local lab |
| 33–40 min | Hardening and troubleshooting | Validate policy and inspect logs |
| 40–45 min | Review | Interview questions and discussion |

**Presentation conclusion:** Secure remote administration depends on verifying both identities, protecting credentials, limiting privileges and maintaining a tested recovery path.

## 15. Learning checklist

- [ ] Explain SSH architecture and connection lifecycle.
- [ ] Distinguish host authentication from user authentication.
- [ ] Install and inspect OpenSSH components.
- [ ] Generate, protect and revoke authentication keys.
- [ ] Configure a client alias and inspect effective settings.
- [ ] Transfer and verify files using SCP and SFTP.
- [ ] Explain local, remote and dynamic forwarding.
- [ ] Apply and validate a defensive server policy.
- [ ] Diagnose network, identity and authentication failures.
- [ ] Complete the isolated lab without exposing credentials.

## 16. References

- [OpenSSH manuals](https://www.openssh.com/manual.html)
- [ssh(1)](https://man.openbsd.org/ssh)
- [sshd(8)](https://man.openbsd.org/sshd)
- [ssh_config(5)](https://man.openbsd.org/ssh_config)
- [sshd_config(5)](https://man.openbsd.org/sshd_config)
- [RFC 4251 — SSH protocol architecture](https://www.rfc-editor.org/rfc/rfc4251)
- [RFC 4252 — SSH authentication protocol](https://www.rfc-editor.org/rfc/rfc4252)
- [RFC 4253 — SSH transport layer protocol](https://www.rfc-editor.org/rfc/rfc4253)
- [RFC 4254 — SSH connection protocol](https://www.rfc-editor.org/rfc/rfc4254)
- [Ubuntu OpenSSH server documentation](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)

---

**Module 20 complete:** SSH architecture, authentication, key management, configuration, secure transfers, remote administration, forwarding and server hardening.

> Compatibility note: Examples target Ubuntu/Debian and Fedora with modern OpenSSH. Package names, service units, supported algorithms and default policies may differ. Commands, diagrams and reference links have not been live-tested; verify against the installed manuals before applying changes.
