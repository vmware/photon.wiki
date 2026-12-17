



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-1063

Type            : Security

Severity        : ['Critical']

Issue date      : 2026-11-02

Affected Release: 5.0-90

## Details

Updates of ['linux', 'python3-PyJWT', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-89530](https://nvd.nist.gov/vuln/detail/CVE-2026-89530)', '[CVE-2026-74611](https://nvd.nist.gov/vuln/detail/CVE-2026-74611)', '[CVE-2026-89702](https://nvd.nist.gov/vuln/detail/CVE-2026-89702)']

python3-PyJWT - ['[CVE-2026-102268](https://nvd.nist.gov/vuln/detail/CVE-2026-102268)', '[CVE-2026-102267](https://nvd.nist.gov/vuln/detail/CVE-2026-102267)']

linux-esx - ['[CVE-2026-89530](https://nvd.nist.gov/vuln/detail/CVE-2026-89530)', '[CVE-2026-74611](https://nvd.nist.gov/vuln/detail/CVE-2026-74611)', '[CVE-2026-89702](https://nvd.nist.gov/vuln/detail/CVE-2026-89702)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.1.190-3.ph5.x86_64.rpm | size : 46M , sha256 : 648912f51d81a929e2636d3083f883db60273f7cfb5b0dd3f21e148a35ade1f5 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-devel-6.1.190-3.ph5.x86_64.rpm | size : 13M , sha256 : 2172d34f5394025e8021c64bc738eeb294413fedb8cb50908de76d1e70f9c708 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-docs-6.1.190-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 8a3f728f4c4d5d393a8fd5b7a18fff593914fbde8ebcff4626bdaae92e012408 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-drivers-gpu-6.1.190-3.ph5.x86_64.rpm | size : 5.2M , sha256 : a79fd1ed2490c3360ff8fc4cfd58e1b06eb7ee5831a1a9e04d36784c93809024 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-drivers-intel-i40e-2.22.18-10.0601190003.ph5.x86_64.rpm | size : 268K , sha256 : 6eb73a703d1d0fa7c5088dfaff8179b6ba7d4258e5ce35063747e520aa9ce4c5 , build time : Mon, 02 Nov 2026 18:37:43 UTC

linux-drivers-intel-i40e-docs-2.22.18-10.0601190003.ph5.x86_64.rpm | size : 12K , sha256 : ef867a2503be9bda1c689784d9dc453d113c6575140cd2f9d35b4018db754688 , build time : Mon, 02 Nov 2026 18:37:43 UTC

linux-drivers-intel-iavf-4.9.5-9.0601190003.ph5.x86_64.rpm | size : 108K , sha256 : f80ae13f8056ab6757ae229794b42ee85089080d8cf4ad395e92bc44d7c164d8 , build time : Mon, 02 Nov 2026 18:38:10 UTC

linux-drivers-intel-iavf-docs-4.9.5-9.0601190003.ph5.x86_64.rpm | size : 8.0K , sha256 : f78cdd3e7e909ab508cee13ca28940377d91a8d45848815352c952635c8889ed , build time : Mon, 02 Nov 2026 18:38:10 UTC

linux-drivers-intel-ice-1.13.7-9.0601190003.ph5.x86_64.rpm | size : 524K , sha256 : 62d368a520b4f5c449b1c7d593ceccdeaebe06065400b69e48025dd64b7d6166 , build time : Mon, 02 Nov 2026 18:37:33 UTC

linux-drivers-intel-ice-docs-1.13.7-9.0601190003.ph5.x86_64.rpm | size : 12K , sha256 : f58cdbed751f4fbf756d098d4cf83af00ced747e03d861e65c327840b3fa49eb , build time : Mon, 02 Nov 2026 18:37:33 UTC

linux-drivers-sound-6.1.190-3.ph5.x86_64.rpm | size : 1020K , sha256 : 2d49efb54479bb3c56f4c8a87de14cbd0278e3ec81e0b9ac2ad85cca7743ffb8 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-6.1.190-3.ph5.x86_64.rpm | size : 17M , sha256 : b2c6e2ed0030e3d4e0b6465be7ef0d278b196801cad7de2297c404a0be4f4a2c , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-devel-6.1.190-3.ph5.x86_64.rpm | size : 12M , sha256 : 42c7cb331f896068f4eac245c4c9fcf7b1aa8eb2db518bd0eeb275cb7f143c60 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-docs-6.1.190-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 2b64eea66f9c8b00082a61e91ccb12ba03ac75f88ff6c2d42505d4af6dba8155 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-drivers-intel-i40e-2.22.18-10.0601190003.ph5.x86_64.rpm | size : 228K , sha256 : c3420b4846c5bbdb5ae4257efdc9e97697730ad056e7f362bd1066a10048dc3e , build time : Mon, 02 Nov 2026 18:17:38 UTC

linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601190003.ph5.x86_64.rpm | size : 12K , sha256 : 29c0c39ac4a48edfb15ebb4109af945049567e99449820d5b069e1a262c41d54 , build time : Mon, 02 Nov 2026 18:17:38 UTC

linux-esx-drivers-intel-iavf-4.9.5-9.0601190003.ph5.x86_64.rpm | size : 92K , sha256 : 7c7025fb5e9dd5e4be61e1024e51b325d989adfcda96ff70aeb5877015219ccb , build time : Mon, 02 Nov 2026 18:17:47 UTC

linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601190003.ph5.x86_64.rpm | size : 8.0K , sha256 : c112b69761bb9f4703f36999131d95ed921da3196c146eb9cf79ff4216b6429b , build time : Mon, 02 Nov 2026 18:17:47 UTC

linux-esx-drivers-intel-ice-1.13.7-9.0601190003.ph5.x86_64.rpm | size : 456K , sha256 : 0f84f920a53ea9d91a4f5a905edb8fe66e354122b0a39385e9ba0a280fe55812 , build time : Mon, 02 Nov 2026 18:17:23 UTC

linux-esx-drivers-intel-ice-docs-1.13.7-9.0601190003.ph5.x86_64.rpm | size : 12K , sha256 : 9fa6efac10b01aeeb78402bafb3d9bcd1aa26679020dcda4f1a7cf62c6b49e90 , build time : Mon, 02 Nov 2026 18:17:23 UTC

linux-python3-perf-6.1.190-3.ph5.x86_64.rpm | size : 224K , sha256 : c4d64a122c54a7dc53c3efb72f990fc68a4d8cbc10e33dd5471c0a0ebd6f6886 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-rt-6.1.190-3.ph5.x86_64.rpm | size : 33M , sha256 : ab8afd49ab095ea0760b8617b1d698dcb0f51d564d89c19e7169beaf996cbae2 , build time : Mon, 02 Nov 2026 17:43:03 UTC

linux-rt-devel-6.1.190-3.ph5.x86_64.rpm | size : 12M , sha256 : 78ef79c33b38d12a704dab965f2fa38242cc6e99f6d00615e5b811d5859b745b , build time : Mon, 02 Nov 2026 17:43:03 UTC

linux-rt-docs-6.1.190-3.ph5.x86_64.rpm | size : 9.3M , sha256 : c8c7689df849d390c15da647560592c6cab76d14061c899586d8ce405d41b86f , build time : Mon, 02 Nov 2026 17:43:03 UTC

linux-rt-drivers-intel-i40e-2.25.7-8.0601190003.ph5.x86_64.rpm | size : 260K , sha256 : bd720438e2df1be3a081f66d170846c6225bb3147a3142a292bbfd7436edd977 , build time : Mon, 02 Nov 2026 18:32:12 UTC

linux-rt-drivers-intel-i40e-docs-2.25.7-8.0601190003.ph5.x86_64.rpm | size : 12K , sha256 : 349fead267498d4c0dfaea992a8c40f61362959fd288f91f8f4680d6c1be4bc3 , build time : Mon, 02 Nov 2026 18:32:12 UTC

linux-rt-drivers-intel-iavf-4.11.1-7.0601190003.ph5.x86_64.rpm | size : 108K , sha256 : 9e1283eba44ddab0b3ae73a17452ab45c595748ef6be2c62db5e3498ac772edb , build time : Mon, 02 Nov 2026 18:31:57 UTC

linux-rt-drivers-intel-iavf-docs-4.11.1-7.0601190003.ph5.x86_64.rpm | size : 8.0K , sha256 : 9d68a0c92f380e900aa9bd56e89e4092d3766110e91e86b8732b58a72521aaff , build time : Mon, 02 Nov 2026 18:31:57 UTC

linux-rt-drivers-intel-ice-1.14.9-7.0601190003.ph5.x86_64.rpm | size : 500K , sha256 : b37d6814ddc4a69ab48516a7c2d9e39ee217415dbbf818ed3952c5a2c6fa1f02 , build time : Mon, 02 Nov 2026 18:31:46 UTC

linux-rt-drivers-intel-ice-docs-1.14.9-7.0601190003.ph5.x86_64.rpm | size : 48K , sha256 : 1fd27ffb2e664b4ed94844eadc0b4fd4893dbf2ba75226991848f9ac89ef4592 , build time : Mon, 02 Nov 2026 18:31:46 UTC

linux-rt-stalld-ebpf-plugin-6.1.190-3.ph5.x86_64.rpm | size : 84K , sha256 : d310efe5db7d8fd6fd71d6191d2d90b83dcef729e71f2ccca056ba7183d6998b , build time : Mon, 02 Nov 2026 17:43:03 UTC

linux-tools-6.1.190-3.ph5.x86_64.rpm | size : 2.1M , sha256 : b85d1228b885a68aaec38f074bef73de1b802ccda8b80c0340bee3480754996f , build time : Mon, 02 Nov 2026 17:42:58 UTC

python3-PyJWT-2.8.0-2.2.3.ph5.noarch.rpm | size : 64K , sha256 : 7ac342e0aec35bd599499b94986e070323c450c013e463b483a95131d262ff79 , build time : Mon, 02 Nov 2026 17:42:34 UTC

linux-esx-6.1.190-3.ph5.x86_64.rpm | size : 17M , sha256 : b2c6e2ed0030e3d4e0b6465be7ef0d278b196801cad7de2297c404a0be4f4a2c , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-devel-6.1.190-3.ph5.x86_64.rpm | size : 12M , sha256 : 42c7cb331f896068f4eac245c4c9fcf7b1aa8eb2db518bd0eeb275cb7f143c60 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-docs-6.1.190-3.ph5.x86_64.rpm | size : 9.3M , sha256 : 2b64eea66f9c8b00082a61e91ccb12ba03ac75f88ff6c2d42505d4af6dba8155 , build time : Mon, 02 Nov 2026 17:42:58 UTC

linux-esx-drivers-intel-i40e-2.22.18-10.0601190003.ph5.x86_64.rpm | size : 228K , sha256 : c3420b4846c5bbdb5ae4257efdc9e97697730ad056e7f362bd1066a10048dc3e , build time : Mon, 02 Nov 2026 18:17:38 UTC

linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601190003.ph5.x86_64.rpm | size : 12K , sha256 : 29c0c39ac4a48edfb15ebb4109af945049567e99449820d5b069e1a262c41d54 , build time : Mon, 02 Nov 2026 18:17:38 UTC

linux-esx-drivers-intel-iavf-4.9.5-9.0601190003.ph5.x86_64.rpm | size : 92K , sha256 : 7c7025fb5e9dd5e4be61e1024e51b325d989adfcda96ff70aeb5877015219ccb , build time : Mon, 02 Nov 2026 18:17:47 UTC

linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601190003.ph5.x86_64.rpm | size : 8.0K , sha256 : c112b69761bb9f4703f36999131d95ed921da3196c146eb9cf79ff4216b6429b , build time : Mon, 02 Nov 2026 18:17:47 UTC

linux-esx-drivers-intel-ice-1.13.7-9.0601190003.ph5.x86_64.rpm | size : 456K , sha256 : 0f84f920a53ea9d91a4f5a905edb8fe66e354122b0a39385e9ba0a280fe55812 , build time : Mon, 02 Nov 2026 18:17:23 UTC

linux-esx-drivers-intel-ice-docs-1.13.7-9.0601190003.ph5.x86_64.rpm | size : 12K , sha256 : 9fa6efac10b01aeeb78402bafb3d9bcd1aa26679020dcda4f1a7cf62c6b49e90 , build time : Mon, 02 Nov 2026 18:17:23 UTC
