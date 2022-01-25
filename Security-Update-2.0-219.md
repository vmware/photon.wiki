



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0219
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-02-20
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2020-12654](https://nvd.nist.gov/vuln/detail/CVE-2020-12654)', 
'[CVE-2020-12653](https://nvd.nist.gov/vuln/detail/CVE-2020-12653)', 
'[CVE-2019-2182](https://nvd.nist.gov/vuln/detail/CVE-2019-2182)', 
'[CVE-2020-8428](https://nvd.nist.gov/vuln/detail/CVE-2020-8428)']
  
linux-esx - ['[CVE-2020-12654](https://nvd.nist.gov/vuln/detail/CVE-2020-12654)', 
'[CVE-2020-12653](https://nvd.nist.gov/vuln/detail/CVE-2020-12653)', 
'[CVE-2019-2182](https://nvd.nist.gov/vuln/detail/CVE-2019-2182)', 
'[CVE-2020-8428](https://nvd.nist.gov/vuln/detail/CVE-2020-8428)']
  
linux-aws - ['[CVE-2020-12654](https://nvd.nist.gov/vuln/detail/CVE-2020-12654)', 
'[CVE-2020-12653](https://nvd.nist.gov/vuln/detail/CVE-2020-12653)', 
'[CVE-2019-2182](https://nvd.nist.gov/vuln/detail/CVE-2019-2182)', 
'[CVE-2020-8428](https://nvd.nist.gov/vuln/detail/CVE-2020-8428)']
  
linux-secure - ['[CVE-2020-12654](https://nvd.nist.gov/vuln/detail/CVE-2020-12654)', 
'[CVE-2020-12653](https://nvd.nist.gov/vuln/detail/CVE-2020-12653)', 
'[CVE-2019-2182](https://nvd.nist.gov/vuln/detail/CVE-2019-2182)', 
'[CVE-2020-8428](https://nvd.nist.gov/vuln/detail/CVE-2020-8428)']

### Moderate
  
linux - ['[CVE-2019-20806](https://nvd.nist.gov/vuln/detail/CVE-2019-20806)', 
'[CVE-2020-12652](https://nvd.nist.gov/vuln/detail/CVE-2020-12652)', 
'[CVE-2019-20096](https://nvd.nist.gov/vuln/detail/CVE-2019-20096)', 
'[CVE-2019-5108](https://nvd.nist.gov/vuln/detail/CVE-2019-5108)', 
'[CVE-2019-19767](https://nvd.nist.gov/vuln/detail/CVE-2019-19767)', 
'[CVE-2018-21008](https://nvd.nist.gov/vuln/detail/CVE-2018-21008)', 
'[CVE-2020-14416](https://nvd.nist.gov/vuln/detail/CVE-2020-14416)']
  
linux-esx - ['[CVE-2020-12652](https://nvd.nist.gov/vuln/detail/CVE-2020-12652)', 
'[CVE-2019-20096](https://nvd.nist.gov/vuln/detail/CVE-2019-20096)', 
'[CVE-2019-5108](https://nvd.nist.gov/vuln/detail/CVE-2019-5108)', 
'[CVE-2019-19767](https://nvd.nist.gov/vuln/detail/CVE-2019-19767)', 
'[CVE-2018-21008](https://nvd.nist.gov/vuln/detail/CVE-2018-21008)', 
'[CVE-2020-14416](https://nvd.nist.gov/vuln/detail/CVE-2020-14416)']
  
linux-aws - ['[CVE-2019-20806](https://nvd.nist.gov/vuln/detail/CVE-2019-20806)', 
'[CVE-2020-12652](https://nvd.nist.gov/vuln/detail/CVE-2020-12652)', 
'[CVE-2019-20096](https://nvd.nist.gov/vuln/detail/CVE-2019-20096)', 
'[CVE-2019-5108](https://nvd.nist.gov/vuln/detail/CVE-2019-5108)', 
'[CVE-2019-19767](https://nvd.nist.gov/vuln/detail/CVE-2019-19767)', 
'[CVE-2018-21008](https://nvd.nist.gov/vuln/detail/CVE-2018-21008)', 
'[CVE-2020-14416](https://nvd.nist.gov/vuln/detail/CVE-2020-14416)']
  
