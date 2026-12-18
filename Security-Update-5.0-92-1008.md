



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-1008

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-09-21

Affected Release: 5.0-92

## Details

Updates of ['dotnet-runtime', 'linux', 'curl', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-68426](https://nvd.nist.gov/vuln/detail/CVE-2026-68426)']

curl - ['[CVE-2026-18924](https://nvd.nist.gov/vuln/detail/CVE-2026-18924)', '[CVE-2026-19931](https://nvd.nist.gov/vuln/detail/CVE-2026-19931)']

linux-esx - ['[CVE-2026-68426](https://nvd.nist.gov/vuln/detail/CVE-2026-68426)']

### Important

dotnet-runtime - ['[CVE-2026-71328](https://nvd.nist.gov/vuln/detail/CVE-2026-71328)']

linux - ['[CVE-2026-64388](https://nvd.nist.gov/vuln/detail/CVE-2026-64388)']

curl - ['[CVE-2026-80231](https://nvd.nist.gov/vuln/detail/CVE-2026-80231)', '[CVE-2026-80229](https://nvd.nist.gov/vuln/detail/CVE-2026-80229)', '[CVE-2026-82209](https://nvd.nist.gov/vuln/detail/CVE-2026-82209)', '[CVE-2026-82208](https://nvd.nist.gov/vuln/detail/CVE-2026-82208)', '[CVE-2026-80230](https://nvd.nist.gov/vuln/detail/CVE-2026-80230)', '[CVE-2026-80255](https://nvd.nist.gov/vuln/detail/CVE-2026-80255)', '[CVE-2026-13608](https://nvd.nist.gov/vuln/detail/CVE-2026-13608)']

linux-esx - ['[CVE-2026-64388](https://nvd.nist.gov/vuln/detail/CVE-2026-64388)']

### Moderate

linux - ['[CVE-2026-72031](https://nvd.nist.gov/vuln/detail/CVE-2026-72031)', '[CVE-2026-72439](https://nvd.nist.gov/vuln/detail/CVE-2026-72439)', '[CVE-2026-72341](https://nvd.nist.gov/vuln/detail/CVE-2026-72341)']

curl - ['[CVE-2026-8458](https://nvd.nist.gov/vuln/detail/CVE-2026-8458)']

linux-esx - ['[CVE-2026-72031](https://nvd.nist.gov/vuln/detail/CVE-2026-72031)', '[CVE-2026-72439](https://nvd.nist.gov/vuln/detail/CVE-2026-72439)', '[CVE-2026-72341](https://nvd.nist.gov/vuln/detail/CVE-2026-72341)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

dotnet-runtime-10.0.12-1.ph5.x86_64.rpm | size : 27M , sha256 : 018c236f1cae54e90862f24cde8b40908b79d5efe6c73526f1fbd7290e251606 , build time : Mon, 21 Sep 2026 07:47:57 UTC

linux-6.12.109-8.ph5.x86_64.rpm | size : 52M , sha256 : 113185da724309b77e85ba72a1b404973f393875406ea81fc4b3d8f156b19ffa , build time : Mon, 21 Sep 2026 07:48:24 UTC

linux-devel-6.12.109-8.ph5.x86_64.rpm | size : 14M , sha256 : af5caa02e11ea12d56052ef7438691c6ec06286a05ef5b5d05730e9817419121 , build time : Mon, 21 Sep 2026 07:48:24 UTC

linux-docs-6.12.109-8.ph5.x86_64.rpm | size : 11M , sha256 : d20c6fb1613289ec9167a886b0d746f4335c8189c37df77513c77600bd1c5b5d , build time : Mon, 21 Sep 2026 07:48:24 UTC

linux-drivers-gpu-6.12.109-8.ph5.x86_64.rpm | size : 7.8M , sha256 : 4f84b27c4696bd0cfe45423885209fdefd85e2b4ab1d31759e7edfa19c0f8e18 , build time : Mon, 21 Sep 2026 07:48:24 UTC

linux-drivers-sound-6.12.109-8.ph5.x86_64.rpm | size : 976K , sha256 : 82bad76681b121c7d15c2b3b76f5b19a155b87c06414ec4883cca6078ef387a3 , build time : Mon, 21 Sep 2026 07:48:24 UTC

linux-esx-6.12.109-8.ph5.x86_64.rpm | size : 19M , sha256 : ee5e475c53d64fc7c0ab0f9182e6e5f92da4713f1febf02e2b9445d7584dfe97 , build time : Mon, 21 Sep 2026 07:46:38 UTC

linux-esx-devel-6.12.109-8.ph5.x86_64.rpm | size : 13M , sha256 : 3116aadc60a4ab18725a2933ed714053d331d4a90138f41fa1080ac053f40df5 , build time : Mon, 21 Sep 2026 07:46:38 UTC

linux-esx-docs-6.12.109-8.ph5.x86_64.rpm | size : 11M , sha256 : f8134d4fed9fc81755120e28ec88011de292f952ab56e306cccdf33d18df9fa6 , build time : Mon, 21 Sep 2026 07:46:38 UTC

linux-python3-perf-6.12.109-8.ph5.x86_64.rpm | size : 1.7M , sha256 : c9297427dd1405c8aa7f5ffa42187d89297a7d670c8c611a2273d0087bb36f24 , build time : Mon, 21 Sep 2026 07:48:24 UTC

linux-tools-6.12.109-8.ph5.x86_64.rpm | size : 2.4M , sha256 : 1272d7ba8f8e56a153b4adf5578ac7665e8e2ee69ac3d1db31b193be8fb31456 , build time : Mon, 21 Sep 2026 07:48:24 UTC

curl-8.22.0-1.ph5.x86_64.rpm | size : 288K , sha256 : aa8e6f246715ace4911368ccb134fedc5ac16ff0ddcf540198b48475a3e10909 , build time : Mon, 21 Sep 2026 07:46:14 UTC

curl-devel-8.22.0-1.ph5.x86_64.rpm | size : 852K , sha256 : 40390d1a6a27f67f74e7fc9b8cac8d79d2cceded4af0c55c21fe9755edbbbb84 , build time : Mon, 21 Sep 2026 07:46:14 UTC

curl-libs-8.22.0-1.ph5.x86_64.rpm | size : 412K , sha256 : a8c9a38912cd487995d9e01ac1b5afe059481e7460f6b29caa28199036327866 , build time : Mon, 21 Sep 2026 07:46:14 UTC

linux-esx-6.12.109-8.ph5.x86_64.rpm | size : 19M , sha256 : ee5e475c53d64fc7c0ab0f9182e6e5f92da4713f1febf02e2b9445d7584dfe97 , build time : Mon, 21 Sep 2026 07:46:38 UTC

linux-esx-devel-6.12.109-8.ph5.x86_64.rpm | size : 13M , sha256 : 3116aadc60a4ab18725a2933ed714053d331d4a90138f41fa1080ac053f40df5 , build time : Mon, 21 Sep 2026 07:46:38 UTC

linux-esx-docs-6.12.109-8.ph5.x86_64.rpm | size : 11M , sha256 : f8134d4fed9fc81755120e28ec88011de292f952ab56e306cccdf33d18df9fa6 , build time : Mon, 21 Sep 2026 07:46:38 UTC
