



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0581
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-03-20
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'linux-secure', 'expat', 'linux-aws', 'linux-rt'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2024-23307](https://nvd.nist.gov/vuln/detail/CVE-2024-23307)']
  
linux-secure - ['[CVE-2024-23307](https://nvd.nist.gov/vuln/detail/CVE-2024-23307)']
  
expat - ['[CVE-2023-52425](https://nvd.nist.gov/vuln/detail/CVE-2023-52425)']
  
linux-aws - ['[CVE-2024-23307](https://nvd.nist.gov/vuln/detail/CVE-2024-23307)']
  
linux-rt - ['[CVE-2024-23307](https://nvd.nist.gov/vuln/detail/CVE-2024-23307)']

### Moderate
  
linux - ['[CVE-2024-22099](https://nvd.nist.gov/vuln/detail/CVE-2024-22099)']
  
linux-secure - ['[CVE-2024-22099](https://nvd.nist.gov/vuln/detail/CVE-2024-22099)']
  
expat - ['[CVE-2023-52426](https://nvd.nist.gov/vuln/detail/CVE-2023-52426)']
  
linux-aws - ['[CVE-2024-22099](https://nvd.nist.gov/vuln/detail/CVE-2024-22099)']
  
linux-rt - ['[CVE-2024-22099](https://nvd.nist.gov/vuln/detail/CVE-2024-22099)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-aws', 'linux-rt'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-5.10.210-3.ph4.x86_64.rpm | size : 32M , sha256 : cd40e92ef5318643fdcadb82739d068fe5bc418f6f6fc87ec9dd1bb45434e56c , build time : Wed, 20 Mar 2024 07:21:33 UTC
  
linux-aws-5.10.210-3.ph4.x86_64.rpm | size : 25M , sha256 : 29b70f54cdca35ebbe7f0784f40404282906c85cbafd3ee2c58572774b336420 , build time : Wed, 20 Mar 2024 00:55:20 UTC
  
linux-aws-devel-5.10.210-3.ph4.x86_64.rpm | size : 12M , sha256 : 6f421e518b4daea631d8896e3b545c1ecdbcbeb4f6c0460b790aca6f02223484 , build time : Wed, 20 Mar 2024 00:55:20 UTC
  
linux-aws-docs-5.10.210-3.ph4.x86_64.rpm | size : 7.8M , sha256 : d910da95d293cc77f0431904d97086717d3194ae5b0fdb97b496fb605a5de3b5 , build time : Wed, 20 Mar 2024 00:55:20 UTC
  
linux-aws-drivers-gpu-5.10.210-3.ph4.x86_64.rpm | size : 2.3M , sha256 : 0aaed3905fb3934fbe48e21c7ca8b29f7689a1f372a332478d86828b5ac2d934 , build time : Wed, 20 Mar 2024 00:55:20 UTC
  
linux-aws-oprofile-5.10.210-3.ph4.x86_64.rpm | size : 48K , sha256 : 73d1b73dd8757858f62860648065391bac538e7579679c4af95c0ad3c1676fcd , build time : Wed, 20 Mar 2024 00:55:20 UTC
  
linux-aws-sound-5.10.210-3.ph4.x86_64.rpm | size : 272K , sha256 : 596c68d1d58c1736d56317dde508e6e5352dfad919590f8c1224454f3690ca6d , build time : Wed, 20 Mar 2024 00:55:20 UTC
  
linux-devel-5.10.210-3.ph4.x86_64.rpm | size : 12M , sha256 : 5fb86ed4a58f187ba6a2f8c8838f0563202b0224975eea65edcd00942274e86b , build time : Wed, 20 Mar 2024 00:55:23 UTC
  
linux-docs-5.10.210-3.ph4.x86_64.rpm | size : 7.9M , sha256 : 4d7ccafdfc568992f9772c6f43917be2cd8c633344868ab682d46842579adc56 , build time : Wed, 20 Mar 2024 00:55:23 UTC
  
linux-drivers-gpu-5.10.210-3.ph4.x86_64.rpm | size : 3.8M , sha256 : 765126545d2145af8afb900697704987f06adfe65d09d03381cc4fe5e9dd5b86 , build time : Wed, 20 Mar 2024 00:55:23 UTC
  
linux-drivers-intel-sgx-5.10.210-3.ph4.x86_64.rpm | size : 64K , sha256 : 6174eb565535b3dee0b31c00c5793c1ac5b2357b1e6d329a675fcb5e33c9ef42 , build time : Wed, 20 Mar 2024 00:55:23 UTC
  
linux-drivers-sound-5.10.210-3.ph4.x86_64.rpm | size : 664K , sha256 : 9a40eacb156e94207269fd192df6a11173ad3e8887dac4c25c9c531368cc21c6 , build time : Wed, 20 Mar 2024 00:55:23 UTC
  
linux-esx-5.10.210-4.ph4.x86_64.rpm | size : 14M , sha256 : 2ba7911280aeaf2a31d54b61b93069ad6ee555c3ef494914b9a3f8fbbd251b62 , build time : Wed, 20 Mar 2024 07:22:19 UTC
  
linux-esx-devel-5.10.210-4.ph4.x86_64.rpm | size : 11M , sha256 : 0bad80d3c82693b91c6c66db65a4077fc21cdfac4561d75f6e1c73c901adc9a2 , build time : Wed, 20 Mar 2024 01:11:27 UTC
  
linux-esx-docs-5.10.210-4.ph4.x86_64.rpm | size : 7.9M , sha256 : 91743376fe2fd166389d20c1bc9c7fc9f9754a35580b1d8b5e76abaa08f2acbf , build time : Wed, 20 Mar 2024 01:11:27 UTC
  
linux-oprofile-5.10.210-3.ph4.x86_64.rpm | size : 72K , sha256 : 313236faa951fc753a4ad0194ccfd5e1f57602c778edede7ae1958fb7b5dd12b , build time : Wed, 20 Mar 2024 00:55:23 UTC
  
linux-python3-perf-5.10.210-3.ph4.x86_64.rpm | size : 176K , sha256 : d52c53d4475001cf2fa03f9a5c92a473e7a50d5fa40c6b285d01c26ab22fc9f3 , build time : Wed, 20 Mar 2024 00:55:23 UTC
  
linux-rt-5.10.210-3.ph4.x86_64.rpm | size : 31M , sha256 : 3ffe9af80054c3d5f3a99048b609a9cb8f84e16a6fce4284335e30cf0be42008 , build time : Wed, 20 Mar 2024 07:23:05 UTC
  
linux-rt-devel-5.10.210-3.ph4.x86_64.rpm | size : 12M , sha256 : 15cdd82a6026a76deb5b9234517477d654a69fba0e35eb4a4899032dd5e67fcd , build time : Wed, 20 Mar 2024 00:55:29 UTC
  
linux-rt-docs-5.10.210-3.ph4.x86_64.rpm | size : 7.8M , sha256 : f9ef74fb2f91a559b5f724dcf1afeeeae3cf85a131f27322daf1e4f41071ec3c , build time : Wed, 20 Mar 2024 00:55:29 UTC
  
linux-secure-5.10.210-3.ph4.x86_64.rpm | size : 26M , sha256 : 9b3d0b93eafc9c3800672346233aa25293035bd45e1e35cd5a28835cb8a0123a , build time : Wed, 20 Mar 2024 07:23:04 UTC
  
linux-secure-devel-5.10.210-3.ph4.x86_64.rpm | size : 12M , sha256 : fee2e63dc6c0646866f2613b3df70cdf364888a9b3d9870d1711836a22d5ab84 , build time : Wed, 20 Mar 2024 00:55:19 UTC
  
linux-secure-docs-5.10.210-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 6661950544c94369d8879fe20f2115a9323ea86c4e20f40294fcdb587f2e8313 , build time : Wed, 20 Mar 2024 00:55:19 UTC
  
linux-tools-5.10.210-3.ph4.x86_64.rpm | size : 1.7M , sha256 : 120cc4648237a709e2230e746fbceaba33f72c2a65c0a041d3bf4ea9b43ab888 , build time : Wed, 20 Mar 2024 00:55:23 UTC
  
linux-secure-5.10.210-3.ph4.x86_64.rpm | size : 26M , sha256 : 9b3d0b93eafc9c3800672346233aa25293035bd45e1e35cd5a28835cb8a0123a , build time : Wed, 20 Mar 2024 07:23:04 UTC
  
linux-secure-devel-5.10.210-3.ph4.x86_64.rpm | size : 12M , sha256 : fee2e63dc6c0646866f2613b3df70cdf364888a9b3d9870d1711836a22d5ab84 , build time : Wed, 20 Mar 2024 00:55:19 UTC
  
linux-secure-docs-5.10.210-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 6661950544c94369d8879fe20f2115a9323ea86c4e20f40294fcdb587f2e8313 , build time : Wed, 20 Mar 2024 00:55:19 UTC
  
expat-2.4.9-1.ph4.x86_64.rpm | size : 24K , sha256 : b50f11299d2ee74c8a66aaf4a44a7bce087d0765564503386e534ca7e9f593ee , build time : Wed, 20 Mar 2024 00:30:47 UTC
  
expat-devel-2.4.9-1.ph4.x86_64.rpm | size : 28K , sha256 : b6e3851bbbdfef26f8c48bf95d0dacd689e99fb13aab162502514d57b89d51d5 , build time : Wed, 20 Mar 2024 00:30:47 UTC
  
expat-docs-2.4.9-1.ph4.x86_64.rpm | size : 28K , sha256 : de8cdf444683f1e16aa96707062a23cd358a566ee81ce976246799ad2c96cc4b , build time : Wed, 20 Mar 2024 00:30:47 UTC
  
expat-libs-2.4.9-1.ph4.x86_64.rpm | size : 80K , sha256 : d3172d67e7557a0a8d22aa5a20448bf6992b6528e9557408d2d2bff82e82af80 , build time : Wed, 20 Mar 2024 00:30:47 UTC
  
linux-aws-5.10.210-3.ph4.x86_64.rpm | size : 25M , sha256 : 29b70f54cdca35ebbe7f0784f40404282906c85cbafd3ee2c58572774b336420 , build time : Wed, 20 Mar 2024 00:55:20 UTC
  
linux-aws-devel-5.10.210-3.ph4.x86_64.rpm | size : 12M , sha256 : 6f421e518b4daea631d8896e3b545c1ecdbcbeb4f6c0460b790aca6f02223484 , build time : Wed, 20 Mar 2024 00:55:20 UTC
  
linux-aws-docs-5.10.210-3.ph4.x86_64.rpm | size : 7.8M , sha256 : d910da95d293cc77f0431904d97086717d3194ae5b0fdb97b496fb605a5de3b5 , build time : Wed, 20 Mar 2024 00:55:20 UTC
  
linux-aws-drivers-gpu-5.10.210-3.ph4.x86_64.rpm | size : 2.3M , sha256 : 0aaed3905fb3934fbe48e21c7ca8b29f7689a1f372a332478d86828b5ac2d934 , build time : Wed, 20 Mar 2024 00:55:20 UTC
  
linux-aws-oprofile-5.10.210-3.ph4.x86_64.rpm | size : 48K , sha256 : 73d1b73dd8757858f62860648065391bac538e7579679c4af95c0ad3c1676fcd , build time : Wed, 20 Mar 2024 00:55:20 UTC
  
linux-aws-sound-5.10.210-3.ph4.x86_64.rpm | size : 272K , sha256 : 596c68d1d58c1736d56317dde508e6e5352dfad919590f8c1224454f3690ca6d , build time : Wed, 20 Mar 2024 00:55:20 UTC
  
linux-rt-5.10.210-3.ph4.x86_64.rpm | size : 31M , sha256 : 3ffe9af80054c3d5f3a99048b609a9cb8f84e16a6fce4284335e30cf0be42008 , build time : Wed, 20 Mar 2024 07:23:05 UTC
  
linux-rt-devel-5.10.210-3.ph4.x86_64.rpm | size : 12M , sha256 : 15cdd82a6026a76deb5b9234517477d654a69fba0e35eb4a4899032dd5e67fcd , build time : Wed, 20 Mar 2024 00:55:29 UTC
  
linux-rt-docs-5.10.210-3.ph4.x86_64.rpm | size : 7.8M , sha256 : f9ef74fb2f91a559b5f724dcf1afeeeae3cf85a131f27322daf1e4f41071ec3c , build time : Wed, 20 Mar 2024 00:55:29 UTC
