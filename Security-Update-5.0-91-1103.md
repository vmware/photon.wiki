



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-1103

Type            : Security

Severity        : ['Important', 'Moderate', 'Low']

Issue date      : 2026-12-02

Affected Release: 5.0-91

## Details

Updates of ['ansible', 'linux-esx', 'linux', 'python3-pydantic', 'mysql'] packages of Photon OS have been released.
## Affected Packages

### Important

ansible - ['[CVE-2026-105929](https://nvd.nist.gov/vuln/detail/CVE-2026-105929)']

linux-esx - ['[CVE-2026-90401](https://nvd.nist.gov/vuln/detail/CVE-2026-90401)', '[CVE-2026-90317](https://nvd.nist.gov/vuln/detail/CVE-2026-90317)']

linux - ['[CVE-2026-90401](https://nvd.nist.gov/vuln/detail/CVE-2026-90401)', '[CVE-2026-72283](https://nvd.nist.gov/vuln/detail/CVE-2026-72283)', '[CVE-2026-90317](https://nvd.nist.gov/vuln/detail/CVE-2026-90317)']

mysql - ['[CVE-2026-114950](https://nvd.nist.gov/vuln/detail/CVE-2026-114950)', '[CVE-2026-114951](https://nvd.nist.gov/vuln/detail/CVE-2026-114951)', '[CVE-2026-127428](https://nvd.nist.gov/vuln/detail/CVE-2026-127428)']

### Moderate

python3-pydantic - ['[CVE-2026-133421](https://nvd.nist.gov/vuln/detail/CVE-2026-133421)', '[CVE-2026-133422](https://nvd.nist.gov/vuln/detail/CVE-2026-133422)', '[CVE-2026-133276](https://nvd.nist.gov/vuln/detail/CVE-2026-133276)']

mysql - ['[CVE-2026-114953](https://nvd.nist.gov/vuln/detail/CVE-2026-114953)']

### Low

