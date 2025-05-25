



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0556
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2024-01-25
  
Affected Release: 4.0

## Details
  
Updates of ['gnutls', 'linux-rt', 'powershell', 'linux-secure', 'linux-aws', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
powershell - ['[CVE-2024-0057](https://nvd.nist.gov/vuln/detail/CVE-2024-0057)']

### Important
  
gnutls - ['[CVE-2024-0567](https://nvd.nist.gov/vuln/detail/CVE-2024-0567)']
  
linux-rt - ['[CVE-2024-0607](https://nvd.nist.gov/vuln/detail/CVE-2024-0607)']
  
linux-secure - ['[CVE-2024-0607](https://nvd.nist.gov/vuln/detail/CVE-2024-0607)']
  
linux-aws - ['[CVE-2024-0607](https://nvd.nist.gov/vuln/detail/CVE-2024-0607)']
  
linux - ['[CVE-2024-0607](https://nvd.nist.gov/vuln/detail/CVE-2024-0607)']

### Moderate
  
gnutls - ['[CVE-2024-0553](https://nvd.nist.gov/vuln/detail/CVE-2024-0553)']
  
linux-rt - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']
  
linux-secure - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']
  
linux-aws - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']
  
linux - ['[CVE-2024-0340](https://nvd.nist.gov/vuln/detail/CVE-2024-0340)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-secure', 'linux-aws', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
gnutls-3.7.10-2.ph4.x86_64.rpm | size : 1.5M , sha256 : f414caba5d387a6227ff34ee08825218004d536a6eb6cc27bf3e40a03ef009be , build time : Thu, 25 Jan 2024 02:52:57 UTC
  
gnutls-devel-3.7.10-2.ph4.x86_64.rpm | size : 1.2M , sha256 : f01f112ba152c5f48e67a5ad93f075f488fdb0177fbf71d09e49b152e45c9a43 , build time : Thu, 25 Jan 2024 02:52:57 UTC
  
linux-rt-5.10.206-4.ph4.x86_64.rpm | size : 31M , sha256 : f0270db5fdebedebb31b7c1585828a4b997cc918d9647bc49ba054d7a21080fc , build time : Thu, 25 Jan 2024 06:38:16 UTC
  
linux-rt-devel-5.10.206-4.ph4.x86_64.rpm | size : 12M , sha256 : 2711208ddbef0177aeb699d4fe277a04a8369069f937349aed3691a5a347d49e , build time : Thu, 25 Jan 2024 03:01:53 UTC
  
linux-rt-docs-5.10.206-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 107974b5f1eb3a33fdea56645f5a93d8354dfe791df5d458560b61416a22394e , build time : Thu, 25 Jan 2024 03:01:53 UTC
  
powershell-7.2.18-1.ph4.x86_64.rpm | size : 54M , sha256 : d1fc8635c517934b11cad1567371adc20e9d74d39e0ae7c644badec748c31ffb , build time : Thu, 25 Jan 2024 03:16:15 UTC
  
linux-secure-5.10.206-4.ph4.x86_64.rpm | size : 26M , sha256 : 97952900950a68a58920fd5fb70f3f91c276e0429d94ce1afbac587aa632e16c , build time : Thu, 25 Jan 2024 06:36:58 UTC
  
linux-secure-devel-5.10.206-4.ph4.x86_64.rpm | size : 12M , sha256 : 3b6965799729d54ed7b0b9ba10a7fa7f55b02e83da8854cc7f1a95212eddc4c9 , build time : Thu, 25 Jan 2024 02:53:07 UTC
  
linux-secure-docs-5.10.206-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 1fe1488ab35c01a6db695f60406163421febed70050cbfd60296008aedee5250 , build time : Thu, 25 Jan 2024 02:53:07 UTC
  
linux-aws-5.10.206-4.ph4.x86_64.rpm | size : 25M , sha256 : e31f419c516fdb0d8460284f4dd5eebbf2480756e3683c0a2edd5c1c868600e7 , build time : Thu, 25 Jan 2024 03:01:34 UTC
  
linux-aws-devel-5.10.206-4.ph4.x86_64.rpm | size : 12M , sha256 : 27d9396e38b3932c35e9133698cef0ac00a45f068d20ecc15847db7e0fb5b2ac , build time : Thu, 25 Jan 2024 03:01:34 UTC
  
linux-aws-docs-5.10.206-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 978dc57b69979d389d948cebf04e6b09419c40c2f2e8e44a08049b25458abb55 , build time : Thu, 25 Jan 2024 03:01:34 UTC
  
linux-aws-drivers-gpu-5.10.206-4.ph4.x86_64.rpm | size : 2.3M , sha256 : dd10f660f858763c140dab0ee85161060dd226edacf5fe68bc5c3f6f1f75c1c6 , build time : Thu, 25 Jan 2024 03:01:34 UTC
  
linux-aws-oprofile-5.10.206-4.ph4.x86_64.rpm | size : 48K , sha256 : a18d0548ffc8e68b7b9bf9b92af96402bcdb21eeb132be702170b4b46a194956 , build time : Thu, 25 Jan 2024 03:01:34 UTC
  
linux-aws-sound-5.10.206-4.ph4.x86_64.rpm | size : 272K , sha256 : 3d3679df177889084e1bf4bd3f5f8c776b9f1f4b27594c4fb048b71b62373886 , build time : Thu, 25 Jan 2024 03:01:34 UTC
  
linux-5.10.206-4.ph4.x86_64.rpm | size : 32M , sha256 : eda05e6059345389be4fe90b793b25103d3a0350030960fadf9620dd7261bdc4 , build time : Thu, 25 Jan 2024 06:37:14 UTC
  
linux-aws-5.10.206-4.ph4.x86_64.rpm | size : 25M , sha256 : e31f419c516fdb0d8460284f4dd5eebbf2480756e3683c0a2edd5c1c868600e7 , build time : Thu, 25 Jan 2024 03:01:34 UTC
  
linux-aws-devel-5.10.206-4.ph4.x86_64.rpm | size : 12M , sha256 : 27d9396e38b3932c35e9133698cef0ac00a45f068d20ecc15847db7e0fb5b2ac , build time : Thu, 25 Jan 2024 03:01:34 UTC
  
linux-aws-docs-5.10.206-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 978dc57b69979d389d948cebf04e6b09419c40c2f2e8e44a08049b25458abb55 , build time : Thu, 25 Jan 2024 03:01:34 UTC
  
linux-aws-drivers-gpu-5.10.206-4.ph4.x86_64.rpm | size : 2.3M , sha256 : dd10f660f858763c140dab0ee85161060dd226edacf5fe68bc5c3f6f1f75c1c6 , build time : Thu, 25 Jan 2024 03:01:34 UTC
  
linux-aws-oprofile-5.10.206-4.ph4.x86_64.rpm | size : 48K , sha256 : a18d0548ffc8e68b7b9bf9b92af96402bcdb21eeb132be702170b4b46a194956 , build time : Thu, 25 Jan 2024 03:01:34 UTC
  
linux-aws-sound-5.10.206-4.ph4.x86_64.rpm | size : 272K , sha256 : 3d3679df177889084e1bf4bd3f5f8c776b9f1f4b27594c4fb048b71b62373886 , build time : Thu, 25 Jan 2024 03:01:34 UTC
  
linux-devel-5.10.206-4.ph4.x86_64.rpm | size : 12M , sha256 : ef46a3eeeabee1bd9d309486c0e95a069e31207b34c6b37a541c17b07b845844 , build time : Thu, 25 Jan 2024 03:01:35 UTC
  
linux-docs-5.10.206-4.ph4.x86_64.rpm | size : 7.9M , sha256 : 53a76ed51ac7f6cc0d4163aaf4abb049a7b1530867646f7ceccb94fed3cfee11 , build time : Thu, 25 Jan 2024 03:01:35 UTC
  
linux-drivers-gpu-5.10.206-4.ph4.x86_64.rpm | size : 3.8M , sha256 : a6cf0a71b788c08939a12442b25af438207ee5b5b2dcda7d4843818fda66fe3a , build time : Thu, 25 Jan 2024 03:01:35 UTC
  
linux-drivers-intel-sgx-5.10.206-4.ph4.x86_64.rpm | size : 64K , sha256 : 66267e1367dc638c0e7d6ec8ff2c8527fed01396cf1912a951cedbac5d0874f1 , build time : Thu, 25 Jan 2024 03:01:35 UTC
  
linux-drivers-sound-5.10.206-4.ph4.x86_64.rpm | size : 664K , sha256 : b77e2ec77ebebb08c5c50f47197f8d2489543d400f949d4790188edba58caf80 , build time : Thu, 25 Jan 2024 03:01:35 UTC
  
linux-esx-5.10.206-4.ph4.x86_64.rpm | size : 15M , sha256 : 57f05e73b6ff23a205561838abd3cd06b8ef0f7ed9241d4cf75df7119047b159 , build time : Thu, 25 Jan 2024 06:38:39 UTC
  
linux-esx-devel-5.10.206-4.ph4.x86_64.rpm | size : 11M , sha256 : 60a0f5ae5baa467ebc5080262d80d0f454319f2d0cd465ae36028c88aaacfa1b , build time : Thu, 25 Jan 2024 02:53:09 UTC
  
linux-esx-docs-5.10.206-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 572ebaa776bf1f8fce0a890b4d48e8dcd09de3022b26495bab6044b2a15b6f78 , build time : Thu, 25 Jan 2024 02:53:09 UTC
  
linux-oprofile-5.10.206-4.ph4.x86_64.rpm | size : 72K , sha256 : daaae5dd34e8425a92c8955c4947c9f03157175c812542041ee3d77fd0258ff7 , build time : Thu, 25 Jan 2024 03:01:35 UTC
  
linux-python3-perf-5.10.206-4.ph4.x86_64.rpm | size : 176K , sha256 : ff1753d2085c7f6f71d4025fd8f924ec4db07ae287d3de011cfd64442c2ca9ae , build time : Thu, 25 Jan 2024 03:01:35 UTC
  
linux-rt-5.10.206-4.ph4.x86_64.rpm | size : 31M , sha256 : f0270db5fdebedebb31b7c1585828a4b997cc918d9647bc49ba054d7a21080fc , build time : Thu, 25 Jan 2024 06:38:16 UTC
  
linux-rt-devel-5.10.206-4.ph4.x86_64.rpm | size : 12M , sha256 : 2711208ddbef0177aeb699d4fe277a04a8369069f937349aed3691a5a347d49e , build time : Thu, 25 Jan 2024 03:01:53 UTC
  
linux-rt-docs-5.10.206-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 107974b5f1eb3a33fdea56645f5a93d8354dfe791df5d458560b61416a22394e , build time : Thu, 25 Jan 2024 03:01:53 UTC
  
linux-secure-5.10.206-4.ph4.x86_64.rpm | size : 26M , sha256 : 97952900950a68a58920fd5fb70f3f91c276e0429d94ce1afbac587aa632e16c , build time : Thu, 25 Jan 2024 06:36:58 UTC
  
linux-secure-devel-5.10.206-4.ph4.x86_64.rpm | size : 12M , sha256 : 3b6965799729d54ed7b0b9ba10a7fa7f55b02e83da8854cc7f1a95212eddc4c9 , build time : Thu, 25 Jan 2024 02:53:07 UTC
  
linux-secure-docs-5.10.206-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 1fe1488ab35c01a6db695f60406163421febed70050cbfd60296008aedee5250 , build time : Thu, 25 Jan 2024 02:53:07 UTC
  
linux-tools-5.10.206-4.ph4.x86_64.rpm | size : 1.7M , sha256 : 72e9228bb84b893c94b24de4dfec1d49dcfba6aff312154d40997cc5efb82d1a , build time : Thu, 25 Jan 2024 03:01:35 UTC
