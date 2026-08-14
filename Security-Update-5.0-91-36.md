



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0036
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-06-22
  
Affected Release: 5.0-91

## Details
  
Updates of ['binutils', 'nmap', 'libXi', 'lua'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
nmap - ['[CVE-2022-28805](https://nvd.nist.gov/vuln/detail/CVE-2022-28805)']

### Important
  
nmap - ['[CVE-2020-24369](https://nvd.nist.gov/vuln/detail/CVE-2020-24369)', '[CVE-2020-15888](https://nvd.nist.gov/vuln/detail/CVE-2020-15888)', '[CVE-2022-33099](https://nvd.nist.gov/vuln/detail/CVE-2022-33099)', '[CVE-2020-24342](https://nvd.nist.gov/vuln/detail/CVE-2020-24342)']
  
libXi - ['[CVE-2016-7945](https://nvd.nist.gov/vuln/detail/CVE-2016-7945)', '[CVE-2016-7946](https://nvd.nist.gov/vuln/detail/CVE-2016-7946)']
  
lua - ['[CVE-2022-33099](https://nvd.nist.gov/vuln/detail/CVE-2022-33099)']

### Moderate
  
binutils - ['[CVE-2023-1972](https://nvd.nist.gov/vuln/detail/CVE-2023-1972)']
  
nmap - ['[CVE-2020-15945](https://nvd.nist.gov/vuln/detail/CVE-2020-15945)', '[CVE-2021-44647](https://nvd.nist.gov/vuln/detail/CVE-2021-44647)', '[CVE-2021-43519](https://nvd.nist.gov/vuln/detail/CVE-2021-43519)', '[CVE-2020-24371](https://nvd.nist.gov/vuln/detail/CVE-2020-24371)', '[CVE-2020-24370](https://nvd.nist.gov/vuln/detail/CVE-2020-24370)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
binutils-2.39-3.ph5.x86_64.rpm | size : 4.6M , sha256 : 10066a4b9316a82ef9f8556bc3710bf8a6237ccf95dad80bf614074e6e2a970a , build time : Thu, 22 Jun 2023 17:39:47 UTC
  
binutils-devel-2.39-3.ph5.x86_64.rpm | size : 1.2M , sha256 : 6ab918965d18a3938704a4e1dc55b85d49fcb274c3e785deb3839a28bd2df863 , build time : Thu, 22 Jun 2023 17:39:47 UTC
  
binutils-libs-2.39-3.ph5.x86_64.rpm | size : 952K , sha256 : 58d8c4e6093e31f0497431dcf224c76259f6315898c97ee06d64c13236eefa3b , build time : Thu, 22 Jun 2023 17:39:47 UTC
  
nmap-7.93-7.ph5.x86_64.rpm | size : 4.8M , sha256 : 87f49e8654b844c644d4b7be7db84a3fdc13c16ffbd1f855909e659f7cae2792 , build time : Thu, 22 Jun 2023 17:44:56 UTC
  
nmap-ncat-7.93-7.ph5.x86_64.rpm | size : 108K , sha256 : b8d5e587750b4d43fb0d49b9cee5962fba29c0dacdf4461be4c2b4ba8f6b4dad , build time : Thu, 22 Jun 2023 17:44:56 UTC
  
libXi-1.7.10-1.ph5.x86_64.rpm | size : 36K , sha256 : 59ba397438f914c2532bbbb9e829a57e85c112bd716b69d956526d92526cd8f6 , build time : Thu, 22 Jun 2023 17:44:58 UTC
  
libXi-devel-1.7.10-1.ph5.x86_64.rpm | size : 164K , sha256 : 6ad7d91f4c75221c281ec3b1786e731bc33d749545d5b9c9266bc675493349b9 , build time : Thu, 22 Jun 2023 17:44:58 UTC
  
lua-5.4.6-1.ph5.x86_64.rpm | size : 156K , sha256 : 4e286203a0b5033ec3175d400b3a7827aa0529757dd695843e007b3104b7d279 , build time : Thu, 22 Jun 2023 17:43:02 UTC
  
lua-devel-5.4.6-1.ph5.x86_64.rpm | size : 28K , sha256 : 74dbbcb9e660643c2e35f15c9a79619a8b0609c134795f711231a1ff180b1506 , build time : Thu, 22 Jun 2023 17:43:02 UTC
  
lua-libs-5.4.6-1.ph5.x86_64.rpm | size : 132K , sha256 : b3ee1da1609116a9222957861e3e209742770693ce667a76d902b2492627f828 , build time : Thu, 22 Jun 2023 17:43:02 UTC
