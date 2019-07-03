# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0242    
Type : Security   
Severity : {'Critical', 'Low'}    
Issued on : 2019-06-28   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'kubernetes', 'binutils', 'bzip2'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
bzip2 - ['[CVE-2019-12900](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12900)']    
### Low   
kubernetes - ['[CVE-2019-11244](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11244)']   
binutils - ['[CVE-2018-20671](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20671)', '[CVE-2018-20623](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20623)', '[CVE-2018-20651](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20651)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
kubernetes-1.12.7-2.ph1.x86_64.rpm , sha256 : 339f1f32423c56dc6c5a9847e048169bcc1f3142ac2615bfefba58d5f9de119f , size : 188M , build_date : Fri, 28 Jun 2019 04:12:55 UTC    
kubernetes-kubectl-extras-1.12.7-2.ph1.x86_64.rpm , sha256 : 34cd51653c426b417a05a3b9c5aaa00059f6d016f6e8ebafcc45cc53871f1c8c , size : 50M , build_date : Fri, 28 Jun 2019 04:12:55 UTC    
kubernetes-kubeadm-1.12.7-2.ph1.x86_64.rpm , sha256 : 2a6bafdf74284dc98df0493939fe96add90173f923dd4873d1173d95c2db6ec6 , size : 11M , build_date : Fri, 28 Jun 2019 04:12:55 UTC    
kubernetes-debuginfo-1.12.7-2.ph1.x86_64.rpm , sha256 : b41d7c386551b02c2470fb01e4d0672b0dd428ee3f191263dc75b01cfc74bc8a , size : 122M , build_date : Fri, 28 Jun 2019 04:12:55 UTC    
kubernetes-pause-1.12.7-2.ph1.x86_64.rpm , sha256 : c5f1f5db1511f69b19989091ea7c92a00027a2b59c9edb69876ee1736bfd1747 , size : 316K , build_date : Fri, 28 Jun 2019 04:12:55 UTC    
binutils-debuginfo-2.31-8.ph1.x86_64.rpm , sha256 : 55ff08300bf4e3b4bde25edfe547a44f993ef8c26e57cdba63911818de7d9849 , size : 44M , build_date : Fri, 28 Jun 2019 04:01:49 UTC    
binutils-2.31-8.ph1.x86_64.rpm , sha256 : dc74c37df94cc9e7e3be52e4c95921063ee8f7918fd88e18f76a3734cb97cca0 , size : 8.2M , build_date : Fri, 28 Jun 2019 04:01:49 UTC    
binutils-devel-2.31-8.ph1.x86_64.rpm , sha256 : ab8b66b076c9ac6eccc2600016de68f331113cf4f9ceb7dd18f65f5350cfc1c3 , size : 755K , build_date : Fri, 28 Jun 2019 04:01:49 UTC    
bzip2-1.0.6-7.ph1.x86_64.rpm , sha256 : 855d9b58da236a51143e8e248617c005b5c716c56b9b7d97f4f58829f51729f7 , size : 522K , build_date : Fri, 28 Jun 2019 04:03:09 UTC    
bzip2-debuginfo-1.0.6-7.ph1.x86_64.rpm , sha256 : aa51d70ed73ad3353e1eed8a9fc887b5334aaabc6b1e1d72a3317d2bccbd0982 , size : 190K , build_date : Fri, 28 Jun 2019 04:03:09 UTC    
bzip2-devel-1.0.6-7.ph1.x86_64.rpm , sha256 : 0641e5a88695ae4fb14c196bd47ab8272e5b70a33fceb69efae23c4ebd5354fb , size : 8.7K , build_date : Fri, 28 Jun 2019 04:03:09 UTC    
