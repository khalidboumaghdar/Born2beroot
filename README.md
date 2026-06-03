*This project has been created as part of the 42 curriculum by bkhalid*

# Born2beRoot

## Description
Born2beRoot is a system administration project from the 42 curriculum. The main objective
is to introduce students to Linux system installation, virtualization, and basic security
hardening.

This project was completed using **Debian** and includes the **bonus disk partitioning**
setup using **LVM (Logical Volume Manager)**. It covers user and group management, sudo
configuration, SSH, firewall setup, and security policies.

## Instructions

### Requirements
- VirtualBox
- Debian ISO image
- A machine that supports virtualization

### Installation
1. Create a new Virtual Machine using VirtualBox.
2. Install **Debian** (minimal installation).
3. Configure hostname, users, and passwords.
4. Choose **manual partitioning** during installation to complete the bonus part.

### Partitioning (Bonus)
The disk partitioning was done using **LVM** and includes the following partitions:
- `/` (root)
- `/home`
- `/var`
- `/srv`
- `/tmp`
- `/var/log`
- `swap`

This partitioning scheme provides:
- Better security (log files cannot fill the root partition)
- Flexibility (LVM allows easy resizing of partitions)
- Full compliance with the Born2beRoot bonus requirements

### Configuration
- **sudo** configured with restricted privileges and logging
- **SSH** configured on port 4242 with root login disabled
- Firewall configured using **UFW**
- Security module: **AppArmor** (default on Debian)

### Execution / Verification
- Start the Virtual Machine
- Log in using the non-root user
- Verify services (SSH, UFW, sudo rules)
- Run the required evaluation commands

## Project Design Choices

### Operating System: Debian
Debian was chosen because:
- It is extremely stable
- It is lightweight and efficient
- It has extensive documentation
- It is widely used in server environments

### Partitioning Strategy
- Use of LVM for flexibility
- Separate partitions for critical directories
- Improved system stability and security

### Security Choices
- AppArmor for mandatory access control
- UFW for firewall management
- Strong password policy
- Secure SSH configuration

### User Management
- One non-root user with sudo privileges
- Root SSH login disabled
- Strict password rules applied

### Services Installed
- openssh-server
- sudo
- ufw
- cron (if required)

## Comparisons

### Debian vs Rocky Linux
**Debian**
- Community-driven
- Lightweight
- Flexible and stable

**Rocky Linux**
- Enterprise-oriented
- RHEL-compatible
- SELinux enabled by default

### AppArmor vs SELinux
**AppArmor**
- Easier to configure
- Path-based security
- Default on Debian

**SELinux**
- More powerful and granular
- Label-based security
- Default on Rocky Linux

### UFW vs firewalld
**UFW**
- Simple and user-friendly
- Ideal for Debian systems

**firewalld**
- More dynamic and flexible
- Common in RHEL-based systems

### VirtualBox vs UTM
**VirtualBox**
- Cross-platform
- Widely used at 42

**UTM**
- macOS-focused
- Optimized for Apple Silicon

## Resources

### References
- Debian Official Documentation
- Born2beRoot subject PDF
- Linux manual pages (`man` command)

### Use of AI
AI tools were used to:
- Clarify Linux and system administration concepts
- Help structure and write the README file
- Review security and configuration logic