# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0206    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2019-02-06   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'linux', 'linux-esx'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux - ['[CVE-2019-15927](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15927)', '[CVE-2018-19824](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19824)']    
linux-esx - ['[CVE-2019-15927](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15927)', '[CVE-2018-19824](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19824)']    
### Moderate    
linux - ['[CVE-2018-16862](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16862)', '[CVE-2018-5953](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5953)', '[CVE-2018-19985](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19985)', '[CVE-2018-20169](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20169)', '[CVE-2018-14613](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14613)', '[CVE-2018-14610](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14610)', '[CVE-2018-1120](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1120)', '[CVE-2018-12896](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12896)']   
linux-esx - ['[CVE-2018-16862](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16862)', '[CVE-2018-5953](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5953)', '[CVE-2018-19985](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19985)', '[CVE-2018-20169](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20169)', '[CVE-2018-14613](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14613)', '[CVE-2018-14610](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14610)', '[CVE-2018-1120](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1120)', '[CVE-2018-12896](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12896)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.4.171-1.ph1.noarch.rpm , sha256 : 2c880568c864df3e78446820c9046bf9077f26a6466abd93b2414131ed371422 , size : 1.1M , build_date : Mon, 04 Feb 2019 13:12:53 UTC    
linux-4.4.171-1.ph1.x86_64.rpm , sha256 : d175dac774e4d0d41e05d6d11b8608241876b30f0697ce22720a7f874d4ea8b7 , size : 19M , build_date : Mon, 04 Feb 2019 14:05:42 UTC    
linux-debuginfo-4.4.171-1.ph1.x86_64.rpm , sha256 : e7111f4c322e4b5af8f31b6360bf9c57fea50f3d1b98606788ed093020c6c6e6 , size : 424M , build_date : Mon, 04 Feb 2019 14:05:42 UTC    
linux-dev-4.4.171-1.ph1.x86_64.rpm , sha256 : c2dc97dac73e183dc47d4a5f8de27df5f79eed3a606e5324a380c7b240619440 , size : 10M , build_date : Mon, 04 Feb 2019 14:05:42 UTC    
linux-docs-4.4.171-1.ph1.x86_64.rpm , sha256 : 5e1f39e8a3aea437abe4e700a4386d3f435c6a0e50db2903f6893f0cdf2cfd66 , size : 6.6M , build_date : Mon, 04 Feb 2019 14:05:42 UTC    
linux-drivers-gpu-4.4.171-1.ph1.x86_64.rpm , sha256 : e760a22bbcd311b35ca18d875451c547adc677ff1c13a230cdd207ed495c7f0e , size : 1.5M , build_date : Mon, 04 Feb 2019 14:05:42 UTC    
linux-esx-4.4.171-1.ph1.x86_64.rpm , sha256 : 104547281581d0537b64436f496ab445826854f443a648e35f5d83152a32d2a6 , size : 7.7M , build_date : Mon, 04 Feb 2019 13:49:51 UTC    
linux-esx-debuginfo-4.4.171-1.ph1.x86_64.rpm , sha256 : 23989079253b6dfa40010735e6cc9c8dd0cf727298d392122187685810df709b , size : 190M , build_date : Mon, 04 Feb 2019 13:49:51 UTC    
linux-esx-devel-4.4.171-1.ph1.x86_64.rpm , sha256 : 890b6f5b5311b0d0a8caf6396d175a75e97bfa5b2d98d148e63db39422038b67 , size : 9.8M , build_date : Mon, 04 Feb 2019 13:49:51 UTC    
linux-esx-docs-4.4.171-1.ph1.x86_64.rpm , sha256 : facb1ee6ad63e6753472ac946527b653ac5f3b30ee9acd396dfcf7fd225cc96b , size : 6.6M , build_date : Mon, 04 Feb 2019 13:49:51 UTC    
linux-oprofile-4.4.171-1.ph1.x86_64.rpm , sha256 : b5dd441e1cc0b604d35799784c474b20a0a47c0512c61cfb0442b66ab3607f37 , size : 45K , build_date : Mon, 04 Feb 2019 14:05:42 UTC    
linux-sound-4.4.171-1.ph1.x86_64.rpm , sha256 : f311a4846d6822f3cd26ba0d8259569462748826ad7cfa1e5862b17bf5a0d595 , size : 259K , build_date : Mon, 04 Feb 2019 14:05:42 UTC    
linux-tools-4.4.171-1.ph1.x86_64.rpm , sha256 : a209b56a6f5efd97b99fc8d8d24dd8c57d1298a157eb503ff7124dd746f306ac , size : 826K , build_date : Mon, 04 Feb 2019 14:05:42 UTC    
