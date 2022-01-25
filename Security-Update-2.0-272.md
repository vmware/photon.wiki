



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0272
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2020-08-13
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'etcd', 'linux-esx', 'linux', 'httpd'] packages of Photon OS have been 
released.
## Affected Packages

### Critical
  
httpd - ['[CVE-2020-11984](https://nvd.nist.gov/vuln/detail/CVE-2020-11984)']

### Important
  
etcd - ['[CVE-2020-15113](https://nvd.nist.gov/vuln/detail/CVE-2020-15113)', 
'[CVE-2020-15114](https://nvd.nist.gov/vuln/detail/CVE-2020-15114)', 
'[CVE-2020-15115](https://nvd.nist.gov/vuln/detail/CVE-2020-15115)']
  
httpd - ['[CVE-2020-11993](https://nvd.nist.gov/vuln/detail/CVE-2020-11993)', 
'[CVE-2020-9490](https://nvd.nist.gov/vuln/detail/CVE-2020-9490)']

### Moderate
  
etcd - ['[CVE-2020-15106](https://nvd.nist.gov/vuln/detail/CVE-2020-15106)', 
'[CVE-2020-15136](https://nvd.nist.gov/vuln/detail/CVE-2020-15136)', 
'[CVE-2020-15112](https://nvd.nist.gov/vuln/detail/CVE-2020-15112)']

### Low
  
linux-aws - ['[CVE-2020-16166](https://nvd.nist.gov/vuln/detail/CVE-2020-16166)']
  
linux-secure - ['[CVE-2020-16166](https://nvd.nist.gov/vuln/detail/CVE-2020-16166)']
  
linux-esx - ['[CVE-2020-16166](https://nvd.nist.gov/vuln/detail/CVE-2020-16166)']
  
