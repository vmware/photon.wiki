



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0607
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-05-10
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'linux-secure', 'linux-aws', 'linux-rt'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2022-48627](https://nvd.nist.gov/vuln/detail/CVE-2022-48627)']

### Moderate
  
linux - ['[CVE-2024-26904](https://nvd.nist.gov/vuln/detail/CVE-2024-26904)', '[CVE-2024-24859](https://nvd.nist.gov/vuln/detail/CVE-2024-24859)', '[CVE-2024-24858](https://nvd.nist.gov/vuln/detail/CVE-2024-24858)', '[CVE-2024-24861](https://nvd.nist.gov/vuln/detail/CVE-2024-24861)', '[CVE-2023-28746](https://nvd.nist.gov/vuln/detail/CVE-2023-28746)']
  
linux-secure - ['[CVE-2024-26904](https://nvd.nist.gov/vuln/detail/CVE-2024-26904)', '[CVE-2024-24859](https://nvd.nist.gov/vuln/detail/CVE-2024-24859)', '[CVE-2024-24858](https://nvd.nist.gov/vuln/detail/CVE-2024-24858)', '[CVE-2024-24861](https://nvd.nist.gov/vuln/detail/CVE-2024-24861)', '[CVE-2023-28746](https://nvd.nist.gov/vuln/detail/CVE-2023-28746)']
  
linux-aws - ['[CVE-2024-26904](https://nvd.nist.gov/vuln/detail/CVE-2024-26904)', '[CVE-2024-24859](https://nvd.nist.gov/vuln/detail/CVE-2024-24859)', '[CVE-2024-24858](https://nvd.nist.gov/vuln/detail/CVE-2024-24858)', '[CVE-2024-24861](https://nvd.nist.gov/vuln/detail/CVE-2024-24861)', '[CVE-2023-28746](https://nvd.nist.gov/vuln/detail/CVE-2023-28746)']
  
linux-rt - ['[CVE-2024-26904](https://nvd.nist.gov/vuln/detail/CVE-2024-26904)', '[CVE-2024-24859](https://nvd.nist.gov/vuln/detail/CVE-2024-24859)', '[CVE-2024-24858](https://nvd.nist.gov/vuln/detail/CVE-2024-24858)', '[CVE-2024-24861](https://nvd.nist.gov/vuln/detail/CVE-2024-24861)', '[CVE-2023-28746](https://nvd.nist.gov/vuln/detail/CVE-2023-28746)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-secure', 'linux-aws', 'linux-rt'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-5.10.216-1.ph4.x86_64.rpm | size : 32M , sha256 : ecc8c272d4113603c1ecc555af4a4ffb1c79f0e3829fd38f1aa4eaa77c986bc4 , build time : Fri, 10 May 2024 16:22:52 UTC
  
linux-aws-5.10.216-1.ph4.x86_64.rpm | size : 25M , sha256 : 903bd10d22b4db7d6ec3da58cd97606f0864e6256ab971403ab5cf9938b0eb25 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-aws-devel-5.10.216-1.ph4.x86_64.rpm | size : 12M , sha256 : d725fef1830e5175937acb927d94310e9f154cab6112fe1d02ff912154623acb , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-aws-docs-5.10.216-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 95ef0f5eb62554e92c16451b92d00647779b97e2e3f1b0375f3bea7e0357a1ba , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-aws-drivers-gpu-5.10.216-1.ph4.x86_64.rpm | size : 2.3M , sha256 : fdb959d1afc05b5478aae944fd6a07624e58a3c39c347ce658fa218f205eb531 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-aws-oprofile-5.10.216-1.ph4.x86_64.rpm | size : 52K , sha256 : 534b9534b869083ebc4042343e5fb4ae10c0d08de128df89ee805410e1429ec2 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-aws-sound-5.10.216-1.ph4.x86_64.rpm | size : 276K , sha256 : 229e49a734c80c97b0d3ee315a305b0d65d38afe959ee99f849b342053cf75f1 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-devel-5.10.216-1.ph4.x86_64.rpm | size : 12M , sha256 : f4edd4746cf3be0c3f8db7673f5bbd42bc3cd9e2a26e4ad1358bccf13f99681a , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-docs-5.10.216-1.ph4.x86_64.rpm | size : 7.9M , sha256 : ebcd15be9c2fdae36f9e926206303a2d519adeca9959c26e12515a9ab0bb5064 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-drivers-gpu-5.10.216-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 079e1a61f72fd388129f295a040ec0ca63a0bd0d830fe3367e8bcacb0cd2e42c , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-drivers-intel-sgx-5.10.216-1.ph4.x86_64.rpm | size : 64K , sha256 : 142661063a78b8fb953b3cd0c8e649d0f2b2cedff07672603eacd313c57c8005 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-drivers-sound-5.10.216-1.ph4.x86_64.rpm | size : 668K , sha256 : d3361add5591de649e3b74f9982594ada66c49effc62a6037ae15414ab556643 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-esx-5.10.216-1.ph4.x86_64.rpm | size : 14M , sha256 : 6179311f7de90b313232745d127cf25477d76601d0fcb5b3f77641af2e44c849 , build time : Fri, 10 May 2024 16:22:43 UTC
  
linux-esx-devel-5.10.216-1.ph4.x86_64.rpm | size : 11M , sha256 : 5f26d48237352a0dde767cc09af52f28bbab234f2f7db87f339fe9271f367498 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-esx-docs-5.10.216-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 7a822ca1891a5e80983246fc74575fae2d9da3572f7bbd4ad399f14a8d86d7dc , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-oprofile-5.10.216-1.ph4.x86_64.rpm | size : 72K , sha256 : f851c4210c962004ba51439158e7f8242950eae230b4d8ac151215efed82bc59 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-python3-perf-5.10.216-1.ph4.x86_64.rpm | size : 180K , sha256 : 0a6ba75aed2e43576491a9ca855851387fcf60b8cd0bc1e17f514b81622597f7 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-rt-5.10.216-1.ph4.x86_64.rpm | size : 31M , sha256 : efb7a9d24f35154a8c9939259058211263500f41b157048ff54797275e1607ce , build time : Fri, 10 May 2024 16:24:25 UTC
  
linux-rt-devel-5.10.216-1.ph4.x86_64.rpm | size : 12M , sha256 : 34f6b74a8742dcde654d291c9c5c0e92c789742f0e3df4a4ad21d4df3eb42ae3 , build time : Fri, 10 May 2024 14:48:46 UTC
  
linux-rt-docs-5.10.216-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 16809d9633ebdd861b0e5d8c96e1fc92141628f565146435fb47cf17d4b1f302 , build time : Fri, 10 May 2024 14:48:46 UTC
  
linux-secure-5.10.216-1.ph4.x86_64.rpm | size : 26M , sha256 : 429671c70801cdde58fd88aa06b30fde521f1eb63236a00559e5383540a34d5d , build time : Fri, 10 May 2024 16:23:10 UTC
  
linux-secure-devel-5.10.216-1.ph4.x86_64.rpm | size : 12M , sha256 : d0a54adffca522dcccd694a67bb0ceb39eaa19b97a763adf05b20c4eb03115a8 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-secure-docs-5.10.216-1.ph4.x86_64.rpm | size : 7.8M , sha256 : ecd3d009016f092dda14be6a87e2e07bc09d49eb6d3ceb298bc6e3ef51d0e47b , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-tools-5.10.216-1.ph4.x86_64.rpm | size : 1.7M , sha256 : b243c2686cd82c43ad196b8f6355317fa2bedabdbf5b839d1cb575773014518e , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-secure-5.10.216-1.ph4.x86_64.rpm | size : 26M , sha256 : 429671c70801cdde58fd88aa06b30fde521f1eb63236a00559e5383540a34d5d , build time : Fri, 10 May 2024 16:23:10 UTC
  
linux-secure-devel-5.10.216-1.ph4.x86_64.rpm | size : 12M , sha256 : d0a54adffca522dcccd694a67bb0ceb39eaa19b97a763adf05b20c4eb03115a8 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-secure-docs-5.10.216-1.ph4.x86_64.rpm | size : 7.8M , sha256 : ecd3d009016f092dda14be6a87e2e07bc09d49eb6d3ceb298bc6e3ef51d0e47b , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-aws-5.10.216-1.ph4.x86_64.rpm | size : 25M , sha256 : 903bd10d22b4db7d6ec3da58cd97606f0864e6256ab971403ab5cf9938b0eb25 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-aws-devel-5.10.216-1.ph4.x86_64.rpm | size : 12M , sha256 : d725fef1830e5175937acb927d94310e9f154cab6112fe1d02ff912154623acb , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-aws-docs-5.10.216-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 95ef0f5eb62554e92c16451b92d00647779b97e2e3f1b0375f3bea7e0357a1ba , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-aws-drivers-gpu-5.10.216-1.ph4.x86_64.rpm | size : 2.3M , sha256 : fdb959d1afc05b5478aae944fd6a07624e58a3c39c347ce658fa218f205eb531 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-aws-oprofile-5.10.216-1.ph4.x86_64.rpm | size : 52K , sha256 : 534b9534b869083ebc4042343e5fb4ae10c0d08de128df89ee805410e1429ec2 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-aws-sound-5.10.216-1.ph4.x86_64.rpm | size : 276K , sha256 : 229e49a734c80c97b0d3ee315a305b0d65d38afe959ee99f849b342053cf75f1 , build time : Fri, 10 May 2024 14:48:43 UTC
  
linux-rt-5.10.216-1.ph4.x86_64.rpm | size : 31M , sha256 : efb7a9d24f35154a8c9939259058211263500f41b157048ff54797275e1607ce , build time : Fri, 10 May 2024 16:24:25 UTC
  
linux-rt-devel-5.10.216-1.ph4.x86_64.rpm | size : 12M , sha256 : 34f6b74a8742dcde654d291c9c5c0e92c789742f0e3df4a4ad21d4df3eb42ae3 , build time : Fri, 10 May 2024 14:48:46 UTC
  
linux-rt-docs-5.10.216-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 16809d9633ebdd861b0e5d8c96e1fc92141628f565146435fb47cf17d4b1f302 , build time : Fri, 10 May 2024 14:48:46 UTC
