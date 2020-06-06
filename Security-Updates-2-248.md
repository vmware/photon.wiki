# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0248    
Type : Security   
Severity : {'Critical', 'Important'}    
Issued on : 2020-06-02   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'glibc', 'apache-tomcat'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
apache-tomcat - ['[CVE-2020-9484](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-9484)']    
### Important    
glibc - ['[CVE-2020-1752](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1752)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
glibc-2.26-18.ph2.x86_64.rpm , sha256 : c25c4b1f77f47bfbb63362c3f5e1a71451e33a6c6d9e03df275ea53b725f1bee , size : 3.4M , build_date : Tue, 02 Jun 2020 02:51:13 UTC    
glibc-tools-2.26-18.ph2.x86_64.rpm , sha256 : 671a6ebbc37d091658cc9539753658d9880ee3cda9fc330c4280f376a21d0653 , size : 392K , build_date : Tue, 02 Jun 2020 02:51:13 UTC    
glibc-nscd-2.26-18.ph2.x86_64.rpm , sha256 : 0bb114c03e67654d80eb694369fa51bd02ee322b9bfe5d41950338657736a02b , size : 80K , build_date : Tue, 02 Jun 2020 02:51:13 UTC    
glibc-devel-2.26-18.ph2.x86_64.rpm , sha256 : 599bded1201f4a800577da299986396f97e6d56059d076b8f10062633b5fe95f , size : 3.0M , build_date : Tue, 02 Jun 2020 02:51:13 UTC    
glibc-iconv-2.26-18.ph2.x86_64.rpm , sha256 : 047e20dab327cea1d3fa3157d297326616501123067aa9825f724fde788c8238 , size : 2.6M , build_date : Tue, 02 Jun 2020 02:51:13 UTC    
glibc-i18n-2.26-18.ph2.x86_64.rpm , sha256 : aa908412ace3fd7ff8773f69946a4f6c759bd985bc1a4eab3bf33ca7d17cdc11 , size : 3.4M , build_date : Tue, 02 Jun 2020 02:51:13 UTC    
glibc-lang-2.26-18.ph2.x86_64.rpm , sha256 : 69cd4c7d625e983b678b97c0a26d8afd9f7bb807f97179176fd224a8038a4af5 , size : 1.4M , build_date : Tue, 02 Jun 2020 02:51:13 UTC    
apache-tomcat-8.5.51-2.ph2.noarch.rpm , sha256 : e57a6a855d1c9011d0e7d2e793f884468abb94f4af8570aba777d5053ad2f53d , size : 8.0M , build_date : Tue, 02 Jun 2020 03:10:20 UTC    

