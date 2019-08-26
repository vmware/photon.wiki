# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0247    
Type : Security   
Severity : {'Important'}    
Issued on : 2019-08-02   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'redis', 'linux-esx', 'linux', 'libmspack', 'expat'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
redis - ['[CVE-2019-10192](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10192)']    
linux-esx - ['[CVE-2019-11487](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11487)']    
linux - ['[CVE-2019-11487](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11487)']    
libmspack - ['[CVE-2018-14682](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14682)', '[CVE-2018-14681](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14681)']    
expat - ['[CVE-2018-20843](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20843)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
redis-debuginfo-4.0.10-2.ph1.x86_64.rpm , sha256 : a3197343615fb00d5a5d359c32ec56820405843539ac9c51f38d8401f429641a , size : 6.5M , build_date : Thu, 01 Aug 2019 04:07:14 UTC    
redis-4.0.10-2.ph1.x86_64.rpm , sha256 : b2393af143ed731fe7722ef5944911ea15765b0cc13bfbd88875495a21f417a6 , size : 2.5M , build_date : Thu, 01 Aug 2019 04:07:14 UTC    
libmspack-0.7.1alpha-1.ph1.x86_64.rpm , sha256 : adf3ebe197971fd979b6ef654714ac9cfed37200b7e4d39bd8c2dd45b26d6e6e , size : 121K , build_date : Thu, 01 Aug 2019 03:59:24 UTC    
libmspack-debuginfo-0.7.1alpha-1.ph1.x86_64.rpm , sha256 : 21e187a92bce11853667bb17b613dfa57ea9c3b6a980bb72c952e10034c1f959 , size : 193K , build_date : Thu, 01 Aug 2019 03:59:24 UTC    
expat-2.2.4-2.ph1.x86_64.rpm , sha256 : 46df3b5a69485759e8457803df10ec08f6600322493996e35c176a7cd3411a4b , size : 115K , build_date : Thu, 01 Aug 2019 03:58:08 UTC    
expat-debuginfo-2.2.4-2.ph1.x86_64.rpm , sha256 : cadf756536bf852ce3118110a0d703b7f0bfefc346d90f890ad2551ee252a913 , size : 241K , build_date : Thu, 01 Aug 2019 03:58:08 UTC    
