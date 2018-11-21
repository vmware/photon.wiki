# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0109    
Type : Security   
Severity : {'Important'}    
Issued on : 2018-11-21   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux-aws', 'linux-secure', 'linux', 'linux-esx'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-aws - ['[CVE-2018-10879](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10879)', '[CVE-2018-5391](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5391)', '[CVE-2018-14633](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14633)', '[CVE-2018-15471](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-15471)']    
linux-secure - ['[CVE-2018-10879](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10879)', '[CVE-2018-5391](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5391)', '[CVE-2018-14633](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14633)', '[CVE-2018-15471](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-15471)']    
linux - ['[CVE-2018-10879](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10879)', '[CVE-2018-5391](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5391)', '[CVE-2018-14633](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14633)', '[CVE-2018-15471](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-15471)']    
linux-esx - ['[CVE-2018-10879](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10879)', '[CVE-2018-5391](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5391)', '[CVE-2018-14633](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14633)', '[CVE-2018-15471](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-15471)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-aws', 'linux-secure', 'linux', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-aws-oprofile-4.9.137-1.ph2.x86_64.rpm , sha256 : 40493fa7688c2a2c0fca8a0e3c4dd89c99e59f94480bc1b5d4f7b95c3f8806f9 , size : 34K , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-aws-tools-4.9.137-1.ph2.x86_64.rpm , sha256 : d3b579294eaa4255165115099292c53394c9bf03c3960b942a84e5284563f409 , size : 8.2M , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-aws-sound-4.9.137-1.ph2.x86_64.rpm , sha256 : b3db9ee105cfb81aece1c794b7ab9673dd071113e3e89f13f5db58227f914d1f , size : 261K , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-aws-drivers-gpu-4.9.137-1.ph2.x86_64.rpm , sha256 : f3956bc38353583ed51dc572fd6a4e906d8f9f5fa23101965369551dbd3ba944 , size : 1.5M , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-aws-debuginfo-4.9.137-1.ph2.x86_64.rpm , sha256 : 7b10d5fb5e1cbb2b3d6796cc7eb7666276b2159093bfb06b974fc3b2897cec14 , size : 465M , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-aws-devel-4.9.137-1.ph2.x86_64.rpm , sha256 : 6abd5099d21206a4e43c777718a8f0c90f132aee2f86c7b1cd651e57ed28b962 , size : 11M , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-aws-docs-4.9.137-1.ph2.x86_64.rpm , sha256 : 4f2c779c254da795ee84f046119ca453b63462ab72404df0b840a4acf3c1eb7c , size : 7.3M , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-aws-4.9.137-1.ph2.x86_64.rpm , sha256 : 5fce0cec0450183a9f37491d7b71fede855a0d3192a4900d88fbc36948000bb1 , size : 17M , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-secure-lkcm-4.9.137-1.ph2.x86_64.rpm , sha256 : 20c2bc3a5c6d48b2763e524edc5f356585e5b1fc6f74e4a324124bb0d3a3d9f0 , size : 23K , build_date : Tue, 20 Nov 2018 15:24:52 UTC    
linux-secure-docs-4.9.137-1.ph2.x86_64.rpm , sha256 : 1531bbc44be717c5571f33f475bdf4332a315b3d1c144285c36c338d72b4f094 , size : 7.3M , build_date : Tue, 20 Nov 2018 15:24:52 UTC    
linux-secure-devel-4.9.137-1.ph2.x86_64.rpm , sha256 : fb3f44f5c629a13f371733d41eaae9bf8ad0d718d35638a6ef92e9c7d5c2d8b2 , size : 11M , build_date : Tue, 20 Nov 2018 15:24:52 UTC    
linux-secure-4.9.137-1.ph2.x86_64.rpm , sha256 : 9d708310730574b32c6533b13f12d4ac59bebe3a949fc9a761b024033eab8e09 , size : 21M , build_date : Tue, 20 Nov 2018 15:24:52 UTC    
linux-secure-debuginfo-4.9.137-1.ph2.x86_64.rpm , sha256 : b409d7425785639dc2d21f4f9367dcc62b42277eb9cdaff7c028ff5dc91b14d5 , size : 179M , build_date : Tue, 20 Nov 2018 15:24:52 UTC    
linux-api-headers-4.9.137-1.ph2.noarch.rpm , sha256 : 772e9147c348a2d4478174afa6ea220ae9b61390e59921bdd31dc0398d72b6c8 , size : 1.2M , build_date : Tue, 20 Nov 2018 14:19:18 UTC    
linux-devel-4.9.137-1.ph2.x86_64.rpm , sha256 : 1060f716de336706f7507a8d5d2d677f9627be3f182f29b91e9841e6a8f2f247 , size : 11M , build_date : Tue, 20 Nov 2018 15:52:00 UTC    
linux-debuginfo-4.9.137-1.ph2.x86_64.rpm , sha256 : bd027f05af146f7834e136150175d180b8c3abc18fef57907fd9c99f01bd0f9f , size : 473M , build_date : Tue, 20 Nov 2018 15:52:00 UTC    
linux-esx-4.9.137-1.ph2.x86_64.rpm , sha256 : b63acd72c190a29c087fb8a51e3ce2067157aca5bea8c6789df2ad9138f69e98 , size : 8.8M , build_date : Tue, 20 Nov 2018 14:52:50 UTC    
linux-aws-oprofile-4.9.137-1.ph2.x86_64.rpm , sha256 : 40493fa7688c2a2c0fca8a0e3c4dd89c99e59f94480bc1b5d4f7b95c3f8806f9 , size : 34K , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-4.9.137-1.ph2.x86_64.rpm , sha256 : 9a54ee11555b5c4c7b64b43121431fe416bb6ffec3975b88ec888438923a877c , size : 20M , build_date : Tue, 20 Nov 2018 15:52:00 UTC    
linux-secure-lkcm-4.9.137-1.ph2.x86_64.rpm , sha256 : 20c2bc3a5c6d48b2763e524edc5f356585e5b1fc6f74e4a324124bb0d3a3d9f0 , size : 23K , build_date : Tue, 20 Nov 2018 15:24:52 UTC    
linux-secure-docs-4.9.137-1.ph2.x86_64.rpm , sha256 : 1531bbc44be717c5571f33f475bdf4332a315b3d1c144285c36c338d72b4f094 , size : 7.3M , build_date : Tue, 20 Nov 2018 15:24:52 UTC    
linux-aws-tools-4.9.137-1.ph2.x86_64.rpm , sha256 : d3b579294eaa4255165115099292c53394c9bf03c3960b942a84e5284563f409 , size : 8.2M , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-aws-sound-4.9.137-1.ph2.x86_64.rpm , sha256 : b3db9ee105cfb81aece1c794b7ab9673dd071113e3e89f13f5db58227f914d1f , size : 261K , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-aws-drivers-gpu-4.9.137-1.ph2.x86_64.rpm , sha256 : f3956bc38353583ed51dc572fd6a4e906d8f9f5fa23101965369551dbd3ba944 , size : 1.5M , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-docs-4.9.137-1.ph2.x86_64.rpm , sha256 : 59647d7a2b94ff5a8c696dc77ec4f2417378e6a1aa9f9a09230584871f52816e , size : 7.3M , build_date : Tue, 20 Nov 2018 15:52:00 UTC    
linux-secure-devel-4.9.137-1.ph2.x86_64.rpm , sha256 : fb3f44f5c629a13f371733d41eaae9bf8ad0d718d35638a6ef92e9c7d5c2d8b2 , size : 11M , build_date : Tue, 20 Nov 2018 15:24:52 UTC    
linux-esx-devel-4.9.137-1.ph2.x86_64.rpm , sha256 : 75ff4fd04918a57762713675fc214e4c5d997eb3e53f2c74a0a7b3ff6899bd67 , size : 11M , build_date : Tue, 20 Nov 2018 14:52:50 UTC    
linux-secure-4.9.137-1.ph2.x86_64.rpm , sha256 : 9d708310730574b32c6533b13f12d4ac59bebe3a949fc9a761b024033eab8e09 , size : 21M , build_date : Tue, 20 Nov 2018 15:24:52 UTC    
linux-sound-4.9.137-1.ph2.x86_64.rpm , sha256 : 277a04ed2146d95dc36fdcdf7b1f121582f91527ca43c0496a210bcbeb7a09e6 , size : 266K , build_date : Tue, 20 Nov 2018 15:52:00 UTC    
linux-drivers-gpu-4.9.137-1.ph2.x86_64.rpm , sha256 : 5bcdace1086756d8af6c57041a39a3f43ea28325ab5f40202d3340074fe8122a , size : 1.5M , build_date : Tue, 20 Nov 2018 15:52:00 UTC    
linux-esx-docs-4.9.137-1.ph2.x86_64.rpm , sha256 : d724379c2a8d55ca4bc2f9acd61f286c9d2f8749ef376934de10aa64dd2608fd , size : 7.3M , build_date : Tue, 20 Nov 2018 14:52:50 UTC    
linux-oprofile-4.9.137-1.ph2.x86_64.rpm , sha256 : 52304a3c122e2495429fef420126093230f85f36d65b413bf04b49ada9f0ae95 , size : 45K , build_date : Tue, 20 Nov 2018 15:52:00 UTC    
linux-secure-debuginfo-4.9.137-1.ph2.x86_64.rpm , sha256 : b409d7425785639dc2d21f4f9367dcc62b42277eb9cdaff7c028ff5dc91b14d5 , size : 179M , build_date : Tue, 20 Nov 2018 15:24:52 UTC    
linux-tools-4.9.137-1.ph2.x86_64.rpm , sha256 : 028be2074554bf4f67bd725e8fd74afc6682d653f9831104408bb0bf822898ae , size : 8.2M , build_date : Tue, 20 Nov 2018 15:52:00 UTC    
linux-aws-debuginfo-4.9.137-1.ph2.x86_64.rpm , sha256 : 7b10d5fb5e1cbb2b3d6796cc7eb7666276b2159093bfb06b974fc3b2897cec14 , size : 465M , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-aws-devel-4.9.137-1.ph2.x86_64.rpm , sha256 : 6abd5099d21206a4e43c777718a8f0c90f132aee2f86c7b1cd651e57ed28b962 , size : 11M , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-esx-debuginfo-4.9.137-1.ph2.x86_64.rpm , sha256 : 8643519c614b3642f2568a8b8a9da82702629e6e32981362cd10f32cf83d9430 , size : 204M , build_date : Tue, 20 Nov 2018 14:52:50 UTC    
linux-aws-docs-4.9.137-1.ph2.x86_64.rpm , sha256 : 4f2c779c254da795ee84f046119ca453b63462ab72404df0b840a4acf3c1eb7c , size : 7.3M , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-aws-4.9.137-1.ph2.x86_64.rpm , sha256 : 5fce0cec0450183a9f37491d7b71fede855a0d3192a4900d88fbc36948000bb1 , size : 17M , build_date : Tue, 20 Nov 2018 15:27:11 UTC    
linux-esx-4.9.137-1.ph2.x86_64.rpm , sha256 : b63acd72c190a29c087fb8a51e3ce2067157aca5bea8c6789df2ad9138f69e98 , size : 8.8M , build_date : Tue, 20 Nov 2018 14:52:50 UTC    
linux-esx-devel-4.9.137-1.ph2.x86_64.rpm , sha256 : 75ff4fd04918a57762713675fc214e4c5d997eb3e53f2c74a0a7b3ff6899bd67 , size : 11M , build_date : Tue, 20 Nov 2018 14:52:50 UTC    
linux-esx-docs-4.9.137-1.ph2.x86_64.rpm , sha256 : d724379c2a8d55ca4bc2f9acd61f286c9d2f8749ef376934de10aa64dd2608fd , size : 7.3M , build_date : Tue, 20 Nov 2018 14:52:50 UTC    
linux-esx-debuginfo-4.9.137-1.ph2.x86_64.rpm , sha256 : 8643519c614b3642f2568a8b8a9da82702629e6e32981362cd10f32cf83d9430 , size : 204M , build_date : Tue, 20 Nov 2018 14:52:50 UTC    
