



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2024-4.0-0669

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2024-08-19

Affected Release: 4.0

## Details

Updates of ['linux', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2022-48666](https://nvd.nist.gov/vuln/detail/CVE-2022-48666)']

### Important

linux - ['[CVE-2024-41070](https://nvd.nist.gov/vuln/detail/CVE-2024-41070)', '[CVE-2024-41091](https://nvd.nist.gov/vuln/detail/CVE-2024-41091)', '[CVE-2024-41059](https://nvd.nist.gov/vuln/detail/CVE-2024-41059)', '[CVE-2024-39471](https://nvd.nist.gov/vuln/detail/CVE-2024-39471)', '[CVE-2024-41090](https://nvd.nist.gov/vuln/detail/CVE-2024-41090)']

### Moderate

linux - ['[CVE-2024-36905](https://nvd.nist.gov/vuln/detail/CVE-2024-36905)', '[CVE-2024-41064](https://nvd.nist.gov/vuln/detail/CVE-2024-41064)', '[CVE-2024-41009](https://nvd.nist.gov/vuln/detail/CVE-2024-41009)', '[CVE-2024-41081](https://nvd.nist.gov/vuln/detail/CVE-2024-41081)', '[CVE-2024-41068](https://nvd.nist.gov/vuln/detail/CVE-2024-41068)', '[CVE-2024-41077](https://nvd.nist.gov/vuln/detail/CVE-2024-41077)', '[CVE-2024-41012](https://nvd.nist.gov/vuln/detail/CVE-2024-41012)', '[CVE-2024-41072](https://nvd.nist.gov/vuln/detail/CVE-2024-41072)', '[CVE-2024-36938](https://nvd.nist.gov/vuln/detail/CVE-2024-36938)', '[CVE-2024-41020](https://nvd.nist.gov/vuln/detail/CVE-2024-41020)', '[CVE-2024-41065](https://nvd.nist.gov/vuln/detail/CVE-2024-41065)', '[CVE-2024-41063](https://nvd.nist.gov/vuln/detail/CVE-2024-41063)', '[CVE-2024-41017](https://nvd.nist.gov/vuln/detail/CVE-2024-41017)', '[CVE-2024-41022](https://nvd.nist.gov/vuln/detail/CVE-2024-41022)', '[CVE-2024-41078](https://nvd.nist.gov/vuln/detail/CVE-2024-41078)', '[CVE-2024-41015](https://nvd.nist.gov/vuln/detail/CVE-2024-41015)']

linux-aws - ['[CVE-2024-41009](https://nvd.nist.gov/vuln/detail/CVE-2024-41009)', '[CVE-2024-36938](https://nvd.nist.gov/vuln/detail/CVE-2024-36938)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-5.10.223-1.ph4.x86_64.rpm | size : 32M , sha256 : 614043fc1b4b5e7d8d5668267fd252b5925f36109f29f8bd44fa3ebb180f6da4 , build time : Mon, 19 Aug 2024 11:13:35 UTC

linux-aws-5.10.223-1.ph4.x86_64.rpm | size : 25M , sha256 : 2c250ecd0170ec0d4faa22054ee9cf3d581038b9077af987bac7576c2e77bbae , build time : Mon, 19 Aug 2024 09:48:45 UTC

linux-aws-devel-5.10.223-1.ph4.x86_64.rpm | size : 12M , sha256 : 282465db5349cba6d0426bdeeaca92f4c2b1e7ac5cf521e6cc7d33d4039614be , build time : Mon, 19 Aug 2024 09:48:45 UTC

linux-aws-docs-5.10.223-1.ph4.x86_64.rpm | size : 7.8M , sha256 : d8329d3aa0cad267df867c79192fb638fc8e7ac9075d81eaf5a239d6261081a5 , build time : Mon, 19 Aug 2024 09:48:45 UTC

linux-aws-drivers-gpu-5.10.223-1.ph4.x86_64.rpm | size : 2.3M , sha256 : b0c7a406700362cc51fb7f9e38914d5d95f20c711f889011a800a3be59e2e036 , build time : Mon, 19 Aug 2024 09:48:45 UTC

linux-aws-oprofile-5.10.223-1.ph4.x86_64.rpm | size : 52K , sha256 : f5654e65d1f7b3940b44e2b5013b8e56a9d9af4d4afe41ddfc2d456e16e510e4 , build time : Mon, 19 Aug 2024 09:48:45 UTC

linux-aws-sound-5.10.223-1.ph4.x86_64.rpm | size : 276K , sha256 : 66b40f6366d2be35481e7677ee4aaef396fd6d1c85ba7044dc1235b51977baf6 , build time : Mon, 19 Aug 2024 09:48:45 UTC

linux-devel-5.10.223-1.ph4.x86_64.rpm | size : 12M , sha256 : 284bb985cc1f0fcd986757f3992fd9e28e84f22ba236f0a20cc510eea4754243 , build time : Mon, 19 Aug 2024 09:48:46 UTC

linux-docs-5.10.223-1.ph4.x86_64.rpm | size : 7.9M , sha256 : ceca20efecfed90402f04262e5d88a5ebf0e0466578ee10d3226c1268e441b56 , build time : Mon, 19 Aug 2024 09:48:46 UTC

linux-drivers-gpu-5.10.223-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 98c94dcb0175416474bf12b6ebfa11f6c4825f3f5b383652524a65b58ea40653 , build time : Mon, 19 Aug 2024 09:48:46 UTC

linux-drivers-intel-sgx-5.10.223-1.ph4.x86_64.rpm | size : 68K , sha256 : da25ea4aa014621015aa0e4af81a88d60b34b67e49abdd3704522ada1bb91288 , build time : Mon, 19 Aug 2024 09:48:46 UTC

linux-drivers-sound-5.10.223-1.ph4.x86_64.rpm | size : 668K , sha256 : 3c9f060c5f29f1562bb9506db0b941ff66e4caa678b108533720b7fa38b0c071 , build time : Mon, 19 Aug 2024 09:48:46 UTC

linux-esx-5.10.223-1.ph4.x86_64.rpm | size : 14M , sha256 : ba44aaa4d8ca034b5369bce999e57186e6579c4a2f257ae54c6e5b614b877387 , build time : Mon, 19 Aug 2024 11:12:26 UTC

linux-esx-devel-5.10.223-1.ph4.x86_64.rpm | size : 11M , sha256 : 65f9fa2d064f6dd414179cfdd8607df38f33a94c0c0ea0e7468bc598e59be620 , build time : Mon, 19 Aug 2024 09:48:42 UTC

linux-esx-docs-5.10.223-1.ph4.x86_64.rpm | size : 7.9M , sha256 : a58c8b3f3b0d3fd6879e10448c36494616c999269693d4b6127d584ed096c0e1 , build time : Mon, 19 Aug 2024 09:48:42 UTC

linux-oprofile-5.10.223-1.ph4.x86_64.rpm | size : 72K , sha256 : 6d34b47d76b9934c79f6d1a4b4c10de1ec29cc30471aa658f29ba3243f621f67 , build time : Mon, 19 Aug 2024 09:48:46 UTC

linux-python3-perf-5.10.223-1.ph4.x86_64.rpm | size : 180K , sha256 : 26a688e03e8b01debe61bdbaf8c5e77bf6bf1c4377e2593dfefbd2e3c7741041 , build time : Mon, 19 Aug 2024 09:48:46 UTC

linux-secure-5.10.223-1.ph4.x86_64.rpm | size : 26M , sha256 : 42e1583f5b5f6bfcf3b8a1012c8602a74e583c2d9c9085398a935d9687505bfb , build time : Mon, 19 Aug 2024 11:12:47 UTC

linux-secure-devel-5.10.223-1.ph4.x86_64.rpm | size : 12M , sha256 : 7149ebe0f99e1aa069a8b77e32a54e89e4c710ce05b0db4c19a74a8400963030 , build time : Mon, 19 Aug 2024 09:48:41 UTC

linux-secure-docs-5.10.223-1.ph4.x86_64.rpm | size : 7.8M , sha256 : b3a272a829aee12a69176d24f769cce2826d9e7a09fd5818ca1e9cc91c48515b , build time : Mon, 19 Aug 2024 09:48:41 UTC

linux-tools-5.10.223-1.ph4.x86_64.rpm | size : 1.7M , sha256 : b3f416f1a9fc47e27aada71d5361a49418ecdc3bb592a361277408725f06e1bc , build time : Mon, 19 Aug 2024 09:48:46 UTC

linux-aws-5.10.223-1.ph4.x86_64.rpm | size : 25M , sha256 : 2c250ecd0170ec0d4faa22054ee9cf3d581038b9077af987bac7576c2e77bbae , build time : Mon, 19 Aug 2024 09:48:45 UTC

linux-aws-devel-5.10.223-1.ph4.x86_64.rpm | size : 12M , sha256 : 282465db5349cba6d0426bdeeaca92f4c2b1e7ac5cf521e6cc7d33d4039614be , build time : Mon, 19 Aug 2024 09:48:45 UTC

linux-aws-docs-5.10.223-1.ph4.x86_64.rpm | size : 7.8M , sha256 : d8329d3aa0cad267df867c79192fb638fc8e7ac9075d81eaf5a239d6261081a5 , build time : Mon, 19 Aug 2024 09:48:45 UTC

linux-aws-drivers-gpu-5.10.223-1.ph4.x86_64.rpm | size : 2.3M , sha256 : b0c7a406700362cc51fb7f9e38914d5d95f20c711f889011a800a3be59e2e036 , build time : Mon, 19 Aug 2024 09:48:45 UTC

linux-aws-oprofile-5.10.223-1.ph4.x86_64.rpm | size : 52K , sha256 : f5654e65d1f7b3940b44e2b5013b8e56a9d9af4d4afe41ddfc2d456e16e510e4 , build time : Mon, 19 Aug 2024 09:48:45 UTC

linux-aws-sound-5.10.223-1.ph4.x86_64.rpm | size : 276K , sha256 : 66b40f6366d2be35481e7677ee4aaef396fd6d1c85ba7044dc1235b51977baf6 , build time : Mon, 19 Aug 2024 09:48:45 UTC
