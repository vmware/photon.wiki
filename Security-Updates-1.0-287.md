# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-1.0-0287    
Type : Security   
Severity : {'Critical', 'Important', 'Moderate'}    
Issued on : 2020-04-04   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'gdb', 'python2', 'postgresql', 'linux', 'bindutils', 'linux-esx'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
linux-esx - ['[CVE-2020-12654](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12654)']    
linux - ['[CVE-2020-12654](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12654)']    
### Important    
gdb - ['[CVE-2019-1010180](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1010180)']    
linux-esx - ['[CVE-2020-12653](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12653)', '[CVE-2020-8647](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8647)', '[CVE-2020-8648](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8648)', '[CVE-2020-8649](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8649)']    
linux - ['[CVE-2020-12653](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12653)', '[CVE-2020-8647](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8647)', '[CVE-2020-8648](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8648)', '[CVE-2020-8649](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8649)']    
bindutils - ['[CVE-2019-6470](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6470)']    
### Moderate    
linux-esx - ['[CVE-2018-13094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13094)']   
python2 - ['[CVE-2019-18348](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18348)']   
linux - ['[CVE-2018-13094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13094)']   
postgresql - ['[CVE-2020-1720](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1720)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
gdb-7.8.2-10.ph1.x86_64.rpm , sha256 : b2baad1f9f7158ca01c116a22f25ceaefd477d3998fcf5c9b7ead7bfb0f51e9a , size : 4.2M , build_date : Fri, 03 Apr 2020 18:41:11 UTC    
gdb-debuginfo-7.8.2-10.ph1.x86_64.rpm , sha256 : 6c74bf99ecf4358b92308354c31f4197edd83d9716aa3fca8ed57356fd028065 , size : 16M , build_date : Fri, 03 Apr 2020 18:41:11 UTC    
python2-debuginfo-2.7.15-15.ph1.x86_64.rpm , sha256 : 1ae5d511da032b596b481263e7e928c89a55f893767508502a69bb2b39bb2e00 , size : 5.4M , build_date : Fri, 03 Apr 2020 18:36:20 UTC    
python2-libs-2.7.15-15.ph1.x86_64.rpm , sha256 : 077b61978753ab2edce2a31ddb6e63c2b12b71fe6adb8c0bb3ac88c0494d188e , size : 5.6M , build_date : Fri, 03 Apr 2020 18:36:20 UTC    
python2-2.7.15-15.ph1.x86_64.rpm , sha256 : 62148b87b79e570075ffae4d9fbcdbdbb130387c55896184bb6f3af0aa4431d0 , size : 747K , build_date : Fri, 03 Apr 2020 18:36:20 UTC    
python2-devel-2.7.15-15.ph1.x86_64.rpm , sha256 : 4898017dfb80e2b9215d9e4a9b6893dd185b87c0121a61b3b1aa5c485e1a9ea5 , size : 1.1M , build_date : Fri, 03 Apr 2020 18:36:20 UTC    
python2-tools-2.7.15-15.ph1.x86_64.rpm , sha256 : 3f72b080d9d11f93f56bf7263fa43af8ed1951a16876467a51afb448224b474f , size : 16K , build_date : Fri, 03 Apr 2020 18:36:20 UTC    
postgresql-debuginfo-9.6.16-2.ph1.x86_64.rpm , sha256 : e7ae935106471080c0933e73596873a2a19775943613da623a6d1bee8719be8a , size : 531K , build_date : Fri, 03 Apr 2020 18:48:28 UTC    
postgresql-libs-9.6.16-2.ph1.x86_64.rpm , sha256 : 977edf0a65284e53237d09c34a93dc3cb0332353923d94a51fb27393743bbe8d , size : 1.2M , build_date : Fri, 03 Apr 2020 18:48:28 UTC    
postgresql-devel-9.6.16-2.ph1.x86_64.rpm , sha256 : 151e27d10f7e8d717b81b826a59b4c1943facdfce557dbf4ccf6ff8ba2037483 , size : 943K , build_date : Fri, 03 Apr 2020 18:48:28 UTC    
postgresql-9.6.16-2.ph1.x86_64.rpm , sha256 : a692f10a86115d667737bb360061e146826f912869f63deadb4473f88dc6080a , size : 5.7M , build_date : Fri, 03 Apr 2020 18:48:28 UTC    
linux-api-headers-4.4.217-1.ph1.noarch.rpm , sha256 : 7a8ec464feb955eb2fffd628af2844541b59586fcba1dd36d4bcf375fba10159 , size : 1.1M , build_date : Fri, 03 Apr 2020 18:33:21 UTC    
linux-esx-debuginfo-4.4.217-2.ph1.x86_64.rpm , sha256 : a8c7aed6282ad01f41e2b55fdc389cfc91bfb49cd6528c92bf11812085326fbf , size : 192M , build_date : Fri, 03 Apr 2020 19:02:44 UTC    
linux-esx-devel-4.4.217-2.ph1.x86_64.rpm , sha256 : a0909ce90c318a53dc8bc6d93c275066a3227164ab8894133b5db2df20998854 , size : 9.8M , build_date : Fri, 03 Apr 2020 19:02:44 UTC    
linux-docs-4.4.217-2.ph1.x86_64.rpm , sha256 : 2d8bdb4bc4a5777cbb77c11d6df022979ebc5e3a3c250dd96184572d258ad398 , size : 6.6M , build_date : Fri, 03 Apr 2020 19:07:46 UTC    
linux-dev-4.4.217-2.ph1.x86_64.rpm , sha256 : 5c43a92881215124d0b55e35624b99ba5f619496be0b5ef634936834fb02e51d , size : 10M , build_date : Fri, 03 Apr 2020 19:07:46 UTC    
linux-drivers-gpu-4.4.217-2.ph1.x86_64.rpm , sha256 : be3c51a4f254d8d8ca13e84ce274e73aa446c735bf88c39507285733560f542f , size : 1.5M , build_date : Fri, 03 Apr 2020 19:07:46 UTC    
linux-sound-4.4.217-2.ph1.x86_64.rpm , sha256 : c0032597dafa9856bd94052460a08cefa6e711aa09786cdd812d31f754a8e1a4 , size : 262K , build_date : Fri, 03 Apr 2020 19:07:46 UTC    
linux-esx-docs-4.4.217-2.ph1.x86_64.rpm , sha256 : 6ee08c0814891b79dc6924104d71b17e2fe7fd9ba89835e3b0b429998b7676ad , size : 6.6M , build_date : Fri, 03 Apr 2020 19:02:44 UTC    
linux-4.4.217-2.ph1.x86_64.rpm , sha256 : aad5bb50dc8711166dca5ad781cfd568fd6dc52955f8792e372f79ec96970013 , size : 19M , build_date : Fri, 03 Apr 2020 19:43:19 UTC    
linux-tools-4.4.217-2.ph1.x86_64.rpm , sha256 : b8ee07b27e42b430c6ca012d4dc41f3ca95351f2903ec4ae06d37ce95395322a , size : 830K , build_date : Fri, 03 Apr 2020 19:07:46 UTC    
linux-oprofile-4.4.217-2.ph1.x86_64.rpm , sha256 : d1b7ac22a4ff480a72391d0b06b01c4f3b2f7feca7a47dba7ef8e13b02c07fd1 , size : 47K , build_date : Fri, 03 Apr 2020 19:07:46 UTC    
linux-debuginfo-4.4.217-2.ph1.x86_64.rpm , sha256 : 2d6f9acfe70070f9fa5266cc89fe22ca81677164730a2ce63437900653d33827 , size : 427M , build_date : Fri, 03 Apr 2020 19:07:46 UTC    
linux-esx-4.4.217-2.ph1.x86_64.rpm , sha256 : e21e4f700f1d39f0b7b5bff288182d2e2f16326bbd93fa36e8abc7e7329b16f1 , size : 7.7M , build_date : Fri, 03 Apr 2020 19:43:24 UTC    
bindutils-debuginfo-9.15.6-1.ph1.x86_64.rpm , sha256 : 01fcefb8bff601840e4e7944f5a84585c21f521effb1b552870966aa3cf5e7e2 , size : 9.1M , build_date : Fri, 03 Apr 2020 18:40:29 UTC    
bindutils-9.15.6-1.ph1.x86_64.rpm , sha256 : cdd38227b36477a27a7152dca719f5650c3c63fe2d7dde74186ad0c553e4d72c , size : 3.4M , build_date : Fri, 03 Apr 2020 18:40:29 UTC    
linux-esx-debuginfo-4.4.217-2.ph1.x86_64.rpm , sha256 : a8c7aed6282ad01f41e2b55fdc389cfc91bfb49cd6528c92bf11812085326fbf , size : 192M , build_date : Fri, 03 Apr 2020 19:02:44 UTC    
linux-esx-devel-4.4.217-2.ph1.x86_64.rpm , sha256 : a0909ce90c318a53dc8bc6d93c275066a3227164ab8894133b5db2df20998854 , size : 9.8M , build_date : Fri, 03 Apr 2020 19:02:44 UTC    
linux-esx-docs-4.4.217-2.ph1.x86_64.rpm , sha256 : 6ee08c0814891b79dc6924104d71b17e2fe7fd9ba89835e3b0b429998b7676ad , size : 6.6M , build_date : Fri, 03 Apr 2020 19:02:44 UTC    
linux-esx-4.4.217-2.ph1.x86_64.rpm , sha256 : e21e4f700f1d39f0b7b5bff288182d2e2f16326bbd93fa36e8abc7e7329b16f1 , size : 7.7M , build_date : Fri, 03 Apr 2020 19:43:24 UTC    
