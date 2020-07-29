# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-1.0-0309    
Type : Security   
Severity : {'Moderate', 'Important'}    
Issued on : 2020-07-25   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'envoy', 'apache-tomcat', 'python3', 'python2', 'mysql', 'bindutils'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
python3 - ['[CVE-2020-14422](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14422)', '[CVE-2019-20907](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20907)']    
envoy - ['[CVE-2020-12604](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12604)', '[CVE-2020-8663](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8663)']    
python2 - ['[CVE-2019-20907](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20907)']    
apache-tomcat - ['[CVE-2020-13935](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13935)', '[CVE-2020-13934](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-13934)']    
### Moderate    
bindutils - ['[CVE-2020-8619](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8619)', '[CVE-2020-8618](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8618)']   
mysql - ['[CVE-2020-14567](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14567)', '[CVE-2020-14540](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14540)', '[CVE-2020-14553](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14553)', '[CVE-2020-14550](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14550)', '[CVE-2020-14559](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14559)', '[CVE-2020-14576](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14576)', '[CVE-2020-14547](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14547)', '[CVE-2020-14539](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14539)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
envoy-1.15.0-1.ph1.x86_64.rpm , sha256 : 45cae4ec082b255100740726e0b8aa19328fcaa4a0ddd1e4563205d7fea8f8b3 , size : 26M , build_date : Fri, 24 Jul 2020 04:45:54 UTC    
apache-tomcat-8.5.51-4.ph1.noarch.rpm , sha256 : 3bc24eda52b678b4ce700db058e46ea2be6a01ad422731d74b629e09c995f848 , size : 8.1M , build_date : Fri, 24 Jul 2020 03:40:14 UTC    
python3-libs-3.5.6-16.ph1.x86_64.rpm , sha256 : a7fb61fdb0dcb8d25e4dc2d04a8e73a36d0c0c6339152884838c3c09ab341644 , size : 8.8M , build_date : Fri, 24 Jul 2020 03:28:39 UTC    
python3-tools-3.5.6-16.ph1.x86_64.rpm , sha256 : f030fb79041db0a7c19b227e28a355e52d35c69a47b8faa8cd2635bd2cae1fa9 , size : 167K , build_date : Fri, 24 Jul 2020 03:28:39 UTC    
python3-3.5.6-16.ph1.x86_64.rpm , sha256 : 5e19f789f313f31ae0732aeed243aa6a3119f4e602073330fc7d2507b94d9364 , size : 1.1M , build_date : Fri, 24 Jul 2020 03:28:39 UTC    
python3-devel-3.5.6-16.ph1.x86_64.rpm , sha256 : 0a1a21398b31c596b2068c295fa04e4ac499325591b3879d4963974013950df3 , size : 154K , build_date : Fri, 24 Jul 2020 03:28:39 UTC    
python2-tools-2.7.15-17.ph1.x86_64.rpm , sha256 : fbd7651206072d3e07684510e7068f88157d3b8117f2e5c275fcc77612d825d2 , size : 16K , build_date : Fri, 24 Jul 2020 03:27:12 UTC    
python2-2.7.15-17.ph1.x86_64.rpm , sha256 : 70d8a0945950620950b1185f95476c4e10e1555d1ab284ce0a566a8b6d237b5f , size : 747K , build_date : Fri, 24 Jul 2020 03:27:12 UTC    
python2-devel-2.7.15-17.ph1.x86_64.rpm , sha256 : 0b378b24258770114dd557161f066c4fa636f593bbb23018257097c19654746e , size : 1.1M , build_date : Fri, 24 Jul 2020 03:27:12 UTC    
python2-libs-2.7.15-17.ph1.x86_64.rpm , sha256 : 1af7036bbd7d5627e7fda317867f09c999fd96a78327f12e3c7de309b9a72595 , size : 5.6M , build_date : Fri, 24 Jul 2020 03:27:12 UTC    
mysql-5.7.31-1.ph1.x86_64.rpm , sha256 : 3b4a6252b3c7e2fd8781c763552f4dbcd852c2809af98ecac8328e51f765ddb2 , size : 47M , build_date : Fri, 24 Jul 2020 03:48:37 UTC    
mysql-devel-5.7.31-1.ph1.x86_64.rpm , sha256 : a644f049bd18432735ff7e66689cfe2e8c42302d2e2c8820eec2dbbd4168ba6e , size : 1.7M , build_date : Fri, 24 Jul 2020 03:48:37 UTC    
bindutils-9.16.4-1.ph1.x86_64.rpm , sha256 : 32d1e17dba143e51ea8e09a4bd21d07c037183bdc950513c8926fac2049ee12d , size : 3.4M , build_date : Fri, 24 Jul 2020 03:34:12 UTC    
