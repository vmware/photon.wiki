



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0837
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-04-30
  
Affected Release: 5.0

## Details
  
Updates of ['linux-esx', 'cups'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux-esx - ['[CVE-2026-43067](https://nvd.nist.gov/vuln/detail/CVE-2026-43067)']

### Important
  
linux-esx - ['[CVE-2026-45956](https://nvd.nist.gov/vuln/detail/CVE-2026-45956)']
  
cups - ['[CVE-2026-34980](https://nvd.nist.gov/vuln/detail/CVE-2026-34980)', '[CVE-2026-34990](https://nvd.nist.gov/vuln/detail/CVE-2026-34990)']

### Moderate
  
linux-esx - ['[CVE-2026-45981](https://nvd.nist.gov/vuln/detail/CVE-2026-45981)', '[CVE-2026-23229](https://nvd.nist.gov/vuln/detail/CVE-2026-23229)', '[CVE-2025-71237](https://nvd.nist.gov/vuln/detail/CVE-2025-71237)', '[CVE-2025-68291](https://nvd.nist.gov/vuln/detail/CVE-2025-68291)', '[CVE-2025-71232](https://nvd.nist.gov/vuln/detail/CVE-2025-71232)', '[CVE-2026-31628](https://nvd.nist.gov/vuln/detail/CVE-2026-31628)', '[CVE-2025-71235](https://nvd.nist.gov/vuln/detail/CVE-2025-71235)', '[CVE-2026-23230](https://nvd.nist.gov/vuln/detail/CVE-2026-23230)']
  
cups - ['[CVE-2026-34979](https://nvd.nist.gov/vuln/detail/CVE-2026-34979)', '[CVE-2026-39316](https://nvd.nist.gov/vuln/detail/CVE-2026-39316)', '[CVE-2026-41079](https://nvd.nist.gov/vuln/detail/CVE-2026-41079)', '[CVE-2026-27447](https://nvd.nist.gov/vuln/detail/CVE-2026-27447)', '[CVE-2026-34978](https://nvd.nist.gov/vuln/detail/CVE-2026-34978)', '[CVE-2026-39314](https://nvd.nist.gov/vuln/detail/CVE-2026-39314)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.169-2.ph5.x86_64.rpm | size : 17M , sha256 : 6448d739aeef6029850410fef028dbff30cc370201e2aa10ffc76d37ae7e3a5b , build time : Thu, 30 Apr 2026 02:06:23 UTC
  
linux-esx-devel-6.1.169-2.ph5.x86_64.rpm | size : 12M , sha256 : 0d22aec5b0e6aa975ae18d6a1d28b79396a22428c8acaba42f2d43f6a26dbb12 , build time : Thu, 30 Apr 2026 02:06:23 UTC
  
linux-esx-docs-6.1.169-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 33fc78786be00f7c6e31520c7740449bd7b061171a00420f52a5fcc49e5b99c7 , build time : Thu, 30 Apr 2026 02:06:23 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601169002.ph5.x86_64.rpm | size : 232K , sha256 : 829abeff805880d363959b490cad0ecdd9d5ea4c63f004d62b405fdc091ca0f5 , build time : Thu, 30 Apr 2026 02:24:25 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601169002.ph5.x86_64.rpm | size : 12K , sha256 : 3794f611452ca055b262ed70d40463f8a7bc496010f88f1b052e39b49842a140 , build time : Thu, 30 Apr 2026 02:24:25 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601169002.ph5.x86_64.rpm | size : 96K , sha256 : 35a9c0562c79cd66f218ad4ed814dfd4e21d97283a2f0d79991c8a6abac0d437 , build time : Thu, 30 Apr 2026 02:24:19 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601169002.ph5.x86_64.rpm | size : 12K , sha256 : d67deb45c23695e317e965db60119d232c7be344b0969bdd8f3bd795261128d0 , build time : Thu, 30 Apr 2026 02:24:19 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601169002.ph5.x86_64.rpm | size : 456K , sha256 : 5b79bd60c92b137a82a2e784cc81a402528124d8e83484340e463c7f2d2a8311 , build time : Thu, 30 Apr 2026 02:24:30 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601169002.ph5.x86_64.rpm | size : 12K , sha256 : 1a66ce36acce2e4b953060e98c1c4da102c1a8c52711dc7559f208de0f139ec7 , build time : Thu, 30 Apr 2026 02:24:30 UTC
  
cups-2.4.18-1.ph5.x86_64.rpm | size : 5.4M , sha256 : 686cb57addf8152745683d8dfe647fc76ba4c0ab826b584a2a32be2d0dfaac1d , build time : Thu, 30 Apr 2026 02:06:04 UTC
  
cups-devel-2.4.18-1.ph5.x86_64.rpm | size : 48K , sha256 : 190f451d88a16e436536a163086cc66cf67608ff721fe12cf0662cd87f99886a , build time : Thu, 30 Apr 2026 02:06:04 UTC
