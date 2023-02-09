



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-3.0-0182
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-01-06
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)']
  
linux-esx - ['[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)']
  
linux - ['[CVE-2020-29569](https://nvd.nist.gov/vuln/detail/CVE-2020-29569)', 
'[CVE-2020-35519](https://nvd.nist.gov/vuln/detail/CVE-2020-35519)', 
'[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)']
  
linux-secure - ['[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)']
  
linux-aws - ['[CVE-2020-29569](https://nvd.nist.gov/vuln/detail/CVE-2020-29569)', 
'[CVE-2020-29661](https://nvd.nist.gov/vuln/detail/CVE-2020-29661)']

### Moderate
  
linux-rt - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)', 
'[CVE-2020-29568](https://nvd.nist.gov/vuln/detail/CVE-2020-29568)']
  
linux-esx - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)', 
'[CVE-2020-29568](https://nvd.nist.gov/vuln/detail/CVE-2020-29568)']
  
linux - ['[CVE-2020-29568](https://nvd.nist.gov/vuln/detail/CVE-2020-29568)', 
'[CVE-2021-0938](https://nvd.nist.gov/vuln/detail/CVE-2021-0938)', 
'[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)', 
'[CVE-2020-27830](https://nvd.nist.gov/vuln/detail/CVE-2020-27830)']
  
linux-secure - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)', 
'[CVE-2020-29568](https://nvd.nist.gov/vuln/detail/CVE-2020-29568)']
  
