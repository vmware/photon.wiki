



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0296
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-11-17
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2020-25668](https://nvd.nist.gov/vuln/detail/CVE-2020-25668)']
  
linux-esx - ['[CVE-2020-25668](https://nvd.nist.gov/vuln/detail/CVE-2020-25668)']
  
linux-aws - ['[CVE-2020-25668](https://nvd.nist.gov/vuln/detail/CVE-2020-25668)']
  
linux-secure - ['[CVE-2020-25668](https://nvd.nist.gov/vuln/detail/CVE-2020-25668)']

### Moderate
  
linux - ['[CVE-2019-20811](https://nvd.nist.gov/vuln/detail/CVE-2019-20811)', 
'[CVE-2020-28974](https://nvd.nist.gov/vuln/detail/CVE-2020-28974)', 
'[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)']
  
linux-esx - ['[CVE-2019-20811](https://nvd.nist.gov/vuln/detail/CVE-2019-20811)', 
'[CVE-2020-28974](https://nvd.nist.gov/vuln/detail/CVE-2020-28974)', 
'[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)']
  
linux-aws - ['[CVE-2019-20811](https://nvd.nist.gov/vuln/detail/CVE-2019-20811)', 
'[CVE-2020-28974](https://nvd.nist.gov/vuln/detail/CVE-2020-28974)', 
'[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)']
  
linux-secure - ['[CVE-2019-20811](https://nvd.nist.gov/vuln/detail/CVE-2019-20811)', 
'[CVE-2020-28974](https://nvd.nist.gov/vuln/detail/CVE-2020-28974)', 
'[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fd0f5493c85c8716904431b00e7245931cdc10adee4ed1154ba7d27338eaaa2e , build time : Sat, 14 Nov 2020 05:50:02 UTC
  
linux-aws-drivers-gpu-4.9.243-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
4ffa3ea87cad48ad2f8ec1507d4a3072edf6d34435b0993a97b35320d95340e2 , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-drivers-gpu-4.9.243-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
446b2f7dbdf0446b7ef11b577caeef5d42b3fddcf28b94f1db5e842414a66103 , build time : Sat, 14 Nov 2020 05:50:02 UTC
  
linux-aws-sound-4.9.243-1.ph2.x86_64.rpm | size : 268K , sha256 : 
5d039d0cb78e4c0fc3e0eb5c3c2adc7193914c025ddc253096e6177d54a953fe , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-oprofile-4.9.243-1.ph2.x86_64.rpm | size : 40K , sha256 : 
22837752fc94038d95649b634a282f8b760bb15e9fcc741c4f9391def06afd5a , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-oprofile-4.9.243-1.ph2.x86_64.rpm | size : 52K , sha256 : 
f235b2b9b885919a02cbc64cdc8e5e005a66990cedf76b3f246fd172f8c7d1ac , build time : Sat, 14 Nov 2020 05:50:02 UTC
  
linux-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
cfcc1dae089edff2c604f77db6673d4899ae3750e45bf2bf65be9f487bb31f92 , build time : Sat, 14 Nov 2020 05:50:02 UTC
  
linux-esx-4.9.243-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
ebdac22d52f301bd9f5f7e54e8c1d38e37c22ce17482255e247936e145b613ac , build time : Sat, 14 Nov 2020 09:47:38 UTC
  
linux-secure-lkcm-4.9.243-1.ph2.x86_64.rpm | size : 32K , sha256 : 
67808ed23b79604fed8c0a9807f964081b1c2502a0b0add3d02fbc4b07e99220 , build time : Sat, 14 Nov 2020 05:46:11 UTC
  
linux-tools-4.9.243-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
059b3cbdd5e7581f5b1fdfceaff814a93c6b8c5eefda6325c9a29e31109af12f , build time : Sat, 14 Nov 2020 05:50:02 UTC
  
linux-api-headers-4.9.243-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
a9f0dc27d01f9cc7385cd6ee4a8fd4493d0cad4b70521d8d4185f4e0db63c121 , build time : Sat, 14 Nov 2020 02:48:14 UTC
  
linux-esx-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f09f3aa49923ce5e9f77bb3d631c5b279a056619071cac16fef9387ec758c167 , build time : Sat, 14 Nov 2020 05:44:19 UTC
  
linux-secure-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
875ea5b510aace98a78def700e08fb11759dae74237ae5692ced833edb00641c , build time : Sat, 14 Nov 2020 05:46:11 UTC
  
linux-esx-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
fcd79a8fe7e655b9e25dba8844fca2723bd3fe697a4caf4bd138a6f4718f4a4c , build time : Sat, 14 Nov 2020 05:44:19 UTC
  
linux-aws-4.9.243-1.ph2.x86_64.rpm | size : 18M , sha256 : 
665376b90063334c732d6709242249b7301ac467c7a0917d998f392593e33323 , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c9e914ccb4f34b8702c7297f6863cc9f391b6424a4b69e61595c67abcce95631 , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-4.9.243-1.ph2.x86_64.rpm | size : 20M , sha256 : a2d65ee9009524c79ca2c2c852c3be59baf40b80a10796dfedd9db705485e9b0 
, build time : Sat, 14 Nov 2020 09:48:09 UTC
  
linux-sound-4.9.243-1.ph2.x86_64.rpm | size : 276K , sha256 : 
1ac211dbd0962f83673cb18c4666175de26d686e7e5956e80b668d12a2046983 , build time : Sat, 14 Nov 2020 05:50:02 UTC
  
linux-secure-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
493f951349ab27c87d3b88aff06fbef0c224514cee1048a2c77a63935f18f901 , build time : Sat, 14 Nov 2020 05:46:11 UTC
  
linux-secure-4.9.243-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a4eaeb213ff4b5ccafed089739c005c404dffb4f1aa608c04b89919949507b06 , build time : Sat, 14 Nov 2020 09:47:07 UTC
  
linux-aws-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
4338eef50abc77ca23a48c326a9496cebba5403ee0fecfb5d959c3dcf08c8bca , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fd0f5493c85c8716904431b00e7245931cdc10adee4ed1154ba7d27338eaaa2e , build time : Sat, 14 Nov 2020 05:50:02 UTC
  
linux-aws-drivers-gpu-4.9.243-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
4ffa3ea87cad48ad2f8ec1507d4a3072edf6d34435b0993a97b35320d95340e2 , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-drivers-gpu-4.9.243-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
446b2f7dbdf0446b7ef11b577caeef5d42b3fddcf28b94f1db5e842414a66103 , build time : Sat, 14 Nov 2020 05:50:02 UTC
  
linux-aws-sound-4.9.243-1.ph2.x86_64.rpm | size : 268K , sha256 : 
5d039d0cb78e4c0fc3e0eb5c3c2adc7193914c025ddc253096e6177d54a953fe , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-oprofile-4.9.243-1.ph2.x86_64.rpm | size : 40K , sha256 : 
22837752fc94038d95649b634a282f8b760bb15e9fcc741c4f9391def06afd5a , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-oprofile-4.9.243-1.ph2.x86_64.rpm | size : 52K , sha256 : 
f235b2b9b885919a02cbc64cdc8e5e005a66990cedf76b3f246fd172f8c7d1ac , build time : Sat, 14 Nov 2020 05:50:02 UTC
  
linux-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
cfcc1dae089edff2c604f77db6673d4899ae3750e45bf2bf65be9f487bb31f92 , build time : Sat, 14 Nov 2020 05:50:02 UTC
  
linux-esx-4.9.243-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
ebdac22d52f301bd9f5f7e54e8c1d38e37c22ce17482255e247936e145b613ac , build time : Sat, 14 Nov 2020 09:47:38 UTC
  
linux-secure-lkcm-4.9.243-1.ph2.x86_64.rpm | size : 32K , sha256 : 
67808ed23b79604fed8c0a9807f964081b1c2502a0b0add3d02fbc4b07e99220 , build time : Sat, 14 Nov 2020 05:46:11 UTC
  
linux-tools-4.9.243-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
059b3cbdd5e7581f5b1fdfceaff814a93c6b8c5eefda6325c9a29e31109af12f , build time : Sat, 14 Nov 2020 05:50:02 UTC
  
linux-api-headers-4.9.243-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
a9f0dc27d01f9cc7385cd6ee4a8fd4493d0cad4b70521d8d4185f4e0db63c121 , build time : Sat, 14 Nov 2020 02:48:14 UTC
  
linux-esx-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f09f3aa49923ce5e9f77bb3d631c5b279a056619071cac16fef9387ec758c167 , build time : Sat, 14 Nov 2020 05:44:19 UTC
  
linux-secure-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
875ea5b510aace98a78def700e08fb11759dae74237ae5692ced833edb00641c , build time : Sat, 14 Nov 2020 05:46:11 UTC
  
linux-esx-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
fcd79a8fe7e655b9e25dba8844fca2723bd3fe697a4caf4bd138a6f4718f4a4c , build time : Sat, 14 Nov 2020 05:44:19 UTC
  
linux-aws-4.9.243-1.ph2.x86_64.rpm | size : 18M , sha256 : 
665376b90063334c732d6709242249b7301ac467c7a0917d998f392593e33323 , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c9e914ccb4f34b8702c7297f6863cc9f391b6424a4b69e61595c67abcce95631 , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-4.9.243-1.ph2.x86_64.rpm | size : 20M , sha256 : a2d65ee9009524c79ca2c2c852c3be59baf40b80a10796dfedd9db705485e9b0 
, build time : Sat, 14 Nov 2020 09:48:09 UTC
  
linux-sound-4.9.243-1.ph2.x86_64.rpm | size : 276K , sha256 : 
1ac211dbd0962f83673cb18c4666175de26d686e7e5956e80b668d12a2046983 , build time : Sat, 14 Nov 2020 05:50:02 UTC
  
linux-secure-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
493f951349ab27c87d3b88aff06fbef0c224514cee1048a2c77a63935f18f901 , build time : Sat, 14 Nov 2020 05:46:11 UTC
  
linux-secure-4.9.243-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a4eaeb213ff4b5ccafed089739c005c404dffb4f1aa608c04b89919949507b06 , build time : Sat, 14 Nov 2020 09:47:07 UTC
  
linux-aws-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
4338eef50abc77ca23a48c326a9496cebba5403ee0fecfb5d959c3dcf08c8bca , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-esx-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
fcd79a8fe7e655b9e25dba8844fca2723bd3fe697a4caf4bd138a6f4718f4a4c , build time : Sat, 14 Nov 2020 05:44:19 UTC
  
linux-esx-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f09f3aa49923ce5e9f77bb3d631c5b279a056619071cac16fef9387ec758c167 , build time : Sat, 14 Nov 2020 05:44:19 UTC
  
linux-esx-4.9.243-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
ebdac22d52f301bd9f5f7e54e8c1d38e37c22ce17482255e247936e145b613ac , build time : Sat, 14 Nov 2020 09:47:38 UTC
  
linux-esx-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
fcd79a8fe7e655b9e25dba8844fca2723bd3fe697a4caf4bd138a6f4718f4a4c , build time : Sat, 14 Nov 2020 05:44:19 UTC
  
linux-esx-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f09f3aa49923ce5e9f77bb3d631c5b279a056619071cac16fef9387ec758c167 , build time : Sat, 14 Nov 2020 05:44:19 UTC
  
linux-esx-4.9.243-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
ebdac22d52f301bd9f5f7e54e8c1d38e37c22ce17482255e247936e145b613ac , build time : Sat, 14 Nov 2020 09:47:38 UTC
  
linux-aws-4.9.243-1.ph2.x86_64.rpm | size : 18M , sha256 : 
665376b90063334c732d6709242249b7301ac467c7a0917d998f392593e33323 , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-drivers-gpu-4.9.243-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
4ffa3ea87cad48ad2f8ec1507d4a3072edf6d34435b0993a97b35320d95340e2 , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c9e914ccb4f34b8702c7297f6863cc9f391b6424a4b69e61595c67abcce95631 , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-sound-4.9.243-1.ph2.x86_64.rpm | size : 268K , sha256 : 
5d039d0cb78e4c0fc3e0eb5c3c2adc7193914c025ddc253096e6177d54a953fe , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-oprofile-4.9.243-1.ph2.x86_64.rpm | size : 40K , sha256 : 
22837752fc94038d95649b634a282f8b760bb15e9fcc741c4f9391def06afd5a , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
4338eef50abc77ca23a48c326a9496cebba5403ee0fecfb5d959c3dcf08c8bca , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-4.9.243-1.ph2.x86_64.rpm | size : 18M , sha256 : 
665376b90063334c732d6709242249b7301ac467c7a0917d998f392593e33323 , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-drivers-gpu-4.9.243-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
4ffa3ea87cad48ad2f8ec1507d4a3072edf6d34435b0993a97b35320d95340e2 , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c9e914ccb4f34b8702c7297f6863cc9f391b6424a4b69e61595c67abcce95631 , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-sound-4.9.243-1.ph2.x86_64.rpm | size : 268K , sha256 : 
5d039d0cb78e4c0fc3e0eb5c3c2adc7193914c025ddc253096e6177d54a953fe , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-oprofile-4.9.243-1.ph2.x86_64.rpm | size : 40K , sha256 : 
22837752fc94038d95649b634a282f8b760bb15e9fcc741c4f9391def06afd5a , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-aws-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
4338eef50abc77ca23a48c326a9496cebba5403ee0fecfb5d959c3dcf08c8bca , build time : Sat, 14 Nov 2020 05:49:01 UTC
  
linux-secure-4.9.243-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a4eaeb213ff4b5ccafed089739c005c404dffb4f1aa608c04b89919949507b06 , build time : Sat, 14 Nov 2020 09:47:07 UTC
  
linux-secure-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
875ea5b510aace98a78def700e08fb11759dae74237ae5692ced833edb00641c , build time : Sat, 14 Nov 2020 05:46:11 UTC
  
linux-secure-lkcm-4.9.243-1.ph2.x86_64.rpm | size : 32K , sha256 : 
67808ed23b79604fed8c0a9807f964081b1c2502a0b0add3d02fbc4b07e99220 , build time : Sat, 14 Nov 2020 05:46:11 UTC
  
linux-secure-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
493f951349ab27c87d3b88aff06fbef0c224514cee1048a2c77a63935f18f901 , build time : Sat, 14 Nov 2020 05:46:11 UTC
  
linux-secure-4.9.243-1.ph2.x86_64.rpm | size : 22M , sha256 : 
a4eaeb213ff4b5ccafed089739c005c404dffb4f1aa608c04b89919949507b06 , build time : Sat, 14 Nov 2020 09:47:07 UTC
  
linux-secure-docs-4.9.243-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
875ea5b510aace98a78def700e08fb11759dae74237ae5692ced833edb00641c , build time : Sat, 14 Nov 2020 05:46:11 UTC
  
linux-secure-lkcm-4.9.243-1.ph2.x86_64.rpm | size : 32K , sha256 : 
67808ed23b79604fed8c0a9807f964081b1c2502a0b0add3d02fbc4b07e99220 , build time : Sat, 14 Nov 2020 05:46:11 UTC
  
linux-secure-devel-4.9.243-1.ph2.x86_64.rpm | size : 11M , sha256 : 
493f951349ab27c87d3b88aff06fbef0c224514cee1048a2c77a63935f18f901 , build time : Sat, 14 Nov 2020 05:46:11 UTC
