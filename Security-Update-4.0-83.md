



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-4.0-0083
  
Type            : Security
  
Severity        : ['Important']
  
Issue date      : 2021-08-19
  
Affected Release: 4.0

## Details
  
Updates of ['redis', 'nettle', 'dnsmasq'] packages of Photon OS have been released.
## Affected Packages

### Important
  
redis - ['[CVE-2021-32761](https://nvd.nist.gov/vuln/detail/CVE-2021-32761)']
  
nettle - ['[CVE-2021-3580](https://nvd.nist.gov/vuln/detail/CVE-2021-3580)']
  
dnsmasq - ['[CVE-2023-49441](https://nvd.nist.gov/vuln/detail/CVE-2023-49441)', '[CVE-2023-50868](https://nvd.nist.gov/vuln/detail/CVE-2023-50868)', '[CVE-2023-50387](https://nvd.nist.gov/vuln/detail/CVE-2023-50387)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
redis-6.0.15-1.ph4.x86_64.rpm | size : 1.2M , sha256 : 31c362623c81c945974e33b65b756b1e2554683146295a83b575125f07e1cbd5 , build time : Thu, 19 Aug 2021 03:02:49 UTC
  
nettle-3.7.3-1.ph4.x86_64.rpm | size : 360K , sha256 : caa836eaf29c35d5c85d88db6b757929663d3efc3ea3f04936d24e7bcabb6b07 , build time : Thu, 19 Aug 2021 02:51:28 UTC
  
nettle-devel-3.7.3-1.ph4.x86_64.rpm | size : 52K , sha256 : 671c57371c3d7073fb5bf862a18c1efe1687838946a95d5662c306754ad501df , build time : Thu, 19 Aug 2021 02:51:28 UTC
  
dnsmasq-2.84-3.ph4.x86_64.rpm | size : 260K , sha256 : 4ccc563be506a004e11517d959ca7d98888e1fabfecb1710a26f7d03b5256f09 , build time : Thu, 19 Aug 2021 03:02:41 UTC
  
dnsmasq-utils-2.84-3.ph4.x86_64.rpm | size : 24K , sha256 : bbd94661edeb2958cb976b7d766a9a14859cda6e2585365f6710c2b13fa6b88b , build time : Thu, 19 Aug 2021 03:02:41 UTC
