



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-91-0806
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2026-04-07
  
Affected Release: 5.0-91

## Details
  
Updates of ['ImageMagick', 'linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
ImageMagick - ['[CVE-2026-32636](https://nvd.nist.gov/vuln/detail/CVE-2026-32636)']
  
linux-esx - ['[CVE-2026-23408](https://nvd.nist.gov/vuln/detail/CVE-2026-23408)', '[CVE-2026-23410](https://nvd.nist.gov/vuln/detail/CVE-2026-23410)', '[CVE-2026-23411](https://nvd.nist.gov/vuln/detail/CVE-2026-23411)', '[CVE-2026-23407](https://nvd.nist.gov/vuln/detail/CVE-2026-23407)']
  
linux - ['[CVE-2026-23408](https://nvd.nist.gov/vuln/detail/CVE-2026-23408)', '[CVE-2026-23410](https://nvd.nist.gov/vuln/detail/CVE-2026-23410)', '[CVE-2026-23411](https://nvd.nist.gov/vuln/detail/CVE-2026-23411)', '[CVE-2026-23407](https://nvd.nist.gov/vuln/detail/CVE-2026-23407)']

### Moderate
  
ImageMagick - ['[BDSA-2026-5621](https://nvd.nist.gov/vuln/detail/BDSA-2026-5621)', '[CVE-2026-33536](https://nvd.nist.gov/vuln/detail/CVE-2026-33536)', '[CVE-2026-33535](https://nvd.nist.gov/vuln/detail/CVE-2026-33535)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
ImageMagick-7.1.2.18-1.1.ph5.x86_64.rpm | size : 64K , sha256 : 8a187753f0bb531340924e9affac50cee0cd316b1f90d07ed8778dfb4711eccc , build time : Tue, 07 Apr 2026 12:51:15 UTC
  
ImageMagick-c++-7.1.2.18-1.1.ph5.x86_64.rpm | size : 180K , sha256 : f3ba7e7115ebc872895b413b291cb9190c0265816d4ea97e05152c72fccab340 , build time : Tue, 07 Apr 2026 12:51:15 UTC
  
ImageMagick-c++-devel-7.1.2.18-1.1.ph5.x86_64.rpm | size : 64K , sha256 : 7fbd16054b75d22908041d621370d6f07dd6d1fd4825fcd442c426e6fbdd697e , build time : Tue, 07 Apr 2026 12:51:15 UTC
  
ImageMagick-devel-7.1.2.18-1.1.ph5.x86_64.rpm | size : 92K , sha256 : cbfedd03d7a0a5d1cd4e0d372079b3646c8216764afe7b33e9e638cab048aef5 , build time : Tue, 07 Apr 2026 12:51:15 UTC
  
ImageMagick-doc-7.1.2.18-1.1.ph5.x86_64.rpm | size : 5.9M , sha256 : 341a23e72a2d1577e6d0c15f05148cd784042b97a022ac93eeecc52cca564715 , build time : Tue, 07 Apr 2026 12:51:15 UTC
  
ImageMagick-libs-7.1.2.18-1.1.ph5.x86_64.rpm | size : 1.8M , sha256 : 9978d3d250245f37145058b15d7e05ff69d24fb8b91bef30aca86c30deee2018 , build time : Tue, 07 Apr 2026 12:51:15 UTC
  
linux-esx-6.1.166-3.ph5.x86_64.rpm | size : 17M , sha256 : f9a99604bb852a0f62bce0778c02733384caee9ece000449586b1891f971fe96 , build time : Tue, 07 Apr 2026 12:52:11 UTC
  
linux-esx-devel-6.1.166-3.ph5.x86_64.rpm | size : 12M , sha256 : 60ac5ccd01895d16d39099ca3103f45c1eea64d76b2ae87738d553d3663da5b2 , build time : Tue, 07 Apr 2026 12:52:11 UTC
  
linux-esx-docs-6.1.166-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 6cd31ff6806412f7240fb04cb451bff7edf80c6bb61c53d88e8422c7905514de , build time : Tue, 07 Apr 2026 12:52:11 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601166003.ph5.x86_64.rpm | size : 228K , sha256 : ed971b6449753bd1fab43632fe8053441505e4d0dde2cdaefe3d944e2d2ff832 , build time : Tue, 07 Apr 2026 13:27:08 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601166003.ph5.x86_64.rpm | size : 12K , sha256 : f1f5f5082f21f2180b794d20184936d36b23ed0b5ba7eca289967d88e8831e4f , build time : Tue, 07 Apr 2026 13:27:08 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601166003.ph5.x86_64.rpm | size : 96K , sha256 : ed67f73f73445d6fbee4873fd562917508a4398b343bdba464c2b379221665b3 , build time : Tue, 07 Apr 2026 13:27:03 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601166003.ph5.x86_64.rpm | size : 12K , sha256 : 3797a0c698508b26f811b333bf44c79ea60810708a8d9f758b984d93b950452c , build time : Tue, 07 Apr 2026 13:27:03 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601166003.ph5.x86_64.rpm | size : 456K , sha256 : 1fad4e0b14e2d7d66ba99c6e7f8548ab1d6578547edf9943068b0133fd9c8aef , build time : Tue, 07 Apr 2026 13:27:13 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601166003.ph5.x86_64.rpm | size : 12K , sha256 : 98dbd74f0c54794d3afacde21862878100aeb29dab7a7429c61d193c85ade477 , build time : Tue, 07 Apr 2026 13:27:13 UTC
  
linux-6.1.166-3.ph5.x86_64.rpm | size : 46M , sha256 : 01a7daf9db8a4b4f846db3507226d2f50d5eb91d6356ee7b69b8ec566a947a16 , build time : Tue, 07 Apr 2026 12:52:11 UTC
  
linux-devel-6.1.166-3.ph5.x86_64.rpm | size : 13M , sha256 : f39af772030a09de9709a49737e4953cbfdfa2f156f1203d50789f7b0596ecfe , build time : Tue, 07 Apr 2026 12:52:11 UTC
  
linux-docs-6.1.166-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 3f4869f48e1cd9d990bb5dbb0fda32c1ee26f699a93515e4935e02251908b8f3 , build time : Tue, 07 Apr 2026 12:52:11 UTC
  
linux-drivers-gpu-6.1.166-3.ph5.x86_64.rpm | size : 5.2M , sha256 : c597a5bb0ffa2616572efb906df2e615b0b1ea2db960b953885bb216d44dadae , build time : Tue, 07 Apr 2026 12:52:11 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601166003.ph5.x86_64.rpm | size : 268K , sha256 : c09e7c7d8bd7b47f2bc1ac0a78dc3aa0dff8e4c125d3c5002b224197c31bb257 , build time : Tue, 07 Apr 2026 13:49:08 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601166003.ph5.x86_64.rpm | size : 12K , sha256 : 68949a7000807cc6812f364ae46248a9ac7b9e68d55b476c2450cf6247388c98 , build time : Tue, 07 Apr 2026 13:49:08 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601166003.ph5.x86_64.rpm | size : 108K , sha256 : fc2fbd8112d6526e64588c12201c359efc7c46648e8bfe1035879d4777024f01 , build time : Tue, 07 Apr 2026 13:49:16 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601166003.ph5.x86_64.rpm | size : 12K , sha256 : 3313f9cda050d1c76883a889b4e42fbdf3073a6a1ac27c4a9a828b3f07cfcdc7 , build time : Tue, 07 Apr 2026 13:49:16 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601166003.ph5.x86_64.rpm | size : 524K , sha256 : 7fbaec9d062983c7b316a30ae80fcbbfef978722262aff43fa0bbeaf693a7694 , build time : Tue, 07 Apr 2026 13:48:59 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601166003.ph5.x86_64.rpm | size : 12K , sha256 : 5d3d144d8e517524478f87f98e95d6051867d076831c33ca33b7f636fb3af311 , build time : Tue, 07 Apr 2026 13:48:59 UTC
  
linux-drivers-sound-6.1.166-3.ph5.x86_64.rpm | size : 1016K , sha256 : 8cb49af578b544402c121a7ce2280fdf1c3ea46b80b9f0e31396ede2f0a557d8 , build time : Tue, 07 Apr 2026 12:52:11 UTC
  
linux-esx-6.1.166-3.ph5.x86_64.rpm | size : 17M , sha256 : f9a99604bb852a0f62bce0778c02733384caee9ece000449586b1891f971fe96 , build time : Tue, 07 Apr 2026 12:52:11 UTC
  
linux-esx-devel-6.1.166-3.ph5.x86_64.rpm | size : 12M , sha256 : 60ac5ccd01895d16d39099ca3103f45c1eea64d76b2ae87738d553d3663da5b2 , build time : Tue, 07 Apr 2026 12:52:11 UTC
  
linux-esx-docs-6.1.166-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 6cd31ff6806412f7240fb04cb451bff7edf80c6bb61c53d88e8422c7905514de , build time : Tue, 07 Apr 2026 12:52:11 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601166003.ph5.x86_64.rpm | size : 228K , sha256 : ed971b6449753bd1fab43632fe8053441505e4d0dde2cdaefe3d944e2d2ff832 , build time : Tue, 07 Apr 2026 13:27:08 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601166003.ph5.x86_64.rpm | size : 12K , sha256 : f1f5f5082f21f2180b794d20184936d36b23ed0b5ba7eca289967d88e8831e4f , build time : Tue, 07 Apr 2026 13:27:08 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601166003.ph5.x86_64.rpm | size : 96K , sha256 : ed67f73f73445d6fbee4873fd562917508a4398b343bdba464c2b379221665b3 , build time : Tue, 07 Apr 2026 13:27:03 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601166003.ph5.x86_64.rpm | size : 12K , sha256 : 3797a0c698508b26f811b333bf44c79ea60810708a8d9f758b984d93b950452c , build time : Tue, 07 Apr 2026 13:27:03 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601166003.ph5.x86_64.rpm | size : 456K , sha256 : 1fad4e0b14e2d7d66ba99c6e7f8548ab1d6578547edf9943068b0133fd9c8aef , build time : Tue, 07 Apr 2026 13:27:13 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601166003.ph5.x86_64.rpm | size : 12K , sha256 : 98dbd74f0c54794d3afacde21862878100aeb29dab7a7429c61d193c85ade477 , build time : Tue, 07 Apr 2026 13:27:13 UTC
  
linux-python3-perf-6.1.166-3.ph5.x86_64.rpm | size : 220K , sha256 : 564892aab6ef13a2f0dcbca62a5ae6b71c76696c7ba5464d2e1d1005f5d254f5 , build time : Tue, 07 Apr 2026 12:52:11 UTC
  
linux-rt-6.1.166-3.ph5.x86_64.rpm | size : 33M , sha256 : 9fb0d7518988f670a472d387540c9a5f847ae6cfbafee09e1923014762723dd2 , build time : Tue, 07 Apr 2026 12:52:03 UTC
  
linux-rt-devel-6.1.166-3.ph5.x86_64.rpm | size : 12M , sha256 : f46b09b1b9e0a5385f3b35fde4228c1b1eb7a902f517265b3bc9d54803a7f4bf , build time : Tue, 07 Apr 2026 12:52:03 UTC
  
linux-rt-docs-6.1.166-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 89ce35734392b95e55cb9f100254d278fc1f116f41c7af6d76d47d2dffe44f0f , build time : Tue, 07 Apr 2026 12:52:03 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-8.0601166003.ph5.x86_64.rpm | size : 260K , sha256 : 1d93573a2c0735462f2d9c6e4bdde17d8f39f822aabb0225117079747663163a , build time : Tue, 07 Apr 2026 13:39:41 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-8.0601166003.ph5.x86_64.rpm | size : 12K , sha256 : 06d18ef177e7dd755a9a354705ab77ac9ff5f434fee8b1da786c1ae4d3212fbd , build time : Tue, 07 Apr 2026 13:39:41 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-7.0601166003.ph5.x86_64.rpm | size : 108K , sha256 : 6cfdb2c2feacea6ad93c40d45ce9779aec95579cbf7ad866396fa42322bb30c8 , build time : Tue, 07 Apr 2026 13:39:35 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-7.0601166003.ph5.x86_64.rpm | size : 12K , sha256 : 18f00e5ce57c543b2cf89f4b7ab0fa5f2f8b717ea22ff01359d3948704d379d0 , build time : Tue, 07 Apr 2026 13:39:35 UTC
  
linux-rt-drivers-intel-ice-1.14.9-7.0601166003.ph5.x86_64.rpm | size : 500K , sha256 : 13324322f2b499ce7bc8a6c972295d6e532ba224bdcc412cf253bcc1e092905b , build time : Tue, 07 Apr 2026 13:39:47 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-7.0601166003.ph5.x86_64.rpm | size : 48K , sha256 : c81be32c19c73bcb7325b971e1357b381fcc4279935d19c291fdab5a56dcf91f , build time : Tue, 07 Apr 2026 13:39:47 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.166-3.ph5.x86_64.rpm | size : 80K , sha256 : 853c4ca5010cdc4b66c7365f15106465f43fafe1ca03751b2907d8ac0986351f , build time : Tue, 07 Apr 2026 12:52:03 UTC
  
linux-tools-6.1.166-3.ph5.x86_64.rpm | size : 2.1M , sha256 : b52ef9897ab123a8eec404058ba3b7637d90f05b205bd0c876fd741853772955 , build time : Tue, 07 Apr 2026 12:52:11 UTC
