



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-3.0-0336
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-12-02
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2021-20322](https://nvd.nist.gov/vuln/detail/CVE-2021-20322)']

### Moderate
  
linux-rt - ['[CVE-2021-42739](https://nvd.nist.gov/vuln/detail/CVE-2021-42739)']
  
linux-esx - ['[CVE-2021-42739](https://nvd.nist.gov/vuln/detail/CVE-2021-42739)']
  
linux - ['[CVE-2021-42739](https://nvd.nist.gov/vuln/detail/CVE-2021-42739)']
  
linux-secure - ['[CVE-2021-42739](https://nvd.nist.gov/vuln/detail/CVE-2021-42739)']
  
linux-aws - ['[CVE-2021-42739](https://nvd.nist.gov/vuln/detail/CVE-2021-42739)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-rt-4.19.217-1.ph3.x86_64.rpm | size : 22M , sha256 : 
3870da19f26654ebc2af2ac60c3f4d475c3b8793c0a8c9bce76f950b0f5b0952 , build time : Thu, 02 Dec 2021 04:15:05 UTC
  
linux-rt-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
b8ae6220f3c3924b90f086034ff014b3b84fa5742943e1c9b7560a832601b5ad , build time : Thu, 02 Dec 2021 03:16:40 UTC
  
linux-rt-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
7e6c4635da5942fd87baf6242d6aa99f6748b8932220c7743b8f3e8b6baafe83 , build time : Thu, 02 Dec 2021 03:16:40 UTC
  
linux-esx-4.19.217-1.ph3.x86_64.rpm | size : 11M , sha256 : 
f3c00fb742959ad15e0fea3e9b7a344f0656614731e084605527910f8051b923 , build time : Thu, 02 Dec 2021 04:14:31 UTC
  
linux-esx-devel-4.19.217-1.ph3.x86_64.rpm | size : 12M , sha256 : 
e9195cb67a5464d5e6bf376a2dcf27d429698cd3210645589c95eabda00e87d2 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-esx-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
b8d0e85d81e774dac90e375bbaa72de1f29a0b490c0fdac440d55a115d0e2081 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-esx-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 44K , sha256 : 
cf7a82ae8f2a3e2d0f2b0ebea2b8fcf59fdb07b99585532aa8f2dfe226983673 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-4.19.217-1.ph3.x86_64.rpm | size : 23M , sha256 : abb653577bfa19154dfb5a790a476ab6297eacc0f68faee4414cb07c00ab0847
 , build time : Thu, 02 Dec 2021 04:15:27 UTC
  
linux-api-headers-4.19.217-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
0b2e1f7570e0ab4ca228b2f04962ed7ea27fac89384b98d3c0ca52f383867579 , build time : Thu, 02 Dec 2021 02:19:57 UTC
  
linux-aws-4.19.217-1.ph3.x86_64.rpm | size : 17M , sha256 : 
e381dc6560f393f46248e9f1e3eae6a1e17a8fa68ec299d533c74662c9bf9064 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-devel-4.19.217-1.ph3.x86_64.rpm | size : 17M , sha256 : 
dd4c9673ba89d9733f030efc27926df60c409d5d87a2b6ab68e8b48f9a29d505 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
a14b7c0549c83a9f7a9a4c194bd44e54937712062090a3a1fb51818914b22819 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-drivers-gpu-4.19.217-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
5334b333adc20c36d17f5c23778179868a2d4c7d14ffae46324dc9260c59f4ef , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 24K , sha256 : 
a9f1a3d2bdc14f2f254147e7b5ebb74fa6073a0b389f1cfd30131f4527b9accf , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-oprofile-4.19.217-1.ph3.x86_64.rpm | size : 40K , sha256 : 
08dd41875dec6acf33085847b4d4ff40b8dd159aef0597bd4b8e9ef6980cc757 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-sound-4.19.217-1.ph3.x86_64.rpm | size : 248K , sha256 : 
0a8f7b6be96d5566acb6eb427120e8a542b0d85337d948d9fbb41af790c0dab4 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
66eb22c4cab435cc2099ab8218f115e2f3d8d50144e13f2250cef8e587cfcdf5 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
4900ccf474df3ae047263d41575e111e14da651750ca050d57a051f2cb9ef9ea , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-drivers-gpu-4.19.217-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
466c62906337bc3d24ced418437e7d9df089e8750ff65b005e6b9a7c4097138b , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-drivers-intel-sgx-4.19.217-1.ph3.x86_64.rpm | size : 52K , sha256 : 
2a7c0b2487d3b94878e439eff587d8f77ec43664b6c2e0fe7ebfefe0930dc406 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-drivers-sound-4.19.217-1.ph3.x86_64.rpm | size : 548K , sha256 : 
3f32dacf100bd727e406b635fae96bf7d9785a89ee295393c689d272cd1b221d , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-esx-4.19.217-1.ph3.x86_64.rpm | size : 11M , sha256 : 
f3c00fb742959ad15e0fea3e9b7a344f0656614731e084605527910f8051b923 , build time : Thu, 02 Dec 2021 04:14:31 UTC
  
linux-esx-devel-4.19.217-1.ph3.x86_64.rpm | size : 12M , sha256 : 
e9195cb67a5464d5e6bf376a2dcf27d429698cd3210645589c95eabda00e87d2 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-esx-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
b8d0e85d81e774dac90e375bbaa72de1f29a0b490c0fdac440d55a115d0e2081 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-esx-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 44K , sha256 : 
cf7a82ae8f2a3e2d0f2b0ebea2b8fcf59fdb07b99585532aa8f2dfe226983673 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 44K , sha256 : 
cabeaf91a24a9b9280efb8f3332a3ab78c71fc68e4dbc73ef4c072b71a562413 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-oprofile-4.19.217-1.ph3.x86_64.rpm | size : 60K , sha256 : 
def4e5a4dd17bf72ef0eaa93b4c473ba105accbb5a230e9d573c7c94c449a628 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-python3-perf-4.19.217-1.ph3.x86_64.rpm | size : 164K , sha256 : 
603d96a1591e192b3153b182a847e83604d5a42b917f0fb8e9ca75487b7bd5a4 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-rt-4.19.217-1.ph3.x86_64.rpm | size : 22M , sha256 : 
3870da19f26654ebc2af2ac60c3f4d475c3b8793c0a8c9bce76f950b0f5b0952 , build time : Thu, 02 Dec 2021 04:15:05 UTC
  
linux-rt-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
b8ae6220f3c3924b90f086034ff014b3b84fa5742943e1c9b7560a832601b5ad , build time : Thu, 02 Dec 2021 03:16:40 UTC
  
linux-rt-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
7e6c4635da5942fd87baf6242d6aa99f6748b8932220c7743b8f3e8b6baafe83 , build time : Thu, 02 Dec 2021 03:16:40 UTC
  
linux-secure-4.19.217-1.ph3.x86_64.rpm | size : 24M , sha256 : 
d0347a604574193ddbcbd24ccbfa2cc743701e94d374fd992def5d6ed9af58c5 , build time : Thu, 02 Dec 2021 04:15:28 UTC
  
linux-secure-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
fd0294b3b81977a89bd815c0aa9b7d0f79be648e0c3bf72c2f23d6e84043189a , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
571ade2024a7df33734c1b327105a9de6c06647972a1b6162bffbaa90e5807df , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 32K , sha256 : 
825599a6bdc99f9efa4e3cf9177b11b8a2a17f8e68a0f29ba72d8bacd8966641 , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-lkcm-4.19.217-1.ph3.x86_64.rpm | size : 32K , sha256 : 
282be8e9ee7a03ad570f14f7acf196aa51c22d57493792971a8c97dc780efcb9 , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-tools-4.19.217-1.ph3.x86_64.rpm | size : 11M , sha256 : 
11fd1a04d718d707fc7340a6c48000db957703ff26ba78fa891c9bedb79a1bea , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-4.19.217-1.ph3.x86_64.rpm | size : 23M , sha256 : abb653577bfa19154dfb5a790a476ab6297eacc0f68faee4414cb07c00ab0847
 , build time : Thu, 02 Dec 2021 04:15:27 UTC
  
linux-api-headers-4.19.217-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
0b2e1f7570e0ab4ca228b2f04962ed7ea27fac89384b98d3c0ca52f383867579 , build time : Thu, 02 Dec 2021 02:19:57 UTC
  
linux-aws-4.19.217-1.ph3.x86_64.rpm | size : 17M , sha256 : 
e381dc6560f393f46248e9f1e3eae6a1e17a8fa68ec299d533c74662c9bf9064 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-devel-4.19.217-1.ph3.x86_64.rpm | size : 17M , sha256 : 
dd4c9673ba89d9733f030efc27926df60c409d5d87a2b6ab68e8b48f9a29d505 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
a14b7c0549c83a9f7a9a4c194bd44e54937712062090a3a1fb51818914b22819 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-drivers-gpu-4.19.217-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
5334b333adc20c36d17f5c23778179868a2d4c7d14ffae46324dc9260c59f4ef , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 24K , sha256 : 
a9f1a3d2bdc14f2f254147e7b5ebb74fa6073a0b389f1cfd30131f4527b9accf , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-oprofile-4.19.217-1.ph3.x86_64.rpm | size : 40K , sha256 : 
08dd41875dec6acf33085847b4d4ff40b8dd159aef0597bd4b8e9ef6980cc757 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-sound-4.19.217-1.ph3.x86_64.rpm | size : 248K , sha256 : 
0a8f7b6be96d5566acb6eb427120e8a542b0d85337d948d9fbb41af790c0dab4 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
66eb22c4cab435cc2099ab8218f115e2f3d8d50144e13f2250cef8e587cfcdf5 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
4900ccf474df3ae047263d41575e111e14da651750ca050d57a051f2cb9ef9ea , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-drivers-gpu-4.19.217-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
466c62906337bc3d24ced418437e7d9df089e8750ff65b005e6b9a7c4097138b , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-drivers-intel-sgx-4.19.217-1.ph3.x86_64.rpm | size : 52K , sha256 : 
2a7c0b2487d3b94878e439eff587d8f77ec43664b6c2e0fe7ebfefe0930dc406 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-drivers-sound-4.19.217-1.ph3.x86_64.rpm | size : 548K , sha256 : 
3f32dacf100bd727e406b635fae96bf7d9785a89ee295393c689d272cd1b221d , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-esx-4.19.217-1.ph3.x86_64.rpm | size : 11M , sha256 : 
f3c00fb742959ad15e0fea3e9b7a344f0656614731e084605527910f8051b923 , build time : Thu, 02 Dec 2021 04:14:31 UTC
  
linux-esx-devel-4.19.217-1.ph3.x86_64.rpm | size : 12M , sha256 : 
e9195cb67a5464d5e6bf376a2dcf27d429698cd3210645589c95eabda00e87d2 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-esx-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
b8d0e85d81e774dac90e375bbaa72de1f29a0b490c0fdac440d55a115d0e2081 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-esx-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 44K , sha256 : 
cf7a82ae8f2a3e2d0f2b0ebea2b8fcf59fdb07b99585532aa8f2dfe226983673 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 44K , sha256 : 
cabeaf91a24a9b9280efb8f3332a3ab78c71fc68e4dbc73ef4c072b71a562413 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-oprofile-4.19.217-1.ph3.x86_64.rpm | size : 60K , sha256 : 
def4e5a4dd17bf72ef0eaa93b4c473ba105accbb5a230e9d573c7c94c449a628 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-python3-perf-4.19.217-1.ph3.x86_64.rpm | size : 164K , sha256 : 
603d96a1591e192b3153b182a847e83604d5a42b917f0fb8e9ca75487b7bd5a4 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-rt-4.19.217-1.ph3.x86_64.rpm | size : 22M , sha256 : 
3870da19f26654ebc2af2ac60c3f4d475c3b8793c0a8c9bce76f950b0f5b0952 , build time : Thu, 02 Dec 2021 04:15:05 UTC
  
linux-rt-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
b8ae6220f3c3924b90f086034ff014b3b84fa5742943e1c9b7560a832601b5ad , build time : Thu, 02 Dec 2021 03:16:40 UTC
  
linux-rt-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
7e6c4635da5942fd87baf6242d6aa99f6748b8932220c7743b8f3e8b6baafe83 , build time : Thu, 02 Dec 2021 03:16:40 UTC
  
linux-secure-4.19.217-1.ph3.x86_64.rpm | size : 24M , sha256 : 
d0347a604574193ddbcbd24ccbfa2cc743701e94d374fd992def5d6ed9af58c5 , build time : Thu, 02 Dec 2021 04:15:28 UTC
  
linux-secure-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
fd0294b3b81977a89bd815c0aa9b7d0f79be648e0c3bf72c2f23d6e84043189a , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
571ade2024a7df33734c1b327105a9de6c06647972a1b6162bffbaa90e5807df , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 32K , sha256 : 
825599a6bdc99f9efa4e3cf9177b11b8a2a17f8e68a0f29ba72d8bacd8966641 , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-lkcm-4.19.217-1.ph3.x86_64.rpm | size : 32K , sha256 : 
282be8e9ee7a03ad570f14f7acf196aa51c22d57493792971a8c97dc780efcb9 , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-tools-4.19.217-1.ph3.x86_64.rpm | size : 11M , sha256 : 
11fd1a04d718d707fc7340a6c48000db957703ff26ba78fa891c9bedb79a1bea , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-4.19.217-1.ph3.x86_64.rpm | size : 23M , sha256 : abb653577bfa19154dfb5a790a476ab6297eacc0f68faee4414cb07c00ab0847
 , build time : Thu, 02 Dec 2021 04:15:27 UTC
  
linux-api-headers-4.19.217-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
0b2e1f7570e0ab4ca228b2f04962ed7ea27fac89384b98d3c0ca52f383867579 , build time : Thu, 02 Dec 2021 02:19:57 UTC
  
linux-aws-4.19.217-1.ph3.x86_64.rpm | size : 17M , sha256 : 
e381dc6560f393f46248e9f1e3eae6a1e17a8fa68ec299d533c74662c9bf9064 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-devel-4.19.217-1.ph3.x86_64.rpm | size : 17M , sha256 : 
dd4c9673ba89d9733f030efc27926df60c409d5d87a2b6ab68e8b48f9a29d505 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
a14b7c0549c83a9f7a9a4c194bd44e54937712062090a3a1fb51818914b22819 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-drivers-gpu-4.19.217-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
5334b333adc20c36d17f5c23778179868a2d4c7d14ffae46324dc9260c59f4ef , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 24K , sha256 : 
a9f1a3d2bdc14f2f254147e7b5ebb74fa6073a0b389f1cfd30131f4527b9accf , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-oprofile-4.19.217-1.ph3.x86_64.rpm | size : 40K , sha256 : 
08dd41875dec6acf33085847b4d4ff40b8dd159aef0597bd4b8e9ef6980cc757 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-sound-4.19.217-1.ph3.x86_64.rpm | size : 248K , sha256 : 
0a8f7b6be96d5566acb6eb427120e8a542b0d85337d948d9fbb41af790c0dab4 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
66eb22c4cab435cc2099ab8218f115e2f3d8d50144e13f2250cef8e587cfcdf5 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
4900ccf474df3ae047263d41575e111e14da651750ca050d57a051f2cb9ef9ea , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-drivers-gpu-4.19.217-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
466c62906337bc3d24ced418437e7d9df089e8750ff65b005e6b9a7c4097138b , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-drivers-intel-sgx-4.19.217-1.ph3.x86_64.rpm | size : 52K , sha256 : 
2a7c0b2487d3b94878e439eff587d8f77ec43664b6c2e0fe7ebfefe0930dc406 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-drivers-sound-4.19.217-1.ph3.x86_64.rpm | size : 548K , sha256 : 
3f32dacf100bd727e406b635fae96bf7d9785a89ee295393c689d272cd1b221d , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-esx-4.19.217-1.ph3.x86_64.rpm | size : 11M , sha256 : 
f3c00fb742959ad15e0fea3e9b7a344f0656614731e084605527910f8051b923 , build time : Thu, 02 Dec 2021 04:14:31 UTC
  
linux-esx-devel-4.19.217-1.ph3.x86_64.rpm | size : 12M , sha256 : 
e9195cb67a5464d5e6bf376a2dcf27d429698cd3210645589c95eabda00e87d2 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-esx-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
b8d0e85d81e774dac90e375bbaa72de1f29a0b490c0fdac440d55a115d0e2081 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-esx-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 44K , sha256 : 
cf7a82ae8f2a3e2d0f2b0ebea2b8fcf59fdb07b99585532aa8f2dfe226983673 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 44K , sha256 : 
cabeaf91a24a9b9280efb8f3332a3ab78c71fc68e4dbc73ef4c072b71a562413 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-oprofile-4.19.217-1.ph3.x86_64.rpm | size : 60K , sha256 : 
def4e5a4dd17bf72ef0eaa93b4c473ba105accbb5a230e9d573c7c94c449a628 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-python3-perf-4.19.217-1.ph3.x86_64.rpm | size : 164K , sha256 : 
603d96a1591e192b3153b182a847e83604d5a42b917f0fb8e9ca75487b7bd5a4 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-rt-4.19.217-1.ph3.x86_64.rpm | size : 22M , sha256 : 
3870da19f26654ebc2af2ac60c3f4d475c3b8793c0a8c9bce76f950b0f5b0952 , build time : Thu, 02 Dec 2021 04:15:05 UTC
  
linux-rt-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
b8ae6220f3c3924b90f086034ff014b3b84fa5742943e1c9b7560a832601b5ad , build time : Thu, 02 Dec 2021 03:16:40 UTC
  
linux-rt-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
7e6c4635da5942fd87baf6242d6aa99f6748b8932220c7743b8f3e8b6baafe83 , build time : Thu, 02 Dec 2021 03:16:40 UTC
  
linux-secure-4.19.217-1.ph3.x86_64.rpm | size : 24M , sha256 : 
d0347a604574193ddbcbd24ccbfa2cc743701e94d374fd992def5d6ed9af58c5 , build time : Thu, 02 Dec 2021 04:15:28 UTC
  
linux-secure-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
fd0294b3b81977a89bd815c0aa9b7d0f79be648e0c3bf72c2f23d6e84043189a , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
571ade2024a7df33734c1b327105a9de6c06647972a1b6162bffbaa90e5807df , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 32K , sha256 : 
825599a6bdc99f9efa4e3cf9177b11b8a2a17f8e68a0f29ba72d8bacd8966641 , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-lkcm-4.19.217-1.ph3.x86_64.rpm | size : 32K , sha256 : 
282be8e9ee7a03ad570f14f7acf196aa51c22d57493792971a8c97dc780efcb9 , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-tools-4.19.217-1.ph3.x86_64.rpm | size : 11M , sha256 : 
11fd1a04d718d707fc7340a6c48000db957703ff26ba78fa891c9bedb79a1bea , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-4.19.217-1.ph3.x86_64.rpm | size : 23M , sha256 : abb653577bfa19154dfb5a790a476ab6297eacc0f68faee4414cb07c00ab0847
 , build time : Thu, 02 Dec 2021 04:15:27 UTC
  
linux-api-headers-4.19.217-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
0b2e1f7570e0ab4ca228b2f04962ed7ea27fac89384b98d3c0ca52f383867579 , build time : Thu, 02 Dec 2021 02:19:57 UTC
  
linux-aws-4.19.217-1.ph3.x86_64.rpm | size : 17M , sha256 : 
e381dc6560f393f46248e9f1e3eae6a1e17a8fa68ec299d533c74662c9bf9064 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-devel-4.19.217-1.ph3.x86_64.rpm | size : 17M , sha256 : 
dd4c9673ba89d9733f030efc27926df60c409d5d87a2b6ab68e8b48f9a29d505 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
a14b7c0549c83a9f7a9a4c194bd44e54937712062090a3a1fb51818914b22819 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-drivers-gpu-4.19.217-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
5334b333adc20c36d17f5c23778179868a2d4c7d14ffae46324dc9260c59f4ef , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 24K , sha256 : 
a9f1a3d2bdc14f2f254147e7b5ebb74fa6073a0b389f1cfd30131f4527b9accf , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-oprofile-4.19.217-1.ph3.x86_64.rpm | size : 40K , sha256 : 
08dd41875dec6acf33085847b4d4ff40b8dd159aef0597bd4b8e9ef6980cc757 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-sound-4.19.217-1.ph3.x86_64.rpm | size : 248K , sha256 : 
0a8f7b6be96d5566acb6eb427120e8a542b0d85337d948d9fbb41af790c0dab4 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
66eb22c4cab435cc2099ab8218f115e2f3d8d50144e13f2250cef8e587cfcdf5 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
4900ccf474df3ae047263d41575e111e14da651750ca050d57a051f2cb9ef9ea , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-drivers-gpu-4.19.217-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
466c62906337bc3d24ced418437e7d9df089e8750ff65b005e6b9a7c4097138b , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-drivers-intel-sgx-4.19.217-1.ph3.x86_64.rpm | size : 52K , sha256 : 
2a7c0b2487d3b94878e439eff587d8f77ec43664b6c2e0fe7ebfefe0930dc406 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-drivers-sound-4.19.217-1.ph3.x86_64.rpm | size : 548K , sha256 : 
3f32dacf100bd727e406b635fae96bf7d9785a89ee295393c689d272cd1b221d , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-esx-4.19.217-1.ph3.x86_64.rpm | size : 11M , sha256 : 
f3c00fb742959ad15e0fea3e9b7a344f0656614731e084605527910f8051b923 , build time : Thu, 02 Dec 2021 04:14:31 UTC
  
linux-esx-devel-4.19.217-1.ph3.x86_64.rpm | size : 12M , sha256 : 
e9195cb67a5464d5e6bf376a2dcf27d429698cd3210645589c95eabda00e87d2 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-esx-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
b8d0e85d81e774dac90e375bbaa72de1f29a0b490c0fdac440d55a115d0e2081 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-esx-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 44K , sha256 : 
cf7a82ae8f2a3e2d0f2b0ebea2b8fcf59fdb07b99585532aa8f2dfe226983673 , build time : Thu, 02 Dec 2021 03:12:44 UTC
  
linux-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 44K , sha256 : 
cabeaf91a24a9b9280efb8f3332a3ab78c71fc68e4dbc73ef4c072b71a562413 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-oprofile-4.19.217-1.ph3.x86_64.rpm | size : 60K , sha256 : 
def4e5a4dd17bf72ef0eaa93b4c473ba105accbb5a230e9d573c7c94c449a628 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-python3-perf-4.19.217-1.ph3.x86_64.rpm | size : 164K , sha256 : 
603d96a1591e192b3153b182a847e83604d5a42b917f0fb8e9ca75487b7bd5a4 , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-rt-4.19.217-1.ph3.x86_64.rpm | size : 22M , sha256 : 
3870da19f26654ebc2af2ac60c3f4d475c3b8793c0a8c9bce76f950b0f5b0952 , build time : Thu, 02 Dec 2021 04:15:05 UTC
  
linux-rt-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
b8ae6220f3c3924b90f086034ff014b3b84fa5742943e1c9b7560a832601b5ad , build time : Thu, 02 Dec 2021 03:16:40 UTC
  
linux-rt-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
7e6c4635da5942fd87baf6242d6aa99f6748b8932220c7743b8f3e8b6baafe83 , build time : Thu, 02 Dec 2021 03:16:40 UTC
  
linux-secure-4.19.217-1.ph3.x86_64.rpm | size : 24M , sha256 : 
d0347a604574193ddbcbd24ccbfa2cc743701e94d374fd992def5d6ed9af58c5 , build time : Thu, 02 Dec 2021 04:15:28 UTC
  
linux-secure-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
fd0294b3b81977a89bd815c0aa9b7d0f79be648e0c3bf72c2f23d6e84043189a , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
571ade2024a7df33734c1b327105a9de6c06647972a1b6162bffbaa90e5807df , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 32K , sha256 : 
825599a6bdc99f9efa4e3cf9177b11b8a2a17f8e68a0f29ba72d8bacd8966641 , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-lkcm-4.19.217-1.ph3.x86_64.rpm | size : 32K , sha256 : 
282be8e9ee7a03ad570f14f7acf196aa51c22d57493792971a8c97dc780efcb9 , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-tools-4.19.217-1.ph3.x86_64.rpm | size : 11M , sha256 : 
11fd1a04d718d707fc7340a6c48000db957703ff26ba78fa891c9bedb79a1bea , build time : Thu, 02 Dec 2021 03:26:46 UTC
  
linux-secure-4.19.217-1.ph3.x86_64.rpm | size : 24M , sha256 : 
d0347a604574193ddbcbd24ccbfa2cc743701e94d374fd992def5d6ed9af58c5 , build time : Thu, 02 Dec 2021 04:15:28 UTC
  
linux-secure-devel-4.19.217-1.ph3.x86_64.rpm | size : 13M , sha256 : 
fd0294b3b81977a89bd815c0aa9b7d0f79be648e0c3bf72c2f23d6e84043189a , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
571ade2024a7df33734c1b327105a9de6c06647972a1b6162bffbaa90e5807df , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 32K , sha256 : 
825599a6bdc99f9efa4e3cf9177b11b8a2a17f8e68a0f29ba72d8bacd8966641 , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-secure-lkcm-4.19.217-1.ph3.x86_64.rpm | size : 32K , sha256 : 
282be8e9ee7a03ad570f14f7acf196aa51c22d57493792971a8c97dc780efcb9 , build time : Thu, 02 Dec 2021 03:13:00 UTC
  
linux-aws-4.19.217-1.ph3.x86_64.rpm | size : 17M , sha256 : 
e381dc6560f393f46248e9f1e3eae6a1e17a8fa68ec299d533c74662c9bf9064 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-devel-4.19.217-1.ph3.x86_64.rpm | size : 17M , sha256 : 
dd4c9673ba89d9733f030efc27926df60c409d5d87a2b6ab68e8b48f9a29d505 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-docs-4.19.217-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
a14b7c0549c83a9f7a9a4c194bd44e54937712062090a3a1fb51818914b22819 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-drivers-gpu-4.19.217-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
5334b333adc20c36d17f5c23778179868a2d4c7d14ffae46324dc9260c59f4ef , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-hmacgen-4.19.217-1.ph3.x86_64.rpm | size : 24K , sha256 : 
a9f1a3d2bdc14f2f254147e7b5ebb74fa6073a0b389f1cfd30131f4527b9accf , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-oprofile-4.19.217-1.ph3.x86_64.rpm | size : 40K , sha256 : 
08dd41875dec6acf33085847b4d4ff40b8dd159aef0597bd4b8e9ef6980cc757 , build time : Thu, 02 Dec 2021 03:19:46 UTC
  
linux-aws-sound-4.19.217-1.ph3.x86_64.rpm | size : 248K , sha256 : 
0a8f7b6be96d5566acb6eb427120e8a542b0d85337d948d9fbb41af790c0dab4 , build time : Thu, 02 Dec 2021 03:19:46 UTC
