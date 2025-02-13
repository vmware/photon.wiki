



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0238
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-08-26
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'postgresql10', 'postgresql', 'linux-secure', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2022-33741](https://nvd.nist.gov/vuln/detail/CVE-2022-33741)', '[CVE-2022-33742](https://nvd.nist.gov/vuln/detail/CVE-2022-33742)', '[CVE-2022-34918](https://nvd.nist.gov/vuln/detail/CVE-2022-34918)', '[CVE-2022-2327](https://nvd.nist.gov/vuln/detail/CVE-2022-2327)', '[CVE-2022-26365](https://nvd.nist.gov/vuln/detail/CVE-2022-26365)', '[CVE-2022-33743](https://nvd.nist.gov/vuln/detail/CVE-2022-33743)', '[CVE-2022-1012](https://nvd.nist.gov/vuln/detail/CVE-2022-1012)', '[CVE-2022-33740](https://nvd.nist.gov/vuln/detail/CVE-2022-33740)']
  
postgresql10 - ['[CVE-2022-2625](https://nvd.nist.gov/vuln/detail/CVE-2022-2625)']
  
postgresql - ['[CVE-2022-2625](https://nvd.nist.gov/vuln/detail/CVE-2022-2625)']
  
linux-secure - ['[CVE-2022-33741](https://nvd.nist.gov/vuln/detail/CVE-2022-33741)', '[CVE-2022-33742](https://nvd.nist.gov/vuln/detail/CVE-2022-33742)', '[CVE-2022-34918](https://nvd.nist.gov/vuln/detail/CVE-2022-34918)', '[CVE-2022-2327](https://nvd.nist.gov/vuln/detail/CVE-2022-2327)', '[CVE-2022-26365](https://nvd.nist.gov/vuln/detail/CVE-2022-26365)', '[CVE-2022-33743](https://nvd.nist.gov/vuln/detail/CVE-2022-33743)', '[CVE-2022-1012](https://nvd.nist.gov/vuln/detail/CVE-2022-1012)', '[CVE-2022-33740](https://nvd.nist.gov/vuln/detail/CVE-2022-33740)']
  
linux-aws - ['[CVE-2022-33741](https://nvd.nist.gov/vuln/detail/CVE-2022-33741)', '[CVE-2022-33742](https://nvd.nist.gov/vuln/detail/CVE-2022-33742)', '[CVE-2022-34918](https://nvd.nist.gov/vuln/detail/CVE-2022-34918)', '[CVE-2022-2327](https://nvd.nist.gov/vuln/detail/CVE-2022-2327)', '[CVE-2022-26365](https://nvd.nist.gov/vuln/detail/CVE-2022-26365)', '[CVE-2022-33743](https://nvd.nist.gov/vuln/detail/CVE-2022-33743)', '[CVE-2022-1012](https://nvd.nist.gov/vuln/detail/CVE-2022-1012)', '[CVE-2022-33740](https://nvd.nist.gov/vuln/detail/CVE-2022-33740)']

### Moderate
  
linux-rt - ['[CVE-2022-2078](https://nvd.nist.gov/vuln/detail/CVE-2022-2078)', '[CVE-2022-1789](https://nvd.nist.gov/vuln/detail/CVE-2022-1789)', '[CVE-2021-33656](https://nvd.nist.gov/vuln/detail/CVE-2021-33656)', '[CVE-2022-1852](https://nvd.nist.gov/vuln/detail/CVE-2022-1852)', '[CVE-2022-33744](https://nvd.nist.gov/vuln/detail/CVE-2022-33744)', '[CVE-2022-1508](https://nvd.nist.gov/vuln/detail/CVE-2022-1508)']
  
linux-secure - ['[CVE-2022-2078](https://nvd.nist.gov/vuln/detail/CVE-2022-2078)', '[CVE-2022-1789](https://nvd.nist.gov/vuln/detail/CVE-2022-1789)', '[CVE-2021-33656](https://nvd.nist.gov/vuln/detail/CVE-2021-33656)', '[CVE-2022-1852](https://nvd.nist.gov/vuln/detail/CVE-2022-1852)', '[CVE-2022-33744](https://nvd.nist.gov/vuln/detail/CVE-2022-33744)', '[CVE-2022-1508](https://nvd.nist.gov/vuln/detail/CVE-2022-1508)']
  
linux-aws - ['[CVE-2022-2078](https://nvd.nist.gov/vuln/detail/CVE-2022-2078)', '[CVE-2022-1789](https://nvd.nist.gov/vuln/detail/CVE-2022-1789)', '[CVE-2021-33656](https://nvd.nist.gov/vuln/detail/CVE-2021-33656)', '[CVE-2022-1852](https://nvd.nist.gov/vuln/detail/CVE-2022-1852)', '[CVE-2022-33744](https://nvd.nist.gov/vuln/detail/CVE-2022-33744)', '[CVE-2022-1508](https://nvd.nist.gov/vuln/detail/CVE-2022-1508)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.132-2.ph4.x86_64.rpm | size : 29M , sha256 : b66ab3919b0478f7ed53a5c83aa6c40cdac0e44a314eba23d4d43d86fc6db079 , build time : Fri, 26 Aug 2022 05:09:06 UTC
  
linux-rt-devel-5.10.132-2.ph4.x86_64.rpm | size : 12M , sha256 : 92820704c0f346339f497cb9bf75efb9b475bb26c5aa446edcfa0554050b5ad3 , build time : Fri, 26 Aug 2022 03:10:15 UTC
  
linux-rt-docs-5.10.132-2.ph4.x86_64.rpm | size : 7.8M , sha256 : f2931e1648843495e050a7f4a8642e4cb1991dc8b1a277197376d0fef855559f , build time : Fri, 26 Aug 2022 03:10:15 UTC
  
postgresql10-10.22-1.ph4.x86_64.rpm | size : 4.6M , sha256 : c9cb6fb225679375e45a353b47053620c558719190cf76293a5a47b51d150594 , build time : Fri, 26 Aug 2022 03:26:17 UTC
  
postgresql10-devel-10.22-1.ph4.x86_64.rpm | size : 1.1M , sha256 : 6e55035a7f8a94441252265dc851e41e5b6bbde7f6e6eb200813b330b82c35b9 , build time : Fri, 26 Aug 2022 03:26:17 UTC
  
postgresql10-libs-10.22-1.ph4.x86_64.rpm | size : 812K , sha256 : 4b496986e05a51e494bd3901de87dd2e46a2914abf39f8fecb0ada2e7de97c2e , build time : Fri, 26 Aug 2022 03:26:17 UTC
  
postgresql-14.5-1.ph4.x86_64.rpm | size : 5.1M , sha256 : 5e75e05c5e5827b97be0a86b3e0440b3acfffe5a88ee713eaabf08fd3b0b23e3 , build time : Fri, 26 Aug 2022 03:10:02 UTC
  
postgresql-devel-14.5-1.ph4.x86_64.rpm | size : 1.3M , sha256 : 138332ad02eecdf281a890f0afd5b42ea81a02d48161db1e30759ae43e665303 , build time : Fri, 26 Aug 2022 03:10:02 UTC
  
postgresql-libs-14.5-1.ph4.x86_64.rpm | size : 868K , sha256 : 33b9d0a583d6a61498e6dcb45b83ffeca3eb54544a1134048aaab031dea11d78 , build time : Fri, 26 Aug 2022 03:10:02 UTC
  
linux-secure-5.10.132-1.ph4.x86_64.rpm | size : 26M , sha256 : 28298daa883614d8736772c71f8e833941a8692815b13c241eb3ba602fba64b9 , build time : Fri, 26 Aug 2022 05:09:58 UTC
  
linux-secure-devel-5.10.132-1.ph4.x86_64.rpm | size : 12M , sha256 : e3734f0e9d9cd3bbcf2648493a5a345547a47e53e27d53f3cf20a60e43df13b5 , build time : Fri, 26 Aug 2022 03:09:44 UTC
  
linux-secure-docs-5.10.132-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 1a642dbd2775c347c7b77254620a90051401a280e3c6797fea15bf85e58916a8 , build time : Fri, 26 Aug 2022 03:09:44 UTC
  
linux-aws-5.10.132-1.ph4.x86_64.rpm | size : 23M , sha256 : f2ff079fc1ea21beb9c033ce227b6d32c3da8f65e45f66007e9c08baac8070b7 , build time : Fri, 26 Aug 2022 03:10:04 UTC
  
linux-aws-devel-5.10.132-1.ph4.x86_64.rpm | size : 12M , sha256 : 6fa1de0fe874c9d8b1b1011abf67be01cb3200a36d08a1075ba091b2dd1450c9 , build time : Fri, 26 Aug 2022 03:10:04 UTC
  
linux-aws-docs-5.10.132-1.ph4.x86_64.rpm | size : 7.8M , sha256 : f842efdbb4109f6e24ce9632d2063f20472f1ce60cf55cbebe837b5d7809e5d5 , build time : Fri, 26 Aug 2022 03:10:04 UTC
  
linux-aws-drivers-gpu-5.10.132-1.ph4.x86_64.rpm | size : 2.2M , sha256 : ed40d40870e1d5634ee65418adf91f91ab8657ae9bdd55cb5040cfc214e29d9b , build time : Fri, 26 Aug 2022 03:10:04 UTC
  
linux-aws-oprofile-5.10.132-1.ph4.x86_64.rpm | size : 44K , sha256 : 0a159b5df9c48cfebb4b6dd2b15808f89c3a182e4046c54dba43e2ae39530382 , build time : Fri, 26 Aug 2022 03:10:04 UTC
  
linux-aws-sound-5.10.132-1.ph4.x86_64.rpm | size : 256K , sha256 : fdc6a0e934f11a837b5cc981565453dc790e780a99016ca84bd0832469fb88f1 , build time : Fri, 26 Aug 2022 03:10:04 UTC
