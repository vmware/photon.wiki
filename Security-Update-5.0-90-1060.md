



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-1060

Type            : Security

Severity        : ['Critical']

Issue date      : 2026-10-30

Affected Release: 5.0-90

## Details

Updates of ['linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux-esx - ['[CVE-2026-90037](https://nvd.nist.gov/vuln/detail/CVE-2026-90037)', '[CVE-2026-89659](https://nvd.nist.gov/vuln/detail/CVE-2026-89659)', '[CVE-2026-80668](https://nvd.nist.gov/vuln/detail/CVE-2026-80668)']

linux - ['[CVE-2026-90037](https://nvd.nist.gov/vuln/detail/CVE-2026-90037)', '[CVE-2026-89659](https://nvd.nist.gov/vuln/detail/CVE-2026-89659)', '[CVE-2026-80668](https://nvd.nist.gov/vuln/detail/CVE-2026-80668)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-esx-6.1.190-2.ph5.x86_64.rpm | size : 17M , sha256 : 8e15c851ff1a4bebe56d5aef96fb9548d94ddfc4f644fe72537a02eb70d50121 , build time : Thu, 29 Oct 2026 22:41:50 UTC

linux-esx-devel-6.1.190-2.ph5.x86_64.rpm | size : 12M , sha256 : a4729b3708a330119f24107016707b3b0dbbd66eeb565dcaade7ec92f7964a9a , build time : Thu, 29 Oct 2026 22:41:50 UTC

linux-esx-docs-6.1.190-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 6c07c8276eb2eed358a68eff54c219df6f1f3f43f509e0daa75a8b02829d7977 , build time : Thu, 29 Oct 2026 22:41:50 UTC

linux-esx-drivers-intel-i40e-2.22.18-10.0601190002.ph5.x86_64.rpm | size : 228K , sha256 : 71f71ff779c9b58ae12b05b69a715e6d363ed0badc2b54097cd2dbc2d2ff8c75 , build time : Thu, 29 Oct 2026 23:12:23 UTC

linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601190002.ph5.x86_64.rpm | size : 12K , sha256 : f25c2ae7141b92e7001d9abbd596e7de239290131392fc7f38ba297b8f67851e , build time : Thu, 29 Oct 2026 23:12:23 UTC

linux-esx-drivers-intel-iavf-4.9.5-9.0601190002.ph5.x86_64.rpm | size : 92K , sha256 : 873efe458d9efad82037e3e82c8f804bb5fd6a0470426801c0ad2b05e84995e3 , build time : Thu, 29 Oct 2026 23:12:14 UTC

linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601190002.ph5.x86_64.rpm | size : 8.0K , sha256 : 64aba3d4802a2559cbd269f5fdd010e4744c2d8b8e22a4fda1a0438780080af3 , build time : Thu, 29 Oct 2026 23:12:14 UTC

linux-esx-drivers-intel-ice-1.13.7-9.0601190002.ph5.x86_64.rpm | size : 456K , sha256 : 46f36169321cdfae1e85f9291b42175612b728ded4758927adc7c9f16e673b8f , build time : Thu, 29 Oct 2026 23:11:58 UTC

linux-esx-drivers-intel-ice-docs-1.13.7-9.0601190002.ph5.x86_64.rpm | size : 12K , sha256 : f6ff6441bd28416e781fdd149722527c494ae470811bb30fd2c57fd837e5b286 , build time : Thu, 29 Oct 2026 23:11:58 UTC

linux-6.1.190-2.ph5.x86_64.rpm | size : 46M , sha256 : 62bf8d6a154637140bd6c4034e47a298f6d2fdcfaa80869eb49882339878efb5 , build time : Thu, 29 Oct 2026 22:41:50 UTC

linux-devel-6.1.190-2.ph5.x86_64.rpm | size : 13M , sha256 : 6bfac4a6c6cfc8e707489b1c171ae004a88de463e380c65fa9ded98755267258 , build time : Thu, 29 Oct 2026 22:41:50 UTC

linux-docs-6.1.190-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 69c8a609f640fc936c4a2c275de899503cee06b14f9e28c0a4a64e30cb4cfc1e , build time : Thu, 29 Oct 2026 22:41:50 UTC

linux-drivers-gpu-6.1.190-2.ph5.x86_64.rpm | size : 5.2M , sha256 : dac82a7bcda67ab1458a865449edc5384d33392604bf13f49d290c7817dc634f , build time : Thu, 29 Oct 2026 22:41:50 UTC

linux-drivers-intel-i40e-2.22.18-10.0601190002.ph5.x86_64.rpm | size : 264K , sha256 : 22fbf89ae695ed86148ffe76a35ab195152c6b25b67fc9d3547ba63ac352c228 , build time : Thu, 29 Oct 2026 23:34:34 UTC

linux-drivers-intel-i40e-docs-2.22.18-10.0601190002.ph5.x86_64.rpm | size : 12K , sha256 : 17e3d0f4c841498bcc57b9d39159f351cb05ee7f69869b7b9d28e49a21af2028 , build time : Thu, 29 Oct 2026 23:34:34 UTC

linux-drivers-intel-iavf-4.9.5-9.0601190002.ph5.x86_64.rpm | size : 108K , sha256 : c0ce45e4fec12e8e06897256bc02c210669f033a5e0f3aaf8fd0db39e090ccc6 , build time : Thu, 29 Oct 2026 23:34:07 UTC

linux-drivers-intel-iavf-docs-4.9.5-9.0601190002.ph5.x86_64.rpm | size : 8.0K , sha256 : c1088611f53c75e4b51ffa2939ed87859b7224c69ca7f67e279bf475f2002d9e , build time : Thu, 29 Oct 2026 23:34:07 UTC

linux-drivers-intel-ice-1.13.7-9.0601190002.ph5.x86_64.rpm | size : 528K , sha256 : e80d182d0eeaa13c93c60d4d19d8329756b88a921ede35578d385a96d336235a , build time : Thu, 29 Oct 2026 23:34:16 UTC

linux-drivers-intel-ice-docs-1.13.7-9.0601190002.ph5.x86_64.rpm | size : 12K , sha256 : 34971d0150b1d8fcb1ec485859eab9c4c83baf21950fa4db13bb95f3aacba8bd , build time : Thu, 29 Oct 2026 23:34:16 UTC

linux-drivers-sound-6.1.190-2.ph5.x86_64.rpm | size : 1020K , sha256 : c2656723b6de1fe78171188c7fd2ee77ec535afe0bdbefb1aaf599d2442064b3 , build time : Thu, 29 Oct 2026 22:41:50 UTC

linux-esx-6.1.190-2.ph5.x86_64.rpm | size : 17M , sha256 : 8e15c851ff1a4bebe56d5aef96fb9548d94ddfc4f644fe72537a02eb70d50121 , build time : Thu, 29 Oct 2026 22:41:50 UTC

linux-esx-devel-6.1.190-2.ph5.x86_64.rpm | size : 12M , sha256 : a4729b3708a330119f24107016707b3b0dbbd66eeb565dcaade7ec92f7964a9a , build time : Thu, 29 Oct 2026 22:41:50 UTC

linux-esx-docs-6.1.190-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 6c07c8276eb2eed358a68eff54c219df6f1f3f43f509e0daa75a8b02829d7977 , build time : Thu, 29 Oct 2026 22:41:50 UTC

linux-esx-drivers-intel-i40e-2.22.18-10.0601190002.ph5.x86_64.rpm | size : 228K , sha256 : 71f71ff779c9b58ae12b05b69a715e6d363ed0badc2b54097cd2dbc2d2ff8c75 , build time : Thu, 29 Oct 2026 23:12:23 UTC

linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601190002.ph5.x86_64.rpm | size : 12K , sha256 : f25c2ae7141b92e7001d9abbd596e7de239290131392fc7f38ba297b8f67851e , build time : Thu, 29 Oct 2026 23:12:23 UTC

linux-esx-drivers-intel-iavf-4.9.5-9.0601190002.ph5.x86_64.rpm | size : 92K , sha256 : 873efe458d9efad82037e3e82c8f804bb5fd6a0470426801c0ad2b05e84995e3 , build time : Thu, 29 Oct 2026 23:12:14 UTC

linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601190002.ph5.x86_64.rpm | size : 8.0K , sha256 : 64aba3d4802a2559cbd269f5fdd010e4744c2d8b8e22a4fda1a0438780080af3 , build time : Thu, 29 Oct 2026 23:12:14 UTC

linux-esx-drivers-intel-ice-1.13.7-9.0601190002.ph5.x86_64.rpm | size : 456K , sha256 : 46f36169321cdfae1e85f9291b42175612b728ded4758927adc7c9f16e673b8f , build time : Thu, 29 Oct 2026 23:11:58 UTC

linux-esx-drivers-intel-ice-docs-1.13.7-9.0601190002.ph5.x86_64.rpm | size : 12K , sha256 : f6ff6441bd28416e781fdd149722527c494ae470811bb30fd2c57fd837e5b286 , build time : Thu, 29 Oct 2026 23:11:58 UTC

linux-python3-perf-6.1.190-2.ph5.x86_64.rpm | size : 220K , sha256 : 7b585828e0db29c2254a7416f4dcd32be82bfe206fb17509d899668e2f2ed33b , build time : Thu, 29 Oct 2026 22:41:50 UTC

linux-rt-6.1.190-2.ph5.x86_64.rpm | size : 33M , sha256 : 009d70c63ab46dc318f859c19d35d861b57906397ab4463ede7179ac46e28ffb , build time : Thu, 29 Oct 2026 22:41:48 UTC

linux-rt-devel-6.1.190-2.ph5.x86_64.rpm | size : 12M , sha256 : db22f902f4d58ce228d49b47306821a539083c9241195e4e060c666b2875085e , build time : Thu, 29 Oct 2026 22:41:48 UTC

linux-rt-docs-6.1.190-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 979e8f5e4304c4b4f5f466d9c214b70661e00c49c08a678915014ffb804e12a6 , build time : Thu, 29 Oct 2026 22:41:48 UTC

linux-rt-drivers-intel-i40e-2.25.7-8.0601190002.ph5.x86_64.rpm | size : 260K , sha256 : 05afa37a202caad53f28700ea94a123579b7a28bd84195a2472c8301382a62f4 , build time : Thu, 29 Oct 2026 23:25:01 UTC

linux-rt-drivers-intel-i40e-docs-2.25.7-8.0601190002.ph5.x86_64.rpm | size : 12K , sha256 : 97a5c50f3d5780c6aaf9b4b6b667570fe5b6b08fb9a5dedd5fa2f41bb617f2fa , build time : Thu, 29 Oct 2026 23:25:01 UTC

linux-rt-drivers-intel-iavf-4.11.1-7.0601190002.ph5.x86_64.rpm | size : 108K , sha256 : 90c15db4cb05685e8a7961bf30a56203868f7bdecc74084eebfcc4381cc1c0aa , build time : Thu, 29 Oct 2026 23:24:36 UTC

linux-rt-drivers-intel-iavf-docs-4.11.1-7.0601190002.ph5.x86_64.rpm | size : 8.0K , sha256 : f1a69430ccc6be6bc34c4ad246c229c3c60dcde0301f324c8a3b7d6f8c58e5db , build time : Thu, 29 Oct 2026 23:24:36 UTC

linux-rt-drivers-intel-ice-1.14.9-7.0601190002.ph5.x86_64.rpm | size : 500K , sha256 : 3f1af6666ae62f92c4a7a4ae4c20fdf5155b2cbc56ff1508932599fcce0d2626 , build time : Thu, 29 Oct 2026 23:24:51 UTC

linux-rt-drivers-intel-ice-docs-1.14.9-7.0601190002.ph5.x86_64.rpm | size : 48K , sha256 : f182b23a4aac6745d69f0bad9699fa7a3eabf5bbc3ca21e2ee1fd8d28f1ad432 , build time : Thu, 29 Oct 2026 23:24:51 UTC

linux-rt-stalld-ebpf-plugin-6.1.190-2.ph5.x86_64.rpm | size : 84K , sha256 : e584a047f26214e5dc6634013e04f54327b2db123db02d3da806037b22267bbf , build time : Thu, 29 Oct 2026 22:41:48 UTC

linux-tools-6.1.190-2.ph5.x86_64.rpm | size : 2.1M , sha256 : 9a8ce84fe209d04005d51d16e1741361033cd9302ae0f216763f69b624062478 , build time : Thu, 29 Oct 2026 22:41:50 UTC
