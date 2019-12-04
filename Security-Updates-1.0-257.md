# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0257    
Type : Security   
Severity : {'Critical', 'Moderate', 'Important'}    
Issued on : 2019-11-20   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'libsoup', 'postgresql', 'yum', 'nodejs', 'libxslt', 'binutils', 'libarchive', 'python2'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
libsoup - ['[CVE-2019-17266](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17266)']    
yum - ['[CVE-2013-1910](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2013-1910)']    
libxslt - ['[CVE-2019-18197](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18197)']    
### Important    
postgresql - ['[CVE-2019-10208](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10208)']    
nodejs - ['[CVE-2018-12122](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12122)', '[CVE-2018-12116](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12116)', '[CVE-2018-12121](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12121)', '[CVE-2019-5737](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-5737)']    
libarchive - ['[CVE-2019-18408](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18408)']    
python2 - ['[CVE-2019-5010](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-5010)']    
### Moderate    
binutils - ['[CVE-2019-17450](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17450)', '[CVE-2019-17451](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17451)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
libsoup-doc-2.68.2-1.ph1.x86_64.rpm , sha256 : fd61272ca617b55992da0dc65c6fea940060046048d88abb04f1ad8141d45e2c , size : 344K , build_date : Wed, 20 Nov 2019 04:54:06 UTC    
libsoup-2.68.2-1.ph1.x86_64.rpm , sha256 : f1bde9067595cd4f5cad5144299b3c5d7b8eea214f3432d00936eb3fe1f194c5 , size : 248K , build_date : Wed, 20 Nov 2019 04:54:06 UTC    
libsoup-debuginfo-2.68.2-1.ph1.x86_64.rpm , sha256 : 8961bd6d41bf5913d0180e39cdb2564c87228a37b2c84952e122c79f31359595 , size : 689K , build_date : Wed, 20 Nov 2019 04:54:06 UTC    
libsoup-devel-2.68.2-1.ph1.x86_64.rpm , sha256 : 1fe8ba5099464a8c7d56742abdc12334a926a75430c60a87fcc09626da71f537 , size : 46K , build_date : Wed, 20 Nov 2019 04:54:06 UTC    
libsoup-lang-2.68.2-1.ph1.x86_64.rpm , sha256 : 40b22561b3ec15bed97bfe908fc86a5d31e64938741caa9e682b8d9a39520d69 , size : 73K , build_date : Wed, 20 Nov 2019 04:54:06 UTC    
postgresql-devel-9.6.14-2.ph1.x86_64.rpm , sha256 : 53c44d870410bdeecca40d9415e4c99ca5dda1e3dd3665f764a1e6c878ff2908 , size : 941K , build_date : Wed, 20 Nov 2019 04:56:03 UTC    
postgresql-debuginfo-9.6.14-2.ph1.x86_64.rpm , sha256 : 5e32a961fced31d43ee7bd0e748eafae658a852fbaf330646e48407bf54211fc , size : 531K , build_date : Wed, 20 Nov 2019 04:56:03 UTC    
postgresql-libs-9.6.14-2.ph1.x86_64.rpm , sha256 : f03577a146105353da159d847a2c196ecddafe7cedcd04c50477b258569ba725 , size : 1.2M , build_date : Wed, 20 Nov 2019 04:56:03 UTC    
postgresql-9.6.14-2.ph1.x86_64.rpm , sha256 : 41d184b8fa7ea24e8f84230602587859f24d4a3bf7a8a4a0ac8b0f5b4bcaaf03 , size : 5.7M , build_date : Wed, 20 Nov 2019 04:56:03 UTC    
yum-3.4.3-8.ph1.noarch.rpm , sha256 : cb852e35656ba4f7d0965df5e984daf5d814870f66cb8e912727ddfbd98c93f0 , size : 1.4M , build_date : Wed, 20 Nov 2019 04:48:26 UTC    
nodejs-debuginfo-8.11.4-3.ph1.x86_64.rpm , sha256 : de9e90a747798f719f86fdfe1286d092fc657ed39c2af3d25bbcb885b70565e3 , size : 1.6M , build_date : Wed, 20 Nov 2019 04:58:56 UTC    
nodejs-8.11.4-3.ph1.x86_64.rpm , sha256 : b5fc81a049e8e65368410e2677e4570b15280a0ed7d5192ce66675436944ce67 , size : 15M , build_date : Wed, 20 Nov 2019 04:58:56 UTC    
nodejs-devel-8.11.4-3.ph1.x86_64.rpm , sha256 : a6670d8aac062a6bcd723b8e5889a6f9dd8f2f6cd9666cbe41d75916ff8fe03e , size : 161K , build_date : Wed, 20 Nov 2019 04:58:56 UTC    
libxslt-devel-1.1.29-7.ph1.x86_64.rpm , sha256 : 47953021e09b1c3f129994373e86bd38446b08bd4d68a897bd427f031fe4267c , size : 334K , build_date : Wed, 20 Nov 2019 04:47:18 UTC    
libxslt-1.1.29-7.ph1.x86_64.rpm , sha256 : a74f32808076472b47e33a7d747b7b382926de35b7c9db258d77b937f71b28cb , size : 175K , build_date : Wed, 20 Nov 2019 04:47:18 UTC    
libxslt-debuginfo-1.1.29-7.ph1.x86_64.rpm , sha256 : 651cd3bc508e3af9fdb023493fc3c09c85474f2e41275137e6d8a2bd2141f701 , size : 634K , build_date : Wed, 20 Nov 2019 04:47:18 UTC    
binutils-debuginfo-2.32-2.ph1.x86_64.rpm , sha256 : 4e53cf273f3870f7af1a17fe0effe01dab66db06bc0ee18c5d0c892598aa7383 , size : 44M , build_date : Wed, 20 Nov 2019 04:41:52 UTC    
binutils-2.32-2.ph1.x86_64.rpm , sha256 : 4dd43c72e21bd151614fd41b94f0825acea619e26165a314f4d0e8ccd32f2814 , size : 8.2M , build_date : Wed, 20 Nov 2019 04:41:52 UTC    
binutils-devel-2.32-2.ph1.x86_64.rpm , sha256 : 8fc342f93daa1cf0769ff4c9ad5f93db585605b49e648c9b0f0705801d0a817d , size : 754K , build_date : Wed, 20 Nov 2019 04:41:52 UTC    
libarchive-devel-3.3.1-4.ph1.x86_64.rpm , sha256 : 0c7f61ea2ba649818e36d80762c0a8138457535efe41493f42796eb2c919c596 , size : 565K , build_date : Wed, 20 Nov 2019 04:49:54 UTC    
libarchive-3.3.1-4.ph1.x86_64.rpm , sha256 : bf4b127920eb2ec688b8175a734a6be3939131740314df669eb93c6187349495 , size : 1.1M , build_date : Wed, 20 Nov 2019 04:49:54 UTC    
libarchive-debuginfo-3.3.1-4.ph1.x86_64.rpm , sha256 : c7e527a45fe917507ef7489125da41cacc3eaa1a662e097eaa5d77e1092ab90b , size : 3.0M , build_date : Wed, 20 Nov 2019 04:49:54 UTC    
python2-libs-2.7.15-13.ph1.x86_64.rpm , sha256 : 594cf9102732eba3dbb79cfe90a9b01c01911c4c0a49c1c1e52f68133ccc9440 , size : 5.6M , build_date : Wed, 20 Nov 2019 04:45:21 UTC    
python2-tools-2.7.15-13.ph1.x86_64.rpm , sha256 : 77794bb9ec852208ed1dce4aadff875c1338e7de15fd4933a375a55ea247b980 , size : 15K , build_date : Wed, 20 Nov 2019 04:45:21 UTC    
python2-debuginfo-2.7.15-13.ph1.x86_64.rpm , sha256 : 9a16fca37fdbe8b827232ef5446c284b0c10bad930f6429557329d0edab380b6 , size : 5.4M , build_date : Wed, 20 Nov 2019 04:45:21 UTC    
python2-2.7.15-13.ph1.x86_64.rpm , sha256 : ff2648106173e92d3cde7da9043fee112a1941cc28fdcccd3cf1c8f1c91feac5 , size : 747K , build_date : Wed, 20 Nov 2019 04:45:21 UTC    
python2-devel-2.7.15-13.ph1.x86_64.rpm , sha256 : bd15d26cdd8bdccc0ba62404f620d5327738651f701387591dbbe24e5214105e , size : 1.1M , build_date : Wed, 20 Nov 2019 04:45:21 UTC    
