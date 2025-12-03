



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0474
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-09-17
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'linux-secure', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)']
  
linux-secure - ['[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)']
  
linux-aws - ['[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)']

### Moderate
  
linux-rt - ['[CVE-2023-3773](https://nvd.nist.gov/vuln/detail/CVE-2023-3773)', '[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-1206](https://nvd.nist.gov/vuln/detail/CVE-2023-1206)']
  
linux-secure - ['[CVE-2023-3773](https://nvd.nist.gov/vuln/detail/CVE-2023-3773)', '[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-1206](https://nvd.nist.gov/vuln/detail/CVE-2023-1206)']
  
linux-aws - ['[CVE-2023-3773](https://nvd.nist.gov/vuln/detail/CVE-2023-3773)', '[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-1206](https://nvd.nist.gov/vuln/detail/CVE-2023-1206)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.194-1.ph4.x86_64.rpm | size : 31M , sha256 : ccc1ec188b4b7ee7ed9d21fb57fe5d5935db7ce39aeb42e310802fa3b0ac7696 , build time : Sun, 17 Sep 2023 06:37:46 UTC
  
linux-rt-devel-5.10.194-1.ph4.x86_64.rpm | size : 12M , sha256 : 492f5c3f09a7f9671ac6b6530369cec92f97629d74f7179f2d12eb619c879958 , build time : Sun, 17 Sep 2023 05:04:08 UTC
  
linux-rt-docs-5.10.194-1.ph4.x86_64.rpm | size : 7.8M , sha256 : aeac98563f4ef60dc208adece4aa012584b18767e334d8a93362d99d3408766f , build time : Sun, 17 Sep 2023 05:04:08 UTC
  
linux-secure-5.10.194-1.ph4.x86_64.rpm | size : 26M , sha256 : 267d3e921fbee5655e93eecefcbe8d0eb1bd867806d6d5c0819e79536143afbd , build time : Sun, 17 Sep 2023 06:38:24 UTC
  
linux-secure-devel-5.10.194-1.ph4.x86_64.rpm | size : 12M , sha256 : bd050a2a3a114e526941cab4aca41266324dde3a885a5a4ebbff4c09d429db28 , build time : Sun, 17 Sep 2023 05:03:50 UTC
  
linux-secure-docs-5.10.194-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 54ac5aa356cc26ece07664b9e7138679c008fabd31b26da716e0053a9bcbad0f , build time : Sun, 17 Sep 2023 05:03:50 UTC
  
linux-aws-5.10.194-1.ph4.x86_64.rpm | size : 25M , sha256 : b5e06ad964135b5f0f7c072da52bda3f4121a2d2a31b231ac48ebf721756fde3 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-devel-5.10.194-1.ph4.x86_64.rpm | size : 12M , sha256 : ff0477aa674580b8835e5b52774ec3d56d3e30987c8a18165bdfca7c3ad55229 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-docs-5.10.194-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 7096650f3305a74978d909bd5a474360ca9d30cfb745a068719f67b5e3fc9088 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-drivers-gpu-5.10.194-1.ph4.x86_64.rpm | size : 2.3M , sha256 : dd0ef6fad56cdaaf688aeef9d4eaa006cf0c88dec475bb6f36f91a815fa364e0 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-oprofile-5.10.194-1.ph4.x86_64.rpm | size : 48K , sha256 : 8d69fde305cb9ba471d0a2b3d48968eda1fece234305eeab5b31e7453b7f7221 , build time : Sun, 17 Sep 2023 05:04:05 UTC
  
linux-aws-sound-5.10.194-1.ph4.x86_64.rpm | size : 272K , sha256 : e46e28318706d9ed10105e25cbf9d1feb8a6ac20593ba144112136ef03976760 , build time : Sun, 17 Sep 2023 05:04:05 UTC
