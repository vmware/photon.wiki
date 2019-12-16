# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0175    
Type : Security   
Severity : {'Moderate', 'Important', 'Low', 'Critical'}    
Issued on : 2019-09-10   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux', 'linux-secure', 'linux-aws', 'linux-esx', 'go'} packages of Photon OS has been released.   
This kernel update fixes vulnerability CVE-2019-1125 which is commonly known as SWAPGS vulnerability.   
## Affected Packages:    
### Critical    
linux - ['[CVE-2019-15926](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15926)']    
linux-secure - ['[CVE-2019-15926](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15926)']    
linux-aws - ['[CVE-2019-15926](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15926)']    
linux-esx - ['[CVE-2019-15926](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15926)']    
go - ['[CVE-2019-14809](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14809)']    
### Important    
linux-secure - ['[CVE-2017-18509](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18509)', '[CVE-2019-16413](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16413)', '[CVE-2018-20856](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20856)', '[CVE-2019-15239](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15239)']    
linux-esx - ['[CVE-2017-18509](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18509)', '[CVE-2019-16413](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16413)', '[CVE-2018-20856](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20856)', '[CVE-2019-15239](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15239)']    
linux-aws - ['[CVE-2017-18509](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18509)', '[CVE-2019-16413](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16413)', '[CVE-2018-20856](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20856)', '[CVE-2019-15239](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15239)']    
linux - ['[CVE-2017-18509](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18509)', '[CVE-2019-16413](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16413)', '[CVE-2018-20856](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20856)', '[CVE-2019-15239](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15239)']    
### Moderate    
linux-secure - ['[CVE-2019-1125](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1125)', '[CVE-2019-14284](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14284)', '[CVE-2019-14283](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14283)']   
linux-esx - ['[CVE-2019-1125](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1125)', '[CVE-2019-14284](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14284)', '[CVE-2019-14283](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14283)']   
linux-aws - ['[CVE-2019-1125](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1125)', '[CVE-2019-14284](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14284)', '[CVE-2019-14283](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14283)']   
linux - ['[CVE-2019-1125](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1125)', '[CVE-2019-14284](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14284)', '[CVE-2019-14283](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14283)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-secure', 'linux-aws', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.9.189-1.ph2.noarch.rpm , sha256 : d57a42abb10ec136e8f620ede3d82a95dc8e070a0f249a7f94a502736ebb4169 , size : 1.2M , build_date : Sat, 07 Sep 2019 05:10:33 UTC    
linux-aws-devel-4.9.189-1.ph2.x86_64.rpm , sha256 : c6b51d4cc503a62705be40ec7535b60009e27a1df865232c9cd9af82642a5cbb , size : 11M , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-aws-debuginfo-4.9.189-1.ph2.x86_64.rpm , sha256 : ecb4af33a8568ba4e04023a33aba384850241d1bd10c2ab54ca67cb3c1be2a11 , size : 461M , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-devel-4.9.189-1.ph2.x86_64.rpm , sha256 : 8c574780b594a167457dc146c37a6c71b1046a5703cc8827d48befe5d3a42e9d , size : 11M , build_date : Sat, 07 Sep 2019 06:39:44 UTC    
linux-oprofile-4.9.189-1.ph2.x86_64.rpm , sha256 : af794237033890270409c0e94b2985baf6f01ce8d7e3e3d0fb8ac172583b58fe , size : 48K , build_date : Sat, 07 Sep 2019 06:39:44 UTC    
linux-esx-debuginfo-4.9.189-1.ph2.x86_64.rpm , sha256 : 6f7a2482398834ed6c21a698dccdfd9c54bc308d0572066f4caa2b665354ed78 , size : 205M , build_date : Sat, 07 Sep 2019 05:49:23 UTC    
linux-debuginfo-4.9.189-1.ph2.x86_64.rpm , sha256 : 01ec6bd0113d86f58b4707b7fdf324db00f6082fb5f83e9011b727481b72a1b1 , size : 475M , build_date : Sat, 07 Sep 2019 06:39:44 UTC    
linux-secure-debuginfo-4.9.189-1.ph2.x86_64.rpm , sha256 : 3a5447bec02112d879c20588ef9a1b0b8c9aa6957ed0060869fa016fc82d558a , size : 179M , build_date : Sat, 07 Sep 2019 05:53:05 UTC    
linux-secure-docs-4.9.189-1.ph2.x86_64.rpm , sha256 : f9198d9b1ac66709f669a7497ab9c16d74e4c50a4682dc355420b9b30f2010ac , size : 7.3M , build_date : Sat, 07 Sep 2019 05:53:05 UTC    
linux-secure-lkcm-4.9.189-1.ph2.x86_64.rpm , sha256 : 24d29dc32f2046304e496d928bcda70d9283192b259a971c34735c7121f469d1 , size : 25K , build_date : Sat, 07 Sep 2019 05:53:05 UTC    
linux-secure-devel-4.9.189-1.ph2.x86_64.rpm , sha256 : 4e87e02d2a1861ec9fe0b8bf6d3789b08b7fde4075d15113788565d2ec6fda69 , size : 11M , build_date : Sat, 07 Sep 2019 05:53:05 UTC    
linux-sound-4.9.189-1.ph2.x86_64.rpm , sha256 : 7623af751961902e6b61a83da04ce682889fd2c39267b61795d052835bbb0a99 , size : 269K , build_date : Sat, 07 Sep 2019 06:39:44 UTC    
linux-aws-drivers-gpu-4.9.189-1.ph2.x86_64.rpm , sha256 : 836b2e72f370b7e5676d5ec6928f2082df73c69e038fbc1159c01689e72bb89d , size : 1.5M , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-drivers-gpu-4.9.189-1.ph2.x86_64.rpm , sha256 : ade804878f69c74fb5fcb17f2ab13c106aa63dd04c43c2263a1e030c19778200 , size : 1.5M , build_date : Sat, 07 Sep 2019 06:39:44 UTC    
linux-esx-4.9.189-1.ph2.x86_64.rpm , sha256 : 36660a6d0649f7d63e439d6da7ecc75abf623eb5b032dd740023910766151ce6 , size : 8.9M , build_date : Tue, 10 Sep 2019 18:14:46 UTC    
linux-secure-4.9.189-1.ph2.x86_64.rpm , sha256 : adc138628821097ab36b74a8c98bb166824bdcad05583d59d4ee56efa84a6b7e , size : 21M , build_date : Tue, 10 Sep 2019 18:14:54 UTC    
linux-aws-4.9.189-1.ph2.x86_64.rpm , sha256 : 94848b1c148b254488decf3641eb9e8951a2779b251ff19f76f0302832244d2b , size : 17M , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-aws-oprofile-4.9.189-1.ph2.x86_64.rpm , sha256 : f57c9672b5c5d1dfb567f66ff68031147add8f27b82bdf1a25214a75d65cf30d , size : 35K , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-esx-devel-4.9.189-1.ph2.x86_64.rpm , sha256 : 86de1d7b46d1db8885d2075c74f3a4ba55289209fe56fa146fd2219dc7567aed , size : 11M , build_date : Sat, 07 Sep 2019 05:49:23 UTC    
linux-4.9.189-1.ph2.x86_64.rpm , sha256 : f2f8117230066919072e5339cd8f38c4196f2b84d6bca0482a9ae1820d3503fd , size : 20M , build_date : Tue, 10 Sep 2019 18:14:37 UTC    
linux-aws-docs-4.9.189-1.ph2.x86_64.rpm , sha256 : 67ec38bb631e943ba3343bf06aadfc226756dae20fa0eea834161265fefbb06a , size : 7.3M , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-aws-sound-4.9.189-1.ph2.x86_64.rpm , sha256 : 6e88a3f5a1cc106e918ba8e66a436bada1aef34a2e94bda04da1398fd0d3ad81 , size : 263K , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-esx-docs-4.9.189-1.ph2.x86_64.rpm , sha256 : 3a4a2e8259fa15b6e08154afbdb68160e86f212623ec20ad8823382737b7156a , size : 7.3M , build_date : Sat, 07 Sep 2019 05:49:23 UTC    
linux-docs-4.9.189-1.ph2.x86_64.rpm , sha256 : b4424f8616025094505021d8e1447e42019e0e27d48f113843203eec0b450528 , size : 7.3M , build_date : Sat, 07 Sep 2019 06:39:44 UTC    
linux-tools-4.9.189-1.ph2.x86_64.rpm , sha256 : 5524dec95a458ffdac7855adc970195e3604ed54806de0c23f3da8692e93bae9 , size : 8.3M , build_date : Sat, 07 Sep 2019 06:39:44 UTC    
linux-secure-debuginfo-4.9.189-1.ph2.x86_64.rpm , sha256 : 3a5447bec02112d879c20588ef9a1b0b8c9aa6957ed0060869fa016fc82d558a , size : 179M , build_date : Sat, 07 Sep 2019 05:53:05 UTC    
linux-secure-docs-4.9.189-1.ph2.x86_64.rpm , sha256 : f9198d9b1ac66709f669a7497ab9c16d74e4c50a4682dc355420b9b30f2010ac , size : 7.3M , build_date : Sat, 07 Sep 2019 05:53:05 UTC    
linux-secure-lkcm-4.9.189-1.ph2.x86_64.rpm , sha256 : 24d29dc32f2046304e496d928bcda70d9283192b259a971c34735c7121f469d1 , size : 25K , build_date : Sat, 07 Sep 2019 05:53:05 UTC    
linux-secure-devel-4.9.189-1.ph2.x86_64.rpm , sha256 : 4e87e02d2a1861ec9fe0b8bf6d3789b08b7fde4075d15113788565d2ec6fda69 , size : 11M , build_date : Sat, 07 Sep 2019 05:53:05 UTC    
linux-secure-4.9.189-1.ph2.x86_64.rpm , sha256 : adc138628821097ab36b74a8c98bb166824bdcad05583d59d4ee56efa84a6b7e , size : 21M , build_date : Tue, 10 Sep 2019 18:14:54 UTC    
linux-aws-devel-4.9.189-1.ph2.x86_64.rpm , sha256 : c6b51d4cc503a62705be40ec7535b60009e27a1df865232c9cd9af82642a5cbb , size : 11M , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-aws-debuginfo-4.9.189-1.ph2.x86_64.rpm , sha256 : ecb4af33a8568ba4e04023a33aba384850241d1bd10c2ab54ca67cb3c1be2a11 , size : 461M , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-aws-drivers-gpu-4.9.189-1.ph2.x86_64.rpm , sha256 : 836b2e72f370b7e5676d5ec6928f2082df73c69e038fbc1159c01689e72bb89d , size : 1.5M , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-aws-4.9.189-1.ph2.x86_64.rpm , sha256 : 94848b1c148b254488decf3641eb9e8951a2779b251ff19f76f0302832244d2b , size : 17M , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-aws-oprofile-4.9.189-1.ph2.x86_64.rpm , sha256 : f57c9672b5c5d1dfb567f66ff68031147add8f27b82bdf1a25214a75d65cf30d , size : 35K , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-aws-docs-4.9.189-1.ph2.x86_64.rpm , sha256 : 67ec38bb631e943ba3343bf06aadfc226756dae20fa0eea834161265fefbb06a , size : 7.3M , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-aws-sound-4.9.189-1.ph2.x86_64.rpm , sha256 : 6e88a3f5a1cc106e918ba8e66a436bada1aef34a2e94bda04da1398fd0d3ad81 , size : 263K , build_date : Sat, 07 Sep 2019 06:38:57 UTC    
linux-esx-debuginfo-4.9.189-1.ph2.x86_64.rpm , sha256 : 6f7a2482398834ed6c21a698dccdfd9c54bc308d0572066f4caa2b665354ed78 , size : 205M , build_date : Sat, 07 Sep 2019 05:49:23 UTC    
linux-esx-4.9.189-1.ph2.x86_64.rpm , sha256 : 36660a6d0649f7d63e439d6da7ecc75abf623eb5b032dd740023910766151ce6 , size : 8.9M , build_date : Tue, 10 Sep 2019 18:14:46 UTC    
linux-esx-devel-4.9.189-1.ph2.x86_64.rpm , sha256 : 86de1d7b46d1db8885d2075c74f3a4ba55289209fe56fa146fd2219dc7567aed , size : 11M , build_date : Sat, 07 Sep 2019 05:49:23 UTC    
linux-esx-docs-4.9.189-1.ph2.x86_64.rpm , sha256 : 3a4a2e8259fa15b6e08154afbdb68160e86f212623ec20ad8823382737b7156a , size : 7.3M , build_date : Sat, 07 Sep 2019 05:49:23 UTC    
go-1.11.13-1.ph2.x86_64.rpm , sha256 : 7ec4791d956dbccc77f38ab6c47096084fae9d391cd7238ca286214cd53436e3 , size : 149M , build_date : Sat, 07 Sep 2019 05:34:03 UTC    
go-debuginfo-1.10.3-3.ph2.x86_64.rpm , sha256 : 76129887279befb930bf284a8618bc91ed996234b7e6b3167889cb43aa376f99 , size : 16M , build_date : Sat, 07 Sep 2019 05:31:51 UTC    
go-debuginfo-1.9.4-7.ph2.x86_64.rpm , sha256 : a26cf95aebc303de2054c0ddc24cc693ed5d1d61977fdc7db5ded4cad9c4a86a , size : 11M , build_date : Sat, 07 Sep 2019 05:28:40 UTC    
go-1.9.4-7.ph2.x86_64.rpm , sha256 : 50c3c01472099075b1e23c8205e608c350a92733e85654c1f606e672b8caf33a , size : 66M , build_date : Sat, 07 Sep 2019 05:28:40 UTC    
go-1.10.3-3.ph2.x86_64.rpm , sha256 : b0dd0e10ffdd9c12b085d008a2a15e0ae1382f60e75acf229bed4151813c2df3 , size : 93M , build_date : Sat, 07 Sep 2019 05:31:51 UTC    
