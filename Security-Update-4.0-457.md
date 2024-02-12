



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0457
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-08-25
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'linux-aws', 'python3', 'linux-secure', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2023-35001](https://nvd.nist.gov/vuln/detail/CVE-2023-35001)']
  
linux-aws - ['[CVE-2023-35001](https://nvd.nist.gov/vuln/detail/CVE-2023-35001)']
  
python3 - ['[CVE-2023-24329](https://nvd.nist.gov/vuln/detail/CVE-2023-24329)', '[CVE-2007-4559](https://nvd.nist.gov/vuln/detail/CVE-2007-4559)']
  
linux-secure - ['[CVE-2023-35001](https://nvd.nist.gov/vuln/detail/CVE-2023-35001)']
  
linux - ['[CVE-2023-35001](https://nvd.nist.gov/vuln/detail/CVE-2023-35001)']

### Moderate
  
linux-rt - ['[CVE-2023-4004](https://nvd.nist.gov/vuln/detail/CVE-2023-4004)', '[CVE-2023-3390](https://nvd.nist.gov/vuln/detail/CVE-2023-3390)', '[CVE-2023-3776](https://nvd.nist.gov/vuln/detail/CVE-2023-3776)', '[CVE-2023-3611](https://nvd.nist.gov/vuln/detail/CVE-2023-3611)', '[CVE-2023-4147](https://nvd.nist.gov/vuln/detail/CVE-2023-4147)', '[CVE-2023-31248](https://nvd.nist.gov/vuln/detail/CVE-2023-31248)']
  
linux-aws - ['[CVE-2023-4004](https://nvd.nist.gov/vuln/detail/CVE-2023-4004)', '[CVE-2023-3390](https://nvd.nist.gov/vuln/detail/CVE-2023-3390)', '[CVE-2023-3776](https://nvd.nist.gov/vuln/detail/CVE-2023-3776)', '[CVE-2023-3611](https://nvd.nist.gov/vuln/detail/CVE-2023-3611)', '[CVE-2023-4147](https://nvd.nist.gov/vuln/detail/CVE-2023-4147)', '[CVE-2023-31248](https://nvd.nist.gov/vuln/detail/CVE-2023-31248)']
  
linux-secure - ['[CVE-2023-4004](https://nvd.nist.gov/vuln/detail/CVE-2023-4004)', '[CVE-2023-3390](https://nvd.nist.gov/vuln/detail/CVE-2023-3390)', '[CVE-2023-3776](https://nvd.nist.gov/vuln/detail/CVE-2023-3776)', '[CVE-2023-3611](https://nvd.nist.gov/vuln/detail/CVE-2023-3611)', '[CVE-2023-4147](https://nvd.nist.gov/vuln/detail/CVE-2023-4147)', '[CVE-2023-31248](https://nvd.nist.gov/vuln/detail/CVE-2023-31248)']
  
linux - ['[CVE-2023-4004](https://nvd.nist.gov/vuln/detail/CVE-2023-4004)', '[CVE-2023-3390](https://nvd.nist.gov/vuln/detail/CVE-2023-3390)', '[CVE-2023-3776](https://nvd.nist.gov/vuln/detail/CVE-2023-3776)', '[CVE-2023-3611](https://nvd.nist.gov/vuln/detail/CVE-2023-3611)', '[CVE-2023-4147](https://nvd.nist.gov/vuln/detail/CVE-2023-4147)', '[CVE-2023-31248](https://nvd.nist.gov/vuln/detail/CVE-2023-31248)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-aws', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.188-1.ph4.x86_64.rpm | size : 31M , sha256 : 3de21b0ca6a6421d98e7d1a5b09e66038b164f144d28235610c7d76c8ea47364 , build time : Thu, 24 Aug 2023 19:14:34 UTC
  
linux-rt-devel-5.10.188-1.ph4.x86_64.rpm | size : 12M , sha256 : 9946f53af4057301636f03495254dce39a2a47f5e97a8ea2873fa8eb0d8e613d , build time : Thu, 24 Aug 2023 17:40:06 UTC
  
linux-rt-docs-5.10.188-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 17e64881cb6427b04ebb52d95001e586cdb1bd3048cb68a32fcf70ed14d21435 , build time : Thu, 24 Aug 2023 17:40:06 UTC
  
linux-aws-5.10.188-1.ph4.x86_64.rpm | size : 25M , sha256 : ac900d9c1bf7935f62521ae50359164d7a45117d7be656e8023209542121a995 , build time : Thu, 24 Aug 2023 17:39:59 UTC
  
linux-aws-devel-5.10.188-1.ph4.x86_64.rpm | size : 12M , sha256 : e9aa545a51c7b10675d678ceb781d1838c0ac08c0d2be1dab9afd2e4c5f5ff7a , build time : Thu, 24 Aug 2023 17:39:59 UTC
  
linux-aws-docs-5.10.188-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 67586576d53f583583e3ef2afcb91405b85d66852ea756c0fdaf52a324f63988 , build time : Thu, 24 Aug 2023 17:39:59 UTC
  
linux-aws-drivers-gpu-5.10.188-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 0f673a82c6be1c191b38dca938c1836931a9b7d8d1e55e87fb1ec9ad0139ae3b , build time : Thu, 24 Aug 2023 17:39:59 UTC
  
linux-aws-oprofile-5.10.188-1.ph4.x86_64.rpm | size : 48K , sha256 : 663e707f32764f875d5bdb5aa1ccc9654a8a78cf33de1dd88cd13b837f27fa65 , build time : Thu, 24 Aug 2023 17:39:59 UTC
  
linux-aws-sound-5.10.188-1.ph4.x86_64.rpm | size : 272K , sha256 : 0915304f8598eda4de0e5577a7aa2da3d05b3c268fd61a25bbd9aba51b7f5b75 , build time : Thu, 24 Aug 2023 17:39:59 UTC
  
python3-3.10.11-3.ph4.x86_64.rpm | size : 1.4M , sha256 : f4170cc1ea321d154f37016a4469b772ad31199cb1ffcda67ff3f68bb46398a4 , build time : Thu, 24 Aug 2023 17:29:37 UTC
  
python3-curses-3.10.11-3.ph4.x86_64.rpm | size : 64K , sha256 : c4fca1a8f4de17bab0552f07b8331c364ed1e103d9e5f3dd04ee153d4567c05f , build time : Thu, 24 Aug 2023 17:29:37 UTC
  
python3-devel-3.10.11-3.ph4.x86_64.rpm | size : 188K , sha256 : 0d69e4023406e87d583ded9f27102f1d498d715b96a48ba7cac9d6436348b071 , build time : Thu, 24 Aug 2023 17:29:37 UTC
  
python3-libs-3.10.11-3.ph4.x86_64.rpm | size : 8.0M , sha256 : 0f74a893f2c324b9932493625387d82f8cb3acaeebc1b4177490aeb558a2a1b3 , build time : Thu, 24 Aug 2023 17:29:37 UTC
  
python3-macros-3.10.11-3.ph4.noarch.rpm | size : 16K , sha256 : d0c73d0958b38e3ac83e6a3d4860e5110bb6ffbe503ba946b50fc1f504276829 , build time : Thu, 24 Aug 2023 17:29:37 UTC
  
python3-rpm-4.16.1.3-18.ph4.x86_64.rpm | size : 100K , sha256 : d8973a1e88de3e7b95d71c01f0155e933e638575f55de8e0b6edc198c59635fb , build time : Thu, 24 Aug 2023 17:38:03 UTC
  
python3-test-3.10.11-3.ph4.x86_64.rpm | size : 3.2M , sha256 : 3fb9935350b55e30986cc0a1d33e9f8b4f72c3f2e4a3d63a0055d5f1e53ca24f , build time : Thu, 24 Aug 2023 17:29:37 UTC
  
python3-tools-3.10.11-3.ph4.x86_64.rpm | size : 148K , sha256 : cb24a6d4943b894e8bdaddc4f6f616569a1228e9fa1421de1c9ece579017a2e8 , build time : Thu, 24 Aug 2023 17:29:37 UTC
  
python3-xml-3.10.11-3.ph4.x86_64.rpm | size : 96K , sha256 : 70748a90d2f788a1dad67daf53d976117dedb1f28fad9571aeaddae8e6e5a1dc , build time : Thu, 24 Aug 2023 17:29:37 UTC
  
linux-secure-5.10.188-1.ph4.x86_64.rpm | size : 26M , sha256 : 7b3d0e5c63e4f6d00538a0659d06deecb0c683d866dd27b010b1a09768bb9048 , build time : Thu, 24 Aug 2023 19:14:34 UTC
  
linux-secure-devel-5.10.188-1.ph4.x86_64.rpm | size : 12M , sha256 : c53313a7219cb0ac328556676583bf3e44937bbd608090f17658ebe4bd389f46 , build time : Thu, 24 Aug 2023 17:39:42 UTC
  
linux-secure-docs-5.10.188-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 48a81f6921f4e53524a801cc4e70d7593a01f7bd0d25e021f26bfe1231edfd15 , build time : Thu, 24 Aug 2023 17:39:42 UTC
  
linux-5.10.188-1.ph4.x86_64.rpm | size : 32M , sha256 : ad580e222dd2f8fc19fe4604ab4096e49089414c00d9118bf474052bfa25977f , build time : Thu, 24 Aug 2023 19:16:33 UTC
  
linux-api-headers-5.10.188-1.ph4.noarch.rpm | size : 1.3M , sha256 : 44340ceed8ff6d47f76cbf59f896a29cf4d5e5b69cb5c54135a63d0ac5f62094 , build time : Thu, 24 Aug 2023 17:28:30 UTC
  
linux-aws-5.10.188-1.ph4.x86_64.rpm | size : 25M , sha256 : ac900d9c1bf7935f62521ae50359164d7a45117d7be656e8023209542121a995 , build time : Thu, 24 Aug 2023 17:39:59 UTC
  
linux-aws-devel-5.10.188-1.ph4.x86_64.rpm | size : 12M , sha256 : e9aa545a51c7b10675d678ceb781d1838c0ac08c0d2be1dab9afd2e4c5f5ff7a , build time : Thu, 24 Aug 2023 17:39:59 UTC
  
linux-aws-docs-5.10.188-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 67586576d53f583583e3ef2afcb91405b85d66852ea756c0fdaf52a324f63988 , build time : Thu, 24 Aug 2023 17:39:59 UTC
  
linux-aws-drivers-gpu-5.10.188-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 0f673a82c6be1c191b38dca938c1836931a9b7d8d1e55e87fb1ec9ad0139ae3b , build time : Thu, 24 Aug 2023 17:39:59 UTC
  
linux-aws-oprofile-5.10.188-1.ph4.x86_64.rpm | size : 48K , sha256 : 663e707f32764f875d5bdb5aa1ccc9654a8a78cf33de1dd88cd13b837f27fa65 , build time : Thu, 24 Aug 2023 17:39:59 UTC
  
linux-aws-sound-5.10.188-1.ph4.x86_64.rpm | size : 272K , sha256 : 0915304f8598eda4de0e5577a7aa2da3d05b3c268fd61a25bbd9aba51b7f5b75 , build time : Thu, 24 Aug 2023 17:39:59 UTC
  
linux-devel-5.10.188-1.ph4.x86_64.rpm | size : 12M , sha256 : 345f933dbcb8dc5ee5a7690a81dd888895a9799aeb33ce08bc846b722db23947 , build time : Thu, 24 Aug 2023 17:40:00 UTC
  
linux-docs-5.10.188-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 03f87e7ee935ecb689e092fd58fb61e053e049432306f26293a672a5efdf194e , build time : Thu, 24 Aug 2023 17:40:00 UTC
  
linux-drivers-gpu-5.10.188-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 7be931a0fbe9b2c3528f4dc8b23eef83d7557863359e28521a0f33dd5f2cf039 , build time : Thu, 24 Aug 2023 17:40:00 UTC
  
linux-drivers-intel-sgx-5.10.188-1.ph4.x86_64.rpm | size : 60K , sha256 : 75af4641ee67642b26080a7ba4ead2fcb3d5ded7b30e745ae8f9c47248f20933 , build time : Thu, 24 Aug 2023 17:40:00 UTC
  
linux-drivers-sound-5.10.188-1.ph4.x86_64.rpm | size : 664K , sha256 : a1b7a9e10cb0298cdd619cd4500854266d81f85f76ecbde82702a4a907359852 , build time : Thu, 24 Aug 2023 17:40:00 UTC
  
linux-esx-5.10.188-1.ph4.x86_64.rpm | size : 15M , sha256 : 5af82af54a5a2eeb89a71e3f9868da70f0e43067ab9325a98a3532cea2e132a3 , build time : Thu, 24 Aug 2023 19:16:19 UTC
  
linux-esx-devel-5.10.188-1.ph4.x86_64.rpm | size : 11M , sha256 : 4f5ca2cf6426413a4970a252fc1468e9232fef180d7a0b77247bbe0bb5ecc8a2 , build time : Thu, 24 Aug 2023 17:39:44 UTC
  
linux-esx-docs-5.10.188-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 41004e4ca3b0b7dfcc566bb1e68570997d6655cfdb2ebfce6ea8c839bae4ba92 , build time : Thu, 24 Aug 2023 17:39:44 UTC
  
linux-oprofile-5.10.188-1.ph4.x86_64.rpm | size : 68K , sha256 : d2397e1ce1056162e6294b373d983312d38872d796ed583a6d49459700ae5b5d , build time : Thu, 24 Aug 2023 17:40:00 UTC
  
linux-python3-perf-5.10.188-1.ph4.x86_64.rpm | size : 176K , sha256 : 889edda015608f5a0577791aac0f9a2aa7cddad15b216adc3bb41abd43046ffd , build time : Thu, 24 Aug 2023 17:40:00 UTC
  
linux-rt-5.10.188-1.ph4.x86_64.rpm | size : 31M , sha256 : 3de21b0ca6a6421d98e7d1a5b09e66038b164f144d28235610c7d76c8ea47364 , build time : Thu, 24 Aug 2023 19:14:34 UTC
  
linux-rt-devel-5.10.188-1.ph4.x86_64.rpm | size : 12M , sha256 : 9946f53af4057301636f03495254dce39a2a47f5e97a8ea2873fa8eb0d8e613d , build time : Thu, 24 Aug 2023 17:40:06 UTC
  
linux-rt-docs-5.10.188-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 17e64881cb6427b04ebb52d95001e586cdb1bd3048cb68a32fcf70ed14d21435 , build time : Thu, 24 Aug 2023 17:40:06 UTC
  
linux-secure-5.10.188-1.ph4.x86_64.rpm | size : 26M , sha256 : 7b3d0e5c63e4f6d00538a0659d06deecb0c683d866dd27b010b1a09768bb9048 , build time : Thu, 24 Aug 2023 19:14:34 UTC
  
linux-secure-devel-5.10.188-1.ph4.x86_64.rpm | size : 12M , sha256 : c53313a7219cb0ac328556676583bf3e44937bbd608090f17658ebe4bd389f46 , build time : Thu, 24 Aug 2023 17:39:42 UTC
  
linux-secure-docs-5.10.188-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 48a81f6921f4e53524a801cc4e70d7593a01f7bd0d25e021f26bfe1231edfd15 , build time : Thu, 24 Aug 2023 17:39:42 UTC
  
linux-tools-5.10.188-1.ph4.x86_64.rpm | size : 1.7M , sha256 : c5d2bce00ff008a56fb16ae503a7eae5a57c04d465f00ad6549fe3d54406a4d8 , build time : Thu, 24 Aug 2023 17:40:00 UTC
