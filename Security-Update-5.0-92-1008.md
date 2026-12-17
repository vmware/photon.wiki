



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-1008

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-09-21

Affected Release: 5.0-92

## Details

Updates of ['curl', 'linux', 'dotnet-runtime', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

curl - ['[CVE-2026-19931](https://nvd.nist.gov/vuln/detail/CVE-2026-19931)', '[CVE-2026-18924](https://nvd.nist.gov/vuln/detail/CVE-2026-18924)']

linux - ['[CVE-2026-68426](https://nvd.nist.gov/vuln/detail/CVE-2026-68426)']

linux-esx - ['[CVE-2026-68426](https://nvd.nist.gov/vuln/detail/CVE-2026-68426)']

### Important

curl - ['[CVE-2026-80230](https://nvd.nist.gov/vuln/detail/CVE-2026-80230)', '[CVE-2026-80255](https://nvd.nist.gov/vuln/detail/CVE-2026-80255)', '[CVE-2026-82209](https://nvd.nist.gov/vuln/detail/CVE-2026-82209)', '[CVE-2026-80231](https://nvd.nist.gov/vuln/detail/CVE-2026-80231)', '[CVE-2026-13608](https://nvd.nist.gov/vuln/detail/CVE-2026-13608)', '[CVE-2026-82208](https://nvd.nist.gov/vuln/detail/CVE-2026-82208)', '[CVE-2026-80229](https://nvd.nist.gov/vuln/detail/CVE-2026-80229)']

linux - ['[CVE-2026-64388](https://nvd.nist.gov/vuln/detail/CVE-2026-64388)']

dotnet-runtime - ['[CVE-2026-71328](https://nvd.nist.gov/vuln/detail/CVE-2026-71328)']

linux-esx - ['[CVE-2026-64388](https://nvd.nist.gov/vuln/detail/CVE-2026-64388)']

### Moderate

curl - ['[CVE-2026-8458](https://nvd.nist.gov/vuln/detail/CVE-2026-8458)']

linux - ['[CVE-2026-72031](https://nvd.nist.gov/vuln/detail/CVE-2026-72031)', '[CVE-2026-72439](https://nvd.nist.gov/vuln/detail/CVE-2026-72439)', '[CVE-2026-72341](https://nvd.nist.gov/vuln/detail/CVE-2026-72341)']

linux-esx - ['[CVE-2026-72031](https://nvd.nist.gov/vuln/detail/CVE-2026-72031)', '[CVE-2026-72439](https://nvd.nist.gov/vuln/detail/CVE-2026-72439)', '[CVE-2026-72341](https://nvd.nist.gov/vuln/detail/CVE-2026-72341)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

curl-8.22.0-1.ph5.x86_64.rpm | size : 288K , sha256 : aa8e6f246715ace4911368ccb134fedc5ac16ff0ddcf540198b48475a3e10909 , build time : Mon, 21 Sep 2026 07:46:14 UTC

curl-devel-8.22.0-1.ph5.x86_64.rpm | size : 852K , sha256 : 40390d1a6a27f67f74e7fc9b8cac8d79d2cceded4af0c55c21fe9755edbbbb84 , build time : Mon, 21 Sep 2026 07:46:14 UTC

curl-libs-8.22.0-1.ph5.x86_64.rpm | size : 412K , sha256 : a8c9a38912cd487995d9e01ac1b5afe059481e7460f6b29caa28199036327866 , build time : Mon, 21 Sep 2026 07:46:14 UTC

linux-6.12.109-8.ph5.x86_64.rpm | size : 52M , sha256 : 113185da724309b77e85ba72a1b404973f393875406ea81fc4b3d8f156b19ffa , build time : Mon, 21 Sep 2026 07:48:24 UTC

linux-devel-6.12.109-8.ph5.x86_64.rpm | size : 14M , sha256 : af5caa02e11ea12d56052ef7438691c6ec06286a05ef5b5d05730e9817419121 , build time : Mon, 21 Sep 2026 07:48:24 UTC

linux-docs-6.12.109-8.ph5.x86_64.rpm | size : 11M , sha256 : d20c6fb1613289ec9167a886b0d746f4335c8189c37df77513c77600bd1c5b5d , build time : Mon, 21 Sep 2026 07:48:24 UTC

linux-drivers-gpu-6.12.109-8.ph5.x86_64.rpm | size : 7.8M , sha256 : 4f84b27c4696bd0cfe45423885209fdefd85e2b4ab1d31759e7edfa19c0f8e18 , build time : Mon, 21 Sep 2026 07:48:24 UTC

linux-drivers-intel-i40e-2.30.18-2.0612109008.ph5.x86_64.rpm | size : 288K , sha256 : 28e79644e6b1f3d43bfd44a3031fa429da4d76aaf792f1a55d6808214cddb990 , build time : Mon, 21 Sep 2026 08:40:25 UTC

linux-drivers-intel-i40e-docs-2.30.18-2.0612109008.ph5.x86_64.rpm | size : 40K , sha256 : c9ad9034b1a61d7e19667366c3426cdaee6e7aee708ee6abf360b89afd31b941 , build time : Mon, 21 Sep 2026 08:40:25 UTC

linux-drivers-intel-iavf-4.13.16-2.0612109008.ph5.x86_64.rpm | size : 120K , sha256 : 9d422bae121193ceb59c3e305a598a41f884fa500fa2133d61242c2697b91ca4 , build time : Mon, 21 Sep 2026 08:40:07 UTC

linux-drivers-intel-iavf-docs-4.13.16-2.0612109008.ph5.x86_64.rpm | size : 20K , sha256 : db70f0bb9aed6a0add007ef2320602198c9ecfe64500abfc5814803ea9e12c7d , build time : Mon, 21 Sep 2026 08:40:07 UTC

linux-drivers-intel-ice-2.3.10-2.0612109008.ph5.x86_64.rpm | size : 588K , sha256 : 0b04fa89a10f26d61bb96f3b00af2c6de10aff8807fa50d0bd1b563030df2ff2 , build time : Mon, 21 Sep 2026 08:40:35 UTC

linux-drivers-intel-ice-docs-2.3.10-2.0612109008.ph5.x86_64.rpm | size : 52K , sha256 : f3bd95051665f4e358413aba1469f198bf3077bd48c95f5c89039d19afd9edb6 , build time : Mon, 21 Sep 2026 08:40:35 UTC

linux-drivers-sound-6.12.109-8.ph5.x86_64.rpm | size : 976K , sha256 : 82bad76681b121c7d15c2b3b76f5b19a155b87c06414ec4883cca6078ef387a3 , build time : Mon, 21 Sep 2026 07:48:24 UTC

linux-esx-6.12.109-8.ph5.x86_64.rpm | size : 19M , sha256 : ee5e475c53d64fc7c0ab0f9182e6e5f92da4713f1febf02e2b9445d7584dfe97 , build time : Mon, 21 Sep 2026 07:46:38 UTC

linux-esx-devel-6.12.109-8.ph5.x86_64.rpm | size : 13M , sha256 : 3116aadc60a4ab18725a2933ed714053d331d4a90138f41fa1080ac053f40df5 , build time : Mon, 21 Sep 2026 07:46:38 UTC

linux-esx-docs-6.12.109-8.ph5.x86_64.rpm | size : 11M , sha256 : f8134d4fed9fc81755120e28ec88011de292f952ab56e306cccdf33d18df9fa6 , build time : Mon, 21 Sep 2026 07:46:38 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612109008.ph5.x86_64.rpm | size : 556K , sha256 : 75d06e9f0bec183edaa834a4d2852c14138fec2c8c298126cf9351e0f960d6dd , build time : Mon, 21 Sep 2026 08:15:33 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612109008.ph5.x86_64.rpm | size : 228K , sha256 : f3bf9f78a767f1368b0e63870859143c7518e1de5d4bdeab30ce4adf00eb4c38 , build time : Mon, 21 Sep 2026 08:15:21 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612109008.ph5.x86_64.rpm | size : 40K , sha256 : 1f8288dbcced41a1517cc39c5da78d4632ff1835779618f421e564ff576a1708 , build time : Mon, 21 Sep 2026 08:15:21 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612109008.ph5.x86_64.rpm | size : 100K , sha256 : f56d61cc7f7b75ca3c1fa2fb2a9d16e09f183038ec1aa8d36a95f151b0701365 , build time : Mon, 21 Sep 2026 08:15:13 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612109008.ph5.x86_64.rpm | size : 20K , sha256 : 13ef135e3a7116e5a58bde4f7da3717a3abdcde9997e7531c510f2ea7d2bb95e , build time : Mon, 21 Sep 2026 08:15:13 UTC

linux-esx-drivers-intel-ice-2.3.10-2.0612109008.ph5.x86_64.rpm | size : 476K , sha256 : c74474d9168f7a3cc1f2ceb48b0db3acdd23757252aeb200712f480b27bf9a4b , build time : Mon, 21 Sep 2026 08:14:57 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-2.0612109008.ph5.x86_64.rpm | size : 52K , sha256 : 5fb27ca42df5a67c13d44e09499c3349db630428c7050a53ebaa07feb6631156 , build time : Mon, 21 Sep 2026 08:14:57 UTC

linux-python3-perf-6.12.109-8.ph5.x86_64.rpm | size : 1.7M , sha256 : c9297427dd1405c8aa7f5ffa42187d89297a7d670c8c611a2273d0087bb36f24 , build time : Mon, 21 Sep 2026 07:48:24 UTC

linux-tools-6.12.109-8.ph5.x86_64.rpm | size : 2.4M , sha256 : 1272d7ba8f8e56a153b4adf5578ac7665e8e2ee69ac3d1db31b193be8fb31456 , build time : Mon, 21 Sep 2026 07:48:24 UTC

dotnet-runtime-10.0.12-1.ph5.x86_64.rpm | size : 27M , sha256 : 018c236f1cae54e90862f24cde8b40908b79d5efe6c73526f1fbd7290e251606 , build time : Mon, 21 Sep 2026 07:47:57 UTC

linux-esx-6.12.109-8.ph5.x86_64.rpm | size : 19M , sha256 : ee5e475c53d64fc7c0ab0f9182e6e5f92da4713f1febf02e2b9445d7584dfe97 , build time : Mon, 21 Sep 2026 07:46:38 UTC

linux-esx-devel-6.12.109-8.ph5.x86_64.rpm | size : 13M , sha256 : 3116aadc60a4ab18725a2933ed714053d331d4a90138f41fa1080ac053f40df5 , build time : Mon, 21 Sep 2026 07:46:38 UTC

linux-esx-docs-6.12.109-8.ph5.x86_64.rpm | size : 11M , sha256 : f8134d4fed9fc81755120e28ec88011de292f952ab56e306cccdf33d18df9fa6 , build time : Mon, 21 Sep 2026 07:46:38 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612109008.ph5.x86_64.rpm | size : 556K , sha256 : 75d06e9f0bec183edaa834a4d2852c14138fec2c8c298126cf9351e0f960d6dd , build time : Mon, 21 Sep 2026 08:15:33 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612109008.ph5.x86_64.rpm | size : 228K , sha256 : f3bf9f78a767f1368b0e63870859143c7518e1de5d4bdeab30ce4adf00eb4c38 , build time : Mon, 21 Sep 2026 08:15:21 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612109008.ph5.x86_64.rpm | size : 40K , sha256 : 1f8288dbcced41a1517cc39c5da78d4632ff1835779618f421e564ff576a1708 , build time : Mon, 21 Sep 2026 08:15:21 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612109008.ph5.x86_64.rpm | size : 100K , sha256 : f56d61cc7f7b75ca3c1fa2fb2a9d16e09f183038ec1aa8d36a95f151b0701365 , build time : Mon, 21 Sep 2026 08:15:13 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612109008.ph5.x86_64.rpm | size : 20K , sha256 : 13ef135e3a7116e5a58bde4f7da3717a3abdcde9997e7531c510f2ea7d2bb95e , build time : Mon, 21 Sep 2026 08:15:13 UTC

linux-esx-drivers-intel-ice-2.3.10-2.0612109008.ph5.x86_64.rpm | size : 476K , sha256 : c74474d9168f7a3cc1f2ceb48b0db3acdd23757252aeb200712f480b27bf9a4b , build time : Mon, 21 Sep 2026 08:14:57 UTC

linux-esx-drivers-intel-ice-docs-2.3.10-2.0612109008.ph5.x86_64.rpm | size : 52K , sha256 : 5fb27ca42df5a67c13d44e09499c3349db630428c7050a53ebaa07feb6631156 , build time : Mon, 21 Sep 2026 08:14:57 UTC
