



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0585
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-05-24
  
Affected Release: 3.0

## Details
  
Updates of ['linux-esx', 'linux-aws', 'linux-rt', 'linux-secure', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2023-31436](https://nvd.nist.gov/vuln/detail/CVE-2023-31436)']
  
linux-aws - ['[CVE-2023-31436](https://nvd.nist.gov/vuln/detail/CVE-2023-31436)']
  
linux-rt - ['[CVE-2023-31436](https://nvd.nist.gov/vuln/detail/CVE-2023-31436)']
  
linux-secure - ['[CVE-2023-31436](https://nvd.nist.gov/vuln/detail/CVE-2023-31436)']
  
linux - ['[CVE-2023-35828](https://nvd.nist.gov/vuln/detail/CVE-2023-35828)', '[CVE-2023-35823](https://nvd.nist.gov/vuln/detail/CVE-2023-35823)', '[CVE-2023-35824](https://nvd.nist.gov/vuln/detail/CVE-2023-35824)', '[CVE-2023-31436](https://nvd.nist.gov/vuln/detail/CVE-2023-31436)', '[CVE-2023-1380](https://nvd.nist.gov/vuln/detail/CVE-2023-1380)', '[CVE-2023-32233](https://nvd.nist.gov/vuln/detail/CVE-2023-32233)', '[CVE-2023-3268](https://nvd.nist.gov/vuln/detail/CVE-2023-3268)']

### Moderate
  
linux-esx - ['[CVE-2023-2269](https://nvd.nist.gov/vuln/detail/CVE-2023-2269)']
  
linux-aws - ['[CVE-2023-2269](https://nvd.nist.gov/vuln/detail/CVE-2023-2269)']
  
linux-rt - ['[CVE-2023-2269](https://nvd.nist.gov/vuln/detail/CVE-2023-2269)']
  
linux-secure - ['[CVE-2023-2269](https://nvd.nist.gov/vuln/detail/CVE-2023-2269)']
  
linux - ['[CVE-2023-30456](https://nvd.nist.gov/vuln/detail/CVE-2023-30456)', '[CVE-2023-1859](https://nvd.nist.gov/vuln/detail/CVE-2023-1859)', '[CVE-2023-2483](https://nvd.nist.gov/vuln/detail/CVE-2023-2483)', '[CVE-2023-33203](https://nvd.nist.gov/vuln/detail/CVE-2023-33203)', '[CVE-2023-34256](https://nvd.nist.gov/vuln/detail/CVE-2023-34256)', '[CVE-2023-2513](https://nvd.nist.gov/vuln/detail/CVE-2023-2513)', '[CVE-2023-2002](https://nvd.nist.gov/vuln/detail/CVE-2023-2002)', '[CVE-2023-2269](https://nvd.nist.gov/vuln/detail/CVE-2023-2269)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux-aws', 'linux-rt', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-4.19.283-1.ph3.x86_64.rpm | size : 11M , sha256 : 33e71afe56007cb323113a71c07e24f83853408a1144d09ea5ffc0636c37a445 , build time : Wed, 24 May 2023 03:40:05 UTC
  
linux-esx-devel-4.19.283-1.ph3.x86_64.rpm | size : 13M , sha256 : a3b0803cd054dcecdd2251b27526b022db60c2f5428eabbee9c255245dbe8a4a , build time : Wed, 24 May 2023 02:53:46 UTC
  
linux-esx-docs-4.19.283-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 89a9be8fd08ef5aa637d484e96d0f21fb00565226a725ed208ee495f6beaefdf , build time : Wed, 24 May 2023 02:53:46 UTC
  
linux-esx-hmacgen-4.19.283-1.ph3.x86_64.rpm | size : 48K , sha256 : 6c24e39ba675f5490557971cecd20e93fb29a339f484b736a43ee326115274ff , build time : Wed, 24 May 2023 02:53:46 UTC
  
linux-aws-4.19.283-1.ph3.x86_64.rpm | size : 17M , sha256 : 792816b881eac36b3dabc72f0959323bfde4a8e4cf438872875be1567647932e , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-aws-devel-4.19.283-1.ph3.x86_64.rpm | size : 17M , sha256 : 772d2a1d66af7bccedf0f5df178151ae82174fbaa1298b29ad2d3d9c2b22720e , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-aws-docs-4.19.283-1.ph3.x86_64.rpm | size : 8.2M , sha256 : ce4d3c683130bed1013a5d7dd30648feab5764b921aa2204bd2cf20d25c1f1b7 , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-aws-drivers-gpu-4.19.283-1.ph3.x86_64.rpm | size : 1.6M , sha256 : de96254402dd478e864ef2b5069acb16d80456b2c249b6d2df13f0c92825a246 , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-aws-hmacgen-4.19.283-1.ph3.x86_64.rpm | size : 28K , sha256 : de005b1cb96800bbf2ee97e753b8ed64662754f3ba7e19359b96c9deb5a11cbd , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-aws-oprofile-4.19.283-1.ph3.x86_64.rpm | size : 44K , sha256 : 5513bb18b9f06e1605ced5fecea46a7d3ee727b34bdec19ee34db1f591f612de , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-aws-sound-4.19.283-1.ph3.x86_64.rpm | size : 260K , sha256 : fdc87403f1cac2704bddf72d4888a6564067608057a7d023d0a64a6fcec65bbd , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-rt-4.19.283-1.ph3.x86_64.rpm | size : 22M , sha256 : 2890587a61ef03c3f2d4cd2f341386820a8540db27194c6ac6d91abde195bfc7 , build time : Wed, 24 May 2023 03:40:58 UTC
  
linux-rt-devel-4.19.283-1.ph3.x86_64.rpm | size : 13M , sha256 : 557d8e669923155512c5747a1a02c9bfdfe1be92ebfdcde8b2c2b49dc6c5b13b , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-docs-4.19.283-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 4c8df86a297650b0891ea492283330f9ea9763616b230a9a1f9761d7264e0327 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.283-1.ph3.x86_64.rpm | size : 216K , sha256 : 4f11d8b42b48b3341185f363144b5f3b6c3cc4f8d0825a83d9733abb86af097d , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.283-1.ph3.x86_64.rpm | size : 220K , sha256 : 5c8adb53686f2fd5c63283bfd447c112ebf02a726ac7a319d6ce9564a6d9810f , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.283-1.ph3.x86_64.rpm | size : 224K , sha256 : f737bdc4fd1f54fd2a3dbcbd6a53fe1625f90e34d766783966eba98722a14d93 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.283-1.ph3.x86_64.rpm | size : 80K , sha256 : fe7544f99edb02f8842886751aeb5192a130d854e3a4e2d1a7f3c92779d405b7 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.283-1.ph3.x86_64.rpm | size : 88K , sha256 : 0a7d8a4c9c94a3c87065b740ec0d73c3c599d51e44908ad4f714a50703560357 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.283-1.ph3.x86_64.rpm | size : 88K , sha256 : f91782ba17001ecfaefb64858bfe86a5a4ff2614025524318f1cb9cbec48b58f , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.283-1.ph3.x86_64.rpm | size : 100K , sha256 : 2592718505db4fa8fbbca98c2e5e123922cc8e44574aaccc633f181103f8d512 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.283-1.ph3.x86_64.rpm | size : 416K , sha256 : 99d85c6ee676ae0dc4409426f62f154a1769ab8f20acc174449a6a82f786acdd , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.283-1.ph3.x86_64.rpm | size : 344K , sha256 : e2a50ea72e14fcc7281ffdc50eddb0e1b85e7fc3e6b1997865ad06d2762763c1 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.283-1.ph3.x86_64.rpm | size : 368K , sha256 : 9d19536cabfbfa3af78bde7eebcf16f47a5d4af8de8ad9f6ddd5753378e6a9ed , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.283-1.ph3.x86_64.rpm | size : 376K , sha256 : 98ef834349213f8a9da5bf7f339cc34f2b12521b7b5c1d36af00f2bc8533c447 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-secure-4.19.283-1.ph3.x86_64.rpm | size : 24M , sha256 : da5c4026710bc32e5e87b5cdb4927c1d91075ae435482c6c7d2c6e2fe1cde37f , build time : Wed, 24 May 2023 03:41:04 UTC
  
linux-secure-devel-4.19.283-1.ph3.x86_64.rpm | size : 13M , sha256 : 864251dfe98f6d5baa817e630c929bc123e5bb5d6e7440b1aa529882829f7989 , build time : Wed, 24 May 2023 02:56:32 UTC
  
linux-secure-docs-4.19.283-1.ph3.x86_64.rpm | size : 8.2M , sha256 : bdc08de08603780589d23c66c98932bae5e9d8ff01629bbb2e2706a9a5a005be , build time : Wed, 24 May 2023 02:56:32 UTC
  
linux-secure-hmacgen-4.19.283-1.ph3.x86_64.rpm | size : 36K , sha256 : 49240ed011bfcecda7c432364d23c03dc54df869b7efb502ab79e6407fa94a01 , build time : Wed, 24 May 2023 02:56:32 UTC
  
linux-secure-lkcm-4.19.283-1.ph3.x86_64.rpm | size : 40K , sha256 : 63c122a4cd96ad51199089dbd35f94dcf5189827825c3a047952f56c82a5f8e6 , build time : Wed, 24 May 2023 02:56:32 UTC
  
linux-4.19.283-1.ph3.x86_64.rpm | size : 23M , sha256 : 2c754053d932c1bd560eaed5489b08923d7307bd56e87d791451d91dd8debf93 , build time : Wed, 24 May 2023 03:39:14 UTC
  
linux-api-headers-4.19.283-1.ph3.noarch.rpm | size : 1.4M , sha256 : 268dc8b813226d33c4f0831813f0f28cc822476dd72b8c899abdd585818c05ee , build time : Wed, 24 May 2023 02:23:51 UTC
  
linux-aws-4.19.283-1.ph3.x86_64.rpm | size : 17M , sha256 : 792816b881eac36b3dabc72f0959323bfde4a8e4cf438872875be1567647932e , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-aws-devel-4.19.283-1.ph3.x86_64.rpm | size : 17M , sha256 : 772d2a1d66af7bccedf0f5df178151ae82174fbaa1298b29ad2d3d9c2b22720e , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-aws-docs-4.19.283-1.ph3.x86_64.rpm | size : 8.2M , sha256 : ce4d3c683130bed1013a5d7dd30648feab5764b921aa2204bd2cf20d25c1f1b7 , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-aws-drivers-gpu-4.19.283-1.ph3.x86_64.rpm | size : 1.6M , sha256 : de96254402dd478e864ef2b5069acb16d80456b2c249b6d2df13f0c92825a246 , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-aws-hmacgen-4.19.283-1.ph3.x86_64.rpm | size : 28K , sha256 : de005b1cb96800bbf2ee97e753b8ed64662754f3ba7e19359b96c9deb5a11cbd , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-aws-oprofile-4.19.283-1.ph3.x86_64.rpm | size : 44K , sha256 : 5513bb18b9f06e1605ced5fecea46a7d3ee727b34bdec19ee34db1f591f612de , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-aws-sound-4.19.283-1.ph3.x86_64.rpm | size : 260K , sha256 : fdc87403f1cac2704bddf72d4888a6564067608057a7d023d0a64a6fcec65bbd , build time : Wed, 24 May 2023 02:56:41 UTC
  
linux-devel-4.19.283-1.ph3.x86_64.rpm | size : 13M , sha256 : c39045e9cbe6692abcd72fd1a4cdc85c739ee68456d2f9c20400109637a87366 , build time : Wed, 24 May 2023 02:59:51 UTC
  
linux-docs-4.19.283-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 734b706763ca5baf164003e3e0dad3c5f3f38ee3155fa54c9ddb8c6fe52f985e , build time : Wed, 24 May 2023 02:59:51 UTC
  
linux-drivers-gpu-4.19.283-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 19ddb9be2af12f1c901cb508257d3eeaa8c54c88beba45fdb10dda696a1dee0f , build time : Wed, 24 May 2023 02:59:51 UTC
  
linux-drivers-intel-sgx-4.19.283-1.ph3.x86_64.rpm | size : 60K , sha256 : 0228b36d382e0468e41ac6ab40d3cb63c0b195f9b1f51358efd6ce4dcf2b54ab , build time : Wed, 24 May 2023 02:59:51 UTC
  
linux-drivers-sound-4.19.283-1.ph3.x86_64.rpm | size : 568K , sha256 : 9b40aa137daca96fa835b3ae7af3e80f28343bd4ae4747e7c8de05f08ae26413 , build time : Wed, 24 May 2023 02:59:51 UTC
  
linux-esx-4.19.283-1.ph3.x86_64.rpm | size : 11M , sha256 : 33e71afe56007cb323113a71c07e24f83853408a1144d09ea5ffc0636c37a445 , build time : Wed, 24 May 2023 03:40:05 UTC
  
linux-esx-devel-4.19.283-1.ph3.x86_64.rpm | size : 13M , sha256 : a3b0803cd054dcecdd2251b27526b022db60c2f5428eabbee9c255245dbe8a4a , build time : Wed, 24 May 2023 02:53:46 UTC
  
linux-esx-docs-4.19.283-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 89a9be8fd08ef5aa637d484e96d0f21fb00565226a725ed208ee495f6beaefdf , build time : Wed, 24 May 2023 02:53:46 UTC
  
linux-esx-hmacgen-4.19.283-1.ph3.x86_64.rpm | size : 48K , sha256 : 6c24e39ba675f5490557971cecd20e93fb29a339f484b736a43ee326115274ff , build time : Wed, 24 May 2023 02:53:46 UTC
  
linux-hmacgen-4.19.283-1.ph3.x86_64.rpm | size : 52K , sha256 : 610343a1e6911917ffd9108a6b98187020561d9666c0b03fb8b361c588dc61c6 , build time : Wed, 24 May 2023 02:59:51 UTC
  
linux-oprofile-4.19.283-1.ph3.x86_64.rpm | size : 64K , sha256 : 7a8cbdb34d803a1f9480f8ac940bea8f3b8ed97f1431a24a20c80c571c4a9722 , build time : Wed, 24 May 2023 02:59:51 UTC
  
linux-python3-perf-4.19.283-1.ph3.x86_64.rpm | size : 172K , sha256 : 00a296fbc8d37debadd19a17cef02391c4278156095b9c8a5d9a1ebf7831a963 , build time : Wed, 24 May 2023 02:59:51 UTC
  
linux-rt-4.19.283-1.ph3.x86_64.rpm | size : 22M , sha256 : 2890587a61ef03c3f2d4cd2f341386820a8540db27194c6ac6d91abde195bfc7 , build time : Wed, 24 May 2023 03:40:58 UTC
  
linux-rt-devel-4.19.283-1.ph3.x86_64.rpm | size : 13M , sha256 : 557d8e669923155512c5747a1a02c9bfdfe1be92ebfdcde8b2c2b49dc6c5b13b , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-docs-4.19.283-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 4c8df86a297650b0891ea492283330f9ea9763616b230a9a1f9761d7264e0327 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.283-1.ph3.x86_64.rpm | size : 216K , sha256 : 4f11d8b42b48b3341185f363144b5f3b6c3cc4f8d0825a83d9733abb86af097d , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.283-1.ph3.x86_64.rpm | size : 220K , sha256 : 5c8adb53686f2fd5c63283bfd447c112ebf02a726ac7a319d6ce9564a6d9810f , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.283-1.ph3.x86_64.rpm | size : 224K , sha256 : f737bdc4fd1f54fd2a3dbcbd6a53fe1625f90e34d766783966eba98722a14d93 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.283-1.ph3.x86_64.rpm | size : 80K , sha256 : fe7544f99edb02f8842886751aeb5192a130d854e3a4e2d1a7f3c92779d405b7 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.283-1.ph3.x86_64.rpm | size : 88K , sha256 : 0a7d8a4c9c94a3c87065b740ec0d73c3c599d51e44908ad4f714a50703560357 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.283-1.ph3.x86_64.rpm | size : 88K , sha256 : f91782ba17001ecfaefb64858bfe86a5a4ff2614025524318f1cb9cbec48b58f , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.283-1.ph3.x86_64.rpm | size : 100K , sha256 : 2592718505db4fa8fbbca98c2e5e123922cc8e44574aaccc633f181103f8d512 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.283-1.ph3.x86_64.rpm | size : 416K , sha256 : 99d85c6ee676ae0dc4409426f62f154a1769ab8f20acc174449a6a82f786acdd , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.283-1.ph3.x86_64.rpm | size : 344K , sha256 : e2a50ea72e14fcc7281ffdc50eddb0e1b85e7fc3e6b1997865ad06d2762763c1 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.283-1.ph3.x86_64.rpm | size : 368K , sha256 : 9d19536cabfbfa3af78bde7eebcf16f47a5d4af8de8ad9f6ddd5753378e6a9ed , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.283-1.ph3.x86_64.rpm | size : 376K , sha256 : 98ef834349213f8a9da5bf7f339cc34f2b12521b7b5c1d36af00f2bc8533c447 , build time : Wed, 24 May 2023 02:59:28 UTC
  
linux-secure-4.19.283-1.ph3.x86_64.rpm | size : 24M , sha256 : da5c4026710bc32e5e87b5cdb4927c1d91075ae435482c6c7d2c6e2fe1cde37f , build time : Wed, 24 May 2023 03:41:04 UTC
  
linux-secure-devel-4.19.283-1.ph3.x86_64.rpm | size : 13M , sha256 : 864251dfe98f6d5baa817e630c929bc123e5bb5d6e7440b1aa529882829f7989 , build time : Wed, 24 May 2023 02:56:32 UTC
  
linux-secure-docs-4.19.283-1.ph3.x86_64.rpm | size : 8.2M , sha256 : bdc08de08603780589d23c66c98932bae5e9d8ff01629bbb2e2706a9a5a005be , build time : Wed, 24 May 2023 02:56:32 UTC
  
linux-secure-hmacgen-4.19.283-1.ph3.x86_64.rpm | size : 36K , sha256 : 49240ed011bfcecda7c432364d23c03dc54df869b7efb502ab79e6407fa94a01 , build time : Wed, 24 May 2023 02:56:32 UTC
  
linux-secure-lkcm-4.19.283-1.ph3.x86_64.rpm | size : 40K , sha256 : 63c122a4cd96ad51199089dbd35f94dcf5189827825c3a047952f56c82a5f8e6 , build time : Wed, 24 May 2023 02:56:32 UTC
  
linux-tools-4.19.283-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 370d16c792d0f9e35068f336c909288dc4a6c4a2253f2c26b28ae741dcac9f6e , build time : Wed, 24 May 2023 02:59:51 UTC
