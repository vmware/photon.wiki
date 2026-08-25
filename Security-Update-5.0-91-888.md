



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-91-0888
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2026-06-19
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux - ['[CVE-2026-43083](https://nvd.nist.gov/vuln/detail/CVE-2026-43083)']

### Important
  
linux - ['[CVE-2026-31505](https://nvd.nist.gov/vuln/detail/CVE-2026-31505)', '[CVE-2026-31419](https://nvd.nist.gov/vuln/detail/CVE-2026-31419)', '[CVE-2026-31557](https://nvd.nist.gov/vuln/detail/CVE-2026-31557)', '[CVE-2026-31502](https://nvd.nist.gov/vuln/detail/CVE-2026-31502)', '[CVE-2026-23383](https://nvd.nist.gov/vuln/detail/CVE-2026-23383)']
  
linux-esx - ['[CVE-2026-31505](https://nvd.nist.gov/vuln/detail/CVE-2026-31505)', '[CVE-2026-31419](https://nvd.nist.gov/vuln/detail/CVE-2026-31419)', '[CVE-2026-31557](https://nvd.nist.gov/vuln/detail/CVE-2026-31557)', '[CVE-2026-31502](https://nvd.nist.gov/vuln/detail/CVE-2026-31502)', '[CVE-2026-23383](https://nvd.nist.gov/vuln/detail/CVE-2026-23383)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.1.175-8.ph5.x86_64.rpm | size : 46M , sha256 : d9517c990aa96bb1fe1d5f683eb98a08ce8aacd35560430ba2baddae3f94eb0e , build time : Thu, 18 Jun 2026 22:49:35 UTC
  
linux-devel-6.1.175-8.ph5.x86_64.rpm | size : 13M , sha256 : c4a0aaf796fa0e37e6f2da3e8c741911b2ace3b46e2c521828dea8c542f35353 , build time : Thu, 18 Jun 2026 22:49:35 UTC
  
linux-docs-6.1.175-8.ph5.x86_64.rpm | size : 9.3M , sha256 : f3306abde7eba3cdb70bfab937aed05db1bbe607a6f5f9a714af20a5218e8deb , build time : Thu, 18 Jun 2026 22:49:35 UTC
  
linux-drivers-gpu-6.1.175-8.ph5.x86_64.rpm | size : 5.2M , sha256 : c473330db131762d3390f315529d0dcfa8eca4e7264074a73d205dde7564557b , build time : Thu, 18 Jun 2026 22:49:35 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601175008.ph5.x86_64.rpm | size : 268K , sha256 : 073daac0860ce5db50629fa57bd186ada575d9e4285857b125728026a62adf50 , build time : Thu, 18 Jun 2026 23:41:12 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601175008.ph5.x86_64.rpm | size : 12K , sha256 : 95a838b6549068abf0c044a5cff97e9514cdd8ca01d82be29e3c27c508042c45 , build time : Thu, 18 Jun 2026 23:41:12 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601175008.ph5.x86_64.rpm | size : 108K , sha256 : 69e65cefe9d3a816d20371a0320d1630a355ddcdb4cb4af6692d4b9ef1452c57 , build time : Thu, 18 Jun 2026 23:41:21 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601175008.ph5.x86_64.rpm | size : 12K , sha256 : 865597578c24e444640156bb5a34d7c42ae6ff89ea1bf4eb68b504e1d52610dc , build time : Thu, 18 Jun 2026 23:41:21 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601175008.ph5.x86_64.rpm | size : 528K , sha256 : f13b15014fb186c6236a97d64a0f75f39051f2a9ef880a239cc05733bb7d92ec , build time : Thu, 18 Jun 2026 23:41:29 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601175008.ph5.x86_64.rpm | size : 12K , sha256 : 961e439dc75236b50186af2af0385245eb81dd7573a319c138e52342d902c09f , build time : Thu, 18 Jun 2026 23:41:29 UTC
  
linux-drivers-sound-6.1.175-8.ph5.x86_64.rpm | size : 1016K , sha256 : 5ebf9f6a850d956e660b08d39519ba4cfe73109f7c11822ec3e84fa7db3a4500 , build time : Thu, 18 Jun 2026 22:49:35 UTC
  
linux-esx-6.1.175-9.ph5.x86_64.rpm | size : 17M , sha256 : af68c459fdb80c32e4e8a613302e2921d9122a594e4b2b5123ce1b0208a1e9d7 , build time : Thu, 18 Jun 2026 22:49:28 UTC
  
linux-esx-devel-6.1.175-9.ph5.x86_64.rpm | size : 12M , sha256 : d0f09b0e151df6535ea56541630870ae347001de412945d31ede116b03bc9177 , build time : Thu, 18 Jun 2026 22:49:28 UTC
  
linux-esx-docs-6.1.175-9.ph5.x86_64.rpm | size : 9.3M , sha256 : 02965b71cfe548851baef33ff3080f70a35403203e9de8b05241199b93a945f6 , build time : Thu, 18 Jun 2026 22:49:28 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601175009.ph5.x86_64.rpm | size : 228K , sha256 : 07e9c289f10a3ef39bb968910af48f7cf26d44112df6969b3259eebf07ef886f , build time : Thu, 18 Jun 2026 23:19:19 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175009.ph5.x86_64.rpm | size : 12K , sha256 : d5bcea26fc98b772eea27bb1a7ea42665f69600b3f437c118da20aeed03142b1 , build time : Thu, 18 Jun 2026 23:19:19 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601175009.ph5.x86_64.rpm | size : 96K , sha256 : c125a34bb240cc11d4ae8b8a32ead5fac16bc2212c343bd3f89d293ef50bc34d , build time : Thu, 18 Jun 2026 23:19:30 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175009.ph5.x86_64.rpm | size : 12K , sha256 : 26de5aa960370a1809dfe4fec2159022d45b3694e1fbc1c5c52026b4c42b7d22 , build time : Thu, 18 Jun 2026 23:19:30 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601175009.ph5.x86_64.rpm | size : 456K , sha256 : 18eaed54b974e86b8987cde352ae15e434d417ab3d9dbc4591d51cddaf458841 , build time : Thu, 18 Jun 2026 23:19:25 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175009.ph5.x86_64.rpm | size : 12K , sha256 : 8940257799e78d04910626786c6688bbae2710d39973d92612a818904aafb99a , build time : Thu, 18 Jun 2026 23:19:25 UTC
  
linux-esx-6.1.175-9.ph5.x86_64.rpm | size : 17M , sha256 : af68c459fdb80c32e4e8a613302e2921d9122a594e4b2b5123ce1b0208a1e9d7 , build time : Thu, 18 Jun 2026 22:49:28 UTC
  
linux-esx-devel-6.1.175-9.ph5.x86_64.rpm | size : 12M , sha256 : d0f09b0e151df6535ea56541630870ae347001de412945d31ede116b03bc9177 , build time : Thu, 18 Jun 2026 22:49:28 UTC
  
linux-esx-docs-6.1.175-9.ph5.x86_64.rpm | size : 9.3M , sha256 : 02965b71cfe548851baef33ff3080f70a35403203e9de8b05241199b93a945f6 , build time : Thu, 18 Jun 2026 22:49:28 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601175009.ph5.x86_64.rpm | size : 228K , sha256 : 07e9c289f10a3ef39bb968910af48f7cf26d44112df6969b3259eebf07ef886f , build time : Thu, 18 Jun 2026 23:19:19 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175009.ph5.x86_64.rpm | size : 12K , sha256 : d5bcea26fc98b772eea27bb1a7ea42665f69600b3f437c118da20aeed03142b1 , build time : Thu, 18 Jun 2026 23:19:19 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601175009.ph5.x86_64.rpm | size : 96K , sha256 : c125a34bb240cc11d4ae8b8a32ead5fac16bc2212c343bd3f89d293ef50bc34d , build time : Thu, 18 Jun 2026 23:19:30 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175009.ph5.x86_64.rpm | size : 12K , sha256 : 26de5aa960370a1809dfe4fec2159022d45b3694e1fbc1c5c52026b4c42b7d22 , build time : Thu, 18 Jun 2026 23:19:30 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601175009.ph5.x86_64.rpm | size : 456K , sha256 : 18eaed54b974e86b8987cde352ae15e434d417ab3d9dbc4591d51cddaf458841 , build time : Thu, 18 Jun 2026 23:19:25 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175009.ph5.x86_64.rpm | size : 12K , sha256 : 8940257799e78d04910626786c6688bbae2710d39973d92612a818904aafb99a , build time : Thu, 18 Jun 2026 23:19:25 UTC
