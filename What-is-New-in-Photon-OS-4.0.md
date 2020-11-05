Photon OS 4.0 introduces support for multiple kernel flavors optimized to run for different environments including a real-time kernel flavor with the 5.9 kernel version, new security capabilities and up-to-date OSS packages including linux kernel, systemd and glibc. This topic summarizes what&#39;s new and different in Photon OS 4.0.

## Features

### Package Updates and Available Binaries

- New package versions for the following base OS packages
    - Linux kernel 5.9
    - Glibc 2.32
    - systemd 245
    - Python3 3.8
- Up-to-date versions for most packages available in the repo.
- Cloud-ready images for rapid deployment on Microsoft Azure, Google Compute Engine (GCE), Amazon Elastic Compute Cloud (EC2), and VMware products (vSphere, Fusion, and Workstation)
- ARM64 support - ISO and OVA for ESX on ARM, Raspberry pi support
- New packages including support for real-time user space packages like tuna, tuned etc.

### Security capabilities

- SELinux, Security Encrypted Virtualization – Encrypted Status(SEV-ES), and support for Intel® Software Guard Extensions

### Package Manager (tdnf) improvements

- Automatic updates (tdnf-automatic)
- Ability to install local (filesystem) and remote rpms
- Metalink support in repo files
- Remote gpgkey support

### Known issues

- Raspberry pi4 issues:
    - Networking might not come up during boot due to a race condition. The workaround is to `rmmod genet` followed by `modprobe genet`
    - Boot delay in bringing up the console
