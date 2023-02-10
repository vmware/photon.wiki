



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0189
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-05-27
  
Affected Release: 4.0

## Details
  
Updates of ['linux', 'linux-aws', 'linux-secure', 'subversion', 'linux-esx', 'vim', 'linux-rt'] packages of Photon OS 
have been released.
## Affected Packages

### Important
  
subversion - ['[CVE-2022-24070](https://nvd.nist.gov/vuln/detail/CVE-2022-24070)']
  
vim - ['[CVE-2022-1619](https://nvd.nist.gov/vuln/detail/CVE-2022-1619)', 
'[CVE-2022-1629](https://nvd.nist.gov/vuln/detail/CVE-2022-1629)', 
'[CVE-2022-1621](https://nvd.nist.gov/vuln/detail/CVE-2022-1621)', 
'[CVE-2022-1616](https://nvd.nist.gov/vuln/detail/CVE-2022-1616)', 
'[CVE-2022-1620](https://nvd.nist.gov/vuln/detail/CVE-2022-1620)']

### Moderate
  
linux - ['[CVE-2022-21499](https://nvd.nist.gov/vuln/detail/CVE-2022-21499)']
  
linux-aws - ['[CVE-2022-21499](https://nvd.nist.gov/vuln/detail/CVE-2022-21499)']
  
linux-secure - ['[CVE-2022-21499](https://nvd.nist.gov/vuln/detail/CVE-2022-21499)']
  
subversion - ['[CVE-2021-28544](https://nvd.nist.gov/vuln/detail/CVE-2021-28544)']
  
linux-esx - ['[CVE-2022-21499](https://nvd.nist.gov/vuln/detail/CVE-2022-21499)']
  
