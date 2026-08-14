



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-91-0242
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2024-04-10
  
Affected Release: 5.0-91

## Details
  
Updates of ['httpd', 'linux-secure', 'linux', 'nghttp2', 'util-linux', 'linux-esx', 'linux-rt'] packages of Photon OS have been released.
## Affected Packages

### Important
  
httpd - ['[CVE-2024-27316](https://nvd.nist.gov/vuln/detail/CVE-2024-27316)']
  
linux-secure - ['[CVE-2023-52452](https://nvd.nist.gov/vuln/detail/CVE-2023-52452)']
  
linux - ['[CVE-2023-52452](https://nvd.nist.gov/vuln/detail/CVE-2023-52452)']
  
linux-esx - ['[CVE-2023-52452](https://nvd.nist.gov/vuln/detail/CVE-2023-52452)']
  
linux-rt - ['[CVE-2023-52452](https://nvd.nist.gov/vuln/detail/CVE-2023-52452)']

### Moderate
  
nghttp2 - ['[CVE-2024-28182](https://nvd.nist.gov/vuln/detail/CVE-2024-28182)']
  
util-linux - ['[CVE-2021-37600](https://nvd.nist.gov/vuln/detail/CVE-2021-37600)', '[CVE-2021-3995](https://nvd.nist.gov/vuln/detail/CVE-2021-3995)', '[CVE-2021-3996](https://nvd.nist.gov/vuln/detail/CVE-2021-3996)']

### Low
  
