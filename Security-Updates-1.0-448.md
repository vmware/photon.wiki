# [Moderate] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-1.0-0448    
Type : Security   
Severity : ['Moderate']    
Issued on : 2021-11-10   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'bindutils', 'linux', 'mysql', 'linux-esx'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Moderate    
bindutils - ['[CVE-2021-25219](https://nvd.nist.gov/vuln/detail/CVE-2021-25219)']   
linux - ['[CVE-2020-36322](https://nvd.nist.gov/vuln/detail/CVE-2020-36322)']   
mysql - ['[CVE-2021-35624](https://nvd.nist.gov/vuln/detail/CVE-2021-35624)']   
linux-esx - ['[CVE-2020-36322](https://nvd.nist.gov/vuln/detail/CVE-2020-36322)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
bindutils-9.16.22-1.ph1.x86_64.rpm , sha256 : 428414040f1ce547863f6dfe5e60e271c02529a0bfe5e8bfaac8ca8647273703 , size : 3.6M , build_date : Tue, 09 Nov 2021 19:00:54 PST    
mysql-5.7.36-1.ph1.x86_64.rpm , sha256 : 21338a82ac8bb43f4940992b4a1f321fefa0a9b1dff5d78ea9a31cf55a93c7c3 , size : 47M , build_date : Tue, 09 Nov 2021 19:13:12 PST    
mysql-devel-5.7.36-1.ph1.x86_64.rpm , sha256 : 46372fb56eab8f5cd0ccb5ce910010a1157e0acc93a61eeecc3f239ee553bfc6 , size : 1.7M , build_date : Tue, 09 Nov 2021 19:13:12 PST    
