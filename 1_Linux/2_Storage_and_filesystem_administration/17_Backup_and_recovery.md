# Module 17: Backup and Recovery

**Level 3 — Storage and Filesystem Administration | Linux System Administration**

![Level](https://img.shields.io/badge/Level-3-blue) ![Platform](https://img.shields.io/badge/Platform-Linux-lightgrey) ![Module](https://img.shields.io/badge/Module-17-teal)

> A backup is useful only when it can be restored within the required recovery window.

## Table of contents

1. [Learning objectives](#1-learning-objectives)
2. [Backup strategies](#2-backup-strategies)
3. [Archiving and compression](#3-archiving-and-compression)
4. [ZIP archives](#4-zip-archives)
5. [Rsync](#5-rsync)
6. [Remote backups](#6-remote-backups)
7. [Backup automation](#7-backup-automation)
8. [System recovery](#8-system-recovery)
9. [Disaster recovery planning](#9-disaster-recovery-planning)
10. [Restoration testing](#10-restoration-testing)
11. [Integrated practical lab](#11-integrated-practical-lab)
12. [Troubleshooting](#12-troubleshooting)
13. [Command cheat sheet](#13-command-cheat-sheet)
14. [Interview questions](#14-interview-questions)
15. [Presentation roadmap](#15-presentation-roadmap)
16. [References](#16-references)

---

## 1. Learning objectives

After completing this module, learners should be able to:

- Compare full, incremental and differential backups and their recovery dependencies.
- Archive, compress, inspect and restore files using standard Linux utilities.
- Synchronize directories locally and remotely using rsync and SSH.
- Schedule backups with logging, integrity checks and failure handling.
- Explain system recovery, RPO, RTO and disaster recovery procedures.
- Demonstrate recovery into an isolated directory and verify the restored data.

**Prerequisites:** Linux permissions, shell commands, filesystems, mounting, LVM and basic SSH knowledge. Use a disposable Linux VM and sample data. Commands below assume GNU/Linux, Bash and GNU tar; package names and service configuration vary by distribution.

### Backup architecture

```mermaid
flowchart LR
    A[Source files and applications] --> B[Consistent capture]
    B --> C[Archive or synchronize]
    C --> D[Local backup repository]
    D --> E[Independent offsite copy]
    D --> F[Integrity verification]
    E --> G[Isolated restore test]
    F --> G
    G --> H[Recovery evidence]
```

A **backup** is a recoverable copy of data. An **archive** packages files together; compression reduces their size. A **snapshot** captures a point-in-time state but may depend on the original storage. RAID improves availability but cannot replace independent backups.

## 2. Backup strategies

| Strategy | What is copied | Backup cost | Restore requirements |
|---|---|---|---|
| Full | All selected data | Highest typical storage and time | Latest full backup |
| Incremental | Changes since the previous backup | Usually lowest | Full plus every subsequent incremental in order |
| Differential | Changes since the last full backup | Grows until next full | Full plus latest differential |

### Example weekly schedule

Assume a 100 GiB full backup and 5 GiB of new, non-overlapping changes each day. These are illustrative uncompressed sizes, excluding metadata and deletions.

| Day | Full strategy | Incremental strategy | Differential strategy |
|---|---:|---:|---:|
| Sunday | 100 GiB | 100 GiB | 100 GiB |
| Monday | 105 GiB | 5 GiB | 5 GiB |
| Tuesday | 110 GiB | 5 GiB | 10 GiB |
| Wednesday | 115 GiB | 5 GiB | 15 GiB |
| Total stored | 430 GiB | 115 GiB | 130 GiB |

```mermaid
flowchart TD
    F[Sunday full] --> I1[Monday incremental]
    I1 --> I2[Tuesday incremental]
    I2 --> I3[Wednesday incremental]
    F --> D1[Monday differential]
    F --> D2[Tuesday differential]
    F --> D3[Wednesday differential]
```

Incremental backups save capacity but create a longer dependency chain. Differential backups simplify restoration at the expense of increasing backup size. Actual results depend on churn, deduplication, compression and the backup software.

### The 3-2-1-1-0 principle

- 3 copies of important data, including production.
- 2 different storage media or suitably independent storage types.
- 1 offsite copy.
- 1 offline or immutable copy.
- 0 unresolved errors in verification and recovery tests.

Use independent credentials, encryption and retention controls. A mounted backup drive accessible with production credentials may be vulnerable to the same incident as production.

## 3. Archiving and compression

### Prepare a safe practice workspace

Run the examples in Bash. The following creates a new unique directory, avoiding existing system files. Keep the same shell for the exercises.

```bash
LAB=$(mktemp -d "$HOME/backup-lab.XXXXXX")
mkdir -p "$LAB"/{source,archives,restore,mirror,state}
printf 'Linux backup training\n' > "$LAB/source/notes.txt"
printf 'port=8080\n' > "$LAB/source/app.conf"
cd "$LAB"
```

### tar fundamentals

`tar` combines files and directories into one archive. Compression is optional.

| Option | Meaning |
|---|---|
| `-c` | Create archive |
| `-t` | List archive members |
| `-x` | Extract archive |
| `-f` | Specify archive filename |
| `-v` | Verbose output |
| `-C` | Change directory for file operations |
| `-z` | gzip compression |
| `-j` | bzip2 compression |
| `-J` | xz compression |

```bash
tar -cf archives/full.tar -C source .
tar -tf archives/full.tar
mkdir -p restore/plain
tar -xf archives/full.tar -C restore/plain
```

Using `-C source .` includes hidden files and stores relative member paths. Extract only trusted archives into a new isolated directory, not directly over live system files.

### Compression formats

| Utility | Extension | Typical trade-off | Archive flag |
|---|---|---|---|
| gzip | `.gz` | Fast, widely compatible | `-z` |
| bzip2 | `.bz2` | Often better compression than gzip, slower | `-j` |
| xz | `.xz` | Often high compression, greater CPU/memory cost | `-J` |

```bash
tar -czf archives/full.tar.gz -C source .
tar -cjf archives/full.tar.bz2 -C source .
tar -cJf archives/full.tar.xz -C source .
ls -lh archives/
gzip -t archives/full.tar.gz
bzip2 -t archives/full.tar.bz2
xz -t archives/full.tar.xz
```

Standalone compressors operate on streams or individual files, not directory trees. Use `-c` to keep the input unchanged:

```bash
gzip -c source/notes.txt > archives/notes.txt.gz
bzip2 -c source/notes.txt > archives/notes.txt.bz2
xz -c source/notes.txt > archives/notes.txt.xz
gzip -dc archives/notes.txt.gz
```

Compression ratios are data-dependent; already compressed media may gain little. Compression is not encryption.

### GNU tar incremental backups

GNU tar's listed-incremental feature tracks changes in a snapshot metadata file (`.snar`). Preserve each successful archive and protect its state file. Do not run simultaneous jobs against the same state.

```bash
tar --listed-incremental=state/chain.snar -czf archives/base.tar.gz -C source .
cp state/chain.snar state/full-baseline.snar
printf 'Monday update\n' >> source/notes.txt
tar --listed-incremental=state/chain.snar -czf archives/inc-01.tar.gz -C source .
printf 'Tuesday update\n' > source/new.txt
tar --listed-incremental=state/chain.snar -czf archives/inc-02.tar.gz -C source .
```

For a differential backup, copy the original full-backup state to a fresh working state before each run:

```bash
cp state/full-baseline.snar state/diff-working.snar
tar --listed-incremental=state/diff-working.snar -czf archives/diff-02.tar.gz -C source .
```

Restore the incremental chain in chronological order into an empty dedicated directory. GNU tar incremental extraction can remove files to reproduce the saved state; never point it at production or an unrelated directory.

```bash
mkdir -p restore/chain
for archive in base inc-01 inc-02; do
    tar --listed-incremental=/dev/null -xzf "archives/$archive.tar.gz" -C restore/chain || break
done
diff -r source restore/chain
```

For the differential strategy, restore `base.tar.gz` followed by `diff-02.tar.gz` into another empty directory using the same incremental extraction option. In production, stage state changes and publish them only after a successful backup. If a chain is incomplete, do not treat later incrementals as independently restorable.

### Metadata and application consistency

GNU tar supports `--acls --xattrs --selinux --numeric-owner` for Linux metadata preservation where supported and permitted. A complete system backup may also require filesystem-specific metadata, boot configuration and application-native exports. Copying an active database directory does not guarantee a recoverable database. Use database-native backup tools or coordinated snapshots with application quiescing.

## 4. ZIP archives

ZIP is useful for cross-platform file exchange and per-file compression. It is not generally the best choice for faithful Linux system metadata preservation.

```bash
(cd source && zip -r ../archives/project.zip .)
unzip -l archives/project.zip
unzip -t archives/project.zip
mkdir -p restore/zip
unzip archives/project.zip -d restore/zip
```

| Command | Purpose |
|---|---|
| `zip -r archive.zip directory/` | Recursively archive a directory |
| `unzip -l archive.zip` | List contents |
| `unzip -t archive.zip` | Test archive |
| `unzip archive.zip -d destination/` | Extract to destination |

Do not rely on legacy ZIP password protection for sensitive backups. Use an approved authenticated encryption solution and protect recovery keys separately.

## 5. Rsync

`rsync` synchronizes files efficiently, typically transferring only changed files and, for suitable remote transfers, changed blocks within files. A single synchronized mirror is not a versioned backup.

```bash
rsync -avhn source/ mirror/  # preview
rsync -avh source/ mirror/   # copy
rsync -avhnc source/ mirror/ # checksum-based comparison preview
```

| Option | Purpose |
|---|---|
| `-a` | Archive mode: recursive copy and common metadata |
| `-v` | Verbose output |
| `-h` | Human-readable sizes |
| `-n` | Dry run |
| `-H` | Preserve hard links |
| `-A` | Preserve ACLs |
| `-X` | Preserve extended attributes |
| `-c` | Compare file contents using checksums |
| `--itemize-changes` | Explain proposed changes |
| `--partial` | Keep partial transfers for later retry |

**Trailing slash:** `source/` copies the contents; `source` copies the directory itself into an existing destination. Always verify paths. `--delete` removes destination entries missing from the source and can propagate accidental deletions; use a dry run and independent retained versions before considering it.

### Versioned snapshots with hard links

```bash
mkdir -p snapshots/day1 snapshots/day2
rsync -a source/ snapshots/day1/
printf 'Updated content\n' >> source/notes.txt
rsync -a --link-dest="$LAB/snapshots/day1" source/ snapshots/day2/
ls -li snapshots/day{1,2}/app.conf
```

Unchanged files can share inodes between snapshots on the same filesystem. Never modify snapshot files in place: changes to shared inodes affect other versions. Keep snapshots read-only to ordinary users and replicate them independently. Each snapshot presents a full directory tree, although storage is shared.

## 6. Remote backups

Remote backups separate source and destination failure domains. SSH provides encrypted transport and server authentication; encryption at rest is a separate requirement.

```mermaid
flowchart LR
    S[Linux source] -->|rsync over SSH| R[Backup server]
    R --> V[Retained versions]
    V --> O[Offline or immutable copy]
    O --> T[Restore environment]
```

The following is a template, not a live server. An administrator must provision the remote account, directory, authentication and verified host key first. Replace the example hostname with the authorized lab server.

```bash
rsync -avhn -e ssh source/ backup@backup.example.org:/srv/backups/module17/incoming/
rsync -avh -e ssh source/ backup@backup.example.org:/srv/backups/module17/incoming/
mkdir -p restore/remote
rsync -avh -e ssh backup@backup.example.org:/srv/backups/module17/incoming/ restore/remote/
```

Use dedicated least-privilege backup identities, verify SSH host fingerprints through a trusted channel, and restrict production access to retained versions. For unattended jobs, use administrator-approved service credentials with limited scope. A server-side pull architecture can reduce the ability of a compromised source to modify backup history. Object storage is another option, with versioning, lifecycle policies and immutable retention where supported.

## 7. Backup automation

An automated job should check its prerequisites, prevent overlap, capture errors, validate output, and publish only completed backups. Monitoring must detect missed runs as well as explicit failures.

### Example Bash backup script

Save as `backup.sh` inside the lab workspace. This example uses a local full archive, not a production-grade backup service. It deliberately retains all successful backups; configure retention separately according to policy.

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077
BASE=$(cd -- "$(dirname -- "$0")" && pwd)
SRC="$BASE/source"
DEST="$BASE/automated"
mkdir -p "$DEST"
[[ -d "$SRC" ]] || { echo 'Source missing' >&2; exit 1; }
exec 9>"$DEST/.backup.lock"
flock -n 9 || { echo 'Backup already running' >&2; exit 1; }
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
WORK=$(mktemp -d "$DEST/.pending.XXXXXX")
trap 'rm -f -- "$WORK/data.tar.gz" "$WORK/SHA256SUMS"; rmdir -- "$WORK" 2>/dev/null || true' EXIT

tar -czf "$WORK/data.tar.gz" -C "$SRC" .
gzip -t "$WORK/data.tar.gz"
tar -tzf "$WORK/data.tar.gz" >/dev/null
(cd "$WORK" && sha256sum data.tar.gz > SHA256SUMS && sha256sum -c SHA256SUMS)
FINAL="$DEST/$STAMP"
[[ ! -e "$FINAL" ]] || { echo 'Backup name collision' >&2; exit 1; }
mv -T -- "$WORK" "$FINAL"
printf '%s Backup completed: %s\n' "$(date -Is)" "$FINAL"
```

Run `bash backup.sh` and inspect `automated/`. The script assumes GNU utilities and `flock` from util-linux. A successful checksum proves byte consistency against its manifest, not application recoverability or protection against malicious replacement of both files.

### Cron scheduling

Use `crontab -e` to edit your own user's crontab. Replace the absolute paths with your actual lab paths. This runs every day at 02:00 in the scheduler's configured timezone.

```cron
0 2 * * * /bin/bash /absolute/path/to/backup.sh >> /absolute/path/to/backup.log 2>&1
```

| Field | Allowed values |
|---|---|
| Minute | 0–59 |
| Hour | 0–23 |
| Day of month | 1–31 |
| Month | 1–12 |
| Day of week | 0–7 (Sunday 0 or 7) |

Cron has a limited environment. Use absolute paths, avoid interactive prompts, monitor exit status and rotate logs. Remove the lab schedule after the exercise.

### systemd timer alternative

On systems with a functioning systemd user manager, save the following as `~/.config/systemd/user/module17-backup.service` and `module17-backup.timer`. Replace the script path.

```ini
[Unit]
Description=Module 17 backup

[Service]
Type=oneshot
ExecStart=/bin/bash /absolute/path/to/backup.sh
```

```ini
[Unit]
Description=Daily Module 17 backup

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now module17-backup.timer
systemctl --user list-timers
journalctl --user -u module17-backup.service
```

`Persistent=true` catches a missed calendar activation when the timer becomes active again. User timers may not run while logged out unless the system is configured accordingly. Choose either cron or systemd for this lab, not both. Disable the timer with `systemctl --user disable --now module17-backup.timer` when finished.

## 8. System recovery

Recovery scope ranges from one file to an entire host. The recovery method depends on the failure, available backups and required service continuity.

| Failure | Recovery approach |
|---|---|
| Deleted file | Restore a retained version to staging |
| Broken configuration | Compare and restore known-good configuration |
| Filesystem or disk failure | Diagnose, replace or repair storage, then restore |
| Unbootable host | Use authorized rescue media and inspect boot/storage configuration |
| Complete host loss | Rebuild a compatible host and restore services and data |
| Security incident | Isolate, investigate and recover from a verified clean backup |

### Recovery workflow

```mermaid
flowchart TD
    A[Identify incident and scope] --> B[Protect remaining data]
    B --> C[Select verified recovery point]
    C --> D[Prepare isolated recovery environment]
    D --> E[Restore data and configuration]
    E --> F{Validation passed?}
    F -->|No| C
    F -->|Yes| G[Approved service cutover]
    G --> H[Document results]
```

For bare-metal recovery, inventory the partition layout, RAID, LUKS, LVM, filesystems, mount points, package versions, boot mode and application dependencies. Keep encryption recovery keys and configuration backups separately protected. Recreate the storage stack in the correct order on replacement hardware, restore data and metadata, verify UUID references in `/etc/fstab` and `/etc/crypttab`, and follow distribution-specific bootloader recovery procedures. Do not blindly restore a bootloader or partition table to a different disk.

Read-only diagnostic commands:

```bash
lsblk -f
findmnt
df -hT
systemctl --failed
journalctl -b -p err
```

These inspect the current environment; a rescue environment may show different devices or logs. Recovery of production systems requires authorized access, backups and an approved runbook.

## 9. Disaster recovery planning

**RPO (Recovery Point Objective):** maximum acceptable data loss expressed as time. **RTO (Recovery Time Objective):** target time to restore an agreed service level.

Example: An RPO of four hours means recovery should lose no more than four hours of committed data. An RTO of two hours means the service should return within two hours of disruption. Backup frequency alone does not guarantee RPO: failed jobs and replication lag also matter.

```mermaid
flowchart LR
    A[Last usable recovery point] -->|Actual data loss window| B[Disruption]
    B -->|Actual recovery duration| C[Service restored]
```

### Illustrative service policy

| Service | RPO | RTO | Protection method |
|---|---|---|---|
| Transaction database | 15 min | 1 hour | Native backups and transaction-log archiving |
| Shared documents | 4 hours | 4 hours | Versioned backups and offsite replication |
| Static website | 24 hours | 2 hours | Daily archive and deployment repository |

Targets are examples, not guarantees. Validate them against measured recovery times and business requirements.

### Recovery plan checklist

- [ ] Identify critical services, dependencies and owners.
- [ ] Define RPO, RTO and acceptable retention.
- [ ] Maintain inventory, credentials and emergency contact procedures.
- [ ] Protect offsite copies and encryption keys independently.
- [ ] Document incident declaration, escalation and recovery order.
- [ ] Test recovery and service validation regularly.
- [ ] Record results, gaps, corrective actions and approval.

A sample retention policy might keep 7 daily, 4 weekly and 12 monthly recovery points. Capacity, legal obligations, privacy and incremental dependencies determine the real policy. Never expire a full backup while retained incrementals still depend on it.

## 10. Restoration testing

Backup completion, archive readability, checksum verification and successful application recovery are different levels of assurance. Test all relevant levels.

```bash
# Create a fresh recovery point from the current source.
tar -czf archives/verified.tar.gz -C source .
(cd archives && sha256sum verified.tar.gz > verified.sha256)
(cd archives && sha256sum -c verified.sha256)
mkdir -p restore/verified
time tar -xzf archives/verified.tar.gz -C restore/verified
diff -r source restore/verified
```

Expected result: checksum reports `OK`, extraction succeeds and `diff` prints nothing with exit status 0. Compare against the source state at backup time, not a source that has changed since capture. For production, also verify ownership, ACLs, extended attributes, application startup and representative transactions in an isolated environment.

### Restore test record

| Field | Example |
|---|---|
| Recovery point | Latest verified archive |
| Restore destination | Isolated test directory |
| Integrity result | SHA-256 matches |
| Functional result | Expected files readable |
| Recovery duration | Record measured time |
| RPO/RTO compliance | Compare measured results with targets |
| Reviewer | Assigned administrator |

Do not report a successful test merely because a backup command exited successfully. Record failures and repeat the test after corrective action.

## 11. Integrated practical lab

**Scenario:** Protect a small application configuration directory and recover an earlier version without modifying the current source.

1. Create the sample workspace from section 3.
2. Create and inspect a full compressed archive.
3. Modify a sample file and create incremental and differential backups.
4. Restore each strategy into a separate empty directory and compare expected versions.
5. Create two rsync snapshots and inspect shared inodes for unchanged files.
6. Run the automation script manually and verify its checksum manifest.
7. Simulate a missing file by creating a separate recovery directory without that file; recover the missing file from a trusted archive into staging.
8. Measure restoration time and complete the test record.
9. Optionally repeat with an instructor-provisioned SSH backup server.

**Acceptance criteria:** all expected files recover, checksums match, the original source remains intact, and the learner can explain which recovery points are required. Do not use production data or credentials in this exercise.

## 12. Troubleshooting

| Symptom | Likely cause | Diagnostic or response |
|---|---|---|
| No space left | Capacity or inode exhaustion | `df -h`, `df -i`; review retention |
| Permission denied | Source or destination permissions | `id`, `ls -ld`; use authorized access |
| File changed as we read it | Active writes during archive creation | Coordinate a consistent capture |
| Corrupt archive | Incomplete transfer or storage fault | Compression test and SHA-256 verification; select another copy |
| rsync exit 23 | Partial transfer due to error | Inspect logs and resolve missing permissions or I/O errors |
| rsync exit 24 | Source files vanished during transfer | Review source churn and consistency requirements |
| SSH connection failed | DNS, network, authentication or host-key issue | Verify endpoint and credentials; investigate host-key changes |
| Scheduled job missed | Scheduler, environment or host downtime | Inspect scheduler status and logs |
| Restore differs | Wrong recovery point or incomplete chain | Check manifests and restore dependencies |

Do not silently ignore nonzero exit codes. Treat unexpected checksum mismatches as failures and preserve evidence for investigation.

## 13. Command cheat sheet

| Task | Command |
|---|---|
| Create gzip tar archive | `tar -czf backup.tar.gz directory/` |
| List tar archive | `tar -tzf backup.tar.gz` |
| Restore to existing staging directory | `tar -xzf backup.tar.gz -C staging/` |
| Test gzip stream | `gzip -t backup.tar.gz` |
| Test bzip2 stream | `bzip2 -t backup.tar.bz2` |
| Test xz stream | `xz -t backup.tar.xz` |
| Create ZIP | `zip -r backup.zip directory/` |
| Test ZIP | `unzip -t backup.zip` |
| Preview synchronization | `rsync -avhn source/ destination/` |
| Synchronize | `rsync -avh source/ destination/` |
| Generate checksum | `sha256sum backup.tar.gz` |
| Verify checksum manifest | `sha256sum -c SHA256SUMS` |
| Compare directories | `diff -r source/ restored/` |
| List cron jobs | `crontab -l` |
| List user timers | `systemctl --user list-timers` |

## 14. Interview questions

**1. Why is RAID not a backup?** RAID protects against certain disk failures, not accidental deletion, corruption, theft or site loss.

**2. What distinguishes incremental and differential backups?** Incremental captures changes since the preceding backup; differential captures changes since the full baseline.

**3. What is needed to restore an incremental chain?** The full baseline and every required incremental in chronological order.

**4. Is tar a compression utility?** Tar is an archiver; it can invoke compressors such as gzip, bzip2 and xz.

**5. What does rsync archive mode preserve?** Common permissions, timestamps, symlinks, ownership/group where permitted, devices/special files and recursive structure. Hard links, ACLs and xattrs require additional options.

**6. Why is a mirror not sufficient?** Changes and deletions can propagate to the mirror, eliminating older recovery points.

**7. What is RPO?** The maximum acceptable data-loss window measured in time.

**8. What is RTO?** The target duration for restoring an agreed service level.

**9. Why use an application-native database backup?** It provides a supported way to capture a consistent database and may enable point-in-time recovery.

**10. Does a valid SHA-256 checksum prove recoverability?** No. It checks bytes against a trusted expected digest, not application consistency or functional recovery.

**11. How can backup automation failures be detected?** Monitor exit status, logs, expected completion times, recovery-point age and periodic restore tests.

**12. Why keep offline or immutable copies?** They reduce the risk that a production compromise or accidental deletion destroys all recovery points.

### Knowledge check

- A Sunday full and Monday–Wednesday incrementals exist, but Tuesday is missing. Can Wednesday's state be reliably reconstructed from that chain? Explain.
- A service has a 30-minute RPO but its latest verified backup is two hours old. Has the recovery-point target been met?
- Explain why encryption key recovery must be tested independently of archive integrity.

## 15. Presentation roadmap

Suggested duration: **60 minutes**. Use the diagrams and tables as visual aids and run demonstrations only in the lab workspace.

| Slide | Topic | Minutes |
|---|---|---:|
| 1 | Objectives and importance of backups | 3 |
| 2 | Backup architecture and 3-2-1-1-0 | 4 |
| 3 | Full vs incremental vs differential | 6 |
| 4 | tar and compression demonstration | 6 |
| 5 | ZIP archives | 3 |
| 6 | Rsync and versioned snapshots | 6 |
| 7 | Remote backup architecture | 4 |
| 8 | Cron and systemd automation | 6 |
| 9 | System recovery workflow | 5 |
| 10 | Disaster recovery, RPO and RTO | 5 |
| 11 | Live restoration and validation | 7 |
| 12 | Summary and knowledge check | 5 |

**Key takeaway:** design backups around recovery requirements, not merely around successful copy operations. Independent copies, consistent capture, monitored automation and tested restores form a complete protection strategy.

## 16. References

- [GNU tar manual](https://www.gnu.org/software/tar/manual/)
- [GNU gzip manual](https://www.gnu.org/software/gzip/manual/gzip.html)
- [Rsync documentation](https://rsync.samba.org/documentation.html)
- [XZ Utils](https://tukaani.org/xz/)
- [systemd.timer manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
- [NIST contingency planning guide (SP 800-34 Rev. 1)](https://csrc.nist.gov/pubs/sp/800/34/r1/final)
- Local manual pages: `man tar`, `man gzip`, `man bzip2`, `man xz`, `man zip`, `man unzip`, `man rsync`, `man crontab`, `man ssh`, `man sha256sum`.

---

**End of Module 17 | Level 3: Storage and Filesystem Administration**

Training note: examples are designed for a disposable GNU/Linux lab. Adapt paths, permissions, consistency mechanisms, retention and recovery procedures to the actual environment. Commands and external links have not been live-tested as part of preparing this guide.
