# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-1.0-0306    
Type : Security   
Severity : {'Critical', 'Moderate'}    
Issued on : 2020-07-03   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'nodejs', 'atftp', 'kibana'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
atftp - ['[CVE-2019-11365](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11365)']    
### Moderate    
nodejs - ['[CVE-2018-12123](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12123)']   
atftp - ['[CVE-2019-11366](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11366)']   
kibana - ['[CVE-2020-7015](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-7015)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
nodejs-devel-8.11.4-5.ph1.x86_64.rpm , sha256 : 2389f0b0f321af1e0e3dac10f1f97c6185decab2b1e4a650e26ad4da1e70f962 , size : 161K , build_date : Fri, 03 Jul 2020 03:01:35 UTC    
nodejs-8.11.4-5.ph1.x86_64.rpm , sha256 : 798d90ea4abc982d7eeb7db595d594f5e83bb0fa10d6d6705d9db79398eef1e5 , size : 15M , build_date : Fri, 03 Jul 2020 03:01:35 UTC    
atftp-client-0.7.1-9.ph1.x86_64.rpm , sha256 : 96bce4a39f91d930a35beceb375d4c15a0c67cb480b8c555e74632544c3c4260 , size : 36K , build_date : Fri, 03 Jul 2020 02:57:47 UTC    
atftp-0.7.1-9.ph1.x86_64.rpm , sha256 : 91068efa8571800f28a82f0e52e45dcdecbb6bb5aac007d6cd4fafc807764aef , size : 45K , build_date : Fri, 03 Jul 2020 02:57:47 UTC    
kibana-6.8.10-1.ph1.x86_64.rpm , sha256 : 25e78fe67cf175491868d111679c630bc4e51500c70dbc02051b5c7991aa4dc7 , size : 68M , build_date : Fri, 03 Jul 2020 03:43:44 UTC    
