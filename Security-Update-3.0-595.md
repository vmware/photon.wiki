



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0595
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-06-11
  
Affected Release: 3.0

## Details
  
Updates of ['linux-secure', 'ImageMagick', 'openssl'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
ImageMagick - ['[CVE-2023-34152](https://nvd.nist.gov/vuln/detail/CVE-2023-34152)']

### Important
  
linux-secure - ['[CVE-2023-28466](https://nvd.nist.gov/vuln/detail/CVE-2023-28466)']
  
ImageMagick - ['[CVE-2023-34153](https://nvd.nist.gov/vuln/detail/CVE-2023-34153)']
  
openssl - ['[CVE-2023-0464](https://nvd.nist.gov/vuln/detail/CVE-2023-0464)']

### Moderate
  
ImageMagick - ['[CVE-2023-34151](https://nvd.nist.gov/vuln/detail/CVE-2023-34151)']
  
openssl - ['[CVE-2023-2650](https://nvd.nist.gov/vuln/detail/CVE-2023-2650)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-secure-4.19.283-3.ph3.x86_64.rpm | size : 24M , sha256 : 3607ac9f8e9571ed23252d94d9267bc20ce4005944e42edbafb92992ffae25e9 , build time : Sun, 11 Jun 2023 03:15:47 UTC
  
linux-secure-devel-4.19.283-3.ph3.x86_64.rpm | size : 13M , sha256 : ed2f16a5e02d9a603bc2a5d28b48cdd56b86f22a19a1b2bc6b654538e8d4d8fa , build time : Sun, 11 Jun 2023 02:47:25 UTC
  
linux-secure-docs-4.19.283-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 660193ad9278b56a10f0809ea21a6a6e430a8124c1222ced94cba1d5e40c9987 , build time : Sun, 11 Jun 2023 02:47:25 UTC
  
linux-secure-hmacgen-4.19.283-3.ph3.x86_64.rpm | size : 36K , sha256 : a79ac32952e037754941a02dd74196504da49ef24d8395620330439f52654e4a , build time : Sun, 11 Jun 2023 02:47:25 UTC
  
linux-secure-lkcm-4.19.283-3.ph3.x86_64.rpm | size : 40K , sha256 : 3ab34c1a0e82466a92654652c45cddc1521a088f8d59fe676329817ea93da783 , build time : Sun, 11 Jun 2023 02:47:25 UTC
  
ImageMagick-7.1.1.11-1.ph3.x86_64.rpm | size : 60K , sha256 : c89b585f68c5f4b31f3c0bca3db0c4d00b17fd25bcf8fa38020fa817b6cf2935 , build time : Sun, 11 Jun 2023 02:30:47 UTC
  
ImageMagick-c++-7.1.1.11-1.ph3.x86_64.rpm | size : 200K , sha256 : 876b2eea34c92be5ba0e22eff1aa4ad83d1da4e6995b980985058695f97f55bd , build time : Sun, 11 Jun 2023 02:30:47 UTC
  
ImageMagick-c++-devel-7.1.1.11-1.ph3.x86_64.rpm | size : 72K , sha256 : 549a62df0ff894693bf8b066792e5c8239e8a24a390604094c3dae17211172fb , build time : Sun, 11 Jun 2023 02:30:47 UTC
  
ImageMagick-devel-7.1.1.11-1.ph3.x86_64.rpm | size : 104K , sha256 : 120a0cf0dac14cf6b1433904798ca732074f1ca124b1b8e7ececd143344ba577 , build time : Sun, 11 Jun 2023 02:30:47 UTC
  
ImageMagick-doc-7.1.1.11-1.ph3.x86_64.rpm | size : 5.8M , sha256 : 2b01be2199732fbb8d051d55fb629f7df968911cb895f0fbb50a2607b97b2fbc , build time : Sun, 11 Jun 2023 02:30:47 UTC
  
ImageMagick-libs-7.1.1.11-1.ph3.x86_64.rpm | size : 2.1M , sha256 : a5fd083ecb120ba6b1e8137310b9dbf7c9b47709d092cb60848c2fc29d659112 , build time : Sun, 11 Jun 2023 02:30:47 UTC
  
openssl-1.0.2zh-1.ph3.x86_64.rpm | size : 2.1M , sha256 : f97f112feb60deec05d80e3c3421d42caea3981ad223047c5a5e7842331235be , build time : Sun, 11 Jun 2023 02:26:22 UTC
  
openssl-c_rehash-1.0.2zh-1.ph3.x86_64.rpm | size : 16K , sha256 : f56f14f0c467f61b710ba565353076781ede3ac5fdb0d86fe213575a4b76a0c1 , build time : Sun, 11 Jun 2023 02:26:22 UTC
  
openssl-devel-1.0.2zh-1.ph3.x86_64.rpm | size : 3.2M , sha256 : f30fb9386f8ded0a0319971b3833424e39ded7e33c9fd52cf7bdf480dbff725b , build time : Sun, 11 Jun 2023 02:26:22 UTC
  
openssl-perl-1.0.2zh-1.ph3.x86_64.rpm | size : 16K , sha256 : 6f07c2a1e537a7210a55c87924816cd3c5a9d7dec522484564b274e3bb252a10 , build time : Sun, 11 Jun 2023 02:26:22 UTC
