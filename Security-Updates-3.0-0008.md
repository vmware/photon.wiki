# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0008    
Type : Security   
Severity : {'Important', 'Moderate'}    
Issued on : 2019-03-29   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'libssh2', 'cairo', 'binutils'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
libssh2 - ['[CVE-2019-3855](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3855)']    
binutils - ['[CVE-2019-9077](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9077)', '[CVE-2019-9075](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9075)']    
### Moderate    
cairo - ['[CVE-2019-6461](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6461)', '[CVE-2018-19876](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19876)', '[CVE-2018-18064](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18064)', '[CVE-2019-6462](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6462)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
libssh2-debuginfo-1.8.0-2.ph3.x86_64.rpm , sha256 : 8a7ab4925c9b3c749ccbac2fda8ef81e96f28085dd42966d01c6eb518ddb9b04 , size : 429K , build_date : Fri, 29 Mar 2019 06:45:21 UTC    
libssh2-devel-1.8.0-2.ph3.x86_64.rpm , sha256 : e1aa80474fca3c4ff09f989eb33f2679c516883fb4f6c70195495c3c617328fd , size : 136K , build_date : Fri, 29 Mar 2019 06:45:21 UTC    
libssh2-1.8.0-2.ph3.x86_64.rpm , sha256 : c00049ef13815e58e10668a38dc311b0640245897d1f3c32fef750d2a08b29da , size : 85K , build_date : Fri, 29 Mar 2019 06:45:21 UTC    
cairo-devel-1.16.0-1.ph3.x86_64.rpm , sha256 : f83d3ef2cdaa463e4fb97c46319c8016da1538d5297feeb634ca7048856165b6 , size : 42K , build_date : Fri, 29 Mar 2019 06:45:39 UTC    
cairo-1.16.0-1.ph3.x86_64.rpm , sha256 : 7b82be6be00318fb847cf67a0a4976d32a83f6059677c380c53a2dcf881c0479 , size : 958K , build_date : Fri, 29 Mar 2019 06:45:39 UTC    
cairo-debuginfo-1.16.0-1.ph3.x86_64.rpm , sha256 : 2127188572b3355e4ad6ea7c202c193fe325753ebe687123c32eefc46eea70be , size : 68K , build_date : Fri, 29 Mar 2019 06:45:39 UTC    
binutils-devel-2.31.1-4.ph3.x86_64.rpm , sha256 : ca5cd7ffd46efb7698b2f04de0cf5f7d0a19d4aa94739c4974967e2042eebe3a , size : 953K , build_date : Fri, 29 Mar 2019 06:43:40 UTC    
binutils-debuginfo-2.31.1-4.ph3.x86_64.rpm , sha256 : ca9c85bf01ae6d1e528b1cc1db97c3b039ae1ab3f2c2cb864214562e6b913b0d , size : 52M , build_date : Fri, 29 Mar 2019 06:43:40 UTC    
binutils-2.31.1-4.ph3.x86_64.rpm , sha256 : 37b00e97f39d31a09051d3e7d39a68bb648c1c2979f1d391b0d31d0e016e345c , size : 8.4M , build_date : Fri, 29 Mar 2019 06:43:40 UTC    
