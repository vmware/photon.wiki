



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0558
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-01-31
  
Affected Release: 4.0

## Details
  
Updates of ['libtiff', 'linux', 'linux-aws', 'linux-rt', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
libtiff - ['[CVE-2023-52355](https://nvd.nist.gov/vuln/detail/CVE-2023-52355)', '[CVE-2023-52356](https://nvd.nist.gov/vuln/detail/CVE-2023-52356)']
  
linux - ['[CVE-2024-0565](https://nvd.nist.gov/vuln/detail/CVE-2024-0565)']
  
linux-aws - ['[CVE-2024-0565](https://nvd.nist.gov/vuln/detail/CVE-2024-0565)']
  
linux-rt - ['[CVE-2024-0565](https://nvd.nist.gov/vuln/detail/CVE-2024-0565)']
  
linux-secure - ['[CVE-2024-0565](https://nvd.nist.gov/vuln/detail/CVE-2024-0565)']

### Moderate
  
linux - ['[CVE-2023-6915](https://nvd.nist.gov/vuln/detail/CVE-2023-6915)']
  
linux-aws - ['[CVE-2023-6915](https://nvd.nist.gov/vuln/detail/CVE-2023-6915)']
  
linux-rt - ['[CVE-2023-6915](https://nvd.nist.gov/vuln/detail/CVE-2023-6915)']
  
linux-secure - ['[CVE-2023-6915](https://nvd.nist.gov/vuln/detail/CVE-2023-6915)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-aws', 'linux-rt', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
libtiff-4.5.1-3.ph4.x86_64.rpm | size : 380K , sha256 : 4e9ecc82b6d50aa0a57b5463c146f16062566d6f5cc9ff50664c4b4a2285c16d , build time : Wed, 31 Jan 2024 00:18:38 UTC
  
libtiff-devel-4.5.1-3.ph4.x86_64.rpm | size : 152K , sha256 : 6fc76f6964302317ae93ccdf90a7790f4c3acb543b0786d12694e82aeb6eb4ef , build time : Wed, 31 Jan 2024 00:18:38 UTC
  
linux-5.10.206-5.ph4.x86_64.rpm | size : 32M , sha256 : 761cfd00e06ba515d8b3fa199d79dc2520553dda14eeee1cc6c9740421c4cdb9 , build time : Wed, 31 Jan 2024 02:29:27 UTC
  
linux-aws-5.10.206-5.ph4.x86_64.rpm | size : 25M , sha256 : a9502e45795316fdabacc2a61a44c3ec26d19af6747678fb643c7586bc6aac93 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-aws-devel-5.10.206-5.ph4.x86_64.rpm | size : 12M , sha256 : 1058dd1a707ae020d17faabaf6ce279b3ce6cf41a0dac65746fcfbbace46d898 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-aws-docs-5.10.206-5.ph4.x86_64.rpm | size : 7.8M , sha256 : abab8c55da3b91dd05c1b654490b413c6c80cb62188fff7b76571a4f0bf366e7 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-aws-drivers-gpu-5.10.206-5.ph4.x86_64.rpm | size : 2.3M , sha256 : 846075306a8e21efde7d5f86db46b4699a2b37f8d5d6448ac4897980ea4373aa , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-aws-oprofile-5.10.206-5.ph4.x86_64.rpm | size : 48K , sha256 : f596d4b64b9dc6f089cf38e704e6ec48b95c0feeb1e2faf53e582ef29d03ad99 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-aws-sound-5.10.206-5.ph4.x86_64.rpm | size : 272K , sha256 : 38d6dda6d24b18f95391ee3099edf1838998b99d1f496eacf9fdbc90d2eedc39 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-devel-5.10.206-5.ph4.x86_64.rpm | size : 12M , sha256 : 89d388c315f5145fa22431a5368683304e6e7da91af2211b950c0fc3cd0ea4aa , build time : Wed, 31 Jan 2024 00:18:47 UTC
  
linux-docs-5.10.206-5.ph4.x86_64.rpm | size : 7.9M , sha256 : c4b42102c48cb8a4067cf1c33ad390d94031f8f913d532c65fcf175dcfdead72 , build time : Wed, 31 Jan 2024 00:18:47 UTC
  
linux-drivers-gpu-5.10.206-5.ph4.x86_64.rpm | size : 3.8M , sha256 : 9544baba8a04ab6f713bfbfda9bd117ca99a2c6bbb1cd47551c045dc5d1680e2 , build time : Wed, 31 Jan 2024 00:18:47 UTC
  
linux-drivers-intel-sgx-5.10.206-5.ph4.x86_64.rpm | size : 64K , sha256 : 8353056888b1502489b60480a134175e468cd12392fbaa8594a2def38892ece9 , build time : Wed, 31 Jan 2024 00:18:47 UTC
  
linux-drivers-sound-5.10.206-5.ph4.x86_64.rpm | size : 664K , sha256 : 1149d0cdc73e4b12005670fcb433140f6a5d3597d534d9fa0544a334d60995e3 , build time : Wed, 31 Jan 2024 00:18:47 UTC
  
linux-esx-5.10.206-5.ph4.x86_64.rpm | size : 15M , sha256 : 4bcf7e88c796c40630a5ab0fb27cae81b59c6241a0f317001ce41ca103baab8e , build time : Wed, 31 Jan 2024 02:29:44 UTC
  
linux-esx-devel-5.10.206-5.ph4.x86_64.rpm | size : 11M , sha256 : 41b22337729d667525b6b1f3156009041d693c46061879d0ec639ac7706d92b0 , build time : Wed, 31 Jan 2024 00:18:47 UTC
  
linux-esx-docs-5.10.206-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 36dc9f504c074c0cbb158fe39e2cde174fe6403cb25abf3382cd5ac76696695f , build time : Wed, 31 Jan 2024 00:18:47 UTC
  
linux-oprofile-5.10.206-5.ph4.x86_64.rpm | size : 72K , sha256 : 0343d3cd93dfdfb1022820689db58d3b861ab3536591bee2355a82f0a87940b3 , build time : Wed, 31 Jan 2024 00:18:47 UTC
  
linux-python3-perf-5.10.206-5.ph4.x86_64.rpm | size : 176K , sha256 : 95fbafb31c3e6ebf039f0afb555c56ed871dfc4cc68feea1da56b77a0d77de75 , build time : Wed, 31 Jan 2024 00:18:47 UTC
  
linux-rt-5.10.206-5.ph4.x86_64.rpm | size : 31M , sha256 : e0464b05c84e98633c27ee95160b27033c6bebcc42821e6f2873267dc372d498 , build time : Wed, 31 Jan 2024 02:27:57 UTC
  
linux-rt-devel-5.10.206-5.ph4.x86_64.rpm | size : 12M , sha256 : c282312cda5ce5d94ff4fd35e175d3407eab125114757728f1b2066e9b824c5b , build time : Wed, 31 Jan 2024 00:18:49 UTC
  
linux-rt-docs-5.10.206-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 73ac29dea635b15c8a1d8da2cdde0db8c658181d69c8c4ab6d5f842ae6e98fc9 , build time : Wed, 31 Jan 2024 00:18:49 UTC
  
linux-secure-5.10.206-5.ph4.x86_64.rpm | size : 26M , sha256 : 533fc53aaeb4abfc19be2264a01fbcada113c24be51108739287fed11efe970c , build time : Wed, 31 Jan 2024 02:27:57 UTC
  
linux-secure-devel-5.10.206-5.ph4.x86_64.rpm | size : 12M , sha256 : 1b32b7900ae40788051fcb2b8f9950dfc0332a54199f6801fc7f003913a78229 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-secure-docs-5.10.206-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 33cb8b036df47538d7d8c2fde6a80a7c8671702ca1a3b8cf44dedb6b3ee51476 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-tools-5.10.206-5.ph4.x86_64.rpm | size : 1.7M , sha256 : bebfa5c480491a678d79ee8204009db26797ed373600a8464d75ce414b785e5d , build time : Wed, 31 Jan 2024 00:18:47 UTC
  
linux-aws-5.10.206-5.ph4.x86_64.rpm | size : 25M , sha256 : a9502e45795316fdabacc2a61a44c3ec26d19af6747678fb643c7586bc6aac93 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-aws-devel-5.10.206-5.ph4.x86_64.rpm | size : 12M , sha256 : 1058dd1a707ae020d17faabaf6ce279b3ce6cf41a0dac65746fcfbbace46d898 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-aws-docs-5.10.206-5.ph4.x86_64.rpm | size : 7.8M , sha256 : abab8c55da3b91dd05c1b654490b413c6c80cb62188fff7b76571a4f0bf366e7 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-aws-drivers-gpu-5.10.206-5.ph4.x86_64.rpm | size : 2.3M , sha256 : 846075306a8e21efde7d5f86db46b4699a2b37f8d5d6448ac4897980ea4373aa , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-aws-oprofile-5.10.206-5.ph4.x86_64.rpm | size : 48K , sha256 : f596d4b64b9dc6f089cf38e704e6ec48b95c0feeb1e2faf53e582ef29d03ad99 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-aws-sound-5.10.206-5.ph4.x86_64.rpm | size : 272K , sha256 : 38d6dda6d24b18f95391ee3099edf1838998b99d1f496eacf9fdbc90d2eedc39 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-rt-5.10.206-5.ph4.x86_64.rpm | size : 31M , sha256 : e0464b05c84e98633c27ee95160b27033c6bebcc42821e6f2873267dc372d498 , build time : Wed, 31 Jan 2024 02:27:57 UTC
  
linux-rt-devel-5.10.206-5.ph4.x86_64.rpm | size : 12M , sha256 : c282312cda5ce5d94ff4fd35e175d3407eab125114757728f1b2066e9b824c5b , build time : Wed, 31 Jan 2024 00:18:49 UTC
  
linux-rt-docs-5.10.206-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 73ac29dea635b15c8a1d8da2cdde0db8c658181d69c8c4ab6d5f842ae6e98fc9 , build time : Wed, 31 Jan 2024 00:18:49 UTC
  
linux-secure-5.10.206-5.ph4.x86_64.rpm | size : 26M , sha256 : 533fc53aaeb4abfc19be2264a01fbcada113c24be51108739287fed11efe970c , build time : Wed, 31 Jan 2024 02:27:57 UTC
  
linux-secure-devel-5.10.206-5.ph4.x86_64.rpm | size : 12M , sha256 : 1b32b7900ae40788051fcb2b8f9950dfc0332a54199f6801fc7f003913a78229 , build time : Wed, 31 Jan 2024 00:18:46 UTC
  
linux-secure-docs-5.10.206-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 33cb8b036df47538d7d8c2fde6a80a7c8671702ca1a3b8cf44dedb6b3ee51476 , build time : Wed, 31 Jan 2024 00:18:46 UTC
