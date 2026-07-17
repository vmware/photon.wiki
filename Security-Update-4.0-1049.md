



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2026-4.0-1049
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2026-07-02
  
Affected Release: 4.0

## Details
  
Updates of ['vim', 'python3', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
python3 - ['[CVE-2026-11940](https://nvd.nist.gov/vuln/detail/CVE-2026-11940)']

### Important
  
vim - ['[CVE-2026-47162](https://nvd.nist.gov/vuln/detail/CVE-2026-47162)', '[CVE-2026-39881](https://nvd.nist.gov/vuln/detail/CVE-2026-39881)', '[CVE-2026-55693](https://nvd.nist.gov/vuln/detail/CVE-2026-55693)', '[CVE-2026-55895](https://nvd.nist.gov/vuln/detail/CVE-2026-55895)', '[CVE-2026-52859](https://nvd.nist.gov/vuln/detail/CVE-2026-52859)', '[CVE-2026-52860](https://nvd.nist.gov/vuln/detail/CVE-2026-52860)', '[CVE-2026-52858](https://nvd.nist.gov/vuln/detail/CVE-2026-52858)']
  
python3 - ['[CVE-2026-6100](https://nvd.nist.gov/vuln/detail/CVE-2026-6100)', '[CVE-2026-11972](https://nvd.nist.gov/vuln/detail/CVE-2026-11972)']
  
linux - ['[CVE-2026-46116](https://nvd.nist.gov/vuln/detail/CVE-2026-46116)']

### Moderate
  
vim - ['[CVE-2026-57451](https://nvd.nist.gov/vuln/detail/CVE-2026-57451)', '[CVE-2026-41411](https://nvd.nist.gov/vuln/detail/CVE-2026-41411)', '[CVE-2026-47167](https://nvd.nist.gov/vuln/detail/CVE-2026-47167)', '[CVE-2026-45130](https://nvd.nist.gov/vuln/detail/CVE-2026-45130)', '[CVE-2026-55892](https://nvd.nist.gov/vuln/detail/CVE-2026-55892)', '[CVE-2026-44656](https://nvd.nist.gov/vuln/detail/CVE-2026-44656)', '[BDSA-2026-14567](https://nvd.nist.gov/vuln/detail/BDSA-2026-14567)', '[CVE-2026-42307](https://nvd.nist.gov/vuln/detail/CVE-2026-42307)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
vim-9.2.0670-1.ph4.x86_64.rpm | size : 1.8M , sha256 : 71f9e666a4aff06ff88d76183ec67e913ad0fd96d352e2f3817a63649ca4fdaa , build time : Thu, 02 Jul 2026 09:50:31 UTC
  
vim-extra-9.2.0670-1.ph4.x86_64.rpm | size : 8.2M , sha256 : 7ff205ad5d6b7404e5d80ee87114e3edc300343bf650765e9e55d5473a9ced18 , build time : Thu, 02 Jul 2026 09:50:31 UTC
  
python3-3.10.20-3.ph4.x86_64.rpm | size : 1.4M , sha256 : 174c725a51904d393d4df7598d31dbc992de04310961b256183272b8af76edef , build time : Thu, 02 Jul 2026 09:50:32 UTC
  
python3-curses-3.10.20-3.ph4.x86_64.rpm | size : 64K , sha256 : f66c960db074b3ffc6ed573b516148d4df3901fa0a6898a076f9a4db09721e56 , build time : Thu, 02 Jul 2026 09:50:32 UTC
  
python3-devel-3.10.20-3.ph4.x86_64.rpm | size : 192K , sha256 : 5251d5799c53464df836443d081196ecbc56ebe186dc792066ba6e301fff0441 , build time : Thu, 02 Jul 2026 09:50:32 UTC
  
python3-libs-3.10.20-3.ph4.x86_64.rpm | size : 8.2M , sha256 : 32e97b973056f6e0a6905a967b568b748ac684c15bf32fdf722d2db1855f74f7 , build time : Thu, 02 Jul 2026 09:50:32 UTC
  
python3-macros-3.10.20-3.ph4.noarch.rpm | size : 20K , sha256 : 49974fb3a5cf598264b52da5a15063a94d5870101ec74d10f0783979396e7eb3 , build time : Thu, 02 Jul 2026 09:50:32 UTC
  
python3-test-3.10.20-3.ph4.x86_64.rpm | size : 3.2M , sha256 : ddd220892fd681623ba7e6fa071e2863284f7ef6504c439b3f2a3fa03a8c2068 , build time : Thu, 02 Jul 2026 09:50:32 UTC
  
python3-tools-3.10.20-3.ph4.x86_64.rpm | size : 152K , sha256 : 949c4aee738d6b2270b92507be4bc951288d8d26de25f515a4968a351672dab9 , build time : Thu, 02 Jul 2026 09:50:32 UTC
  
python3-xml-3.10.20-3.ph4.x86_64.rpm | size : 100K , sha256 : 79738bcff0e106288de9913abfe955ba242493736a06be0912d74f33c8998175 , build time : Thu, 02 Jul 2026 09:50:32 UTC
  
linux-5.10.258-8.ph4.x86_64.rpm | size : 32M , sha256 : de75ae9d823df2b0fa3d983d69441a7e31867c194f713128675d6818cda3f50c , build time : Thu, 02 Jul 2026 10:52:38 UTC
  
linux-devel-5.10.258-8.ph4.x86_64.rpm | size : 12M , sha256 : 097e5b727210746767943ae572dee75f2e05d47ec1847fc69f0145c351408c18 , build time : Thu, 02 Jul 2026 09:57:44 UTC
  
linux-docs-5.10.258-8.ph4.x86_64.rpm | size : 7.9M , sha256 : c9e672a2342f1a3f930345a9386e048b074d41d44e67ba795fd4987710dfa79d , build time : Thu, 02 Jul 2026 09:57:44 UTC
  
linux-drivers-gpu-5.10.258-8.ph4.x86_64.rpm | size : 3.8M , sha256 : 816cea3e26fbad6d2c5c2b7f8a4eb4059472820f46aab488db5876c7c4879112 , build time : Thu, 02 Jul 2026 09:57:44 UTC
  
linux-drivers-intel-sgx-5.10.258-8.ph4.x86_64.rpm | size : 80K , sha256 : a569cde40136bdc6ad2dc7b17ab73b410960ee12a9b7301c639bb2263542dec9 , build time : Thu, 02 Jul 2026 09:57:44 UTC
  
linux-drivers-sound-5.10.258-8.ph4.x86_64.rpm | size : 684K , sha256 : 1d54e6f31a96206046429445b362fca57e402f8e0bdf9c48acec4b9cc63a40c1 , build time : Thu, 02 Jul 2026 09:57:44 UTC
  
linux-esx-5.10.258-8.ph4.x86_64.rpm | size : 14M , sha256 : 65d7d4988bbc62970afd386aa89b266542cd54d7d29fc6086a0799b64de6c7bf , build time : Thu, 02 Jul 2026 10:51:02 UTC
  
linux-esx-devel-5.10.258-8.ph4.x86_64.rpm | size : 11M , sha256 : 1e89d9a6129793501623fb3abb0a1daf90e25102db3a6d6dbdbdd380179e22bc , build time : Thu, 02 Jul 2026 09:57:44 UTC
  
linux-esx-docs-5.10.258-8.ph4.x86_64.rpm | size : 7.9M , sha256 : 7a04cc9b0fce5daf22790c65ce99c235d06569b75eb5f0efdaa1327bc66c3c3d , build time : Thu, 02 Jul 2026 09:57:44 UTC
  
linux-oprofile-5.10.258-8.ph4.x86_64.rpm | size : 84K , sha256 : e672c6dc9f42988a8919360ef079844b07e28d73e119fa2fd011a1825c2448a6 , build time : Thu, 02 Jul 2026 09:57:44 UTC
  
linux-python3-perf-5.10.258-8.ph4.x86_64.rpm | size : 192K , sha256 : 23fba2274ebb51aa5c4ac9a72811f5e31d2b6605f5b31af20fd3d02598ecfd75 , build time : Thu, 02 Jul 2026 09:57:44 UTC
  
linux-secure-5.10.258-8.ph4.x86_64.rpm | size : 26M , sha256 : 4edba2df44148bdcb99b3927d262249a2a165fefdb4de554b59bab0b75a0eb20 , build time : Thu, 02 Jul 2026 10:52:22 UTC
  
linux-secure-devel-5.10.258-8.ph4.x86_64.rpm | size : 12M , sha256 : 6364fc8793aac6c30263330dbf5b7817c069187e9f1ece5383aa720c0f361796 , build time : Thu, 02 Jul 2026 09:57:43 UTC
  
linux-secure-docs-5.10.258-8.ph4.x86_64.rpm | size : 7.9M , sha256 : 71736a861056adc4cc4a5e57ea68fd8bf38a899d552ae18eaf67de0a49ec1dba , build time : Thu, 02 Jul 2026 09:57:43 UTC
  
linux-tools-5.10.258-8.ph4.x86_64.rpm | size : 1.7M , sha256 : 148df7c99a58b4533a60fe929a39af070b7f67cfd9b2d74c9ac3135945686c02 , build time : Thu, 02 Jul 2026 09:57:44 UTC
