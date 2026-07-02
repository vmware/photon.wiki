



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-5.0-0825
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-04-17
  
Affected Release: 5.0

## Details
  
Updates of ['linux-esx', 'libarchive', 'protobuf', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
libarchive - ['[CVE-2026-5121](https://nvd.nist.gov/vuln/detail/CVE-2026-5121)']

### Important
  
linux-esx - ['[CVE-2026-23171](https://nvd.nist.gov/vuln/detail/CVE-2026-23171)']
  
libarchive - ['[CVE-2026-4111](https://nvd.nist.gov/vuln/detail/CVE-2026-4111)', '[CVE-2026-4424](https://nvd.nist.gov/vuln/detail/CVE-2026-4424)']
  
protobuf - ['[CVE-2026-0994](https://nvd.nist.gov/vuln/detail/CVE-2026-0994)']
  
linux - ['[CVE-2026-23171](https://nvd.nist.gov/vuln/detail/CVE-2026-23171)']

### Moderate
  
libarchive - ['[CVE-2026-5745](https://nvd.nist.gov/vuln/detail/CVE-2026-5745)', '[CVE-2026-4426](https://nvd.nist.gov/vuln/detail/CVE-2026-4426)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.167-2.ph5.x86_64.rpm | size : 17M , sha256 : fb0eb8fcc2c3d8571ff311679306d1c5c0ab6a35b97aaf33d061a9b59bb74b4f , build time : Fri, 17 Apr 2026 00:33:51 UTC
  
linux-esx-devel-6.1.167-2.ph5.x86_64.rpm | size : 12M , sha256 : 0eb7bfffeac1bc5b112a6907e0a0559afdc4e338976dda90bb5808e1454e821b , build time : Fri, 17 Apr 2026 00:33:51 UTC
  
linux-esx-docs-6.1.167-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 8e65c2e2b05280a20fdfaf2cdf18b7e2500e7a7d648a353d266acf0518edc47b , build time : Fri, 17 Apr 2026 00:33:51 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601167002.ph5.x86_64.rpm | size : 232K , sha256 : a93739596c30a896843357803456fa6a2da94f3157e8db64f9c86202b61b0f21 , build time : Fri, 17 Apr 2026 01:14:18 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601167002.ph5.x86_64.rpm | size : 12K , sha256 : aab4c80104f8b5076b61c31ab202ac8c91a82ede0bc0232614428d661a24bfcb , build time : Fri, 17 Apr 2026 01:14:18 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601167002.ph5.x86_64.rpm | size : 96K , sha256 : d09492c61be2d978fe811501a6bc095126aacd64ee08d6fb21b89899b970a43b , build time : Fri, 17 Apr 2026 01:14:27 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601167002.ph5.x86_64.rpm | size : 12K , sha256 : 1dcb793f8da4217892b0d68a07c034d9495962c35884db02e939e4b35e7cabee , build time : Fri, 17 Apr 2026 01:14:27 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601167002.ph5.x86_64.rpm | size : 456K , sha256 : 13857c4d1a09b9db6ba6857610d84ed1fd70366d3e51fdacf627c26dc1fd4038 , build time : Fri, 17 Apr 2026 01:14:32 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601167002.ph5.x86_64.rpm | size : 12K , sha256 : 346ca2aab2e323ea20fe4c700f2daf953eaee62e82212751025afff8d52cba53 , build time : Fri, 17 Apr 2026 01:14:32 UTC
  
libarchive-3.8.7-1.ph5.x86_64.rpm | size : 400K , sha256 : 321868aa09dcca7a4a2728c4c7e5bdde04206ae8815f07db6ee47c32c9bec9c3 , build time : Fri, 17 Apr 2026 00:28:20 UTC
  
libarchive-devel-3.8.7-1.ph5.x86_64.rpm | size : 172K , sha256 : 4708eac939db4966b85830b0d6102677eb9b3ec9ffebd4980911d68571b4818f , build time : Fri, 17 Apr 2026 00:28:20 UTC
  
protobuf-3.23.3-5.2.ph5.x86_64.rpm | size : 2.1M , sha256 : 48bc11559f35a17c08cbf1200bd7c6fb07b195ff8bf5e0ec5dc9756dd740dfce , build time : Fri, 17 Apr 2026 00:33:23 UTC
  
protobuf-devel-3.23.3-5.2.ph5.x86_64.rpm | size : 452K , sha256 : 06848185535d4d64f1f8ca5c9ddb5e63538a064baa498ee1611e3a395f332b4d , build time : Fri, 17 Apr 2026 00:33:23 UTC
  
protobuf-java-3.23.3-5.2.ph5.x86_64.rpm | size : 2.2M , sha256 : 233d06fbaf396f7996f407a254eded6af3709f4ebad4365619bf219450e3f810 , build time : Fri, 17 Apr 2026 00:33:23 UTC
  
protobuf-python3-3.23.3-5.2.ph5.x86_64.rpm | size : 300K , sha256 : b45be7540f1c4098f9131416a9352e269e04097049a05f3a49034bd5f2787416 , build time : Fri, 17 Apr 2026 00:33:23 UTC
  
protobuf-static-3.23.3-5.2.ph5.x86_64.rpm | size : 12K , sha256 : b334d48a1dbb6622923c91f7e8eec57e19cd30d460f18caa2f2f68e03638987f , build time : Fri, 17 Apr 2026 00:33:23 UTC
  
linux-6.1.167-2.ph5.x86_64.rpm | size : 46M , sha256 : b59737a2240b1b6ea53a6d616e18fa623428c2776f7ed8e6472bed228372071f , build time : Fri, 17 Apr 2026 00:33:43 UTC
  
linux-devel-6.1.167-2.ph5.x86_64.rpm | size : 13M , sha256 : 4fbcb720e55b69aa2f1c0aa29ce66a18393cac4107d51005bf8298ae0817174a , build time : Fri, 17 Apr 2026 00:33:43 UTC
  
linux-docs-6.1.167-2.ph5.x86_64.rpm | size : 9.3M , sha256 : df2e7751cc4ed409c29e7429d01870f9882cdfc62e8a4c2366958b14556109d2 , build time : Fri, 17 Apr 2026 00:33:43 UTC
  
linux-drivers-gpu-6.1.167-2.ph5.x86_64.rpm | size : 5.2M , sha256 : 70f2b9dc370d8d5e40178b26f1ebeb4aaec29e0125684f80f767eb2efd11df04 , build time : Fri, 17 Apr 2026 00:33:43 UTC
  
linux-drivers-intel-i40e-2.22.18-10.0601167002.ph5.x86_64.rpm | size : 268K , sha256 : b78de13de17441c3ea71c932f4f8b456ae5a1740eeaf48ec47177faf330a6447 , build time : Fri, 17 Apr 2026 01:47:19 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-10.0601167002.ph5.x86_64.rpm | size : 12K , sha256 : c16744417992133847ace58dab32effddedec732fb5f141ba6d811bb04b192ae , build time : Fri, 17 Apr 2026 01:47:19 UTC
  
linux-drivers-intel-iavf-4.9.5-9.0601167002.ph5.x86_64.rpm | size : 108K , sha256 : fc615a3ebc8ebf3646f9188923bb81e6b7c3b56a2afa272a8e8584347a5e89ac , build time : Fri, 17 Apr 2026 01:47:26 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-9.0601167002.ph5.x86_64.rpm | size : 12K , sha256 : 493fff1df4a8fbfabec7fd914839c441817b020c0e0f660d8e84dabdc0f26b99 , build time : Fri, 17 Apr 2026 01:47:26 UTC
  
linux-drivers-intel-ice-1.13.7-9.0601167002.ph5.x86_64.rpm | size : 528K , sha256 : ea2f4deadcf2ed9d4bac5b53f6b61ef0bd3b8e3276353102012edc3038d34244 , build time : Fri, 17 Apr 2026 01:47:34 UTC
  
linux-drivers-intel-ice-docs-1.13.7-9.0601167002.ph5.x86_64.rpm | size : 12K , sha256 : a41377ad4aff5737406311011a874db6cde7d26ab5e498a5fecba55f1f0753f2 , build time : Fri, 17 Apr 2026 01:47:34 UTC
  
linux-drivers-sound-6.1.167-2.ph5.x86_64.rpm | size : 1016K , sha256 : e55898e995f57689b20e5b57af4d885ee7c9fc5ff5f4993df203401260f10dfa , build time : Fri, 17 Apr 2026 00:33:43 UTC
  
linux-esx-6.1.167-2.ph5.x86_64.rpm | size : 17M , sha256 : fb0eb8fcc2c3d8571ff311679306d1c5c0ab6a35b97aaf33d061a9b59bb74b4f , build time : Fri, 17 Apr 2026 00:33:51 UTC
  
linux-esx-devel-6.1.167-2.ph5.x86_64.rpm | size : 12M , sha256 : 0eb7bfffeac1bc5b112a6907e0a0559afdc4e338976dda90bb5808e1454e821b , build time : Fri, 17 Apr 2026 00:33:51 UTC
  
linux-esx-docs-6.1.167-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 8e65c2e2b05280a20fdfaf2cdf18b7e2500e7a7d648a353d266acf0518edc47b , build time : Fri, 17 Apr 2026 00:33:51 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-10.0601167002.ph5.x86_64.rpm | size : 232K , sha256 : a93739596c30a896843357803456fa6a2da94f3157e8db64f9c86202b61b0f21 , build time : Fri, 17 Apr 2026 01:14:18 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601167002.ph5.x86_64.rpm | size : 12K , sha256 : aab4c80104f8b5076b61c31ab202ac8c91a82ede0bc0232614428d661a24bfcb , build time : Fri, 17 Apr 2026 01:14:18 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-9.0601167002.ph5.x86_64.rpm | size : 96K , sha256 : d09492c61be2d978fe811501a6bc095126aacd64ee08d6fb21b89899b970a43b , build time : Fri, 17 Apr 2026 01:14:27 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601167002.ph5.x86_64.rpm | size : 12K , sha256 : 1dcb793f8da4217892b0d68a07c034d9495962c35884db02e939e4b35e7cabee , build time : Fri, 17 Apr 2026 01:14:27 UTC
  
linux-esx-drivers-intel-ice-1.13.7-9.0601167002.ph5.x86_64.rpm | size : 456K , sha256 : 13857c4d1a09b9db6ba6857610d84ed1fd70366d3e51fdacf627c26dc1fd4038 , build time : Fri, 17 Apr 2026 01:14:32 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-9.0601167002.ph5.x86_64.rpm | size : 12K , sha256 : 346ca2aab2e323ea20fe4c700f2daf953eaee62e82212751025afff8d52cba53 , build time : Fri, 17 Apr 2026 01:14:32 UTC
  
linux-python3-perf-6.1.167-2.ph5.x86_64.rpm | size : 220K , sha256 : 429174a8fba7fd89bc0ca8fbc6895125f6bdcccf65f435ebcb1f02e61635eec6 , build time : Fri, 17 Apr 2026 00:33:43 UTC
  
linux-rt-6.1.167-2.ph5.x86_64.rpm | size : 33M , sha256 : 13297189e1ff2e997cc5d4993fe71e4113073dfde7847ed28ee8b572e94b3904 , build time : Fri, 17 Apr 2026 00:34:21 UTC
  
linux-rt-devel-6.1.167-2.ph5.x86_64.rpm | size : 12M , sha256 : 2ffa32c79d4cbc0110ab5f7f00ed41572806819dd9e90894af97dcb31463bf82 , build time : Fri, 17 Apr 2026 00:34:21 UTC
  
linux-rt-docs-6.1.167-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 73b28b7bfd21f13b951f971d4123f897ca79e9b065de181eb92a741697914b7a , build time : Fri, 17 Apr 2026 00:34:21 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-8.0601167002.ph5.x86_64.rpm | size : 260K , sha256 : d00b7a23652901c3e5df057c6df86c1e5bd31986281c0dd0bb39f33f6bfc2528 , build time : Fri, 17 Apr 2026 01:32:45 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-8.0601167002.ph5.x86_64.rpm | size : 12K , sha256 : db7fc9c15f8059e3bb22ec88c2bb4de2058650d2c688b2759f31594941416880 , build time : Fri, 17 Apr 2026 01:32:45 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-7.0601167002.ph5.x86_64.rpm | size : 108K , sha256 : 1e7d060510461a709530180ede4ba043f08e5fe47862ba6cd2bd3e9480278822 , build time : Fri, 17 Apr 2026 01:32:51 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-7.0601167002.ph5.x86_64.rpm | size : 12K , sha256 : a9a046a3fcd8b14e3f35f4fab30be00137461482e9fc428a6f939f87848624ef , build time : Fri, 17 Apr 2026 01:32:51 UTC
  
linux-rt-drivers-intel-ice-1.14.9-7.0601167002.ph5.x86_64.rpm | size : 500K , sha256 : 3192f31347c197a3f55ac78a85a75df30b5e49ab67070889aabdc5459167579f , build time : Fri, 17 Apr 2026 01:32:58 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-7.0601167002.ph5.x86_64.rpm | size : 48K , sha256 : 9ed0c54c0d89a48546b8c6435991f42c3450c89e401a09dc678e1b9befe3976e , build time : Fri, 17 Apr 2026 01:32:58 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.167-2.ph5.x86_64.rpm | size : 84K , sha256 : c342c4d3e0080434871fcdc17465364b97c25e38fbfe28992ba7862356db34b2 , build time : Fri, 17 Apr 2026 00:34:21 UTC
  
linux-tools-6.1.167-2.ph5.x86_64.rpm | size : 2.1M , sha256 : feb8e3afe340741a5ce50ce778202b8d5c9abf9272b9a0d31820482fe9b7f012 , build time : Fri, 17 Apr 2026 00:33:43 UTC
