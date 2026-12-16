



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-92-1078

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-11-13

Affected Release: 5.0-92

## Details

Updates of ['curl', 'linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical

curl - ['[BDSA-2026-37215](https://nvd.nist.gov/vuln/detail/BDSA-2026-37215)', '[BDSA-2026-37245](https://nvd.nist.gov/vuln/detail/BDSA-2026-37245)', '[CVE-2026-87866](https://nvd.nist.gov/vuln/detail/CVE-2026-87866)', '[BDSA-2026-37211](https://nvd.nist.gov/vuln/detail/BDSA-2026-37211)', '[CVE-2026-86413](https://nvd.nist.gov/vuln/detail/CVE-2026-86413)', '[BDSA-2026-37247](https://nvd.nist.gov/vuln/detail/BDSA-2026-37247)']

### Important

curl - ['[CVE-2026-92391](https://nvd.nist.gov/vuln/detail/CVE-2026-92391)', '[CVE-2026-86415](https://nvd.nist.gov/vuln/detail/CVE-2026-86415)', '[CVE-2026-92386](https://nvd.nist.gov/vuln/detail/CVE-2026-92386)', '[CVE-2026-92392](https://nvd.nist.gov/vuln/detail/CVE-2026-92392)', '[CVE-2026-92390](https://nvd.nist.gov/vuln/detail/CVE-2026-92390)', '[BDSA-2026-37222](https://nvd.nist.gov/vuln/detail/BDSA-2026-37222)', '[CVE-2026-87863](https://nvd.nist.gov/vuln/detail/CVE-2026-87863)', '[CVE-2026-87865](https://nvd.nist.gov/vuln/detail/CVE-2026-87865)', '[CVE-2026-86410](https://nvd.nist.gov/vuln/detail/CVE-2026-86410)', '[BDSA-2026-37183](https://nvd.nist.gov/vuln/detail/BDSA-2026-37183)', '[BDSA-2026-37251](https://nvd.nist.gov/vuln/detail/BDSA-2026-37251)', '[BDSA-2026-37255](https://nvd.nist.gov/vuln/detail/BDSA-2026-37255)', '[CVE-2026-92387](https://nvd.nist.gov/vuln/detail/CVE-2026-92387)', '[CVE-2026-107928](https://nvd.nist.gov/vuln/detail/CVE-2026-107928)', '[CVE-2026-107929](https://nvd.nist.gov/vuln/detail/CVE-2026-107929)']

linux-esx - ['[CVE-2026-100080](https://nvd.nist.gov/vuln/detail/CVE-2026-100080)', '[CVE-2026-100082](https://nvd.nist.gov/vuln/detail/CVE-2026-100082)']

linux - ['[CVE-2026-100080](https://nvd.nist.gov/vuln/detail/CVE-2026-100080)', '[CVE-2026-100082](https://nvd.nist.gov/vuln/detail/CVE-2026-100082)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

curl-8.23.0-1.ph5.x86_64.rpm | size : 288K , sha256 : ad5bc4aa195ddccd018311d23928b3f4504faea864844bf72e81290418bbc5cb , build time : Fri, 13 Nov 2026 07:46:16 UTC

curl-devel-8.23.0-1.ph5.x86_64.rpm | size : 852K , sha256 : fbe9e28884baf0894ad1fdc37fe069bb9732bc3bd53e0b0b93e549b85f26d17b , build time : Fri, 13 Nov 2026 07:46:16 UTC

curl-libs-8.23.0-1.ph5.x86_64.rpm | size : 416K , sha256 : ff4200c7d21047b4d637c855e46a7c434634ad3eaa7caaff7a2791f110c6e0bc , build time : Fri, 13 Nov 2026 07:46:16 UTC

linux-esx-6.12.116-1.ph5.x86_64.rpm | size : 19M , sha256 : 95c888be4696412ec7514275a3b1061338f05f5efbefaaaf25ac9514503d6099 , build time : Fri, 13 Nov 2026 07:46:40 UTC

linux-esx-devel-6.12.116-1.ph5.x86_64.rpm | size : 13M , sha256 : 520d0c958244c1f866b00bd44e084a08984eb7b813004ac3494f41eb37ffce8c , build time : Fri, 13 Nov 2026 07:46:40 UTC

linux-esx-docs-6.12.116-1.ph5.x86_64.rpm | size : 11M , sha256 : ef7e244c7debb85f4b55efc0ce633a17067f541f83637f28f0a29ef9d7d6af55 , build time : Fri, 13 Nov 2026 07:46:40 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612116001.ph5.x86_64.rpm | size : 552K , sha256 : edb5487d3bdce0e50db4cf5ce83a0862d8d1a1bf5d153e9d66ec71c3dd84a8f0 , build time : Fri, 13 Nov 2026 08:22:37 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612116001.ph5.x86_64.rpm | size : 228K , sha256 : 2e40d85f83e62d9201a3f6359be66af054c3f7da461316d277f23538df6e1a94 , build time : Fri, 13 Nov 2026 08:22:44 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612116001.ph5.x86_64.rpm | size : 40K , sha256 : b920731e428458eab5a41592e98555663d973c8a17e6ce787340fb4197ad0910 , build time : Fri, 13 Nov 2026 08:22:44 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612116001.ph5.x86_64.rpm | size : 100K , sha256 : 985044a1020c850cdc13032c83b2ac561151e815be889bfdf00bb6b0cfadf4a2 , build time : Fri, 13 Nov 2026 08:22:08 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612116001.ph5.x86_64.rpm | size : 20K , sha256 : f13a22ee40c715b774d461143659d665bbf5f0eac4c52b86b50eff8e19e3c35c , build time : Fri, 13 Nov 2026 08:22:08 UTC

linux-esx-drivers-intel-ice-2.6.7-2.0612116001.ph5.x86_64.rpm | size : 484K , sha256 : 85c5cc69ba7828b407d26ca8800adf20e7401adbaac304222dcf6d57bfcc89bb , build time : Fri, 13 Nov 2026 08:22:23 UTC

linux-esx-drivers-intel-ice-docs-2.6.7-2.0612116001.ph5.x86_64.rpm | size : 52K , sha256 : afd60e9cc25ec040c3972482dd87851160690666806d5bbc88fe8728a0d690ce , build time : Fri, 13 Nov 2026 08:22:23 UTC

linux-6.12.116-1.ph5.x86_64.rpm | size : 52M , sha256 : 948d922492cd5ab752b9330dc3d312313cf0c6c5f0e985e546a64f7b8b3dca3b , build time : Fri, 13 Nov 2026 07:48:33 UTC

linux-devel-6.12.116-1.ph5.x86_64.rpm | size : 14M , sha256 : d852bc4378f6cf6c3c3d5f2ca2d8bc4e54b91991ae963ed43ad82c929446c9ce , build time : Fri, 13 Nov 2026 07:48:33 UTC

linux-docs-6.12.116-1.ph5.x86_64.rpm | size : 11M , sha256 : 09fa17841fc7ab61c09990f42e234db6aac36e732b643e8343bde0359716a377 , build time : Fri, 13 Nov 2026 07:48:33 UTC

linux-drivers-gpu-6.12.116-1.ph5.x86_64.rpm | size : 7.7M , sha256 : 0274168e375cf390d7701087c8fa7df7b6fce43c7a27e1bfd7044e6a7b7b918a , build time : Fri, 13 Nov 2026 07:48:33 UTC

linux-drivers-intel-i40e-2.30.18-2.0612116001.ph5.x86_64.rpm | size : 288K , sha256 : 2b58886b71734d85c28ac6785a3a1fc2b18b044d2107536c73762db8e1db82b4 , build time : Fri, 13 Nov 2026 08:59:05 UTC

linux-drivers-intel-i40e-docs-2.30.18-2.0612116001.ph5.x86_64.rpm | size : 40K , sha256 : 5493170344d99160ee37cd3e937c86c72f5d7689474897f78bc7f27056aff2a4 , build time : Fri, 13 Nov 2026 08:59:05 UTC

linux-drivers-intel-iavf-4.13.16-2.0612116001.ph5.x86_64.rpm | size : 120K , sha256 : 5f52fd3ed38ce548e7e88b6972e51aad778a73ba6158817c912ef575056c8daf , build time : Fri, 13 Nov 2026 08:59:34 UTC

linux-drivers-intel-iavf-docs-4.13.16-2.0612116001.ph5.x86_64.rpm | size : 20K , sha256 : 5c350b805ac2529261b4cfb4e2620a1b81916d2e13204df96fdc4b03885440b0 , build time : Fri, 13 Nov 2026 08:59:34 UTC

linux-drivers-intel-ice-2.6.7-2.0612116001.ph5.x86_64.rpm | size : 604K , sha256 : 2136f1404a4eb7ad5d5a61bc826009a65afcf7ce9bcaeb9da0bcbd0117e8a6ee , build time : Fri, 13 Nov 2026 08:59:25 UTC

linux-drivers-intel-ice-docs-2.6.7-2.0612116001.ph5.x86_64.rpm | size : 52K , sha256 : 2167c997589d86570d6b62b6966187bb545b52c0bf3aa50d942a9e3cc68b25d4 , build time : Fri, 13 Nov 2026 08:59:25 UTC

linux-drivers-sound-6.12.116-1.ph5.x86_64.rpm | size : 976K , sha256 : 64cf7018ae6c0f77bbdba0f7fbbaea88e6d8cdeba6971bb73d06698471206953 , build time : Fri, 13 Nov 2026 07:48:33 UTC

linux-esx-6.12.116-1.ph5.x86_64.rpm | size : 19M , sha256 : 95c888be4696412ec7514275a3b1061338f05f5efbefaaaf25ac9514503d6099 , build time : Fri, 13 Nov 2026 07:46:40 UTC

linux-esx-devel-6.12.116-1.ph5.x86_64.rpm | size : 13M , sha256 : 520d0c958244c1f866b00bd44e084a08984eb7b813004ac3494f41eb37ffce8c , build time : Fri, 13 Nov 2026 07:46:40 UTC

linux-esx-docs-6.12.116-1.ph5.x86_64.rpm | size : 11M , sha256 : ef7e244c7debb85f4b55efc0ce633a17067f541f83637f28f0a29ef9d7d6af55 , build time : Fri, 13 Nov 2026 07:46:40 UTC

linux-esx-drivers-bcm-bnxt_en-238.1.138.5-1.0612116001.ph5.x86_64.rpm | size : 552K , sha256 : edb5487d3bdce0e50db4cf5ce83a0862d8d1a1bf5d153e9d66ec71c3dd84a8f0 , build time : Fri, 13 Nov 2026 08:22:37 UTC

linux-esx-drivers-intel-i40e-2.30.18-2.0612116001.ph5.x86_64.rpm | size : 228K , sha256 : 2e40d85f83e62d9201a3f6359be66af054c3f7da461316d277f23538df6e1a94 , build time : Fri, 13 Nov 2026 08:22:44 UTC

linux-esx-drivers-intel-i40e-docs-2.30.18-2.0612116001.ph5.x86_64.rpm | size : 40K , sha256 : b920731e428458eab5a41592e98555663d973c8a17e6ce787340fb4197ad0910 , build time : Fri, 13 Nov 2026 08:22:44 UTC

linux-esx-drivers-intel-iavf-4.13.16-2.0612116001.ph5.x86_64.rpm | size : 100K , sha256 : 985044a1020c850cdc13032c83b2ac561151e815be889bfdf00bb6b0cfadf4a2 , build time : Fri, 13 Nov 2026 08:22:08 UTC

linux-esx-drivers-intel-iavf-docs-4.13.16-2.0612116001.ph5.x86_64.rpm | size : 20K , sha256 : f13a22ee40c715b774d461143659d665bbf5f0eac4c52b86b50eff8e19e3c35c , build time : Fri, 13 Nov 2026 08:22:08 UTC

linux-esx-drivers-intel-ice-2.6.7-2.0612116001.ph5.x86_64.rpm | size : 484K , sha256 : 85c5cc69ba7828b407d26ca8800adf20e7401adbaac304222dcf6d57bfcc89bb , build time : Fri, 13 Nov 2026 08:22:23 UTC

linux-esx-drivers-intel-ice-docs-2.6.7-2.0612116001.ph5.x86_64.rpm | size : 52K , sha256 : afd60e9cc25ec040c3972482dd87851160690666806d5bbc88fe8728a0d690ce , build time : Fri, 13 Nov 2026 08:22:23 UTC

linux-python3-perf-6.12.116-1.ph5.x86_64.rpm | size : 1.7M , sha256 : f3431573640c051f7ccf15948ef5635abcb5e9f93c7bf5f8eb72baf03b294cc2 , build time : Fri, 13 Nov 2026 07:48:33 UTC

linux-tools-6.12.116-1.ph5.x86_64.rpm | size : 2.4M , sha256 : ea9f35cc0d68ff3df16a213775a5359b884035168ea87314551ec22457cae4b1 , build time : Fri, 13 Nov 2026 07:48:33 UTC
