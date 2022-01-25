



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0302
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-09-19
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)', 
'[CVE-2021-22543](https://nvd.nist.gov/vuln/detail/CVE-2021-22543)']
  
linux-esx - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)', 
'[CVE-2021-22543](https://nvd.nist.gov/vuln/detail/CVE-2021-22543)']
  
linux - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)', 
'[CVE-2021-22543](https://nvd.nist.gov/vuln/detail/CVE-2021-22543)', 
'[CVE-2021-42008](https://nvd.nist.gov/vuln/detail/CVE-2021-42008)']
  
linux-secure - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)', 
'[CVE-2021-22543](https://nvd.nist.gov/vuln/detail/CVE-2021-22543)']
  
linux-aws - ['[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)', 
'[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)', 
'[CVE-2021-22543](https://nvd.nist.gov/vuln/detail/CVE-2021-22543)']

### Moderate
  
linux-rt - ['[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2021-38198](https://nvd.nist.gov/vuln/detail/CVE-2021-38198)', 
'[CVE-2021-33624](https://nvd.nist.gov/vuln/detail/CVE-2021-33624)', 
'[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)']
  
linux-esx - ['[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2021-38198](https://nvd.nist.gov/vuln/detail/CVE-2021-38198)', 
'[CVE-2021-33624](https://nvd.nist.gov/vuln/detail/CVE-2021-33624)', 
'[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)']
  
linux - ['[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2021-38198](https://nvd.nist.gov/vuln/detail/CVE-2021-38198)', 
'[CVE-2021-0920](https://nvd.nist.gov/vuln/detail/CVE-2021-0920)', 
'[CVE-2021-33624](https://nvd.nist.gov/vuln/detail/CVE-2021-33624)', 
'[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)']
  
linux-secure - ['[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2021-38198](https://nvd.nist.gov/vuln/detail/CVE-2021-38198)', 
'[CVE-2021-33624](https://nvd.nist.gov/vuln/detail/CVE-2021-33624)', 
'[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)']
  
