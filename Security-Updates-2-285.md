# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0285    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2020-09-19   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'cifs-utils', 'gnutls', 'envoy', 'kubernetes', 'libxml2'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
libxml2 - ['[CVE-2020-24977](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-24977)']    
### Important    
cifs-utils - ['[CVE-2020-14342](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14342)']    
gnutls - ['[CVE-2020-11501](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11501)']    
envoy - ['[CVE-2020-8663](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8663)', '[CVE-2020-12605](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12605)', '[CVE-2020-12603](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12603)']    
### Moderate    
kubernetes - ['[CVE-2020-8559](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8559)', '[CVE-2020-8555](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8555)', '[CVE-2019-11252](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11252)', '[CVE-2020-8557](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8557)']   
envoy - ['[CVE-2020-15104](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-15104)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
cifs-utils-6.7-2.ph2.x86_64.rpm , sha256 : ba3e0ffd959de15225fd1ab328c567f38a92e658b3cb827a40f4971fc6d929ca , size : 38K , build_date : Fri, 18 Sep 2020 02:59:23 UTC    
cifs-utils-devel-6.7-2.ph2.x86_64.rpm , sha256 : a993813a10212bb44e9b2e47cb942552a3abbf83c5c796b938e7f64756569edd , size : 8.7K , build_date : Fri, 18 Sep 2020 02:59:23 UTC    
envoy-1.14.4-1.ph2.x86_64.rpm , sha256 : a9c156879741ed892a8db5c78dfd023b90c2dc275d45bda5f93cfdca6ae2e0c4 , size : 25M , build_date : Fri, 18 Sep 2020 03:31:05 UTC    
gnutls-3.5.15-5.ph2.x86_64.rpm , sha256 : 9e6c1d6cbfa57eb190912a4377093e2767b31cadcc1aa8f4a8b151899720262c , size : 1.2M , build_date : Fri, 18 Sep 2020 03:01:15 UTC    
gnutls-devel-3.5.15-5.ph2.x86_64.rpm , sha256 : 09b539d45e057cefb42f3e528120d343d32e39123e22efb8c483aac286a88867 , size : 1.1M , build_date : Fri, 18 Sep 2020 03:01:15 UTC    
kubernetes-1.17.11-1.ph2.x86_64.rpm , sha256 : 2b56e7e58d20a6a135ac44b955a94fddb44cd039efad26d85ec997370c6058e4 , size : 143M , build_date : Fri, 18 Sep 2020 03:21:13 UTC    
kubernetes-kubeadm-1.17.11-1.ph2.x86_64.rpm , sha256 : 9b5a2b7b7c14ddac3c0feafd8628e33a39e067dae190b4605a5accfa7f4b7f96 , size : 12M , build_date : Fri, 18 Sep 2020 03:21:13 UTC    
kubernetes-kubectl-extras-1.17.11-1.ph2.x86_64.rpm , sha256 : b43613aae390c3e9d2e6f17a7aad9018e67a0e55c6af4d02dbf5b78e08b2d365 , size : 38M , build_date : Fri, 18 Sep 2020 03:21:13 UTC    
kubernetes-pause-1.17.11-1.ph2.x86_64.rpm , sha256 : c31c8886d0b5839b3888d926e4e52838b21387229e8a023ddf23ec025312eab3 , size : 281K , build_date : Fri, 18 Sep 2020 03:21:13 UTC    
libxml2-2.9.10-3.ph2.x86_64.rpm , sha256 : c1f3225f516be819d87b80a4033d0648efb22cd2d2f7804474ce594314c83793 , size : 1.6M , build_date : Fri, 18 Sep 2020 02:59:42 UTC    
libxml2-devel-2.9.10-3.ph2.x86_64.rpm , sha256 : 2cc3a6d8098aeec107f77546435632ecd28c30ff71f3cae04ec4b18a636d6be3 , size : 95K , build_date : Fri, 18 Sep 2020 02:59:42 UTC    
libxml2-python-2.9.10-3.ph2.x86_64.rpm , sha256 : 791f079d8467483fac7ebf6b39fd50a1b935ba83498cad668f12027799019854 , size : 188K , build_date : Fri, 18 Sep 2020 02:59:42 UTC    
python3-libxml2-2.9.10-3.ph2.x86_64.rpm , sha256 : 07554cfcd2a8cc28ab81de5621bee9a102682dcb657928a18bc6a9e465182134 , size : 188K , build_date : Fri, 18 Sep 2020 02:59:42 UTC    

