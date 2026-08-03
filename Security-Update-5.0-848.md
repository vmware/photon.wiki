



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0848
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-05-12
  
Affected Release: 5.0

## Details
  
Updates of ['httpd', 'gpsd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
httpd - ['[CVE-2026-28780](https://nvd.nist.gov/vuln/detail/CVE-2026-28780)', '[BDSA-2026-9130](https://nvd.nist.gov/vuln/detail/BDSA-2026-9130)']
  
gpsd - ['[CVE-2025-67268](https://nvd.nist.gov/vuln/detail/CVE-2025-67268)']

### Important
  
httpd - ['[BDSA-2026-9417](https://nvd.nist.gov/vuln/detail/BDSA-2026-9417)', '[CVE-2026-24072](https://nvd.nist.gov/vuln/detail/CVE-2026-24072)', '[CVE-2026-29169](https://nvd.nist.gov/vuln/detail/CVE-2026-29169)', '[BDSA-2026-9418](https://nvd.nist.gov/vuln/detail/BDSA-2026-9418)', '[CVE-2026-34059](https://nvd.nist.gov/vuln/detail/CVE-2026-34059)', '[BDSA-2026-9071](https://nvd.nist.gov/vuln/detail/BDSA-2026-9071)', '[BDSA-2026-9411](https://nvd.nist.gov/vuln/detail/BDSA-2026-9411)', '[CVE-2026-29168](https://nvd.nist.gov/vuln/detail/CVE-2026-29168)', '[CVE-2026-23918](https://nvd.nist.gov/vuln/detail/CVE-2026-23918)']
  
gpsd - ['[CVE-2025-67269](https://nvd.nist.gov/vuln/detail/CVE-2025-67269)']

### Moderate
  
httpd - ['[BDSA-2026-9420](https://nvd.nist.gov/vuln/detail/BDSA-2026-9420)', '[CVE-2026-34032](https://nvd.nist.gov/vuln/detail/CVE-2026-34032)', '[CVE-2026-33523](https://nvd.nist.gov/vuln/detail/CVE-2026-33523)', '[CVE-2026-33007](https://nvd.nist.gov/vuln/detail/CVE-2026-33007)', '[CVE-2026-33857](https://nvd.nist.gov/vuln/detail/CVE-2026-33857)', '[CVE-2026-33006](https://nvd.nist.gov/vuln/detail/CVE-2026-33006)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
httpd-2.4.67-1.ph5.x86_64.rpm | size : 1.7M , sha256 : 5f5d85d1551467764a3b4997a268ce2ab085969876cb0b6936d36e24bfbf9589 , build time : Tue, 12 May 2026 12:49:42 UTC
  
httpd-devel-2.4.67-1.ph5.x86_64.rpm | size : 180K , sha256 : 2877467da69e62a8a58fb83935fef090dc3facafb16e0201d8d9b39e5d2a0ca6 , build time : Tue, 12 May 2026 12:49:42 UTC
  
httpd-docs-2.4.67-1.ph5.x86_64.rpm | size : 3.8M , sha256 : b234a2972536fc32d42e46c242a615eaf80b0a2e22e313495291b85bc1b557ff , build time : Tue, 12 May 2026 12:49:42 UTC
  
httpd-tools-2.4.67-1.ph5.x86_64.rpm | size : 24K , sha256 : e1d6814b70ec7efc8897a30fdc56c0ad6d2a54b50845bb4cbdc89a9b3980719d , build time : Tue, 12 May 2026 12:49:42 UTC
  
gpsd-3.25-7.1.1.ph5.x86_64.rpm | size : 488K , sha256 : 49b4ef981555446af0cdaefaa9347f508fcf86143be3532a03a47e1ed2c2087f , build time : Tue, 12 May 2026 12:50:08 UTC
  
gpsd-clients-3.25-7.1.1.ph5.x86_64.rpm | size : 452K , sha256 : 817cc1b486c6acbf6cf9c4a412dbeba5e737dd3a299070a94fad2ebf89da078e , build time : Tue, 12 May 2026 12:50:08 UTC
  
gpsd-devel-3.25-7.1.1.ph5.x86_64.rpm | size : 40K , sha256 : 28d0026ace6896ac13ac64a62dabce14624e6e4b24c2d4854034a6e217b37946 , build time : Tue, 12 May 2026 12:50:08 UTC
  
gpsd-libs-3.25-7.1.1.ph5.x86_64.rpm | size : 88K , sha256 : 6225df79d8330c7051e478d0e20a8d7c05f7f454746895f3f2e2e38875c1f7a3 , build time : Tue, 12 May 2026 12:50:08 UTC
