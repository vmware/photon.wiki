



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0082
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2017-11-08
  
Affected Release: 1.0

## Details
  
Updates of ['systemd', 'curl', 'glibc'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
glibc - ['[CVE-2017-15670](https://nvd.nist.gov/vuln/detail/CVE-2017-15670)', 
'[CVE-2017-15804](https://nvd.nist.gov/vuln/detail/CVE-2017-15804)']

### Important
  
systemd - ['[CVE-2017-9217](https://nvd.nist.gov/vuln/detail/CVE-2017-9217)']

### Moderate
  
curl - ['[CVE-2017-1000100](https://nvd.nist.gov/vuln/detail/CVE-2017-1000100)', 
'[CVE-2017-1000101](https://nvd.nist.gov/vuln/detail/CVE-2017-1000101)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd', 'glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
systemd-debuginfo-228-41.ph1.x86_64.rpm | size : 66M , sha256 : 
e425600a1d2ee727fadad95742e0da15412ef99cd31bc3de681e2184c5a84e05 , build time : Mon, 06 Nov 2017 21:28:57 UTC
  
systemd-228-41.ph1.x86_64.rpm | size : 13M , sha256 : 81e9b0dbcbf90a12b9c37b1475a8e7933f42c34668c5c308eb0289f719e10ab9 ,
 build time : Mon, 06 Nov 2017 21:28:57 UTC
  
curl-7.54.0-3.ph1.x86_64.rpm | size : 964K , sha256 : cdce578c62f628523a6065917127badeac552823ce7b6142d6769291ab238558 ,
 build time : Mon, 06 Nov 2017 21:22:32 UTC
  
curl-debuginfo-7.54.0-3.ph1.x86_64.rpm | size : 32K , sha256 : 
fbe71cfddb2d1d01e423b010286b5fec82b331e6b1bd28534ad86b931ccaa44c , build time : Mon, 06 Nov 2017 21:22:32 UTC
  
glibc-lang-2.22-15.ph1.x86_64.rpm | size : 1.4M , sha256 : 
27f2fbab9922801b481f2ecfbbe03a54d6c0870231b8f60e29bab35078c1618d , build time : Mon, 06 Nov 2017 21:17:04 UTC
  
glibc-2.22-15.ph1.x86_64.rpm | size : 19M , sha256 : 35757220643602a5bb4ae3142cbaa33f7c38c54cbf814f4018741439e1d86c02 , 
build time : Mon, 06 Nov 2017 21:17:04 UTC
  
glibc-devel-2.22-15.ph1.x86_64.rpm | size : 12M , sha256 : 
2f22ba062d2bc48cc29dc082e9478e9577c5c35ecca5aebcec1ed9072b8f8678 , build time : Mon, 06 Nov 2017 21:17:04 UTC
