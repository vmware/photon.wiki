



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-91-0424
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2024-12-12
  
Affected Release: 5.0-91

## Details
  
Updates of ['libtar', 'libksba', 'unzip', 'patch', 'util-linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
libksba - ['[CVE-2022-3515](https://nvd.nist.gov/vuln/detail/CVE-2022-3515)']

### Important
  
patch - ['[CVE-2018-6952](https://nvd.nist.gov/vuln/detail/CVE-2018-6952)', '[CVE-2018-20969](https://nvd.nist.gov/vuln/detail/CVE-2018-20969)', '[CVE-2018-6951](https://nvd.nist.gov/vuln/detail/CVE-2018-6951)', '[CVE-2019-13638](https://nvd.nist.gov/vuln/detail/CVE-2019-13638)', '[CVE-2018-1000156](https://nvd.nist.gov/vuln/detail/CVE-2018-1000156)']

### Moderate
  
unzip - ['[CVE-2014-9913](https://nvd.nist.gov/vuln/detail/CVE-2014-9913)', '[CVE-2016-9844](https://nvd.nist.gov/vuln/detail/CVE-2016-9844)', '[CVE-2014-9636](https://nvd.nist.gov/vuln/detail/CVE-2014-9636)', '[CVE-2015-7696](https://nvd.nist.gov/vuln/detail/CVE-2015-7696)', '[CVE-2015-7697](https://nvd.nist.gov/vuln/detail/CVE-2015-7697)']
  
util-linux - ['[CVE-2022-0563](https://nvd.nist.gov/vuln/detail/CVE-2022-0563)']

### Low
  
libtar - ['[CVE-2013-4420](https://nvd.nist.gov/vuln/detail/CVE-2013-4420)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
libtar-1.2.20-8.ph5.x86_64.rpm | size : 32K , sha256 : b6e4adba1a46c674e35ac4c922363a5d6515f5263f3c91617b8d81a2feb5faeb , build time : Thu, 12 Dec 2024 05:59:57 UTC
  
libtar-devel-1.2.20-8.ph5.x86_64.rpm | size : 36K , sha256 : defa5d85700526c387ca8fe162223ef6f9d0c23ba2b76ba7af8a5603618f6bf2 , build time : Thu, 12 Dec 2024 05:59:57 UTC
  
libksba-1.6.3-2.ph5.x86_64.rpm | size : 124K , sha256 : a7f6468c382ba1107285be3799209c239629cb3cef4b586040bc36be566d5306 , build time : Thu, 12 Dec 2024 05:52:58 UTC
  
libksba-devel-1.6.3-2.ph5.x86_64.rpm | size : 44K , sha256 : a77109a3c5a51e6592830dc79d4b80be57c0d3ca636da7ae8500f2592f2c05a3 , build time : Thu, 12 Dec 2024 05:52:58 UTC
  
unzip-6.0-18.ph5.x86_64.rpm | size : 108K , sha256 : cb9ade4edb5524532c0a6f6dcd002da561e3c8eca635c7f1dfcf9995efec4355 , build time : Thu, 12 Dec 2024 05:50:59 UTC
  
patch-2.7.6-8.ph5.x86_64.rpm | size : 112K , sha256 : cb7c3f9813413f0b6aca2f9b58514ef63439654878f63955cd1c871825f43492 , build time : Thu, 12 Dec 2024 05:37:40 UTC
  
util-linux-2.38-6.ph5.x86_64.rpm | size : 1.7M , sha256 : ca4e5973a1e56a5d899f455bd4247998a513cd9f00e629ed4afa81fe6e7646fd , build time : Thu, 12 Dec 2024 05:34:39 UTC
  
util-linux-devel-2.38-6.ph5.x86_64.rpm | size : 48K , sha256 : 7f5119c24bd5e9966697a1e6596d1934a9e2a3c54088d9dca54801d95fcda2c9 , build time : Thu, 12 Dec 2024 05:34:39 UTC
  
util-linux-lang-2.38-6.ph5.x86_64.rpm | size : 1.3M , sha256 : 592931c9111833a51fb7c75d017b91b3968058f64f2a4c5be3e3c4aba29944c6 , build time : Thu, 12 Dec 2024 05:34:39 UTC
  
util-linux-libs-2.38-6.ph5.x86_64.rpm | size : 280K , sha256 : e354d185e769d407b017e811dc7af171d85487b12318be1891980058b6f62a8e , build time : Thu, 12 Dec 2024 05:34:39 UTC
