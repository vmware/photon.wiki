



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0628
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-08-05
  
Affected Release: 3.0

## Details
  
Updates of ['openssh', 'linux-rt', 'linux-secure', 'linux-esx', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
openssh - ['[CVE-2023-38408](https://nvd.nist.gov/vuln/detail/CVE-2023-38408)']

### Moderate
  
linux-rt - ['[CVE-2023-2124](https://nvd.nist.gov/vuln/detail/CVE-2023-2124)']
  
linux-secure - ['[CVE-2023-2124](https://nvd.nist.gov/vuln/detail/CVE-2023-2124)']
  
linux-esx - ['[CVE-2023-2124](https://nvd.nist.gov/vuln/detail/CVE-2023-2124)']
  
linux-aws - ['[CVE-2023-2124](https://nvd.nist.gov/vuln/detail/CVE-2023-2124)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
openssh-7.8p1-16.ph3.x86_64.rpm | size : 12K , sha256 : f2da1a8eb9506ceea02ea0c797e8df8df1481f28e7429e1c2bf3926d4269d053 , build time : Fri, 04 Aug 2023 18:58:18 UTC
  
openssh-clients-7.8p1-16.ph3.x86_64.rpm | size : 1.5M , sha256 : 3bbc1574b50c70accb1f06a3c30731e2591fe54db6e8ec604f53a0b6d7382478 , build time : Fri, 04 Aug 2023 18:58:18 UTC
  
openssh-server-7.8p1-16.ph3.x86_64.rpm | size : 452K , sha256 : 2fdd7336316fe5f863ddc968d0b15c5d5e07755cf0b0dfdb521877932ccc1bc8 , build time : Fri, 04 Aug 2023 18:58:18 UTC
  
linux-rt-4.19.288-3.ph3.x86_64.rpm | size : 22M , sha256 : 3e9644917dd0a44b5bd38fc6c198288e06fb190b4c12652f0f4fbeff65695a53 , build time : Fri, 04 Aug 2023 20:08:05 UTC
  
linux-rt-devel-4.19.288-3.ph3.x86_64.rpm | size : 13M , sha256 : e2c2b1790b09c4c539071eab576907684335a2dbb0675844d857b1c188f1ef88 , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-rt-docs-4.19.288-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 517e2eb767c8d354bc134196fdcf0bcbe22ea03a8cc8f3734a29ff3812ef6b91 , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.288-3.ph3.x86_64.rpm | size : 220K , sha256 : aaa42695962fe103c1d6aa9f11ec552385832026850287a86e1eefc86db4a0b2 , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.288-3.ph3.x86_64.rpm | size : 220K , sha256 : 73586517f09069e9ba4290130310519f6ca0f6698d9cd8fcad8c01bdfeb2d710 , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.288-3.ph3.x86_64.rpm | size : 224K , sha256 : f16aacbc21fd2f60cd37542cc554c2a2ca4c5a1b68a23e381420569dc3c1f4b4 , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.288-3.ph3.x86_64.rpm | size : 80K , sha256 : 6e26fdceba93110eb590c34a92bc50785007a4ad1746de0f3bbc106a08b20a96 , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.288-3.ph3.x86_64.rpm | size : 88K , sha256 : b8e6cdef1f80d3b29be0b9bf70f3afc69b2819e68994957d27e6a55363378f1b , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.288-3.ph3.x86_64.rpm | size : 88K , sha256 : 05dd15e65af5693d53a9679c7344b931a4ada13b878439461e176c342fa235c2 , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.288-3.ph3.x86_64.rpm | size : 100K , sha256 : cec7c8cc79d6b1134056f206a0429fe9110aec93dd8cfdfa7370428c219640d9 , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.288-3.ph3.x86_64.rpm | size : 416K , sha256 : cc3e89a801db94944a9b08d2a2aa0baff5918e81a7265d0d09c7712dbeffe98a , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.288-3.ph3.x86_64.rpm | size : 344K , sha256 : 4767397b6d0895d5a654618b008f17655528b65bda2fcd61f9488ecb26186f1b , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.288-3.ph3.x86_64.rpm | size : 372K , sha256 : 65f6f35bad6a873fcc1fb773b3ae98273f1a17fdb3fa6969be99ab7cc138b3da , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.288-3.ph3.x86_64.rpm | size : 380K , sha256 : 1731c06a0d7da73b3602e322a8a0b71cda48d00c28793c20641af78f85932a6d , build time : Fri, 04 Aug 2023 19:30:03 UTC
  
linux-secure-4.19.288-3.ph3.x86_64.rpm | size : 24M , sha256 : 05ea53d34711734f4b8f97b1809305fae4f7d1f42df1d3cd8bb9743a1360e24e , build time : Fri, 04 Aug 2023 20:06:50 UTC
  
linux-secure-devel-4.19.288-3.ph3.x86_64.rpm | size : 13M , sha256 : 5060fe833e93ea00dfe616d6562fb72258a0ad347fe13c82ecf0216c1d75510c , build time : Fri, 04 Aug 2023 19:27:21 UTC
  
linux-secure-docs-4.19.288-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 90899565f8d949c916a9e1fd8a8c19018c549f59921bb2e2ab2d46c0f3848dd1 , build time : Fri, 04 Aug 2023 19:27:21 UTC
  
linux-secure-hmacgen-4.19.288-3.ph3.x86_64.rpm | size : 36K , sha256 : ae770d1a57e4a8b7764ff5ccd9563a912bd42a5bf94943cbde1734771615470c , build time : Fri, 04 Aug 2023 19:27:21 UTC
  
linux-secure-lkcm-4.19.288-3.ph3.x86_64.rpm | size : 40K , sha256 : 89a7c56bc88c67cf8c6649f6ec9ae4a137dbbbcabbcbf228668c2abd5dae3610 , build time : Fri, 04 Aug 2023 19:27:21 UTC
  
linux-esx-4.19.288-3.ph3.x86_64.rpm | size : 11M , sha256 : f5a45f9eb22592bca7c6e09e0faf1f23745e4a4da2459174e14177378277789a , build time : Fri, 04 Aug 2023 20:07:39 UTC
  
linux-esx-devel-4.19.288-3.ph3.x86_64.rpm | size : 13M , sha256 : 3c5f09424f70bf9f8638f29605339be2d7ef7fd98cf1486320789c8c682bf841 , build time : Fri, 04 Aug 2023 19:24:51 UTC
  
linux-esx-docs-4.19.288-3.ph3.x86_64.rpm | size : 8.3M , sha256 : 347a5b1bbf9645bdf3346e5c93e40e602bffff376beb019da7cb6cebf2abee05 , build time : Fri, 04 Aug 2023 19:24:51 UTC
  
linux-esx-hmacgen-4.19.288-3.ph3.x86_64.rpm | size : 48K , sha256 : f12428f7abdf831f8f20a516207c2da7b4b7d03647019c8cb021dcc3f094492f , build time : Fri, 04 Aug 2023 19:24:51 UTC
  
linux-aws-4.19.288-3.ph3.x86_64.rpm | size : 17M , sha256 : 678ccd3c81e907c0b7a7239d9e01fec784b083e8bcf6e01318bbdfad087158cd , build time : Fri, 04 Aug 2023 19:27:30 UTC
  
linux-aws-devel-4.19.288-3.ph3.x86_64.rpm | size : 17M , sha256 : dee83c4b2c8a834a704930a297235a5938d4f607c4f415ca692427518113c573 , build time : Fri, 04 Aug 2023 19:27:30 UTC
  
linux-aws-docs-4.19.288-3.ph3.x86_64.rpm | size : 8.2M , sha256 : f238c016370ec1ae371e62441eca81fc020111f851cd1dbdc0eb3b4de7a946ec , build time : Fri, 04 Aug 2023 19:27:30 UTC
  
linux-aws-drivers-gpu-4.19.288-3.ph3.x86_64.rpm | size : 1.6M , sha256 : d10dc43c57dda3b19a1657d7f1a7338dc5516c63f73c650bda0a1888bbc8586f , build time : Fri, 04 Aug 2023 19:27:30 UTC
  
linux-aws-hmacgen-4.19.288-3.ph3.x86_64.rpm | size : 32K , sha256 : 6c91c17e5583bb201a31e175ba74874da2abce25900f0d04f19a86b42128bc44 , build time : Fri, 04 Aug 2023 19:27:30 UTC
  
linux-aws-oprofile-4.19.288-3.ph3.x86_64.rpm | size : 44K , sha256 : dfa2c530117089871d88438e670b69a219541834858f494870cb680d281d1d57 , build time : Fri, 04 Aug 2023 19:27:30 UTC
  
linux-aws-sound-4.19.288-3.ph3.x86_64.rpm | size : 260K , sha256 : 42f0402cd0cc6d53bf6a148bf6bc4e2a205d3de6b7d91712e78f641eca4697e8 , build time : Fri, 04 Aug 2023 19:27:30 UTC
