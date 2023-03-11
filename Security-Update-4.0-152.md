



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0152
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2022-02-11
  
Affected Release: 4.0

## Details
  
Updates of ['linux-esx', 'linux-secure', 'linux-aws', 'strongswan', 'linux-rt', 'linux'] packages of Photon OS have been
 released.
## Affected Packages

### Critical
  
strongswan - ['[CVE-2021-45079](https://nvd.nist.gov/vuln/detail/CVE-2021-45079)']

### Important
  
linux-esx - ['[CVE-2022-0435](https://nvd.nist.gov/vuln/detail/CVE-2022-0435)']
  
linux-secure - ['[CVE-2022-0435](https://nvd.nist.gov/vuln/detail/CVE-2022-0435)']
  
linux-aws - ['[CVE-2022-0435](https://nvd.nist.gov/vuln/detail/CVE-2022-0435)']
  
linux-rt - ['[CVE-2022-0435](https://nvd.nist.gov/vuln/detail/CVE-2022-0435)']
  
linux - ['[CVE-2022-0435](https://nvd.nist.gov/vuln/detail/CVE-2022-0435)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux-secure', 'linux-aws', 'linux-rt', 'linux'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-esx-5.10.93-5.ph4.x86_64.rpm | size : 12M , sha256 : 
35af3c5d429156021e7ff4be5a46def497b000f0c2c2e53f7212fe062bd9955d , build time : Fri, 11 Feb 2022 04:42:03 UTC
  
linux-esx-devel-5.10.93-5.ph4.x86_64.rpm | size : 11M , sha256 : 
2fa43ecc216ec713a114b5417de430c7bb44dcd2fdd9116281aec455f23f585a , build time : Fri, 11 Feb 2022 02:54:00 UTC
  
linux-esx-docs-5.10.93-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 
f2c11b2d3a78273cf84f0f986db3ac160b9441ac0d74ba05d6b5d490a506c593 , build time : Fri, 11 Feb 2022 02:54:00 UTC
  
linux-secure-5.10.93-5.ph4.x86_64.rpm | size : 26M , sha256 : 
e42d2c885f5c055e25a1da690ee13304ebb7c81910c042c7af352a615543dfed , build time : Fri, 11 Feb 2022 04:41:58 UTC
  
linux-secure-devel-5.10.93-5.ph4.x86_64.rpm | size : 12M , sha256 : 
754e94c1e00370ab49b8a938487181de60a0bd123109ddb62eabfceb16377065 , build time : Fri, 11 Feb 2022 02:53:59 UTC
  
linux-secure-docs-5.10.93-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 
ac0da4f8ce14518f87bf4eacc7fbdc8c46f1f1b8a9c887bf502f48ce000d0b65 , build time : Fri, 11 Feb 2022 02:53:59 UTC
  
linux-aws-5.10.93-5.ph4.x86_64.rpm | size : 23M , sha256 : 
f477d1d641183c07c80ea9bbe00ac133f3c78605ae0070b8d74feaf6a42855d7 , build time : Fri, 11 Feb 2022 02:55:52 UTC
  
linux-aws-devel-5.10.93-5.ph4.x86_64.rpm | size : 12M , sha256 : 
6deca940cc39524cf8351ba1c86272b08e3402622812e20eff934a408fd5e0b0 , build time : Fri, 11 Feb 2022 02:55:52 UTC
  
linux-aws-docs-5.10.93-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 
c07eb2e7c8acaa9b7121886fe9b894e78baa711d4e3d8449dd530ccaa365f2c7 , build time : Fri, 11 Feb 2022 02:55:52 UTC
  
linux-aws-drivers-gpu-5.10.93-5.ph4.x86_64.rpm | size : 2.2M , sha256 : 
b5c95b64526fd69b012ee0d14f9204ff198d8939c5d9ad744dcf771275cb6703 , build time : Fri, 11 Feb 2022 02:55:52 UTC
  
linux-aws-oprofile-5.10.93-5.ph4.x86_64.rpm | size : 40K , sha256 : 
428a8e913613f77905def8f7d20326855b399b636f1e581a4f8c334c7b449e4e , build time : Fri, 11 Feb 2022 02:55:52 UTC
  
linux-aws-sound-5.10.93-5.ph4.x86_64.rpm | size : 256K , sha256 : 
2b38cc27e4f4a05a038a0a9f5fc7acb2666d83205bccd087e7818e912c6748d3 , build time : Fri, 11 Feb 2022 02:55:52 UTC
  
strongswan-5.9.0-4.ph4.x86_64.rpm | size : 1012K , sha256 : 
2e6fb4f0981edf8e9c3d70c3334094c56d08d0575b307c0855b8ca306ac236b1 , build time : Fri, 11 Feb 2022 02:53:52 UTC
  
linux-rt-5.10.93-5.ph4.x86_64.rpm | size : 28M , sha256 : 
a33a6a6d29c42c1008cd7bcab52946cc72706668ac8c5bf05fa97ab8424705bf , build time : Fri, 11 Feb 2022 04:42:53 UTC
  
linux-rt-devel-5.10.93-5.ph4.x86_64.rpm | size : 12M , sha256 : 
09d83bce2830a3dfe1c23b0ea2dbc2a1bf852edef65b7a2b640f743b3d6155bd , build time : Fri, 11 Feb 2022 02:56:23 UTC
  
linux-rt-docs-5.10.93-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 
05eb8a65ecad0d9552526a1fc8b1616b519f145eb27065ef32a63f0ced25b23b , build time : Fri, 11 Feb 2022 02:56:23 UTC
  
linux-5.10.93-5.ph4.x86_64.rpm | size : 29M , sha256 : 1a5f140bd3f7fdae249897165a90658a17f45b36246f74d4cb1ba2cb52b8b53f 
, build time : Fri, 11 Feb 2022 04:41:37 UTC
  
linux-aws-5.10.93-5.ph4.x86_64.rpm | size : 23M , sha256 : 
f477d1d641183c07c80ea9bbe00ac133f3c78605ae0070b8d74feaf6a42855d7 , build time : Fri, 11 Feb 2022 02:55:52 UTC
  
linux-aws-devel-5.10.93-5.ph4.x86_64.rpm | size : 12M , sha256 : 
6deca940cc39524cf8351ba1c86272b08e3402622812e20eff934a408fd5e0b0 , build time : Fri, 11 Feb 2022 02:55:52 UTC
  
linux-aws-docs-5.10.93-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 
c07eb2e7c8acaa9b7121886fe9b894e78baa711d4e3d8449dd530ccaa365f2c7 , build time : Fri, 11 Feb 2022 02:55:52 UTC
  
linux-aws-drivers-gpu-5.10.93-5.ph4.x86_64.rpm | size : 2.2M , sha256 : 
b5c95b64526fd69b012ee0d14f9204ff198d8939c5d9ad744dcf771275cb6703 , build time : Fri, 11 Feb 2022 02:55:52 UTC
  
linux-aws-oprofile-5.10.93-5.ph4.x86_64.rpm | size : 40K , sha256 : 
428a8e913613f77905def8f7d20326855b399b636f1e581a4f8c334c7b449e4e , build time : Fri, 11 Feb 2022 02:55:52 UTC
  
linux-aws-sound-5.10.93-5.ph4.x86_64.rpm | size : 256K , sha256 : 
2b38cc27e4f4a05a038a0a9f5fc7acb2666d83205bccd087e7818e912c6748d3 , build time : Fri, 11 Feb 2022 02:55:52 UTC
  
linux-devel-5.10.93-5.ph4.x86_64.rpm | size : 12M , sha256 : 
420587346edd1f28c3a488fd89a3109459626ffc5a89d920cc23a60a2cf167f4 , build time : Fri, 11 Feb 2022 02:55:53 UTC
  
linux-docs-5.10.93-5.ph4.x86_64.rpm | size : 7.9M , sha256 : 
21573ec6f8df2ff351e7f491432aa62cc460964a3fb725abd55c6718658951f9 , build time : Fri, 11 Feb 2022 02:55:53 UTC
  
linux-drivers-gpu-5.10.93-5.ph4.x86_64.rpm | size : 3.5M , sha256 : 
be7546a6159cb009075be8bbff6f906dacb6ce33ebc605c2f626cb19605d5f4d , build time : Fri, 11 Feb 2022 02:55:53 UTC
  
linux-drivers-intel-sgx-5.10.93-5.ph4.x86_64.rpm | size : 56K , sha256 : 
e9137e947397a8ab0f8e2393e2711cc1b1bbc9d96b1a6040d779d4bfe4822c52 , build time : Fri, 11 Feb 2022 02:55:53 UTC
  
linux-drivers-sound-5.10.93-5.ph4.x86_64.rpm | size : 616K , sha256 : 
a450dc32d65c15b2950477af99b7d5591f5ae905d3bc20aaac849739fb0242fe , build time : Fri, 11 Feb 2022 02:55:53 UTC
  
linux-esx-5.10.93-5.ph4.x86_64.rpm | size : 12M , sha256 : 
35af3c5d429156021e7ff4be5a46def497b000f0c2c2e53f7212fe062bd9955d , build time : Fri, 11 Feb 2022 04:42:03 UTC
  
linux-esx-devel-5.10.93-5.ph4.x86_64.rpm | size : 11M , sha256 : 
2fa43ecc216ec713a114b5417de430c7bb44dcd2fdd9116281aec455f23f585a , build time : Fri, 11 Feb 2022 02:54:00 UTC
  
linux-esx-docs-5.10.93-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 
f2c11b2d3a78273cf84f0f986db3ac160b9441ac0d74ba05d6b5d490a506c593 , build time : Fri, 11 Feb 2022 02:54:00 UTC
  
linux-oprofile-5.10.93-5.ph4.x86_64.rpm | size : 60K , sha256 : 
39ee9c8151fb50ea56f320bb46839aca5cc3cd066e877fc454a492f2800d8022 , build time : Fri, 11 Feb 2022 02:55:53 UTC
  
linux-python3-perf-5.10.93-5.ph4.x86_64.rpm | size : 172K , sha256 : 
415170bf1bfd887b0a4aa91ea85966a10bec06cbef5e3cca44d2d9e77d2a3252 , build time : Fri, 11 Feb 2022 02:55:53 UTC
  
linux-rt-5.10.93-5.ph4.x86_64.rpm | size : 28M , sha256 : 
a33a6a6d29c42c1008cd7bcab52946cc72706668ac8c5bf05fa97ab8424705bf , build time : Fri, 11 Feb 2022 04:42:53 UTC
  
linux-rt-devel-5.10.93-5.ph4.x86_64.rpm | size : 12M , sha256 : 
09d83bce2830a3dfe1c23b0ea2dbc2a1bf852edef65b7a2b640f743b3d6155bd , build time : Fri, 11 Feb 2022 02:56:23 UTC
  
linux-rt-docs-5.10.93-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 
05eb8a65ecad0d9552526a1fc8b1616b519f145eb27065ef32a63f0ced25b23b , build time : Fri, 11 Feb 2022 02:56:23 UTC
  
linux-secure-5.10.93-5.ph4.x86_64.rpm | size : 26M , sha256 : 
e42d2c885f5c055e25a1da690ee13304ebb7c81910c042c7af352a615543dfed , build time : Fri, 11 Feb 2022 04:41:58 UTC
  
linux-secure-devel-5.10.93-5.ph4.x86_64.rpm | size : 12M , sha256 : 
754e94c1e00370ab49b8a938487181de60a0bd123109ddb62eabfceb16377065 , build time : Fri, 11 Feb 2022 02:53:59 UTC
  
linux-secure-docs-5.10.93-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 
ac0da4f8ce14518f87bf4eacc7fbdc8c46f1f1b8a9c887bf502f48ce000d0b65 , build time : Fri, 11 Feb 2022 02:53:59 UTC
  
linux-tools-5.10.93-5.ph4.x86_64.rpm | size : 1.7M , sha256 : 
dbd36934b2c6a33e172505f38e00f07a14fb0d7e962fe6a2dddcd6cd6538113e , build time : Fri, 11 Feb 2022 02:55:53 UTC