mysql - ['[CVE-2026-114948](https://nvd.nist.gov/vuln/detail/CVE-2026-114948)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information

ansible-2.20.4-4.ph5.noarch.rpm | size : 1.8M , sha256 : e27c6fd2d17f7a7692dcbf277fc1d91df981680e681da0e1af17840fe4ebcccc , build time : Tue, 01 Dec 2026 21:31:39 UTC

ansible-devel-2.20.4-4.ph5.noarch.rpm | size : 16K , sha256 : d62a7da5927baf6f83189346df7697ff00651afc3ab1a350f19fdc57344ec10d , build time : Tue, 01 Dec 2026 21:31:39 UTC

linux-esx-6.12.119-2.ph5.x86_64.rpm | size : 19M , sha256 : 97874811d521a3caaea3047a2b3e5ad4e19c57bf42753437ccf7dd842a942143 , build time : Tue, 01 Dec 2026 21:32:24 UTC

linux-esx-devel-6.12.119-2.ph5.x86_64.rpm | size : 13M , sha256 : 3ad4b1516b2da1b2fdaf77f04cd99c2cd5f1f7f8331bb90080543048f8bc0b77 , build time : Tue, 01 Dec 2026 21:32:24 UTC

linux-esx-docs-6.12.119-2.ph5.x86_64.rpm | size : 11M , sha256 : 53f39f7d73b2548cb9c56c3d5cbf593198701f3416acb8c36d5ec0ba9348778f , build time : Tue, 01 Dec 2026 21:32:24 UTC

linux-esx-drivers-bcm-bnxt_en-239.1.170.0-1.0612119002.ph5.x86_64.rpm | size : 528K , sha256 : 7fa75639ed7ed5cc1fb18f45853967662e1a19939824812bba0cdefbededf40a , build time : Tue, 01 Dec 2026 22:11:38 UTC

linux-esx-drivers-intel-i40e-2.30.83-1.0612119002.ph5.x86_64.rpm | size : 228K , sha256 : f48b00de9a6b04230e3682ebb758f68f21fb8698d1093dbcf012f9c249ee8203 , build time : Tue, 01 Dec 2026 22:10:57 UTC

linux-esx-drivers-intel-i40e-docs-2.30.83-1.0612119002.ph5.x86_64.rpm | size : 40K , sha256 : 671785bf9d673c7dea471f5e5783c9b74352d6c57772e068b86bbdd709172751 , build time : Tue, 01 Dec 2026 22:10:57 UTC

linux-esx-drivers-intel-iavf-4.13.78-1.0612119002.ph5.x86_64.rpm | size : 104K , sha256 : 0805eff4bbdb5f7e5d29552634441c31752046fc50b0588640a18a1ba6936ee9 , build time : Tue, 01 Dec 2026 22:11:08 UTC

linux-esx-drivers-intel-iavf-docs-4.13.78-1.0612119002.ph5.x86_64.rpm | size : 20K , sha256 : 502c1f7a55f2b3ac89c3750e795c3d5e73b1b54e4869fded520ff43d6a45161b , build time : Tue, 01 Dec 2026 22:11:08 UTC

linux-esx-drivers-intel-ice-2.7.6-1.0612119002.ph5.x86_64.rpm | size : 488K , sha256 : f96c49d010e24bc147f1b94e948f1ca39160afb39e44eef3ae830b164ce2a991 , build time : Tue, 01 Dec 2026 22:11:18 UTC

linux-esx-drivers-intel-ice-docs-2.7.6-1.0612119002.ph5.x86_64.rpm | size : 52K , sha256 : dcd994e772508aaa85c58c06b51e9b029cbf185b255e8a0142308fa77a6151e7 , build time : Tue, 01 Dec 2026 22:11:18 UTC

linux-6.12.119-2.ph5.x86_64.rpm | size : 52M , sha256 : 26dc69c46d1daba522fc0ade71bf32eac817c99c7e3ab66bbc296b53a14175f3 , build time : Tue, 01 Dec 2026 21:32:23 UTC

linux-devel-6.12.119-2.ph5.x86_64.rpm | size : 14M , sha256 : a1bb3584acb89fbc7062397f3bf89e6884cf686fa27a08eae90b50c90b0dcd35 , build time : Tue, 01 Dec 2026 21:32:23 UTC

linux-docs-6.12.119-2.ph5.x86_64.rpm | size : 11M , sha256 : 4dd5630c506288cb5e043790bab8605fb0b7cb69e73c5c8f0ad0998bf88e06ae , build time : Tue, 01 Dec 2026 21:32:23 UTC

linux-drivers-gpu-6.12.119-2.ph5.x86_64.rpm | size : 7.8M , sha256 : f1a6bc4034c529669263d80585f3b948b1539a688f5f038454cd547bf17991e5 , build time : Tue, 01 Dec 2026 21:32:23 UTC

linux-drivers-intel-i40e-2.30.83-1.0612119002.ph5.x86_64.rpm | size : 288K , sha256 : eea2b48a9691e129140eadb9fa18029563707d551b27310a9e6a199f322fe4b8 , build time : Tue, 01 Dec 2026 22:44:37 UTC

linux-drivers-intel-i40e-docs-2.30.83-1.0612119002.ph5.x86_64.rpm | size : 40K , sha256 : c377e0a4825c4b1c2fefa655b6e9936fac51c00fc8847d2e1a978c4166ba30b1 , build time : Tue, 01 Dec 2026 22:44:37 UTC

linux-drivers-intel-iavf-4.13.78-1.0612119002.ph5.x86_64.rpm | size : 124K , sha256 : 325c304a01993ac8f8a7fd9e5c3f773cfe58c815fc23e6871e5fec7f7f0b29a8 , build time : Tue, 01 Dec 2026 22:44:47 UTC

linux-drivers-intel-iavf-docs-4.13.78-1.0612119002.ph5.x86_64.rpm | size : 20K , sha256 : a05d3af1082ee5c159dbd28fea3cde9429d6c0f4c6449ad7b152e5f9d93b9e03 , build time : Tue, 01 Dec 2026 22:44:47 UTC

linux-drivers-intel-ice-2.7.6-1.0612119002.ph5.x86_64.rpm | size : 612K , sha256 : 0e342b7f6462c12808716c57e9f82c6e61eaaf50e7b83225468f4fd9acdae1a3 , build time : Tue, 01 Dec 2026 22:44:08 UTC

linux-drivers-intel-ice-docs-2.7.6-1.0612119002.ph5.x86_64.rpm | size : 52K , sha256 : 693588bdd9f284051623125ef6af9ae306392c0ce250f291b5a294becf19b727 , build time : Tue, 01 Dec 2026 22:44:08 UTC

linux-drivers-sound-6.12.119-2.ph5.x86_64.rpm | size : 980K , sha256 : 62a34dd9c1bf4d55211fe25ed439dc2aa7968bf2c8ab1059e5a9ab8766374ab1 , build time : Tue, 01 Dec 2026 21:32:23 UTC

linux-esx-6.12.119-2.ph5.x86_64.rpm | size : 19M , sha256 : 97874811d521a3caaea3047a2b3e5ad4e19c57bf42753437ccf7dd842a942143 , build time : Tue, 01 Dec 2026 21:32:24 UTC

linux-esx-devel-6.12.119-2.ph5.x86_64.rpm | size : 13M , sha256 : 3ad4b1516b2da1b2fdaf77f04cd99c2cd5f1f7f8331bb90080543048f8bc0b77 , build time : Tue, 01 Dec 2026 21:32:24 UTC

linux-esx-docs-6.12.119-2.ph5.x86_64.rpm | size : 11M , sha256 : 53f39f7d73b2548cb9c56c3d5cbf593198701f3416acb8c36d5ec0ba9348778f , build time : Tue, 01 Dec 2026 21:32:24 UTC

linux-esx-drivers-bcm-bnxt_en-239.1.170.0-1.0612119002.ph5.x86_64.rpm | size : 528K , sha256 : 7fa75639ed7ed5cc1fb18f45853967662e1a19939824812bba0cdefbededf40a , build time : Tue, 01 Dec 2026 22:11:38 UTC

linux-esx-drivers-intel-i40e-2.30.83-1.0612119002.ph5.x86_64.rpm | size : 228K , sha256 : f48b00de9a6b04230e3682ebb758f68f21fb8698d1093dbcf012f9c249ee8203 , build time : Tue, 01 Dec 2026 22:10:57 UTC

linux-esx-drivers-intel-i40e-docs-2.30.83-1.0612119002.ph5.x86_64.rpm | size : 40K , sha256 : 671785bf9d673c7dea471f5e5783c9b74352d6c57772e068b86bbdd709172751 , build time : Tue, 01 Dec 2026 22:10:57 UTC

linux-esx-drivers-intel-iavf-4.13.78-1.0612119002.ph5.x86_64.rpm | size : 104K , sha256 : 0805eff4bbdb5f7e5d29552634441c31752046fc50b0588640a18a1ba6936ee9 , build time : Tue, 01 Dec 2026 22:11:08 UTC

linux-esx-drivers-intel-iavf-docs-4.13.78-1.0612119002.ph5.x86_64.rpm | size : 20K , sha256 : 502c1f7a55f2b3ac89c3750e795c3d5e73b1b54e4869fded520ff43d6a45161b , build time : Tue, 01 Dec 2026 22:11:08 UTC

linux-esx-drivers-intel-ice-2.7.6-1.0612119002.ph5.x86_64.rpm | size : 488K , sha256 : f96c49d010e24bc147f1b94e948f1ca39160afb39e44eef3ae830b164ce2a991 , build time : Tue, 01 Dec 2026 22:11:18 UTC

linux-esx-drivers-intel-ice-docs-2.7.6-1.0612119002.ph5.x86_64.rpm | size : 52K , sha256 : dcd994e772508aaa85c58c06b51e9b029cbf185b255e8a0142308fa77a6151e7 , build time : Tue, 01 Dec 2026 22:11:18 UTC

linux-python3-perf-6.12.119-2.ph5.x86_64.rpm | size : 1.7M , sha256 : 2eaab1f264758af81d116da37e342c30a10872a5149d1eb68d8eca1dd9ec01e9 , build time : Tue, 01 Dec 2026 21:32:23 UTC

linux-tools-6.12.119-2.ph5.x86_64.rpm | size : 2.4M , sha256 : 74047833eaee1ab6a1251fc4226edff68896e53e041323ec94362109bcc2b2ae , build time : Tue, 01 Dec 2026 21:32:23 UTC

python3-pydantic-1.10.27-1.ph5.noarch.rpm | size : 152K , sha256 : b8ccf43047422fae40ee6fdea9b6859102d59cc8d503ff784678fdd0f1cdec9f , build time : Tue, 01 Dec 2026 21:31:32 UTC

mysql-8.4.13.1-1.ph5.x86_64.rpm | size : 29M , sha256 : 87aa016ca00239048d88e7e0b9478722d559fea4f02f6b4ccef2145d8029b7c4 , build time : Tue, 01 Dec 2026 21:31:38 UTC

mysql-devel-8.4.13.1-1.ph5.x86_64.rpm | size : 96K , sha256 : 304f499a91c9e988ad6731bee611aa5590fc9b9876e02ea6137d0d1b5f3d36a0 , build time : Tue, 01 Dec 2026 21:31:38 UTC

mysql-icu-data-files-8.4.13.1-1.ph5.x86_64.rpm | size : 12K , sha256 : e9df550c27d94189bb25696939dd9322df6d71b6d3923a0c5eeca21907b73cd6 , build time : Tue, 01 Dec 2026 21:31:38 UTC

mysql-8.4.13.1-0.0.1.ph5.x86_64.rpm | size : 30M , sha256 : 57364d59123a6773ac3f7e8029e6476d78efaf4ea4548508823e35004b429189 , build time : Tue, 01 Dec 2026 20:54:17 UTC

mysql-devel-8.4.13.1-0.0.1.ph5.x86_64.rpm | size : 96K , sha256 : 084ded033240fd75d438d0ca4fe6fe18e6ff32b86c6115e25795b7c3edf786e7 , build time : Tue, 01 Dec 2026 20:54:17 UTC

mysql-icu-data-files-8.4.13.1-0.0.1.ph5.x86_64.rpm | size : 12K , sha256 : 1a81411e46cac0a8354820d49e7245570c189dea8d0d0a9db7d13d38c826ef47 , build time : Tue, 01 Dec 2026 20:54:17 UTC
