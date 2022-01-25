



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0062
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-06-21
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2018-5814](https://nvd.nist.gov/vuln/detail/CVE-2018-5814)', 
'[CVE-2018-10853](https://nvd.nist.gov/vuln/detail/CVE-2018-10853)', 
'[CVE-2019-18675](https://nvd.nist.gov/vuln/detail/CVE-2019-18675)']
  
linux-esx - ['[CVE-2018-5814](https://nvd.nist.gov/vuln/detail/CVE-2018-5814)', 
'[CVE-2018-10853](https://nvd.nist.gov/vuln/detail/CVE-2018-10853)', 
'[CVE-2019-18675](https://nvd.nist.gov/vuln/detail/CVE-2019-18675)']
  
linux-aws - ['[CVE-2018-5814](https://nvd.nist.gov/vuln/detail/CVE-2018-5814)', 
'[CVE-2018-10853](https://nvd.nist.gov/vuln/detail/CVE-2018-10853)', 
'[CVE-2019-18675](https://nvd.nist.gov/vuln/detail/CVE-2019-18675)', 
'[CVE-2018-6412](https://nvd.nist.gov/vuln/detail/CVE-2018-6412)']
  
linux-secure - ['[CVE-2018-5814](https://nvd.nist.gov/vuln/detail/CVE-2018-5814)', 
'[CVE-2018-10853](https://nvd.nist.gov/vuln/detail/CVE-2018-10853)', 
'[CVE-2019-18675](https://nvd.nist.gov/vuln/detail/CVE-2019-18675)']

### Moderate
  
linux - ['[CVE-2018-1000204](https://nvd.nist.gov/vuln/detail/CVE-2018-1000204)', 
'[CVE-2017-13695](https://nvd.nist.gov/vuln/detail/CVE-2017-13695)', 
'[CVE-2018-10124](https://nvd.nist.gov/vuln/detail/CVE-2018-10124)', 
'[CVE-2018-10021](https://nvd.nist.gov/vuln/detail/CVE-2018-10021)']
  
linux-esx - ['[CVE-2018-1000204](https://nvd.nist.gov/vuln/detail/CVE-2018-1000204)', 
'[CVE-2017-13695](https://nvd.nist.gov/vuln/detail/CVE-2017-13695)', 
'[CVE-2018-10124](https://nvd.nist.gov/vuln/detail/CVE-2018-10124)', 
'[CVE-2018-10021](https://nvd.nist.gov/vuln/detail/CVE-2018-10021)']
  
linux-aws - ['[CVE-2018-1000204](https://nvd.nist.gov/vuln/detail/CVE-2018-1000204)', 
'[CVE-2017-13695](https://nvd.nist.gov/vuln/detail/CVE-2017-13695)', 
'[CVE-2018-10124](https://nvd.nist.gov/vuln/detail/CVE-2018-10124)', 
'[CVE-2018-10021](https://nvd.nist.gov/vuln/detail/CVE-2018-10021)']
  
