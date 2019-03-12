# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0212    
Type : Security   
Severity : {'Moderate', 'Low', 'Critical', 'Important'}    
Issued on : 2019-03-05   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'perl', 'mysql', 'python3', 'keepalived', 'libsolv', 'rsyslog', 'util-linux'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
perl - ['[CVE-2018-18313](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18313)', '[CVE-2018-18311](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18311)']    
### Important    
mysql - ['[CVE-2019-2534](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2534)', '[CVE-2018-3155](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3155)']    
python3 - ['[CVE-2018-20406](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20406)']    
rsyslog - ['[CVE-2018-16881](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16881)']    
### Moderate    
libsolv - ['[CVE-2018-20532](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20532)', '[CVE-2018-20534](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20534)', '[CVE-2018-20533](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20533)']   
### Low   
keepalived - ['[CVE-2018-19044](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19044)']   
util-linux - ['[CVE-2017-2616](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-2616)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
perl-5.24.1-3.ph1.x86_64.rpm , sha256 : b838a0770420842d7c59d6870ef72cde56eff656c260f8578f6842b08baeb25a , size : 18M , build_date : Fri, 01 Mar 2019 13:03:03 UTC    
perl-debuginfo-5.24.1-3.ph1.x86_64.rpm , sha256 : 890ccf71c3f3883a8f6c7fdfb46e69330d87b25f34b9001f6b4c23e1b8a55eae , size : 254K , build_date : Fri, 01 Mar 2019 13:03:03 UTC    
mysql-5.7.25-1.ph1.x86_64.rpm , sha256 : b8f0865d103ba85a652a4eca5bcfb73026e4131e0708da1efa53de0117572e3b , size : 51M , build_date : Fri, 01 Mar 2019 13:21:41 UTC    
mysql-debuginfo-5.7.25-1.ph1.x86_64.rpm , sha256 : 23c4a6c4769020b99e27ef56e9687aedffe383020c6af7b54cc72cd7e90caa48 , size : 3.0M , build_date : Fri, 01 Mar 2019 13:21:41 UTC    
mysql-devel-5.7.25-1.ph1.x86_64.rpm , sha256 : cf2a61517fc3b13a1ed98ee22fa193b0097d62f5510c93345a9a73bbd58e6158 , size : 1.9M , build_date : Fri, 01 Mar 2019 13:21:41 UTC    
python3-3.5.6-3.ph1.x86_64.rpm , sha256 : 40022a0cbac2d4e21cc994411ccda03751a1b041b30c1153bf9649ba3bb71630 , size : 1.1M , build_date : Fri, 01 Mar 2019 13:05:25 UTC    
python3-tools-3.5.6-3.ph1.x86_64.rpm , sha256 : 655771e5b5ef95fc16510e2c283582d8d58d5397c3ffb15da4a77a0f0f1fc6ea , size : 166K , build_date : Fri, 01 Mar 2019 13:05:25 UTC    
python3-libs-3.5.6-3.ph1.x86_64.rpm , sha256 : fb3bcbc1f478b8aefb78c49035f15cdcd7db27bf107510da8b582bf35010cc01 , size : 9.8M , build_date : Fri, 01 Mar 2019 13:05:25 UTC    
python3-debuginfo-3.5.6-3.ph1.x86_64.rpm , sha256 : 36a93979f2aff2c2a66651edb28e2dc6e44c5c902bc1e7abc8e33ded75d455c7 , size : 7.2M , build_date : Fri, 01 Mar 2019 13:05:25 UTC    
python3-devel-3.5.6-3.ph1.x86_64.rpm , sha256 : c4db3a057a06a2409618a8fa69dc05a1a0a1f57aaf569cb99629194269ac250d , size : 156K , build_date : Fri, 01 Mar 2019 13:05:25 UTC    
keepalived-debuginfo-1.3.5-2.ph1.x86_64.rpm , sha256 : 09b797733ce435394f278395a32f104be81d60edac8c0343d108edfd11f3a2c1 , size : 970K , build_date : Fri, 01 Mar 2019 13:09:38 UTC    
keepalived-1.3.5-2.ph1.x86_64.rpm , sha256 : 7f822bf48964d9d2c71b8c7058c104ff775a08b7cc049af9eff84ca067ef2142 , size : 276K , build_date : Fri, 01 Mar 2019 13:09:38 UTC    
libsolv-0.6.19-6.ph1.x86_64.rpm , sha256 : c82e153bbd813ffc25c811d87a24d3006e15a96ef965a699e0f958a8db90fce4 , size : 425K , build_date : Fri, 01 Mar 2019 13:08:47 UTC    
libsolv-debuginfo-0.6.19-6.ph1.x86_64.rpm , sha256 : ddb4e337f7e8d5b842b062b68ad53ca38335b7e6b4dc7748655a0b5c7ef20f07 , size : 44K , build_date : Fri, 01 Mar 2019 13:08:47 UTC    
rsyslog-8.15.0-9.ph1.x86_64.rpm , sha256 : 941711f0b446e6f17c2a46c11d0a3cf919e7d521a9aabc4638d8e8f4bb8b43e9 , size : 694K , build_date : Fri, 01 Mar 2019 13:12:48 UTC    
rsyslog-debuginfo-8.15.0-9.ph1.x86_64.rpm , sha256 : 9a7d7239b63efdaf2aca944710418cb5ccb349fa28f0c107b8dc9139f3f6c669 , size : 2.8M , build_date : Fri, 01 Mar 2019 13:12:48 UTC    
util-linux-debuginfo-2.27.1-4.ph1.x86_64.rpm , sha256 : 8f00bef82d546a6f1d87e107ce0068ed8196d45cb2663153def2c6a96fb36416 , size : 4.8M , build_date : Fri, 01 Mar 2019 13:01:34 UTC    
util-linux-lang-2.27.1-4.ph1.x86_64.rpm , sha256 : 4f61ac31c66232f7d1517fbf80f6946f0442ae0184fbb0ad0eb0185972760ddc , size : 1.8M , build_date : Fri, 01 Mar 2019 13:01:34 UTC    
util-linux-devel-2.27.1-4.ph1.x86_64.rpm , sha256 : ec74597f3269f469c79157f38dd97b0c6c660634d58ac3fe39b9a10080909710 , size : 26K , build_date : Fri, 01 Mar 2019 13:01:34 UTC    
util-linux-2.27.1-4.ph1.x86_64.rpm , sha256 : 19ef49ee6c8f503f8ba444c3cfc458fcd5af623762cd00d6a4466368204e08b8 , size : 2.2M , build_date : Fri, 01 Mar 2019 13:01:34 UTC    
