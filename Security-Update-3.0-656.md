



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0656
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-09-27
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'linux-esx', 'linux-aws', 'linux', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
linux-rt - ['[CVE-2023-45871](https://nvd.nist.gov/vuln/detail/CVE-2023-45871)']
  
linux-esx - ['[CVE-2023-45871](https://nvd.nist.gov/vuln/detail/CVE-2023-45871)']
  
linux-aws - ['[CVE-2023-45871](https://nvd.nist.gov/vuln/detail/CVE-2023-45871)']
  
linux - ['[CVE-2023-45871](https://nvd.nist.gov/vuln/detail/CVE-2023-45871)']
  
linux-secure - ['[CVE-2023-45871](https://nvd.nist.gov/vuln/detail/CVE-2023-45871)']

### Important
  
linux-rt - ['[CVE-2023-4623](https://nvd.nist.gov/vuln/detail/CVE-2023-4623)', '[CVE-2023-4207](https://nvd.nist.gov/vuln/detail/CVE-2023-4207)', '[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)', '[CVE-2023-4921](https://nvd.nist.gov/vuln/detail/CVE-2023-4921)']
  
linux-esx - ['[CVE-2023-4623](https://nvd.nist.gov/vuln/detail/CVE-2023-4623)', '[CVE-2023-4207](https://nvd.nist.gov/vuln/detail/CVE-2023-4207)', '[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)', '[CVE-2023-4921](https://nvd.nist.gov/vuln/detail/CVE-2023-4921)']
  
linux-aws - ['[CVE-2023-4623](https://nvd.nist.gov/vuln/detail/CVE-2023-4623)', '[CVE-2023-4207](https://nvd.nist.gov/vuln/detail/CVE-2023-4207)', '[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)', '[CVE-2023-4921](https://nvd.nist.gov/vuln/detail/CVE-2023-4921)']
  
linux - ['[CVE-2023-4623](https://nvd.nist.gov/vuln/detail/CVE-2023-4623)', '[CVE-2023-4207](https://nvd.nist.gov/vuln/detail/CVE-2023-4207)', '[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)', '[CVE-2023-42753](https://nvd.nist.gov/vuln/detail/CVE-2023-42753)', '[CVE-2023-4921](https://nvd.nist.gov/vuln/detail/CVE-2023-4921)']
  
linux-secure - ['[CVE-2023-4623](https://nvd.nist.gov/vuln/detail/CVE-2023-4623)', '[CVE-2023-4207](https://nvd.nist.gov/vuln/detail/CVE-2023-4207)', '[CVE-2023-4622](https://nvd.nist.gov/vuln/detail/CVE-2023-4622)', '[CVE-2023-4921](https://nvd.nist.gov/vuln/detail/CVE-2023-4921)']

### Moderate
  
linux-rt - ['[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-42755](https://nvd.nist.gov/vuln/detail/CVE-2023-42755)']
  
linux-esx - ['[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-42755](https://nvd.nist.gov/vuln/detail/CVE-2023-42755)']
  
linux-aws - ['[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-42755](https://nvd.nist.gov/vuln/detail/CVE-2023-42755)']
  
linux - ['[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-42755](https://nvd.nist.gov/vuln/detail/CVE-2023-42755)']
  
