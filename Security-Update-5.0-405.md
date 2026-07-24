



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-0405
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-11-19
  
Affected Release: 5.0

## Details
  
Updates of ['linux', 'rubygem-protocol-http1', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2024-46816](https://nvd.nist.gov/vuln/detail/CVE-2024-46816)']
  
linux-esx - ['[CVE-2024-46816](https://nvd.nist.gov/vuln/detail/CVE-2024-46816)']

### Moderate
  
rubygem-protocol-http1 - ['[CVE-2023-38697](https://nvd.nist.gov/vuln/detail/CVE-2023-38697)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.1.114-5.ph5.x86_64.rpm | size : 47M , sha256 : f6853ef43f5a61fd7510ee0c2de539c550e5b2f77ee2416d4793635c29c03d8f , build time : Tue, 19 Nov 2024 13:59:40 UTC
  
linux-devel-6.1.114-5.ph5.x86_64.rpm | size : 13M , sha256 : 6b1da8b6182b03e291eae56083062c2b61fc3274204a41dfb60309f8030e2ff6 , build time : Tue, 19 Nov 2024 12:38:43 UTC
  
linux-docs-6.1.114-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 5236afbe07c8f98733ca583c7fab042cfc21056e72537d809d17bd3e89c6f1fb , build time : Tue, 19 Nov 2024 12:38:43 UTC
  
linux-drivers-gpu-6.1.114-5.ph5.x86_64.rpm | size : 6.0M , sha256 : c1d49af8f567c0881010cf077d91f89cc19e39da60f387e6b7a4ff8948ab1dad , build time : Tue, 19 Nov 2024 12:38:43 UTC
  
linux-drivers-intel-i40e-2.22.18-4.0601114005.ph5.x86_64.rpm | size : 268K , sha256 : e21663b19b840e439ca7273b7355eaafb72024d0335eee071ded925b05d6eab9 , build time : Tue, 19 Nov 2024 13:44:04 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-4.0601114005.ph5.x86_64.rpm | size : 12K , sha256 : 91f121bffd1cf2533b4ca356e58ddf4a715fe2c33bd6b0a9dd0dd65b1b39d126 , build time : Tue, 19 Nov 2024 13:44:04 UTC
  
linux-drivers-intel-iavf-4.9.5-4.0601114005.ph5.x86_64.rpm | size : 108K , sha256 : 8de8424fc9009323bdad05b8c7e2ed32a912f592392fb8ee3c98d58eab200fb5 , build time : Tue, 19 Nov 2024 13:44:04 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-4.0601114005.ph5.x86_64.rpm | size : 12K , sha256 : 70c8376e3197345da101c03a3232d57b609c20e86144f88ad924d0baa2a4001e , build time : Tue, 19 Nov 2024 13:44:04 UTC
  
linux-drivers-intel-ice-1.13.7-4.0601114005.ph5.x86_64.rpm | size : 528K , sha256 : 6b7be9333d2934c564e568e1c77283a0d0b5d62942abe04dd328c214ceb7b177 , build time : Tue, 19 Nov 2024 13:44:04 UTC
  
linux-drivers-intel-ice-docs-1.13.7-4.0601114005.ph5.x86_64.rpm | size : 12K , sha256 : efc7302fbaa950ea3a9fa910d45428918c16be296a5175906e6fe719f53c245d , build time : Tue, 19 Nov 2024 13:44:04 UTC
  
linux-drivers-sound-6.1.114-5.ph5.x86_64.rpm | size : 1000K , sha256 : cea767e4f65cbc1e648b7467e4dd65cfa474305cb5a8ccb43bcac6e2f288cf90 , build time : Tue, 19 Nov 2024 12:38:43 UTC
  
linux-esx-6.1.114-5.ph5.x86_64.rpm | size : 16M , sha256 : d602233466f0545f4c6ac7f4de5a02249a0b0e210a64a26ff5fe1dcba44b8bce , build time : Tue, 19 Nov 2024 13:58:50 UTC
  
linux-esx-devel-6.1.114-5.ph5.x86_64.rpm | size : 12M , sha256 : e89747439aabbfe56c2a81fcb1813abbb8cd14523bc7f9a30cd54dadc470aeeb , build time : Tue, 19 Nov 2024 12:38:35 UTC
  
linux-esx-docs-6.1.114-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 91bc723230e2e4da14bd298e7c09dfb72af1c579ff24d8725f165d2be65da878 , build time : Tue, 19 Nov 2024 12:38:35 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-4.0601114005.ph5.x86_64.rpm | size : 228K , sha256 : 29f9ff5c527785aff654721f0cb00d6d2f3f883b664294d7bbb8044a47c27743 , build time : Tue, 19 Nov 2024 13:11:25 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-4.0601114005.ph5.x86_64.rpm | size : 12K , sha256 : d51ca1e0cde481a44acfa0485a94865f79a13357eb04e84b6c669dc4e9e69f99 , build time : Tue, 19 Nov 2024 13:11:25 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-4.0601114005.ph5.x86_64.rpm | size : 96K , sha256 : c32a424d21611f0af95a797551597b5e3ab42143cae4d4757230c8f6792c4cab , build time : Tue, 19 Nov 2024 13:11:25 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-4.0601114005.ph5.x86_64.rpm | size : 12K , sha256 : bd4d9c7a1ea6de6540641189ee375d42dee14113bef70d082a39aaaa7c3acb97 , build time : Tue, 19 Nov 2024 13:11:25 UTC
  
linux-esx-drivers-intel-ice-1.13.7-4.0601114005.ph5.x86_64.rpm | size : 456K , sha256 : 339cfcdeac6a7210fde8d51efba4546472b7695c199500038e2ec7faab20a10a , build time : Tue, 19 Nov 2024 13:11:25 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-4.0601114005.ph5.x86_64.rpm | size : 12K , sha256 : 58039c963c8ab62d19be985122f139f91e4d50bfbe5e039d65efa89d12ccbc45 , build time : Tue, 19 Nov 2024 13:11:25 UTC
  
linux-python3-perf-6.1.114-5.ph5.x86_64.rpm | size : 208K , sha256 : 6ce57560fc694039fb28554b90c902dcb9fe3b9c1a5a043ef285da67ece30a5c , build time : Tue, 19 Nov 2024 12:38:43 UTC
  
linux-rt-6.1.114-4.ph5.x86_64.rpm | size : 33M , sha256 : 18e9c80b0d1d6b140d6a3ccdd45fff8ca174cef276acb915b245a8a5c73577d0 , build time : Tue, 19 Nov 2024 13:59:36 UTC
  
linux-rt-devel-6.1.114-4.ph5.x86_64.rpm | size : 12M , sha256 : 1a45717bad16a7b2f18c678bf24e2cb36abceafd17c12ee396477840106234e5 , build time : Tue, 19 Nov 2024 12:39:17 UTC
  
linux-rt-docs-6.1.114-4.ph5.x86_64.rpm | size : 9.3M , sha256 : cad67e65badad51be1bbb9b5af38fe392212f897b964f5b647d0c50d1066b75f , build time : Tue, 19 Nov 2024 12:39:17 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.0601114004.ph5.x86_64.rpm | size : 252K , sha256 : 32f6cbe5aa528071ec9bb78b22c2aecb0ace399a6e1e88481c4e24992634d3c7 , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.0601114004.ph5.x86_64.rpm | size : 252K , sha256 : bab5307c4cec8ab23c3073eab2fddc993b9a1d4a19c9d7d0a3010778d9e0b9a9 , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-2.0601114004.ph5.x86_64.rpm | size : 260K , sha256 : c0e94e79500d97486ba38e0bce21aac967503e07bd9310c594c7bcb43e0db666 , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-4.0601114004.ph5.x86_64.rpm | size : 12K , sha256 : 9f8b2ee159a3aff00b6d1c067b2ea1b3635fb1939196602502b66d4d1dd17111 , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-4.0601114004.ph5.x86_64.rpm | size : 12K , sha256 : a23301c0386dee513a587854c03867e7ed8d20cd8caa671b090d9300a57af0ee , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-2.0601114004.ph5.x86_64.rpm | size : 12K , sha256 : b6cc7f75628ec89db5d7ddf2203c9111975044fa136f5bde018da55619399ded , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-2.0601114004.ph5.x86_64.rpm | size : 108K , sha256 : 4a59a9aabafa1816ac53d5f72408e0cf8b0bbb9b8267b6f031b8522ba8243f36 , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.0601114004.ph5.x86_64.rpm | size : 88K , sha256 : a91bb713147f65da3e35d5ee8783c23aec7b73ccfb2a931122cc6a7913c13617 , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.0601114004.ph5.x86_64.rpm | size : 96K , sha256 : fc3ebd923b77d85b46506d3d1e5aa6ff5520a1987c798a2ba82c73046746a9b7 , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.0601114004.ph5.x86_64.rpm | size : 104K , sha256 : 5c5e7ec6b746c9173ea088652151e667d90a0a7f96343ef9fbedc79aa79e1efc , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-2.0601114004.ph5.x86_64.rpm | size : 12K , sha256 : c2496e758f006e3aa2fa2c32da8faeacee72f1d4b746db9db25a3789f10cbf82 , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-4.0601114004.ph5.x86_64.rpm | size : 12K , sha256 : 0b8d57077bb824107deb8ef9d80bc73e9987c882104b6a6790393cfd2ac67e76 , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-4.0601114004.ph5.x86_64.rpm | size : 12K , sha256 : 0284319c2f59e56aa3465b2e73484b20030e3bf3b3bdd4e5f7b599a1b7dae85f , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-4.0601114004.ph5.x86_64.rpm | size : 12K , sha256 : 5bbd92061358a7fa3cf13c375a89d476d7b723c808351337174617669a396751 , build time : Tue, 19 Nov 2024 13:30:54 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.0601114004.ph5.x86_64.rpm | size : 464K , sha256 : d037b4b78bcaf375350b09226c626dc603fb10a2af320cb6ecfbfc08bb3d72ac , build time : Tue, 19 Nov 2024 13:31:44 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.0601114004.ph5.x86_64.rpm | size : 480K , sha256 : 39e3e75cb93709061ec2744120e7b96eac78200eacaa7a711506516a169851ca , build time : Tue, 19 Nov 2024 13:32:02 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.0601114004.ph5.x86_64.rpm | size : 492K , sha256 : dbe5ec9a74e6943f1a1489b0456451bde9ca7d8188f0886c8c347075fdede921 , build time : Tue, 19 Nov 2024 13:32:02 UTC
  
linux-rt-drivers-intel-ice-1.14.9-2.0601114004.ph5.x86_64.rpm | size : 500K , sha256 : fdea09a3492fd6545e9b476b702080d82b1efcee0cd3d7480e17ca4fe344bba7 , build time : Tue, 19 Nov 2024 13:32:09 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.0601114004.ph5.x86_64.rpm | size : 416K , sha256 : 328245fed4a79c5f0b141f7e60bec538a6f9ec29bda0e219aa684f24b1ab5b77 , build time : Tue, 19 Nov 2024 13:32:17 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-4.0601114004.ph5.x86_64.rpm | size : 12K , sha256 : 61da3f7c754b420a681c9de095e935d7c7aa0c4a3bc12c781e6ba7e9bf8a60c9 , build time : Tue, 19 Nov 2024 13:31:44 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-4.0601114004.ph5.x86_64.rpm | size : 12K , sha256 : b4ee94f070284c4b3e2c89a4acc49d71bd7453be134f450c8177f5560e15149d , build time : Tue, 19 Nov 2024 13:32:02 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-4.0601114004.ph5.x86_64.rpm | size : 12K , sha256 : d49579b32389bfa6806be7a821dc7daf7f2404287bc11b425a739dca6978465a , build time : Tue, 19 Nov 2024 13:32:02 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-2.0601114004.ph5.x86_64.rpm | size : 48K , sha256 : af3849d79f99e63351e4641a0b3e1e78e356c0db83fdd3944e452721e45b8386 , build time : Tue, 19 Nov 2024 13:32:09 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-4.0601114004.ph5.x86_64.rpm | size : 12K , sha256 : cc75eb04431ce4a7af4585581d7dab22015b2ed0453e34cf58e5505e0977e155 , build time : Tue, 19 Nov 2024 13:32:17 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.114-4.ph5.x86_64.rpm | size : 96K , sha256 : 7191e5f338864dbf4ea9a1b05bcc56c3a3fc3f68629678bd090809f23d06b0f1 , build time : Tue, 19 Nov 2024 12:39:17 UTC
  
linux-tools-6.1.114-5.ph5.x86_64.rpm | size : 2.1M , sha256 : 061b17af0e9e4011bd31580b8d51be474cd401f26bc0b9a0daac4f2e401da0c7 , build time : Tue, 19 Nov 2024 12:38:43 UTC
  
rubygem-protocol-http1-0.15.1-1.ph5.noarch.rpm | size : 48K , sha256 : f62b84abe1fb6e99a285fba1e3d3b01739de88397fd6960533c906863f8ae821 , build time : Tue, 19 Nov 2024 12:39:16 UTC
  
linux-esx-6.1.114-5.ph5.x86_64.rpm | size : 16M , sha256 : d602233466f0545f4c6ac7f4de5a02249a0b0e210a64a26ff5fe1dcba44b8bce , build time : Tue, 19 Nov 2024 13:58:50 UTC
  
linux-esx-devel-6.1.114-5.ph5.x86_64.rpm | size : 12M , sha256 : e89747439aabbfe56c2a81fcb1813abbb8cd14523bc7f9a30cd54dadc470aeeb , build time : Tue, 19 Nov 2024 12:38:35 UTC
  
linux-esx-docs-6.1.114-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 91bc723230e2e4da14bd298e7c09dfb72af1c579ff24d8725f165d2be65da878 , build time : Tue, 19 Nov 2024 12:38:35 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-4.0601114005.ph5.x86_64.rpm | size : 228K , sha256 : 29f9ff5c527785aff654721f0cb00d6d2f3f883b664294d7bbb8044a47c27743 , build time : Tue, 19 Nov 2024 13:11:25 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-4.0601114005.ph5.x86_64.rpm | size : 12K , sha256 : d51ca1e0cde481a44acfa0485a94865f79a13357eb04e84b6c669dc4e9e69f99 , build time : Tue, 19 Nov 2024 13:11:25 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-4.0601114005.ph5.x86_64.rpm | size : 96K , sha256 : c32a424d21611f0af95a797551597b5e3ab42143cae4d4757230c8f6792c4cab , build time : Tue, 19 Nov 2024 13:11:25 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-4.0601114005.ph5.x86_64.rpm | size : 12K , sha256 : bd4d9c7a1ea6de6540641189ee375d42dee14113bef70d082a39aaaa7c3acb97 , build time : Tue, 19 Nov 2024 13:11:25 UTC
  
linux-esx-drivers-intel-ice-1.13.7-4.0601114005.ph5.x86_64.rpm | size : 456K , sha256 : 339cfcdeac6a7210fde8d51efba4546472b7695c199500038e2ec7faab20a10a , build time : Tue, 19 Nov 2024 13:11:25 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-4.0601114005.ph5.x86_64.rpm | size : 12K , sha256 : 58039c963c8ab62d19be985122f139f91e4d50bfbe5e039d65efa89d12ccbc45 , build time : Tue, 19 Nov 2024 13:11:25 UTC
