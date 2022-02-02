



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-0429
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-01-10
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-secure', 'linux-esx', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2018-25020](https://nvd.nist.gov/vuln/detail/CVE-2018-25020)', 
'[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']
  
linux-secure - ['[CVE-2018-25020](https://nvd.nist.gov/vuln/detail/CVE-2018-25020)', 
'[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']
  
linux-esx - ['[CVE-2018-25020](https://nvd.nist.gov/vuln/detail/CVE-2018-25020)', 
'[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']
  
linux-aws - ['[CVE-2018-25020](https://nvd.nist.gov/vuln/detail/CVE-2018-25020)', 
'[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']

### Moderate
  
linux - ['[CVE-2022-23222](https://nvd.nist.gov/vuln/detail/CVE-2022-23222)', 
'[CVE-2021-4155](https://nvd.nist.gov/vuln/detail/CVE-2021-4155)', 
'[CVE-2021-4204](https://nvd.nist.gov/vuln/detail/CVE-2021-4204)', 
'[CVE-2021-4002](https://nvd.nist.gov/vuln/detail/CVE-2021-4002)']
  
linux-secure - ['[CVE-2022-23222](https://nvd.nist.gov/vuln/detail/CVE-2022-23222)', 
'[CVE-2021-4155](https://nvd.nist.gov/vuln/detail/CVE-2021-4155)', 
'[CVE-2021-4204](https://nvd.nist.gov/vuln/detail/CVE-2021-4204)', 
'[CVE-2021-4002](https://nvd.nist.gov/vuln/detail/CVE-2021-4002)']
  
linux-esx - ['[CVE-2022-23222](https://nvd.nist.gov/vuln/detail/CVE-2022-23222)', 
'[CVE-2021-4155](https://nvd.nist.gov/vuln/detail/CVE-2021-4155)', 
'[CVE-2021-4204](https://nvd.nist.gov/vuln/detail/CVE-2021-4204)', 
'[CVE-2021-4002](https://nvd.nist.gov/vuln/detail/CVE-2021-4002)']
  
