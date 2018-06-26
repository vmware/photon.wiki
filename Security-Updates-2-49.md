# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0049    
Type : Security   
Severity : {'Important', 'Moderate'}    
Issued on : 2018-05-22   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux-esx', 'linux', 'patch', 'linux-aws', 'linux-secure'} packages of Photon OS has been released.   
This kernel update mitigates vulnerability CVE-2018-3639 which is referred to as **Speculative Store Bypass issue**    
   
## Affected Packages:    
### Important    
patch - ['[CVE-2018-1000156](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000156)']    
### Moderate   
linux-aws - ['[CVE-2018-3639](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3639)']   
linux-esx - ['[CVE-2018-3639](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3639)']   
linux-secure - ['[CVE-2018-3639](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3639)']   
linux - ['[CVE-2018-3639](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3639)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux', 'linux-secure','linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-esx-docs-4.9.101-1.ph2.x86_64.rpm , sha256 : 3c86102cc7e803e76d1cf12b664b3fcc1040792990204f9f578a9db3df426500 , size : 7.3M , date : 2018-05-22    
linux-esx-4.9.101-1.ph2.x86_64.rpm , sha256 : 44c26ef6cc4c0b8c29b72a00dc0dad19fa2ae8a4ea46e14a8bbf6db778ad064b , size : 7.8M , date : 2018-05-22    
linux-esx-devel-4.9.101-1.ph2.x86_64.rpm , sha256 : e8446fce08090603318a898b4640de0732a7a36bf8f26a20fd79cfd4d2847d2b , size : 11M , date : 2018-05-22    
linux-esx-debuginfo-4.9.101-1.ph2.x86_64.rpm , sha256 : c2d11e4c3a17850a9ed2999598e27709f879ea64990214808005f854334de22d , size : 204M , date : 2018-05-22    
linux-api-headers-4.9.101-1.ph2.noarch.rpm , sha256 : df3ff6d5e7a295feba9c604746b7d58595f51cfc5babded9e457671f8eacb13a , size : 1.2M , date : 2018-05-22    
linux-esx-docs-4.9.101-1.ph2.x86_64.rpm , sha256 : 3c86102cc7e803e76d1cf12b664b3fcc1040792990204f9f578a9db3df426500 , size : 7.3M , date : 2018-05-22    
linux-secure-docs-4.9.101-1.ph2.x86_64.rpm , sha256 : e0661d13e657f98febfb0b2a6a53de10c03d4a9129fd7e29290d409e612f70df , size : 7.3M , date : 2018-05-22    
linux-devel-4.9.101-1.ph2.x86_64.rpm , sha256 : bef67b32e6ebc01140c63661e51800d4bfd0bbdf75839dade87fa7490fc97a3e , size : 11M , date : 2018-05-22    
linux-esx-4.9.101-1.ph2.x86_64.rpm , sha256 : 44c26ef6cc4c0b8c29b72a00dc0dad19fa2ae8a4ea46e14a8bbf6db778ad064b , size : 7.8M , date : 2018-05-22    
linux-secure-4.9.101-1.ph2.x86_64.rpm , sha256 : 937fa6ff65de2e2119ad5981d6b8cab5a39343e106c53df9469fa08d7543dca8 , size : 21M , date : 2018-05-22    
linux-secure-lkcm-4.9.101-1.ph2.x86_64.rpm , sha256 : b08612cc8e309a68a9fc4b8fd92b4affa49aede87cb0c1f048a9455833dc562c , size : 22K , date : 2018-05-22    
linux-tools-4.9.101-1.ph2.x86_64.rpm , sha256 : 9a2a4b60b430649206543f8c8ffe40e2be0e9b9d40702c4d0c65c914e2593c3f , size : 8.2M , date : 2018-05-22    
linux-aws-devel-4.9.101-1.ph2.x86_64.rpm , sha256 : 5d96a486fab40f608bae559306c3c8433ac1cd0450f68f69ec169a4e90b733d0 , size : 11M , date : 2018-05-22    
linux-debuginfo-4.9.101-1.ph2.x86_64.rpm , sha256 : 3c81ce5d8b2cc6dc77d91374b164c4adbd1523a9f260b04b8466583b8dddcb15 , size : 457M , date : 2018-05-22    
linux-oprofile-4.9.101-1.ph2.x86_64.rpm , sha256 : e9700aca2328906cd1ba9e8e262fbf1bae2f38c4231acb28a649dd7cde2157f9 , size : 43K , date : 2018-05-22    
linux-drivers-gpu-4.9.101-1.ph2.x86_64.rpm , sha256 : 430e071cb6a08b20aecb4d0f4b471efb1666b5e3338a1ec9d297c709fa11e27c , size : 1.5M , date : 2018-05-22    
linux-docs-4.9.101-1.ph2.x86_64.rpm , sha256 : 78e62efb679a432059859ffeee210f9c1fe33b2643fbe2e22b540dc19e1f4e59 , size : 7.3M , date : 2018-05-22    
linux-aws-debuginfo-4.9.101-1.ph2.x86_64.rpm , sha256 : f2f6fcf53af1c6a643584b61c74e0f644c0548f37ed9b1d412701ce0e6955a7b , size : 468M , date : 2018-05-22    
linux-esx-devel-4.9.101-1.ph2.x86_64.rpm , sha256 : e8446fce08090603318a898b4640de0732a7a36bf8f26a20fd79cfd4d2847d2b , size : 11M , date : 2018-05-22    
linux-aws-sound-4.9.101-1.ph2.x86_64.rpm , sha256 : 40cfc82fbc2143e70c90ec3930759ea8b9e3220adf53f6789316c1aeeb4bf354 , size : 259K , date : 2018-05-22    
linux-secure-debuginfo-4.9.101-1.ph2.x86_64.rpm , sha256 : 459aaa303a45b4b1212119030c2ba2c78dc1c7c5fa90c48e3f61ef0ff17bde01 , size : 180M , date : 2018-05-22    
linux-esx-debuginfo-4.9.101-1.ph2.x86_64.rpm , sha256 : c2d11e4c3a17850a9ed2999598e27709f879ea64990214808005f854334de22d , size : 204M , date : 2018-05-22    
linux-aws-docs-4.9.101-1.ph2.x86_64.rpm , sha256 : e537e9fe609a523e92617ef62f796d6b15319d7576a14c8ed13b75a903703d00 , size : 7.3M , date : 2018-05-22    
linux-aws-drivers-gpu-4.9.101-1.ph2.x86_64.rpm , sha256 : 9353c28ede5129ca40a2d8f738fff2d80392ce284e91b4ae65aadb1b81ca0f9a , size : 1.5M , date : 2018-05-22    
linux-secure-devel-4.9.101-1.ph2.x86_64.rpm , sha256 : a6ab461b8a1cb5fd26e9efb31f3c299017d59199d1598463280e2a88318f1276 , size : 11M , date : 2018-05-22    
linux-aws-oprofile-4.9.101-1.ph2.x86_64.rpm , sha256 : cb014ddd437f829ca4a3bbe067f57c062e5c3794f15d0cf6b18139e9133e11ea , size : 32K , date : 2018-05-22    
linux-aws-tools-4.9.101-1.ph2.x86_64.rpm , sha256 : 4ee6a5ce38a563a7c920b10012d23bbfd0b3a580161d14e9738366c232fcba13 , size : 8.2M , date : 2018-05-22    
linux-4.9.101-1.ph2.x86_64.rpm , sha256 : d76bf71ab22372d66dcec4dc420662b953a3932db2c1fce9ca5b55f51ed31b5e , size : 19M , date : 2018-05-22    
linux-aws-4.9.101-1.ph2.x86_64.rpm , sha256 : 62d4d49a3993f395e64525f64071728b4563513d903414417cf84bac7b6f132d , size : 17M , date : 2018-05-22    
linux-sound-4.9.101-1.ph2.x86_64.rpm , sha256 : 2ae8ba057dfa46f66c0ed7b4f6867a0e62911e387f0d41ea7bba38da4e5432c3 , size : 264K , date : 2018-05-22    
patch-2.7.5-6.ph2.x86_64.rpm , sha256 : bfa83b37dbf29e3cec67863d7d61570907c631f855d2a1d4deb8325973fe9e79 , size : 103K , date : 2018-05-22    
patch-debuginfo-2.7.5-6.ph2.x86_64.rpm , sha256 : bf2287e2b6492d992f7dc4b0be8ddc482e9bf5e7039fc718db6c2ad7b25d5413 , size : 424K , date : 2018-05-22    
linux-aws-devel-4.9.101-1.ph2.x86_64.rpm , sha256 : 5d96a486fab40f608bae559306c3c8433ac1cd0450f68f69ec169a4e90b733d0 , size : 11M , date : 2018-05-22    
linux-aws-debuginfo-4.9.101-1.ph2.x86_64.rpm , sha256 : f2f6fcf53af1c6a643584b61c74e0f644c0548f37ed9b1d412701ce0e6955a7b , size : 468M , date : 2018-05-22    
linux-aws-sound-4.9.101-1.ph2.x86_64.rpm , sha256 : 40cfc82fbc2143e70c90ec3930759ea8b9e3220adf53f6789316c1aeeb4bf354 , size : 259K , date : 2018-05-22    
linux-aws-docs-4.9.101-1.ph2.x86_64.rpm , sha256 : e537e9fe609a523e92617ef62f796d6b15319d7576a14c8ed13b75a903703d00 , size : 7.3M , date : 2018-05-22    
linux-aws-drivers-gpu-4.9.101-1.ph2.x86_64.rpm , sha256 : 9353c28ede5129ca40a2d8f738fff2d80392ce284e91b4ae65aadb1b81ca0f9a , size : 1.5M , date : 2018-05-22    
linux-aws-oprofile-4.9.101-1.ph2.x86_64.rpm , sha256 : cb014ddd437f829ca4a3bbe067f57c062e5c3794f15d0cf6b18139e9133e11ea , size : 32K , date : 2018-05-22    
linux-aws-tools-4.9.101-1.ph2.x86_64.rpm , sha256 : 4ee6a5ce38a563a7c920b10012d23bbfd0b3a580161d14e9738366c232fcba13 , size : 8.2M , date : 2018-05-22    
linux-aws-4.9.101-1.ph2.x86_64.rpm , sha256 : 62d4d49a3993f395e64525f64071728b4563513d903414417cf84bac7b6f132d , size : 17M , date : 2018-05-22    
linux-secure-docs-4.9.101-1.ph2.x86_64.rpm , sha256 : e0661d13e657f98febfb0b2a6a53de10c03d4a9129fd7e29290d409e612f70df , size : 7.3M , date : 2018-05-22    
linux-secure-4.9.101-1.ph2.x86_64.rpm , sha256 : 937fa6ff65de2e2119ad5981d6b8cab5a39343e106c53df9469fa08d7543dca8 , size : 21M , date : 2018-05-22    
linux-secure-lkcm-4.9.101-1.ph2.x86_64.rpm , sha256 : b08612cc8e309a68a9fc4b8fd92b4affa49aede87cb0c1f048a9455833dc562c , size : 22K , date : 2018-05-22    
linux-secure-debuginfo-4.9.101-1.ph2.x86_64.rpm , sha256 : 459aaa303a45b4b1212119030c2ba2c78dc1c7c5fa90c48e3f61ef0ff17bde01 , size : 180M , date : 2018-05-22    
linux-secure-devel-4.9.101-1.ph2.x86_64.rpm , sha256 : a6ab461b8a1cb5fd26e9efb31f3c299017d59199d1598463280e2a88318f1276 , size : 11M , date : 2018-05-22    
