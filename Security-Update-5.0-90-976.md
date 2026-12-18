



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-0976

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-08-31

Affected Release: 5.0-90

## Details

Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-46135](https://nvd.nist.gov/vuln/detail/CVE-2026-46135)']

linux-esx - ['[CVE-2026-46135](https://nvd.nist.gov/vuln/detail/CVE-2026-46135)']

### Important

linux - ['[CVE-2026-53361](https://nvd.nist.gov/vuln/detail/CVE-2026-53361)', '[CVE-2026-68188](https://nvd.nist.gov/vuln/detail/CVE-2026-68188)', '[CVE-2025-39901](https://nvd.nist.gov/vuln/detail/CVE-2025-39901)', '[CVE-2026-74488](https://nvd.nist.gov/vuln/detail/CVE-2026-74488)', '[CVE-2026-46111](https://nvd.nist.gov/vuln/detail/CVE-2026-46111)', '[CVE-2026-46242](https://nvd.nist.gov/vuln/detail/CVE-2026-46242)', '[CVE-2026-68189](https://nvd.nist.gov/vuln/detail/CVE-2026-68189)', '[CVE-2026-53366](https://nvd.nist.gov/vuln/detail/CVE-2026-53366)', '[CVE-2026-68108](https://nvd.nist.gov/vuln/detail/CVE-2026-68108)', '[CVE-2024-36013](https://nvd.nist.gov/vuln/detail/CVE-2024-36013)', '[CVE-2026-68352](https://nvd.nist.gov/vuln/detail/CVE-2026-68352)', '[CVE-2026-74470](https://nvd.nist.gov/vuln/detail/CVE-2026-74470)', '[CVE-2026-53090](https://nvd.nist.gov/vuln/detail/CVE-2026-53090)', '[CVE-2026-74540](https://nvd.nist.gov/vuln/detail/CVE-2026-74540)']

linux-esx - ['[CVE-2026-53361](https://nvd.nist.gov/vuln/detail/CVE-2026-53361)', '[CVE-2026-68188](https://nvd.nist.gov/vuln/detail/CVE-2026-68188)', '[CVE-2025-39901](https://nvd.nist.gov/vuln/detail/CVE-2025-39901)', '[CVE-2026-74488](https://nvd.nist.gov/vuln/detail/CVE-2026-74488)', '[CVE-2026-46111](https://nvd.nist.gov/vuln/detail/CVE-2026-46111)', '[CVE-2026-46242](https://nvd.nist.gov/vuln/detail/CVE-2026-46242)', '[CVE-2026-68189](https://nvd.nist.gov/vuln/detail/CVE-2026-68189)', '[CVE-2026-53366](https://nvd.nist.gov/vuln/detail/CVE-2026-53366)', '[CVE-2026-68108](https://nvd.nist.gov/vuln/detail/CVE-2026-68108)', '[CVE-2024-36013](https://nvd.nist.gov/vuln/detail/CVE-2024-36013)', '[CVE-2026-68352](https://nvd.nist.gov/vuln/detail/CVE-2026-68352)', '[CVE-2026-74470](https://nvd.nist.gov/vuln/detail/CVE-2026-74470)', '[CVE-2026-53090](https://nvd.nist.gov/vuln/detail/CVE-2026-53090)', '[CVE-2026-74540](https://nvd.nist.gov/vuln/detail/CVE-2026-74540)']

### Moderate

linux - ['[CVE-2026-68195](https://nvd.nist.gov/vuln/detail/CVE-2026-68195)', '[CVE-2026-64507](https://nvd.nist.gov/vuln/detail/CVE-2026-64507)', '[CVE-2026-68197](https://nvd.nist.gov/vuln/detail/CVE-2026-68197)']

linux-esx - ['[CVE-2026-68195](https://nvd.nist.gov/vuln/detail/CVE-2026-68195)', '[CVE-2026-64507](https://nvd.nist.gov/vuln/detail/CVE-2026-64507)', '[CVE-2026-68197](https://nvd.nist.gov/vuln/detail/CVE-2026-68197)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.1.183-1.ph5.x86_64.rpm | size : 46M , sha256 : 1f86f858bb1efd97370dec3324451e45e5805295a451ca8461935b54123ddb42 , build time : Mon, 31 Aug 2026 08:54:44 UTC

linux-devel-6.1.183-1.ph5.x86_64.rpm | size : 13M , sha256 : 3c23e0c8d961db192e3a4138a4a5244656fb358c8be9bf05d85d93d488c53014 , build time : Mon, 31 Aug 2026 08:54:44 UTC

linux-docs-6.1.183-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 6454436ddfa01bd7d71d7b01593b605c8bdf42c3897df687be8f4ab215f0c6e7 , build time : Mon, 31 Aug 2026 08:54:44 UTC

linux-drivers-gpu-6.1.183-1.ph5.x86_64.rpm | size : 5.2M , sha256 : faf94b89e9b8272efd322411abbbd735a6de93a475439fbe3f876867a9560b17 , build time : Mon, 31 Aug 2026 08:54:44 UTC

linux-drivers-sound-6.1.183-1.ph5.x86_64.rpm | size : 1020K , sha256 : 41e3f897b722a195d8c564aee939c732dcfbbc29c1f69edcc0d55377f66a7053 , build time : Mon, 31 Aug 2026 08:54:44 UTC

linux-esx-6.1.183-1.ph5.x86_64.rpm | size : 17M , sha256 : 5e3cadf2518e3ccd0dac16b1b34676b78162698906add637c6afe7e46b136c85 , build time : Mon, 31 Aug 2026 08:54:28 UTC

linux-esx-devel-6.1.183-1.ph5.x86_64.rpm | size : 12M , sha256 : 52b1a8b4b9876dea88adab209b7f0c9ac3438100f3dc7b787b2c44eecb57cd61 , build time : Mon, 31 Aug 2026 08:54:28 UTC

linux-esx-docs-6.1.183-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 43c885b1719fd594006784c19f5ea92c9b86281036096ffbf6659884d9637360 , build time : Mon, 31 Aug 2026 08:54:28 UTC

linux-python3-perf-6.1.183-1.ph5.x86_64.rpm | size : 164K , sha256 : 21048c55cb47405c2e7f6a051ab4a7f8731d056c46d1ad482a202774243fd54c , build time : Mon, 31 Aug 2026 08:54:15 UTC

linux-rt-6.1.183-1.ph5.x86_64.rpm | size : 33M , sha256 : 0ee8fc127462e6cd373f9e09760d30349febea2838456d5f3ab9f4303c1a827d , build time : Mon, 31 Aug 2026 08:54:43 UTC

linux-rt-devel-6.1.183-1.ph5.x86_64.rpm | size : 12M , sha256 : 602ccd60f0d9af81c9a1e7548e57368e1de634c15e159274d1b914c3b845698d , build time : Mon, 31 Aug 2026 08:54:43 UTC

linux-rt-docs-6.1.183-1.ph5.x86_64.rpm | size : 9.3M , sha256 : ef6f076b423cbbc07d740134f60214e051b99efb43800c79533a39b1a5d04d62 , build time : Mon, 31 Aug 2026 08:54:43 UTC

linux-rt-stalld-ebpf-plugin-6.1.183-1.ph5.x86_64.rpm | size : 84K , sha256 : 45934d62f3be5c94d723d30556a96a8e7644e01504052fa6d430beedd4abfebf , build time : Mon, 31 Aug 2026 08:54:43 UTC

linux-tools-6.1.183-1.ph5.x86_64.rpm | size : 2.1M , sha256 : 485b378ea99ceacc0309923c234ad8f27c11d57717bb9051a09a6ebd8563bdd1 , build time : Mon, 31 Aug 2026 08:54:15 UTC

linux-esx-6.1.183-1.ph5.x86_64.rpm | size : 17M , sha256 : 5e3cadf2518e3ccd0dac16b1b34676b78162698906add637c6afe7e46b136c85 , build time : Mon, 31 Aug 2026 08:54:28 UTC

linux-esx-devel-6.1.183-1.ph5.x86_64.rpm | size : 12M , sha256 : 52b1a8b4b9876dea88adab209b7f0c9ac3438100f3dc7b787b2c44eecb57cd61 , build time : Mon, 31 Aug 2026 08:54:28 UTC

linux-esx-docs-6.1.183-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 43c885b1719fd594006784c19f5ea92c9b86281036096ffbf6659884d9637360 , build time : Mon, 31 Aug 2026 08:54:28 UTC
