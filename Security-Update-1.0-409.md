



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0409
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2021-07-01
  
Affected Release: 1.0

## Details
  
Updates of ['linux-esx', 'httpd', 'linux', 'NetworkManager'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
httpd - ['[CVE-2021-26691](https://nvd.nist.gov/vuln/detail/CVE-2021-26691)']

### Important
  
httpd - ['[CVE-2020-35452](https://nvd.nist.gov/vuln/detail/CVE-2020-35452)', 
'[CVE-2020-13950](https://nvd.nist.gov/vuln/detail/CVE-2020-13950)', 
'[CVE-2021-26690](https://nvd.nist.gov/vuln/detail/CVE-2021-26690)']

### Moderate
  
linux-esx - ['[CVE-2021-29650](https://nvd.nist.gov/vuln/detail/CVE-2021-29650)']
  
httpd - ['[CVE-2019-17567](https://nvd.nist.gov/vuln/detail/CVE-2019-17567)', 
'[CVE-2021-30641](https://nvd.nist.gov/vuln/detail/CVE-2021-30641)']
  
linux - ['[CVE-2021-38208](https://nvd.nist.gov/vuln/detail/CVE-2021-38208)', 
'[CVE-2020-26558](https://nvd.nist.gov/vuln/detail/CVE-2020-26558)', 
'[CVE-2020-26147](https://nvd.nist.gov/vuln/detail/CVE-2020-26147)', 
'[CVE-2021-29650](https://nvd.nist.gov/vuln/detail/CVE-2021-29650)', 
'[CVE-2020-26139](https://nvd.nist.gov/vuln/detail/CVE-2020-26139)', 
'[CVE-2021-3564](https://nvd.nist.gov/vuln/detail/CVE-2021-3564)', 
'[CVE-2021-0129](https://nvd.nist.gov/vuln/detail/CVE-2021-0129)', 
'[CVE-2021-3573](https://nvd.nist.gov/vuln/detail/CVE-2021-3573)']
  
NetworkManager - ['[CVE-2021-20297](https://nvd.nist.gov/vuln/detail/CVE-2021-20297)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-devel-4.4.273-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
c938d3edbe104a4885d91533544fe3aa9d0afd1c0d0ada0f1acedaafce8dd8fe , build time : Thu, 01 Jul 2021 03:14:37 UTC
  
linux-esx-docs-4.4.273-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
d6eace03adaa1bc169cfc1e3c97f3f693c80b78de2978a2823395df4335118c9 , build time : Thu, 01 Jul 2021 03:14:37 UTC
  
linux-esx-4.4.273-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
85dea7c6f0809defd789f04d0b40877af7afd3f035587f0e467045badb7a58d4 , build time : Thu, 01 Jul 2021 04:05:30 UTC
  
httpd-devel-2.4.48-1.ph1.x86_64.rpm | size : 200K , sha256 : 
c7b932cf4e6308673718d302e1d41133c0840fd85341e311ecce8aea7203bca0 , build time : Thu, 01 Jul 2021 03:04:38 UTC
  
httpd-tools-2.4.48-1.ph1.x86_64.rpm | size : 20K , sha256 : 
b050e82e534ae42b519be38d723efa08b4c469659eeb18936eac074bb3b0b3ff , build time : Thu, 01 Jul 2021 03:04:38 UTC
  
httpd-docs-2.4.48-1.ph1.x86_64.rpm | size : 5.4M , sha256 : 
5fc7e03e37c492e29303b91ba56ed342d3a11e87a56af68ce8a587f2bbdfe7ca , build time : Thu, 01 Jul 2021 03:04:38 UTC
  
httpd-2.4.48-1.ph1.x86_64.rpm | size : 1.8M , sha256 : 24d646d1e020eb3cb4f9c3bafa4b05078648b2a345411720b0e8e786a6c0fed5 
, build time : Thu, 01 Jul 2021 03:04:38 UTC
  
httpd-devel-2.4.48-1.ph1.x86_64.rpm | size : 200K , sha256 : 
c7b932cf4e6308673718d302e1d41133c0840fd85341e311ecce8aea7203bca0 , build time : Thu, 01 Jul 2021 03:04:38 UTC
  
httpd-tools-2.4.48-1.ph1.x86_64.rpm | size : 20K , sha256 : 
b050e82e534ae42b519be38d723efa08b4c469659eeb18936eac074bb3b0b3ff , build time : Thu, 01 Jul 2021 03:04:38 UTC
  
httpd-docs-2.4.48-1.ph1.x86_64.rpm | size : 5.4M , sha256 : 
5fc7e03e37c492e29303b91ba56ed342d3a11e87a56af68ce8a587f2bbdfe7ca , build time : Thu, 01 Jul 2021 03:04:38 UTC
  
httpd-2.4.48-1.ph1.x86_64.rpm | size : 1.8M , sha256 : 24d646d1e020eb3cb4f9c3bafa4b05078648b2a345411720b0e8e786a6c0fed5 
, build time : Thu, 01 Jul 2021 03:04:38 UTC
  
httpd-devel-2.4.48-1.ph1.x86_64.rpm | size : 200K , sha256 : 
c7b932cf4e6308673718d302e1d41133c0840fd85341e311ecce8aea7203bca0 , build time : Thu, 01 Jul 2021 03:04:38 UTC
  
httpd-tools-2.4.48-1.ph1.x86_64.rpm | size : 20K , sha256 : 
b050e82e534ae42b519be38d723efa08b4c469659eeb18936eac074bb3b0b3ff , build time : Thu, 01 Jul 2021 03:04:38 UTC
  
httpd-docs-2.4.48-1.ph1.x86_64.rpm | size : 5.4M , sha256 : 
5fc7e03e37c492e29303b91ba56ed342d3a11e87a56af68ce8a587f2bbdfe7ca , build time : Thu, 01 Jul 2021 03:04:38 UTC
  
httpd-2.4.48-1.ph1.x86_64.rpm | size : 1.8M , sha256 : 24d646d1e020eb3cb4f9c3bafa4b05078648b2a345411720b0e8e786a6c0fed5 
, build time : Thu, 01 Jul 2021 03:04:38 UTC
  
linux-tools-4.4.273-1.ph1.x86_64.rpm | size : 836K , sha256 : 
24b904d4cbf28547ae4756125090c2d0e4e01a1ee5082ffb3a152872a1155944 , build time : Thu, 01 Jul 2021 03:19:15 UTC
  
linux-drivers-gpu-4.4.273-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
e2a1fee99df80d69e1d356c0b79be4843ab3b133240a56815916adf0286ea166 , build time : Thu, 01 Jul 2021 03:19:15 UTC
  
linux-sound-4.4.273-1.ph1.x86_64.rpm | size : 268K , sha256 : 
ad4d54b8cf5d77bcadb0f3640deb0a07526654e763e588ab617308af0fe3f86e , build time : Thu, 01 Jul 2021 03:19:15 UTC
  
linux-docs-4.4.273-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
059c9a1d8da7683e13bd78582592d3af1afc53533258213f280bb07a1ea040de , build time : Thu, 01 Jul 2021 03:19:15 UTC
  
linux-esx-devel-4.4.273-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
c938d3edbe104a4885d91533544fe3aa9d0afd1c0d0ada0f1acedaafce8dd8fe , build time : Thu, 01 Jul 2021 03:14:37 UTC
  
linux-esx-docs-4.4.273-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
d6eace03adaa1bc169cfc1e3c97f3f693c80b78de2978a2823395df4335118c9 , build time : Thu, 01 Jul 2021 03:14:37 UTC
  
linux-dev-4.4.273-1.ph1.x86_64.rpm | size : 10M , sha256 : 
e50ea5c7d785306de2a5664a4f8164111bbdad859cb1940394e00fecc66e44b4 , build time : Thu, 01 Jul 2021 03:19:15 UTC
  
linux-api-headers-4.4.273-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
63072b8602c4f78e218175f004278a35dc0e51c4cb0ce535a5b0e8da7e74f15a , build time : Thu, 01 Jul 2021 02:56:30 UTC
  
linux-oprofile-4.4.273-1.ph1.x86_64.rpm | size : 52K , sha256 : 
337c4d36adc758a6e92660ff1195815f321b6d14b6a8a6805ffc2404308947fc , build time : Thu, 01 Jul 2021 03:19:15 UTC
  
linux-4.4.273-1.ph1.x86_64.rpm | size : 19M , sha256 : e43d6c8fe6a60629fc4dd5fe36fe5b7b2156b12da1ebcc2702235237f0d4b0e6 
, build time : Thu, 01 Jul 2021 04:05:54 UTC
  
linux-esx-4.4.273-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
85dea7c6f0809defd789f04d0b40877af7afd3f035587f0e467045badb7a58d4 , build time : Thu, 01 Jul 2021 04:05:30 UTC
  
NetworkManager-devel-1.22.10-2.ph1.x86_64.rpm | size : 104K , sha256 : 
cd517097e44e11cedd6579a3408274f288d37edeee2097bb3d404d9896baa283 , build time : Thu, 01 Jul 2021 03:02:48 UTC
  
NetworkManager-1.22.10-2.ph1.x86_64.rpm | size : 6.1M , sha256 : 
4206ed898efd431a365dc52617b59f0c1a1e6e2d5f2f977db891c580df59a354 , build time : Thu, 01 Jul 2021 03:02:48 UTC
