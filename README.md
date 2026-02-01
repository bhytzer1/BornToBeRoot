# Born2beroot

*This project has been created as part of the 42 curriculum by [YOUR_LOGIN].*

## 📖 Description

**Born2beroot** is a system administration project that serves as an introduction to virtualization and server configuration. The goal is to set up a Virtual Machine (VM) running a specific Linux operating system, adhering to strict security policies.

This project covers essential topics such as:
- Partitioning with LVM (Logical Volume Management) and encryption.
- Configuring SSH and Firewalls (UFW).
- Implementing strict password and sudo policies.
- Bash scripting for system monitoring.

---

## ⚙️ Project Description & Design Choices

For this project, I chose **Debian** (stable) as the Operating System. Below are the design choices and technical comparisons required by the subject.

### 1. OS Choice: Debian vs Rocky
I selected **Debian** for this project.

| Feature | **Debian** (Chosen) | **Rocky Linux** |
| :--- | :--- | :--- |
| **Type** | Independent community-driven distribution. | RHEL (Red Hat Enterprise Linux) clone. |
| **Package Manager** | `apt` (uses .deb packages). | `dnf` / `yum` (uses .rpm packages). |
| **Stability** | Known for extreme stability; older but tested packages. | Enterprise-grade stability, follows RHEL cycles. |
| **Pros** | Huge community documentation, easier for beginners, `apt` is very intuitive. | 1:1 binary compatible with RHEL, good for corporate environments. |
| **Cons** | Software versions can be outdated in "Stable". | Smaller community compared to Debian/Ubuntu. |

### 2. Security Modules: AppArmor vs SELinux
Since I am using Debian, the default security module is **AppArmor**.

* **AppArmor (Application Armor):** Uses a path-based approach. It restricts programs' capabilities with per-program profiles. It is generally considered easier to configure and learn for beginners.
* **SELinux (Security-Enhanced Linux):** Uses an inode-based approach (labeling system). It is the default on Rocky/RHEL. It is extremely granular and powerful but has a steep learning curve and is harder to debug.

### 3. Firewall: UFW vs Firewalld
* **UFW (Uncomplicated Firewall):** The default tool for Debian/Ubuntu. It is a simplified interface (wrapper) for `iptables`/`nftables`. It is designed to be easy to use with simple commands (e.g., `ufw allow 4242`).
* **Firewalld:** The default for Rocky/RHEL. It uses the concept of "Zones" and "Services" and is dynamic (changes apply without restarting connections). It is more complex than UFW.

### 4. Virtualization: VirtualBox vs UTM
* **VirtualBox:** The standard hypervisor for this project (on Intel/AMD chips). It is free, open-source, and offers robust snapshotting tools.
* **UTM:** A QEMU-based virtualization tool, essential for students using Apple Silicon (M1/M2/M3) chips, as VirtualBox has limitations on ARM architecture.

### 5. Main Setup Choices
* **LVM & Encryption:** Two encrypted partitions were created to ensure data security in case of physical theft of the drive. LVM allows for dynamic resizing of partitions.
* **SSH:** Root login is disabled, and the port is changed to 4242 to prevent automated bot attacks on standard port 22.
* **Sudo:** configured with `secure_path`, `requiretty`, and custom logging to track every administrative action (`/var/log/sudo/`).

---

## 🛠️ Instructions

### Installation
Since this is a Virtual Machine project, there is no source code to compile.
1.  Import the `.vdi` file (or the `.ova` export) into VirtualBox.
2.  Ensure the signature matches the one provided during evaluation:
    ```bash
    shasum Born2beroot.vdi
    ```

### Execution
1.  Start the VM.
2.  Login with the user created during setup (root login via SSH is disabled).
3.  To connect via SSH from the host machine:
    ```bash
    ssh username@127.0.0.1 -p 4242
    ```

### Monitoring Script
The monitoring script is located at `/usr/local/bin/monitoring.sh`.
It is scheduled via `cron` to run every 10 minutes. To run it manually:
```bash
sudo /usr/local/bin/monitoring.sh
📚 Resources & AI Usage
References
Debian Administrator's Handbook

UFW Essentials

Sudoers Manual

Bash Scripting Guide

🤖 AI Usage Declaration
This project was completed with the assistance of Generative AI (ChatGPT/Gemini).

Concepts & Theory: AI was used to explain complex concepts such as the difference between AppArmor and SELinux, the structure of LVM, and the "Defense in Depth" security philosophy.

Scripting: AI assisted in debugging the Bash monitoring script, specifically in understanding awk syntax and properly formatting the wall broadcast message to avoid syntax errors.

Debugging: AI helped identify the cause of "command not found" errors during the configuration of cron and sudo paths.

Documentation: AI was used to generate templates and structure for this README file to ensure compliance with the subject requirements.

Note: All code and configurations were manually verified and tested in the VM to ensure full understanding.
