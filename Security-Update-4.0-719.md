



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0719
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-12-05
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'grpc'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2024-50154](https://nvd.nist.gov/vuln/detail/CVE-2024-50154)', '[CVE-2024-50055](https://nvd.nist.gov/vuln/detail/CVE-2024-50055)', '[CVE-2024-50143](https://nvd.nist.gov/vuln/detail/CVE-2024-50143)']
  
grpc - ['[CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487)']

### Moderate
  
linux - ['[CVE-2024-50038](https://nvd.nist.gov/vuln/detail/CVE-2024-50038)', '[CVE-2024-50018](https://nvd.nist.gov/vuln/detail/CVE-2024-50018)', '[CVE-2024-50014](https://nvd.nist.gov/vuln/detail/CVE-2024-50014)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-5.10.229-5.ph4.x86_64.rpm | size : 32M , sha256 : 74e20bb760abaa7427c76d73b1e4dac145525c7fbbf4da1a2d717142eca59947 , build time : Thu, 05 Dec 2024 11:28:16 UTC
  
linux-aws-5.10.229-5.ph4.x86_64.rpm | size : 25M , sha256 : df4ddf5b8578bafb094c1f7ceaa9356191d07319ee88dfc3232d4129445cb9b2 , build time : Thu, 05 Dec 2024 09:49:55 UTC
  
linux-aws-devel-5.10.229-5.ph4.x86_64.rpm | size : 12M , sha256 : e9f24f007d6941c7b96467f63ed2ac75fc52bc9ff8688899c5187716ab679c3f , build time : Thu, 05 Dec 2024 09:49:55 UTC
  
linux-aws-docs-5.10.229-5.ph4.x86_64.rpm | size : 7.8M , sha256 : 930d08b9f4dc7d0a06bfe24ddb1542a12d1fbde28089e1b9a6318dca26a473ff , build time : Thu, 05 Dec 2024 09:49:55 UTC
  
linux-aws-drivers-gpu-5.10.229-5.ph4.x86_64.rpm | size : 2.3M , sha256 : d7fe7f80d92f5d48e0347affe004e69f4b95d00d3855a647f8c0a302dcd1502f , build time : Thu, 05 Dec 2024 09:49:55 UTC
  
linux-aws-oprofile-5.10.229-5.ph4.x86_64.rpm | size : 52K , sha256 : e2d425c7aef33379ab542ca8df37291b5c00b74ddf1acfeaca587b9f7bf3de4b , build time : Thu, 05 Dec 2024 09:49:55 UTC
  
linux-aws-sound-5.10.229-5.ph4.x86_64.rpm | size : 276K , sha256 : c951fef860824af01f23827628b5bf655095f1234f6102f6945685a61d31eefe , build time : Thu, 05 Dec 2024 09:49:55 UTC
  
linux-devel-5.10.229-5.ph4.x86_64.rpm | size : 12M , sha256 : 8c6673f42f19838bbf4d04b4116cebea86c99c63a884bc27077f400d47912b93 , build time : Thu, 05 Dec 2024 09:49:56 UTC
  
linux-docs-5.10.229-5.ph4.x86_64.rpm | size : 7.9M , sha256 : 471c8aa6fc6637964db8e13d211f1f13de1a2111322f39379e4edde0066b0926 , build time : Thu, 05 Dec 2024 09:49:56 UTC
  
linux-drivers-gpu-5.10.229-5.ph4.x86_64.rpm | size : 3.8M , sha256 : 040f7e1f08b64f31d410328d3fc33f8f5eadee55adc8bc791c2df32084dbba0e , build time : Thu, 05 Dec 2024 09:49:56 UTC
  
linux-drivers-intel-sgx-5.10.229-5.ph4.x86_64.rpm | size : 68K , sha256 : 109174be1909473e20ba7900994ecc8ebe61caaed520f4f2d6419a82b2d799bc , build time : Thu, 05 Dec 2024 09:49:56 UTC
  
linux-drivers-sound-5.10.229-5.ph4.x86_64.rpm | size : 672K , sha256 : fba703799a3d88a434fad477b7a3145cfe3b47b8b693451d72b48ccbce408dab , build time : Thu, 05 Dec 2024 09:49:56 UTC
  
linux-esx-5.10.229-5.ph4.x86_64.rpm | size : 14M , sha256 : 7d7327008c96dc1a078b435df0f3a0ca5af94748ce0020f77d3ebbfa0af719a1 , build time : Thu, 05 Dec 2024 11:28:23 UTC
  
linux-esx-devel-5.10.229-5.ph4.x86_64.rpm | size : 11M , sha256 : d6872d15f3bcfff96fcdda0467db3f5b5fdd2c55aa1aea2b73cbf13e3a9546d5 , build time : Thu, 05 Dec 2024 09:49:46 UTC
  
linux-esx-docs-5.10.229-5.ph4.x86_64.rpm | size : 7.9M , sha256 : 20385d7ddab1a9d89c0596ea402d13316b750146620e61ad195454b90e50f983 , build time : Thu, 05 Dec 2024 09:49:46 UTC
  
linux-oprofile-5.10.229-5.ph4.x86_64.rpm | size : 76K , sha256 : 08933ee7a78c07fa497b072497acd8c9f67e316cdb676bf21456cab14f73c42a , build time : Thu, 05 Dec 2024 09:49:56 UTC
  
linux-python3-perf-5.10.229-5.ph4.x86_64.rpm | size : 180K , sha256 : ea1d48188a26661ae50174ad2aa60d9fa35af3a18e657aadd6a3a23f6fb3fa99 , build time : Thu, 05 Dec 2024 09:49:56 UTC
  
linux-secure-5.10.229-5.ph4.x86_64.rpm | size : 26M , sha256 : 98a9959ffdf24e8bd64e205b29b16519b9b498dcc8d6cd2d05052925e6e6d2fa , build time : Thu, 05 Dec 2024 11:29:27 UTC
  
linux-secure-devel-5.10.229-5.ph4.x86_64.rpm | size : 12M , sha256 : 61162a5a5025a497e9f824b6eadbf7f79460fb6aea2c51e7d55e604a69e46806 , build time : Thu, 05 Dec 2024 09:49:46 UTC
  
linux-secure-docs-5.10.229-5.ph4.x86_64.rpm | size : 7.8M , sha256 : bb74a51566fae7cdfd1271b4e5e4d93f2e7d1bdea7cddc1671c19857ba53bf6e , build time : Thu, 05 Dec 2024 09:49:46 UTC
  
linux-tools-5.10.229-5.ph4.x86_64.rpm | size : 1.7M , sha256 : b0e2bdf99856f5d34b7752180a2881fe3654c0fc529d65186df3cc8dd4a1db8b , build time : Thu, 05 Dec 2024 09:49:56 UTC
  
grpc-1.59.3-1.ph4.x86_64.rpm | size : 5.5M , sha256 : 8d350ee1905f9224d21fb891798cc5defbe209b6aa2a9b05c27d1e41d1d2a4c6 , build time : Thu, 05 Dec 2024 10:20:11 UTC
  
grpc-devel-1.59.3-1.ph4.x86_64.rpm | size : 220K , sha256 : 3858be450335d21bd9a815c6dbf9106ec05dfb3b77d35fe8210d70e707fb28ef , build time : Thu, 05 Dec 2024 10:20:11 UTC
