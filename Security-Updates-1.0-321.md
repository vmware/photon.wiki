# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-1.0-0321    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2020-09-05   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'elasticsearch', 'kibana', 'postgresql'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
postgresql - ['[CVE-2020-14350](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14350)', '[CVE-2020-14349](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14349)']    
### Moderate    
kibana - ['[CVE-2020-7017](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-7017)', '[CVE-2020-7016](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-7016)']   
elasticsearch - ['[CVE-2020-7019](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-7019)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
elasticsearch-6.8.12-1.ph1.x86_64.rpm , sha256 : 7a9d877641db3918c4307eeb0ef62a025523bc37be63fc1555b992f5062fa7f6 , size : 65M , build_date : Sat, 05 Sep 2020 03:43:58 UTC    
kibana-6.8.12-1.ph1.x86_64.rpm , sha256 : 14e45dd7799fe01a7589192783259572f2c95abf8d35046f4d9d355ae8198f15 , size : 70M , build_date : Sat, 05 Sep 2020 04:32:22 UTC    
postgresql-9.6.19-1.ph1.x86_64.rpm , sha256 : 2233cd0a4bb17fe5ef2cb4efdea233574fc431c61707c2844ac932b427adc8bf , size : 5.7M , build_date : Sat, 05 Sep 2020 03:53:07 UTC    
postgresql-devel-9.6.19-1.ph1.x86_64.rpm , sha256 : 33d200a00b9dedbe3cd6b5e562791851f4897da23688402089673dbcbc5061d2 , size : 944K , build_date : Sat, 05 Sep 2020 03:53:07 UTC    
postgresql-libs-9.6.19-1.ph1.x86_64.rpm , sha256 : 40097000ded1bf3f9fb9e2b840a82d1a65737709049e867c973a93689a62d107 , size : 1.2M , build_date : Sat, 05 Sep 2020 03:53:07 UTC    

