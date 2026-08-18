



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-91-0227
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-03-16
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux-secure', 'linux', 'linux-rt', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-secure - ['[CVE-2024-23307](https://nvd.nist.gov/vuln/detail/CVE-2024-23307)']
  
linux - ['[CVE-2024-23307](https://nvd.nist.gov/vuln/detail/CVE-2024-23307)']
  
linux-rt - ['[CVE-2024-23307](https://nvd.nist.gov/vuln/detail/CVE-2024-23307)']
  
linux-esx - ['[CVE-2024-23307](https://nvd.nist.gov/vuln/detail/CVE-2024-23307)']

### Moderate
  
linux-secure - ['[CVE-2024-22099](https://nvd.nist.gov/vuln/detail/CVE-2024-22099)']
  
linux - ['[CVE-2024-22099](https://nvd.nist.gov/vuln/detail/CVE-2024-22099)']
  
linux-rt - ['[CVE-2024-22099](https://nvd.nist.gov/vuln/detail/CVE-2024-22099)']
  
linux-esx - ['[CVE-2024-22099](https://nvd.nist.gov/vuln/detail/CVE-2024-22099)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux', 'linux-rt', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-secure-6.1.79-3.ph5.x86_64.rpm | size : 30M , sha256 : a46a7100296ed397a85f39ebf48c125bb77c3446574b9459f5b8d6165c0e77b0 , build time : Sat, 16 Mar 2024 03:19:45 UTC
  
linux-secure-devel-6.1.79-3.ph5.x86_64.rpm | size : 12M , sha256 : a565380d7e7bec44ec7fb3d5e50e23af512bd3357e6f7d0e8aaf4376ca7f8a12 , build time : Fri, 15 Mar 2024 19:17:40 UTC
  
linux-secure-docs-6.1.79-3.ph5.x86_64.rpm | size : 9.3M , sha256 : d3028defdc12cf677fe92732e1cb5952277f5cacb639212f121654ed41a24fb4 , build time : Fri, 15 Mar 2024 19:17:40 UTC
  
linux-6.1.79-2.ph5.x86_64.rpm | size : 36M , sha256 : 27340c4c95a885402c95ca569d8648dbcb82ae34e45fedd03ec297172a7a36b9 , build time : Sat, 16 Mar 2024 03:19:13 UTC
  
linux-devel-6.1.79-2.ph5.x86_64.rpm | size : 12M , sha256 : 3a51e60f74a2d908997737ee72065f602b783d91264f6452802fc2eb932e2e94 , build time : Fri, 15 Mar 2024 19:18:49 UTC
  
linux-docs-6.1.79-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 8669b23bcb8c367552bab98c76802fc945082a8506dd00bf5a0a6f7b7bab2bb1 , build time : Fri, 15 Mar 2024 19:18:49 UTC
  
linux-drivers-gpu-6.1.79-2.ph5.x86_64.rpm | size : 4.8M , sha256 : e31d203cddadc78c121e4845bd0bf079185e12a45b02b8eeb79f4fb6d9628e3a , build time : Fri, 15 Mar 2024 19:18:49 UTC
  
linux-drivers-sound-6.1.79-2.ph5.x86_64.rpm | size : 728K , sha256 : 7dae9f47fee024375f6477ea612b2ae48fa9cbf2ea66f4a0effe738cbe9a09a0 , build time : Fri, 15 Mar 2024 19:18:49 UTC
  
linux-esx-6.1.79-2.ph5.x86_64.rpm | size : 17M , sha256 : 7b6840739224f87050f15b60e87a40d198ae8c736e0146bb77650c1137dfce54 , build time : Sat, 16 Mar 2024 03:18:37 UTC
  
linux-esx-devel-6.1.79-2.ph5.x86_64.rpm | size : 12M , sha256 : 956f37b782408b80c4c1b683aefc19df157319d6c5f7d0a01a478636b2dd33f8 , build time : Fri, 15 Mar 2024 19:16:24 UTC
  
linux-esx-docs-6.1.79-2.ph5.x86_64.rpm | size : 9.3M , sha256 : ead6dc277993ef6db17afd602de29a78e0f08958dddf29c42512c1c57d3f74fb , build time : Fri, 15 Mar 2024 19:16:24 UTC
  
linux-python3-perf-6.1.79-2.ph5.x86_64.rpm | size : 200K , sha256 : fafafbbe5a3dd544a0feec1c03a6c15343da6f521a901a9454eb5564d6947b13 , build time : Fri, 15 Mar 2024 19:18:49 UTC
  
linux-rt-6.1.79-3.ph5.x86_64.rpm | size : 33M , sha256 : 1bcfee6f73d40748768cd94e3ff01966246efbb10f0c738072ddfdd0668c0a3b , build time : Sat, 16 Mar 2024 03:19:44 UTC
  
linux-rt-devel-6.1.79-3.ph5.x86_64.rpm | size : 12M , sha256 : 4a31dc4e54b11cecd344c333921c168b682730016f5f8e0b9bcb037a31f5218c , build time : Fri, 15 Mar 2024 19:18:54 UTC
  
linux-rt-docs-6.1.79-3.ph5.x86_64.rpm | size : 9.2M , sha256 : 75c6c2fbe08ace1be017e2548380c2568ec7c006681d33128b4065635c189739 , build time : Fri, 15 Mar 2024 19:18:54 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-1.0601079003.ph5.x86_64.rpm | size : 2.6M , sha256 : 28665d2b83eba7e0a55f3aaaf7b585aefb4ad761306a1794ac1816e4b9e7eb2a , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-1.0601079003.ph5.x86_64.rpm | size : 2.6M , sha256 : 0c7dcd0a7d9814279b917bcce3788e8707d999e6e28bfe113cf68ac16a7111a1 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 0dba1dc2560f31d0c7bdf07dc5fa97acceedcfb91160548e38fce2d564129512 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 8451a20245a982a577099470f220ce6afd4a33e5068a3ac90b9f97d193bdec70 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-1.0601079003.ph5.x86_64.rpm | size : 1.1M , sha256 : 5236e9a50b0da51a8d552ad60ae4083cb5988a2d29fe0de2a120c4ca4b0cb5ec , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-1.0601079003.ph5.x86_64.rpm | size : 1.2M , sha256 : 52b9f29e28c03325967fb39308fc7f29aeba90f6a55489175686dc52a5ddaccc , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-1.0601079003.ph5.x86_64.rpm | size : 1.3M , sha256 : d0bd6a3c43d60e8f939611056acd7030053813428f4f184b6888e7929fca5574 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-1.0601079003.ph5.x86_64.rpm | size : 1.3M , sha256 : f2e5135ea7513cd4b9700a48ceb76580d389575a393a025d96f6d11d1be22b2f , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 0f1dc5349d91545434b6ebceed3bbd7bf8461011708f7a51be64d9665181f05c , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 185564c9866806f5034ae87355e216a9864d4f2d60d85b6aa3661e3286b940f0 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.1-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 052d2906fb4ff7966dbf8f5e0ae8e4eafaeac1382eab843f0a47127d7af92471 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 24e1e49a02f9583a677c89956e89489d3d75a0c204a84409ded73b9cd3e6df69 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-ice-1.11.14-1.0601079003.ph5.x86_64.rpm | size : 6.9M , sha256 : b8912db7afda2cade0c6046e00224eead75d3093f8bebca0fc801c73d039c622 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-ice-1.12.7-1.0601079003.ph5.x86_64.rpm | size : 7.6M , sha256 : 134b230277b0aec148c2a52a1779c561ff7b29f5733451e9939c521650dc765e , build time : Fri, 15 Mar 2024 20:37:55 UTC
  
linux-rt-drivers-intel-ice-1.13.7-1.0601079003.ph5.x86_64.rpm | size : 7.8M , sha256 : abc5213f1687de26161004ffd85b700562d2e6a0536a3f16f3d2557a11103e3b , build time : Fri, 15 Mar 2024 20:37:55 UTC
  
linux-rt-drivers-intel-ice-1.9.11-1.0601079003.ph5.x86_64.rpm | size : 6.2M , sha256 : ee4f6b11a1f0c51f544591f70b6e6775a1707bf5120cf95ae2e7e80861eae93b , build time : Fri, 15 Mar 2024 20:37:59 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 90fb16516ea4e288b2864e6773757166e3c222246029915bc007a05b0c70f384 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 34541292926d3540449c645e180af060e5b103a473f29a75de1f64f0faec1338 , build time : Fri, 15 Mar 2024 20:37:55 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : c0a489f4d26bbd99dfa2492f721fe29087723c8c97ec4f68622424ca3613614c , build time : Fri, 15 Mar 2024 20:37:55 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 5c5892544aa27ec66985af5d9c1b7e7ef89f56c95d604bc26a74ec2dfd60577a , build time : Fri, 15 Mar 2024 20:37:59 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.79-3.ph5.x86_64.rpm | size : 92K , sha256 : 2f73a0914ddf0d4901eb0fe822e08df2179da6e7615b0748a03f68eb8213a8a5 , build time : Fri, 15 Mar 2024 19:18:54 UTC
  
linux-secure-6.1.79-3.ph5.x86_64.rpm | size : 30M , sha256 : a46a7100296ed397a85f39ebf48c125bb77c3446574b9459f5b8d6165c0e77b0 , build time : Sat, 16 Mar 2024 03:19:45 UTC
  
linux-secure-devel-6.1.79-3.ph5.x86_64.rpm | size : 12M , sha256 : a565380d7e7bec44ec7fb3d5e50e23af512bd3357e6f7d0e8aaf4376ca7f8a12 , build time : Fri, 15 Mar 2024 19:17:40 UTC
  
linux-secure-docs-6.1.79-3.ph5.x86_64.rpm | size : 9.3M , sha256 : d3028defdc12cf677fe92732e1cb5952277f5cacb639212f121654ed41a24fb4 , build time : Fri, 15 Mar 2024 19:17:40 UTC
  
linux-tools-6.1.79-2.ph5.x86_64.rpm | size : 2.2M , sha256 : 7abb6c81d35694d7b21e58bfdd603cac6861dba04553803fccca77b7a4218725 , build time : Fri, 15 Mar 2024 19:18:49 UTC
  
linux-rt-6.1.79-3.ph5.x86_64.rpm | size : 33M , sha256 : 1bcfee6f73d40748768cd94e3ff01966246efbb10f0c738072ddfdd0668c0a3b , build time : Sat, 16 Mar 2024 03:19:44 UTC
  
linux-rt-devel-6.1.79-3.ph5.x86_64.rpm | size : 12M , sha256 : 4a31dc4e54b11cecd344c333921c168b682730016f5f8e0b9bcb037a31f5218c , build time : Fri, 15 Mar 2024 19:18:54 UTC
  
linux-rt-docs-6.1.79-3.ph5.x86_64.rpm | size : 9.2M , sha256 : 75c6c2fbe08ace1be017e2548380c2568ec7c006681d33128b4065635c189739 , build time : Fri, 15 Mar 2024 19:18:54 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-1.0601079003.ph5.x86_64.rpm | size : 2.6M , sha256 : 28665d2b83eba7e0a55f3aaaf7b585aefb4ad761306a1794ac1816e4b9e7eb2a , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-1.0601079003.ph5.x86_64.rpm | size : 2.6M , sha256 : 0c7dcd0a7d9814279b917bcce3788e8707d999e6e28bfe113cf68ac16a7111a1 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 0dba1dc2560f31d0c7bdf07dc5fa97acceedcfb91160548e38fce2d564129512 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 8451a20245a982a577099470f220ce6afd4a33e5068a3ac90b9f97d193bdec70 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-1.0601079003.ph5.x86_64.rpm | size : 1.1M , sha256 : 5236e9a50b0da51a8d552ad60ae4083cb5988a2d29fe0de2a120c4ca4b0cb5ec , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-1.0601079003.ph5.x86_64.rpm | size : 1.2M , sha256 : 52b9f29e28c03325967fb39308fc7f29aeba90f6a55489175686dc52a5ddaccc , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-1.0601079003.ph5.x86_64.rpm | size : 1.3M , sha256 : d0bd6a3c43d60e8f939611056acd7030053813428f4f184b6888e7929fca5574 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-1.0601079003.ph5.x86_64.rpm | size : 1.3M , sha256 : f2e5135ea7513cd4b9700a48ceb76580d389575a393a025d96f6d11d1be22b2f , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 0f1dc5349d91545434b6ebceed3bbd7bf8461011708f7a51be64d9665181f05c , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 185564c9866806f5034ae87355e216a9864d4f2d60d85b6aa3661e3286b940f0 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.1-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 052d2906fb4ff7966dbf8f5e0ae8e4eafaeac1382eab843f0a47127d7af92471 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 24e1e49a02f9583a677c89956e89489d3d75a0c204a84409ded73b9cd3e6df69 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-ice-1.11.14-1.0601079003.ph5.x86_64.rpm | size : 6.9M , sha256 : b8912db7afda2cade0c6046e00224eead75d3093f8bebca0fc801c73d039c622 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-ice-1.12.7-1.0601079003.ph5.x86_64.rpm | size : 7.6M , sha256 : 134b230277b0aec148c2a52a1779c561ff7b29f5733451e9939c521650dc765e , build time : Fri, 15 Mar 2024 20:37:55 UTC
  
linux-rt-drivers-intel-ice-1.13.7-1.0601079003.ph5.x86_64.rpm | size : 7.8M , sha256 : abc5213f1687de26161004ffd85b700562d2e6a0536a3f16f3d2557a11103e3b , build time : Fri, 15 Mar 2024 20:37:55 UTC
  
linux-rt-drivers-intel-ice-1.9.11-1.0601079003.ph5.x86_64.rpm | size : 6.2M , sha256 : ee4f6b11a1f0c51f544591f70b6e6775a1707bf5120cf95ae2e7e80861eae93b , build time : Fri, 15 Mar 2024 20:37:59 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 90fb16516ea4e288b2864e6773757166e3c222246029915bc007a05b0c70f384 , build time : Fri, 15 Mar 2024 20:36:50 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 34541292926d3540449c645e180af060e5b103a473f29a75de1f64f0faec1338 , build time : Fri, 15 Mar 2024 20:37:55 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : c0a489f4d26bbd99dfa2492f721fe29087723c8c97ec4f68622424ca3613614c , build time : Fri, 15 Mar 2024 20:37:55 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-1.0601079003.ph5.x86_64.rpm | size : 12K , sha256 : 5c5892544aa27ec66985af5d9c1b7e7ef89f56c95d604bc26a74ec2dfd60577a , build time : Fri, 15 Mar 2024 20:37:59 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.79-3.ph5.x86_64.rpm | size : 92K , sha256 : 2f73a0914ddf0d4901eb0fe822e08df2179da6e7615b0748a03f68eb8213a8a5 , build time : Fri, 15 Mar 2024 19:18:54 UTC
  
linux-esx-6.1.79-2.ph5.x86_64.rpm | size : 17M , sha256 : 7b6840739224f87050f15b60e87a40d198ae8c736e0146bb77650c1137dfce54 , build time : Sat, 16 Mar 2024 03:18:37 UTC
  
linux-esx-devel-6.1.79-2.ph5.x86_64.rpm | size : 12M , sha256 : 956f37b782408b80c4c1b683aefc19df157319d6c5f7d0a01a478636b2dd33f8 , build time : Fri, 15 Mar 2024 19:16:24 UTC
  
linux-esx-docs-6.1.79-2.ph5.x86_64.rpm | size : 9.3M , sha256 : ead6dc277993ef6db17afd602de29a78e0f08958dddf29c42512c1c57d3f74fb , build time : Fri, 15 Mar 2024 19:16:24 UTC
