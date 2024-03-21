



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0523
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-12-01
  
Affected Release: 4.0

## Details
  
Updates of ['samba-client', 'gstreamer'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
samba-client - ['[CVE-2023-3961](https://nvd.nist.gov/vuln/detail/CVE-2023-3961)']

### Important
  
gstreamer - ['[CVE-2023-44446](https://nvd.nist.gov/vuln/detail/CVE-2023-44446)', '[CVE-2023-44429](https://nvd.nist.gov/vuln/detail/CVE-2023-44429)']

### Moderate
  
gstreamer - ['[CVE-2024-0444](https://nvd.nist.gov/vuln/detail/CVE-2024-0444)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
samba-client-4.18.8-1.ph4.x86_64.rpm | size : 1.2M , sha256 : a1d4bfa0a10e5699f98168881bd916a912bb5ad55aebaf3533b4f28d418ec158 , build time : Thu, 30 Nov 2023 16:40:51 UTC
  
samba-client-devel-4.18.8-1.ph4.x86_64.rpm | size : 212K , sha256 : 99b1d7c71669be7623803bcaf8fb9f3cf137cc073634e63af2b75dce2d02cbf7 , build time : Thu, 30 Nov 2023 16:40:51 UTC
  
samba-client-libs-4.18.8-1.ph4.x86_64.rpm | size : 6.1M , sha256 : 4e0e515664fe66a342d6167adeed9189280af48b6995f36e440730e646d6d9d3 , build time : Thu, 30 Nov 2023 16:40:51 UTC
  
gstreamer-1.22.7-1.ph4.x86_64.rpm | size : 1.1M , sha256 : 4e6706ae2df995587ff3da822bf85915aff14387ab22835cabe6383df49b5a64 , build time : Thu, 30 Nov 2023 16:40:45 UTC
  
gstreamer-devel-1.22.7-1.ph4.x86_64.rpm | size : 1.1M , sha256 : 4edec72e3becb145070d9e75f4fa9a2a9f9f208069d7f61a737a6efae3debbaf , build time : Thu, 30 Nov 2023 16:40:45 UTC
  
gstreamer-plugins-base-1.22.7-1.ph4.x86_64.rpm | size : 1.5M , sha256 : 67b8fe4288731ed1cad6f2c09062fd807b4fa032d5fda98e6ba126e5410d63f0 , build time : Thu, 30 Nov 2023 16:41:38 UTC
  
gstreamer-plugins-base-devel-1.22.7-1.ph4.x86_64.rpm | size : 1.3M , sha256 : af90a224f79563b62fe576904934b4c5c6bb67780a10742ba4eff8b34f018322 , build time : Thu, 30 Nov 2023 16:41:38 UTC
