



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0146
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-01-25
  
Affected Release: 4.0

## Details
  
Updates of ['linux-esx', 'linux-rt', 'linux-secure', 'pkg-config', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2022-0185](https://nvd.nist.gov/vuln/detail/CVE-2022-0185)', '[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']
  
linux-rt - ['[CVE-2022-0185](https://nvd.nist.gov/vuln/detail/CVE-2022-0185)', '[CVE-2021-44733](https://nvd.nist.gov/vuln/detail/CVE-2021-44733)', '[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']
  
linux-secure - ['[CVE-2022-0185](https://nvd.nist.gov/vuln/detail/CVE-2022-0185)', '[CVE-2021-44733](https://nvd.nist.gov/vuln/detail/CVE-2021-44733)', '[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']
  
pkg-config - ['[CVE-2021-27218](https://nvd.nist.gov/vuln/detail/CVE-2021-27218)', '[CVE-2020-35457](https://nvd.nist.gov/vuln/detail/CVE-2020-35457)']
  
linux-aws - ['[CVE-2022-0185](https://nvd.nist.gov/vuln/detail/CVE-2022-0185)', '[CVE-2021-44733](https://nvd.nist.gov/vuln/detail/CVE-2021-44733)', '[CVE-2021-20268](https://nvd.nist.gov/vuln/detail/CVE-2021-20268)', '[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']

### Moderate
  
linux-rt - ['[CVE-2021-43975](https://nvd.nist.gov/vuln/detail/CVE-2021-43975)', '[CVE-2021-45095](https://nvd.nist.gov/vuln/detail/CVE-2021-45095)']
  
linux-secure - ['[CVE-2021-43975](https://nvd.nist.gov/vuln/detail/CVE-2021-43975)', '[CVE-2021-45095](https://nvd.nist.gov/vuln/detail/CVE-2021-45095)']
  
linux-aws - ['[CVE-2021-43975](https://nvd.nist.gov/vuln/detail/CVE-2021-43975)', '[CVE-2021-45095](https://nvd.nist.gov/vuln/detail/CVE-2021-45095)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux-rt', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
pkg-config-0.29.2-4.ph4.x86_64.rpm | size : 240K , sha256 : 32220ddc60abaa80e8fdf9bd15df1cb566dbfc492af25e909e6fc38de6cf68d8 , build time : Tue, 25 Jan 2022 04:59:14 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
