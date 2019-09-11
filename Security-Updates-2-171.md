# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0171    
Type : Security   
Severity : {'Important', 'Moderate', 'Low', 'Critical'}    
Issued on : 2019-08-02   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'glib', 'libxslt', 'libpng', 'python2', 'zeromq', 'expat', 'unzip', 'gnupg', 'python3', 'curl'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
libpng - ['[CVE-2017-12652](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-12652)']    
zeromq - ['[CVE-2019-13132](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13132)']    
### Important    
glib - ['[CVE-2019-13012](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13012)']    
libxslt - ['[CVE-2019-13117](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13117)', '[CVE-2019-13118](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13118)']    
expat - ['[CVE-2018-20843](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20843)']    
unzip - ['[CVE-2019-13232](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13232)']    
gnupg - ['[CVE-2019-13050](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-13050)']    
### Moderate    
curl - ['[CVE-2018-16890](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16890)']   
### Low   
python3 - ['[CVE-2018-20852](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20852)']   
python2 - ['[CVE-2018-20852](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20852)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
glib-debuginfo-2.58.3-1.ph2.x86_64.rpm , sha256 : 65aecd78f09ac366ef2caf62dd0332ee3d972d279439109a9a3c92bce42effb6 , size : 6.3M , build_date : Thu, 01 Aug 2019 03:26:53 UTC    
glib-2.58.3-1.ph2.x86_64.rpm , sha256 : ee0d0f33c4e736b1ce53ccad9f7d1e3e7e93607c940988bf0e777b2f34c7e7a0 , size : 1.3M , build_date : Thu, 01 Aug 2019 03:26:53 UTC    
glib-schemas-2.58.3-1.ph2.x86_64.rpm , sha256 : cf8dffb9d08a90c0a803aadfeb91c3f372939d29e8384cdd335d408bd160671b , size : 40K , build_date : Thu, 01 Aug 2019 03:26:53 UTC    
glib-devel-2.58.3-1.ph2.x86_64.rpm , sha256 : f837fc40f74da96789213156fdde89214d7bb60ce67d05aa6ea8c78612f9e370 , size : 3.1M , build_date : Thu, 01 Aug 2019 03:26:53 UTC    
libxslt-1.1.29-6.ph2.x86_64.rpm , sha256 : 8adfcd1bb9d198cf9db0c7c33234cbd14024aaaca6da9bea630d2cb2c7ab335d , size : 176K , build_date : Thu, 01 Aug 2019 03:25:21 UTC    
libxslt-debuginfo-1.1.29-6.ph2.x86_64.rpm , sha256 : 15652d4d830ee3bc0879ec362fa26e784762ec1d7e86c5ccbaec20b9ff3fc86f , size : 693K , build_date : Thu, 01 Aug 2019 03:25:21 UTC    
libxslt-devel-1.1.29-6.ph2.x86_64.rpm , sha256 : adde1ed4fea331eae37c3a63d83fb3bd312a7d22bb6c35ffc5e7aad0669824f3 , size : 338K , build_date : Thu, 01 Aug 2019 03:25:21 UTC    
linux-api-headers-4.9.185-1.ph2.noarch.rpm , sha256 : b23dc91a9447085112300ab46293932f13c3779261c906944d2dc5d6fa94d975 , size : 1.2M , build_date : Thu, 01 Aug 2019 03:12:42 UTC    
libpng-1.6.35-1.ph2.x86_64.rpm , sha256 : 6ee08c95e214f287d4d0722e1cb83760b5eb32ee020ce22fc4f3a99218743939 , size : 226K , build_date : Thu, 01 Aug 2019 03:24:26 UTC    
libpng-devel-1.6.35-1.ph2.x86_64.rpm , sha256 : 5f809342bbea77e4d562151ec58f0b502d3c2442693e4ad91ca085e3360c3195 , size : 56K , build_date : Thu, 01 Aug 2019 03:24:26 UTC    
libpng-debuginfo-1.6.35-1.ph2.x86_64.rpm , sha256 : e27f4eff1af14141c470dd13ad420ef50c098c2434588418bba0da909e002aee , size : 606K , build_date : Thu, 01 Aug 2019 03:24:26 UTC    
python2-test-2.7.15-9.ph2.x86_64.rpm , sha256 : af7440cc4be57428b50e156ed367cb9e9078df7f5937fe5bb7832752ffde0f28 , size : 2.6M , build_date : Thu, 01 Aug 2019 03:17:53 UTC    
python2-tools-2.7.15-9.ph2.x86_64.rpm , sha256 : 569ad7e23fa3de4f25080833b8e6af4717caafffb435406d855a3dbf7bb0da10 , size : 9.8K , build_date : Thu, 01 Aug 2019 03:17:53 UTC    
python2-libs-2.7.15-9.ph2.x86_64.rpm , sha256 : eeb376c53fcc9a2f15b6a8b4b6a86f87746bd6bcc3b293d1d666da9de1ade39e , size : 5.7M , build_date : Thu, 01 Aug 2019 03:17:53 UTC    
python2-2.7.15-9.ph2.x86_64.rpm , sha256 : 630688827c093faad0b9b0aaf2ef31c64b080bc0c86865b96a3f2f9fec87a4ad , size : 773K , build_date : Thu, 01 Aug 2019 03:17:53 UTC    
python2-debuginfo-2.7.15-9.ph2.x86_64.rpm , sha256 : 4554f16e2303627691f85d61550b1d9f4623a90fb27e6581effb1a6b1e5382d8 , size : 6.1M , build_date : Thu, 01 Aug 2019 03:17:53 UTC    
python2-devel-2.7.15-9.ph2.x86_64.rpm , sha256 : 24f9e9a7e4649c942367f9a541dcacd46ae3896b839d3fca5278a7dafebbf7ea , size : 1.1M , build_date : Thu, 01 Aug 2019 03:17:53 UTC    
zeromq-devel-4.1.4-4.ph2.x86_64.rpm , sha256 : d5b1fbd982ba66144a5a01ce845585300b2cb32017484d9b336380fc6cb65be6 , size : 114K , build_date : Thu, 01 Aug 2019 03:25:30 UTC    
zeromq-4.1.4-4.ph2.x86_64.rpm , sha256 : dd0c10fe5b6d90b91ef5285505c02abdfa7b4a987c44413ac7f621d0d2a497e3 , size : 588K , build_date : Thu, 01 Aug 2019 03:25:30 UTC    
zeromq-debuginfo-4.1.4-4.ph2.x86_64.rpm , sha256 : 0e2367f4217edcd5ebab852b7d5523c10cfc0078b279fb1a9c8ecc25b305958a , size : 2.2M , build_date : Thu, 01 Aug 2019 03:25:30 UTC    
expat-libs-2.2.4-2.ph2.x86_64.rpm , sha256 : 7747f6fceb24157d714f785de68425d1d7ffd78e561f344978745981691a9cd1 , size : 75K , build_date : Thu, 01 Aug 2019 03:15:26 UTC    
expat-debuginfo-2.2.4-2.ph2.x86_64.rpm , sha256 : de7b78d0053dc9f28b02f4a7e050a8445a2857f22406dd486d7b1583890ea77c , size : 239K , build_date : Thu, 01 Aug 2019 03:15:26 UTC    
expat-2.2.4-2.ph2.x86_64.rpm , sha256 : 9c61a769da92078637df9fda901f9ba5d65c16fd8906ba93f55ab79214d8dd3a , size : 34K , build_date : Thu, 01 Aug 2019 03:15:26 UTC    
expat-devel-2.2.4-2.ph2.x86_64.rpm , sha256 : f7232cfcace3ca428d4f114b257f772c99641cffd566b296dd8682ed106d6284 , size : 22K , build_date : Thu, 01 Aug 2019 03:15:26 UTC    
unzip-6.0-14.ph2.x86_64.rpm , sha256 : 17ceaddc3c86737d3cc00e4805e426f33c8a7c1431b13f1bd982888f6b834903 , size : 136K , build_date : Thu, 01 Aug 2019 03:25:07 UTC    
unzip-debuginfo-6.0-14.ph2.x86_64.rpm , sha256 : a13440ea93d83a1e699464e4412848f25c0262b43e54efa87db3405c6e1095db , size : 481K , build_date : Thu, 01 Aug 2019 03:25:07 UTC    
gnupg-debuginfo-2.2.17-1.ph2.x86_64.rpm , sha256 : 164584998398f273d35810c9574f40cc69be7d8972a32c59edf5a81a83f5c568 , size : 8.1M , build_date : Thu, 01 Aug 2019 03:27:01 UTC    
gnupg-2.2.17-1.ph2.x86_64.rpm , sha256 : ef2603730547fef7ad81f3520d5b58eeb902a1772334e782d4265d8b16a79509 , size : 4.1M , build_date : Thu, 01 Aug 2019 03:27:01 UTC    
python3-pip-3.6.5-8.ph2.noarch.rpm , sha256 : 36c2bf0742493c62ac0901db4253a94ae13058b6bac02857d978efc8902a0b70 , size : 1.3M , build_date : Thu, 01 Aug 2019 03:18:11 UTC    
python3-setuptools-3.6.5-8.ph2.noarch.rpm , sha256 : f2da6cd2b3608c5d447735641c0e9def0375bdb1072ff9bbbc9777978178cdf0 , size : 546K , build_date : Thu, 01 Aug 2019 03:18:11 UTC    
python3-pyasn1-0.2.3-1.ph2.noarch.rpm , sha256 : dceefd43c3eeaa5caca38c4a92769d4f3b9f7a282a7d6cb8cf172412a28c66eb , size : 110K , build_date : Thu, 01 Aug 2019 03:26:03 UTC    
python3-distro-1.4.0-4.ph2.noarch.rpm , sha256 : f2f7b7749543400e5f8bb825162916ff19da63286ea0c5dc423d41f708d6689b , size : 40K , build_date : Thu, 01 Aug 2019 03:25:06 UTC    
python3-curses-3.6.5-8.ph2.x86_64.rpm , sha256 : 90c373b0dcbe38719239f31a00455f32f4f72105926967a6834894c06f8e590a , size : 56K , build_date : Thu, 01 Aug 2019 03:18:11 UTC    
python3-xml-3.6.5-8.ph2.x86_64.rpm , sha256 : b5f592b083f1b1135316a0841c66a9bb9328a6cc305c6e5326f844de70916ffb , size : 95K , build_date : Thu, 01 Aug 2019 03:18:11 UTC    
python3-3.6.5-8.ph2.x86_64.rpm , sha256 : 385ef38074cdabd50d194f63e321a3a5a81cea165206e7316b1c646eb4f35a3d , size : 1.1M , build_date : Thu, 01 Aug 2019 03:18:11 UTC    
python3-libs-3.6.5-8.ph2.x86_64.rpm , sha256 : eb78f4dacb68b4168bc1cf8bf98cee85ae7631ecea8a557a2c62fadb4690c716 , size : 7.5M , build_date : Thu, 01 Aug 2019 03:18:11 UTC    
python3-devel-3.6.5-8.ph2.x86_64.rpm , sha256 : c08ce7d249bb0b8a95bcd9fd296ce8f672ded1c1aa02dac2ac5e790d9774bcef , size : 174K , build_date : Thu, 01 Aug 2019 03:18:11 UTC    
python3-tools-3.6.5-8.ph2.x86_64.rpm , sha256 : 3e5d5faaad46695a7802d10c32ae87aa44ebdb6dc45972271f2b883e058e7286 , size : 168K , build_date : Thu, 01 Aug 2019 03:18:11 UTC    
python3-test-3.6.5-8.ph2.x86_64.rpm , sha256 : edca29b9c42656830438c797bae284c7213ecfc9056e799adc32b5738cee8104 , size : 3.4M , build_date : Thu, 01 Aug 2019 03:18:11 UTC    
python3-debuginfo-3.6.5-8.ph2.x86_64.rpm , sha256 : 933ef0abdaa39224fc808145265d8912a1bc003bbdcdc23fc8ffadf3bda408f7 , size : 8.2M , build_date : Thu, 01 Aug 2019 03:18:11 UTC    
curl-debuginfo-7.59.0-8.ph2.x86_64.rpm , sha256 : 94fd2e4dd78e4e8b81d14c4d378a549299cd9693be4539ecddf19a5407717922 , size : 36K , build_date : Thu, 01 Aug 2019 03:26:21 UTC    
curl-devel-7.59.0-8.ph2.x86_64.rpm , sha256 : ecdba56215d65f1fa0a608206cee2b697c66a1ca821e4c31111aed3e97562b6e , size : 657K , build_date : Thu, 01 Aug 2019 03:26:21 UTC    
curl-libs-7.59.0-8.ph2.x86_64.rpm , sha256 : c2dff88c8a2688c63deb7f53bb04074e6ae61909b426dce0384fab6971191711 , size : 260K , build_date : Thu, 01 Aug 2019 03:26:21 UTC    
curl-7.59.0-8.ph2.x86_64.rpm , sha256 : 661a812718fd5992e77e336de56dd607447ad58c01121b751d2491fa6f1afe0f , size : 179K , build_date : Thu, 01 Aug 2019 03:26:21 UTC    
