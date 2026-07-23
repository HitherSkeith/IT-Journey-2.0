## Purpose

Create a baseline inventory of Nimbus to understand the system hardware, OS, and resources. 

## Progress

Completed:

- System identity discovery
- CPU discovery
- Memory discovery

Next:

- Storage discovery using lsblk
- Filesystem usage using df -h

## Operating System

Command used: hostnamectl

Hostname: Nimbus

OS: Ubuntu 26.04 LTS

Kernel: Linux 7.0.0-27-generic

Architecture: x86-64

##  Hardware

Vendor: Asus

Motherboard: ROG Strix Z690-F gaming wifi

##  Firmware

Version: 4505

Date: 2025-11-29

## Observations

Nimbus is using a 64-bit kernel. Running Ubuntu 26.04 LTS on an ASUS platform.

## CPU

Command used: lscpu

Model:
Intel Core i7-12700KF

Architecture:
x86_64

Cores:
12 physical cores

Threads:
20 logical processors

Virtualization:
Intel VT-x supported

Maximum Frequency:
5 GHz

## Observations

Nimbus has a hybrid Intel CPU with strong virtualization capability.
The system supports running virtual machines, making it suitable for future home lab workloads.

## Memory Info

command used: free -h

Total Ram: 30 Gi

Used: 4.0 Gi

Available: 26 Gi

Buffer/Cache: 3.3 Gi

Swap: 8 Gi

Swap Used: 0 Gi
## Observations

Nimbus has 32 GB of ram installed with 30 GB available to Ubuntu.
System has plenty of available memory and not using swap.
Linux is using small amount for caching, which improves performance and can be released when needed. 

# Storage Information

## Command Used

```bash
lsblk
```

## Results

Primary Linux Drive:

- Device: sda
- Size: 931.5G
- EFI Partition: sda1 (/boot/efi)
- Root Partition: sda2 (/)

Additional Storage:

- nvme1n1 (1.8TB)
- nvme0n1 (1.8TB)
- nvme2n1 (931.5GB)

Loop Devices:

Multiple loop devices are present for Ubuntu Snap packages.

## Observations

Linux identifies storage devices separately from their mounted filesystems.

The operating system is installed on the SATA SSD (sda), while additional NVMe drives are present but not currently mounted in Ubuntu.

Ubuntu Snap packages appear as read-only loop devices.

# Filesystem Usage

## Command Used

```bash
df -h
```

## Results

Root Filesystem:

Device:
 /dev/sda2

Size:
915G

Used:
33G

Available:
836G

Usage:
4%

Mounted:
/

EFI Partition:

Device:
 /dev/sda1

Mounted:
 /boot/efi

## Observations

The Linux root filesystem is located on `/dev/sda2` and currently uses approximately 4% of available storage.

The system has significant available disk space.

Temporary filesystems (`tmpfs`) are mounted in RAM and are not physical storage devices.

# Service Information

## Command Used

```bash
systemctl --type=service --state=running
```

## Results

Active Services:
34 running services

## Examples of Running Services

System:

- systemd-journald
- systemd-resolved
- systemd-udevd

Networking:

- NetworkManager
- wpa_supplicant

Security:

- auditd
- polkit

Hardware:

- nvidia-persistenced
- smartmontools

Scheduling:

- cron

## Observations

Nimbus is running a standard Ubuntu desktop service environment.

The system uses systemd to manage background services.

Important administrative services observed include logging, networking, hardware monitoring, and scheduled task management..

# Boot Warning Check

## Command Used

```bash
journalctl -p warning -b
```

## Results

Multiple warnings were detected during the current boot session.

## Observations

Warnings were categorized rather than treated as failures.

Examples:

- ACPI BIOS warnings related to firmware communication
- NVIDIA kernel module warning due to proprietary driver
- Audio initialization messages
- Desktop application/service warnings
- UFW firewall blocked network traffic

No critical system failures were identified.

The system is operating normally.

## Admin Lesson

Linux logs contain many warnings that do not require action.

Troubleshooting requires determining whether a message affects system functionality before making changes.