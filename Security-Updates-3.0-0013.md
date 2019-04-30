# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0013    
Type : Security   
Severity : {'Low', 'Important'}    
Issued on : 2019-04-30   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'tar', 'httpd'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
tar - ['[CVE-2019-9923](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9923)']    
httpd - ['[CVE-2019-0211](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-0211)', '[CVE-2019-0215](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-0215)', '[CVE-2019-0190](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-0190)', '[CVE-2019-0217](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-0217)', '[CVE-2018-17199](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-17199)']    
### Low   
httpd - ['[CVE-2018-17189](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-17189)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
tar-debuginfo-1.30-2.ph3.x86_64.rpm , sha256 : ef63466759de169882a406e77ecbd3f3b6e029ace8cb8b9ba73bdb6a8009179a , size : 1.1M , build_date : Tue, 30 Apr 2019 06:40:24 UTC    
tar-1.30-2.ph3.x86_64.rpm , sha256 : 83b4fae9e22dd6fb44e1c7a860664cb89227c168beac4fedb9e3a9dacaa44538 , size : 1.3M , build_date : Tue, 30 Apr 2019 06:40:24 UTC    
httpd-docs-2.4.39-1.ph3.x86_64.rpm , sha256 : f16a784e3ccdeba84a97b0a38719051c9bd6067bd80f7cadbbf0cf2a06e5e240 , size : 5.4M , build_date : Tue, 30 Apr 2019 06:42:02 UTC    
httpd-2.4.39-1.ph3.x86_64.rpm , sha256 : ed437148e68791ad19e117b30bfb7e9c62729d919b90c69e45d49e795504d4b8 , size : 1.8M , build_date : Tue, 30 Apr 2019 06:42:02 UTC    
httpd-devel-2.4.39-1.ph3.x86_64.rpm , sha256 : 98d77540ac33d1242e21f470385a4ef8ac9f682439fabcf893898ac44d60b6d9 , size : 193K , build_date : Tue, 30 Apr 2019 06:42:02 UTC    
httpd-tools-2.4.39-1.ph3.x86_64.rpm , sha256 : c067c2a051a1ed588322ead2192e572610fe89516b0ff280c558da98e83b51ae , size : 19K , build_date : Tue, 30 Apr 2019 06:42:02 UTC    
httpd-debuginfo-2.4.39-1.ph3.x86_64.rpm , sha256 : 381c07cac5b9de502e81fe251d327be88aaa6cafec0a50a816fdb30fd5b65c09 , size : 5.3M , build_date : Tue, 30 Apr 2019 06:42:02 UTC    
