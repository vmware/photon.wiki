



# Moderate Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0031
  
Type            : Security
  
Severity        : ['Moderate']
  
Issue date      : 2021-05-20
  
Affected Release: 4.0

## Details
  
Updates of ['linux-secure', 'linux', 'zookeeper', 'linux-rt', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Moderate
  
linux-secure - ['[CVE-2021-28964](https://nvd.nist.gov/vuln/detail/CVE-2021-28964)', 
'[CVE-2021-29264](https://nvd.nist.gov/vuln/detail/CVE-2021-29264)', 
'[CVE-2021-28688](https://nvd.nist.gov/vuln/detail/CVE-2021-28688)', 
'[CVE-2021-28971](https://nvd.nist.gov/vuln/detail/CVE-2021-28971)', 
'[CVE-2021-29649](https://nvd.nist.gov/vuln/detail/CVE-2021-29649)', 
'[CVE-2021-29155](https://nvd.nist.gov/vuln/detail/CVE-2021-29155)', 
'[CVE-2021-29646](https://nvd.nist.gov/vuln/detail/CVE-2021-29646)', 
'[CVE-2021-29647](https://nvd.nist.gov/vuln/detail/CVE-2021-29647)', 
'[CVE-2021-28951](https://nvd.nist.gov/vuln/detail/CVE-2021-28951)', 
'[CVE-2021-29650](https://nvd.nist.gov/vuln/detail/CVE-2021-29650)']
  
linux - ['[CVE-2021-28964](https://nvd.nist.gov/vuln/detail/CVE-2021-28964)', 
'[CVE-2021-29264](https://nvd.nist.gov/vuln/detail/CVE-2021-29264)', 
'[CVE-2021-28688](https://nvd.nist.gov/vuln/detail/CVE-2021-28688)', 
'[CVE-2021-28971](https://nvd.nist.gov/vuln/detail/CVE-2021-28971)', 
'[CVE-2021-29649](https://nvd.nist.gov/vuln/detail/CVE-2021-29649)', 
'[CVE-2021-29155](https://nvd.nist.gov/vuln/detail/CVE-2021-29155)', 
'[CVE-2021-29646](https://nvd.nist.gov/vuln/detail/CVE-2021-29646)', 
'[CVE-2021-29647](https://nvd.nist.gov/vuln/detail/CVE-2021-29647)', 
'[CVE-2021-28951](https://nvd.nist.gov/vuln/detail/CVE-2021-28951)', 
'[CVE-2021-29650](https://nvd.nist.gov/vuln/detail/CVE-2021-29650)']
  
zookeeper - ['[CVE-2021-21409](https://nvd.nist.gov/vuln/detail/CVE-2021-21409)']
  
linux-rt - ['[CVE-2021-28964](https://nvd.nist.gov/vuln/detail/CVE-2021-28964)', 
'[CVE-2021-29264](https://nvd.nist.gov/vuln/detail/CVE-2021-29264)', 
'[CVE-2021-28688](https://nvd.nist.gov/vuln/detail/CVE-2021-28688)', 
'[CVE-2021-28971](https://nvd.nist.gov/vuln/detail/CVE-2021-28971)', 
'[CVE-2021-29649](https://nvd.nist.gov/vuln/detail/CVE-2021-29649)', 
'[CVE-2021-29155](https://nvd.nist.gov/vuln/detail/CVE-2021-29155)', 
'[CVE-2021-29646](https://nvd.nist.gov/vuln/detail/CVE-2021-29646)', 
'[CVE-2021-29647](https://nvd.nist.gov/vuln/detail/CVE-2021-29647)', 
'[CVE-2021-28951](https://nvd.nist.gov/vuln/detail/CVE-2021-28951)', 
'[CVE-2021-29650](https://nvd.nist.gov/vuln/detail/CVE-2021-29650)']
  
linux-aws - ['[CVE-2021-28964](https://nvd.nist.gov/vuln/detail/CVE-2021-28964)', 
'[CVE-2021-29264](https://nvd.nist.gov/vuln/detail/CVE-2021-29264)', 
'[CVE-2021-28688](https://nvd.nist.gov/vuln/detail/CVE-2021-28688)', 
'[CVE-2021-28971](https://nvd.nist.gov/vuln/detail/CVE-2021-28971)', 
'[CVE-2021-29649](https://nvd.nist.gov/vuln/detail/CVE-2021-29649)', 
'[CVE-2021-29155](https://nvd.nist.gov/vuln/detail/CVE-2021-29155)', 
'[CVE-2021-29646](https://nvd.nist.gov/vuln/detail/CVE-2021-29646)', 
'[CVE-2021-29647](https://nvd.nist.gov/vuln/detail/CVE-2021-29647)', 
'[CVE-2021-28951](https://nvd.nist.gov/vuln/detail/CVE-2021-28951)', 
'[CVE-2021-29650](https://nvd.nist.gov/vuln/detail/CVE-2021-29650)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux', 'linux-rt', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-secure-5.10.35-1.ph4.x86_64.rpm | size : 26M , sha256 : 
8013a2450fdeb9c646b01cb749a86ffbd339465bb3b6894d00a26f4e0d6a4e4d , build time : Tue, 25 May 2021 04:31:15 UTC
  
linux-secure-docs-5.10.35-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
bc1d9eff4b21e2eee16ada827e4b45297e3275edec193248abda10850173b172 , build time : Tue, 25 May 2021 02:51:44 UTC
  
linux-secure-devel-5.10.35-1.ph4.x86_64.rpm | size : 12M , sha256 : 
f70f83e6017492c64d6681c08e0f5dd8e8ed0f17009107868e139542901aa4ff , build time : Tue, 25 May 2021 02:51:44 UTC
  
linux-python3-perf-5.10.35-1.ph4.aarch64.rpm | size : 172K , sha256 : 
255520db7ce011eff95334a0942808d0ebb10061b7b354153a8038dac3cc5668 , build time : Tue, 25 May 2021 02:53:04 UTC
  
linux-docs-5.10.35-1.ph4.aarch64.rpm | size : 7.8M , sha256 : 
fa9c5f4f936bfbfb33b6a8ea0a29297f14156fd14783a2b67120ba1a763cb634 , build time : Tue, 25 May 2021 02:53:04 UTC
  
linux-devel-5.10.35-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d7dfe56fe000da0b9ea9b8e2a5ac197a1ef822ad054399838745f5249568831e , build time : Tue, 25 May 2021 02:51:50 UTC
  
linux-drivers-gpu-5.10.35-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
70f80bd78d312b59690694edfdf63716a36800e40377ecc1e4cab2ad4f17c235 , build time : Tue, 25 May 2021 02:51:50 UTC
  
linux-drivers-sound-5.10.35-1.ph4.aarch64.rpm | size : 436K , sha256 : 
aa2ccf82505b6807012dc4324c9452995b26bbaa6600e7f53713616a98b37ca5 , build time : Tue, 25 May 2021 02:53:04 UTC
  
linux-drivers-intel-sgx-5.10.35-1.ph4.x86_64.rpm | size : 52K , sha256 : 
ab67489823cd6224cdc06f54b344deb10cd2bbe800c45b8b861b7dcd89611c9b , build time : Tue, 25 May 2021 02:51:50 UTC
  
linux-oprofile-5.10.35-1.ph4.x86_64.rpm | size : 56K , sha256 : 
4c34b726a3810c8a7193ba29a71eee3cacd5e870a80ec30fd9f4a052631fe747 , build time : Tue, 25 May 2021 02:51:50 UTC
  
linux-tools-5.10.35-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
a7b851770f8d84919d3dbe4bfae520d5f26b8d82679d9a7f22572098affed78d , build time : Tue, 25 May 2021 02:51:50 UTC
  
linux-python3-perf-5.10.35-1.ph4.aarch64.rpm | size : 172K , sha256 : 
255520db7ce011eff95334a0942808d0ebb10061b7b354153a8038dac3cc5668 , build time : Tue, 25 May 2021 02:53:04 UTC
  
zookeeper-3.6.3-1.ph4.aarch64.rpm | size : 9.7M , sha256 : 
7bff254a5e3ea7f872c7ddecec29e9121b8b70e7a1e68601df440f7561b7c6f4 , build time : Tue, 25 May 2021 02:52:52 UTC
  
linux-rt-5.10.35-1.ph4.x86_64.rpm | size : 28M , sha256 : 
521d6642f431e47ebff93b0d533805cf624ff10ae5837f694c90cb864f67bf86 , build time : Tue, 25 May 2021 04:32:47 UTC
  
linux-rt-docs-5.10.35-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
c1c37b497783c6d31a51ecc19a20850754b9afaeffe3f301eb159678c0cae7c0 , build time : Tue, 25 May 2021 02:51:57 UTC
  
linux-rt-devel-5.10.35-1.ph4.x86_64.rpm | size : 12M , sha256 : 
28987c96409c666d7c5703a997dc76efbb247459316a35d6e43d146e020e6771 , build time : Tue, 25 May 2021 02:51:57 UTC
  
linux-aws-5.10.35-1.ph4.x86_64.rpm | size : 23M , sha256 : 
86d3db70d882667f3d39b46c62c28cfc57b1e5cfc9439b1572768592e4245b53 , build time : Tue, 25 May 2021 02:51:50 UTC
  
linux-aws-docs-5.10.35-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
129984c67fe35fc07055cadb1c0b72d97036b11b203a0e09443cd29519913034 , build time : Tue, 25 May 2021 02:51:50 UTC
  
linux-aws-devel-5.10.35-1.ph4.x86_64.rpm | size : 12M , sha256 : 
3bceb40d49a7d5d1f4870edd399a462ea43547895612e63f5a46ff864bb1b7f2 , build time : Tue, 25 May 2021 02:51:50 UTC
  
linux-aws-drivers-gpu-5.10.35-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
7a445e90e4fcc3489f00a21ac19fb7d1d2b9125115132ed139f131a8d586f4b2 , build time : Tue, 25 May 2021 02:51:50 UTC
  
linux-aws-sound-5.10.35-1.ph4.x86_64.rpm | size : 252K , sha256 : 
39728be45b482d763a7081d92434bb9485c61ca1d6eeb1d9ec9597c4b1adf64a , build time : Tue, 25 May 2021 02:51:50 UTC
  
linux-aws-oprofile-5.10.35-1.ph4.x86_64.rpm | size : 40K , sha256 : 
490a973b2668e241ea2df3a7716dc220e0262b4ad80b023d41c9422fbbe586bb , build time : Tue, 25 May 2021 02:51:50 UTC
