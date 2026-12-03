# Level 3 — Storage and Filesystem Administration

# Module 14: Disk Management

![Level](https://img.shields.io/badge/Level-3-blue) ![Platform](https://img.shields.io/badge/Platform-Linux-green) ![Topic](https://img.shields.io/badge/Topic-Storage-informational)

> A practical study and presentation guide to Linux storage devices, partitioning, filesystems, persistent mounts, capacity management and recovery.

## Table of contents

1. [Learning objectives](#learning-objectives)
2. [Storage fundamentals](#1-storage-fundamentals)
3. [Block devices](#2-block-devices)
4. [MBR and GPT](#3-mbr-and-gpt)
5. [Device discovery](#4-device-discovery)
6. [Partition management](#5-partition-management)
7. [Creating filesystems](#6-creating-filesystems)
8. [EXT4, XFS and Btrfs](#7-ext4-xfs-and-btrfs)
9. [Mounting and unmounting](#8-mounting-and-unmounting)
10. [Persistent mounts](#9-persistent-mounts)
11. [Swap management](#10-swap-management)
12. [Disk usage and quotas](#11-disk-usage-and-quotas)
13. [Filesystem repair](#12-filesystem-repair)
14. [Practical lab](#practical-lab)
15. [Troubleshooting](#troubleshooting)
16. [Command cheat sheet](#command-cheat-sheet)
17. [Interview questions](#interview-questions)
18. [Presentation roadmap](#presentation-roadmap)
19. [References](#references)

## Learning objectives

By the end of this module, learners should be able to identify storage hardware, interpret block device topology, select partition schemes and filesystems, provision storage, configure persistent mounts and swap, diagnose capacity problems, and plan safe filesystem recovery.

**Prerequisites:** Linux shell navigation, permissions, sudo, text editing and basic virtual machine administration.

> [!CAUTION]
> Partitioning, formatting and repair can permanently destroy data. Use a disposable VM with a snapshot and a dedicated empty virtual disk. `/dev/sdb` is an illustrative device, not a guaranteed safe target. Verify the device, its contents and mount status before any write. Never experiment on a production or boot disk. Backups must be independently verified.

## 1. Storage fundamentals

Storage retains data across reboots. Linux exposes most local storage through block devices.

| Technology | How it works | Strengths | Typical use |
|---|---|---|---|
| HDD | Rotating magnetic platters | Low cost per GB, high capacity | Archives, bulk storage |
| SATA SSD | Flash memory accessed through SATA | Low latency, no moving parts | General-purpose systems |
| NVMe SSD | Usually flash accessed through NVMe over PCIe | High parallelism and throughput | Databases, demanding workloads |

NVMe is a storage protocol, not a type of flash or a physical form factor. M.2 drives may use SATA or NVMe. SATA III has a nominal 6 Gbit/s link rate; actual throughput is lower. NVMe performance depends on PCIe generation, lanes, controller and workload.

**Key metrics:** capacity, latency (time per request), IOPS (operations per second), throughput (bytes per second), endurance and reliability. Sequential workloads differ from random workloads. A fast device does not guarantee a fast application.

```mermaid
flowchart TD
    A[Application] --> B[Virtual filesystem layer]
    B --> C[EXT4 / XFS / Btrfs]
    C --> D[Partition or logical volume]
    D --> E[Linux block layer]
    E --> F[HDD / SATA SSD / NVMe SSD]
```

This is a simplified stack; filesystems can also use whole disks, RAID or multiple devices.

## 2. Block devices

A block device provides addressable blocks of storage. A partition is a defined region of a disk; a filesystem organizes files and metadata on storage; a mount point exposes a filesystem within the directory tree.

| Device example | Meaning |
|---|---|
| `/dev/sda` | SATA/SCSI-style disk (also used for many USB and virtual disks) |
| `/dev/sda1` | First partition on that disk |
| `/dev/nvme0n1` | NVMe namespace |
| `/dev/nvme0n1p1` | First partition of the namespace |
| `/dev/vda` | Virtio virtual disk |
| `/dev/loop0` | File-backed loop device |
| `/dev/mapper/...` | Device-mapper volume, such as LVM or encrypted storage |

Device names may change across boots. Prefer filesystem UUIDs for persistent mounts. A filesystem UUID identifies a filesystem; PARTUUID identifies a partition.

## 3. MBR and GPT

A partition table records partition boundaries and types. It is not itself a filesystem.

| Feature | MBR (DOS) | GPT |
|---|---|---|
| Typical capacity limit | About 2 TiB with 512-byte logical sectors | Much larger |
| Partition count | Four primary entries; extended/logical partitions possible | Commonly 128 entries by default |
| Metadata redundancy | No standard backup table | Primary and backup tables |
| Integrity checks | No table CRC | CRC checks for headers and entries |
| Typical boot environment | Legacy BIOS | Modern UEFI |

GPT is generally preferred for new systems. BIOS can also boot GPT with appropriate bootloader configuration; UEFI boot requirements depend on the platform and operating system.

## 4. Device discovery

Use read-only inspection before changing storage.

```bash
lsblk
lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINTS,MODEL
lsblk -f
sudo blkid
sudo fdisk -l
findmnt
```

`lsblk` shows topology; `blkid` probes filesystem and partition identifiers; `findmnt` shows mounted filesystems. Older util-linux versions may require `MOUNTPOINT` instead of `MOUNTPOINTS`.

Illustrative output:

```text
NAME   SIZE TYPE FSTYPE MOUNTPOINTS
vda     40G disk
├─vda1 512M part vfat   /boot/efi
└─vda2 39.5G part ext4 /
sdb      8G disk
```

Here `vda` is the system disk and `sdb` appears unused. Absence of a mount point alone does not prove that a disk is safe to overwrite: check signatures, RAID/LVM membership and swap too.

```bash
sudo wipefs --no-act /dev/sdb
swapon --show
```

## 5. Partition management

| Tool | Purpose |
|---|---|
| `fdisk` | Interactive MBR and GPT editing on modern util-linux |
| `gdisk` | GPT-focused interactive editor |
| `parted` | Interactive or scripted partition management, including large disks |

### Interactive fdisk

On the verified empty lab disk, run `sudo fdisk /dev/sdb`. Common menu commands: `p` print, `g` create GPT, `o` create MBR, `n` new partition, `d` delete, `t` change type, `w` write and exit, `q` quit without saving. For the lab choose `g`, then `n`, accept the default partition number and aligned start/end sectors, inspect with `p`, and write with `w` only after verification.

### GPT fdisk

`sudo gdisk /dev/sdb` opens a GPT editor. Use `p` to inspect, `n` to add, `v` to verify, `w` to save or `q` to quit. Use this as an alternative to fdisk, not as a second provisioning step.

### GNU Parted

```bash
sudo parted /dev/sdb print
# Alternative provisioning method: destroys existing partition layout
sudo parted /dev/sdb --script mklabel gpt
sudo parted /dev/sdb --script mkpart data ext4 1MiB 100%
sudo partprobe /dev/sdb
lsblk /dev/sdb
```

The `ext4` argument is a partition-type hint; it does not format the partition. A 1 MiB starting boundary is a common alignment choice. Unlike fdisk, parted generally applies changes immediately. If the kernel cannot reread a busy partition table, stop and resolve the device usage rather than forcing changes.

## 6. Creating filesystems

Formatting creates filesystem structures and can overwrite existing data. Choose exactly one of these alternatives on the empty lab partition:

```bash
sudo mkfs.ext4 -L LABDATA /dev/sdb1
# OR: sudo mkfs.xfs -L LABDATA /dev/sdb1
# OR: sudo mkfs.btrfs -L LABDATA /dev/sdb1
sudo blkid /dev/sdb1
```

Required utilities are commonly packaged as `e2fsprogs`, `xfsprogs` and `btrfs-progs`. Filesystem support and package installation vary by distribution. Labels are human-readable; UUIDs are normally better for unique identification.

## 7. EXT4, XFS and Btrfs

| Feature | EXT4 | XFS | Btrfs |
|---|---|---|---|
| Design | Journaling | Metadata journaling | Copy-on-write |
| Online growth | Yes | Yes | Yes |
| Shrinking | Offline | Not generally supported | Supported, subject to constraints |
| Native snapshots | No | No | Yes, via subvolumes |
| Transparent compression | No | No | Yes |
| Data checksums | No general file-data checksums | No general file-data checksums | Normally yes |
| Typical use | General Linux storage | Large filesystems, parallel I/O | Snapshots, compression, flexible storage |

Choose EXT4 for a straightforward general-purpose lab, XFS for workloads suited to its scalability, or Btrfs when integrated snapshots and checksumming are important. Benchmark real workloads rather than assuming one filesystem is always fastest. Snapshots are not independent backups. Journaling helps consistency after crashes but does not guarantee recovery of every recent write.

## 8. Mounting and unmounting

Linux exposes storage through a single directory hierarchy. Mounting a filesystem on a nonempty directory temporarily hides its existing contents.

```bash
sudo mkdir -p /mnt/labdata
sudo mount /dev/sdb1 /mnt/labdata
findmnt /mnt/labdata
df -hT /mnt/labdata
sudo umount /mnt/labdata
```

For a read-only mount use `mount -o ro` where appropriate. Note that some filesystems may replay journals even on a read-only mount; forensic recovery requires filesystem-specific procedures.

If unmounting reports that the target is busy, leave the directory and identify processes with `sudo fuser -vm /mnt/labdata` or `sudo lsof +f -- /mnt/labdata`. Stop relevant applications gracefully. Avoid forced or lazy unmounts as a routine fix.

## 9. Persistent mounts

`/etc/fstab` describes filesystems and swap areas to activate, commonly during boot.

```text
# source       target        type  options   dump pass
UUID=<actual-uuid> /mnt/labdata ext4 defaults 0 2
```

| Field | Meaning |
|---|---|
| Source | UUID, device path or other source |
| Target | Mount directory, or `none` for swap |
| Type | Filesystem type |
| Options | Comma-separated mount options |
| Dump | Legacy dump backup flag, commonly 0 |
| Pass | Boot-time fsck order: 0 disables, 1 root, 2 other eligible filesystems |

Common options: `defaults`, `ro`, `noexec`, `nosuid`, `nodev`, `nofail`. `nofail` can be appropriate for optional storage but may conceal missing critical mounts. `noexec` is not a complete security boundary. XFS and Btrfs commonly use pass 0 rather than traditional boot-time fsck.

Safe configuration workflow:

```bash
sudo blkid /dev/sdb1
sudo cp -a /etc/fstab /etc/fstab.module14.bak
sudoedit /etc/fstab
sudo findmnt --verify --verbose
# On systemd-based systems:
sudo systemctl daemon-reload
sudo mount /mnt/labdata
findmnt /mnt/labdata
```

Replace the placeholder with the real UUID, ensure the directory exists and unmount the lab filesystem before testing its fstab entry. `sudo mount -a` can test all eligible entries but affects more than the lab mount. Do not reboot until configuration errors are resolved.

## 10. Swap management

Swap provides backing storage for eligible memory pages. It is slower than RAM and does not replace sufficient physical memory. Linux supports swap partitions and swap files. Sizing depends on workload, RAM, hibernation and policy; there is no universal ratio.

```bash
free -h
swapon --show
sysctl vm.swappiness
```

Example: create a 512 MiB swap file on an EXT4 lab filesystem with adequate free space. Confirm `/swapfile-lab` does not already exist.

```bash
sudo install -m 600 /dev/null /swapfile-lab
sudo dd if=/dev/zero of=/swapfile-lab bs=1M count=512 status=progress
sudo mkswap /swapfile-lab
sudo swapon /swapfile-lab
swapon --show
```

Persistent entry: `/swapfile-lab none swap defaults 0 0`. Btrfs swap files have special no-copy-on-write and allocation requirements; use its dedicated documented workflow instead. Swappiness influences reclaim decisions; it is not a percentage of RAM usage.

To remove the lab swap, first confirm sufficient available memory, remove its persistent entry if added, run `sudo swapoff /swapfile-lab`, and delete the file only after swapoff succeeds.

## 11. Disk usage and quotas

```bash
df -hT                 # Filesystem capacity and type
df -i                  # Inode usage
sudo du -xhd1 /var     # Directory usage on one filesystem
sudo du -sh /var/log
sudo lsof +L1          # Open files with zero links
```

`df` measures filesystem allocation; `du` walks visible files. Deleted-but-open files, reserved blocks, metadata, snapshots and hidden mount contents can explain differences. Inode exhaustion may prevent new files even when space remains.

Quotas enforce per-user, group or project storage limits. A soft limit may be exceeded during a grace period; a hard limit cannot normally be exceeded by the subject. Quotas can cover blocks and inode counts.

For a classic EXT4 quota setup on a dedicated lab mount, install the `quota` utilities, configure `usrquota,grpquota` in its fstab options, mount with those options, and initialize quota accounting according to the distribution and filesystem feature configuration. Traditional external quota files may require an offline or otherwise quiescent `quotacheck`; modern internal quota features use different initialization. Verify accounting before enforcing limits.

```bash
sudo quotaon -p /mnt/labdata
sudo repquota /mnt/labdata
sudo edquota -u labuser  # Existing lab account; edit limits interactively
sudo quota -u labuser
```

XFS uses native quota accounting, enabled through mount options such as `uquota`; inspect with `sudo xfs_quota -x -c 'report -h' /mnt/labdata`. Btrfs supports qgroups for subvolume accounting. These approaches are not interchangeable.

## 12. Filesystem repair

> [!WARNING]
> Repair is not a substitute for backup. If hardware failure is suspected, minimize writes and arrange recovery or imaging first. Run offline checks only on unmounted filesystems. Root filesystem repair normally requires a rescue environment.

| Filesystem | Diagnostic command (unmounted lab device) | Repair approach |
|---|---|---|
| EXT4 | `sudo e2fsck -fn /dev/sdb1` | `e2fsck` with reviewed prompts |
| XFS | `sudo xfs_repair -n /dev/sdb1` | `xfs_repair` after backup and log assessment |
| Btrfs | `sudo btrfs check --readonly /dev/sdb1` | Expert-guided recovery; avoid routine `--repair` |

Run only the tool matching the actual filesystem. `fsck` is a dispatcher, not a universal repair algorithm. XFS may require normal log replay before repair; do not casually zero its log. Btrfs scrub checks data and metadata checksums on a mounted filesystem and can repair from valid redundant copies when available; it is not equivalent to structural repair.

```bash
sudo journalctl -k -b
sudo smartctl -a /dev/sdb   # If supported; smartmontools required
```

SMART health indicators are useful but cannot guarantee that a disk will not fail.

## Practical lab

**Scenario:** Provision an 8 GiB virtual disk for application data. Use a VM snapshot and an empty secondary disk. The example assumes EXT4 and `/dev/sdb`; substitute the verified device name.

| Stage | Task | Success criterion |
|---|---|---|
| 1 | Inspect devices and signatures (section 4) | Correct empty disk identified |
| 2 | Create GPT and one partition (section 5) | `lsblk` shows the new partition |
| 3 | Format EXT4 (section 6) | `blkid` shows EXT4 and UUID |
| 4 | Mount (section 8) | `findmnt` shows the correct source |
| 5 | Test write and read | Test file contains expected text |
| 6 | Configure fstab (section 9) | Verification and targeted mount succeed |
| 7 | Inspect capacity | `df -hT` and `df -i` show healthy usage |
| 8 | Unmount and check | Read-only EXT4 check completes |

```bash
printf 'Module 14 storage test\n' | sudo tee /mnt/labdata/test.txt
cat /mnt/labdata/test.txt
sync
sudo umount /mnt/labdata
sudo e2fsck -fn /dev/sdb1
```

Before writing, verify the intended filesystem is actually mounted. For cleanup, remove only the lab fstab entry, reload systemd if applicable, unmount the lab filesystem if mounted and detach the virtual disk using the hypervisor. Retain the snapshot or restore it as needed.

**Extension exercises:** Compare EXT4 and XFS on separate disposable disks; configure a quota for a test account; create and remove lab swap; explain a simulated `df` versus `du` discrepancy. Do not deliberately corrupt a filesystem containing useful data.

## Troubleshooting

| Symptom | Possible cause | First action |
|---|---|---|
| Disk missing | Device not attached or detected | `lsblk`, kernel logs |
| Wrong filesystem type | Incorrect type or damaged metadata | `blkid`, kernel logs |
| Target busy | Open files or working directory | `fuser -vm` |
| No space left | Blocks, inodes or quota exhausted | `df -h`, `df -i`, quota report |
| Boot mount failure | Wrong UUID, options or unavailable device | Rescue console, inspect fstab |
| Read-only filesystem | Mount option or filesystem error | `findmnt`, kernel logs; investigate before remounting |
| Slow storage | I/O contention or hardware issue | `iostat -xz 1` (sysstat package) |

## Command cheat sheet

| Command | Purpose |
|---|---|
| `lsblk -f` | Display filesystem topology |
| `blkid` | Read device identifiers |
| `fdisk -l` | List partition tables |
| `gdisk`, `parted` | Partition editors |
| `mkfs.ext4`, `mkfs.xfs`, `mkfs.btrfs` | Format storage (destructive) |
| `mount`, `umount` | Attach or detach filesystem |
| `findmnt --verify` | Validate fstab |
| `df -hT`, `df -i` | Capacity and inode usage |
| `du -sh` | Directory usage |
| `free -h`, `swapon --show` | Memory and swap status |
| `mkswap`, `swapon`, `swapoff` | Configure swap |
| `quota`, `repquota` | Inspect quotas |
| `e2fsck`, `xfs_repair`, `btrfs check` | Filesystem-specific checks and repair |

## Interview questions

1. **What distinguishes a partition from a filesystem?** A partition defines a storage region; a filesystem organizes data within storage.
2. **Why prefer GPT?** Larger address space, more partition entries, redundant metadata and integrity checks.
3. **How do lsblk and blkid differ?** Topology versus identifiers and signatures.
4. **Why use UUIDs in fstab?** Device enumeration can change; UUIDs normally remain stable until reformatted or explicitly changed.
5. **Can XFS shrink?** General-purpose XFS shrinking is not supported; plan capacity accordingly.
6. **Why can df and du disagree?** They measure different things, including allocated blocks versus visible directory contents.
7. **What is an inode?** A filesystem object holding file metadata and references to data, depending on filesystem design.
8. **What is swap?** Backing storage for eligible memory pages, not a replacement for RAM.
9. **What distinguishes soft and hard quotas?** Soft limits permit temporary excess during a grace period; hard limits enforce a ceiling.
10. **Why avoid repairing a mounted filesystem?** Concurrent writes can invalidate repair assumptions and damage consistency.
11. **Are snapshots backups?** Not by themselves; shared storage failure can affect both original and snapshot.
12. **How do you safely provision a disk?** Identify, verify, partition, format, mount, configure persistence, validate and document.

## Presentation roadmap

| Slide | Subject | Demonstration or takeaway |
|---|---|---|
| 1 | Objectives and safety | Identify the disposable lab disk |
| 2 | Storage hardware | HDD versus SATA SSD versus NVMe |
| 3 | Linux storage stack | Explain the architecture diagram |
| 4 | Partition schemes | Compare MBR and GPT |
| 5 | Device discovery | Live `lsblk -f` and `blkid` |
| 6 | Partitioning and formatting | Provision one lab partition |
| 7 | Filesystem selection | EXT4, XFS, Btrfs trade-offs |
| 8 | Mounting and fstab | Test persistent mount |
| 9 | Swap | Inspect `free -h` and `swapon --show` |
| 10 | Capacity and quotas | Compare `df` and `du` |
| 11 | Recovery | Explain safe diagnostic workflow |
| 12 | Recap and Q&A | Use the interview questions |

## References

- [Linux kernel documentation](https://docs.kernel.org/)
- [GNU Parted manual](https://www.gnu.org/software/parted/manual/parted.html)
- [Linux manual pages](https://man7.org/linux/man-pages/)
- [EXT4 documentation](https://docs.kernel.org/filesystems/ext4/)
- [Btrfs documentation](https://btrfs.readthedocs.io/)
- Local manuals: `man lsblk`, `man blkid`, `man fdisk`, `man fstab`, `man mount`, `man swapon`, `man quota`, `man e2fsck`, `man xfs_repair`.

---

**Module summary:** Reliable disk administration begins with identification and verification, continues through deliberate provisioning and persistent configuration, and depends on monitoring, backups and filesystem-specific recovery procedures.
