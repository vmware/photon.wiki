# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0200    
Type : Security    
Severity : {'Low', 'Important', 'Critical'}    
Issued on : 2020-01-14    
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'sqlite', 'yarn', 'apache-tomcat'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
sqlite - ['[CVE-2019-20218](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20218)']    
apache-tomcat - ['[CVE-2019-17563](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17563)']    
### Important    
sqlite - ['[CVE-2019-19880](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19880)']    
yarn - ['[CVE-2019-10773](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10773)']    
apache-tomcat - ['[CVE-2019-12418](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12418)']    
### Moderate    
sqlite - ['[CVE-2019-19645](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-19645)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
sqlite-devel-3.30.1-1.ph2.x86_64.rpm , sha256 : acfbdb3ff68bfecd44b3b354aa68e579c232b00966251bc3beac201d078851d6 , size : 157K , build_date : Thu, 09 Jan 2020 02:47:52 UTC    
sqlite-libs-3.30.1-1.ph2.x86_64.rpm , sha256 : b9c1f77f771ee3fadde76349f78fcb502cf456263814c7747334223deef6a5b7 , size : 612K , build_date : Thu, 09 Jan 2020 02:47:52 UTC    
sqlite-3.30.1-1.ph2.x86_64.rpm , sha256 : 2011910bdd513183587c2531df80afc94832ab3df1f79b091bc62dfd6a579d46 , size : 727K , build_date : Thu, 09 Jan 2020 02:47:52 UTC    
sqlite-3.30.1-1.ph2.src.rpm , sha256 : cc161b2c1f88f49ac897529876d9ba05a68ea719b91be9be8fcb971bbaaffab5 , size : 2.8M , build_date : Thu, 09 Jan 2020 02:47:52 UTC    
sqlite-debuginfo-3.30.1-1.ph2.x86_64.rpm , sha256 : 02a04eff8f04fd79eac924c899c124cf0e4457691f18a441b3ca0e4decddf52a , size : 5.2M , build_date : Thu, 09 Jan 2020 02:47:52 UTC    
yarn-1.10.1-5.ph2.x86_64.rpm , sha256 : 150cff04e634c0f462c599efe8266a6f9cdb278c272f60e839bf14ff19583729 , size : 32M , build_date : Thu, 09 Jan 2020 03:03:57 UTC    
yarn-1.10.1-5.ph2.src.rpm , sha256 : ed5a4a98878033c3297c7ff27ca958d56354cc0a6b638c67d56b08d7ac2c06db , size : 102M , build_date : Thu, 09 Jan 2020 03:03:57 UTC    
apache-tomcat-8.5.50-1.ph2.noarch.rpm , sha256 : 54616c29b2b7efce46d3be0c3f135b5b3a1cebb3fb8619340083a2946b1f31e6 , size : 8.0M , build_date : Thu, 09 Jan 2020 02:53:09 UTC    
apache-tomcat-8.5.50-1.ph2.src.rpm , sha256 : 61bd2492e3ab9d4503ad6684a4e297584d31fbb46c6d83ce22d83b15f051d452 , size : 14M , build_date : Thu, 09 Jan 2020 02:53:09 UTC    