util-linux - ['[CVE-2024-28085](https://nvd.nist.gov/vuln/detail/CVE-2024-28085)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux', 'linux-esx', 'linux-rt'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
httpd-2.4.59-1.ph5.x86_64.rpm | size : 1.7M , sha256 : 5bd17f579ce9a4dc32a2fcca24a4963a72ece8efd8efbc03c745db6e2375d9aa , build time : Tue, 09 Apr 2024 13:47:45 UTC
  
httpd-devel-2.4.59-1.ph5.x86_64.rpm | size : 180K , sha256 : c30e27698b9e284a9b508262f812983dbed92ea4701bd64455994affab2567a7 , build time : Tue, 09 Apr 2024 13:47:45 UTC
  
httpd-docs-2.4.59-1.ph5.x86_64.rpm | size : 3.8M , sha256 : 2f3e72e5b5ae16fac373c141e262f4e3bdc211610498e9b7892f5d72124e04a4 , build time : Tue, 09 Apr 2024 13:47:45 UTC
  
httpd-mod_jk-1.2.48-11.ph5.x86_64.rpm | size : 188K , sha256 : 0f448df547fbdd92bc07934ca9261d1164f3882c88a7e49668c15ba5c6e2930f , build time : Tue, 09 Apr 2024 14:00:12 UTC
  
httpd-tools-2.4.59-1.ph5.x86_64.rpm | size : 24K , sha256 : 715be6d0186b2cd510eb13d47aaf0553676bda6967a6786e28b93982309e1f68 , build time : Tue, 09 Apr 2024 13:47:45 UTC
  
linux-secure-6.1.81-4.ph5.x86_64.rpm | size : 30M , sha256 : de134292bc79d2c9b5235d51dca6bbe6349c2ddab95a6b92f2e6c568202dfc39 , build time : Tue, 09 Apr 2024 17:20:49 UTC
  
linux-secure-devel-6.1.81-4.ph5.x86_64.rpm | size : 12M , sha256 : a77bdd46a77dffb9e6dde02723d131b231f116752f9b8e4f5ee4d894de43676d , build time : Tue, 09 Apr 2024 13:47:31 UTC
  
linux-secure-docs-6.1.81-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 2562339992e45c52a1b6a78c5723c1c33d15e1c1a34c548e8559943ba65261d7 , build time : Tue, 09 Apr 2024 13:47:31 UTC
  
linux-6.1.81-4.ph5.x86_64.rpm | size : 35M , sha256 : 4a53d1ab142b8f7a8895f5676249e7216f10fdc5b0c0f4ea203aa586618f5975 , build time : Tue, 09 Apr 2024 17:21:14 UTC
  
linux-devel-6.1.81-4.ph5.x86_64.rpm | size : 12M , sha256 : eed13471dbb33b5d30b10d9939c751167293a7c8efb4673d5431d7ca78021233 , build time : Tue, 09 Apr 2024 13:47:46 UTC
  
linux-docs-6.1.81-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 248bf4d77b4dc878538ba1d86b8ee37f0cf4830451b38ed2824a6358e4599eaa , build time : Tue, 09 Apr 2024 13:47:46 UTC
  
linux-drivers-gpu-6.1.81-4.ph5.x86_64.rpm | size : 4.8M , sha256 : 3a773cd86823d8c86bcea8780c355f8b62a808f69c65867466db44f90b041a7e , build time : Tue, 09 Apr 2024 13:47:46 UTC
  
linux-drivers-intel-i40e-2.22.18-3.0601081004.ph5.x86_64.rpm | size : 2.1M , sha256 : e5e5900b3031aed8a99c58f63a3a4f4e04eda2a72f1bad727abfceaf24ecfe8e , build time : Tue, 09 Apr 2024 15:15:15 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : ffac507736474ffbee8a8b5257d2b1e7047a2f7c9bc3621f954e55c4787fbc2b , build time : Tue, 09 Apr 2024 15:15:15 UTC
  
linux-drivers-intel-iavf-4.9.5-3.0601081004.ph5.x86_64.rpm | size : 1.2M , sha256 : ab928e6481809257f71a620dbed9472e562b2d91f5eaa92fdcd0c25fe5c46943 , build time : Tue, 09 Apr 2024 15:15:15 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : b23b3cbf9ad1ffad1ec37385809c41577bbc5368eaeb8634dee161c393ba842d , build time : Tue, 09 Apr 2024 15:15:15 UTC
  
linux-drivers-intel-ice-1.13.7-3.0601081004.ph5.x86_64.rpm | size : 7.7M , sha256 : 8bae16f87f08f29e2bb7589f9efbcde15077713dcc85489d1a4a153494f4efc2 , build time : Tue, 09 Apr 2024 15:15:15 UTC
  
linux-drivers-intel-ice-docs-1.13.7-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 44b1f9fe6d2c45b9d791a6d294ddaa4fa3ba131e3df7cf1514946927b6470347 , build time : Tue, 09 Apr 2024 15:15:15 UTC
  
linux-drivers-sound-6.1.81-4.ph5.x86_64.rpm | size : 728K , sha256 : dfac75b8638095beb16b4a463f324f45d7394ac6376ed04aa6a7d91fd8002366 , build time : Tue, 09 Apr 2024 13:47:46 UTC
  
linux-esx-6.1.81-4.ph5.x86_64.rpm | size : 17M , sha256 : e178e8b581a2d1ef6a7d23d5311b88142d73c909644fd5f5b00c3e092b9e9f22 , build time : Tue, 09 Apr 2024 17:20:59 UTC
  
linux-esx-devel-6.1.81-4.ph5.x86_64.rpm | size : 12M , sha256 : 974c0b805f64fce715d53238cbe023fe9201b8735336fc23149bc444610a235b , build time : Tue, 09 Apr 2024 13:47:51 UTC
  
linux-esx-docs-6.1.81-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 391cbd1b74c6d681053e81735406a41c6810e392915604e1a850519427ec534c , build time : Tue, 09 Apr 2024 13:47:51 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-3.0601081004.ph5.x86_64.rpm | size : 1.9M , sha256 : e89140995239edf91aebce5896786eabb1f6aa7a14e5d2b43b93acb3caed5c4f , build time : Tue, 09 Apr 2024 14:45:45 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 4d7534fea2d04b5a00acc827a6bfb3f9b8b7db46ba1f7cbe142e1a816f35a507 , build time : Tue, 09 Apr 2024 14:45:45 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-3.0601081004.ph5.x86_64.rpm | size : 1.1M , sha256 : e06abda7cd815a81ee2d923ec67cbaaa71c5aa36fe1da9497d186b324c7cb9e9 , build time : Tue, 09 Apr 2024 14:45:45 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 23706a7730aba285849307dd104e3952617bac73160967d8a6b677ec70a2d206 , build time : Tue, 09 Apr 2024 14:45:45 UTC
  
linux-esx-drivers-intel-ice-1.13.7-3.0601081004.ph5.x86_64.rpm | size : 7.0M , sha256 : 90eef724e9e4cf92858cfbc65b1476b23b18013f7b3e9f68df6e8a5f1bcfbe94 , build time : Tue, 09 Apr 2024 14:45:45 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 06082f3345fdcd7a4f0ae87d5395090ef130d01ecfce9ca27624e109dbe15f38 , build time : Tue, 09 Apr 2024 14:45:45 UTC
  
linux-python3-perf-6.1.81-4.ph5.x86_64.rpm | size : 204K , sha256 : 372b9d9d7e54af7d4be23cc4d5c3337bcf7d781f191dc57fc2ee5f7a03da77f3 , build time : Tue, 09 Apr 2024 13:47:46 UTC
  
linux-rt-6.1.81-5.ph5.x86_64.rpm | size : 33M , sha256 : 7c2f4bb388c03fa0fb9f237cd79e27913bce81ed74369825d6d9510f153894d5 , build time : Tue, 09 Apr 2024 17:20:49 UTC
  
linux-rt-devel-6.1.81-5.ph5.x86_64.rpm | size : 12M , sha256 : a92f09556e7166f1885bf5dc8ef003572af6bb28ca66fd40729475489700c48a , build time : Tue, 09 Apr 2024 13:48:21 UTC
  
linux-rt-docs-6.1.81-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 0f0a66fbba57ad1fa5ef7a46141f9c62fbd22403000280ccbb42e951b7602b96 , build time : Tue, 09 Apr 2024 13:48:21 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-3.0601081005.ph5.x86_64.rpm | size : 2.5M , sha256 : 7b028299963b77fffecfee98961d63b9f7aac7b0a879c00697aa5eb429766ab1 , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-3.0601081005.ph5.x86_64.rpm | size : 2.6M , sha256 : b7176599a397c9f773b233f0690ddae358b8e5fe70fe7ad11df8efaf9e36af6a , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : 44708d6ba324b7fc48c9e08352bce90ada271c844eb9160296edafc37c536ce3 , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : ba1dbd4409695665ef1177ed845da8149c4a583173b3d5e6e46d6ef21a3d6ae2 , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-3.0601081005.ph5.x86_64.rpm | size : 1.1M , sha256 : ca6d7483d72039056871bf7564cdcfa51f1c43986bc89e4536c5023bee7e39f3 , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-3.0601081005.ph5.x86_64.rpm | size : 1.2M , sha256 : bd3b453d0fc285a9fc5018ed9703e529a57b5cadcc0ccbcc0ebba00ad88b270b , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-3.0601081005.ph5.x86_64.rpm | size : 1.3M , sha256 : 5d23ad635e0ee4d2019f9187a5d067bb93c57dc323962290431269b9d2c559ff , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : 4492e9b79bf21278e656db43424dcb78e699502536859209d49bc697be0158fa , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : 069673ace6f16fcb1c634dd9744ff7630c95a2a651c9b16c176ca94aba3d291d , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : e756c6907810f12e7095f394028e1cab61e9f73b17622d05b3c9e83eb17385db , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-ice-1.11.14-3.0601081005.ph5.x86_64.rpm | size : 6.9M , sha256 : d501f47b666566f5c444a0f890ac3616962aecfb55aa28e870686be440e4d3dd , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-ice-1.12.7-3.0601081005.ph5.x86_64.rpm | size : 7.6M , sha256 : 696a38be864d520c859eaa851bf07f3a646bafea72c7c545246dd7018a8eaaca , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-ice-1.13.7-3.0601081005.ph5.x86_64.rpm | size : 7.8M , sha256 : 337cb0cc7f96a17f69951b92c602e819750f99f9318e70a9651c2cb2adfebdaa , build time : Tue, 09 Apr 2024 15:03:48 UTC
  
linux-rt-drivers-intel-ice-1.9.11-3.0601081005.ph5.x86_64.rpm | size : 6.2M , sha256 : 609c073c440a5ed1f15875391dc94023de1cbb290fc7bcdfc211fb50f024c358 , build time : Tue, 09 Apr 2024 15:03:52 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : 5a94a8540cc8f279ffee099a0db3a536bbee20f1ef099c6079d9495bd1ef6e9a , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : add0e5ffc71703921c33e0355810b534bd90993f9a9262a46bd61f5e855253fb , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : f44eb0221da05455d3068d0268f289f45eb38ea67c11635b387b31773aab61b0 , build time : Tue, 09 Apr 2024 15:03:48 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : c0e787e795ffd4ef1645b89d78b5a89e60d435be9af029fbc2b1be3b363ed501 , build time : Tue, 09 Apr 2024 15:03:52 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.81-5.ph5.x86_64.rpm | size : 96K , sha256 : 18453c98024068d9308d341ea79c90a744f62d11d23272b63344775c0f365e8f , build time : Tue, 09 Apr 2024 13:48:21 UTC
  
linux-secure-6.1.81-4.ph5.x86_64.rpm | size : 30M , sha256 : de134292bc79d2c9b5235d51dca6bbe6349c2ddab95a6b92f2e6c568202dfc39 , build time : Tue, 09 Apr 2024 17:20:49 UTC
  
linux-secure-devel-6.1.81-4.ph5.x86_64.rpm | size : 12M , sha256 : a77bdd46a77dffb9e6dde02723d131b231f116752f9b8e4f5ee4d894de43676d , build time : Tue, 09 Apr 2024 13:47:31 UTC
  
linux-secure-docs-6.1.81-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 2562339992e45c52a1b6a78c5723c1c33d15e1c1a34c548e8559943ba65261d7 , build time : Tue, 09 Apr 2024 13:47:31 UTC
  
linux-tools-6.1.81-4.ph5.x86_64.rpm | size : 2.2M , sha256 : 5c53bbcea4f734cff340aa5f7c87a7613ad1138000459a9a9e90ff4d613acdbe , build time : Tue, 09 Apr 2024 13:47:46 UTC
  
nghttp2-1.57.0-2.ph5.x86_64.rpm | size : 136K , sha256 : ce32b8a60e512386c5887867b3a1b682ca72d0f8151506ad1c31d837cc072972 , build time : Tue, 09 Apr 2024 13:46:45 UTC
  
nghttp2-devel-1.57.0-2.ph5.x86_64.rpm | size : 44K , sha256 : 0f468033f24b0e8f9fccdcefc43e85a86ed9d51de1877b84420a899d5d3b1ea7 , build time : Tue, 09 Apr 2024 13:46:45 UTC
  
util-linux-2.38-4.ph5.x86_64.rpm | size : 1.8M , sha256 : d321f6df87035917a8019c2253c13372ceebd303a9c1ab152e6831ad589a9d2c , build time : Tue, 09 Apr 2024 13:44:30 UTC
  
util-linux-devel-2.38-4.ph5.x86_64.rpm | size : 48K , sha256 : 3d1f1b9d658f86c039f060837cbbc4b3faab7e0b34c8c4c107feb46ea8029a92 , build time : Tue, 09 Apr 2024 13:44:30 UTC
  
util-linux-lang-2.38-4.ph5.x86_64.rpm | size : 1.3M , sha256 : adfd03e1c8b7567618bc24e4ea97b5fb795c2a6641c5c1aa94cc5fff6fb85b85 , build time : Tue, 09 Apr 2024 13:44:30 UTC
  
util-linux-libs-2.38-4.ph5.x86_64.rpm | size : 280K , sha256 : 35bbe90e156b226179d01414660b2d5adfff8087c1659c9c7bba250e17329037 , build time : Tue, 09 Apr 2024 13:44:30 UTC
  
linux-esx-6.1.81-4.ph5.x86_64.rpm | size : 17M , sha256 : e178e8b581a2d1ef6a7d23d5311b88142d73c909644fd5f5b00c3e092b9e9f22 , build time : Tue, 09 Apr 2024 17:20:59 UTC
  
linux-esx-devel-6.1.81-4.ph5.x86_64.rpm | size : 12M , sha256 : 974c0b805f64fce715d53238cbe023fe9201b8735336fc23149bc444610a235b , build time : Tue, 09 Apr 2024 13:47:51 UTC
  
linux-esx-docs-6.1.81-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 391cbd1b74c6d681053e81735406a41c6810e392915604e1a850519427ec534c , build time : Tue, 09 Apr 2024 13:47:51 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-3.0601081004.ph5.x86_64.rpm | size : 1.9M , sha256 : e89140995239edf91aebce5896786eabb1f6aa7a14e5d2b43b93acb3caed5c4f , build time : Tue, 09 Apr 2024 14:45:45 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 4d7534fea2d04b5a00acc827a6bfb3f9b8b7db46ba1f7cbe142e1a816f35a507 , build time : Tue, 09 Apr 2024 14:45:45 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-3.0601081004.ph5.x86_64.rpm | size : 1.1M , sha256 : e06abda7cd815a81ee2d923ec67cbaaa71c5aa36fe1da9497d186b324c7cb9e9 , build time : Tue, 09 Apr 2024 14:45:45 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 23706a7730aba285849307dd104e3952617bac73160967d8a6b677ec70a2d206 , build time : Tue, 09 Apr 2024 14:45:45 UTC
  
linux-esx-drivers-intel-ice-1.13.7-3.0601081004.ph5.x86_64.rpm | size : 7.0M , sha256 : 90eef724e9e4cf92858cfbc65b1476b23b18013f7b3e9f68df6e8a5f1bcfbe94 , build time : Tue, 09 Apr 2024 14:45:45 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-3.0601081004.ph5.x86_64.rpm | size : 12K , sha256 : 06082f3345fdcd7a4f0ae87d5395090ef130d01ecfce9ca27624e109dbe15f38 , build time : Tue, 09 Apr 2024 14:45:45 UTC
  
linux-rt-6.1.81-5.ph5.x86_64.rpm | size : 33M , sha256 : 7c2f4bb388c03fa0fb9f237cd79e27913bce81ed74369825d6d9510f153894d5 , build time : Tue, 09 Apr 2024 17:20:49 UTC
  
linux-rt-devel-6.1.81-5.ph5.x86_64.rpm | size : 12M , sha256 : a92f09556e7166f1885bf5dc8ef003572af6bb28ca66fd40729475489700c48a , build time : Tue, 09 Apr 2024 13:48:21 UTC
  
linux-rt-docs-6.1.81-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 0f0a66fbba57ad1fa5ef7a46141f9c62fbd22403000280ccbb42e951b7602b96 , build time : Tue, 09 Apr 2024 13:48:21 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-3.0601081005.ph5.x86_64.rpm | size : 2.5M , sha256 : 7b028299963b77fffecfee98961d63b9f7aac7b0a879c00697aa5eb429766ab1 , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-3.0601081005.ph5.x86_64.rpm | size : 2.6M , sha256 : b7176599a397c9f773b233f0690ddae358b8e5fe70fe7ad11df8efaf9e36af6a , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : 44708d6ba324b7fc48c9e08352bce90ada271c844eb9160296edafc37c536ce3 , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : ba1dbd4409695665ef1177ed845da8149c4a583173b3d5e6e46d6ef21a3d6ae2 , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-3.0601081005.ph5.x86_64.rpm | size : 1.1M , sha256 : ca6d7483d72039056871bf7564cdcfa51f1c43986bc89e4536c5023bee7e39f3 , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-3.0601081005.ph5.x86_64.rpm | size : 1.2M , sha256 : bd3b453d0fc285a9fc5018ed9703e529a57b5cadcc0ccbcc0ebba00ad88b270b , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-3.0601081005.ph5.x86_64.rpm | size : 1.3M , sha256 : 5d23ad635e0ee4d2019f9187a5d067bb93c57dc323962290431269b9d2c559ff , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : 4492e9b79bf21278e656db43424dcb78e699502536859209d49bc697be0158fa , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : 069673ace6f16fcb1c634dd9744ff7630c95a2a651c9b16c176ca94aba3d291d , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : e756c6907810f12e7095f394028e1cab61e9f73b17622d05b3c9e83eb17385db , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-ice-1.11.14-3.0601081005.ph5.x86_64.rpm | size : 6.9M , sha256 : d501f47b666566f5c444a0f890ac3616962aecfb55aa28e870686be440e4d3dd , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-ice-1.12.7-3.0601081005.ph5.x86_64.rpm | size : 7.6M , sha256 : 696a38be864d520c859eaa851bf07f3a646bafea72c7c545246dd7018a8eaaca , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-ice-1.13.7-3.0601081005.ph5.x86_64.rpm | size : 7.8M , sha256 : 337cb0cc7f96a17f69951b92c602e819750f99f9318e70a9651c2cb2adfebdaa , build time : Tue, 09 Apr 2024 15:03:48 UTC
  
linux-rt-drivers-intel-ice-1.9.11-3.0601081005.ph5.x86_64.rpm | size : 6.2M , sha256 : 609c073c440a5ed1f15875391dc94023de1cbb290fc7bcdfc211fb50f024c358 , build time : Tue, 09 Apr 2024 15:03:52 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : 5a94a8540cc8f279ffee099a0db3a536bbee20f1ef099c6079d9495bd1ef6e9a , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : add0e5ffc71703921c33e0355810b534bd90993f9a9262a46bd61f5e855253fb , build time : Tue, 09 Apr 2024 15:02:38 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : f44eb0221da05455d3068d0268f289f45eb38ea67c11635b387b31773aab61b0 , build time : Tue, 09 Apr 2024 15:03:48 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-3.0601081005.ph5.x86_64.rpm | size : 12K , sha256 : c0e787e795ffd4ef1645b89d78b5a89e60d435be9af029fbc2b1be3b363ed501 , build time : Tue, 09 Apr 2024 15:03:52 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.81-5.ph5.x86_64.rpm | size : 96K , sha256 : 18453c98024068d9308d341ea79c90a744f62d11d23272b63344775c0f365e8f , build time : Tue, 09 Apr 2024 13:48:21 UTC
