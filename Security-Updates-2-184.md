# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0184    
Type : Security   
Severity : {'Important', 'Low', 'Critical', 'Moderate'}    
Issued on : 2019-10-23   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'sqlite', 'rsyslog', 'sysstat', 'e2fsprogs'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
rsyslog - ['[CVE-2019-17042](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17042)', '[CVE-2019-17041](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17041)']    
### Important    
sqlite - ['[CVE-2019-16168](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16168)']    
### Moderate    
sysstat - ['[CVE-2019-16167](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16167)']   
e2fsprogs - ['[CVE-2019-5094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-5094)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
sqlite-libs-3.27.2-5.ph2.x86_64.rpm , sha256 : 61b1e753a87d964502f3d9469293111ba92704877ddc739a584c77f7cb047a39 , size : 604K , build_date : Wed, 23 Oct 2019 05:11:42 UTC    
sqlite-devel-3.27.2-5.ph2.x86_64.rpm , sha256 : bb58b2e25981cce9e9583e73f1a4bb47221df9b2d6053bf8dae4d33f4a65299a , size : 155K , build_date : Wed, 23 Oct 2019 05:11:42 UTC    
sqlite-debuginfo-3.27.2-5.ph2.x86_64.rpm , sha256 : caf379e3baefd344aec1bd2d2988e63461e1366e01e948e8ad2a038eca35bc2f , size : 5.1M , build_date : Wed, 23 Oct 2019 05:11:42 UTC    
sqlite-3.27.2-5.ph2.x86_64.rpm , sha256 : 081f8d5b039866e942d8f99aaa4288014402b8eff0482083f60f6e2cf6eae35f , size : 709K , build_date : Wed, 23 Oct 2019 05:11:42 UTC    
rsyslog-debuginfo-8.1910.0-1.ph2.x86_64.rpm , sha256 : eb602dafbde63e354ac402dce290e2562e7e4683128e504ea748a528cbf0631c , size : 2.6M , build_date : Wed, 23 Oct 2019 05:24:02 UTC    
rsyslog-8.1910.0-1.ph2.x86_64.rpm , sha256 : 9c8cd5586676e895c5de4c60a0ea6e3221ed71a93d3d68aa52de331abc78d909 , size : 577K , build_date : Wed, 23 Oct 2019 05:24:02 UTC    
sysstat-12.1.6-1.ph2.x86_64.rpm , sha256 : e5eeb8676e2e343d81230d43e5a2a5cb6c97ac83fe199dcbef1d0a88bb6d3e0f , size : 551K , build_date : Wed, 23 Oct 2019 05:22:36 UTC    
sysstat-debuginfo-12.1.6-1.ph2.x86_64.rpm , sha256 : d7bbf04f505ebb0b6115663020d1dff509631583ac0f4c28eb67ac4c3a44b4b1 , size : 927K , build_date : Wed, 23 Oct 2019 05:22:36 UTC    
e2fsprogs-libs-1.43.4-3.ph2.x86_64.rpm , sha256 : 11a1803c43ebb8fe1e0d8c702598bd2095bd89b9f7a41d668fc35587435a6391 , size : 27K , build_date : Wed, 23 Oct 2019 05:17:06 UTC    
e2fsprogs-lang-1.43.4-3.ph2.x86_64.rpm , sha256 : ac7e0286ed7454ebe2bae4ca2bb7eeed4a93258604b514ca8c796c99c19a0027 , size : 908K , build_date : Wed, 23 Oct 2019 05:17:06 UTC    
e2fsprogs-devel-1.43.4-3.ph2.x86_64.rpm , sha256 : b4556b529e3e62d0f9794da83f258de915f20b596e1939e2843216758ff45786 , size : 257K , build_date : Wed, 23 Oct 2019 05:17:06 UTC    
e2fsprogs-1.43.4-3.ph2.x86_64.rpm , sha256 : b13274bdcc372787590585a8bfd0d25dddbc338bd1f588cbb7b1d509c7ce9551 , size : 761K , build_date : Wed, 23 Oct 2019 05:17:06 UTC    
e2fsprogs-debuginfo-1.43.4-3.ph2.x86_64.rpm , sha256 : 6c3533cd327ad41e61fb578516b402169c80cb6d59ecec344987ac5b42d811f9 , size : 109K , build_date : Wed, 23 Oct 2019 05:17:06 UTC    