linux - ['[CVE-2020-16166](https://nvd.nist.gov/vuln/detail/CVE-2020-16166)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-drivers-gpu-4.9.228-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b4d8f6e69b12c85b87c9aeedb9efed27c6214302a274035adc02cf900f9665f2 , build time : Thu, 13 Aug 2020 04:21:39 UTC
  
linux-aws-sound-4.9.228-3.ph2.x86_64.rpm | size : 268K , sha256 : 
bca6b75894e48e459f52aa946058cceed32e79de9039d4a189833d109a7afbd0 , build time : Thu, 13 Aug 2020 04:21:39 UTC
  
linux-aws-devel-4.9.228-3.ph2.x86_64.rpm | size : 11M , sha256 : 
48f818471949287250b6f652d5065b59d9305e0604af31f0e9d7dbdcfd9fec16 , build time : Thu, 13 Aug 2020 04:21:39 UTC
  
linux-aws-docs-4.9.228-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c3efb1e8dfe91676ce624d1792971652f46da16d3c5f9fed7d2e429ee99599a9 , build time : Thu, 13 Aug 2020 04:21:39 UTC
  
linux-aws-4.9.228-3.ph2.x86_64.rpm | size : 17M , sha256 : 
dca05f976b94915f3c1daa595d0177ca64abd60a8e85522a78ea07cbe17efdb5 , build time : Thu, 13 Aug 2020 04:21:39 UTC
  
linux-aws-oprofile-4.9.228-3.ph2.x86_64.rpm | size : 40K , sha256 : 
571388945f06198e5c47fbd572d26d03aa8d7a005312a39f566a2ef60bd7fe28 , build time : Thu, 13 Aug 2020 04:21:39 UTC
  
linux-secure-docs-4.9.228-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3f60778bd330f2781d336aea9addbfa2c031959bac514977ea13ab7e721d5a07 , build time : Thu, 13 Aug 2020 04:12:17 UTC
  
linux-secure-lkcm-4.9.228-3.ph2.x86_64.rpm | size : 28K , sha256 : 
2a04007780c31945df54012d5479141ddff487d1f72810dccc57f774ac6357ba , build time : Thu, 13 Aug 2020 04:12:17 UTC
  
linux-secure-4.9.228-3.ph2.x86_64.rpm | size : 22M , sha256 : 
ae27a8594d490234196b37f422f8c44862950686ce121cd469400c2b1b5b139c , build time : Thu, 13 Aug 2020 05:23:02 UTC
  
linux-secure-devel-4.9.228-3.ph2.x86_64.rpm | size : 11M , sha256 : 
94ab07f49b2b61434c768e35d9b4cfd4824521180586c9d391ad1b84311109e3 , build time : Thu, 13 Aug 2020 04:12:17 UTC
  
etcd-3.3.23-1.ph2.x86_64.rpm | size : 15M , sha256 : b141ab4b2dc298ab2aa6a9cf05e8a34d27f3f89609116f0b2f35092cdf6e47dd , 
build time : Thu, 13 Aug 2020 03:02:43 UTC
  
etcd-3.3.23-1.ph2.x86_64.rpm | size : 15M , sha256 : b141ab4b2dc298ab2aa6a9cf05e8a34d27f3f89609116f0b2f35092cdf6e47dd , 
build time : Thu, 13 Aug 2020 03:02:43 UTC
  
linux-esx-devel-4.9.228-3.ph2.x86_64.rpm | size : 11M , sha256 : 
2fd0d95864d11ce617c7a37d2622c4943240a57e5ad7f168f92cb0abdcc5613f , build time : Thu, 13 Aug 2020 03:13:53 UTC
  
linux-esx-docs-4.9.228-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
67a99d37616ccb45ba0dc1c4b46c92151a5043be88b2320053f75e072809d6a9 , build time : Thu, 13 Aug 2020 03:13:53 UTC
  
linux-esx-4.9.228-3.ph2.x86_64.rpm | size : 8.9M , sha256 : 
8e8a48890dce76c0d5bcf9dbb980969a7a5aba49c0374487fa5c3a7f413de26d , build time : Thu, 13 Aug 2020 05:23:33 UTC
  
linux-aws-drivers-gpu-4.9.228-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 
b4d8f6e69b12c85b87c9aeedb9efed27c6214302a274035adc02cf900f9665f2 , build time : Thu, 13 Aug 2020 04:21:39 UTC
  
linux-docs-4.9.228-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
576a8fc76a1d50be7d050c395032588d593f16415af84a2563159d4eb06ccc81 , build time : Thu, 13 Aug 2020 04:22:23 UTC
  
linux-tools-4.9.228-3.ph2.x86_64.rpm | size : 8.3M , sha256 : 
276268b9e4fe28b53c21f9e47c417b5c4131e42178da71ba5e482ac95f2bfecd , build time : Thu, 13 Aug 2020 04:22:23 UTC
  
linux-sound-4.9.228-3.ph2.x86_64.rpm | size : 272K , sha256 : 
4f73704bea64b2099f2c141625e4c9e400eb0c325b4f4d31472dba8be6a302d1 , build time : Thu, 13 Aug 2020 04:22:23 UTC
  
linux-esx-docs-4.9.228-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
67a99d37616ccb45ba0dc1c4b46c92151a5043be88b2320053f75e072809d6a9 , build time : Thu, 13 Aug 2020 03:13:53 UTC
  
linux-esx-devel-4.9.228-3.ph2.x86_64.rpm | size : 11M , sha256 : 
2fd0d95864d11ce617c7a37d2622c4943240a57e5ad7f168f92cb0abdcc5613f , build time : Thu, 13 Aug 2020 03:13:53 UTC
  
linux-aws-sound-4.9.228-3.ph2.x86_64.rpm | size : 268K , sha256 : 
bca6b75894e48e459f52aa946058cceed32e79de9039d4a189833d109a7afbd0 , build time : Thu, 13 Aug 2020 04:21:39 UTC
  
linux-secure-lkcm-4.9.228-3.ph2.x86_64.rpm | size : 28K , sha256 : 
2a04007780c31945df54012d5479141ddff487d1f72810dccc57f774ac6357ba , build time : Thu, 13 Aug 2020 04:12:17 UTC
  
linux-esx-4.9.228-3.ph2.x86_64.rpm | size : 8.9M , sha256 : 
8e8a48890dce76c0d5bcf9dbb980969a7a5aba49c0374487fa5c3a7f413de26d , build time : Thu, 13 Aug 2020 05:23:33 UTC
  
linux-4.9.228-3.ph2.x86_64.rpm | size : 20M , sha256 : 5216e8e6f9ca03757c82058b89a7abcca44c2a9521daaf6c5da852daca176103 
, build time : Thu, 13 Aug 2020 05:24:12 UTC
  
linux-aws-devel-4.9.228-3.ph2.x86_64.rpm | size : 11M , sha256 : 
48f818471949287250b6f652d5065b59d9305e0604af31f0e9d7dbdcfd9fec16 , build time : Thu, 13 Aug 2020 04:21:39 UTC
  
linux-oprofile-4.9.228-3.ph2.x86_64.rpm | size : 52K , sha256 : 
ea5d526f2f133e0de0bb06213b5009384da7ad774182e572d9df100a823190f6 , build time : Thu, 13 Aug 2020 04:22:23 UTC
  
linux-aws-4.9.228-3.ph2.x86_64.rpm | size : 17M , sha256 : 
dca05f976b94915f3c1daa595d0177ca64abd60a8e85522a78ea07cbe17efdb5 , build time : Thu, 13 Aug 2020 04:21:39 UTC
  
linux-aws-oprofile-4.9.228-3.ph2.x86_64.rpm | size : 40K , sha256 : 
571388945f06198e5c47fbd572d26d03aa8d7a005312a39f566a2ef60bd7fe28 , build time : Thu, 13 Aug 2020 04:21:39 UTC
  
linux-drivers-gpu-4.9.228-3.ph2.x86_64.rpm | size : 1.5M , sha256 : 
95047394cf90fadddad6f89197c662417dbfaa387630e5c770943d6ed635e80d , build time : Thu, 13 Aug 2020 04:22:23 UTC
  
linux-secure-docs-4.9.228-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3f60778bd330f2781d336aea9addbfa2c031959bac514977ea13ab7e721d5a07 , build time : Thu, 13 Aug 2020 04:12:17 UTC
  
linux-devel-4.9.228-3.ph2.x86_64.rpm | size : 11M , sha256 : 
19ced9da958bf08a4612b647c1aa844a1af66a9f1bed49440785ed5a35082d7b , build time : Thu, 13 Aug 2020 04:22:23 UTC
  
linux-secure-4.9.228-3.ph2.x86_64.rpm | size : 22M , sha256 : 
ae27a8594d490234196b37f422f8c44862950686ce121cd469400c2b1b5b139c , build time : Thu, 13 Aug 2020 05:23:02 UTC
  
linux-secure-devel-4.9.228-3.ph2.x86_64.rpm | size : 11M , sha256 : 
94ab07f49b2b61434c768e35d9b4cfd4824521180586c9d391ad1b84311109e3 , build time : Thu, 13 Aug 2020 04:12:17 UTC
  
linux-aws-docs-4.9.228-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c3efb1e8dfe91676ce624d1792971652f46da16d3c5f9fed7d2e429ee99599a9 , build time : Thu, 13 Aug 2020 04:21:39 UTC
  
httpd-devel-2.4.46-1.ph2.x86_64.rpm | size : 196K , sha256 : 
6d135038210c621cecc78231753135671e0f9f10c27809e07f7e73b13e4879d6 , build time : Thu, 13 Aug 2020 03:40:39 UTC
  
httpd-docs-2.4.46-1.ph2.x86_64.rpm | size : 5.4M , sha256 : 
2ee4dfc13dc5b99d67fc35d43c140960221b4ece9aa1e936ff6f7a0990621d85 , build time : Thu, 13 Aug 2020 03:40:39 UTC
  
httpd-2.4.46-1.ph2.x86_64.rpm | size : 1.9M , sha256 : dc5100e6b15f51fcd7dc53a010e7bdf41f8a661bc6a1b93435b45f308582bbd8 
, build time : Thu, 13 Aug 2020 03:40:39 UTC
  
httpd-tools-2.4.46-1.ph2.x86_64.rpm | size : 20K , sha256 : 
a42b315f8cc6896d4456479b7b64f468148392de194e84358a0bd2a5efd2f05d , build time : Thu, 13 Aug 2020 03:40:39 UTC
  
httpd-devel-2.4.46-1.ph2.x86_64.rpm | size : 196K , sha256 : 
6d135038210c621cecc78231753135671e0f9f10c27809e07f7e73b13e4879d6 , build time : Thu, 13 Aug 2020 03:40:39 UTC
  
httpd-docs-2.4.46-1.ph2.x86_64.rpm | size : 5.4M , sha256 : 
2ee4dfc13dc5b99d67fc35d43c140960221b4ece9aa1e936ff6f7a0990621d85 , build time : Thu, 13 Aug 2020 03:40:39 UTC
  
httpd-2.4.46-1.ph2.x86_64.rpm | size : 1.9M , sha256 : dc5100e6b15f51fcd7dc53a010e7bdf41f8a661bc6a1b93435b45f308582bbd8 
, build time : Thu, 13 Aug 2020 03:40:39 UTC
  
httpd-tools-2.4.46-1.ph2.x86_64.rpm | size : 20K , sha256 : 
a42b315f8cc6896d4456479b7b64f468148392de194e84358a0bd2a5efd2f05d , build time : Thu, 13 Aug 2020 03:40:39 UTC
