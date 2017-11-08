# [Critical] Photon OS Security Update


## Summary
Advisory ID: PHSA-2017-0041   
Type : Security    
Severity : [Critical,Important,Moderate]     
Issued on : 2017-Nov-07    
Affected versions : PhotonOS 1.0    

## Details
An update of [systemd,curl,glibc,freetype2] packages for PhotonOS has been released.     

## Affected Packages:
### [Critical]
systemd - [CVE-2015-7510](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2015-7510)       
glibc - [CVE-2017-15670](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15670) [CVE-2017-15804](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15804)       
freetype2 - [CVE-2017-8105](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-8105)     

### [Important]
systemd - [CVE-2017-9217](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-9217)

### [Moderate]
curl - [CVE-2017-1000100](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000100)

## Solution
Install the update packages ( tdnf update package_name )

## Updated Packages Information
systemd-228-41.ph1.x86_64.rpm , sha256 : 81e9b0dbcbf90a12b9c37b1475a8e7933f42c34668c5c308eb0289f719e10ab9 , size : 13M , date : 2017-11-08     
systemd-debuginfo-228-41.ph1.x86_64.rpm , sha256 : e425600a1d2ee727fadad95742e0da15412ef99cd31bc3de681e2184c5a84e05 , size : 66M , date : 2017-11-08    
curl-7.54.0-3.ph1.x86_64.rpm , sha256 : cdce578c62f628523a6065917127badeac552823ce7b6142d6769291ab238558 , size : 961K , date : 2017-11-08     
curl-debuginfo-7.54.0-3.ph1.x86_64.rpm , sha256 : fbe71cfddb2d1d01e423b010286b5fec82b331e6b1bd28534ad86b931ccaa44c , size : 32K , date : 2017-11-08     
glibc-2.22-15.ph1.x86_64.rpm , sha256 : 35757220643602a5bb4ae3142cbaa33f7c38c54cbf814f4018741439e1d86c02 , size : 19M , date : 2017-11-08    
glibc-devel-2.22-15.ph1.x86_64.rpm , sha256 : 2f22ba062d2bc48cc29dc082e9478e9577c5c35ecca5aebcec1ed9072b8f8678 , size : 12M , date : 2017-11-08      
glibc-lang-2.22-15.ph1.x86_64.rpm , sha256 : 27f2fbab9922801b481f2ecfbbe03a54d6c0870231b8f60e29bab35078c1618d , size : 1.4M , date : 2017-11-08     
freetype2-2.7.1-4.ph1.x86_64.rpm , sha256 : efe64dfd5b718a20aca6fdbba02b4b685f871f338a11f8df8595939568519c04 , size : 345K , date : 2017-11-08     
freetype2-debuginfo-2.7.1-4.ph1.x86_64.rpm , sha256 : 213131fdd1303556794e827fe208945a9b1584b7b8beb56d59cf6a10f93c2880 , size : 1.8M , date : 2017-11-08    
freetype2-devel-2.7.1-4.ph1.x86_64.rpm , sha256 : 217e0862a93bc04a6e7c2b51feb532d1ddc8e42bc485d17ebf65a72e95296706 , size : 184K , date : 2017-11-08     

