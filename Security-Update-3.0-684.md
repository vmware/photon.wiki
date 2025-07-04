



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0684
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-11-09
  
Affected Release: 3.0

## Details
  
Updates of ['linux-rt', 'linux-secure', 'apr-util', 'vim', 'linux-esx', 'linux-aws', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2023-5717](https://nvd.nist.gov/vuln/detail/CVE-2023-5717)']
  
linux-secure - ['[CVE-2023-5717](https://nvd.nist.gov/vuln/detail/CVE-2023-5717)']
  
linux-esx - ['[CVE-2023-5717](https://nvd.nist.gov/vuln/detail/CVE-2023-5717)']
  
linux-aws - ['[CVE-2023-5717](https://nvd.nist.gov/vuln/detail/CVE-2023-5717)']
  
linux - ['[CVE-2023-5717](https://nvd.nist.gov/vuln/detail/CVE-2023-5717)']

### Moderate
  
apr-util - ['[CVE-2022-25147](https://nvd.nist.gov/vuln/detail/CVE-2022-25147)']
  
vim - ['[CVE-2023-46246](https://nvd.nist.gov/vuln/detail/CVE-2023-46246)']
  
linux - ['[CVE-2023-31085](https://nvd.nist.gov/vuln/detail/CVE-2023-31085)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-secure', 'linux-esx', 'linux-aws', 'linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-4.19.297-1.ph3.x86_64.rpm | size : 21M , sha256 : 0ccf7de93c96f75027ba35d3a3cd59b3c6c9eefbea7cc3df2e4c2338035c05f5 , build time : Thu, 09 Nov 2023 03:36:20 UTC
  
linux-rt-devel-4.19.297-1.ph3.x86_64.rpm | size : 13M , sha256 : 6f71afac9afdb143aa33d35f0e575fdf65162d0e7b296c44a817e4e8791646ff , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-docs-4.19.297-1.ph3.x86_64.rpm | size : 8.2M , sha256 : beda93d13f85e2767486bf4acde438e4af709c86bb23d39c155df7ce882ef66b , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.297-1.ph3.x86_64.rpm | size : 220K , sha256 : 1909e5ec11d18976acbdef29802d76bddf23e8ed7aeb65fad1e9a108f91d2c03 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.297-1.ph3.x86_64.rpm | size : 220K , sha256 : bd3589c221eae7e2ef567b5bfe6395f3882330ea4c76a690f34709be28f5e0e6 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.297-1.ph3.x86_64.rpm | size : 224K , sha256 : 2b17c64ced3e7af6ef2dd12a6a2b3dac8f12469ed258dcf58267a92204005919 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.297-1.ph3.x86_64.rpm | size : 228K , sha256 : 5a0960d2280d7e99b36f945ca68f5eb3b5d99913694b4500b64059a383896aaa , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.297-1.ph3.x86_64.rpm | size : 80K , sha256 : b284bc8399297bb09e02f8d9223f7e8a420875c5e8f13dd0dab72700a003c33f , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.297-1.ph3.x86_64.rpm | size : 92K , sha256 : 470f6684aed0d72c86962a62ca02c481f641227e0c677f8bdeb44c8e05d656b0 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.297-1.ph3.x86_64.rpm | size : 92K , sha256 : c45c2ca0fec71f4b285822de680a931afe83151c7c62980ca4ccc2de92e898e2 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.297-1.ph3.x86_64.rpm | size : 100K , sha256 : 15a699e97577780eee91cd0175d4cf821aa8aed44a7cb15e70ec177ee8414032 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.297-1.ph3.x86_64.rpm | size : 104K , sha256 : 8d8419df076eddad7c4cf7cee3786e4918a4d85c30f0cd91d7394ff8f4b66402 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.297-1.ph3.x86_64.rpm | size : 420K , sha256 : 6b8cddc96c3e4721c009a555da86813fef9b0e2ba9c05a63dafa1fbd37d04870 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.297-1.ph3.x86_64.rpm | size : 428K , sha256 : f05bb73c6aecdca652483ae8a55e238454f8e9045b2a50039dea574702bbcf74 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.297-1.ph3.x86_64.rpm | size : 344K , sha256 : 6a505bd79adae30d777cb18dc29c484c0657c13fe1ca97cca2a99467ba50c541 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.297-1.ph3.x86_64.rpm | size : 372K , sha256 : 0d9bd2571b196ede0f108eefd220ac43b8e2016d8ab6606e38d25bc87ef05968 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.297-1.ph3.x86_64.rpm | size : 376K , sha256 : 1d69a3b97ec40ed7e2f43e214e0735310c0d687edac74e3fc1f2cc728bcece46 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-secure-4.19.297-1.ph3.x86_64.rpm | size : 24M , sha256 : b75fc8fdfc4c54ac2d7690ba63a5c6f57235c04c3872af5aa4d841685fa526bd , build time : Thu, 09 Nov 2023 03:35:18 UTC
  
linux-secure-devel-4.19.297-1.ph3.x86_64.rpm | size : 13M , sha256 : c0d54067554108bfa7b7a2832d96a93d5321945ff2fdda667225b2bd9ae05efc , build time : Thu, 09 Nov 2023 02:52:41 UTC
  
linux-secure-docs-4.19.297-1.ph3.x86_64.rpm | size : 8.2M , sha256 : a38b0c3ffed803b9618999edf2ee95e8edb9b23500264aed6890a2732fd9464d , build time : Thu, 09 Nov 2023 02:52:41 UTC
  
linux-secure-hmacgen-4.19.297-1.ph3.x86_64.rpm | size : 40K , sha256 : 12cfd1a4fe1c4517aceb86162ff29e48fb70b3a95daccb6faffcdfd469b672e9 , build time : Thu, 09 Nov 2023 02:52:41 UTC
  
linux-secure-lkcm-4.19.297-1.ph3.x86_64.rpm | size : 40K , sha256 : 42d84403442a9d95946dca5684ff4247b72d7dbecba1ab5587612539b40b8232 , build time : Thu, 09 Nov 2023 02:52:41 UTC
  
apr-util-1.6.1-5.ph3.x86_64.rpm | size : 120K , sha256 : a64deada30c6482584b8a28fe94662176368ed1ae6f1629baefe5ca034c3ab1b , build time : Thu, 09 Nov 2023 02:19:02 UTC
  
apr-util-devel-1.6.1-5.ph3.x86_64.rpm | size : 172K , sha256 : 6699a69e54f08902a9ef98693bc912b5218e8df38e45eff3dc3fe44dba56b394 , build time : Thu, 09 Nov 2023 02:19:02 UTC
  
apr-util-ldap-1.6.1-5.ph3.x86_64.rpm | size : 16K , sha256 : b9f943a4400497bb76acee8cda1bfe05b7482a9f71fb682b1627f4e6fd1910e0 , build time : Thu, 09 Nov 2023 02:19:02 UTC
  
apr-util-pgsql-1.6.1-5.ph3.x86_64.rpm | size : 24K , sha256 : c037069579d97d46547542b7a1af7bf8366f4b011145ab2ae3d1160bf9cd0a49 , build time : Thu, 09 Nov 2023 02:19:02 UTC
  
apr-util-sqlite-1.6.1-5.ph3.x86_64.rpm | size : 20K , sha256 : 8171e2f51ca5ae2ddfff685e5876308ef476ac22e66c849b4c9c886860a59112 , build time : Thu, 09 Nov 2023 02:19:02 UTC
  
vim-8.2.5169-13.ph3.x86_64.rpm | size : 1.7M , sha256 : a7c55d8c99aef1b95c51988ca78f8f5545c19581e09d4f8caf2c7d344e06eff9 , build time : Thu, 09 Nov 2023 02:20:21 UTC
  
vim-extra-8.2.5169-13.ph3.x86_64.rpm | size : 12M , sha256 : b2536091fe5d6fe43faec4a3f397db20e2d2e33a8754631c2152ca2d76e39cab , build time : Thu, 09 Nov 2023 02:20:21 UTC
  
linux-esx-4.19.297-1.ph3.x86_64.rpm | size : 12M , sha256 : be2254d3db8c04bf72951d4e24abde7d9aa74c8fd66d20e61e272a369a810aff , build time : Thu, 09 Nov 2023 03:36:14 UTC
  
linux-esx-devel-4.19.297-1.ph3.x86_64.rpm | size : 13M , sha256 : 6adc0b295e962025d5c0286a588fbc2c9a471450e7c5290dc1d520e42061a5fd , build time : Thu, 09 Nov 2023 02:51:02 UTC
  
linux-esx-docs-4.19.297-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 96272f158d687fac7227cc1df335632733030b83a9eb38d4c29133be10dbf9f2 , build time : Thu, 09 Nov 2023 02:51:02 UTC
  
linux-esx-hmacgen-4.19.297-1.ph3.x86_64.rpm | size : 52K , sha256 : efe87cc1584c761e226f3019daede69e11ae43f8cfc41eb1442497148690038e , build time : Thu, 09 Nov 2023 02:51:02 UTC
  
linux-aws-4.19.297-1.ph3.x86_64.rpm | size : 17M , sha256 : 8522725e0d70a9d3fdeaa62be5cf9641052b76391f9c3d22a5dcfc727d84780e , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-aws-devel-4.19.297-1.ph3.x86_64.rpm | size : 13M , sha256 : 2548a26194df81b7d7691fde1fa92fa88095f7bbc2a395a05294203aac59beab , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-aws-docs-4.19.297-1.ph3.x86_64.rpm | size : 8.2M , sha256 : df64a73487efe66eba1e662268ca542b490d5351044856adce2000c6da4b08cb , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-aws-drivers-gpu-4.19.297-1.ph3.x86_64.rpm | size : 1.6M , sha256 : e78f92cc11e35ba1a50eb12cfd52023d05fbb0d36e9937d4c987eb6b8e3eb43c , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-aws-hmacgen-4.19.297-1.ph3.x86_64.rpm | size : 32K , sha256 : 969c76ab91d87b664c37b872ada0949d0537a887e00fac6f5a45862f5f86b87f , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-aws-oprofile-4.19.297-1.ph3.x86_64.rpm | size : 48K , sha256 : 057e16286fc1c873c111636056658ba928fa3b907e1e164e5bbf19b29874cc8c , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-aws-sound-4.19.297-1.ph3.x86_64.rpm | size : 260K , sha256 : ee00e33294b45155d9ab4cf6d16572563b86bed550ceb35907a702dbfa8797f1 , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-4.19.297-1.ph3.x86_64.rpm | size : 23M , sha256 : e3694caea2ece64255c0b49dc798186fef6f4b42778a3eb4ca4a7499c0cdff2e , build time : Thu, 09 Nov 2023 03:35:18 UTC
  
linux-api-headers-4.19.297-1.ph3.noarch.rpm | size : 1.4M , sha256 : f7eac806c58196d61fac218056be2464d1fa1f04bf6e72968a69ade5f33c529c , build time : Thu, 09 Nov 2023 02:18:17 UTC
  
linux-aws-4.19.297-1.ph3.x86_64.rpm | size : 17M , sha256 : 8522725e0d70a9d3fdeaa62be5cf9641052b76391f9c3d22a5dcfc727d84780e , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-aws-devel-4.19.297-1.ph3.x86_64.rpm | size : 13M , sha256 : 2548a26194df81b7d7691fde1fa92fa88095f7bbc2a395a05294203aac59beab , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-aws-docs-4.19.297-1.ph3.x86_64.rpm | size : 8.2M , sha256 : df64a73487efe66eba1e662268ca542b490d5351044856adce2000c6da4b08cb , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-aws-drivers-gpu-4.19.297-1.ph3.x86_64.rpm | size : 1.6M , sha256 : e78f92cc11e35ba1a50eb12cfd52023d05fbb0d36e9937d4c987eb6b8e3eb43c , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-aws-hmacgen-4.19.297-1.ph3.x86_64.rpm | size : 32K , sha256 : 969c76ab91d87b664c37b872ada0949d0537a887e00fac6f5a45862f5f86b87f , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-aws-oprofile-4.19.297-1.ph3.x86_64.rpm | size : 48K , sha256 : 057e16286fc1c873c111636056658ba928fa3b907e1e164e5bbf19b29874cc8c , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-aws-sound-4.19.297-1.ph3.x86_64.rpm | size : 260K , sha256 : ee00e33294b45155d9ab4cf6d16572563b86bed550ceb35907a702dbfa8797f1 , build time : Thu, 09 Nov 2023 02:52:14 UTC
  
linux-devel-4.19.297-1.ph3.x86_64.rpm | size : 13M , sha256 : b0f642e08b77690e1444b52219d989cb5d963164c52c91b2832ee77f438d81ac , build time : Thu, 09 Nov 2023 02:55:57 UTC
  
linux-docs-4.19.297-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 4fc51768afdc174286f3f25ab0cdb3d3d317a1030c5282b2323702613a3853ff , build time : Thu, 09 Nov 2023 02:55:57 UTC
  
linux-drivers-gpu-4.19.297-1.ph3.x86_64.rpm | size : 1.6M , sha256 : dd5e3c795bbdca021e3641eb5a983dafe809e6a75d438962aea5738bda6dc863 , build time : Thu, 09 Nov 2023 02:55:57 UTC
  
linux-drivers-intel-sgx-4.19.297-1.ph3.x86_64.rpm | size : 64K , sha256 : 751985e7e034e5b08417b8f3c9bf8b2abfdb176bf9e8aa10a44dfb2babc42e79 , build time : Thu, 09 Nov 2023 02:55:57 UTC
  
linux-drivers-sound-4.19.297-1.ph3.x86_64.rpm | size : 572K , sha256 : 87d213f1f6ef43041978a5f4c0b5a7978979901ffe80d87964e5fa1753af3edd , build time : Thu, 09 Nov 2023 02:55:57 UTC
  
linux-esx-4.19.297-1.ph3.x86_64.rpm | size : 12M , sha256 : be2254d3db8c04bf72951d4e24abde7d9aa74c8fd66d20e61e272a369a810aff , build time : Thu, 09 Nov 2023 03:36:14 UTC
  
linux-esx-devel-4.19.297-1.ph3.x86_64.rpm | size : 13M , sha256 : 6adc0b295e962025d5c0286a588fbc2c9a471450e7c5290dc1d520e42061a5fd , build time : Thu, 09 Nov 2023 02:51:02 UTC
  
linux-esx-docs-4.19.297-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 96272f158d687fac7227cc1df335632733030b83a9eb38d4c29133be10dbf9f2 , build time : Thu, 09 Nov 2023 02:51:02 UTC
  
linux-esx-hmacgen-4.19.297-1.ph3.x86_64.rpm | size : 52K , sha256 : efe87cc1584c761e226f3019daede69e11ae43f8cfc41eb1442497148690038e , build time : Thu, 09 Nov 2023 02:51:02 UTC
  
linux-hmacgen-4.19.297-1.ph3.x86_64.rpm | size : 52K , sha256 : 388ecbb32369684aa768ce167d253617dbd9ff5eb8bd0828d13b056de6e1655a , build time : Thu, 09 Nov 2023 02:55:57 UTC
  
linux-oprofile-4.19.297-1.ph3.x86_64.rpm | size : 68K , sha256 : 5d5a8d6b5a223275ae124ec5e9d1ffcdbb0495d4807ee07f113e6898df413232 , build time : Thu, 09 Nov 2023 02:55:57 UTC
  
linux-python3-perf-4.19.297-1.ph3.x86_64.rpm | size : 172K , sha256 : 7b419dc5520513063ae5b6d1179801f9b1e47513f445486079e9b61f6a4a873b , build time : Thu, 09 Nov 2023 02:55:57 UTC
  
linux-rt-4.19.297-1.ph3.x86_64.rpm | size : 21M , sha256 : 0ccf7de93c96f75027ba35d3a3cd59b3c6c9eefbea7cc3df2e4c2338035c05f5 , build time : Thu, 09 Nov 2023 03:36:20 UTC
  
linux-rt-devel-4.19.297-1.ph3.x86_64.rpm | size : 13M , sha256 : 6f71afac9afdb143aa33d35f0e575fdf65162d0e7b296c44a817e4e8791646ff , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-docs-4.19.297-1.ph3.x86_64.rpm | size : 8.2M , sha256 : beda93d13f85e2767486bf4acde438e4af709c86bb23d39c155df7ce882ef66b , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.297-1.ph3.x86_64.rpm | size : 220K , sha256 : 1909e5ec11d18976acbdef29802d76bddf23e8ed7aeb65fad1e9a108f91d2c03 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.297-1.ph3.x86_64.rpm | size : 220K , sha256 : bd3589c221eae7e2ef567b5bfe6395f3882330ea4c76a690f34709be28f5e0e6 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.297-1.ph3.x86_64.rpm | size : 224K , sha256 : 2b17c64ced3e7af6ef2dd12a6a2b3dac8f12469ed258dcf58267a92204005919 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.297-1.ph3.x86_64.rpm | size : 228K , sha256 : 5a0960d2280d7e99b36f945ca68f5eb3b5d99913694b4500b64059a383896aaa , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.297-1.ph3.x86_64.rpm | size : 80K , sha256 : b284bc8399297bb09e02f8d9223f7e8a420875c5e8f13dd0dab72700a003c33f , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.297-1.ph3.x86_64.rpm | size : 92K , sha256 : 470f6684aed0d72c86962a62ca02c481f641227e0c677f8bdeb44c8e05d656b0 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.297-1.ph3.x86_64.rpm | size : 92K , sha256 : c45c2ca0fec71f4b285822de680a931afe83151c7c62980ca4ccc2de92e898e2 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.297-1.ph3.x86_64.rpm | size : 100K , sha256 : 15a699e97577780eee91cd0175d4cf821aa8aed44a7cb15e70ec177ee8414032 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.297-1.ph3.x86_64.rpm | size : 104K , sha256 : 8d8419df076eddad7c4cf7cee3786e4918a4d85c30f0cd91d7394ff8f4b66402 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.297-1.ph3.x86_64.rpm | size : 420K , sha256 : 6b8cddc96c3e4721c009a555da86813fef9b0e2ba9c05a63dafa1fbd37d04870 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.297-1.ph3.x86_64.rpm | size : 428K , sha256 : f05bb73c6aecdca652483ae8a55e238454f8e9045b2a50039dea574702bbcf74 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.297-1.ph3.x86_64.rpm | size : 344K , sha256 : 6a505bd79adae30d777cb18dc29c484c0657c13fe1ca97cca2a99467ba50c541 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.297-1.ph3.x86_64.rpm | size : 372K , sha256 : 0d9bd2571b196ede0f108eefd220ac43b8e2016d8ab6606e38d25bc87ef05968 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.297-1.ph3.x86_64.rpm | size : 376K , sha256 : 1d69a3b97ec40ed7e2f43e214e0735310c0d687edac74e3fc1f2cc728bcece46 , build time : Thu, 09 Nov 2023 02:56:27 UTC
  
linux-secure-4.19.297-1.ph3.x86_64.rpm | size : 24M , sha256 : b75fc8fdfc4c54ac2d7690ba63a5c6f57235c04c3872af5aa4d841685fa526bd , build time : Thu, 09 Nov 2023 03:35:18 UTC
  
linux-secure-devel-4.19.297-1.ph3.x86_64.rpm | size : 13M , sha256 : c0d54067554108bfa7b7a2832d96a93d5321945ff2fdda667225b2bd9ae05efc , build time : Thu, 09 Nov 2023 02:52:41 UTC
  
linux-secure-docs-4.19.297-1.ph3.x86_64.rpm | size : 8.2M , sha256 : a38b0c3ffed803b9618999edf2ee95e8edb9b23500264aed6890a2732fd9464d , build time : Thu, 09 Nov 2023 02:52:41 UTC
  
linux-secure-hmacgen-4.19.297-1.ph3.x86_64.rpm | size : 40K , sha256 : 12cfd1a4fe1c4517aceb86162ff29e48fb70b3a95daccb6faffcdfd469b672e9 , build time : Thu, 09 Nov 2023 02:52:41 UTC
  
linux-secure-lkcm-4.19.297-1.ph3.x86_64.rpm | size : 40K , sha256 : 42d84403442a9d95946dca5684ff4247b72d7dbecba1ab5587612539b40b8232 , build time : Thu, 09 Nov 2023 02:52:41 UTC
  
linux-tools-4.19.297-1.ph3.x86_64.rpm | size : 9.8M , sha256 : 47096669bd9cbdd21e7c1e801f5f7fc9608a02a2ab0a7c777a0659d3dfc85854 , build time : Thu, 09 Nov 2023 02:55:57 UTC
