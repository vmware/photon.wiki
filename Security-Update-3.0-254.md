



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-3.0-0254
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2021-06-17
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'linux-esx', 'linux-aws', 'libjpeg-turbo', 'zookeeper', 'nss', 'linux-secure', 'linux'] packages
 of Photon OS have been released.
## Affected Packages

### Critical
  
nss - ['[CVE-2020-12403](https://nvd.nist.gov/vuln/detail/CVE-2020-12403)']

### Important
  
linux-rt - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)', 
'[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']
  
linux-esx - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)', 
'[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']
  
linux-aws - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)', 
'[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']
  
libjpeg-turbo - ['[CVE-2020-17541](https://nvd.nist.gov/vuln/detail/CVE-2020-17541)']
  
linux-secure - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)', 
'[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']
  
linux - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)', 
'[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)', 
'[CVE-2020-25671](https://nvd.nist.gov/vuln/detail/CVE-2020-25671)', 
'[CVE-2021-4157](https://nvd.nist.gov/vuln/detail/CVE-2021-4157)', 
'[CVE-2020-25670](https://nvd.nist.gov/vuln/detail/CVE-2020-25670)']

### Moderate
  
zookeeper - ['[CVE-2021-21409](https://nvd.nist.gov/vuln/detail/CVE-2021-21409)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-esx', 'linux-aws', 'linux-secure', 'linux'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
libjpeg-turbo-2.1.0-1.ph3.x86_64.rpm | size : 656K , sha256 : 
d25df1cfc99656fe845c64913cc6860a443fa3142893e13464ef7e536012fbce , build time : Wed, 16 Jun 2021 22:03:00 UTC
  
libjpeg-turbo-devel-2.1.0-1.ph3.x86_64.rpm | size : 48K , sha256 : 
129b34a387e646e16919bd7bce7f74c4ef09ccc379a48d0d96d3e821690deabb , build time : Wed, 16 Jun 2021 22:03:00 UTC
  
zookeeper-3.6.3-1.ph3.x86_64.rpm | size : 9.9M , sha256 : 
852246e77bd16962476d0aea5ff6236ce41aa7e2f03722d40b699e6248897e70 , build time : Wed, 16 Jun 2021 22:02:44 UTC
  
nss-3.44-6.ph3.x86_64.rpm | size : 916K , sha256 : c563b64c9b0458c7e687599c45273608fbca7018c70d6777b03e90dae48287ec , 
build time : Wed, 16 Jun 2021 22:02:18 UTC
  
nss-devel-3.44-6.ph3.x86_64.rpm | size : 496K , sha256 : 
b9f9d9d506de597d2ff6669364b44bee0250e52e2ec3dd992f7374ca491938d6 , build time : Wed, 16 Jun 2021 22:02:18 UTC
  
nss-libs-3.44-6.ph3.x86_64.rpm | size : 908K , sha256 : bea09980ce19d31c096a226ba531a8c167f1f59cb83f20b8263d4cae9aeeee8f
 , build time : Wed, 16 Jun 2021 22:02:18 UTC
