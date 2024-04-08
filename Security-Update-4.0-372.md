



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0372
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2023-04-07
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'linux-secure', 'linux-aws', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2023-1281](https://nvd.nist.gov/vuln/detail/CVE-2023-1281)']
  
linux-secure - ['[CVE-2023-1281](https://nvd.nist.gov/vuln/detail/CVE-2023-1281)']
  
linux-aws - ['[CVE-2023-1281](https://nvd.nist.gov/vuln/detail/CVE-2023-1281)']
  
linux - ['[CVE-2023-1077](https://nvd.nist.gov/vuln/detail/CVE-2023-1077)', '[CVE-2023-1281](https://nvd.nist.gov/vuln/detail/CVE-2023-1281)', '[CVE-2023-1118](https://nvd.nist.gov/vuln/detail/CVE-2023-1118)']

### Moderate
  
linux-rt - ['[CVE-2023-26545](https://nvd.nist.gov/vuln/detail/CVE-2023-26545)', '[CVE-2022-3707](https://nvd.nist.gov/vuln/detail/CVE-2022-3707)']
  
linux-secure - ['[CVE-2023-26545](https://nvd.nist.gov/vuln/detail/CVE-2023-26545)', '[CVE-2022-3707](https://nvd.nist.gov/vuln/detail/CVE-2022-3707)']
  
linux-aws - ['[CVE-2023-26545](https://nvd.nist.gov/vuln/detail/CVE-2023-26545)', '[CVE-2022-3707](https://nvd.nist.gov/vuln/detail/CVE-2022-3707)']
  
linux - ['[CVE-2023-3220](https://nvd.nist.gov/vuln/detail/CVE-2023-3220)', '[CVE-2023-2985](https://nvd.nist.gov/vuln/detail/CVE-2023-2985)', '[CVE-2022-3707](https://nvd.nist.gov/vuln/detail/CVE-2022-3707)', '[CVE-2023-1079](https://nvd.nist.gov/vuln/detail/CVE-2023-1079)', '[CVE-2023-0459](https://nvd.nist.gov/vuln/detail/CVE-2023-0459)', '[CVE-2023-22998](https://nvd.nist.gov/vuln/detail/CVE-2023-22998)', '[CVE-2023-25012](https://nvd.nist.gov/vuln/detail/CVE-2023-25012)', '[CVE-2023-1829](https://nvd.nist.gov/vuln/detail/CVE-2023-1829)', '[CVE-2023-23004](https://nvd.nist.gov/vuln/detail/CVE-2023-23004)', '[CVE-2023-26545](https://nvd.nist.gov/vuln/detail/CVE-2023-26545)', '[CVE-2023-1076](https://nvd.nist.gov/vuln/detail/CVE-2023-1076)']

### Low
  
linux - ['[CVE-2023-1513](https://nvd.nist.gov/vuln/detail/CVE-2023-1513)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-secure', 'linux-aws', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.175-1.ph4.x86_64.rpm | size : 30M , sha256 : 60d90dcd97240d9935008445b97479febba2a6179d431d6276b3a714ab937f91 , build time : Thu, 06 Apr 2023 19:18:11 UTC
  
linux-rt-devel-5.10.175-1.ph4.x86_64.rpm | size : 12M , sha256 : 2f19e69bc54e844ea2eda77f5b4fca14d4762a0a426fe7505d5094f67d8e5b39 , build time : Thu, 06 Apr 2023 17:50:54 UTC
  
linux-rt-docs-5.10.175-1.ph4.x86_64.rpm | size : 7.8M , sha256 : d641c2cf87bdf89acf8c9c2d61aaabed23f055306a197474709f5c1f3eafad0c , build time : Thu, 06 Apr 2023 17:50:54 UTC
  
linux-secure-5.10.175-1.ph4.x86_64.rpm | size : 26M , sha256 : 871f7b34eb2b3faba7ad16c724afca230628b99d36996fc500a946ba0a2205dc , build time : Thu, 06 Apr 2023 19:20:11 UTC
  
linux-secure-devel-5.10.175-1.ph4.x86_64.rpm | size : 12M , sha256 : c5f14e49e84c8645f7bd5ea11904670469c00c6afb178c6deaaa2719fc4a4473 , build time : Thu, 06 Apr 2023 17:50:35 UTC
  
linux-secure-docs-5.10.175-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 60a254b5fdb059e6b56eaad5ef4007f6a92eec58858dd37ba24779f106d96b0c , build time : Thu, 06 Apr 2023 17:50:35 UTC
  
linux-aws-5.10.175-1.ph4.x86_64.rpm | size : 24M , sha256 : 479bd3b954f747190decc8651a2cf7915630cfb141d75059ca38abc490402a6a , build time : Thu, 06 Apr 2023 17:50:47 UTC
  
linux-aws-devel-5.10.175-1.ph4.x86_64.rpm | size : 12M , sha256 : fb2aa4c479f927a23901847f73f056886986a51db248e776543625b6cfa2e92d , build time : Thu, 06 Apr 2023 17:50:47 UTC
  
linux-aws-docs-5.10.175-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 271efa9307ca8d991aa3aa3b2f6306d9626b977b44b256d5e0e1dccc267b8c4e , build time : Thu, 06 Apr 2023 17:50:47 UTC
  
linux-aws-drivers-gpu-5.10.175-1.ph4.x86_64.rpm | size : 2.3M , sha256 : e9b100ad63465398bc918e16826201f8c8185508c52470db16f600077c8027b6 , build time : Thu, 06 Apr 2023 17:50:47 UTC
  
linux-aws-oprofile-5.10.175-1.ph4.x86_64.rpm | size : 48K , sha256 : 059f7fe35e9e39700ba92cfb18a32869eb7d3f7a27fd22edceeec27024926cec , build time : Thu, 06 Apr 2023 17:50:47 UTC
  
linux-aws-sound-5.10.175-1.ph4.x86_64.rpm | size : 268K , sha256 : 0318618401c7d62d3b6ec8d0f1e513adb6aa620899586f67b880bf8bd0d2e730 , build time : Thu, 06 Apr 2023 17:50:47 UTC
  
linux-5.10.175-1.ph4.x86_64.rpm | size : 31M , sha256 : 9c586cefacf6a5357f86d87ba640a6b0d993250946b3c7697ad28cb8114ba361 , build time : Thu, 06 Apr 2023 19:18:20 UTC
  
linux-api-headers-5.10.175-1.ph4.noarch.rpm | size : 1.3M , sha256 : 9801f199db18d349464626a30ce5257a7b393bef131c9e9e1ea69a0351f36056 , build time : Thu, 06 Apr 2023 17:49:01 UTC
  
linux-aws-5.10.175-1.ph4.x86_64.rpm | size : 24M , sha256 : 479bd3b954f747190decc8651a2cf7915630cfb141d75059ca38abc490402a6a , build time : Thu, 06 Apr 2023 17:50:47 UTC
  
linux-aws-devel-5.10.175-1.ph4.x86_64.rpm | size : 12M , sha256 : fb2aa4c479f927a23901847f73f056886986a51db248e776543625b6cfa2e92d , build time : Thu, 06 Apr 2023 17:50:47 UTC
  
linux-aws-docs-5.10.175-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 271efa9307ca8d991aa3aa3b2f6306d9626b977b44b256d5e0e1dccc267b8c4e , build time : Thu, 06 Apr 2023 17:50:47 UTC
  
linux-aws-drivers-gpu-5.10.175-1.ph4.x86_64.rpm | size : 2.3M , sha256 : e9b100ad63465398bc918e16826201f8c8185508c52470db16f600077c8027b6 , build time : Thu, 06 Apr 2023 17:50:47 UTC
  
linux-aws-oprofile-5.10.175-1.ph4.x86_64.rpm | size : 48K , sha256 : 059f7fe35e9e39700ba92cfb18a32869eb7d3f7a27fd22edceeec27024926cec , build time : Thu, 06 Apr 2023 17:50:47 UTC
  
linux-aws-sound-5.10.175-1.ph4.x86_64.rpm | size : 268K , sha256 : 0318618401c7d62d3b6ec8d0f1e513adb6aa620899586f67b880bf8bd0d2e730 , build time : Thu, 06 Apr 2023 17:50:47 UTC
  
linux-devel-5.10.175-1.ph4.x86_64.rpm | size : 12M , sha256 : 17c9446dce782bfb4b1d1089d5e92a5b3cdbc9dafc15b3bc0ba67cadd522df76 , build time : Thu, 06 Apr 2023 17:50:48 UTC
  
linux-docs-5.10.175-1.ph4.x86_64.rpm | size : 7.9M , sha256 : d870370e9f6e9e9e8792a1973fb7806b3601391c6b3807f654fd7b5566f8586f , build time : Thu, 06 Apr 2023 17:50:48 UTC
  
linux-drivers-gpu-5.10.175-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 51291a90cecf7e52e007cae67c2231c64e9fb8e250eab443ba171d2dd55856a0 , build time : Thu, 06 Apr 2023 17:50:48 UTC
  
linux-drivers-intel-sgx-5.10.175-1.ph4.x86_64.rpm | size : 60K , sha256 : 7dd2d6b4b7b544220e2c535d88bc91e544a764946d0ddf2218efe58c87f9c1ed , build time : Thu, 06 Apr 2023 17:50:48 UTC
  
linux-drivers-sound-5.10.175-1.ph4.x86_64.rpm | size : 660K , sha256 : d406276bb4721487ca4df0f3b02192062b675c06bf3c3101dbba77d036c071e9 , build time : Thu, 06 Apr 2023 17:50:48 UTC
  
linux-esx-5.10.175-1.ph4.x86_64.rpm | size : 14M , sha256 : 5b9b3dcc1052cb90e93e33d8e61687fe52b6ad7a5d153abd97a1b5c92166ca76 , build time : Thu, 06 Apr 2023 19:18:34 UTC
  
linux-esx-devel-5.10.175-1.ph4.x86_64.rpm | size : 11M , sha256 : 80c1aa45c73ed9abea0d2d29c01c8859801a6f5bffcaea16cc400c880e42e1d2 , build time : Thu, 06 Apr 2023 17:50:36 UTC
  
linux-esx-docs-5.10.175-1.ph4.x86_64.rpm | size : 7.8M , sha256 : b4b538423aa8de21d916a1c3f41591507c3344bc95f9ea3ff60617121802918d , build time : Thu, 06 Apr 2023 17:50:36 UTC
  
linux-oprofile-5.10.175-1.ph4.x86_64.rpm | size : 68K , sha256 : 54660b28592e537f471e8f14098b046dffa2de2741031158bd488322c051e51a , build time : Thu, 06 Apr 2023 17:50:48 UTC
  
linux-python3-perf-5.10.175-1.ph4.x86_64.rpm | size : 172K , sha256 : 753156b4e7a241d9c5f05f74aecaaccbd97f856b2f74fab4c0b350f4dcc137de , build time : Thu, 06 Apr 2023 17:50:48 UTC
  
linux-rt-5.10.175-1.ph4.x86_64.rpm | size : 30M , sha256 : 60d90dcd97240d9935008445b97479febba2a6179d431d6276b3a714ab937f91 , build time : Thu, 06 Apr 2023 19:18:11 UTC
  
linux-rt-devel-5.10.175-1.ph4.x86_64.rpm | size : 12M , sha256 : 2f19e69bc54e844ea2eda77f5b4fca14d4762a0a426fe7505d5094f67d8e5b39 , build time : Thu, 06 Apr 2023 17:50:54 UTC
  
linux-rt-docs-5.10.175-1.ph4.x86_64.rpm | size : 7.8M , sha256 : d641c2cf87bdf89acf8c9c2d61aaabed23f055306a197474709f5c1f3eafad0c , build time : Thu, 06 Apr 2023 17:50:54 UTC
  
linux-secure-5.10.175-1.ph4.x86_64.rpm | size : 26M , sha256 : 871f7b34eb2b3faba7ad16c724afca230628b99d36996fc500a946ba0a2205dc , build time : Thu, 06 Apr 2023 19:20:11 UTC
  
linux-secure-devel-5.10.175-1.ph4.x86_64.rpm | size : 12M , sha256 : c5f14e49e84c8645f7bd5ea11904670469c00c6afb178c6deaaa2719fc4a4473 , build time : Thu, 06 Apr 2023 17:50:35 UTC
  
linux-secure-docs-5.10.175-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 60a254b5fdb059e6b56eaad5ef4007f6a92eec58858dd37ba24779f106d96b0c , build time : Thu, 06 Apr 2023 17:50:35 UTC
  
linux-tools-5.10.175-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 94d19cdf129a84f8431514f0fb92b7a689821f3aaf4dad715e39605119197a2c , build time : Thu, 06 Apr 2023 17:50:48 UTC
