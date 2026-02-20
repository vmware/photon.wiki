



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0598
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2023-06-16
  
Affected Release: 3.0

## Details
  
Updates of ['linux-esx', 'openjdk17', 'sysstat', 'linux-aws', 'linux-rt', 'linux-secure', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
openjdk17 - ['[CVE-2023-21930](https://nvd.nist.gov/vuln/detail/CVE-2023-21930)']
  
sysstat - ['[CVE-2023-33204](https://nvd.nist.gov/vuln/detail/CVE-2023-33204)']

### Moderate
  
linux-esx - ['[CVE-2023-1611](https://nvd.nist.gov/vuln/detail/CVE-2023-1611)']
  
openjdk17 - ['[CVE-2023-21967](https://nvd.nist.gov/vuln/detail/CVE-2023-21967)', '[CVE-2022-21360](https://nvd.nist.gov/vuln/detail/CVE-2022-21360)', '[CVE-2023-21954](https://nvd.nist.gov/vuln/detail/CVE-2023-21954)', '[CVE-2023-21939](https://nvd.nist.gov/vuln/detail/CVE-2023-21939)']
  
linux-aws - ['[CVE-2023-1611](https://nvd.nist.gov/vuln/detail/CVE-2023-1611)']
  
linux-rt - ['[CVE-2023-1611](https://nvd.nist.gov/vuln/detail/CVE-2023-1611)']
  
linux-secure - ['[CVE-2023-1611](https://nvd.nist.gov/vuln/detail/CVE-2023-1611)']
  
linux - ['[CVE-2023-1611](https://nvd.nist.gov/vuln/detail/CVE-2023-1611)']

### Low
  
openjdk17 - ['[CVE-2023-21937](https://nvd.nist.gov/vuln/detail/CVE-2023-21937)', '[CVE-2023-21968](https://nvd.nist.gov/vuln/detail/CVE-2023-21968)', '[CVE-2023-21938](https://nvd.nist.gov/vuln/detail/CVE-2023-21938)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux-aws', 'linux-rt', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-4.19.283-3.ph3.x86_64.rpm | size : 11M , sha256 : d5f6e913e50f59375b805b110e9c8361ea3927b4ccc68623990ee62e9b6a2038 , build time : Fri, 16 Jun 2023 03:43:46 UTC
  
linux-esx-devel-4.19.283-3.ph3.x86_64.rpm | size : 13M , sha256 : dea8f67948f54c2d42c1670a0f83703e8a86dc80efa663c021e3803c70e867d3 , build time : Fri, 16 Jun 2023 02:56:53 UTC
  
linux-esx-docs-4.19.283-3.ph3.x86_64.rpm | size : 8.3M , sha256 : 0907fb8d3b81c3b9544de29800c1fd57a1a8472c0c094528d70d4d9ed51d6b2e , build time : Fri, 16 Jun 2023 02:56:53 UTC
  
linux-esx-hmacgen-4.19.283-3.ph3.x86_64.rpm | size : 48K , sha256 : f809672ea355b0894c2ddc455aff2e7d9f60f3ce1d8e9f750d6b30f0dfff4d4e , build time : Fri, 16 Jun 2023 02:56:53 UTC
  
openjdk17-17.0.8-1.ph3.x86_64.rpm | size : 183M , sha256 : 1922e0223db54266c4dc52ef76ddead6b693876c59f9d32bcb249b568ff59491 , build time : Fri, 16 Jun 2023 02:58:10 UTC
  
openjdk17-doc-17.0.8-1.ph3.x86_64.rpm | size : 5.5M , sha256 : e9d749871534bb84829ad272f3bb6acb7a78f333b6590b29f0b76e6faf81e788 , build time : Fri, 16 Jun 2023 02:58:10 UTC
  
openjdk17-src-17.0.8-1.ph3.x86_64.rpm | size : 47M , sha256 : dcdfb6a5052f4d61b79d911267930c20ea1c3089d8488e601af5fbe397f70688 , build time : Fri, 16 Jun 2023 02:58:10 UTC
  
sysstat-12.7.2-1.ph3.x86_64.rpm | size : 624K , sha256 : ff117f5497eb9787aad431076ed8035e6d0b730dbb51daec422ca67b700246fb , build time : Fri, 16 Jun 2023 02:23:02 UTC
  
linux-aws-4.19.283-4.ph3.x86_64.rpm | size : 17M , sha256 : fb1127820cf98e15a63ff550955687b39e4427bfca7c1b3eac1220eb5856b9dd , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-aws-devel-4.19.283-4.ph3.x86_64.rpm | size : 17M , sha256 : fb75702a08e63721ccf20899c9877161d1e61a2afa5bdfc12e3fe146204f9f32 , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-aws-docs-4.19.283-4.ph3.x86_64.rpm | size : 8.2M , sha256 : b2ea79f559df24ed615004b782a8c27a0db5849e472f6f439c5bf3f1a0f12a73 , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-aws-drivers-gpu-4.19.283-4.ph3.x86_64.rpm | size : 1.6M , sha256 : ea105d534e4ea42481e947f390da69367e69f725b8527396379436bba9d3775e , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-aws-hmacgen-4.19.283-4.ph3.x86_64.rpm | size : 32K , sha256 : 8f179115ff2f967d79de4cf5cd7eddf0e48b893d52fdb63603a79afc1c76d32f , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-aws-oprofile-4.19.283-4.ph3.x86_64.rpm | size : 44K , sha256 : 8a6106d7793f51d002fcc1856bd179e0c06fecae8ecb97815cb7bd59102f5398 , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-aws-sound-4.19.283-4.ph3.x86_64.rpm | size : 260K , sha256 : 7e67423c1a8204f7be4fc933bc044783e48b915c72ffb74abc687f05be564599 , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-rt-4.19.283-4.ph3.x86_64.rpm | size : 21M , sha256 : 5a503f74d3650d68ae078ab8ec0171bf5be52113a4b78016ee80f55d692a8786 , build time : Fri, 16 Jun 2023 03:41:57 UTC
  
linux-rt-devel-4.19.283-4.ph3.x86_64.rpm | size : 13M , sha256 : d75b9b44c3debb1ceae15a4f7f2f02b01b3e69aa7b02991f5221b6b4ebd1fe15 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-docs-4.19.283-4.ph3.x86_64.rpm | size : 8.2M , sha256 : ea56521a8887b4e2cd8b19e030e153d8a1e2bc6fa2682b70f82faeae96c8bbfc , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.283-4.ph3.x86_64.rpm | size : 220K , sha256 : 71ddb0e19b45fa84e14721882bfeab0f9f870e52b91f0e8cd3e186c1580afbaf , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.283-4.ph3.x86_64.rpm | size : 220K , sha256 : ec8b06c152c346d397e590f256dd038df66439817fbfaf9a4ae6bd0139e45441 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.283-4.ph3.x86_64.rpm | size : 224K , sha256 : f01ec35a591787d841543466b30f3b224cb7941e932d96f37fe422e38ccce64e , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.283-4.ph3.x86_64.rpm | size : 80K , sha256 : e7e9d46a41c6ee54609e1c8ddc1a23ea6195ddb6685130db021c1cc4d6f95673 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.283-4.ph3.x86_64.rpm | size : 88K , sha256 : e7759fd9cfa655c5e18412d3d18b95c3bf3f02af5312af4f3c007f0794b620d0 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.283-4.ph3.x86_64.rpm | size : 88K , sha256 : 819ac8dfd1fe539211399ca1ecd34280121936f1d112ba372a1ed77f501b92ad , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.283-4.ph3.x86_64.rpm | size : 100K , sha256 : 7a9865b08900e08b9012675e5f9d7a7fff38ffb2ca97fe9e9cc49cef9014c5c2 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.283-4.ph3.x86_64.rpm | size : 416K , sha256 : 5d5fe8e5b59f06b2fd645461048cddc6f4ab667491d265979d3774edf2b88b12 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.283-4.ph3.x86_64.rpm | size : 344K , sha256 : c555664b62b13cc1f93ab49633ec85346f696a8b618108b1f15e2259084c818f , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.283-4.ph3.x86_64.rpm | size : 368K , sha256 : ec1a52b0e76b3c299fb7a79886503dda5b028ef6836988daa7e468b4b34f089d , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.283-4.ph3.x86_64.rpm | size : 376K , sha256 : 3e498921f46a55af0707656d281c91ac288e478e3574989a68bf52266ac48a58 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-secure-4.19.283-4.ph3.x86_64.rpm | size : 24M , sha256 : 6ea79d5e6cb453d7f1aa8121402e4f10ba96bec93fa0e6dd19ed32abc27f8896 , build time : Fri, 16 Jun 2023 03:42:07 UTC
  
linux-secure-devel-4.19.283-4.ph3.x86_64.rpm | size : 13M , sha256 : f10dfc85ca0a4f25bfd4b9b9e62a4a340c7e49fad0f20bbd20637a2e6961038f , build time : Fri, 16 Jun 2023 02:59:28 UTC
  
linux-secure-docs-4.19.283-4.ph3.x86_64.rpm | size : 8.2M , sha256 : ce1637b1dc221e8d1c263adee108807441789ebe6db6e492678881077863c495 , build time : Fri, 16 Jun 2023 02:59:28 UTC
  
linux-secure-hmacgen-4.19.283-4.ph3.x86_64.rpm | size : 36K , sha256 : 29d03167b5fc42839426a8b539333f5e5c56f97017213f77c9d1667b7daf5a24 , build time : Fri, 16 Jun 2023 02:59:28 UTC
  
linux-secure-lkcm-4.19.283-4.ph3.x86_64.rpm | size : 40K , sha256 : 8e5674cad6d98af4a53a09854e21f7a482e6767226724f0a1c89c4431a4f33ae , build time : Fri, 16 Jun 2023 02:59:28 UTC
  
linux-4.19.283-3.ph3.x86_64.rpm | size : 23M , sha256 : 3afa0eb0f7c9bfa580226741babd3c9d0aaea2986b97f9da3bc797d4a3ba1934 , build time : Fri, 16 Jun 2023 03:43:10 UTC
  
linux-aws-4.19.283-4.ph3.x86_64.rpm | size : 17M , sha256 : fb1127820cf98e15a63ff550955687b39e4427bfca7c1b3eac1220eb5856b9dd , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-aws-devel-4.19.283-4.ph3.x86_64.rpm | size : 17M , sha256 : fb75702a08e63721ccf20899c9877161d1e61a2afa5bdfc12e3fe146204f9f32 , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-aws-docs-4.19.283-4.ph3.x86_64.rpm | size : 8.2M , sha256 : b2ea79f559df24ed615004b782a8c27a0db5849e472f6f439c5bf3f1a0f12a73 , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-aws-drivers-gpu-4.19.283-4.ph3.x86_64.rpm | size : 1.6M , sha256 : ea105d534e4ea42481e947f390da69367e69f725b8527396379436bba9d3775e , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-aws-hmacgen-4.19.283-4.ph3.x86_64.rpm | size : 32K , sha256 : 8f179115ff2f967d79de4cf5cd7eddf0e48b893d52fdb63603a79afc1c76d32f , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-aws-oprofile-4.19.283-4.ph3.x86_64.rpm | size : 44K , sha256 : 8a6106d7793f51d002fcc1856bd179e0c06fecae8ecb97815cb7bd59102f5398 , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-aws-sound-4.19.283-4.ph3.x86_64.rpm | size : 260K , sha256 : 7e67423c1a8204f7be4fc933bc044783e48b915c72ffb74abc687f05be564599 , build time : Fri, 16 Jun 2023 02:59:32 UTC
  
linux-devel-4.19.283-3.ph3.x86_64.rpm | size : 13M , sha256 : 2e3c8250172cb3fbefa997197d99637839279d02bd501714790947ba149ce66b , build time : Fri, 16 Jun 2023 03:02:21 UTC
  
linux-docs-4.19.283-3.ph3.x86_64.rpm | size : 8.3M , sha256 : 244455f8ed73a8073635f153509ec1eb47e7fee18a61c73fd4b61bb088182e83 , build time : Fri, 16 Jun 2023 03:02:21 UTC
  
linux-drivers-gpu-4.19.283-3.ph3.x86_64.rpm | size : 1.6M , sha256 : 9ceb8127b9d4560860ab35221ded5a4d3b3b31680d74ed4c2cdc12fe4c982ded , build time : Fri, 16 Jun 2023 03:02:21 UTC
  
linux-drivers-intel-sgx-4.19.283-3.ph3.x86_64.rpm | size : 60K , sha256 : 61f683729b74c4371a2914fd9770d9b9e4df4ef6cf67e436839cb1388b6c743d , build time : Fri, 16 Jun 2023 03:02:21 UTC
  
linux-drivers-sound-4.19.283-3.ph3.x86_64.rpm | size : 568K , sha256 : 7cda1e04c1e8fc950df0415611f046182501adce0b96e97fe06a70f3bbcccf3b , build time : Fri, 16 Jun 2023 03:02:21 UTC
  
linux-esx-4.19.283-3.ph3.x86_64.rpm | size : 11M , sha256 : d5f6e913e50f59375b805b110e9c8361ea3927b4ccc68623990ee62e9b6a2038 , build time : Fri, 16 Jun 2023 03:43:46 UTC
  
linux-esx-devel-4.19.283-3.ph3.x86_64.rpm | size : 13M , sha256 : dea8f67948f54c2d42c1670a0f83703e8a86dc80efa663c021e3803c70e867d3 , build time : Fri, 16 Jun 2023 02:56:53 UTC
  
linux-esx-docs-4.19.283-3.ph3.x86_64.rpm | size : 8.3M , sha256 : 0907fb8d3b81c3b9544de29800c1fd57a1a8472c0c094528d70d4d9ed51d6b2e , build time : Fri, 16 Jun 2023 02:56:53 UTC
  
linux-esx-hmacgen-4.19.283-3.ph3.x86_64.rpm | size : 48K , sha256 : f809672ea355b0894c2ddc455aff2e7d9f60f3ce1d8e9f750d6b30f0dfff4d4e , build time : Fri, 16 Jun 2023 02:56:53 UTC
  
linux-hmacgen-4.19.283-3.ph3.x86_64.rpm | size : 52K , sha256 : 9ad81d3d3214f7a8569c4e40b1b0ca8af063e09055b017be6906163fff5dd17a , build time : Fri, 16 Jun 2023 03:02:21 UTC
  
linux-oprofile-4.19.283-3.ph3.x86_64.rpm | size : 64K , sha256 : 29d242c90987ed0eea793933007eafc09e53451b9dc2bc29d3216babd6ab2483 , build time : Fri, 16 Jun 2023 03:02:21 UTC
  
linux-python3-perf-4.19.283-3.ph3.x86_64.rpm | size : 172K , sha256 : 28e22466b6d4d76e395a4555645976eb63806bf3af62eb854002910a30a6bb61 , build time : Fri, 16 Jun 2023 03:02:21 UTC
  
linux-rt-4.19.283-4.ph3.x86_64.rpm | size : 21M , sha256 : 5a503f74d3650d68ae078ab8ec0171bf5be52113a4b78016ee80f55d692a8786 , build time : Fri, 16 Jun 2023 03:41:57 UTC
  
linux-rt-devel-4.19.283-4.ph3.x86_64.rpm | size : 13M , sha256 : d75b9b44c3debb1ceae15a4f7f2f02b01b3e69aa7b02991f5221b6b4ebd1fe15 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-docs-4.19.283-4.ph3.x86_64.rpm | size : 8.2M , sha256 : ea56521a8887b4e2cd8b19e030e153d8a1e2bc6fa2682b70f82faeae96c8bbfc , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.283-4.ph3.x86_64.rpm | size : 220K , sha256 : 71ddb0e19b45fa84e14721882bfeab0f9f870e52b91f0e8cd3e186c1580afbaf , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.283-4.ph3.x86_64.rpm | size : 220K , sha256 : ec8b06c152c346d397e590f256dd038df66439817fbfaf9a4ae6bd0139e45441 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.283-4.ph3.x86_64.rpm | size : 224K , sha256 : f01ec35a591787d841543466b30f3b224cb7941e932d96f37fe422e38ccce64e , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.283-4.ph3.x86_64.rpm | size : 80K , sha256 : e7e9d46a41c6ee54609e1c8ddc1a23ea6195ddb6685130db021c1cc4d6f95673 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.283-4.ph3.x86_64.rpm | size : 88K , sha256 : e7759fd9cfa655c5e18412d3d18b95c3bf3f02af5312af4f3c007f0794b620d0 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.283-4.ph3.x86_64.rpm | size : 88K , sha256 : 819ac8dfd1fe539211399ca1ecd34280121936f1d112ba372a1ed77f501b92ad , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.283-4.ph3.x86_64.rpm | size : 100K , sha256 : 7a9865b08900e08b9012675e5f9d7a7fff38ffb2ca97fe9e9cc49cef9014c5c2 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.283-4.ph3.x86_64.rpm | size : 416K , sha256 : 5d5fe8e5b59f06b2fd645461048cddc6f4ab667491d265979d3774edf2b88b12 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.283-4.ph3.x86_64.rpm | size : 344K , sha256 : c555664b62b13cc1f93ab49633ec85346f696a8b618108b1f15e2259084c818f , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.283-4.ph3.x86_64.rpm | size : 368K , sha256 : ec1a52b0e76b3c299fb7a79886503dda5b028ef6836988daa7e468b4b34f089d , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.283-4.ph3.x86_64.rpm | size : 376K , sha256 : 3e498921f46a55af0707656d281c91ac288e478e3574989a68bf52266ac48a58 , build time : Fri, 16 Jun 2023 03:02:29 UTC
  
linux-secure-4.19.283-4.ph3.x86_64.rpm | size : 24M , sha256 : 6ea79d5e6cb453d7f1aa8121402e4f10ba96bec93fa0e6dd19ed32abc27f8896 , build time : Fri, 16 Jun 2023 03:42:07 UTC
  
linux-secure-devel-4.19.283-4.ph3.x86_64.rpm | size : 13M , sha256 : f10dfc85ca0a4f25bfd4b9b9e62a4a340c7e49fad0f20bbd20637a2e6961038f , build time : Fri, 16 Jun 2023 02:59:28 UTC
  
linux-secure-docs-4.19.283-4.ph3.x86_64.rpm | size : 8.2M , sha256 : ce1637b1dc221e8d1c263adee108807441789ebe6db6e492678881077863c495 , build time : Fri, 16 Jun 2023 02:59:28 UTC
  
linux-secure-hmacgen-4.19.283-4.ph3.x86_64.rpm | size : 36K , sha256 : 29d03167b5fc42839426a8b539333f5e5c56f97017213f77c9d1667b7daf5a24 , build time : Fri, 16 Jun 2023 02:59:28 UTC
  
linux-secure-lkcm-4.19.283-4.ph3.x86_64.rpm | size : 40K , sha256 : 8e5674cad6d98af4a53a09854e21f7a482e6767226724f0a1c89c4431a4f33ae , build time : Fri, 16 Jun 2023 02:59:28 UTC
  
linux-tools-4.19.283-3.ph3.x86_64.rpm | size : 9.8M , sha256 : 915bade6c48a2291e0aeb8013ef79e7277a54c7e38588ac67a9430f125c9072e , build time : Fri, 16 Jun 2023 03:02:21 UTC
