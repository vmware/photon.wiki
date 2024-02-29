



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0705
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2023-12-28
  
Affected Release: 3.0

## Details
  
Updates of ['shadow', 'openssh', 'gnutls'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
openssh - ['[CVE-2023-51385](https://nvd.nist.gov/vuln/detail/CVE-2023-51385)']

### Moderate
  
shadow - ['[CVE-2023-4641](https://nvd.nist.gov/vuln/detail/CVE-2023-4641)']
  
gnutls - ['[CVE-2023-5981](https://nvd.nist.gov/vuln/detail/CVE-2023-5981)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
shadow-4.6-8.ph3.x86_64.rpm | size : 796K , sha256 : 0eaf00559694590002bc0f57f25dcf19a64246201b8f672e008e0a0e15c3ad11 , build time : Wed, 27 Dec 2023 22:54:52 UTC
  
shadow-lang-4.6-8.ph3.x86_64.rpm | size : 472K , sha256 : a93f1fb3b0181831be5f55d4093cd15bf5319983c4650ded5a93764c6607d72c , build time : Wed, 27 Dec 2023 22:54:52 UTC
  
shadow-tools-4.6-8.ph3.x86_64.rpm | size : 76K , sha256 : 904cb5ea764e660ab72390badee1014666fdbe5d91577213425cc38213185bb6 , build time : Wed, 27 Dec 2023 22:54:52 UTC
  
openssh-7.8p1-18.ph3.x86_64.rpm | size : 12K , sha256 : 298138088eef74928e6545c8876ee5114598cafab38c35aba0e45443d29d4ff5 , build time : Wed, 27 Dec 2023 22:58:07 UTC
  
openssh-clients-7.8p1-18.ph3.x86_64.rpm | size : 1.5M , sha256 : 677f3458eac702e63cf07cbd5e9deae2b50dfba9c77ff7b344db28e55f18cb1f , build time : Wed, 27 Dec 2023 22:58:07 UTC
  
openssh-server-7.8p1-18.ph3.x86_64.rpm | size : 452K , sha256 : 2cf527733cc7d62455b5b5c7546c1aa1271b8eda72c22e614f9ed1160ca3c934 , build time : Wed, 27 Dec 2023 22:58:07 UTC
  
gnutls-3.6.16-5.ph3.x86_64.rpm | size : 1.5M , sha256 : a4249c4c651c06fead66e294f8dbe5390ef54c4095fffe04d9e9f0c85fe597f0 , build time : Wed, 27 Dec 2023 22:56:46 UTC
  
gnutls-devel-3.6.16-5.ph3.x86_64.rpm | size : 1.2M , sha256 : 2d2b2b191ab1353beed4e60553b670505d12707911ac994a399f586099b0f4fc , build time : Wed, 27 Dec 2023 22:56:46 UTC
