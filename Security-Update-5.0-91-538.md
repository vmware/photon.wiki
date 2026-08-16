



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-91-0538
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2025-06-24
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux-esx', 'linux', 'vim'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-esx - ['[CVE-2024-46813](https://nvd.nist.gov/vuln/detail/CVE-2024-46813)']
  
linux - ['[CVE-2024-46813](https://nvd.nist.gov/vuln/detail/CVE-2024-46813)']
  
vim - ['[CVE-2025-27423](https://nvd.nist.gov/vuln/detail/CVE-2025-27423)']

### Moderate
  
vim - ['[CVE-2025-29768](https://nvd.nist.gov/vuln/detail/CVE-2025-29768)', '[CVE-2025-26603](https://nvd.nist.gov/vuln/detail/CVE-2025-26603)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.141-2.ph5.x86_64.rpm | size : 17M , sha256 : 7e431b2bd1725541d664e26cd813b322b74d5debb104bd01763de2d897e9dbdc , build time : Tue, 24 Jun 2025 07:42:36 UTC
  
linux-esx-devel-6.1.141-2.ph5.x86_64.rpm | size : 12M , sha256 : a6e72bf0d48b40ba571a2351d69a01f17925c0b027c770eb8688ff0702649e11 , build time : Tue, 24 Jun 2025 07:42:36 UTC
  
linux-esx-docs-6.1.141-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 02a696732ca2b7ddd633117e04a80fff821624e1512fad8b7ad8bb1095a70676 , build time : Tue, 24 Jun 2025 07:42:36 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-6.0601141002.ph5.x86_64.rpm | size : 232K , sha256 : 65b90c7e232a539c7e3c3750ae3437b7bacc236c4e46dfe01440dc2f81001140 , build time : Tue, 24 Jun 2025 08:21:04 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-6.0601141002.ph5.x86_64.rpm | size : 12K , sha256 : ad85bed8e9f6a4edaa8b090566d1fe086b87f6173ecf0d9a26c49dbbf654fc7a , build time : Tue, 24 Jun 2025 08:21:04 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-6.0601141002.ph5.x86_64.rpm | size : 96K , sha256 : 9ed060f385097e65ef38ce589535f0b585ac67f1cfc0799f0cb646db0594fe5f , build time : Tue, 24 Jun 2025 08:21:04 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-6.0601141002.ph5.x86_64.rpm | size : 12K , sha256 : 7b55788c5e2796a84810d565dfea041ea9e8dc0d8634b1fa54a992318b9edee7 , build time : Tue, 24 Jun 2025 08:21:04 UTC
  
linux-esx-drivers-intel-ice-1.13.7-6.0601141002.ph5.x86_64.rpm | size : 456K , sha256 : a6393c49c2ce63a0eebcf18ca7f1b424bd70aa4b007de5f1e3798ee6a26cb07e , build time : Tue, 24 Jun 2025 08:21:04 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-6.0601141002.ph5.x86_64.rpm | size : 12K , sha256 : df5efa09c28d0faa36572617e59ca3ccbcc307eb80a438f513b9dc61861ef847 , build time : Tue, 24 Jun 2025 08:21:04 UTC
  
linux-6.1.141-2.ph5.x86_64.rpm | size : 47M , sha256 : a8a7489d626683e5dc5ffdd21ac3c05177c65ff6a8846518f724896c525dfae7 , build time : Tue, 24 Jun 2025 07:42:37 UTC
  
linux-devel-6.1.141-2.ph5.x86_64.rpm | size : 13M , sha256 : c21180d86f22229bfe8764a928958f02e81e58db15cd66185b6e907f874d19b2 , build time : Tue, 24 Jun 2025 07:42:37 UTC
  
linux-docs-6.1.141-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 3c64401cf586bf3e10b6e0a5ed3a819b428bb98fd5eae019b6a23db26c194c38 , build time : Tue, 24 Jun 2025 07:42:37 UTC
  
linux-drivers-gpu-6.1.141-2.ph5.x86_64.rpm | size : 6.0M , sha256 : 431bca5b00cfcc3dd84be652d4c87067752e680628caa9cc68ecb50e28cae5ff , build time : Tue, 24 Jun 2025 07:42:37 UTC
  
linux-drivers-intel-i40e-2.22.18-6.0601141002.ph5.x86_64.rpm | size : 268K , sha256 : 574a35ca2b1dec1a1de7f625c2e7506f4dc2e13121609f2227613e725c063452 , build time : Tue, 24 Jun 2025 08:56:00 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-6.0601141002.ph5.x86_64.rpm | size : 12K , sha256 : 8f8bdb981752a6d46ec126c7c702b9b7e974d735c038c49534ad2fe55224aba1 , build time : Tue, 24 Jun 2025 08:56:00 UTC
  
linux-drivers-intel-iavf-4.9.5-6.0601141002.ph5.x86_64.rpm | size : 108K , sha256 : 2c41e23a30edcf4b8eb5c14abb1c766fe6af90931ff6697316f2945ebc363842 , build time : Tue, 24 Jun 2025 08:56:00 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-6.0601141002.ph5.x86_64.rpm | size : 12K , sha256 : 600da2fac29f8d27ee0bdca6cd38ba4f00a965f57caa9b6d1c3a2000c308f4ec , build time : Tue, 24 Jun 2025 08:56:00 UTC
  
linux-drivers-intel-ice-1.13.7-6.0601141002.ph5.x86_64.rpm | size : 524K , sha256 : cfb588b84b276913720b0423a637ba5937f1809e813cbf86ded0abaac7b0f08e , build time : Tue, 24 Jun 2025 08:56:00 UTC
  
linux-drivers-intel-ice-docs-1.13.7-6.0601141002.ph5.x86_64.rpm | size : 12K , sha256 : 124baf8dac351923a4e97581d492d20cf8e8805da1ede340b9bef1f6a533f5f8 , build time : Tue, 24 Jun 2025 08:56:00 UTC
  
linux-drivers-sound-6.1.141-2.ph5.x86_64.rpm | size : 1008K , sha256 : ca3eca33110a8e68740fefb6d474307fbd33f65fba84dd7dcd944c4ab4ac0f1d , build time : Tue, 24 Jun 2025 07:42:37 UTC
  
linux-esx-6.1.141-2.ph5.x86_64.rpm | size : 17M , sha256 : 7e431b2bd1725541d664e26cd813b322b74d5debb104bd01763de2d897e9dbdc , build time : Tue, 24 Jun 2025 07:42:36 UTC
  
linux-esx-devel-6.1.141-2.ph5.x86_64.rpm | size : 12M , sha256 : a6e72bf0d48b40ba571a2351d69a01f17925c0b027c770eb8688ff0702649e11 , build time : Tue, 24 Jun 2025 07:42:36 UTC
  
linux-esx-docs-6.1.141-2.ph5.x86_64.rpm | size : 9.3M , sha256 : 02a696732ca2b7ddd633117e04a80fff821624e1512fad8b7ad8bb1095a70676 , build time : Tue, 24 Jun 2025 07:42:36 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-6.0601141002.ph5.x86_64.rpm | size : 232K , sha256 : 65b90c7e232a539c7e3c3750ae3437b7bacc236c4e46dfe01440dc2f81001140 , build time : Tue, 24 Jun 2025 08:21:04 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-6.0601141002.ph5.x86_64.rpm | size : 12K , sha256 : ad85bed8e9f6a4edaa8b090566d1fe086b87f6173ecf0d9a26c49dbbf654fc7a , build time : Tue, 24 Jun 2025 08:21:04 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-6.0601141002.ph5.x86_64.rpm | size : 96K , sha256 : 9ed060f385097e65ef38ce589535f0b585ac67f1cfc0799f0cb646db0594fe5f , build time : Tue, 24 Jun 2025 08:21:04 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-6.0601141002.ph5.x86_64.rpm | size : 12K , sha256 : 7b55788c5e2796a84810d565dfea041ea9e8dc0d8634b1fa54a992318b9edee7 , build time : Tue, 24 Jun 2025 08:21:04 UTC
  
linux-esx-drivers-intel-ice-1.13.7-6.0601141002.ph5.x86_64.rpm | size : 456K , sha256 : a6393c49c2ce63a0eebcf18ca7f1b424bd70aa4b007de5f1e3798ee6a26cb07e , build time : Tue, 24 Jun 2025 08:21:04 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-6.0601141002.ph5.x86_64.rpm | size : 12K , sha256 : df5efa09c28d0faa36572617e59ca3ccbcc307eb80a438f513b9dc61861ef847 , build time : Tue, 24 Jun 2025 08:21:04 UTC
  
linux-python3-perf-6.1.141-2.ph5.x86_64.rpm | size : 212K , sha256 : d1c4a0e0af042558338fb28a74db0cdb1090adfaf2c297bf859b675739e96e92 , build time : Tue, 24 Jun 2025 07:42:37 UTC
  
linux-tools-6.1.141-2.ph5.x86_64.rpm | size : 2.1M , sha256 : 3328bef6220e93c9d392f353c1c9a9970b211d824341f111e4218de58207118a , build time : Tue, 24 Jun 2025 07:42:37 UTC
  
vim-9.1.1473-1.ph5.x86_64.rpm | size : 1.7M , sha256 : 19c299a1e1aadbf6304974f0709f29263d2fde641b001e82711766395577f93e , build time : Tue, 24 Jun 2025 07:42:14 UTC
  
vim-extra-9.1.1473-1.ph5.x86_64.rpm | size : 8.1M , sha256 : aa86c2fd1a37c7d7e526ba2ade9f1e33a5f89f861ca30d222a8ad2d89c68e388 , build time : Tue, 24 Jun 2025 07:42:14 UTC
