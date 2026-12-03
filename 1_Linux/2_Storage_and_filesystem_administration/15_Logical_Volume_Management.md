# Module 15: Logical Volume Management (LVM)

**Level 3 — Storage and Filesystem Administration**

![Linux](https://img.shields.io/badge/Platform-Linux-blue) ![LVM](https://img.shields.io/badge/Technology-LVM2-green) ![Level](https://img.shields.io/badge/Level-Intermediate-orange)

> A study guide and presentation reference for flexible storage management using Linux LVM2.

## Table of contents

1. [Introduction](#1-introduction)
2. [Physical volumes](#2-physical-volumes-pv)
3. [Volume groups](#3-volume-groups-vg)
4. [Logical volumes](#4-logical-volumes-lv)
5. [Creating and extending LVM](#5-creating-and-extending-lvm)
6. [Resizing logical volumes](#6-resizing-logical-volumes)
7. [LVM snapshots](#7-lvm-snapshots)
8. [Storage migration](#8-storage-migration)
9. [Thin provisioning](#9-thin-provisioning)
10. [Integrated practical lab](#10-integrated-practical-lab)
11. [Troubleshooting](#11-troubleshooting)
12. [Command cheat sheet](#12-command-cheat-sheet)
13. [Interview questions](#13-interview-questions)
14. [Presentation roadmap](#14-presentation-roadmap)
15. [References](#15-references)

## Learning objectives

- Explain the relationship between PVs, VGs, LVs and filesystems.
- Provision and expand flexible storage without unnecessarily repartitioning disks.
- Distinguish filesystem resizing from logical volume resizing.
- Understand snapshot consistency, migration and thin-pool capacity management.
- Diagnose common LVM problems using reporting commands.

**Prerequisites:** Linux shell, block devices, partition tables, filesystems, mounting and `/etc/fstab` (Module 14).

> [!WARNING]
> Commands that initialize devices, format filesystems, shrink volumes or remove storage can destroy data. All modifying examples below assume a disposable virtual machine with two dedicated blank virtual disks, `/dev/vdb` and `/dev/vdc`, each at least 10 GiB. These names are illustrative, not universal. Verify device identity and backups before proceeding. Never run these examples on a production or system disk. Commands assume administrative privileges through `sudo` and a conventional LVM2 installation.

## 1. Introduction

Logical Volume Management introduces an abstraction between physical block storage and the filesystems or applications consuming it. Instead of tying a filesystem directly to a fixed partition, LVM allocates logical block devices from a shared storage pool.

```mermaid
flowchart BT
    D1[Disk A] --> P1[Physical volume A]
    D2[Disk B] --> P2[Physical volume B]
    P1 --> V[Volume group: vg_lab]
    P2 --> V
    V --> L1[Logical volume: lv_data]
    V --> L2[Logical volume: lv_backup]
    L1 --> F1[EXT4 filesystem]
    L2 --> F2[XFS filesystem]
    F1 --> M1[/srv/lvm-data/]
    F2 --> M2[/srv/lvm-backup/]
```

| Feature | Traditional partition | LVM |
|---|---|---|
| Allocation | Fixed disk region | Extents from a storage pool |
| Expansion | Often requires adjacent space | Uses free VG extents |
| Multiple disks | Normally separate partitions | Can combine multiple PVs |
| Snapshots | Not provided by partitioning | Supported by LVM |
| Migration | Often manual copying | Extent relocation with `pvmove` |

LVM is not inherently RAID, encryption or backup. A linear LV spanning disks can lose data if any required disk fails. Redundancy requires a separately designed RAID or equivalent storage layer.

### Core terminology

| Term | Meaning |
|---|---|
| PV | Physical volume: an LVM-initialized block device |
| VG | Volume group: pool of physical extents |
| LV | Logical volume: virtual block device allocated from a VG |
| PE | Physical extent: allocation unit on a PV |
| LE | Logical extent: allocation unit in an LV |
| Device mapper | Kernel subsystem mapping logical blocks to backing devices |

A typical extent size is 4 MiB, configurable at VG creation. A 1 GiB linear LV therefore requires 256 extents at that size. Metadata and alignment mean usable capacity may be slightly smaller than raw device capacity.

## 2. Physical volumes (PV)

A PV can be a whole disk, partition or another supported block device, such as a RAID device. LVM stores identifying metadata on initialized devices.

Inspect existing storage first:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL,SERIAL
sudo blkid
sudo pvs
```

Install LVM2 if necessary (choose the command for your distribution):

```bash
# Debian / Ubuntu
sudo apt install lvm2
# Fedora / RHEL family
sudo dnf install lvm2
```

Initialize the first verified blank lab disk:

```bash
sudo pvcreate /dev/vdb
sudo pvs -o pv_name,vg_name,pv_size,pv_free
sudo pvdisplay /dev/vdb
```

`pvcreate` writes LVM metadata; it is not a harmless discovery command. `pvremove` removes the LVM label and should only be considered after the device is no longer required by a VG. If a backing device grows, `pvresize` can make the additional capacity available to LVM after the underlying disk or partition has been expanded.

## 3. Volume groups (VG)

A VG combines PV capacity into a common allocation pool. LVs consume free extents from that pool.

```bash
sudo vgcreate vg_lab /dev/vdb
sudo vgs -o vg_name,pv_count,lv_count,vg_size,vg_free
sudo vgdisplay vg_lab
```

| Operation | Command |
|---|---|
| Create a pool | `vgcreate` |
| Add a PV | `vgextend` |
| Remove an empty PV | `vgreduce` |
| Report capacity | `vgs`, `vgdisplay` |
| Activate or deactivate | `vgchange` |

VG free space is unallocated LVM capacity, not free space inside a filesystem. These are independent measurements.

## 4. Logical volumes (LV)

An LV appears to Linux as a block device. Applications can use it directly or administrators can create a filesystem on it.

```bash
sudo lvcreate -L 3G -n lv_data vg_lab
sudo lvs -o lv_name,vg_name,lv_size,segtype,devices
sudo lvdisplay /dev/vg_lab/lv_data
```

`-L` specifies size; `-l` specifies extents or an extent percentage, such as `50%FREE`. Leaving spare VG capacity is useful for future expansion and snapshots.

| LV type | Purpose |
|---|---|
| Linear | Concatenates allocated extents |
| Striped | Distributes I/O across devices; no inherent redundancy |
| RAID | Supports selected redundancy or striping layouts |
| Thin | Allocates backing storage as blocks are written |
| Snapshot | Provides a point-in-time block-level view |

Common paths include `/dev/vg_lab/lv_data` and `/dev/mapper/vg_lab-lv_data`. The former is convenient for administrative commands. Hyphens in VG/LV names are escaped in device-mapper names.

## 5. Creating and extending LVM

The provisioning workflow is **PV → VG → LV → filesystem → mount**. Sections 2–4 have already created the first three layers.

```bash
# Format only the newly created, empty lab LV
sudo mkfs.ext4 /dev/vg_lab/lv_data
sudo mkdir -p /srv/lvm-data
sudo mount /dev/vg_lab/lv_data /srv/lvm-data
findmnt /srv/lvm-data
df -hT /srv/lvm-data
```

For persistent mounting, obtain the filesystem UUID:

```bash
sudo blkid /dev/vg_lab/lv_data
```

Example `/etc/fstab` entry (replace the placeholder with the actual UUID):

```fstab
UUID=<actual-filesystem-uuid> /srv/lvm-data ext4 defaults 0 2
```

Validate changes with `findmnt --verify`; on systemd systems reload configuration with `sudo systemctl daemon-reload`. Test mounting in the lab before relying on reboot behavior.

### Extend the storage pool

```bash
sudo pvcreate /dev/vdc
sudo vgextend vg_lab /dev/vdc
sudo vgs vg_lab
```

Adding a PV increases VG capacity but does not automatically enlarge any LV or filesystem.

## 6. Resizing logical volumes

Three sizes matter: underlying device capacity, LV capacity and filesystem capacity. Expanding a lower layer does not necessarily expand the upper layer.

### Grow an EXT4 volume

```bash
sudo lvextend -L +2G /dev/vg_lab/lv_data
sudo resize2fs /dev/vg_lab/lv_data
sudo lvs vg_lab
df -hT /srv/lvm-data
```

The lab LV now has a nominal size of 5 GiB. EXT4 normally supports online growth. Alternatively, `lvextend -r -L +2G ...` requests coordinated LV and filesystem growth where supported; it is an alternative, not an additional step to the preceding example.

### Filesystem-specific growth

| Filesystem | Growth utility | Shrinking |
|---|---|---|
| EXT4 | `resize2fs` with block device | Supported offline |
| XFS | `xfs_growfs` with mounted path | Not supported by standard tools |
| Btrfs | `btrfs filesystem resize` with mounted path | Supported, subject to allocation constraints |

For XFS, enlarge the LV first, then run `xfs_growfs` against the mounted filesystem. For a single-device Btrfs filesystem, growth can use `btrfs filesystem resize max` against its mount point. Multi-device Btrfs requires device-aware planning.

### Shrinking: reverse the dependency order

```mermaid
flowchart LR
 A[Backup and verify] --> B[Unmount if required]
 B --> C[Check filesystem]
 C --> D[Shrink filesystem first]
 D --> E[Reduce LV second]
 E --> F[Validate and remount]
```

For EXT4, an offline check and filesystem shrink must precede any LV reduction. `lvreduce` can irreversibly truncate a filesystem if the requested size is too small. Verify actual filesystem geometry, extent rounding and backups; never assume that low used space alone proves a shrink is safe. For XFS, create a smaller replacement filesystem and migrate verified data instead. Shrinking is intentionally not part of the executable lab.

## 7. LVM snapshots

A classic LVM snapshot preserves the origin's earlier block contents using copy-on-write (COW). When an origin block changes, its old contents are preserved in snapshot storage. The snapshot is not a full independent backup.

```mermaid
flowchart LR
 O[Origin LV] -->|Unchanged blocks| S[Snapshot view]
 O -->|Before overwrite| C[COW storage]
 C -->|Preserved old blocks| S
```

Create a small classic snapshot of the lab LV after quiescing any applications that write to it:

```bash
sudo lvcreate -s -L 1G -n lv_data_snap /dev/vg_lab/lv_data
sudo lvs -o lv_name,origin,lv_size,data_percent,lv_attr vg_lab
```

A snapshot taken during active application writes may only be crash-consistent. Databases may require application-native backup or quiescing procedures. Snapshot space depends on changed blocks, not simply elapsed time. A classic snapshot can become invalid if its COW space fills.

To inspect the EXT4 snapshot in this lab:

```bash
sudo mkdir -p /mnt/lvm-snapshot
sudo mount -o ro,noload /dev/vg_lab/lv_data_snap /mnt/lvm-snapshot
sudo ls -la /mnt/lvm-snapshot
sudo umount /mnt/lvm-snapshot
```

`noload` prevents journal replay; this is appropriate for inspecting a clean, consistent snapshot, not repairing an inconsistent one. XFS snapshots have different duplicate-UUID and log handling requirements.

Snapshot merging (`lvconvert --merge`) rolls the origin back and discards later changes; activation state may delay the merge. Plan downtime and backups. Remove the disposable lab snapshot after inspection using `sudo lvremove /dev/vg_lab/lv_data_snap`, confirming its identity at the prompt.

## 8. Storage migration

`pvmove` relocates allocated extents between PVs in the same VG, generally while LVs remain available. It does not copy files individually or change the filesystem UUID.

```mermaid
flowchart LR
 A[Old PV: vdb] -->|pvmove| B[New PV: vdc]
 B --> C[Same VG and LV paths]
 C --> D[Same filesystem and mount]
```

After removing the lab snapshot, verify that `/dev/vdc` has enough free extents for all allocations on `/dev/vdb`:

```bash
sudo pvs -o pv_name,vg_name,pv_size,pv_used,pv_free
sudo lvs -o lv_name,devices vg_lab
sudo pvmove /dev/vdb /dev/vdc
sudo pvs -o pv_name,pv_used,pv_free
sudo lvs -o lv_name,devices vg_lab
```

Only after confirming the old PV has zero allocated extents:

```bash
sudo vgreduce vg_lab /dev/vdb
sudo pvs
```

The old disk is now outside the VG. Do not detach storage until migration and verification complete. `pvmove` is not a replacement for backups; it also needs sufficient destination space and can affect I/O performance. Interrupted moves may be resumable; consult `man pvmove` before attempting recovery.

## 9. Thin provisioning

Thin provisioning separates virtual capacity from physically allocated capacity. Thin LVs draw blocks from a shared thin pool as writes occur. Thin snapshots share unchanged blocks and allocate new blocks as needed.

```mermaid
flowchart TD
 V[Volume group] --> P[Thin pool: data + metadata]
 P --> A[Thin LV A: 4 GiB virtual]
 P --> B[Thin LV B: 4 GiB virtual]
 P --> C[Thin snapshot]
```

The following example uses the remaining capacity on the second 10 GiB lab disk after migration. Verify at least 3 GiB plus metadata and spare capacity is available first.

```bash
sudo vgs vg_lab
sudo lvcreate -L 2G -T vg_lab/pool_lab
sudo lvcreate -V 4G -T vg_lab/pool_lab -n thin_a
sudo lvcreate -V 4G -T vg_lab/pool_lab -n thin_b
sudo lvs -a -o lv_name,lv_size,pool_lv,data_percent,metadata_percent,lv_attr vg_lab
```

The two thin LVs advertise 8 GiB combined virtual capacity, backed by a 2 GiB data pool plus metadata. This is overprovisioning, not extra physical storage. Do not deliberately fill this pool.

| Thick LV | Thin LV |
|---|---|
| Reserves capacity when created | Allocates backing blocks on writes |
| Capacity is predictable | Requires pool-level monitoring |
| Classic snapshots reserve COW space | Thin snapshots share pool blocks |

Monitor both `Data%` and `Meta%`. Exhausting either can disrupt writes or cause filesystem problems. Configure monitoring and automatic extension where supported, with sufficient free VG extents and alerting. Automatic extension cannot create physical capacity.

```bash
# Example: extend the pool only if the VG has sufficient free extents
sudo lvextend -L +1G vg_lab/pool_lab
sudo lvs -a -o lv_name,lv_size,data_percent,metadata_percent vg_lab
```

Discard support may allow freed filesystem blocks to return to the pool, depending on the full storage stack and configuration. Deleting a file alone does not guarantee immediate physical reclamation.

## 10. Integrated practical lab

**Scenario:** A Linux server needs flexible application storage and a future migration to a replacement disk.

**Environment:** Disposable VM, two verified blank 10 GiB or larger virtual disks, LVM2 and EXT4 tools. Follow the preceding commands in order rather than rerunning initialization commands.

| Stage | Task | Expected result |
|---|---|---|
| 1 | Inspect devices and create first PV | `/dev/vdb` appears in `pvs` |
| 2 | Create `vg_lab` and `lv_data` | 3 GiB nominal LV |
| 3 | Format and mount | EXT4 mounted at `/srv/lvm-data` |
| 4 | Add second PV | VG capacity increases |
| 5 | Grow LV and filesystem | 5 GiB nominal LV |
| 6 | Create, inspect and remove snapshot | Snapshot lifecycle demonstrated |
| 7 | Migrate and remove first PV | LV extents reside on `/dev/vdc` |
| 8 | Create thin pool and thin LVs | Pool and virtual volumes reported |

Use these read-only checks at each checkpoint:

```bash
lsblk -f
sudo pvs
sudo vgs
sudo lvs -a -o +devices
findmnt /srv/lvm-data
df -hT /srv/lvm-data
```

Filesystem usable space will be less than nominal LV size due to filesystem overhead and reserved blocks. At the end, remove any lab-specific persistent mount entry before discarding the VM. Prefer deleting the disposable VM to experimenting with destructive cleanup on a host.

## 11. Troubleshooting

| Symptom | Possible cause | First diagnostic |
|---|---|---|
| LV cannot extend | Insufficient VG extents | `vgs` |
| `df` unchanged after extension | Filesystem not grown | `lsblk`, `df -hT` |
| LV missing | Inactive LV or missing PV | `lvs -a`, `pvs` |
| Snapshot invalid | COW capacity exhausted | `lvs -a` |
| Thin writes fail | Data or metadata exhaustion | `lvs -a` |
| Migration cannot start | Insufficient destination extents | `pvs`, `lvs -o +devices` |
| Mount fails after reboot | Incorrect UUID or fstab entry | `blkid`, `findmnt --verify` |

### Diagnostic sequence

1. Identify the device and filesystem using `lsblk -f`.
2. Inspect PV presence, VG free extents and LV attributes.
3. Check mount state and filesystem usage.
4. Review kernel and service messages with `journalctl -k -b` and relevant service logs.
5. Preserve backups and investigate the failing layer before modifying metadata.

`vgcfgbackup vg_lab` saves VG configuration metadata, not filesystem data or thin-pool mapping metadata. Keep independent, tested data backups. Do not use forced removal, metadata restoration or filesystem repair as a first diagnostic step.

## 12. Command cheat sheet

| Layer | Inspect | Modify (lab only) |
|---|---|---|
| Devices | `lsblk`, `blkid` | Device-specific tools |
| PV | `pvs`, `pvdisplay` | `pvcreate`, `pvresize`, `pvremove` |
| VG | `vgs`, `vgdisplay` | `vgcreate`, `vgextend`, `vgreduce` |
| LV | `lvs`, `lvdisplay` | `lvcreate`, `lvextend`, `lvreduce`, `lvremove` |
| Snapshot | `lvs -a` | `lvcreate -s`, `lvconvert --merge` |
| Migration | `lvs -o +devices` | `pvmove` |
| Thin pool | `lvs -a -o +data_percent,metadata_percent` | `lvcreate -T`, `lvextend` |
| Filesystem | `df -hT`, `findmnt` | `resize2fs`, `xfs_growfs` |
| Metadata | `vgcfgbackup` | Recovery tools require specialist planning |

## 13. Interview questions

**1. What is LVM?** A block-storage abstraction that pools devices and allocates flexible logical volumes.

**2. What is the difference between PV, VG and LV?** A PV supplies capacity, a VG pools it, and an LV presents allocated virtual block storage.

**3. Can an LV span multiple disks?** Yes. Linear, striped and RAID layouts have different allocation and resilience properties.

**4. Why does `df` show no extra space after `lvextend`?** The filesystem may still have its previous size.

**5. Can EXT4 and XFS be shrunk?** EXT4 supports offline shrinking; standard XFS tools do not support shrinking.

**6. What happens when a classic snapshot fills?** It can become invalid and unusable.

**7. Is a snapshot a backup?** No. It shares storage dependencies with its origin and may not survive underlying device failure.

**8. How can an administrator replace a PV without copying files manually?** Add destination capacity, relocate extents with `pvmove`, verify, and remove the empty PV from the VG.

**9. What is thin provisioning?** Allocating physical blocks on demand rather than reserving the entire virtual volume at creation.

**10. Why monitor thin metadata?** Mapping metadata is required for thin-pool operation; exhaustion can disrupt writes even when data space remains.

**11. Does LVM automatically provide redundancy?** No. Redundancy depends on the chosen layout and underlying storage.

**12. What is the safe resizing order?** Grow the block device before the filesystem; shrink the filesystem before the block device, where supported.

## 14. Presentation roadmap

Suggested duration: 50–60 minutes, including a short demonstration.

| Slide | Topic | Teaching focus |
|---|---|---|
| 1 | Introduction | Why fixed partitions can be limiting |
| 2 | Architecture | PV → VG → LV → filesystem |
| 3 | Physical volumes | Discovery and initialization |
| 4 | Volume groups | Pooling and free extents |
| 5 | Logical volumes | Allocation and device paths |
| 6 | Provisioning | Demonstrate creation and mounting |
| 7 | Expansion | VG, LV and filesystem sizes |
| 8 | Resizing | Growth versus shrink order |
| 9 | Snapshots | COW and consistency |
| 10 | Migration | Extent relocation |
| 11 | Thin provisioning | Virtual versus physical capacity |
| 12 | Troubleshooting | Diagnose by storage layer |
| 13 | Lab and recap | Verify results and answer questions |

### Knowledge check

- A VG has 6 GiB free. Can a thick 8 GiB LV be allocated without adding capacity? **No.**
- A thin pool has 2 GiB data capacity and 8 GiB virtual allocations. Is 8 GiB of physical writes guaranteed? **No.**
- Which tool reports filesystem free space, rather than VG free extents? **`df`.**

## 15. References

- [LVM2 upstream project](https://sourceware.org/lvm2/)
- [LVM manual](https://man7.org/linux/man-pages/man8/lvm.8.html)
- [Thin provisioning manual](https://man7.org/linux/man-pages/man7/lvmthin.7.html)
- [pvmove manual](https://man7.org/linux/man-pages/man8/pvmove.8.html)
- Local manual pages: `man pvcreate`, `man vgcreate`, `man lvcreate`, `man lvextend`, `man lvreduce`, `man resize2fs`, `man xfs_growfs`.

---

**Key takeaway:** LVM makes block storage flexible, but reliable administration depends on understanding each storage layer, monitoring capacity, and maintaining verified backups.

*Next steps: practice reporting and expansion in a disposable VM, then explore RAID, encryption and automated storage monitoring.*
