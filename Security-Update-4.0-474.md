



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0474
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-09-17
  
Affected Release: 4.0

## Details
  
Updates of ['linux-secure', 'linux', 'linux-rt', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-secure - ['[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)']
  
linux - ['[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)']
  
linux-rt - ['[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)']
  
linux-aws - ['[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)']

### Moderate
  
linux-secure - ['[CVE-2023-1206](https://nvd.nist.gov/vuln/detail/CVE-2023-1206)', '[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-3773](https://nvd.nist.gov/vuln/detail/CVE-2023-3773)']
  
linux - ['[CVE-2023-1206](https://nvd.nist.gov/vuln/detail/CVE-2023-1206)', '[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-3773](https://nvd.nist.gov/vuln/detail/CVE-2023-3773)']
  
linux-rt - ['[CVE-2023-1206](https://nvd.nist.gov/vuln/detail/CVE-2023-1206)', '[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-3773](https://nvd.nist.gov/vuln/detail/CVE-2023-3773)']
  
linux-aws - ['[CVE-2023-1206](https://nvd.nist.gov/vuln/detail/CVE-2023-1206)', '[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-3773](https://nvd.nist.gov/vuln/detail/CVE-2023-3773)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux', 'linux-rt', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-secure-5.10.194-1.ph4.x86_64.rpm | size : 26M , sha256 : 267d3e921fbee5655e93eecefcbe8d0eb1bd867806d6d5c0819e79536143afbd , build time : Sun, 17 Sep 2023 06:38:24 UTC
  
linux-secure-devel-5.10.194-1.ph4.x86_64.rpm | size : 12M , sha256 : bd050a2a3a114e526941cab4aca41266324dde3a885a5a4ebbff4c09d429db28 , build time : Sun, 17 Sep 2023 05:03:50 UTC
  
linux-secure-docs-5.10.194-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 54ac5aa356cc26ece07664b9e7138679c008fabd31b26da716e0053a9bcbad0f , build time : Sun, 17 Sep 2023 05:03:50 UTC
  
linux-5.10.194-1.ph4.x86_64.rpm | size : 32M , sha256 : 4888802c449757c0fc40779b42dea466c9c0baba487afca18b46a4c764faf7ca , build time : Sun, 17 Sep 2023 06:39:49 UTC
  
linux-api-headers-5.10.194-1.ph4.noarch.rpm | size : 1.3M , sha256 : 06edcc28f28cf7fe4af359c3f86e3bdb9c1ccbb9351175415fda8f5508f20df4 , build time : Sun, 17 Sep 2023 05:02:27 UTC
  
linux-aws-5.10.194-1.ph4.x86_64.rpm | size : 25M , sha256 : b5e06ad964135b5f0f7c072da52bda3f4121a2d2a31b231ac48ebf721756fde3 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-devel-5.10.194-1.ph4.x86_64.rpm | size : 12M , sha256 : ff0477aa674580b8835e5b52774ec3d56d3e30987c8a18165bdfca7c3ad55229 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-docs-5.10.194-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 7096650f3305a74978d909bd5a474360ca9d30cfb745a068719f67b5e3fc9088 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-drivers-gpu-5.10.194-1.ph4.x86_64.rpm | size : 2.3M , sha256 : dd0ef6fad56cdaaf688aeef9d4eaa006cf0c88dec475bb6f36f91a815fa364e0 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-oprofile-5.10.194-1.ph4.x86_64.rpm | size : 48K , sha256 : 8d69fde305cb9ba471d0a2b3d48968eda1fece234305eeab5b31e7453b7f7221 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-sound-5.10.194-1.ph4.x86_64.rpm | size : 272K , sha256 : e46e28318706d9ed10105e25cbf9d1feb8a6ac20593ba144112136ef03976760 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-devel-5.10.194-1.ph4.x86_64.rpm | size : 12M , sha256 : 3ebdc3a4cc27efb91d5b989cc289225660e2da9b3008dee8ee226fe4c1845609 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-docs-5.10.194-1.ph4.x86_64.rpm | size : 7.9M , sha256 : c8f9570fe5e1169794b16d98ae68eca198510a239d2e6155475dac7e98da6071 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-drivers-gpu-5.10.194-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 1af61a37899ead6d6a0344cca0ee09c25427bfd131cf4463ce3af13a29f3a8c5 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-drivers-intel-sgx-5.10.194-1.ph4.x86_64.rpm | size : 60K , sha256 : a5b7074f1e471b54d81e5f6eff2376cba673e01d21772a4dc92390ba192ada80 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-drivers-sound-5.10.194-1.ph4.x86_64.rpm | size : 664K , sha256 : 81526ca73f76e457d411e3a14c12df4b716205ee5d56875065334e9024b2c437 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-esx-5.10.194-1.ph4.x86_64.rpm | size : 15M , sha256 : 005bdb69360ea76c3924ce13090471c99aa95234921f6f90ac4bc7a53cd5c8a0 , build time : Sun, 17 Sep 2023 06:39:43 UTC
  
linux-esx-devel-5.10.194-1.ph4.x86_64.rpm | size : 11M , sha256 : c8d31c7543c3040c96bf8790b6a41481570670c98f9d1666f31693664704b3fa , build time : Sun, 17 Sep 2023 05:03:51 UTC
  
linux-esx-docs-5.10.194-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 81c12c3ae6f278fd14c4fb52a36d4bd19fc1a3212c7dc0e8c5594355bc36913d , build time : Sun, 17 Sep 2023 05:03:51 UTC
  
linux-oprofile-5.10.194-1.ph4.x86_64.rpm | size : 68K , sha256 : 1a5db71d327def85b06b13897112d7182d05a27b9f10d24159c65199d59694fd , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-python3-perf-5.10.194-1.ph4.x86_64.rpm | size : 176K , sha256 : 89d63e2530f8d6967721a70650b5353d6114e13f49da910be4f3fdee9608a661 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-rt-5.10.194-1.ph4.x86_64.rpm | size : 31M , sha256 : ccc1ec188b4b7ee7ed9d21fb57fe5d5935db7ce39aeb42e310802fa3b0ac7696 , build time : Sun, 17 Sep 2023 06:37:46 UTC
  
linux-rt-devel-5.10.194-1.ph4.x86_64.rpm | size : 12M , sha256 : 492f5c3f09a7f9671ac6b6530369cec92f97629d74f7179f2d12eb619c879958 , build time : Sun, 17 Sep 2023 05:04:08 UTC
  
linux-rt-docs-5.10.194-1.ph4.x86_64.rpm | size : 7.8M , sha256 : aeac98563f4ef60dc208adece4aa012584b18767e334d8a93362d99d3408766f , build time : Sun, 17 Sep 2023 05:04:08 UTC
  
linux-secure-5.10.194-1.ph4.x86_64.rpm | size : 26M , sha256 : 267d3e921fbee5655e93eecefcbe8d0eb1bd867806d6d5c0819e79536143afbd , build time : Sun, 17 Sep 2023 06:38:24 UTC
  
linux-secure-devel-5.10.194-1.ph4.x86_64.rpm | size : 12M , sha256 : bd050a2a3a114e526941cab4aca41266324dde3a885a5a4ebbff4c09d429db28 , build time : Sun, 17 Sep 2023 05:03:50 UTC
  
linux-secure-docs-5.10.194-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 54ac5aa356cc26ece07664b9e7138679c008fabd31b26da716e0053a9bcbad0f , build time : Sun, 17 Sep 2023 05:03:50 UTC
  
linux-tools-5.10.194-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 4c6dc33179b3ae5cf6afe42d9f24c6c7b480bd0d9c361a76d2f05c7fd7fd35e5 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-rt-5.10.194-1.ph4.x86_64.rpm | size : 31M , sha256 : ccc1ec188b4b7ee7ed9d21fb57fe5d5935db7ce39aeb42e310802fa3b0ac7696 , build time : Sun, 17 Sep 2023 06:37:46 UTC
  
linux-rt-devel-5.10.194-1.ph4.x86_64.rpm | size : 12M , sha256 : 492f5c3f09a7f9671ac6b6530369cec92f97629d74f7179f2d12eb619c879958 , build time : Sun, 17 Sep 2023 05:04:08 UTC
  
linux-rt-docs-5.10.194-1.ph4.x86_64.rpm | size : 7.8M , sha256 : aeac98563f4ef60dc208adece4aa012584b18767e334d8a93362d99d3408766f , build time : Sun, 17 Sep 2023 05:04:08 UTC
  
linux-aws-5.10.194-1.ph4.x86_64.rpm | size : 25M , sha256 : b5e06ad964135b5f0f7c072da52bda3f4121a2d2a31b231ac48ebf721756fde3 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-devel-5.10.194-1.ph4.x86_64.rpm | size : 12M , sha256 : ff0477aa674580b8835e5b52774ec3d56d3e30987c8a18165bdfca7c3ad55229 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-docs-5.10.194-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 7096650f3305a74978d909bd5a474360ca9d30cfb745a068719f67b5e3fc9088 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-drivers-gpu-5.10.194-1.ph4.x86_64.rpm | size : 2.3M , sha256 : dd0ef6fad56cdaaf688aeef9d4eaa006cf0c88dec475bb6f36f91a815fa364e0 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-oprofile-5.10.194-1.ph4.x86_64.rpm | size : 48K , sha256 : 8d69fde305cb9ba471d0a2b3d48968eda1fece234305eeab5b31e7453b7f7221 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-sound-5.10.194-1.ph4.x86_64.rpm | size : 272K , sha256 : e46e28318706d9ed10105e25cbf9d1feb8a6ac20593ba144112136ef03976760 , build time : Sun, 17 Sep 2023 05:04:05 UTC
