



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-3.0-0713
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-01-16
  
Affected Release: 3.0

## Details
  
Updates of ['linux-aws', 'sudo', 'nss', 'linux-rt', 'linux-esx', 'linux', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2023-6931](https://nvd.nist.gov/vuln/detail/CVE-2023-6931)', '[CVE-2023-6932](https://nvd.nist.gov/vuln/detail/CVE-2023-6932)']
  
sudo - ['[CVE-2023-42465](https://nvd.nist.gov/vuln/detail/CVE-2023-42465)']
  
nss - ['[CVE-2023-0767](https://nvd.nist.gov/vuln/detail/CVE-2023-0767)']
  
linux-rt - ['[CVE-2023-6931](https://nvd.nist.gov/vuln/detail/CVE-2023-6931)', '[CVE-2023-6932](https://nvd.nist.gov/vuln/detail/CVE-2023-6932)']
  
linux-esx - ['[CVE-2023-6931](https://nvd.nist.gov/vuln/detail/CVE-2023-6931)', '[CVE-2023-6932](https://nvd.nist.gov/vuln/detail/CVE-2023-6932)']
  
linux - ['[CVE-2023-6932](https://nvd.nist.gov/vuln/detail/CVE-2023-6932)', '[CVE-2023-51780](https://nvd.nist.gov/vuln/detail/CVE-2023-51780)', '[CVE-2023-51782](https://nvd.nist.gov/vuln/detail/CVE-2023-51782)', '[CVE-2023-51781](https://nvd.nist.gov/vuln/detail/CVE-2023-51781)', '[CVE-2023-6931](https://nvd.nist.gov/vuln/detail/CVE-2023-6931)']
  
linux-secure - ['[CVE-2023-6931](https://nvd.nist.gov/vuln/detail/CVE-2023-6931)', '[CVE-2023-6932](https://nvd.nist.gov/vuln/detail/CVE-2023-6932)']

### Moderate
  
linux-aws - ['[CVE-2023-45863](https://nvd.nist.gov/vuln/detail/CVE-2023-45863)']
  
linux-rt - ['[CVE-2023-45863](https://nvd.nist.gov/vuln/detail/CVE-2023-45863)']
  
linux-esx - ['[CVE-2023-45863](https://nvd.nist.gov/vuln/detail/CVE-2023-45863)']
  
linux - ['[CVE-2023-45863](https://nvd.nist.gov/vuln/detail/CVE-2023-45863)']
  
linux-secure - ['[CVE-2023-45863](https://nvd.nist.gov/vuln/detail/CVE-2023-45863)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-rt', 'linux-esx', 'linux', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-aws-4.19.303-1.ph3.x86_64.rpm | size : 17M , sha256 : c14c7b16144330d96833af5711b546b5dff3ceb288ed8c5fbd4205686703d2ee , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-aws-devel-4.19.303-1.ph3.x86_64.rpm | size : 13M , sha256 : e692d9a285b937e4ad9995a323581a93886ec2fa8c6792e7eba0ce7342265b42 , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-aws-docs-4.19.303-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 77983f113da43f3ea0e84c0e3e7c372bb6c248770a5ec6d9e1e170cf16363127 , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-aws-drivers-gpu-4.19.303-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 0854556e1f49380f44c9236e12aa9c738ba6f1030027130d1d01af7a78d96ee3 , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-aws-hmacgen-4.19.303-1.ph3.x86_64.rpm | size : 32K , sha256 : 962f40258724af68bbab6e49bedd98132151f2de8862e1c8c0665ea07090f22f , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-aws-oprofile-4.19.303-1.ph3.x86_64.rpm | size : 48K , sha256 : d102d83d6a9cd46d0ab0c1b2ee55ecc45dbaf5a615c08264ded7a0480c0c82ec , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-aws-sound-4.19.303-1.ph3.x86_64.rpm | size : 260K , sha256 : 4d2c4c78a4b3e52b28641781106ebc4873ce8fdb83eb1019c116f772be23e3c1 , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
sudo-1.9.15p5-1.ph3.x86_64.rpm | size : 3.0M , sha256 : e14b8d84898d61fab6f20e03a54b729a823720f9fe23758ec44fcdbcdc8e9d71 , build time : Tue, 16 Jan 2024 02:27:10 UTC
  
nss-3.44-12.ph3.x86_64.rpm | size : 920K , sha256 : b9f00bfdad419da46cc281715db65468682b3ce2bea38d561f32449a95bc6528 , build time : Tue, 16 Jan 2024 02:24:03 UTC
  
nss-devel-3.44-12.ph3.x86_64.rpm | size : 504K , sha256 : 7607bb3efe73ae02a3958d4b55357ad6eedb31ff4efa38558de626a662ba402e , build time : Tue, 16 Jan 2024 02:24:03 UTC
  
nss-libs-3.44-12.ph3.x86_64.rpm | size : 912K , sha256 : 11d65dbe12abf7dc499f6082177f4696aaf9217386c7ec6cbd606b3b865a6fb1 , build time : Tue, 16 Jan 2024 02:24:03 UTC
  
linux-rt-4.19.303-1.ph3.x86_64.rpm | size : 21M , sha256 : 251f94bafb434935e0686102373e02ecde3c8891cba4b844d1538b906c6b98ae , build time : Tue, 16 Jan 2024 03:48:53 UTC
  
linux-rt-devel-4.19.303-1.ph3.x86_64.rpm | size : 13M , sha256 : 628b2d5cc644208886378ebbe9bac81988d0f0dfe2ffbfcc1169ee5e7f9fe2d5 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-docs-4.19.303-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 0f03ad601be6680e050233525518136a97c974edaa7529ecf2e6a2bb26a28a68 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.303-1.ph3.x86_64.rpm | size : 220K , sha256 : c3625c5bfca42d49b27cb4c544287181c1c8962699d8247415844f91bd2d5542 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.303-1.ph3.x86_64.rpm | size : 220K , sha256 : fd7f4bc7dad3ca55357de76d0677b476190766cea800f13553bb53dca939d7ca , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.303-1.ph3.x86_64.rpm | size : 224K , sha256 : d5dc5192cd5813028a6b1759945e8b08bb6b16ab5890293f0ade56b167e640e1 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.303-1.ph3.x86_64.rpm | size : 228K , sha256 : 71ae6724fab95537ba3bcc87ac6bfcbc07318ddf4d5b08d88386f6f413249273 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.303-1.ph3.x86_64.rpm | size : 84K , sha256 : 968ca9b23edbede98d4fb2d33d2fd5d7f62ec690505315dcce3cacbe476cd67a , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.303-1.ph3.x86_64.rpm | size : 92K , sha256 : dee405a66ac15899d179f1174b1b715cae4c1cbc1a07ecc43785d0646137b6c1 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.303-1.ph3.x86_64.rpm | size : 92K , sha256 : cc6ba0a873088b24baf2ba821f15ae4c8d14cfde005fe9bcb30d0ccc333a87d8 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.303-1.ph3.x86_64.rpm | size : 100K , sha256 : 99e52503a30d752a623170a13f66a15a28171bb800f613185907364e5aad449b , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.303-1.ph3.x86_64.rpm | size : 104K , sha256 : dba67a1df0fde39eb14138dbcd503fdb1064d180cdba9ccfe091c0a468466c51 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.303-1.ph3.x86_64.rpm | size : 416K , sha256 : 4b893426ff8a00895aeac23155d99c281824c3b0154819ff32969c86fd922057 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.303-1.ph3.x86_64.rpm | size : 432K , sha256 : fb47d74d70cdb23c4ff88fcf1f6cb9c55d07cfdfa38ccd333974a6dda843002c , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.303-1.ph3.x86_64.rpm | size : 344K , sha256 : 6758617d02c97bd335b5a0349260fa834552b7ec17dd07fb76a2195901ab4ffe , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.303-1.ph3.x86_64.rpm | size : 372K , sha256 : 56b0907ac92ce6dc7bae4720b021a9361ee654b26a4e8b2f46188b4b2eaa4f56 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.303-1.ph3.x86_64.rpm | size : 376K , sha256 : f9e6da4518f015d78d67bfde32de5d7de581467c66914eb7511ac959d99c0864 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-esx-4.19.303-1.ph3.x86_64.rpm | size : 12M , sha256 : bb9045cf5eeb151bd44121d4429bf88c95e79511cda17a573017feb270953a6b , build time : Tue, 16 Jan 2024 03:47:33 UTC
  
linux-esx-devel-4.19.303-1.ph3.x86_64.rpm | size : 13M , sha256 : 33b37f444f06f4fedae13c8fee7a7b439e07bccdcc0e5319881296e89bb4cd11 , build time : Tue, 16 Jan 2024 03:00:36 UTC
  
linux-esx-docs-4.19.303-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 295abb30fa421a22f69e5874dfa7b73156591b892ac240b63238dac59a1a371f , build time : Tue, 16 Jan 2024 03:00:36 UTC
  
linux-esx-hmacgen-4.19.303-1.ph3.x86_64.rpm | size : 52K , sha256 : 738a4da4845d2e4c78265eebf0ab0e85b4d4f5f5db60425417c02ba05dc6d11a , build time : Tue, 16 Jan 2024 03:00:36 UTC
  
linux-4.19.303-1.ph3.x86_64.rpm | size : 23M , sha256 : ab1571400a81c18db9a67147cbb6f9c11d4544ab309826045d688eb4ce25d835 , build time : Tue, 16 Jan 2024 03:48:39 UTC
  
linux-api-headers-4.19.303-1.ph3.noarch.rpm | size : 1.4M , sha256 : 1a7d6bc7877faab6d11449c983347f88b5f09bfbd5dabfc9faebe70025f49323 , build time : Tue, 16 Jan 2024 02:18:46 UTC
  
linux-aws-4.19.303-1.ph3.x86_64.rpm | size : 17M , sha256 : c14c7b16144330d96833af5711b546b5dff3ceb288ed8c5fbd4205686703d2ee , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-aws-devel-4.19.303-1.ph3.x86_64.rpm | size : 13M , sha256 : e692d9a285b937e4ad9995a323581a93886ec2fa8c6792e7eba0ce7342265b42 , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-aws-docs-4.19.303-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 77983f113da43f3ea0e84c0e3e7c372bb6c248770a5ec6d9e1e170cf16363127 , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-aws-drivers-gpu-4.19.303-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 0854556e1f49380f44c9236e12aa9c738ba6f1030027130d1d01af7a78d96ee3 , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-aws-hmacgen-4.19.303-1.ph3.x86_64.rpm | size : 32K , sha256 : 962f40258724af68bbab6e49bedd98132151f2de8862e1c8c0665ea07090f22f , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-aws-oprofile-4.19.303-1.ph3.x86_64.rpm | size : 48K , sha256 : d102d83d6a9cd46d0ab0c1b2ee55ecc45dbaf5a615c08264ded7a0480c0c82ec , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-aws-sound-4.19.303-1.ph3.x86_64.rpm | size : 260K , sha256 : 4d2c4c78a4b3e52b28641781106ebc4873ce8fdb83eb1019c116f772be23e3c1 , build time : Tue, 16 Jan 2024 03:02:16 UTC
  
linux-devel-4.19.303-1.ph3.x86_64.rpm | size : 13M , sha256 : 4e097992d64d551891108138f089d4b10e4b643e97f6937836f07ad402cc098a , build time : Tue, 16 Jan 2024 03:06:09 UTC
  
linux-docs-4.19.303-1.ph3.x86_64.rpm | size : 8.3M , sha256 : a8e3793f0294d316dd7fb4187a8c7b65c78fbfa871525d9d04c814dc8484e45f , build time : Tue, 16 Jan 2024 03:06:09 UTC
  
linux-drivers-gpu-4.19.303-1.ph3.x86_64.rpm | size : 1.6M , sha256 : c1d73de97f6a75fc7ce64652060e71b5686b0551b5657e7d1beefbc62c5c89a6 , build time : Tue, 16 Jan 2024 03:06:09 UTC
  
linux-drivers-intel-sgx-4.19.303-1.ph3.x86_64.rpm | size : 64K , sha256 : 606ead1016f9a77a60f998791e3b2e22466276d2f50d14b86ce8647f6b43ea3d , build time : Tue, 16 Jan 2024 03:06:09 UTC
  
linux-drivers-sound-4.19.303-1.ph3.x86_64.rpm | size : 572K , sha256 : f3a2cd5584c997b9a93226d154aa4b31b4bb87ff341201f67b2f2cfa2fd658c9 , build time : Tue, 16 Jan 2024 03:06:09 UTC
  
linux-esx-4.19.303-1.ph3.x86_64.rpm | size : 12M , sha256 : bb9045cf5eeb151bd44121d4429bf88c95e79511cda17a573017feb270953a6b , build time : Tue, 16 Jan 2024 03:47:33 UTC
  
linux-esx-devel-4.19.303-1.ph3.x86_64.rpm | size : 13M , sha256 : 33b37f444f06f4fedae13c8fee7a7b439e07bccdcc0e5319881296e89bb4cd11 , build time : Tue, 16 Jan 2024 03:00:36 UTC
  
linux-esx-docs-4.19.303-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 295abb30fa421a22f69e5874dfa7b73156591b892ac240b63238dac59a1a371f , build time : Tue, 16 Jan 2024 03:00:36 UTC
  
linux-esx-hmacgen-4.19.303-1.ph3.x86_64.rpm | size : 52K , sha256 : 738a4da4845d2e4c78265eebf0ab0e85b4d4f5f5db60425417c02ba05dc6d11a , build time : Tue, 16 Jan 2024 03:00:36 UTC
  
linux-hmacgen-4.19.303-1.ph3.x86_64.rpm | size : 52K , sha256 : ed9e06290cb845e1e4e2855edd81f9933bc735376aaf8cb9f09f91d59bc8a671 , build time : Tue, 16 Jan 2024 03:06:09 UTC
  
linux-oprofile-4.19.303-1.ph3.x86_64.rpm | size : 68K , sha256 : 10eab9319c26a48c348616568fba2a90594a1ab25a59707dfc0e590cc0d19cc6 , build time : Tue, 16 Jan 2024 03:06:09 UTC
  
linux-python3-perf-4.19.303-1.ph3.x86_64.rpm | size : 172K , sha256 : 9c7c8a4fe49f1f06acb3d3e36d8954ea7760f960da388e052cf03931f0bb9c16 , build time : Tue, 16 Jan 2024 03:06:09 UTC
  
linux-rt-4.19.303-1.ph3.x86_64.rpm | size : 21M , sha256 : 251f94bafb434935e0686102373e02ecde3c8891cba4b844d1538b906c6b98ae , build time : Tue, 16 Jan 2024 03:48:53 UTC
  
linux-rt-devel-4.19.303-1.ph3.x86_64.rpm | size : 13M , sha256 : 628b2d5cc644208886378ebbe9bac81988d0f0dfe2ffbfcc1169ee5e7f9fe2d5 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-docs-4.19.303-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 0f03ad601be6680e050233525518136a97c974edaa7529ecf2e6a2bb26a28a68 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.303-1.ph3.x86_64.rpm | size : 220K , sha256 : c3625c5bfca42d49b27cb4c544287181c1c8962699d8247415844f91bd2d5542 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.303-1.ph3.x86_64.rpm | size : 220K , sha256 : fd7f4bc7dad3ca55357de76d0677b476190766cea800f13553bb53dca939d7ca , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.303-1.ph3.x86_64.rpm | size : 224K , sha256 : d5dc5192cd5813028a6b1759945e8b08bb6b16ab5890293f0ade56b167e640e1 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.303-1.ph3.x86_64.rpm | size : 228K , sha256 : 71ae6724fab95537ba3bcc87ac6bfcbc07318ddf4d5b08d88386f6f413249273 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.303-1.ph3.x86_64.rpm | size : 84K , sha256 : 968ca9b23edbede98d4fb2d33d2fd5d7f62ec690505315dcce3cacbe476cd67a , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.303-1.ph3.x86_64.rpm | size : 92K , sha256 : dee405a66ac15899d179f1174b1b715cae4c1cbc1a07ecc43785d0646137b6c1 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.303-1.ph3.x86_64.rpm | size : 92K , sha256 : cc6ba0a873088b24baf2ba821f15ae4c8d14cfde005fe9bcb30d0ccc333a87d8 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.303-1.ph3.x86_64.rpm | size : 100K , sha256 : 99e52503a30d752a623170a13f66a15a28171bb800f613185907364e5aad449b , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.303-1.ph3.x86_64.rpm | size : 104K , sha256 : dba67a1df0fde39eb14138dbcd503fdb1064d180cdba9ccfe091c0a468466c51 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.303-1.ph3.x86_64.rpm | size : 416K , sha256 : 4b893426ff8a00895aeac23155d99c281824c3b0154819ff32969c86fd922057 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.303-1.ph3.x86_64.rpm | size : 432K , sha256 : fb47d74d70cdb23c4ff88fcf1f6cb9c55d07cfdfa38ccd333974a6dda843002c , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.303-1.ph3.x86_64.rpm | size : 344K , sha256 : 6758617d02c97bd335b5a0349260fa834552b7ec17dd07fb76a2195901ab4ffe , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.303-1.ph3.x86_64.rpm | size : 372K , sha256 : 56b0907ac92ce6dc7bae4720b021a9361ee654b26a4e8b2f46188b4b2eaa4f56 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.303-1.ph3.x86_64.rpm | size : 376K , sha256 : f9e6da4518f015d78d67bfde32de5d7de581467c66914eb7511ac959d99c0864 , build time : Tue, 16 Jan 2024 03:06:42 UTC
  
linux-secure-4.19.303-1.ph3.x86_64.rpm | size : 24M , sha256 : 89a9c9416d64117e7aa23585461af2f230c9c23e944295e2909fb044d45e877f , build time : Tue, 16 Jan 2024 03:47:47 UTC
  
linux-secure-devel-4.19.303-1.ph3.x86_64.rpm | size : 13M , sha256 : 48d35c6a58e637c328630d365b449a3a5cd7dfd0cb26e010c5c1fff95a272520 , build time : Tue, 16 Jan 2024 03:03:00 UTC
  
linux-secure-docs-4.19.303-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 30277d80eb6925a1f755c3678acaa5ed3634ca411ae9927cd9c1b129d60ca4b3 , build time : Tue, 16 Jan 2024 03:03:00 UTC
  
linux-secure-hmacgen-4.19.303-1.ph3.x86_64.rpm | size : 40K , sha256 : 61e75bc80fac0c8abaf7751a278df64eefcc293a8466a83d16a22060001fed44 , build time : Tue, 16 Jan 2024 03:03:00 UTC
  
linux-secure-lkcm-4.19.303-1.ph3.x86_64.rpm | size : 40K , sha256 : a2a96ac6a8cf479608c15c19d9451e5957695e869654ae35b5064425468d9319 , build time : Tue, 16 Jan 2024 03:03:00 UTC
  
linux-tools-4.19.303-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 4a34a014e8c0c11812ba0a8917f8858ba2527196a85f6c1075ca047ff72ac544 , build time : Tue, 16 Jan 2024 03:06:09 UTC
  
linux-secure-4.19.303-1.ph3.x86_64.rpm | size : 24M , sha256 : 89a9c9416d64117e7aa23585461af2f230c9c23e944295e2909fb044d45e877f , build time : Tue, 16 Jan 2024 03:47:47 UTC
  
linux-secure-devel-4.19.303-1.ph3.x86_64.rpm | size : 13M , sha256 : 48d35c6a58e637c328630d365b449a3a5cd7dfd0cb26e010c5c1fff95a272520 , build time : Tue, 16 Jan 2024 03:03:00 UTC
  
linux-secure-docs-4.19.303-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 30277d80eb6925a1f755c3678acaa5ed3634ca411ae9927cd9c1b129d60ca4b3 , build time : Tue, 16 Jan 2024 03:03:00 UTC
  
linux-secure-hmacgen-4.19.303-1.ph3.x86_64.rpm | size : 40K , sha256 : 61e75bc80fac0c8abaf7751a278df64eefcc293a8466a83d16a22060001fed44 , build time : Tue, 16 Jan 2024 03:03:00 UTC
  
linux-secure-lkcm-4.19.303-1.ph3.x86_64.rpm | size : 40K , sha256 : a2a96ac6a8cf479608c15c19d9451e5957695e869654ae35b5064425468d9319 , build time : Tue, 16 Jan 2024 03:03:00 UTC
