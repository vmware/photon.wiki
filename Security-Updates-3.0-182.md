# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0182    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-01-06   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux', 'linux-esx', 'linux-rt', 'linux-secure', 'linux-aws'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux - ['[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)', '[CVE-2020-29569](https://nvd.nist.gov/vuln/detail/CVE-2020-29569)']    
linux-esx - ['[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)']    
linux-rt - ['[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)']    
linux-secure - ['[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)']    
linux-aws - ['[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)', '[CVE-2020-29569](https://nvd.nist.gov/vuln/detail/CVE-2020-29569)']    
### Moderate    
linux - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)']   
linux-esx - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)']   
linux-rt - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)']   
linux-secure - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)']   
linux-aws - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx', 'linux-rt', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.19.164-1.ph3.noarch.rpm , sha256 : cab919a1989e6ec11290dc56b43e679033df01d7a5808c19e94f72744e3c0f00 , size : 1.4M , build_date : Wed, 06 Jan 2021 02:17:28 UTC    
linux-4.19.164-1.ph3.x86_64.rpm , sha256 : 1485ed3e5507bd021426a6139e99a0a4b62f7bc71926198d7db44c8d6bdb90cb , size : 22M , build_date : Wed, 06 Jan 2021 03:47:00 UTC    
linux-aws-4.19.164-1.ph3.x86_64.rpm , sha256 : 3f4f34e729f37dfa37d5159dd0ea2b77cff541f32b4123b95ffa9029ff8b79a4 , size : 17M , build_date : Wed, 06 Jan 2021 02:57:15 UTC    
linux-aws-devel-4.19.164-1.ph3.x86_64.rpm , sha256 : 9b724a93cb528ea3bc19743a1614e249d869e07bcda0692c5c560e877241cc37 , size : 17M , build_date : Wed, 06 Jan 2021 02:57:15 UTC    
linux-aws-docs-4.19.164-1.ph3.x86_64.rpm , sha256 : 0cc45c1e60fecc10000e16a881c7965daa705c6f75646d3986021a45ff053b50 , size : 8.2M , build_date : Wed, 06 Jan 2021 02:57:15 UTC    
linux-aws-drivers-gpu-4.19.164-1.ph3.x86_64.rpm , sha256 : a4e6d47bd40e95aca3f11b241e318cfbcfe4d50b514b515dd3d2cbb8171982d4 , size : 1.5M , build_date : Wed, 06 Jan 2021 02:57:15 UTC    
linux-aws-hmacgen-4.19.164-1.ph3.x86_64.rpm , sha256 : df8b276b91fcf0ed9b4d54840792b304a0685c83635944ba63b2898b0ce637db , size : 21K , build_date : Wed, 06 Jan 2021 02:57:15 UTC    
linux-aws-oprofile-4.19.164-1.ph3.x86_64.rpm , sha256 : 79b01b3f43f020fd5c0fddca67955efd666d78411a973823afb6607ce20314ce , size : 36K , build_date : Wed, 06 Jan 2021 02:57:15 UTC    
linux-aws-sound-4.19.164-1.ph3.x86_64.rpm , sha256 : eb7574b8f3a95c0d842614d8ee0642248bfbb755feb08c95917758da3d8060f7 , size : 244K , build_date : Wed, 06 Jan 2021 02:57:15 UTC    
linux-devel-4.19.164-1.ph3.x86_64.rpm , sha256 : cf302d44aa4eff2595ec161697a197444e2db849dc49e03e01f0ff277c54306a , size : 13M , build_date : Wed, 06 Jan 2021 03:02:38 UTC    
linux-docs-4.19.164-1.ph3.x86_64.rpm , sha256 : e90dd1378daac9c0df9ed51e0ecddf032189f3cfe6dd5d1814ec02bf5bd3255f , size : 8.3M , build_date : Wed, 06 Jan 2021 03:02:38 UTC    
linux-drivers-gpu-4.19.164-1.ph3.x86_64.rpm , sha256 : b9860389de301d804ced42047ad3ef3669be1f0ecaec766189ccfa5d7a36905a , size : 1.5M , build_date : Wed, 06 Jan 2021 03:02:38 UTC    
linux-drivers-intel-sgx-4.19.164-1.ph3.x86_64.rpm , sha256 : d15f2947ab472be97bbfe7ce5c4e8ce5108b20c151338ea7013188c6dbcb40b1 , size : 48K , build_date : Wed, 06 Jan 2021 03:02:38 UTC    
linux-drivers-sound-4.19.164-1.ph3.x86_64.rpm , sha256 : 0437e365320f97497ad1f422d4cbe71f6e2300926a4b5876e6f871f060282d8c , size : 541K , build_date : Wed, 06 Jan 2021 03:02:38 UTC    
linux-esx-4.19.164-1.ph3.x86_64.rpm , sha256 : 60d5771f23a302a0761696fef895b06e66bc1fef148479f6c4e176dfd5a3f314 , size : 11M , build_date : Wed, 06 Jan 2021 03:47:55 UTC    
linux-esx-devel-4.19.164-1.ph3.x86_64.rpm , sha256 : f097dfe930d8da5678a57fde65c38e62dbc3dfca91fa9ca05985ff9216d820aa , size : 12M , build_date : Wed, 06 Jan 2021 02:53:11 UTC    
linux-esx-docs-4.19.164-1.ph3.x86_64.rpm , sha256 : c25071bcf7256cca9c6bd25310d0e4864e410c2cc903c5a951abc93f5fdd5455 , size : 8.2M , build_date : Wed, 06 Jan 2021 02:53:11 UTC    
linux-esx-hmacgen-4.19.164-1.ph3.x86_64.rpm , sha256 : 6d99aee71d309f0972bd2d59ceeb1855f2d77d21bc9464dbad9c4d5e77f14c28 , size : 36K , build_date : Wed, 06 Jan 2021 02:53:11 UTC    
linux-hmacgen-4.19.164-1.ph3.x86_64.rpm , sha256 : 1fbd87a8b1c19b05d10cbfa10500c7b903dfe3b15e429625d585e4645b9a3f6d , size : 39K , build_date : Wed, 06 Jan 2021 03:02:38 UTC    
linux-oprofile-4.19.164-1.ph3.x86_64.rpm , sha256 : 9cf53eb6e7956196248ba779e4179051f9453a3fdb08bf885338517b5f2e08b5 , size : 54K , build_date : Wed, 06 Jan 2021 03:02:38 UTC    
linux-python3-perf-4.19.164-1.ph3.x86_64.rpm , sha256 : 248b25c4c764eb9db4a9b45f0c2bc8e1d6059b67a1b76611e38c0a5b945220ed , size : 160K , build_date : Wed, 06 Jan 2021 03:02:38 UTC    
linux-rt-4.19.164-1.ph3.x86_64.rpm , sha256 : 5c7bfd6ec8c6354fcb0d46c9bc97a2aad48f2c58d1eda71af9ccded347104adf , size : 21M , build_date : Wed, 06 Jan 2021 03:46:32 UTC    
linux-rt-devel-4.19.164-1.ph3.x86_64.rpm , sha256 : cdc0a4dcabbd76ad07063bfff2338bd5ca8c3e253f416fce50113002fdf43b79 , size : 13M , build_date : Wed, 06 Jan 2021 02:56:17 UTC    
linux-rt-docs-4.19.164-1.ph3.x86_64.rpm , sha256 : b08f01f002cf4850d55bf6a667bab3bb1214a7bbb8d88534ef901559208fc89d , size : 8.2M , build_date : Wed, 06 Jan 2021 02:56:17 UTC    
linux-secure-4.19.164-1.ph3.x86_64.rpm , sha256 : 1e57fe05300f56925d2e4e5bdb8291e54a0f2ba1fe12bee427d27e629e2230fc , size : 23M , build_date : Wed, 06 Jan 2021 03:47:31 UTC    
linux-secure-devel-4.19.164-1.ph3.x86_64.rpm , sha256 : 7c493f7f18c6b91a734f0b09e37086c0acee663c9b76352d86a4fb17ab5753bd , size : 13M , build_date : Wed, 06 Jan 2021 02:55:55 UTC    
linux-secure-docs-4.19.164-1.ph3.x86_64.rpm , sha256 : 0a3960c8751aacdeb90d3d97e178949b39cb4a31bb3c70d1edddcc39b92c72a9 , size : 8.2M , build_date : Wed, 06 Jan 2021 02:55:55 UTC    
linux-secure-hmacgen-4.19.164-1.ph3.x86_64.rpm , sha256 : ba6a7bb6484ac06c2303ec8a159663813b5328710762d7e9a669db13c1e99513 , size : 27K , build_date : Wed, 06 Jan 2021 02:55:55 UTC    
linux-secure-lkcm-4.19.164-1.ph3.x86_64.rpm , sha256 : e9af1d1b499f1c91ad9fcb1cbf39ba5a32def76d8ea90f33b2cde3baedbc1489 , size : 30K , build_date : Wed, 06 Jan 2021 02:55:55 UTC    
linux-tools-4.19.164-1.ph3.x86_64.rpm , sha256 : e352221e070ef1c42f259e14c58796958e63302d58f8a87b0ad068cf5f854940 , size : 9.8M , build_date : Wed, 06 Jan 2021 03:02:38 UTC    
