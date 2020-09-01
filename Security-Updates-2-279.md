# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0279    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2020-08-29   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'net-snmp', 'ntp', 'bindutils'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
net-snmp - ['[CVE-2020-15862](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-15862)', '[CVE-2020-15861](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-15861)']    
bindutils - ['[CVE-2020-8623](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8623)']    
### Moderate    
ntp - ['[CVE-2020-15025](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-15025)']   
bindutils - ['[CVE-2020-8624](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8624)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
bindutils-9.16.6-1.ph2.x86_64.rpm , sha256 : 1613748a5d0e05c364c756937f544b00b8ee4338b75f27ae455f3cb0ce7722b3 , size : 3.5M , build_date : Sat, 29 Aug 2020 04:04:14 UTC    
net-snmp-5.7.3-15.ph2.x86_64.rpm , sha256 : 1fe63e4de44ec9d07f5ef8a1afd249c9c51b130928db9246f6a77c8f14a8cdea , size : 2.8M , build_date : Sat, 29 Aug 2020 04:06:19 UTC    
net-snmp-devel-5.7.3-15.ph2.x86_64.rpm , sha256 : 54101eed41ffcfcd26d8ce2aec878495c8148adbaef5f0fe8ba0350acfaa0590 , size : 785K , build_date : Sat, 29 Aug 2020 04:06:19 UTC    
ntp-4.2.8p14-2.ph2.x86_64.rpm , sha256 : ac0f48c1c2fcb5d5627b438803865ad03d45a23bb9490e85c13cd168c5ae8893 , size : 3.6M , build_date : Sat, 29 Aug 2020 04:04:28 UTC    
ntp-perl-4.2.8p14-2.ph2.x86_64.rpm , sha256 : 80185819824f3d8ca17cb1ccbd01af2f5f7f6627f5172d717ada1784e24e1f09 , size : 26K , build_date : Sat, 29 Aug 2020 04:04:28 UTC    