linux-aws - ['[CVE-2020-29660](https://nvd.nist.gov/vuln/detail/CVE-2020-29660)', 
'[CVE-2020-29568](https://nvd.nist.gov/vuln/detail/CVE-2020-29568)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-rt-4.19.164-1.ph3.x86_64.rpm | size : 21M , sha256 : 
5c7bfd6ec8c6354fcb0d46c9bc97a2aad48f2c58d1eda71af9ccded347104adf , build time : Wed, 06 Jan 2021 03:46:32 UTC
  
linux-rt-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
cdc0a4dcabbd76ad07063bfff2338bd5ca8c3e253f416fce50113002fdf43b79 , build time : Wed, 06 Jan 2021 02:56:17 UTC
  
linux-rt-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b08f01f002cf4850d55bf6a667bab3bb1214a7bbb8d88534ef901559208fc89d , build time : Wed, 06 Jan 2021 02:56:17 UTC
  
linux-rt-4.19.164-1.ph3.x86_64.rpm | size : 21M , sha256 : 
5c7bfd6ec8c6354fcb0d46c9bc97a2aad48f2c58d1eda71af9ccded347104adf , build time : Wed, 06 Jan 2021 03:46:32 UTC
  
linux-rt-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
cdc0a4dcabbd76ad07063bfff2338bd5ca8c3e253f416fce50113002fdf43b79 , build time : Wed, 06 Jan 2021 02:56:17 UTC
  
linux-rt-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b08f01f002cf4850d55bf6a667bab3bb1214a7bbb8d88534ef901559208fc89d , build time : Wed, 06 Jan 2021 02:56:17 UTC
  
linux-esx-4.19.164-1.ph3.x86_64.rpm | size : 11M , sha256 : 
60d5771f23a302a0761696fef895b06e66bc1fef148479f6c4e176dfd5a3f314 , build time : Wed, 06 Jan 2021 03:47:55 UTC
  
linux-esx-devel-4.19.164-1.ph3.x86_64.rpm | size : 12M , sha256 : 
f097dfe930d8da5678a57fde65c38e62dbc3dfca91fa9ca05985ff9216d820aa , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
c25071bcf7256cca9c6bd25310d0e4864e410c2cc903c5a951abc93f5fdd5455 , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 36K , sha256 : 
6d99aee71d309f0972bd2d59ceeb1855f2d77d21bc9464dbad9c4d5e77f14c28 , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-4.19.164-1.ph3.x86_64.rpm | size : 11M , sha256 : 
60d5771f23a302a0761696fef895b06e66bc1fef148479f6c4e176dfd5a3f314 , build time : Wed, 06 Jan 2021 03:47:55 UTC
  
linux-esx-devel-4.19.164-1.ph3.x86_64.rpm | size : 12M , sha256 : 
f097dfe930d8da5678a57fde65c38e62dbc3dfca91fa9ca05985ff9216d820aa , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
c25071bcf7256cca9c6bd25310d0e4864e410c2cc903c5a951abc93f5fdd5455 , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 36K , sha256 : 
6d99aee71d309f0972bd2d59ceeb1855f2d77d21bc9464dbad9c4d5e77f14c28 , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-4.19.164-1.ph3.x86_64.rpm | size : 22M , sha256 : 1485ed3e5507bd021426a6139e99a0a4b62f7bc71926198d7db44c8d6bdb90cb
 , build time : Wed, 06 Jan 2021 03:47:00 UTC
  
linux-api-headers-4.19.164-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
cab919a1989e6ec11290dc56b43e679033df01d7a5808c19e94f72744e3c0f00 , build time : Wed, 06 Jan 2021 02:17:28 UTC
  
linux-aws-4.19.164-1.ph3.x86_64.rpm | size : 17M , sha256 : 
3f4f34e729f37dfa37d5159dd0ea2b77cff541f32b4123b95ffa9029ff8b79a4 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-devel-4.19.164-1.ph3.x86_64.rpm | size : 17M , sha256 : 
9b724a93cb528ea3bc19743a1614e249d869e07bcda0692c5c560e877241cc37 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
0cc45c1e60fecc10000e16a881c7965daa705c6f75646d3986021a45ff053b50 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-drivers-gpu-4.19.164-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
a4e6d47bd40e95aca3f11b241e318cfbcfe4d50b514b515dd3d2cbb8171982d4 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 24K , sha256 : 
df8b276b91fcf0ed9b4d54840792b304a0685c83635944ba63b2898b0ce637db , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-oprofile-4.19.164-1.ph3.x86_64.rpm | size : 36K , sha256 : 
79b01b3f43f020fd5c0fddca67955efd666d78411a973823afb6607ce20314ce , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-sound-4.19.164-1.ph3.x86_64.rpm | size : 244K , sha256 : 
eb7574b8f3a95c0d842614d8ee0642248bfbb755feb08c95917758da3d8060f7 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
cf302d44aa4eff2595ec161697a197444e2db849dc49e03e01f0ff277c54306a , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
e90dd1378daac9c0df9ed51e0ecddf032189f3cfe6dd5d1814ec02bf5bd3255f , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-drivers-gpu-4.19.164-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
b9860389de301d804ced42047ad3ef3669be1f0ecaec766189ccfa5d7a36905a , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-drivers-intel-sgx-4.19.164-1.ph3.x86_64.rpm | size : 48K , sha256 : 
d15f2947ab472be97bbfe7ce5c4e8ce5108b20c151338ea7013188c6dbcb40b1 , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-drivers-sound-4.19.164-1.ph3.x86_64.rpm | size : 544K , sha256 : 
0437e365320f97497ad1f422d4cbe71f6e2300926a4b5876e6f871f060282d8c , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-esx-4.19.164-1.ph3.x86_64.rpm | size : 11M , sha256 : 
60d5771f23a302a0761696fef895b06e66bc1fef148479f6c4e176dfd5a3f314 , build time : Wed, 06 Jan 2021 03:47:55 UTC
  
linux-esx-devel-4.19.164-1.ph3.x86_64.rpm | size : 12M , sha256 : 
f097dfe930d8da5678a57fde65c38e62dbc3dfca91fa9ca05985ff9216d820aa , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
c25071bcf7256cca9c6bd25310d0e4864e410c2cc903c5a951abc93f5fdd5455 , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 36K , sha256 : 
6d99aee71d309f0972bd2d59ceeb1855f2d77d21bc9464dbad9c4d5e77f14c28 , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 40K , sha256 : 
1fbd87a8b1c19b05d10cbfa10500c7b903dfe3b15e429625d585e4645b9a3f6d , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-oprofile-4.19.164-1.ph3.x86_64.rpm | size : 56K , sha256 : 
9cf53eb6e7956196248ba779e4179051f9453a3fdb08bf885338517b5f2e08b5 , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-python3-perf-4.19.164-1.ph3.x86_64.rpm | size : 160K , sha256 : 
248b25c4c764eb9db4a9b45f0c2bc8e1d6059b67a1b76611e38c0a5b945220ed , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-rt-4.19.164-1.ph3.x86_64.rpm | size : 21M , sha256 : 
5c7bfd6ec8c6354fcb0d46c9bc97a2aad48f2c58d1eda71af9ccded347104adf , build time : Wed, 06 Jan 2021 03:46:32 UTC
  
linux-rt-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
cdc0a4dcabbd76ad07063bfff2338bd5ca8c3e253f416fce50113002fdf43b79 , build time : Wed, 06 Jan 2021 02:56:17 UTC
  
linux-rt-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b08f01f002cf4850d55bf6a667bab3bb1214a7bbb8d88534ef901559208fc89d , build time : Wed, 06 Jan 2021 02:56:17 UTC
  
linux-secure-4.19.164-1.ph3.x86_64.rpm | size : 23M , sha256 : 
1e57fe05300f56925d2e4e5bdb8291e54a0f2ba1fe12bee427d27e629e2230fc , build time : Wed, 06 Jan 2021 03:47:31 UTC
  
linux-secure-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
7c493f7f18c6b91a734f0b09e37086c0acee663c9b76352d86a4fb17ab5753bd , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
0a3960c8751aacdeb90d3d97e178949b39cb4a31bb3c70d1edddcc39b92c72a9 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 28K , sha256 : 
ba6a7bb6484ac06c2303ec8a159663813b5328710762d7e9a669db13c1e99513 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-lkcm-4.19.164-1.ph3.x86_64.rpm | size : 32K , sha256 : 
e9af1d1b499f1c91ad9fcb1cbf39ba5a32def76d8ea90f33b2cde3baedbc1489 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-tools-4.19.164-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 
e352221e070ef1c42f259e14c58796958e63302d58f8a87b0ad068cf5f854940 , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-4.19.164-1.ph3.x86_64.rpm | size : 22M , sha256 : 1485ed3e5507bd021426a6139e99a0a4b62f7bc71926198d7db44c8d6bdb90cb
 , build time : Wed, 06 Jan 2021 03:47:00 UTC
  
linux-api-headers-4.19.164-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
cab919a1989e6ec11290dc56b43e679033df01d7a5808c19e94f72744e3c0f00 , build time : Wed, 06 Jan 2021 02:17:28 UTC
  
linux-aws-4.19.164-1.ph3.x86_64.rpm | size : 17M , sha256 : 
3f4f34e729f37dfa37d5159dd0ea2b77cff541f32b4123b95ffa9029ff8b79a4 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-devel-4.19.164-1.ph3.x86_64.rpm | size : 17M , sha256 : 
9b724a93cb528ea3bc19743a1614e249d869e07bcda0692c5c560e877241cc37 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
0cc45c1e60fecc10000e16a881c7965daa705c6f75646d3986021a45ff053b50 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-drivers-gpu-4.19.164-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
a4e6d47bd40e95aca3f11b241e318cfbcfe4d50b514b515dd3d2cbb8171982d4 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 24K , sha256 : 
df8b276b91fcf0ed9b4d54840792b304a0685c83635944ba63b2898b0ce637db , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-oprofile-4.19.164-1.ph3.x86_64.rpm | size : 36K , sha256 : 
79b01b3f43f020fd5c0fddca67955efd666d78411a973823afb6607ce20314ce , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-sound-4.19.164-1.ph3.x86_64.rpm | size : 244K , sha256 : 
eb7574b8f3a95c0d842614d8ee0642248bfbb755feb08c95917758da3d8060f7 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
cf302d44aa4eff2595ec161697a197444e2db849dc49e03e01f0ff277c54306a , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
e90dd1378daac9c0df9ed51e0ecddf032189f3cfe6dd5d1814ec02bf5bd3255f , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-drivers-gpu-4.19.164-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
b9860389de301d804ced42047ad3ef3669be1f0ecaec766189ccfa5d7a36905a , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-drivers-intel-sgx-4.19.164-1.ph3.x86_64.rpm | size : 48K , sha256 : 
d15f2947ab472be97bbfe7ce5c4e8ce5108b20c151338ea7013188c6dbcb40b1 , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-drivers-sound-4.19.164-1.ph3.x86_64.rpm | size : 544K , sha256 : 
0437e365320f97497ad1f422d4cbe71f6e2300926a4b5876e6f871f060282d8c , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-esx-4.19.164-1.ph3.x86_64.rpm | size : 11M , sha256 : 
60d5771f23a302a0761696fef895b06e66bc1fef148479f6c4e176dfd5a3f314 , build time : Wed, 06 Jan 2021 03:47:55 UTC
  
linux-esx-devel-4.19.164-1.ph3.x86_64.rpm | size : 12M , sha256 : 
f097dfe930d8da5678a57fde65c38e62dbc3dfca91fa9ca05985ff9216d820aa , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
c25071bcf7256cca9c6bd25310d0e4864e410c2cc903c5a951abc93f5fdd5455 , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 36K , sha256 : 
6d99aee71d309f0972bd2d59ceeb1855f2d77d21bc9464dbad9c4d5e77f14c28 , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 40K , sha256 : 
1fbd87a8b1c19b05d10cbfa10500c7b903dfe3b15e429625d585e4645b9a3f6d , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-oprofile-4.19.164-1.ph3.x86_64.rpm | size : 56K , sha256 : 
9cf53eb6e7956196248ba779e4179051f9453a3fdb08bf885338517b5f2e08b5 , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-python3-perf-4.19.164-1.ph3.x86_64.rpm | size : 160K , sha256 : 
248b25c4c764eb9db4a9b45f0c2bc8e1d6059b67a1b76611e38c0a5b945220ed , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-rt-4.19.164-1.ph3.x86_64.rpm | size : 21M , sha256 : 
5c7bfd6ec8c6354fcb0d46c9bc97a2aad48f2c58d1eda71af9ccded347104adf , build time : Wed, 06 Jan 2021 03:46:32 UTC
  
linux-rt-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
cdc0a4dcabbd76ad07063bfff2338bd5ca8c3e253f416fce50113002fdf43b79 , build time : Wed, 06 Jan 2021 02:56:17 UTC
  
linux-rt-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b08f01f002cf4850d55bf6a667bab3bb1214a7bbb8d88534ef901559208fc89d , build time : Wed, 06 Jan 2021 02:56:17 UTC
  
linux-secure-4.19.164-1.ph3.x86_64.rpm | size : 23M , sha256 : 
1e57fe05300f56925d2e4e5bdb8291e54a0f2ba1fe12bee427d27e629e2230fc , build time : Wed, 06 Jan 2021 03:47:31 UTC
  
linux-secure-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
7c493f7f18c6b91a734f0b09e37086c0acee663c9b76352d86a4fb17ab5753bd , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
0a3960c8751aacdeb90d3d97e178949b39cb4a31bb3c70d1edddcc39b92c72a9 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 28K , sha256 : 
ba6a7bb6484ac06c2303ec8a159663813b5328710762d7e9a669db13c1e99513 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-lkcm-4.19.164-1.ph3.x86_64.rpm | size : 32K , sha256 : 
e9af1d1b499f1c91ad9fcb1cbf39ba5a32def76d8ea90f33b2cde3baedbc1489 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-tools-4.19.164-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 
e352221e070ef1c42f259e14c58796958e63302d58f8a87b0ad068cf5f854940 , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-4.19.164-1.ph3.x86_64.rpm | size : 22M , sha256 : 1485ed3e5507bd021426a6139e99a0a4b62f7bc71926198d7db44c8d6bdb90cb
 , build time : Wed, 06 Jan 2021 03:47:00 UTC
  
linux-api-headers-4.19.164-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
cab919a1989e6ec11290dc56b43e679033df01d7a5808c19e94f72744e3c0f00 , build time : Wed, 06 Jan 2021 02:17:28 UTC
  
linux-aws-4.19.164-1.ph3.x86_64.rpm | size : 17M , sha256 : 
3f4f34e729f37dfa37d5159dd0ea2b77cff541f32b4123b95ffa9029ff8b79a4 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-devel-4.19.164-1.ph3.x86_64.rpm | size : 17M , sha256 : 
9b724a93cb528ea3bc19743a1614e249d869e07bcda0692c5c560e877241cc37 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
0cc45c1e60fecc10000e16a881c7965daa705c6f75646d3986021a45ff053b50 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-drivers-gpu-4.19.164-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
a4e6d47bd40e95aca3f11b241e318cfbcfe4d50b514b515dd3d2cbb8171982d4 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 24K , sha256 : 
df8b276b91fcf0ed9b4d54840792b304a0685c83635944ba63b2898b0ce637db , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-oprofile-4.19.164-1.ph3.x86_64.rpm | size : 36K , sha256 : 
79b01b3f43f020fd5c0fddca67955efd666d78411a973823afb6607ce20314ce , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-sound-4.19.164-1.ph3.x86_64.rpm | size : 244K , sha256 : 
eb7574b8f3a95c0d842614d8ee0642248bfbb755feb08c95917758da3d8060f7 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
cf302d44aa4eff2595ec161697a197444e2db849dc49e03e01f0ff277c54306a , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
e90dd1378daac9c0df9ed51e0ecddf032189f3cfe6dd5d1814ec02bf5bd3255f , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-drivers-gpu-4.19.164-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
b9860389de301d804ced42047ad3ef3669be1f0ecaec766189ccfa5d7a36905a , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-drivers-intel-sgx-4.19.164-1.ph3.x86_64.rpm | size : 48K , sha256 : 
d15f2947ab472be97bbfe7ce5c4e8ce5108b20c151338ea7013188c6dbcb40b1 , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-drivers-sound-4.19.164-1.ph3.x86_64.rpm | size : 544K , sha256 : 
0437e365320f97497ad1f422d4cbe71f6e2300926a4b5876e6f871f060282d8c , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-esx-4.19.164-1.ph3.x86_64.rpm | size : 11M , sha256 : 
60d5771f23a302a0761696fef895b06e66bc1fef148479f6c4e176dfd5a3f314 , build time : Wed, 06 Jan 2021 03:47:55 UTC
  
linux-esx-devel-4.19.164-1.ph3.x86_64.rpm | size : 12M , sha256 : 
f097dfe930d8da5678a57fde65c38e62dbc3dfca91fa9ca05985ff9216d820aa , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
c25071bcf7256cca9c6bd25310d0e4864e410c2cc903c5a951abc93f5fdd5455 , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 36K , sha256 : 
6d99aee71d309f0972bd2d59ceeb1855f2d77d21bc9464dbad9c4d5e77f14c28 , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 40K , sha256 : 
1fbd87a8b1c19b05d10cbfa10500c7b903dfe3b15e429625d585e4645b9a3f6d , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-oprofile-4.19.164-1.ph3.x86_64.rpm | size : 56K , sha256 : 
9cf53eb6e7956196248ba779e4179051f9453a3fdb08bf885338517b5f2e08b5 , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-python3-perf-4.19.164-1.ph3.x86_64.rpm | size : 160K , sha256 : 
248b25c4c764eb9db4a9b45f0c2bc8e1d6059b67a1b76611e38c0a5b945220ed , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-rt-4.19.164-1.ph3.x86_64.rpm | size : 21M , sha256 : 
5c7bfd6ec8c6354fcb0d46c9bc97a2aad48f2c58d1eda71af9ccded347104adf , build time : Wed, 06 Jan 2021 03:46:32 UTC
  
linux-rt-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
cdc0a4dcabbd76ad07063bfff2338bd5ca8c3e253f416fce50113002fdf43b79 , build time : Wed, 06 Jan 2021 02:56:17 UTC
  
linux-rt-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b08f01f002cf4850d55bf6a667bab3bb1214a7bbb8d88534ef901559208fc89d , build time : Wed, 06 Jan 2021 02:56:17 UTC
  
linux-secure-4.19.164-1.ph3.x86_64.rpm | size : 23M , sha256 : 
1e57fe05300f56925d2e4e5bdb8291e54a0f2ba1fe12bee427d27e629e2230fc , build time : Wed, 06 Jan 2021 03:47:31 UTC
  
linux-secure-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
7c493f7f18c6b91a734f0b09e37086c0acee663c9b76352d86a4fb17ab5753bd , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
0a3960c8751aacdeb90d3d97e178949b39cb4a31bb3c70d1edddcc39b92c72a9 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 28K , sha256 : 
ba6a7bb6484ac06c2303ec8a159663813b5328710762d7e9a669db13c1e99513 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-lkcm-4.19.164-1.ph3.x86_64.rpm | size : 32K , sha256 : 
e9af1d1b499f1c91ad9fcb1cbf39ba5a32def76d8ea90f33b2cde3baedbc1489 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-tools-4.19.164-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 
e352221e070ef1c42f259e14c58796958e63302d58f8a87b0ad068cf5f854940 , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-4.19.164-1.ph3.x86_64.rpm | size : 22M , sha256 : 1485ed3e5507bd021426a6139e99a0a4b62f7bc71926198d7db44c8d6bdb90cb
 , build time : Wed, 06 Jan 2021 03:47:00 UTC
  
linux-api-headers-4.19.164-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
cab919a1989e6ec11290dc56b43e679033df01d7a5808c19e94f72744e3c0f00 , build time : Wed, 06 Jan 2021 02:17:28 UTC
  
linux-aws-4.19.164-1.ph3.x86_64.rpm | size : 17M , sha256 : 
3f4f34e729f37dfa37d5159dd0ea2b77cff541f32b4123b95ffa9029ff8b79a4 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-devel-4.19.164-1.ph3.x86_64.rpm | size : 17M , sha256 : 
9b724a93cb528ea3bc19743a1614e249d869e07bcda0692c5c560e877241cc37 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
0cc45c1e60fecc10000e16a881c7965daa705c6f75646d3986021a45ff053b50 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-drivers-gpu-4.19.164-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
a4e6d47bd40e95aca3f11b241e318cfbcfe4d50b514b515dd3d2cbb8171982d4 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 24K , sha256 : 
df8b276b91fcf0ed9b4d54840792b304a0685c83635944ba63b2898b0ce637db , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-oprofile-4.19.164-1.ph3.x86_64.rpm | size : 36K , sha256 : 
79b01b3f43f020fd5c0fddca67955efd666d78411a973823afb6607ce20314ce , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-sound-4.19.164-1.ph3.x86_64.rpm | size : 244K , sha256 : 
eb7574b8f3a95c0d842614d8ee0642248bfbb755feb08c95917758da3d8060f7 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
cf302d44aa4eff2595ec161697a197444e2db849dc49e03e01f0ff277c54306a , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
e90dd1378daac9c0df9ed51e0ecddf032189f3cfe6dd5d1814ec02bf5bd3255f , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-drivers-gpu-4.19.164-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
b9860389de301d804ced42047ad3ef3669be1f0ecaec766189ccfa5d7a36905a , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-drivers-intel-sgx-4.19.164-1.ph3.x86_64.rpm | size : 48K , sha256 : 
d15f2947ab472be97bbfe7ce5c4e8ce5108b20c151338ea7013188c6dbcb40b1 , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-drivers-sound-4.19.164-1.ph3.x86_64.rpm | size : 544K , sha256 : 
0437e365320f97497ad1f422d4cbe71f6e2300926a4b5876e6f871f060282d8c , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-esx-4.19.164-1.ph3.x86_64.rpm | size : 11M , sha256 : 
60d5771f23a302a0761696fef895b06e66bc1fef148479f6c4e176dfd5a3f314 , build time : Wed, 06 Jan 2021 03:47:55 UTC
  
linux-esx-devel-4.19.164-1.ph3.x86_64.rpm | size : 12M , sha256 : 
f097dfe930d8da5678a57fde65c38e62dbc3dfca91fa9ca05985ff9216d820aa , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
c25071bcf7256cca9c6bd25310d0e4864e410c2cc903c5a951abc93f5fdd5455 , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-esx-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 36K , sha256 : 
6d99aee71d309f0972bd2d59ceeb1855f2d77d21bc9464dbad9c4d5e77f14c28 , build time : Wed, 06 Jan 2021 02:53:11 UTC
  
linux-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 40K , sha256 : 
1fbd87a8b1c19b05d10cbfa10500c7b903dfe3b15e429625d585e4645b9a3f6d , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-oprofile-4.19.164-1.ph3.x86_64.rpm | size : 56K , sha256 : 
9cf53eb6e7956196248ba779e4179051f9453a3fdb08bf885338517b5f2e08b5 , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-python3-perf-4.19.164-1.ph3.x86_64.rpm | size : 160K , sha256 : 
248b25c4c764eb9db4a9b45f0c2bc8e1d6059b67a1b76611e38c0a5b945220ed , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-rt-4.19.164-1.ph3.x86_64.rpm | size : 21M , sha256 : 
5c7bfd6ec8c6354fcb0d46c9bc97a2aad48f2c58d1eda71af9ccded347104adf , build time : Wed, 06 Jan 2021 03:46:32 UTC
  
linux-rt-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
cdc0a4dcabbd76ad07063bfff2338bd5ca8c3e253f416fce50113002fdf43b79 , build time : Wed, 06 Jan 2021 02:56:17 UTC
  
linux-rt-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b08f01f002cf4850d55bf6a667bab3bb1214a7bbb8d88534ef901559208fc89d , build time : Wed, 06 Jan 2021 02:56:17 UTC
  
linux-secure-4.19.164-1.ph3.x86_64.rpm | size : 23M , sha256 : 
1e57fe05300f56925d2e4e5bdb8291e54a0f2ba1fe12bee427d27e629e2230fc , build time : Wed, 06 Jan 2021 03:47:31 UTC
  
linux-secure-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
7c493f7f18c6b91a734f0b09e37086c0acee663c9b76352d86a4fb17ab5753bd , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
0a3960c8751aacdeb90d3d97e178949b39cb4a31bb3c70d1edddcc39b92c72a9 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 28K , sha256 : 
ba6a7bb6484ac06c2303ec8a159663813b5328710762d7e9a669db13c1e99513 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-lkcm-4.19.164-1.ph3.x86_64.rpm | size : 32K , sha256 : 
e9af1d1b499f1c91ad9fcb1cbf39ba5a32def76d8ea90f33b2cde3baedbc1489 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-tools-4.19.164-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 
e352221e070ef1c42f259e14c58796958e63302d58f8a87b0ad068cf5f854940 , build time : Wed, 06 Jan 2021 03:02:38 UTC
  
linux-secure-4.19.164-1.ph3.x86_64.rpm | size : 23M , sha256 : 
1e57fe05300f56925d2e4e5bdb8291e54a0f2ba1fe12bee427d27e629e2230fc , build time : Wed, 06 Jan 2021 03:47:31 UTC
  
linux-secure-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
7c493f7f18c6b91a734f0b09e37086c0acee663c9b76352d86a4fb17ab5753bd , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
0a3960c8751aacdeb90d3d97e178949b39cb4a31bb3c70d1edddcc39b92c72a9 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 28K , sha256 : 
ba6a7bb6484ac06c2303ec8a159663813b5328710762d7e9a669db13c1e99513 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-lkcm-4.19.164-1.ph3.x86_64.rpm | size : 32K , sha256 : 
e9af1d1b499f1c91ad9fcb1cbf39ba5a32def76d8ea90f33b2cde3baedbc1489 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-4.19.164-1.ph3.x86_64.rpm | size : 23M , sha256 : 
1e57fe05300f56925d2e4e5bdb8291e54a0f2ba1fe12bee427d27e629e2230fc , build time : Wed, 06 Jan 2021 03:47:31 UTC
  
linux-secure-devel-4.19.164-1.ph3.x86_64.rpm | size : 13M , sha256 : 
7c493f7f18c6b91a734f0b09e37086c0acee663c9b76352d86a4fb17ab5753bd , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
0a3960c8751aacdeb90d3d97e178949b39cb4a31bb3c70d1edddcc39b92c72a9 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 28K , sha256 : 
ba6a7bb6484ac06c2303ec8a159663813b5328710762d7e9a669db13c1e99513 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-secure-lkcm-4.19.164-1.ph3.x86_64.rpm | size : 32K , sha256 : 
e9af1d1b499f1c91ad9fcb1cbf39ba5a32def76d8ea90f33b2cde3baedbc1489 , build time : Wed, 06 Jan 2021 02:55:55 UTC
  
linux-aws-4.19.164-1.ph3.x86_64.rpm | size : 17M , sha256 : 
3f4f34e729f37dfa37d5159dd0ea2b77cff541f32b4123b95ffa9029ff8b79a4 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-devel-4.19.164-1.ph3.x86_64.rpm | size : 17M , sha256 : 
9b724a93cb528ea3bc19743a1614e249d869e07bcda0692c5c560e877241cc37 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
0cc45c1e60fecc10000e16a881c7965daa705c6f75646d3986021a45ff053b50 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-drivers-gpu-4.19.164-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
a4e6d47bd40e95aca3f11b241e318cfbcfe4d50b514b515dd3d2cbb8171982d4 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 24K , sha256 : 
df8b276b91fcf0ed9b4d54840792b304a0685c83635944ba63b2898b0ce637db , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-oprofile-4.19.164-1.ph3.x86_64.rpm | size : 36K , sha256 : 
79b01b3f43f020fd5c0fddca67955efd666d78411a973823afb6607ce20314ce , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-sound-4.19.164-1.ph3.x86_64.rpm | size : 244K , sha256 : 
eb7574b8f3a95c0d842614d8ee0642248bfbb755feb08c95917758da3d8060f7 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-4.19.164-1.ph3.x86_64.rpm | size : 17M , sha256 : 
3f4f34e729f37dfa37d5159dd0ea2b77cff541f32b4123b95ffa9029ff8b79a4 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-devel-4.19.164-1.ph3.x86_64.rpm | size : 17M , sha256 : 
9b724a93cb528ea3bc19743a1614e249d869e07bcda0692c5c560e877241cc37 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-docs-4.19.164-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
0cc45c1e60fecc10000e16a881c7965daa705c6f75646d3986021a45ff053b50 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-drivers-gpu-4.19.164-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
a4e6d47bd40e95aca3f11b241e318cfbcfe4d50b514b515dd3d2cbb8171982d4 , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-hmacgen-4.19.164-1.ph3.x86_64.rpm | size : 24K , sha256 : 
df8b276b91fcf0ed9b4d54840792b304a0685c83635944ba63b2898b0ce637db , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-oprofile-4.19.164-1.ph3.x86_64.rpm | size : 36K , sha256 : 
79b01b3f43f020fd5c0fddca67955efd666d78411a973823afb6607ce20314ce , build time : Wed, 06 Jan 2021 02:57:15 UTC
  
linux-aws-sound-4.19.164-1.ph3.x86_64.rpm | size : 244K , sha256 : 
eb7574b8f3a95c0d842614d8ee0642248bfbb755feb08c95917758da3d8060f7 , build time : Wed, 06 Jan 2021 02:57:15 UTC
