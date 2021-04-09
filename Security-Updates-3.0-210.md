# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0210    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-03-26   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-esx', 'containerd', 'libtiff', 'nxtgn-openssl', 'linux-secure', 'linux', 'linux-aws', 'wpa_supplicant', 'linux-rt'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-esx - ['[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', '[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)']    
containerd - ['[CVE-2021-21334](https://nvd.nist.gov/vuln/detail/CVE-2021-21334)']    
libtiff - ['[CVE-2020-35524](https://nvd.nist.gov/vuln/detail/CVE-2020-35524)', '[CVE-2020-35523](https://nvd.nist.gov/vuln/detail/CVE-2020-35523)']    
nxtgn-openssl - ['[CVE-2021-3450](https://nvd.nist.gov/vuln/detail/CVE-2021-3450)', '[CVE-2021-3449](https://nvd.nist.gov/vuln/detail/CVE-2021-3449)']    
linux-secure - ['[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', '[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)']    
linux - ['[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', '[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)']    
linux-aws - ['[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', '[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)']    
wpa_supplicant - ['[CVE-2021-27803](https://nvd.nist.gov/vuln/detail/CVE-2021-27803)']    
linux-rt - ['[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', '[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)']    
### Moderate    
linux-esx - ['[CVE-2020-27170](https://nvd.nist.gov/vuln/detail/CVE-2020-27170)', '[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)', '[CVE-2020-27171](https://nvd.nist.gov/vuln/detail/CVE-2020-27171)']   
linux-secure - ['[CVE-2020-27170](https://nvd.nist.gov/vuln/detail/CVE-2020-27170)', '[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)', '[CVE-2020-27171](https://nvd.nist.gov/vuln/detail/CVE-2020-27171)']   
linux - ['[CVE-2020-27170](https://nvd.nist.gov/vuln/detail/CVE-2020-27170)', '[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)', '[CVE-2020-27171](https://nvd.nist.gov/vuln/detail/CVE-2020-27171)']   
linux-aws - ['[CVE-2020-27170](https://nvd.nist.gov/vuln/detail/CVE-2020-27170)', '[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)', '[CVE-2020-27171](https://nvd.nist.gov/vuln/detail/CVE-2020-27171)']   
linux-rt - ['[CVE-2020-27170](https://nvd.nist.gov/vuln/detail/CVE-2020-27170)', '[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)', '[CVE-2020-27171](https://nvd.nist.gov/vuln/detail/CVE-2020-27171)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux-secure', 'linux', 'linux-aws', 'linux-rt'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.19.182-1.ph3.noarch.rpm , sha256 : 121b27503288bf66746667ba48a1f214eaee6476e104cbbc55922a5872affa06 , size : 1.4M , build_date : Thu, 25 Mar 2021 20:39:36 UTC    
containerd-1.3.10-1.ph3.x86_64.rpm , sha256 : 704ac380e5860a1e7bb50a704695ac3512aeda524e02aabc38d79c2a26be069e , size : 25M , build_date : Thu, 25 Mar 2021 20:41:12 UTC    
containerd-doc-1.3.10-1.ph3.x86_64.rpm , sha256 : 6361fc2dd04b578d7ad9426962c13e4130b248da521310c46de772b08d654d43 , size : 16K , build_date : Thu, 25 Mar 2021 20:41:12 UTC    
containerd-extras-1.3.10-1.ph3.x86_64.rpm , sha256 : 63d68924ced053998d51b547a3fda477550258a379876d488543163086360e11 , size : 14M , build_date : Thu, 25 Mar 2021 20:41:12 UTC    
libtiff-4.1.0-2.ph3.x86_64.rpm , sha256 : d14cbbcf5a627a7cc055e520df6dd91f25b5e900fa9fa3dfbd89e01ab239f7c9 , size : 462K , build_date : Thu, 25 Mar 2021 20:41:35 UTC    
libtiff-devel-4.1.0-2.ph3.x86_64.rpm , sha256 : 36ea398da6f19f53713b336d1519b61554803deaf2781357c0de8ef3c97af33f , size : 573K , build_date : Thu, 25 Mar 2021 20:41:35 UTC    
linux-4.19.182-1.ph3.x86_64.rpm , sha256 : 630d3a63548da7737edd74982fbc07c0999efd75a2b75b81e4edf7013fa91788 , size : 22M , build_date : Thu, 25 Mar 2021 22:31:47 UTC    
linux-aws-4.19.182-1.ph3.x86_64.rpm , sha256 : 3f091cc776b967cdb7aa22d76aaf2d76ec60e9f34a4a943a211f5a5d28dcb08e , size : 17M , build_date : Thu, 25 Mar 2021 21:18:11 UTC    
linux-aws-devel-4.19.182-1.ph3.x86_64.rpm , sha256 : 344601d2e3fffb0d36851746a8538a456241806e371c4578c1589d628bb61455 , size : 16M , build_date : Thu, 25 Mar 2021 21:18:11 UTC    
linux-aws-docs-4.19.182-1.ph3.x86_64.rpm , sha256 : cd786bf9855bc0c8ff22e7f10c6ab9e17ed05cfb95deaee153fe616bd021df4e , size : 8.2M , build_date : Thu, 25 Mar 2021 21:18:11 UTC    
linux-aws-drivers-gpu-4.19.182-1.ph3.x86_64.rpm , sha256 : dd810e9059194d6037d0c11f2087ccdbb9ef8e55d44838190753d0350501c33b , size : 1.5M , build_date : Thu, 25 Mar 2021 21:18:11 UTC    
linux-aws-hmacgen-4.19.182-1.ph3.x86_64.rpm , sha256 : ec54cd15369b5d65fc2559d651a3960efdf7ef0c166849e14567b3f726eb2d9a , size : 21K , build_date : Thu, 25 Mar 2021 21:18:11 UTC    
linux-aws-oprofile-4.19.182-1.ph3.x86_64.rpm , sha256 : 0b44a08cad2b68a36b8a1a90615438020216feb8b866f6a33a15c7f9f9d09b79 , size : 36K , build_date : Thu, 25 Mar 2021 21:18:11 UTC    
linux-aws-sound-4.19.182-1.ph3.x86_64.rpm , sha256 : ef64fc29eaf959dec607391b701af12a3daee6434964dfb227e73409af7b4073 , size : 244K , build_date : Thu, 25 Mar 2021 21:18:11 UTC    
linux-devel-4.19.182-1.ph3.x86_64.rpm , sha256 : af7c6834632269fa8f6711ff9bf0b3b8043881fe9ae6af647e2463c025969737 , size : 13M , build_date : Thu, 25 Mar 2021 21:24:07 UTC    
linux-docs-4.19.182-1.ph3.x86_64.rpm , sha256 : 5bda99705403ecfe1260b84d5ca6bd3f8678655d1ee3c032a81c9aa6b3bec0ee , size : 8.3M , build_date : Thu, 25 Mar 2021 21:24:07 UTC    
linux-drivers-gpu-4.19.182-1.ph3.x86_64.rpm , sha256 : 8ae1014400f81346c9cd4144c021a6d4e7d014466110bcd541b3a63da8aedc12 , size : 1.5M , build_date : Thu, 25 Mar 2021 21:24:07 UTC    
linux-drivers-intel-sgx-4.19.182-1.ph3.x86_64.rpm , sha256 : 0667095f4109b6d7afffa436b404ea91c8840c80653941870bafeb093859f10e , size : 49K , build_date : Thu, 25 Mar 2021 21:24:07 UTC    
linux-drivers-sound-4.19.182-1.ph3.x86_64.rpm , sha256 : 512b0e043bb45807907c5f202fe4858785135192da11e0615d1f65c6f78b533e , size : 542K , build_date : Thu, 25 Mar 2021 21:24:07 UTC    
linux-esx-4.19.182-1.ph3.x86_64.rpm , sha256 : 941d65fd0d2cf22cfbe9eee85f4f7f47fce36d2f17aba2a21039bd56d47d8022 , size : 11M , build_date : Thu, 25 Mar 2021 22:34:30 UTC    
linux-esx-devel-4.19.182-1.ph3.x86_64.rpm , sha256 : e573864638fd7ad63955ad3baeb68e53c320283a1067af426557997c3dbe2b22 , size : 12M , build_date : Thu, 25 Mar 2021 21:14:20 UTC    
linux-esx-docs-4.19.182-1.ph3.x86_64.rpm , sha256 : 9e7206102931c64e3307051286d109e4abc41cb081ad2e4a8aaccc847e080955 , size : 8.2M , build_date : Thu, 25 Mar 2021 21:14:20 UTC    
linux-esx-hmacgen-4.19.182-1.ph3.x86_64.rpm , sha256 : 8296096f220343ff1762dac18750cf58026c51d98d73e54562f267134e14f3a3 , size : 37K , build_date : Thu, 25 Mar 2021 21:14:20 UTC    
linux-hmacgen-4.19.182-1.ph3.x86_64.rpm , sha256 : 4400b54272fb212a5852f31dfbad4977f8fa9465dc7daaa1f8c8971414b67fc0 , size : 39K , build_date : Thu, 25 Mar 2021 21:24:07 UTC    
linux-oprofile-4.19.182-1.ph3.x86_64.rpm , sha256 : bc66989ecf1962bac127d58d3e4a810c33806ad1fe2f77aeaabdd6d8eea27802 , size : 54K , build_date : Thu, 25 Mar 2021 21:24:07 UTC    
linux-python3-perf-4.19.182-1.ph3.x86_64.rpm , sha256 : f4640dab5b92c397c5f52ce3f9beb6baa9b86252f075196d642a9c9d0a69dac9 , size : 161K , build_date : Thu, 25 Mar 2021 21:24:07 UTC    
linux-rt-4.19.182-1.ph3.x86_64.rpm , sha256 : 3610e2134d410c66b1a964407f3b565a2f3da77dc7fe60d75f6c6d279c0cf93d , size : 21M , build_date : Thu, 25 Mar 2021 22:33:57 UTC    
linux-rt-devel-4.19.182-1.ph3.x86_64.rpm , sha256 : 047eb18f613208a63cead4fdf06d529ca30d0fe2bd9e45df025245ef2ea2c100 , size : 13M , build_date : Thu, 25 Mar 2021 21:19:03 UTC    
linux-rt-docs-4.19.182-1.ph3.x86_64.rpm , sha256 : f8c007bae7076e7fd6541aff297746e54a7b6d4d5fc51adb2e7f651a9e91eee0 , size : 8.2M , build_date : Thu, 25 Mar 2021 21:19:03 UTC    
linux-secure-4.19.182-1.ph3.x86_64.rpm , sha256 : 700193c05fc276c119033857b301af2777768ae32b16cf5b3db65c8b22b012b0 , size : 23M , build_date : Thu, 25 Mar 2021 22:31:38 UTC    
linux-secure-devel-4.19.182-1.ph3.x86_64.rpm , sha256 : 1d5183e54fcb2164be5c5f97964ff96a5f32495bcacfdc547d1960eefdea6da9 , size : 13M , build_date : Thu, 25 Mar 2021 21:17:34 UTC    
linux-secure-docs-4.19.182-1.ph3.x86_64.rpm , sha256 : 2a79642572a6d4debf62da990f4e215188ec20865f7672f383d70c89bcd94f93 , size : 8.2M , build_date : Thu, 25 Mar 2021 21:17:34 UTC    
linux-secure-hmacgen-4.19.182-1.ph3.x86_64.rpm , sha256 : bac0148b7a65d5fa7980f6a3272e18e56dd8f20ce56bdd77e634c8407c225fd0 , size : 28K , build_date : Thu, 25 Mar 2021 21:17:34 UTC    
linux-secure-lkcm-4.19.182-1.ph3.x86_64.rpm , sha256 : 67f4deb3885cedb908b53a922c5c8b1525fb7d5679db482d154729f511921e6c , size : 30K , build_date : Thu, 25 Mar 2021 21:17:34 UTC    
linux-tools-4.19.182-1.ph3.x86_64.rpm , sha256 : 5e1dd111412277e9d96170e6afe86fee86e265515f056d053fa132ffb2f86c94 , size : 9.8M , build_date : Thu, 25 Mar 2021 21:24:07 UTC    
nxtgn-openssl-1.1.1j-2.ph3.x86_64.rpm , sha256 : d64406c889d4021672e117749847ab06dfba550b4abf91e76b97cc9aff3741b7 , size : 1.9M , build_date : Thu, 25 Mar 2021 21:08:49 UTC    
nxtgn-openssl-c_rehash-1.1.1j-2.ph3.x86_64.rpm , sha256 : 91488f267d92ced3d096b0e96670dd1fd243764e844a273cad52280d1ac76a79 , size : 13K , build_date : Thu, 25 Mar 2021 21:08:49 UTC    
nxtgn-openssl-devel-1.1.1j-2.ph3.x86_64.rpm , sha256 : f300529c79ec887745e3cfd962f6050dbbdcc6ab036d155760d0ed30df536465 , size : 2.1M , build_date : Thu, 25 Mar 2021 21:08:49 UTC    
nxtgn-openssl-perl-1.1.1j-2.ph3.x86_64.rpm , sha256 : 7d80dbd18669e9ae93ad86a766887ac980323dba297594dde01c4db2c6df31db , size : 15K , build_date : Thu, 25 Mar 2021 21:08:49 UTC    
wpa_supplicant-2.7-6.ph3.x86_64.rpm , sha256 : a37b6a8a002d84edbdb96bdbf84655c2a1302e5a1668e70877140e6f9481a3f9 , size : 480K , build_date : Thu, 25 Mar 2021 20:43:42 UTC    
