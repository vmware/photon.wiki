



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0365
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-03-27
  
Affected Release: 4.0

## Details
  
Updates of ['fribidi', 'gst-plugins-bad', 'c-ares'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
gst-plugins-bad - ['[CVE-2021-3185](https://nvd.nist.gov/vuln/detail/CVE-2021-3185)']

### Important
  
fribidi - ['[CVE-2022-25308](https://nvd.nist.gov/vuln/detail/CVE-2022-25308)']
  
c-ares - ['[CVE-2022-4904](https://nvd.nist.gov/vuln/detail/CVE-2022-4904)']

### Moderate
  
fribidi - ['[CVE-2022-25310](https://nvd.nist.gov/vuln/detail/CVE-2022-25310)', '[CVE-2022-25309](https://nvd.nist.gov/vuln/detail/CVE-2022-25309)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
fribidi-1.0.9-2.ph4.x86_64.rpm | size : 36K , sha256 : a7d3e367fe934a7259017beab3d5c508fa20cfc0aeb6b2e55e66b6fb49562445 , build time : Mon, 27 Mar 2023 15:11:32 UTC
  
fribidi-devel-1.0.9-2.ph4.x86_64.rpm | size : 24K , sha256 : c5849dce19751822864e31059f9af69706c6cbb498b0b2b9741e4874ae8bb907 , build time : Mon, 27 Mar 2023 15:11:32 UTC
  
gst-plugins-bad-1.17.1-2.ph4.x86_64.rpm | size : 456K , sha256 : f7f3f3363f15b32b96af026cc3cf862b365618202e02d59c9584b5fdfd613b1f , build time : Mon, 27 Mar 2023 15:11:55 UTC
  
gst-plugins-bad-devel-1.17.1-2.ph4.x86_64.rpm | size : 1.8M , sha256 : 341785a397013c5dc55012a524f4c0a6182ea4acbfb28d961a3b307031b40991 , build time : Mon, 27 Mar 2023 15:11:55 UTC
  
c-ares-1.19.0-1.ph4.x86_64.rpm | size : 112K , sha256 : 370190743a14f26652b114887d75b25acd2d7a8441fab0292c624b59a5152aa2 , build time : Mon, 27 Mar 2023 15:11:31 UTC
  
c-ares-devel-1.19.0-1.ph4.x86_64.rpm | size : 152K , sha256 : 3e38633a60e3aee1d97bb83efa84b0f9e56d572ebd87385723593c64d61e4653 , build time : Mon, 27 Mar 2023 15:11:31 UTC
