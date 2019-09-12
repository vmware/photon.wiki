# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0249    
Type : Security   
Severity : {'Low', 'Important'}    
Issued on : 2019-09-03   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'haproxy', 'tcpdump', 'redis', 'dbus'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
haproxy - ['[CVE-2019-14241](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14241)']    
redis - ['[CVE-2019-10193](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10193)']    
### Low   
tcpdump - ['[CVE-2019-1010220](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1010220)']   
dbus - ['[CVE-2014-7824](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2014-7824)', '[CVE-2015-0245](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2015-0245)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
haproxy-debuginfo-2.0.3-1.ph1.x86_64.rpm , sha256 : 1e3fc00131fb54d8048c2578d1ff28136e938993f73e7377b16ae164c2ed8bf1 , size : 5.6M , build_date : Sat, 31 Aug 2019 04:09:20 UTC    
haproxy-2.0.3-1.ph1.x86_64.rpm , sha256 : c17bd8c9de9de22c9102ba53c88d22ef014fecf7534e5e71e820ff8f3e19f641 , size : 866K , build_date : Sat, 31 Aug 2019 04:09:20 UTC    
haproxy-doc-2.0.3-1.ph1.x86_64.rpm , sha256 : b0b48f700b9d7d1964d2e62c027a75660ffae404da0ac814bc9663871c3996fd , size : 396K , build_date : Sat, 31 Aug 2019 04:09:20 UTC    
tcpdump-4.9.2-3.ph1.x86_64.rpm , sha256 : 9362f765b1e29ec2a850f2722ad3d837ed35c39e36e8a97e9e33235f717db651 , size : 889K , build_date : Sat, 31 Aug 2019 04:09:21 UTC    
tcpdump-debuginfo-4.9.2-3.ph1.x86_64.rpm , sha256 : 116d99fa37c5d080e422b259cc6160a5d036b8a4547d4b7bc87629de66c961db , size : 2.3M , build_date : Sat, 31 Aug 2019 04:09:21 UTC    
redis-debuginfo-4.0.14-1.ph1.x86_64.rpm , sha256 : 54da3384e78a32b20fe071d7346289b59397ea208b15230083f44c57ae766631 , size : 6.6M , build_date : Sat, 31 Aug 2019 04:09:30 UTC    
redis-4.0.14-1.ph1.x86_64.rpm , sha256 : 36741f8913fe8b82fd985b67cfb54fe839a0a02ebbd94e6b9645f12f8413eced , size : 2.5M , build_date : Sat, 31 Aug 2019 04:09:30 UTC    
dbus-debuginfo-1.13.6-1.ph1.x86_64.rpm , sha256 : a902e3a7dce0c9d7572506ddc4cdf806aadc8642297fd58a57b53de74f6c3398 , size : 73K , build_date : Sat, 31 Aug 2019 04:08:18 UTC    
dbus-1.13.6-1.ph1.x86_64.rpm , sha256 : 43c3c3227853ee88ed9ac9651da07dc250dfded2bb0539d9f1961520cd3fafca , size : 693K , build_date : Sat, 31 Aug 2019 04:08:18 UTC    
dbus-devel-1.13.6-1.ph1.x86_64.rpm , sha256 : 856f60ebf7dbcf62de0be5e3c196f774f4faa92e5a013180d87a043992254909 , size : 217K , build_date : Sat, 31 Aug 2019 04:08:18 UTC    

