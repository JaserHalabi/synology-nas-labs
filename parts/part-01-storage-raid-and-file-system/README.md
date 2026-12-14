# Part 01: Storage: RAID Type and File System

> [Back to all parts](../../README.md)

---

## Task

Find out the RAID type and the file system used on each Synology device.

---

## NAS 1

The RAID type is **SHR (Synology Hybrid RAID)**, with data protection for 1-drive fault tolerance.

![SHR RAID Type](screenshots/01-shr-raid-type-nas1.png)

The file system used is **Btrfs**.

![Btrfs Volume](screenshots/02-btrfs-volume-nas1.png)

---

## NAS 2

On the second device, the RAID type is **RAID 1** (with data protection).

![RAID 1 Storage Pool](screenshots/03-raid1-storage-pool-nas2.png)

The file system is also **Btrfs**.

![Btrfs Volume](screenshots/04-btrfs-volume-nas2.png)

---

## Result

| Device | RAID Type | File System |
|---|---|---|
| NAS 1 | SHR (Synology Hybrid RAID) | Btrfs |
| NAS 2 | RAID 1 | Btrfs |
