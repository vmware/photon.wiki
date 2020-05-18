# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-1.0-0293    
Type : Security   
Severity : {'Moderate', 'Important'}    
Issued on : 2020-05-12   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'linux-esx', 'glibc', 'openldap', 'git', 'linux'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
openldap - ['[CVE-2020-12243](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12243)']    
git - ['[CVE-2020-11008](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11008)']    
### Moderate    
linux-esx - ['[CVE-2020-10711](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10711)']   
glibc - ['[CVE-2016-10739](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2016-10739)']   
linux - ['[CVE-2020-10711](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10711)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'glibc', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-esx-4.4.221-3.ph1.x86_64.rpm , sha256 : 20d6ab877535506bd7f410b33aa5728c2e9bce01dcb3d7b7d07d475201ebe3b8 , size : 7.7M , build_date : Tue, 12 May 2020 21:36:14 UTC    
linux-esx-devel-4.4.221-3.ph1.x86_64.rpm , sha256 : 91e8694ac935d081d1fd5714389fde0efde82fa7624d4af7177bdf90a59b2e04 , size : 9.8M , build_date : Tue, 12 May 2020 20:41:09 UTC    
linux-esx-docs-4.4.221-3.ph1.x86_64.rpm , sha256 : 4300191f2a009d7b5f4bf2e88d8cc2617f88489ec6eb712fe211e219d484652f , size : 6.6M , build_date : Tue, 12 May 2020 20:41:09 UTC    
glibc-2.22-27.ph1.x86_64.rpm , sha256 : 697594e69a8b200402a44130868d299625b7607530e07a506a70a148fe8dce71 , size : 19M , build_date : Tue, 12 May 2020 20:26:33 UTC    
glibc-lang-2.22-27.ph1.x86_64.rpm , sha256 : 4f159cbb7a8f3ec74c9e8cc64acd74adf24566513e74ac7370959130d8ec5dce , size : 1.4M , build_date : Tue, 12 May 2020 20:26:33 UTC    
glibc-devel-2.22-27.ph1.x86_64.rpm , sha256 : 9123661ebdbed397029254e06587be67b51e4b237ca02744a81c3f0cca946da4 , size : 12M , build_date : Tue, 12 May 2020 20:26:33 UTC    
openldap-2.4.43-4.ph1.x86_64.rpm , sha256 : fd4c4da8eca190f04c269e22ba9c9f600c33e8684d1363b78b33fa14dcf091f8 , size : 868K , build_date : Tue, 12 May 2020 20:31:53 UTC    
git-lang-2.23.3-1.ph1.x86_64.rpm , sha256 : e3824724e98718b6a0de4aa2829bb59b7a826b4413acfba32bd1d088e149c2a7 , size : 2.0M , build_date : Tue, 12 May 2020 20:30:21 UTC    
git-2.23.3-1.ph1.x86_64.rpm , sha256 : f6a288f007c71aab4422779dca269ec124e2a362e84c597e4f14b177d2617b23 , size : 13M , build_date : Tue, 12 May 2020 20:30:21 UTC    
linux-esx-4.4.221-3.ph1.x86_64.rpm , sha256 : 20d6ab877535506bd7f410b33aa5728c2e9bce01dcb3d7b7d07d475201ebe3b8 , size : 7.7M , build_date : Tue, 12 May 2020 21:36:14 UTC    
linux-docs-4.4.221-2.ph1.x86_64.rpm , sha256 : 1bb3093c239f40aed3976328544a808a15ad3df51f3aaa85679ed49b7be35d3c , size : 6.6M , build_date : Tue, 12 May 2020 20:49:42 UTC    
linux-oprofile-4.4.221-2.ph1.x86_64.rpm , sha256 : 204e6e2a85edd4aa20e7ab96ab8a759e9d077ab1a9e796ac92bcf623be281dea , size : 48K , build_date : Tue, 12 May 2020 20:49:42 UTC    
linux-sound-4.4.221-2.ph1.x86_64.rpm , sha256 : 688f7b1fc031a76bee1f2110eafe26c0de19f62dcd406df339d37eddc48a9e34 , size : 262K , build_date : Tue, 12 May 2020 20:49:42 UTC    
linux-esx-devel-4.4.221-3.ph1.x86_64.rpm , sha256 : 91e8694ac935d081d1fd5714389fde0efde82fa7624d4af7177bdf90a59b2e04 , size : 9.8M , build_date : Tue, 12 May 2020 20:41:09 UTC    
linux-esx-docs-4.4.221-3.ph1.x86_64.rpm , sha256 : 4300191f2a009d7b5f4bf2e88d8cc2617f88489ec6eb712fe211e219d484652f , size : 6.6M , build_date : Tue, 12 May 2020 20:41:09 UTC    
linux-tools-4.4.221-2.ph1.x86_64.rpm , sha256 : 811892ff25cd878a94d90df6698cf5a055def49ba9ff6f15cfb2bc3786608be5 , size : 830K , build_date : Tue, 12 May 2020 20:49:42 UTC    
linux-4.4.221-2.ph1.x86_64.rpm , sha256 : 8b90f53c21356c4adf141b3f036180bbd1142ec5c8f16ff3847326e0d1e22839 , size : 19M , build_date : Tue, 12 May 2020 21:36:36 UTC    
linux-dev-4.4.221-2.ph1.x86_64.rpm , sha256 : f838bdea3215b42a1d505808faf323a8b90e43c5ef529202f5d151a0841ca747 , size : 10M , build_date : Tue, 12 May 2020 20:49:42 UTC    
linux-drivers-gpu-4.4.221-2.ph1.x86_64.rpm , sha256 : 4613af89335dd40f060d37d783a91b99bc3f405e9fd8c0c2f1cdbf9af918ec5a , size : 1.5M , build_date : Tue, 12 May 2020 20:49:42 UTC    

