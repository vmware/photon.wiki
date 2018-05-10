# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0042    
Type : Security   
Severity : {'Important'}    
Issued on : 2018-05-04   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux', 'linux-esx', 'linux-aws', 'linux-secure'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux - ['[CVE-2018-1000026](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000026)', '[CVE-2017-18255](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18255)']    
linux-esx - ['[CVE-2018-1000026](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000026)', '[CVE-2017-18255](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18255)']    
linux-aws - ['[CVE-2017-18255](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18255)']    
linux-secure - ['[CVE-2018-1000026](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000026)', '[CVE-2017-18255](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18255)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx', 'linux-secure','linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-aws-debuginfo-4.9.97-3.ph2.x86_64.rpm , sha256 : a4542f4197e7a760011355ad21d2fe54b7486d5e0c2e4cccab3b097b56714bb6 , size : 468M , date : 2018-05-05    
linux-drivers-gpu-4.9.97-3.ph2.x86_64.rpm , sha256 : 92b0f0ac623d7b5a3d2dc5859f87b71e31aed66358c324b1f9ddf026720b6437 , size : 1.5M , date : 2018-05-04    
linux-sound-4.9.97-3.ph2.x86_64.rpm , sha256 : 42580f9af54ff91bffcf1f47a58f0ed1b090d4b3080737466e981232b3b32d4f , size : 264K , date : 2018-05-04    
linux-esx-docs-4.9.97-3.ph2.x86_64.rpm , sha256 : 694f2fdfa972fe0cf1804fe7b51e34008d9eac9afdf93ff57944e77739aa433d , size : 7.3M , date : 2018-05-04    
linux-tools-4.9.97-3.ph2.x86_64.rpm , sha256 : 790bb7c7c520c23967b8b92b9ef1dcfefab5a23dd8a87bb6a7f7dd609ab389b6 , size : 8.2M , date : 2018-05-04    
linux-aws-oprofile-4.9.97-3.ph2.x86_64.rpm , sha256 : 11cc7ef207195e71d681173cd078299d0432e3db343fb6d0160ed9bf8c11617c , size : 31K , date : 2018-05-04    
linux-esx-devel-4.9.97-3.ph2.x86_64.rpm , sha256 : 555df3e19605bbcad59dab7c22f694781d29646ff9c2200ba36681e86d948166 , size : 11M , date : 2018-05-04    
linux-aws-docs-4.9.97-3.ph2.x86_64.rpm , sha256 : 7bf1e92c7ae22e1a087d36b67c22c3292f598e8e61525242376c1858bf67b3b0 , size : 7.3M , date : 2018-05-04    
linux-secure-lkcm-4.9.97-3.ph2.x86_64.rpm , sha256 : 254d2b29f5f3784a69e32c6343363e210926af53157a12a9157382aca58f4bfd , size : 21K , date : 2018-05-04    
linux-aws-sound-4.9.97-3.ph2.x86_64.rpm , sha256 : e7d588a4056079491c215f6170b8c6a3d9e4df7f7c7e8464d0eb49860616d964 , size : 258K , date : 2018-05-04    
linux-secure-docs-4.9.97-3.ph2.x86_64.rpm , sha256 : 0758d7ae373e938f914962f411a9fb7a76a0e497d96f291e6d7df06d87ae7fea , size : 7.3M , date : 2018-05-04    
linux-debuginfo-4.9.97-3.ph2.x86_64.rpm , sha256 : b7c2559cce1c31e2d9114aeba4e43d4ade2dd23cda1f465274632c22e6bc9513 , size : 457M , date : 2018-05-05    
linux-devel-4.9.97-3.ph2.x86_64.rpm , sha256 : 8815e45d87a9a27fedb654a02a1fe32148cbd1e247f3fa0ec0ac9a370d6f20e0 , size : 11M , date : 2018-05-04    
linux-aws-devel-4.9.97-3.ph2.x86_64.rpm , sha256 : 17da755909fd4c2b902fdf58082d0cf215968eef30a341664157e33d2b203dc7 , size : 11M , date : 2018-05-04    
linux-4.9.97-3.ph2.x86_64.rpm , sha256 : 4b8aabe6547123b629c7289b7a650ac396b3555280ead48fed93eb50e9c70c04 , size : 19M , date : 2018-05-04    
linux-secure-4.9.97-3.ph2.x86_64.rpm , sha256 : 569c3b7dcb67ebfa1e95191050841a5c21826750ac038020603d1660a7eada5f , size : 21M , date : 2018-05-04    
linux-secure-devel-4.9.97-3.ph2.x86_64.rpm , sha256 : 17408eb79d5c55c97861f6d80441bb4d04c154a7a63b494f137204e9763f891f , size : 11M , date : 2018-05-04    
linux-aws-drivers-gpu-4.9.97-3.ph2.x86_64.rpm , sha256 : 56c3bbb611531a678036443c5d242049655365e35b359804f5283e18cd7b2fed , size : 1.5M , date : 2018-05-04    
linux-esx-debuginfo-4.9.97-3.ph2.x86_64.rpm , sha256 : 6b232a813522bcf0615735f8a2b7613b257e1a36dbb03f8b51bf72e4b144914a , size : 204M , date : 2018-05-05    
linux-esx-4.9.97-3.ph2.x86_64.rpm , sha256 : bf2fcc416567f02f7179a8fae1c35970f7e15484e211acefdd24ffb224a6d599 , size : 7.8M , date : 2018-05-04    
linux-docs-4.9.97-3.ph2.x86_64.rpm , sha256 : f4cc78ce6aa9e9335313b9f5e15569df712cd8834815affc08093764e672d0d2 , size : 7.3M , date : 2018-05-04    
linux-aws-tools-4.9.97-3.ph2.x86_64.rpm , sha256 : 1b1443081ad399599ce6681f8d281214b8dcc494c2f572c7d307b224fd4840a2 , size : 8.2M , date : 2018-05-04    
linux-aws-4.9.97-3.ph2.x86_64.rpm , sha256 : c7808c083ec51170341d264333b3b8a546d2f91498b10494cdc38c16d18feb63 , size : 17M , date : 2018-05-04    
linux-secure-debuginfo-4.9.97-3.ph2.x86_64.rpm , sha256 : 16b25e9137196afc8362bb900f1378322b19feac4f2c46cbe24a06401fe7b7ad , size : 179M , date : 2018-05-05    
linux-oprofile-4.9.97-3.ph2.x86_64.rpm , sha256 : e2b9565de16adb5c25e14381d5a43b79590cc78cf59412c618592852f51dceb8 , size : 43K , date : 2018-05-04    
linux-esx-docs-4.9.97-3.ph2.x86_64.rpm , sha256 : 694f2fdfa972fe0cf1804fe7b51e34008d9eac9afdf93ff57944e77739aa433d , size : 7.3M , date : 2018-05-04    
linux-esx-devel-4.9.97-3.ph2.x86_64.rpm , sha256 : 555df3e19605bbcad59dab7c22f694781d29646ff9c2200ba36681e86d948166 , size : 11M , date : 2018-05-04    
linux-esx-debuginfo-4.9.97-3.ph2.x86_64.rpm , sha256 : 6b232a813522bcf0615735f8a2b7613b257e1a36dbb03f8b51bf72e4b144914a , size : 204M , date : 2018-05-05    
linux-esx-4.9.97-3.ph2.x86_64.rpm , sha256 : bf2fcc416567f02f7179a8fae1c35970f7e15484e211acefdd24ffb224a6d599 , size : 7.8M , date : 2018-05-04    
linux-aws-debuginfo-4.9.97-3.ph2.x86_64.rpm , sha256 : a4542f4197e7a760011355ad21d2fe54b7486d5e0c2e4cccab3b097b56714bb6 , size : 468M , date : 2018-05-05    
linux-aws-oprofile-4.9.97-3.ph2.x86_64.rpm , sha256 : 11cc7ef207195e71d681173cd078299d0432e3db343fb6d0160ed9bf8c11617c , size : 31K , date : 2018-05-04    
linux-aws-docs-4.9.97-3.ph2.x86_64.rpm , sha256 : 7bf1e92c7ae22e1a087d36b67c22c3292f598e8e61525242376c1858bf67b3b0 , size : 7.3M , date : 2018-05-04    
linux-aws-sound-4.9.97-3.ph2.x86_64.rpm , sha256 : e7d588a4056079491c215f6170b8c6a3d9e4df7f7c7e8464d0eb49860616d964 , size : 258K , date : 2018-05-04    
linux-aws-devel-4.9.97-3.ph2.x86_64.rpm , sha256 : 17da755909fd4c2b902fdf58082d0cf215968eef30a341664157e33d2b203dc7 , size : 11M , date : 2018-05-04    
linux-aws-drivers-gpu-4.9.97-3.ph2.x86_64.rpm , sha256 : 56c3bbb611531a678036443c5d242049655365e35b359804f5283e18cd7b2fed , size : 1.5M , date : 2018-05-04    
linux-aws-tools-4.9.97-3.ph2.x86_64.rpm , sha256 : 1b1443081ad399599ce6681f8d281214b8dcc494c2f572c7d307b224fd4840a2 , size : 8.2M , date : 2018-05-04    
linux-aws-4.9.97-3.ph2.x86_64.rpm , sha256 : c7808c083ec51170341d264333b3b8a546d2f91498b10494cdc38c16d18feb63 , size : 17M , date : 2018-05-04    
linux-secure-lkcm-4.9.97-3.ph2.x86_64.rpm , sha256 : 254d2b29f5f3784a69e32c6343363e210926af53157a12a9157382aca58f4bfd , size : 21K , date : 2018-05-04    
linux-secure-docs-4.9.97-3.ph2.x86_64.rpm , sha256 : 0758d7ae373e938f914962f411a9fb7a76a0e497d96f291e6d7df06d87ae7fea , size : 7.3M , date : 2018-05-04    
linux-secure-4.9.97-3.ph2.x86_64.rpm , sha256 : 569c3b7dcb67ebfa1e95191050841a5c21826750ac038020603d1660a7eada5f , size : 21M , date : 2018-05-04    
linux-secure-devel-4.9.97-3.ph2.x86_64.rpm , sha256 : 17408eb79d5c55c97861f6d80441bb4d04c154a7a63b494f137204e9763f891f , size : 11M , date : 2018-05-04    
linux-secure-debuginfo-4.9.97-3.ph2.x86_64.rpm , sha256 : 16b25e9137196afc8362bb900f1378322b19feac4f2c46cbe24a06401fe7b7ad , size : 179M , date : 2018-05-05    
