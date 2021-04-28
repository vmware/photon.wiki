# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-4.0-0013    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-04-22   
Affected Versions : Photon OS 4.0    
   
## Details   
An update of {'linux-rt', 'go', 'linux-aws', 'linux-secure', 'linux-esx', 'linux'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-rt - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
go - ['[CVE-2021-27918](https://nvd.nist.gov/vuln/detail/CVE-2021-27918)']    
linux-aws - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
linux-secure - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
linux-esx - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
linux - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
### Moderate    
go - ['[CVE-2021-3114](https://nvd.nist.gov/vuln/detail/CVE-2021-3114)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-rt', 'linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
go-1.16.2-1.ph4.x86_64.rpm , sha256 : f33fb21f3c26d5409f27b05e5d48205de72c101e96fe0ce66f98d037833f5e41 , size : 97M , build_date : Thu, 22 Apr 2021 02:51:21 UTC    
go-md2man-2.0.0-4.ph4.x86_64.rpm , sha256 : 74296d893838fe48677b0a6f4c14866ef81b744a855cd225f8a84138230239e5 , size : 741K , build_date : Thu, 22 Apr 2021 03:24:05 UTC    
linux-5.10.25-3.ph4.x86_64.rpm , sha256 : aa4eac3b7fe9027a853549b0cb07b01ff3627f637b7e23cc238295a7670f61f0 , size : 29M , build_date : Thu, 22 Apr 2021 04:37:10 UTC    
linux-aws-5.10.25-3.ph4.x86_64.rpm , sha256 : 62e8e1ce41908cc6243a9f5da82b479c857848c273c9d354d508033cebc75d43 , size : 23M , build_date : Thu, 22 Apr 2021 02:53:40 UTC    
linux-aws-devel-5.10.25-3.ph4.x86_64.rpm , sha256 : 21c587313f9df7122f9cd98638d5de44237eb79542a1dbb0a832e22317429ed5 , size : 12M , build_date : Thu, 22 Apr 2021 02:53:40 UTC    
linux-aws-docs-5.10.25-3.ph4.x86_64.rpm , sha256 : edd05599e787d3c298bf2c840915168e2332af6097750ed9925256bcfb977dfa , size : 7.8M , build_date : Thu, 22 Apr 2021 02:53:40 UTC    
linux-aws-drivers-gpu-5.10.25-3.ph4.x86_64.rpm , sha256 : a7f07570bf1fee1fc199619186a3bd231df71b9378cceedc35f2845f5ab37266 , size : 2.2M , build_date : Thu, 22 Apr 2021 02:53:40 UTC    
linux-aws-oprofile-5.10.25-3.ph4.x86_64.rpm , sha256 : b76615d1075de86a5d4d338fffa16c47fecfc426c0ade59ffb96b0421daa6842 , size : 37K , build_date : Thu, 22 Apr 2021 02:53:40 UTC    
linux-aws-sound-5.10.25-3.ph4.x86_64.rpm , sha256 : fa654042cc8e0c2c5bb7f23af665a6537dca048ff07811f2ebb09f1e5b13765a , size : 251K , build_date : Thu, 22 Apr 2021 02:53:40 UTC    
linux-devel-5.10.25-3.ph4.x86_64.rpm , sha256 : e3327067883072e53c4c0b66252fec70c8508c93376ba72c61e8edfab7478d0c , size : 12M , build_date : Thu, 22 Apr 2021 02:53:41 UTC    
linux-docs-5.10.25-3.ph4.x86_64.rpm , sha256 : 3277dcb7bd76c1c946dbe1239141e24b3ffc1d817a83d7923651bb98f22330a9 , size : 7.8M , build_date : Thu, 22 Apr 2021 02:53:41 UTC    
linux-drivers-gpu-5.10.25-3.ph4.x86_64.rpm , sha256 : 7f27de3984b87fceb6a26c4bbd4a658aeb77cfd52673d6869377376952d991e4 , size : 3.5M , build_date : Thu, 22 Apr 2021 02:53:41 UTC    
linux-drivers-intel-sgx-5.10.25-3.ph4.x86_64.rpm , sha256 : 8330f93c7e41ed4e4950506447152d010f2ff1bd3110f53d851be235d25b0613 , size : 49K , build_date : Thu, 22 Apr 2021 02:53:41 UTC    
linux-drivers-sound-5.10.25-3.ph4.x86_64.rpm , sha256 : e8ea9b6db52bbdb37f506150485b38fc77278625f5e4a09009baf103a4284ad4 , size : 607K , build_date : Thu, 22 Apr 2021 02:53:41 UTC    
linux-esx-5.10.25-3.ph4.x86_64.rpm , sha256 : cf745cffd7462476a415cb1e81a1d3f095e315e445102b6ca81b37b15269bc9b , size : 12M , build_date : Thu, 22 Apr 2021 04:39:23 UTC    
linux-esx-devel-5.10.25-3.ph4.x86_64.rpm , sha256 : 50307c7c1de1ef65c1ac60cf7f20ec052a1d5717c7aaf7974a8627640c471402 , size : 11M , build_date : Thu, 22 Apr 2021 02:51:27 UTC    
linux-esx-docs-5.10.25-3.ph4.x86_64.rpm , sha256 : b7a0fcc8e9c8326af6dbf41000921484664cc5f73b16b4cc62e135b698000cde , size : 7.8M , build_date : Thu, 22 Apr 2021 02:51:27 UTC    
linux-oprofile-5.10.25-3.ph4.x86_64.rpm , sha256 : c9dd5917c58d89a6d620c67e7142503f7acacaa4caebd2f779673203d152321c , size : 55K , build_date : Thu, 22 Apr 2021 02:53:41 UTC    
linux-python3-perf-5.10.25-3.ph4.x86_64.rpm , sha256 : a43b23f4fddf8bfd2cff0f606cc57deb01f055407152503a23c585b2ef55b4c0 , size : 166K , build_date : Thu, 22 Apr 2021 02:53:41 UTC    
linux-rt-5.10.25-3.ph4.x86_64.rpm , sha256 : d048fccc6011a81047dec36f27d7da6decfeedf9eeb888720b2db73390ab72b1 , size : 28M , build_date : Thu, 22 Apr 2021 04:37:26 UTC    
linux-rt-devel-5.10.25-3.ph4.x86_64.rpm , sha256 : c1b1413c4795f0ed01d24fb3b1731a189e78c1d9f14fd450f92233cd1c977641 , size : 12M , build_date : Thu, 22 Apr 2021 02:54:06 UTC    
linux-rt-docs-5.10.25-3.ph4.x86_64.rpm , sha256 : a00928507a7104564743036e5555900c6ae803f94780cb320ee1f2bd3408c7bd , size : 7.8M , build_date : Thu, 22 Apr 2021 02:54:06 UTC    
linux-secure-5.10.25-3.ph4.x86_64.rpm , sha256 : a6896dc5e96f96bd7c8fdc4250ac51a736e4f6c612dc52d5fd5ac286d2aa2c3f , size : 26M , build_date : Thu, 22 Apr 2021 04:39:31 UTC    
linux-secure-devel-5.10.25-3.ph4.x86_64.rpm , sha256 : 998da5f3e01e3503888060ed87ca1d71126c5b2b4eecbc800a0523c707eda356 , size : 12M , build_date : Thu, 22 Apr 2021 02:51:27 UTC    
linux-secure-docs-5.10.25-3.ph4.x86_64.rpm , sha256 : 44eb87ee4c2fd4155926f59bb51d3f3d945761b37217b54026219c9df26d7287 , size : 7.8M , build_date : Thu, 22 Apr 2021 02:51:27 UTC    
linux-tools-5.10.25-3.ph4.x86_64.rpm , sha256 : 98aef919facf1c8dd7ef187af856ab2ff30972790f629f0deaaf7f0677c692b6 , size : 1.7M , build_date : Thu, 22 Apr 2021 02:53:41 UTC    

