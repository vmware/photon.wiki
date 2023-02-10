



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0146
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-01-25
  
Affected Release: 4.0

## Details
  
Updates of ['linux-aws', 'linux-rt', 'linux-esx', 'linux', 'linux-secure', 'pkg-config'] packages of Photon OS have been
 released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2022-0185](https://nvd.nist.gov/vuln/detail/CVE-2022-0185)', 
'[CVE-2021-44733](https://nvd.nist.gov/vuln/detail/CVE-2021-44733)', 
'[CVE-2021-20268](https://nvd.nist.gov/vuln/detail/CVE-2021-20268)', 
'[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']
  
linux-rt - ['[CVE-2022-0185](https://nvd.nist.gov/vuln/detail/CVE-2022-0185)', 
'[CVE-2021-44733](https://nvd.nist.gov/vuln/detail/CVE-2021-44733)', 
'[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']
  
linux-esx - ['[CVE-2022-0185](https://nvd.nist.gov/vuln/detail/CVE-2022-0185)', 
'[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']
  
linux - ['[CVE-2022-0185](https://nvd.nist.gov/vuln/detail/CVE-2022-0185)', 
'[CVE-2021-44733](https://nvd.nist.gov/vuln/detail/CVE-2021-44733)', 
'[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']
  
linux-secure - ['[CVE-2022-0185](https://nvd.nist.gov/vuln/detail/CVE-2022-0185)', 
'[CVE-2021-44733](https://nvd.nist.gov/vuln/detail/CVE-2021-44733)', 
'[CVE-2021-39685](https://nvd.nist.gov/vuln/detail/CVE-2021-39685)']
  
pkg-config - ['[CVE-2020-35457](https://nvd.nist.gov/vuln/detail/CVE-2020-35457)', 
'[CVE-2021-27218](https://nvd.nist.gov/vuln/detail/CVE-2021-27218)']

### Moderate
  
linux-aws - ['[CVE-2021-45095](https://nvd.nist.gov/vuln/detail/CVE-2021-45095)', 
'[CVE-2021-43975](https://nvd.nist.gov/vuln/detail/CVE-2021-43975)']
  
linux-rt - ['[CVE-2021-45095](https://nvd.nist.gov/vuln/detail/CVE-2021-45095)', 
'[CVE-2021-43975](https://nvd.nist.gov/vuln/detail/CVE-2021-43975)']
  
linux - ['[CVE-2021-45095](https://nvd.nist.gov/vuln/detail/CVE-2021-45095)', 
'[CVE-2021-43975](https://nvd.nist.gov/vuln/detail/CVE-2021-43975)']
  
