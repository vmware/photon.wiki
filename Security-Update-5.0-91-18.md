



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0018
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-06-06
  
Affected Release: 5.0-91

## Details
  
Updates of ['libtiff', 'libxml2', 'dmidecode', 'openssh', 'cups'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
openssh - ['[CVE-2023-28531](https://nvd.nist.gov/vuln/detail/CVE-2023-28531)']

### Important
  
libxml2 - ['[CVE-2022-2309](https://nvd.nist.gov/vuln/detail/CVE-2022-2309)', '[CVE-2022-40303](https://nvd.nist.gov/vuln/detail/CVE-2022-40303)']
  
dmidecode - ['[CVE-2023-30630](https://nvd.nist.gov/vuln/detail/CVE-2023-30630)']

### Moderate
  
libtiff - ['[CVE-2023-0795](https://nvd.nist.gov/vuln/detail/CVE-2023-0795)', '[CVE-2023-0802](https://nvd.nist.gov/vuln/detail/CVE-2023-0802)', '[CVE-2023-0799](https://nvd.nist.gov/vuln/detail/CVE-2023-0799)', '[CVE-2023-0803](https://nvd.nist.gov/vuln/detail/CVE-2023-0803)', '[CVE-2023-0797](https://nvd.nist.gov/vuln/detail/CVE-2023-0797)', '[CVE-2022-48281](https://nvd.nist.gov/vuln/detail/CVE-2022-48281)', '[CVE-2023-0804](https://nvd.nist.gov/vuln/detail/CVE-2023-0804)', '[CVE-2023-0798](https://nvd.nist.gov/vuln/detail/CVE-2023-0798)', '[CVE-2023-0800](https://nvd.nist.gov/vuln/detail/CVE-2023-0800)', '[CVE-2023-0801](https://nvd.nist.gov/vuln/detail/CVE-2023-0801)', '[CVE-2023-0796](https://nvd.nist.gov/vuln/detail/CVE-2023-0796)']
  
cups - ['[CVE-2023-32324](https://nvd.nist.gov/vuln/detail/CVE-2023-32324)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
libtiff-4.5.0-2.ph5.x86_64.rpm | size : 380K , sha256 : 198e66e0203525697ad225c5e289d2b0586f443bf75e2b2530152adb98fe80e2 , build time : Mon, 05 Jun 2023 18:04:27 UTC
  
libtiff-devel-4.5.0-2.ph5.x86_64.rpm | size : 144K , sha256 : 93bdebd36375bfdb2aabbb8f7d6e1ee494f22bbb46c6ddd192032d9c45042879 , build time : Mon, 05 Jun 2023 18:04:27 UTC
  
libxml2-2.11.4-1.ph5.x86_64.rpm | size : 612K , sha256 : e5624496ad9bbdcb1f45f96c0738cc5335109b02c857fb71a4012632311aa7c0 , build time : Mon, 05 Jun 2023 18:04:29 UTC
  
libxml2-devel-2.11.4-1.ph5.x86_64.rpm | size : 372K , sha256 : d1e32f29a1edf68b799ff15f1dc625e807981ce4d56ca7b9c0fe18561b128b8a , build time : Mon, 05 Jun 2023 18:04:29 UTC
  
dmidecode-3.5-1.ph5.x86_64.rpm | size : 88K , sha256 : d851e40c3c9db7e80ad5a0b03497e0dc2a64f3a4be3b2be26fab9bc4757a59b6 , build time : Mon, 05 Jun 2023 18:04:26 UTC
  
openssh-9.3p1-1.ph5.x86_64.rpm | size : 12K , sha256 : 471ad5d837ed3826c41ecda6fd69cdaaadf34681c186dad8727d440b46eb95e2 , build time : Mon, 05 Jun 2023 18:04:44 UTC
  
openssh-clients-9.3p1-1.ph5.x86_64.rpm | size : 928K , sha256 : 7ff79123a3e1e020c1031d3b9da9ba2cdb18edf77c339380b318d3dafbd44e11 , build time : Mon, 05 Jun 2023 18:04:44 UTC
  
openssh-server-9.3p1-1.ph5.x86_64.rpm | size : 496K , sha256 : 6987bc04078a427e9724cfb45195c793e4b571b7fa3d8876e4ad447b1c6478c4 , build time : Mon, 05 Jun 2023 18:04:44 UTC
  
cups-2.4.2-4.ph5.x86_64.rpm | size : 5.4M , sha256 : ce1c8e034448e03958fed0641f4aa8671e0365d5c001e476299bacae45f3baa2 , build time : Mon, 05 Jun 2023 18:04:40 UTC
  
cups-devel-2.4.2-4.ph5.x86_64.rpm | size : 44K , sha256 : eb7bd790497ad667355ffc0a568224a6d551188a37eec163e492b2de376aa5c3 , build time : Mon, 05 Jun 2023 18:04:40 UTC
