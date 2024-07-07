



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0548
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-01-13
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'linux-rt', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2023-6606](https://nvd.nist.gov/vuln/detail/CVE-2023-6606)', '[CVE-2023-6817](https://nvd.nist.gov/vuln/detail/CVE-2023-6817)', '[CVE-2023-6932](https://nvd.nist.gov/vuln/detail/CVE-2023-6932)', '[CVE-2023-6931](https://nvd.nist.gov/vuln/detail/CVE-2023-6931)']
  
linux-rt - ['[CVE-2023-6606](https://nvd.nist.gov/vuln/detail/CVE-2023-6606)', '[CVE-2023-6817](https://nvd.nist.gov/vuln/detail/CVE-2023-6817)', '[CVE-2023-6932](https://nvd.nist.gov/vuln/detail/CVE-2023-6932)', '[CVE-2023-6931](https://nvd.nist.gov/vuln/detail/CVE-2023-6931)']
  
linux-aws - ['[CVE-2023-6606](https://nvd.nist.gov/vuln/detail/CVE-2023-6606)', '[CVE-2023-6817](https://nvd.nist.gov/vuln/detail/CVE-2023-6817)', '[CVE-2023-6932](https://nvd.nist.gov/vuln/detail/CVE-2023-6932)', '[CVE-2023-6931](https://nvd.nist.gov/vuln/detail/CVE-2023-6931)']
  
linux-secure - ['[CVE-2023-6606](https://nvd.nist.gov/vuln/detail/CVE-2023-6606)', '[CVE-2023-6817](https://nvd.nist.gov/vuln/detail/CVE-2023-6817)', '[CVE-2023-6932](https://nvd.nist.gov/vuln/detail/CVE-2023-6932)', '[CVE-2023-6931](https://nvd.nist.gov/vuln/detail/CVE-2023-6931)']

### Moderate
  
linux - ['[CVE-2023-6531](https://nvd.nist.gov/vuln/detail/CVE-2023-6531)', '[CVE-2023-6121](https://nvd.nist.gov/vuln/detail/CVE-2023-6121)', '[CVE-2023-46862](https://nvd.nist.gov/vuln/detail/CVE-2023-46862)', '[CVE-2023-51779](https://nvd.nist.gov/vuln/detail/CVE-2023-51779)']
  
linux-rt - ['[CVE-2023-6531](https://nvd.nist.gov/vuln/detail/CVE-2023-6531)', '[CVE-2023-6121](https://nvd.nist.gov/vuln/detail/CVE-2023-6121)', '[CVE-2023-46862](https://nvd.nist.gov/vuln/detail/CVE-2023-46862)', '[CVE-2023-51779](https://nvd.nist.gov/vuln/detail/CVE-2023-51779)']
  
linux-aws - ['[CVE-2023-6531](https://nvd.nist.gov/vuln/detail/CVE-2023-6531)', '[CVE-2023-6121](https://nvd.nist.gov/vuln/detail/CVE-2023-6121)', '[CVE-2023-46862](https://nvd.nist.gov/vuln/detail/CVE-2023-46862)', '[CVE-2023-51779](https://nvd.nist.gov/vuln/detail/CVE-2023-51779)']
  
linux-secure - ['[CVE-2023-6531](https://nvd.nist.gov/vuln/detail/CVE-2023-6531)', '[CVE-2023-6121](https://nvd.nist.gov/vuln/detail/CVE-2023-6121)', '[CVE-2023-46862](https://nvd.nist.gov/vuln/detail/CVE-2023-46862)', '[CVE-2023-51779](https://nvd.nist.gov/vuln/detail/CVE-2023-51779)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-rt', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-5.10.206-1.ph4.x86_64.rpm | size : 32M , sha256 : c4583d81b7c60a5342ecee6de64728d676848c748810e658e2225e1b0a6938ea , build time : Sat, 13 Jan 2024 01:05:01 UTC
  
linux-api-headers-5.10.206-1.ph4.noarch.rpm | size : 1.3M , sha256 : 7da5c8f8a5aa06c2965cd1f1bf2d701a320ad6c11283e2f55d034a683fe027ce , build time : Fri, 12 Jan 2024 23:23:40 UTC
  
linux-aws-5.10.206-1.ph4.x86_64.rpm | size : 25M , sha256 : 45e342c3a7e683bb6213fda65c5987528999f82528aa5e5a85ef164d64589f6c , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-aws-devel-5.10.206-1.ph4.x86_64.rpm | size : 12M , sha256 : 55f378fbbbc59cfa28cca6ffeca1234d540d9a09b2144f6b3882d7dcff235a82 , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-aws-docs-5.10.206-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 798c84cbea9426098277dc19995aed74e879deddc8d4baa34874f938f61b5974 , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-aws-drivers-gpu-5.10.206-1.ph4.x86_64.rpm | size : 2.3M , sha256 : 221a9dfe39c31238926a69af4a6abd4ee4f9074391c073ac20526c85d93e1736 , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-aws-oprofile-5.10.206-1.ph4.x86_64.rpm | size : 48K , sha256 : be1b54aac92563ea0451bdb3c177f0f49d813353d7a991894cf8eb13cbb8e2da , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-aws-sound-5.10.206-1.ph4.x86_64.rpm | size : 272K , sha256 : f911adb2a07ca7b4dc0e4260521b51a5c49b62c2f5a1e3f5b21277d03b6e7b2d , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-devel-5.10.206-1.ph4.x86_64.rpm | size : 12M , sha256 : 5240dbadf688c62720d189709664a51adfcb3500f1c71be690052f5f602ee7c4 , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-docs-5.10.206-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 7e473b888b17cdd0701a3e457ee643ac080bd3d837d9475ee6766f26b3110e6c , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-drivers-gpu-5.10.206-1.ph4.x86_64.rpm | size : 3.8M , sha256 : bc64631c90a9a04e171bafaa8f98d6e73d10fec9bf3e7048b578ad301eb26b5a , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-drivers-intel-sgx-5.10.206-1.ph4.x86_64.rpm | size : 64K , sha256 : 0097eac96c880e6c4893921d8737d37229bea2c05a208683d85e1d59ba108d5c , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-drivers-sound-5.10.206-1.ph4.x86_64.rpm | size : 664K , sha256 : 45b62de934f26eedde269591396dd7c78ba7fce3cf52d5255faac8ddbc8216d1 , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-esx-5.10.206-1.ph4.x86_64.rpm | size : 15M , sha256 : bdaea970b2e8a6dbea55368d5661cae2cca02a211cfd74301f1ca9fdc0e3d75b , build time : Sat, 13 Jan 2024 01:03:24 UTC
  
linux-esx-devel-5.10.206-1.ph4.x86_64.rpm | size : 11M , sha256 : 063bbea472106edf1023e2ece988a29c22768f4e5f67b2a28d439ca25b0c2310 , build time : Fri, 12 Jan 2024 23:24:57 UTC
  
linux-esx-docs-5.10.206-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 32cae603a4c87772f356a419484f9f87f021feb71cc87dc4bdaeafe31979f00d , build time : Fri, 12 Jan 2024 23:24:57 UTC
  
linux-oprofile-5.10.206-1.ph4.x86_64.rpm | size : 72K , sha256 : 1c8b215367e38572c27cddd1b4813c187bf985f6a7d430cee4dabb85f01bcf86 , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-python3-perf-5.10.206-1.ph4.x86_64.rpm | size : 176K , sha256 : 3de14fbffd79222016497e95b28d1b443e70f43f2a0b774f372faa5cb1cc2154 , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
linux-rt-5.10.206-1.ph4.x86_64.rpm | size : 31M , sha256 : 9f794e97112f007caaebaaf42a62b6ef847e7a2c9cad3010d08f0bac7e11ef4b , build time : Sat, 13 Jan 2024 01:03:00 UTC
  
linux-rt-devel-5.10.206-1.ph4.x86_64.rpm | size : 12M , sha256 : 9d86475065579609f59dc62ac146f0bb64fdc0afb195094e7aec888cd55a9541 , build time : Fri, 12 Jan 2024 23:25:10 UTC
  
linux-rt-docs-5.10.206-1.ph4.x86_64.rpm | size : 7.8M , sha256 : b633dc39ef5a95b0a3046e8303059dab6b6935bafb66c0cb89dd777909ef35aa , build time : Fri, 12 Jan 2024 23:25:10 UTC
  
linux-secure-5.10.206-1.ph4.x86_64.rpm | size : 26M , sha256 : 06f6a47868f3d98a7f846a65d8e2f248199df89d3fe7101313998853a163852d , build time : Sat, 13 Jan 2024 01:03:04 UTC
  
linux-secure-devel-5.10.206-1.ph4.x86_64.rpm | size : 12M , sha256 : 013ea73d3585545362c39d1ffc5d15e9d7bfa81e0212ab4bb352ed6528c46e52 , build time : Fri, 12 Jan 2024 23:24:56 UTC
  
linux-secure-docs-5.10.206-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 241c56c22d49d6742c3ba724a6e662430e6dd33357a5e4f79bf095f3f2197f9f , build time : Fri, 12 Jan 2024 23:24:56 UTC
  
linux-tools-5.10.206-1.ph4.x86_64.rpm | size : 1.7M , sha256 : b13c226f46afcd43c39f7a6a027f58e683c1a6866d5726842c701148ad78f520 , build time : Fri, 12 Jan 2024 23:25:03 UTC
  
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
