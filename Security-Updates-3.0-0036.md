# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0036    
Type : Security   
Severity : {'Moderate', 'Important', 'Critical', 'Low'}    
Issued on : 2019-10-23   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'systemd', 'linux', 'linux-esx', 'libgcrypt', 'git', 'u-boot', 'linux-secure', 'lua', 'python3', 'linux-aws', 'dbus', 'etcd', 'polkit', 'gdb', 'sysstat', 'sqlite', 'rsyslog', 'oniguruma'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
linux - ['[CVE-2019-17133](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17133)', '[CVE-2019-16746](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16746)']    
linux-esx - ['[CVE-2019-17133](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17133)', '[CVE-2019-16746](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16746)']    
git - ['[CVE-2018-17456](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-17456)', '[CVE-2018-19486](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19486)']    
u-boot - ['[CVE-2019-14203](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14203)', '[CVE-2019-14195](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14195)', '[CVE-2019-14198](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14198)', '[CVE-2019-14196](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14196)', '[CVE-2019-14199](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14199)', '[CVE-2019-14201](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14201)', '[CVE-2019-14193](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14193)', '[CVE-2019-14194](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14194)', '[CVE-2019-14200](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14200)', '[CVE-2019-14192](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14192)', '[CVE-2019-14204](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14204)', '[CVE-2019-14197](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14197)', '[CVE-2019-14202](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14202)']    
linux-secure - ['[CVE-2019-17133](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17133)', '[CVE-2019-16746](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16746)']    
linux-aws - ['[CVE-2019-17133](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17133)', '[CVE-2019-16746](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16746)']    
rsyslog - ['[CVE-2019-17042](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17042)', '[CVE-2019-17041](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17041)']    
### Important    
lua - ['[CVE-2019-6706](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6706)']    
dbus - ['[CVE-2019-12749](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12749)']    
etcd - ['[CVE-2018-16886](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16886)']    
polkit - ['[CVE-2018-1116](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1116)']    
gdb - ['[CVE-2019-1010180](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1010180)']    
sqlite - ['[CVE-2019-16168](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16168)']    
oniguruma - ['[CVE-2019-16163](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16163)', '[CVE-2019-13225](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13225)']    
### Moderate    
systemd - ['[CVE-2019-15718](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15718)']   
python3 - ['[CVE-2019-16935](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16935)']   
sysstat - ['[CVE-2019-16167](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16167)']   
libgcrypt - ['[CVE-2019-12904](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12904)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['systemd', 'linux', 'linux-esx', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
systemd-lang-239-14.ph3.x86_64.rpm , sha256 : 7cbb41d6478c9e7314fc3c89a30a784012605d03667610abcf64bd244f51f1e2 , size : 95K , build_date : Tue, 22 Oct 2019 23:58:28 UTC    
systemd-devel-239-14.ph3.x86_64.rpm , sha256 : 4673c36eae63a9975e5074e6d43ef59c08cd0f4ffe7e9555f2208e439cc02e0b , size : 293K , build_date : Tue, 22 Oct 2019 23:58:28 UTC    
systemd-debuginfo-239-14.ph3.x86_64.rpm , sha256 : ff9615ce08855940cafbc056563491eeeb2e9a8d13b73c8e66b7df660382bf39 , size : 613K , build_date : Tue, 22 Oct 2019 23:58:28 UTC    
systemd-239-14.ph3.x86_64.rpm , sha256 : 58f46b8634d72807027b0e5b6298b11681bcfa176aae6b0866da09906f657a31 , size : 6.4M , build_date : Tue, 22 Oct 2019 23:58:28 UTC    
systemd-devel-239-14.ph3.aarch64.rpm , sha256 : 701f5b37cc23d4be55091e0ea9c04c7b8cdac58c151d2d9abd0a77ec6f4384a6 , size : 293K , build_date : Wed, 23 Oct 2019 00:39:51 UTC    
systemd-debuginfo-239-14.ph3.aarch64.rpm , sha256 : c7e26b36f97239724a4dc86ab1390b194d5f5a1960d95b4548523de439239da5 , size : 715K , build_date : Wed, 23 Oct 2019 00:39:51 UTC    
systemd-lang-239-14.ph3.aarch64.rpm , sha256 : ec27261b93faaa85f45cea417ff6b58286fb3fc5a2dc2fb48ff5235c0cd441d4 , size : 95K , build_date : Wed, 23 Oct 2019 00:39:51 UTC    
systemd-239-14.ph3.aarch64.rpm , sha256 : 1d3f00e6e06298a17cc245a1d453844c257b563b4851484d2be13975fa1a29cc , size : 5.9M , build_date : Wed, 23 Oct 2019 00:39:51 UTC    
linux-api-headers-4.19.79-1.ph3.noarch.rpm , sha256 : 9770f6192ed2b962f2a30dd09378fe1057f5dca0a70a7fd1ddf793b8a9096566 , size : 1.4M , build_date : Tue, 22 Oct 2019 23:38:13 UTC    
linux-debuginfo-4.19.79-1.ph3.x86_64.rpm , sha256 : a3e0b67fc3d3308d3607e303af3e1897b605f8284faa6848e4ad88a733e79afc , size : 556M , build_date : Wed, 23 Oct 2019 00:32:59 UTC    
linux-4.19.79-1.ph3.x86_64.rpm , sha256 : 9a05a8fbcb589fdf901697dabc8222e9e0804b02d7e9f60e1bfa7384d1618a87 , size : 21M , build_date : Wed, 23 Oct 2019 23:40:28 UTC    
linux-oprofile-4.19.79-1.ph3.x86_64.rpm , sha256 : 47cc6610f92066c7c72e02bf83a5b9328efb27b191e90f0bb729a8232cbbadf0 , size : 46K , build_date : Wed, 23 Oct 2019 00:32:59 UTC    
linux-aws-debuginfo-4.19.79-1.ph3.x86_64.rpm , sha256 : f375cb10ce686fb4c8e2d0c784ad014421fcc8d9f44f75938971aab906fe5b2e , size : 467M , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-docs-4.19.79-1.ph3.x86_64.rpm , sha256 : 0a0be3abb23a9f67c3200dad0309742233370d1d0d00f94ac94ffaafdcbee71d , size : 8.2M , build_date : Wed, 23 Oct 2019 00:32:59 UTC    
linux-esx-4.19.79-1.ph3.x86_64.rpm , sha256 : ba823f147ce04af173e60b21451666911ab264a37dc7440d96a89d9ad876be42 , size : 9.7M , build_date : Wed, 23 Oct 2019 23:40:37 UTC    
linux-aws-docs-4.19.79-1.ph3.x86_64.rpm , sha256 : 30342074d53d71d6b741c5d965498fbf23adf5b568381a3d69a78d68378b1cca , size : 8.2M , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-secure-devel-4.19.79-1.ph3.x86_64.rpm , sha256 : 86dcab7e3db03c30f255d6e7a89525b33f8caa6a4ece56506e6c2aa292c32723 , size : 13M , build_date : Wed, 23 Oct 2019 00:26:19 UTC    
linux-secure-lkcm-4.19.79-1.ph3.x86_64.rpm , sha256 : e9cf81f055a0a8ad27ff146fd23f83ca6ab8f85314f1fdede6fc94341c5b73ff , size : 24K , build_date : Wed, 23 Oct 2019 00:26:19 UTC    
linux-devel-4.19.79-1.ph3.x86_64.rpm , sha256 : 045c8b0bb1251e68de56c1597db8fb0e8da486ad0e6cfaf04a1395e9c9d7d2be , size : 13M , build_date : Wed, 23 Oct 2019 00:32:59 UTC    
linux-drivers-gpu-4.19.79-1.ph3.x86_64.rpm , sha256 : 23bd9f78397ee18b6808a708e56e9712defc8e36cd8b92a1713c92d6c2f3d994 , size : 1.5M , build_date : Wed, 23 Oct 2019 00:32:59 UTC    
linux-tools-4.19.79-1.ph3.x86_64.rpm , sha256 : 05dbe075c21b778d71bd85623270dcd352fc7d257d291fac12c4de442d243abd , size : 9.7M , build_date : Wed, 23 Oct 2019 00:32:59 UTC    
linux-aws-sound-4.19.79-1.ph3.x86_64.rpm , sha256 : f9402748144a8c6d116c1a88fd083c52308277ff3d6a9fd0fb22ccecf43890c2 , size : 238K , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-esx-devel-4.19.79-1.ph3.x86_64.rpm , sha256 : 166dceea0d2df26a246d8bc5ec5769ae347d7e556be29ae23fae37ffa266a6b9 , size : 12M , build_date : Wed, 23 Oct 2019 00:25:55 UTC    
linux-esx-docs-4.19.79-1.ph3.x86_64.rpm , sha256 : e27dc0d529d7d6fa488cc2c99e735db0f814c1ebbb82d80ecdb0db20936e95cd , size : 8.2M , build_date : Wed, 23 Oct 2019 00:25:55 UTC    
linux-drivers-sound-4.19.79-1.ph3.x86_64.rpm , sha256 : fbcb7bebb2b9904bec78dcc7ee401c309f150e163edf9dad3fc30b1e001a3d15 , size : 531K , build_date : Wed, 23 Oct 2019 00:32:59 UTC    
linux-aws-devel-4.19.79-1.ph3.x86_64.rpm , sha256 : debde07c2d92693c4bb92941f3097b24fcff085684751c2d17fef9672614a9ed , size : 16M , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-aws-drivers-gpu-4.19.79-1.ph3.x86_64.rpm , sha256 : e85876b42cb05c4370464a820318c190979ac9b9ccae47759c6876738d43e248 , size : 1.5M , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-aws-4.19.79-1.ph3.x86_64.rpm , sha256 : d64b2fd6eeaedab05e5876a8764aad056bb6fba3cc81c301cc5449b9f2d54715 , size : 17M , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-aws-oprofile-4.19.79-1.ph3.x86_64.rpm , sha256 : c03c6c8b8c92d7d7f1016a4c5a74274cfbbbc4374ae004b3707eac74eed43c8e , size : 31K , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-esx-debuginfo-4.19.79-1.ph3.x86_64.rpm , sha256 : 4ac2c099919ff843ce450f700848e14ef8e9ee223e05623d42927f548d88b0c5 , size : 247M , build_date : Wed, 23 Oct 2019 00:25:55 UTC    
linux-secure-4.19.79-1.ph3.x86_64.rpm , sha256 : f1968755412f59dcab74d143204c8153e53961567e8407aa09e3d5109dcbe9b0 , size : 23M , build_date : Wed, 23 Oct 2019 23:40:45 UTC    
linux-secure-debuginfo-4.19.79-1.ph3.x86_64.rpm , sha256 : 2f5ec602e267524a0d2a500db047fa6c2b125c524de5f37a8b1a4bf6e4b29635 , size : 204M , build_date : Wed, 23 Oct 2019 00:26:19 UTC    
linux-secure-docs-4.19.79-1.ph3.x86_64.rpm , sha256 : fa6b47081bd10e334d81fc1206ada911fd80e26b4ce1b90da51d35f9e8b6696e , size : 8.2M , build_date : Wed, 23 Oct 2019 00:26:19 UTC    
linux-api-headers-4.19.79-1.ph3.noarch.rpm , sha256 : e5028a670a8edfc55c24de6c7e17370718e39b4b2a498f41c6af0d3243aa804f , size : 1.3M , build_date : Wed, 23 Oct 2019 00:12:43 UTC    
linux-docs-4.19.79-1.ph3.aarch64.rpm , sha256 : c9eb1acaf78ef75850f80bc3b67c10e686ce92e16ba3606559238fd294394c9b , size : 8.2M , build_date : Wed, 23 Oct 2019 01:06:36 UTC    
linux-debuginfo-4.19.79-1.ph3.aarch64.rpm , sha256 : 1f5d980fe5d15ee33d4d63a9ce895523b283f307bc058fc56517be5f424c1869 , size : 368M , build_date : Wed, 23 Oct 2019 01:06:36 UTC    
linux-devel-4.19.79-1.ph3.aarch64.rpm , sha256 : cc48477333c19d38f9e5ba15c8f19cc0797fd7e46b1e3c4df664cfcd000353a7 , size : 13M , build_date : Wed, 23 Oct 2019 01:06:36 UTC    
linux-drivers-gpu-4.19.79-1.ph3.aarch64.rpm , sha256 : e8aec3d3cb8a147be0ee308cde3c94951c2b5e92406a38ef2ccbe9f2017dae7d , size : 125K , build_date : Wed, 23 Oct 2019 01:06:36 UTC    
linux-dtb-rpi3-4.19.79-1.ph3.aarch64.rpm , sha256 : a1d31f47432c3e0288f25a866808817c6e6ee06ce4fd21fef2eaf0d2f0443a19 , size : 32K , build_date : Wed, 23 Oct 2019 01:06:36 UTC    
linux-dtb-ls1012afrwy-4.19.79-1.ph3.aarch64.rpm , sha256 : 788d7075a3ea13fd8238e4af1df49f54d40b59bd0b22bd471ce603ab95a66b83 , size : 32K , build_date : Wed, 23 Oct 2019 01:06:36 UTC    
linux-tools-4.19.79-1.ph3.aarch64.rpm , sha256 : 080299a6d4e2147f33a8f460a88d153e2bcb618d36355e46ce46c6e348d1632f , size : 9.5M , build_date : Wed, 23 Oct 2019 01:06:36 UTC    
linux-4.19.79-1.ph3.aarch64.rpm , sha256 : ea5ea4e2f42fa17bbd3130ba916d9ce8982bc66e7786da1889cfad637eb21210 , size : 22M , build_date : Wed, 23 Oct 2019 01:06:36 UTC    
linux-drivers-sound-4.19.79-1.ph3.aarch64.rpm , sha256 : 30b437d1a3cd1bd8ecacd27fd80c75f4dcf53ad1021d5726442cb4157bed0e45 , size : 362K , build_date : Wed, 23 Oct 2019 01:06:36 UTC    
linux-esx-4.19.79-1.ph3.x86_64.rpm , sha256 : ba823f147ce04af173e60b21451666911ab264a37dc7440d96a89d9ad876be42 , size : 9.7M , build_date : Wed, 23 Oct 2019 23:40:37 UTC    
linux-esx-devel-4.19.79-1.ph3.x86_64.rpm , sha256 : 166dceea0d2df26a246d8bc5ec5769ae347d7e556be29ae23fae37ffa266a6b9 , size : 12M , build_date : Wed, 23 Oct 2019 00:25:55 UTC    
linux-esx-docs-4.19.79-1.ph3.x86_64.rpm , sha256 : e27dc0d529d7d6fa488cc2c99e735db0f814c1ebbb82d80ecdb0db20936e95cd , size : 8.2M , build_date : Wed, 23 Oct 2019 00:25:55 UTC    
linux-esx-debuginfo-4.19.79-1.ph3.x86_64.rpm , sha256 : 4ac2c099919ff843ce450f700848e14ef8e9ee223e05623d42927f548d88b0c5 , size : 247M , build_date : Wed, 23 Oct 2019 00:25:55 UTC    
libgcrypt-devel-1.8.5-1.ph3.x86_64.rpm , sha256 : 43bae837ccb2a30f82ae9ba511035409010eca861a3dcc37104a2cbea69fc69a , size : 29K , build_date : Tue, 22 Oct 2019 23:52:58 UTC    
libgcrypt-1.8.5-1.ph3.x86_64.rpm , sha256 : 91d385e37a29b2e7c4f9d432ed1592cbfc7d333b01674a424878bb4525e07139 , size : 483K , build_date : Tue, 22 Oct 2019 23:52:58 UTC    
libgcrypt-debuginfo-1.8.5-1.ph3.x86_64.rpm , sha256 : 16610b9c81ead9b51de923bb3db1d2b8668ae51b7e79e803db5cbca4e95b1cf3 , size : 1.8M , build_date : Tue, 22 Oct 2019 23:52:58 UTC    
libgcrypt-devel-1.8.5-1.ph3.aarch64.rpm , sha256 : d980c7be1c6bb1fb470a8c259be88e684402ef10285dac891bad0dc1ec597e2b , size : 29K , build_date : Wed, 23 Oct 2019 00:37:28 UTC    
libgcrypt-debuginfo-1.8.5-1.ph3.aarch64.rpm , sha256 : fd2d4465e9c98485532f80a4aae1c6e45d888f8a2d934fbb23f50114aaace234 , size : 1.6M , build_date : Wed, 23 Oct 2019 00:37:28 UTC    
libgcrypt-1.8.5-1.ph3.aarch64.rpm , sha256 : c999382c999d6ad0cc7b3de943d0d4cdff56b6f0d392abc2d37f8e6d5d203a74 , size : 386K , build_date : Wed, 23 Oct 2019 00:37:28 UTC    
git-lang-2.23.0-1.ph3.x86_64.rpm , sha256 : f0e4d73062e114ec35c272fdeaa046b2526c781f2838003d8fc3f40c9d967c34 , size : 2.0M , build_date : Wed, 23 Oct 2019 00:02:12 UTC    
git-debuginfo-2.23.0-1.ph3.x86_64.rpm , sha256 : 04b4c446a00e38fcb0d51fdd011f7b3d4480c822b016df3a7a89c03eb23ef153 , size : 42M , build_date : Wed, 23 Oct 2019 00:02:12 UTC    
git-2.23.0-1.ph3.x86_64.rpm , sha256 : c1b81fe43379e2626b154e6cb43346b210e51f357b24e809b30a018cc6656f77 , size : 12M , build_date : Wed, 23 Oct 2019 00:02:12 UTC    
git-lang-2.23.0-1.ph3.aarch64.rpm , sha256 : 17ae08b9a1460c7bb38d0ce0858d14b27debc56737476553058c644fe3148f46 , size : 2.0M , build_date : Wed, 23 Oct 2019 00:42:06 UTC    
git-2.23.0-1.ph3.aarch64.rpm , sha256 : 01317b6db7d0326bec1dfb25e732d9a307c4189d2f594d9bc191d60c445f385d , size : 11M , build_date : Wed, 23 Oct 2019 00:42:06 UTC    
git-debuginfo-2.23.0-1.ph3.aarch64.rpm , sha256 : 396de61ec3cd70f0fbd54ce9b088ea2d596b68db407dd3fdd7ceb92aaf658813 , size : 43M , build_date : Wed, 23 Oct 2019 00:42:06 UTC    
u-boot-utils-2019.10-1.ph3.aarch64.rpm , sha256 : a9ce3f9c4506bbb488aa5d3b8e1fadac41c7506fd446399198cc4b09b53108ce , size : 24K , build_date : Wed, 23 Oct 2019 00:38:26 UTC    
u-boot-2019.10-1.ph3.aarch64.rpm , sha256 : af2fc79b9864e8d508cb49e65b67f277d3a776041a620862713d77f33359cfd3 , size : 248K , build_date : Wed, 23 Oct 2019 00:38:26 UTC    
linux-secure-devel-4.19.79-1.ph3.x86_64.rpm , sha256 : 86dcab7e3db03c30f255d6e7a89525b33f8caa6a4ece56506e6c2aa292c32723 , size : 13M , build_date : Wed, 23 Oct 2019 00:26:19 UTC    
linux-secure-lkcm-4.19.79-1.ph3.x86_64.rpm , sha256 : e9cf81f055a0a8ad27ff146fd23f83ca6ab8f85314f1fdede6fc94341c5b73ff , size : 24K , build_date : Wed, 23 Oct 2019 00:26:19 UTC    
linux-secure-4.19.79-1.ph3.x86_64.rpm , sha256 : f1968755412f59dcab74d143204c8153e53961567e8407aa09e3d5109dcbe9b0 , size : 23M , build_date : Wed, 23 Oct 2019 23:40:45 UTC    
linux-secure-debuginfo-4.19.79-1.ph3.x86_64.rpm , sha256 : 2f5ec602e267524a0d2a500db047fa6c2b125c524de5f37a8b1a4bf6e4b29635 , size : 204M , build_date : Wed, 23 Oct 2019 00:26:19 UTC    
linux-secure-docs-4.19.79-1.ph3.x86_64.rpm , sha256 : fa6b47081bd10e334d81fc1206ada911fd80e26b4ce1b90da51d35f9e8b6696e , size : 8.2M , build_date : Wed, 23 Oct 2019 00:26:19 UTC    
lua-devel-5.3.5-2.ph3.x86_64.rpm , sha256 : 0f0abc3776fa367c0eb3c69322379c5ff69f2bb177288d2f092d0f5c0b1bb323 , size : 21K , build_date : Tue, 22 Oct 2019 23:43:19 UTC    
lua-5.3.5-2.ph3.x86_64.rpm , sha256 : 0fd6af6b035d0db2f1cc741ec8d914d04ffb6ebfe2cbbbd2464c89e5e556f956 , size : 317K , build_date : Tue, 22 Oct 2019 23:43:19 UTC    
lua-debuginfo-5.3.5-2.ph3.x86_64.rpm , sha256 : 2e1352b5bd754af548570135ebb6a4d8d162f24fc9c301895b378ffa6e452554 , size : 36K , build_date : Tue, 22 Oct 2019 23:43:19 UTC    
lua-debuginfo-5.3.5-2.ph3.aarch64.rpm , sha256 : 57f2e9aee92460048b9508113127dcd20a301f39c5cdf5aa694b24fb090bc377 , size : 37K , build_date : Wed, 23 Oct 2019 00:19:21 UTC    
lua-5.3.5-2.ph3.aarch64.rpm , sha256 : 900930619c783b2052f2451befd820a5063c54406d31d3bed81ce77db47dc06f , size : 282K , build_date : Wed, 23 Oct 2019 00:19:21 UTC    
lua-devel-5.3.5-2.ph3.aarch64.rpm , sha256 : 4a4aed3513ee7ae11986606f9b9b677f7ceb23eb50f0154cc555ff8bbd2ddbec , size : 21K , build_date : Wed, 23 Oct 2019 00:19:21 UTC    
python3-setuptools-3.7.4-1.ph3.noarch.rpm , sha256 : 50a302ff05a2d925244776b747ba217415a9a15f382f140a0564cda3c33cb20f , size : 551K , build_date : Tue, 22 Oct 2019 23:48:09 UTC    
python3-paramiko-2.4.3-1.ph3.noarch.rpm , sha256 : 9926d5752acb94038e5f3e66f1d2abe08cf5b2ad6e691f20c605176653a0a5c3 , size : 405K , build_date : Tue, 22 Oct 2019 23:56:32 UTC    
python3-pip-3.7.4-1.ph3.noarch.rpm , sha256 : 63fadfd3f283c73edbf8043ec9ffea5a98387f2b2318cd07673dd286aadc038b , size : 1.3M , build_date : Tue, 22 Oct 2019 23:48:09 UTC    
python3-autopep8-1.4.4-1.ph3.noarch.rpm , sha256 : 43069eeade50f2073f19d7a05e9372c864f191b42faaac6890ef3aef2c9e0d23 , size : 88K , build_date : Tue, 22 Oct 2019 23:53:19 UTC    
python3-pytz-2018.5-2.ph3.noarch.rpm , sha256 : f903ab105f270fc8b611527798569c3779bad7f8cf79af5e124b73d7da1a7af3 , size : 353K , build_date : Tue, 22 Oct 2019 23:57:54 UTC    
python3-pycodestyle-2.5.0-1.ph3.noarch.rpm , sha256 : 94999ba642263fc7f915ce13685d1cd3ba5ceaa4f189aabd1fb97bde23ec1c6c , size : 78K , build_date : Tue, 22 Oct 2019 23:53:24 UTC    
python3-libs-3.7.4-1.ph3.x86_64.rpm , sha256 : 0ea5b1e6f8a4a7eff108b8f88832dc3244c45b2b0906f9fcae8f3c56e038b8de , size : 7.7M , build_date : Tue, 22 Oct 2019 23:48:09 UTC    
python3-librepo-1.10.2-1.ph3.x86_64.rpm , sha256 : 26e4a242c10c110906477ca068b584695c23b60657025d018a22349631f9f1b6 , size : 45K , build_date : Tue, 22 Oct 2019 23:59:39 UTC    
python3-3.7.4-1.ph3.x86_64.rpm , sha256 : 60b295c9d58679040b0cc1410ca81b1932ec606f68eedf181152f212a9d19bc7 , size : 1.2M , build_date : Tue, 22 Oct 2019 23:48:09 UTC    
python3-debuginfo-3.7.4-1.ph3.x86_64.rpm , sha256 : 93f9ef37bf8fbeedb17c17533f0257e9fff5fc94d916a8af3d21e1b7978c2b91 , size : 8.7M , build_date : Tue, 22 Oct 2019 23:48:09 UTC    
python3-xml-3.7.4-1.ph3.x86_64.rpm , sha256 : 67e1ef7c5a891dbc658612cecd52ee0ed07e23d28c9fde576d8d8d5acdb4a232 , size : 94K , build_date : Tue, 22 Oct 2019 23:48:09 UTC    
python3-curses-3.7.4-1.ph3.x86_64.rpm , sha256 : 1bd655bbdc458d5583921a014262f76d116a447110621e9b3b2e14cb1ec25d6d , size : 55K , build_date : Tue, 22 Oct 2019 23:48:09 UTC    
python3-libcap-ng-0.7.10-1.ph3.x86_64.rpm , sha256 : e58231ff8f4d3b61964dc5366e0369335b103d5e0a8c2c67accc775d2028e3b8 , size : 27K , build_date : Tue, 22 Oct 2019 23:52:44 UTC    
python3-devel-3.7.4-1.ph3.x86_64.rpm , sha256 : abcb1dc581db0ac2a0b13d2f19f5a818993765797125880f8e5b115f52406b44 , size : 185K , build_date : Tue, 22 Oct 2019 23:48:09 UTC    
python3-test-3.7.4-1.ph3.x86_64.rpm , sha256 : d7f2c8a5ec166ce6b215124b82dd1b661c800361ceb60bdf7cd611f46309e25e , size : 3.6M , build_date : Tue, 22 Oct 2019 23:48:09 UTC    
python3-tools-3.7.4-1.ph3.x86_64.rpm , sha256 : 30aa615f8ceec556abcf4401a820090fb69f2181db6a49eec320e2b844880aff , size : 168K , build_date : Tue, 22 Oct 2019 23:48:09 UTC    
python3-rpm-4.14.2-5.ph3.x86_64.rpm , sha256 : 0da1010a5d2e8867865d1ae597c5264dac12ab996c1a25420c41967d26b6a531 , size : 78K , build_date : Tue, 22 Oct 2019 23:52:05 UTC    
python3-audit-2.8.5-1.ph3.x86_64.rpm , sha256 : 43edd535b5929049afd82ecfd363cefbe96fd6a923702cbd482e2e3e9d2e6c91 , size : 103K , build_date : Wed, 23 Oct 2019 00:00:46 UTC    
python3-autopep8-1.4.4-1.ph3.noarch.rpm , sha256 : 59d5d84606e85d7a91dfa320726e50473d95ad03493803da4f53f9b23dfc9a26 , size : 88K , build_date : Wed, 23 Oct 2019 00:37:48 UTC    
python3-pip-3.7.4-1.ph3.noarch.rpm , sha256 : 9e3746b64c60ad142a99ccf94f3f8939f533d42ebeaf9dd86af071bc84a7f6d5 , size : 1.3M , build_date : Wed, 23 Oct 2019 00:27:38 UTC    
python3-pytz-2018.5-2.ph3.noarch.rpm , sha256 : 0dce99bd83ce69893138b655dd499c351ade3df17ef6b2285001a3bfa4836c1d , size : 353K , build_date : Wed, 23 Oct 2019 00:38:43 UTC    
python3-pycodestyle-2.5.0-1.ph3.noarch.rpm , sha256 : d480ef0a4686c24a3bf62bf776f65c6c7ea7b89f68be1333693d614959716eca , size : 78K , build_date : Wed, 23 Oct 2019 00:38:06 UTC    
python3-setuptools-3.7.4-1.ph3.noarch.rpm , sha256 : 3f4a441b05ad25624f3bfe003ff0ce1d239a8712da0634409ea3604d2d035a02 , size : 551K , build_date : Wed, 23 Oct 2019 00:27:38 UTC    
python3-paramiko-2.4.3-1.ph3.noarch.rpm , sha256 : 9778c2b2b386620f686a3d707eaa419bf5470b124c9ae254c77682f74500c8db , size : 405K , build_date : Wed, 23 Oct 2019 00:37:48 UTC    
python3-devel-3.7.4-1.ph3.aarch64.rpm , sha256 : e1cc709bda1f54ff5c4cd40677db1d80e8c140459f64041bed9ce6b64c155644 , size : 185K , build_date : Wed, 23 Oct 2019 00:27:38 UTC    
python3-curses-3.7.4-1.ph3.aarch64.rpm , sha256 : 82d2a4e36c6dca1a01ba47b34dd01938b3c3615e1f5ebe728cea3b4663916524 , size : 50K , build_date : Wed, 23 Oct 2019 00:27:38 UTC    
python3-libcap-ng-0.7.10-1.ph3.aarch64.rpm , sha256 : 0cb29fe8bba97d257b4e49a782bf50f0db8d2cbed6653cf48ffaa126e2ecda00 , size : 26K , build_date : Wed, 23 Oct 2019 00:37:11 UTC    
python3-3.7.4-1.ph3.aarch64.rpm , sha256 : d4c66e2e8386b4bd4460fa2dd791bef8fdc443baa420de4331e8851381626d50 , size : 1.1M , build_date : Wed, 23 Oct 2019 00:27:38 UTC    
python3-rpm-4.14.2-5.ph3.aarch64.rpm , sha256 : 9dcc25e54fd519b1d9ef9c086245c390dd59e977addaa91e7667ee5580781ff7 , size : 72K , build_date : Wed, 23 Oct 2019 00:36:07 UTC    
python3-audit-2.8.5-1.ph3.aarch64.rpm , sha256 : 0c70bae603dce1c61c3a64913a437393179dc75eeb1fb8df308a1140af33a97f , size : 95K , build_date : Wed, 23 Oct 2019 00:41:52 UTC    
python3-test-3.7.4-1.ph3.aarch64.rpm , sha256 : 91a790626012d1169444d8454487f9a82f66b6a0ce5cc40f2fe82d394798fb8f , size : 3.6M , build_date : Wed, 23 Oct 2019 00:27:38 UTC    
python3-tools-3.7.4-1.ph3.aarch64.rpm , sha256 : b83f97e117aa92693fb0db7a0a134967d62714ce7e4ae1fa32bb0048b9c5a33e , size : 168K , build_date : Wed, 23 Oct 2019 00:27:38 UTC    
python3-libs-3.7.4-1.ph3.aarch64.rpm , sha256 : 280b36c3da5ebb8ffb78c91865db85a16ac82d403404f13adc415d7ba2ffc239 , size : 7.5M , build_date : Wed, 23 Oct 2019 00:27:38 UTC    
python3-debuginfo-3.7.4-1.ph3.aarch64.rpm , sha256 : e61c1ba993c3f7878e87a4a494a90e6042db0949ea405a428b95d7f5806f1aa6 , size : 8.9M , build_date : Wed, 23 Oct 2019 00:27:38 UTC    
python3-xml-3.7.4-1.ph3.aarch64.rpm , sha256 : 7d85c0b72fa670a88a799b916106f60e20c33223b6b063d7a186dab7ae822eb1 , size : 94K , build_date : Wed, 23 Oct 2019 00:27:38 UTC    
linux-aws-debuginfo-4.19.79-1.ph3.x86_64.rpm , sha256 : f375cb10ce686fb4c8e2d0c784ad014421fcc8d9f44f75938971aab906fe5b2e , size : 467M , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-aws-docs-4.19.79-1.ph3.x86_64.rpm , sha256 : 30342074d53d71d6b741c5d965498fbf23adf5b568381a3d69a78d68378b1cca , size : 8.2M , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-aws-sound-4.19.79-1.ph3.x86_64.rpm , sha256 : f9402748144a8c6d116c1a88fd083c52308277ff3d6a9fd0fb22ccecf43890c2 , size : 238K , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-aws-devel-4.19.79-1.ph3.x86_64.rpm , sha256 : debde07c2d92693c4bb92941f3097b24fcff085684751c2d17fef9672614a9ed , size : 16M , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-aws-drivers-gpu-4.19.79-1.ph3.x86_64.rpm , sha256 : e85876b42cb05c4370464a820318c190979ac9b9ccae47759c6876738d43e248 , size : 1.5M , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-aws-4.19.79-1.ph3.x86_64.rpm , sha256 : d64b2fd6eeaedab05e5876a8764aad056bb6fba3cc81c301cc5449b9f2d54715 , size : 17M , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
linux-aws-oprofile-4.19.79-1.ph3.x86_64.rpm , sha256 : c03c6c8b8c92d7d7f1016a4c5a74274cfbbbc4374ae004b3707eac74eed43c8e , size : 31K , build_date : Wed, 23 Oct 2019 00:28:08 UTC    
dbus-debuginfo-1.13.6-2.ph3.x86_64.rpm , sha256 : db4ec1bd0435e2383ba22ed5eb5acf3c78003b09a503526813e3f5e9073d50b3 , size : 1.4M , build_date : Wed, 23 Oct 2019 00:03:29 UTC    
dbus-devel-1.13.6-2.ph3.x86_64.rpm , sha256 : 6796280940d8c2825823c5b0cb8f8b4e0d37eeb8e9415e74a0d87f8aa9122f22 , size : 231K , build_date : Wed, 23 Oct 2019 00:03:29 UTC    
dbus-1.13.6-2.ph3.x86_64.rpm , sha256 : 5798074b3a480717680f3db1bda0461a34ca0b296955f1775a1c46f1c1781f08 , size : 412K , build_date : Wed, 23 Oct 2019 00:03:29 UTC    
dbus-devel-1.13.6-2.ph3.aarch64.rpm , sha256 : c3ff4fa7b8cf314491c625c42514a7e9020837d4a24f52c9ce3bb6b3c7c6ff33 , size : 219K , build_date : Wed, 23 Oct 2019 00:41:33 UTC    
dbus-1.13.6-2.ph3.aarch64.rpm , sha256 : afc9bd26c4cb7c5d8877d93fd2e2580df8cbfcaa5555654f23a9d084ce15b484 , size : 369K , build_date : Wed, 23 Oct 2019 00:41:33 UTC    
dbus-debuginfo-1.13.6-2.ph3.aarch64.rpm , sha256 : 63b41173309c022b507b66873ff013beb0014880666a8731c4050686c4bff1db , size : 1.5M , build_date : Wed, 23 Oct 2019 00:41:33 UTC    
etcd-3.3.13-1.ph3.x86_64.rpm , sha256 : 3e5c7b53501f16d562da29c958de8b41496210575004ec56a7d9cd9a9438489f , size : 13M , build_date : Tue, 22 Oct 2019 23:55:02 UTC    
etcd-debuginfo-3.3.13-1.ph3.x86_64.rpm , sha256 : 6b23b8eaf35442113906066225929d2096b3c3a52ceef2a18ab7b08b1fc6986d , size : 9.2M , build_date : Tue, 22 Oct 2019 23:55:02 UTC    
etcd-3.3.13-1.ph3.aarch64.rpm , sha256 : 5b8c5d6e77cd2c3d76f8e152ad51fb9d9036b2e9b77cbff4ffa27cc78389c774 , size : 12M , build_date : Wed, 23 Oct 2019 00:38:02 UTC    
etcd-debuginfo-3.3.13-1.ph3.aarch64.rpm , sha256 : e9e7f9dd5eeff9879da291302d553977f4bbc66c26c08354938711b36f7d7ef2 , size : 8.8M , build_date : Wed, 23 Oct 2019 00:38:02 UTC    
polkit-0.113-6.ph3.x86_64.rpm , sha256 : 6e03650d6c6f740a22202cb37b0526f5291231f0d0e2d08052cf694775bfc23c , size : 148K , build_date : Wed, 23 Oct 2019 00:04:49 UTC    
polkit-devel-0.113-6.ph3.x86_64.rpm , sha256 : a1df91cfe49178c3602d18d71c7657a47c4fe16e961f59d1d424719e5c16a0be , size : 90K , build_date : Wed, 23 Oct 2019 00:04:49 UTC    
polkit-debuginfo-0.113-6.ph3.x86_64.rpm , sha256 : 18ea022ab46e3debb21c205e61c0a48a567a15a860dd6e30ec5e07d87e483903 , size : 518K , build_date : Wed, 23 Oct 2019 00:04:49 UTC    
polkit-0.113-6.ph3.aarch64.rpm , sha256 : 2f6948763e6b0e2cbaee43f1f8e98ab17d08b5f5bad7ade12d95901059ac3c1e , size : 132K , build_date : Wed, 23 Oct 2019 00:41:51 UTC    
polkit-debuginfo-0.113-6.ph3.aarch64.rpm , sha256 : c0ba0e89cae61263d8cb585b14b461a21f0504aa7e733ee808199241b6ef120e , size : 532K , build_date : Wed, 23 Oct 2019 00:41:51 UTC    
polkit-devel-0.113-6.ph3.aarch64.rpm , sha256 : 007c3da1363b13121119cc7c8b3c6e3982ebb899db4cc05cc20a950e6f895817 , size : 89K , build_date : Wed, 23 Oct 2019 00:41:51 UTC    
gdb-8.2-2.ph3.x86_64.rpm , sha256 : 177bd6c78ec420a5e9370875a1f49bfd1c0e766613e4028cf70ab2ba9c5d3fd9 , size : 4.9M , build_date : Wed, 23 Oct 2019 00:02:59 UTC    
gdb-debuginfo-8.2-2.ph3.x86_64.rpm , sha256 : 7fef483be23feea9ee4abca9cbb2daaa79aa2005e28ddd3f62ccef6514ae5811 , size : 43M , build_date : Wed, 23 Oct 2019 00:02:59 UTC    
gdb-debuginfo-8.2-2.ph3.aarch64.rpm , sha256 : d1933602f6e0c2e38ffdc03386e22f84406a13a0c00add32efd68a7b2778ca68 , size : 46M , build_date : Wed, 23 Oct 2019 00:46:29 UTC    
gdb-8.2-2.ph3.aarch64.rpm , sha256 : a14203ac1c1a802f921c3a170323d2870e083a63b9ebd11141d69bef46572cb8 , size : 5.6M , build_date : Wed, 23 Oct 2019 00:46:29 UTC    
sysstat-debuginfo-12.1.6-1.ph3.x86_64.rpm , sha256 : 2bc78c2541ef4aa2c74d178a8c1b5b0eeff4ff0bd5c760a064a6ee7d630c9960 , size : 927K , build_date : Wed, 23 Oct 2019 00:04:24 UTC    
sysstat-12.1.6-1.ph3.x86_64.rpm , sha256 : ad9cc32f4637446d57c99ff2bb9038dfaffeef8e07f716c4e0661630a62a4f37 , size : 529K , build_date : Wed, 23 Oct 2019 00:04:24 UTC    
sysstat-debuginfo-12.1.6-1.ph3.aarch64.rpm , sha256 : 66e66c05faa42658057b0e2453f97acb1de5c1b39e522295037b732545767047 , size : 978K , build_date : Wed, 23 Oct 2019 00:42:16 UTC    
sysstat-12.1.6-1.ph3.aarch64.rpm , sha256 : 9dd3b720d31dab900a385849aaae8df529eeb87ea6d1b6032ae1ff3079db71e5 , size : 487K , build_date : Wed, 23 Oct 2019 00:42:16 UTC    
sqlite-devel-3.27.2-5.ph3.x86_64.rpm , sha256 : 6b5c22144518cfbb0c8e187c59b311c720012f2299bf1ef9c2b0250aecf50d91 , size : 155K , build_date : Tue, 22 Oct 2019 23:44:43 UTC    
sqlite-debuginfo-3.27.2-5.ph3.x86_64.rpm , sha256 : f31d0d01a87f938ebec36f0a4bc4729b758c4117f32906c280ab83a7a929d284 , size : 5.1M , build_date : Tue, 22 Oct 2019 23:44:43 UTC    
sqlite-3.27.2-5.ph3.x86_64.rpm , sha256 : df844f1bf89e82db0dff7fe57ce204c942fa7b5fa12ad106d65f5c14d99ba3d4 , size : 707K , build_date : Tue, 22 Oct 2019 23:44:43 UTC    
sqlite-libs-3.27.2-5.ph3.x86_64.rpm , sha256 : 04e53dacb4f3ab9771d8ebf81ef4968d4aa6736c5c0907a85880e90706243c19 , size : 601K , build_date : Tue, 22 Oct 2019 23:44:43 UTC    
sqlite-3.27.2-5.ph3.aarch64.rpm , sha256 : e9a1fa4425fda74f82274fcd2d84ec8d84313a7186bd3e7b071a5e4fb5bca1f7 , size : 668K , build_date : Wed, 23 Oct 2019 00:22:07 UTC    
sqlite-devel-3.27.2-5.ph3.aarch64.rpm , sha256 : 0287a5e194d817bdc4000f7ff3cc1b5549d409d1f749e9057847c83f0799b21d , size : 155K , build_date : Wed, 23 Oct 2019 00:22:07 UTC    
sqlite-libs-3.27.2-5.ph3.aarch64.rpm , sha256 : 5ac790c6868ef5181421ceeb8124d50165a23995b238cc95d5dcc3e3dcc0d7a5 , size : 567K , build_date : Wed, 23 Oct 2019 00:22:07 UTC    
sqlite-debuginfo-3.27.2-5.ph3.aarch64.rpm , sha256 : c727d4444cfc593297230295f7a9b67bcc4f98a137c07b6ba17a0a8446ec9421 , size : 5.2M , build_date : Wed, 23 Oct 2019 00:22:07 UTC    
rsyslog-8.1910.0-1.ph3.x86_64.rpm , sha256 : 6788324551e47ba609f42563db72d013c17171601af70424dacbfefc25adce90 , size : 530K , build_date : Wed, 23 Oct 2019 00:17:49 UTC    
rsyslog-debuginfo-8.1910.0-1.ph3.x86_64.rpm , sha256 : 7bc23e5e0069e4192c5002683af3f67d4f9a26d67b96024407f884b33fd41b29 , size : 2.5M , build_date : Wed, 23 Oct 2019 00:17:49 UTC    
rsyslog-8.1910.0-1.ph3.aarch64.rpm , sha256 : d9f8a6f12d67068330f4751aaa58158844b918d31da1efa236d5299082a1c392 , size : 481K , build_date : Wed, 23 Oct 2019 00:47:44 UTC    
rsyslog-debuginfo-8.1910.0-1.ph3.aarch64.rpm , sha256 : 20e94d4237749d8da4b10c960741165a5b7a37b2ef76316f086e21574feabe09 , size : 2.6M , build_date : Wed, 23 Oct 2019 00:47:44 UTC    
oniguruma-debuginfo-6.9.3-1.ph3.x86_64.rpm , sha256 : dfdf74cad49acde95eb1dcd8f860b256b7b8b7b08b1db28a632161f150b0bc21 , size : 621K , build_date : Tue, 22 Oct 2019 23:57:05 UTC    
oniguruma-devel-6.9.3-1.ph3.x86_64.rpm , sha256 : 6fd5bedece7a87c7deb5e30e4f931df1527612d3da38436a51a5386500759685 , size : 29K , build_date : Tue, 22 Oct 2019 23:57:05 UTC    
oniguruma-6.9.3-1.ph3.x86_64.rpm , sha256 : 0e6325d5fc28646b0cef70f5faedb3caed1c19c90b58cf45e1d903bf15849d5f , size : 195K , build_date : Tue, 22 Oct 2019 23:57:05 UTC    
oniguruma-debuginfo-6.9.3-1.ph3.aarch64.rpm , sha256 : 1e4ee046a97974578fd809e073b340a0c3b0e4a070d32708721d130def998fb1 , size : 636K , build_date : Wed, 23 Oct 2019 00:38:13 UTC    
oniguruma-devel-6.9.3-1.ph3.aarch64.rpm , sha256 : eb3d698f0aedd9c5f3dc2fefbdaad594442fd8408433d0e80ee95e4badcbf98e , size : 29K , build_date : Wed, 23 Oct 2019 00:38:13 UTC    
oniguruma-6.9.3-1.ph3.aarch64.rpm , sha256 : d0a282c2399bf85a3a3e92672ec0a7352ad43f5ca9ff2d1d1465690b6be35b4a , size : 184K , build_date : Wed, 23 Oct 2019 00:38:13 UTC    
