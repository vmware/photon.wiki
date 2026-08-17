



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0130
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-10-30
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux-esx', 'linux-secure', 'linux-rt', 'grub2', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2023-46813](https://nvd.nist.gov/vuln/detail/CVE-2023-46813)']
  
linux-secure - ['[CVE-2023-5717](https://nvd.nist.gov/vuln/detail/CVE-2023-5717)']
  
linux-rt - ['[CVE-2023-5717](https://nvd.nist.gov/vuln/detail/CVE-2023-5717)']
  
grub2 - ['[CVE-2023-4692](https://nvd.nist.gov/vuln/detail/CVE-2023-4692)']
  
linux - ['[CVE-2023-52479](https://nvd.nist.gov/vuln/detail/CVE-2023-52479)', '[CVE-2023-52503](https://nvd.nist.gov/vuln/detail/CVE-2023-52503)', '[CVE-2023-52519](https://nvd.nist.gov/vuln/detail/CVE-2023-52519)', '[CVE-2023-52525](https://nvd.nist.gov/vuln/detail/CVE-2023-52525)', '[CVE-2023-46813](https://nvd.nist.gov/vuln/detail/CVE-2023-46813)', '[CVE-2023-52480](https://nvd.nist.gov/vuln/detail/CVE-2023-52480)', '[CVE-2023-52524](https://nvd.nist.gov/vuln/detail/CVE-2023-52524)', '[CVE-2023-52483](https://nvd.nist.gov/vuln/detail/CVE-2023-52483)', '[CVE-2023-52510](https://nvd.nist.gov/vuln/detail/CVE-2023-52510)', '[CVE-2023-52507](https://nvd.nist.gov/vuln/detail/CVE-2023-52507)', '[CVE-2023-52515](https://nvd.nist.gov/vuln/detail/CVE-2023-52515)', '[CVE-2023-5717](https://nvd.nist.gov/vuln/detail/CVE-2023-5717)', '[CVE-2023-52475](https://nvd.nist.gov/vuln/detail/CVE-2023-52475)', '[CVE-2023-52504](https://nvd.nist.gov/vuln/detail/CVE-2023-52504)', '[CVE-2023-42753](https://nvd.nist.gov/vuln/detail/CVE-2023-42753)', '[CVE-2023-52531](https://nvd.nist.gov/vuln/detail/CVE-2023-52531)', '[CVE-2023-52502](https://nvd.nist.gov/vuln/detail/CVE-2023-52502)', '[CVE-2023-52509](https://nvd.nist.gov/vuln/detail/CVE-2023-52509)', '[CVE-2023-52530](https://nvd.nist.gov/vuln/detail/CVE-2023-52530)']

### Moderate
  
linux-esx - ['[CVE-2023-46343](https://nvd.nist.gov/vuln/detail/CVE-2023-46343)', '[CVE-2024-0641](https://nvd.nist.gov/vuln/detail/CVE-2024-0641)']
  
linux-secure - ['[CVE-2023-5158](https://nvd.nist.gov/vuln/detail/CVE-2023-5158)']
  
linux-rt - ['[CVE-2023-5158](https://nvd.nist.gov/vuln/detail/CVE-2023-5158)']
  
grub2 - ['[CVE-2023-4693](https://nvd.nist.gov/vuln/detail/CVE-2023-4693)']
  
