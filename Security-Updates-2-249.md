# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0249    
Type : Security   
Severity : {'Critical', 'Important'}    
Issued on : 2020-06-03   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'sqlite', 'bindutils', 'json-c'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
sqlite - ['[CVE-2020-13630](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13630)']    
### Important    
sqlite - ['[CVE-2020-13435](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13435)', '[CVE-2020-13632](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13632)', '[CVE-2020-13434](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13434)', '[CVE-2020-13631](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13631)']    
bindutils - ['[CVE-2020-8617](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8617)', '[CVE-2020-8616](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8616)']    
json-c - ['[CVE-2020-12762](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12762)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
sqlite-devel-3.32.1-1.ph2.x86_64.rpm , sha256 : dcc70863ad1b7d377934b6fe3a0dbd402bafe00a60aeb129565f590c800ca1cb , size : 162K , build_date : Wed, 03 Jun 2020 02:51:58 UTC    
sqlite-libs-3.32.1-1.ph2.x86_64.rpm , sha256 : 4b0b1af2222b4d5879c9d35c6970b38894d2782878bba7875e104fa36fd7520e , size : 634K , build_date : Wed, 03 Jun 2020 02:51:58 UTC    
sqlite-3.32.1-1.ph2.x86_64.rpm , sha256 : c1ff737605542f29b3e4f79b96191dcdffc3b4002c0dc26b2175809ddc5a852d , size : 751K , build_date : Wed, 03 Jun 2020 02:51:58 UTC    
bindutils-9.16.3-1.ph2.x86_64.rpm , sha256 : 6a9f7f12483a016eb9edf4d7f71d1b3d4e6371ea7268a9374ed3071a2fa96768 , size : 3.5M , build_date : Wed, 03 Jun 2020 03:11:36 UTC    
json-c-0.13.1-1.ph2.x86_64.rpm , sha256 : ed761a9b47411ec7ab6545deb529cda01514629335c75ab9065332148293b88a , size : 68K , build_date : Wed, 03 Jun 2020 03:07:17 UTC    
json-c-devel-0.13.1-1.ph2.x86_64.rpm , sha256 : 0787a3563ba22f986eef0afaef8a03ce4ea32fa235bcc74c098f4c24cee245eb , size : 30K , build_date : Wed, 03 Jun 2020 03:07:17 UTC    
