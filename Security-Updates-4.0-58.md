# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-4.0-0058    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-07-07   
Affected Versions : Photon OS 4.0    
   
## Details   
An update of {'linux-rt', 'linux-aws', 'linux', 'linux-secure'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-rt - ['[CVE-2021-28691](https://nvd.nist.gov/vuln/detail/CVE-2021-28691)']    
linux-aws - ['[CVE-2021-28691](https://nvd.nist.gov/vuln/detail/CVE-2021-28691)']    
linux - ['[CVE-2021-28691](https://nvd.nist.gov/vuln/detail/CVE-2021-28691)']    
linux-secure - ['[CVE-2021-28691](https://nvd.nist.gov/vuln/detail/CVE-2021-28691)']    
### Moderate    
linux-rt - ['[CVE-2021-34693](https://nvd.nist.gov/vuln/detail/CVE-2021-34693)']   
linux-aws - ['[CVE-2021-34693](https://nvd.nist.gov/vuln/detail/CVE-2021-34693)']   
linux - ['[CVE-2021-34693](https://nvd.nist.gov/vuln/detail/CVE-2021-34693)']   
linux-secure - ['[CVE-2021-34693](https://nvd.nist.gov/vuln/detail/CVE-2021-34693)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-rt', 'linux-aws', 'linux', 'linux-secure'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-5.10.46-1.ph4.noarch.rpm , sha256 : 246f94a9a9f57cf58fd6f32815c4e9bc17322a6d27deebe5b735a3b78925a91a , size : 1.3M , build_date : Tue, 06 Jul 2021 19:51:29 PDT    
linux-5.10.46-1.ph4.x86_64.rpm , sha256 : 8721489ef6db6904bb0926a4697edd6a4a4b376b5f2c77c098f245a182b1064f , size : 29M , build_date : Tue, 06 Jul 2021 21:45:28 PDT    
linux-aws-5.10.46-1.ph4.x86_64.rpm , sha256 : 3fa5b4833022574a477beccc25a981876d8e6e0c4af8e21d9e21327a0ab0db64 , size : 23M , build_date : Tue, 06 Jul 2021 20:01:07 PDT    
linux-aws-devel-5.10.46-1.ph4.x86_64.rpm , sha256 : 15b712e4d3cc5e28a1df14766f129566dd97e4c4db0acfb4911cc22137de7a09 , size : 12M , build_date : Tue, 06 Jul 2021 20:01:07 PDT    
linux-aws-docs-5.10.46-1.ph4.x86_64.rpm , sha256 : fe6b95bdac1285174d497ecf3938c8d2bb812051a421b1c31e0ec2cd11bd6ab9 , size : 7.8M , build_date : Tue, 06 Jul 2021 20:01:07 PDT    
linux-aws-drivers-gpu-5.10.46-1.ph4.x86_64.rpm , sha256 : fc586f954008774d418a50194e71004e253b6e99d70e9309394f49a751491553 , size : 2.2M , build_date : Tue, 06 Jul 2021 20:01:07 PDT    
linux-aws-oprofile-5.10.46-1.ph4.x86_64.rpm , sha256 : 4a3cc5518654cbc17c8ae841b8f7e1f06dc118fbfd2f8c15d67b75b0f402bc6c , size : 38K , build_date : Tue, 06 Jul 2021 20:01:07 PDT    
linux-aws-sound-5.10.46-1.ph4.x86_64.rpm , sha256 : 3355828375ac49ba4fd4e1a8d1427e3f9b23bd23a525baa1f473a39842cb35ee , size : 252K , build_date : Tue, 06 Jul 2021 20:01:07 PDT    
linux-devel-5.10.46-1.ph4.x86_64.rpm , sha256 : 8690f30efd6558e23e3676c9898f1861c209fbee225b3d4efbd507a869127341 , size : 12M , build_date : Tue, 06 Jul 2021 20:01:12 PDT    
linux-docs-5.10.46-1.ph4.x86_64.rpm , sha256 : 6d25aed13170c7e480f00c7033552f14d93f1c0b2aecdc4aa64af9aa49f8795a , size : 7.8M , build_date : Tue, 06 Jul 2021 20:01:12 PDT    
linux-drivers-gpu-5.10.46-1.ph4.x86_64.rpm , sha256 : c8be6fd371a2f43d0672eb71fcea975ab95541f101cfdc431d1c1c808214dff6 , size : 3.5M , build_date : Tue, 06 Jul 2021 20:01:12 PDT    
linux-drivers-intel-sgx-5.10.46-1.ph4.x86_64.rpm , sha256 : eaaf605337ec8d472d7316e9bd383420d6eaa4b4f80964ea3b700f43d1c70da7 , size : 51K , build_date : Tue, 06 Jul 2021 20:01:12 PDT    
linux-drivers-sound-5.10.46-1.ph4.x86_64.rpm , sha256 : 600d23522860b9754dfd03e0f2452980029873f0852582638b045be8bf6e8422 , size : 610K , build_date : Tue, 06 Jul 2021 20:01:12 PDT    
linux-esx-5.10.46-1.ph4.x86_64.rpm , sha256 : 80460c2e611b0dd19960c58ebbac43ce410e8d072be2d3be2967c839fd3a2410 , size : 12M , build_date : Tue, 06 Jul 2021 21:46:55 PDT    
linux-esx-devel-5.10.46-1.ph4.x86_64.rpm , sha256 : 9550abd068743623ea269b98275b5a94c24283867733009f0c4e835216382500 , size : 11M , build_date : Tue, 06 Jul 2021 20:00:54 PDT    
linux-esx-docs-5.10.46-1.ph4.x86_64.rpm , sha256 : 50c55d7b48cc8dc75628821d4a0a96909f8171c61ebc972057a27b0f34105eba , size : 7.8M , build_date : Tue, 06 Jul 2021 20:00:54 PDT    
linux-oprofile-5.10.46-1.ph4.x86_64.rpm , sha256 : 837e474206e2f510783ebc60a62794a03b2fd16725adf45e00c2df5f8615f688 , size : 57K , build_date : Tue, 06 Jul 2021 20:01:12 PDT    
linux-python3-perf-5.10.46-1.ph4.x86_64.rpm , sha256 : 6bb5ee64555bde18679361fd2cd671908981715556d18451e13d8be7bab446f0 , size : 168K , build_date : Tue, 06 Jul 2021 20:01:12 PDT    
linux-rt-5.10.46-1.ph4.x86_64.rpm , sha256 : c5e57ec2e4f025731790078481d1b6833cf0fcaecc994a512637d86ba7f8d4a0 , size : 28M , build_date : Tue, 06 Jul 2021 21:45:27 PDT    
linux-rt-devel-5.10.46-1.ph4.x86_64.rpm , sha256 : ba9b591561c4a92d6c31d9f85599f5ffc549c661d981fda0c8772ce0a4cf8779 , size : 12M , build_date : Tue, 06 Jul 2021 20:01:23 PDT    
linux-rt-docs-5.10.46-1.ph4.x86_64.rpm , sha256 : 23b166c70c081baa028f2786377d7f6948fafae35fe781a761bf18c2fca6e8f0 , size : 7.8M , build_date : Tue, 06 Jul 2021 20:01:23 PDT    
linux-secure-5.10.46-1.ph4.x86_64.rpm , sha256 : 149901466e29a90133b859288b0bb209e282f7ae3aad620b2d824549ae131424 , size : 26M , build_date : Tue, 06 Jul 2021 21:45:37 PDT    
linux-secure-devel-5.10.46-1.ph4.x86_64.rpm , sha256 : 999a90af179fe6e9f41ffa6acb0d548db66bd806cd1efd905979f972f7e283b8 , size : 12M , build_date : Tue, 06 Jul 2021 20:00:53 PDT    
linux-secure-docs-5.10.46-1.ph4.x86_64.rpm , sha256 : 1df9f1e7192a3cefbe7ec36d16f83d6e0bf2aeed13154f04e9927684ce3deb94 , size : 7.8M , build_date : Tue, 06 Jul 2021 20:00:53 PDT    
linux-tools-5.10.46-1.ph4.x86_64.rpm , sha256 : 8957268f3705f55b2c75ad64a09475900a251d31d945c5f52ed2f18019f9488d , size : 1.7M , build_date : Tue, 06 Jul 2021 20:01:12 PDT    

