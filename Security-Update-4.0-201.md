



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0201
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-06-21
  
Affected Release: 4.0

## Details
  
Updates of ['linux-secure', 'linux-rt', 'linux-esx', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-secure - ['[CVE-2022-30594](https://nvd.nist.gov/vuln/detail/CVE-2022-30594)', '[CVE-2022-1158](https://nvd.nist.gov/vuln/detail/CVE-2022-1158)', '[CVE-2022-29582](https://nvd.nist.gov/vuln/detail/CVE-2022-29582)', '[CVE-2022-28893](https://nvd.nist.gov/vuln/detail/CVE-2022-28893)', '[CVE-2021-4197](https://nvd.nist.gov/vuln/detail/CVE-2021-4197)', '[CVE-2022-1729](https://nvd.nist.gov/vuln/detail/CVE-2022-1729)', '[CVE-2022-1786](https://nvd.nist.gov/vuln/detail/CVE-2022-1786)', '[CVE-2022-1353](https://nvd.nist.gov/vuln/detail/CVE-2022-1353)', '[CVE-2022-29581](https://nvd.nist.gov/vuln/detail/CVE-2022-29581)']
  
linux-rt - ['[CVE-2022-30594](https://nvd.nist.gov/vuln/detail/CVE-2022-30594)', '[CVE-2022-1158](https://nvd.nist.gov/vuln/detail/CVE-2022-1158)', '[CVE-2022-29582](https://nvd.nist.gov/vuln/detail/CVE-2022-29582)', '[CVE-2022-28893](https://nvd.nist.gov/vuln/detail/CVE-2022-28893)', '[CVE-2021-4197](https://nvd.nist.gov/vuln/detail/CVE-2021-4197)', '[CVE-2022-1729](https://nvd.nist.gov/vuln/detail/CVE-2022-1729)', '[CVE-2022-1786](https://nvd.nist.gov/vuln/detail/CVE-2022-1786)', '[CVE-2022-1353](https://nvd.nist.gov/vuln/detail/CVE-2022-1353)', '[CVE-2022-29581](https://nvd.nist.gov/vuln/detail/CVE-2022-29581)']
  
linux-esx - ['[CVE-2022-1729](https://nvd.nist.gov/vuln/detail/CVE-2022-1729)']
  
linux-aws - ['[CVE-2022-30594](https://nvd.nist.gov/vuln/detail/CVE-2022-30594)', '[CVE-2022-1158](https://nvd.nist.gov/vuln/detail/CVE-2022-1158)', '[CVE-2022-29582](https://nvd.nist.gov/vuln/detail/CVE-2022-29582)', '[CVE-2022-28893](https://nvd.nist.gov/vuln/detail/CVE-2022-28893)', '[CVE-2021-4197](https://nvd.nist.gov/vuln/detail/CVE-2021-4197)', '[CVE-2022-1729](https://nvd.nist.gov/vuln/detail/CVE-2022-1729)', '[CVE-2022-1786](https://nvd.nist.gov/vuln/detail/CVE-2022-1786)', '[CVE-2022-1353](https://nvd.nist.gov/vuln/detail/CVE-2022-1353)', '[CVE-2022-29581](https://nvd.nist.gov/vuln/detail/CVE-2022-29581)']

### Moderate
  
linux-secure - ['[CVE-2022-2991](https://nvd.nist.gov/vuln/detail/CVE-2022-2991)', '[CVE-2022-0854](https://nvd.nist.gov/vuln/detail/CVE-2022-0854)', '[CVE-2022-0494](https://nvd.nist.gov/vuln/detail/CVE-2022-0494)', '[CVE-2022-0001](https://nvd.nist.gov/vuln/detail/CVE-2022-0001)', '[CVE-2022-1516](https://nvd.nist.gov/vuln/detail/CVE-2022-1516)']
  
linux-rt - ['[CVE-2022-2991](https://nvd.nist.gov/vuln/detail/CVE-2022-2991)', '[CVE-2022-0854](https://nvd.nist.gov/vuln/detail/CVE-2022-0854)', '[CVE-2022-0494](https://nvd.nist.gov/vuln/detail/CVE-2022-0494)', '[CVE-2022-0001](https://nvd.nist.gov/vuln/detail/CVE-2022-0001)', '[CVE-2022-1516](https://nvd.nist.gov/vuln/detail/CVE-2022-1516)']
  
linux-esx - ['[CVE-2022-0001](https://nvd.nist.gov/vuln/detail/CVE-2022-0001)']
  
linux-aws - ['[CVE-2022-2991](https://nvd.nist.gov/vuln/detail/CVE-2022-2991)', '[CVE-2022-0854](https://nvd.nist.gov/vuln/detail/CVE-2022-0854)', '[CVE-2022-0494](https://nvd.nist.gov/vuln/detail/CVE-2022-0494)', '[CVE-2022-0001](https://nvd.nist.gov/vuln/detail/CVE-2022-0001)', '[CVE-2022-1516](https://nvd.nist.gov/vuln/detail/CVE-2022-1516)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux-rt', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-secure-5.10.118-1.ph4.x86_64.rpm | size : 26M , sha256 : 8e48db50f5d08cd55d17f48d8e2852e8bf1575f7a1fbd4479014831a15a30a93 , build time : Tue, 21 Jun 2022 04:22:20 UTC
  
linux-secure-devel-5.10.118-1.ph4.x86_64.rpm | size : 12M , sha256 : 178651e3635bb3bacdb53ce96d75fe538a3c516931f8f85a14625d3c8ba4d1b7 , build time : Tue, 21 Jun 2022 02:57:52 UTC
  
linux-secure-docs-5.10.118-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 5c9b53e80f4bb50567f328a918d68b77c7ba37fdcbb1e0cbf4fd933349a1889a , build time : Tue, 21 Jun 2022 02:57:52 UTC
  
linux-rt-5.10.118-1.ph4.x86_64.rpm | size : 28M , sha256 : 1c06c9e2cfbdb1323ad8de621ce487aa6fc71b338657a8824b0d31248f4db8ea , build time : Tue, 21 Jun 2022 04:23:11 UTC
  
linux-rt-devel-5.10.118-1.ph4.x86_64.rpm | size : 12M , sha256 : 03a8a8e4ec94d1d57d971b7de90a5a5e3d5513042ae7571b056946f4523a19b6 , build time : Tue, 21 Jun 2022 02:58:17 UTC
  
linux-rt-docs-5.10.118-1.ph4.x86_64.rpm | size : 7.8M , sha256 : f158b87c69348c402f590aa11ef89c3f5b467518db4853d3775170c2987ea281 , build time : Tue, 21 Jun 2022 02:58:17 UTC
  
linux-esx-5.10.118-1.ph4.x86_64.rpm | size : 13M , sha256 : 09fb9850fe8f487a1cdaf5e8ea2af8f0cfdbe22cc9f9607b3194e1b5a274ce2a , build time : Tue, 21 Jun 2022 04:22:49 UTC
  
linux-esx-devel-5.10.118-1.ph4.x86_64.rpm | size : 11M , sha256 : d7a34a4c4fb18290e0bf66064910bdcd7a6fa46051e50cdafab858e058442d03 , build time : Tue, 21 Jun 2022 02:57:53 UTC
  
linux-esx-docs-5.10.118-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 855b912e013f874d5c099bf65edd65844a298b5c02c1422bce998c679faeebb2 , build time : Tue, 21 Jun 2022 02:57:53 UTC
  
linux-aws-5.10.118-1.ph4.x86_64.rpm | size : 23M , sha256 : 1fba35b83437564cf7bee6c0680811db2cefc2f011f4abf76c7817a5d15b7a25 , build time : Tue, 21 Jun 2022 02:58:09 UTC
  
linux-aws-devel-5.10.118-1.ph4.x86_64.rpm | size : 12M , sha256 : 302de72167e5248555942f1f407e0dce6930aede4e1e441b1a1244e7392fd3cc , build time : Tue, 21 Jun 2022 02:58:09 UTC
  
linux-aws-docs-5.10.118-1.ph4.x86_64.rpm | size : 7.8M , sha256 : c2b1ab9010297a072c32e0179bc2e0009fc791aace89937957976da9e6dd3e69 , build time : Tue, 21 Jun 2022 02:58:09 UTC
  
linux-aws-drivers-gpu-5.10.118-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 39480fdad757c995a04fc52beb161cdbebd9167f8c322c36575f4cd82820afac , build time : Tue, 21 Jun 2022 02:58:09 UTC
  
linux-aws-oprofile-5.10.118-1.ph4.x86_64.rpm | size : 40K , sha256 : ab0c69d8a1b5be8d2848df3a3952f432522e4311009fd865e3107f81213d20fe , build time : Tue, 21 Jun 2022 02:58:09 UTC
  
linux-aws-sound-5.10.118-1.ph4.x86_64.rpm | size : 256K , sha256 : 27d25b16411306018efdb9e3716f19d748fb8f1b9d39f76d3dfc18b244cd85cb , build time : Tue, 21 Jun 2022 02:58:09 UTC