linux-aws - ['[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', 
'[CVE-2020-36310](https://nvd.nist.gov/vuln/detail/CVE-2020-36310)', 
'[CVE-2021-38198](https://nvd.nist.gov/vuln/detail/CVE-2021-38198)', 
'[CVE-2021-33624](https://nvd.nist.gov/vuln/detail/CVE-2021-33624)', 
'[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-rt-4.19.205-1.ph3.x86_64.rpm | size : 22M , sha256 : 
0cb8ac424dee20e57fd3db420a487b02605f16ba8eeab4c675f66bc2f7b54698 , build time : Sun, 19 Sep 2021 04:04:41 UTC
  
linux-rt-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
051ef3b5a4871d635b1b84f3a7f6bb95800121758ce2dace7fa25fb1f0a933ed , build time : Sun, 19 Sep 2021 03:03:52 UTC
  
linux-rt-devel-4.19.205-1.ph3.x86_64.rpm | size : 13M , sha256 : 
1f444aaafa768d788a0a0bf35b6b42bf7e1c78573d2e3f3f962af0e6a6a7d163 , build time : Sun, 19 Sep 2021 03:03:52 UTC
  
linux-rt-4.19.205-1.ph3.x86_64.rpm | size : 22M , sha256 : 
0cb8ac424dee20e57fd3db420a487b02605f16ba8eeab4c675f66bc2f7b54698 , build time : Sun, 19 Sep 2021 04:04:41 UTC
  
linux-rt-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
051ef3b5a4871d635b1b84f3a7f6bb95800121758ce2dace7fa25fb1f0a933ed , build time : Sun, 19 Sep 2021 03:03:52 UTC
  
linux-rt-devel-4.19.205-1.ph3.x86_64.rpm | size : 13M , sha256 : 
1f444aaafa768d788a0a0bf35b6b42bf7e1c78573d2e3f3f962af0e6a6a7d163 , build time : Sun, 19 Sep 2021 03:03:52 UTC
  
linux-esx-4.19.205-2.ph3.x86_64.rpm | size : 11M , sha256 : 
c66c234a263c893103375c2d3db780f42b83342f1b58940cb1b4f7f8457b5ad0 , build time : Sun, 19 Sep 2021 04:05:54 UTC
  
linux-esx-hmacgen-4.19.205-2.ph3.x86_64.rpm | size : 40K , sha256 : 
a3fe4cd52a39c944b1a1abd0116e32ce8483f2b80907c48805eee0895a786efe , build time : Sun, 19 Sep 2021 03:00:38 UTC
  
linux-esx-docs-4.19.205-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
feae510e4b9b3f5321caa2bee20c3c3ceeb5801acd7c762706a5b33a3575dc55 , build time : Sun, 19 Sep 2021 03:00:38 UTC
  
linux-esx-devel-4.19.205-2.ph3.x86_64.rpm | size : 12M , sha256 : 
d002b01f7e1381525275ec5b1eaaca0b85706ef169d68be07470f9d63bb03bd4 , build time : Sun, 19 Sep 2021 03:00:38 UTC
  
linux-esx-4.19.205-2.ph3.x86_64.rpm | size : 11M , sha256 : 
c66c234a263c893103375c2d3db780f42b83342f1b58940cb1b4f7f8457b5ad0 , build time : Sun, 19 Sep 2021 04:05:54 UTC
  
linux-esx-hmacgen-4.19.205-2.ph3.x86_64.rpm | size : 40K , sha256 : 
a3fe4cd52a39c944b1a1abd0116e32ce8483f2b80907c48805eee0895a786efe , build time : Sun, 19 Sep 2021 03:00:38 UTC
  
linux-esx-docs-4.19.205-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
feae510e4b9b3f5321caa2bee20c3c3ceeb5801acd7c762706a5b33a3575dc55 , build time : Sun, 19 Sep 2021 03:00:38 UTC
  
linux-esx-devel-4.19.205-2.ph3.x86_64.rpm | size : 12M , sha256 : 
d002b01f7e1381525275ec5b1eaaca0b85706ef169d68be07470f9d63bb03bd4 , build time : Sun, 19 Sep 2021 03:00:38 UTC
  
linux-devel-4.19.205-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0394dba560799e963428eed3e541daa45defc677996de7acb28d39f49512cfe5 , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-drivers-intel-sgx-4.19.205-1.ph3.x86_64.rpm | size : 52K , sha256 : 
2ec208d74e60de67ce2a2a83492ff306cd40280db2b74c58dbe7c6bc4f43cb5a , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-rt-devel-4.19.205-1.ph3.x86_64.rpm | size : 13M , sha256 : 
1f444aaafa768d788a0a0bf35b6b42bf7e1c78573d2e3f3f962af0e6a6a7d163 , build time : Sun, 19 Sep 2021 03:03:52 UTC
  
linux-api-headers-4.19.205-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
9d8967e7d71fada010cd2ede6d96de807115e2edab11115ea9ab94e1bec923e4 , build time : Sun, 19 Sep 2021 02:19:17 UTC
  
linux-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
16f1ee19d3233b95d541529042a6ccec4881c80a22f98b3736bdbbea6d603cea , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-4.19.205-1.ph3.x86_64.rpm | size : 23M , sha256 : 89c91481c72ccc6ffe67576a62c4e8cc5fc3d7bc90919e928bf5aab4ee60913e
 , build time : Sun, 19 Sep 2021 04:05:01 UTC
  
linux-drivers-gpu-4.19.205-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
632a5363d163eb33a1f7021bacd7da748988eee2bb93b300354b071c5eaaa123 , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-python3-perf-4.19.205-1.ph3.x86_64.rpm | size : 164K , sha256 : 
2fbae63b6b3cc7890f49321a8dd02ac4f5676f0dca3ca91cdeb0f021f3341732 , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-aws-oprofile-4.19.205-1.ph3.x86_64.rpm | size : 40K , sha256 : 
f3715454556501b7ffe9c3eb4c3a7042868a8f24b2c2b7b7702b4825460db68d , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-devel-4.19.205-1.ph3.x86_64.rpm | size : 17M , sha256 : 
82989d5abf14aa2ef9526279e78aecc603a70cbd8ac070d9b79560380739f01f , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-rt-4.19.205-1.ph3.x86_64.rpm | size : 22M , sha256 : 
0cb8ac424dee20e57fd3db420a487b02605f16ba8eeab4c675f66bc2f7b54698 , build time : Sun, 19 Sep 2021 04:04:41 UTC
  
linux-secure-hmacgen-4.19.205-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9588124ca898a888f35219781ccf2dad8e8b0a3275f46cf3beef140f57aae778 , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-aws-drivers-gpu-4.19.205-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
866e7d3d7a1c2be6ea745aadbd3b5ebcf6c4707b00fae1a9c0960039ce089b36 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
e21032bdfd8b311f29f671686ee5302c1439620b5120922d53a1bd0d106f31d4 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-secure-lkcm-4.19.205-1.ph3.x86_64.rpm | size : 32K , sha256 : 
f9d62117c72326b2771062de895f5a5f14955fbd5421eadd921e46fee38d80ba , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-aws-hmacgen-4.19.205-1.ph3.x86_64.rpm | size : 24K , sha256 : 
cf25617883d9deb07160d3a86899bc798038cb515797fd0e6258024e3d417720 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-secure-4.19.205-1.ph3.x86_64.rpm | size : 24M , sha256 : 
870d4f02c0ec3a6e3fa8ec0ee4b94a662b2426cf7f1fe1c778bcac5ff4783df8 , build time : Sun, 19 Sep 2021 04:05:52 UTC
  
linux-oprofile-4.19.205-1.ph3.x86_64.rpm | size : 60K , sha256 : 
f8cc6935eee4bd5a1c0cc90b9eb885c27860843064efdd53b112eebb06acffd0 , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-tools-4.19.205-1.ph3.x86_64.rpm | size : 11M , sha256 : 
bf8017bcb837d760a2feb8ac77452a718f8818060c50c921ddd5b9b8aa59418e , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-aws-4.19.205-1.ph3.x86_64.rpm | size : 17M , sha256 : 
1974214b46c6a611d99be9d75e5ef896850fc6c9b55209110a1ffc34b336b4e2 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-drivers-sound-4.19.205-1.ph3.x86_64.rpm | size : 544K , sha256 : 
d7fa1368bc41b53903b6302ce297664909b6cb2ec6c9fd129c2db90b12682be0 , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-secure-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
f1075174975fa7637333d3fd0ee1882ab23e1cf7d4878ace8315ecf6f85c3aec , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-hmacgen-4.19.205-1.ph3.x86_64.rpm | size : 44K , sha256 : 
26bf90b5a75e34fa3239beac148288d0b7463022f68d8bf2f75db41c2b4eb8d8 , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-secure-devel-4.19.205-1.ph3.x86_64.rpm | size : 13M , sha256 : 
c6da7e5e1d915f7947b494fc218ecd1e6c7b78a62d7cb4848bddae1bcac899eb , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-aws-sound-4.19.205-1.ph3.x86_64.rpm | size : 248K , sha256 : 
99cf96acab11c31d80347c416ded19831fca896098f59ef85fe1570435cfa64b , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-rt-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
051ef3b5a4871d635b1b84f3a7f6bb95800121758ce2dace7fa25fb1f0a933ed , build time : Sun, 19 Sep 2021 03:03:52 UTC
  
linux-devel-4.19.205-1.ph3.x86_64.rpm | size : 13M , sha256 : 
0394dba560799e963428eed3e541daa45defc677996de7acb28d39f49512cfe5 , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-drivers-intel-sgx-4.19.205-1.ph3.x86_64.rpm | size : 52K , sha256 : 
2ec208d74e60de67ce2a2a83492ff306cd40280db2b74c58dbe7c6bc4f43cb5a , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-rt-devel-4.19.205-1.ph3.x86_64.rpm | size : 13M , sha256 : 
1f444aaafa768d788a0a0bf35b6b42bf7e1c78573d2e3f3f962af0e6a6a7d163 , build time : Sun, 19 Sep 2021 03:03:52 UTC
  
linux-api-headers-4.19.205-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
9d8967e7d71fada010cd2ede6d96de807115e2edab11115ea9ab94e1bec923e4 , build time : Sun, 19 Sep 2021 02:19:17 UTC
  
linux-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 
16f1ee19d3233b95d541529042a6ccec4881c80a22f98b3736bdbbea6d603cea , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-4.19.205-1.ph3.x86_64.rpm | size : 23M , sha256 : 89c91481c72ccc6ffe67576a62c4e8cc5fc3d7bc90919e928bf5aab4ee60913e
 , build time : Sun, 19 Sep 2021 04:05:01 UTC
  
linux-drivers-gpu-4.19.205-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
632a5363d163eb33a1f7021bacd7da748988eee2bb93b300354b071c5eaaa123 , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-python3-perf-4.19.205-1.ph3.x86_64.rpm | size : 164K , sha256 : 
2fbae63b6b3cc7890f49321a8dd02ac4f5676f0dca3ca91cdeb0f021f3341732 , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-aws-oprofile-4.19.205-1.ph3.x86_64.rpm | size : 40K , sha256 : 
f3715454556501b7ffe9c3eb4c3a7042868a8f24b2c2b7b7702b4825460db68d , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-devel-4.19.205-1.ph3.x86_64.rpm | size : 17M , sha256 : 
82989d5abf14aa2ef9526279e78aecc603a70cbd8ac070d9b79560380739f01f , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-rt-4.19.205-1.ph3.x86_64.rpm | size : 22M , sha256 : 
0cb8ac424dee20e57fd3db420a487b02605f16ba8eeab4c675f66bc2f7b54698 , build time : Sun, 19 Sep 2021 04:04:41 UTC
  
linux-secure-hmacgen-4.19.205-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9588124ca898a888f35219781ccf2dad8e8b0a3275f46cf3beef140f57aae778 , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-aws-drivers-gpu-4.19.205-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
866e7d3d7a1c2be6ea745aadbd3b5ebcf6c4707b00fae1a9c0960039ce089b36 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
e21032bdfd8b311f29f671686ee5302c1439620b5120922d53a1bd0d106f31d4 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-secure-lkcm-4.19.205-1.ph3.x86_64.rpm | size : 32K , sha256 : 
f9d62117c72326b2771062de895f5a5f14955fbd5421eadd921e46fee38d80ba , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-aws-hmacgen-4.19.205-1.ph3.x86_64.rpm | size : 24K , sha256 : 
cf25617883d9deb07160d3a86899bc798038cb515797fd0e6258024e3d417720 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-secure-4.19.205-1.ph3.x86_64.rpm | size : 24M , sha256 : 
870d4f02c0ec3a6e3fa8ec0ee4b94a662b2426cf7f1fe1c778bcac5ff4783df8 , build time : Sun, 19 Sep 2021 04:05:52 UTC
  
linux-oprofile-4.19.205-1.ph3.x86_64.rpm | size : 60K , sha256 : 
f8cc6935eee4bd5a1c0cc90b9eb885c27860843064efdd53b112eebb06acffd0 , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-tools-4.19.205-1.ph3.x86_64.rpm | size : 11M , sha256 : 
bf8017bcb837d760a2feb8ac77452a718f8818060c50c921ddd5b9b8aa59418e , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-aws-4.19.205-1.ph3.x86_64.rpm | size : 17M , sha256 : 
1974214b46c6a611d99be9d75e5ef896850fc6c9b55209110a1ffc34b336b4e2 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-drivers-sound-4.19.205-1.ph3.x86_64.rpm | size : 544K , sha256 : 
d7fa1368bc41b53903b6302ce297664909b6cb2ec6c9fd129c2db90b12682be0 , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-secure-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
f1075174975fa7637333d3fd0ee1882ab23e1cf7d4878ace8315ecf6f85c3aec , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-hmacgen-4.19.205-1.ph3.x86_64.rpm | size : 44K , sha256 : 
26bf90b5a75e34fa3239beac148288d0b7463022f68d8bf2f75db41c2b4eb8d8 , build time : Sun, 19 Sep 2021 03:07:59 UTC
  
linux-secure-devel-4.19.205-1.ph3.x86_64.rpm | size : 13M , sha256 : 
c6da7e5e1d915f7947b494fc218ecd1e6c7b78a62d7cb4848bddae1bcac899eb , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-aws-sound-4.19.205-1.ph3.x86_64.rpm | size : 248K , sha256 : 
99cf96acab11c31d80347c416ded19831fca896098f59ef85fe1570435cfa64b , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-rt-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
051ef3b5a4871d635b1b84f3a7f6bb95800121758ce2dace7fa25fb1f0a933ed , build time : Sun, 19 Sep 2021 03:03:52 UTC
  
linux-secure-lkcm-4.19.205-1.ph3.x86_64.rpm | size : 32K , sha256 : 
f9d62117c72326b2771062de895f5a5f14955fbd5421eadd921e46fee38d80ba , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-secure-4.19.205-1.ph3.x86_64.rpm | size : 24M , sha256 : 
870d4f02c0ec3a6e3fa8ec0ee4b94a662b2426cf7f1fe1c778bcac5ff4783df8 , build time : Sun, 19 Sep 2021 04:05:52 UTC
  
linux-secure-devel-4.19.205-1.ph3.x86_64.rpm | size : 13M , sha256 : 
c6da7e5e1d915f7947b494fc218ecd1e6c7b78a62d7cb4848bddae1bcac899eb , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-secure-hmacgen-4.19.205-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9588124ca898a888f35219781ccf2dad8e8b0a3275f46cf3beef140f57aae778 , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-secure-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
f1075174975fa7637333d3fd0ee1882ab23e1cf7d4878ace8315ecf6f85c3aec , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-secure-lkcm-4.19.205-1.ph3.x86_64.rpm | size : 32K , sha256 : 
f9d62117c72326b2771062de895f5a5f14955fbd5421eadd921e46fee38d80ba , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-secure-4.19.205-1.ph3.x86_64.rpm | size : 24M , sha256 : 
870d4f02c0ec3a6e3fa8ec0ee4b94a662b2426cf7f1fe1c778bcac5ff4783df8 , build time : Sun, 19 Sep 2021 04:05:52 UTC
  
linux-secure-devel-4.19.205-1.ph3.x86_64.rpm | size : 13M , sha256 : 
c6da7e5e1d915f7947b494fc218ecd1e6c7b78a62d7cb4848bddae1bcac899eb , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-secure-hmacgen-4.19.205-1.ph3.x86_64.rpm | size : 32K , sha256 : 
9588124ca898a888f35219781ccf2dad8e8b0a3275f46cf3beef140f57aae778 , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-secure-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
f1075174975fa7637333d3fd0ee1882ab23e1cf7d4878ace8315ecf6f85c3aec , build time : Sun, 19 Sep 2021 03:01:51 UTC
  
linux-aws-oprofile-4.19.205-1.ph3.x86_64.rpm | size : 40K , sha256 : 
f3715454556501b7ffe9c3eb4c3a7042868a8f24b2c2b7b7702b4825460db68d , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-4.19.205-1.ph3.x86_64.rpm | size : 17M , sha256 : 
1974214b46c6a611d99be9d75e5ef896850fc6c9b55209110a1ffc34b336b4e2 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-hmacgen-4.19.205-1.ph3.x86_64.rpm | size : 24K , sha256 : 
cf25617883d9deb07160d3a86899bc798038cb515797fd0e6258024e3d417720 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-devel-4.19.205-1.ph3.x86_64.rpm | size : 17M , sha256 : 
82989d5abf14aa2ef9526279e78aecc603a70cbd8ac070d9b79560380739f01f , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-sound-4.19.205-1.ph3.x86_64.rpm | size : 248K , sha256 : 
99cf96acab11c31d80347c416ded19831fca896098f59ef85fe1570435cfa64b , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-drivers-gpu-4.19.205-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
866e7d3d7a1c2be6ea745aadbd3b5ebcf6c4707b00fae1a9c0960039ce089b36 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
e21032bdfd8b311f29f671686ee5302c1439620b5120922d53a1bd0d106f31d4 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-oprofile-4.19.205-1.ph3.x86_64.rpm | size : 40K , sha256 : 
f3715454556501b7ffe9c3eb4c3a7042868a8f24b2c2b7b7702b4825460db68d , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-4.19.205-1.ph3.x86_64.rpm | size : 17M , sha256 : 
1974214b46c6a611d99be9d75e5ef896850fc6c9b55209110a1ffc34b336b4e2 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-hmacgen-4.19.205-1.ph3.x86_64.rpm | size : 24K , sha256 : 
cf25617883d9deb07160d3a86899bc798038cb515797fd0e6258024e3d417720 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-devel-4.19.205-1.ph3.x86_64.rpm | size : 17M , sha256 : 
82989d5abf14aa2ef9526279e78aecc603a70cbd8ac070d9b79560380739f01f , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-sound-4.19.205-1.ph3.x86_64.rpm | size : 248K , sha256 : 
99cf96acab11c31d80347c416ded19831fca896098f59ef85fe1570435cfa64b , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-drivers-gpu-4.19.205-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
866e7d3d7a1c2be6ea745aadbd3b5ebcf6c4707b00fae1a9c0960039ce089b36 , build time : Sun, 19 Sep 2021 03:03:27 UTC
  
linux-aws-docs-4.19.205-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
e21032bdfd8b311f29f671686ee5302c1439620b5120922d53a1bd0d106f31d4 , build time : Sun, 19 Sep 2021 03:03:27 UTC
