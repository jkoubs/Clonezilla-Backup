# Clonezilla Backup Guide (Ubuntu 24.04)

This guide provides a step-by-step workflow to create a full system backup of an Ubuntu 24.04 machine using Clonezilla.

It is adapted for:
- Single OS setup (no dual boot)
- Internal NVMe disk
- External USB drive for backups
- Optional external Docker SSD

---

## 1. Requirements

- Clonezilla USB (bootable)
- External backup drive
- Laptop/PC running Ubuntu

---

## 2. Boot into Clonezilla

1. Restart your machine
2. Open boot menu (usually `F9`, but this depends on laptop manufacturer or motherboard)
3. Select: `UEFI USB`

---

## 3. Start Clonezilla Backup

- Select: `Start Clonezilla`
- Language: your preference
- Keyboard: default
- Select Method: `device-image`
- Select Backup Storage: `local_dev`:
    - Wait for external drive to be detected (need to connect external drive)
    - Press `Enter`
    - Select you external drive that will store the backup
- Filesystem Check Before Mounting: `no-fsck`
- Choose Backup Directory: 
    - Navigate to your backup folder from your external drive
    - Once selected, press `Tab` then `Done`
- Select Mode: `Beginner Mode`
- Select Backup Type: 
    - `savedisk`: This saves entire disk (recommended)
    - `saveparts`: saves a certain partition
- Name the Backup folder: `ubuntu_24_YYYYMMDD-img`
- Select Source Disk: 
    - `nvme0n1`
    - Once selected, press `Space bar`, then `Enter`
- Compression option: `zip`
- Filesystem Check: `sfsck`(skip)
- Check if image is restorable: `No` (`Yes` if important backups) 
- Encryption: `No`
- Action after completion: `reboot`
- You will encounter a few confirmation steps. Press `Enter`
- Clonezilla will then display a summary of:
    - Selected disk (e.g. nvme0n1)
    - Partitions (e.g. nvme0n1p1, nvme0n1p2)
    - Destination path
- Verify last summary check, At the bottom, you will see:
    ```bash
    Are you sure you want to continue? (y/n)
    ```
- Type `y`




