# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0037    
Type : Security   
Severity : {'Critical', 'Moderate', 'Important'}    
Issued on : 2019-11-01   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'e2fsprogs', 'libxslt', 'go', 'file'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
libxslt - ['[CVE-2019-18197](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18197)']    
file - ['[CVE-2019-18218](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18218)']    
### Important    
go - ['[CVE-2019-16276](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-16276)']    
### Moderate    
e2fsprogs - ['[CVE-2019-5094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-5094)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
e2fsprogs-debuginfo-1.44.3-3.ph3.x86_64.rpm , sha256 : f2365658d8596726ab6af27a2aeec8a3be7ff0f46f3bc1389948674cb30ce657 , size : 115K , build_date : Thu, 31 Oct 2019 05:48:41 UTC    
e2fsprogs-devel-1.44.3-3.ph3.x86_64.rpm , sha256 : e6d0680ff8e1438b9ea49b61a5c9c08564f0eae3deaa9354e463b005b315bca3 , size : 267K , build_date : Thu, 31 Oct 2019 05:48:41 UTC    
e2fsprogs-libs-1.44.3-3.ph3.x86_64.rpm , sha256 : 43b1e86b82c57f7ab6cb54a476d5ec4eed7bb226570d1e274c30d45ff9e4ac02 , size : 29K , build_date : Thu, 31 Oct 2019 05:48:41 UTC    
e2fsprogs-lang-1.44.3-3.ph3.x86_64.rpm , sha256 : 9babdee17dc3306c63302102b05a0f95bcf9f2505777a812a0eac7b0a37b14d5 , size : 935K , build_date : Thu, 31 Oct 2019 05:48:41 UTC    
e2fsprogs-1.44.3-3.ph3.x86_64.rpm , sha256 : 6734081d5aede8787a7795b349fa305a6ba641a1212f6cb1575fcc2f52d1240e , size : 733K , build_date : Thu, 31 Oct 2019 05:48:41 UTC    
e2fsprogs-lang-1.44.3-3.ph3.aarch64.rpm , sha256 : 210e2cc3182dc0360511952c5a7ebf86a7451e995b0e5d8eca7c963f6f70eec8 , size : 935K , build_date : Thu, 31 Oct 2019 06:17:13 UTC    
e2fsprogs-debuginfo-1.44.3-3.ph3.aarch64.rpm , sha256 : 9bb4cafc9b7ed538997de8889f52bb38b8a663540d67dd256ec6dfddf638e3d0 , size : 118K , build_date : Thu, 31 Oct 2019 06:17:13 UTC    
e2fsprogs-devel-1.44.3-3.ph3.aarch64.rpm , sha256 : d7e53989f4a7f317f2db6dee1b915779f22f389a0630a385899600d56bbad821 , size : 257K , build_date : Thu, 31 Oct 2019 06:17:13 UTC    
e2fsprogs-libs-1.44.3-3.ph3.aarch64.rpm , sha256 : 167f89f5707a9e91197372e0807f7912ce7552a3deab4582f9ed96af69f069b4 , size : 26K , build_date : Thu, 31 Oct 2019 06:17:13 UTC    
e2fsprogs-1.44.3-3.ph3.aarch64.rpm , sha256 : 7da3e05e22a7f5192f6753db179daddbfe2be7ed04547b1fb7f0b37647a0e9fb , size : 647K , build_date : Thu, 31 Oct 2019 06:17:13 UTC    
libxslt-1.1.32-5.ph3.x86_64.rpm , sha256 : b04c84f94ceb32702ae2747ce4e88b862ae12172cfe94dfa4c4bde1440fef458 , size : 172K , build_date : Thu, 31 Oct 2019 05:52:22 UTC    
libxslt-devel-1.1.32-5.ph3.x86_64.rpm , sha256 : 46a182cdb4dab68758ad81a136fb7d7df81f746620701255201f2a45dc8654d9 , size : 346K , build_date : Thu, 31 Oct 2019 05:52:22 UTC    
libxslt-debuginfo-1.1.32-5.ph3.x86_64.rpm , sha256 : 5c4faf5422d19e0649849100b1bd8a4502d180c5449e8d4b0f43db1613e4d2a5 , size : 695K , build_date : Thu, 31 Oct 2019 05:52:22 UTC    
libxslt-1.1.32-5.ph3.aarch64.rpm , sha256 : 5b5fb040dfc72fe50232c0dd25bdb808373d39496a04d52c5e64bd44d59a46da , size : 155K , build_date : Thu, 31 Oct 2019 06:30:30 UTC    
libxslt-debuginfo-1.1.32-5.ph3.aarch64.rpm , sha256 : d195443e18b894e5fdfa06c17cded974ae10e110bf0e239257ecfbada4fcfad2 , size : 710K , build_date : Thu, 31 Oct 2019 06:30:30 UTC    
libxslt-devel-1.1.32-5.ph3.aarch64.rpm , sha256 : 6a757b8d6cd5f4db69e913de3f2d3e576660f0ad6d8be9d01fa84db2c5412bdb , size : 346K , build_date : Thu, 31 Oct 2019 06:30:30 UTC    
go-1.13.3-1.ph3.x86_64.rpm , sha256 : 008a00b84974f75dfd3b864f64a855943041c8742b22f2644c2e74339144d6f2 , size : 119M , build_date : Thu, 31 Oct 2019 05:53:19 UTC    
go-1.13.3-1.ph3.aarch64.rpm , sha256 : 973cd03e4dbd70ae1f7c5a048afa809c4831fcc446055cda6bda63ab4d09552a , size : 114M , build_date : Thu, 31 Oct 2019 06:30:28 UTC    
file-debuginfo-5.34-2.ph3.x86_64.rpm , sha256 : 1a71fe45354ab35f34bff0b69f016be54ada7885bd28ccb21148180a4dd17014 , size : 291K , build_date : Thu, 31 Oct 2019 05:40:28 UTC    
file-5.34-2.ph3.x86_64.rpm , sha256 : b697e4e74082a96f0dc735bc489df0475705aecff2dde1f29b1d76fd6931a7d4 , size : 34K , build_date : Thu, 31 Oct 2019 05:40:28 UTC    
file-libs-5.34-2.ph3.x86_64.rpm , sha256 : 88b031478ec2044dc8fbfe04c59c190a6de9296c739af5e80ff0d13394e683e7 , size : 333K , build_date : Thu, 31 Oct 2019 05:40:28 UTC    
file-devel-5.34-2.ph3.x86_64.rpm , sha256 : f3af31f71fc0b3809afdd24ca05c85b4b55cc3305a8e0eafb5706100b169caa3 , size : 14K , build_date : Thu, 31 Oct 2019 05:40:28 UTC    
file-libs-5.34-2.ph3.aarch64.rpm , sha256 : 6bedf6a785ecb738673abc426e17d007cda3b8e17382022f691f8cd752c3f632 , size : 330K , build_date : Thu, 31 Oct 2019 05:57:34 UTC    
file-devel-5.34-2.ph3.aarch64.rpm , sha256 : c11af42fb944a9f52eff9692e77ae36f15bd1776254187467478d0ca53be1855 , size : 14K , build_date : Thu, 31 Oct 2019 05:57:34 UTC    
file-5.34-2.ph3.aarch64.rpm , sha256 : a3d94d6089a5f0944657792e80eae9eadfcba4601476192748655c8263a94155 , size : 34K , build_date : Thu, 31 Oct 2019 05:57:34 UTC    
file-debuginfo-5.34-2.ph3.aarch64.rpm , sha256 : b845228960bf225299b107d1cf6db6b3ccdb69ed5684b8444805599ab568cebf , size : 299K , build_date : Thu, 31 Oct 2019 05:57:34 UTC    
