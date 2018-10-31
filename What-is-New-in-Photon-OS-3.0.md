Photon OS 3.0 Beta introduces new devices support including ARM64 (Raspberry Pi 3), installer improvements and up-to-date OSS packages including linux kernel, systemd and glibc. This topic summarizes what&#39;s new and different in Photon OS 3.0.

## Features

### ARM64 support

- Raspberry Pi 3 - pre-built image and ability to build new images in the image builder

### Installer improvements

- Ability to run installer from multiple media such as USB, CDROM, kickstart etc. on a wider range of storage devices.

### Package and Binary Maintenance

- Cloud-ready images for rapid deployment on Microsoft Azure (new), Google Compute Engine (GCE), Amazon Elastic Compute Cloud (EC2), and VMware products (vSphere, Fusion, and Workstation)
- New package versions for the following base OS packages
    - Linux kernel 4.18
    - Glibc 2.28
    - systemd 239
    - Python3 3.7
    - Openjdk : 1.8.0.181, 1.9.0.181 and 1.10.0.23
- Up-to-date versions for most packages available in the repo
- Ability to support multiple versions of the same package (e.g. go-1.9 and go-1.10)
- New packages including EdgeX, Liota, linux-firmware, wpa_supplicant for WLAN, consul, meson and others

## Notes

### Known issues

- OVA will not deploy on Fusion 10/Workstation 14 because these products have deprecated pvscsi as a device
- dialog package cannot be installed in 3.0 Beta
- perl-Module-ScanDeps is currently unusable due to missing dependencies
- linux-secure is not available in 3.0 Beta
- Not all packages in the x86_64 repo are available for ARM64. Notable ones include mysql, mariadb and dotnet libraries