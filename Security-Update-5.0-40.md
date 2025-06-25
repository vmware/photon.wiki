



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-0040
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-06-28
  
Affected Release: 5.0

## Details
  
Updates of ['glibc', 'ntp'] packages of Photon OS have been released.
## Affected Packages

### Important
  
glibc - ['[CVE-2022-39046](https://nvd.nist.gov/vuln/detail/CVE-2022-39046)']

### Moderate
  
ntp - ['[CVE-2023-26554](https://nvd.nist.gov/vuln/detail/CVE-2023-26554)', '[CVE-2023-26553](https://nvd.nist.gov/vuln/detail/CVE-2023-26553)', '[CVE-2023-26552](https://nvd.nist.gov/vuln/detail/CVE-2023-26552)', '[CVE-2023-26551](https://nvd.nist.gov/vuln/detail/CVE-2023-26551)', '[CVE-2023-26555](https://nvd.nist.gov/vuln/detail/CVE-2023-26555)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
glibc-2.36-6.ph5.x86_64.rpm | size : 1.9M , sha256 : 571c6c186b384614364858188dd6b1fca8ef2f634c878096aa5c877d85bdeeee , build time : Wed, 28 Jun 2023 18:18:57 UTC
  
glibc-devel-2.36-6.ph5.x86_64.rpm | size : 2.0M , sha256 : 595d70b21958c126b6af8a94e9da18406c12df08d99c71f340e4ee89fa73e7e9 , build time : Wed, 28 Jun 2023 18:18:57 UTC
  
glibc-i18n-2.36-6.ph5.x86_64.rpm | size : 3.3M , sha256 : be296464b2326a0455365ae20d17f41ca9466f72a5147f721dbf198994f2e99d , build time : Wed, 28 Jun 2023 18:18:57 UTC
  
glibc-iconv-2.36-6.ph5.x86_64.rpm | size : 1.6M , sha256 : b3cf3dbc89556efbd836155fbfa42c7ccbf96c8c39e95234034657923a14f938 , build time : Wed, 28 Jun 2023 18:18:57 UTC
  
glibc-lang-2.36-6.ph5.x86_64.rpm | size : 708K , sha256 : 156470577d9d45f2877dd4f91191a138df8c31407b01f5bc16bdbd8900bcac9d , build time : Wed, 28 Jun 2023 18:18:57 UTC
  
glibc-libs-2.36-6.ph5.x86_64.rpm | size : 1.7M , sha256 : 0bfe49b077d5c0eeed9b7139ea397758458fe0753544f115157e23ca9113b139 , build time : Wed, 28 Jun 2023 18:18:57 UTC
  
glibc-nscd-2.36-6.ph5.x86_64.rpm | size : 80K , sha256 : 8b7f574c01887eee49922eedb1c551508cd71d204ca7f6f34151db24c193c3f8 , build time : Wed, 28 Jun 2023 18:18:57 UTC
  
glibc-tools-2.36-6.ph5.x86_64.rpm | size : 348K , sha256 : 32054b51e4748eb25769bd5a2814a2966e40f20ee6c1122bbf63fd6fb7885afd , build time : Wed, 28 Jun 2023 18:18:57 UTC
  
ntp-4.2.8p17-1.ph5.x86_64.rpm | size : 2.0M , sha256 : ab9f131b9c27adb77cc2a2725255c7a21fade5d18394c424d3d2fe8a2cdabcaa , build time : Wed, 28 Jun 2023 18:23:02 UTC
  
ntp-perl-4.2.8p17-1.ph5.x86_64.rpm | size : 28K , sha256 : ef37fc9bbef62f673fec9779ed561fca6808342c53fd50eda95e3e4211562758 , build time : Wed, 28 Jun 2023 18:23:02 UTC
