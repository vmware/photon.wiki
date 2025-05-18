



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0681
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2023-11-04
  
Affected Release: 3.0

## Details
  
Updates of ['grub2', 'coredns', 'python-cryptography'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
coredns - ['[CVE-2021-28235](https://nvd.nist.gov/vuln/detail/CVE-2021-28235)']

### Important
  
grub2 - ['[CVE-2023-4692](https://nvd.nist.gov/vuln/detail/CVE-2023-4692)']

### Moderate
  
grub2 - ['[CVE-2023-4693](https://nvd.nist.gov/vuln/detail/CVE-2023-4693)']
  
python-cryptography - ['[CVE-2023-23931](https://nvd.nist.gov/vuln/detail/CVE-2023-23931)']

### Low
  
coredns - ['[CVE-2023-32082](https://nvd.nist.gov/vuln/detail/CVE-2023-32082)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
grub2-2.06-9.ph3.x86_64.rpm | size : 5.9M , sha256 : c0eef8426243faa5f33c711873f4221a05d63caeef9ca52d3954be41010fcdff , build time : Fri, 03 Nov 2023 20:38:16 UTC
  
grub2-efi-2.06-9.ph3.x86_64.rpm | size : 1.4M , sha256 : cbdf2ca9997b17e477f81a35a4449422443519b90e8115295ee7333f5c595d01 , build time : Fri, 03 Nov 2023 20:38:16 UTC
  
grub2-lang-2.06-9.ph3.x86_64.rpm | size : 1.7M , sha256 : f07b7e7af59e7c0dba5b2347baee6beed98cef50946dcef23d54d3c07602d015 , build time : Fri, 03 Nov 2023 20:38:16 UTC
  
grub2-pc-2.06-9.ph3.x86_64.rpm | size : 1.3M , sha256 : a8b842a7aa71b2dc8050216db02e3828766af10cd7346bfbd765862153cb91fb , build time : Fri, 03 Nov 2023 20:38:16 UTC
  
coredns-1.11.1-1.ph3.x86_64.rpm | size : 16M , sha256 : 80ee9b561695e0b48c0dad71482fb775d97452a3558c65554af4b54c8f3578e7 , build time : Fri, 03 Nov 2023 20:36:04 UTC
  
python-cryptography-3.1.1-2.ph3.x86_64.rpm | size : 504K , sha256 : 02c7f8a2521724fc7941c7c374fa5b4a4d4acc7f785d46d1621224f3c13b95c5 , build time : Fri, 03 Nov 2023 20:36:25 UTC
