



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0193
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2018-11-06
  
Affected Release: 1.0

## Details
  
Updates of ['libxml2', 'systemd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
systemd - ['[CVE-2018-15688](https://nvd.nist.gov/vuln/detail/CVE-2018-15688)']

### Important
  
libxml2 - ['[CVE-2018-14404](https://nvd.nist.gov/vuln/detail/CVE-2018-14404)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
libxml2-devel-2.9.8-2.ph1.x86_64.rpm | size : 96K , sha256 : 
d0fa084a15b63d4ca89408c24204269c8d1479e7e9ce1cff512eee5c0df362fd , build time : Sat, 03 Nov 2018 12:08:23 UTC
  
libxml2-python-2.9.8-2.ph1.x86_64.rpm | size : 188K , sha256 : 
73b17e4f896954295dc99439784e2a42c170b5bf2ef9323213f8a30eaa31acf8 , build time : Sat, 03 Nov 2018 12:08:23 UTC
  
libxml2-debuginfo-2.9.8-2.ph1.x86_64.rpm | size : 2.9M , sha256 : 
a8bdc3362d53e1da5e2425d7a638f620672aaa2b3c0ae0cb0dcbd3b62fe13e1a , build time : Sat, 03 Nov 2018 12:08:23 UTC
  
libxml2-2.9.8-2.ph1.x86_64.rpm | size : 1.6M , sha256 : b526d2e6f59d3e98bc007df7c785d2fb819e122dff9844f84b05f49d589c1bcb
 , build time : Sat, 03 Nov 2018 12:08:23 UTC
  
systemd-228-48.ph1.x86_64.rpm | size : 13M , sha256 : e80d956ffda6149d9a82bc465eea53f85d841a63e39c27ebfc711f6f497b75db ,
 build time : Sat, 03 Nov 2018 12:13:58 UTC
  
systemd-debuginfo-228-48.ph1.x86_64.rpm | size : 66M , sha256 : 
3b716d4c65edc0faede8df02b33595008ba93499203a11f4be542c331ecebcd9 , build time : Sat, 03 Nov 2018 12:13:58 UTC
