# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0346    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2021-12-31   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'bluez', 'pkg-config', 'consul', 'httpd', 'vim'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
httpd - ['[CVE-2021-44790](https://nvd.nist.gov/vuln/detail/CVE-2021-44790)']    
### Important    
pkg-config - ['[CVE-2021-27218](https://nvd.nist.gov/vuln/detail/CVE-2021-27218)', '[CVE-2020-35457](https://nvd.nist.gov/vuln/detail/CVE-2020-35457)']    
vim - ['[CVE-2021-3984](https://nvd.nist.gov/vuln/detail/CVE-2021-3984)', '[CVE-2021-4019](https://nvd.nist.gov/vuln/detail/CVE-2021-4019)']    
consul - ['[CVE-2021-41805](https://nvd.nist.gov/vuln/detail/CVE-2021-41805)']    
### Moderate    
bluez - ['[CVE-2021-41229](https://nvd.nist.gov/vuln/detail/CVE-2021-41229)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
bluez-5.58-2.ph3.x86_64.rpm , sha256 : 558e4f8974d61071b485f20d37efcce5872a63a20730b441237c61f79f3aabee , size : 2.4M , build_date : Sun, 26 Dec 2021 02:25:10 UTC    
bluez-devel-5.58-2.ph3.x86_64.rpm , sha256 : 00a88c082c5b5d3ef57fa518fc01aa54e2001b4246be06e10b6f42eea3560fba , size : 52K , build_date : Sun, 26 Dec 2021 02:25:10 UTC    
consul-1.8.17-1.ph3.x86_64.rpm , sha256 : 346c2bf579662781b137fdc835186b6ebeecfe9a6659a18ead16e6c5a355fac3 , size : 19M , build_date : Sun, 26 Dec 2021 02:20:12 UTC    
httpd-2.4.52-1.ph3.x86_64.rpm , sha256 : 29b534db0bd6f07dbaafc1b215b134b2dbd166251ea1e85af32dc34af63e795d , size : 2.0M , build_date : Sun, 26 Dec 2021 02:27:41 UTC    
httpd-devel-2.4.52-1.ph3.x86_64.rpm , sha256 : 37a96b598ffd82fa30043bc983b130deb39772c9e71958f06dabb1ec67dc296f , size : 206K , build_date : Sun, 26 Dec 2021 02:27:41 UTC    
httpd-docs-2.4.52-1.ph3.x86_64.rpm , sha256 : 5e0445f3c0d78363cdc8f7747ded7ca294bd18f0f9fa151a8e57786b0e02fb38 , size : 5.5M , build_date : Sun, 26 Dec 2021 02:27:41 UTC    
httpd-tools-2.4.52-1.ph3.x86_64.rpm , sha256 : f14c9005c7cd7ac30e83441bca08e71c7ecbd095231f7bcbc5cc6a4edc3d36cd , size : 20K , build_date : Sun, 26 Dec 2021 02:27:41 UTC    
pkg-config-0.29.2-3.ph3.x86_64.rpm , sha256 : eb62950af384fe0207fa271365f30bdfe8ab1e14cb55b5dcb6c8c91c52a850ef , size : 262K , build_date : Sun, 26 Dec 2021 02:18:39 UTC    
vim-8.2.3408-9.ph3.x86_64.rpm , sha256 : 5eb67532ef80ab3cc744ccbf7dc0d7175930834d776c15ea5b08d109ca220b5c , size : 1.7M , build_date : Sun, 26 Dec 2021 02:21:30 UTC    
vim-extra-8.2.3408-9.ph3.x86_64.rpm , sha256 : f57edca6d53f00eb2ef2e3ca0b169c29edc22b04910ca3d15e4c6b0b3a0db0d9 , size : 11M , build_date : Sun, 26 Dec 2021 02:21:30 UTC    
