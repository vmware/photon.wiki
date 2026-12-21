



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2023-4.0-0467

Type            : Security

Severity        : ['Important']

Issue date      : 2023-09-08

Affected Release: 4.0

## Details

Updates of ['linux', 'linux-aws', 'linux-rt', 'linux-secure', 'vim', 'wireshark'] packages of Photon OS have been released.
## Affected Packages

### Important

linux - ['[CVE-2023-2176](https://nvd.nist.gov/vuln/detail/CVE-2023-2176)']

linux-aws - ['[CVE-2023-2176](https://nvd.nist.gov/vuln/detail/CVE-2023-2176)']

linux-rt - ['[CVE-2023-2176](https://nvd.nist.gov/vuln/detail/CVE-2023-2176)']

linux-secure - ['[CVE-2023-2176](https://nvd.nist.gov/vuln/detail/CVE-2023-2176)']

vim - ['[CVE-2023-4733](https://nvd.nist.gov/vuln/detail/CVE-2023-4733)', '[CVE-2023-4734](https://nvd.nist.gov/vuln/detail/CVE-2023-4734)', '[CVE-2023-4735](https://nvd.nist.gov/vuln/detail/CVE-2023-4735)', '[CVE-2023-4736](https://nvd.nist.gov/vuln/detail/CVE-2023-4736)', '[CVE-2023-4738](https://nvd.nist.gov/vuln/detail/CVE-2023-4738)', '[CVE-2023-4750](https://nvd.nist.gov/vuln/detail/CVE-2023-4750)', '[CVE-2023-4752](https://nvd.nist.gov/vuln/detail/CVE-2023-4752)', '[CVE-2023-4781](https://nvd.nist.gov/vuln/detail/CVE-2023-4781)']

