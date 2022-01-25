



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0415
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-11-11
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2021-41864](https://nvd.nist.gov/vuln/detail/CVE-2021-41864)']
  
linux-esx - ['[CVE-2021-41864](https://nvd.nist.gov/vuln/detail/CVE-2021-41864)']
  
linux-aws - ['[CVE-2021-41864](https://nvd.nist.gov/vuln/detail/CVE-2021-41864)']
  
linux-secure - ['[CVE-2021-41864](https://nvd.nist.gov/vuln/detail/CVE-2021-41864)']

### Moderate
  
linux - ['[CVE-2020-36322](https://nvd.nist.gov/vuln/detail/CVE-2020-36322)', 
'[CVE-2021-43389](https://nvd.nist.gov/vuln/detail/CVE-2021-43389)']
  
linux-esx - ['[CVE-2020-36322](https://nvd.nist.gov/vuln/detail/CVE-2020-36322)', 
'[CVE-2021-43389](https://nvd.nist.gov/vuln/detail/CVE-2021-43389)']
  
linux-aws - ['[CVE-2020-36322](https://nvd.nist.gov/vuln/detail/CVE-2020-36322)', 
'[CVE-2021-43389](https://nvd.nist.gov/vuln/detail/CVE-2021-43389)']
  
linux-secure - ['[CVE-2020-36322](https://nvd.nist.gov/vuln/detail/CVE-2020-36322)', 
'[CVE-2021-43389](https://nvd.nist.gov/vuln/detail/CVE-2021-43389)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-devel-4.9.288-2.ph2.x86_64.rpm | size : 12M , sha256 : 
f604ec3c7b27f75583bbc8c40c0c6b565b14151814a317b0dac67f5df36a6766 , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-oprofile-4.9.288-2.ph2.x86_64.rpm | size : 52K , sha256 : 
d0f48b86760f888b7f93f74bfbb1a557b3972b98bcbed09633a120be0a52aac7 , build time : Fri, 19 Nov 2021 03:28:46 UTC
  
linux-tools-4.9.288-2.ph2.x86_64.rpm | size : 8.4M , sha256 : 
871942c01b1fe0d684ef69ddcf5db8743b6ee0d15486ed08578a7b9aa6a4fe2d , build time : Fri, 19 Nov 2021 03:28:46 UTC
  
linux-secure-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.5M , sha256 : 
5c5c8c3339017e46cf81c9775a814d1d2b383cec9aca31ac4e3677992fa1803a , build time : Fri, 19 Nov 2021 03:25:55 UTC
  
linux-aws-sound-4.9.288-2.ph2.x86_64.rpm | size : 248K , sha256 : 
f3ed9ae87cba102a6d0769b91d0071835017c40542b05fdaeae29f4851a13c3e , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-secure-lkcm-4.9.288-2.ph2.x86_64.rpm | size : 32K , sha256 : 
972451ab587e3b4cfd96290bcfba8cc0d3fb86386cae0128cb5a0383f66dd916 , build time : Fri, 19 Nov 2021 03:25:55 UTC
  
linux-secure-devel-4.9.288-2.ph2.x86_64.rpm | size : 12M , sha256 : 
7f4e63006d16a87c4eb3b992c0aad753e05c975bc73630ed5c50db5237d4d0f2 , build time : Fri, 19 Nov 2021 03:25:55 UTC
  
linux-drivers-gpu-4.9.288-2.ph2.x86_64.rpm | size : 1.4M , sha256 : 
3bab653c21c07cca594a4ac05aa85aa201a22c84c559f6aa21c8157359805cbf , build time : Fri, 19 Nov 2021 03:28:46 UTC
  
linux-sound-4.9.288-2.ph2.x86_64.rpm | size : 256K , sha256 : 
55d40bbf7217487277bbb54d4c1e9ddd04f212b7513824991aab2e6863cbbc73 , build time : Fri, 19 Nov 2021 03:28:46 UTC
  
linux-aws-oprofile-4.9.288-2.ph2.x86_64.rpm | size : 40K , sha256 : 
3a1ab1e3456752acf68c57ad8b216ef3014b834ba8cce9c06a6ecadf666b9ba8 , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-4.9.288-2.ph2.x86_64.rpm | size : 16M , sha256 : 
9449d0fe0a2a96fbfa9d36dd0f02d3939f1c6e14951f92d63360e747889cd04c , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-esx-devel-4.9.288-2.ph2.x86_64.rpm | size : 11M , sha256 : 
344f82068121addf77b4f144fe20ad90585d1ef8a74c8063e14cfa3884eb22fc , build time : Fri, 19 Nov 2021 03:23:17 UTC
  
linux-4.9.288-2.ph2.x86_64.rpm | size : 19M , sha256 : c2f3b8a2aaf2d03e00652ea3af9fcc69987351f3a96739b5508e10ff4ec9a0af 
, build time : Fri, 19 Nov 2021 04:42:37 UTC
  
linux-devel-4.9.288-2.ph2.x86_64.rpm | size : 12M , sha256 : 
02ecc33fc60811a2d30e54922209735232ea8a592219a79808c996bbf1819d8b , build time : Fri, 19 Nov 2021 03:28:46 UTC
  
linux-aws-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
b95efab27ced3bb538eefc1bdbd3f86941de1edb34c9caa87732344fc33be4bc , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-esx-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
72cd80b96ba781f0d0fbb0190826d2b640e0d4d969317634b26bb42e4fbd525b , build time : Fri, 19 Nov 2021 03:23:17 UTC
  
linux-aws-drivers-gpu-4.9.288-2.ph2.x86_64.rpm | size : 1.4M , sha256 : 
32cb70462eae2bb0a339018af1cc7b66a470aa6354ec07b1cb2cce5c81a6bf90 , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-secure-4.9.288-2.ph2.x86_64.rpm | size : 22M , sha256 : 
f75da3aaf20efe2ea40fd9f592d8cf7c019422915873dfe47887fd9913506a68 , build time : Fri, 19 Nov 2021 04:41:06 UTC
  
linux-esx-4.9.288-2.ph2.x86_64.rpm | size : 8.5M , sha256 : 
7bb320f7369febd610fcc5f2020b7f02134fcb0acf25db6d4dd25738e9510a8a , build time : Fri, 19 Nov 2021 04:42:37 UTC
  
linux-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
6974457e352d383269c42a9e2bff4c443bc6d7287547a4b802fd96c9c33238e2 , build time : Fri, 19 Nov 2021 03:28:46 UTC
  
linux-aws-devel-4.9.288-2.ph2.x86_64.rpm | size : 12M , sha256 : 
f604ec3c7b27f75583bbc8c40c0c6b565b14151814a317b0dac67f5df36a6766 , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-oprofile-4.9.288-2.ph2.x86_64.rpm | size : 52K , sha256 : 
d0f48b86760f888b7f93f74bfbb1a557b3972b98bcbed09633a120be0a52aac7 , build time : Fri, 19 Nov 2021 03:28:46 UTC
  
linux-tools-4.9.288-2.ph2.x86_64.rpm | size : 8.4M , sha256 : 
871942c01b1fe0d684ef69ddcf5db8743b6ee0d15486ed08578a7b9aa6a4fe2d , build time : Fri, 19 Nov 2021 03:28:46 UTC
  
linux-secure-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.5M , sha256 : 
5c5c8c3339017e46cf81c9775a814d1d2b383cec9aca31ac4e3677992fa1803a , build time : Fri, 19 Nov 2021 03:25:55 UTC
  
linux-aws-sound-4.9.288-2.ph2.x86_64.rpm | size : 248K , sha256 : 
f3ed9ae87cba102a6d0769b91d0071835017c40542b05fdaeae29f4851a13c3e , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-secure-lkcm-4.9.288-2.ph2.x86_64.rpm | size : 32K , sha256 : 
972451ab587e3b4cfd96290bcfba8cc0d3fb86386cae0128cb5a0383f66dd916 , build time : Fri, 19 Nov 2021 03:25:55 UTC
  
linux-secure-devel-4.9.288-2.ph2.x86_64.rpm | size : 12M , sha256 : 
7f4e63006d16a87c4eb3b992c0aad753e05c975bc73630ed5c50db5237d4d0f2 , build time : Fri, 19 Nov 2021 03:25:55 UTC
  
linux-drivers-gpu-4.9.288-2.ph2.x86_64.rpm | size : 1.4M , sha256 : 
3bab653c21c07cca594a4ac05aa85aa201a22c84c559f6aa21c8157359805cbf , build time : Fri, 19 Nov 2021 03:28:46 UTC
  
linux-sound-4.9.288-2.ph2.x86_64.rpm | size : 256K , sha256 : 
55d40bbf7217487277bbb54d4c1e9ddd04f212b7513824991aab2e6863cbbc73 , build time : Fri, 19 Nov 2021 03:28:46 UTC
  
linux-aws-oprofile-4.9.288-2.ph2.x86_64.rpm | size : 40K , sha256 : 
3a1ab1e3456752acf68c57ad8b216ef3014b834ba8cce9c06a6ecadf666b9ba8 , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-4.9.288-2.ph2.x86_64.rpm | size : 16M , sha256 : 
9449d0fe0a2a96fbfa9d36dd0f02d3939f1c6e14951f92d63360e747889cd04c , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-esx-devel-4.9.288-2.ph2.x86_64.rpm | size : 11M , sha256 : 
344f82068121addf77b4f144fe20ad90585d1ef8a74c8063e14cfa3884eb22fc , build time : Fri, 19 Nov 2021 03:23:17 UTC
  
linux-4.9.288-2.ph2.x86_64.rpm | size : 19M , sha256 : c2f3b8a2aaf2d03e00652ea3af9fcc69987351f3a96739b5508e10ff4ec9a0af 
, build time : Fri, 19 Nov 2021 04:42:37 UTC
  
linux-devel-4.9.288-2.ph2.x86_64.rpm | size : 12M , sha256 : 
02ecc33fc60811a2d30e54922209735232ea8a592219a79808c996bbf1819d8b , build time : Fri, 19 Nov 2021 03:28:46 UTC
  
linux-aws-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
b95efab27ced3bb538eefc1bdbd3f86941de1edb34c9caa87732344fc33be4bc , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-esx-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
72cd80b96ba781f0d0fbb0190826d2b640e0d4d969317634b26bb42e4fbd525b , build time : Fri, 19 Nov 2021 03:23:17 UTC
  
linux-aws-drivers-gpu-4.9.288-2.ph2.x86_64.rpm | size : 1.4M , sha256 : 
32cb70462eae2bb0a339018af1cc7b66a470aa6354ec07b1cb2cce5c81a6bf90 , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-secure-4.9.288-2.ph2.x86_64.rpm | size : 22M , sha256 : 
f75da3aaf20efe2ea40fd9f592d8cf7c019422915873dfe47887fd9913506a68 , build time : Fri, 19 Nov 2021 04:41:06 UTC
  
linux-esx-4.9.288-2.ph2.x86_64.rpm | size : 8.5M , sha256 : 
7bb320f7369febd610fcc5f2020b7f02134fcb0acf25db6d4dd25738e9510a8a , build time : Fri, 19 Nov 2021 04:42:37 UTC
  
linux-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
6974457e352d383269c42a9e2bff4c443bc6d7287547a4b802fd96c9c33238e2 , build time : Fri, 19 Nov 2021 03:28:46 UTC
  
linux-esx-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
72cd80b96ba781f0d0fbb0190826d2b640e0d4d969317634b26bb42e4fbd525b , build time : Fri, 19 Nov 2021 03:23:17 UTC
  
linux-esx-devel-4.9.288-2.ph2.x86_64.rpm | size : 11M , sha256 : 
344f82068121addf77b4f144fe20ad90585d1ef8a74c8063e14cfa3884eb22fc , build time : Fri, 19 Nov 2021 03:23:17 UTC
  
linux-esx-4.9.288-2.ph2.x86_64.rpm | size : 8.5M , sha256 : 
7bb320f7369febd610fcc5f2020b7f02134fcb0acf25db6d4dd25738e9510a8a , build time : Fri, 19 Nov 2021 04:42:37 UTC
  
linux-esx-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
72cd80b96ba781f0d0fbb0190826d2b640e0d4d969317634b26bb42e4fbd525b , build time : Fri, 19 Nov 2021 03:23:17 UTC
  
linux-esx-devel-4.9.288-2.ph2.x86_64.rpm | size : 11M , sha256 : 
344f82068121addf77b4f144fe20ad90585d1ef8a74c8063e14cfa3884eb22fc , build time : Fri, 19 Nov 2021 03:23:17 UTC
  
linux-esx-4.9.288-2.ph2.x86_64.rpm | size : 8.5M , sha256 : 
7bb320f7369febd610fcc5f2020b7f02134fcb0acf25db6d4dd25738e9510a8a , build time : Fri, 19 Nov 2021 04:42:37 UTC
  
linux-aws-4.9.288-2.ph2.x86_64.rpm | size : 16M , sha256 : 
9449d0fe0a2a96fbfa9d36dd0f02d3939f1c6e14951f92d63360e747889cd04c , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
b95efab27ced3bb538eefc1bdbd3f86941de1edb34c9caa87732344fc33be4bc , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-drivers-gpu-4.9.288-2.ph2.x86_64.rpm | size : 1.4M , sha256 : 
32cb70462eae2bb0a339018af1cc7b66a470aa6354ec07b1cb2cce5c81a6bf90 , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-oprofile-4.9.288-2.ph2.x86_64.rpm | size : 40K , sha256 : 
3a1ab1e3456752acf68c57ad8b216ef3014b834ba8cce9c06a6ecadf666b9ba8 , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-devel-4.9.288-2.ph2.x86_64.rpm | size : 12M , sha256 : 
f604ec3c7b27f75583bbc8c40c0c6b565b14151814a317b0dac67f5df36a6766 , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-sound-4.9.288-2.ph2.x86_64.rpm | size : 248K , sha256 : 
f3ed9ae87cba102a6d0769b91d0071835017c40542b05fdaeae29f4851a13c3e , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-4.9.288-2.ph2.x86_64.rpm | size : 16M , sha256 : 
9449d0fe0a2a96fbfa9d36dd0f02d3939f1c6e14951f92d63360e747889cd04c , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
b95efab27ced3bb538eefc1bdbd3f86941de1edb34c9caa87732344fc33be4bc , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-drivers-gpu-4.9.288-2.ph2.x86_64.rpm | size : 1.4M , sha256 : 
32cb70462eae2bb0a339018af1cc7b66a470aa6354ec07b1cb2cce5c81a6bf90 , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-oprofile-4.9.288-2.ph2.x86_64.rpm | size : 40K , sha256 : 
3a1ab1e3456752acf68c57ad8b216ef3014b834ba8cce9c06a6ecadf666b9ba8 , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-devel-4.9.288-2.ph2.x86_64.rpm | size : 12M , sha256 : 
f604ec3c7b27f75583bbc8c40c0c6b565b14151814a317b0dac67f5df36a6766 , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-aws-sound-4.9.288-2.ph2.x86_64.rpm | size : 248K , sha256 : 
f3ed9ae87cba102a6d0769b91d0071835017c40542b05fdaeae29f4851a13c3e , build time : Fri, 19 Nov 2021 03:27:07 UTC
  
linux-secure-4.9.288-2.ph2.x86_64.rpm | size : 22M , sha256 : 
f75da3aaf20efe2ea40fd9f592d8cf7c019422915873dfe47887fd9913506a68 , build time : Fri, 19 Nov 2021 04:41:06 UTC
  
linux-secure-lkcm-4.9.288-2.ph2.x86_64.rpm | size : 32K , sha256 : 
972451ab587e3b4cfd96290bcfba8cc0d3fb86386cae0128cb5a0383f66dd916 , build time : Fri, 19 Nov 2021 03:25:55 UTC
  
linux-secure-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.5M , sha256 : 
5c5c8c3339017e46cf81c9775a814d1d2b383cec9aca31ac4e3677992fa1803a , build time : Fri, 19 Nov 2021 03:25:55 UTC
  
linux-secure-devel-4.9.288-2.ph2.x86_64.rpm | size : 12M , sha256 : 
7f4e63006d16a87c4eb3b992c0aad753e05c975bc73630ed5c50db5237d4d0f2 , build time : Fri, 19 Nov 2021 03:25:55 UTC
  
linux-secure-4.9.288-2.ph2.x86_64.rpm | size : 22M , sha256 : 
f75da3aaf20efe2ea40fd9f592d8cf7c019422915873dfe47887fd9913506a68 , build time : Fri, 19 Nov 2021 04:41:06 UTC
  
linux-secure-lkcm-4.9.288-2.ph2.x86_64.rpm | size : 32K , sha256 : 
972451ab587e3b4cfd96290bcfba8cc0d3fb86386cae0128cb5a0383f66dd916 , build time : Fri, 19 Nov 2021 03:25:55 UTC
  
linux-secure-docs-4.9.288-2.ph2.x86_64.rpm | size : 7.5M , sha256 : 
5c5c8c3339017e46cf81c9775a814d1d2b383cec9aca31ac4e3677992fa1803a , build time : Fri, 19 Nov 2021 03:25:55 UTC
  
linux-secure-devel-4.9.288-2.ph2.x86_64.rpm | size : 12M , sha256 : 
7f4e63006d16a87c4eb3b992c0aad753e05c975bc73630ed5c50db5237d4d0f2 , build time : Fri, 19 Nov 2021 03:25:55 UTC
