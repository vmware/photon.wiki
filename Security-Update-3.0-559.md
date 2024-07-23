



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0559
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2023-03-30
  
Affected Release: 3.0

## Details
  
Updates of ['linux-aws', 'linux-esx', 'linux', 'linux-rt', 'linux-secure', 'kubernetes'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2023-1281](https://nvd.nist.gov/vuln/detail/CVE-2023-1281)']
  
linux-esx - ['[CVE-2023-1281](https://nvd.nist.gov/vuln/detail/CVE-2023-1281)']
  
linux - ['[CVE-2023-1078](https://nvd.nist.gov/vuln/detail/CVE-2023-1078)', '[CVE-2023-1118](https://nvd.nist.gov/vuln/detail/CVE-2023-1118)', '[CVE-2023-1281](https://nvd.nist.gov/vuln/detail/CVE-2023-1281)']
  
linux-rt - ['[CVE-2023-1281](https://nvd.nist.gov/vuln/detail/CVE-2023-1281)']
  
linux-secure - ['[CVE-2023-1281](https://nvd.nist.gov/vuln/detail/CVE-2023-1281)']
  
kubernetes - ['[CVE-2022-3294](https://nvd.nist.gov/vuln/detail/CVE-2022-3294)']

### Moderate
  
linux-aws - ['[CVE-2022-3707](https://nvd.nist.gov/vuln/detail/CVE-2022-3707)', '[CVE-2022-29901](https://nvd.nist.gov/vuln/detail/CVE-2022-29901)', '[CVE-2023-26545](https://nvd.nist.gov/vuln/detail/CVE-2023-26545)']
  
linux-esx - ['[CVE-2022-3707](https://nvd.nist.gov/vuln/detail/CVE-2022-3707)', '[CVE-2022-29901](https://nvd.nist.gov/vuln/detail/CVE-2022-29901)', '[CVE-2023-26545](https://nvd.nist.gov/vuln/detail/CVE-2023-26545)']
  
linux - ['[CVE-2022-3707](https://nvd.nist.gov/vuln/detail/CVE-2022-3707)', '[CVE-2023-26545](https://nvd.nist.gov/vuln/detail/CVE-2023-26545)', '[CVE-2023-1829](https://nvd.nist.gov/vuln/detail/CVE-2023-1829)', '[CVE-2023-1079](https://nvd.nist.gov/vuln/detail/CVE-2023-1079)', '[CVE-2023-0459](https://nvd.nist.gov/vuln/detail/CVE-2023-0459)', '[CVE-2023-2162](https://nvd.nist.gov/vuln/detail/CVE-2023-2162)', '[CVE-2022-29901](https://nvd.nist.gov/vuln/detail/CVE-2022-29901)', '[CVE-2023-32269](https://nvd.nist.gov/vuln/detail/CVE-2023-32269)']
  
linux-rt - ['[CVE-2022-3707](https://nvd.nist.gov/vuln/detail/CVE-2022-3707)', '[CVE-2022-29901](https://nvd.nist.gov/vuln/detail/CVE-2022-29901)', '[CVE-2023-26545](https://nvd.nist.gov/vuln/detail/CVE-2023-26545)']
  
linux-secure - ['[CVE-2022-3707](https://nvd.nist.gov/vuln/detail/CVE-2022-3707)', '[CVE-2022-29901](https://nvd.nist.gov/vuln/detail/CVE-2022-29901)', '[CVE-2023-26545](https://nvd.nist.gov/vuln/detail/CVE-2023-26545)']
  
kubernetes - ['[CVE-2022-3162](https://nvd.nist.gov/vuln/detail/CVE-2022-3162)']

### Low
  
linux - ['[CVE-2023-1513](https://nvd.nist.gov/vuln/detail/CVE-2023-1513)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-esx', 'linux', 'linux-rt', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-aws-4.19.277-1.ph3.x86_64.rpm | size : 17M , sha256 : 78aa6b014c1977d03573e8be4d538b402d9e2927fdcd03481b2bf9fb7a5bafe1 , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-aws-devel-4.19.277-1.ph3.x86_64.rpm | size : 17M , sha256 : f9031ce6217092b48894bef200383490d3d322835a5be0bdb8f2745cc5040eae , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-aws-docs-4.19.277-1.ph3.x86_64.rpm | size : 8.2M , sha256 : bef6e8e587955d0b041a0dbae74da718875d370d6a34393860d721646318e7f3 , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-aws-drivers-gpu-4.19.277-1.ph3.x86_64.rpm | size : 1.6M , sha256 : c926985bf5524b25c407f4c748bf073275b76e8fe0f0fd77e285ec5d244303d6 , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-aws-hmacgen-4.19.277-1.ph3.x86_64.rpm | size : 28K , sha256 : 66349a5e959e95fb77ce26c5f78cbb57cbf0a72cb774291b597b392030135298 , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-aws-oprofile-4.19.277-1.ph3.x86_64.rpm | size : 44K , sha256 : 2db1a9bd54cdd5c90b9c022397f3aea96eba5aaad8680c8f746f47a7af565082 , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-aws-sound-4.19.277-1.ph3.x86_64.rpm | size : 260K , sha256 : 6dfa0f1cfbc5c1f0319d33861dc4e9719a49f76588e9cca85acdd50771728864 , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-esx-4.19.277-1.ph3.x86_64.rpm | size : 11M , sha256 : 5adb033936a384603e543baf46a726e7e2bc573eee93fe9cd5e893ad46b2cf9f , build time : Wed, 29 Mar 2023 17:53:23 UTC
  
linux-esx-devel-4.19.277-1.ph3.x86_64.rpm | size : 13M , sha256 : 8eb3b9cf8cb4157ed813befa28f1a91c592fd4580d57804ec1a0ebdf75f7b766 , build time : Wed, 29 Mar 2023 16:59:08 UTC
  
linux-esx-docs-4.19.277-1.ph3.x86_64.rpm | size : 8.3M , sha256 : ac0f6faf2624da64544c9b48f33f7bc78c5b59e9977ad8aa58aac39e55e1244a , build time : Wed, 29 Mar 2023 16:59:08 UTC
  
linux-esx-hmacgen-4.19.277-1.ph3.x86_64.rpm | size : 48K , sha256 : ad710bdf8819aba58252b4efd062c1f1651c308c35969b5d6d8b4fa6c379ddf0 , build time : Wed, 29 Mar 2023 16:59:08 UTC
  
linux-4.19.277-1.ph3.x86_64.rpm | size : 23M , sha256 : a3bffd6da63ed34d7660816a5db29b59ab862b020836fe79902fa33ee08e3ab5 , build time : Wed, 29 Mar 2023 17:53:40 UTC
  
linux-api-headers-4.19.277-1.ph3.noarch.rpm | size : 1.4M , sha256 : f70a43ceb7ed213bee75370ca29872fbd3b277e74284464f1d09b71642f23c32 , build time : Wed, 29 Mar 2023 16:25:15 UTC
  
linux-aws-4.19.277-1.ph3.x86_64.rpm | size : 17M , sha256 : 78aa6b014c1977d03573e8be4d538b402d9e2927fdcd03481b2bf9fb7a5bafe1 , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-aws-devel-4.19.277-1.ph3.x86_64.rpm | size : 17M , sha256 : f9031ce6217092b48894bef200383490d3d322835a5be0bdb8f2745cc5040eae , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-aws-docs-4.19.277-1.ph3.x86_64.rpm | size : 8.2M , sha256 : bef6e8e587955d0b041a0dbae74da718875d370d6a34393860d721646318e7f3 , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-aws-drivers-gpu-4.19.277-1.ph3.x86_64.rpm | size : 1.6M , sha256 : c926985bf5524b25c407f4c748bf073275b76e8fe0f0fd77e285ec5d244303d6 , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-aws-hmacgen-4.19.277-1.ph3.x86_64.rpm | size : 28K , sha256 : 66349a5e959e95fb77ce26c5f78cbb57cbf0a72cb774291b597b392030135298 , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-aws-oprofile-4.19.277-1.ph3.x86_64.rpm | size : 44K , sha256 : 2db1a9bd54cdd5c90b9c022397f3aea96eba5aaad8680c8f746f47a7af565082 , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-aws-sound-4.19.277-1.ph3.x86_64.rpm | size : 260K , sha256 : 6dfa0f1cfbc5c1f0319d33861dc4e9719a49f76588e9cca85acdd50771728864 , build time : Wed, 29 Mar 2023 17:02:02 UTC
  
linux-devel-4.19.277-1.ph3.x86_64.rpm | size : 13M , sha256 : 4fa614172db33d88070e1102f9e0c98aaf370199a6ac1f475e919ecb98160416 , build time : Wed, 29 Mar 2023 17:05:10 UTC
  
linux-docs-4.19.277-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 7815e2ac0abf8840c998588b5e240bd5f64e510b22f68b26c519223a9ea5fd94 , build time : Wed, 29 Mar 2023 17:05:10 UTC
  
linux-drivers-gpu-4.19.277-1.ph3.x86_64.rpm | size : 1.6M , sha256 : f1e282af2731809dd2ed4bc95826c987feb89c6bdc8f2f477eee97b96204136e , build time : Wed, 29 Mar 2023 17:05:10 UTC
  
linux-drivers-intel-sgx-4.19.277-1.ph3.x86_64.rpm | size : 60K , sha256 : 52dc70e9c72260126038a4add774b0448eb690f3258ada7009eab07f54d9be63 , build time : Wed, 29 Mar 2023 17:05:10 UTC
  
linux-drivers-sound-4.19.277-1.ph3.x86_64.rpm | size : 568K , sha256 : 678f5c17b27bbd23a71012f907634ecb9f4e5584a5386d6551231b58f0fcc606 , build time : Wed, 29 Mar 2023 17:05:10 UTC
  
linux-esx-4.19.277-1.ph3.x86_64.rpm | size : 11M , sha256 : 5adb033936a384603e543baf46a726e7e2bc573eee93fe9cd5e893ad46b2cf9f , build time : Wed, 29 Mar 2023 17:53:23 UTC
  
linux-esx-devel-4.19.277-1.ph3.x86_64.rpm | size : 13M , sha256 : 8eb3b9cf8cb4157ed813befa28f1a91c592fd4580d57804ec1a0ebdf75f7b766 , build time : Wed, 29 Mar 2023 16:59:08 UTC
  
linux-esx-docs-4.19.277-1.ph3.x86_64.rpm | size : 8.3M , sha256 : ac0f6faf2624da64544c9b48f33f7bc78c5b59e9977ad8aa58aac39e55e1244a , build time : Wed, 29 Mar 2023 16:59:08 UTC
  
linux-esx-hmacgen-4.19.277-1.ph3.x86_64.rpm | size : 48K , sha256 : ad710bdf8819aba58252b4efd062c1f1651c308c35969b5d6d8b4fa6c379ddf0 , build time : Wed, 29 Mar 2023 16:59:08 UTC
  
linux-hmacgen-4.19.277-1.ph3.x86_64.rpm | size : 48K , sha256 : 2a98efc5a47ee465ed518e2c8bdba2bdd3537f477eebf9d36efc49f55a94b498 , build time : Wed, 29 Mar 2023 17:05:10 UTC
  
linux-oprofile-4.19.277-1.ph3.x86_64.rpm | size : 64K , sha256 : 89b4bbc138874eda1c5317a0f1b6d90cd3fc26a8ad8ae02861d0731354a5e71d , build time : Wed, 29 Mar 2023 17:05:10 UTC
  
linux-python3-perf-4.19.277-1.ph3.x86_64.rpm | size : 172K , sha256 : e58e00396fb89cee1dbcd3670a3954f728ec651292c4d737dcfbb670bde3c0a8 , build time : Wed, 29 Mar 2023 17:05:10 UTC
  
linux-rt-4.19.277-1.ph3.x86_64.rpm | size : 22M , sha256 : a29c7f267611381ef16a77ca15b6019ae11f38943625f139479b9340e76be94e , build time : Wed, 29 Mar 2023 17:55:53 UTC
  
linux-rt-devel-4.19.277-1.ph3.x86_64.rpm | size : 13M , sha256 : 7a513ff65bb0a97f076f5519274147d5e30a4b0d35681ea31cc96c5f9005c8e6 , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-docs-4.19.277-1.ph3.x86_64.rpm | size : 8.2M , sha256 : e47af58dcef9318d2b0aa9503869e370b24fc0e3861192e3ddcb6b21f8d2a72c , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.277-1.ph3.x86_64.rpm | size : 216K , sha256 : 1203e4fd02d91ca1f7ec95287592fc397f25868d04e66902bc3bf7dd233b3053 , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.277-1.ph3.x86_64.rpm | size : 220K , sha256 : bb9c4ed4be0e0432193385d7f4b90e3e3300d3e9c11ef07c65cc53b7148668e4 , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.277-1.ph3.x86_64.rpm | size : 224K , sha256 : 6bb1cd34667d0dd87536a9747bdaf10625c2dd38b54d7d66c5ec2f61942184dc , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.277-1.ph3.x86_64.rpm | size : 80K , sha256 : 92bf2f15b02ffbfe4b6e68784e2a81efe317ff9ecccb277fa8abec2f498cd443 , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.277-1.ph3.x86_64.rpm | size : 88K , sha256 : fc2730524647d71602a8bec71d0eb1b3e0a78153d0fe217ae2389ebd92b4109c , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.277-1.ph3.x86_64.rpm | size : 88K , sha256 : 4a77b574c57bbc62c5f969e479ee16be702f06aece2b2deeca201f999e25e33c , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.277-1.ph3.x86_64.rpm | size : 96K , sha256 : 86b205c67f134387ed9d5dbc7a4dda7bb7763cece9fea3e109077f3efa91e03e , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.277-1.ph3.x86_64.rpm | size : 416K , sha256 : 51ff48dd0232749e79ec2c4bab8f842db77368fbfca3eba9f3a5c02c961fda2b , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.277-1.ph3.x86_64.rpm | size : 344K , sha256 : 7c82f48437b54476e99085a91642e5ea4b6e699fbc26ca033d51bdf0ba7cc6a7 , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.277-1.ph3.x86_64.rpm | size : 368K , sha256 : 025741791203f8ff440e683f6f90dd111efa18b0869b470f5d4246ea0c6bf56e , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.277-1.ph3.x86_64.rpm | size : 376K , sha256 : 9df154b627c1457b2c4d4b9652ebb89c169441b9009805542435949b92a8d5d9 , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-secure-4.19.277-1.ph3.x86_64.rpm | size : 24M , sha256 : 28fafcdc73cddb7b84333bbb5331d984f6bf10ef23eeec31d59583d2ee573b15 , build time : Wed, 29 Mar 2023 17:54:37 UTC
  
linux-secure-devel-4.19.277-1.ph3.x86_64.rpm | size : 13M , sha256 : 2b2b0134bf7e45ac1ccc0393f147000c714686b98d335e4a8b78dc311004824a , build time : Wed, 29 Mar 2023 17:02:01 UTC
  
linux-secure-docs-4.19.277-1.ph3.x86_64.rpm | size : 8.2M , sha256 : e8ae4fd1a692c0b6f52f0a3eb7758bc67b904db35f074cd0ada1c2fd921c98b5 , build time : Wed, 29 Mar 2023 17:02:01 UTC
  
linux-secure-hmacgen-4.19.277-1.ph3.x86_64.rpm | size : 36K , sha256 : 3ae5b8774ce961263106f677a8931883f582686df384a51109e9b8988ebfc695 , build time : Wed, 29 Mar 2023 17:02:01 UTC
  
linux-secure-lkcm-4.19.277-1.ph3.x86_64.rpm | size : 40K , sha256 : 26f69b103b9d08180ac795463c08643c8c3f7770f6c8f20d3005199b8022f1a7 , build time : Wed, 29 Mar 2023 17:02:01 UTC
  
linux-tools-4.19.277-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 2468d57b6c27877f84656c67dfb3e54af2112107e58900be56d2ed2814dd960a , build time : Wed, 29 Mar 2023 17:05:10 UTC
  
linux-rt-4.19.277-1.ph3.x86_64.rpm | size : 22M , sha256 : a29c7f267611381ef16a77ca15b6019ae11f38943625f139479b9340e76be94e , build time : Wed, 29 Mar 2023 17:55:53 UTC
  
linux-rt-devel-4.19.277-1.ph3.x86_64.rpm | size : 13M , sha256 : 7a513ff65bb0a97f076f5519274147d5e30a4b0d35681ea31cc96c5f9005c8e6 , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-docs-4.19.277-1.ph3.x86_64.rpm | size : 8.2M , sha256 : e47af58dcef9318d2b0aa9503869e370b24fc0e3861192e3ddcb6b21f8d2a72c , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.277-1.ph3.x86_64.rpm | size : 216K , sha256 : 1203e4fd02d91ca1f7ec95287592fc397f25868d04e66902bc3bf7dd233b3053 , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.277-1.ph3.x86_64.rpm | size : 220K , sha256 : bb9c4ed4be0e0432193385d7f4b90e3e3300d3e9c11ef07c65cc53b7148668e4 , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.277-1.ph3.x86_64.rpm | size : 224K , sha256 : 6bb1cd34667d0dd87536a9747bdaf10625c2dd38b54d7d66c5ec2f61942184dc , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.277-1.ph3.x86_64.rpm | size : 80K , sha256 : 92bf2f15b02ffbfe4b6e68784e2a81efe317ff9ecccb277fa8abec2f498cd443 , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.277-1.ph3.x86_64.rpm | size : 88K , sha256 : fc2730524647d71602a8bec71d0eb1b3e0a78153d0fe217ae2389ebd92b4109c , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.277-1.ph3.x86_64.rpm | size : 88K , sha256 : 4a77b574c57bbc62c5f969e479ee16be702f06aece2b2deeca201f999e25e33c , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.277-1.ph3.x86_64.rpm | size : 96K , sha256 : 86b205c67f134387ed9d5dbc7a4dda7bb7763cece9fea3e109077f3efa91e03e , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.277-1.ph3.x86_64.rpm | size : 416K , sha256 : 51ff48dd0232749e79ec2c4bab8f842db77368fbfca3eba9f3a5c02c961fda2b , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.277-1.ph3.x86_64.rpm | size : 344K , sha256 : 7c82f48437b54476e99085a91642e5ea4b6e699fbc26ca033d51bdf0ba7cc6a7 , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.277-1.ph3.x86_64.rpm | size : 368K , sha256 : 025741791203f8ff440e683f6f90dd111efa18b0869b470f5d4246ea0c6bf56e , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.277-1.ph3.x86_64.rpm | size : 376K , sha256 : 9df154b627c1457b2c4d4b9652ebb89c169441b9009805542435949b92a8d5d9 , build time : Wed, 29 Mar 2023 17:05:21 UTC
  
linux-secure-4.19.277-1.ph3.x86_64.rpm | size : 24M , sha256 : 28fafcdc73cddb7b84333bbb5331d984f6bf10ef23eeec31d59583d2ee573b15 , build time : Wed, 29 Mar 2023 17:54:37 UTC
  
linux-secure-devel-4.19.277-1.ph3.x86_64.rpm | size : 13M , sha256 : 2b2b0134bf7e45ac1ccc0393f147000c714686b98d335e4a8b78dc311004824a , build time : Wed, 29 Mar 2023 17:02:01 UTC
  
linux-secure-docs-4.19.277-1.ph3.x86_64.rpm | size : 8.2M , sha256 : e8ae4fd1a692c0b6f52f0a3eb7758bc67b904db35f074cd0ada1c2fd921c98b5 , build time : Wed, 29 Mar 2023 17:02:01 UTC
  
linux-secure-hmacgen-4.19.277-1.ph3.x86_64.rpm | size : 36K , sha256 : 3ae5b8774ce961263106f677a8931883f582686df384a51109e9b8988ebfc695 , build time : Wed, 29 Mar 2023 17:02:01 UTC
  
linux-secure-lkcm-4.19.277-1.ph3.x86_64.rpm | size : 40K , sha256 : 26f69b103b9d08180ac795463c08643c8c3f7770f6c8f20d3005199b8022f1a7 , build time : Wed, 29 Mar 2023 17:02:01 UTC
  
kubernetes-1.23.2-9.ph3.x86_64.rpm | size : 149M , sha256 : fc131d200631a97d30da14434380aa1a8fe672aced50918fa6ec1c4d8ac4ddb0 , build time : Wed, 29 Mar 2023 16:47:02 UTC
  
kubernetes-kubeadm-1.23.2-9.ph3.x86_64.rpm | size : 13M , sha256 : 7c36b306f14121a50325c0c1f02e60da09972a63c2762f631c293eec1488ee86 , build time : Wed, 29 Mar 2023 16:47:02 UTC
  
kubernetes-pause-1.23.2-9.ph3.x86_64.rpm | size : 284K , sha256 : 46e9c2a5b555cffe94eee2683eb69b610b718b9f4cf3715722eb3bba81e0412b , build time : Wed, 29 Mar 2023 16:47:02 UTC
