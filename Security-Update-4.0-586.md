



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0586
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-03-29
  
Affected Release: 4.0

## Details
  
Updates of ['bluez', 'python3-cryptography', 'linux-secure', 'nodejs', 'linux-rt', 'linux', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
bluez - ['[CVE-2023-50229](https://nvd.nist.gov/vuln/detail/CVE-2023-50229)']
  
python3-cryptography - ['[CVE-2024-26130](https://nvd.nist.gov/vuln/detail/CVE-2024-26130)', '[CVE-2023-50782](https://nvd.nist.gov/vuln/detail/CVE-2023-50782)']
  
linux-secure - ['[CVE-2023-52482](https://nvd.nist.gov/vuln/detail/CVE-2023-52482)', '[CVE-2024-26589](https://nvd.nist.gov/vuln/detail/CVE-2024-26589)']
  
nodejs - ['[CVE-2024-21892](https://nvd.nist.gov/vuln/detail/CVE-2024-21892)', '[CVE-2023-46809](https://nvd.nist.gov/vuln/detail/CVE-2023-46809)', '[CVE-2024-22019](https://nvd.nist.gov/vuln/detail/CVE-2024-22019)']
  
linux-rt - ['[CVE-2023-52482](https://nvd.nist.gov/vuln/detail/CVE-2023-52482)', '[CVE-2024-26589](https://nvd.nist.gov/vuln/detail/CVE-2024-26589)']
  
linux - ['[CVE-2023-52482](https://nvd.nist.gov/vuln/detail/CVE-2023-52482)', '[CVE-2024-26589](https://nvd.nist.gov/vuln/detail/CVE-2024-26589)']
  
linux-aws - ['[CVE-2023-52482](https://nvd.nist.gov/vuln/detail/CVE-2023-52482)', '[CVE-2024-26589](https://nvd.nist.gov/vuln/detail/CVE-2024-26589)']

### Moderate
  
bluez - ['[CVE-2023-50230](https://nvd.nist.gov/vuln/detail/CVE-2023-50230)']
  
linux-secure - ['[CVE-2023-52447](https://nvd.nist.gov/vuln/detail/CVE-2023-52447)', '[CVE-2024-26583](https://nvd.nist.gov/vuln/detail/CVE-2024-26583)', '[CVE-2023-52458](https://nvd.nist.gov/vuln/detail/CVE-2023-52458)', '[CVE-2024-26585](https://nvd.nist.gov/vuln/detail/CVE-2024-26585)']
  
nodejs - ['[CVE-2024-22025](https://nvd.nist.gov/vuln/detail/CVE-2024-22025)']
  
linux-rt - ['[CVE-2023-52447](https://nvd.nist.gov/vuln/detail/CVE-2023-52447)', '[CVE-2024-26583](https://nvd.nist.gov/vuln/detail/CVE-2024-26583)', '[CVE-2023-52458](https://nvd.nist.gov/vuln/detail/CVE-2023-52458)', '[CVE-2024-26585](https://nvd.nist.gov/vuln/detail/CVE-2024-26585)']
  
linux - ['[CVE-2023-52447](https://nvd.nist.gov/vuln/detail/CVE-2023-52447)', '[CVE-2024-26583](https://nvd.nist.gov/vuln/detail/CVE-2024-26583)', '[CVE-2023-52458](https://nvd.nist.gov/vuln/detail/CVE-2023-52458)', '[CVE-2024-26585](https://nvd.nist.gov/vuln/detail/CVE-2024-26585)']
  
linux-aws - ['[CVE-2023-52447](https://nvd.nist.gov/vuln/detail/CVE-2023-52447)', '[CVE-2024-26583](https://nvd.nist.gov/vuln/detail/CVE-2024-26583)', '[CVE-2023-52458](https://nvd.nist.gov/vuln/detail/CVE-2023-52458)', '[CVE-2024-26585](https://nvd.nist.gov/vuln/detail/CVE-2024-26585)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux-rt', 'linux', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
bluez-5.65-6.ph4.x86_64.rpm | size : 1.5M , sha256 : 7831169150df9df34bb3f0857b87751dd216b2db0250e86479d676ed46dab1c4 , build time : Thu, 28 Mar 2024 10:23:13 UTC
  
bluez-devel-5.65-6.ph4.x86_64.rpm | size : 36K , sha256 : 45b570d8bcada6412445f430d66169ce6853deec094fedf46962ce5093b8d860 , build time : Thu, 28 Mar 2024 10:23:13 UTC
  
python3-cryptography-41.0.7-2.ph4.x86_64.rpm | size : 1.1M , sha256 : 4942f5fb10b89442573cee695f3dd8885384e37b70d57b8bc8bc9306691fe55e , build time : Thu, 28 Mar 2024 10:30:30 UTC
  
linux-secure-5.10.212-3.ph4.x86_64.rpm | size : 26M , sha256 : 03cf84fecdfd451b072b4c213a76ddf922f55e4a509f4a37ddfcd9bbba49d7ff , build time : Thu, 28 Mar 2024 16:07:42 UTC
  
linux-secure-devel-5.10.212-3.ph4.x86_64.rpm | size : 12M , sha256 : 160cec7bbe6ce469d154837a5ec29749a8b322f9d77af200d86f20ac55e047d4 , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-secure-docs-5.10.212-3.ph4.x86_64.rpm | size : 7.8M , sha256 : c2bab433a0b625f2192a630c4d14419e88154471a055b75142c2e303c7a5c012 , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
nodejs-18.19.1-1.ph4.x86_64.rpm | size : 26M , sha256 : 1d52ed722b8cdc6d555ae5693b4c8c63b32fa0c6fb0ebdc65c968494fb07e110 , build time : Thu, 28 Mar 2024 10:11:12 UTC
  
nodejs-devel-18.19.1-1.ph4.x86_64.rpm | size : 876K , sha256 : 1fbe5ee6110cacc7c1c05b1fc68ffb0e95ce91e1c09b41145063f27dc3872a17 , build time : Thu, 28 Mar 2024 10:11:12 UTC
  
linux-rt-5.10.212-3.ph4.x86_64.rpm | size : 31M , sha256 : 0e971add581991e305975fe1602a53dd0357e1c3053907a7da313f0f17d0a2fc , build time : Thu, 28 Mar 2024 16:07:27 UTC
  
linux-rt-devel-5.10.212-3.ph4.x86_64.rpm | size : 12M , sha256 : fb2a1b080c452453ae571681f8d6c7d26840ea4673e027562c9dd9bfaf901726 , build time : Thu, 28 Mar 2024 10:11:21 UTC
  
linux-rt-docs-5.10.212-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 49e8da0377a52feb79c3c02c5942ef3d8e10925f2c692fad17dd28aa40962bad , build time : Thu, 28 Mar 2024 10:11:21 UTC
  
linux-5.10.212-3.ph4.x86_64.rpm | size : 32M , sha256 : 42a839a2a57b31771f57a280e587f36f39525c872b258ac34d7875dad627f0b6 , build time : Thu, 28 Mar 2024 16:07:54 UTC
  
linux-aws-5.10.212-3.ph4.x86_64.rpm | size : 25M , sha256 : 955bb332b9a2f06c9c9171f89a08f9ce1c7f39de9999044fcbd1ff6cf3f560e1 , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-aws-devel-5.10.212-3.ph4.x86_64.rpm | size : 12M , sha256 : 276c4ae8fe335ec37d5a480713c6f2ae315fe12d83ace20a7e99ebca05ff12da , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-aws-docs-5.10.212-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 4a111e7ba2816a16b8f3bc99e164675a5cb2e99e77166159e47e6097e99dbd78 , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-aws-drivers-gpu-5.10.212-3.ph4.x86_64.rpm | size : 2.3M , sha256 : 7eb0065dea202defb707967d5686b451c29deb1a4127e36819799ee59cd3d47e , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-aws-oprofile-5.10.212-3.ph4.x86_64.rpm | size : 52K , sha256 : 0f32af16bc21cfad44eee36d719f5316bc25341feb5059d0bc978ba10ab2714e , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-aws-sound-5.10.212-3.ph4.x86_64.rpm | size : 272K , sha256 : 38a6a16d2028ea20b843839f1c5a9242ff78c1641023ef33d7db2b1892c9a621 , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-devel-5.10.212-3.ph4.x86_64.rpm | size : 12M , sha256 : 5b8425ec36221f247674b65cc12f09ee9414ad90e590c52cc0a529480d268f00 , build time : Thu, 28 Mar 2024 10:11:18 UTC
  
linux-docs-5.10.212-3.ph4.x86_64.rpm | size : 7.9M , sha256 : fdfcdd9025e3231974fc215d584ae1ec5b84cad60ea723c086d7174ce3850090 , build time : Thu, 28 Mar 2024 10:11:18 UTC
  
linux-drivers-gpu-5.10.212-3.ph4.x86_64.rpm | size : 3.8M , sha256 : 5156e24f3096307fa507f003fce59d6a9fcac986d7eb0f3211ffb7ccb840ad82 , build time : Thu, 28 Mar 2024 10:11:18 UTC
  
linux-drivers-intel-sgx-5.10.212-3.ph4.x86_64.rpm | size : 64K , sha256 : 6134b2067bac0849f7220decf90a04ae9b4bcef6daa7e878bc43fa9b05c8cef1 , build time : Thu, 28 Mar 2024 10:11:18 UTC
  
linux-drivers-sound-5.10.212-3.ph4.x86_64.rpm | size : 668K , sha256 : de8fcf9d66377571bdc2c18e5b042a4fceeae99005d9c895603df949a850d028 , build time : Thu, 28 Mar 2024 10:11:18 UTC
  
linux-esx-5.10.212-3.ph4.x86_64.rpm | size : 14M , sha256 : 7136da42905f9d7b49c6767c4a1114ee57b01bbc2034fd134d917660f4d76fc9 , build time : Thu, 28 Mar 2024 16:07:26 UTC
  
linux-esx-devel-5.10.212-3.ph4.x86_64.rpm | size : 11M , sha256 : 74a3c7baffb22dd4916f94a8e28b30d645e80179514ad7e964acaa3ef30cf8b7 , build time : Thu, 28 Mar 2024 10:11:29 UTC
  
linux-esx-docs-5.10.212-3.ph4.x86_64.rpm | size : 7.9M , sha256 : f412b45659171005d7d1385bd43a7eb22fd05f3e18eb3dc28553d24d1fe4fd10 , build time : Thu, 28 Mar 2024 10:11:29 UTC
  
linux-oprofile-5.10.212-3.ph4.x86_64.rpm | size : 72K , sha256 : f7067ca8b23608b680f85123adfac5deb11094dfbdad257d08f0d07f25164323 , build time : Thu, 28 Mar 2024 10:11:18 UTC
  
linux-python3-perf-5.10.212-3.ph4.x86_64.rpm | size : 180K , sha256 : fade8a87550c19f0af26947a7056ce51703cbe330259c325c8ca4eb3986cd2f6 , build time : Thu, 28 Mar 2024 10:11:18 UTC
  
linux-rt-5.10.212-3.ph4.x86_64.rpm | size : 31M , sha256 : 0e971add581991e305975fe1602a53dd0357e1c3053907a7da313f0f17d0a2fc , build time : Thu, 28 Mar 2024 16:07:27 UTC
  
linux-rt-devel-5.10.212-3.ph4.x86_64.rpm | size : 12M , sha256 : fb2a1b080c452453ae571681f8d6c7d26840ea4673e027562c9dd9bfaf901726 , build time : Thu, 28 Mar 2024 10:11:21 UTC
  
linux-rt-docs-5.10.212-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 49e8da0377a52feb79c3c02c5942ef3d8e10925f2c692fad17dd28aa40962bad , build time : Thu, 28 Mar 2024 10:11:21 UTC
  
linux-secure-5.10.212-3.ph4.x86_64.rpm | size : 26M , sha256 : 03cf84fecdfd451b072b4c213a76ddf922f55e4a509f4a37ddfcd9bbba49d7ff , build time : Thu, 28 Mar 2024 16:07:42 UTC
  
linux-secure-devel-5.10.212-3.ph4.x86_64.rpm | size : 12M , sha256 : 160cec7bbe6ce469d154837a5ec29749a8b322f9d77af200d86f20ac55e047d4 , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-secure-docs-5.10.212-3.ph4.x86_64.rpm | size : 7.8M , sha256 : c2bab433a0b625f2192a630c4d14419e88154471a055b75142c2e303c7a5c012 , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-tools-5.10.212-3.ph4.x86_64.rpm | size : 1.7M , sha256 : e0659b372b743ea23e13071ef74c848b57b93b97ab3ae3d32b1f0ea1bda27abf , build time : Thu, 28 Mar 2024 10:11:18 UTC
  
linux-aws-5.10.212-3.ph4.x86_64.rpm | size : 25M , sha256 : 955bb332b9a2f06c9c9171f89a08f9ce1c7f39de9999044fcbd1ff6cf3f560e1 , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-aws-devel-5.10.212-3.ph4.x86_64.rpm | size : 12M , sha256 : 276c4ae8fe335ec37d5a480713c6f2ae315fe12d83ace20a7e99ebca05ff12da , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-aws-docs-5.10.212-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 4a111e7ba2816a16b8f3bc99e164675a5cb2e99e77166159e47e6097e99dbd78 , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-aws-drivers-gpu-5.10.212-3.ph4.x86_64.rpm | size : 2.3M , sha256 : 7eb0065dea202defb707967d5686b451c29deb1a4127e36819799ee59cd3d47e , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-aws-oprofile-5.10.212-3.ph4.x86_64.rpm | size : 52K , sha256 : 0f32af16bc21cfad44eee36d719f5316bc25341feb5059d0bc978ba10ab2714e , build time : Thu, 28 Mar 2024 10:11:14 UTC
  
linux-aws-sound-5.10.212-3.ph4.x86_64.rpm | size : 272K , sha256 : 38a6a16d2028ea20b843839f1c5a9242ff78c1641023ef33d7db2b1892c9a621 , build time : Thu, 28 Mar 2024 10:11:14 UTC
