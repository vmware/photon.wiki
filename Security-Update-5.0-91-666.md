



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-91-0666
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2025-11-03
  
Affected Release: 5.0-91

## Details
  
Updates of ['glibc', 'libsoup', 'netkit-telnet'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
netkit-telnet - ['[CVE-2020-10188](https://nvd.nist.gov/vuln/detail/CVE-2020-10188)']

### Important
  
libsoup - ['[CVE-2025-12105](https://nvd.nist.gov/vuln/detail/CVE-2025-12105)', '[CVE-2025-11021](https://nvd.nist.gov/vuln/detail/CVE-2025-11021)']

### Moderate
  
glibc - ['[CVE-2025-0395](https://nvd.nist.gov/vuln/detail/CVE-2025-0395)']
  
libsoup - ['[CVE-2025-4969](https://nvd.nist.gov/vuln/detail/CVE-2025-4969)', '[CVE-2025-4476](https://nvd.nist.gov/vuln/detail/CVE-2025-4476)']

### Low
  
libsoup - ['[CVE-2025-4945](https://nvd.nist.gov/vuln/detail/CVE-2025-4945)']
  
netkit-telnet - ['[CVE-2004-0911](https://nvd.nist.gov/vuln/detail/CVE-2004-0911)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
glibc-2.36-20.ph5.x86_64.rpm | size : 1.9M , sha256 : 8fbaf87b2cf4b58b4d8a39d5f08a104278569dbd6916e5b7b33ddd4133f02188 , build time : Mon, 03 Nov 2025 19:44:39 UTC
  
glibc-devel-2.36-20.ph5.x86_64.rpm | size : 2.0M , sha256 : f32f326ab8eb3d62462df877bcedf461a19e2af60964cb3b3e19cf2fb091251a , build time : Mon, 03 Nov 2025 19:44:39 UTC
  
glibc-i18n-2.36-20.ph5.x86_64.rpm | size : 3.3M , sha256 : 4cf41ff8a58739d73e44da0ed4c2ee26070ecd86491c5ab32093e808470cded2 , build time : Mon, 03 Nov 2025 19:44:39 UTC
  
glibc-iconv-2.36-20.ph5.x86_64.rpm | size : 1.6M , sha256 : ca8db9079ac5199d9639c41b0f513490dbad654a107cfeb97b48778ab8331c0b , build time : Mon, 03 Nov 2025 19:44:39 UTC
  
glibc-lang-2.36-20.ph5.x86_64.rpm | size : 708K , sha256 : 40513751fce9e3bb18001976030a527a205646d7f947ea6145b008a5c5b9e3ac , build time : Mon, 03 Nov 2025 19:44:39 UTC
  
glibc-libs-2.36-20.ph5.x86_64.rpm | size : 1.6M , sha256 : 75929c8203148348f680c48595fc74d633fb9ebe6345f6ab3ab215416c9c6562 , build time : Mon, 03 Nov 2025 19:44:39 UTC
  
glibc-nscd-2.36-20.ph5.x86_64.rpm | size : 84K , sha256 : 9542fccee6aa83475d0f1e8c5d45148ac16cf899d0711145d9521792916df20c , build time : Mon, 03 Nov 2025 19:44:39 UTC
  
glibc-tools-2.36-20.ph5.x86_64.rpm | size : 348K , sha256 : fc86448fc4365d02faec1ef455bf2ead28a29752d0a439662a28d638c57e98f9 , build time : Mon, 03 Nov 2025 19:44:39 UTC
  
libsoup-3.6.5-3.ph5.x86_64.rpm | size : 236K , sha256 : 50510d16d398b01f40d972ffa3cb128afdfe7da3088e336f35aaecab759d98f7 , build time : Mon, 03 Nov 2025 19:49:37 UTC
  
libsoup-devel-3.6.5-3.ph5.x86_64.rpm | size : 36K , sha256 : 3a7031b4221ae8ff9b1f9c90658ee083f1589d28901c4be16895539411075f40 , build time : Mon, 03 Nov 2025 19:49:37 UTC
  
libsoup-lang-3.6.5-3.ph5.x86_64.rpm | size : 92K , sha256 : 4bfe43fb90ac3bf034fc308f94540b67c1efb61a4ebbe3383ea8382b78c208dd , build time : Mon, 03 Nov 2025 19:49:37 UTC
  
netkit-telnet-0.17-8.ph5.x86_64.rpm | size : 64K , sha256 : 93bac9baf09c0cb8ae57fac294c6c04fe913476ce83269d33b19b78bfc08fba4 , build time : Mon, 03 Nov 2025 19:49:32 UTC
  
netkit-telnet-server-0.17-8.ph5.x86_64.rpm | size : 36K , sha256 : bf0013661f2771479de8de67ce904797d7e1c61b57701265f781e5a0cd2801c6 , build time : Mon, 03 Nov 2025 19:49:32 UTC
