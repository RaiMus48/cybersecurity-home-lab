# Ubuntu System Verification

## Objective

Verify the successful installation of Ubuntu Desktop and
confirm that the virtual machine resources match the
intended configuration.

## Commands Used

| Command | Purpose |
|---|---|
| `lsb_release -a` | Identify Linux distribution and version |
| `uname -r` | Identify the Linux kernel version |
| `free -h` | Inspect RAM and swap usage |
| `nproc` | Identify available processing units |
| `df -h` | Inspect filesystem capacity and usage |
| `systemd-detect-virt` | Identify the virtualization environment |

## Verification Results

| Component | Observed Result |
|---|---|
| Operating System | Ubuntu 26.04.1 LTS |
| Kernel Version | 7.0.0-56-generic |
| Allocated RAM | 8 GB |
| Usable RAM | 7.3 GiB |
| Virtual CPUs | 4 |
| Swap Memory | 4 GiB |
| Virtual Disk Capacity | 50 GB |
| Root Filesystem | 49 GiB |
| Available Disk Space | 36 GiB |
| Virtualization Environment | Oracle VirtualBox |

## Evidence

![Ubuntu Desktop](../screenshots/02-ubuntu-desktop.PNG)

![System Verification](../screenshots/03-system-verification.PNG)

Personal identifiers have been redacted from terminal screenshots.

## Observations

- Ubuntu Desktop installed and started successfully.
- All four allocated virtual CPUs were recognized.
- The operating system reported 7.3 GiB of usable RAM.
- Sufficient disk space was available for future cybersecurity exercises.
- The operating system confirmed that it was running in a virtualized environment.
- The installed Ubuntu version differs from the VirtualBox guest OS label.
  The installed version was verified using the Linux terminal.

## Skills Demonstrated

- Linux command-line administration
- Operating system verification
- Hardware resource inspection
- Filesystem monitoring
- Virtualization verification

## Status

Completed.
