



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0090
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-09-08
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux-rt', 'linux', 'wireshark'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2023-28464](https://nvd.nist.gov/vuln/detail/CVE-2023-28464)']
  
linux - ['[CVE-2023-28464](https://nvd.nist.gov/vuln/detail/CVE-2023-28464)']
  
wireshark - ['[CVE-2023-4511](https://nvd.nist.gov/vuln/detail/CVE-2023-4511)', '[CVE-2023-4513](https://nvd.nist.gov/vuln/detail/CVE-2023-4513)', '[CVE-2023-4512](https://nvd.nist.gov/vuln/detail/CVE-2023-4512)']

### Moderate
  
wireshark - ['[CVE-2023-2906](https://nvd.nist.gov/vuln/detail/CVE-2023-2906)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-6.1.45-3.ph5.x86_64.rpm | size : 34M , sha256 : 6a0cb64cc0f31614eff1773bbd95e94189e9d97f0107cc96e4a9d9fcbbed20a8 , build time : Thu, 07 Sep 2023 17:06:10 UTC
  
linux-rt-devel-6.1.45-3.ph5.x86_64.rpm | size : 12M , sha256 : 0f4e4a2b2d8745bdb4628f4ea4b3c4c061b70c8e474c5f26204bb7940cbbd48f , build time : Thu, 07 Sep 2023 15:23:38 UTC
  
linux-rt-docs-6.1.45-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 2cb8b8d6f751f15f7021827feed1449b367a2937eef97b793a5a9a953dc18a59 , build time : Thu, 07 Sep 2023 15:23:38 UTC
  
linux-6.1.45-3.ph5.x86_64.rpm | size : 35M , sha256 : 54b1e77bda6306ce58924a31d0aa1d76d95fd92f63b54a6dbb26c426426825df , build time : Thu, 07 Sep 2023 17:06:02 UTC
  
linux-devel-6.1.45-3.ph5.x86_64.rpm | size : 12M , sha256 : 41e52cb401efe25d6227e8da778c60e536fc73bde19ff0262d24ab8d4534d4e5 , build time : Thu, 07 Sep 2023 15:23:38 UTC
  
linux-docs-6.1.45-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 2d0dfdac62f2c8db6a9a50f5b6cbf215661e885f00c63ce807c250c8f5024774 , build time : Thu, 07 Sep 2023 15:23:38 UTC
  
linux-drivers-gpu-6.1.45-3.ph5.x86_64.rpm | size : 4.8M , sha256 : 71a5dab20ce587340148330177ce565729abdb77c77d24bac99019a9c5e484b2 , build time : Thu, 07 Sep 2023 15:23:38 UTC
  
linux-drivers-sound-6.1.45-3.ph5.x86_64.rpm | size : 720K , sha256 : de0e02682246f0450f4b1ea82fb89c73385acc9092779379a688d8c517b8f25c , build time : Thu, 07 Sep 2023 15:23:38 UTC
  
linux-esx-6.1.45-3.ph5.x86_64.rpm | size : 17M , sha256 : b7055dc7f8f85694df436eb6693b04dcf007a236b8f1d9b1f18f1362f25c54f7 , build time : Thu, 07 Sep 2023 17:08:13 UTC
  
linux-esx-devel-6.1.45-3.ph5.x86_64.rpm | size : 12M , sha256 : 0750f4a905d5963488e544cff17115ec303d8207792828e8e1de1254b11eb2f6 , build time : Thu, 07 Sep 2023 15:23:31 UTC
  
linux-esx-docs-6.1.45-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 00c2f4076091c05c0c7d1b0f9df238a3bbdc7c82ddfdeec91e163dee49f269e8 , build time : Thu, 07 Sep 2023 15:23:31 UTC
  
linux-python3-perf-6.1.45-3.ph5.x86_64.rpm | size : 196K , sha256 : 688793d59c48a15ebd11918cbbba473a58ba7d61adbf2256692e20642ebe45c5 , build time : Thu, 07 Sep 2023 15:23:38 UTC
  
linux-rt-6.1.45-3.ph5.x86_64.rpm | size : 34M , sha256 : 6a0cb64cc0f31614eff1773bbd95e94189e9d97f0107cc96e4a9d9fcbbed20a8 , build time : Thu, 07 Sep 2023 17:06:10 UTC
  
linux-rt-devel-6.1.45-3.ph5.x86_64.rpm | size : 12M , sha256 : 0f4e4a2b2d8745bdb4628f4ea4b3c4c061b70c8e474c5f26204bb7940cbbd48f , build time : Thu, 07 Sep 2023 15:23:38 UTC
  
linux-rt-docs-6.1.45-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 2cb8b8d6f751f15f7021827feed1449b367a2937eef97b793a5a9a953dc18a59 , build time : Thu, 07 Sep 2023 15:23:38 UTC
  
linux-secure-6.1.45-3.ph5.x86_64.rpm | size : 30M , sha256 : cdd35062bf26cc24fb17eb8ed3e000c915b2393686a363bf6a7647425a545612 , build time : Thu, 07 Sep 2023 17:08:40 UTC
  
linux-secure-devel-6.1.45-3.ph5.x86_64.rpm | size : 12M , sha256 : e346cfdf0ea834cdd483fe9ecfd09e0a53aac538cc517719678be53a25862c39 , build time : Thu, 07 Sep 2023 15:23:29 UTC
  
linux-secure-docs-6.1.45-3.ph5.x86_64.rpm | size : 9.3M , sha256 : ac052a2b4b0b4a3d3dacf1dd8684796005e0d060ccb3d3430eb9a43660a09b9f , build time : Thu, 07 Sep 2023 15:23:29 UTC
  
linux-tools-6.1.45-3.ph5.x86_64.rpm | size : 2.2M , sha256 : 27084354f807a11840d26399f60c8666cf4e68984482f2a9da94b9a9f5547f0d , build time : Thu, 07 Sep 2023 15:23:38 UTC
  
wireshark-4.0.8-1.ph5.x86_64.rpm | size : 26M , sha256 : 2af3eb264f793e89ee5f46f58a75f6edb6422043d55072e29e4e4811ff1dfa64 , build time : Thu, 07 Sep 2023 15:23:34 UTC
  
wireshark-devel-4.0.8-1.ph5.x86_64.rpm | size : 928K , sha256 : a2bbc8f07bfdc9db88eb87550b3e1a6293367dd0ae00323dfac0b133d880bb83 , build time : Thu, 07 Sep 2023 15:23:34 UTC
