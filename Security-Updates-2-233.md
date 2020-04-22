# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0233    
Type : Security   
Severity : {'Moderate', 'Important'}    
Issued on : 2020-04-21   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'nettle', 'ansible', 'nxtgn-openssl'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
ansible - ['[CVE-2020-1733](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1733)']    
nxtgn-openssl - ['[CVE-2020-1967](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1967)']    
### Moderate    
ansible - ['[CVE-2020-1739](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1739)']   
nettle - ['[CVE-2018-16869](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16869)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
nettle-debuginfo-3.4.1-1.ph2.x86_64.rpm , sha256 : 6713569bae3a251710a43a3381ca954c10838f1b1ab272e90dce93f181128942 , size : 229K , build_date : Tue, 21 Apr 2020 13:41:43 UTC    
nettle-3.4.1-1.ph2.x86_64.rpm , sha256 : 6aab6b3f43b7269e982870d7b4e64aff05c2a49bfce638ca6f59bc92b1ba4bc2 , size : 301K , build_date : Tue, 21 Apr 2020 13:41:43 UTC    
nettle-devel-3.4.1-1.ph2.x86_64.rpm , sha256 : c35518be41bf91191d3882c800f5c4e677d0535419b74511a1af0d6b4d1b2f64 , size : 53K , build_date : Tue, 21 Apr 2020 13:41:43 UTC    
ansible-2.7.16-2.ph2.noarch.rpm , sha256 : 096d315e3978c4fe0723e4f879c1f7c8610f3b48266b06712bd9c711bbbc6c65 , size : 15M , build_date : Tue, 21 Apr 2020 13:45:21 UTC    
nxtgn-openssl-c_rehash-1.1.1d-3.ph2.x86_64.rpm , sha256 : 165a9b4a71a4a513b104812ca8503d9d195b0d542935c810c6108e0740bec7a5 , size : 9.3K , build_date : Tue, 21 Apr 2020 13:47:32 UTC    
nxtgn-openssl-1.1.1d-3.ph2.x86_64.rpm , sha256 : afe94b0f9e44def418a818ddcb1bb47c3b9987fca31080e988da0426da6d335f , size : 1.9M , build_date : Tue, 21 Apr 2020 13:47:32 UTC    
nxtgn-openssl-debuginfo-1.1.1d-3.ph2.x86_64.rpm , sha256 : 7fa1b146f6aea70e3d4015cb6d7baa371755227bc14d0becdd36be89cb7417ef , size : 6.6M , build_date : Tue, 21 Apr 2020 13:47:32 UTC    
nxtgn-openssl-devel-1.1.1d-3.ph2.x86_64.rpm , sha256 : efde57259e1a1be70aef15120d89b19ac43e469557b80a3e5e4817400a9851cc , size : 2.1M , build_date : Tue, 21 Apr 2020 13:47:32 UTC    
nxtgn-openssl-perl-1.1.1d-3.ph2.x86_64.rpm , sha256 : 48c0141471ea5b757408614eb02152a8ac5a7843b3223b937a0f2b9841805235 , size : 12K , build_date : Tue, 21 Apr 2020 13:47:32 UTC    
