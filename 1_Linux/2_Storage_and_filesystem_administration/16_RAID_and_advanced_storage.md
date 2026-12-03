# Module 16: RAID and Advanced Storage

> **Level 3 — Storage and Filesystem Administration**  
> Linux System Administration | Theory, practical labs and presentation guide

![Linux](https://img.shields.io/badge/Platform-Linux-blue) ![Level](https://img.shields.io/badge/Level-Intermediate-orange) ![Storage](https://img.shields.io/badge/Topic-Advanced%20Storage-green)

## Table of contents

1. [Learning objectives](#1-learning-objectives)
2. [Hardware vs software RAID](#2-hardware-vs-software-raid)
3. [RAID levels](#3-raid-levels)
4. [Software RAID using mdadm](#4-software-raid-using-mdadm)
5. [RAID monitoring](#5-raid-monitoring)
6. [Disk failure recovery](#6-disk-failure-recovery)
7. [iSCSI fundamentals](#7-iscsi-fundamentals)
8. [Storage encryption using LUKS](#8-storage-encryption-using-luks)
9. [Integrated practical lab](#9-integrated-practical-lab)
10. [Troubleshooting](#10-troubleshooting)
11. [Command cheat sheet](#11-command-cheat-sheet)
12. [Interview questions](#12-interview-questions)
13. [Presentation roadmap](#13-presentation-roadmap)
14. [References](#14-references)

## 1. Learning objectives

By the end of this module, learners should be able to:

- Explain striping, mirroring, parity and fault tolerance.
- Select a RAID level based on capacity, workload and availability requirements.
- Create, inspect and monitor Linux software RAID arrays.
- Simulate a disk failure and rebuild a redundant array.
- Explain iSCSI initiators, targets, LUNs and network security.
- Create and unlock LUKS-encrypted block devices.
- Distinguish redundancy, encryption and independent backups.

**Prerequisites:** Module 14 (disk management), Module 15 (LVM), basic Linux shell skills and familiarity with filesystems and mounting.

> [!CAUTION]
> Commands that create arrays, format devices, initialize encryption or remove storage metadata can destroy existing data. Use only a disposable virtual machine with verified blank virtual disks. Never substitute production devices into these examples. Maintain independent backups and verify device identity before every storage-changing operation.

## 2. Hardware vs software RAID

RAID (Redundant Array of Independent Disks) combines multiple storage devices into a logical storage unit. Depending on the RAID level, it can improve performance, availability or both. RAID 0 provides no redundancy.

### Core terminology

| Term | Meaning |
|---|---|
| Striping | Distributes data across multiple disks |
| Mirroring | Maintains duplicate copies of data |
| Parity | Redundant information used to reconstruct missing data |
| Chunk size | Amount of contiguous data assigned to one member before moving to another in a striped layout |
| Degraded array | Array operating with fewer healthy members than intended |
| Hot spare | Available device that can replace a failed member automatically |
| Rebuild | Reconstruction of data onto a replacement member |

### Architecture comparison

```mermaid
flowchart TD
    A[Application and filesystem] --> B[Hardware RAID]
    A --> C[Software RAID]
    B --> D[Dedicated RAID controller]
    C --> E[Linux MD driver]
    D --> F[Physical disks]
    E --> G[Physical disks]
```

| Feature | Hardware RAID | Software RAID |
|---|---|---|
| RAID processing | Dedicated controller | Host operating system |
| Linux management | Vendor-specific utilities | mdadm and kernel interfaces |
| Cost | Additional controller cost | Usually no dedicated controller |
| Portability | May depend on compatible controller | Generally portable between compatible Linux systems |
| Cache | May offer protected write-back cache | Uses host resources and storage stack |
| Visibility | Physical disks may be hidden from OS | Member devices usually visible |

Hardware RAID is useful where controller management and protected caching are required. Linux software RAID is useful where flexibility, transparency and standard Linux tools are priorities. Actual performance depends on the workload, hardware and configuration.

**RAID is not a backup.** Accidental deletion, ransomware, filesystem corruption and site-wide disasters can affect all array members.

## 3. RAID levels

Assume N equal-sized disks, each with usable capacity S. Actual usable space is slightly lower because of metadata and filesystem overhead. Mixed-size arrays are generally constrained by the smallest member.

| Level | Technique | Minimum disks | Approximate capacity | Failure tolerance |
|---|---|---:|---|---|
| RAID 0 | Striping | 2 | N × S | None |
| RAID 1 | Mirroring | 2 | S | N − 1 for a full N-way mirror |
| RAID 5 | Distributed single parity | 3 | (N − 1) × S | Any one disk |
| RAID 6 | Distributed dual parity | 4 | (N − 2) × S | Any two disks |
| RAID 10 | Striped mirrors | 4 conventional | N × S / 2 | Depends on failed members; at least one |

Linux MD also supports certain RAID 10 layouts with fewer than four devices; the table describes conventional two-copy striped mirrors.

### RAID 0 — Striping

```text
Disk 1    Disk 2
 A1        A2
 A3        A4
 A5        A6
```

All members contribute capacity and parallel I/O. Losing any member generally makes the array unusable. Suitable only for replaceable data or temporary workloads with independent copies.

### RAID 1 — Mirroring

```text
Disk 1    Disk 2
 A1        A1
 A2        A2
 A3        A3
```

Both members store the same data. Reads may be distributed; writes must reach the required copies. A two-disk mirror survives one member failure. Common for operating system volumes and small servers.

### RAID 5 — Single parity

```text
Disk 1    Disk 2    Disk 3
 A1        A2        P(A)
 B1        P(B)      B2
 P(C)      C1        C2
```

Parity rotates across members. A missing data block can be reconstructed from the remaining data and parity. Small writes may incur parity-update overhead. During degraded operation, a second disk failure exceeds redundancy.

### RAID 6 — Dual parity

```text
Disk 1    Disk 2    Disk 3    Disk 4
 A1        A2        P(A)      Q(A)
 B1        P(B)      Q(B)      B2
 P(C)      Q(C)      C1        C2
```

Two independent parity calculations permit recovery from any two member failures. Useful for capacity-oriented arrays where additional fault tolerance is important. Dual parity introduces extra write and rebuild overhead.

### RAID 10 — Striped mirrors

```text
             RAID 0 stripe
             /           \
       RAID 1 pair    RAID 1 pair
       Disk 1 Disk 2  Disk 3 Disk 4
         A1     A1      A2     A2
         A3     A3      A4     A4
```

RAID 10 combines mirroring with striping. It is often suitable for random-write-intensive workloads. Two failures may be tolerated if they occur in different mirror pairs, but losing both copies of a pair causes failure.

### Capacity example: four 2 TB disks

| RAID level | Nominal usable capacity |
|---|---:|
| RAID 0 | 8 TB |
| RAID 1 (four-way mirror) | 2 TB |
| RAID 5 | 6 TB |
| RAID 6 | 4 TB |
| RAID 10 (two copies) | 4 TB |

### Choosing a level

- Temporary scratch data: RAID 0, only when loss is acceptable.
- Small redundant system volume: RAID 1.
- Capacity-oriented storage: evaluate RAID 5 or RAID 6 against rebuild risk and workload.
- Write-intensive databases: evaluate RAID 10 and benchmark actual performance.

## 4. Software RAID using mdadm

Linux MD (multiple devices) provides kernel-level software RAID. `mdadm` is its userspace administration utility.

### Installation

```bash
# Debian / Ubuntu
sudo apt install mdadm

# Fedora / RHEL-family
sudo dnf install mdadm
```

### Discover devices before changing anything

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL,SERIAL
sudo blkid
cat /proc/mdstat
sudo mdadm --examine /dev/vdb /dev/vdc
```

The following lab assumes two blank virtual disks `/dev/vdb` and `/dev/vdc`, and an unused array name `/dev/md0`. Device names are examples, not universal identifiers. A third blank disk `/dev/vdd` is reserved for recovery practice.

### Create a RAID 1 array

```bash
# DESTRUCTIVE: verified blank lab devices only
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/vdb /dev/vdc
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

Wait for initial synchronization to complete before failure testing.

### Create a filesystem and mount

```bash
# DESTRUCTIVE: newly created lab array only
sudo mkfs.ext4 -L raid_lab /dev/md0
sudo mkdir -p /mnt/raidlab
sudo mount /dev/md0 /mnt/raidlab
findmnt /mnt/raidlab
df -hT /mnt/raidlab
```

```mermaid
flowchart BT
    A[Disk vdb] --> C[Linux MD RAID 1]
    B[Disk vdc] --> C
    C --> D[/dev/md0]
    D --> E[EXT4 filesystem]
    E --> F[Mount point: /mnt/raidlab]
```

### Other RAID creation patterns

The following are alternatives, not commands to run sequentially. Each requires a separate set of blank lab disks and an unused array name.

```bash
# RAID 0: two disks
sudo mdadm --create /dev/md0 --level=0 --raid-devices=2 /dev/vdb /dev/vdc
# RAID 5: three disks
sudo mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/vdb /dev/vdc /dev/vdd
# RAID 6: four disks
sudo mdadm --create /dev/md0 --level=6 --raid-devices=4 /dev/vdb /dev/vdc /dev/vdd /dev/vde
# RAID 10: four disks, two near copies
sudo mdadm --create /dev/md0 --level=10 --layout=n2 --raid-devices=4 /dev/vdb /dev/vdc /dev/vdd /dev/vde
```

### Persistent configuration

```bash
sudo mdadm --detail --scan
sudo blkid /dev/md0
```

Review the generated ARRAY entry and merge it into `/etc/mdadm/mdadm.conf` (Debian/Ubuntu) or `/etc/mdadm.conf` (common RHEL-family location). Avoid duplicate entries. Update initramfs where required by the distribution, especially for boot-critical arrays (`update-initramfs -u` or `dracut -f`, respectively).

Use the **filesystem UUID**, not the MD array UUID, in `/etc/fstab`:

```fstab
UUID=<filesystem-uuid> /mnt/raidlab ext4 defaults,nofail 0 2
```

Replace the placeholder with the actual UUID. `nofail` is appropriate for an optional lab data volume; critical application storage requires explicit dependency handling.

```bash
sudo findmnt --verify
sudo mount -a
```

## 5. RAID monitoring

```bash
cat /proc/mdstat
sudo mdadm --detail /dev/md0
sudo mdadm --examine /dev/vdb
watch -n 2 cat /proc/mdstat
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo journalctl -k -b
```

### Reading array status

```text
# Illustrative healthy two-member mirror
md0 : active raid1 vdc[1] vdb[0]
      ... blocks super 1.2 [2/2] [UU]

# Illustrative degraded mirror
md0 : active raid1 vdc[1]
      ... blocks super 1.2 [2/1] [_U]
```

| Indicator | Interpretation |
|---|---|
| [UU] | Both expected members operational |
| [_U] or [U_] | One member missing or failed |
| recovery | Rebuilding a member |
| resync | Synchronizing redundant data |
| reshape | Changing array geometry |

### Operational monitoring

Configure the distribution's mdadm monitoring service and a working alert destination. Inspect available services with `systemctl list-unit-files | grep -E 'mdmonitor|mdadm'`. Verify delivery of alerts rather than assuming mail is configured.

Monitor physical disk health separately with SMART tools where supported:

```bash
sudo smartctl -a /dev/vdb
```

Virtual disks and some controllers do not expose SMART information. Use hypervisor or controller monitoring in those environments.

Schedule consistency checks according to workload and distribution guidance. A check can identify mismatches but does not replace backups or filesystem integrity checks.

## 6. Disk failure recovery

A redundant array can continue serving data while degraded, but its remaining fault tolerance is reduced. Recovery time depends on disk size, workload and hardware health.

```mermaid
flowchart TD
    A[Failure alert] --> B[Inspect array and device identity]
    B --> C[Confirm backups and remaining redundancy]
    C --> D[Remove confirmed failed member]
    D --> E[Add verified replacement]
    E --> F[Monitor rebuild]
    F --> G[Verify healthy array and application data]
```

### Simulate failure in the RAID 1 lab

Only proceed after the mirror is healthy and synchronized. Do not simulate failure on production storage.

```bash
printf 'RAID recovery test\n' | sudo tee /mnt/raidlab/test.txt
sha256sum /mnt/raidlab/test.txt
sudo mdadm --manage /dev/md0 --fail /dev/vdb
sudo mdadm --detail /dev/md0
cat /mnt/raidlab/test.txt
sudo mdadm --manage /dev/md0 --remove /dev/vdb
```

### Add a replacement disk

Verify `/dev/vdd` is blank, not mounted and at least as large as the required member size.

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,SERIAL
sudo mdadm --manage /dev/md0 --add /dev/vdd
watch -n 2 cat /proc/mdstat
```

Exit `watch` with Ctrl+C after recovery completes. Verify:

```bash
sudo mdadm --detail /dev/md0
sha256sum /mnt/raidlab/test.txt
```

Expected result: two active members, no failed members, healthy status and unchanged test-file checksum.

> [!IMPORTANT]
> Never recreate an existing array with `--create` as a routine recovery method. If multiple disks fail or metadata is inconsistent, stop unnecessary writes, preserve the devices and obtain qualified recovery assistance. Do not blindly use `--force`.

## 7. iSCSI fundamentals

Internet Small Computer Systems Interface (iSCSI) transports SCSI commands over TCP/IP. It presents remote storage as a local-looking block device, unlike NFS or SMB, which expose files over a network.

| Component | Purpose |
|---|---|
| Initiator | Client that connects to storage |
| Target | Server that exports storage |
| LUN | Logical unit exposed by a target |
| IQN | iSCSI Qualified Name identifying an initiator or target |
| Portal | Target IP address and TCP port, usually 3260 |
| CHAP | Authentication mechanism; not traffic encryption |
| Multipath | Multiple paths to the same storage for resilience when correctly configured |

```mermaid
flowchart LR
    A[Client filesystem] --> B[iSCSI initiator]
    B <-->|TCP/IP port 3260| C[iSCSI target]
    C --> D[LUN / backing storage]
```

### Initiator demonstration

Use an instructor-provisioned target on an isolated lab network, with a dedicated empty LUN and authorized initiator ACL. The example IP is a documentation placeholder; replace it with the actual lab portal.

```bash
# Debian / Ubuntu
sudo apt install open-iscsi
# Fedora / RHEL-family alternative
sudo dnf install iscsi-initiator-utils
```

```bash
sudo iscsiadm -m discovery -t sendtargets -p 192.0.2.10:3260
sudo iscsiadm -m node
# Replace IQN with the actual discovered target
sudo iscsiadm -m node -T iqn.2026-01.example:lab -p 192.0.2.10:3260 --login
sudo iscsiadm -m session
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
ls -l /dev/disk/by-path/
```

Configure CHAP credentials using the approved target configuration before login when authentication is required. Do not store credentials in shared notes or shell history. Target provisioning is implementation-specific (for example, Linux LIO/targetcli or a storage appliance).

Before formatting any remote LUN, confirm ownership and that no other host uses it. Ordinary EXT4 and XFS filesystems must not be mounted read-write simultaneously by independent hosts on the same LUN. Shared access requires a suitable cluster filesystem and coordination.

For persistent sessions, configure node startup and the distribution's iSCSI services. Network-backed filesystem entries normally need `_netdev` and correct boot dependencies. Unmount filesystems and deactivate any dependent LVM or encryption mappings before logging out:

```bash
sudo iscsiadm -m node -T iqn.2026-01.example:lab -p 192.0.2.10:3260 --logout
```

**Security:** use isolated storage networks, target ACLs, authentication, firewall restrictions and protected transport where required. CHAP alone does not encrypt data in transit.

## 8. Storage encryption using LUKS

Linux Unified Key Setup (LUKS) is a standard format for encrypted block devices. `cryptsetup` manages LUKS containers and the Linux dm-crypt layer performs encryption. LUKS2 is the modern format used in this guide.

```mermaid
flowchart BT
    A[Physical disks or RAID] --> B[LUKS encrypted container]
    B --> C[dm-crypt unlocked mapping]
    C --> D[Filesystem or LVM]
    D --> E[Application data]
```

Encryption protects data at rest when the container is locked. It does not protect data from an attacker with sufficient access to an already unlocked system. Standard LUKS encryption does not by itself provide comprehensive authenticated data integrity.

### Installation

```bash
# Debian / Ubuntu
sudo apt install cryptsetup
# Fedora / RHEL-family alternative
sudo dnf install cryptsetup
```

### Create an encrypted volume

Use a separate verified blank virtual disk `/dev/vde`. Do not use the existing RAID members or a disk containing a filesystem you need.

```bash
lsblk -f
# DESTRUCTIVE: blank lab disk only
sudo cryptsetup luksFormat --type luks2 /dev/vde
sudo cryptsetup open /dev/vde secure_lab
sudo cryptsetup status secure_lab
# DESTRUCTIVE: new unlocked mapping only
sudo mkfs.ext4 /dev/mapper/secure_lab
sudo mkdir -p /mnt/securelab
sudo mount /dev/mapper/secure_lab /mnt/securelab
findmnt /mnt/securelab
```

Choose a strong unique passphrase and enter it interactively. Never include a real passphrase in a command, README or presentation.

### Inspect and lock

```bash
sudo cryptsetup luksDump /dev/vde
sudo cryptsetup luksUUID /dev/vde
sudo umount /mnt/securelab
sudo cryptsetup close secure_lab
```

To access the data again:

```bash
sudo cryptsetup open /dev/vde secure_lab
sudo mount /dev/mapper/secure_lab /mnt/securelab
```

### Key management and header backups

```bash
sudo cryptsetup luksAddKey /dev/vde
sudo cryptsetup luksHeaderBackup /dev/vde --header-backup-file /root/secure_lab.header
```

Store the header backup securely outside the encrypted device, with restricted access and an independent recovery plan. Old header backups may retain old keyslot information. Header backups do not contain the full data and cannot replace a data backup. Verify a new key works before removing an old key; losing all valid credentials can make data unrecoverable.

### Persistent encrypted storage

Example `/etc/crypttab` entry (replace placeholder with the LUKS UUID):

```text
secure_lab UUID=<luks-uuid> none luks
```

Example `/etc/fstab` entry (use the inner filesystem UUID from `blkid /dev/mapper/secure_lab`):

```fstab
UUID=<inner-filesystem-uuid> /mnt/securelab ext4 defaults 0 2
```

The two UUIDs identify different layers. This configuration may prompt for a passphrase during boot. Validate distribution-specific boot integration before rebooting; root-volume encryption requires additional initramfs and bootloader planning.

## 9. Integrated practical lab

**Goal:** demonstrate redundant storage, recovery and encryption in a controlled environment.

**Environment:** disposable Linux VM, four blank virtual disks (three for RAID and replacement, one for encryption), and an optional instructor-managed iSCSI target. Use VM snapshots for lab reset, not as a substitute for independent backups.

| Stage | Task | Evidence of success |
|---|---|---|
| 1 | Inventory disks and install tools | Device identities and sizes recorded |
| 2 | Create RAID 1 and EXT4 | Healthy mirror and mounted filesystem |
| 3 | Write test data and record checksum | Baseline checksum saved |
| 4 | Simulate one member failure | Degraded array remains readable |
| 5 | Add replacement and rebuild | Healthy array and matching checksum |
| 6 | Create separate LUKS volume | Encrypted container and mounted mapping |
| 7 | Lock and unlock LUKS | Data accessible after correct unlock |
| 8 | Discover optional iSCSI target | Authorized session and identified LUN |

### Lab cleanup

Unmount the lab filesystems, close the encrypted mapping and stop the lab array only after verifying no process or dependent device uses them. Remove any lab-specific persistent configuration entries you added before stopping storage.

```bash
sudo umount /mnt/securelab
sudo cryptsetup close secure_lab
sudo umount /mnt/raidlab
sudo mdadm --stop /dev/md0
```

Stopping an array does not erase its metadata. Prefer reverting or deleting the disposable VM rather than wiping disks manually. If an iSCSI session was established, release its dependent storage before logout.

### Production architecture discussion

```mermaid
flowchart BT
    A[Physical disks] --> B[Redundant RAID]
    B --> C[LUKS encryption]
    C --> D[LVM physical volume]
    D --> E[Volume group]
    E --> F[Logical volumes]
    F --> G[Filesystems]
    G --> H[Applications]
    H -. independent backup .-> I[Separate backup destination]
```

This is one possible layering strategy, not a universal requirement. Encrypting above RAID allows the RAID layer to rebuild ciphertext without unlocking the filesystem. LVM above encryption permits several logical volumes inside one encrypted container. Design choices depend on recovery requirements, key management and performance.

## 10. Troubleshooting

| Symptom | Possible cause | First diagnostic action |
|---|---|---|
| Array degraded | Failed or disconnected member | `cat /proc/mdstat`; `mdadm --detail` |
| Array absent after reboot | Assembly or configuration issue | Inspect MD metadata and boot logs |
| Rebuild slow | Heavy I/O or disk errors | Inspect recovery progress and kernel logs |
| Mount fails | Wrong device, filesystem or UUID | `lsblk -f`; `blkid`; `findmnt --verify` |
| iSCSI discovery fails | Routing, firewall or target service | Check portal connectivity and target status |
| iSCSI login rejected | ACL or CHAP mismatch | Verify IQN and authentication configuration |
| LUKS unlock fails | Incorrect credentials or damaged header | Verify device identity and authorized recovery key |
| LUKS close reports busy | Mounted filesystem or dependent mapping | `lsblk`; `findmnt`; inspect open files |

**Troubleshooting principle:** identify the failing layer before attempting repair. RAID reconstruction, filesystem repair and encryption recovery are different operations. Preserve data and metadata before invasive changes.

## 11. Command cheat sheet

| Command | Purpose |
|---|---|
| `lsblk -f` | Inspect devices and filesystem identifiers |
| `cat /proc/mdstat` | View MD array health and rebuild progress |
| `mdadm --detail /dev/md0` | Inspect active array |
| `mdadm --examine /dev/vdb` | Inspect member metadata |
| `mdadm --detail --scan` | Generate array configuration information |
| `mdadm --manage ... --fail ...` | Mark a member faulty (lab or approved recovery only) |
| `mdadm --manage ... --remove ...` | Remove an eligible member |
| `mdadm --manage ... --add ...` | Add a replacement or spare |
| `iscsiadm -m node` | List discovered/configured targets |
| `iscsiadm -m session` | Inspect active sessions |
| `cryptsetup luksDump DEVICE` | Inspect LUKS metadata |
| `cryptsetup open DEVICE NAME` | Unlock encrypted storage |
| `cryptsetup status NAME` | Inspect active mapping |
| `cryptsetup close NAME` | Close an unused mapping |
| `journalctl -k -b` | Inspect current boot kernel logs |

## 12. Interview questions

**1. Is RAID a backup?** No. RAID can protect availability against certain disk failures, but independent backups protect against a broader range of data-loss events.

**2. What is the difference between RAID 0 and RAID 1?** RAID 0 stripes data for capacity and parallelism without redundancy. RAID 1 mirrors data for redundancy.

**3. How many disks can RAID 5 and RAID 6 lose?** RAID 5 tolerates one member failure; RAID 6 tolerates any two.

**4. Can RAID 10 survive two failures?** Sometimes. With conventional two-disk mirror pairs, both failures must not eliminate the same pair.

**5. What is parity?** Redundant information calculated from data blocks that permits reconstruction of missing blocks within the RAID level's tolerance.

**6. What is a degraded array?** An array with fewer operational members than its intended configuration.

**7. How do you monitor Linux RAID?** Use `/proc/mdstat`, `mdadm --detail`, monitoring alerts, kernel logs and physical disk health tools.

**8. What is the difference between a hot spare and a backup?** A hot spare is available for rebuilding an array; a backup is a separate recoverable copy of data.

**9. What is iSCSI?** A protocol transporting SCSI commands over TCP/IP to expose remote block storage.

**10. Does CHAP encrypt iSCSI traffic?** No. It authenticates peers; transport confidentiality requires additional protection.

**11. What is the difference between LUKS and dm-crypt?** LUKS defines the encrypted container and key management format; dm-crypt implements block encryption in the kernel.

**12. Can encryption replace RAID or backups?** No. Encryption provides confidentiality, RAID provides selected availability benefits, and backups provide recovery copies.

**Knowledge check:** calculate RAID 6 capacity for six 4 TB disks (16 TB nominal); explain why RAID 10 failure tolerance depends on placement; identify the two different UUIDs in persistent LUKS configuration.

## 13. Presentation roadmap

Suggested duration: 60 minutes, including demonstrations. Allow additional time for array synchronization and rebuild; use a small prepared lab array for live presentation.

| Slide | Topic | Time |
|---|---|---:|
| 1 | Objectives and storage risks | 3 min |
| 2 | Hardware vs software RAID | 4 min |
| 3 | Striping, mirroring and parity | 4 min |
| 4 | RAID 0 and RAID 1 | 4 min |
| 5 | RAID 5, 6 and 10 | 6 min |
| 6 | Capacity and workload comparison | 4 min |
| 7 | mdadm creation demonstration | 6 min |
| 8 | Monitoring and degraded status | 4 min |
| 9 | Failure and recovery demonstration | 6 min |
| 10 | iSCSI architecture and security | 5 min |
| 11 | LUKS architecture and demonstration | 7 min |
| 12 | Integrated architecture and recap | 4 min |
| 13 | Knowledge check and discussion | 3 min |

**Closing takeaway:** RAID, iSCSI, LVM, filesystems and LUKS solve different storage problems. A reliable design combines appropriate redundancy, secure access, monitoring and tested independent backups.

## 14. References

- [Linux kernel MD administration documentation](https://docs.kernel.org/admin-guide/md.html)
- [mdadm manual](https://man7.org/linux/man-pages/man8/mdadm.8.html)
- [Open-iSCSI project](https://github.com/open-iscsi/open-iscsi)
- [Cryptsetup project](https://gitlab.com/cryptsetup/cryptsetup)
- Local manuals: `man mdadm`, `man iscsiadm`, `man cryptsetup`, `man crypttab`, `man fstab`.

---

**Module 16 complete — RAID and Advanced Storage**

*Examples target general Linux systems using MD RAID, open-iscsi and LUKS2. Package names, service names and boot integration may vary. Commands are instructional examples and have not been executed in a live lab. Reference links are provided for further reading and were not live-verified.*
