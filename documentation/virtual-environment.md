# Virtual Environment Setup

## Objective

Build a controlled virtual environment for practising Linux
administration, networking, and defensive cybersecurity
without directly modifying the host operating system.

## Host Environment

| Component | Specification |
|---|---|
| Operating System | Windows |
| Processor | AMD Ryzen 5 5600H |
| RAM | 32 GB |
| Hardware Virtualization | Enabled |
| Hypervisor | Oracle VirtualBox |

## Virtual Machine Configuration

| Component | Specification |
|---|---|
| VM Name | CyberLab |
| Guest OS | Ubuntu 26.04.1 LTS |
| Architecture | 64-bit |
| RAM | 8 GB |
| Virtual CPUs | 4 |
| Virtual Disk | 50 GB |
| Disk Format | VDI |
| Storage Allocation | Dynamic |
| Storage Location | Secondary D: drive |
| Graphics Controller | VMSVGA |
| Disk Encryption | Disabled |

## Implementation Process

1. Verified hardware virtualization support.
2. Installed Oracle VirtualBox.
3. Created a Linux virtual machine.
4. Allocated CPU, RAM, and storage resources.
5. Resolved available storage limitations by using a secondary drive.
6. Resized the virtual disk from 25 GB to 50 GB using VBoxManage.
7. Attached the Ubuntu installation image.
8. Installed Ubuntu Desktop.
9. Booted and verified the guest operating system.

## Virtual Machine Evidence

![Virtual Machine Configuration](../screenshots/01-vm-configuration.PNG)

## Virtual Storage Evidence

![Virtual Disk Configuration](../screenshots/04-virtual-disk.PNG)

## Design Considerations

- Virtualization provides a separate environment for experimentation.
- Dynamically allocated storage reduces initial host disk consumption.
- Dedicated virtual CPU and memory allocations support lab exercises.
- Disk encryption was disabled for this non-sensitive practice environment.
- NAT and host-only networking support internet access and controlled
  communication with the host.

## Skills Demonstrated

- Virtual machine provisioning
- Hardware resource allocation
- Virtual storage management
- Linux installation
- Windows PowerShell
- VirtualBox command-line utilities
- Technical troubleshooting

## Status

Completed.

Detailed operating system verification is available in
[System Verification](system-verification.md).
