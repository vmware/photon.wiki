



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-91-0545
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2025-07-01
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux-esx', 'krb5', 'linux', 'libarchive'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
krb5 - ['[CVE-2024-3596](https://nvd.nist.gov/vuln/detail/CVE-2024-3596)']

### Important
  
linux-esx - ['[CVE-2025-21969](https://nvd.nist.gov/vuln/detail/CVE-2025-21969)']
  
linux - ['[CVE-2025-21969](https://nvd.nist.gov/vuln/detail/CVE-2025-21969)']
  
libarchive - ['[CVE-2025-5914](https://nvd.nist.gov/vuln/detail/CVE-2025-5914)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.141-5.ph5.x86_64.rpm | size : 17M , sha256 : 07e8a99438be47bb2e4187c41fccf8caa7982536f178ac8e78559276fc985c71 , build time : Tue, 01 Jul 2025 11:07:41 UTC
  
linux-esx-devel-6.1.141-5.ph5.x86_64.rpm | size : 12M , sha256 : a20ebce0fe0b5360aa4b6907094f064d62f3e73c683f3d980e49cd1a726390d6 , build time : Tue, 01 Jul 2025 11:07:41 UTC
  
linux-esx-docs-6.1.141-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 7058af05812e8256a5a34337805a6cd47d0493198b74151473d883d53d83f77d , build time : Tue, 01 Jul 2025 11:07:41 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-6.0601141005.ph5.x86_64.rpm | size : 228K , sha256 : d2d6404eda2102bd708c3d7f1985023d6f7867633c8d7ab4cc3915af481b3e44 , build time : Tue, 01 Jul 2025 11:50:07 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-6.0601141005.ph5.x86_64.rpm | size : 12K , sha256 : 60746396b6d2fd997608bddec8aa73b6bf28146f6663fe7fdff1351820b94522 , build time : Tue, 01 Jul 2025 11:50:07 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-6.0601141005.ph5.x86_64.rpm | size : 96K , sha256 : 2b9b489259748b988d2e993ff54c00e264dd4713575d7d0064336890388a288b , build time : Tue, 01 Jul 2025 11:50:07 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-6.0601141005.ph5.x86_64.rpm | size : 12K , sha256 : 3f71a62de5e2fcab6d2c2c83792641c64375696bc0ace75a3514a722d6c771ad , build time : Tue, 01 Jul 2025 11:50:07 UTC
  
linux-esx-drivers-intel-ice-1.13.7-6.0601141005.ph5.x86_64.rpm | size : 456K , sha256 : c80083d41f20172e90ad166e48ae77f394a0738685ce0712b0aae807f03b3b60 , build time : Tue, 01 Jul 2025 11:50:07 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-6.0601141005.ph5.x86_64.rpm | size : 12K , sha256 : d9049eb2de35164e096b1863a7a0dc7b45141b464d665d49c7270221a35359d9 , build time : Tue, 01 Jul 2025 11:50:07 UTC
  
krb5-1.20.2-7.ph5.x86_64.rpm | size : 1.2M , sha256 : eafdd256d041f3e31a3ef450f9037d558d4bd6921bf852d0e631b3f3c88760ed , build time : Tue, 01 Jul 2025 11:05:15 UTC
  
krb5-devel-1.20.2-7.ph5.x86_64.rpm | size : 140K , sha256 : e34935dbf8abfc0f92bd454c32e301242bb2ae0d4ed73f6f902c23bfa3507589 , build time : Tue, 01 Jul 2025 11:05:15 UTC
  
krb5-lang-1.20.2-7.ph5.x86_64.rpm | size : 64K , sha256 : 62039113c2ee02ab54e0d40ed5ea8072bf2930dbaec11ded738fdcc3cdafc37b , build time : Tue, 01 Jul 2025 11:05:15 UTC
  
linux-6.1.141-5.ph5.x86_64.rpm | size : 47M , sha256 : 40fe31e24a786f39dd17eeecb09ce6372532dcd39880bbfcb27cff42f2ec1ee9 , build time : Tue, 01 Jul 2025 11:07:42 UTC
  
linux-devel-6.1.141-5.ph5.x86_64.rpm | size : 13M , sha256 : f2029accbfb1dd9acd7311081eca3816142b578a3f8d0294954eb6c8752fbaed , build time : Tue, 01 Jul 2025 11:07:42 UTC
  
linux-docs-6.1.141-5.ph5.x86_64.rpm | size : 9.3M , sha256 : b3d2f43857fe13e0c97a3af86f3a045bc442b2c886e0560ea0d8636c14213304 , build time : Tue, 01 Jul 2025 11:07:42 UTC
  
linux-drivers-gpu-6.1.141-5.ph5.x86_64.rpm | size : 6.0M , sha256 : f7b5a42818239b2913aa11a164a540099f1c5a65f0f1a0ed1c70d49581c2d601 , build time : Tue, 01 Jul 2025 11:07:42 UTC
  
linux-drivers-intel-i40e-2.22.18-6.0601141005.ph5.x86_64.rpm | size : 264K , sha256 : 76cda7dffb5ea0c816644b7c9fb0ab02b5de163db1d3a2efab384001e9c80f83 , build time : Tue, 01 Jul 2025 12:29:01 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-6.0601141005.ph5.x86_64.rpm | size : 12K , sha256 : 49b439dfe5e0e9eabd7aa0da32b5d5b40e949677aac217e320b60aceeed87e6f , build time : Tue, 01 Jul 2025 12:29:01 UTC
  
linux-drivers-intel-iavf-4.9.5-6.0601141005.ph5.x86_64.rpm | size : 108K , sha256 : 2f1167f6df134b413b22e1d21be668335a09c219c85ee8eb973d7bdd112d15f8 , build time : Tue, 01 Jul 2025 12:29:00 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-6.0601141005.ph5.x86_64.rpm | size : 12K , sha256 : afff079ee336ac07d31ff2b46ca4283d8e010fd081910934bbfc91fd9418c85f , build time : Tue, 01 Jul 2025 12:29:00 UTC
  
linux-drivers-intel-ice-1.13.7-6.0601141005.ph5.x86_64.rpm | size : 528K , sha256 : 747adbded1829a5b9b5104be65caa4bccce3d248033caa252734e46679f754df , build time : Tue, 01 Jul 2025 12:29:01 UTC
  
linux-drivers-intel-ice-docs-1.13.7-6.0601141005.ph5.x86_64.rpm | size : 12K , sha256 : 92cef575acd1736aa7f8ab1494af97f419cfba01c0808f3a544e43fbb6b04493 , build time : Tue, 01 Jul 2025 12:29:01 UTC
  
linux-drivers-sound-6.1.141-5.ph5.x86_64.rpm | size : 1008K , sha256 : 91781265fd00040f2e6ed75fd1fdf8599ecd449058a103e71b69c64dbfef1c20 , build time : Tue, 01 Jul 2025 11:07:42 UTC
  
linux-esx-6.1.141-5.ph5.x86_64.rpm | size : 17M , sha256 : 07e8a99438be47bb2e4187c41fccf8caa7982536f178ac8e78559276fc985c71 , build time : Tue, 01 Jul 2025 11:07:41 UTC
  
linux-esx-devel-6.1.141-5.ph5.x86_64.rpm | size : 12M , sha256 : a20ebce0fe0b5360aa4b6907094f064d62f3e73c683f3d980e49cd1a726390d6 , build time : Tue, 01 Jul 2025 11:07:41 UTC
  
linux-esx-docs-6.1.141-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 7058af05812e8256a5a34337805a6cd47d0493198b74151473d883d53d83f77d , build time : Tue, 01 Jul 2025 11:07:41 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-6.0601141005.ph5.x86_64.rpm | size : 228K , sha256 : d2d6404eda2102bd708c3d7f1985023d6f7867633c8d7ab4cc3915af481b3e44 , build time : Tue, 01 Jul 2025 11:50:07 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-6.0601141005.ph5.x86_64.rpm | size : 12K , sha256 : 60746396b6d2fd997608bddec8aa73b6bf28146f6663fe7fdff1351820b94522 , build time : Tue, 01 Jul 2025 11:50:07 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-6.0601141005.ph5.x86_64.rpm | size : 96K , sha256 : 2b9b489259748b988d2e993ff54c00e264dd4713575d7d0064336890388a288b , build time : Tue, 01 Jul 2025 11:50:07 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-6.0601141005.ph5.x86_64.rpm | size : 12K , sha256 : 3f71a62de5e2fcab6d2c2c83792641c64375696bc0ace75a3514a722d6c771ad , build time : Tue, 01 Jul 2025 11:50:07 UTC
  
linux-esx-drivers-intel-ice-1.13.7-6.0601141005.ph5.x86_64.rpm | size : 456K , sha256 : c80083d41f20172e90ad166e48ae77f394a0738685ce0712b0aae807f03b3b60 , build time : Tue, 01 Jul 2025 11:50:07 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-6.0601141005.ph5.x86_64.rpm | size : 12K , sha256 : d9049eb2de35164e096b1863a7a0dc7b45141b464d665d49c7270221a35359d9 , build time : Tue, 01 Jul 2025 11:50:07 UTC
  
linux-python3-perf-6.1.141-5.ph5.x86_64.rpm | size : 212K , sha256 : cce739c654e26fc51e26b3e30757e575b0c68737de6211d1608ad4852515b3c2 , build time : Tue, 01 Jul 2025 11:07:42 UTC
  
linux-rt-6.1.141-4.ph5.x86_64.rpm | size : 33M , sha256 : 1c9d062b717a01b0413fcfaa0cf4aaf37f1db7943b6af6b5ae068f05c84b1a20 , build time : Tue, 01 Jul 2025 11:08:58 UTC
  
linux-rt-devel-6.1.141-4.ph5.x86_64.rpm | size : 12M , sha256 : ce40efa3e01c508dd2627df59bf592ec0bcecdef07f149d560f213cf7498c149 , build time : Tue, 01 Jul 2025 11:08:58 UTC
  
linux-rt-docs-6.1.141-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 4d6b65210cc5db3e783d62a7b4649b9370c894560a33eecaa774e78d6c3fb05e , build time : Tue, 01 Jul 2025 11:08:58 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-6.0601141004.ph5.x86_64.rpm | size : 252K , sha256 : c0422c6d4691595a5326fdea7c1ca0c3d853226d3f33eb2563c6a97e97e176f0 , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-6.0601141004.ph5.x86_64.rpm | size : 256K , sha256 : df4c5b2fecd2a0e8b7be0022c0955e05c8e56c1a25ea6fc4ef7c28f8bb4c8c78 , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-4.0601141004.ph5.x86_64.rpm | size : 260K , sha256 : 96af90d686f3b8c68a468ccde68795adfd2549107d43ae2c3d112de2b6807ba5 , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-6.0601141004.ph5.x86_64.rpm | size : 12K , sha256 : eabae1fa40c41340b7707645c95e718543010f029e4c1fd21c6186a6e1d31928 , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-6.0601141004.ph5.x86_64.rpm | size : 12K , sha256 : d27755a3e926401deb3398b9f71465c24453145759f95b9b3ba12307c0cc608d , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-4.0601141004.ph5.x86_64.rpm | size : 12K , sha256 : 670717680e67dade6f39b31975d0eb9640d4c80eb39d247c010c146b882eb397 , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-4.0601141004.ph5.x86_64.rpm | size : 108K , sha256 : 793bc801785cef536e92cfac3bd251c195202b6321c73f10d390bb301887dd33 , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-6.0601141004.ph5.x86_64.rpm | size : 88K , sha256 : d5f3bce64d7a3510aa998e0423f23241dcc50541b52e62c68a8d87d439ba9f57 , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-6.0601141004.ph5.x86_64.rpm | size : 96K , sha256 : 2a1acb71fc0b6adbca59ffd9bef1ce94d51391c44191741a9b35ae1a2ab76180 , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-6.0601141004.ph5.x86_64.rpm | size : 104K , sha256 : fa10984f28b35dfa55462ee52b167faa3493be464da31688a8783b78a70d1f84 , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-4.0601141004.ph5.x86_64.rpm | size : 12K , sha256 : c874e27646d3c3afd432ab1ded5e360778c177033750773a0487077b3145b02d , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-6.0601141004.ph5.x86_64.rpm | size : 12K , sha256 : e5e8a135352982622c56d74bd7ce2e8a9ebe53e9473a6d17341cdf27650f732a , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-6.0601141004.ph5.x86_64.rpm | size : 12K , sha256 : 7d25c4b8f552eca69255ab9e4b40321da8354f09decd179cafbf256657989cc0 , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-6.0601141004.ph5.x86_64.rpm | size : 12K , sha256 : 75d6b20065fea00bc5ce6a6668a78d2e1fe4704b5dd1431777bd00bdd5a7eab8 , build time : Tue, 01 Jul 2025 12:12:16 UTC
  
linux-rt-drivers-intel-ice-1.11.14-6.0601141004.ph5.x86_64.rpm | size : 464K , sha256 : 54e3b469cb5ff6d03cec50fd639b7509293d4e830f2866b1407feaa41b19cf4b , build time : Tue, 01 Jul 2025 12:13:40 UTC
  
linux-rt-drivers-intel-ice-1.12.7-6.0601141004.ph5.x86_64.rpm | size : 480K , sha256 : 59ecabbf804c2c243ca62def4634fc592439e697411da43bbb28e3f72d22872d , build time : Tue, 01 Jul 2025 12:14:00 UTC
  
linux-rt-drivers-intel-ice-1.13.7-6.0601141004.ph5.x86_64.rpm | size : 492K , sha256 : dd2dcb470d2553810678b90d886210a81f4d40ab24cea7cc25cbffb0b29f7bdd , build time : Tue, 01 Jul 2025 12:13:59 UTC
  
linux-rt-drivers-intel-ice-1.14.9-4.0601141004.ph5.x86_64.rpm | size : 500K , sha256 : a0d4777f5498b817d32f14d3e7752d35d27f244b911316f3411cc4adda7674b7 , build time : Tue, 01 Jul 2025 12:14:02 UTC
  
linux-rt-drivers-intel-ice-1.9.11-6.0601141004.ph5.x86_64.rpm | size : 416K , sha256 : 654e8feca1a3d2ceb169aa074aa793485acbaad312a3c6e5a04106c5bb4fb50c , build time : Tue, 01 Jul 2025 12:14:11 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-6.0601141004.ph5.x86_64.rpm | size : 12K , sha256 : 35f406b8a57fa6b2f04143d476409fe24bf1b538391ca66dfe8b9038c5535a7a , build time : Tue, 01 Jul 2025 12:13:40 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-6.0601141004.ph5.x86_64.rpm | size : 12K , sha256 : 88b0a818a44ade9a25be43b3cf82dfafdc5409609e5a9c89dfed4fcc45ddf670 , build time : Tue, 01 Jul 2025 12:14:00 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-6.0601141004.ph5.x86_64.rpm | size : 12K , sha256 : dd65a8847106820698f7565ceb97ed23b95f6ea4aee67e995198c0add56ec5b4 , build time : Tue, 01 Jul 2025 12:13:59 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-4.0601141004.ph5.x86_64.rpm | size : 52K , sha256 : 3a02c3d72101dd9a4d4da3c3ae067755ee5e5ec9c5cc073b364364145b013cc2 , build time : Tue, 01 Jul 2025 12:14:02 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-6.0601141004.ph5.x86_64.rpm | size : 12K , sha256 : 945d91e8b57c48c9575d3c5c14e9db7c691fd3b9b5ae37950b178fc4b8530b71 , build time : Tue, 01 Jul 2025 12:14:11 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.141-4.ph5.x86_64.rpm | size : 104K , sha256 : 12fca189f16b9e60c7e4566d876e362da513f8d42ff3d52377e3e0776936e0cd , build time : Tue, 01 Jul 2025 11:08:58 UTC
  
linux-tools-6.1.141-5.ph5.x86_64.rpm | size : 2.1M , sha256 : 1135e1632843ef567c4bcb68f783c37bd595117ab5fde1e9c2f8b7edfdd2f7db , build time : Tue, 01 Jul 2025 11:07:42 UTC
  
libarchive-3.7.1-7.ph5.x86_64.rpm | size : 384K , sha256 : 90c60a88831bace07ee9e6ab38dd151f4fcfd98e4f69a35aef91eabf6457f2ee , build time : Tue, 01 Jul 2025 11:05:15 UTC
  
libarchive-devel-3.7.1-7.ph5.x86_64.rpm | size : 172K , sha256 : 8fe89558552a9eba197b0d4a6629fb223cf01a15313cced24accc37069a2fb9f , build time : Tue, 01 Jul 2025 11:05:15 UTC
