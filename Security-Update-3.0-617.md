



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0617
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2023-07-25
  
Affected Release: 3.0

## Details
  
Updates of ['perl', 'openresty', 'mysql', 'grub2'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
mysql - ['[CVE-2021-3520](https://nvd.nist.gov/vuln/detail/CVE-2021-3520)']

### Important
  
perl - ['[CVE-2023-31486](https://nvd.nist.gov/vuln/detail/CVE-2023-31486)']
  
openresty - ['[CVE-2022-41742](https://nvd.nist.gov/vuln/detail/CVE-2022-41742)', '[CVE-2022-41741](https://nvd.nist.gov/vuln/detail/CVE-2022-41741)']
  
mysql - ['[CVE-2019-17543](https://nvd.nist.gov/vuln/detail/CVE-2019-17543)']
  
grub2 - ['[CVE-2022-28734](https://nvd.nist.gov/vuln/detail/CVE-2022-28734)']

### Moderate
  
mysql - ['[CVE-2023-22053](https://nvd.nist.gov/vuln/detail/CVE-2023-22053)', '[CVE-2023-22056](https://nvd.nist.gov/vuln/detail/CVE-2023-22056)', '[CVE-2023-22054](https://nvd.nist.gov/vuln/detail/CVE-2023-22054)', '[CVE-2023-22008](https://nvd.nist.gov/vuln/detail/CVE-2023-22008)', '[CVE-2023-22046](https://nvd.nist.gov/vuln/detail/CVE-2023-22046)', '[CVE-2023-22057](https://nvd.nist.gov/vuln/detail/CVE-2023-22057)']
  
grub2 - ['[CVE-2021-3695](https://nvd.nist.gov/vuln/detail/CVE-2021-3695)']

### Low
  
mysql - ['[CVE-2023-22058](https://nvd.nist.gov/vuln/detail/CVE-2023-22058)', '[CVE-2023-22048](https://nvd.nist.gov/vuln/detail/CVE-2023-22048)', '[CVE-2023-22033](https://nvd.nist.gov/vuln/detail/CVE-2023-22033)', '[CVE-2023-22005](https://nvd.nist.gov/vuln/detail/CVE-2023-22005)', '[CVE-2023-22038](https://nvd.nist.gov/vuln/detail/CVE-2023-22038)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
perl-5.28.0-8.ph3.x86_64.rpm | size : 20M , sha256 : 5583792e4887079c90e17c32c2e7d891a0e7137f95ab2fb9eb69d6a5680d4788 , build time : Mon, 24 Jul 2023 21:41:59 UTC
  
openresty-1.21.4.1-3.ph3.x86_64.rpm | size : 1.7M , sha256 : 2e3b41dcf820804857d866139df6ebb82eb1807e37c5832ab411d8c254b40430 , build time : Mon, 24 Jul 2023 21:43:38 UTC
  
openresty-doc-1.21.4.1-3.ph3.noarch.rpm | size : 740K , sha256 : ef883712fb4e9b744b1e7e609636aa337a1689ea90e47e441d293f1a8edbb6a8 , build time : Mon, 24 Jul 2023 21:43:38 UTC
  
openresty-opm-1.21.4.1-3.ph3.noarch.rpm | size : 24K , sha256 : 61e3e64da59c293516deb68300ddbf6b6f26889c4596a4e7f99ab53d6c43bce3 , build time : Mon, 24 Jul 2023 21:43:38 UTC
  
openresty-resty-1.21.4.1-3.ph3.noarch.rpm | size : 16K , sha256 : 7ef993b6ad44b0dab770a392bad9b98f49f9808717cb7d8c4d5f248b2afce946 , build time : Mon, 24 Jul 2023 21:43:38 UTC
  
mysql-8.0.34-1.ph3.x86_64.rpm | size : 80M , sha256 : 13960fd820c29ea506b000ec7e670e507b903607918e3ed67fdb03cfc38ab450 , build time : Mon, 24 Jul 2023 22:30:35 UTC
  
mysql-devel-8.0.34-1.ph3.x86_64.rpm | size : 2.3M , sha256 : ba774c62b4988fd27bfd42bce3441952821a40349b758d09ee24d5ede7523805 , build time : Mon, 24 Jul 2023 22:30:35 UTC
  
mysql-icu-data-files-8.0.34-1.ph3.x86_64.rpm | size : 12K , sha256 : 134de81655e3ca8e045d626360e0577352952d67ec2057b820cdd6de3ae7e968 , build time : Mon, 24 Jul 2023 22:30:35 UTC
  
grub2-2.06-6.ph3.x86_64.rpm | size : 5.9M , sha256 : 69682291d749c40a951f8a9e27a9b6c82af3d768434968aeb0c7b8afcb849712 , build time : Mon, 24 Jul 2023 22:02:49 UTC
  
grub2-efi-2.06-6.ph3.x86_64.rpm | size : 1.4M , sha256 : b62c4b334e688ead8d1cc1a8aace3ed5f591bed8480cccb2e52976386478534f , build time : Mon, 24 Jul 2023 22:02:49 UTC
  
grub2-lang-2.06-6.ph3.x86_64.rpm | size : 1.7M , sha256 : 8a8b2b866642630cfea59fec144f6d0d0add70ee7cf452efad9bcf7168881c05 , build time : Mon, 24 Jul 2023 22:02:49 UTC
  
grub2-pc-2.06-6.ph3.x86_64.rpm | size : 1.3M , sha256 : 2de58843c54d380c4d98ce9a7e667b0399756db8427f7c92ae930e936b13b6e1 , build time : Mon, 24 Jul 2023 22:02:49 UTC
