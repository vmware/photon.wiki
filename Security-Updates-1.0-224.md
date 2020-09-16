# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0224    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2019-04-19   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'libxslt', 'gnutls', 'linux', 'linux-esx', 'PyYAML'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
libxslt - ['[CVE-2019-11068](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11068)']    
PyYAML - ['[CVE-2017-18342](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18342)']    
### Important    
gnutls - ['[CVE-2019-3829](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3829)']    
linux - ['[CVE-2019-14898](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14898)']    
linux-esx - ['[CVE-2019-14898](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14898)']    
### Moderate    
linux - ['[CVE-2019-7222](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7222)', '[CVE-2019-3459](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3459)', '[CVE-2019-3460](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3460)']   
linux-esx - ['[CVE-2019-7222](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7222)', '[CVE-2019-3459](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3459)', '[CVE-2019-3460](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3460)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.4.178-1.ph1.noarch.rpm , sha256 : b71cd30c70015b7ee9d383212569f7801c8e3e10a86e6bdc0cacd09e6ec132a5 , size : 1.1M , build_date : Wed, 17 Apr 2019 09:57:33 UTC    
PyYAML-3.12-3.ph1.x86_64.rpm , sha256 : db65cc6087def539d201927ab7be5ccb6f0a02615a82a8baeb185c7c09c444e9 , size : 197K , build_date : Wed, 17 Apr 2019 09:58:56 UTC    
PyYAML-debuginfo-3.12-3.ph1.x86_64.rpm , sha256 : 094ea30d0fbab3e65ae707eea9b1130c3a37312b1957fb490bceb6eb33c88c5a , size : 572K , build_date : Wed, 17 Apr 2019 09:58:56 UTC    
gnutls-3.5.15-4.ph1.x86_64.rpm , sha256 : 0c70c6d7e9d365f3799d09454c49a57ff8ab28c8008a22c634688d65d7fb0475 , size : 2.2M , build_date : Wed, 17 Apr 2019 10:03:04 UTC    
gnutls-debuginfo-3.5.15-4.ph1.x86_64.rpm , sha256 : 1ba25ae83d7be9ea1bdc7afdd8bfb158cbcfe0b657c4f901dbd17e3bf186a5b9 , size : 3.6M , build_date : Wed, 17 Apr 2019 10:03:04 UTC    
gnutls-devel-3.5.15-4.ph1.x86_64.rpm , sha256 : d83546ac71116e460e0f5d0c25037c80a067fb0884f65f5a50ae12a4cfed8780 , size : 63K , build_date : Wed, 17 Apr 2019 10:03:04 UTC    
libxslt-1.1.29-5.ph1.x86_64.rpm , sha256 : 1aa017c954b359dbee047747ce1ecc0eef07de6240453e91cdc4aad76699c96b , size : 180K , build_date : Wed, 17 Apr 2019 09:59:01 UTC    
libxslt-debuginfo-1.1.29-5.ph1.x86_64.rpm , sha256 : 42fc1757905a1773f20b932ce0a3bf7e1b78e60c2b793e0b994b2522f3d69f89 , size : 634K , build_date : Wed, 17 Apr 2019 09:59:01 UTC    
libxslt-devel-1.1.29-5.ph1.x86_64.rpm , sha256 : 7dbdd607ad5ab89265af8a5c86509b9de726aaeb8cbc214a0897eee337c5227e , size : 334K , build_date : Wed, 17 Apr 2019 09:59:01 UTC    
linux-4.4.178-1.ph1.x86_64.rpm , sha256 : 1beee3a9ded7a60b83d2763b5bf84bba94c45acda22d54b2a5663a47c596142f , size : 19M , build_date : Wed, 17 Apr 2019 10:13:39 UTC    
linux-debuginfo-4.4.178-1.ph1.x86_64.rpm , sha256 : 4e25aabaeaab05ff39512f4ad651b4e84b9efd3bc2a821a50076b7defe699c3f , size : 426M , build_date : Wed, 17 Apr 2019 10:13:39 UTC    
linux-dev-4.4.178-1.ph1.x86_64.rpm , sha256 : c89b7323d5ba5fa5397fc22caa62668f3a7546ac58a086c2bdb9a31b6ac4f6bf , size : 10M , build_date : Wed, 17 Apr 2019 10:13:39 UTC    
linux-docs-4.4.178-1.ph1.x86_64.rpm , sha256 : 9ee0133bb4679b4c888f70ee22467e27cdad0517db541cd3c6dc988e20b11610 , size : 6.6M , build_date : Wed, 17 Apr 2019 10:13:39 UTC    
linux-drivers-gpu-4.4.178-1.ph1.x86_64.rpm , sha256 : bf75524896cac322a59464f196fb391b4ad1fb27b1cc94a19dfec4af51c155f3 , size : 1.5M , build_date : Wed, 17 Apr 2019 10:13:39 UTC    
linux-esx-4.4.178-1.ph1.x86_64.rpm , sha256 : a0a9dcce0de748b44ac0c845300117bb8cb9ae7465a89865419ba0d235b5c06b , size : 7.7M , build_date : Wed, 17 Apr 2019 10:10:12 UTC    
linux-esx-debuginfo-4.4.178-1.ph1.x86_64.rpm , sha256 : 1b9f1c6cda650f5491b3ab1cf10ee6abb73cf120c10a46b578e75246b175c2c6 , size : 191M , build_date : Wed, 17 Apr 2019 10:10:12 UTC    
linux-esx-devel-4.4.178-1.ph1.x86_64.rpm , sha256 : 6daea640f41caf76e2f844fd607df5cb14c57475d40c04a2fd1e4a4d0352742f , size : 9.8M , build_date : Wed, 17 Apr 2019 10:10:12 UTC    
linux-esx-docs-4.4.178-1.ph1.x86_64.rpm , sha256 : 3d592609876cbdaf96b6ca49616df14fe33696a81b50952de8779acaaee59591 , size : 6.6M , build_date : Wed, 17 Apr 2019 10:10:12 UTC    
linux-oprofile-4.4.178-1.ph1.x86_64.rpm , sha256 : 9424e2786aa8a2346efed836fb19a71db9815aa4d4d3a4d3bc87c41654ac7a27 , size : 45K , build_date : Wed, 17 Apr 2019 10:13:39 UTC    
linux-sound-4.4.178-1.ph1.x86_64.rpm , sha256 : 02781cdbe92a08c536dff374eee2e56fe2b82f1fb1ea987da879c167d87bf01f , size : 259K , build_date : Wed, 17 Apr 2019 10:13:39 UTC    
linux-tools-4.4.178-1.ph1.x86_64.rpm , sha256 : 040a1a09caba0f2f8a0e347533144b8b4b1c6308917d0f57c5e2850857092333 , size : 827K , build_date : Wed, 17 Apr 2019 10:13:39 UTC    
python3-PyYAML-3.12-3.ph1.x86_64.rpm , sha256 : 07da1dc8ad44e9ab793980dd74d0e4da0a915ab361068bafe71f099973986b54 , size : 193K , build_date : Wed, 17 Apr 2019 09:58:56 UTC    
