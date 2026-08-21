



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-91-0215
  
Type            : Security
  
Severity        : ['Important']
  
Issue date      : 2024-02-21
  
Affected Release: 5.0-91

## Details
  
Updates of ['apache-tomcat9', 'libxml2', 'dnsmasq'] packages of Photon OS have been released.
## Affected Packages

### Important
  
apache-tomcat9 - ['[CVE-2023-46589](https://nvd.nist.gov/vuln/detail/CVE-2023-46589)']
  
libxml2 - ['[CVE-2024-25062](https://nvd.nist.gov/vuln/detail/CVE-2024-25062)']
  
dnsmasq - ['[CVE-2023-50868](https://nvd.nist.gov/vuln/detail/CVE-2023-50868)', '[CVE-2023-50387](https://nvd.nist.gov/vuln/detail/CVE-2023-50387)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
apache-tomcat9-9.0.83-1.ph5.noarch.rpm | size : 9.0M , sha256 : 688c2a7d18fcd06d8c0cd331f890614065657a41aec30f87dad9b61d47e17088 , build time : Wed, 21 Feb 2024 12:43:00 UTC
  
apache-tomcat9-webapps-9.0.83-1.ph5.noarch.rpm | size : 100K , sha256 : ea76792867b9fff24689e56b2982baa2d975d77d1f3aec81be80be46274e47fd , build time : Wed, 21 Feb 2024 12:43:00 UTC
  
libxml2-2.11.4-5.ph5.x86_64.rpm | size : 612K , sha256 : 8deb68b97e71b522b980a1c232f5008f162a49907ee779bc4a6cda1fb89ce525 , build time : Wed, 21 Feb 2024 12:42:38 UTC
  
libxml2-devel-2.11.4-5.ph5.x86_64.rpm | size : 372K , sha256 : ea8ac2279e144ecfb45cecc2a9ab430394d54e082dbb717a69d32cbc64d3230e , build time : Wed, 21 Feb 2024 12:42:38 UTC
  
dnsmasq-2.90-1.ph5.x86_64.rpm | size : 280K , sha256 : 9c5e5b208e2aebe55213dddd84570e9abf74d7b2b48321da67cc103eae0be7bd , build time : Wed, 21 Feb 2024 12:42:36 UTC
  
dnsmasq-utils-2.90-1.ph5.x86_64.rpm | size : 24K , sha256 : 480b8a334688ab3e7f0821e49512a486206dd2d4a6a3162dca1f09b64bab6944 , build time : Wed, 21 Feb 2024 12:42:36 UTC
