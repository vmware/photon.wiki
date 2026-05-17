



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-3.0-0725
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-02-13
  
Affected Release: 3.0

## Details
  
Updates of ['linux-esx', 'linux-aws', 'linux-secure', 'linux-rt', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2024-1086](https://nvd.nist.gov/vuln/detail/CVE-2024-1086)']
  
linux-aws - ['[CVE-2024-1086](https://nvd.nist.gov/vuln/detail/CVE-2024-1086)']
  
linux-secure - ['[CVE-2024-1086](https://nvd.nist.gov/vuln/detail/CVE-2024-1086)']
  
linux-rt - ['[CVE-2024-1086](https://nvd.nist.gov/vuln/detail/CVE-2024-1086)']
  
linux - ['[CVE-2024-1086](https://nvd.nist.gov/vuln/detail/CVE-2024-1086)']

### Moderate
  
linux-esx - ['[CVE-2024-0607](https://nvd.nist.gov/vuln/detail/CVE-2024-0607)']
  
linux-aws - ['[CVE-2024-0607](https://nvd.nist.gov/vuln/detail/CVE-2024-0607)']
  
linux-secure - ['[CVE-2024-0607](https://nvd.nist.gov/vuln/detail/CVE-2024-0607)']
  
linux-rt - ['[CVE-2024-0607](https://nvd.nist.gov/vuln/detail/CVE-2024-0607)']
  
linux - ['[CVE-2024-0607](https://nvd.nist.gov/vuln/detail/CVE-2024-0607)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux-aws', 'linux-secure', 'linux-rt', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-4.19.305-6.ph3.x86_64.rpm | size : 12M , sha256 : 1e01224058354b0a1cf50d02d4c0f89d869fbb14f4b69348efd145687e87ace2 , build time : Tue, 13 Feb 2024 04:53:52 UTC
  
linux-esx-devel-4.19.305-6.ph3.x86_64.rpm | size : 13M , sha256 : 1b25b861b6880111ad5f379f03306ad9a97eb56e50f6c238fa755f5e6e15f8fd , build time : Tue, 13 Feb 2024 02:52:47 UTC
  
linux-esx-docs-4.19.305-6.ph3.x86_64.rpm | size : 8.3M , sha256 : bd0a3cd57bdb85c0c06ef03304c1054fc028be6ca7fb6a9bd928e615dcb13d17 , build time : Tue, 13 Feb 2024 02:52:47 UTC
  
linux-esx-hmacgen-4.19.305-6.ph3.x86_64.rpm | size : 52K , sha256 : 6905e316962d982ef614211b5eae03940776b27da5a760080d3d8292c813a34e , build time : Tue, 13 Feb 2024 02:52:47 UTC
  
linux-aws-4.19.305-5.ph3.x86_64.rpm | size : 17M , sha256 : 55ed1aff94d4d875cd20893cfb6063e871bac79c35aa839477e7007f5138e65e , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-aws-devel-4.19.305-5.ph3.x86_64.rpm | size : 13M , sha256 : fade65300e318a93fc2ffca6e135524449f8c39a39ed57d741b1a35a1b701faa , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-aws-docs-4.19.305-5.ph3.x86_64.rpm | size : 8.2M , sha256 : 2e5971488242246d5fc49d9f3835ac3bf38ab923d14d464c0d60618121f14039 , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-aws-drivers-gpu-4.19.305-5.ph3.x86_64.rpm | size : 1.6M , sha256 : 963d3183ec902b78a0d375eabda0c76f753e9e883f47de335f71ebe121e7236f , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-aws-hmacgen-4.19.305-5.ph3.x86_64.rpm | size : 32K , sha256 : 5441186dfb92362c1cfc598560edeba5cea11c3907b3deae539b922996f4bbd5 , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-aws-oprofile-4.19.305-5.ph3.x86_64.rpm | size : 48K , sha256 : 0c5cf0578ff28caa9034baa24d49bd4f9ecc60200dd76cd31abe81f22114aa4f , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-aws-sound-4.19.305-5.ph3.x86_64.rpm | size : 264K , sha256 : 1b8f9603137951913f8e6ab202f0b8bd704abcc1936a4acfc72bba9fd071f440 , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-secure-4.19.305-5.ph3.x86_64.rpm | size : 24M , sha256 : 8e1cba92a1627571c5d0785fae64f1777f7ae2886d43a78fba5f37a8eda1a6ea , build time : Tue, 13 Feb 2024 04:53:51 UTC
  
linux-secure-devel-4.19.305-5.ph3.x86_64.rpm | size : 13M , sha256 : 3f70d01d9a84f00709ef52b823cf6c4a36fa546e7fb537ba35b0e3fede1357e7 , build time : Tue, 13 Feb 2024 02:54:07 UTC
  
linux-secure-docs-4.19.305-5.ph3.x86_64.rpm | size : 8.2M , sha256 : e13104c66653507b36f4e6301b05901af2f7d845d0838f65ea86a0d46952e2cc , build time : Tue, 13 Feb 2024 02:54:07 UTC
  
linux-secure-hmacgen-4.19.305-5.ph3.x86_64.rpm | size : 40K , sha256 : 9b9b3ae0a2e97d03c94f830fa1fcd21759da7d21db4a98c18bd9efbbb433453a , build time : Tue, 13 Feb 2024 02:54:07 UTC
  
linux-secure-lkcm-4.19.305-5.ph3.x86_64.rpm | size : 40K , sha256 : 3c274ebd1433cc42d350c8e15d92cf188d241c3bfb106b3ecacc6225ba563345 , build time : Tue, 13 Feb 2024 02:54:07 UTC
  
linux-rt-4.19.305-6.ph3.x86_64.rpm | size : 21M , sha256 : b569427a801b4271e1c9df2bfd45c3b6453f3a487f7f545c3c02466cbc2fa342 , build time : Tue, 13 Feb 2024 04:55:16 UTC
  
linux-rt-devel-4.19.305-6.ph3.x86_64.rpm | size : 13M , sha256 : 791f4025f8a0fbdb0da1548adf41c027ea55ead491768b2599d9e87be2946b41 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-docs-4.19.305-6.ph3.x86_64.rpm | size : 8.2M , sha256 : 3e449b28d841dd64bc43810e4494cecb3b103a1a04f2bd03cab33a038d9c2723 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.305-6.ph3.x86_64.rpm | size : 220K , sha256 : 5ce40270d92fd1dfe943fe2baa823603e5a85ac1cc0a19144ab45d44f8037e86 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.305-6.ph3.x86_64.rpm | size : 224K , sha256 : 4a4320c363e4da4c18d2a07721fd6f41c0bbd6ba1ffd21ecd7a3d2db2b2176c2 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.305-6.ph3.x86_64.rpm | size : 228K , sha256 : 408c53537b9a2e640824647a666cbe642a13e0bad0d4c1dbfa4aa0844f64dd49 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.305-6.ph3.x86_64.rpm | size : 228K , sha256 : b98e0ec80fa9fd098fad7e9dce9769f205cea0de1b36e9f68ba861b89f3d26c9 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.305-6.ph3.x86_64.rpm | size : 84K , sha256 : 95c442e2bf3cb44edaf73627f43a45125ca20cdf6fbfafecdc014daaf30a9bed , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.305-6.ph3.x86_64.rpm | size : 92K , sha256 : 7ecfac185a89e21fa37915dba6f2d392f2967212e0f2fa82216ab3bdeb3939e0 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.305-6.ph3.x86_64.rpm | size : 92K , sha256 : 3c426307f4ee14d3385ea7434566153d24a5912e5f161f66b993227f9a0532cd , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.305-6.ph3.x86_64.rpm | size : 100K , sha256 : 9d321c3653657e9ac1cc17002c259efb400f5d31c86b4db62aa315695464958b , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.305-6.ph3.x86_64.rpm | size : 108K , sha256 : b705be66cdb2f9e3d59e18402508c8a9c2ab37cd9e78ab484076f91bcefa6843 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.305-6.ph3.x86_64.rpm | size : 104K , sha256 : 0d6b8758f881234e499ee0a89dc2ec4db2b75c268204c1c948768ed2cef4fb4c , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.305-6.ph3.x86_64.rpm | size : 416K , sha256 : c773a492628b6dcfc5e8a26d250f499ef0768db37348b50b091eefb062e1a75d , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.305-6.ph3.x86_64.rpm | size : 432K , sha256 : 17edb800edcdf56142d9756f3d91f2ec718b669723a586c4bc334175091ffb59 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.305-6.ph3.x86_64.rpm | size : 440K , sha256 : 2c0f1b714d40f4d78da2b72402fdb6e5c5cee35a773879934fce62d6c134ffd3 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.305-6.ph3.x86_64.rpm | size : 348K , sha256 : 6509c0a90a4572a357cc09c802d479d8a76c930ba59d640c2f6fc722ae80e508 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.305-6.ph3.x86_64.rpm | size : 372K , sha256 : 6914ca7cb3560fd428ae4ba4ca9de799a4582252f54bf9f8bfb6ced2ed052184 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.305-6.ph3.x86_64.rpm | size : 380K , sha256 : 845099be7f422cbe4dd5531bc248f15f6536efa1e27ef529fbc5a43a40f04150 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-4.19.305-6.ph3.x86_64.rpm | size : 23M , sha256 : 6aa2e5470968286876eb8278a24e1e17461e69ffa8301c190b6447cff3733462 , build time : Tue, 13 Feb 2024 04:53:54 UTC
  
linux-aws-4.19.305-5.ph3.x86_64.rpm | size : 17M , sha256 : 55ed1aff94d4d875cd20893cfb6063e871bac79c35aa839477e7007f5138e65e , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-aws-devel-4.19.305-5.ph3.x86_64.rpm | size : 13M , sha256 : fade65300e318a93fc2ffca6e135524449f8c39a39ed57d741b1a35a1b701faa , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-aws-docs-4.19.305-5.ph3.x86_64.rpm | size : 8.2M , sha256 : 2e5971488242246d5fc49d9f3835ac3bf38ab923d14d464c0d60618121f14039 , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-aws-drivers-gpu-4.19.305-5.ph3.x86_64.rpm | size : 1.6M , sha256 : 963d3183ec902b78a0d375eabda0c76f753e9e883f47de335f71ebe121e7236f , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-aws-hmacgen-4.19.305-5.ph3.x86_64.rpm | size : 32K , sha256 : 5441186dfb92362c1cfc598560edeba5cea11c3907b3deae539b922996f4bbd5 , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-aws-oprofile-4.19.305-5.ph3.x86_64.rpm | size : 48K , sha256 : 0c5cf0578ff28caa9034baa24d49bd4f9ecc60200dd76cd31abe81f22114aa4f , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-aws-sound-4.19.305-5.ph3.x86_64.rpm | size : 264K , sha256 : 1b8f9603137951913f8e6ab202f0b8bd704abcc1936a4acfc72bba9fd071f440 , build time : Tue, 13 Feb 2024 02:53:27 UTC
  
linux-devel-4.19.305-6.ph3.x86_64.rpm | size : 13M , sha256 : eb91f1c1ac7190a5945719c3732b9179e6157f14c32f49506c4f72c6b69d2429 , build time : Tue, 13 Feb 2024 02:56:23 UTC
  
linux-docs-4.19.305-6.ph3.x86_64.rpm | size : 8.3M , sha256 : 67748f917d6011e48fd006491cf428a71ff3ae5069c38f6e2c1b0b485daf9a10 , build time : Tue, 13 Feb 2024 02:56:23 UTC
  
linux-drivers-gpu-4.19.305-6.ph3.x86_64.rpm | size : 1.6M , sha256 : 1ed44382a6f31c2fdf85cf5423a531ff670759af7d944b5ab1547d45d67bd79f , build time : Tue, 13 Feb 2024 02:56:23 UTC
  
linux-drivers-intel-sgx-4.19.305-6.ph3.x86_64.rpm | size : 64K , sha256 : 14493f87018846d2cb20bb92b07b47170648b20f9e5adbe9a24021d7f7f6722b , build time : Tue, 13 Feb 2024 02:56:23 UTC
  
linux-drivers-sound-4.19.305-6.ph3.x86_64.rpm | size : 572K , sha256 : b8f64311b3e237e85a93f2a4b4714dbd2d372fe9897458c8751cbaf91679108b , build time : Tue, 13 Feb 2024 02:56:23 UTC
  
linux-esx-4.19.305-6.ph3.x86_64.rpm | size : 12M , sha256 : 1e01224058354b0a1cf50d02d4c0f89d869fbb14f4b69348efd145687e87ace2 , build time : Tue, 13 Feb 2024 04:53:52 UTC
  
linux-esx-devel-4.19.305-6.ph3.x86_64.rpm | size : 13M , sha256 : 1b25b861b6880111ad5f379f03306ad9a97eb56e50f6c238fa755f5e6e15f8fd , build time : Tue, 13 Feb 2024 02:52:47 UTC
  
linux-esx-docs-4.19.305-6.ph3.x86_64.rpm | size : 8.3M , sha256 : bd0a3cd57bdb85c0c06ef03304c1054fc028be6ca7fb6a9bd928e615dcb13d17 , build time : Tue, 13 Feb 2024 02:52:47 UTC
  
linux-esx-hmacgen-4.19.305-6.ph3.x86_64.rpm | size : 52K , sha256 : 6905e316962d982ef614211b5eae03940776b27da5a760080d3d8292c813a34e , build time : Tue, 13 Feb 2024 02:52:47 UTC
  
linux-hmacgen-4.19.305-6.ph3.x86_64.rpm | size : 52K , sha256 : 789d459a0dd6ff98d6cab5c07c404e34369eb939011b6042246691d2dfdcd013 , build time : Tue, 13 Feb 2024 02:56:23 UTC
  
linux-oprofile-4.19.305-6.ph3.x86_64.rpm | size : 68K , sha256 : 0bba7f0254ab686ba51d8dda8b24054a3bb9b4a203aa95f97abee3fee4a4b94e , build time : Tue, 13 Feb 2024 02:56:23 UTC
  
linux-python3-perf-4.19.305-6.ph3.x86_64.rpm | size : 176K , sha256 : ab2cd10801487a6b65f9dce36d65bc18c679c5ac9014564945f0f40527670d35 , build time : Tue, 13 Feb 2024 02:56:23 UTC
  
linux-rt-4.19.305-6.ph3.x86_64.rpm | size : 21M , sha256 : b569427a801b4271e1c9df2bfd45c3b6453f3a487f7f545c3c02466cbc2fa342 , build time : Tue, 13 Feb 2024 04:55:16 UTC
  
linux-rt-devel-4.19.305-6.ph3.x86_64.rpm | size : 13M , sha256 : 791f4025f8a0fbdb0da1548adf41c027ea55ead491768b2599d9e87be2946b41 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-docs-4.19.305-6.ph3.x86_64.rpm | size : 8.2M , sha256 : 3e449b28d841dd64bc43810e4494cecb3b103a1a04f2bd03cab33a038d9c2723 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.305-6.ph3.x86_64.rpm | size : 220K , sha256 : 5ce40270d92fd1dfe943fe2baa823603e5a85ac1cc0a19144ab45d44f8037e86 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.305-6.ph3.x86_64.rpm | size : 224K , sha256 : 4a4320c363e4da4c18d2a07721fd6f41c0bbd6ba1ffd21ecd7a3d2db2b2176c2 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.305-6.ph3.x86_64.rpm | size : 228K , sha256 : 408c53537b9a2e640824647a666cbe642a13e0bad0d4c1dbfa4aa0844f64dd49 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.305-6.ph3.x86_64.rpm | size : 228K , sha256 : b98e0ec80fa9fd098fad7e9dce9769f205cea0de1b36e9f68ba861b89f3d26c9 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.305-6.ph3.x86_64.rpm | size : 84K , sha256 : 95c442e2bf3cb44edaf73627f43a45125ca20cdf6fbfafecdc014daaf30a9bed , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.305-6.ph3.x86_64.rpm | size : 92K , sha256 : 7ecfac185a89e21fa37915dba6f2d392f2967212e0f2fa82216ab3bdeb3939e0 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.305-6.ph3.x86_64.rpm | size : 92K , sha256 : 3c426307f4ee14d3385ea7434566153d24a5912e5f161f66b993227f9a0532cd , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.305-6.ph3.x86_64.rpm | size : 100K , sha256 : 9d321c3653657e9ac1cc17002c259efb400f5d31c86b4db62aa315695464958b , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.305-6.ph3.x86_64.rpm | size : 108K , sha256 : b705be66cdb2f9e3d59e18402508c8a9c2ab37cd9e78ab484076f91bcefa6843 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.305-6.ph3.x86_64.rpm | size : 104K , sha256 : 0d6b8758f881234e499ee0a89dc2ec4db2b75c268204c1c948768ed2cef4fb4c , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.305-6.ph3.x86_64.rpm | size : 416K , sha256 : c773a492628b6dcfc5e8a26d250f499ef0768db37348b50b091eefb062e1a75d , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.305-6.ph3.x86_64.rpm | size : 432K , sha256 : 17edb800edcdf56142d9756f3d91f2ec718b669723a586c4bc334175091ffb59 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.305-6.ph3.x86_64.rpm | size : 440K , sha256 : 2c0f1b714d40f4d78da2b72402fdb6e5c5cee35a773879934fce62d6c134ffd3 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.305-6.ph3.x86_64.rpm | size : 348K , sha256 : 6509c0a90a4572a357cc09c802d479d8a76c930ba59d640c2f6fc722ae80e508 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.305-6.ph3.x86_64.rpm | size : 372K , sha256 : 6914ca7cb3560fd428ae4ba4ca9de799a4582252f54bf9f8bfb6ced2ed052184 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.305-6.ph3.x86_64.rpm | size : 380K , sha256 : 845099be7f422cbe4dd5531bc248f15f6536efa1e27ef529fbc5a43a40f04150 , build time : Tue, 13 Feb 2024 02:56:56 UTC
  
linux-secure-4.19.305-5.ph3.x86_64.rpm | size : 24M , sha256 : 8e1cba92a1627571c5d0785fae64f1777f7ae2886d43a78fba5f37a8eda1a6ea , build time : Tue, 13 Feb 2024 04:53:51 UTC
  
linux-secure-devel-4.19.305-5.ph3.x86_64.rpm | size : 13M , sha256 : 3f70d01d9a84f00709ef52b823cf6c4a36fa546e7fb537ba35b0e3fede1357e7 , build time : Tue, 13 Feb 2024 02:54:07 UTC
  
linux-secure-docs-4.19.305-5.ph3.x86_64.rpm | size : 8.2M , sha256 : e13104c66653507b36f4e6301b05901af2f7d845d0838f65ea86a0d46952e2cc , build time : Tue, 13 Feb 2024 02:54:07 UTC
  
linux-secure-hmacgen-4.19.305-5.ph3.x86_64.rpm | size : 40K , sha256 : 9b9b3ae0a2e97d03c94f830fa1fcd21759da7d21db4a98c18bd9efbbb433453a , build time : Tue, 13 Feb 2024 02:54:07 UTC
  
linux-secure-lkcm-4.19.305-5.ph3.x86_64.rpm | size : 40K , sha256 : 3c274ebd1433cc42d350c8e15d92cf188d241c3bfb106b3ecacc6225ba563345 , build time : Tue, 13 Feb 2024 02:54:07 UTC
  
linux-tools-4.19.305-6.ph3.x86_64.rpm | size : 9.8M , sha256 : c687b3d61da1254e73d8c7a1808114c15a808bd68b0c34d063749ec27f7875bd , build time : Tue, 13 Feb 2024 02:56:23 UTC
