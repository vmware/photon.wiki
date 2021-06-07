# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-1.0-0391    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2021-05-25   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'libmspack', 'gnutls', 'bindutils'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
gnutls - ['[CVE-2021-20231](https://nvd.nist.gov/vuln/detail/CVE-2021-20231)', '[CVE-2021-20232](https://nvd.nist.gov/vuln/detail/CVE-2021-20232)']    
bindutils - ['[CVE-2021-25216](https://nvd.nist.gov/vuln/detail/CVE-2021-25216)']    
### Important    
bindutils - ['[CVE-2021-25215](https://nvd.nist.gov/vuln/detail/CVE-2021-25215)']    
### Moderate    
libmspack - ['[CVE-2018-18584](https://nvd.nist.gov/vuln/detail/CVE-2018-18584)']   
bindutils - ['[CVE-2021-25214](https://nvd.nist.gov/vuln/detail/CVE-2021-25214)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
bindutils-9.16.15-1.ph1.x86_64.rpm , sha256 : 1a8dfaeb4a5f7ab5e2dafe500b54fa9f483acd62ae883ccab487534438f15a4c , size : 3.6M , build_date : Mon, 24 May 2021 19:58:00 PDT    
gnutls-3.6.15-3.ph1.x86_64.rpm , sha256 : a665b439113a09cd4cf3360686cc0b1c7cc6336f1cd1d4e82fc2ba19c1bb844d , size : 1.5M , build_date : Mon, 24 May 2021 19:59:25 PDT    
gnutls-devel-3.6.15-3.ph1.x86_64.rpm , sha256 : e142b8d7c737ab81366b5ba786030a893ac92903360db5a418f1565eef84ec74 , size : 1.2M , build_date : Mon, 24 May 2021 19:59:25 PDT    
libmspack-0.7.1alpha-3.ph1.x86_64.rpm , sha256 : 06b367aa5e5612d8c15674471d4b8c2a2945b9daf7410ff7912635020a3bebdf , size : 120K , build_date : Mon, 24 May 2021 19:56:22 PDT    
