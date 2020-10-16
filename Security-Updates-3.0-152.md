# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0152    
Type : Security   
Severity : ['Important']    
Issued on : 2020-10-16   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-rt', 'linux', 'linux-aws', 'linux-secure', 'linux-esx'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-rt - ['[CVE-2020-16119](https://nvd.nist.gov/vuln/detail/CVE-2020-16119)']    
linux - ['[CVE-2020-16119](https://nvd.nist.gov/vuln/detail/CVE-2020-16119)']    
linux-aws - ['[CVE-2020-16119](https://nvd.nist.gov/vuln/detail/CVE-2020-16119)']    
linux-secure - ['[CVE-2020-16119](https://nvd.nist.gov/vuln/detail/CVE-2020-16119)']    
linux-esx - ['[CVE-2020-16119](https://nvd.nist.gov/vuln/detail/CVE-2020-16119)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-rt', 'linux', 'linux-aws', 'linux-secure', 'linux-esx'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-4.19.148-4.ph3.x86_64.rpm , sha256 : 2d77cc07e110d006b522aa9c452704727dd698c36b1ad23dbea63706d4e79961 , size : 22M , build_date : Wed, 14 Oct 2020 19:00:16 UTC    
linux-aws-4.19.148-4.ph3.x86_64.rpm , sha256 : 8837e9443df7adce2bd847389238d166bb0b6d1803c316ed3c209fcbcc639afb , size : 17M , build_date : Wed, 14 Oct 2020 07:59:52 UTC    
linux-aws-devel-4.19.148-4.ph3.x86_64.rpm , sha256 : 6ea1b818b429b44b77f59ff78ee44f7670d3a5e8bfa4e77975136dbf6d24d587 , size : 16M , build_date : Wed, 14 Oct 2020 07:59:52 UTC    
linux-aws-docs-4.19.148-4.ph3.x86_64.rpm , sha256 : 238cbb012f5b528c0d491c8ff63cc76b12fda1c9c30e69fadcf05688fe5692d4 , size : 8.2M , build_date : Wed, 14 Oct 2020 07:59:52 UTC    
linux-aws-drivers-gpu-4.19.148-4.ph3.x86_64.rpm , sha256 : 3faaf4f5d60d7dbe2766c9830e0a539ed627ac58dc5943b8552495a10ce30d38 , size : 1.5M , build_date : Wed, 14 Oct 2020 07:59:52 UTC    
linux-aws-hmacgen-4.19.148-4.ph3.x86_64.rpm , sha256 : 7b0366709705098e48bf5a0324605172aa118a25e40a1deec54b7d473c4c5348 , size : 20K , build_date : Wed, 14 Oct 2020 07:59:52 UTC    
linux-aws-oprofile-4.19.148-4.ph3.x86_64.rpm , sha256 : 16a789565e9448efe007467d771c73276402d695f1a9fbbe4c657cd56f5a8f10 , size : 35K , build_date : Wed, 14 Oct 2020 07:59:52 UTC    
linux-aws-sound-4.19.148-4.ph3.x86_64.rpm , sha256 : c93b67ef201ba0449b721c817b589ab73ee6d2115578c7d9e95bd13c30d845a5 , size : 242K , build_date : Wed, 14 Oct 2020 07:59:52 UTC    
linux-devel-4.19.148-4.ph3.x86_64.rpm , sha256 : 434c37f913b6f98233d570d6b5cb095686ddde12aa3a6bd7cf3b80656284b082 , size : 13M , build_date : Wed, 14 Oct 2020 08:02:00 UTC    
linux-docs-4.19.148-4.ph3.x86_64.rpm , sha256 : e9f15bb535f84e1a07097f28de9591e9245f6b3996079cc61c25f010f92a8c3c , size : 8.3M , build_date : Wed, 14 Oct 2020 08:02:00 UTC    
linux-drivers-gpu-4.19.148-4.ph3.x86_64.rpm , sha256 : 1f1fa527d4bfe6a990ecec4bb3aba822b519789ba34fa5f7b8daad67309d2c70 , size : 1.5M , build_date : Wed, 14 Oct 2020 08:02:00 UTC    
linux-drivers-intel-sgx-4.19.148-4.ph3.x86_64.rpm , sha256 : d4b46a91c52070a04f9e69354e76a6f9db830ab9267bf7264ec842fbee4fc78e , size : 46K , build_date : Wed, 14 Oct 2020 08:02:00 UTC    
linux-drivers-sound-4.19.148-4.ph3.x86_64.rpm , sha256 : 30749ca78d8a1a1e08d3d68b95121494ed696faee7b2e26d676400dc8eedac3b , size : 538K , build_date : Wed, 14 Oct 2020 08:02:00 UTC    
linux-esx-4.19.148-6.ph3.x86_64.rpm , sha256 : c625a33f775c171f817042c71940a4a2f4131441201cd9cd7d4437677465d7a9 , size : 11M , build_date : Wed, 14 Oct 2020 19:00:08 UTC    
linux-esx-devel-4.19.148-6.ph3.x86_64.rpm , sha256 : ce0b4f5066b26950b0034b2644f9546109f5d349254172d39d55ca13c3c838f5 , size : 12M , build_date : Wed, 14 Oct 2020 07:53:09 UTC    
linux-esx-docs-4.19.148-6.ph3.x86_64.rpm , sha256 : 5152bee96ae3cd8c473c4fd3ad9651ee8aad5e5246b390f0d06ad1fb1b7314a5 , size : 8.2M , build_date : Wed, 14 Oct 2020 07:53:09 UTC    
linux-esx-hmacgen-4.19.148-6.ph3.x86_64.rpm , sha256 : 7b88346b233239c719d83684928123a78535ce596dba4c0fbab44d29fc18db65 , size : 33K , build_date : Wed, 14 Oct 2020 07:53:09 UTC    
linux-hmacgen-4.19.148-4.ph3.x86_64.rpm , sha256 : 8baa42c328d8b5f7cdafcac91ae9c8cde4372d0692bd775727c9aa374702691e , size : 36K , build_date : Wed, 14 Oct 2020 08:02:00 UTC    
linux-oprofile-4.19.148-4.ph3.x86_64.rpm , sha256 : c2fad5f8f05f96847780dcbbec043904ed812e8717582811e3d8a1284f038198 , size : 51K , build_date : Wed, 14 Oct 2020 08:02:00 UTC    
linux-python3-perf-4.19.148-4.ph3.x86_64.rpm , sha256 : af29a2a136b1450fbe4f0fbe8d7b8e894c136e716a5f2150f315e27da40dc8a7 , size : 158K , build_date : Wed, 14 Oct 2020 08:02:00 UTC    
linux-rt-4.19.148-4.ph3.x86_64.rpm , sha256 : 3d8c8a4d866ef559464024c524c35f246577a3d42d791e699c612b27dc84726e , size : 21M , build_date : Wed, 14 Oct 2020 19:00:13 UTC    
linux-rt-devel-4.19.148-4.ph3.x86_64.rpm , sha256 : d4c49fa278eb4a67068b92a0547530ac946f06de27e025a64f6e49bbdac6f2a6 , size : 13M , build_date : Wed, 14 Oct 2020 07:57:45 UTC    
linux-rt-docs-4.19.148-4.ph3.x86_64.rpm , sha256 : c17dcec4df90402ddd3c872d69ea549b6e4e1b0be1eaa08222360e76b42be4ef , size : 8.2M , build_date : Wed, 14 Oct 2020 07:57:45 UTC    
linux-secure-4.19.148-3.ph3.x86_64.rpm , sha256 : a77c24f1675932831cb28aa2c3bc0017883e08f0805668500c271746371d9c94 , size : 23M , build_date : Wed, 14 Oct 2020 19:03:25 UTC    
linux-secure-devel-4.19.148-3.ph3.x86_64.rpm , sha256 : fe840efe0087b8651aedebc884c55aa138bac338700d3caaa9ccd08907e3a661 , size : 13M , build_date : Wed, 14 Oct 2020 07:56:52 UTC    
linux-secure-docs-4.19.148-3.ph3.x86_64.rpm , sha256 : 4bf74fb3c7bb4f18d1de3298bc60d386f4a9b94bbe2ff57af4a29353206d8578 , size : 8.2M , build_date : Wed, 14 Oct 2020 07:56:52 UTC    
linux-secure-hmacgen-4.19.148-3.ph3.x86_64.rpm , sha256 : 1f995815ed0bc53ac06f843c1c28fe311bfac05c9225219d5335ac3b1df671b3 , size : 26K , build_date : Wed, 14 Oct 2020 07:56:52 UTC    
linux-secure-lkcm-4.19.148-3.ph3.x86_64.rpm , sha256 : 696f9931d898add6595e8c34f351b1054abc5c027a3a8ccbd78f29bce106c162 , size : 28K , build_date : Wed, 14 Oct 2020 07:56:52 UTC    
linux-tools-4.19.148-4.ph3.x86_64.rpm , sha256 : 2904426701ee309157e9831d7efba2393dd6fec3a0d974d4f0295d3efb79c195 , size : 9.8M , build_date : Wed, 14 Oct 2020 08:02:00 UTC    