linux - ['[CVE-2023-52481](https://nvd.nist.gov/vuln/detail/CVE-2023-52481)', '[CVE-2023-52478](https://nvd.nist.gov/vuln/detail/CVE-2023-52478)', '[CVE-2024-0641](https://nvd.nist.gov/vuln/detail/CVE-2024-0641)', '[CVE-2023-52520](https://nvd.nist.gov/vuln/detail/CVE-2023-52520)', '[CVE-2023-52499](https://nvd.nist.gov/vuln/detail/CVE-2023-52499)', '[CVE-2023-46343](https://nvd.nist.gov/vuln/detail/CVE-2023-46343)', '[CVE-2023-52526](https://nvd.nist.gov/vuln/detail/CVE-2023-52526)', '[CVE-2023-52512](https://nvd.nist.gov/vuln/detail/CVE-2023-52512)', '[CVE-2023-52523](https://nvd.nist.gov/vuln/detail/CVE-2023-52523)', '[CVE-2023-52522](https://nvd.nist.gov/vuln/detail/CVE-2023-52522)', '[CVE-2023-52518](https://nvd.nist.gov/vuln/detail/CVE-2023-52518)', '[CVE-2023-52505](https://nvd.nist.gov/vuln/detail/CVE-2023-52505)', '[CVE-2023-52476](https://nvd.nist.gov/vuln/detail/CVE-2023-52476)', '[CVE-2023-52513](https://nvd.nist.gov/vuln/detail/CVE-2023-52513)', '[CVE-2023-5158](https://nvd.nist.gov/vuln/detail/CVE-2023-5158)', '[CVE-2023-52532](https://nvd.nist.gov/vuln/detail/CVE-2023-52532)', '[CVE-2023-52559](https://nvd.nist.gov/vuln/detail/CVE-2023-52559)', '[CVE-2023-31085](https://nvd.nist.gov/vuln/detail/CVE-2023-31085)', '[CVE-2023-52477](https://nvd.nist.gov/vuln/detail/CVE-2023-52477)', '[CVE-2023-52919](https://nvd.nist.gov/vuln/detail/CVE-2023-52919)', '[CVE-2023-52529](https://nvd.nist.gov/vuln/detail/CVE-2023-52529)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux-secure', 'linux-rt', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.60-2.ph5.x86_64.rpm | size : 17M , sha256 : e3c62b4fd0543ab942b8f9e57be84a7f58bce82e3cf9d94e5073e69c01cbff11 , build time : Mon, 30 Oct 2023 16:27:14 UTC
  
linux-esx-devel-6.1.60-2.ph5.x86_64.rpm | size : 12M , sha256 : ce0ee7ab5a897e11041e080da015418961b299ed9fcd2ce62a4a76f37d39927d , build time : Mon, 30 Oct 2023 14:46:04 UTC
  
linux-esx-docs-6.1.60-2.ph5.x86_64.rpm | size : 9.3M , sha256 : b2e977cd6f3d1f74c067a7c93a24ebffd06fb482b67cc66efb6c0bab728088b5 , build time : Mon, 30 Oct 2023 14:46:04 UTC
  
linux-secure-6.1.60-2.ph5.x86_64.rpm | size : 30M , sha256 : 12edfb42da4eadac8d4151a10b7738addfd9cfc755b5d869fe8f01389ca23579 , build time : Mon, 30 Oct 2023 16:28:16 UTC
  
linux-secure-devel-6.1.60-2.ph5.x86_64.rpm | size : 12M , sha256 : 42f48e7037eb94141f8c30a769199611b7154c1e8afd4022d2598760f6e6dd96 , build time : Mon, 30 Oct 2023 14:46:03 UTC
  
linux-secure-docs-6.1.60-2.ph5.x86_64.rpm | size : 9.3M , sha256 : a89091ce371bdbfb374682d1d428421cbad09d24fd69f804c7890787cc35a745 , build time : Mon, 30 Oct 2023 14:46:03 UTC
  
linux-rt-6.1.60-2.ph5.x86_64.rpm | size : 34M , sha256 : 7aea7da93c3c056868d563dca81f205419d488bef1a03dbf67c21a32ec7daf4a , build time : Mon, 30 Oct 2023 16:28:29 UTC
  
linux-rt-devel-6.1.60-2.ph5.x86_64.rpm | size : 12M , sha256 : 98c6e25d32a55cea4710ff7a9339780bbf4a3dd70e5cf5f3f308818ca3565a7d , build time : Mon, 30 Oct 2023 14:46:08 UTC
  
linux-rt-docs-6.1.60-2.ph5.x86_64.rpm | size : 9.2M , sha256 : 907a6656457c3d5203a04fed07f5681340196b30ea9dcaec07888373c6b17931 , build time : Mon, 30 Oct 2023 14:46:08 UTC
  
grub2-2.06-13.ph5.x86_64.rpm | size : 2.3M , sha256 : 9e6362ab04adcf5e595f8285770676952ca19cf8f2a95d8f6fe023cb18ccf4b7 , build time : Mon, 30 Oct 2023 14:46:08 UTC
  
grub2-efi-2.06-13.ph5.x86_64.rpm | size : 1004K , sha256 : 2d1da633aaaee0f4338421b516772ed10dec71c65c2a6782ffb35f1a1ec4c7bd , build time : Mon, 30 Oct 2023 14:46:08 UTC
  
grub2-efi-image-2.06-13.ph5.x86_64.rpm | size : 344K , sha256 : 66d9109227d534fa1a0856a2e85ded9c46c534070fc685d00f98f6cc17d8b8a2 , build time : Mon, 30 Oct 2023 16:27:14 UTC
  
grub2-emu-2.06-13.ph5.x86_64.rpm | size : 768K , sha256 : 84d3b10ca438009532ff243857802b54373197f8a4fd73fdb9254e6470b7e834 , build time : Mon, 30 Oct 2023 14:46:08 UTC
  
grub2-lang-2.06-13.ph5.x86_64.rpm | size : 772K , sha256 : c603410ba7cf757f52065133889bb28a2d3c593251eb6e94ff3d25ddd4caca18 , build time : Mon, 30 Oct 2023 14:46:08 UTC
  
grub2-pc-2.06-13.ph5.x86_64.rpm | size : 944K , sha256 : 21748bf50a5bd4ab737d78456f1f47e7ff265c4bf0ca16595f323c6169eae2fb , build time : Mon, 30 Oct 2023 14:46:08 UTC
  
linux-6.1.60-2.ph5.x86_64.rpm | size : 36M , sha256 : da950937e4bf3875c6693a4b392c9e4d7d63e046b01c9b2d9fc7c653436d104a , build time : Mon, 30 Oct 2023 16:29:02 UTC
  
linux-devel-6.1.60-2.ph5.x86_64.rpm | size : 12M , sha256 : a52ae9756d9b093b9fbca0eb8c8c86d96d3b8df3bbeff23f4d8fcfa522a81e60 , build time : Mon, 30 Oct 2023 14:46:10 UTC
  
linux-docs-6.1.60-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 78a26812e8a67ab2c82065a3563af0d9d93afaed766217fcc09f4e37d8a9cbc1 , build time : Mon, 30 Oct 2023 14:46:10 UTC
  
linux-drivers-gpu-6.1.60-2.ph5.x86_64.rpm | size : 4.8M , sha256 : b23b73d531fda09119b525cc8ba7a19d9fa2bf988195f48d45e21a4fdc870288 , build time : Mon, 30 Oct 2023 14:46:10 UTC
  
linux-drivers-sound-6.1.60-2.ph5.x86_64.rpm | size : 724K , sha256 : 1132373b3252208f820fb76d2ade3d4277eedcf6985303f12ab7964e4bf48e2e , build time : Mon, 30 Oct 2023 14:46:10 UTC
  
linux-esx-6.1.60-2.ph5.x86_64.rpm | size : 17M , sha256 : e3c62b4fd0543ab942b8f9e57be84a7f58bce82e3cf9d94e5073e69c01cbff11 , build time : Mon, 30 Oct 2023 16:27:14 UTC
  
linux-esx-devel-6.1.60-2.ph5.x86_64.rpm | size : 12M , sha256 : ce0ee7ab5a897e11041e080da015418961b299ed9fcd2ce62a4a76f37d39927d , build time : Mon, 30 Oct 2023 14:46:04 UTC
  
linux-esx-docs-6.1.60-2.ph5.x86_64.rpm | size : 9.3M , sha256 : b2e977cd6f3d1f74c067a7c93a24ebffd06fb482b67cc66efb6c0bab728088b5 , build time : Mon, 30 Oct 2023 14:46:04 UTC
  
linux-python3-perf-6.1.60-2.ph5.x86_64.rpm | size : 200K , sha256 : 0d39240226ca72187286041a6905e8ec23e5e75ce57c5c2b62f39b0ad95a1545 , build time : Mon, 30 Oct 2023 14:46:10 UTC
  
linux-rt-6.1.60-2.ph5.x86_64.rpm | size : 34M , sha256 : 7aea7da93c3c056868d563dca81f205419d488bef1a03dbf67c21a32ec7daf4a , build time : Mon, 30 Oct 2023 16:28:29 UTC
  
linux-rt-devel-6.1.60-2.ph5.x86_64.rpm | size : 12M , sha256 : 98c6e25d32a55cea4710ff7a9339780bbf4a3dd70e5cf5f3f308818ca3565a7d , build time : Mon, 30 Oct 2023 14:46:08 UTC
  
linux-rt-docs-6.1.60-2.ph5.x86_64.rpm | size : 9.2M , sha256 : 907a6656457c3d5203a04fed07f5681340196b30ea9dcaec07888373c6b17931 , build time : Mon, 30 Oct 2023 14:46:08 UTC
  
linux-secure-6.1.60-2.ph5.x86_64.rpm | size : 30M , sha256 : 12edfb42da4eadac8d4151a10b7738addfd9cfc755b5d869fe8f01389ca23579 , build time : Mon, 30 Oct 2023 16:28:16 UTC
  
linux-secure-devel-6.1.60-2.ph5.x86_64.rpm | size : 12M , sha256 : 42f48e7037eb94141f8c30a769199611b7154c1e8afd4022d2598760f6e6dd96 , build time : Mon, 30 Oct 2023 14:46:03 UTC
  
linux-secure-docs-6.1.60-2.ph5.x86_64.rpm | size : 9.3M , sha256 : a89091ce371bdbfb374682d1d428421cbad09d24fd69f804c7890787cc35a745 , build time : Mon, 30 Oct 2023 14:46:03 UTC
  
linux-tools-6.1.60-2.ph5.x86_64.rpm | size : 2.2M , sha256 : 96ae8f5b0b6d0f418c3ba144d08b5de81c0e855f9f6febb2ab2d153a76c8a861 , build time : Mon, 30 Oct 2023 14:46:10 UTC
