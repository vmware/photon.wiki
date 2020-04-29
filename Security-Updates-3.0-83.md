# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0083    
Type : Security   
Severity : {'Low', 'Important', 'Moderate'}    
Issued on : 2020-04-23   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'systemd', 'openjdk8', 'sqlite', 'lz4', 'unzip', 'ansible'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
systemd - ['[CVE-2020-1712](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1712)']    
openjdk8 - ['[CVE-2020-2805](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2805)', '[CVE-2020-2803](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2803)', '[CVE-2020-2816](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2816)']    
sqlite - ['[CVE-2020-9327](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-9327)']    
lz4 - ['[CVE-2019-17543](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17543)']    
unzip - ['[CVE-2018-1000035](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000035)']    
ansible - ['[CVE-2020-1733](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1733)']    
### Moderate    
openjdk8 - ['[CVE-2020-2781](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2781)', '[CVE-2020-2830](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2830)', '[CVE-2020-2800](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2800)', '[CVE-2020-2767](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2767)']   
### Low   
openjdk8 - ['[CVE-2020-2754](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2754)', '[CVE-2020-2757](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2757)', '[CVE-2020-2756](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2756)', '[CVE-2020-2778](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2778)', '[CVE-2020-2755](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2755)', '[CVE-2020-2773](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-2773)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
systemd-debuginfo-239-21.ph3.x86_64.rpm , sha256 : 50624b929361f7af755976b05ef19d55eb8ffafd7389c6513a599ed4186c4f60 , size : 614K , build_date : Thu, 23 Apr 2020 02:18:45 UTC    
systemd-239-21.ph3.x86_64.rpm , sha256 : 28ff003fc1dae6b81fe123e4c59d95bff7efec5f71c9ae8ff9d60d4ece675ff5 , size : 6.6M , build_date : Thu, 23 Apr 2020 02:18:45 UTC    
systemd-devel-239-21.ph3.x86_64.rpm , sha256 : 00d0c85513f04615f756090dd5cff8cbf6f8b1df6b1c5f491dec757816371c96 , size : 294K , build_date : Thu, 23 Apr 2020 02:18:45 UTC    
systemd-lang-239-21.ph3.x86_64.rpm , sha256 : 0003d91e10a3516ef74ebcbb21335aa8ac495cf65bc1c75b4d2f60745cc74748 , size : 95K , build_date : Thu, 23 Apr 2020 02:18:45 UTC    
systemd-debuginfo-239-21.ph3.x86_64.rpm , sha256 : 50624b929361f7af755976b05ef19d55eb8ffafd7389c6513a599ed4186c4f60 , size : 614K , build_date : Thu, 23 Apr 2020 02:18:45 UTC    
systemd-239-21.ph3.x86_64.rpm , sha256 : 28ff003fc1dae6b81fe123e4c59d95bff7efec5f71c9ae8ff9d60d4ece675ff5 , size : 6.6M , build_date : Thu, 23 Apr 2020 02:18:45 UTC    
systemd-devel-239-21.ph3.x86_64.rpm , sha256 : 00d0c85513f04615f756090dd5cff8cbf6f8b1df6b1c5f491dec757816371c96 , size : 294K , build_date : Thu, 23 Apr 2020 02:18:45 UTC    
systemd-lang-239-21.ph3.x86_64.rpm , sha256 : 0003d91e10a3516ef74ebcbb21335aa8ac495cf65bc1c75b4d2f60745cc74748 , size : 95K , build_date : Thu, 23 Apr 2020 02:18:45 UTC    
openjdk8-sample-1.8.0.252-1.ph3.x86_64.rpm , sha256 : 4b1c2fbe1baae7a0f6cd1147abc076fe7543b305db9127fa9d3fc333d06ae4a6 , size : 463K , build_date : Thu, 23 Apr 2020 02:26:11 UTC    
openjdk8-1.8.0.252-1.ph3.x86_64.rpm , sha256 : d6246f3b7a75789fa91615e509d1fa7711ab6b68cd42ac1f79188e6f4e35e56d , size : 12M , build_date : Thu, 23 Apr 2020 02:26:11 UTC    
openjdk8-debuginfo-1.8.0.252-1.ph3.x86_64.rpm , sha256 : 368e11a39ba64c83a1e5979cfbd0f232813badc11f4351b288c7bf12fff7b050 , size : 11M , build_date : Thu, 23 Apr 2020 02:26:11 UTC    
openjdk8-doc-1.8.0.252-1.ph3.x86_64.rpm , sha256 : 55b4d98c267137566f5913d4bb2271e34aec27df440754f428fecbb523506fe9 , size : 2.4M , build_date : Thu, 23 Apr 2020 02:26:11 UTC    
openjdk8-src-1.8.0.252-1.ph3.x86_64.rpm , sha256 : ebc72e9250fd03a16d9928e4b4497f45e72b2980960ef56df689fe045d69780d , size : 47M , build_date : Thu, 23 Apr 2020 02:26:11 UTC    
openjdk8-sample-1.8.0.252-1.ph3.x86_64.rpm , sha256 : 4b1c2fbe1baae7a0f6cd1147abc076fe7543b305db9127fa9d3fc333d06ae4a6 , size : 463K , build_date : Thu, 23 Apr 2020 02:26:11 UTC    
openjdk8-1.8.0.252-1.ph3.x86_64.rpm , sha256 : d6246f3b7a75789fa91615e509d1fa7711ab6b68cd42ac1f79188e6f4e35e56d , size : 12M , build_date : Thu, 23 Apr 2020 02:26:11 UTC    
openjdk8-debuginfo-1.8.0.252-1.ph3.x86_64.rpm , sha256 : 368e11a39ba64c83a1e5979cfbd0f232813badc11f4351b288c7bf12fff7b050 , size : 11M , build_date : Thu, 23 Apr 2020 02:26:11 UTC    
openjdk8-doc-1.8.0.252-1.ph3.x86_64.rpm , sha256 : 55b4d98c267137566f5913d4bb2271e34aec27df440754f428fecbb523506fe9 , size : 2.4M , build_date : Thu, 23 Apr 2020 02:26:11 UTC    
openjdk8-src-1.8.0.252-1.ph3.x86_64.rpm , sha256 : ebc72e9250fd03a16d9928e4b4497f45e72b2980960ef56df689fe045d69780d , size : 47M , build_date : Thu, 23 Apr 2020 02:26:11 UTC    
sqlite-3.31.1-3.ph3.x86_64.rpm , sha256 : c94c6a05f2b13cdf5f84a15607521adc5bf5be3bd38d7c2aaa525f735eef30e4 , size : 747K , build_date : Thu, 23 Apr 2020 02:16:58 UTC    
sqlite-debuginfo-3.31.1-3.ph3.x86_64.rpm , sha256 : 0050c1b779bbd11583b652b7c20335409db3a3a402ee0a6e177b65183f71e8dc , size : 5.3M , build_date : Thu, 23 Apr 2020 02:16:58 UTC    
sqlite-libs-3.31.1-3.ph3.x86_64.rpm , sha256 : 6f7ff0849be8577ac7e31a49f9ee0ef10a7ef59c55e6d1fb8d3f8ea0df779c5f , size : 629K , build_date : Thu, 23 Apr 2020 02:16:58 UTC    
sqlite-devel-3.31.1-3.ph3.x86_64.rpm , sha256 : 5a78a2d91790574c8b914e6e647a65823097c77579d914421489ddc89f972fce , size : 160K , build_date : Thu, 23 Apr 2020 02:16:58 UTC    
sqlite-3.31.1-3.ph3.x86_64.rpm , sha256 : c94c6a05f2b13cdf5f84a15607521adc5bf5be3bd38d7c2aaa525f735eef30e4 , size : 747K , build_date : Thu, 23 Apr 2020 02:16:58 UTC    
sqlite-debuginfo-3.31.1-3.ph3.x86_64.rpm , sha256 : 0050c1b779bbd11583b652b7c20335409db3a3a402ee0a6e177b65183f71e8dc , size : 5.3M , build_date : Thu, 23 Apr 2020 02:16:58 UTC    
sqlite-libs-3.31.1-3.ph3.x86_64.rpm , sha256 : 6f7ff0849be8577ac7e31a49f9ee0ef10a7ef59c55e6d1fb8d3f8ea0df779c5f , size : 629K , build_date : Thu, 23 Apr 2020 02:16:58 UTC    
sqlite-devel-3.31.1-3.ph3.x86_64.rpm , sha256 : 5a78a2d91790574c8b914e6e647a65823097c77579d914421489ddc89f972fce , size : 160K , build_date : Thu, 23 Apr 2020 02:16:58 UTC    
lz4-1.9.2-1.ph3.x86_64.rpm , sha256 : c75c274d4db49dfc4e08a973c6f58bf6b2ea858c203ff249cab6222adb6beb98 , size : 253K , build_date : Thu, 23 Apr 2020 02:17:35 UTC    
lz4-devel-1.9.2-1.ph3.x86_64.rpm , sha256 : c49a4935ba3ded87acf426f6648402d5fcce6aed45a7e0c6f08ec1ccacdb52e7 , size : 143K , build_date : Thu, 23 Apr 2020 02:17:35 UTC    
lz4-debuginfo-1.9.2-1.ph3.x86_64.rpm , sha256 : a12af6792c2003eb536859223ad314687b4b7ee4ed3a04baa845ba3981a95984 , size : 17K , build_date : Thu, 23 Apr 2020 02:17:35 UTC    
lz4-1.9.2-1.ph3.x86_64.rpm , sha256 : c75c274d4db49dfc4e08a973c6f58bf6b2ea858c203ff249cab6222adb6beb98 , size : 253K , build_date : Thu, 23 Apr 2020 02:17:35 UTC    
lz4-devel-1.9.2-1.ph3.x86_64.rpm , sha256 : c49a4935ba3ded87acf426f6648402d5fcce6aed45a7e0c6f08ec1ccacdb52e7 , size : 143K , build_date : Thu, 23 Apr 2020 02:17:35 UTC    
lz4-debuginfo-1.9.2-1.ph3.x86_64.rpm , sha256 : a12af6792c2003eb536859223ad314687b4b7ee4ed3a04baa845ba3981a95984 , size : 17K , build_date : Thu, 23 Apr 2020 02:17:35 UTC    
unzip-debuginfo-6.0-15.ph3.x86_64.rpm , sha256 : 63c6843b82a8e28b73bf4b02f9f772eb8ae4499636307cb41ee24c3cc53eb411 , size : 486K , build_date : Thu, 23 Apr 2020 02:17:19 UTC    
unzip-6.0-15.ph3.x86_64.rpm , sha256 : 856ac5fdc22e2bf6c343ca5dbabc3d529df0ffb582dfa663fa54baa830eb3c7c , size : 135K , build_date : Thu, 23 Apr 2020 02:17:19 UTC    
unzip-debuginfo-6.0-15.ph3.x86_64.rpm , sha256 : 63c6843b82a8e28b73bf4b02f9f772eb8ae4499636307cb41ee24c3cc53eb411 , size : 486K , build_date : Thu, 23 Apr 2020 02:17:19 UTC    
unzip-6.0-15.ph3.x86_64.rpm , sha256 : 856ac5fdc22e2bf6c343ca5dbabc3d529df0ffb582dfa663fa54baa830eb3c7c , size : 135K , build_date : Thu, 23 Apr 2020 02:17:19 UTC    
ansible-2.8.10-2.ph3.noarch.rpm , sha256 : e40aec1b45d5a086ec0339cb614aa18004ad33d0a896e41b05916522280a897a , size : 21M , build_date : Thu, 23 Apr 2020 02:23:19 UTC    
ansible-2.8.10-2.ph3.noarch.rpm , sha256 : e40aec1b45d5a086ec0339cb614aa18004ad33d0a896e41b05916522280a897a , size : 21M , build_date : Thu, 23 Apr 2020 02:23:19 UTC    

