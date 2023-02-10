



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-4.0-0126
  
Type            : Security
  
Severity        : ['Important']
  
Issue date      : 2021-11-10
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'linux-aws', 'linux-secure', 'apache-tomcat', 'linux-rt'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2021-41864](https://nvd.nist.gov/vuln/detail/CVE-2021-41864)', 
'[CVE-2020-16119](https://nvd.nist.gov/vuln/detail/CVE-2020-16119)', 
'[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)', 
'[CVE-2021-42252](https://nvd.nist.gov/vuln/detail/CVE-2021-42252)', 
'[CVE-2021-41073](https://nvd.nist.gov/vuln/detail/CVE-2021-41073)']
  
linux-aws - ['[CVE-2021-41864](https://nvd.nist.gov/vuln/detail/CVE-2021-41864)', 
'[CVE-2020-16119](https://nvd.nist.gov/vuln/detail/CVE-2020-16119)', 
'[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)', 
'[CVE-2021-42252](https://nvd.nist.gov/vuln/detail/CVE-2021-42252)', 
'[CVE-2021-41073](https://nvd.nist.gov/vuln/detail/CVE-2021-41073)']
  
linux-secure - ['[CVE-2021-41864](https://nvd.nist.gov/vuln/detail/CVE-2021-41864)', 
'[CVE-2020-16119](https://nvd.nist.gov/vuln/detail/CVE-2020-16119)', 
'[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)', 
'[CVE-2021-42252](https://nvd.nist.gov/vuln/detail/CVE-2021-42252)', 
'[CVE-2021-41073](https://nvd.nist.gov/vuln/detail/CVE-2021-41073)']
  
apache-tomcat - ['[CVE-2021-42340](https://nvd.nist.gov/vuln/detail/CVE-2021-42340)']
  
