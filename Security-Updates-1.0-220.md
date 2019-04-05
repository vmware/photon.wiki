# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0220    
Type : Security   
Severity : {'Critical', 'Important', 'Moderate'}    
Issued on : 2019-03-29   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'systemd', 'haproxy', 'libssh2', 'python2', 'cairo'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
python2 - ['[CVE-2019-9948](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9948)']    
### Important    
libssh2 - ['[CVE-2019-3855](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3855)']    
systemd - ['[CVE-2018-6954](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6954)']    
haproxy - ['[CVE-2018-20102](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20102)', '[CVE-2018-20103](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20103)']    
### Moderate    
cairo - ['[CVE-2019-6461](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6461)', '[CVE-2018-18064](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18064)', '[CVE-2019-6462](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6462)', '[CVE-2018-19876](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-19876)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
systemd-228-52.ph1.x86_64.rpm , sha256 : 0f2e3d6437e0af110f13746afa1517ddf636e787f6b22fd973bdd94908ab7619 , size : 13M , build_date : Fri, 29 Mar 2019 10:17:31 UTC    
systemd-debuginfo-228-52.ph1.x86_64.rpm , sha256 : 45361c67dba22111ab28a67f29150c48d625ce43a18c27e1bdec654d78c065c1 , size : 67M , build_date : Fri, 29 Mar 2019 10:17:31 UTC    
haproxy-debuginfo-1.8.14-3.ph1.x86_64.rpm , sha256 : a2e10ffd30d818639607de2a721627ff55ead62af4822a63e8e739a922b72d96 , size : 3.9M , build_date : Fri, 29 Mar 2019 10:21:47 UTC    
haproxy-doc-1.8.14-3.ph1.x86_64.rpm , sha256 : c5f0f08b5317f5b4a812f6c92ecaa224d443420ad945e16fb314ea6f43adf316 , size : 363K , build_date : Fri, 29 Mar 2019 10:21:47 UTC    
haproxy-1.8.14-3.ph1.x86_64.rpm , sha256 : 6f7af896fb0c94aabf3b3a6818348234cc1ec7d828b034a4ea60dba79c3dcd4d , size : 658K , build_date : Fri, 29 Mar 2019 10:21:47 UTC    
libssh2-1.8.0-2.ph1.x86_64.rpm , sha256 : 657bdbde06cfd4303e12c5d0a78075ca9d8ed046d0ed84b3bb9bc78025f19f4a , size : 88K , build_date : Fri, 29 Mar 2019 10:15:06 UTC    
libssh2-debuginfo-1.8.0-2.ph1.x86_64.rpm , sha256 : d67c3c2ca075bc36c68075eda49a275ea08ccf7936139e19ff066dae2b2757c9 , size : 408K , build_date : Fri, 29 Mar 2019 10:15:06 UTC    
libssh2-devel-1.8.0-2.ph1.x86_64.rpm , sha256 : 5145d338b5ac44670c1932dd5da9d099225668b462c90fdd3dbd0f4fdee34cd7 , size : 131K , build_date : Fri, 29 Mar 2019 10:15:06 UTC    
python2-tools-2.7.15-5.ph1.x86_64.rpm , sha256 : 8d2c03ee1a156af0eac8f0ae10d8a0c542ce8b7bbf1dd9615f929683ce3c8437 , size : 15K , build_date : Fri, 29 Mar 2019 10:13:35 UTC    
python2-libs-2.7.15-5.ph1.x86_64.rpm , sha256 : 73e391908d3b08859aae78d7fbf1d36aea9c460ce624108cb414cf23df303256 , size : 5.6M , build_date : Fri, 29 Mar 2019 10:13:35 UTC    
python2-2.7.15-5.ph1.x86_64.rpm , sha256 : 78123496e66f734b5bcb68b6fe27aae78beb363fb6d347e362d787032dfd73fb , size : 773K , build_date : Fri, 29 Mar 2019 10:13:35 UTC    
python2-devel-2.7.15-5.ph1.x86_64.rpm , sha256 : fbaa0e3e0f35dc183a3bb234e923ace762f4a577e94c9a42e5a41b4e9efd3df5 , size : 1.1M , build_date : Fri, 29 Mar 2019 10:13:35 UTC    
python2-debuginfo-2.7.15-5.ph1.x86_64.rpm , sha256 : 7bf5e160ff3e66be61a4897d217b1c473021294cba530d492476b33d4aec0da8 , size : 5.4M , build_date : Fri, 29 Mar 2019 10:13:35 UTC    
cairo-1.16.0-1.ph1.x86_64.rpm , sha256 : 229ea2549360bfe1ee658865c7ca6f210fb4e043cd8bef4ced4284263980a15c , size : 960K , build_date : Fri, 29 Mar 2019 10:15:27 UTC    
cairo-debuginfo-1.16.0-1.ph1.x86_64.rpm , sha256 : 4e57a86da04a4839b9f01dcc64b12e0748ffb16c1ae9c7a5626134fdf94b19b7 , size : 67K , build_date : Fri, 29 Mar 2019 10:15:27 UTC    
cairo-devel-1.16.0-1.ph1.x86_64.rpm , sha256 : 5f7a041669c98296bf0e7e417ce7534f03c9241244fd3789c86cf9115d7c016e , size : 41K , build_date : Fri, 29 Mar 2019 10:15:27 UTC    

