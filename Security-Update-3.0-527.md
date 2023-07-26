



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0527
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2023-02-07
  
Affected Release: 3.0

## Details
  
Updates of ['linux', 'linux-rt', 'linux-esx', 'linux-secure', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2023-0461](https://nvd.nist.gov/vuln/detail/CVE-2023-0461)', '[CVE-2022-41218](https://nvd.nist.gov/vuln/detail/CVE-2022-41218)', '[CVE-2023-0266](https://nvd.nist.gov/vuln/detail/CVE-2023-0266)']

### Moderate
  
linux - ['[CVE-2022-45934](https://nvd.nist.gov/vuln/detail/CVE-2022-45934)', '[CVE-2023-23455](https://nvd.nist.gov/vuln/detail/CVE-2023-23455)', '[CVE-2023-0394](https://nvd.nist.gov/vuln/detail/CVE-2023-0394)', '[CVE-2022-36280](https://nvd.nist.gov/vuln/detail/CVE-2022-36280)', '[CVE-2022-3424](https://nvd.nist.gov/vuln/detail/CVE-2022-3424)', '[CVE-2023-28328](https://nvd.nist.gov/vuln/detail/CVE-2023-28328)', '[CVE-2023-0458](https://nvd.nist.gov/vuln/detail/CVE-2023-0458)', '[CVE-2022-47929](https://nvd.nist.gov/vuln/detail/CVE-2022-47929)']
  
linux-rt - ['[CVE-2022-36280](https://nvd.nist.gov/vuln/detail/CVE-2022-36280)', '[CVE-2023-23455](https://nvd.nist.gov/vuln/detail/CVE-2023-23455)']
  
linux-esx - ['[CVE-2022-36280](https://nvd.nist.gov/vuln/detail/CVE-2022-36280)', '[CVE-2023-23455](https://nvd.nist.gov/vuln/detail/CVE-2023-23455)']
  
linux-secure - ['[CVE-2022-36280](https://nvd.nist.gov/vuln/detail/CVE-2022-36280)', '[CVE-2023-23455](https://nvd.nist.gov/vuln/detail/CVE-2023-23455)']
  
linux-aws - ['[CVE-2022-36280](https://nvd.nist.gov/vuln/detail/CVE-2022-36280)', '[CVE-2023-23455](https://nvd.nist.gov/vuln/detail/CVE-2023-23455)']

### Low
  
linux - ['[CVE-2022-3628](https://nvd.nist.gov/vuln/detail/CVE-2022-3628)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-rt', 'linux-esx', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-4.19.271-1.ph3.x86_64.rpm | size : 23M , sha256 : 96f11a35d120d8ace10126881ac5a91aec539ebdc69c922c5f2d4125eb87c50c , build time : Mon, 06 Feb 2023 19:24:38 UTC
  
linux-api-headers-4.19.271-1.ph3.noarch.rpm | size : 1.4M , sha256 : ddcc1bfb6e29764ada321468df546c35789909fde2bd8b53abdf6f6af8e59a95 , build time : Mon, 06 Feb 2023 18:03:37 UTC
  
linux-aws-4.19.271-1.ph3.x86_64.rpm | size : 17M , sha256 : 91c00f37ce7bab504d070010157cfcf5a61675ce03ffde023f1ed246b031cc68 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-aws-devel-4.19.271-1.ph3.x86_64.rpm | size : 17M , sha256 : ebdb9ec54ed15af60efc733db9a46cf54a7648d3889d35ea7e3f0bfef7f2ba50 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-aws-docs-4.19.271-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 46b925366711818449b26533f183c25cd1b7c4e3ba4bc8e10e2d935f919f3c58 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-aws-drivers-gpu-4.19.271-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 9bc5f84c7e2eaf145ddc48b6b173645c8823453fdc8895f6a4c114e8ee41fef4 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-aws-hmacgen-4.19.271-1.ph3.x86_64.rpm | size : 28K , sha256 : 23ed05a2de251f6e97e19e92075e7f717be2d71a7d19e415103d9a25dc3d39b2 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-aws-oprofile-4.19.271-1.ph3.x86_64.rpm | size : 44K , sha256 : 9afb86ff17e1631dc921385b2a64863f04986092786cc7e76a9226243c2ebbf4 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-aws-sound-4.19.271-1.ph3.x86_64.rpm | size : 260K , sha256 : 0b4218c153716af0583e8f8790414a0f3f91dd63c2d1d5873a12d03311998f44 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-devel-4.19.271-1.ph3.x86_64.rpm | size : 13M , sha256 : 3105f1163db38f4d0e44856c340ecd36476d7b06ad5564519e28f14ed5126cec , build time : Mon, 06 Feb 2023 18:41:46 UTC
  
linux-docs-4.19.271-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 90f108aecb91e56685c2f58d33540a9f049b5fda77c4ed47198d278e8a5aa28e , build time : Mon, 06 Feb 2023 18:41:46 UTC
  
linux-drivers-gpu-4.19.271-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 10a7892c5ad96e096c37d0d93edf16511202b6249c44247846a6015d0551f333 , build time : Mon, 06 Feb 2023 18:41:46 UTC
  
linux-drivers-intel-sgx-4.19.271-1.ph3.x86_64.rpm | size : 60K , sha256 : 53f2756fe89c5997d661305eb9d3f1a7c51cf479352a6bc150e889fd96577a4a , build time : Mon, 06 Feb 2023 18:41:46 UTC
  
linux-drivers-sound-4.19.271-1.ph3.x86_64.rpm | size : 568K , sha256 : 388a56675cad50fd000d7295fbdc194baafae287812b230d24ea47847cf86c84 , build time : Mon, 06 Feb 2023 18:41:46 UTC
  
linux-esx-4.19.271-1.ph3.x86_64.rpm | size : 11M , sha256 : 20cd7c1902e4b3e00e1fc806063d302b08420ecc5c59f7924fd5272517eb7b26 , build time : Mon, 06 Feb 2023 19:23:19 UTC
  
linux-esx-devel-4.19.271-1.ph3.x86_64.rpm | size : 13M , sha256 : b97a2b7a52bdb5e985f91b325292b2a870bb7d761c25429a591b1e9d91422a85 , build time : Mon, 06 Feb 2023 18:35:43 UTC
  
linux-esx-docs-4.19.271-1.ph3.x86_64.rpm | size : 8.3M , sha256 : eae305e28c0efa1cc4dff9b1a36f8246c47cba2ac8734ef33b73067b443dde19 , build time : Mon, 06 Feb 2023 18:35:43 UTC
  
linux-esx-hmacgen-4.19.271-1.ph3.x86_64.rpm | size : 48K , sha256 : 6c79082c7606ad69ea0138c5cad97ac272c21499504f4c31481f60195acdc98c , build time : Mon, 06 Feb 2023 18:35:43 UTC
  
linux-hmacgen-4.19.271-1.ph3.x86_64.rpm | size : 48K , sha256 : d64909b7c6bf21ea1bef03fb511ad07eb7c53fb5f1faa37ff519c18cd05a3722 , build time : Mon, 06 Feb 2023 18:41:46 UTC
  
linux-oprofile-4.19.271-1.ph3.x86_64.rpm | size : 64K , sha256 : 16480be71f61bdf73b51f010388d02fab9aa207200e5600b9a803436166e38e3 , build time : Mon, 06 Feb 2023 18:41:46 UTC
  
linux-python3-perf-4.19.271-1.ph3.x86_64.rpm | size : 172K , sha256 : 5215dae4e25612b2d385273da993dd4add22eec3fdb11c734ab5127c08b186cf , build time : Mon, 06 Feb 2023 18:41:46 UTC
  
linux-rt-4.19.271-1.ph3.x86_64.rpm | size : 21M , sha256 : b9fb90711572ca3ccc35b584e20d47117048cca68eab35de06cd471ae1a3ba0b , build time : Mon, 06 Feb 2023 19:27:31 UTC
  
linux-rt-devel-4.19.271-1.ph3.x86_64.rpm | size : 13M , sha256 : b7c682c13338e5109e208643afa3bc87a30870abb42c6b597e8465f3e8e1a0f6 , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-docs-4.19.271-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 070cea97d333b2c79be7f2ada3f82975d5b20fdeb34ca90c576c8b73b8360227 , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.271-1.ph3.x86_64.rpm | size : 216K , sha256 : 18d514b59b578272ad89f0757b5fe7a7f04251272e4fb82eb08b5238bcb83264 , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.271-1.ph3.x86_64.rpm | size : 220K , sha256 : 93b47fe637170786d6c3e444f45447b473e97c213fbb2a513ff9f602f06495cb , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.271-1.ph3.x86_64.rpm | size : 76K , sha256 : ecf04a3da0c66c450b6e74388c58eb1f9b6bd92ecd0e5e8312296dfa9df3ad90 , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.271-1.ph3.x86_64.rpm | size : 88K , sha256 : f83db8945fa09f30824846b45e751b6cb5eb06b656b25931ee9715d55fda58da , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.271-1.ph3.x86_64.rpm | size : 88K , sha256 : 60a798b2a1acdfe52caab381dd4d93d232b4a4c1959f5522a04f30fce63435bf , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.271-1.ph3.x86_64.rpm | size : 340K , sha256 : 0c54e7c787cea49e526dc78c5821fe54261c45f7b1c8c770731c84374cd86933 , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.271-1.ph3.x86_64.rpm | size : 368K , sha256 : c8d56500f63fc32851928c4c0c0e41668aef777fda65609e21a196fea7a4b76c , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.271-1.ph3.x86_64.rpm | size : 372K , sha256 : 2fa561a79392db0f41de9eb61ddb8f9e3c43bce6d1ae83be38ab5724e16972fc , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-secure-4.19.271-1.ph3.x86_64.rpm | size : 24M , sha256 : aa1c01ccf04553f0973f47fefca478451267f80859948d7f79413d916b8d5374 , build time : Mon, 06 Feb 2023 19:24:35 UTC
  
linux-secure-devel-4.19.271-1.ph3.x86_64.rpm | size : 13M , sha256 : 0e3ed899f6fa3d873ef753efe1d8ca4bddb2396bb1e1bf39432ecd6009b327f4 , build time : Mon, 06 Feb 2023 18:38:35 UTC
  
linux-secure-docs-4.19.271-1.ph3.x86_64.rpm | size : 8.2M , sha256 : d74791d33694eb7222419436c5ce2bf7f7e8d541e2fded97c489e9c39ddfc2a8 , build time : Mon, 06 Feb 2023 18:38:35 UTC
  
linux-secure-hmacgen-4.19.271-1.ph3.x86_64.rpm | size : 36K , sha256 : bfc05460753820d189d2e6235d17eaadb82eafc5e3f0e37952b2e9be8b3fee97 , build time : Mon, 06 Feb 2023 18:38:35 UTC
  
linux-secure-lkcm-4.19.271-1.ph3.x86_64.rpm | size : 36K , sha256 : 576682b19fa5a4a234ccbf21b474c891395985053b6dc7a07d78e50d10f66034 , build time : Mon, 06 Feb 2023 18:38:35 UTC
  
linux-tools-4.19.271-1.ph3.x86_64.rpm | size : 9.8M , sha256 : d1d27160092d04562c09724766f332370463ad0dbfdd1990b1586d1c79b07aec , build time : Mon, 06 Feb 2023 18:41:46 UTC
  
linux-rt-4.19.271-1.ph3.x86_64.rpm | size : 21M , sha256 : b9fb90711572ca3ccc35b584e20d47117048cca68eab35de06cd471ae1a3ba0b , build time : Mon, 06 Feb 2023 19:27:31 UTC
  
linux-rt-devel-4.19.271-1.ph3.x86_64.rpm | size : 13M , sha256 : b7c682c13338e5109e208643afa3bc87a30870abb42c6b597e8465f3e8e1a0f6 , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-docs-4.19.271-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 070cea97d333b2c79be7f2ada3f82975d5b20fdeb34ca90c576c8b73b8360227 , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.271-1.ph3.x86_64.rpm | size : 216K , sha256 : 18d514b59b578272ad89f0757b5fe7a7f04251272e4fb82eb08b5238bcb83264 , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.271-1.ph3.x86_64.rpm | size : 220K , sha256 : 93b47fe637170786d6c3e444f45447b473e97c213fbb2a513ff9f602f06495cb , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.271-1.ph3.x86_64.rpm | size : 76K , sha256 : ecf04a3da0c66c450b6e74388c58eb1f9b6bd92ecd0e5e8312296dfa9df3ad90 , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.271-1.ph3.x86_64.rpm | size : 88K , sha256 : f83db8945fa09f30824846b45e751b6cb5eb06b656b25931ee9715d55fda58da , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.271-1.ph3.x86_64.rpm | size : 88K , sha256 : 60a798b2a1acdfe52caab381dd4d93d232b4a4c1959f5522a04f30fce63435bf , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.271-1.ph3.x86_64.rpm | size : 340K , sha256 : 0c54e7c787cea49e526dc78c5821fe54261c45f7b1c8c770731c84374cd86933 , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.271-1.ph3.x86_64.rpm | size : 368K , sha256 : c8d56500f63fc32851928c4c0c0e41668aef777fda65609e21a196fea7a4b76c , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.271-1.ph3.x86_64.rpm | size : 372K , sha256 : 2fa561a79392db0f41de9eb61ddb8f9e3c43bce6d1ae83be38ab5724e16972fc , build time : Mon, 06 Feb 2023 18:40:32 UTC
  
linux-esx-4.19.271-1.ph3.x86_64.rpm | size : 11M , sha256 : 20cd7c1902e4b3e00e1fc806063d302b08420ecc5c59f7924fd5272517eb7b26 , build time : Mon, 06 Feb 2023 19:23:19 UTC
  
linux-esx-devel-4.19.271-1.ph3.x86_64.rpm | size : 13M , sha256 : b97a2b7a52bdb5e985f91b325292b2a870bb7d761c25429a591b1e9d91422a85 , build time : Mon, 06 Feb 2023 18:35:43 UTC
  
linux-esx-docs-4.19.271-1.ph3.x86_64.rpm | size : 8.3M , sha256 : eae305e28c0efa1cc4dff9b1a36f8246c47cba2ac8734ef33b73067b443dde19 , build time : Mon, 06 Feb 2023 18:35:43 UTC
  
linux-esx-hmacgen-4.19.271-1.ph3.x86_64.rpm | size : 48K , sha256 : 6c79082c7606ad69ea0138c5cad97ac272c21499504f4c31481f60195acdc98c , build time : Mon, 06 Feb 2023 18:35:43 UTC
  
linux-secure-4.19.271-1.ph3.x86_64.rpm | size : 24M , sha256 : aa1c01ccf04553f0973f47fefca478451267f80859948d7f79413d916b8d5374 , build time : Mon, 06 Feb 2023 19:24:35 UTC
  
linux-secure-devel-4.19.271-1.ph3.x86_64.rpm | size : 13M , sha256 : 0e3ed899f6fa3d873ef753efe1d8ca4bddb2396bb1e1bf39432ecd6009b327f4 , build time : Mon, 06 Feb 2023 18:38:35 UTC
  
linux-secure-docs-4.19.271-1.ph3.x86_64.rpm | size : 8.2M , sha256 : d74791d33694eb7222419436c5ce2bf7f7e8d541e2fded97c489e9c39ddfc2a8 , build time : Mon, 06 Feb 2023 18:38:35 UTC
  
linux-secure-hmacgen-4.19.271-1.ph3.x86_64.rpm | size : 36K , sha256 : bfc05460753820d189d2e6235d17eaadb82eafc5e3f0e37952b2e9be8b3fee97 , build time : Mon, 06 Feb 2023 18:38:35 UTC
  
linux-secure-lkcm-4.19.271-1.ph3.x86_64.rpm | size : 36K , sha256 : 576682b19fa5a4a234ccbf21b474c891395985053b6dc7a07d78e50d10f66034 , build time : Mon, 06 Feb 2023 18:38:35 UTC
  
linux-aws-4.19.271-1.ph3.x86_64.rpm | size : 17M , sha256 : 91c00f37ce7bab504d070010157cfcf5a61675ce03ffde023f1ed246b031cc68 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-aws-devel-4.19.271-1.ph3.x86_64.rpm | size : 17M , sha256 : ebdb9ec54ed15af60efc733db9a46cf54a7648d3889d35ea7e3f0bfef7f2ba50 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-aws-docs-4.19.271-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 46b925366711818449b26533f183c25cd1b7c4e3ba4bc8e10e2d935f919f3c58 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-aws-drivers-gpu-4.19.271-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 9bc5f84c7e2eaf145ddc48b6b173645c8823453fdc8895f6a4c114e8ee41fef4 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-aws-hmacgen-4.19.271-1.ph3.x86_64.rpm | size : 28K , sha256 : 23ed05a2de251f6e97e19e92075e7f717be2d71a7d19e415103d9a25dc3d39b2 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-aws-oprofile-4.19.271-1.ph3.x86_64.rpm | size : 44K , sha256 : 9afb86ff17e1631dc921385b2a64863f04986092786cc7e76a9226243c2ebbf4 , build time : Mon, 06 Feb 2023 18:38:49 UTC
  
linux-aws-sound-4.19.271-1.ph3.x86_64.rpm | size : 260K , sha256 : 0b4218c153716af0583e8f8790414a0f3f91dd63c2d1d5873a12d03311998f44 , build time : Mon, 06 Feb 2023 18:38:49 UTC
