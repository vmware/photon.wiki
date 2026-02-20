



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-3.0-0760
  
Type            : Security
  
Severity        : ['Important']
  
Issue date      : 2024-05-23
  
Affected Release: 3.0

## Details
  
Updates of ['linux-esx', 'linux-aws', 'linux-rt', 'linux-secure', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2024-27396](https://nvd.nist.gov/vuln/detail/CVE-2024-27396)', '[CVE-2024-27395](https://nvd.nist.gov/vuln/detail/CVE-2024-27395)']
  
linux-aws - ['[CVE-2024-27396](https://nvd.nist.gov/vuln/detail/CVE-2024-27396)', '[CVE-2024-27395](https://nvd.nist.gov/vuln/detail/CVE-2024-27395)']
  
linux-rt - ['[CVE-2024-27396](https://nvd.nist.gov/vuln/detail/CVE-2024-27396)', '[CVE-2024-27395](https://nvd.nist.gov/vuln/detail/CVE-2024-27395)', '[CVE-2024-26934](https://nvd.nist.gov/vuln/detail/CVE-2024-26934)']
  
linux-secure - ['[CVE-2024-27396](https://nvd.nist.gov/vuln/detail/CVE-2024-27396)', '[CVE-2024-27395](https://nvd.nist.gov/vuln/detail/CVE-2024-27395)']
  
linux - ['[CVE-2024-27396](https://nvd.nist.gov/vuln/detail/CVE-2024-27396)', '[CVE-2024-27395](https://nvd.nist.gov/vuln/detail/CVE-2024-27395)', '[CVE-2024-26934](https://nvd.nist.gov/vuln/detail/CVE-2024-26934)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux-aws', 'linux-rt', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-4.19.313-1.ph3.x86_64.rpm | size : 12M , sha256 : 156c81963742f70d69a27c68d4c409beff991a313b0444c51042972791f82b39 , build time : Thu, 23 May 2024 16:49:54 UTC
  
linux-esx-devel-4.19.313-1.ph3.x86_64.rpm | size : 13M , sha256 : d01af41d3c77cb03bfa09e538bafa69b44dac4d7e9f86c4f302edf370b85d537 , build time : Thu, 23 May 2024 16:19:30 UTC
  
linux-esx-docs-4.19.313-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 918aa452d053dc2f81b158085b32a42feb67fdc884d20158a528d8c90fea3e41 , build time : Thu, 23 May 2024 16:19:30 UTC
  
linux-esx-hmacgen-4.19.313-1.ph3.x86_64.rpm | size : 52K , sha256 : 8272703a4cc197b756836d594f8b9c1d4c146521ec3d3cb7e0ea6273aa11ad26 , build time : Thu, 23 May 2024 16:19:30 UTC
  
linux-aws-4.19.313-1.ph3.x86_64.rpm | size : 17M , sha256 : e2762c18da88a77589cd292f138ffa01e8368a2549227801a7d1a82c721bf004 , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-aws-devel-4.19.313-1.ph3.x86_64.rpm | size : 13M , sha256 : d5d546a7b13920daefd7069fe12c9c89d2ff4d65f2f218929e7986de4806cb5d , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-aws-docs-4.19.313-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 217242c85c5a4d228ad282db40325fefad296fcbc9359629f676a3acdff051ae , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-aws-drivers-gpu-4.19.313-1.ph3.x86_64.rpm | size : 1.6M , sha256 : a86f7a6aa3d5956a348f60f0370bf9cd44471d032889fa97a8a1af685e391b87 , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-aws-hmacgen-4.19.313-1.ph3.x86_64.rpm | size : 32K , sha256 : 8eb61c958b5e73ae0c1c85e2d6810c44fa5c90a404a7f00bae810196847f5099 , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-aws-oprofile-4.19.313-1.ph3.x86_64.rpm | size : 48K , sha256 : cdcb98162f0163d7331e934a3cd336071bd4252b969ca05cbeb4ef5aaf2602b4 , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-aws-sound-4.19.313-1.ph3.x86_64.rpm | size : 264K , sha256 : d235def6a77929507fa9457dcfc0cc1bf3f188f1c066761d2cffcb712a714a7f , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-rt-4.19.311-5.ph3.x86_64.rpm | size : 21M , sha256 : 4a8cccb602e3179b334e5af07a0907efb091f35f964f6f9de12b789faadc2f1e , build time : Thu, 23 May 2024 16:50:01 UTC
  
linux-rt-devel-4.19.311-5.ph3.x86_64.rpm | size : 13M , sha256 : 72d9006686dfc96b7e5a937b5ec09992c8bc07caddf6977825aff8d41ca7b45a , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-docs-4.19.311-5.ph3.x86_64.rpm | size : 8.2M , sha256 : a01f265bd10157c66f82b232d39bd81f634f87dcb1a1b552d24fe5cd09fa9847 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.311-5.ph3.x86_64.rpm | size : 224K , sha256 : 02a3580851315b0587f784aa41ecc886ed01555af4c08771108efe9989c6a066 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.311-5.ph3.x86_64.rpm | size : 224K , sha256 : b69ca3d9703bde281242ba7c7a4307a818c32fade606b612bbb9d872ce925629 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.311-5.ph3.x86_64.rpm | size : 228K , sha256 : 04e3c4c5f17bdcb82b803599df0789917cb2cf0d62e62cee950d6ffa7eadd652 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.311-5.ph3.x86_64.rpm | size : 228K , sha256 : 92d3936ffce41ba19b0c051926e5caa7524af556c4423e4dda480551107f6be8 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.311-5.ph3.x86_64.rpm | size : 84K , sha256 : 25ef4cf9b3c112a7fb8e62e2833c11a7078041aea9d2053c6a3038e8ca4aefc3 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.311-5.ph3.x86_64.rpm | size : 92K , sha256 : 6f1af3c2fbfe34188e400039d794ef9aa9b0bf3bba86c5d0a78e77fbc14b8c32 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.311-5.ph3.x86_64.rpm | size : 92K , sha256 : 097b31373e71d02809e885e66d49f6e5718a628e2ec6afa8a1f8f7c1dbc35413 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.311-5.ph3.x86_64.rpm | size : 104K , sha256 : 32b4cd0511a3b53113f0cfed71f7e74bf74739ee27a50e850334737054c5ad5d , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.311-5.ph3.x86_64.rpm | size : 108K , sha256 : 48aab393f765cd3d8cf402fb9ded32002c912a8916036f97a7c411d7f77396b0 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.311-5.ph3.x86_64.rpm | size : 108K , sha256 : 6aba7d93ea660c285bd176e97e87c983fa4c42c7be11de3b36b2e9ff7ee56175 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.311-5.ph3.x86_64.rpm | size : 420K , sha256 : 69346a67afe8e015dacdb52f635af90b72c5b258bdf34aa042f537b1938f93e4 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.311-5.ph3.x86_64.rpm | size : 432K , sha256 : e3df2cef870829ed7a4b8d8e2d35863a35762bed73b2ffb97683eed84c6cf5ed , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.311-5.ph3.x86_64.rpm | size : 444K , sha256 : 2a568605a1bd32ff652995494611be694c18e45e014529fab318dc689e1fa5c5 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.311-5.ph3.x86_64.rpm | size : 348K , sha256 : f3bd39b4d778ba664273746e4a99551f55bc0ef9efaf9c6689b048dc56a2ee76 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.311-5.ph3.x86_64.rpm | size : 376K , sha256 : dcd8a27e157e6c1686e72b2f2aa42134f669cf9748609500ba562c53641c21a5 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.311-5.ph3.x86_64.rpm | size : 384K , sha256 : 68ccc801289c876a8bb1566049f1fbfe790a1c166947030a0b17aaa83f2f955d , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-secure-4.19.313-1.ph3.x86_64.rpm | size : 24M , sha256 : 68bd0f7defc3b5e883ab4ef6349bd30d2abc572ff569db90405db6566834dc69 , build time : Thu, 23 May 2024 16:50:01 UTC
  
linux-secure-devel-4.19.313-1.ph3.x86_64.rpm | size : 13M , sha256 : 95b90a05635896839b407c9c48dd1561f6477f66ea7a3312b83cbd3e42ec34f1 , build time : Thu, 23 May 2024 16:20:49 UTC
  
linux-secure-docs-4.19.313-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 5ff7282db990d74c631d4b57e855f2855e4f4849717eee44853760513a816c2c , build time : Thu, 23 May 2024 16:20:49 UTC
  
linux-secure-hmacgen-4.19.313-1.ph3.x86_64.rpm | size : 40K , sha256 : 021b5a046993cbf8f6bd8dfa301aa0d7cecc47b117f0f2463866c553392ad227 , build time : Thu, 23 May 2024 16:20:49 UTC
  
linux-secure-lkcm-4.19.313-1.ph3.x86_64.rpm | size : 44K , sha256 : a176b6fc9e38924c9da0ceec444892fa0673ef0d164c54eefab693f7940b30ac , build time : Thu, 23 May 2024 16:20:49 UTC
  
linux-4.19.313-1.ph3.x86_64.rpm | size : 23M , sha256 : 7de7ba907b3d64e3863bdc083cb0972eccd5a82a5a953a00437711ee22a601c4 , build time : Thu, 23 May 2024 16:51:24 UTC
  
linux-aws-4.19.313-1.ph3.x86_64.rpm | size : 17M , sha256 : e2762c18da88a77589cd292f138ffa01e8368a2549227801a7d1a82c721bf004 , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-aws-devel-4.19.313-1.ph3.x86_64.rpm | size : 13M , sha256 : d5d546a7b13920daefd7069fe12c9c89d2ff4d65f2f218929e7986de4806cb5d , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-aws-docs-4.19.313-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 217242c85c5a4d228ad282db40325fefad296fcbc9359629f676a3acdff051ae , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-aws-drivers-gpu-4.19.313-1.ph3.x86_64.rpm | size : 1.6M , sha256 : a86f7a6aa3d5956a348f60f0370bf9cd44471d032889fa97a8a1af685e391b87 , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-aws-hmacgen-4.19.313-1.ph3.x86_64.rpm | size : 32K , sha256 : 8eb61c958b5e73ae0c1c85e2d6810c44fa5c90a404a7f00bae810196847f5099 , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-aws-oprofile-4.19.313-1.ph3.x86_64.rpm | size : 48K , sha256 : cdcb98162f0163d7331e934a3cd336071bd4252b969ca05cbeb4ef5aaf2602b4 , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-aws-sound-4.19.313-1.ph3.x86_64.rpm | size : 264K , sha256 : d235def6a77929507fa9457dcfc0cc1bf3f188f1c066761d2cffcb712a714a7f , build time : Thu, 23 May 2024 16:20:12 UTC
  
linux-devel-4.19.313-1.ph3.x86_64.rpm | size : 13M , sha256 : 47b462cbcc60650e83f63b8d91b0a2d942f82a84860c8a9451cbf2b7ded848e5 , build time : Thu, 23 May 2024 16:23:07 UTC
  
linux-docs-4.19.313-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 4f950d236287cc70ec69d671b66e361813aec5490a758872817aa75f645b0181 , build time : Thu, 23 May 2024 16:23:07 UTC
  
linux-drivers-gpu-4.19.313-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 26e2ab62cfd723b66f3f664c38a47574fa2957506bb5bb8a8d3d4687b8f62029 , build time : Thu, 23 May 2024 16:23:07 UTC
  
linux-drivers-intel-sgx-4.19.313-1.ph3.x86_64.rpm | size : 64K , sha256 : f55d9cea50a09b7bb39c029941cdaf045bf61e4542b48bebb3ff5424c5640269 , build time : Thu, 23 May 2024 16:23:07 UTC
  
linux-drivers-sound-4.19.313-1.ph3.x86_64.rpm | size : 572K , sha256 : 9aeb52fa4c2058986153fa3fe8c5e10a3990f016872ef33d061bb0ad0eb894f4 , build time : Thu, 23 May 2024 16:23:07 UTC
  
linux-esx-4.19.313-1.ph3.x86_64.rpm | size : 12M , sha256 : 156c81963742f70d69a27c68d4c409beff991a313b0444c51042972791f82b39 , build time : Thu, 23 May 2024 16:49:54 UTC
  
linux-esx-devel-4.19.313-1.ph3.x86_64.rpm | size : 13M , sha256 : d01af41d3c77cb03bfa09e538bafa69b44dac4d7e9f86c4f302edf370b85d537 , build time : Thu, 23 May 2024 16:19:30 UTC
  
linux-esx-docs-4.19.313-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 918aa452d053dc2f81b158085b32a42feb67fdc884d20158a528d8c90fea3e41 , build time : Thu, 23 May 2024 16:19:30 UTC
  
linux-esx-hmacgen-4.19.313-1.ph3.x86_64.rpm | size : 52K , sha256 : 8272703a4cc197b756836d594f8b9c1d4c146521ec3d3cb7e0ea6273aa11ad26 , build time : Thu, 23 May 2024 16:19:30 UTC
  
linux-hmacgen-4.19.313-1.ph3.x86_64.rpm | size : 56K , sha256 : 80f7318df0ec4f41e2dc14a73d4868404c538e7effd00a8d04078fce51e31c3f , build time : Thu, 23 May 2024 16:23:07 UTC
  
linux-oprofile-4.19.313-1.ph3.x86_64.rpm | size : 72K , sha256 : 925b179528dd5564270bbe2c65261dfed9862a2ccda16ecca180e319b78e8ec3 , build time : Thu, 23 May 2024 16:23:07 UTC
  
linux-python3-perf-4.19.313-1.ph3.x86_64.rpm | size : 176K , sha256 : d684fcfe711f206026239be0e5af70c2620aecee6f38de726233c9fd3ab638a2 , build time : Thu, 23 May 2024 16:23:07 UTC
  
linux-rt-4.19.311-5.ph3.x86_64.rpm | size : 21M , sha256 : 4a8cccb602e3179b334e5af07a0907efb091f35f964f6f9de12b789faadc2f1e , build time : Thu, 23 May 2024 16:50:01 UTC
  
linux-rt-devel-4.19.311-5.ph3.x86_64.rpm | size : 13M , sha256 : 72d9006686dfc96b7e5a937b5ec09992c8bc07caddf6977825aff8d41ca7b45a , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-docs-4.19.311-5.ph3.x86_64.rpm | size : 8.2M , sha256 : a01f265bd10157c66f82b232d39bd81f634f87dcb1a1b552d24fe5cd09fa9847 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.311-5.ph3.x86_64.rpm | size : 224K , sha256 : 02a3580851315b0587f784aa41ecc886ed01555af4c08771108efe9989c6a066 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.311-5.ph3.x86_64.rpm | size : 224K , sha256 : b69ca3d9703bde281242ba7c7a4307a818c32fade606b612bbb9d872ce925629 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.311-5.ph3.x86_64.rpm | size : 228K , sha256 : 04e3c4c5f17bdcb82b803599df0789917cb2cf0d62e62cee950d6ffa7eadd652 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.311-5.ph3.x86_64.rpm | size : 228K , sha256 : 92d3936ffce41ba19b0c051926e5caa7524af556c4423e4dda480551107f6be8 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.311-5.ph3.x86_64.rpm | size : 84K , sha256 : 25ef4cf9b3c112a7fb8e62e2833c11a7078041aea9d2053c6a3038e8ca4aefc3 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.311-5.ph3.x86_64.rpm | size : 92K , sha256 : 6f1af3c2fbfe34188e400039d794ef9aa9b0bf3bba86c5d0a78e77fbc14b8c32 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.311-5.ph3.x86_64.rpm | size : 92K , sha256 : 097b31373e71d02809e885e66d49f6e5718a628e2ec6afa8a1f8f7c1dbc35413 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.311-5.ph3.x86_64.rpm | size : 104K , sha256 : 32b4cd0511a3b53113f0cfed71f7e74bf74739ee27a50e850334737054c5ad5d , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.311-5.ph3.x86_64.rpm | size : 108K , sha256 : 48aab393f765cd3d8cf402fb9ded32002c912a8916036f97a7c411d7f77396b0 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.311-5.ph3.x86_64.rpm | size : 108K , sha256 : 6aba7d93ea660c285bd176e97e87c983fa4c42c7be11de3b36b2e9ff7ee56175 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.311-5.ph3.x86_64.rpm | size : 420K , sha256 : 69346a67afe8e015dacdb52f635af90b72c5b258bdf34aa042f537b1938f93e4 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.311-5.ph3.x86_64.rpm | size : 432K , sha256 : e3df2cef870829ed7a4b8d8e2d35863a35762bed73b2ffb97683eed84c6cf5ed , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.311-5.ph3.x86_64.rpm | size : 444K , sha256 : 2a568605a1bd32ff652995494611be694c18e45e014529fab318dc689e1fa5c5 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.311-5.ph3.x86_64.rpm | size : 348K , sha256 : f3bd39b4d778ba664273746e4a99551f55bc0ef9efaf9c6689b048dc56a2ee76 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.311-5.ph3.x86_64.rpm | size : 376K , sha256 : dcd8a27e157e6c1686e72b2f2aa42134f669cf9748609500ba562c53641c21a5 , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.311-5.ph3.x86_64.rpm | size : 384K , sha256 : 68ccc801289c876a8bb1566049f1fbfe790a1c166947030a0b17aaa83f2f955d , build time : Thu, 23 May 2024 16:23:24 UTC
  
linux-secure-4.19.313-1.ph3.x86_64.rpm | size : 24M , sha256 : 68bd0f7defc3b5e883ab4ef6349bd30d2abc572ff569db90405db6566834dc69 , build time : Thu, 23 May 2024 16:50:01 UTC
  
linux-secure-devel-4.19.313-1.ph3.x86_64.rpm | size : 13M , sha256 : 95b90a05635896839b407c9c48dd1561f6477f66ea7a3312b83cbd3e42ec34f1 , build time : Thu, 23 May 2024 16:20:49 UTC
  
linux-secure-docs-4.19.313-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 5ff7282db990d74c631d4b57e855f2855e4f4849717eee44853760513a816c2c , build time : Thu, 23 May 2024 16:20:49 UTC
  
linux-secure-hmacgen-4.19.313-1.ph3.x86_64.rpm | size : 40K , sha256 : 021b5a046993cbf8f6bd8dfa301aa0d7cecc47b117f0f2463866c553392ad227 , build time : Thu, 23 May 2024 16:20:49 UTC
  
linux-secure-lkcm-4.19.313-1.ph3.x86_64.rpm | size : 44K , sha256 : a176b6fc9e38924c9da0ceec444892fa0673ef0d164c54eefab693f7940b30ac , build time : Thu, 23 May 2024 16:20:49 UTC
  
linux-tools-4.19.313-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 6fefa17fa43ff36ec788f8fc1f6fe4271a1807979e2ee8b68eaa7e11b5fc746b , build time : Thu, 23 May 2024 16:23:07 UTC
