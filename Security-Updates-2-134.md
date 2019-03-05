# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0134    
Type : Security   
Severity : {'Low', 'Important', 'Critical'}    
Issued on : 2019-02-25   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'binutils', 'linux', 'keepalived', 'rsyslog', 'glibc'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
linux - ['[CVE-2019-8912](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-8912)']    
### Important    
binutils - ['[CVE-2018-19931](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19931)', '[CVE-2018-1000876](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000876)']    
rsyslog - ['[CVE-2018-16881](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16881)']    
glibc - ['[CVE-2018-19591](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19591)']    
### Low   
keepalived - ['[CVE-2018-19044](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19044)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'glibc'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
binutils-devel-2.31-3.ph2.x86_64.rpm , sha256 : 5554ac12182f5fdae16194b9bea8673ef6e7eb83a4e9634be914207ad7320b4c , size : 956K , build_date : Sat, 23 Feb 2019 15:35:07 UTC    
binutils-2.31-3.ph2.x86_64.rpm , sha256 : 413b97dada55f00ccce1d04a531763cb790724ec95e8e6ef9cf583ce434c1df1 , size : 8.5M , build_date : Sat, 23 Feb 2019 15:35:07 UTC    
binutils-debuginfo-2.31-3.ph2.x86_64.rpm , sha256 : a479db744364ae3c7042c6a0b58e9b2ab6db00e2ec26bc380ede7fe28ae9130a , size : 44M , build_date : Sat, 23 Feb 2019 15:35:07 UTC    
linux-drivers-gpu-4.9.154-2.ph2.x86_64.rpm , sha256 : 786d7bf066ac973f927d3fd1eebb147addaabb8b562ec437833e5cf00b9ce60c , size : 1.5M , build_date : Sun, 24 Feb 2019 23:42:46 UTC    
linux-tools-4.9.154-2.ph2.x86_64.rpm , sha256 : 066b05f2c5c6f4cc5bbe7d690fbc1137f662a241aa868791c7a254843eb4f9ae , size : 8.2M , build_date : Sun, 24 Feb 2019 23:42:46 UTC    
linux-secure-docs-4.9.154-2.ph2.x86_64.rpm , sha256 : 24ef0cb4888452afc58483c6e96585ea47522c03835dbb4f91840eaec3d17d45 , size : 7.3M , build_date : Sun, 24 Feb 2019 23:37:46 UTC    
linux-secure-debuginfo-4.9.154-2.ph2.x86_64.rpm , sha256 : e4e9e28847aa5676a08ad795cba7a2d7adc5bc94ee8d5a3272846c9facc07bc4 , size : 179M , build_date : Sun, 24 Feb 2019 23:37:46 UTC    
linux-debuginfo-4.9.154-2.ph2.x86_64.rpm , sha256 : b1701cd630e4bb9afafe5441e480bf2d2f1c116c33cac229cc9ac290cbfcfbdb , size : 474M , build_date : Sun, 24 Feb 2019 23:42:46 UTC    
linux-secure-4.9.154-2.ph2.x86_64.rpm , sha256 : 324b436bed67afaba0e515c81c97420ec8b0b27c7b7e11f161d2a1b5bf4d8e82 , size : 21M , build_date : Mon, 25 Feb 2019 13:26:08 UTC    
linux-aws-tools-4.9.154-2.ph2.x86_64.rpm , sha256 : 3a13ae47c0183793c522209e25568106b232897395a7c581762fd672a8866197 , size : 8.2M , build_date : Sun, 24 Feb 2019 23:42:02 UTC    
linux-aws-debuginfo-4.9.154-2.ph2.x86_64.rpm , sha256 : 18e61abf9fab288aae88225ce92013e924537427e111b243ff3f179ad28a0c23 , size : 465M , build_date : Sun, 24 Feb 2019 23:42:02 UTC    
linux-aws-oprofile-4.9.154-2.ph2.x86_64.rpm , sha256 : ac5be4ab32e58a7eef238a78dcd429c46c0ec5bdec3dc7f9f2922f6b581bf4b8 , size : 34K , build_date : Sun, 24 Feb 2019 23:42:02 UTC    
linux-esx-docs-4.9.154-2.ph2.x86_64.rpm , sha256 : 4af194bb8b61b1fd08eb7f8a7b10d14f272c2f001c185bcad2d01d150a1e76a2 , size : 7.3M , build_date : Sun, 24 Feb 2019 23:33:45 UTC    
linux-oprofile-4.9.154-2.ph2.x86_64.rpm , sha256 : d8d4b3b65b59c5de44899aa80f5f03c4641a39c714a6b95b66eade0f8f7c6c19 , size : 46K , build_date : Sun, 24 Feb 2019 23:42:46 UTC    
linux-esx-debuginfo-4.9.154-2.ph2.x86_64.rpm , sha256 : 37147907c59408e417c445133474eee17f24888908026a2dbee6cc337543410e , size : 205M , build_date : Sun, 24 Feb 2019 23:33:45 UTC    
linux-4.9.154-2.ph2.x86_64.rpm , sha256 : 6e46194af8403c5511750b02dad10df0d73f27cf577de46994076e5c377f8c0f , size : 20M , build_date : Mon, 25 Feb 2019 13:25:51 UTC    
linux-secure-devel-4.9.154-2.ph2.x86_64.rpm , sha256 : d61a383300f3955d8f0fc94f46440ca8826670e8d312af70eb3e7816557a9fe8 , size : 11M , build_date : Sun, 24 Feb 2019 23:37:46 UTC    
linux-devel-4.9.154-2.ph2.x86_64.rpm , sha256 : 7323c4e22e44e8631f62356394d2b75719fbfd072bcec53c134016a1990c1c70 , size : 11M , build_date : Sun, 24 Feb 2019 23:42:46 UTC    
linux-aws-docs-4.9.154-2.ph2.x86_64.rpm , sha256 : 84877936d41d03813b2fc19c6335517ba84ffcca38aba81a9ff54f8e0b7a0557 , size : 7.3M , build_date : Sun, 24 Feb 2019 23:42:02 UTC    
linux-sound-4.9.154-2.ph2.x86_64.rpm , sha256 : 11ae2596ba84249e298647147936bc60eee086892e181ae688c1617b35d80d55 , size : 267K , build_date : Sun, 24 Feb 2019 23:42:46 UTC    
linux-secure-lkcm-4.9.154-2.ph2.x86_64.rpm , sha256 : 9c186176cbfd676b96bfef492efc3b95320d289beda3bd3c5872762a2b5f3687 , size : 24K , build_date : Sun, 24 Feb 2019 23:37:46 UTC    
linux-esx-devel-4.9.154-2.ph2.x86_64.rpm , sha256 : b0964d5f548e00d8e72112878bbcc5ddfde6d88089a62e52256c6c78e2637ac8 , size : 11M , build_date : Sun, 24 Feb 2019 23:33:45 UTC    
linux-aws-sound-4.9.154-2.ph2.x86_64.rpm , sha256 : cfb803fe44ff5b6c40d86ec8f57066b3de4ce6229d7e65187e173adc27d3b29a , size : 261K , build_date : Sun, 24 Feb 2019 23:42:02 UTC    
linux-aws-devel-4.9.154-2.ph2.x86_64.rpm , sha256 : 0a5c4e308d49184afd52c7973a3b065e27973078c69fa859b45cd72e13a82109 , size : 11M , build_date : Sun, 24 Feb 2019 23:42:02 UTC    
linux-docs-4.9.154-2.ph2.x86_64.rpm , sha256 : 9283308263dcba2774d7c2b074636882b5450ac84341a5b36670808c159f94a7 , size : 7.3M , build_date : Sun, 24 Feb 2019 23:42:46 UTC    
linux-esx-4.9.154-2.ph2.x86_64.rpm , sha256 : 334272008e1cf558a59ea0a26261b67fa6a0d6fa002042e49ac76ef99b4651d0 , size : 8.9M , build_date : Mon, 25 Feb 2019 13:26:00 UTC    
linux-aws-4.9.154-2.ph2.x86_64.rpm , sha256 : 057e1067e33c955592b820b08df703c764b63d779073e14c034dc56b489010c0 , size : 17M , build_date : Sun, 24 Feb 2019 23:42:02 UTC    
linux-aws-drivers-gpu-4.9.154-2.ph2.x86_64.rpm , sha256 : d9312b9baaa0b2be55d5b515ed90fb1ed2c329d06540cdf646d2c816b8fb6cfe , size : 1.5M , build_date : Sun, 24 Feb 2019 23:42:02 UTC    
keepalived-debuginfo-1.3.5-3.ph2.x86_64.rpm , sha256 : 7fb33a21cc575c8034bb867ec786cabae49795d9920d7221afde70e192835788 , size : 1.3M , build_date : Sun, 24 Feb 2019 22:56:46 UTC    
keepalived-1.3.5-3.ph2.x86_64.rpm , sha256 : 03c63dacabed3180da3b7fd325254242de3aacb4e14182e5fce84a34f7989373 , size : 276K , build_date : Sun, 24 Feb 2019 22:56:46 UTC    
rsyslog-8.26.0-7.ph2.x86_64.rpm , sha256 : aeff9f9ac2d8a4523a5322bd60308c1bc5ecbb7980e8cfb477ce6889a04976ac , size : 731K , build_date : Sun, 24 Feb 2019 22:57:49 UTC    
rsyslog-debuginfo-8.26.0-7.ph2.x86_64.rpm , sha256 : c24eb3834c2dcec9c777c9859a795a48b63ab9c2693a16e71f68b7c8881d8ff6 , size : 3.0M , build_date : Sun, 24 Feb 2019 22:57:49 UTC    
glibc-iconv-2.26-14.ph2.x86_64.rpm , sha256 : 84be1c8b0cd7c4c9e5f563989fae6e8885ee7c3a0fea5a151480cf3883ea9cc2 , size : 2.6M , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-devel-2.26-14.ph2.x86_64.rpm , sha256 : ace8f4b70af16a1437f3d765e4b05f5afdfc07dfc993ff229d1da2f2f8537b6f , size : 3.0M , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-debuginfo-2.26-14.ph2.x86_64.rpm , sha256 : b6e36a1236a537e58e026a0590212fb875d79b312660ca588edf4dfb81fce1ca , size : 17M , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-2.26-14.ph2.x86_64.rpm , sha256 : 7f731aba9e787e8249ede2eb137d37881daedd9220caa3731d47c75b56d89a6f , size : 3.4M , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-tools-2.26-14.ph2.x86_64.rpm , sha256 : 4f91c89bce240464f45632fe62b9bdbed58d923ff2c17b030429e53240c31162 , size : 392K , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-lang-2.26-14.ph2.x86_64.rpm , sha256 : bdd54f60c4a3343b93c1da7077cf73234a623e25720db9c74d67feb9b4488423 , size : 1.4M , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-i18n-2.26-14.ph2.x86_64.rpm , sha256 : 9d53d6afd871a6e99c4618d9fe73f3fdf4f192224ce4584b28396518e3465ba9 , size : 3.4M , build_date : Sat, 23 Feb 2019 14:30:17 UTC    
glibc-nscd-2.26-14.ph2.x86_64.rpm , sha256 : 07f6091ac5e90a138bf5e06d531479e0a978d25254bf2f846352e9e0879e0b63 , size : 80K , build_date : Sat, 23 Feb 2019 14:30:17 UTC    

