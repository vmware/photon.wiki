



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0548
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-01-13
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2023-6531](https://nvd.nist.gov/vuln/detail/CVE-2023-6531)', '[CVE-2023-6606](https://nvd.nist.gov/vuln/detail/CVE-2023-6606)', '[CVE-2023-6932](https://nvd.nist.gov/vuln/detail/CVE-2023-6932)', '[CVE-2023-6931](https://nvd.nist.gov/vuln/detail/CVE-2023-6931)', '[CVE-2023-6817](https://nvd.nist.gov/vuln/detail/CVE-2023-6817)', '[CVE-2023-51779](https://nvd.nist.gov/vuln/detail/CVE-2023-51779)']
  
linux-aws - ['[CVE-2023-6531](https://nvd.nist.gov/vuln/detail/CVE-2023-6531)', '[CVE-2023-6606](https://nvd.nist.gov/vuln/detail/CVE-2023-6606)', '[CVE-2023-6932](https://nvd.nist.gov/vuln/detail/CVE-2023-6932)', '[CVE-2023-6931](https://nvd.nist.gov/vuln/detail/CVE-2023-6931)', '[CVE-2023-6817](https://nvd.nist.gov/vuln/detail/CVE-2023-6817)', '[CVE-2023-51779](https://nvd.nist.gov/vuln/detail/CVE-2023-51779)']
  
linux-secure - ['[CVE-2023-6531](https://nvd.nist.gov/vuln/detail/CVE-2023-6531)', '[CVE-2023-6606](https://nvd.nist.gov/vuln/detail/CVE-2023-6606)', '[CVE-2023-6932](https://nvd.nist.gov/vuln/detail/CVE-2023-6932)', '[CVE-2023-6931](https://nvd.nist.gov/vuln/detail/CVE-2023-6931)', '[CVE-2023-6817](https://nvd.nist.gov/vuln/detail/CVE-2023-6817)', '[CVE-2023-51779](https://nvd.nist.gov/vuln/detail/CVE-2023-51779)']

### Moderate
  
linux-rt - ['[CVE-2023-6121](https://nvd.nist.gov/vuln/detail/CVE-2023-6121)', '[CVE-2023-46862](https://nvd.nist.gov/vuln/detail/CVE-2023-46862)']
  
linux-aws - ['[CVE-2023-6121](https://nvd.nist.gov/vuln/detail/CVE-2023-6121)', '[CVE-2023-46862](https://nvd.nist.gov/vuln/detail/CVE-2023-46862)']
  
linux-secure - ['[CVE-2023-6121](https://nvd.nist.gov/vuln/detail/CVE-2023-6121)', '[CVE-2023-46862](https://nvd.nist.gov/vuln/detail/CVE-2023-46862)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.206-1.ph4.x86_64.rpm | size : 31M , sha256 : 9f794e97112f007caaebaaf42a62b6ef847e7a2c9cad3010d08f0bac7e11ef4b , build time : Sat, 13 Jan 2024 01:03:00 UTC
  
linux-rt-devel-5.10.206-1.ph4.x86_64.rpm | size : 12M , sha256 : 9d86475065579609f59dc62ac146f0bb64fdc0afb195094e7aec888cd55a9541 , build time : Fri, 12 Jan 2024 23:25:10 UTC
  
linux-rt-docs-5.10.206-1.ph4.x86_64.rpm | size : 7.8M , sha256 : b633dc39ef5a95b0a3046e8303059dab6b6935bafb66c0cb89dd777909ef35aa , build time : Fri, 12 Jan 2024 23:25:10 UTC
  
linux-aws-5.10.206-1.ph4.x86_64.rpm | size : 25M , sha256 : 45e342c3a7e683bb6213fda65c5987528999f82528aa5e5a85ef164d64589f6c , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-aws-devel-5.10.206-1.ph4.x86_64.rpm | size : 12M , sha256 : 55f378fbbbc59cfa28cca6ffeca1234d540d9a09b2144f6b3882d7dcff235a82 , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-aws-docs-5.10.206-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 798c84cbea9426098277dc19995aed74e879deddc8d4baa34874f938f61b5974 , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-aws-drivers-gpu-5.10.206-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 221a9dfe39c31238926a69af4a6abd4ee4f9074391c073ac20526c85d93e1736 , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-aws-oprofile-5.10.206-1.ph4.x86_64.rpm | size : 48K , sha256 : be1b54aac92563ea0451bdb3c177f0f49d813353d7a991894cf8eb13cbb8e2da , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-aws-sound-5.10.206-1.ph4.x86_64.rpm | size : 272K , sha256 : f911adb2a07ca7b4dc0e4260521b51a5c49b62c2f5a1e3f5b21277d03b6e7b2d , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-secure-5.10.206-1.ph4.x86_64.rpm | size : 26M , sha256 : 06f6a47868f3d98a7f846a65d8e2f248199df89d3fe7101313998853a163852d , build time : Sat, 13 Jan 2024 01:03:04 UTC
  
linux-secure-devel-5.10.206-1.ph4.x86_64.rpm | size : 12M , sha256 : 013ea73d3585545362c39d1ffc5d15e9d7bfa81e0212ab4bb352ed6528c46e52 , build time : Fri, 12 Jan 2024 23:24:56 UTC
  
linux-secure-docs-5.10.206-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 241c56c22d49d6742c3ba724a6e662430e6dd33357a5e4f79bf095f3f2197f9f , build time : Fri, 12 Jan 2024 23:24:56 UTC
