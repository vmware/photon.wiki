# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0134    
Type : Security   
Severity : {'Low', 'Important'}    
Issued on : 2019-02-25   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'glibc', 'binutils', 'rsyslog', 'keepalived'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
glibc - ['[CVE-2018-19591](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19591)']    
binutils - ['[CVE-2018-19931](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19931)', '[CVE-2018-1000876](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000876)']    
rsyslog - ['[CVE-2018-16881](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16881)']    
### Low   
keepalived - ['[CVE-2018-19044](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19044)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
glibc-iconv-2.26-14.ph2.x86_64.rpm , sha256 : 84be1c8b0cd7c4c9e5f563989fae6e8885ee7c3a0fea5a151480cf3883ea9cc2 , size : 2.6M , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-devel-2.26-14.ph2.x86_64.rpm , sha256 : ace8f4b70af16a1437f3d765e4b05f5afdfc07dfc993ff229d1da2f2f8537b6f , size : 3.0M , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-debuginfo-2.26-14.ph2.x86_64.rpm , sha256 : b6e36a1236a537e58e026a0590212fb875d79b312660ca588edf4dfb81fce1ca , size : 17M , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-2.26-14.ph2.x86_64.rpm , sha256 : 7f731aba9e787e8249ede2eb137d37881daedd9220caa3731d47c75b56d89a6f , size : 3.4M , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-tools-2.26-14.ph2.x86_64.rpm , sha256 : 4f91c89bce240464f45632fe62b9bdbed58d923ff2c17b030429e53240c31162 , size : 392K , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-lang-2.26-14.ph2.x86_64.rpm , sha256 : bdd54f60c4a3343b93c1da7077cf73234a623e25720db9c74d67feb9b4488423 , size : 1.4M , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-i18n-2.26-14.ph2.x86_64.rpm , sha256 : 9d53d6afd871a6e99c4618d9fe73f3fdf4f192224ce4584b28396518e3465ba9 , size : 3.4M , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-nscd-2.26-14.ph2.x86_64.rpm , sha256 : 07f6091ac5e90a138bf5e06d531479e0a978d25254bf2f846352e9e0879e0b63 , size : 80K , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
binutils-devel-2.31-3.ph2.x86_64.rpm , sha256 : 5554ac12182f5fdae16194b9bea8673ef6e7eb83a4e9634be914207ad7320b4c , size : 956K , build_date : Sat, 23 Feb 2019 15:35:07 UTC    
binutils-2.31-3.ph2.x86_64.rpm , sha256 : 413b97dada55f00ccce1d04a531763cb790724ec95e8e6ef9cf583ce434c1df1 , size : 8.5M , build_date : Sat, 23 Feb 2019 15:35:07 UTC    
binutils-debuginfo-2.31-3.ph2.x86_64.rpm , sha256 : a479db744364ae3c7042c6a0b58e9b2ab6db00e2ec26bc380ede7fe28ae9130a , size : 44M , build_date : Sat, 23 Feb 2019 15:35:07 UTC    
rsyslog-8.26.0-7.ph2.x86_64.rpm , sha256 : aeff9f9ac2d8a4523a5322bd60308c1bc5ecbb7980e8cfb477ce6889a04976ac , size : 731K , build_date : Sun, 24 Feb 2019 22:57:49 UTC    
rsyslog-debuginfo-8.26.0-7.ph2.x86_64.rpm , sha256 : c24eb3834c2dcec9c777c9859a795a48b63ab9c2693a16e71f68b7c8881d8ff6 , size : 3.0M , build_date : Sun, 24 Feb 2019 22:57:49 UTC    
keepalived-debuginfo-1.3.5-3.ph2.x86_64.rpm , sha256 : 7fb33a21cc575c8034bb867ec786cabae49795d9920d7221afde70e192835788 , size : 1.3M , build_date : Sun, 24 Feb 2019 22:56:46 UTC    
keepalived-1.3.5-3.ph2.x86_64.rpm , sha256 : 03c63dacabed3180da3b7fd325254242de3aacb4e14182e5fce84a34f7989373 , size : 276K , build_date : Sun, 24 Feb 2019 22:56:46 UTC    
