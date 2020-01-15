# [Critical] Photon OS Security Update    
## Summary      
Advisory ID : PHSA-2019-1.0-0263     
Type : Security      
Severity : {'Critical', 'Important'}        
Issued on : 2019-12-27      
Affected Versions : Photon OS 1.0       

## Details
An update of {'libxslt', 'haproxy', 'sysstat', 'ruby', 'libssh2', 'git'} packages of Photon OS has been released.       

## Affected Packages:
### Critical
ruby - ['[CVE-2019-15845](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15845)', '[CVE-2019-16255](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16255)']     
sysstat - ['[CVE-2019-19725](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19725)']       
haproxy - ['[CVE-2019-19330](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19330)']       
git - ['[CVE-2019-19604](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19604)']      
### Important
libxslt - ['[CVE-2019-5815](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-5815)']       
ruby - ['[CVE-2019-16201](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16201)']     
libssh2 - ['[CVE-2019-17498](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17498)']      

## Solution
Update the affected packages (tdnf update _package_)    
## Updated Packages Information
libxslt-1.1.29-8.ph1.x86_64.rpm , sha256 : 2819147e084b16d2bec5ca19649c2641dd985e5cdd9a293fe7ba69b4a06b26c3 , size : 175K , build_date : Sat, 21 Dec 2019 01:51:49 UTC          
libxslt-debuginfo-1.1.29-8.ph1.x86_64.rpm , sha256 : 5a600a6ebd534971f7c662b6165bb63a4a0af83900e7275bca847c1b64ce0bde , size : 634K , build_date : Sat, 21 Dec 2019 01:51:49 UTC       
libxslt-devel-1.1.29-8.ph1.x86_64.rpm , sha256 : 48ad05698cf42aecedd42cf6a1453ba3b1dd58c015878c00c04095b28bc930cc , size : 335K , build_date : Sat, 21 Dec 2019 01:51:49 UTC      
libxslt-1.1.29-8.ph1.src.rpm , sha256 : 43f66d72d8d6a49a29ca36b665603dc699366f878ac68d126604f1b498cdfbdf , size : 3.3M , build_date : Sat, 21 Dec 2019 01:51:49 UTC        
haproxy-2.0.10-1.ph1.x86_64.rpm , sha256 : 0a401a513c50971ae6702959c060968e1a7c9e1433885f00c5c59fa8896e7d3a , size : 878K , build_date : Sat, 21 Dec 2019 01:52:46 UTC     
haproxy-debuginfo-2.0.10-1.ph1.x86_64.rpm , sha256 : 3fadf98b4f994bf3868056a3497e4ef19e20789a95152edd09f6bfffdf868074 , size : 5.6M , build_date : Sat, 21 Dec 2019 01:52:46 UTC   
haproxy-doc-2.0.10-1.ph1.x86_64.rpm , sha256 : c75487fc11080d9126cb3924c785b6f503b34d90a70909a73473b67b237714ad , size : 398K , build_date : Sat, 21 Dec 2019 01:52:46 UTC      
haproxy-2.0.10-1.ph1.src.rpm , sha256 : 6b2acdc3b0fed46df7d3720cbfdaa69d6a6d5a6b224b2d1ce4ad9bbfc1af8f97 , size : 2.5M , build_date : Sat, 21 Dec 2019 01:52:46 UTC  
sysstat-12.2.0-1.ph1.x86_64.rpm , sha256 : 9b3758373c5169dd46db8b05a1d3e5d81e405953ea08787213323fc427da955a , size : 532K , build_date : Sat, 21 Dec 2019 01:51:36 UTC   
sysstat-12.2.0-1.ph1.src.rpm , sha256 : f38f36eea1397affc0dd98b48cf0dfb5990cdc35c8b4f79d6876b73f566dfd66 , size : 694K , build_date : Sat, 21 Dec 2019 01:51:36 UTC     
ruby-debuginfo-2.5.7-1.ph1.x86_64.rpm , sha256 : f87c91d6e489669c0464c6aa95bd010ec584db71bdd8fbcccc272fd0506e7eb9 , size : 12M , build_date : Sat, 21 Dec 2019 01:56:00 UTC   
ruby-2.5.7-1.ph1.x86_64.rpm , sha256 : 00a7c69d96c0ddb5393695e1d40d45ef29245de9ff612b2b03d0a4a76a877836 , size : 9.2M , build_date : Sat, 21 Dec 2019 01:56:00 UTC    
ruby-2.5.7-1.ph1.src.rpm , sha256 : 61b02fed235d0a8043d1d25a92e75f696f1bca03cf758ccd35b32fbe2e651079 , size : 13M , build_date : Sat, 21 Dec 2019 01:56:00 UTC     
libssh2-debuginfo-1.9.0-2.ph1.x86_64.rpm , sha256 : 2831aa99c89b44cd8116d10d2d94b3028fb4e7fa9c626716210982edc14651ee , size : 484K , build_date : Sat, 21 Dec 2019 01:51:52 UTC    
libssh2-1.9.0-2.ph1.x86_64.rpm , sha256 : ed634de31d294330daf09f6cc1b507713b27cb6733be3c4350b9c7c08c2f377d , size : 109K , build_date : Sat, 21 Dec 2019 01:51:52 UTC      
libssh2-devel-1.9.0-2.ph1.x86_64.rpm , sha256 : e5e27bba7f4055faa4c7a35c5e437a47276ad361f681b37e607ce4e809415c83 , size : 132K , build_date : Sat, 21 Dec 2019 01:51:52 UTC      
libssh2-1.9.0-2.ph1.src.rpm , sha256 : a268c7c68dccbd3ba43949a643bef24a84b785bceb64b4f00e52b8aab43034c5 , size : 876K , build_date : Sat, 21 Dec 2019 01:51:52 UTC      
git-debuginfo-2.23.1-1.ph1.x86_64.rpm , sha256 : f07864167d311f161d23f953ed1e87335c617716ce1381494a27a7fd4eff8238 , size : 40M , build_date : Sat, 21 Dec 2019 01:53:44 UTC     
git-lang-2.23.1-1.ph1.x86_64.rpm , sha256 : 01cf72551b5f1cc69a4b117a200cd622908b107d323b3ececdedcb927130f274 , size : 2.0M , build_date : Sat, 21 Dec 2019 01:53:44 UTC      
git-2.23.1-1.ph1.x86_64.rpm , sha256 : a2294db086f5e9d712a1f3b7f74f2f30ec05ee0e16f6f239540ac90d2ed29b0d , size : 13M , build_date : Sat, 21 Dec 2019 01:53:44 UTC      
git-2.23.1-1.ph1.src.rpm , sha256 : 4183e9cda2705194242650f1531d5b02b50d39ecb192a9792a84c612bca4c512 , size : 5.5M , build_date : Sat, 21 Dec 2019 01:53:44 UTC       

