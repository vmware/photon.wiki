# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0229    
Type : Security   
Severity : {'Important', 'Critical', 'Moderate'}    
Issued on : 2020-04-14   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'envoy', 'PyYAML', 'gnupg', 'zsh', 'kubernetes'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
PyYAML - ['[CVE-2020-1747](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1747)']    
envoy - ['[CVE-2020-8664](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8664)']    
### Important    
gnupg - ['[CVE-2019-14855](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14855)']    
kubernetes - ['[CVE-2020-8552](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8552)']    
zsh - ['[CVE-2019-20044](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20044)']    
envoy - ['[CVE-2019-15226](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15226)', '[CVE-2019-18836](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18836)', '[CVE-2020-8659](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8659)', '[CVE-2020-8661](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8661)', '[CVE-2019-18838](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18838)', '[CVE-2019-15225](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15225)']    
### Moderate    
kubernetes - ['[CVE-2019-11250](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11250)', '[CVE-2019-11251](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11251)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
envoy-1.13.1-1.ph2.x86_64.rpm , sha256 : 93ff1e380104a2752a8fd3d721112358ff994e06aba516a5256788b67c8846cc , size : 23M , build_date : Tue, 14 Apr 2020 10:14:30 UTC    
envoy-debuginfo-1.13.1-1.ph2.x86_64.rpm , sha256 : f688f75ef55b4ac7e71f7ab6322d0cf1991bf67a4f0c551f41831507c46b4a63 , size : 8.5M , build_date : Tue, 14 Apr 2020 10:14:30 UTC    
PyYAML-3.12-6.ph2.x86_64.rpm , sha256 : c20de3c6fa6b0eec655cecb2d5cfc910e320260430d84f8ab96d241954a555ad , size : 198K , build_date : Tue, 14 Apr 2020 09:17:13 UTC    
PyYAML-debuginfo-3.12-6.ph2.x86_64.rpm , sha256 : 3059fb4af9880cb21af55199d3061a54afbf7cf8a8a42048f801d103b3fc35ad , size : 571K , build_date : Tue, 14 Apr 2020 09:17:13 UTC    
python3-PyYAML-3.12-6.ph2.x86_64.rpm , sha256 : f8911059763f8dbf96af9115fc77b66b9ef88ea6d44de02d842ab172f71b3e3b , size : 192K , build_date : Tue, 14 Apr 2020 09:17:13 UTC    
gnupg-debuginfo-2.2.18-1.ph2.x86_64.rpm , sha256 : dc9d0b958126783f22f483ccf1724d004c90e309a5e63754d4edfba0cbc3ec75 , size : 8.1M , build_date : Tue, 14 Apr 2020 09:57:44 UTC    
gnupg-2.2.18-1.ph2.x86_64.rpm , sha256 : 94ffb415b104c88189e0c613f16a053a4b28c7e963926630664ba686697238ea , size : 4.1M , build_date : Tue, 14 Apr 2020 09:57:44 UTC    
zsh-5.8-1.ph2.x86_64.rpm , sha256 : d2fd740596fc9f56439b6dff891edf5fa6934b800d5e81b6ce72358c3ca5774f , size : 3.3M , build_date : Tue, 14 Apr 2020 09:57:55 UTC    
zsh-debuginfo-5.8-1.ph2.x86_64.rpm , sha256 : 9b306ea982f4dc963e983ac14e94669dd71664673889bf7dfdd05d700fd5a898 , size : 1.9M , build_date : Tue, 14 Apr 2020 09:57:55 UTC    
zsh-html-5.8-1.ph2.x86_64.rpm , sha256 : d1d6b4862ddda8477fa7265027ccb060d1e01cdc86d78b9086940468c18da112 , size : 598K , build_date : Tue, 14 Apr 2020 09:57:55 UTC    
kubernetes-kubectl-extras-1.12.10-3.ph2.x86_64.rpm , sha256 : 0348d7c4ac3db9b6a92a313b7717fbb8e0a32917f2498350d930a4d488f492af , size : 51M , build_date : Tue, 14 Apr 2020 09:57:06 UTC    
kubernetes-debuginfo-1.12.10-3.ph2.x86_64.rpm , sha256 : d8ac911fa526fbbad63235a4f2ab3c879732292b09f25fe798ecebbce7a575f4 , size : 139M , build_date : Tue, 14 Apr 2020 09:57:06 UTC    
kubernetes-pause-1.13.12-1.ph2.x86_64.rpm , sha256 : 4497bfacbf1066567b0bdd64647f528d9c28ada002ac9b6c1960e62de0bc4a7d , size : 281K , build_date : Tue, 14 Apr 2020 09:53:43 UTC    
kubernetes-kubectl-extras-1.14.10-1.ph2.x86_64.rpm , sha256 : 2e5e6328e1306b75810705e525ec3d1976362b9747936f59adcabb48ee5a1c94 , size : 36M , build_date : Tue, 14 Apr 2020 09:51:57 UTC    
kubernetes-kubeadm-1.12.10-3.ph2.x86_64.rpm , sha256 : 0c67fbb616aba9d5d3246bceaebd44f85e8d6b0292b820b15951cfde6721f437 , size : 11M , build_date : Tue, 14 Apr 2020 09:57:06 UTC    
kubernetes-1.13.12-1.ph2.x86_64.rpm , sha256 : fe4871da5f96a6415828df47d74ee6556daaa3d383d7eef0fe79732c6d225707 , size : 181M , build_date : Tue, 14 Apr 2020 09:53:43 UTC    
kubernetes-kubeadm-1.14.10-1.ph2.x86_64.rpm , sha256 : d4359bb9da2dad47021015337da1843ca546d4a6d553a271601ddfba73856a18 , size : 11M , build_date : Tue, 14 Apr 2020 09:51:57 UTC    
kubernetes-pause-1.14.10-1.ph2.x86_64.rpm , sha256 : ccafd7baeb04bece8c668df75f6d23cf94309e3d2fdca74e1544f1b1fc817e8a , size : 281K , build_date : Tue, 14 Apr 2020 09:51:57 UTC    
kubernetes-pause-1.12.10-3.ph2.x86_64.rpm , sha256 : 650a6ac989ef7536c2a3f5989405770ec24b16f73d2e885e8befb60be40921e8 , size : 282K , build_date : Tue, 14 Apr 2020 09:57:06 UTC    
kubernetes-1.12.10-3.ph2.x86_64.rpm , sha256 : da0bcfce828d7b84414f660ff59877b6a6a4d6caa0b99524191c99da39d5d278 , size : 186M , build_date : Tue, 14 Apr 2020 09:57:06 UTC    
kubernetes-kubeadm-1.13.12-1.ph2.x86_64.rpm , sha256 : fe10d56ea015ad970322bd4fb5c9d9ec4bfc724f333ac8a29e10d7987f90e6d6 , size : 11M , build_date : Tue, 14 Apr 2020 09:53:43 UTC    
kubernetes-1.14.10-1.ph2.x86_64.rpm , sha256 : bb0eeeed0cd877ef38a207ca410dbfec290ce8375c33fd43214045ad0a9cdf4a , size : 184M , build_date : Tue, 14 Apr 2020 09:51:57 UTC    
kubernetes-kubectl-extras-1.13.12-1.ph2.x86_64.rpm , sha256 : 13ce5f9d863c3e4357f387b860417fdea9e3792a6450c13d7f7a352222165af8 , size : 35M , build_date : Tue, 14 Apr 2020 09:53:43 UTC   
