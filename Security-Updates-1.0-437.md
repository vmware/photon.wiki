# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-1.0-0437    
Type : Security   
Severity : ['Critical', 'Important']    
Issued on : 2021-10-01   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'httpd', 'atftp'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
httpd - ['[CVE-2021-40438](https://nvd.nist.gov/vuln/detail/CVE-2021-40438)']    
### Important    
httpd - ['[CVE-2021-34798](https://nvd.nist.gov/vuln/detail/CVE-2021-34798)', '[CVE-2021-36160](https://nvd.nist.gov/vuln/detail/CVE-2021-36160)']    
atftp - ['[CVE-2021-41054](https://nvd.nist.gov/vuln/detail/CVE-2021-41054)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
atftp-0.7.1-11.ph1.x86_64.rpm , sha256 : ffcf61f24fdaf3eaf3b94caed45bda43d623353bdc58effb100f10345c15c5e0 , size : 46K , build_date : Thu, 30 Sep 2021 11:21:21 PDT    
atftp-client-0.7.1-11.ph1.x86_64.rpm , sha256 : 45dbc955e998ad828923f1e397f6e7df3a23306d48752f411b358fcf214760a3 , size : 36K , build_date : Thu, 30 Sep 2021 11:21:21 PDT    
httpd-2.4.48-3.ph1.x86_64.rpm , sha256 : 1cb21d7bec65cf957248d1b635374c9e97e1475d9630b29bd30edd7a86f2deea , size : 1.8M , build_date : Thu, 30 Sep 2021 11:23:12 PDT    
httpd-devel-2.4.48-3.ph1.x86_64.rpm , sha256 : ac7c65e054d1bda9adc20be3ed66d61bb8b489344a1949cf34f65219cf2b5f48 , size : 202K , build_date : Thu, 30 Sep 2021 11:23:12 PDT    
httpd-docs-2.4.48-3.ph1.x86_64.rpm , sha256 : 2de33e3c9de62631ae1b955defc746d4404cc442cdefd39569e07ab362b804fd , size : 5.5M , build_date : Thu, 30 Sep 2021 11:23:12 PDT    
httpd-tools-2.4.48-3.ph1.x86_64.rpm , sha256 : 397ed8cd0f6fce148dfbe0aba93d7d2b1d7bffca287f7e3034c9b7588633d067 , size : 20K , build_date : Thu, 30 Sep 2021 11:23:12 PDT    