linux-secure - ['[CVE-2021-45095](https://nvd.nist.gov/vuln/detail/CVE-2021-45095)', 
'[CVE-2021-43975](https://nvd.nist.gov/vuln/detail/CVE-2021-43975)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-rt', 'linux-esx', 'linux', 'linux-secure'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 
4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 
4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-5.10.93-1.ph4.x86_64.rpm | size : 29M , sha256 : c864a3406d6e50112d45d2db5e3ae34862c0734e8cac0e1b2f27767e59b619fb 
, build time : Tue, 25 Jan 2022 06:40:15 UTC
  
linux-api-headers-5.10.93-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
587c26b6693ce741c75cee9fb43d669ce02287b99591d3e89665a4516b72a69b , build time : Tue, 25 Jan 2022 04:57:46 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
a8e360d9c1b19c4d3c17c81bc38dd417ef430ad7bccd72555fe3de20fcc419f8 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
9ceedb6d050c3248591bebacaa5b2c02c6e11a3170a9fef235e5417fe609b54d , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
af733bd8e6451eebc7f86cfdd1f0d3f1360c9706f8d4bb7f9499bd28f8bf7f10 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-intel-sgx-5.10.93-1.ph4.x86_64.rpm | size : 56K , sha256 : 
501a10c47262b4efdd6d3eef6d683c9433706668a6c7a14c44e4ce56da552ace , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-sound-5.10.93-1.ph4.x86_64.rpm | size : 616K , sha256 : 
595c00ad16ddbfe17c4ffe7fd1cf553b8478e23562e645397e1d178b9153c040 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 
4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 60K , sha256 : 
b484cbaa7fe0f3cfe05df772c5851bbc1a17374e22bca96c62630d90abdb53eb , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-python3-perf-5.10.93-1.ph4.x86_64.rpm | size : 172K , sha256 : 
8ba0e7836e700b4c0158e01b1dfd54f15a9334836a8108faa05f8a48967b8e7c , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-tools-5.10.93-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
2c6c61ab52d2de9498a41cc2c9fb21e52ebb4339a5ac6985c841691eb93c4ac6 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-5.10.93-1.ph4.x86_64.rpm | size : 29M , sha256 : c864a3406d6e50112d45d2db5e3ae34862c0734e8cac0e1b2f27767e59b619fb 
, build time : Tue, 25 Jan 2022 06:40:15 UTC
  
linux-api-headers-5.10.93-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
587c26b6693ce741c75cee9fb43d669ce02287b99591d3e89665a4516b72a69b , build time : Tue, 25 Jan 2022 04:57:46 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
a8e360d9c1b19c4d3c17c81bc38dd417ef430ad7bccd72555fe3de20fcc419f8 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
9ceedb6d050c3248591bebacaa5b2c02c6e11a3170a9fef235e5417fe609b54d , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
af733bd8e6451eebc7f86cfdd1f0d3f1360c9706f8d4bb7f9499bd28f8bf7f10 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-intel-sgx-5.10.93-1.ph4.x86_64.rpm | size : 56K , sha256 : 
501a10c47262b4efdd6d3eef6d683c9433706668a6c7a14c44e4ce56da552ace , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-sound-5.10.93-1.ph4.x86_64.rpm | size : 616K , sha256 : 
595c00ad16ddbfe17c4ffe7fd1cf553b8478e23562e645397e1d178b9153c040 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 
4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 60K , sha256 : 
b484cbaa7fe0f3cfe05df772c5851bbc1a17374e22bca96c62630d90abdb53eb , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-python3-perf-5.10.93-1.ph4.x86_64.rpm | size : 172K , sha256 : 
8ba0e7836e700b4c0158e01b1dfd54f15a9334836a8108faa05f8a48967b8e7c , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-tools-5.10.93-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
2c6c61ab52d2de9498a41cc2c9fb21e52ebb4339a5ac6985c841691eb93c4ac6 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-5.10.93-1.ph4.x86_64.rpm | size : 29M , sha256 : c864a3406d6e50112d45d2db5e3ae34862c0734e8cac0e1b2f27767e59b619fb 
, build time : Tue, 25 Jan 2022 06:40:15 UTC
  
linux-api-headers-5.10.93-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
587c26b6693ce741c75cee9fb43d669ce02287b99591d3e89665a4516b72a69b , build time : Tue, 25 Jan 2022 04:57:46 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
a8e360d9c1b19c4d3c17c81bc38dd417ef430ad7bccd72555fe3de20fcc419f8 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
9ceedb6d050c3248591bebacaa5b2c02c6e11a3170a9fef235e5417fe609b54d , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
af733bd8e6451eebc7f86cfdd1f0d3f1360c9706f8d4bb7f9499bd28f8bf7f10 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-intel-sgx-5.10.93-1.ph4.x86_64.rpm | size : 56K , sha256 : 
501a10c47262b4efdd6d3eef6d683c9433706668a6c7a14c44e4ce56da552ace , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-sound-5.10.93-1.ph4.x86_64.rpm | size : 616K , sha256 : 
595c00ad16ddbfe17c4ffe7fd1cf553b8478e23562e645397e1d178b9153c040 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 
4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 60K , sha256 : 
b484cbaa7fe0f3cfe05df772c5851bbc1a17374e22bca96c62630d90abdb53eb , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-python3-perf-5.10.93-1.ph4.x86_64.rpm | size : 172K , sha256 : 
8ba0e7836e700b4c0158e01b1dfd54f15a9334836a8108faa05f8a48967b8e7c , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-tools-5.10.93-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
2c6c61ab52d2de9498a41cc2c9fb21e52ebb4339a5ac6985c841691eb93c4ac6 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-5.10.93-1.ph4.x86_64.rpm | size : 29M , sha256 : c864a3406d6e50112d45d2db5e3ae34862c0734e8cac0e1b2f27767e59b619fb 
, build time : Tue, 25 Jan 2022 06:40:15 UTC
  
linux-api-headers-5.10.93-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
587c26b6693ce741c75cee9fb43d669ce02287b99591d3e89665a4516b72a69b , build time : Tue, 25 Jan 2022 04:57:46 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
a8e360d9c1b19c4d3c17c81bc38dd417ef430ad7bccd72555fe3de20fcc419f8 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
9ceedb6d050c3248591bebacaa5b2c02c6e11a3170a9fef235e5417fe609b54d , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
af733bd8e6451eebc7f86cfdd1f0d3f1360c9706f8d4bb7f9499bd28f8bf7f10 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-intel-sgx-5.10.93-1.ph4.x86_64.rpm | size : 56K , sha256 : 
501a10c47262b4efdd6d3eef6d683c9433706668a6c7a14c44e4ce56da552ace , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-sound-5.10.93-1.ph4.x86_64.rpm | size : 616K , sha256 : 
595c00ad16ddbfe17c4ffe7fd1cf553b8478e23562e645397e1d178b9153c040 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 
4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 60K , sha256 : 
b484cbaa7fe0f3cfe05df772c5851bbc1a17374e22bca96c62630d90abdb53eb , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-python3-perf-5.10.93-1.ph4.x86_64.rpm | size : 172K , sha256 : 
8ba0e7836e700b4c0158e01b1dfd54f15a9334836a8108faa05f8a48967b8e7c , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-tools-5.10.93-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
2c6c61ab52d2de9498a41cc2c9fb21e52ebb4339a5ac6985c841691eb93c4ac6 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-5.10.93-1.ph4.x86_64.rpm | size : 29M , sha256 : c864a3406d6e50112d45d2db5e3ae34862c0734e8cac0e1b2f27767e59b619fb 
, build time : Tue, 25 Jan 2022 06:40:15 UTC
  
linux-api-headers-5.10.93-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
587c26b6693ce741c75cee9fb43d669ce02287b99591d3e89665a4516b72a69b , build time : Tue, 25 Jan 2022 04:57:46 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
a8e360d9c1b19c4d3c17c81bc38dd417ef430ad7bccd72555fe3de20fcc419f8 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
9ceedb6d050c3248591bebacaa5b2c02c6e11a3170a9fef235e5417fe609b54d , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
af733bd8e6451eebc7f86cfdd1f0d3f1360c9706f8d4bb7f9499bd28f8bf7f10 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-intel-sgx-5.10.93-1.ph4.x86_64.rpm | size : 56K , sha256 : 
501a10c47262b4efdd6d3eef6d683c9433706668a6c7a14c44e4ce56da552ace , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-sound-5.10.93-1.ph4.x86_64.rpm | size : 616K , sha256 : 
595c00ad16ddbfe17c4ffe7fd1cf553b8478e23562e645397e1d178b9153c040 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 
4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 60K , sha256 : 
b484cbaa7fe0f3cfe05df772c5851bbc1a17374e22bca96c62630d90abdb53eb , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-python3-perf-5.10.93-1.ph4.x86_64.rpm | size : 172K , sha256 : 
8ba0e7836e700b4c0158e01b1dfd54f15a9334836a8108faa05f8a48967b8e7c , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-tools-5.10.93-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
2c6c61ab52d2de9498a41cc2c9fb21e52ebb4339a5ac6985c841691eb93c4ac6 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-5.10.93-1.ph4.x86_64.rpm | size : 29M , sha256 : c864a3406d6e50112d45d2db5e3ae34862c0734e8cac0e1b2f27767e59b619fb 
, build time : Tue, 25 Jan 2022 06:40:15 UTC
  
linux-api-headers-5.10.93-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
587c26b6693ce741c75cee9fb43d669ce02287b99591d3e89665a4516b72a69b , build time : Tue, 25 Jan 2022 04:57:46 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
a8e360d9c1b19c4d3c17c81bc38dd417ef430ad7bccd72555fe3de20fcc419f8 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
9ceedb6d050c3248591bebacaa5b2c02c6e11a3170a9fef235e5417fe609b54d , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
af733bd8e6451eebc7f86cfdd1f0d3f1360c9706f8d4bb7f9499bd28f8bf7f10 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-intel-sgx-5.10.93-1.ph4.x86_64.rpm | size : 56K , sha256 : 
501a10c47262b4efdd6d3eef6d683c9433706668a6c7a14c44e4ce56da552ace , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-sound-5.10.93-1.ph4.x86_64.rpm | size : 616K , sha256 : 
595c00ad16ddbfe17c4ffe7fd1cf553b8478e23562e645397e1d178b9153c040 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 
4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 60K , sha256 : 
b484cbaa7fe0f3cfe05df772c5851bbc1a17374e22bca96c62630d90abdb53eb , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-python3-perf-5.10.93-1.ph4.x86_64.rpm | size : 172K , sha256 : 
8ba0e7836e700b4c0158e01b1dfd54f15a9334836a8108faa05f8a48967b8e7c , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-tools-5.10.93-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
2c6c61ab52d2de9498a41cc2c9fb21e52ebb4339a5ac6985c841691eb93c4ac6 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-5.10.93-1.ph4.x86_64.rpm | size : 29M , sha256 : c864a3406d6e50112d45d2db5e3ae34862c0734e8cac0e1b2f27767e59b619fb 
, build time : Tue, 25 Jan 2022 06:40:15 UTC
  
linux-api-headers-5.10.93-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
587c26b6693ce741c75cee9fb43d669ce02287b99591d3e89665a4516b72a69b , build time : Tue, 25 Jan 2022 04:57:46 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
a8e360d9c1b19c4d3c17c81bc38dd417ef430ad7bccd72555fe3de20fcc419f8 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
9ceedb6d050c3248591bebacaa5b2c02c6e11a3170a9fef235e5417fe609b54d , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
af733bd8e6451eebc7f86cfdd1f0d3f1360c9706f8d4bb7f9499bd28f8bf7f10 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-intel-sgx-5.10.93-1.ph4.x86_64.rpm | size : 56K , sha256 : 
501a10c47262b4efdd6d3eef6d683c9433706668a6c7a14c44e4ce56da552ace , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-sound-5.10.93-1.ph4.x86_64.rpm | size : 616K , sha256 : 
595c00ad16ddbfe17c4ffe7fd1cf553b8478e23562e645397e1d178b9153c040 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 
4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 60K , sha256 : 
b484cbaa7fe0f3cfe05df772c5851bbc1a17374e22bca96c62630d90abdb53eb , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-python3-perf-5.10.93-1.ph4.x86_64.rpm | size : 172K , sha256 : 
8ba0e7836e700b4c0158e01b1dfd54f15a9334836a8108faa05f8a48967b8e7c , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-tools-5.10.93-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
2c6c61ab52d2de9498a41cc2c9fb21e52ebb4339a5ac6985c841691eb93c4ac6 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-5.10.93-1.ph4.x86_64.rpm | size : 29M , sha256 : c864a3406d6e50112d45d2db5e3ae34862c0734e8cac0e1b2f27767e59b619fb 
, build time : Tue, 25 Jan 2022 06:40:15 UTC
  
linux-api-headers-5.10.93-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
587c26b6693ce741c75cee9fb43d669ce02287b99591d3e89665a4516b72a69b , build time : Tue, 25 Jan 2022 04:57:46 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
a8e360d9c1b19c4d3c17c81bc38dd417ef430ad7bccd72555fe3de20fcc419f8 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
9ceedb6d050c3248591bebacaa5b2c02c6e11a3170a9fef235e5417fe609b54d , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
af733bd8e6451eebc7f86cfdd1f0d3f1360c9706f8d4bb7f9499bd28f8bf7f10 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-intel-sgx-5.10.93-1.ph4.x86_64.rpm | size : 56K , sha256 : 
501a10c47262b4efdd6d3eef6d683c9433706668a6c7a14c44e4ce56da552ace , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-sound-5.10.93-1.ph4.x86_64.rpm | size : 616K , sha256 : 
595c00ad16ddbfe17c4ffe7fd1cf553b8478e23562e645397e1d178b9153c040 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 
4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 60K , sha256 : 
b484cbaa7fe0f3cfe05df772c5851bbc1a17374e22bca96c62630d90abdb53eb , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-python3-perf-5.10.93-1.ph4.x86_64.rpm | size : 172K , sha256 : 
8ba0e7836e700b4c0158e01b1dfd54f15a9334836a8108faa05f8a48967b8e7c , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-tools-5.10.93-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
2c6c61ab52d2de9498a41cc2c9fb21e52ebb4339a5ac6985c841691eb93c4ac6 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-5.10.93-1.ph4.x86_64.rpm | size : 29M , sha256 : c864a3406d6e50112d45d2db5e3ae34862c0734e8cac0e1b2f27767e59b619fb 
, build time : Tue, 25 Jan 2022 06:40:15 UTC
  
linux-api-headers-5.10.93-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
587c26b6693ce741c75cee9fb43d669ce02287b99591d3e89665a4516b72a69b , build time : Tue, 25 Jan 2022 04:57:46 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
a8e360d9c1b19c4d3c17c81bc38dd417ef430ad7bccd72555fe3de20fcc419f8 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
9ceedb6d050c3248591bebacaa5b2c02c6e11a3170a9fef235e5417fe609b54d , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
af733bd8e6451eebc7f86cfdd1f0d3f1360c9706f8d4bb7f9499bd28f8bf7f10 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-intel-sgx-5.10.93-1.ph4.x86_64.rpm | size : 56K , sha256 : 
501a10c47262b4efdd6d3eef6d683c9433706668a6c7a14c44e4ce56da552ace , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-sound-5.10.93-1.ph4.x86_64.rpm | size : 616K , sha256 : 
595c00ad16ddbfe17c4ffe7fd1cf553b8478e23562e645397e1d178b9153c040 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 
4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 60K , sha256 : 
b484cbaa7fe0f3cfe05df772c5851bbc1a17374e22bca96c62630d90abdb53eb , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-python3-perf-5.10.93-1.ph4.x86_64.rpm | size : 172K , sha256 : 
8ba0e7836e700b4c0158e01b1dfd54f15a9334836a8108faa05f8a48967b8e7c , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-tools-5.10.93-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
2c6c61ab52d2de9498a41cc2c9fb21e52ebb4339a5ac6985c841691eb93c4ac6 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-5.10.93-1.ph4.x86_64.rpm | size : 29M , sha256 : c864a3406d6e50112d45d2db5e3ae34862c0734e8cac0e1b2f27767e59b619fb 
, build time : Tue, 25 Jan 2022 06:40:15 UTC
  
linux-api-headers-5.10.93-1.ph4.noarch.rpm | size : 1.3M , sha256 : 
587c26b6693ce741c75cee9fb43d669ce02287b99591d3e89665a4516b72a69b , build time : Tue, 25 Jan 2022 04:57:46 UTC
  
linux-aws-5.10.93-1.ph4.x86_64.rpm | size : 23M , sha256 : 
80832356ef3a90b85f1a86675c26884dd44f3c5683f05e79cdbbb7481545a13d , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
55f0616e6d1cdc2833d4252f5f3b95098b924c84b2eddcb78bf01a2679efc84e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
41715f14e8401df88973e7120d41780dc4464577294a94e05e97cddb6ff0dca3 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
48d5aeb836df7d0a6cd461b2413fb7f0fb706a3ba419ee630b027fd14a58d47e , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 40K , sha256 : 
831859a57143c2f23c130e604631d91e63427764e5819b0b2d0507bc4f8991dd , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-aws-sound-5.10.93-1.ph4.x86_64.rpm | size : 256K , sha256 : 
c2b74c3ae9e7e49b95cd9c6c575896bdb36376e1981618ddd98c8d5f8fca8024 , build time : Tue, 25 Jan 2022 05:01:03 UTC
  
linux-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
a8e360d9c1b19c4d3c17c81bc38dd417ef430ad7bccd72555fe3de20fcc419f8 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 
9ceedb6d050c3248591bebacaa5b2c02c6e11a3170a9fef235e5417fe609b54d , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-gpu-5.10.93-1.ph4.x86_64.rpm | size : 3.5M , sha256 : 
af733bd8e6451eebc7f86cfdd1f0d3f1360c9706f8d4bb7f9499bd28f8bf7f10 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-intel-sgx-5.10.93-1.ph4.x86_64.rpm | size : 56K , sha256 : 
501a10c47262b4efdd6d3eef6d683c9433706668a6c7a14c44e4ce56da552ace , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-drivers-sound-5.10.93-1.ph4.x86_64.rpm | size : 616K , sha256 : 
595c00ad16ddbfe17c4ffe7fd1cf553b8478e23562e645397e1d178b9153c040 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-esx-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
54d504f6ec63c94e468b121b2444bb8908a68ceca189b496544ffc8462053dba , build time : Tue, 25 Jan 2022 06:39:52 UTC
  
linux-esx-devel-5.10.93-1.ph4.x86_64.rpm | size : 11M , sha256 : 
4d0c50dd08b2e53580a34a1be57d6cb9b913d21802eef0921620f1ede1552ae6 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-esx-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
3a042e5396cdbdc88e9ec13105899a83337792f87a9371284e9f2c2376e164dc , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-oprofile-5.10.93-1.ph4.x86_64.rpm | size : 60K , sha256 : 
b484cbaa7fe0f3cfe05df772c5851bbc1a17374e22bca96c62630d90abdb53eb , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-python3-perf-5.10.93-1.ph4.x86_64.rpm | size : 172K , sha256 : 
8ba0e7836e700b4c0158e01b1dfd54f15a9334836a8108faa05f8a48967b8e7c , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-rt-5.10.93-1.ph4.x86_64.rpm | size : 28M , sha256 : 
59e545fad8610e634548b39dfe7fa527afb05ad97508bc49b8273a71e9c445ec , build time : Tue, 25 Jan 2022 06:41:03 UTC
  
linux-rt-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
0f3fd27470ddd7adaa4d3916882655c298361c5ad0c52f38201bf3f084809218 , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-rt-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b94e5770dcaf52cac950f50b5958da047b57ffff5922a73da4abc0290f2488e , build time : Tue, 25 Jan 2022 05:01:08 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-tools-5.10.93-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
2c6c61ab52d2de9498a41cc2c9fb21e52ebb4339a5ac6985c841691eb93c4ac6 , build time : Tue, 25 Jan 2022 05:01:04 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-5.10.93-1.ph4.x86_64.rpm | size : 26M , sha256 : 
ae474bf8530a4601d7b2e905d198aa3a2653a5f84f1cebb648b86792f6c0addb , build time : Tue, 25 Jan 2022 06:40:42 UTC
  
linux-secure-devel-5.10.93-1.ph4.x86_64.rpm | size : 12M , sha256 : 
ceb802dab09ed3a36d438a80e5641f0a9ac09ff277a2012251a32b7849e2d2a4 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
linux-secure-docs-5.10.93-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
0784aafbf8f8d6bd561c2048bf365770e2c70fa04c8915971a36f85ba6888132 , build time : Tue, 25 Jan 2022 05:00:35 UTC
  
pkg-config-0.29.2-4.ph4.x86_64.rpm | size : 240K , sha256 : 
32220ddc60abaa80e8fdf9bd15df1cb566dbfc492af25e909e6fc38de6cf68d8 , build time : Tue, 25 Jan 2022 04:59:14 UTC
  
pkg-config-0.29.2-4.ph4.x86_64.rpm | size : 240K , sha256 : 
32220ddc60abaa80e8fdf9bd15df1cb566dbfc492af25e909e6fc38de6cf68d8 , build time : Tue, 25 Jan 2022 04:59:14 UTC