linux-secure - ['[CVE-2023-3772](https://nvd.nist.gov/vuln/detail/CVE-2023-3772)', '[CVE-2023-42755](https://nvd.nist.gov/vuln/detail/CVE-2023-42755)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-esx', 'linux-aws', 'linux', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-4.19.295-1.ph3.x86_64.rpm | size : 21M , sha256 : 1649070188a80094420f2768e80402c476bd24c5a3a7dda6acc913b21e0433ab , build time : Wed, 27 Sep 2023 03:37:01 UTC
  
linux-rt-devel-4.19.295-1.ph3.x86_64.rpm | size : 13M , sha256 : 048e881943c3982c204da99e9e23466f753e4508f43893eab68115406615b8e3 , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-docs-4.19.295-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 47d0377f6d1551237a1487bf2381a440eda78e6b3c05d1c422d92b3212e65d6d , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.295-1.ph3.x86_64.rpm | size : 220K , sha256 : ff46637595c05f53336db57f3d0dd27af2f4ef6dc28d18a2ef5cea1591715448 , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.295-1.ph3.x86_64.rpm | size : 220K , sha256 : fa46473233990fb40033472493cc86b81ae7b663ecc176fc91f37d0381e88f0a , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.295-1.ph3.x86_64.rpm | size : 224K , sha256 : 654fe1581f2795af44175c8d3bcb8e06d6f4264a1c4dcd16630afe748659daa9 , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.295-1.ph3.x86_64.rpm | size : 228K , sha256 : 45e115d127c3c8a5643bc82b8378297ec937edc39ae665af420a7fbb74a858df , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.295-1.ph3.x86_64.rpm | size : 80K , sha256 : 597f2a70c98492b2d6e2339b86c48823fc8e66c08dc7032ab0d7093d8febb72b , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.295-1.ph3.x86_64.rpm | size : 92K , sha256 : 1737202ef978ce14bbf5cd1c0fdffccdcc0b9fa8ad0e843ebf5b74eae95beccb , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.295-1.ph3.x86_64.rpm | size : 92K , sha256 : 1e85ccb3c06fd15824089fcf51385ee18282e871614c67194eb77f7e9af465b1 , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.295-1.ph3.x86_64.rpm | size : 100K , sha256 : 38b395004085d8d86adbe96568460c94ec36e339bae361aded5b4dc830ac7a8e , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.295-1.ph3.x86_64.rpm | size : 104K , sha256 : aa230538c586919fc9b8781a9da9607e093531c770d10f17c940de41c4cafe9c , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.295-1.ph3.x86_64.rpm | size : 416K , sha256 : 5ee86dbccf9352b9d2e770ed43874600ecc27be4d5395ede5126c0440facb00b , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-ice-1.12.6-4.19.295-1.ph3.x86_64.rpm | size : 428K , sha256 : ad4d192a1e46438994c1e98cebe68c698e2e21e60e49b12bcd54396f1136bf91 , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.295-1.ph3.x86_64.rpm | size : 344K , sha256 : 327fc97539a28d1d6328a99005606ba08b889d80fcf859c69e85875b763374cb , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.295-1.ph3.x86_64.rpm | size : 372K , sha256 : 441fccefaabe9cfc1e7d0db1fd039cb980cf71189d8fab6cef4065be1dd7de2e , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.295-1.ph3.x86_64.rpm | size : 376K , sha256 : 7b447d5d56eb0d5dcce8a6910cdddbd8766c0b4508b5ccbf530e0ffd557a3b4c , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-esx-4.19.295-1.ph3.x86_64.rpm | size : 12M , sha256 : 051f5539b7e9a42b6c77f825d109ae1b0b3f00a9a64e35eb2edae04af4a83f09 , build time : Wed, 27 Sep 2023 03:36:34 UTC
  
linux-esx-devel-4.19.295-1.ph3.x86_64.rpm | size : 13M , sha256 : 85ba7498f1388026f85e474c47fee831fc73145b871211915c44bad5a19a4d7f , build time : Wed, 27 Sep 2023 02:50:27 UTC
  
linux-esx-docs-4.19.295-1.ph3.x86_64.rpm | size : 8.3M , sha256 : ada8387fd9879dadd0532656878e44254e0a1f8350e57aeb8d95e9bb36fd6c26 , build time : Wed, 27 Sep 2023 02:50:27 UTC
  
linux-esx-hmacgen-4.19.295-1.ph3.x86_64.rpm | size : 52K , sha256 : 867e01419d7b2cc37d707d9c21c69172b5e0ad274f07cb5b9683b2d05fd178d8 , build time : Wed, 27 Sep 2023 02:50:27 UTC
  
linux-aws-4.19.295-1.ph3.x86_64.rpm | size : 17M , sha256 : d94b6d7ba7b836a3877aaca2545aaa1bf3126905735447bc15f2ec9eec4101ca , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-aws-devel-4.19.295-1.ph3.x86_64.rpm | size : 17M , sha256 : 170c9c0fcd0f7bf153e515df85c2ccb9967dfb8c3f3399686f5a2fdc36f393cd , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-aws-docs-4.19.295-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 4774c1a4440881fcd9e710ec68347c70998245e70df7bb03b509f192e4b5e25c , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-aws-drivers-gpu-4.19.295-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 65c9fc2342aa66beae048afc4965ac48a0c8aebed0fdb8e9f6b0cf17f5f754f9 , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-aws-hmacgen-4.19.295-1.ph3.x86_64.rpm | size : 32K , sha256 : bc26c8dfaa2618a64f2d9e626af6805fb6f9282f31a00445fe26e3381a248a2f , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-aws-oprofile-4.19.295-1.ph3.x86_64.rpm | size : 48K , sha256 : 0f10b3812ad34829ec602439109fad5e1d762612f5bd4ffc7bdca50d1f46a1bc , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-aws-sound-4.19.295-1.ph3.x86_64.rpm | size : 260K , sha256 : 66606b53140f53cb028474e17e5c44db2e5ad931544ef46e2f7c75cb34a02ded , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-4.19.295-1.ph3.x86_64.rpm | size : 23M , sha256 : 32734958d3033c0a43da74dfd900144cf28af3d79ebf67fdaabc727593db4398 , build time : Wed, 27 Sep 2023 03:36:34 UTC
  
linux-api-headers-4.19.295-1.ph3.noarch.rpm | size : 1.4M , sha256 : dea945d079f1cee29c74c36bf6784b185cb525bcf4c2325842fbc148d8f71a4c , build time : Wed, 27 Sep 2023 02:18:13 UTC
  
linux-aws-4.19.295-1.ph3.x86_64.rpm | size : 17M , sha256 : d94b6d7ba7b836a3877aaca2545aaa1bf3126905735447bc15f2ec9eec4101ca , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-aws-devel-4.19.295-1.ph3.x86_64.rpm | size : 17M , sha256 : 170c9c0fcd0f7bf153e515df85c2ccb9967dfb8c3f3399686f5a2fdc36f393cd , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-aws-docs-4.19.295-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 4774c1a4440881fcd9e710ec68347c70998245e70df7bb03b509f192e4b5e25c , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-aws-drivers-gpu-4.19.295-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 65c9fc2342aa66beae048afc4965ac48a0c8aebed0fdb8e9f6b0cf17f5f754f9 , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-aws-hmacgen-4.19.295-1.ph3.x86_64.rpm | size : 32K , sha256 : bc26c8dfaa2618a64f2d9e626af6805fb6f9282f31a00445fe26e3381a248a2f , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-aws-oprofile-4.19.295-1.ph3.x86_64.rpm | size : 48K , sha256 : 0f10b3812ad34829ec602439109fad5e1d762612f5bd4ffc7bdca50d1f46a1bc , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-aws-sound-4.19.295-1.ph3.x86_64.rpm | size : 260K , sha256 : 66606b53140f53cb028474e17e5c44db2e5ad931544ef46e2f7c75cb34a02ded , build time : Wed, 27 Sep 2023 02:52:22 UTC
  
linux-devel-4.19.295-1.ph3.x86_64.rpm | size : 13M , sha256 : dcf2857b63917c10f4cfc06ca07364c15bc5f5cb9b986790ff253464ba552822 , build time : Wed, 27 Sep 2023 02:55:32 UTC
  
linux-docs-4.19.295-1.ph3.x86_64.rpm | size : 8.3M , sha256 : dbbb0889d2c3a0415d9acae74f49e6d0310cf0066a667cec56e04da060f5d667 , build time : Wed, 27 Sep 2023 02:55:32 UTC
  
linux-drivers-gpu-4.19.295-1.ph3.x86_64.rpm | size : 1.6M , sha256 : cab88a0abc5bcea5c2b60f7e36fe060fc6ae20ad7dccdc26561998cf1d46aa8f , build time : Wed, 27 Sep 2023 02:55:32 UTC
  
linux-drivers-intel-sgx-4.19.295-1.ph3.x86_64.rpm | size : 60K , sha256 : f136122ef47d367372f211bd35a5352468edeb7425e04a2e9ada395aa395c52e , build time : Wed, 27 Sep 2023 02:55:32 UTC
  
linux-drivers-sound-4.19.295-1.ph3.x86_64.rpm | size : 572K , sha256 : 42f16dac1e84e988fb50025429d18371ff25c6a6f201e3f45f6d3c4d8fcfbfe8 , build time : Wed, 27 Sep 2023 02:55:32 UTC
  
linux-esx-4.19.295-1.ph3.x86_64.rpm | size : 12M , sha256 : 051f5539b7e9a42b6c77f825d109ae1b0b3f00a9a64e35eb2edae04af4a83f09 , build time : Wed, 27 Sep 2023 03:36:34 UTC
  
linux-esx-devel-4.19.295-1.ph3.x86_64.rpm | size : 13M , sha256 : 85ba7498f1388026f85e474c47fee831fc73145b871211915c44bad5a19a4d7f , build time : Wed, 27 Sep 2023 02:50:27 UTC
  
linux-esx-docs-4.19.295-1.ph3.x86_64.rpm | size : 8.3M , sha256 : ada8387fd9879dadd0532656878e44254e0a1f8350e57aeb8d95e9bb36fd6c26 , build time : Wed, 27 Sep 2023 02:50:27 UTC
  
linux-esx-hmacgen-4.19.295-1.ph3.x86_64.rpm | size : 52K , sha256 : 867e01419d7b2cc37d707d9c21c69172b5e0ad274f07cb5b9683b2d05fd178d8 , build time : Wed, 27 Sep 2023 02:50:27 UTC
  
linux-hmacgen-4.19.295-1.ph3.x86_64.rpm | size : 52K , sha256 : dcab43a3dddf089cb611a7f1cf307fde7b6b7b028f36a28e23e552b5cf2ad8b5 , build time : Wed, 27 Sep 2023 02:55:32 UTC
  
linux-oprofile-4.19.295-1.ph3.x86_64.rpm | size : 68K , sha256 : 139635f31452fc75ac3e0ecd31f6e574af2464d679ccd9cbfab0f793de71c69f , build time : Wed, 27 Sep 2023 02:55:32 UTC
  
linux-python3-perf-4.19.295-1.ph3.x86_64.rpm | size : 172K , sha256 : 14ff8c4dbe2925fb55be50ada0f2ef5bb842ec2a90514846d4edb461200cca17 , build time : Wed, 27 Sep 2023 02:55:32 UTC
  
linux-rt-4.19.295-1.ph3.x86_64.rpm | size : 21M , sha256 : 1649070188a80094420f2768e80402c476bd24c5a3a7dda6acc913b21e0433ab , build time : Wed, 27 Sep 2023 03:37:01 UTC
  
linux-rt-devel-4.19.295-1.ph3.x86_64.rpm | size : 13M , sha256 : 048e881943c3982c204da99e9e23466f753e4508f43893eab68115406615b8e3 , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-docs-4.19.295-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 47d0377f6d1551237a1487bf2381a440eda78e6b3c05d1c422d92b3212e65d6d , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.295-1.ph3.x86_64.rpm | size : 220K , sha256 : ff46637595c05f53336db57f3d0dd27af2f4ef6dc28d18a2ef5cea1591715448 , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.295-1.ph3.x86_64.rpm | size : 220K , sha256 : fa46473233990fb40033472493cc86b81ae7b663ecc176fc91f37d0381e88f0a , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.295-1.ph3.x86_64.rpm | size : 224K , sha256 : 654fe1581f2795af44175c8d3bcb8e06d6f4264a1c4dcd16630afe748659daa9 , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.295-1.ph3.x86_64.rpm | size : 228K , sha256 : 45e115d127c3c8a5643bc82b8378297ec937edc39ae665af420a7fbb74a858df , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.295-1.ph3.x86_64.rpm | size : 80K , sha256 : 597f2a70c98492b2d6e2339b86c48823fc8e66c08dc7032ab0d7093d8febb72b , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.295-1.ph3.x86_64.rpm | size : 92K , sha256 : 1737202ef978ce14bbf5cd1c0fdffccdcc0b9fa8ad0e843ebf5b74eae95beccb , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.295-1.ph3.x86_64.rpm | size : 92K , sha256 : 1e85ccb3c06fd15824089fcf51385ee18282e871614c67194eb77f7e9af465b1 , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.295-1.ph3.x86_64.rpm | size : 100K , sha256 : 38b395004085d8d86adbe96568460c94ec36e339bae361aded5b4dc830ac7a8e , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.295-1.ph3.x86_64.rpm | size : 104K , sha256 : aa230538c586919fc9b8781a9da9607e093531c770d10f17c940de41c4cafe9c , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.295-1.ph3.x86_64.rpm | size : 416K , sha256 : 5ee86dbccf9352b9d2e770ed43874600ecc27be4d5395ede5126c0440facb00b , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-ice-1.12.6-4.19.295-1.ph3.x86_64.rpm | size : 428K , sha256 : ad4d192a1e46438994c1e98cebe68c698e2e21e60e49b12bcd54396f1136bf91 , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.295-1.ph3.x86_64.rpm | size : 344K , sha256 : 327fc97539a28d1d6328a99005606ba08b889d80fcf859c69e85875b763374cb , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.295-1.ph3.x86_64.rpm | size : 372K , sha256 : 441fccefaabe9cfc1e7d0db1fd039cb980cf71189d8fab6cef4065be1dd7de2e , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.295-1.ph3.x86_64.rpm | size : 376K , sha256 : 7b447d5d56eb0d5dcce8a6910cdddbd8766c0b4508b5ccbf530e0ffd557a3b4c , build time : Wed, 27 Sep 2023 02:55:59 UTC
  
linux-secure-4.19.295-1.ph3.x86_64.rpm | size : 24M , sha256 : 0a10ee205c8ce28e54982b891407a6ff20dc4b63b6ebeb5f8bf667c9997be86c , build time : Wed, 27 Sep 2023 03:35:47 UTC
  
linux-secure-devel-4.19.295-1.ph3.x86_64.rpm | size : 13M , sha256 : 5760b904a34c9a3e8c7d905d5699c8b21a62111fa20d21fa22b81921215c075e , build time : Wed, 27 Sep 2023 02:52:07 UTC
  
linux-secure-docs-4.19.295-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 632ec597f2cf312332b644b1c2adc057819082fe7b477b24ec6109f57044e4ac , build time : Wed, 27 Sep 2023 02:52:07 UTC
  
linux-secure-hmacgen-4.19.295-1.ph3.x86_64.rpm | size : 40K , sha256 : 88fff096662f2a2c436c80bd0f5db75ab285fd73475e8279c16ccf6f4df7c16a , build time : Wed, 27 Sep 2023 02:52:07 UTC
  
linux-secure-lkcm-4.19.295-1.ph3.x86_64.rpm | size : 40K , sha256 : c6886272cab2fd461237f19842785f14c817a79ea6c284d6ac2560d42c70169d , build time : Wed, 27 Sep 2023 02:52:07 UTC
  
linux-tools-4.19.295-1.ph3.x86_64.rpm | size : 9.8M , sha256 : e25352028ebad7ab9c32dc6837fcc9ff3094944dc4704ba259d5a4a3dc171266 , build time : Wed, 27 Sep 2023 02:55:32 UTC
  
linux-secure-4.19.295-1.ph3.x86_64.rpm | size : 24M , sha256 : 0a10ee205c8ce28e54982b891407a6ff20dc4b63b6ebeb5f8bf667c9997be86c , build time : Wed, 27 Sep 2023 03:35:47 UTC
  
linux-secure-devel-4.19.295-1.ph3.x86_64.rpm | size : 13M , sha256 : 5760b904a34c9a3e8c7d905d5699c8b21a62111fa20d21fa22b81921215c075e , build time : Wed, 27 Sep 2023 02:52:07 UTC
  
linux-secure-docs-4.19.295-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 632ec597f2cf312332b644b1c2adc057819082fe7b477b24ec6109f57044e4ac , build time : Wed, 27 Sep 2023 02:52:07 UTC
  
linux-secure-hmacgen-4.19.295-1.ph3.x86_64.rpm | size : 40K , sha256 : 88fff096662f2a2c436c80bd0f5db75ab285fd73475e8279c16ccf6f4df7c16a , build time : Wed, 27 Sep 2023 02:52:07 UTC
  
linux-secure-lkcm-4.19.295-1.ph3.x86_64.rpm | size : 40K , sha256 : c6886272cab2fd461237f19842785f14c817a79ea6c284d6ac2560d42c70169d , build time : Wed, 27 Sep 2023 02:52:07 UTC
