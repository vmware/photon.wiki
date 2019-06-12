# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0018    
Type : Security   
Severity : {'Critical', 'Important'}    
Issued on : 2019-06-12   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'go', 'glib', 'sqlite'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
glib - ['[CVE-2019-12450](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12450)']    
sqlite - ['[CVE-2019-8457](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-8457)']    
### Important    
go - ['[CVE-2018-16875](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16875)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
go-debuginfo-1.9.7-2.ph3.x86_64.rpm , sha256 : 69f088749e79efe0cf26e84c1d81f925543541dc826994c2ce7e1c2750f2ab64 , size : 11M , build_date : Wed, 12 Jun 2019 03:47:53 UTC    
go-1.9.7-2.ph3.x86_64.rpm , sha256 : 015f806c112dfbf9132c38d64d76c65d2fa99f550f3b497793b677835aeb5243 , size : 66M , build_date : Wed, 12 Jun 2019 03:47:53 UTC    
glib-2.58.0-3.ph3.x86_64.rpm , sha256 : 57ec49969f0649cdc221ddde75b19628983d098ec7552a1a3de0cbc6e17f093f , size : 1.3M , build_date : Wed, 12 Jun 2019 03:45:44 UTC    
glib-debuginfo-2.58.0-3.ph3.x86_64.rpm , sha256 : a8e306baa36973a45840ba46deac7b2de65fe5288838ba4d731b39dbb0dcc624 , size : 6.3M , build_date : Wed, 12 Jun 2019 03:45:44 UTC    
glib-devel-2.58.0-3.ph3.x86_64.rpm , sha256 : b27e9ef252967e47f5c370ee14e0e303b02ab414e0c7f9c1f325b51c9a2237e6 , size : 3.1M , build_date : Wed, 12 Jun 2019 03:45:44 UTC    
glib-schemas-2.58.0-3.ph3.x86_64.rpm , sha256 : 81b59ba8a9eab153e980f5dd449409947d2403ecee932b5bae32208765d4ed2e , size : 37K , build_date : Wed, 12 Jun 2019 03:45:44 UTC    
sqlite-3.27.2-3.ph3.x86_64.rpm , sha256 : e238e501ad7a50088cae9faf5b417d01ab8e247cbeea40bd706106eedc36a06a , size : 706K , build_date : Wed, 12 Jun 2019 03:43:35 UTC    
sqlite-libs-3.27.2-3.ph3.x86_64.rpm , sha256 : 0810f2c16482fb513db5072ca9b40a8009c317d3a996f2a002492c8ea3a5c792 , size : 601K , build_date : Wed, 12 Jun 2019 03:43:35 UTC    
sqlite-debuginfo-3.27.2-3.ph3.x86_64.rpm , sha256 : f2a759cbffecca7c0d7461bc44a7d82a28651c6917e4ffe5a38fbaaa9ab72a25 , size : 5.1M , build_date : Wed, 12 Jun 2019 03:43:35 UTC    
sqlite-devel-3.27.2-3.ph3.x86_64.rpm , sha256 : 27ad5af0428b4945c0f312ffff2fa30c34806edd1e55f141c4e232b3645bd498 , size : 155K , build_date : Wed, 12 Jun 2019 03:43:35 UTC    
