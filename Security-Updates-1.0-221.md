# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0221    
Type : Security   
Severity : {'Critical', 'Important'}    
Issued on : 2019-04-01   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'linux', 'linux-esx', 'PyYAML', 'python-requests'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
PyYAML - ['[CVE-2017-18342](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18342)']    
python-requests - ['[CVE-2018-18074](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18074)']    
### Important    
linux - ['[CVE-2019-7221](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7221)']    
linux-esx - ['[CVE-2019-7221](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7221)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.4.177-1.ph1.noarch.rpm , sha256 : 57c6992920d017e791b09f0c5a8bcf64d8b1ab918689026319b691d539934ab4 , size : 1.1M , build_date : Mon, 01 Apr 2019 06:59:19 UTC    
linux-4.4.177-1.ph1.x86_64.rpm , sha256 : dbf589f9ad491af7b908b37e37585ef16f9bec165a4a097e16b32ed3a4016e9d , size : 19M , build_date : Mon, 01 Apr 2019 07:15:53 UTC    
linux-sound-4.4.177-1.ph1.x86_64.rpm , sha256 : dee057ff2767b434bc218c87d96639f4b17a6608844e0f54a034ec6307383319 , size : 259K , build_date : Mon, 01 Apr 2019 07:15:53 UTC    
linux-drivers-gpu-4.4.177-1.ph1.x86_64.rpm , sha256 : 19eb6b2cce89b3e33c91fb0965d94b47449071f34417d4ce6e636b8ef58924ab , size : 1.5M , build_date : Mon, 01 Apr 2019 07:15:53 UTC    
linux-esx-devel-4.4.177-1.ph1.x86_64.rpm , sha256 : b4fff09721b059e81a5d230b865a4252740e833fa772d712c38eb68c4b7ae7df , size : 9.8M , build_date : Mon, 01 Apr 2019 07:12:42 UTC    
linux-docs-4.4.177-1.ph1.x86_64.rpm , sha256 : ca14d9fac0cd27f29d971cfb2221316d69b34c160f05acac3d484b379f955f9a , size : 6.6M , build_date : Mon, 01 Apr 2019 07:15:53 UTC    
linux-esx-4.4.177-1.ph1.x86_64.rpm , sha256 : 6591060f742e3b4c3dfc37f6ed86402aa7d4ae72d0d508b56358ed03cf4d76bc , size : 7.7M , build_date : Mon, 01 Apr 2019 07:12:42 UTC    
linux-esx-docs-4.4.177-1.ph1.x86_64.rpm , sha256 : 247d943ce38b1e6679365457f0132a656fad8cf728574bbac05181488b09e75b , size : 6.6M , build_date : Mon, 01 Apr 2019 07:12:42 UTC    
linux-esx-debuginfo-4.4.177-1.ph1.x86_64.rpm , sha256 : b3b406e4301e4f0030ec8f0702076c035955dff843d74d5533bf50475fa40e48 , size : 191M , build_date : Mon, 01 Apr 2019 07:12:42 UTC    
linux-dev-4.4.177-1.ph1.x86_64.rpm , sha256 : 504d98850fcac233a4a770c8a64ca697428c9ee1ce14f4af2980fa0faed03543 , size : 10M , build_date : Mon, 01 Apr 2019 07:15:53 UTC    
linux-oprofile-4.4.177-1.ph1.x86_64.rpm , sha256 : 73a61f5b1a8793036cc5feb29de7f3cc70205b63ef7a076f0c573d6073505d6b , size : 45K , build_date : Mon, 01 Apr 2019 07:15:53 UTC    
linux-tools-4.4.177-1.ph1.x86_64.rpm , sha256 : a4876a1c2fdbd89a6d47e1778a4aadc965c89d207e7a78a8a58149e913a2c5b1 , size : 827K , build_date : Mon, 01 Apr 2019 07:15:53 UTC    
linux-debuginfo-4.4.177-1.ph1.x86_64.rpm , sha256 : fb7f7fe7b618dc55ae255dd70c9a793606b36d32a27f247e4d27b2605fff8efd , size : 426M , build_date : Mon, 01 Apr 2019 07:15:53 UTC    
linux-esx-devel-4.4.177-1.ph1.x86_64.rpm , sha256 : b4fff09721b059e81a5d230b865a4252740e833fa772d712c38eb68c4b7ae7df , size : 9.8M , build_date : Mon, 01 Apr 2019 07:12:42 UTC    
linux-esx-4.4.177-1.ph1.x86_64.rpm , sha256 : 6591060f742e3b4c3dfc37f6ed86402aa7d4ae72d0d508b56358ed03cf4d76bc , size : 7.7M , build_date : Mon, 01 Apr 2019 07:12:42 UTC    
linux-esx-docs-4.4.177-1.ph1.x86_64.rpm , sha256 : 247d943ce38b1e6679365457f0132a656fad8cf728574bbac05181488b09e75b , size : 6.6M , build_date : Mon, 01 Apr 2019 07:12:42 UTC    
linux-esx-debuginfo-4.4.177-1.ph1.x86_64.rpm , sha256 : b3b406e4301e4f0030ec8f0702076c035955dff843d74d5533bf50475fa40e48 , size : 191M , build_date : Mon, 01 Apr 2019 07:12:42 UTC    
PyYAML-debuginfo-3.12-2.ph1.x86_64.rpm , sha256 : ae143f0f5a3e63b2fabd7ab3151a5f20b15589094fee61f7dbde190157db2430 , size : 572K , build_date : Mon, 01 Apr 2019 07:00:46 UTC    
python3-PyYAML-3.12-2.ph1.x86_64.rpm , sha256 : f7739fa50f6ea07d8e1b529b01c6b89a11c0b881ea340315961001b7cfebf9ee , size : 191K , build_date : Mon, 01 Apr 2019 07:00:46 UTC    
PyYAML-3.12-2.ph1.x86_64.rpm , sha256 : 6d30194bebf593fb8fe71fa89330c2d4a3a82c17e0f3552b57e32b746cf7f4b2 , size : 196K , build_date : Mon, 01 Apr 2019 07:00:46 UTC    
python-requests-2.13.0-2.ph1.noarch.rpm , sha256 : 8de807af6bc277ffa12c8d5edd3ebfb682e37e55948783106591afe550db5eff , size : 972K , build_date : Mon, 01 Apr 2019 07:01:36 UTC    

