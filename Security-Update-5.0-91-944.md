



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-0944

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-08-06

Affected Release: 5.0-91

## Details

Updates of ['linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux-esx - ['[CVE-2025-68745](https://nvd.nist.gov/vuln/detail/CVE-2025-68745)']

linux - ['[CVE-2025-68745](https://nvd.nist.gov/vuln/detail/CVE-2025-68745)']

### Important

linux-esx - ['[CVE-2026-64077](https://nvd.nist.gov/vuln/detail/CVE-2026-64077)', '[CVE-2026-64076](https://nvd.nist.gov/vuln/detail/CVE-2026-64076)', '[CVE-2025-40158](https://nvd.nist.gov/vuln/detail/CVE-2025-40158)']

linux - ['[CVE-2026-64077](https://nvd.nist.gov/vuln/detail/CVE-2026-64077)', '[CVE-2026-64076](https://nvd.nist.gov/vuln/detail/CVE-2026-64076)', '[CVE-2025-40158](https://nvd.nist.gov/vuln/detail/CVE-2025-40158)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-esx-6.12.96-7.ph5.x86_64.rpm | size : 19M , sha256 : 64bf450845de42952484f7eb183ebd1ebe5954054f82991284aaea05266b264d , build time : Wed, 05 Aug 2026 21:58:56 UTC

linux-esx-devel-6.12.96-7.ph5.x86_64.rpm | size : 13M , sha256 : 40071c503391ce9609fc304b3d99e0772a0be69f5d5fcd7061359f6f7ce8c145 , build time : Wed, 05 Aug 2026 21:58:56 UTC

linux-esx-docs-6.12.96-7.ph5.x86_64.rpm | size : 11M , sha256 : 8fcb274d8555f0fbb07e63637b6d1abf737ff0cdf774dd71c2f7546016ea3352 , build time : Wed, 05 Aug 2026 21:58:56 UTC

linux-esx-drivers-intel-i40e-2.28.10-1.0612096007.ph5.x86_64.rpm | size : 228K , sha256 : 1943504e3444546a2ed404f6a4baaf2833b5d8b114f9dd33e2f27b054eb0fd40 , build time : Wed, 05 Aug 2026 22:28:31 UTC

linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612096007.ph5.x86_64.rpm | size : 40K , sha256 : de63b99c30a6129196e0cb0069e5a7fec52ca42bdf435625886e2ebe76bd436d , build time : Wed, 05 Aug 2026 22:28:31 UTC

linux-esx-drivers-intel-iavf-4.13.16-1.0612096007.ph5.x86_64.rpm | size : 100K , sha256 : ac1e4a4d3eb3da61f21400b96f1ffe57764615cbdbd0cc54c25456d57fb393f4 , build time : Wed, 05 Aug 2026 22:28:41 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612096007.ph5.x86_64.rpm | size : 20K , sha256 : 8e0aef7015f79cc1488063cb9978d58be06fde22d16fe9ed4fe2d4eaa11498bf , build time : Wed, 05 Aug 2026 22:28:41 UTC

linux-esx-drivers-intel-ice-2.3.10-1.0612096007.ph5.x86_64.rpm | size : 476K , sha256 : ffed39c43770c812943b4f8b6eb799580e06bcd5ab54c4ce94269f6b02005a7f , build time : Wed, 05 Aug 2026 22:28:37 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-1.0612096007.ph5.x86_64.rpm | size : 52K , sha256 : ec8be5454e2ff722fc798dafdefee3d5f207ce467b273448ad4fbb4d7e9a5919 , build time : Wed, 05 Aug 2026 22:28:37 UTC

linux-6.12.96-7.ph5.x86_64.rpm | size : 52M , sha256 : 1c0e2b268659b044d07a7969afb61aa7b0caea2bb1264547ca7d5a345612f897 , build time : Wed, 05 Aug 2026 21:58:55 UTC

linux-devel-6.12.96-7.ph5.x86_64.rpm | size : 14M , sha256 : 531e4fea80625483c48ac26412cedd20ab0c32659223042b61075b50b2ca839c , build time : Wed, 05 Aug 2026 21:58:55 UTC

linux-docs-6.12.96-7.ph5.x86_64.rpm | size : 11M , sha256 : e80464290d5b94c42516ef46a138f6bb952c6ce38473699fe00b7cdc6d2c33f2 , build time : Wed, 05 Aug 2026 21:58:55 UTC

linux-drivers-gpu-6.12.96-7.ph5.x86_64.rpm | size : 7.9M , sha256 : 0164a913e4bda56e12924da07b7b27754d50f53f9f0e197d48cda10e58145e87 , build time : Wed, 05 Aug 2026 21:58:55 UTC

linux-drivers-intel-i40e-2.28.10-1.0612096007.ph5.x86_64.rpm | size : 288K , sha256 : a55d8691311f6bcd2d932eff5d447abba84d34da938a45ce254748ea56a6ff92 , build time : Wed, 05 Aug 2026 22:51:45 UTC

linux-drivers-intel-i40e-docs-2.28.10-1.0612096007.ph5.x86_64.rpm | size : 40K , sha256 : 0ba3b2add92fe6a540a79790f8fcbeeb7ce9bcadfb8836994a5ddb9d294daf78 , build time : Wed, 05 Aug 2026 22:51:45 UTC

linux-drivers-intel-iavf-4.13.16-1.0612096007.ph5.x86_64.rpm | size : 120K , sha256 : cc41f6908f52b97d061cb1a6e953161ab15bcb31ca9675da9b6586f56e5f6e75 , build time : Wed, 05 Aug 2026 22:51:35 UTC

linux-drivers-intel-iavf-docs-4.13.16-1.0612096007.ph5.x86_64.rpm | size : 20K , sha256 : 232e472e46a68bca27291574e8e98b46bb26724e8daa014c0577477d9b6178fa , build time : Wed, 05 Aug 2026 22:51:35 UTC

linux-drivers-intel-ice-2.3.10-1.0612096007.ph5.x86_64.rpm | size : 592K , sha256 : a1ab13314e904b7c4a62fdc5698a4123da1d6b4cdce64fda9ff5b0bd99ab8cb8 , build time : Wed, 05 Aug 2026 22:51:53 UTC

linux-drivers-intel-ice-docs-2.3.10-1.0612096007.ph5.x86_64.rpm | size : 52K , sha256 : 4f47cb45d5fe4b13ddd57b789b9a83e4847251981115632fbf544431e160bad5 , build time : Wed, 05 Aug 2026 22:51:53 UTC

linux-drivers-sound-6.12.96-7.ph5.x86_64.rpm | size : 972K , sha256 : afb8039eab008d40d81551a6defbcb65b3420d505d6ad4a2e18109d4f23aa99f , build time : Wed, 05 Aug 2026 21:58:55 UTC

linux-esx-6.12.96-7.ph5.x86_64.rpm | size : 19M , sha256 : 64bf450845de42952484f7eb183ebd1ebe5954054f82991284aaea05266b264d , build time : Wed, 05 Aug 2026 21:58:56 UTC

linux-esx-devel-6.12.96-7.ph5.x86_64.rpm | size : 13M , sha256 : 40071c503391ce9609fc304b3d99e0772a0be69f5d5fcd7061359f6f7ce8c145 , build time : Wed, 05 Aug 2026 21:58:56 UTC

linux-esx-docs-6.12.96-7.ph5.x86_64.rpm | size : 11M , sha256 : 8fcb274d8555f0fbb07e63637b6d1abf737ff0cdf774dd71c2f7546016ea3352 , build time : Wed, 05 Aug 2026 21:58:56 UTC

linux-esx-drivers-intel-i40e-2.28.10-1.0612096007.ph5.x86_64.rpm | size : 228K , sha256 : 1943504e3444546a2ed404f6a4baaf2833b5d8b114f9dd33e2f27b054eb0fd40 , build time : Wed, 05 Aug 2026 22:28:31 UTC

linux-esx-drivers-intel-i40e-docs-2.28.10-1.0612096007.ph5.x86_64.rpm | size : 40K , sha256 : de63b99c30a6129196e0cb0069e5a7fec52ca42bdf435625886e2ebe76bd436d , build time : Wed, 05 Aug 2026 22:28:31 UTC

linux-esx-drivers-intel-iavf-4.13.16-1.0612096007.ph5.x86_64.rpm | size : 100K , sha256 : ac1e4a4d3eb3da61f21400b96f1ffe57764615cbdbd0cc54c25456d57fb393f4 , build time : Wed, 05 Aug 2026 22:28:41 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612096007.ph5.x86_64.rpm | size : 20K , sha256 : 8e0aef7015f79cc1488063cb9978d58be06fde22d16fe9ed4fe2d4eaa11498bf , build time : Wed, 05 Aug 2026 22:28:41 UTC

linux-esx-drivers-intel-ice-2.3.10-1.0612096007.ph5.x86_64.rpm | size : 476K , sha256 : ffed39c43770c812943b4f8b6eb799580e06bcd5ab54c4ce94269f6b02005a7f , build time : Wed, 05 Aug 2026 22:28:37 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-1.0612096007.ph5.x86_64.rpm | size : 52K , sha256 : ec8be5454e2ff722fc798dafdefee3d5f207ce467b273448ad4fbb4d7e9a5919 , build time : Wed, 05 Aug 2026 22:28:37 UTC

linux-python3-perf-6.12.96-7.ph5.x86_64.rpm | size : 1.7M , sha256 : 3caafd3435888f36eb39d7b7fb19e43d0acddf3ff62fa303863404eb666be3eb , build time : Wed, 05 Aug 2026 21:58:55 UTC

linux-tools-6.12.96-7.ph5.x86_64.rpm | size : 2.4M , sha256 : 6c6e758f7194a71b6ccf8adebbb80550e09ac3731e20f5aac5d7bc1bed872d2d , build time : Wed, 05 Aug 2026 21:58:55 UTC
