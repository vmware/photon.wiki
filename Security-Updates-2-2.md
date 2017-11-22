# [Critical] Photon OS Security Update


## Summary
Advisory ID: PHSA-2017-0045   
Type : Security   
Severity : [Critical,Important,Moderate,Low]   
Issued on : 2017-Nov-17  
Affected versions : PhotonOS 2.0   

## Details
An update of [go,curl,libtiff,systemd,bash] packages for PhotonOS has been released.   

## Affected Packages:

### [Critical]
go - [CVE-2017-15041](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15041)

### [Important]
curl - [CVE-2017-1000254](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000254)  
systemd - [CVE-2017-15908](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15908)  

### [Moderate]
curl - [[CVE-2017-1000101](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000101) [CVE-2017-1000099](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000099) [CVE-2017-1000100](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000100)

### [Low]
libtiff - [CVE-2017-12944](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-12944)     
bash - [CVE-2016-9401](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2016-9401)      

## Solution
Install the update packages ( tdnf update package_name )


## Updated Packages Information
go-1.9.1-1.ph2.x86_64.rpm , sha256 : c2eec13f993824eb732f7b3ebf45c0403dc29a40054a70c4069d110fb87cce14 , size : 66M , date : 2017-11-17    
go-debuginfo-1.9.1-1.ph2.x86_64.rpm , sha256 : 4dacffc1bc122bd4ad98b8d6640a046d33ace5e9568d1a5057aefab8e456d855 , size : 11M , date : 2017-11-18    
curl-7.54.1-3.ph2.x86_64.rpm , sha256 : cc52bdd78056c8dce07ca3e5d755df543370e7b6e581a84ddf43d6111c67000e , size : 169K , date : 2017-11-17    
curl-debuginfo-7.54.1-3.ph2.x86_64.rpm , sha256 : baf81a0f8d9ffe0ef8340173865985f53a5d95f8f65fa28fc974aeaef2f09b19 , size : 33K , date : 2017-11-17    
curl-devel-7.54.1-3.ph2.x86_64.rpm , sha256 : aae03304d62fd898a1f8b5c3b55966aa8dba1a1b20a14b0ad91afb32fdb397b5 , size : 609K , date : 2017-11-17   
curl-libs-7.54.1-3.ph2.x86_64.rpm , sha256 : ce8e7c7b03c738c15f0f9778e2ef20af893940a46ecb579346552d46c6307d45 , size : 244K , date : 2017-11-17   
libtiff-4.0.8-5.ph2.x86_64.rpm , sha256 : 24e5d7d182daeea7f93718d3c5cc9f49c4810ccc31cb6168f516fa3f691d6642 , size : 447K , date : 2017-11-17     
libtiff-debuginfo-4.0.8-5.ph2.x86_64.rpm , sha256 : 14a2d9960e433995ed826e4482da48219c0dc31357b59ed40b865462d7ad6032 , size : 1.2M , date : 2017-11-17    
libtiff-devel-4.0.8-5.ph2.x86_64.rpm , sha256 : 6a55f8b2e7fa96d18b5f6b69990e2a9fff28d9a0993fac6e1c4d6dc7159db22a , size : 540K , date : 2017-11-17     
systemd-233-11.ph2.x86_64.rpm , sha256 : 8049d2ddebcf7dd858f739c111d6a5e777c6c4401a19c606a7bc1965ae417c75 , size : 6.0M , date : 2017-11-17      
systemd-debuginfo-233-11.ph2.x86_64.rpm , sha256 : 0ce6a26e83693aae613341b11abf13d6103acb7713ec9a035989e7eb51bd4167 , size : 23M , date : 2017-11-17    
systemd-devel-233-11.ph2.x86_64.rpm , sha256 : 8407a6ff751ddd8c5e3252d35e39af5f3122ecab64c1b0875aed599f7cdb6bd5 , size : 251K , date : 2017-11-17     
systemd-lang-233-11.ph2.x86_64.rpm , sha256 : e195a766878233a7934a0120f22bd575ace80ca5fa1b50e784c97af5e58631df , size : 78K , date : 2017-11-17     
bash-4.4.12-1.ph2.x86_64.rpm , sha256 : 5b6ae9a912b7dc419e0e638723a7df83c0090b53c47c7866ce8782531766c926 , size : 1005K , date : 2017-11-17      
bash-debuginfo-4.4.12-1.ph2.x86_64.rpm , sha256 : 556d0afc3f452e3f518a13a005ea6f00460d4e125b0c081687975c20f2480a36 , size : 80K , date : 2017-11-17     
bash-devel-4.4.12-1.ph2.x86_64.rpm , sha256 : 05496677040960a1159084ceaa3d0e1668cbe289e177145f5d9b3fa101c20fe5 , size : 77K , date : 2017-11-17     
bash-lang-4.4.12-1.ph2.x86_64.rpm , sha256 : 8efc7132310b669161ace81f81d21b8050ced1ac0d8c3d4336eb62a4d3f476dd , size : 1.3M , date : 2017-11-17     