linux-rt - ['[CVE-2021-41864](https://nvd.nist.gov/vuln/detail/CVE-2021-41864)', 
'[CVE-2020-16119](https://nvd.nist.gov/vuln/detail/CVE-2020-16119)', 
'[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)', 
'[CVE-2021-42252](https://nvd.nist.gov/vuln/detail/CVE-2021-42252)', 
'[CVE-2021-41073](https://nvd.nist.gov/vuln/detail/CVE-2021-41073)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-aws', 'linux-secure', 'linux-rt'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-5.10.75-1.ph4.x86_64.rpm | size : 29M , sha256 : 4e5407f9ba429ff5e0de2813ec0841f99bea36e6f0367841cb5be6b5c43f507b 
, build time : Wed, 10 Nov 2021 04:36:39 UTC
  
linux-api-headers-5.10.75-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
1d0b1a5014146935035006e4fe484222f399949692224692bbad2d0f0daf48b6 , build time : Wed, 10 Nov 2021 02:51:32 UTC
  
linux-aws-5.10.75-1.ph4.x86_64.rpm | size : 23M , sha256 : 
a8d55410798cf35465df63eccdc09613add0d5acd9d4771fcae812be375826ea , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
bfa30415cd65440fa907a17e0578000e7da54a54ea38632c4778e2bbd550e768 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
84ad70ead61510144fe2d46d72f3fc6ffb683efbbdbfbbcc91936b0ee5fb9cdb , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
0a74f3c1df378564be6d46f9495a9264929898acadeb4fe46d0fc4234f7059bc , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 40K , sha256 : 
4bb74bc731411df58e4987ad46af5ca7a3e0eff536d7eacf999cff22178b7487 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-sound-5.10.75-1.ph4.x86_64.rpm | size : 252K , sha256 : 
5e7d210ed83490518d66ac77a389a72bd0253d974fe3ee36b5d5618a54d9547f , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d845d203544b6b4dc9cd98c447184a3650b3dc8e2ed6d1ec6617a24eec070fab , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
7fbebae497cd82745d1cd94d480324081f29ee0b91f19b2c6eeec6ea1d477dcd , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
6a923e85a1b5b926555650427b97a2992d98b4e0363387a5068e17d6e6991f92 , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-intel-sgx-5.10.75-1.ph4.x86_64.rpm | size : 52K , sha256 : 
70d448f93d1e051e983f3d03d33ad33c6db9dc358101063114a6f5ec7b46e117 , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-sound-5.10.75-1.ph4.x86_64.rpm | size : 612K , sha256 : 
b9054533926fdc83180fb789b54b47349631dceba2ceae4e9de10548f1967b8f , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-esx-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
8808780859748e9eafd6a1a64334cb1637fc06f1e3e405a67e5b681dd242d9f0 , build time : Wed, 10 Nov 2021 04:35:48 UTC
  
linux-esx-devel-5.10.75-1.ph4.x86_64.rpm | size : 11M , sha256 : 
acf27ce04b32fc2ac14d663cae2f4ec3226c88593c9224e8e0b96a9e7a0e7428 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-esx-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
edcd6d0e5477f146c82e97762485ec6de3656f1c55c3a6d7703eca9155fde50a , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 60K , sha256 : 
14eb8e61f7030933c287e03cb70680a3546636cb1117260366dcfc4b3f01d6fc , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-python3-perf-5.10.75-1.ph4.x86_64.rpm | size : 172K , sha256 : 
1d99df4f461820fcc5a39d53c35d958451233e0b4d48d1f88616eb79049e301c , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-rt-5.10.75-1.ph4.x86_64.rpm | size : 28M , sha256 : 
75fa6b3077f64d874a00f4104f8c1a7068cab2cc1d84720b2ff1399ef01b190c , build time : Wed, 10 Nov 2021 04:35:16 UTC
  
linux-rt-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
6aba34133c257ae504ebcde177cf887a0207c209475a37c258e1146a1bf4a121 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
fc0fc05c2b406bfe040ae149143f8d8db4c23079181242acedeb21d855a9cd97 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-secure-5.10.75-1.ph4.x86_64.rpm | size : 26M , sha256 : 
7589fa59b4758b302390b3a870838ddcacbfab877798bdb4aecbb7a6754b037c , build time : Wed, 10 Nov 2021 04:35:45 UTC
  
linux-secure-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d0e66e81aa3cfb0a6fb7844276a885919392c101bb7be65121df1ea1d6dcb962 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
d574aa817072597423af9e7b32c00701a24dc57591116ef054370d321ca3e935 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-tools-5.10.75-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
8115426f3015f15f9dda9589cb8ee09ad968f5fa017772508a104801bf2f65db , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-5.10.75-1.ph4.x86_64.rpm | size : 29M , sha256 : 4e5407f9ba429ff5e0de2813ec0841f99bea36e6f0367841cb5be6b5c43f507b 
, build time : Wed, 10 Nov 2021 04:36:39 UTC
  
linux-api-headers-5.10.75-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
1d0b1a5014146935035006e4fe484222f399949692224692bbad2d0f0daf48b6 , build time : Wed, 10 Nov 2021 02:51:32 UTC
  
linux-aws-5.10.75-1.ph4.x86_64.rpm | size : 23M , sha256 : 
a8d55410798cf35465df63eccdc09613add0d5acd9d4771fcae812be375826ea , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
bfa30415cd65440fa907a17e0578000e7da54a54ea38632c4778e2bbd550e768 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
84ad70ead61510144fe2d46d72f3fc6ffb683efbbdbfbbcc91936b0ee5fb9cdb , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
0a74f3c1df378564be6d46f9495a9264929898acadeb4fe46d0fc4234f7059bc , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 40K , sha256 : 
4bb74bc731411df58e4987ad46af5ca7a3e0eff536d7eacf999cff22178b7487 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-sound-5.10.75-1.ph4.x86_64.rpm | size : 252K , sha256 : 
5e7d210ed83490518d66ac77a389a72bd0253d974fe3ee36b5d5618a54d9547f , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d845d203544b6b4dc9cd98c447184a3650b3dc8e2ed6d1ec6617a24eec070fab , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
7fbebae497cd82745d1cd94d480324081f29ee0b91f19b2c6eeec6ea1d477dcd , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
6a923e85a1b5b926555650427b97a2992d98b4e0363387a5068e17d6e6991f92 , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-intel-sgx-5.10.75-1.ph4.x86_64.rpm | size : 52K , sha256 : 
70d448f93d1e051e983f3d03d33ad33c6db9dc358101063114a6f5ec7b46e117 , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-sound-5.10.75-1.ph4.x86_64.rpm | size : 612K , sha256 : 
b9054533926fdc83180fb789b54b47349631dceba2ceae4e9de10548f1967b8f , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-esx-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
8808780859748e9eafd6a1a64334cb1637fc06f1e3e405a67e5b681dd242d9f0 , build time : Wed, 10 Nov 2021 04:35:48 UTC
  
linux-esx-devel-5.10.75-1.ph4.x86_64.rpm | size : 11M , sha256 : 
acf27ce04b32fc2ac14d663cae2f4ec3226c88593c9224e8e0b96a9e7a0e7428 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-esx-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
edcd6d0e5477f146c82e97762485ec6de3656f1c55c3a6d7703eca9155fde50a , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 60K , sha256 : 
14eb8e61f7030933c287e03cb70680a3546636cb1117260366dcfc4b3f01d6fc , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-python3-perf-5.10.75-1.ph4.x86_64.rpm | size : 172K , sha256 : 
1d99df4f461820fcc5a39d53c35d958451233e0b4d48d1f88616eb79049e301c , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-rt-5.10.75-1.ph4.x86_64.rpm | size : 28M , sha256 : 
75fa6b3077f64d874a00f4104f8c1a7068cab2cc1d84720b2ff1399ef01b190c , build time : Wed, 10 Nov 2021 04:35:16 UTC
  
linux-rt-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
6aba34133c257ae504ebcde177cf887a0207c209475a37c258e1146a1bf4a121 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
fc0fc05c2b406bfe040ae149143f8d8db4c23079181242acedeb21d855a9cd97 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-secure-5.10.75-1.ph4.x86_64.rpm | size : 26M , sha256 : 
7589fa59b4758b302390b3a870838ddcacbfab877798bdb4aecbb7a6754b037c , build time : Wed, 10 Nov 2021 04:35:45 UTC
  
linux-secure-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d0e66e81aa3cfb0a6fb7844276a885919392c101bb7be65121df1ea1d6dcb962 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
d574aa817072597423af9e7b32c00701a24dc57591116ef054370d321ca3e935 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-tools-5.10.75-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
8115426f3015f15f9dda9589cb8ee09ad968f5fa017772508a104801bf2f65db , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-5.10.75-1.ph4.x86_64.rpm | size : 29M , sha256 : 4e5407f9ba429ff5e0de2813ec0841f99bea36e6f0367841cb5be6b5c43f507b 
, build time : Wed, 10 Nov 2021 04:36:39 UTC
  
linux-api-headers-5.10.75-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
1d0b1a5014146935035006e4fe484222f399949692224692bbad2d0f0daf48b6 , build time : Wed, 10 Nov 2021 02:51:32 UTC
  
linux-aws-5.10.75-1.ph4.x86_64.rpm | size : 23M , sha256 : 
a8d55410798cf35465df63eccdc09613add0d5acd9d4771fcae812be375826ea , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
bfa30415cd65440fa907a17e0578000e7da54a54ea38632c4778e2bbd550e768 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
84ad70ead61510144fe2d46d72f3fc6ffb683efbbdbfbbcc91936b0ee5fb9cdb , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
0a74f3c1df378564be6d46f9495a9264929898acadeb4fe46d0fc4234f7059bc , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 40K , sha256 : 
4bb74bc731411df58e4987ad46af5ca7a3e0eff536d7eacf999cff22178b7487 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-sound-5.10.75-1.ph4.x86_64.rpm | size : 252K , sha256 : 
5e7d210ed83490518d66ac77a389a72bd0253d974fe3ee36b5d5618a54d9547f , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d845d203544b6b4dc9cd98c447184a3650b3dc8e2ed6d1ec6617a24eec070fab , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
7fbebae497cd82745d1cd94d480324081f29ee0b91f19b2c6eeec6ea1d477dcd , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
6a923e85a1b5b926555650427b97a2992d98b4e0363387a5068e17d6e6991f92 , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-intel-sgx-5.10.75-1.ph4.x86_64.rpm | size : 52K , sha256 : 
70d448f93d1e051e983f3d03d33ad33c6db9dc358101063114a6f5ec7b46e117 , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-sound-5.10.75-1.ph4.x86_64.rpm | size : 612K , sha256 : 
b9054533926fdc83180fb789b54b47349631dceba2ceae4e9de10548f1967b8f , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-esx-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
8808780859748e9eafd6a1a64334cb1637fc06f1e3e405a67e5b681dd242d9f0 , build time : Wed, 10 Nov 2021 04:35:48 UTC
  
linux-esx-devel-5.10.75-1.ph4.x86_64.rpm | size : 11M , sha256 : 
acf27ce04b32fc2ac14d663cae2f4ec3226c88593c9224e8e0b96a9e7a0e7428 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-esx-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
edcd6d0e5477f146c82e97762485ec6de3656f1c55c3a6d7703eca9155fde50a , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 60K , sha256 : 
14eb8e61f7030933c287e03cb70680a3546636cb1117260366dcfc4b3f01d6fc , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-python3-perf-5.10.75-1.ph4.x86_64.rpm | size : 172K , sha256 : 
1d99df4f461820fcc5a39d53c35d958451233e0b4d48d1f88616eb79049e301c , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-rt-5.10.75-1.ph4.x86_64.rpm | size : 28M , sha256 : 
75fa6b3077f64d874a00f4104f8c1a7068cab2cc1d84720b2ff1399ef01b190c , build time : Wed, 10 Nov 2021 04:35:16 UTC
  
linux-rt-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
6aba34133c257ae504ebcde177cf887a0207c209475a37c258e1146a1bf4a121 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
fc0fc05c2b406bfe040ae149143f8d8db4c23079181242acedeb21d855a9cd97 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-secure-5.10.75-1.ph4.x86_64.rpm | size : 26M , sha256 : 
7589fa59b4758b302390b3a870838ddcacbfab877798bdb4aecbb7a6754b037c , build time : Wed, 10 Nov 2021 04:35:45 UTC
  
linux-secure-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d0e66e81aa3cfb0a6fb7844276a885919392c101bb7be65121df1ea1d6dcb962 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
d574aa817072597423af9e7b32c00701a24dc57591116ef054370d321ca3e935 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-tools-5.10.75-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
8115426f3015f15f9dda9589cb8ee09ad968f5fa017772508a104801bf2f65db , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-5.10.75-1.ph4.x86_64.rpm | size : 29M , sha256 : 4e5407f9ba429ff5e0de2813ec0841f99bea36e6f0367841cb5be6b5c43f507b 
, build time : Wed, 10 Nov 2021 04:36:39 UTC
  
linux-api-headers-5.10.75-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
1d0b1a5014146935035006e4fe484222f399949692224692bbad2d0f0daf48b6 , build time : Wed, 10 Nov 2021 02:51:32 UTC
  
linux-aws-5.10.75-1.ph4.x86_64.rpm | size : 23M , sha256 : 
a8d55410798cf35465df63eccdc09613add0d5acd9d4771fcae812be375826ea , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
bfa30415cd65440fa907a17e0578000e7da54a54ea38632c4778e2bbd550e768 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
84ad70ead61510144fe2d46d72f3fc6ffb683efbbdbfbbcc91936b0ee5fb9cdb , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
0a74f3c1df378564be6d46f9495a9264929898acadeb4fe46d0fc4234f7059bc , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 40K , sha256 : 
4bb74bc731411df58e4987ad46af5ca7a3e0eff536d7eacf999cff22178b7487 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-sound-5.10.75-1.ph4.x86_64.rpm | size : 252K , sha256 : 
5e7d210ed83490518d66ac77a389a72bd0253d974fe3ee36b5d5618a54d9547f , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d845d203544b6b4dc9cd98c447184a3650b3dc8e2ed6d1ec6617a24eec070fab , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
7fbebae497cd82745d1cd94d480324081f29ee0b91f19b2c6eeec6ea1d477dcd , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
6a923e85a1b5b926555650427b97a2992d98b4e0363387a5068e17d6e6991f92 , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-intel-sgx-5.10.75-1.ph4.x86_64.rpm | size : 52K , sha256 : 
70d448f93d1e051e983f3d03d33ad33c6db9dc358101063114a6f5ec7b46e117 , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-sound-5.10.75-1.ph4.x86_64.rpm | size : 612K , sha256 : 
b9054533926fdc83180fb789b54b47349631dceba2ceae4e9de10548f1967b8f , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-esx-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
8808780859748e9eafd6a1a64334cb1637fc06f1e3e405a67e5b681dd242d9f0 , build time : Wed, 10 Nov 2021 04:35:48 UTC
  
linux-esx-devel-5.10.75-1.ph4.x86_64.rpm | size : 11M , sha256 : 
acf27ce04b32fc2ac14d663cae2f4ec3226c88593c9224e8e0b96a9e7a0e7428 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-esx-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
edcd6d0e5477f146c82e97762485ec6de3656f1c55c3a6d7703eca9155fde50a , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 60K , sha256 : 
14eb8e61f7030933c287e03cb70680a3546636cb1117260366dcfc4b3f01d6fc , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-python3-perf-5.10.75-1.ph4.x86_64.rpm | size : 172K , sha256 : 
1d99df4f461820fcc5a39d53c35d958451233e0b4d48d1f88616eb79049e301c , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-rt-5.10.75-1.ph4.x86_64.rpm | size : 28M , sha256 : 
75fa6b3077f64d874a00f4104f8c1a7068cab2cc1d84720b2ff1399ef01b190c , build time : Wed, 10 Nov 2021 04:35:16 UTC
  
linux-rt-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
6aba34133c257ae504ebcde177cf887a0207c209475a37c258e1146a1bf4a121 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
fc0fc05c2b406bfe040ae149143f8d8db4c23079181242acedeb21d855a9cd97 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-secure-5.10.75-1.ph4.x86_64.rpm | size : 26M , sha256 : 
7589fa59b4758b302390b3a870838ddcacbfab877798bdb4aecbb7a6754b037c , build time : Wed, 10 Nov 2021 04:35:45 UTC
  
linux-secure-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d0e66e81aa3cfb0a6fb7844276a885919392c101bb7be65121df1ea1d6dcb962 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
d574aa817072597423af9e7b32c00701a24dc57591116ef054370d321ca3e935 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-tools-5.10.75-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
8115426f3015f15f9dda9589cb8ee09ad968f5fa017772508a104801bf2f65db , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-5.10.75-1.ph4.x86_64.rpm | size : 29M , sha256 : 4e5407f9ba429ff5e0de2813ec0841f99bea36e6f0367841cb5be6b5c43f507b 
, build time : Wed, 10 Nov 2021 04:36:39 UTC
  
linux-api-headers-5.10.75-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
1d0b1a5014146935035006e4fe484222f399949692224692bbad2d0f0daf48b6 , build time : Wed, 10 Nov 2021 02:51:32 UTC
  
linux-aws-5.10.75-1.ph4.x86_64.rpm | size : 23M , sha256 : 
a8d55410798cf35465df63eccdc09613add0d5acd9d4771fcae812be375826ea , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
bfa30415cd65440fa907a17e0578000e7da54a54ea38632c4778e2bbd550e768 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
84ad70ead61510144fe2d46d72f3fc6ffb683efbbdbfbbcc91936b0ee5fb9cdb , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
0a74f3c1df378564be6d46f9495a9264929898acadeb4fe46d0fc4234f7059bc , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 40K , sha256 : 
4bb74bc731411df58e4987ad46af5ca7a3e0eff536d7eacf999cff22178b7487 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-sound-5.10.75-1.ph4.x86_64.rpm | size : 252K , sha256 : 
5e7d210ed83490518d66ac77a389a72bd0253d974fe3ee36b5d5618a54d9547f , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d845d203544b6b4dc9cd98c447184a3650b3dc8e2ed6d1ec6617a24eec070fab , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
7fbebae497cd82745d1cd94d480324081f29ee0b91f19b2c6eeec6ea1d477dcd , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
6a923e85a1b5b926555650427b97a2992d98b4e0363387a5068e17d6e6991f92 , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-intel-sgx-5.10.75-1.ph4.x86_64.rpm | size : 52K , sha256 : 
70d448f93d1e051e983f3d03d33ad33c6db9dc358101063114a6f5ec7b46e117 , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-drivers-sound-5.10.75-1.ph4.x86_64.rpm | size : 612K , sha256 : 
b9054533926fdc83180fb789b54b47349631dceba2ceae4e9de10548f1967b8f , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-esx-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
8808780859748e9eafd6a1a64334cb1637fc06f1e3e405a67e5b681dd242d9f0 , build time : Wed, 10 Nov 2021 04:35:48 UTC
  
linux-esx-devel-5.10.75-1.ph4.x86_64.rpm | size : 11M , sha256 : 
acf27ce04b32fc2ac14d663cae2f4ec3226c88593c9224e8e0b96a9e7a0e7428 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-esx-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
edcd6d0e5477f146c82e97762485ec6de3656f1c55c3a6d7703eca9155fde50a , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 60K , sha256 : 
14eb8e61f7030933c287e03cb70680a3546636cb1117260366dcfc4b3f01d6fc , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-python3-perf-5.10.75-1.ph4.x86_64.rpm | size : 172K , sha256 : 
1d99df4f461820fcc5a39d53c35d958451233e0b4d48d1f88616eb79049e301c , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-rt-5.10.75-1.ph4.x86_64.rpm | size : 28M , sha256 : 
75fa6b3077f64d874a00f4104f8c1a7068cab2cc1d84720b2ff1399ef01b190c , build time : Wed, 10 Nov 2021 04:35:16 UTC
  
linux-rt-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
6aba34133c257ae504ebcde177cf887a0207c209475a37c258e1146a1bf4a121 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
fc0fc05c2b406bfe040ae149143f8d8db4c23079181242acedeb21d855a9cd97 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-secure-5.10.75-1.ph4.x86_64.rpm | size : 26M , sha256 : 
7589fa59b4758b302390b3a870838ddcacbfab877798bdb4aecbb7a6754b037c , build time : Wed, 10 Nov 2021 04:35:45 UTC
  
linux-secure-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d0e66e81aa3cfb0a6fb7844276a885919392c101bb7be65121df1ea1d6dcb962 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
d574aa817072597423af9e7b32c00701a24dc57591116ef054370d321ca3e935 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-tools-5.10.75-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
8115426f3015f15f9dda9589cb8ee09ad968f5fa017772508a104801bf2f65db , build time : Wed, 10 Nov 2021 02:53:50 UTC
  
linux-aws-5.10.75-1.ph4.x86_64.rpm | size : 23M , sha256 : 
a8d55410798cf35465df63eccdc09613add0d5acd9d4771fcae812be375826ea , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
bfa30415cd65440fa907a17e0578000e7da54a54ea38632c4778e2bbd550e768 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
84ad70ead61510144fe2d46d72f3fc6ffb683efbbdbfbbcc91936b0ee5fb9cdb , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
0a74f3c1df378564be6d46f9495a9264929898acadeb4fe46d0fc4234f7059bc , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 40K , sha256 : 
4bb74bc731411df58e4987ad46af5ca7a3e0eff536d7eacf999cff22178b7487 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-sound-5.10.75-1.ph4.x86_64.rpm | size : 252K , sha256 : 
5e7d210ed83490518d66ac77a389a72bd0253d974fe3ee36b5d5618a54d9547f , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-5.10.75-1.ph4.x86_64.rpm | size : 23M , sha256 : 
a8d55410798cf35465df63eccdc09613add0d5acd9d4771fcae812be375826ea , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
bfa30415cd65440fa907a17e0578000e7da54a54ea38632c4778e2bbd550e768 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
84ad70ead61510144fe2d46d72f3fc6ffb683efbbdbfbbcc91936b0ee5fb9cdb , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
0a74f3c1df378564be6d46f9495a9264929898acadeb4fe46d0fc4234f7059bc , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 40K , sha256 : 
4bb74bc731411df58e4987ad46af5ca7a3e0eff536d7eacf999cff22178b7487 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-sound-5.10.75-1.ph4.x86_64.rpm | size : 252K , sha256 : 
5e7d210ed83490518d66ac77a389a72bd0253d974fe3ee36b5d5618a54d9547f , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-5.10.75-1.ph4.x86_64.rpm | size : 23M , sha256 : 
a8d55410798cf35465df63eccdc09613add0d5acd9d4771fcae812be375826ea , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
bfa30415cd65440fa907a17e0578000e7da54a54ea38632c4778e2bbd550e768 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
84ad70ead61510144fe2d46d72f3fc6ffb683efbbdbfbbcc91936b0ee5fb9cdb , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
0a74f3c1df378564be6d46f9495a9264929898acadeb4fe46d0fc4234f7059bc , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 40K , sha256 : 
4bb74bc731411df58e4987ad46af5ca7a3e0eff536d7eacf999cff22178b7487 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-sound-5.10.75-1.ph4.x86_64.rpm | size : 252K , sha256 : 
5e7d210ed83490518d66ac77a389a72bd0253d974fe3ee36b5d5618a54d9547f , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-5.10.75-1.ph4.x86_64.rpm | size : 23M , sha256 : 
a8d55410798cf35465df63eccdc09613add0d5acd9d4771fcae812be375826ea , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
bfa30415cd65440fa907a17e0578000e7da54a54ea38632c4778e2bbd550e768 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
84ad70ead61510144fe2d46d72f3fc6ffb683efbbdbfbbcc91936b0ee5fb9cdb , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
0a74f3c1df378564be6d46f9495a9264929898acadeb4fe46d0fc4234f7059bc , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 40K , sha256 : 
4bb74bc731411df58e4987ad46af5ca7a3e0eff536d7eacf999cff22178b7487 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-sound-5.10.75-1.ph4.x86_64.rpm | size : 252K , sha256 : 
5e7d210ed83490518d66ac77a389a72bd0253d974fe3ee36b5d5618a54d9547f , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-5.10.75-1.ph4.x86_64.rpm | size : 23M , sha256 : 
a8d55410798cf35465df63eccdc09613add0d5acd9d4771fcae812be375826ea , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
bfa30415cd65440fa907a17e0578000e7da54a54ea38632c4778e2bbd550e768 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
84ad70ead61510144fe2d46d72f3fc6ffb683efbbdbfbbcc91936b0ee5fb9cdb , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-drivers-gpu-5.10.75-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
0a74f3c1df378564be6d46f9495a9264929898acadeb4fe46d0fc4234f7059bc , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-oprofile-5.10.75-1.ph4.x86_64.rpm | size : 40K , sha256 : 
4bb74bc731411df58e4987ad46af5ca7a3e0eff536d7eacf999cff22178b7487 , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-aws-sound-5.10.75-1.ph4.x86_64.rpm | size : 252K , sha256 : 
5e7d210ed83490518d66ac77a389a72bd0253d974fe3ee36b5d5618a54d9547f , build time : Wed, 10 Nov 2021 02:53:35 UTC
  
linux-secure-5.10.75-1.ph4.x86_64.rpm | size : 26M , sha256 : 
7589fa59b4758b302390b3a870838ddcacbfab877798bdb4aecbb7a6754b037c , build time : Wed, 10 Nov 2021 04:35:45 UTC
  
linux-secure-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d0e66e81aa3cfb0a6fb7844276a885919392c101bb7be65121df1ea1d6dcb962 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
d574aa817072597423af9e7b32c00701a24dc57591116ef054370d321ca3e935 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-5.10.75-1.ph4.x86_64.rpm | size : 26M , sha256 : 
7589fa59b4758b302390b3a870838ddcacbfab877798bdb4aecbb7a6754b037c , build time : Wed, 10 Nov 2021 04:35:45 UTC
  
linux-secure-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d0e66e81aa3cfb0a6fb7844276a885919392c101bb7be65121df1ea1d6dcb962 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
d574aa817072597423af9e7b32c00701a24dc57591116ef054370d321ca3e935 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-5.10.75-1.ph4.x86_64.rpm | size : 26M , sha256 : 
7589fa59b4758b302390b3a870838ddcacbfab877798bdb4aecbb7a6754b037c , build time : Wed, 10 Nov 2021 04:35:45 UTC
  
linux-secure-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d0e66e81aa3cfb0a6fb7844276a885919392c101bb7be65121df1ea1d6dcb962 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
d574aa817072597423af9e7b32c00701a24dc57591116ef054370d321ca3e935 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-5.10.75-1.ph4.x86_64.rpm | size : 26M , sha256 : 
7589fa59b4758b302390b3a870838ddcacbfab877798bdb4aecbb7a6754b037c , build time : Wed, 10 Nov 2021 04:35:45 UTC
  
linux-secure-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d0e66e81aa3cfb0a6fb7844276a885919392c101bb7be65121df1ea1d6dcb962 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
d574aa817072597423af9e7b32c00701a24dc57591116ef054370d321ca3e935 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-5.10.75-1.ph4.x86_64.rpm | size : 26M , sha256 : 
7589fa59b4758b302390b3a870838ddcacbfab877798bdb4aecbb7a6754b037c , build time : Wed, 10 Nov 2021 04:35:45 UTC
  
linux-secure-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
d0e66e81aa3cfb0a6fb7844276a885919392c101bb7be65121df1ea1d6dcb962 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
linux-secure-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
d574aa817072597423af9e7b32c00701a24dc57591116ef054370d321ca3e935 , build time : Wed, 10 Nov 2021 02:53:22 UTC
  
apache-tomcat-8.5.72-1.ph4.noarch.rpm | size : 8.0M , sha256 : 
1705cc2d91247e23440df8d2562c2b8403e54eeb36c6bfb0c3fe3adad699cb24 , build time : Wed, 10 Nov 2021 02:53:16 UTC
  
linux-rt-5.10.75-1.ph4.x86_64.rpm | size : 28M , sha256 : 
75fa6b3077f64d874a00f4104f8c1a7068cab2cc1d84720b2ff1399ef01b190c , build time : Wed, 10 Nov 2021 04:35:16 UTC
  
linux-rt-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
6aba34133c257ae504ebcde177cf887a0207c209475a37c258e1146a1bf4a121 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
fc0fc05c2b406bfe040ae149143f8d8db4c23079181242acedeb21d855a9cd97 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-5.10.75-1.ph4.x86_64.rpm | size : 28M , sha256 : 
75fa6b3077f64d874a00f4104f8c1a7068cab2cc1d84720b2ff1399ef01b190c , build time : Wed, 10 Nov 2021 04:35:16 UTC
  
linux-rt-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
6aba34133c257ae504ebcde177cf887a0207c209475a37c258e1146a1bf4a121 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
fc0fc05c2b406bfe040ae149143f8d8db4c23079181242acedeb21d855a9cd97 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-5.10.75-1.ph4.x86_64.rpm | size : 28M , sha256 : 
75fa6b3077f64d874a00f4104f8c1a7068cab2cc1d84720b2ff1399ef01b190c , build time : Wed, 10 Nov 2021 04:35:16 UTC
  
linux-rt-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
6aba34133c257ae504ebcde177cf887a0207c209475a37c258e1146a1bf4a121 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
fc0fc05c2b406bfe040ae149143f8d8db4c23079181242acedeb21d855a9cd97 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-5.10.75-1.ph4.x86_64.rpm | size : 28M , sha256 : 
75fa6b3077f64d874a00f4104f8c1a7068cab2cc1d84720b2ff1399ef01b190c , build time : Wed, 10 Nov 2021 04:35:16 UTC
  
linux-rt-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
6aba34133c257ae504ebcde177cf887a0207c209475a37c258e1146a1bf4a121 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
fc0fc05c2b406bfe040ae149143f8d8db4c23079181242acedeb21d855a9cd97 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-5.10.75-1.ph4.x86_64.rpm | size : 28M , sha256 : 
75fa6b3077f64d874a00f4104f8c1a7068cab2cc1d84720b2ff1399ef01b190c , build time : Wed, 10 Nov 2021 04:35:16 UTC
  
linux-rt-devel-5.10.75-1.ph4.x86_64.rpm | size : 12M , sha256 : 
6aba34133c257ae504ebcde177cf887a0207c209475a37c258e1146a1bf4a121 , build time : Wed, 10 Nov 2021 02:54:08 UTC
  
linux-rt-docs-5.10.75-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
fc0fc05c2b406bfe040ae149143f8d8db4c23079181242acedeb21d855a9cd97 , build time : Wed, 10 Nov 2021 02:54:08 UTC
