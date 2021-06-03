# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-4.0-0035    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2021-06-02   
Affected Versions : Photon OS 4.0    
   
## Details   
An update of {'runc', 'libxml2', 'gnutls'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
gnutls - ['[CVE-2021-20231](https://nvd.nist.gov/vuln/detail/CVE-2021-20231)', '[CVE-2021-20232](https://nvd.nist.gov/vuln/detail/CVE-2021-20232)']    
### Important    
runc - ['[CVE-2021-30465](https://nvd.nist.gov/vuln/detail/CVE-2021-30465)']    
libxml2 - ['[CVE-2021-3518](https://nvd.nist.gov/vuln/detail/CVE-2021-3518)', '[CVE-2021-3517](https://nvd.nist.gov/vuln/detail/CVE-2021-3517)']    
### Moderate    
libxml2 - ['[CVE-2021-3537](https://nvd.nist.gov/vuln/detail/CVE-2021-3537)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
gnutls-3.7.1-1.ph4.x86_64.rpm , sha256 : a3caffe542cd01efafc8ab5411392a9e7404dc94b275eae3b9cb42f97ade9923 , size : 1.4M , build_date : Tue, 01 Jun 2021 19:51:42 PDT    
gnutls-devel-3.7.1-1.ph4.x86_64.rpm , sha256 : ed0016e117f8ab1df07ee010f3217fb801a36b9969e11051891534cc6a7effc9 , size : 1.2M , build_date : Tue, 01 Jun 2021 19:51:42 PDT    
libxml2-2.9.11-1.ph4.x86_64.rpm , sha256 : 320a3ac85411ec64c924d819556896fe3c9f944366a88c58fd0cca9897809bbc , size : 1.2M , build_date : Tue, 01 Jun 2021 19:51:39 PDT    
libxml2-devel-2.9.11-1.ph4.x86_64.rpm , sha256 : 1700c1a0d9bedce8ee05d642e21a3e294bec655bd8f2590c81c37302cd903f05 , size : 85K , build_date : Tue, 01 Jun 2021 19:51:39 PDT    
python3-libxml2-2.9.11-1.ph4.x86_64.rpm , sha256 : 97bb095525d260ac7d56fdd9a53ac7dcc71815d2d432db53d4ef3302d597cf9c , size : 161K , build_date : Tue, 01 Jun 2021 19:51:39 PDT    
runc-1.0.0.rc93-2.ph4.x86_64.rpm , sha256 : 253434e60e9a1d3e9a9e9ca1edd84f6e1b5155de56413c8eaef93f482d316443 , size : 3.1M , build_date : Tue, 01 Jun 2021 19:51:40 PDT    
runc-doc-1.0.0.rc93-2.ph4.x86_64.rpm , sha256 : d7f366930671207d18237398ac8a7e01f52c3fff2c235a5f250a31e02d3171f3 , size : 15K , build_date : Tue, 01 Jun 2021 19:51:40 PDT    

