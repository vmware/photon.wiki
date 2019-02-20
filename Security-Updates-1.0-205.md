# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0205    
Type : Security   
Severity : {'Critical', 'Important', 'Moderate', 'Low'}    
Issued on : 2019-02-04   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'linux', 'paramiko', 'curl', 'elasticsearch', 'kibana', 'systemd', 'ruby', 'linux-esx'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
ruby - ['[CVE-2018-16395](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16395)']    
curl - ['[CVE-2018-14618](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14618)', '[CVE-2018-16839](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16839)']    
### Important    
linux - ['[CVE-2018-19824](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19824)']    
paramiko - ['[CVE-2018-1000805](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000805)']    
elasticsearch - ['[CVE-2018-3831](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3831)']    
systemd - ['[CVE-2018-16865](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16865)', '[CVE-2018-16864](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16864)']    
ruby - ['[CVE-2018-16396](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16396)']    
linux-esx - ['[CVE-2018-19824](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19824)']    
### Moderate    
kibana - ['[CVE-2018-3830](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3830)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'systemd', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.4.171-1.ph1.noarch.rpm , sha256 : f1a9bfba3e2349848cc079fd6a05c199881ca9797dd24783771534ae77eb64e2 , size : 1.1M , build_date : Fri, 01 Feb 2019 13:16:22 UTC    
linux-drivers-gpu-4.4.171-1.ph1.x86_64.rpm , sha256 : a2484a6d9ade00118582961823a3fa0a6ab70fc65d6cc8f86303665591f6ea70 , size : 1.5M , build_date : Fri, 01 Feb 2019 14:11:00 UTC    
linux-docs-4.4.171-1.ph1.x86_64.rpm , sha256 : 96ea98db28dd46218ecb3a41c12c100b2dded0e7e333276795bb6678e8b7f2a0 , size : 6.6M , build_date : Fri, 01 Feb 2019 14:11:00 UTC    
linux-oprofile-4.4.171-1.ph1.x86_64.rpm , sha256 : 5ca0e11f074a77967920b67216b9b5ed47928b0d557d69c379697aced16696e2 , size : 45K , build_date : Fri, 01 Feb 2019 14:11:00 UTC    
linux-tools-4.4.171-1.ph1.x86_64.rpm , sha256 : c051e81f90d5bd1c17be4f2649c3abe476e293d5156e345b0facd1ff17a2381e , size : 826K , build_date : Fri, 01 Feb 2019 14:11:00 UTC    
linux-debuginfo-4.4.171-1.ph1.x86_64.rpm , sha256 : 1cd9e8f774887581257b8aec6f0ad2db6eb37159240dd6b848eb87d78b56f4fc , size : 424M , build_date : Fri, 01 Feb 2019 14:11:00 UTC    
linux-esx-debuginfo-4.4.171-1.ph1.x86_64.rpm , sha256 : 1d9fee6aae801a8e1f2efa0ff77926aba60769d65c06c338ec45af74a3f6d011 , size : 190M , build_date : Fri, 01 Feb 2019 13:46:57 UTC    
linux-4.4.171-1.ph1.x86_64.rpm , sha256 : 0b0af11b1e27dd3ce7fa1652ec369e465b6d03532d9154a902d93172d599f2b4 , size : 19M , build_date : Fri, 01 Feb 2019 14:11:00 UTC    
linux-esx-4.4.171-1.ph1.x86_64.rpm , sha256 : 5eea868ac1e99c0524be70e3ec318ce009073fdf10f2ac951300860ba6387972 , size : 7.7M , build_date : Fri, 01 Feb 2019 13:46:57 UTC    
linux-esx-docs-4.4.171-1.ph1.x86_64.rpm , sha256 : bafc30ed487b17e3310cf7d18bb1146b0c93917454584aa75369cb5ac21f320d , size : 6.6M , build_date : Fri, 01 Feb 2019 13:46:57 UTC    
linux-sound-4.4.171-1.ph1.x86_64.rpm , sha256 : 459aca73071c1d8153f3728a5c1b04c714cbfefd8aea5962861b876b199aaef8 , size : 259K , build_date : Fri, 01 Feb 2019 14:11:00 UTC    
linux-esx-devel-4.4.171-1.ph1.x86_64.rpm , sha256 : cd9b513372a673e2c078c3f215a6b936b072c90e7c28a0f2b1b5a2a586af15d6 , size : 9.8M , build_date : Fri, 01 Feb 2019 13:46:57 UTC    
linux-dev-4.4.171-1.ph1.x86_64.rpm , sha256 : e628057256d3a068592dff2da1f6f7ed523b34b76937140810487c08c2ca4e6e , size : 10M , build_date : Fri, 01 Feb 2019 14:11:00 UTC    
paramiko-1.17.6-2.ph1.noarch.rpm , sha256 : d79fe86084fab58e32af6c4794187b87d34f687ee0fac003ec64bf2d30d791a0 , size : 356K , build_date : Fri, 01 Feb 2019 13:23:42 UTC    
python3-paramiko-1.17.6-2.ph1.noarch.rpm , sha256 : b75dc559d58becbf073803570f511eaca568b63a863a35ae279f13c017b9a981 , size : 381K , build_date : Fri, 01 Feb 2019 13:23:42 UTC    
curl-7.59.0-5.ph1.x86_64.rpm , sha256 : 69498181eb27f43454bde2b4ab789834ae50683947d6725b6fc4aaad4a5235fc , size : 1.1M , build_date : Fri, 01 Feb 2019 13:25:45 UTC    
curl-debuginfo-7.59.0-5.ph1.x86_64.rpm , sha256 : 7e9a5e409f5339d44d2fa507b84280074ecfd02c9d3ef4883cf02c6d8ae07d5e , size : 35K , build_date : Fri, 01 Feb 2019 13:25:45 UTC    
elasticsearch-6.4.1-1.ph1.x86_64.rpm , sha256 : 237bc8d3cfb275801c218960640a93c953f2dc01f1f86265f6eeba3ef6d0ff30 , size : 33M , build_date : Fri, 01 Feb 2019 14:06:39 UTC    
kibana-6.4.1-1.ph1.x86_64.rpm , sha256 : a192f42b1003b06060bd19d778f703d49136fd467036075ab0f2ea44b589e140 , size : 58M , build_date : Fri, 01 Feb 2019 15:49:53 UTC    
systemd-debuginfo-228-50.ph1.x86_64.rpm , sha256 : 8a6d1848b73098220a4b1a2c27498d70f59e7de1facfb13438c444c92fed8613 , size : 67M , build_date : Fri, 01 Feb 2019 13:32:02 UTC    
systemd-228-50.ph1.x86_64.rpm , sha256 : a4e5f44acc202eaf3c5633ccdd17066dc0ad4a65ff8d0768f6236cc1d1561b18 , size : 13M , build_date : Fri, 01 Feb 2019 13:32:02 UTC    
rubygem-libxml-ruby-3.0.0-3.ph1.x86_64.rpm , sha256 : 7d39d6cb4e094b02f436b9665f23bf3c655723a60789cd595675f11cfdb82751 , size : 880K , build_date : Fri, 01 Feb 2019 13:35:53 UTC    
ruby-debuginfo-2.5.3-1.ph1.x86_64.rpm , sha256 : c6e06f8fd5e728076213c4f52c7f27c91e9b58272e49802a1b243dd6a22db403 , size : 12M , build_date : Fri, 01 Feb 2019 13:33:52 UTC    
ruby-2.5.3-1.ph1.x86_64.rpm , sha256 : 6fa45ccf7ac839206950c3748a8ecf8a3ccbbe2bbdf0b87510621a4b19022575 , size : 9.4M , build_date : Fri, 01 Feb 2019 13:33:52 UTC    
linux-esx-debuginfo-4.4.171-1.ph1.x86_64.rpm , sha256 : 1d9fee6aae801a8e1f2efa0ff77926aba60769d65c06c338ec45af74a3f6d011 , size : 190M , build_date : Fri, 01 Feb 2019 13:46:57 UTC    
linux-esx-4.4.171-1.ph1.x86_64.rpm , sha256 : 5eea868ac1e99c0524be70e3ec318ce009073fdf10f2ac951300860ba6387972 , size : 7.7M , build_date : Fri, 01 Feb 2019 13:46:57 UTC    
linux-esx-docs-4.4.171-1.ph1.x86_64.rpm , sha256 : bafc30ed487b17e3310cf7d18bb1146b0c93917454584aa75369cb5ac21f320d , size : 6.6M , build_date : Fri, 01 Feb 2019 13:46:57 UTC    
linux-esx-devel-4.4.171-1.ph1.x86_64.rpm , sha256 : cd9b513372a673e2c078c3f215a6b936b072c90e7c28a0f2b1b5a2a586af15d6 , size : 9.8M , build_date : Fri, 01 Feb 2019 13:46:57 UTC    

