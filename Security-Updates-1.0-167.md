# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-1.0-0167    
Type : Security   
Severity : {'Critical', 'Low', 'Important'}    
Issued on : 2018-07-27   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'vim', 'ntp', 'openjdk', 'libmspack', 'blktrace', 'systemd', 'perl'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
perl - ['[CVE-2018-6797](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6797)', '[CVE-2018-6913](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6913)']    
openjdk - ['[CVE-2018-2938](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2938)']    
ntp - ['[CVE-2018-7183](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7183)']    
### Important    
perl - ['[CVE-2018-6798](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6798)']    
openjdk - ['[CVE-2018-2941](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2941)', '[CVE-2018-2942](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2942)', '[CVE-2018-2964](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2964)']    
ntp - ['[CVE-2018-7182](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7182)', '[CVE-2018-7184](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7184)', '[CVE-2018-7185](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7185)']    
### Low   
vim - ['[CVE-2017-1000382](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000382)']   
openjdk - ['[CVE-2018-2972](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2972)', '[CVE-2018-2940](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2940)', '[CVE-2018-2973](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2973)']   
libmspack - ['[CVE-2017-11423](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-11423)']   
blktrace - ['[CVE-2018-10689](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10689)']   
systemd - ['[CVE-2018-1049](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1049)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
vim-extra-7.4-10.ph1.x86_64.rpm , sha256 : 6f6204be68a21006923e49307d650418c0822ed80ea01fc99ac2b7b5f5f3fc49 , size : 8.3M , date : 2018-07-27    
vim-7.4-10.ph1.x86_64.rpm , sha256 : 7d748df6c66f7eada7174ccb3467dc61388f9461d5ddea349aae8fb7f96ded6a , size : 1.1M , date : 2018-07-27    
ntp-4.2.8p11-1.ph1.x86_64.rpm , sha256 : 1a224301584407d9e2f90edb9c895522ea2463a7956472dae96c0880370841fd , size : 3.5M , date : 2018-07-27    
ntp-debuginfo-4.2.8p11-1.ph1.x86_64.rpm , sha256 : d0ccc7a4b0f9d658def8d0c8e51aa25d61c04d8e987d0b5d28528d9f10b80508 , size : 3.7M , date : 2018-07-27    
openjdk-sample-1.8.0.181-1.ph1.x86_64.rpm , sha256 : 3d8b0d86509b3b57a4df081cc74d5fcbac36f11fd296e9048c6f20244bca169e , size : 457K , date : 2018-07-27    
openjdk-doc-1.8.0.181-1.ph1.x86_64.rpm , sha256 : e33ca8fc1ca806b9f999bd11400358d0adfeac9b09e2eff9e275c4e98562622d , size : 2.4M , date : 2018-07-27    
openjdk-debuginfo-1.8.0.181-1.ph1.x86_64.rpm , sha256 : 792289b825788df42a7c02f77c5a591cd7ca1d049ac44ee01f09305135f0c878 , size : 2.3M , date : 2018-07-27    
openjdk-src-1.8.0.181-1.ph1.x86_64.rpm , sha256 : 1734677fad37f772ecc8cf1dd106b97551d87670756860d4274096beb0ee8fa6 , size : 22M , date : 2018-07-27    
openjdk-1.8.0.181-1.ph1.x86_64.rpm , sha256 : 29aa58b5156ada83cbb7e77cf701d80c9b18038a837f781d333f11926e90644b , size : 12M , date : 2018-07-27    
libmspack-0.5alpha-4.ph1.x86_64.rpm , sha256 : 783c46d0a52e459fcda716cf671e160d707099020cc294fd255b551aa4991b65 , size : 109K , date : 2018-07-27    
libmspack-debuginfo-0.5alpha-4.ph1.x86_64.rpm , sha256 : 6f4dee343bafda16ac063eaff4f9b46966913dbe0cb064b0885ffe7e247fb2ad , size : 172K , date : 2018-07-27    
blktrace-1.1.0-3.ph1.x86_64.rpm , sha256 : 8fd38267730a3fe0c4ead13ccf6460b92de416b1cb8350295bcc998249d97a02 , size : 185K , date : 2018-07-27    
blktrace-debuginfo-1.1.0-3.ph1.x86_64.rpm , sha256 : 60072edeac262c135e99d07e44d15753a65297529fa8cbc3eb7c36c9fc0168c8 , size : 451K , date : 2018-07-27    
systemd-debuginfo-228-47.ph1.x86_64.rpm , sha256 : 20d4baa29fbe034b1acea531a608d74351c89b49200c5bf3c0b0fd4c295b6250 , size : 66M , date : 2018-07-27    
systemd-228-47.ph1.x86_64.rpm , sha256 : d37edee3f79a057521fd3d95d14ff440726b12656d2d59187180ab40fe1ba32e , size : 13M , date : 2018-07-27    
perl-Object-Accessor-0.48-3.ph1.noarch.rpm , sha256 : f2a0c35a1f19747e96d9be6f1f9075a44c40390e46420d8c6247f65933892896 , size : 24K , date : 2018-07-27    
perl-Config-IniFiles-2.88-3.ph1.noarch.rpm , sha256 : df2b6dd2a5c0f0a940ccb0e1135057adb47187a4b734d446ec4087b2bed158a7 , size : 44K , date : 2018-07-27    
perl-Types-Serialiser-1.0-3.ph1.noarch.rpm , sha256 : 12cbdb360bd3ff2d4ea755ca21ddc5aae8e21ea61dbb18b9778dab2d44808797 , size : 17K , date : 2018-07-27    
perl-File-Which-1.21-3.ph1.noarch.rpm , sha256 : 364819c6899c938e0b81891392e97d6f40d3d95736cf025393b2e486b29206bf , size : 17K , date : 2018-07-27    
perl-YAML-1.15-3.ph1.noarch.rpm , sha256 : 40bcfbd806c92df95f4f5aca5167e5670886375dfcb2a316605b466df9a4313b , size : 65K , date : 2018-07-27    
perl-YAML-Tiny-1.69-3.ph1.noarch.rpm , sha256 : 2468320724e9841b5aa1e8d9dfd03d0b18106204b7543a71ad0c98b208ca677a , size : 29K , date : 2018-07-27    
perl-Module-Build-0.4216-3.ph1.noarch.rpm , sha256 : e6d0223b85b29265d91cacc6ff9df349601bf1f8cf92c60b48fa5e2706047894 , size : 283K , date : 2018-07-27    
perl-JSON-Any-1.39-3.ph1.noarch.rpm , sha256 : fbcfe5350913f6649a9ad1e3dad2b1fa5f413cccd9888b1ef9a3c03dd748142d , size : 19K , date : 2018-07-27    
perl-Exporter-Tiny-0.042-3.ph1.noarch.rpm , sha256 : c7f135f52d2d5c959d267c715a072bb70013ab077dd5ada7240f938163e1d5e4 , size : 28K , date : 2018-07-27    
perl-DBIx-Simple-1.35-3.ph1.noarch.rpm , sha256 : 7b6095a7c5bd6c795ac2e370bddc52089df59239ea70837f216db7982971e338 , size : 39K , date : 2018-07-27    
perl-Module-ScanDeps-1.18-3.ph1.noarch.rpm , sha256 : 4c848adbcb88d20db90faff4f2c03736b12f8b825fe1f4233aff7967bdaa2d36 , size : 36K , date : 2018-07-27    
perl-Module-Install-1.16-3.ph1.noarch.rpm , sha256 : d995245a778bee63a22056b6661de5079d5345db5674b5f50caba3905c6785ff , size : 153K , date : 2018-07-27    
perl-CGI-4.26-3.ph1.noarch.rpm , sha256 : 62f90c80259fb0bcf25c3a7aee3436f47e061a1d50b060f7731ccc60962387a7 , size : 230K , date : 2018-07-27    
perl-File-HomeDir-1.00-3.ph1.noarch.rpm , sha256 : 4702bdad40bf91603f1e8747bca17946c6b607c42756c61bb10d37e3e72320b7 , size : 45K , date : 2018-07-27    
perl-Net-SSLeay-1.72-3.ph1.x86_64.rpm , sha256 : 7cd0fa0230c048abdf6aac5f53514d3965a5a1a71322bc81e0af886bede94b82 , size : 320K , date : 2018-07-27    
perl-debuginfo-5.24.1-1.ph1.x86_64.rpm , sha256 : 00ccce4a310d43b6b993771ba2f114e8788c3fb5668adc4bb6065809bc63def1 , size : 256K , date : 2018-07-27    
perl-List-MoreUtils-debuginfo-0.413-3.ph1.x86_64.rpm , sha256 : 0765ae67d72bb0f470260bced79d736f3ea65df63c68af549a41729b51f58ca8 , size : 124K , date : 2018-07-27    
perl-JSON-XS-debuginfo-3.01-3.ph1.x86_64.rpm , sha256 : a57e52525fcbbb80c5cbf7e8f03c200ae6d2e2aecc5fa2bcf70e8c77e13e4c05 , size : 105K , date : 2018-07-27    
perl-common-sense-3.74-3.ph1.x86_64.rpm , sha256 : 5e89437a75a338b5bb8243d36e9f30e835b5d9ac0274e922a095a185a51071ab , size : 26K , date : 2018-07-27    
perl-DBI-debuginfo-1.634-3.ph1.x86_64.rpm , sha256 : 94b5cc0546d1daf738106cd11b5c25cb2856dd21609de7a4bdf8c4d320692c1b , size : 245K , date : 2018-07-27    
perl-libintl-1.24-3.ph1.x86_64.rpm , sha256 : 3a8836c00c8f8bc4fbb2ddbc4c8c9cd36e7739a80696ca425935575d289e8deb , size : 955K , date : 2018-07-27    
perl-IO-Socket-SSL-2.024-3.ph1.x86_64.rpm , sha256 : bab5b0a12efac48b3ef0f9d56acf0821fc408fbc251d57625d032a38c13b3d29 , size : 168K , date : 2018-07-27    
perl-JSON-XS-3.01-3.ph1.x86_64.rpm , sha256 : 9b58b17e5b86a7c0b4813b738abbb73e8054956382266e55c41d82c599e27016 , size : 89K , date : 2018-07-27    
perl-WWW-Curl-debuginfo-4.17-4.ph1.x86_64.rpm , sha256 : 3ed0bedc23ffd0c1467608fe1b03fa3a889296e6f5ef2a149161f133943bd39d , size : 11K , date : 2018-07-27    
perl-DBI-1.634-3.ph1.x86_64.rpm , sha256 : 2c0b02b257f8302e37f1a3b305b3b0d25db4b4824b39eec804a45c6549a22ebd , size : 764K , date : 2018-07-27    
perl-Crypt-SSLeay-0.72-2.ph1.x86_64.rpm , sha256 : 175902a501b755b7a3fb756930042567c3be549711180d5f72caccb1304a6200 , size : 52K , date : 2018-07-27    
perl-Path-Class-0.37-2.ph1.x86_64.rpm , sha256 : 326c83f87f885a9e7fcdf4b13e5bbfc904b1664f59534a724b5394960be59e9a , size : 47K , date : 2018-07-27    
perl-5.24.1-1.ph1.x86_64.rpm , sha256 : 288bff15684df9a46c6cd428e6cde3b0c08dc69e672812fa0a5a64913b639a57 , size : 18M , date : 2018-07-27    
perl-DBD-SQLite-debuginfo-1.50-6.ph1.x86_64.rpm , sha256 : 20fd9d48cfbc530c3646c5fa3642e4be3b0ab7faee6e95ef6120d15ab8a534a4 , size : 304K , date : 2018-07-27    
perl-libintl-debuginfo-1.24-3.ph1.x86_64.rpm , sha256 : 0ebd111762e8ab4c84893fe417fc8061431741b5e72f3fcd57f507adf5c383af , size : 45K , date : 2018-07-27    
perl-DBD-SQLite-1.50-6.ph1.x86_64.rpm , sha256 : dee9d7438d63a31c0a4bfb255341c89fbc44ccfb8e313ce1101a2d7ed6dc1e71 , size : 1.9M , date : 2018-07-27    
perl-List-MoreUtils-0.413-3.ph1.x86_64.rpm , sha256 : 166a50caa749a804be2ecb1efd0ef58a4200b5bfaa9b898b88192effc986a096 , size : 79K , date : 2018-07-27    
perl-Try-Tiny-0.28-2.ph1.x86_64.rpm , sha256 : bdae901e61a11008756f3c0ec4257c3573f907d306ab9e2187b7574e8061869e , size : 25K , date : 2018-07-27    
perl-Net-SSLeay-debuginfo-1.72-3.ph1.x86_64.rpm , sha256 : d43eb6766987147de7d4a95532c236b8ffdbfefcc82762ba7010e693dfaacedc , size : 424K , date : 2018-07-27    
perl-WWW-Curl-4.17-4.ph1.x86_64.rpm , sha256 : 0cc4ace464982df6e85654181ea92cd83a872895db4aefad1a22c17b78546aff , size : 58K , date : 2018-07-27    
