



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0608
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-07-05
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'linux-esx', 'coredns', 'nerdctl', 'linux-aws', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2023-28466](https://nvd.nist.gov/vuln/detail/CVE-2023-28466)']
  
linux-esx - ['[CVE-2023-28466](https://nvd.nist.gov/vuln/detail/CVE-2023-28466)']
  
coredns - ['[CVE-2018-1098](https://nvd.nist.gov/vuln/detail/CVE-2018-1098)', '[CVE-2020-15114](https://nvd.nist.gov/vuln/detail/CVE-2020-15114)', '[CVE-2020-15115](https://nvd.nist.gov/vuln/detail/CVE-2020-15115)', '[CVE-2020-15113](https://nvd.nist.gov/vuln/detail/CVE-2020-15113)']
  
nerdctl - ['[CVE-2023-27561](https://nvd.nist.gov/vuln/detail/CVE-2023-27561)', '[CVE-2023-25173](https://nvd.nist.gov/vuln/detail/CVE-2023-25173)', '[CVE-2023-28642](https://nvd.nist.gov/vuln/detail/CVE-2023-28642)', '[CVE-2019-19921](https://nvd.nist.gov/vuln/detail/CVE-2019-19921)']
  
linux-aws - ['[CVE-2023-35788](https://nvd.nist.gov/vuln/detail/CVE-2023-35788)', '[CVE-2023-3141](https://nvd.nist.gov/vuln/detail/CVE-2023-3141)', '[CVE-2023-28466](https://nvd.nist.gov/vuln/detail/CVE-2023-28466)']
  
linux - ['[CVE-2023-35788](https://nvd.nist.gov/vuln/detail/CVE-2023-35788)', '[CVE-2023-3141](https://nvd.nist.gov/vuln/detail/CVE-2023-3141)', '[CVE-2023-28466](https://nvd.nist.gov/vuln/detail/CVE-2023-28466)']

### Moderate
  
coredns - ['[CVE-2020-15106](https://nvd.nist.gov/vuln/detail/CVE-2020-15106)', '[CVE-2020-15136](https://nvd.nist.gov/vuln/detail/CVE-2020-15136)', '[CVE-2023-0296](https://nvd.nist.gov/vuln/detail/CVE-2023-0296)', '[CVE-2018-1099](https://nvd.nist.gov/vuln/detail/CVE-2018-1099)', '[CVE-2020-15112](https://nvd.nist.gov/vuln/detail/CVE-2020-15112)']
  
nerdctl - ['[CVE-2023-25809](https://nvd.nist.gov/vuln/detail/CVE-2023-25809)', '[CVE-2022-23471](https://nvd.nist.gov/vuln/detail/CVE-2022-23471)', '[CVE-2023-25153](https://nvd.nist.gov/vuln/detail/CVE-2023-25153)']
  
linux-aws - ['[CVE-2023-3090](https://nvd.nist.gov/vuln/detail/CVE-2023-3090)']
  
linux - ['[CVE-2022-45887](https://nvd.nist.gov/vuln/detail/CVE-2022-45887)', '[CVE-2023-3090](https://nvd.nist.gov/vuln/detail/CVE-2023-3090)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-esx', 'linux-aws', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-4.19.285-1.ph3.x86_64.rpm | size : 21M , sha256 : 56d18ca42ff392abde6a5b5fe839c96dc8f876a73307e7b004ffcd12d20323d4 , build time : Wed, 05 Jul 2023 03:45:16 UTC
  
linux-rt-devel-4.19.285-1.ph3.x86_64.rpm | size : 13M , sha256 : 34e89d890e77aa2f401534aca261b61dd43c5f6cb8a39bd38086caff5765b48c , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-docs-4.19.285-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 1eac9dcd7e1fc54bb71cc066a28a97d3952c70fcc0ab84b34a29bfcaedb9185c , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.285-1.ph3.x86_64.rpm | size : 220K , sha256 : 73172e07325746dc69866e4d5a06c7d2438b349dd3c62c1e8c01568a4c904654 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.285-1.ph3.x86_64.rpm | size : 220K , sha256 : 9679033a957f90841b019cf80e77ede5a72bc5410c8a8155e9195c77db225645 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.285-1.ph3.x86_64.rpm | size : 224K , sha256 : 93191ded6466537ca26bec4f2d59550ccee2bd4d0ba9034d69fec95e3baaaeb1 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.285-1.ph3.x86_64.rpm | size : 80K , sha256 : 1911857e125473d4f164e37e6e063b9d1ea68d2623eda4dad0a84892092d3016 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.285-1.ph3.x86_64.rpm | size : 88K , sha256 : adfd8d1f38a79d3e2e9fc8618eae3a41d1aa46f334e6f34564011eda15d95ee3 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.285-1.ph3.x86_64.rpm | size : 88K , sha256 : b2b7ef7d0654fef67cf2798db11a6fd2f87cc2db9444765f1d43ce481b3739cc , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.285-1.ph3.x86_64.rpm | size : 100K , sha256 : 31f5ce03f8bf006ca7802aee5ce104b7ac89f1b3c6efdc7b1e572693dab425ba , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.285-1.ph3.x86_64.rpm | size : 416K , sha256 : 69d35f7e30adf2b68fe358d0dae1f43a5b561e85d79646fb8e8a209dfd7ddc98 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.285-1.ph3.x86_64.rpm | size : 344K , sha256 : a6dd3e51caf7cf2cd61ac99dac5bbd688400680a6ede02ec43dff5db5e076b86 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.285-1.ph3.x86_64.rpm | size : 372K , sha256 : 8359ddd29fd647fd2c9091728a8bae2eaefd347fdd1fe8bd26dbc6144f3ff163 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.285-1.ph3.x86_64.rpm | size : 376K , sha256 : edc7d9314cdab0fc8ccf25bcc40e0d2736f00096ef280f5f80d39cf5676c5a70 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-esx-4.19.285-1.ph3.x86_64.rpm | size : 11M , sha256 : afdd2e960483ababf530b7580a2c6e3dd9c05724d4d6fd8664b4f3ad29fd7bcd , build time : Wed, 05 Jul 2023 03:46:02 UTC
  
linux-esx-devel-4.19.285-1.ph3.x86_64.rpm | size : 13M , sha256 : c364b1a3e0fbd24b135d9cb16129bddd5e2df2074f5109f699f08087bef69854 , build time : Wed, 05 Jul 2023 02:55:33 UTC
  
linux-esx-docs-4.19.285-1.ph3.x86_64.rpm | size : 8.3M , sha256 : df9eee13743e19b3bf44af0a0e2e3e1de35d0e58dc7b90e4855a07442e52a665 , build time : Wed, 05 Jul 2023 02:55:33 UTC
  
linux-esx-hmacgen-4.19.285-1.ph3.x86_64.rpm | size : 48K , sha256 : 8700452c95b8ccdb5ee25cdf00d53469374906fd3d50defb8f0d848d94b47936 , build time : Wed, 05 Jul 2023 02:55:33 UTC
  
coredns-1.10.1-1.ph3.x86_64.rpm | size : 15M , sha256 : 0e2255d3b6cd054dc5629c089aa30833396e6b771540fc48355d3a6347e44dd4 , build time : Wed, 05 Jul 2023 02:29:25 UTC
  
nerdctl-1.4.0-1.ph3.x86_64.rpm | size : 8.7M , sha256 : 1d8edc09dd9df4190ff00ac6cf8263d77eed22fbc8b7b23d70e4f3d0c5e75987 , build time : Wed, 05 Jul 2023 02:25:41 UTC
  
linux-aws-4.19.285-1.ph3.x86_64.rpm | size : 17M , sha256 : 6bbd6a4b767579811dc6e54dbf955de0ed7265661e413ef5b150c5c31e04cd1f , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-aws-devel-4.19.285-1.ph3.x86_64.rpm | size : 17M , sha256 : 187555533aff349d3a1e87b62a1d7b6758b776828345b3b7428009448fdeff12 , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-aws-docs-4.19.285-1.ph3.x86_64.rpm | size : 8.2M , sha256 : e1fadb0bc231f601c904a7d9e3d98282c4034ffef8701cd097f578a915282782 , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-aws-drivers-gpu-4.19.285-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 90e1df0a420af27490e0aed55167824cca5ed8cd434c38f1a4e71c8b695dd5de , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-aws-hmacgen-4.19.285-1.ph3.x86_64.rpm | size : 32K , sha256 : 685774d30e109fb2736b59da8c6e67c66c971e2e362956695524d20cbafdb880 , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-aws-oprofile-4.19.285-1.ph3.x86_64.rpm | size : 44K , sha256 : 546564f6ff129234cd732e0ae51193818fb1b581b7cb56bf08b442d08fbed04f , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-aws-sound-4.19.285-1.ph3.x86_64.rpm | size : 260K , sha256 : bba722c2be7f6e01af93b4454c2efc2816ff1d5b429b2ff9127d3e74a18fed95 , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-4.19.285-1.ph3.x86_64.rpm | size : 23M , sha256 : 05cb582b18531b35d8b5841e401d2cfec56edc3fd766b858304a56e0fe2a5abe , build time : Wed, 05 Jul 2023 03:44:47 UTC
  
linux-api-headers-4.19.285-1.ph3.noarch.rpm | size : 1.4M , sha256 : f47022f419431fec27f7e94fc36c15c666b9816b652521aed4bb4d7346a76305 , build time : Wed, 05 Jul 2023 02:24:39 UTC
  
linux-aws-4.19.285-1.ph3.x86_64.rpm | size : 17M , sha256 : 6bbd6a4b767579811dc6e54dbf955de0ed7265661e413ef5b150c5c31e04cd1f , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-aws-devel-4.19.285-1.ph3.x86_64.rpm | size : 17M , sha256 : 187555533aff349d3a1e87b62a1d7b6758b776828345b3b7428009448fdeff12 , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-aws-docs-4.19.285-1.ph3.x86_64.rpm | size : 8.2M , sha256 : e1fadb0bc231f601c904a7d9e3d98282c4034ffef8701cd097f578a915282782 , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-aws-drivers-gpu-4.19.285-1.ph3.x86_64.rpm | size : 1.6M , sha256 : 90e1df0a420af27490e0aed55167824cca5ed8cd434c38f1a4e71c8b695dd5de , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-aws-hmacgen-4.19.285-1.ph3.x86_64.rpm | size : 32K , sha256 : 685774d30e109fb2736b59da8c6e67c66c971e2e362956695524d20cbafdb880 , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-aws-oprofile-4.19.285-1.ph3.x86_64.rpm | size : 44K , sha256 : 546564f6ff129234cd732e0ae51193818fb1b581b7cb56bf08b442d08fbed04f , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-aws-sound-4.19.285-1.ph3.x86_64.rpm | size : 260K , sha256 : bba722c2be7f6e01af93b4454c2efc2816ff1d5b429b2ff9127d3e74a18fed95 , build time : Wed, 05 Jul 2023 02:58:38 UTC
  
linux-devel-4.19.285-1.ph3.x86_64.rpm | size : 13M , sha256 : 2c237e8d01380be719b43d86534ff67c8eebb2bd01c1ae1691d0e33febe31b76 , build time : Wed, 05 Jul 2023 03:01:48 UTC
  
linux-docs-4.19.285-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 267f601afeb0da1a7fa96eac556bb36e2f3bc3a53d255bb1a06fae67965bb77b , build time : Wed, 05 Jul 2023 03:01:48 UTC
  
linux-drivers-gpu-4.19.285-1.ph3.x86_64.rpm | size : 1.6M , sha256 : ff8480cfa0a31fcff5ee615feaf201856f1527ef4b2fa7bc758d218d94138f58 , build time : Wed, 05 Jul 2023 03:01:48 UTC
  
linux-drivers-intel-sgx-4.19.285-1.ph3.x86_64.rpm | size : 60K , sha256 : 439f4a557e24833e3e37ead18850780d087d22c8b33e99d809bb9c8c3d1afe26 , build time : Wed, 05 Jul 2023 03:01:48 UTC
  
linux-drivers-sound-4.19.285-1.ph3.x86_64.rpm | size : 568K , sha256 : 8302e7c625724b3ad7824c85ee1848d6ac62624820a2eed2f7824317c5be7de3 , build time : Wed, 05 Jul 2023 03:01:48 UTC
  
linux-esx-4.19.285-1.ph3.x86_64.rpm | size : 11M , sha256 : afdd2e960483ababf530b7580a2c6e3dd9c05724d4d6fd8664b4f3ad29fd7bcd , build time : Wed, 05 Jul 2023 03:46:02 UTC
  
linux-esx-devel-4.19.285-1.ph3.x86_64.rpm | size : 13M , sha256 : c364b1a3e0fbd24b135d9cb16129bddd5e2df2074f5109f699f08087bef69854 , build time : Wed, 05 Jul 2023 02:55:33 UTC
  
linux-esx-docs-4.19.285-1.ph3.x86_64.rpm | size : 8.3M , sha256 : df9eee13743e19b3bf44af0a0e2e3e1de35d0e58dc7b90e4855a07442e52a665 , build time : Wed, 05 Jul 2023 02:55:33 UTC
  
linux-esx-hmacgen-4.19.285-1.ph3.x86_64.rpm | size : 48K , sha256 : 8700452c95b8ccdb5ee25cdf00d53469374906fd3d50defb8f0d848d94b47936 , build time : Wed, 05 Jul 2023 02:55:33 UTC
  
linux-hmacgen-4.19.285-1.ph3.x86_64.rpm | size : 52K , sha256 : e56eedd41bab5bf0e590629dcd8265eeb08ac4f0be722e8791818b8cf6bafe12 , build time : Wed, 05 Jul 2023 03:01:48 UTC
  
linux-oprofile-4.19.285-1.ph3.x86_64.rpm | size : 68K , sha256 : cccbe3ca8720663edf77acecb20c5a5a9ae1853732a8272488fa75fab1d46588 , build time : Wed, 05 Jul 2023 03:01:48 UTC
  
linux-python3-perf-4.19.285-1.ph3.x86_64.rpm | size : 172K , sha256 : e46912e39225037927d296cd310bbdfc72cef0093afb75171ffc949ebab2e81f , build time : Wed, 05 Jul 2023 03:01:48 UTC
  
linux-rt-4.19.285-1.ph3.x86_64.rpm | size : 21M , sha256 : 56d18ca42ff392abde6a5b5fe839c96dc8f876a73307e7b004ffcd12d20323d4 , build time : Wed, 05 Jul 2023 03:45:16 UTC
  
linux-rt-devel-4.19.285-1.ph3.x86_64.rpm | size : 13M , sha256 : 34e89d890e77aa2f401534aca261b61dd43c5f6cb8a39bd38086caff5765b48c , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-docs-4.19.285-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 1eac9dcd7e1fc54bb71cc066a28a97d3952c70fcc0ab84b34a29bfcaedb9185c , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.285-1.ph3.x86_64.rpm | size : 220K , sha256 : 73172e07325746dc69866e4d5a06c7d2438b349dd3c62c1e8c01568a4c904654 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.285-1.ph3.x86_64.rpm | size : 220K , sha256 : 9679033a957f90841b019cf80e77ede5a72bc5410c8a8155e9195c77db225645 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.285-1.ph3.x86_64.rpm | size : 224K , sha256 : 93191ded6466537ca26bec4f2d59550ccee2bd4d0ba9034d69fec95e3baaaeb1 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.285-1.ph3.x86_64.rpm | size : 80K , sha256 : 1911857e125473d4f164e37e6e063b9d1ea68d2623eda4dad0a84892092d3016 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.285-1.ph3.x86_64.rpm | size : 88K , sha256 : adfd8d1f38a79d3e2e9fc8618eae3a41d1aa46f334e6f34564011eda15d95ee3 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.285-1.ph3.x86_64.rpm | size : 88K , sha256 : b2b7ef7d0654fef67cf2798db11a6fd2f87cc2db9444765f1d43ce481b3739cc , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.285-1.ph3.x86_64.rpm | size : 100K , sha256 : 31f5ce03f8bf006ca7802aee5ce104b7ac89f1b3c6efdc7b1e572693dab425ba , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.285-1.ph3.x86_64.rpm | size : 416K , sha256 : 69d35f7e30adf2b68fe358d0dae1f43a5b561e85d79646fb8e8a209dfd7ddc98 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.285-1.ph3.x86_64.rpm | size : 344K , sha256 : a6dd3e51caf7cf2cd61ac99dac5bbd688400680a6ede02ec43dff5db5e076b86 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.285-1.ph3.x86_64.rpm | size : 372K , sha256 : 8359ddd29fd647fd2c9091728a8bae2eaefd347fdd1fe8bd26dbc6144f3ff163 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.285-1.ph3.x86_64.rpm | size : 376K , sha256 : edc7d9314cdab0fc8ccf25bcc40e0d2736f00096ef280f5f80d39cf5676c5a70 , build time : Wed, 05 Jul 2023 03:01:24 UTC
  
linux-secure-4.19.285-1.ph3.x86_64.rpm | size : 24M , sha256 : 63fb4801979404b7588bff70a27e0707482550384e9bd7ed48a98175cf81f641 , build time : Wed, 05 Jul 2023 03:44:14 UTC
  
linux-secure-devel-4.19.285-1.ph3.x86_64.rpm | size : 13M , sha256 : e7eba5e238a99bb95218f74e58f6ce9bd5b4ede65f3e9c3d72aa8eae7b7ce6bf , build time : Wed, 05 Jul 2023 02:58:27 UTC
  
linux-secure-docs-4.19.285-1.ph3.x86_64.rpm | size : 8.2M , sha256 : e8f97adaea6d459580ab407f1ae27299e31e9f79432f84489aed9a8e2c1256ef , build time : Wed, 05 Jul 2023 02:58:27 UTC
  
linux-secure-hmacgen-4.19.285-1.ph3.x86_64.rpm | size : 36K , sha256 : 32e4ab0fa4d87ba8555d0d45397113f6c0b8213d89cd748d08a97d8468cfa0c8 , build time : Wed, 05 Jul 2023 02:58:27 UTC
  
linux-secure-lkcm-4.19.285-1.ph3.x86_64.rpm | size : 40K , sha256 : de224d1802fe390dba12033bed75420f25d7cd8ee54188fa239f3aa0c6c6f083 , build time : Wed, 05 Jul 2023 02:58:27 UTC
  
linux-tools-4.19.285-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 64d84abc4b2866929f29fde8791a85811243bac8987d412ca5f8d084281c04a2 , build time : Wed, 05 Jul 2023 03:01:48 UTC