linux-aws - ['[CVE-2022-23222](https://nvd.nist.gov/vuln/detail/CVE-2022-23222)', 
'[CVE-2021-4155](https://nvd.nist.gov/vuln/detail/CVE-2021-4155)', 
'[CVE-2021-4204](https://nvd.nist.gov/vuln/detail/CVE-2021-4204)', 
'[CVE-2021-4002](https://nvd.nist.gov/vuln/detail/CVE-2021-4002)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-devel-4.9.296-2.ph2.x86_64.rpm | size : 12M , sha256 : 
472618ba4c8a9d04f7ca5a48030b177a9ef9965a93650cb404c58089824c99b2 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-devel-4.9.296-2.ph2.x86_64.rpm | size : 12M , sha256 : 
f4c3c7326a9b69541ceae9d4bb3e32418984d04babb243359fa48d930ff09ab9 , build time : Mon, 17 Jan 2022 03:29:50 UTC
  
linux-oprofile-4.9.296-2.ph2.x86_64.rpm | size : 52K , sha256 : 
763ff6a1f5c49e83c1bbf11917bed78c4eec92742d22dae848971f40b708e3a6 , build time : Mon, 17 Jan 2022 03:29:50 UTC
  
linux-aws-sound-4.9.296-2.ph2.x86_64.rpm | size : 248K , sha256 : 
74d8c98d06d639bd7881d04aabefe7203fac60596fb3f24eac4adc787ca63ce7 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-esx-4.9.296-2.ph2.x86_64.rpm | size : 8.5M , sha256 : 
18a8a3539d4b44720c8268c9316376efd0b7f2aafd40ba35f54cf05d9158e076 , build time : Mon, 17 Jan 2022 04:05:56 UTC
  
linux-4.9.296-2.ph2.x86_64.rpm | size : 19M , sha256 : ccc513c0b055a55f2e41c8b5e7bcec19f7748ea59bdc0a90f39f5c69171e2e0b 
, build time : Mon, 17 Jan 2022 04:06:51 UTC
  
linux-secure-4.9.296-2.ph2.x86_64.rpm | size : 22M , sha256 : 
4906d2c60802bef12e4cd14be88e0ac4f3506fa2bc3d34263de001e7594ce484 , build time : Mon, 17 Jan 2022 04:05:36 UTC
  
linux-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
b1446ca741fff51845899c2c7a499cdeea82cc0a2d06a6d3759fa625a79b9a61 , build time : Mon, 17 Jan 2022 03:29:50 UTC
  
linux-tools-4.9.296-2.ph2.x86_64.rpm | size : 8.4M , sha256 : 
7a17aa51aafcc292230f8f5c18d922ac73ecefbe82b9a1c97a2bc281e66769ff , build time : Mon, 17 Jan 2022 03:29:50 UTC
  
linux-aws-oprofile-4.9.296-2.ph2.x86_64.rpm | size : 40K , sha256 : 
c4e2a67cc5811945fc7d4825004d67624ccfa0b17168e3a97abaecbce1d784e6 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-secure-devel-4.9.296-2.ph2.x86_64.rpm | size : 12M , sha256 : 
432f7a592a7aef2f7ee9b202fbc68fb351de7905d5fdd7ea22a5c0c82e9853b9 , build time : Mon, 17 Jan 2022 03:27:10 UTC
  
linux-secure-lkcm-4.9.296-2.ph2.x86_64.rpm | size : 32K , sha256 : 
d7df42b72d4796034add332d8a35fa902c416cd47db76949a6f08281e6945b93 , build time : Mon, 17 Jan 2022 03:27:10 UTC
  
linux-aws-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
48c59ea8b8eb9ffedcb3b2396f599f7548d63de0551d752e9051cc585b7c75f6 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-drivers-gpu-4.9.296-2.ph2.x86_64.rpm | size : 1.4M , sha256 : 
f833e93632ad2ef04506c7897df16b8919049b227c8420a9c89a757b59762390 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-sound-4.9.296-2.ph2.x86_64.rpm | size : 256K , sha256 : 
89e6be2b12aa0f8f268794324c1e0fec6a8a8faaec40fd9eff81266e71d5b54c , build time : Mon, 17 Jan 2022 03:29:50 UTC
  
linux-secure-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.5M , sha256 : 
fda4f62402ee6841f4a5e38085ed6746d20e63b65dd8723e726852ddb478dea5 , build time : Mon, 17 Jan 2022 03:27:10 UTC
  
linux-aws-4.9.296-2.ph2.x86_64.rpm | size : 16M , sha256 : 
8d6efe5dc54bdb8ddc872e9e983e6e30dbcd7e1a1429e090bf46204c81571887 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-drivers-gpu-4.9.296-2.ph2.x86_64.rpm | size : 1.4M , sha256 : 
db29c8d60ea57be1c82a9b4d10657fc8d9ceb56a8352739fe53a0d312a8989e5 , build time : Mon, 17 Jan 2022 03:29:50 UTC
  
linux-esx-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
14d41eb2c8976aca8427a6757d3db56e7358175f73d5b6d23938ab04669804d0 , build time : Mon, 17 Jan 2022 03:24:51 UTC
  
linux-esx-devel-4.9.296-2.ph2.x86_64.rpm | size : 11M , sha256 : 
8e9de85d59cc6b79ba38737d895855f03a212924b8d95268ee48a83807a31977 , build time : Mon, 17 Jan 2022 03:24:51 UTC
  
linux-aws-devel-4.9.296-2.ph2.x86_64.rpm | size : 12M , sha256 : 
472618ba4c8a9d04f7ca5a48030b177a9ef9965a93650cb404c58089824c99b2 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-devel-4.9.296-2.ph2.x86_64.rpm | size : 12M , sha256 : 
f4c3c7326a9b69541ceae9d4bb3e32418984d04babb243359fa48d930ff09ab9 , build time : Mon, 17 Jan 2022 03:29:50 UTC
  
linux-oprofile-4.9.296-2.ph2.x86_64.rpm | size : 52K , sha256 : 
763ff6a1f5c49e83c1bbf11917bed78c4eec92742d22dae848971f40b708e3a6 , build time : Mon, 17 Jan 2022 03:29:50 UTC
  
linux-aws-sound-4.9.296-2.ph2.x86_64.rpm | size : 248K , sha256 : 
74d8c98d06d639bd7881d04aabefe7203fac60596fb3f24eac4adc787ca63ce7 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-esx-4.9.296-2.ph2.x86_64.rpm | size : 8.5M , sha256 : 
18a8a3539d4b44720c8268c9316376efd0b7f2aafd40ba35f54cf05d9158e076 , build time : Mon, 17 Jan 2022 04:05:56 UTC
  
linux-4.9.296-2.ph2.x86_64.rpm | size : 19M , sha256 : ccc513c0b055a55f2e41c8b5e7bcec19f7748ea59bdc0a90f39f5c69171e2e0b 
, build time : Mon, 17 Jan 2022 04:06:51 UTC
  
linux-secure-4.9.296-2.ph2.x86_64.rpm | size : 22M , sha256 : 
4906d2c60802bef12e4cd14be88e0ac4f3506fa2bc3d34263de001e7594ce484 , build time : Mon, 17 Jan 2022 04:05:36 UTC
  
linux-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
b1446ca741fff51845899c2c7a499cdeea82cc0a2d06a6d3759fa625a79b9a61 , build time : Mon, 17 Jan 2022 03:29:50 UTC
  
linux-tools-4.9.296-2.ph2.x86_64.rpm | size : 8.4M , sha256 : 
7a17aa51aafcc292230f8f5c18d922ac73ecefbe82b9a1c97a2bc281e66769ff , build time : Mon, 17 Jan 2022 03:29:50 UTC
  
linux-aws-oprofile-4.9.296-2.ph2.x86_64.rpm | size : 40K , sha256 : 
c4e2a67cc5811945fc7d4825004d67624ccfa0b17168e3a97abaecbce1d784e6 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-secure-devel-4.9.296-2.ph2.x86_64.rpm | size : 12M , sha256 : 
432f7a592a7aef2f7ee9b202fbc68fb351de7905d5fdd7ea22a5c0c82e9853b9 , build time : Mon, 17 Jan 2022 03:27:10 UTC
  
linux-secure-lkcm-4.9.296-2.ph2.x86_64.rpm | size : 32K , sha256 : 
d7df42b72d4796034add332d8a35fa902c416cd47db76949a6f08281e6945b93 , build time : Mon, 17 Jan 2022 03:27:10 UTC
  
linux-aws-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
48c59ea8b8eb9ffedcb3b2396f599f7548d63de0551d752e9051cc585b7c75f6 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-drivers-gpu-4.9.296-2.ph2.x86_64.rpm | size : 1.4M , sha256 : 
f833e93632ad2ef04506c7897df16b8919049b227c8420a9c89a757b59762390 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-sound-4.9.296-2.ph2.x86_64.rpm | size : 256K , sha256 : 
89e6be2b12aa0f8f268794324c1e0fec6a8a8faaec40fd9eff81266e71d5b54c , build time : Mon, 17 Jan 2022 03:29:50 UTC
  
linux-secure-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.5M , sha256 : 
fda4f62402ee6841f4a5e38085ed6746d20e63b65dd8723e726852ddb478dea5 , build time : Mon, 17 Jan 2022 03:27:10 UTC
  
linux-aws-4.9.296-2.ph2.x86_64.rpm | size : 16M , sha256 : 
8d6efe5dc54bdb8ddc872e9e983e6e30dbcd7e1a1429e090bf46204c81571887 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-drivers-gpu-4.9.296-2.ph2.x86_64.rpm | size : 1.4M , sha256 : 
db29c8d60ea57be1c82a9b4d10657fc8d9ceb56a8352739fe53a0d312a8989e5 , build time : Mon, 17 Jan 2022 03:29:50 UTC
  
linux-esx-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
14d41eb2c8976aca8427a6757d3db56e7358175f73d5b6d23938ab04669804d0 , build time : Mon, 17 Jan 2022 03:24:51 UTC
  
linux-esx-devel-4.9.296-2.ph2.x86_64.rpm | size : 11M , sha256 : 
8e9de85d59cc6b79ba38737d895855f03a212924b8d95268ee48a83807a31977 , build time : Mon, 17 Jan 2022 03:24:51 UTC
  
linux-secure-lkcm-4.9.296-2.ph2.x86_64.rpm | size : 32K , sha256 : 
d7df42b72d4796034add332d8a35fa902c416cd47db76949a6f08281e6945b93 , build time : Mon, 17 Jan 2022 03:27:10 UTC
  
linux-secure-4.9.296-2.ph2.x86_64.rpm | size : 22M , sha256 : 
4906d2c60802bef12e4cd14be88e0ac4f3506fa2bc3d34263de001e7594ce484 , build time : Mon, 17 Jan 2022 04:05:36 UTC
  
linux-secure-devel-4.9.296-2.ph2.x86_64.rpm | size : 12M , sha256 : 
432f7a592a7aef2f7ee9b202fbc68fb351de7905d5fdd7ea22a5c0c82e9853b9 , build time : Mon, 17 Jan 2022 03:27:10 UTC
  
linux-secure-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.5M , sha256 : 
fda4f62402ee6841f4a5e38085ed6746d20e63b65dd8723e726852ddb478dea5 , build time : Mon, 17 Jan 2022 03:27:10 UTC
  
linux-secure-lkcm-4.9.296-2.ph2.x86_64.rpm | size : 32K , sha256 : 
d7df42b72d4796034add332d8a35fa902c416cd47db76949a6f08281e6945b93 , build time : Mon, 17 Jan 2022 03:27:10 UTC
  
linux-secure-4.9.296-2.ph2.x86_64.rpm | size : 22M , sha256 : 
4906d2c60802bef12e4cd14be88e0ac4f3506fa2bc3d34263de001e7594ce484 , build time : Mon, 17 Jan 2022 04:05:36 UTC
  
linux-secure-devel-4.9.296-2.ph2.x86_64.rpm | size : 12M , sha256 : 
432f7a592a7aef2f7ee9b202fbc68fb351de7905d5fdd7ea22a5c0c82e9853b9 , build time : Mon, 17 Jan 2022 03:27:10 UTC
  
linux-secure-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.5M , sha256 : 
fda4f62402ee6841f4a5e38085ed6746d20e63b65dd8723e726852ddb478dea5 , build time : Mon, 17 Jan 2022 03:27:10 UTC
  
linux-esx-4.9.296-2.ph2.x86_64.rpm | size : 8.5M , sha256 : 
18a8a3539d4b44720c8268c9316376efd0b7f2aafd40ba35f54cf05d9158e076 , build time : Mon, 17 Jan 2022 04:05:56 UTC
  
linux-esx-devel-4.9.296-2.ph2.x86_64.rpm | size : 11M , sha256 : 
8e9de85d59cc6b79ba38737d895855f03a212924b8d95268ee48a83807a31977 , build time : Mon, 17 Jan 2022 03:24:51 UTC
  
linux-esx-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
14d41eb2c8976aca8427a6757d3db56e7358175f73d5b6d23938ab04669804d0 , build time : Mon, 17 Jan 2022 03:24:51 UTC
  
linux-esx-4.9.296-2.ph2.x86_64.rpm | size : 8.5M , sha256 : 
18a8a3539d4b44720c8268c9316376efd0b7f2aafd40ba35f54cf05d9158e076 , build time : Mon, 17 Jan 2022 04:05:56 UTC
  
linux-esx-devel-4.9.296-2.ph2.x86_64.rpm | size : 11M , sha256 : 
8e9de85d59cc6b79ba38737d895855f03a212924b8d95268ee48a83807a31977 , build time : Mon, 17 Jan 2022 03:24:51 UTC
  
linux-esx-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
14d41eb2c8976aca8427a6757d3db56e7358175f73d5b6d23938ab04669804d0 , build time : Mon, 17 Jan 2022 03:24:51 UTC
  
linux-aws-sound-4.9.296-2.ph2.x86_64.rpm | size : 248K , sha256 : 
74d8c98d06d639bd7881d04aabefe7203fac60596fb3f24eac4adc787ca63ce7 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-4.9.296-2.ph2.x86_64.rpm | size : 16M , sha256 : 
8d6efe5dc54bdb8ddc872e9e983e6e30dbcd7e1a1429e090bf46204c81571887 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-devel-4.9.296-2.ph2.x86_64.rpm | size : 12M , sha256 : 
472618ba4c8a9d04f7ca5a48030b177a9ef9965a93650cb404c58089824c99b2 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
48c59ea8b8eb9ffedcb3b2396f599f7548d63de0551d752e9051cc585b7c75f6 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-drivers-gpu-4.9.296-2.ph2.x86_64.rpm | size : 1.4M , sha256 : 
f833e93632ad2ef04506c7897df16b8919049b227c8420a9c89a757b59762390 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-oprofile-4.9.296-2.ph2.x86_64.rpm | size : 40K , sha256 : 
c4e2a67cc5811945fc7d4825004d67624ccfa0b17168e3a97abaecbce1d784e6 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-sound-4.9.296-2.ph2.x86_64.rpm | size : 248K , sha256 : 
74d8c98d06d639bd7881d04aabefe7203fac60596fb3f24eac4adc787ca63ce7 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-4.9.296-2.ph2.x86_64.rpm | size : 16M , sha256 : 
8d6efe5dc54bdb8ddc872e9e983e6e30dbcd7e1a1429e090bf46204c81571887 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-devel-4.9.296-2.ph2.x86_64.rpm | size : 12M , sha256 : 
472618ba4c8a9d04f7ca5a48030b177a9ef9965a93650cb404c58089824c99b2 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-docs-4.9.296-2.ph2.x86_64.rpm | size : 7.4M , sha256 : 
48c59ea8b8eb9ffedcb3b2396f599f7548d63de0551d752e9051cc585b7c75f6 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-drivers-gpu-4.9.296-2.ph2.x86_64.rpm | size : 1.4M , sha256 : 
f833e93632ad2ef04506c7897df16b8919049b227c8420a9c89a757b59762390 , build time : Mon, 17 Jan 2022 03:28:04 UTC
  
linux-aws-oprofile-4.9.296-2.ph2.x86_64.rpm | size : 40K , sha256 : 
c4e2a67cc5811945fc7d4825004d67624ccfa0b17168e3a97abaecbce1d784e6 , build time : Mon, 17 Jan 2022 03:28:04 UTC
