# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0173    
Type : Security   
Severity : {'Low', 'Important'}    
Issued on : 2019-09-03   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'binutils', 'tcpdump', 'go', 'openjdk8', 'redis'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
binutils - ['[CVE-2019-9075](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9075)', '[CVE-2019-9077](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9077)']    
go - ['[CVE-2019-6486](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6486)']    
redis - ['[CVE-2019-10193](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10193)']    
### Low   
binutils - ['[CVE-2019-14250](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14250)', '[CVE-2019-14444](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14444)', '[CVE-2019-12972](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12972)', '[CVE-2018-18309](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18309)', '[CVE-2019-1010204](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1010204)']   
openjdk8 - ['[CVE-2019-2745](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2745)', '[CVE-2019-2769](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2769)', '[CVE-2019-2762](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2762)', '[CVE-2019-2816](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2816)', '[CVE-2019-2821](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2821)']      
tcpdump - ['[CVE-2019-1010220](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1010220)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
binutils-devel-2.32-1.ph2.x86_64.rpm , sha256 : 55419fb8ca6889d023502742e5c43fdcb1a0e39900321dafc623a805ea1ae259 , size : 934K , build_date : Sat, 31 Aug 2019 05:13:34 UTC    
binutils-2.32-1.ph2.x86_64.rpm , sha256 : 2b552106839aad05982c0ad7140fecfb6492175e117d6657a979d81981233057 , size : 8.5M , build_date : Sat, 31 Aug 2019 05:13:34 UTC    
binutils-debuginfo-2.32-1.ph2.x86_64.rpm , sha256 : 0baf96cc705f84da3309614d0f70120a5a91eefda0e231b05cfd1948f5cf409c , size : 44M , build_date : Sat, 31 Aug 2019 05:13:34 UTC    
tcpdump-4.9.2-3.ph2.x86_64.rpm , sha256 : b07e4566d4bcb6cae5026d934fc29dcf609a462a34478f292532d53ff503452d , size : 892K , build_date : Sat, 31 Aug 2019 05:27:01 UTC    
tcpdump-debuginfo-4.9.2-3.ph2.x86_64.rpm , sha256 : 6c2c2f3926d49b75361b03b1df88c7016cc3d058b0b62b2294bfa7aa1905434f , size : 2.4M , build_date : Sat, 31 Aug 2019 05:27:01 UTC    
go-debuginfo-1.9.4-6.ph2.x86_64.rpm , sha256 : 0dd8c8f14f88a4b194616821edab951abb23d6926e0d0241652228305f170a85 , size : 11M , build_date : Sat, 31 Aug 2019 05:32:36 UTC    
go-1.9.4-6.ph2.x86_64.rpm , sha256 : 60c218b47785453e6741fbfd3ec18e32cc665b7b605a103f0df9ab70369f64b7 , size : 66M , build_date : Sat, 31 Aug 2019 05:32:36 UTC    
openjdk8-doc-1.8.0.222-1.ph2.x86_64.rpm , sha256 : e0cf990e4003965676d470952ec1661ddb3c8ed029aa7840bbf77085e8c05d8a , size : 2.4M , build_date : Sat, 31 Aug 2019 05:52:56 UTC    
openjdk8-sample-1.8.0.222-1.ph2.x86_64.rpm , sha256 : 58c936cc9f0d81191958bc64dff1b04379a101d1fe85cb537599b982ef70ca8a , size : 457K , build_date : Sat, 31 Aug 2019 05:52:56 UTC    
openjdk8-debuginfo-1.8.0.222-1.ph2.x86_64.rpm , sha256 : ac51bba48d47ad6ead3eb8bca60c6c418fc75d5a3218fb8fcd0aba64147e68a4 , size : 10M , build_date : Sat, 31 Aug 2019 05:52:56 UTC    
openjdk8-1.8.0.222-1.ph2.x86_64.rpm , sha256 : a59b6100f954d99a006d48be5ea6de062554da3046537cbf614fd2eb38bf853f , size : 12M , build_date : Sat, 31 Aug 2019 05:52:56 UTC    
openjdk8-src-1.8.0.222-1.ph2.x86_64.rpm , sha256 : ca233544f9937412e6cd5b67bebb75f016ec777b75e5696ce951f497eb37915f , size : 47M , build_date : Sat, 31 Aug 2019 05:52:56 UTC    
redis-debuginfo-4.0.14-1.ph2.x86_64.rpm , sha256 : e3c2405b96bf8eb77b5e47ea23258dd83637561d2665db7dfff6be7bf078ff00 , size : 6.8M , build_date : Sat, 31 Aug 2019 05:29:36 UTC    
redis-4.0.14-1.ph2.x86_64.rpm , sha256 : 966492e8debb24177c07d41038b78b25e1f65ce33a9d9c47475282c8f17e435a , size : 2.5M , build_date : Sat, 31 Aug 2019 05:29:36 UTC    

