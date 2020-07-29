# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0265    
Type : Security   
Severity : {'Important', 'Low', 'Moderate'}    
Issued on : 2020-07-28   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'mysql', 'python2', 'envoy', 'apache-tomcat', 'openjdk8', 'openjdk11', 'python3'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
python2 - ['[CVE-2019-20907](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20907)']    
envoy - ['[CVE-2020-12604](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12604)']    
apache-tomcat - ['[CVE-2020-13935](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13935)', '[CVE-2020-13934](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13934)']    
openjdk8 - ['[CVE-2020-14583](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14583)', '[CVE-2020-14593](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14593)']    
openjdk11 - ['[CVE-2020-14583](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14583)', '[CVE-2020-14593](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14593)']    
python3 - ['[CVE-2019-20907](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20907)']    
### Moderate    
openjdk8 - ['[CVE-2020-14562](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14562)', '[CVE-2020-14556](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14556)', '[CVE-2020-14621](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14621)']   
openjdk11 - ['[CVE-2020-14562](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14562)', '[CVE-2020-14556](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14556)', '[CVE-2020-14621](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14621)']   
mysql - ['[CVE-2020-14559](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14559)', '[CVE-2020-14550](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14550)', '[CVE-2020-14576](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14576)', '[CVE-2020-14539](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14539)', '[CVE-2020-14540](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14540)', '[CVE-2020-14553](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14553)', '[CVE-2020-14547](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14547)', '[CVE-2020-14567](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14567)']   
### Low   
openjdk8 - ['[CVE-2020-14581](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14581)', '[CVE-2020-14573](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14573)', '[CVE-2020-14577](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14577)']   
openjdk11 - ['[CVE-2020-14581](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14581)', '[CVE-2020-14573](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14573)', '[CVE-2020-14577](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14577)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
mysql-devel-5.7.31-1.ph2.x86_64.rpm , sha256 : 89769ad6c3ea061cb9b60da9ede61d0f57d7ff9b5f779892539317caf904163c , size : 1.7M , build_date : Tue, 28 Jul 2020 03:57:42 UTC    
mysql-5.7.31-1.ph2.x86_64.rpm , sha256 : 209a5dfbb81712e6c42cf37cd53063c4f2a25a94baf02d4db89d7db438ecc5e8 , size : 47M , build_date : Tue, 28 Jul 2020 03:57:42 UTC    
python2-test-2.7.15-17.ph2.x86_64.rpm , sha256 : 3bac660b9668c9bfa82331c338bda7a6797728f11208df8dbeb40a7661695410 , size : 2.6M , build_date : Tue, 28 Jul 2020 03:11:49 UTC    
python2-devel-2.7.15-17.ph2.x86_64.rpm , sha256 : b5bc0a25385f828f1cfe8f706d693e028f6a2c3661751cfc9b5ecdf31ee33cf9 , size : 1.1M , build_date : Tue, 28 Jul 2020 03:11:49 UTC    
python2-libs-2.7.15-17.ph2.x86_64.rpm , sha256 : 536be35139d5a10a99c6897a4efd860e30a485c443398dc2fc6207149418840c , size : 5.7M , build_date : Tue, 28 Jul 2020 03:11:49 UTC    
python2-tools-2.7.15-17.ph2.x86_64.rpm , sha256 : d1171db5c34a8cebbf736d8997a80cd82e447255372b55faa0647fe2caa62821 , size : 11K , build_date : Tue, 28 Jul 2020 03:11:49 UTC    
python2-2.7.15-17.ph2.x86_64.rpm , sha256 : cd69e3d2c8da4b561d54084ae9323b5c40b7313f12aeeda45717e977329094fa , size : 773K , build_date : Tue, 28 Jul 2020 03:11:49 UTC    
envoy-1.13.1-3.ph2.x86_64.rpm , sha256 : 56f7a6c5aee5626a3fc0fddaed5313b66ba6cbd3374988fe772b8835c8bc4d0f , size : 23M , build_date : Tue, 28 Jul 2020 04:11:50 UTC    
apache-tomcat-8.5.51-4.ph2.noarch.rpm , sha256 : 6aad01035babbe12fb72d5e9e97d20bf1aa4735e9092c91a666c5bdfa0fa6b13 , size : 8.1M , build_date : Tue, 28 Jul 2020 03:57:01 UTC    
openjdk8-src-1.8.0.262-1.ph2.x86_64.rpm , sha256 : 9be61a30384afa8b6ab53474f96c580290f1959db981c727f71f162df1e503c7 , size : 47M , build_date : Tue, 28 Jul 2020 03:54:39 UTC    
openjdk8-sample-1.8.0.262-1.ph2.x86_64.rpm , sha256 : d055527328a5581445de8e6178cc17ceeaaa457328d0daf5fcfbd145227414d4 , size : 458K , build_date : Tue, 28 Jul 2020 03:54:39 UTC    
openjdk8-1.8.0.262-1.ph2.x86_64.rpm , sha256 : f82315d65924559fc3ffc69dca804473f8fabe8f74c13e34a776cdae3ab9a5fa , size : 12M , build_date : Tue, 28 Jul 2020 03:54:39 UTC    
openjdk8-doc-1.8.0.262-1.ph2.x86_64.rpm , sha256 : 81c1aeb55457c810f96fd7cf07e2ef72d1484b6c212f5a62944e768cc24b3d55 , size : 2.4M , build_date : Tue, 28 Jul 2020 03:54:39 UTC    
openjdk11-11.0.8-1.ph2.x86_64.rpm , sha256 : 59f47304be9f9935a2aba50ed4149c84c7fb858cd8243c14d47ce0ec95ac67f3 , size : 182M , build_date : Tue, 28 Jul 2020 04:01:40 UTC    
openjdk11-src-11.0.8-1.ph2.x86_64.rpm , sha256 : ee531ce7cabdb748738b2841190e19ce2c5ed65376b638c0cdab0f858cce6340 , size : 52M , build_date : Tue, 28 Jul 2020 04:01:40 UTC    
openjdk11-doc-11.0.8-1.ph2.x86_64.rpm , sha256 : fe924c2d7a1635f336218e7e8b829697bab68a8e1010a56d9755f2d6b28675fe , size : 5.6M , build_date : Tue, 28 Jul 2020 04:01:40 UTC    
python3-pip-3.6.9-3.ph2.noarch.rpm , sha256 : cffb471f0c8eea7b44979f03094b2142a985bd1fd534688624f58961642d4147 , size : 1.2M , build_date : Tue, 28 Jul 2020 03:12:16 UTC    
python3-setuptools-3.6.9-3.ph2.noarch.rpm , sha256 : e159d8dd4770e2864a2cb606b120853ddad3712d539b2c4944939d3abdcd265c , size : 550K , build_date : Tue, 28 Jul 2020 03:12:16 UTC    
python3-tools-3.6.9-3.ph2.x86_64.rpm , sha256 : b13aad5f4625f26aef9b6266a332b694481e4bb17dd5c26f9c8a6ba127d0d1ce , size : 169K , build_date : Tue, 28 Jul 2020 03:12:16 UTC    
python3-curses-3.6.9-3.ph2.x86_64.rpm , sha256 : cd3d15886165967d97102c564b0c0d2b14d31e467518c29b2574c0ab7787a762 , size : 57K , build_date : Tue, 28 Jul 2020 03:12:16 UTC    
python3-devel-3.6.9-3.ph2.x86_64.rpm , sha256 : 8b6531a0f29937f1e5c85fb0b54b91032678dc4b6332e72189151828dd03534d , size : 172K , build_date : Tue, 28 Jul 2020 03:12:16 UTC    
python3-xml-3.6.9-3.ph2.x86_64.rpm , sha256 : 530601a9302d61b892e2b3789be994e0211e68249b58ab08f35302e52a7c09b9 , size : 96K , build_date : Tue, 28 Jul 2020 03:12:16 UTC    
python3-3.6.9-3.ph2.x86_64.rpm , sha256 : f2bfca11f460dec4f86245bc81207c27bf936d0bb91d38693a8c13079a457f80 , size : 1.1M , build_date : Tue, 28 Jul 2020 03:12:16 UTC    
python3-test-3.6.9-3.ph2.x86_64.rpm , sha256 : 93b577b23397cde3dd23dc802c7226b096542a255a53ed8c3d33f525fe275f8f , size : 3.5M , build_date : Tue, 28 Jul 2020 03:12:16 UTC    
python3-libs-3.6.9-3.ph2.x86_64.rpm , sha256 : f4566effc77655c624d2a8a10e52b07d596fe35d92ed8398502171942fd7eb73 , size : 7.5M , build_date : Tue, 28 Jul 2020 03:12:16 UTC    