wireshark - ['[CVE-2023-4511](https://nvd.nist.gov/vuln/detail/CVE-2023-4511)', '[CVE-2023-4512](https://nvd.nist.gov/vuln/detail/CVE-2023-4512)', '[CVE-2023-4513](https://nvd.nist.gov/vuln/detail/CVE-2023-4513)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-aws', 'linux-rt', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-5.10.190-3.ph4.x86_64.rpm | size : 32M , sha256 : 6f99871693a3d08bd6ab059551e5654edf9eda106ec5890e218917a7e4fff41e , build time : Thu, 07 Sep 2023 17:03:16 UTC

linux-aws-5.10.190-3.ph4.x86_64.rpm | size : 25M , sha256 : f7be22c4f358494ae4e0a403c8999cae80be410b8bb12ce5c2897aac34e1d7da , build time : Tue, 12 Sep 2023 21:28:18 UTC

linux-aws-devel-5.10.190-3.ph4.x86_64.rpm | size : 12M , sha256 : 8029e4d2342914ae1265ffac9a92ba9bd80b04126937df7c176b97e6070f4de9 , build time : Tue, 12 Sep 2023 21:28:18 UTC

linux-aws-docs-5.10.190-3.ph4.x86_64.rpm | size : 7.8M , sha256 : e10091be564878ce0f2aef4335885d6e4b45628ed3b10366fbce56ff5617d7b0 , build time : Tue, 12 Sep 2023 21:28:18 UTC

linux-aws-drivers-gpu-5.10.190-3.ph4.x86_64.rpm | size : 2.3M , sha256 : 3c8144d79649f7d6766216a8179b2db0eff36d7d6c6403c2fa973326d7e77c2e , build time : Tue, 12 Sep 2023 21:28:18 UTC

linux-aws-oprofile-5.10.190-3.ph4.x86_64.rpm | size : 48K , sha256 : a8924e13bf0846fb4ff46dace26ad14ded269183d058281a7f6650b70f92ffb0 , build time : Tue, 12 Sep 2023 21:28:18 UTC

linux-aws-sound-5.10.190-3.ph4.x86_64.rpm | size : 272K , sha256 : bc8d12ce90ca5eef0a3d9d4a1d5fac0629a4f3089e5385000ba81897336eb8fa , build time : Tue, 12 Sep 2023 21:28:18 UTC

linux-devel-5.10.190-3.ph4.x86_64.rpm | size : 12M , sha256 : ee4a7462576b66823ff93e54f346b0bc9d54e80109544518e78779b29a2a6eff , build time : Thu, 07 Sep 2023 15:22:20 UTC

linux-docs-5.10.190-3.ph4.x86_64.rpm | size : 7.9M , sha256 : c4944b6a55fefbadaf03c9deacbb6220c161fe2647485782fd08a29e4b9de431 , build time : Thu, 07 Sep 2023 15:22:20 UTC

linux-drivers-gpu-5.10.190-3.ph4.x86_64.rpm | size : 3.8M , sha256 : f56aac7d49c89e33558ebade2797fc2be55519e4a6f9e59f6c7b9ff6642486dc , build time : Thu, 07 Sep 2023 15:22:20 UTC

linux-drivers-intel-sgx-5.10.190-3.ph4.x86_64.rpm | size : 60K , sha256 : c6b9d62b9a9a94740973bbd11bc6a3e8890518db8949825dc8fc8797ca4ee10d , build time : Thu, 07 Sep 2023 15:22:20 UTC

linux-drivers-sound-5.10.190-3.ph4.x86_64.rpm | size : 664K , sha256 : 7590030331a61a234a87146f81d71be1de1e5cbe410a10f7842c560c5d6b0461 , build time : Thu, 07 Sep 2023 15:22:20 UTC

linux-esx-5.10.190-3.ph4.x86_64.rpm | size : 15M , sha256 : 0b6afed597e738b0634e1919195124be698303b8cd9c6eda7a37c2c654290908 , build time : Tue, 12 Sep 2023 23:27:18 UTC

linux-esx-devel-5.10.190-3.ph4.x86_64.rpm | size : 11M , sha256 : 3ccc4662aafe44eda9077e84b67ce6e0921923c5916ea085b8a9efc63b1150b1 , build time : Tue, 12 Sep 2023 21:28:13 UTC

linux-esx-docs-5.10.190-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 2921e96ec0e0a0f1b9582361660a5ee54d21bf300752538bcae3560aef6c4c50 , build time : Tue, 12 Sep 2023 21:28:13 UTC

linux-oprofile-5.10.190-3.ph4.x86_64.rpm | size : 68K , sha256 : fc403dfa5205dbb8c811e377187096f69f0e2ade56053297848efe4435431686 , build time : Thu, 07 Sep 2023 15:22:20 UTC

linux-python3-perf-5.10.190-3.ph4.x86_64.rpm | size : 176K , sha256 : c1475383a115c0e09bb03ac99d1a88517ce9ec79fc7f31d879530db3478549ad , build time : Thu, 07 Sep 2023 15:22:20 UTC

linux-rt-5.10.190-3.ph4.x86_64.rpm | size : 31M , sha256 : 61f713bfd37a4c5940a38ad4503a1ae131b36231aa0e759ed4ace38e7e22fd7b , build time : Thu, 07 Sep 2023 17:04:48 UTC

linux-rt-devel-5.10.190-3.ph4.x86_64.rpm | size : 12M , sha256 : 8825940ec64419ff8915a9e2c1ec945c80df5847f35fce28e5eba4a0deaa663e , build time : Thu, 07 Sep 2023 15:22:27 UTC

linux-rt-docs-5.10.190-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 1679d200187be86ea1fcaf5bfcd5b38ce47fd0348d33205e400ead9f84fb7c5a , build time : Thu, 07 Sep 2023 15:22:27 UTC

linux-secure-5.10.190-3.ph4.x86_64.rpm | size : 26M , sha256 : 69a6d159164fe846d8f2793c10187dd74ffe7da72a80fb1622eeea70217f14bd , build time : Thu, 07 Sep 2023 17:04:19 UTC

linux-secure-devel-5.10.190-3.ph4.x86_64.rpm | size : 12M , sha256 : acedd958ee1e29af868f3b8463365a9120c0ef674fc45add8fd07a9df527aeb3 , build time : Thu, 07 Sep 2023 15:21:57 UTC

linux-secure-docs-5.10.190-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 8f4f6460a11ef2cd6472d8aa9ff12260d1c110d41c019287903541e706326fb9 , build time : Thu, 07 Sep 2023 15:21:57 UTC

linux-tools-5.10.190-3.ph4.x86_64.rpm | size : 1.7M , sha256 : cf490db768feacfd0ddd1e1da8b7be8daa7adc49b5ac6f1a686f6f16862b64ea , build time : Thu, 07 Sep 2023 15:22:20 UTC

linux-aws-5.10.190-2.ph4.x86_64.rpm | size : 25M , sha256 : a4fead81e1afc5f3f7c700e2e64181e04d7ebee4910e75a570bae7ea1a3d9f33 , build time : Thu, 07 Sep 2023 15:22:15 UTC

linux-aws-devel-5.10.190-2.ph4.x86_64.rpm | size : 12M , sha256 : 04a18b7738c8d11a72d2196d93a1c3f810d7f3ca5d8eec7639689fbaf0b987c8 , build time : Thu, 07 Sep 2023 15:22:15 UTC

linux-aws-docs-5.10.190-2.ph4.x86_64.rpm | size : 7.8M , sha256 : fb9a720986c076df1a712886f1fd6ac8b24cae1b358560c824d9294aa34b421d , build time : Thu, 07 Sep 2023 15:22:15 UTC

linux-aws-drivers-gpu-5.10.190-2.ph4.x86_64.rpm | size : 2.3M , sha256 : 168951858729d5c07f0a5fbb0a92d88d77ed3b5237be51b6c3ae5ab6f4d21fcb , build time : Thu, 07 Sep 2023 15:22:15 UTC

linux-aws-oprofile-5.10.190-2.ph4.x86_64.rpm | size : 48K , sha256 : 29ffd529807979ae151c34823a57e06fa710e414caf2d195b798eca131cb8ca3 , build time : Thu, 07 Sep 2023 15:22:15 UTC

linux-aws-sound-5.10.190-2.ph4.x86_64.rpm | size : 272K , sha256 : 5fbfa7cc82235690c77274169239868ffa917a149f282141d2c9f5f9fc0b589a , build time : Thu, 07 Sep 2023 15:22:15 UTC

vim-9.0.1876-1.ph4.x86_64.rpm | size : 1.6M , sha256 : 9697a668c1e4b1a9f62ce3aabaa09573d9ee7ba8474b8333bc6edbc5e7824847 , build time : Thu, 07 Sep 2023 15:21:44 UTC

vim-extra-9.0.1876-1.ph4.x86_64.rpm | size : 7.5M , sha256 : 3f4b5f87deba8291433e484a3aa7e813cabb0c7ab8201beaac4a604e4c86434b , build time : Thu, 07 Sep 2023 15:21:44 UTC

wireshark-4.0.8-1.ph4.x86_64.rpm | size : 26M , sha256 : 117cc49b96d03edcec56ea16aeca141522f737d753679f49ad3d567476dda363 , build time : Thu, 07 Sep 2023 15:22:13 UTC

wireshark-devel-4.0.8-1.ph4.x86_64.rpm | size : 928K , sha256 : 1e8474ec1fd6a37f7bf7b697d48bf3d958a5331caec6d680b62d55975d888227 , build time : Thu, 07 Sep 2023 15:22:13 UTC
