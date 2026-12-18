



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2025-5.0-91-0694

Type            : Security

Severity        : ['Important', 'Moderate']

Issue date      : 2025-11-28

Affected Release: 5.0-91

## Details

Updates of ['libpng', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important

libpng - ['[CVE-2025-65018](https://nvd.nist.gov/vuln/detail/CVE-2025-65018)', '[CVE-2025-64720](https://nvd.nist.gov/vuln/detail/CVE-2025-64720)']

linux - ['[CVE-2025-38081](https://nvd.nist.gov/vuln/detail/CVE-2025-38081)', '[CVE-2025-38361](https://nvd.nist.gov/vuln/detail/CVE-2025-38361)', '[CVE-2025-38636](https://nvd.nist.gov/vuln/detail/CVE-2025-38636)', '[CVE-2025-38201](https://nvd.nist.gov/vuln/detail/CVE-2025-38201)']

linux-esx - ['[CVE-2025-38081](https://nvd.nist.gov/vuln/detail/CVE-2025-38081)', '[CVE-2025-38361](https://nvd.nist.gov/vuln/detail/CVE-2025-38361)', '[CVE-2025-38636](https://nvd.nist.gov/vuln/detail/CVE-2025-38636)', '[CVE-2025-38201](https://nvd.nist.gov/vuln/detail/CVE-2025-38201)']

### Moderate

libpng - ['[CVE-2025-64506](https://nvd.nist.gov/vuln/detail/CVE-2025-64506)', '[CVE-2025-64505](https://nvd.nist.gov/vuln/detail/CVE-2025-64505)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

libpng-1.6.51-1.ph5.x86_64.rpm | size : 140K , sha256 : 97cd2110a2a6d85360e4cfe2f71d41f00e03e7f73e62669652e8ba063d6e0203 , build time : Fri, 28 Nov 2025 07:40:09 UTC

libpng-devel-1.6.51-1.ph5.x86_64.rpm | size : 240K , sha256 : 39cc5b7d771c04ff8c4edf4d4179d6972376d0f4d3c3f6965af865b800692d62 , build time : Fri, 28 Nov 2025 07:40:09 UTC

linux-6.1.158-8.ph5.x86_64.rpm | size : 46M , sha256 : 5531f128ab917c2bad2dfdef4f6736ac88cbfdd3a1febf0c2e4921de6b10eb80 , build time : Fri, 28 Nov 2025 07:40:44 UTC

linux-devel-6.1.158-8.ph5.x86_64.rpm | size : 13M , sha256 : 8b81c096e027fbadbeedfe029d7df2f250d8f9e413a7b786e1b4997e8b592dce , build time : Fri, 28 Nov 2025 07:40:44 UTC

linux-docs-6.1.158-8.ph5.x86_64.rpm | size : 9.3M , sha256 : 3ebeef09ad2660104a60fa3037e95072b5cc3b9ec2926b3e73202613cb53ea6a , build time : Fri, 28 Nov 2025 07:40:44 UTC

linux-drivers-gpu-6.1.158-8.ph5.x86_64.rpm | size : 5.2M , sha256 : f0bf8b5e13295ff37cfa9c81f112219d6231fafea9f589f2c8fac99ecdd1391e , build time : Fri, 28 Nov 2025 07:40:44 UTC

linux-drivers-sound-6.1.158-8.ph5.x86_64.rpm | size : 1012K , sha256 : 1ee22bd8bc72b99877bcb85642f5aa67de96815bcf631f21a7f3174f7749ed87 , build time : Fri, 28 Nov 2025 07:40:44 UTC

linux-esx-6.1.158-8.ph5.x86_64.rpm | size : 17M , sha256 : 0e307b6fdfa494bd960880e971589bb71a363c4488b2cdf16b5d66d18e75d90b , build time : Fri, 28 Nov 2025 07:40:42 UTC

linux-esx-devel-6.1.158-8.ph5.x86_64.rpm | size : 12M , sha256 : e1b918cafd364c4d1533745f56aa15bd42c85f77a7b09283978696236be31f81 , build time : Fri, 28 Nov 2025 07:40:42 UTC

linux-esx-docs-6.1.158-8.ph5.x86_64.rpm | size : 9.3M , sha256 : cd547d3d6d76a63e5be0a51f96d2ebe0bedfc8523a49bdea57fa05581dd83853 , build time : Fri, 28 Nov 2025 07:40:42 UTC

linux-python3-perf-6.1.158-8.ph5.x86_64.rpm | size : 216K , sha256 : 3236179a4b98f77dad2cdf1a0e6ccf77ce575f1301fc38b5f9483fe810da5b2c , build time : Fri, 28 Nov 2025 07:40:44 UTC

linux-rt-6.1.158-8.ph5.x86_64.rpm | size : 33M , sha256 : e73d3286dd9997ec49032ebf509f3acb449535a7d45ba8ade70b2a8899618ea6 , build time : Fri, 28 Nov 2025 07:40:46 UTC

linux-rt-devel-6.1.158-8.ph5.x86_64.rpm | size : 12M , sha256 : 5aa4a9b5fc20f4685cb83d15ae30e240470b97cac14910ef52f51d7435919d27 , build time : Fri, 28 Nov 2025 07:40:46 UTC

linux-rt-docs-6.1.158-8.ph5.x86_64.rpm | size : 9.3M , sha256 : b0da02e9b3066c71d6539f1f568ff1eb894ff8ff2dbb745c96412fc7096cd191 , build time : Fri, 28 Nov 2025 07:40:46 UTC

linux-rt-stalld-ebpf-plugin-6.1.158-8.ph5.x86_64.rpm | size : 80K , sha256 : 5f6163b957325d0d0b2fe4e7176ede09ea21bae7e1fe24107b6e29a8d4775d2f , build time : Fri, 28 Nov 2025 07:40:46 UTC

linux-tools-6.1.158-8.ph5.x86_64.rpm | size : 2.1M , sha256 : eea623edf0361045d13f037e0af50e9de98f470e331f00a81498ab594595143c , build time : Fri, 28 Nov 2025 07:40:44 UTC

linux-esx-6.1.158-8.ph5.x86_64.rpm | size : 17M , sha256 : 0e307b6fdfa494bd960880e971589bb71a363c4488b2cdf16b5d66d18e75d90b , build time : Fri, 28 Nov 2025 07:40:42 UTC

linux-esx-devel-6.1.158-8.ph5.x86_64.rpm | size : 12M , sha256 : e1b918cafd364c4d1533745f56aa15bd42c85f77a7b09283978696236be31f81 , build time : Fri, 28 Nov 2025 07:40:42 UTC

linux-esx-docs-6.1.158-8.ph5.x86_64.rpm | size : 9.3M , sha256 : cd547d3d6d76a63e5be0a51f96d2ebe0bedfc8523a49bdea57fa05581dd83853 , build time : Fri, 28 Nov 2025 07:40:42 UTC