linux-secure - ['[CVE-2018-1000204](https://nvd.nist.gov/vuln/detail/CVE-2018-1000204)', 
'[CVE-2017-13695](https://nvd.nist.gov/vuln/detail/CVE-2017-13695)', 
'[CVE-2018-10124](https://nvd.nist.gov/vuln/detail/CVE-2018-10124)', 
'[CVE-2018-10021](https://nvd.nist.gov/vuln/detail/CVE-2018-10021)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-esx-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 204M , sha256 : 
f997d1e73fe26803e395cc7e1b0fa883ab27d8f814a78e90f1ecd0a3fa9d15df , build time : Tue, 26 Jun 2018 14:22:25 UTC
  
linux-aws-drivers-gpu-4.9.109-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
488fe6fda79a19d30597fd45074ba23019c0f35dd0a1ccb220589b687a3d8898 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-oprofile-4.9.109-1.ph2.x86_64.rpm | size : 32K , sha256 : 
e29af7e3bff6da9005569c108122ecc963399bf82d53893224330761227b1acc , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-esx-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
727ae76c1662436b4caa388393933d69522428788cda716841193aa4b3f00997 , build time : Tue, 26 Jun 2018 14:22:25 UTC
  
linux-sound-4.9.109-1.ph2.x86_64.rpm | size : 264K , sha256 : 
dced70241a11101a5016ffc822a1ad32af6154ce5d5a3a70a8a512c099945b78 , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-4.9.109-1.ph2.x86_64.rpm | size : 19M , sha256 : 70aff5c41a55e45dd3cd8c97fe89c70b66f25b713e61dc8223ca20d4765d3fff 
, build time : Tue, 26 Jun 2018 16:32:00 UTC
  
linux-secure-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a3a5c065ef92e582fc82533154440ce181cd7e9148acef133e985b0f756f3eb9 , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-api-headers-4.9.109-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
5ef5f1e01499d90770ec1edc5a82bc7c1139421187d572b4d32e04a8280ac43a , build time : Tue, 26 Jun 2018 13:28:14 UTC
  
linux-secure-4.9.109-1.ph2.x86_64.rpm | size : 21M , sha256 : 
5f8b84fe72cb2fd2b4e078b7454e6d0a237152c6d305f4b0e3f1fb2cf3cd4855 , build time : Tue, 26 Jun 2018 16:32:54 UTC
  
linux-aws-4.9.109-1.ph2.x86_64.rpm | size : 17M , sha256 : 
93df1039226825e5c8db83dac860b2abab4b5bed4fb56586f10f2fcce79fcc76 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
3610c454acb3d6de391eb05aba54a06696961cd7d0c6ef31315ac02b0bfbdebb , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-secure-lkcm-4.9.109-1.ph2.x86_64.rpm | size : 24K , sha256 : 
46c85c963a9c982f704f01caeeddefa8483c79c0855fd7d927c43f5146dac07a , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-secure-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 180M , sha256 : 
7716d1d1ff7a9d900d1ead593e3de2582a3f7ff167018e8d7150f23f880ee1db , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-oprofile-4.9.109-1.ph2.x86_64.rpm | size : 44K , sha256 : 
5de062bc4130bd46ee741b109e36c513ec4a7b5d729077ab398a0919a245de5a , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-tools-4.9.109-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
b27b5809446fad194507ef1fa8f4d59a9c53e5b63b0f43f4b0a3e0f2c58b5e69 , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-secure-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a51b8f2c60286a7c13381120d8478157a3b3a62474706345549e581a8c114fd3 , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
96914b84f89d00cdb0470d143ffee672cc19144b955bd4569237dd514167414d , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-aws-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bea87a73d9a8cba76ac9c2efe138e43f34c3ff339886d642f87879d6c8883e39 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 468M , sha256 : 
902160d4cfd39878b7cbea7fa904f59d368491ea4d72a43018b3798c3a008572 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 457M , sha256 : 
97e0c44ef1d5622839f7aefa0a16a2228408d33c09425b404b872899b4ae910f , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-aws-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b07cb0e61a4898d4aaa1e9b2c0bd6790dc108c17eda11313643f6afe4d2da434 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-esx-4.9.109-1.ph2.x86_64.rpm | size : 7.8M , sha256 : 
1480664a0034bcda0580d85cf7ec4b9131f597fef26507fbb73d9594e9ebdde1 , build time : Tue, 26 Jun 2018 16:32:24 UTC
  
linux-aws-tools-4.9.109-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
d407550b1dec4132e83fb37a2f562897c3ff8459c9c932eed16eeb5bee987315 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-sound-4.9.109-1.ph2.x86_64.rpm | size : 260K , sha256 : 
7549cb320df65d2e6191bafa0c814708d04cdacb0b398b8a46cab729a09d7b46 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-drivers-gpu-4.9.109-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
5f5b3d1fef389818a64e2d86aa3cfbcd772d71a9a82b3e835e3bcea80f1b4fc8 , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-esx-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
629461cd4b4a449c67e57154b8092a1d986222a92552862aa128b383b3237ade , build time : Tue, 26 Jun 2018 14:22:25 UTC
  
linux-esx-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 204M , sha256 : 
f997d1e73fe26803e395cc7e1b0fa883ab27d8f814a78e90f1ecd0a3fa9d15df , build time : Tue, 26 Jun 2018 14:22:25 UTC
  
linux-aws-drivers-gpu-4.9.109-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
488fe6fda79a19d30597fd45074ba23019c0f35dd0a1ccb220589b687a3d8898 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-oprofile-4.9.109-1.ph2.x86_64.rpm | size : 32K , sha256 : 
e29af7e3bff6da9005569c108122ecc963399bf82d53893224330761227b1acc , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-esx-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
727ae76c1662436b4caa388393933d69522428788cda716841193aa4b3f00997 , build time : Tue, 26 Jun 2018 14:22:25 UTC
  
linux-sound-4.9.109-1.ph2.x86_64.rpm | size : 264K , sha256 : 
dced70241a11101a5016ffc822a1ad32af6154ce5d5a3a70a8a512c099945b78 , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-4.9.109-1.ph2.x86_64.rpm | size : 19M , sha256 : 70aff5c41a55e45dd3cd8c97fe89c70b66f25b713e61dc8223ca20d4765d3fff 
, build time : Tue, 26 Jun 2018 16:32:00 UTC
  
linux-secure-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a3a5c065ef92e582fc82533154440ce181cd7e9148acef133e985b0f756f3eb9 , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-api-headers-4.9.109-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
5ef5f1e01499d90770ec1edc5a82bc7c1139421187d572b4d32e04a8280ac43a , build time : Tue, 26 Jun 2018 13:28:14 UTC
  
linux-secure-4.9.109-1.ph2.x86_64.rpm | size : 21M , sha256 : 
5f8b84fe72cb2fd2b4e078b7454e6d0a237152c6d305f4b0e3f1fb2cf3cd4855 , build time : Tue, 26 Jun 2018 16:32:54 UTC
  
linux-aws-4.9.109-1.ph2.x86_64.rpm | size : 17M , sha256 : 
93df1039226825e5c8db83dac860b2abab4b5bed4fb56586f10f2fcce79fcc76 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
3610c454acb3d6de391eb05aba54a06696961cd7d0c6ef31315ac02b0bfbdebb , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-secure-lkcm-4.9.109-1.ph2.x86_64.rpm | size : 24K , sha256 : 
46c85c963a9c982f704f01caeeddefa8483c79c0855fd7d927c43f5146dac07a , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-secure-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 180M , sha256 : 
7716d1d1ff7a9d900d1ead593e3de2582a3f7ff167018e8d7150f23f880ee1db , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-oprofile-4.9.109-1.ph2.x86_64.rpm | size : 44K , sha256 : 
5de062bc4130bd46ee741b109e36c513ec4a7b5d729077ab398a0919a245de5a , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-tools-4.9.109-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
b27b5809446fad194507ef1fa8f4d59a9c53e5b63b0f43f4b0a3e0f2c58b5e69 , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-secure-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a51b8f2c60286a7c13381120d8478157a3b3a62474706345549e581a8c114fd3 , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
96914b84f89d00cdb0470d143ffee672cc19144b955bd4569237dd514167414d , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-aws-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bea87a73d9a8cba76ac9c2efe138e43f34c3ff339886d642f87879d6c8883e39 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 468M , sha256 : 
902160d4cfd39878b7cbea7fa904f59d368491ea4d72a43018b3798c3a008572 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 457M , sha256 : 
97e0c44ef1d5622839f7aefa0a16a2228408d33c09425b404b872899b4ae910f , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-aws-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b07cb0e61a4898d4aaa1e9b2c0bd6790dc108c17eda11313643f6afe4d2da434 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-esx-4.9.109-1.ph2.x86_64.rpm | size : 7.8M , sha256 : 
1480664a0034bcda0580d85cf7ec4b9131f597fef26507fbb73d9594e9ebdde1 , build time : Tue, 26 Jun 2018 16:32:24 UTC
  
linux-aws-tools-4.9.109-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
d407550b1dec4132e83fb37a2f562897c3ff8459c9c932eed16eeb5bee987315 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-sound-4.9.109-1.ph2.x86_64.rpm | size : 260K , sha256 : 
7549cb320df65d2e6191bafa0c814708d04cdacb0b398b8a46cab729a09d7b46 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-drivers-gpu-4.9.109-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
5f5b3d1fef389818a64e2d86aa3cfbcd772d71a9a82b3e835e3bcea80f1b4fc8 , build time : Tue, 26 Jun 2018 15:13:31 UTC
  
linux-esx-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
629461cd4b4a449c67e57154b8092a1d986222a92552862aa128b383b3237ade , build time : Tue, 26 Jun 2018 14:22:25 UTC
  
linux-esx-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
727ae76c1662436b4caa388393933d69522428788cda716841193aa4b3f00997 , build time : Tue, 26 Jun 2018 14:22:25 UTC
  
linux-esx-4.9.109-1.ph2.x86_64.rpm | size : 7.8M , sha256 : 
1480664a0034bcda0580d85cf7ec4b9131f597fef26507fbb73d9594e9ebdde1 , build time : Tue, 26 Jun 2018 16:32:24 UTC
  
linux-esx-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 204M , sha256 : 
f997d1e73fe26803e395cc7e1b0fa883ab27d8f814a78e90f1ecd0a3fa9d15df , build time : Tue, 26 Jun 2018 14:22:25 UTC
  
linux-esx-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
629461cd4b4a449c67e57154b8092a1d986222a92552862aa128b383b3237ade , build time : Tue, 26 Jun 2018 14:22:25 UTC
  
linux-esx-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
727ae76c1662436b4caa388393933d69522428788cda716841193aa4b3f00997 , build time : Tue, 26 Jun 2018 14:22:25 UTC
  
linux-esx-4.9.109-1.ph2.x86_64.rpm | size : 7.8M , sha256 : 
1480664a0034bcda0580d85cf7ec4b9131f597fef26507fbb73d9594e9ebdde1 , build time : Tue, 26 Jun 2018 16:32:24 UTC
  
linux-esx-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 204M , sha256 : 
f997d1e73fe26803e395cc7e1b0fa883ab27d8f814a78e90f1ecd0a3fa9d15df , build time : Tue, 26 Jun 2018 14:22:25 UTC
  
linux-esx-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
629461cd4b4a449c67e57154b8092a1d986222a92552862aa128b383b3237ade , build time : Tue, 26 Jun 2018 14:22:25 UTC
  
linux-aws-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b07cb0e61a4898d4aaa1e9b2c0bd6790dc108c17eda11313643f6afe4d2da434 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-tools-4.9.109-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
d407550b1dec4132e83fb37a2f562897c3ff8459c9c932eed16eeb5bee987315 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-drivers-gpu-4.9.109-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
488fe6fda79a19d30597fd45074ba23019c0f35dd0a1ccb220589b687a3d8898 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-4.9.109-1.ph2.x86_64.rpm | size : 17M , sha256 : 
93df1039226825e5c8db83dac860b2abab4b5bed4fb56586f10f2fcce79fcc76 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-sound-4.9.109-1.ph2.x86_64.rpm | size : 260K , sha256 : 
7549cb320df65d2e6191bafa0c814708d04cdacb0b398b8a46cab729a09d7b46 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-oprofile-4.9.109-1.ph2.x86_64.rpm | size : 32K , sha256 : 
e29af7e3bff6da9005569c108122ecc963399bf82d53893224330761227b1acc , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bea87a73d9a8cba76ac9c2efe138e43f34c3ff339886d642f87879d6c8883e39 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 468M , sha256 : 
902160d4cfd39878b7cbea7fa904f59d368491ea4d72a43018b3798c3a008572 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b07cb0e61a4898d4aaa1e9b2c0bd6790dc108c17eda11313643f6afe4d2da434 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-tools-4.9.109-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
d407550b1dec4132e83fb37a2f562897c3ff8459c9c932eed16eeb5bee987315 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-drivers-gpu-4.9.109-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
488fe6fda79a19d30597fd45074ba23019c0f35dd0a1ccb220589b687a3d8898 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-4.9.109-1.ph2.x86_64.rpm | size : 17M , sha256 : 
93df1039226825e5c8db83dac860b2abab4b5bed4fb56586f10f2fcce79fcc76 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-sound-4.9.109-1.ph2.x86_64.rpm | size : 260K , sha256 : 
7549cb320df65d2e6191bafa0c814708d04cdacb0b398b8a46cab729a09d7b46 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-oprofile-4.9.109-1.ph2.x86_64.rpm | size : 32K , sha256 : 
e29af7e3bff6da9005569c108122ecc963399bf82d53893224330761227b1acc , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bea87a73d9a8cba76ac9c2efe138e43f34c3ff339886d642f87879d6c8883e39 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-aws-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 468M , sha256 : 
902160d4cfd39878b7cbea7fa904f59d368491ea4d72a43018b3798c3a008572 , build time : Tue, 26 Jun 2018 14:42:49 UTC
  
linux-secure-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a51b8f2c60286a7c13381120d8478157a3b3a62474706345549e581a8c114fd3 , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-secure-4.9.109-1.ph2.x86_64.rpm | size : 21M , sha256 : 
5f8b84fe72cb2fd2b4e078b7454e6d0a237152c6d305f4b0e3f1fb2cf3cd4855 , build time : Tue, 26 Jun 2018 16:32:54 UTC
  
linux-secure-lkcm-4.9.109-1.ph2.x86_64.rpm | size : 24K , sha256 : 
46c85c963a9c982f704f01caeeddefa8483c79c0855fd7d927c43f5146dac07a , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-secure-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 180M , sha256 : 
7716d1d1ff7a9d900d1ead593e3de2582a3f7ff167018e8d7150f23f880ee1db , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-secure-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a3a5c065ef92e582fc82533154440ce181cd7e9148acef133e985b0f756f3eb9 , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-secure-devel-4.9.109-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a51b8f2c60286a7c13381120d8478157a3b3a62474706345549e581a8c114fd3 , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-secure-4.9.109-1.ph2.x86_64.rpm | size : 21M , sha256 : 
5f8b84fe72cb2fd2b4e078b7454e6d0a237152c6d305f4b0e3f1fb2cf3cd4855 , build time : Tue, 26 Jun 2018 16:32:54 UTC
  
linux-secure-lkcm-4.9.109-1.ph2.x86_64.rpm | size : 24K , sha256 : 
46c85c963a9c982f704f01caeeddefa8483c79c0855fd7d927c43f5146dac07a , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-secure-debuginfo-4.9.109-1.ph2.x86_64.rpm | size : 180M , sha256 : 
7716d1d1ff7a9d900d1ead593e3de2582a3f7ff167018e8d7150f23f880ee1db , build time : Tue, 26 Jun 2018 14:30:02 UTC
  
linux-secure-docs-4.9.109-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a3a5c065ef92e582fc82533154440ce181cd7e9148acef133e985b0f756f3eb9 , build time : Tue, 26 Jun 2018 14:30:02 UTC
