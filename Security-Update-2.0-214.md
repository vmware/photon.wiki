



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0214
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-02-12
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'cloud-init', 'linux-esx', 'libvirt', 'linux'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
libvirt - ['[CVE-2019-10167](https://nvd.nist.gov/vuln/detail/CVE-2019-10167)', 
'[CVE-2019-10161](https://nvd.nist.gov/vuln/detail/CVE-2019-10161)']

### Moderate
  
linux-aws - ['[CVE-2019-16234](https://nvd.nist.gov/vuln/detail/CVE-2019-16234)']
  
linux-secure - ['[CVE-2019-16234](https://nvd.nist.gov/vuln/detail/CVE-2019-16234)']
  
cloud-init - ['[CVE-2020-8631](https://nvd.nist.gov/vuln/detail/CVE-2020-8631)', 
'[CVE-2020-8632](https://nvd.nist.gov/vuln/detail/CVE-2020-8632)']
  
linux-esx - ['[CVE-2019-16234](https://nvd.nist.gov/vuln/detail/CVE-2019-16234)']
  
linux - ['[CVE-2019-16234](https://nvd.nist.gov/vuln/detail/CVE-2019-16234)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-oprofile-4.9.210-3.ph2.x86_64.rpm | size : 36K , sha256 : 
528d7a90228036be25152fb395a905ed29893bf391b18aa6786ef79bac0ff53e , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-aws-drivers-gpu-4.9.210-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 
7784f0bad7e8898b5129db671760f8b19a262583b419a3aa0a43c0e5f95a4cf8 , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-aws-debuginfo-4.9.210-3.ph2.x86_64.rpm | size : 461M , sha256 : 
cd7aed98fa25c2140ad0547ebf556437840fac3a2c5cedd8d926d6a1f156c8ac , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-aws-devel-4.9.210-3.ph2.x86_64.rpm | size : 11M , sha256 : 
915362722204cc92a80fda267381370d5c8716057b7748d9840e1bef99dc5a81 , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-aws-4.9.210-3.ph2.x86_64.rpm | size : 17M , sha256 : 
e3a40469f377d329ae4ab1d09fc645fbec92eca430c15c30ecd40ce80b414cd3 , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-aws-docs-4.9.210-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8572eb2cca065b3368ef55076dd0761c475ce62a9da19daeae6d4bed531efc37 , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-aws-sound-4.9.210-3.ph2.x86_64.rpm | size : 264K , sha256 : 
6b79050a26da8a772cdf38ecd7087944883fff6f34361df2e772aac5eb846e42 , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-secure-debuginfo-4.9.210-3.ph2.x86_64.rpm | size : 179M , sha256 : 
4d72400f7f8516c7d02b1460fb54658b569326b88e5d5df8713a343f341b8bab , build time : Tue, 03 Mar 2020 03:17:47 UTC
  
linux-secure-4.9.210-3.ph2.x86_64.rpm | size : 22M , sha256 : 
8bb0cc160fb91aad5f0836a7f88a5a8d000eba65eced83cb039fe18623c6fd69 , build time : Tue, 03 Mar 2020 04:13:58 UTC
  
linux-secure-devel-4.9.210-3.ph2.x86_64.rpm | size : 11M , sha256 : 
173e610771acd793b0f8eeece4de515dc7f7dc0d8135e539b4bf37f55d21abfb , build time : Tue, 03 Mar 2020 03:17:47 UTC
  
linux-secure-lkcm-4.9.210-3.ph2.x86_64.rpm | size : 28K , sha256 : 
41a5f5a0f37fc586e2c6dbd81dd744844625a8ead633b95ac1e6d1d5c6ced72d , build time : Tue, 03 Mar 2020 03:17:47 UTC
  
linux-secure-docs-4.9.210-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
df1dc04662e9628c2bd6d810e4c0fd1e78c6765806fef4d4fb7bfe36fc436c8a , build time : Tue, 03 Mar 2020 03:17:47 UTC
  
cloud-init-0.7.9-18.ph2.noarch.rpm | size : 784K , sha256 : 
ae5d10e40e051c68342e249db533ab48bc859c0481c8b461427440ff77dc74bf , build time : Fri, 13 Mar 2020 02:52:42 UTC
  
linux-esx-debuginfo-4.9.210-3.ph2.x86_64.rpm | size : 205M , sha256 : 
74851e1f260e90437998d9488272ec05a869c33153b47d7cb38645229f51d50f , build time : Tue, 03 Mar 2020 03:18:32 UTC
  
linux-esx-4.9.210-3.ph2.x86_64.rpm | size : 8.9M , sha256 : 
3462460df121f77d868c4fd5607590909f5603151d879af5c9a329ce6d07cff3 , build time : Tue, 03 Mar 2020 04:13:29 UTC
  
linux-esx-devel-4.9.210-3.ph2.x86_64.rpm | size : 11M , sha256 : 
6bedfa336da0cc30dd7a34f29140ee25137df7caf614465fcc261e9ff99811f3 , build time : Tue, 03 Mar 2020 03:18:32 UTC
  
linux-esx-docs-4.9.210-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7a90642f78dc62a7a17eb847199e51ac667e067c8b9a0cfbfba4b65671640547 , build time : Tue, 03 Mar 2020 03:18:32 UTC
  
libvirt-debuginfo-3.2.0-7.ph2.x86_64.rpm | size : 18M , sha256 : 
2e5514417e034e4c4aeea4a43452a8264e3d8129b773fcd3fade82f54b4573f2 , build time : Tue, 03 Mar 2020 03:03:22 UTC
  
libvirt-devel-3.2.0-7.ph2.x86_64.rpm | size : 204K , sha256 : 
d5de96278f0ee9369ffe7cc95bd342885ffdb59aacb85b0d09409aab2a021b0b , build time : Tue, 03 Mar 2020 03:03:22 UTC
  
libvirt-docs-3.2.0-7.ph2.x86_64.rpm | size : 6.4M , sha256 : 
32e294a1565cbeca2d9a87ab1ac2e329b22fc278d6fcbd40dcf6d1a1c7fdd4a7 , build time : Tue, 03 Mar 2020 03:03:22 UTC
  
libvirt-3.2.0-7.ph2.x86_64.rpm | size : 5.4M , sha256 : 4c5f8fc9c0917addb141f9a01840c5c885d6a8affeac11b752a68200dcb40129
 , build time : Tue, 03 Mar 2020 03:03:22 UTC
  
linux-drivers-gpu-4.9.210-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 
73c5fe5f9a284cd804b0c4206d27118dff97355f4a5c5d2ddcfbe148c03a9e16 , build time : Tue, 03 Mar 2020 03:22:37 UTC
  
linux-aws-drivers-gpu-4.9.210-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 
7784f0bad7e8898b5129db671760f8b19a262583b419a3aa0a43c0e5f95a4cf8 , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-esx-devel-4.9.210-3.ph2.x86_64.rpm | size : 11M , sha256 : 
6bedfa336da0cc30dd7a34f29140ee25137df7caf614465fcc261e9ff99811f3 , build time : Tue, 03 Mar 2020 03:18:32 UTC
  
linux-secure-debuginfo-4.9.210-3.ph2.x86_64.rpm | size : 179M , sha256 : 
4d72400f7f8516c7d02b1460fb54658b569326b88e5d5df8713a343f341b8bab , build time : Tue, 03 Mar 2020 03:17:47 UTC
  
linux-aws-devel-4.9.210-3.ph2.x86_64.rpm | size : 11M , sha256 : 
915362722204cc92a80fda267381370d5c8716057b7748d9840e1bef99dc5a81 , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-secure-docs-4.9.210-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
df1dc04662e9628c2bd6d810e4c0fd1e78c6765806fef4d4fb7bfe36fc436c8a , build time : Tue, 03 Mar 2020 03:17:47 UTC
  
linux-devel-4.9.210-3.ph2.x86_64.rpm | size : 11M , sha256 : 
51b16d83ace0a6f0c78aa369df948f5b5d71b58c6762107047e29cacfcd9760f , build time : Tue, 03 Mar 2020 03:22:37 UTC
  
linux-secure-4.9.210-3.ph2.x86_64.rpm | size : 22M , sha256 : 
8bb0cc160fb91aad5f0836a7f88a5a8d000eba65eced83cb039fe18623c6fd69 , build time : Tue, 03 Mar 2020 04:13:58 UTC
  
linux-aws-debuginfo-4.9.210-3.ph2.x86_64.rpm | size : 461M , sha256 : 
cd7aed98fa25c2140ad0547ebf556437840fac3a2c5cedd8d926d6a1f156c8ac , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-secure-lkcm-4.9.210-3.ph2.x86_64.rpm | size : 28K , sha256 : 
41a5f5a0f37fc586e2c6dbd81dd744844625a8ead633b95ac1e6d1d5c6ced72d , build time : Tue, 03 Mar 2020 03:17:47 UTC
  
linux-aws-sound-4.9.210-3.ph2.x86_64.rpm | size : 264K , sha256 : 
6b79050a26da8a772cdf38ecd7087944883fff6f34361df2e772aac5eb846e42 , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-tools-4.9.210-3.ph2.x86_64.rpm | size : 8.3M , sha256 : 
fcaf41c15c50067658d8efba7818f4bfb3dbf3b924b17c16038a7c393be00208 , build time : Tue, 03 Mar 2020 03:22:37 UTC
  
linux-esx-4.9.210-3.ph2.x86_64.rpm | size : 8.9M , sha256 : 
3462460df121f77d868c4fd5607590909f5603151d879af5c9a329ce6d07cff3 , build time : Tue, 03 Mar 2020 04:13:29 UTC
  
linux-debuginfo-4.9.210-3.ph2.x86_64.rpm | size : 476M , sha256 : 
9dbdc7e8cb7fe9d90a3dda901da535f7d141193ce5e148415de5a0e5f19137bd , build time : Tue, 03 Mar 2020 03:22:37 UTC
  
linux-4.9.210-3.ph2.x86_64.rpm | size : 20M , sha256 : 352ea0993a6e4b8b61e66ab2a420f998fa626d6f2252c20e2f17ea7ec3cbdcaf 
, build time : Tue, 03 Mar 2020 04:13:56 UTC
  
linux-secure-devel-4.9.210-3.ph2.x86_64.rpm | size : 11M , sha256 : 
173e610771acd793b0f8eeece4de515dc7f7dc0d8135e539b4bf37f55d21abfb , build time : Tue, 03 Mar 2020 03:17:47 UTC
  
linux-oprofile-4.9.210-3.ph2.x86_64.rpm | size : 52K , sha256 : 
5c77588f35742ea4461226247c6904866d684849bd6861e23838a34f18965755 , build time : Tue, 03 Mar 2020 03:22:37 UTC
  
linux-esx-docs-4.9.210-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7a90642f78dc62a7a17eb847199e51ac667e067c8b9a0cfbfba4b65671640547 , build time : Tue, 03 Mar 2020 03:18:32 UTC
  
linux-aws-4.9.210-3.ph2.x86_64.rpm | size : 17M , sha256 : 
e3a40469f377d329ae4ab1d09fc645fbec92eca430c15c30ecd40ce80b414cd3 , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-aws-oprofile-4.9.210-3.ph2.x86_64.rpm | size : 36K , sha256 : 
528d7a90228036be25152fb395a905ed29893bf391b18aa6786ef79bac0ff53e , build time : Tue, 03 Mar 2020 03:22:05 UTC
  
linux-sound-4.9.210-3.ph2.x86_64.rpm | size : 272K , sha256 : 
291a49b1243be1af33c07cae569933f933465e5fcfb087355dc34060fc3bdd4b , build time : Tue, 03 Mar 2020 03:22:37 UTC
  
linux-docs-4.9.210-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9abd898cd9947452d8bde66b0c071c4778ecdd320956da440646403f184a78f4 , build time : Tue, 03 Mar 2020 03:22:37 UTC
  
linux-esx-debuginfo-4.9.210-3.ph2.x86_64.rpm | size : 205M , sha256 : 
74851e1f260e90437998d9488272ec05a869c33153b47d7cb38645229f51d50f , build time : Tue, 03 Mar 2020 03:18:32 UTC
  
linux-aws-docs-4.9.210-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8572eb2cca065b3368ef55076dd0761c475ce62a9da19daeae6d4bed531efc37 , build time : Tue, 03 Mar 2020 03:22:05 UTC