linux-secure - ['[CVE-2019-20806](https://nvd.nist.gov/vuln/detail/CVE-2019-20806)', 
'[CVE-2020-12652](https://nvd.nist.gov/vuln/detail/CVE-2020-12652)', 
'[CVE-2019-20096](https://nvd.nist.gov/vuln/detail/CVE-2019-20096)', 
'[CVE-2019-5108](https://nvd.nist.gov/vuln/detail/CVE-2019-5108)', 
'[CVE-2019-19767](https://nvd.nist.gov/vuln/detail/CVE-2019-19767)', 
'[CVE-2018-21008](https://nvd.nist.gov/vuln/detail/CVE-2018-21008)', 
'[CVE-2020-14416](https://nvd.nist.gov/vuln/detail/CVE-2020-14416)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2516bd3b614b92c858c406ef953df6484c54454dc8557d6a74b934e5d5ba4543 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-secure-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 180M , sha256 : 
6cc5bddcf4774cb5833d6b5e60f69e2cd61a9b6e904752d7fde204286dd4eeea , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
72a5be3601e6021deaf0a1738c880e85089c5e509523c0df59dd6f9469f0ba12 , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-api-headers-4.9.214-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
df6381c9b6eea38479ec007ea52b6debd594659e409aa550362ba0d05a4d83bd , build time : Sun, 15 Mar 2020 02:46:37 UTC
  
linux-esx-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
79e15890db1b30ff46a9e9092cccdcaacee7a19eda3622876517b6d82cc7e23f , build time : Sun, 15 Mar 2020 03:16:11 UTC
  
linux-secure-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
659b26ee39b4ebbeaa2f74c725f142557cb8de92d6f230be49d5d711a2c4703e , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-esx-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 205M , sha256 : 
4de6edc56e4f4f27c8ff10c5373db33033eb901abc8ab4c669b7e43894a72c27 , build time : Sun, 15 Mar 2020 03:16:11 UTC
  
linux-aws-4.9.214-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c76d8f98055b8defc4720faf5c10cc9dd4c3fb25b5a7da5b35eec8133fe5656e , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-secure-4.9.214-1.ph2.x86_64.rpm | size : 22M , sha256 : 
8c716f50194468632e2523b226787fbc0b6effac0dd02ccb20878d21d1b80535 , build time : Sun, 15 Mar 2020 04:11:38 UTC
  
linux-drivers-gpu-4.9.214-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
e64dd04aa6b7c6e85d0d4de3cb64d1c69c45ea4498c07bcc7a558797ccddbb05 , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-sound-4.9.214-1.ph2.x86_64.rpm | size : 272K , sha256 : 
53889ea5de1f4d9562371f872cd7570778bf33bbf47b4d4bdb1173758c96b718 , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-secure-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a8766fbce3156647154e9515377f04a566bbe529062ef0fc6cf55eaf19a1d2d0 , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-esx-4.9.214-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
5381f278e2833ad7bbfe966594ce757e1a72836ee84ef231b3890560824c06e8 , build time : Sun, 15 Mar 2020 04:11:30 UTC
  
linux-aws-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 461M , sha256 : 
0da35b82ed970252bcf27535df68ef257df3c3f6c484a7a2614516449631f8b7 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-drivers-gpu-4.9.214-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a8ac78f4ef7707ec694d1f77b2d97c5ccc47ec4e87878bb0ad63983cef6cd94e , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-esx-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3e01501b6917e478afd07ea08492b0009feafab90f99d4ee569b29bd0b69b3c6 , build time : Sun, 15 Mar 2020 03:16:11 UTC
  
linux-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
f4033a03a9ebc7aa0b4b38a2ad96512e4e681ba04bb0c44bf9ee912bb39553bd , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-4.9.214-1.ph2.x86_64.rpm | size : 20M , sha256 : 541e2497ffe142393fa196aad88363385d9c99c8769f62d78c3541077047c694 
, build time : Sun, 15 Mar 2020 04:11:57 UTC
  
linux-secure-lkcm-4.9.214-1.ph2.x86_64.rpm | size : 28K , sha256 : 
adebeb108712c8ba5ebe89fdd6424dd03d6a6ae68553fb01fa2b0c0a283a1148 , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-aws-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
27737c4b4cddfbfc84cf1b57054a1b444a8c28244157827bb703c794f3126419 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-tools-4.9.214-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
f58a89849a811f09ac66852a2ac5778d1e746602ab41a36b50620a5e7f401038 , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-aws-sound-4.9.214-1.ph2.x86_64.rpm | size : 264K , sha256 : 
3c41001f2e628eaa84314d669a3ed469d67589c1a89b25ca5428513ddec0fab5 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 476M , sha256 : 
20b8453c0b686b2d79f0760c926b1a5320ffaa16006173f1c872ebbc3df6792f , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-aws-oprofile-4.9.214-1.ph2.x86_64.rpm | size : 40K , sha256 : 
e8cc56ee4a9c8e3826b19cf383e841c8a3319fa1745f62fa2ad4c4d097c8b9fb , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-oprofile-4.9.214-1.ph2.x86_64.rpm | size : 52K , sha256 : 
948902d1054629c876d68f462786dc59546f3d97766bcda227cab85b6a16b737 , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-aws-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2516bd3b614b92c858c406ef953df6484c54454dc8557d6a74b934e5d5ba4543 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-secure-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 180M , sha256 : 
6cc5bddcf4774cb5833d6b5e60f69e2cd61a9b6e904752d7fde204286dd4eeea , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
72a5be3601e6021deaf0a1738c880e85089c5e509523c0df59dd6f9469f0ba12 , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-api-headers-4.9.214-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
df6381c9b6eea38479ec007ea52b6debd594659e409aa550362ba0d05a4d83bd , build time : Sun, 15 Mar 2020 02:46:37 UTC
  
linux-esx-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
79e15890db1b30ff46a9e9092cccdcaacee7a19eda3622876517b6d82cc7e23f , build time : Sun, 15 Mar 2020 03:16:11 UTC
  
linux-secure-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
659b26ee39b4ebbeaa2f74c725f142557cb8de92d6f230be49d5d711a2c4703e , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-esx-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 205M , sha256 : 
4de6edc56e4f4f27c8ff10c5373db33033eb901abc8ab4c669b7e43894a72c27 , build time : Sun, 15 Mar 2020 03:16:11 UTC
  
linux-aws-4.9.214-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c76d8f98055b8defc4720faf5c10cc9dd4c3fb25b5a7da5b35eec8133fe5656e , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-secure-4.9.214-1.ph2.x86_64.rpm | size : 22M , sha256 : 
8c716f50194468632e2523b226787fbc0b6effac0dd02ccb20878d21d1b80535 , build time : Sun, 15 Mar 2020 04:11:38 UTC
  
linux-drivers-gpu-4.9.214-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
e64dd04aa6b7c6e85d0d4de3cb64d1c69c45ea4498c07bcc7a558797ccddbb05 , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-sound-4.9.214-1.ph2.x86_64.rpm | size : 272K , sha256 : 
53889ea5de1f4d9562371f872cd7570778bf33bbf47b4d4bdb1173758c96b718 , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-secure-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a8766fbce3156647154e9515377f04a566bbe529062ef0fc6cf55eaf19a1d2d0 , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-esx-4.9.214-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
5381f278e2833ad7bbfe966594ce757e1a72836ee84ef231b3890560824c06e8 , build time : Sun, 15 Mar 2020 04:11:30 UTC
  
linux-aws-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 461M , sha256 : 
0da35b82ed970252bcf27535df68ef257df3c3f6c484a7a2614516449631f8b7 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-drivers-gpu-4.9.214-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a8ac78f4ef7707ec694d1f77b2d97c5ccc47ec4e87878bb0ad63983cef6cd94e , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-esx-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3e01501b6917e478afd07ea08492b0009feafab90f99d4ee569b29bd0b69b3c6 , build time : Sun, 15 Mar 2020 03:16:11 UTC
  
linux-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
f4033a03a9ebc7aa0b4b38a2ad96512e4e681ba04bb0c44bf9ee912bb39553bd , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-4.9.214-1.ph2.x86_64.rpm | size : 20M , sha256 : 541e2497ffe142393fa196aad88363385d9c99c8769f62d78c3541077047c694 
, build time : Sun, 15 Mar 2020 04:11:57 UTC
  
linux-secure-lkcm-4.9.214-1.ph2.x86_64.rpm | size : 28K , sha256 : 
adebeb108712c8ba5ebe89fdd6424dd03d6a6ae68553fb01fa2b0c0a283a1148 , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-aws-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
27737c4b4cddfbfc84cf1b57054a1b444a8c28244157827bb703c794f3126419 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-tools-4.9.214-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
f58a89849a811f09ac66852a2ac5778d1e746602ab41a36b50620a5e7f401038 , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-aws-sound-4.9.214-1.ph2.x86_64.rpm | size : 264K , sha256 : 
3c41001f2e628eaa84314d669a3ed469d67589c1a89b25ca5428513ddec0fab5 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 476M , sha256 : 
20b8453c0b686b2d79f0760c926b1a5320ffaa16006173f1c872ebbc3df6792f , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-aws-oprofile-4.9.214-1.ph2.x86_64.rpm | size : 40K , sha256 : 
e8cc56ee4a9c8e3826b19cf383e841c8a3319fa1745f62fa2ad4c4d097c8b9fb , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-oprofile-4.9.214-1.ph2.x86_64.rpm | size : 52K , sha256 : 
948902d1054629c876d68f462786dc59546f3d97766bcda227cab85b6a16b737 , build time : Sun, 15 Mar 2020 03:21:29 UTC
  
linux-esx-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 205M , sha256 : 
4de6edc56e4f4f27c8ff10c5373db33033eb901abc8ab4c669b7e43894a72c27 , build time : Sun, 15 Mar 2020 03:16:11 UTC
  
linux-esx-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3e01501b6917e478afd07ea08492b0009feafab90f99d4ee569b29bd0b69b3c6 , build time : Sun, 15 Mar 2020 03:16:11 UTC
  
linux-esx-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
79e15890db1b30ff46a9e9092cccdcaacee7a19eda3622876517b6d82cc7e23f , build time : Sun, 15 Mar 2020 03:16:11 UTC
  
linux-esx-4.9.214-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
5381f278e2833ad7bbfe966594ce757e1a72836ee84ef231b3890560824c06e8 , build time : Sun, 15 Mar 2020 04:11:30 UTC
  
linux-esx-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 205M , sha256 : 
4de6edc56e4f4f27c8ff10c5373db33033eb901abc8ab4c669b7e43894a72c27 , build time : Sun, 15 Mar 2020 03:16:11 UTC
  
linux-esx-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
3e01501b6917e478afd07ea08492b0009feafab90f99d4ee569b29bd0b69b3c6 , build time : Sun, 15 Mar 2020 03:16:11 UTC
  
linux-esx-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
79e15890db1b30ff46a9e9092cccdcaacee7a19eda3622876517b6d82cc7e23f , build time : Sun, 15 Mar 2020 03:16:11 UTC
  
linux-esx-4.9.214-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
5381f278e2833ad7bbfe966594ce757e1a72836ee84ef231b3890560824c06e8 , build time : Sun, 15 Mar 2020 04:11:30 UTC
  
linux-aws-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
27737c4b4cddfbfc84cf1b57054a1b444a8c28244157827bb703c794f3126419 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-4.9.214-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c76d8f98055b8defc4720faf5c10cc9dd4c3fb25b5a7da5b35eec8133fe5656e , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2516bd3b614b92c858c406ef953df6484c54454dc8557d6a74b934e5d5ba4543 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 461M , sha256 : 
0da35b82ed970252bcf27535df68ef257df3c3f6c484a7a2614516449631f8b7 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-sound-4.9.214-1.ph2.x86_64.rpm | size : 264K , sha256 : 
3c41001f2e628eaa84314d669a3ed469d67589c1a89b25ca5428513ddec0fab5 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-drivers-gpu-4.9.214-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a8ac78f4ef7707ec694d1f77b2d97c5ccc47ec4e87878bb0ad63983cef6cd94e , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-oprofile-4.9.214-1.ph2.x86_64.rpm | size : 40K , sha256 : 
e8cc56ee4a9c8e3826b19cf383e841c8a3319fa1745f62fa2ad4c4d097c8b9fb , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
27737c4b4cddfbfc84cf1b57054a1b444a8c28244157827bb703c794f3126419 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-4.9.214-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c76d8f98055b8defc4720faf5c10cc9dd4c3fb25b5a7da5b35eec8133fe5656e , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2516bd3b614b92c858c406ef953df6484c54454dc8557d6a74b934e5d5ba4543 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 461M , sha256 : 
0da35b82ed970252bcf27535df68ef257df3c3f6c484a7a2614516449631f8b7 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-sound-4.9.214-1.ph2.x86_64.rpm | size : 264K , sha256 : 
3c41001f2e628eaa84314d669a3ed469d67589c1a89b25ca5428513ddec0fab5 , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-drivers-gpu-4.9.214-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a8ac78f4ef7707ec694d1f77b2d97c5ccc47ec4e87878bb0ad63983cef6cd94e , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-aws-oprofile-4.9.214-1.ph2.x86_64.rpm | size : 40K , sha256 : 
e8cc56ee4a9c8e3826b19cf383e841c8a3319fa1745f62fa2ad4c4d097c8b9fb , build time : Sun, 15 Mar 2020 03:20:22 UTC
  
linux-secure-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a8766fbce3156647154e9515377f04a566bbe529062ef0fc6cf55eaf19a1d2d0 , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-secure-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 180M , sha256 : 
6cc5bddcf4774cb5833d6b5e60f69e2cd61a9b6e904752d7fde204286dd4eeea , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-secure-4.9.214-1.ph2.x86_64.rpm | size : 22M , sha256 : 
8c716f50194468632e2523b226787fbc0b6effac0dd02ccb20878d21d1b80535 , build time : Sun, 15 Mar 2020 04:11:38 UTC
  
linux-secure-lkcm-4.9.214-1.ph2.x86_64.rpm | size : 28K , sha256 : 
adebeb108712c8ba5ebe89fdd6424dd03d6a6ae68553fb01fa2b0c0a283a1148 , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-secure-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
659b26ee39b4ebbeaa2f74c725f142557cb8de92d6f230be49d5d711a2c4703e , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-secure-docs-4.9.214-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a8766fbce3156647154e9515377f04a566bbe529062ef0fc6cf55eaf19a1d2d0 , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-secure-debuginfo-4.9.214-1.ph2.x86_64.rpm | size : 180M , sha256 : 
6cc5bddcf4774cb5833d6b5e60f69e2cd61a9b6e904752d7fde204286dd4eeea , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-secure-4.9.214-1.ph2.x86_64.rpm | size : 22M , sha256 : 
8c716f50194468632e2523b226787fbc0b6effac0dd02ccb20878d21d1b80535 , build time : Sun, 15 Mar 2020 04:11:38 UTC
  
linux-secure-lkcm-4.9.214-1.ph2.x86_64.rpm | size : 28K , sha256 : 
adebeb108712c8ba5ebe89fdd6424dd03d6a6ae68553fb01fa2b0c0a283a1148 , build time : Sun, 15 Mar 2020 03:17:22 UTC
  
linux-secure-devel-4.9.214-1.ph2.x86_64.rpm | size : 11M , sha256 : 
659b26ee39b4ebbeaa2f74c725f142557cb8de92d6f230be49d5d711a2c4703e , build time : Sun, 15 Mar 2020 03:17:22 UTC
