# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0252    
Type : Security   
Severity : {'Moderate', 'Critical'}    
Issued on : 2020-06-10   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'systemd', 'glib-networking'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
systemd - ['[CVE-2020-13776](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13776)']    
### Moderate    
glib-networking - ['[CVE-2020-13645](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13645)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
systemd-devel-233-27.ph2.x86_64.rpm , sha256 : 0c44b659be833fdd527625b7fc65f84e7fd13fc70d5fcade0e6f1de066e67c8a , size : 252K , build_date : Wed, 10 Jun 2020 03:01:23 UTC    
systemd-233-27.ph2.x86_64.rpm , sha256 : 4908c015224c5c5830a5bb28e54f3b85ad4e4568412bc03b7d611a91a556b736 , size : 6.0M , build_date : Wed, 10 Jun 2020 03:01:23 UTC    
systemd-lang-233-27.ph2.x86_64.rpm , sha256 : fb04a8e2571c6d6e7411462f46af813328f912d8d744f558710ff10bbdd48c0c , size : 79K , build_date : Wed, 10 Jun 2020 03:01:23 UTC    
glib-networking-2.50.0-2.ph2.x86_64.rpm , sha256 : dca4b8c702b5b7b57010b867c4bd8457cf9d38eca90a53582c50c44e39bacfed , size : 83K , build_date : Wed, 10 Jun 2020 02:59:10 UTC    
glib-networking-lang-2.50.0-2.ph2.x86_64.rpm , sha256 : ae0f5aeac50068f53a5094f9af49449b2001a21f776da414fdb5d6dd2065b5fd , size : 65K , build_date : Wed, 10 Jun 2020 02:59:10 UTC    

