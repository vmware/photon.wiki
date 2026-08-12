



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-92-0952
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2026-08-11
  
Affected Release: 5.0-92

## Details
  
Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2026-64227](https://nvd.nist.gov/vuln/detail/CVE-2026-64227)', '[CVE-2026-63970](https://nvd.nist.gov/vuln/detail/CVE-2026-63970)', '[CVE-2026-64375](https://nvd.nist.gov/vuln/detail/CVE-2026-64375)', '[CVE-2026-64364](https://nvd.nist.gov/vuln/detail/CVE-2026-64364)', '[CVE-2026-64390](https://nvd.nist.gov/vuln/detail/CVE-2026-64390)', '[CVE-2026-64280](https://nvd.nist.gov/vuln/detail/CVE-2026-64280)', '[CVE-2026-64287](https://nvd.nist.gov/vuln/detail/CVE-2026-64287)', '[CVE-2026-64206](https://nvd.nist.gov/vuln/detail/CVE-2026-64206)', '[CVE-2026-64361](https://nvd.nist.gov/vuln/detail/CVE-2026-64361)', '[CVE-2026-64341](https://nvd.nist.gov/vuln/detail/CVE-2026-64341)', '[CVE-2026-64286](https://nvd.nist.gov/vuln/detail/CVE-2026-64286)', '[CVE-2026-64401](https://nvd.nist.gov/vuln/detail/CVE-2026-64401)', '[CVE-2026-64363](https://nvd.nist.gov/vuln/detail/CVE-2026-64363)']
  
linux-esx - ['[CVE-2026-64227](https://nvd.nist.gov/vuln/detail/CVE-2026-64227)', '[CVE-2026-63970](https://nvd.nist.gov/vuln/detail/CVE-2026-63970)', '[CVE-2026-64375](https://nvd.nist.gov/vuln/detail/CVE-2026-64375)', '[CVE-2026-64364](https://nvd.nist.gov/vuln/detail/CVE-2026-64364)', '[CVE-2026-64390](https://nvd.nist.gov/vuln/detail/CVE-2026-64390)', '[CVE-2026-64280](https://nvd.nist.gov/vuln/detail/CVE-2026-64280)', '[CVE-2026-64287](https://nvd.nist.gov/vuln/detail/CVE-2026-64287)', '[CVE-2026-64206](https://nvd.nist.gov/vuln/detail/CVE-2026-64206)', '[CVE-2026-64361](https://nvd.nist.gov/vuln/detail/CVE-2026-64361)', '[CVE-2026-64341](https://nvd.nist.gov/vuln/detail/CVE-2026-64341)', '[CVE-2026-64286](https://nvd.nist.gov/vuln/detail/CVE-2026-64286)', '[CVE-2026-64401](https://nvd.nist.gov/vuln/detail/CVE-2026-64401)', '[CVE-2026-64363](https://nvd.nist.gov/vuln/detail/CVE-2026-64363)']

### Moderate
  
linux - ['[CVE-2026-64192](https://nvd.nist.gov/vuln/detail/CVE-2026-64192)']
  
linux-esx - ['[CVE-2026-64192](https://nvd.nist.gov/vuln/detail/CVE-2026-64192)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.12.103-1.ph5.x86_64.rpm | size : 52M , sha256 : 9336fa7e0a473fa33b5827c05c2901dcbb8a8fbbe916a9df2b8237426968f79f , build time : Tue, 11 Aug 2026 06:32:17 UTC
  
linux-devel-6.12.103-1.ph5.x86_64.rpm | size : 14M , sha256 : af17cec31a19d4cddc706e803c48b3c1377b0b31d4206b10a5c6e9d61cb8d404 , build time : Tue, 11 Aug 2026 06:32:17 UTC
  
linux-docs-6.12.103-1.ph5.x86_64.rpm | size : 11M , sha256 : 0e33512dd6e1b2e4ca99a3a3070ba74e3df7c62130389b1ef8466fb8040507af , build time : Tue, 11 Aug 2026 06:32:17 UTC
  
linux-drivers-gpu-6.12.103-1.ph5.x86_64.rpm | size : 7.9M , sha256 : 3bef8c8c4ac150529d024e846305b387dfb3805237fc196da54d862017c68465 , build time : Tue, 11 Aug 2026 06:32:17 UTC
  
linux-drivers-intel-i40e-2.30.18-1.0612103001.ph5.x86_64.rpm | size : 288K , sha256 : e095e1b4434726eb136ed7e08ecb138c2676fc486ffff41160f50031dae39379 , build time : Tue, 11 Aug 2026 07:25:57 UTC
  
linux-drivers-intel-i40e-docs-2.30.18-1.0612103001.ph5.x86_64.rpm | size : 40K , sha256 : d6d8245819d65bfd88d4dbf3bcbb86d5185585da08cb51ed176bb4020440bb50 , build time : Tue, 11 Aug 2026 07:25:57 UTC
  
linux-drivers-intel-iavf-4.13.16-1.0612103001.ph5.x86_64.rpm | size : 120K , sha256 : 02f92ee64649c603c3c67e0eb74ae6b88959bfa989dd2e1b14729ebd94a2defc , build time : Tue, 11 Aug 2026 07:26:18 UTC
  
linux-drivers-intel-iavf-docs-4.13.16-1.0612103001.ph5.x86_64.rpm | size : 20K , sha256 : c0d040eb35723927b715061c8df073a3c903c7285c1b72df280bd053fef4f531 , build time : Tue, 11 Aug 2026 07:26:18 UTC
  
linux-drivers-intel-ice-2.3.10-1.0612103001.ph5.x86_64.rpm | size : 592K , sha256 : cabf078527a9dc693879f803bd7a1aa012077415eca7bd8509ac4552d8a1dbbf , build time : Tue, 11 Aug 2026 07:26:26 UTC
  
linux-drivers-intel-ice-docs-2.3.10-1.0612103001.ph5.x86_64.rpm | size : 52K , sha256 : f11d64ac0ec6acfe83fa72b30c2ad3080f1da08de4d7670f86dbf52857c1e0e5 , build time : Tue, 11 Aug 2026 07:26:26 UTC
  
linux-drivers-sound-6.12.103-1.ph5.x86_64.rpm | size : 976K , sha256 : 19a18f6b00c88d7c996d080bab5d27edefe9a835103c61c805bfb4206a728c9e , build time : Tue, 11 Aug 2026 06:32:17 UTC
  
linux-esx-6.12.103-1.ph5.x86_64.rpm | size : 19M , sha256 : a726e6e2fecd8ade786b384ddfbb767686ccd4c86e5a6310b6a1107dd01e7f89 , build time : Tue, 11 Aug 2026 06:32:08 UTC
  
linux-esx-devel-6.12.103-1.ph5.x86_64.rpm | size : 13M , sha256 : a413965acd6ff8d9a22ce0bd6976f648ed0fa133ce338b800b8fddc8a6403b6a , build time : Tue, 11 Aug 2026 06:32:08 UTC
  
linux-esx-docs-6.12.103-1.ph5.x86_64.rpm | size : 11M , sha256 : 84e0ea470d9529d804ce78adf956f48fca34dde5df5fe611d88a5f3d1e87addd , build time : Tue, 11 Aug 2026 06:32:08 UTC
  
linux-esx-drivers-intel-i40e-2.30.18-1.0612103001.ph5.x86_64.rpm | size : 228K , sha256 : 0b9cf07fcf8f668102b28b2ae3c822a00f62f0490cf6965ee2526c2332e57234 , build time : Tue, 11 Aug 2026 07:02:02 UTC
  
linux-esx-drivers-intel-i40e-docs-2.30.18-1.0612103001.ph5.x86_64.rpm | size : 40K , sha256 : 0dc867e6f7d860b7345cafc707547be6c3d69a0d540a723b6e18fc00ab31a8be , build time : Tue, 11 Aug 2026 07:02:02 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612103001.ph5.x86_64.rpm | size : 100K , sha256 : 0016ebaeaba16f68c265eaef52e1977df35a62afcedc2f52675ab703be43bed7 , build time : Tue, 11 Aug 2026 07:01:55 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612103001.ph5.x86_64.rpm | size : 20K , sha256 : dcc2dbb2d01a058560a5d3e34cea6b5bdd3f11f241285483a2f2d6a0a07613fc , build time : Tue, 11 Aug 2026 07:01:55 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612103001.ph5.x86_64.rpm | size : 476K , sha256 : 0f8e22cf77e5e86497af89b1222efc570a9292bef714554b2d2c9c6f51c8581d , build time : Tue, 11 Aug 2026 07:01:50 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612103001.ph5.x86_64.rpm | size : 52K , sha256 : 6b005c38bf420252a19907e504f5410957e243a00b22a89c3d9b184116f88281 , build time : Tue, 11 Aug 2026 07:01:50 UTC
  
linux-python3-perf-6.12.103-1.ph5.x86_64.rpm | size : 1.7M , sha256 : 4866ce094fa4153a52b25cb1745394f78e1ef648c0573458feb45692057fc22e , build time : Tue, 11 Aug 2026 06:32:17 UTC
  
linux-tools-6.12.103-1.ph5.x86_64.rpm | size : 2.4M , sha256 : 1e56b484f3cc314f1e2548483c7a7fd4254509e6efb745de5acff51d716c91f2 , build time : Tue, 11 Aug 2026 06:32:17 UTC
  
linux-esx-6.12.103-1.ph5.x86_64.rpm | size : 19M , sha256 : a726e6e2fecd8ade786b384ddfbb767686ccd4c86e5a6310b6a1107dd01e7f89 , build time : Tue, 11 Aug 2026 06:32:08 UTC
  
linux-esx-devel-6.12.103-1.ph5.x86_64.rpm | size : 13M , sha256 : a413965acd6ff8d9a22ce0bd6976f648ed0fa133ce338b800b8fddc8a6403b6a , build time : Tue, 11 Aug 2026 06:32:08 UTC
  
linux-esx-docs-6.12.103-1.ph5.x86_64.rpm | size : 11M , sha256 : 84e0ea470d9529d804ce78adf956f48fca34dde5df5fe611d88a5f3d1e87addd , build time : Tue, 11 Aug 2026 06:32:08 UTC
  
linux-esx-drivers-intel-i40e-2.30.18-1.0612103001.ph5.x86_64.rpm | size : 228K , sha256 : 0b9cf07fcf8f668102b28b2ae3c822a00f62f0490cf6965ee2526c2332e57234 , build time : Tue, 11 Aug 2026 07:02:02 UTC
  
linux-esx-drivers-intel-i40e-docs-2.30.18-1.0612103001.ph5.x86_64.rpm | size : 40K , sha256 : 0dc867e6f7d860b7345cafc707547be6c3d69a0d540a723b6e18fc00ab31a8be , build time : Tue, 11 Aug 2026 07:02:02 UTC
  
linux-esx-drivers-intel-iavf-4.13.16-1.0612103001.ph5.x86_64.rpm | size : 100K , sha256 : 0016ebaeaba16f68c265eaef52e1977df35a62afcedc2f52675ab703be43bed7 , build time : Tue, 11 Aug 2026 07:01:55 UTC
  
linux-esx-drivers-intel-iavf-docs-4.13.16-1.0612103001.ph5.x86_64.rpm | size : 20K , sha256 : dcc2dbb2d01a058560a5d3e34cea6b5bdd3f11f241285483a2f2d6a0a07613fc , build time : Tue, 11 Aug 2026 07:01:55 UTC
  
linux-esx-drivers-intel-ice-2.3.10-1.0612103001.ph5.x86_64.rpm | size : 476K , sha256 : 0f8e22cf77e5e86497af89b1222efc570a9292bef714554b2d2c9c6f51c8581d , build time : Tue, 11 Aug 2026 07:01:50 UTC
  
linux-esx-drivers-intel-ice-docs-2.3.10-1.0612103001.ph5.x86_64.rpm | size : 52K , sha256 : 6b005c38bf420252a19907e504f5410957e243a00b22a89c3d9b184116f88281 , build time : Tue, 11 Aug 2026 07:01:50 UTC