linux-rt - ['[CVE-2022-21499](https://nvd.nist.gov/vuln/detail/CVE-2022-21499)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-aws', 'linux-secure', 'linux-esx', 'linux-rt'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-5.10.109-3.ph4.x86_64.rpm | size : 29M , sha256 : e232159351a7608048d78fd0c6730f0fb07d75c2862895d44486cd80379db49f
 , build time : Fri, 27 May 2022 04:06:14 UTC
  
linux-aws-5.10.109-3.ph4.x86_64.rpm | size : 23M , sha256 : 
c15060c4620a4dfaa57ecbb2a9c1780af39650040beb72ceee312b4d6661a87a , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-aws-devel-5.10.109-3.ph4.x86_64.rpm | size : 12M , sha256 : 
5cfaff083af95e15643c4be15429995f58c995f99478d9b339066f087d858e31 , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-aws-docs-5.10.109-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b56dcc293dfcdd60242b1089220b10ba2264de11eeb579c7f53c190580d15bd , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-aws-drivers-gpu-5.10.109-3.ph4.x86_64.rpm | size : 2.2M , sha256 : 
d2004d1f0f8a07728aa7f1fb21ca7e510cc71fe783804da5786d59c127eddbc2 , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-aws-oprofile-5.10.109-3.ph4.x86_64.rpm | size : 40K , sha256 : 
22ebd7d7f034965421a8b8877333f82e21fceea90516071291fd8346074ebb02 , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-aws-sound-5.10.109-3.ph4.x86_64.rpm | size : 256K , sha256 : 
abda706ea4777b4bbb156fc79bcfe10be6ce7552d1c2a4282e73139c67edd426 , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-devel-5.10.109-3.ph4.x86_64.rpm | size : 12M , sha256 : 
72c62059e7db8998cf0ffd72d0a5cfbae20b3a9d74f3174284a5ab5d29e29c74 , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-docs-5.10.109-3.ph4.x86_64.rpm | size : 7.9M , sha256 : 
6952a7f085d8b84eb4081af3e4bb35a8f5e23d2c6386c1a772ec6b7e385c64c1 , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-drivers-gpu-5.10.109-3.ph4.x86_64.rpm | size : 3.5M , sha256 : 
dec21116afb948c051085542cf5d6f504c54fd5fec56ca17d22382195754879f , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-drivers-intel-sgx-5.10.109-3.ph4.x86_64.rpm | size : 56K , sha256 : 
8932787ec2ae665f47e86e019fed1b75b95581149f4edc9c6a84f41dea2bccb3 , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-drivers-sound-5.10.109-3.ph4.x86_64.rpm | size : 616K , sha256 : 
14db541dd0d0ecbad547c13c76900078a6cfd3f8bf5fe1df6450dc3c4513419f , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-esx-5.10.109-3.ph4.x86_64.rpm | size : 13M , sha256 : 
12c24a37863b6f327a6aeb9af0c8a6688c5727303697f8d7af361d8f1f0eea82 , build time : Fri, 27 May 2022 04:08:49 UTC
  
linux-esx-devel-5.10.109-3.ph4.x86_64.rpm | size : 11M , sha256 : 
85b42e0ed53d8bbb0c05d2ff35cb512da77990c192c3892b6d398e56edc03f38 , build time : Fri, 27 May 2022 02:19:17 UTC
  
linux-esx-docs-5.10.109-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
45df4c8bc6f9e5be7857e39232943c6c0c8083e74e916171803924d86e692014 , build time : Fri, 27 May 2022 02:19:17 UTC
  
linux-oprofile-5.10.109-3.ph4.x86_64.rpm | size : 60K , sha256 : 
86840058913e3c5a3a9ea4517478395b8e91deeda0f076ba50b91c93a694e06f , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-python3-perf-5.10.109-3.ph4.x86_64.rpm | size : 172K , sha256 : 
4314cbf6c18d9aa6e627c76c86ffd61362eba6b482cab271f7426a6cb00875bc , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-rt-5.10.109-3.ph4.x86_64.rpm | size : 28M , sha256 : 
a5271ec25a263225dd9132b52675c4bc49565692e63864847be3ffb1e9a146f2 , build time : Fri, 27 May 2022 04:09:01 UTC
  
linux-rt-devel-5.10.109-3.ph4.x86_64.rpm | size : 12M , sha256 : 
d21fc2e119258626528d18a821f2c2ae590eeffd58f22b769e0161d376ee55d6 , build time : Fri, 27 May 2022 02:19:34 UTC
  
linux-rt-docs-5.10.109-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
fc4e7b7c1dbc0586e2fcd8f710df7e3cebfc64f531293ae1b60d4231ab10f19e , build time : Fri, 27 May 2022 02:19:34 UTC
  
linux-secure-5.10.109-3.ph4.x86_64.rpm | size : 26M , sha256 : 
cb244236adeb9406e41999c70618289b4ae0543746443ea9b99db2e44f384edd , build time : Fri, 27 May 2022 04:08:47 UTC
  
linux-secure-devel-5.10.109-3.ph4.x86_64.rpm | size : 12M , sha256 : 
266550b34b1df69b4ead2d80b2e6d93bfb8190764ceb02d188a5b9826d289dc9 , build time : Fri, 27 May 2022 02:19:10 UTC
  
linux-secure-docs-5.10.109-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
c21f73e77c83e00ecfe0398f6db99b8b6827a750d740aa43db0959d8f951b57a , build time : Fri, 27 May 2022 02:19:10 UTC
  
linux-tools-5.10.109-3.ph4.x86_64.rpm | size : 1.7M , sha256 : 
87f0742b8763224311a14dc33e2d26af643082c786b0af68eb19585ebd4bd2dc , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-aws-5.10.109-3.ph4.x86_64.rpm | size : 23M , sha256 : 
c15060c4620a4dfaa57ecbb2a9c1780af39650040beb72ceee312b4d6661a87a , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-aws-devel-5.10.109-3.ph4.x86_64.rpm | size : 12M , sha256 : 
5cfaff083af95e15643c4be15429995f58c995f99478d9b339066f087d858e31 , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-aws-docs-5.10.109-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
6b56dcc293dfcdd60242b1089220b10ba2264de11eeb579c7f53c190580d15bd , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-aws-drivers-gpu-5.10.109-3.ph4.x86_64.rpm | size : 2.2M , sha256 : 
d2004d1f0f8a07728aa7f1fb21ca7e510cc71fe783804da5786d59c127eddbc2 , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-aws-oprofile-5.10.109-3.ph4.x86_64.rpm | size : 40K , sha256 : 
22ebd7d7f034965421a8b8877333f82e21fceea90516071291fd8346074ebb02 , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-aws-sound-5.10.109-3.ph4.x86_64.rpm | size : 256K , sha256 : 
abda706ea4777b4bbb156fc79bcfe10be6ce7552d1c2a4282e73139c67edd426 , build time : Fri, 27 May 2022 02:19:21 UTC
  
linux-secure-5.10.109-3.ph4.x86_64.rpm | size : 26M , sha256 : 
cb244236adeb9406e41999c70618289b4ae0543746443ea9b99db2e44f384edd , build time : Fri, 27 May 2022 04:08:47 UTC
  
linux-secure-devel-5.10.109-3.ph4.x86_64.rpm | size : 12M , sha256 : 
266550b34b1df69b4ead2d80b2e6d93bfb8190764ceb02d188a5b9826d289dc9 , build time : Fri, 27 May 2022 02:19:10 UTC
  
linux-secure-docs-5.10.109-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
c21f73e77c83e00ecfe0398f6db99b8b6827a750d740aa43db0959d8f951b57a , build time : Fri, 27 May 2022 02:19:10 UTC
  
subversion-1.14.2-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
2ab6174eccccd7eeeb6b99090e82910a60d6d94fe2774820a14a63841fb6b9e8 , build time : Fri, 27 May 2022 02:19:01 UTC
  
subversion-devel-1.14.2-1.ph4.x86_64.rpm | size : 296K , sha256 : 
7f20d3ad782c19c9034b4f57e483b154c5dbaa70c74a51b8a08203ffb5119656 , build time : Fri, 27 May 2022 02:19:01 UTC
  
subversion-perl-1.14.2-1.ph4.x86_64.rpm | size : 1.1M , sha256 : 
5bccb59c8f0228b70c6d032dc9f122c12e9ae23ba9484cd78ac0f01726099f55 , build time : Fri, 27 May 2022 02:19:01 UTC
  
subversion-1.14.2-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
2ab6174eccccd7eeeb6b99090e82910a60d6d94fe2774820a14a63841fb6b9e8 , build time : Fri, 27 May 2022 02:19:01 UTC
  
subversion-devel-1.14.2-1.ph4.x86_64.rpm | size : 296K , sha256 : 
7f20d3ad782c19c9034b4f57e483b154c5dbaa70c74a51b8a08203ffb5119656 , build time : Fri, 27 May 2022 02:19:01 UTC
  
subversion-perl-1.14.2-1.ph4.x86_64.rpm | size : 1.1M , sha256 : 
5bccb59c8f0228b70c6d032dc9f122c12e9ae23ba9484cd78ac0f01726099f55 , build time : Fri, 27 May 2022 02:19:01 UTC
  
subversion-1.14.2-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
2ab6174eccccd7eeeb6b99090e82910a60d6d94fe2774820a14a63841fb6b9e8 , build time : Fri, 27 May 2022 02:19:01 UTC
  
subversion-devel-1.14.2-1.ph4.x86_64.rpm | size : 296K , sha256 : 
7f20d3ad782c19c9034b4f57e483b154c5dbaa70c74a51b8a08203ffb5119656 , build time : Fri, 27 May 2022 02:19:01 UTC
  
subversion-perl-1.14.2-1.ph4.x86_64.rpm | size : 1.1M , sha256 : 
5bccb59c8f0228b70c6d032dc9f122c12e9ae23ba9484cd78ac0f01726099f55 , build time : Fri, 27 May 2022 02:19:01 UTC
  
subversion-1.14.2-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
2ab6174eccccd7eeeb6b99090e82910a60d6d94fe2774820a14a63841fb6b9e8 , build time : Fri, 27 May 2022 02:19:01 UTC
  
subversion-devel-1.14.2-1.ph4.x86_64.rpm | size : 296K , sha256 : 
7f20d3ad782c19c9034b4f57e483b154c5dbaa70c74a51b8a08203ffb5119656 , build time : Fri, 27 May 2022 02:19:01 UTC
  
subversion-perl-1.14.2-1.ph4.x86_64.rpm | size : 1.1M , sha256 : 
5bccb59c8f0228b70c6d032dc9f122c12e9ae23ba9484cd78ac0f01726099f55 , build time : Fri, 27 May 2022 02:19:01 UTC
  
linux-esx-5.10.109-3.ph4.x86_64.rpm | size : 13M , sha256 : 
12c24a37863b6f327a6aeb9af0c8a6688c5727303697f8d7af361d8f1f0eea82 , build time : Fri, 27 May 2022 04:08:49 UTC
  
linux-esx-devel-5.10.109-3.ph4.x86_64.rpm | size : 11M , sha256 : 
85b42e0ed53d8bbb0c05d2ff35cb512da77990c192c3892b6d398e56edc03f38 , build time : Fri, 27 May 2022 02:19:17 UTC
  
linux-esx-docs-5.10.109-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
45df4c8bc6f9e5be7857e39232943c6c0c8083e74e916171803924d86e692014 , build time : Fri, 27 May 2022 02:19:17 UTC
  
vim-8.2.4925-1.ph4.x86_64.rpm | size : 1.6M , sha256 : cba62804487fe87baebc093a3bca3f499ac1a7d81e0e0363fe9047442c278594 
, build time : Fri, 27 May 2022 02:18:44 UTC
  
vim-extra-8.2.4925-1.ph4.x86_64.rpm | size : 7.2M , sha256 : 
f504d055e0710894820625c1bc9aa8556a2fd039acb9de3422998d63ccc385da , build time : Fri, 27 May 2022 02:18:44 UTC
  
vim-8.2.4925-1.ph4.x86_64.rpm | size : 1.6M , sha256 : cba62804487fe87baebc093a3bca3f499ac1a7d81e0e0363fe9047442c278594 
, build time : Fri, 27 May 2022 02:18:44 UTC
  
vim-extra-8.2.4925-1.ph4.x86_64.rpm | size : 7.2M , sha256 : 
f504d055e0710894820625c1bc9aa8556a2fd039acb9de3422998d63ccc385da , build time : Fri, 27 May 2022 02:18:44 UTC
  
vim-8.2.4925-1.ph4.x86_64.rpm | size : 1.6M , sha256 : cba62804487fe87baebc093a3bca3f499ac1a7d81e0e0363fe9047442c278594 
, build time : Fri, 27 May 2022 02:18:44 UTC
  
vim-extra-8.2.4925-1.ph4.x86_64.rpm | size : 7.2M , sha256 : 
f504d055e0710894820625c1bc9aa8556a2fd039acb9de3422998d63ccc385da , build time : Fri, 27 May 2022 02:18:44 UTC
  
vim-8.2.4925-1.ph4.x86_64.rpm | size : 1.6M , sha256 : cba62804487fe87baebc093a3bca3f499ac1a7d81e0e0363fe9047442c278594 
, build time : Fri, 27 May 2022 02:18:44 UTC
  
vim-extra-8.2.4925-1.ph4.x86_64.rpm | size : 7.2M , sha256 : 
f504d055e0710894820625c1bc9aa8556a2fd039acb9de3422998d63ccc385da , build time : Fri, 27 May 2022 02:18:44 UTC
  
vim-8.2.4925-1.ph4.x86_64.rpm | size : 1.6M , sha256 : cba62804487fe87baebc093a3bca3f499ac1a7d81e0e0363fe9047442c278594 
, build time : Fri, 27 May 2022 02:18:44 UTC
  
vim-extra-8.2.4925-1.ph4.x86_64.rpm | size : 7.2M , sha256 : 
f504d055e0710894820625c1bc9aa8556a2fd039acb9de3422998d63ccc385da , build time : Fri, 27 May 2022 02:18:44 UTC
  
linux-rt-5.10.109-3.ph4.x86_64.rpm | size : 28M , sha256 : 
a5271ec25a263225dd9132b52675c4bc49565692e63864847be3ffb1e9a146f2 , build time : Fri, 27 May 2022 04:09:01 UTC
  
linux-rt-devel-5.10.109-3.ph4.x86_64.rpm | size : 12M , sha256 : 
d21fc2e119258626528d18a821f2c2ae590eeffd58f22b769e0161d376ee55d6 , build time : Fri, 27 May 2022 02:19:34 UTC
  
linux-rt-docs-5.10.109-3.ph4.x86_64.rpm | size : 7.8M , sha256 : 
fc4e7b7c1dbc0586e2fcd8f710df7e3cebfc64f531293ae1b60d4231ab10f19e , build time : Fri, 27 May 2022 02:19:34 UTC
