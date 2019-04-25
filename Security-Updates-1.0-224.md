# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0224    
Type : Security   
Severity : {'Important', 'Critical'}    
Issued on : 2019-04-19   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'libxslt', 'gnutls', 'PyYAML'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
libxslt - ['[CVE-2019-11068](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11068)']    
PyYAML - ['[CVE-2017-18342](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18342)']    
### Important    
gnutls - ['[CVE-2019-3829](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3829)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
libxslt-1.1.29-5.ph1.x86_64.rpm , sha256 : 1aa017c954b359dbee047747ce1ecc0eef07de6240453e91cdc4aad76699c96b , size : 180K , build_date : Wed, 17 Apr 2019 09:59:01 UTC    
libxslt-devel-1.1.29-5.ph1.x86_64.rpm , sha256 : 7dbdd607ad5ab89265af8a5c86509b9de726aaeb8cbc214a0897eee337c5227e , size : 334K , build_date : Wed, 17 Apr 2019 09:59:01 UTC    
libxslt-debuginfo-1.1.29-5.ph1.x86_64.rpm , sha256 : 42fc1757905a1773f20b932ce0a3bf7e1b78e60c2b793e0b994b2522f3d69f89 , size : 634K , build_date : Wed, 17 Apr 2019 09:59:01 UTC    
gnutls-3.5.15-4.ph1.x86_64.rpm , sha256 : 0c70c6d7e9d365f3799d09454c49a57ff8ab28c8008a22c634688d65d7fb0475 , size : 2.2M , build_date : Wed, 17 Apr 2019 10:03:04 UTC    
gnutls-debuginfo-3.5.15-4.ph1.x86_64.rpm , sha256 : 1ba25ae83d7be9ea1bdc7afdd8bfb158cbcfe0b657c4f901dbd17e3bf186a5b9 , size : 3.6M , build_date : Wed, 17 Apr 2019 10:03:04 UTC    
gnutls-devel-3.5.15-4.ph1.x86_64.rpm , sha256 : d83546ac71116e460e0f5d0c25037c80a067fb0884f65f5a50ae12a4cfed8780 , size : 63K , build_date : Wed, 17 Apr 2019 10:03:04 UTC    
PyYAML-debuginfo-3.12-3.ph1.x86_64.rpm , sha256 : 094ea30d0fbab3e65ae707eea9b1130c3a37312b1957fb490bceb6eb33c88c5a , size : 572K , build_date : Wed, 17 Apr 2019 09:58:56 UTC    
PyYAML-3.12-3.ph1.x86_64.rpm , sha256 : db65cc6087def539d201927ab7be5ccb6f0a02615a82a8baeb185c7c09c444e9 , size : 197K , build_date : Wed, 17 Apr 2019 09:58:56 UTC    
python3-PyYAML-3.12-3.ph1.x86_64.rpm , sha256 : 07da1dc8ad44e9ab793980dd74d0e4da0a915ab361068bafe71f099973986b54 , size : 193K , build_date : Wed, 17 Apr 2019 09:58:56 UTC    
