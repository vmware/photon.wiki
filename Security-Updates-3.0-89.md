# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0089    
Type : Security   
Severity : {'Moderate', 'Important'}    
Issued on : 2020-05-13   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'openldap', 'linux-esx', 'ruby', 'linux', 'linux-secure', 'linux-aws'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
openldap - ['[CVE-2020-12243](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12243)']    
ruby - ['[CVE-2020-10663](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10663)', '[CVE-2020-10933](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10933)']    
### Moderate    
linux-esx - ['[CVE-2020-10711](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10711)']   
linux - ['[CVE-2020-10711](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10711)']   
linux-secure - ['[CVE-2020-10711](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10711)']   
linux-aws - ['[CVE-2020-10711](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10711)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
openldap-2.4.48-2.ph3.x86_64.rpm , sha256 : 4e79e7701451f2c8ef150f1883d5a6a8e2e8b76c36f141041dd8581a91d5d12c , size : 883K , build_date : Tue, 12 May 2020 20:31:48 UTC    
openldap-2.4.48-2.ph3.x86_64.rpm , sha256 : 4e79e7701451f2c8ef150f1883d5a6a8e2e8b76c36f141041dd8581a91d5d12c , size : 883K , build_date : Tue, 12 May 2020 20:31:48 UTC    
linux-esx-docs-4.19.115-5.ph3.x86_64.rpm , sha256 : 839ff6e4fda1f70a0cc104a2d8a312e36183339abf681be0be7aec8ea8f40075 , size : 8.2M , build_date : Tue, 12 May 2020 20:49:29 UTC    
linux-esx-hmacgen-4.19.115-5.ph3.x86_64.rpm , sha256 : fbd59aa8f16be9d4af0df5e0ff59649d9e7f99396397fbd0eaa153a4125a8177 , size : 29K , build_date : Tue, 12 May 2020 20:49:29 UTC    
linux-esx-devel-4.19.115-5.ph3.x86_64.rpm , sha256 : 04d34f2858489963cce5a9638bc722e4c877e81a6ac88e88fcff9ca654dcdcd1 , size : 12M , build_date : Tue, 12 May 2020 20:49:29 UTC    
linux-esx-4.19.115-5.ph3.x86_64.rpm , sha256 : db7fa12618c7c107b3d80b36dcb15230abef70b9ef77ebf3be91b361a83c57cc , size : 9.9M , build_date : Tue, 12 May 2020 21:42:45 UTC    
linux-esx-docs-4.19.115-5.ph3.x86_64.rpm , sha256 : 839ff6e4fda1f70a0cc104a2d8a312e36183339abf681be0be7aec8ea8f40075 , size : 8.2M , build_date : Tue, 12 May 2020 20:49:29 UTC    
linux-esx-hmacgen-4.19.115-5.ph3.x86_64.rpm , sha256 : fbd59aa8f16be9d4af0df5e0ff59649d9e7f99396397fbd0eaa153a4125a8177 , size : 29K , build_date : Tue, 12 May 2020 20:49:29 UTC    
linux-esx-devel-4.19.115-5.ph3.x86_64.rpm , sha256 : 04d34f2858489963cce5a9638bc722e4c877e81a6ac88e88fcff9ca654dcdcd1 , size : 12M , build_date : Tue, 12 May 2020 20:49:29 UTC    
linux-esx-4.19.115-5.ph3.x86_64.rpm , sha256 : db7fa12618c7c107b3d80b36dcb15230abef70b9ef77ebf3be91b361a83c57cc , size : 9.9M , build_date : Tue, 12 May 2020 21:42:45 UTC    
ruby-2.5.8-1.ph3.x86_64.rpm , sha256 : e321defe80453f08a5348c98eea6a249d6730c6917e74442f702c96e0d0f02e8 , size : 9.6M , build_date : Tue, 12 May 2020 20:32:46 UTC    
ruby-2.5.8-1.ph3.x86_64.rpm , sha256 : e321defe80453f08a5348c98eea6a249d6730c6917e74442f702c96e0d0f02e8 , size : 9.6M , build_date : Tue, 12 May 2020 20:32:46 UTC    
linux-tools-4.19.115-5.ph3.x86_64.rpm , sha256 : 3b5b142d41b4b6da8435c4545e22cee7c453d53bafde6669df22b5b7d906a216 , size : 9.7M , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-aws-docs-4.19.115-3.ph3.x86_64.rpm , sha256 : a221d344a1714b060a27dcc00753bfbed65f5cb5001ae173866275d00d4e0872 , size : 8.2M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-sound-4.19.115-3.ph3.x86_64.rpm , sha256 : c485500d37e17d56fef178574809352e2aa4b109b20e8ff27a3d77d2c5db55a0 , size : 240K , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-hmacgen-4.19.115-3.ph3.x86_64.rpm , sha256 : d6b5b7a44f34decd163586185d58eff1c1a06450caec7c9b97aa39466091851e , size : 18K , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-secure-lkcm-4.19.115-3.ph3.x86_64.rpm , sha256 : 00030b0f0e187c11d534f3ba737fcca9367f9ae6e5b5fcaaa47c14825281da9d , size : 27K , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-oprofile-4.19.115-5.ph3.x86_64.rpm , sha256 : 8147c40030bffb60dcaeb99fece55714c6a1b113edd41bb346ad653f75c5b166 , size : 49K , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-aws-drivers-gpu-4.19.115-3.ph3.x86_64.rpm , sha256 : 202c3fc22797f7b49e3ef2b87a3c927c13ba0f7debdf360d6e26de4de729fd34 , size : 1.5M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-secure-docs-4.19.115-3.ph3.x86_64.rpm , sha256 : fa58e00971b41506134595d97c4dfce7f5f1d7635a14073af51db465f3abb1ab , size : 8.2M , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-esx-docs-4.19.115-5.ph3.x86_64.rpm , sha256 : 839ff6e4fda1f70a0cc104a2d8a312e36183339abf681be0be7aec8ea8f40075 , size : 8.2M , build_date : Tue, 12 May 2020 20:49:29 UTC    
linux-secure-4.19.115-3.ph3.x86_64.rpm , sha256 : e8f1c83a07d758f7054176a9e8c8cb35d307c0bdb60d94d6627d31f6db2a80dd , size : 23M , build_date : Tue, 12 May 2020 21:42:47 UTC    
linux-docs-4.19.115-5.ph3.x86_64.rpm , sha256 : 4637f3627dbab17229bb0e04bc926d52364ddab5ab3e082f1d058b8cd510bdd6 , size : 8.2M , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-drivers-gpu-4.19.115-5.ph3.x86_64.rpm , sha256 : c1e5266f76b18c88e25f59f911fc01f116ec55b5cf6517fdc573e806156da021 , size : 1.5M , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-aws-devel-4.19.115-3.ph3.x86_64.rpm , sha256 : eac19053daf18cd7ed808467e628d8894bfc4c7521a60f70e7041978928378d2 , size : 16M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-4.19.115-3.ph3.x86_64.rpm , sha256 : 22dcdcbd3b1ceaddf4460e8727f40df2ef1240b46590be90abc17229e4c37695 , size : 17M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-4.19.115-5.ph3.x86_64.rpm , sha256 : ba7ac1339b5143165d3b3dffb88bf05530e5ff603a0b255ece30263c8281307f , size : 22M , build_date : Tue, 12 May 2020 21:42:47 UTC    
linux-esx-hmacgen-4.19.115-5.ph3.x86_64.rpm , sha256 : fbd59aa8f16be9d4af0df5e0ff59649d9e7f99396397fbd0eaa153a4125a8177 , size : 29K , build_date : Tue, 12 May 2020 20:49:29 UTC    
linux-aws-oprofile-4.19.115-3.ph3.x86_64.rpm , sha256 : ca9f3c0de41c89a83a9b573bd92c52d178f8daf986a171dda49c5a5da9448f9a , size : 33K , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-devel-4.19.115-5.ph3.x86_64.rpm , sha256 : 5349d730b0f5d6877cfa2d30191a8bcbfe83fd7bb03b00021d0c19377415d42d , size : 13M , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-esx-devel-4.19.115-5.ph3.x86_64.rpm , sha256 : 04d34f2858489963cce5a9638bc722e4c877e81a6ac88e88fcff9ca654dcdcd1 , size : 12M , build_date : Tue, 12 May 2020 20:49:29 UTC    
linux-secure-devel-4.19.115-3.ph3.x86_64.rpm , sha256 : 355b094e2ad5abd4f787ddb5ede8f1c706831064ef341aae007500f1786ed4c1 , size : 13M , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-esx-4.19.115-5.ph3.x86_64.rpm , sha256 : db7fa12618c7c107b3d80b36dcb15230abef70b9ef77ebf3be91b361a83c57cc , size : 9.9M , build_date : Tue, 12 May 2020 21:42:45 UTC    
linux-drivers-sound-4.19.115-5.ph3.x86_64.rpm , sha256 : 3b1a861fd4ceaf84ef4b88a67b67b63446ca87754cec5186d417965ccdaf2b0a , size : 535K , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-secure-hmacgen-4.19.115-3.ph3.x86_64.rpm , sha256 : 46f5d74a30b6e1b7e40e6ef360828db15c2df13475b0fd4e0320e9ed07530b22 , size : 25K , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-hmacgen-4.19.115-5.ph3.x86_64.rpm , sha256 : 2af0132b3945c6c1e1f1717fb28f4782db4b86cb2692372c8297001ea7e75213 , size : 34K , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-tools-4.19.115-5.ph3.x86_64.rpm , sha256 : 3b5b142d41b4b6da8435c4545e22cee7c453d53bafde6669df22b5b7d906a216 , size : 9.7M , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-aws-docs-4.19.115-3.ph3.x86_64.rpm , sha256 : a221d344a1714b060a27dcc00753bfbed65f5cb5001ae173866275d00d4e0872 , size : 8.2M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-sound-4.19.115-3.ph3.x86_64.rpm , sha256 : c485500d37e17d56fef178574809352e2aa4b109b20e8ff27a3d77d2c5db55a0 , size : 240K , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-hmacgen-4.19.115-3.ph3.x86_64.rpm , sha256 : d6b5b7a44f34decd163586185d58eff1c1a06450caec7c9b97aa39466091851e , size : 18K , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-secure-lkcm-4.19.115-3.ph3.x86_64.rpm , sha256 : 00030b0f0e187c11d534f3ba737fcca9367f9ae6e5b5fcaaa47c14825281da9d , size : 27K , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-oprofile-4.19.115-5.ph3.x86_64.rpm , sha256 : 8147c40030bffb60dcaeb99fece55714c6a1b113edd41bb346ad653f75c5b166 , size : 49K , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-aws-drivers-gpu-4.19.115-3.ph3.x86_64.rpm , sha256 : 202c3fc22797f7b49e3ef2b87a3c927c13ba0f7debdf360d6e26de4de729fd34 , size : 1.5M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-secure-docs-4.19.115-3.ph3.x86_64.rpm , sha256 : fa58e00971b41506134595d97c4dfce7f5f1d7635a14073af51db465f3abb1ab , size : 8.2M , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-esx-docs-4.19.115-5.ph3.x86_64.rpm , sha256 : 839ff6e4fda1f70a0cc104a2d8a312e36183339abf681be0be7aec8ea8f40075 , size : 8.2M , build_date : Tue, 12 May 2020 20:49:29 UTC    
linux-secure-4.19.115-3.ph3.x86_64.rpm , sha256 : e8f1c83a07d758f7054176a9e8c8cb35d307c0bdb60d94d6627d31f6db2a80dd , size : 23M , build_date : Tue, 12 May 2020 21:42:47 UTC    
linux-docs-4.19.115-5.ph3.x86_64.rpm , sha256 : 4637f3627dbab17229bb0e04bc926d52364ddab5ab3e082f1d058b8cd510bdd6 , size : 8.2M , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-drivers-gpu-4.19.115-5.ph3.x86_64.rpm , sha256 : c1e5266f76b18c88e25f59f911fc01f116ec55b5cf6517fdc573e806156da021 , size : 1.5M , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-aws-devel-4.19.115-3.ph3.x86_64.rpm , sha256 : eac19053daf18cd7ed808467e628d8894bfc4c7521a60f70e7041978928378d2 , size : 16M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-4.19.115-3.ph3.x86_64.rpm , sha256 : 22dcdcbd3b1ceaddf4460e8727f40df2ef1240b46590be90abc17229e4c37695 , size : 17M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-4.19.115-5.ph3.x86_64.rpm , sha256 : ba7ac1339b5143165d3b3dffb88bf05530e5ff603a0b255ece30263c8281307f , size : 22M , build_date : Tue, 12 May 2020 21:42:47 UTC    
linux-esx-hmacgen-4.19.115-5.ph3.x86_64.rpm , sha256 : fbd59aa8f16be9d4af0df5e0ff59649d9e7f99396397fbd0eaa153a4125a8177 , size : 29K , build_date : Tue, 12 May 2020 20:49:29 UTC    
linux-aws-oprofile-4.19.115-3.ph3.x86_64.rpm , sha256 : ca9f3c0de41c89a83a9b573bd92c52d178f8daf986a171dda49c5a5da9448f9a , size : 33K , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-devel-4.19.115-5.ph3.x86_64.rpm , sha256 : 5349d730b0f5d6877cfa2d30191a8bcbfe83fd7bb03b00021d0c19377415d42d , size : 13M , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-esx-devel-4.19.115-5.ph3.x86_64.rpm , sha256 : 04d34f2858489963cce5a9638bc722e4c877e81a6ac88e88fcff9ca654dcdcd1 , size : 12M , build_date : Tue, 12 May 2020 20:49:29 UTC    
linux-secure-devel-4.19.115-3.ph3.x86_64.rpm , sha256 : 355b094e2ad5abd4f787ddb5ede8f1c706831064ef341aae007500f1786ed4c1 , size : 13M , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-esx-4.19.115-5.ph3.x86_64.rpm , sha256 : db7fa12618c7c107b3d80b36dcb15230abef70b9ef77ebf3be91b361a83c57cc , size : 9.9M , build_date : Tue, 12 May 2020 21:42:45 UTC    
linux-drivers-sound-4.19.115-5.ph3.x86_64.rpm , sha256 : 3b1a861fd4ceaf84ef4b88a67b67b63446ca87754cec5186d417965ccdaf2b0a , size : 535K , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-secure-hmacgen-4.19.115-3.ph3.x86_64.rpm , sha256 : 46f5d74a30b6e1b7e40e6ef360828db15c2df13475b0fd4e0320e9ed07530b22 , size : 25K , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-hmacgen-4.19.115-5.ph3.x86_64.rpm , sha256 : 2af0132b3945c6c1e1f1717fb28f4782db4b86cb2692372c8297001ea7e75213 , size : 34K , build_date : Tue, 12 May 2020 20:59:56 UTC    
linux-secure-lkcm-4.19.115-3.ph3.x86_64.rpm , sha256 : 00030b0f0e187c11d534f3ba737fcca9367f9ae6e5b5fcaaa47c14825281da9d , size : 27K , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-secure-docs-4.19.115-3.ph3.x86_64.rpm , sha256 : fa58e00971b41506134595d97c4dfce7f5f1d7635a14073af51db465f3abb1ab , size : 8.2M , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-secure-4.19.115-3.ph3.x86_64.rpm , sha256 : e8f1c83a07d758f7054176a9e8c8cb35d307c0bdb60d94d6627d31f6db2a80dd , size : 23M , build_date : Tue, 12 May 2020 21:42:47 UTC    
linux-secure-devel-4.19.115-3.ph3.x86_64.rpm , sha256 : 355b094e2ad5abd4f787ddb5ede8f1c706831064ef341aae007500f1786ed4c1 , size : 13M , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-secure-hmacgen-4.19.115-3.ph3.x86_64.rpm , sha256 : 46f5d74a30b6e1b7e40e6ef360828db15c2df13475b0fd4e0320e9ed07530b22 , size : 25K , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-secure-lkcm-4.19.115-3.ph3.x86_64.rpm , sha256 : 00030b0f0e187c11d534f3ba737fcca9367f9ae6e5b5fcaaa47c14825281da9d , size : 27K , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-secure-docs-4.19.115-3.ph3.x86_64.rpm , sha256 : fa58e00971b41506134595d97c4dfce7f5f1d7635a14073af51db465f3abb1ab , size : 8.2M , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-secure-4.19.115-3.ph3.x86_64.rpm , sha256 : e8f1c83a07d758f7054176a9e8c8cb35d307c0bdb60d94d6627d31f6db2a80dd , size : 23M , build_date : Tue, 12 May 2020 21:42:47 UTC    
linux-secure-devel-4.19.115-3.ph3.x86_64.rpm , sha256 : 355b094e2ad5abd4f787ddb5ede8f1c706831064ef341aae007500f1786ed4c1 , size : 13M , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-secure-hmacgen-4.19.115-3.ph3.x86_64.rpm , sha256 : 46f5d74a30b6e1b7e40e6ef360828db15c2df13475b0fd4e0320e9ed07530b22 , size : 25K , build_date : Tue, 12 May 2020 20:57:00 UTC    
linux-aws-docs-4.19.115-3.ph3.x86_64.rpm , sha256 : a221d344a1714b060a27dcc00753bfbed65f5cb5001ae173866275d00d4e0872 , size : 8.2M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-sound-4.19.115-3.ph3.x86_64.rpm , sha256 : c485500d37e17d56fef178574809352e2aa4b109b20e8ff27a3d77d2c5db55a0 , size : 240K , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-hmacgen-4.19.115-3.ph3.x86_64.rpm , sha256 : d6b5b7a44f34decd163586185d58eff1c1a06450caec7c9b97aa39466091851e , size : 18K , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-drivers-gpu-4.19.115-3.ph3.x86_64.rpm , sha256 : 202c3fc22797f7b49e3ef2b87a3c927c13ba0f7debdf360d6e26de4de729fd34 , size : 1.5M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-devel-4.19.115-3.ph3.x86_64.rpm , sha256 : eac19053daf18cd7ed808467e628d8894bfc4c7521a60f70e7041978928378d2 , size : 16M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-4.19.115-3.ph3.x86_64.rpm , sha256 : 22dcdcbd3b1ceaddf4460e8727f40df2ef1240b46590be90abc17229e4c37695 , size : 17M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-oprofile-4.19.115-3.ph3.x86_64.rpm , sha256 : ca9f3c0de41c89a83a9b573bd92c52d178f8daf986a171dda49c5a5da9448f9a , size : 33K , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-docs-4.19.115-3.ph3.x86_64.rpm , sha256 : a221d344a1714b060a27dcc00753bfbed65f5cb5001ae173866275d00d4e0872 , size : 8.2M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-sound-4.19.115-3.ph3.x86_64.rpm , sha256 : c485500d37e17d56fef178574809352e2aa4b109b20e8ff27a3d77d2c5db55a0 , size : 240K , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-hmacgen-4.19.115-3.ph3.x86_64.rpm , sha256 : d6b5b7a44f34decd163586185d58eff1c1a06450caec7c9b97aa39466091851e , size : 18K , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-drivers-gpu-4.19.115-3.ph3.x86_64.rpm , sha256 : 202c3fc22797f7b49e3ef2b87a3c927c13ba0f7debdf360d6e26de4de729fd34 , size : 1.5M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-devel-4.19.115-3.ph3.x86_64.rpm , sha256 : eac19053daf18cd7ed808467e628d8894bfc4c7521a60f70e7041978928378d2 , size : 16M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-4.19.115-3.ph3.x86_64.rpm , sha256 : 22dcdcbd3b1ceaddf4460e8727f40df2ef1240b46590be90abc17229e4c37695 , size : 17M , build_date : Tue, 12 May 2020 21:01:11 UTC    
linux-aws-oprofile-4.19.115-3.ph3.x86_64.rpm , sha256 : ca9f3c0de41c89a83a9b573bd92c52d178f8daf986a171dda49c5a5da9448f9a , size : 33K , build_date : Tue, 12 May 2020 21:01:11 UTC    
