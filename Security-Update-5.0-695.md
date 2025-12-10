



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-0695
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2025-11-30
  
Affected Release: 5.0

## Details
  
Updates of ['linux-esx', 'linux', 'wireshark'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2025-38704](https://nvd.nist.gov/vuln/detail/CVE-2025-38704)']
  
linux - ['[CVE-2025-38704](https://nvd.nist.gov/vuln/detail/CVE-2025-38704)']

### Moderate
  
wireshark - ['[CVE-2025-13499](https://nvd.nist.gov/vuln/detail/CVE-2025-13499)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.158-9.ph5.x86_64.rpm | size : 17M , sha256 : d06cc70e5d3ff2c2a150fb722c36941952dd495742aa131cdc473847c4ca8cf6 , build time : Sun, 30 Nov 2025 07:40:33 UTC
  
linux-esx-devel-6.1.158-9.ph5.x86_64.rpm | size : 12M , sha256 : d10bff4e0d2b0c9ae5dfea0ff92e2978eabedba9c07c7206fece76f57cf8d854 , build time : Sun, 30 Nov 2025 07:40:33 UTC
  
linux-esx-docs-6.1.158-9.ph5.x86_64.rpm | size : 9.3M , sha256 : 3d09bd34f00305f1152949a2cb0d467b1cdff649e250cd1ebfd8b3249922e545 , build time : Sun, 30 Nov 2025 07:40:33 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-9.0601158009.ph5.x86_64.rpm | size : 232K , sha256 : ad0cdb3e113cf90c1a71eb1a7126cf80f12996e4b34403d0b7513c9a868e02ac , build time : Sun, 30 Nov 2025 08:12:10 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-9.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 039a0d7269d0a9593ce2e2b6be507125a79750c73cf9f8acade0843be9e8a045 , build time : Sun, 30 Nov 2025 08:12:10 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601158009.ph5.x86_64.rpm | size : 96K , sha256 : 1531e8109086ff88b1c4f7140cea139cab326c281eacaabb12f55f844d9ae2cb , build time : Sun, 30 Nov 2025 08:12:10 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 3dcf7c0d1ce01fbd627349e42ef358a3f5a56889a111630aee1662dd599df221 , build time : Sun, 30 Nov 2025 08:12:10 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601158009.ph5.x86_64.rpm | size : 456K , sha256 : b40bfef732f4e892c734c103e06207c66f956e287a048fb60c1bf6e253ddcc14 , build time : Sun, 30 Nov 2025 08:12:59 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 25db937879f9a38e74747c9b261b91903990911ff28506524384079e448004c0 , build time : Sun, 30 Nov 2025 08:12:59 UTC
  
linux-6.1.158-9.ph5.x86_64.rpm | size : 46M , sha256 : 2d6600bce0b8269d3d5455650ad336f89bb6a738d9097d82929bce7e67d4cdca , build time : Sun, 30 Nov 2025 07:40:35 UTC
  
linux-devel-6.1.158-9.ph5.x86_64.rpm | size : 13M , sha256 : ae2c1b88f0b764fbe57be30e3c7794f6764a3528cec4ae903999f3a8c3092077 , build time : Sun, 30 Nov 2025 07:40:35 UTC
  
linux-docs-6.1.158-9.ph5.x86_64.rpm | size : 9.3M , sha256 : 27329180e653dae1693c5588ad16ae675a6f3e2ae4aec4dd32c8928c63a66594 , build time : Sun, 30 Nov 2025 07:40:35 UTC
  
linux-drivers-gpu-6.1.158-9.ph5.x86_64.rpm | size : 5.2M , sha256 : 0d99d35417de3d684cd603c2e2503172c0632f7a0a3dcc3b4187acb55ffce6e0 , build time : Sun, 30 Nov 2025 07:40:35 UTC
  
linux-drivers-intel-i40e-2.22.18-9.0601158009.ph5.x86_64.rpm | size : 268K , sha256 : 8c38c6b074754ce1e8807cfc4dca9a360087645b3d32618563025f32b54c3bf3 , build time : Sun, 30 Nov 2025 08:35:43 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-9.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 0f89f08d1262b0ad07d021815bdd09b70722c687f6490bbc7e6d2660f627e4b6 , build time : Sun, 30 Nov 2025 08:35:43 UTC
  
linux-drivers-intel-iavf-4.9.5-8.0601158009.ph5.x86_64.rpm | size : 108K , sha256 : 0cc7e028ad8c093c14866899856b0a7a1ead2eb12738cfcbb7cafb8f544c3411 , build time : Sun, 30 Nov 2025 08:35:43 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : f4739b3585389b061093e340725643cd57a9aa906c333671a557ef5dbb28528c , build time : Sun, 30 Nov 2025 08:35:43 UTC
  
linux-drivers-intel-ice-1.13.7-8.0601158009.ph5.x86_64.rpm | size : 528K , sha256 : 1198561f9d5ecb1c6a86d406e6f7fe441008a3fc847c5453fcae00a628dab431 , build time : Sun, 30 Nov 2025 08:35:43 UTC
  
linux-drivers-intel-ice-docs-1.13.7-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 41b4ec9ce8d90fac3ae7db0ad2e2b97bf1a9c125fcb858cc2708853b39c58b0b , build time : Sun, 30 Nov 2025 08:35:43 UTC
  
linux-drivers-sound-6.1.158-9.ph5.x86_64.rpm | size : 1012K , sha256 : 21ab0763631276560b590dee04fde510760fe85b53e21845ce689ad31558a62a , build time : Sun, 30 Nov 2025 07:40:35 UTC
  
linux-esx-6.1.158-9.ph5.x86_64.rpm | size : 17M , sha256 : d06cc70e5d3ff2c2a150fb722c36941952dd495742aa131cdc473847c4ca8cf6 , build time : Sun, 30 Nov 2025 07:40:33 UTC
  
linux-esx-devel-6.1.158-9.ph5.x86_64.rpm | size : 12M , sha256 : d10bff4e0d2b0c9ae5dfea0ff92e2978eabedba9c07c7206fece76f57cf8d854 , build time : Sun, 30 Nov 2025 07:40:33 UTC
  
linux-esx-docs-6.1.158-9.ph5.x86_64.rpm | size : 9.3M , sha256 : 3d09bd34f00305f1152949a2cb0d467b1cdff649e250cd1ebfd8b3249922e545 , build time : Sun, 30 Nov 2025 07:40:33 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-9.0601158009.ph5.x86_64.rpm | size : 232K , sha256 : ad0cdb3e113cf90c1a71eb1a7126cf80f12996e4b34403d0b7513c9a868e02ac , build time : Sun, 30 Nov 2025 08:12:10 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-9.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 039a0d7269d0a9593ce2e2b6be507125a79750c73cf9f8acade0843be9e8a045 , build time : Sun, 30 Nov 2025 08:12:10 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-8.0601158009.ph5.x86_64.rpm | size : 96K , sha256 : 1531e8109086ff88b1c4f7140cea139cab326c281eacaabb12f55f844d9ae2cb , build time : Sun, 30 Nov 2025 08:12:10 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 3dcf7c0d1ce01fbd627349e42ef358a3f5a56889a111630aee1662dd599df221 , build time : Sun, 30 Nov 2025 08:12:10 UTC
  
linux-esx-drivers-intel-ice-1.13.7-8.0601158009.ph5.x86_64.rpm | size : 456K , sha256 : b40bfef732f4e892c734c103e06207c66f956e287a048fb60c1bf6e253ddcc14 , build time : Sun, 30 Nov 2025 08:12:59 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 25db937879f9a38e74747c9b261b91903990911ff28506524384079e448004c0 , build time : Sun, 30 Nov 2025 08:12:59 UTC
  
linux-python3-perf-6.1.158-9.ph5.x86_64.rpm | size : 216K , sha256 : c6c598fd238cc3e03e762ce02d77ec319fef1151196348704080fd008b24fb0b , build time : Sun, 30 Nov 2025 07:40:35 UTC
  
linux-rt-6.1.158-9.ph5.x86_64.rpm | size : 33M , sha256 : 04995cfe3674c7435ac55dd16935a30467b7714d533f5be9aed2054433d407d3 , build time : Sun, 30 Nov 2025 07:40:35 UTC
  
linux-rt-devel-6.1.158-9.ph5.x86_64.rpm | size : 12M , sha256 : 372c814c52bba15207a971887ef2ee6b4127f41c06ca4609a346a566646dc1f9 , build time : Sun, 30 Nov 2025 07:40:35 UTC
  
linux-rt-docs-6.1.158-9.ph5.x86_64.rpm | size : 9.3M , sha256 : 3a9a24f8127d766d298b951043d4896f3bed53740913db57cfc5373479f810b8 , build time : Sun, 30 Nov 2025 07:40:35 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-9.0601158009.ph5.x86_64.rpm | size : 252K , sha256 : 544395ba05abcd6242be2ddb3e706eb9389bb6e12cdaf1ed21dc1d1673910c3b , build time : Sun, 30 Nov 2025 08:27:11 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-9.0601158009.ph5.x86_64.rpm | size : 256K , sha256 : 695fdb75841c217ce1a9eea76d0d539a81db71d08773963882c0aad50b5fdb5a , build time : Sun, 30 Nov 2025 08:27:12 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-7.0601158009.ph5.x86_64.rpm | size : 260K , sha256 : 2b9603bcd4c6bf3e951993a24eb7c0f1f4ec2b4e8da5d9f6f3a12b688945bcb1 , build time : Sun, 30 Nov 2025 08:27:12 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-9.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 4576c331d17a14ba00f57c9dc8a21943e3199f878e6920a1513c6eaa39c30290 , build time : Sun, 30 Nov 2025 08:27:11 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-9.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : a0667dbdf954592d1d70607f0ff3de9a7d49b7a908df5957608d9f7564cafc11 , build time : Sun, 30 Nov 2025 08:27:12 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-7.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 5eb8adce4990da54537a557bddb7d55609424e91aa58172d3f59ab3ce49545eb , build time : Sun, 30 Nov 2025 08:27:12 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-6.0601158009.ph5.x86_64.rpm | size : 108K , sha256 : 28b577091eabf6bcd7fe110281748d3ff8772a4d55ee5b308f6f22f6786587af , build time : Sun, 30 Nov 2025 08:28:25 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-8.0601158009.ph5.x86_64.rpm | size : 88K , sha256 : 0d43ce1b75b0107ce6aa4b6013a0f56e1aba1f18d7b2f4dae5010d2366410607 , build time : Sun, 30 Nov 2025 08:28:25 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-8.0601158009.ph5.x86_64.rpm | size : 100K , sha256 : 181f9fe5f80b3f25f14ef675c7f6cbc39e65ddc7ffcab30628d4e226a06d6e4c , build time : Sun, 30 Nov 2025 08:28:25 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-8.0601158009.ph5.x86_64.rpm | size : 104K , sha256 : f872e7ebe6aaac16bb5baec01a69063474cf113b1e9bd90c63689e59c4e2aa86 , build time : Sun, 30 Nov 2025 08:29:20 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-6.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 4c9ca5e35acc091d066734c19270cf93e069e5eeb44b9fcdaf0780ede7992bcc , build time : Sun, 30 Nov 2025 08:28:25 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 3ae33469f44a3cd035585d5952400814ebea2cbacdf12325eb5031ec2285330d , build time : Sun, 30 Nov 2025 08:28:25 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 08b4c1635fbc3d9689900743c78096bdb0c9c681b0443ea67dab2777f134ed4a , build time : Sun, 30 Nov 2025 08:28:25 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 3d044f8a903c660db9829490153dfaffc4b24aab189178dce1d8830f51c96cd4 , build time : Sun, 30 Nov 2025 08:29:20 UTC
  
linux-rt-drivers-intel-ice-1.11.14-8.0601158009.ph5.x86_64.rpm | size : 464K , sha256 : 519eb271cea20441355bf7484f4b186c2f20f33dd5cfc8fe39e39c9b6bed645c , build time : Sun, 30 Nov 2025 08:29:20 UTC
  
linux-rt-drivers-intel-ice-1.12.7-8.0601158009.ph5.x86_64.rpm | size : 484K , sha256 : a2cdb1074494e6afc3fed12d0b3c49b43988615494754660707bdcae5b272ec2 , build time : Sun, 30 Nov 2025 08:29:27 UTC
  
linux-rt-drivers-intel-ice-1.13.7-8.0601158009.ph5.x86_64.rpm | size : 492K , sha256 : 4b8f24f6055d36e28bdf5b12195cd22a00cfb73648501958ca312f73f2bd9ab5 , build time : Sun, 30 Nov 2025 08:30:20 UTC
  
linux-rt-drivers-intel-ice-1.14.9-6.0601158009.ph5.x86_64.rpm | size : 500K , sha256 : 539f1fbbe3dbca522e24c668c896132cc329c2f35420510b4c60d78d19c18bf6 , build time : Sun, 30 Nov 2025 08:30:46 UTC
  
linux-rt-drivers-intel-ice-1.9.11-8.0601158009.ph5.x86_64.rpm | size : 420K , sha256 : dc08370fd018970ef6e0d81239748420a9f1862a3e3f798394b5348287da2e74 , build time : Sun, 30 Nov 2025 08:31:00 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 76dbfda2690d319ced4134cfe4f1795f16056ef2ee48b23f529469ebe21117e7 , build time : Sun, 30 Nov 2025 08:29:20 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 8e815d01143e132498ec7767f944ad68f2c7f951fc88b6f34adb2d188bfbff57 , build time : Sun, 30 Nov 2025 08:29:27 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : 4bbb2ce9b3ef110c716ec7f9ec65434f9a5b26af4159d9bcadc4b76274a41dd8 , build time : Sun, 30 Nov 2025 08:30:20 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-6.0601158009.ph5.x86_64.rpm | size : 52K , sha256 : 928596f4cab99ff682249e7c2ebe678abdda96e095d56c216860ca302457a2fe , build time : Sun, 30 Nov 2025 08:30:46 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-8.0601158009.ph5.x86_64.rpm | size : 12K , sha256 : e8d37adcb32ec32c507e5d064ef8183fcd93aa34d7436839f0187dcb62909afb , build time : Sun, 30 Nov 2025 08:31:00 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.158-9.ph5.x86_64.rpm | size : 80K , sha256 : 71bc69992f21745ba93a2e954ec9e7062aeb2e314f0a33da006015e3fe40a211 , build time : Sun, 30 Nov 2025 07:40:35 UTC
  
linux-tools-6.1.158-9.ph5.x86_64.rpm | size : 2.1M , sha256 : 91be74df578897cb6876b91d346aec2242cf0206a5899bffd68868b2a86f1998 , build time : Sun, 30 Nov 2025 07:40:35 UTC
  
wireshark-4.2.12-3.ph5.x86_64.rpm | size : 29M , sha256 : 05124d27ad8e2893c71d3b4b722e47e85e713d555feac30f8c8ed924182c3f26 , build time : Sun, 30 Nov 2025 07:39:57 UTC
  
wireshark-devel-4.2.12-3.ph5.x86_64.rpm | size : 116K , sha256 : 366d7bad8dabd5897cd299a3e38f1adf4375145dbcb809946b7f347ac233b2f7 , build time : Sun, 30 Nov 2025 07:39:57 UTC
