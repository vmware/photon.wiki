



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-1013

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-09-23

Affected Release: 5.0-91

## Details

Updates of ['linux', 'unbound', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-46325](https://nvd.nist.gov/vuln/detail/CVE-2026-46325)']

unbound - ['[CVE-2026-82717](https://nvd.nist.gov/vuln/detail/CVE-2026-82717)', '[CVE-2026-81642](https://nvd.nist.gov/vuln/detail/CVE-2026-81642)']

linux-esx - ['[CVE-2026-46325](https://nvd.nist.gov/vuln/detail/CVE-2026-46325)']

### Important

linux - ['[CVE-2026-68258](https://nvd.nist.gov/vuln/detail/CVE-2026-68258)']

unbound - ['[CVE-2026-85501](https://nvd.nist.gov/vuln/detail/CVE-2026-85501)', '[CVE-2026-80225](https://nvd.nist.gov/vuln/detail/CVE-2026-80225)', '[CVE-2026-81634](https://nvd.nist.gov/vuln/detail/CVE-2026-81634)']

linux-esx - ['[CVE-2026-68258](https://nvd.nist.gov/vuln/detail/CVE-2026-68258)']

### Moderate

linux - ['[CVE-2026-68242](https://nvd.nist.gov/vuln/detail/CVE-2026-68242)']

linux-esx - ['[CVE-2026-68242](https://nvd.nist.gov/vuln/detail/CVE-2026-68242)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.12.109-9.ph5.x86_64.rpm | size : 52M , sha256 : ee1f7b5d6b1e54b2f438e960f98e79e1a2b0c645dbe1dc9aa03d0fb6bfece1c5 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-devel-6.12.109-9.ph5.x86_64.rpm | size : 14M , sha256 : e85f7eac56f6814bf2a03290abb8e8394db5bf1fea27f63d18a9101f1f5c44f5 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-docs-6.12.109-9.ph5.x86_64.rpm | size : 11M , sha256 : 5f3b2b4438a641bb7b3fcd3a4f87d438064082ee0a8201fcc5db7f1ebaf9fe08 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-drivers-gpu-6.12.109-9.ph5.x86_64.rpm | size : 7.8M , sha256 : 6f0e4fa8fbb80ed67c5a9640d40b14d877d6941b9b16e0ca2b8c8916c9562579 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-drivers-intel-i40e-2.30.18-2.0612109009.ph5.x86_64.rpm | size : 288K , sha256 : 32dcca629b7892b74023e9a6e38ed155c991613a056c5929577e67158c2883b7 , build time : Wed, 23 Sep 2026 18:37:21 UTC

linux-drivers-intel-i40e-docs-2.30.18-2.0612109009.ph5.x86_64.rpm | size : 40K , sha256 : 62dab3f8200354080b6334efd078aa8d41e978c88c09819a069aa726c0d45246 , build time : Wed, 23 Sep 2026 18:37:21 UTC

linux-drivers-intel-iavf-4.13.16-2.0612109009.ph5.x86_64.rpm | size : 120K , sha256 : f2fe5ef8d67334e6a63da3636b871daa49c96ed9bea121138073acf7608d506e , build time : Wed, 23 Sep 2026 18:37:02 UTC

linux-drivers-intel-iavf-docs-4.13.16-2.0612109009.ph5.x86_64.rpm | size : 20K , sha256 : fb145584a899135aaa7f5fe32a69e68e45aa74448e86c3d75e9bf05421239ac8 , build time : Wed, 23 Sep 2026 18:37:02 UTC

linux-drivers-intel-ice-2.3.10-2.0612109009.ph5.x86_64.rpm | size : 588K , sha256 : 85d846486da76085e872a90d5995b8f7c18c45a30e0e792d2b2cbf2078fd5775 , build time : Wed, 23 Sep 2026 18:37:31 UTC

linux-drivers-intel-ice-docs-2.3.10-2.0612109009.ph5.x86_64.rpm | size : 52K , sha256 : a03e880a3233a7cb699154d649cd02727a743eb5196518ce951746a185468f0e , build time : Wed, 23 Sep 2026 18:37:31 UTC

linux-drivers-sound-6.12.109-9.ph5.x86_64.rpm | size : 972K , sha256 : 10541add2b47e160a4fad7efbb7e66e72f83aeb5914f7695e43db7fe60ab1d09 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-esx-6.12.109-10.ph5.x86_64.rpm | size : 19M , sha256 : abd3cf660c02f555e1482335f2406e9561504eb25df6951787f43bf4d7d31cc1 , build time : Wed, 23 Sep 2026 17:45:54 UTC

linux-esx-devel-6.12.109-10.ph5.x86_64.rpm | size : 13M , sha256 : 316e4b737c750ee845eb8791fb2ccac502549bdc56cd78ff09ad0194d180ac51 , build time : Wed, 23 Sep 2026 17:45:54 UTC

linux-esx-docs-6.12.109-10.ph5.x86_64.rpm | size : 11M , sha256 : 7744391e1c2b22188cfdf7a76fc39d3bc781e0f81e4fd410dc0b6f9e7f72ff17 , build time : Wed, 23 Sep 2026 17:45:54 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612109010.ph5.x86_64.rpm | size : 556K , sha256 : 182e0b6ed332f061e62cf98396407b5b5614ca5e7e5749c6e31798e3b779483b , build time : Wed, 23 Sep 2026 18:14:05 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612109010.ph5.x86_64.rpm | size : 232K , sha256 : 120d2417825cc62b8bd6522f71c862b800ac8e825e49718ebb00d16ea05065c5 , build time : Wed, 23 Sep 2026 18:14:18 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612109010.ph5.x86_64.rpm | size : 40K , sha256 : 51a607d08946dd19e35030c458b6dfbb58b626a59dd483efd57c3693b480546b , build time : Wed, 23 Sep 2026 18:14:18 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612109010.ph5.x86_64.rpm | size : 100K , sha256 : 2ae4ccfcfaf89db1749b430dfb203c4b239e4f1031faa15824065de54c97e165 , build time : Wed, 23 Sep 2026 18:14:35 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612109010.ph5.x86_64.rpm | size : 20K , sha256 : 7977193b975d727fb2449be52e022d954b7a1013384c4be44ba5d11f8ed074ac , build time : Wed, 23 Sep 2026 18:14:35 UTC

linux-esx-drivers-intel-ice-2.3.10-2.0612109010.ph5.x86_64.rpm | size : 476K , sha256 : a2d0b5b2dcb224526cf5e8f9c228de25c28328cb39790c21367f6c56c00e05ed , build time : Wed, 23 Sep 2026 18:14:27 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-2.0612109010.ph5.x86_64.rpm | size : 52K , sha256 : d42f715d993103efe647c7da37d3f5aa8c7d1acacb452aecdd07e92207fb7570 , build time : Wed, 23 Sep 2026 18:14:27 UTC

linux-python3-perf-6.12.109-9.ph5.x86_64.rpm | size : 1.7M , sha256 : ebae7850753c44a7684889e12d8cc13544f6f7ffc163f010a37edeb26f952838 , build time : Wed, 23 Sep 2026 17:45:59 UTC

linux-tools-6.12.109-9.ph5.x86_64.rpm | size : 2.4M , sha256 : 9acf3c4076bf92c7d8d80eb88ae25d130ef600109f567728cbc97484d60db0c2 , build time : Wed, 23 Sep 2026 17:45:59 UTC

unbound-1.26.1-1.ph5.x86_64.rpm | size : 948K , sha256 : b02b27eea680be41aca7d0a048a0d745bb2047c7fe7c98a7eeae0156d77f7719 , build time : Wed, 23 Sep 2026 17:45:19 UTC

unbound-devel-1.26.1-1.ph5.x86_64.rpm | size : 24K , sha256 : 3527e3676a8edd44094b1affec04f5ecda63a90d67fe98f8289838a5b11c21e3 , build time : Wed, 23 Sep 2026 17:45:19 UTC

unbound-docs-1.26.1-1.ph5.x86_64.rpm | size : 96K , sha256 : 5c3f7f7310c38bb075d69f6e18e09059e068d6356fa4c722587413534cd71d86 , build time : Wed, 23 Sep 2026 17:45:19 UTC

linux-esx-6.12.109-10.ph5.x86_64.rpm | size : 19M , sha256 : abd3cf660c02f555e1482335f2406e9561504eb25df6951787f43bf4d7d31cc1 , build time : Wed, 23 Sep 2026 17:45:54 UTC

linux-esx-devel-6.12.109-10.ph5.x86_64.rpm | size : 13M , sha256 : 316e4b737c750ee845eb8791fb2ccac502549bdc56cd78ff09ad0194d180ac51 , build time : Wed, 23 Sep 2026 17:45:54 UTC

linux-esx-docs-6.12.109-10.ph5.x86_64.rpm | size : 11M , sha256 : 7744391e1c2b22188cfdf7a76fc39d3bc781e0f81e4fd410dc0b6f9e7f72ff17 , build time : Wed, 23 Sep 2026 17:45:54 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612109010.ph5.x86_64.rpm | size : 556K , sha256 : 182e0b6ed332f061e62cf98396407b5b5614ca5e7e5749c6e31798e3b779483b , build time : Wed, 23 Sep 2026 18:14:05 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612109010.ph5.x86_64.rpm | size : 232K , sha256 : 120d2417825cc62b8bd6522f71c862b800ac8e825e49718ebb00d16ea05065c5 , build time : Wed, 23 Sep 2026 18:14:18 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612109010.ph5.x86_64.rpm | size : 40K , sha256 : 51a607d08946dd19e35030c458b6dfbb58b626a59dd483efd57c3693b480546b , build time : Wed, 23 Sep 2026 18:14:18 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612109010.ph5.x86_64.rpm | size : 100K , sha256 : 2ae4ccfcfaf89db1749b430dfb203c4b239e4f1031faa15824065de54c97e165 , build time : Wed, 23 Sep 2026 18:14:35 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612109010.ph5.x86_64.rpm | size : 20K , sha256 : 7977193b975d727fb2449be52e022d954b7a1013384c4be44ba5d11f8ed074ac , build time : Wed, 23 Sep 2026 18:14:35 UTC

linux-esx-drivers-intel-ice-2.3.10-2.0612109010.ph5.x86_64.rpm | size : 476K , sha256 : a2d0b5b2dcb224526cf5e8f9c228de25c28328cb39790c21367f6c56c00e05ed , build time : Wed, 23 Sep 2026 18:14:27 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-2.0612109010.ph5.x86_64.rpm | size : 52K , sha256 : d42f715d993103efe647c7da37d3f5aa8c7d1acacb452aecdd07e92207fb7570 , build time : Wed, 23 Sep 2026 18:14:27 UTC
