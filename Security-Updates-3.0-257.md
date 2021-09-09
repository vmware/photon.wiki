# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0257    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-06-22   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'libgcrypt', 'httpd'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
libgcrypt - ['[CVE-2021-33560](https://nvd.nist.gov/vuln/detail/CVE-2021-33560)']    
httpd - ['[CVE-2020-35452](https://nvd.nist.gov/vuln/detail/CVE-2020-35452)', '[CVE-2020-13950](https://nvd.nist.gov/vuln/detail/CVE-2020-13950)']    
### Moderate    
httpd - ['[CVE-2019-17567](https://nvd.nist.gov/vuln/detail/CVE-2019-17567)', '[CVE-2021-30641](https://nvd.nist.gov/vuln/detail/CVE-2021-30641)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
httpd-2.4.48-1.ph3.x86_64.rpm , sha256 : 32c8cf8bf19405d8bb8defbbb5562d3f26e45a3f09f614d3cd86469241332bf4 , size : 1.9M , build_date : Tue, 22 Jun 2021 00:05:32 PDT    
httpd-devel-2.4.48-1.ph3.x86_64.rpm , sha256 : 61bcbe6c03bf250464668a10a67f2228293ed4006c1953aeb2f100dd3df38bab , size : 202K , build_date : Tue, 22 Jun 2021 00:05:32 PDT    
httpd-docs-2.4.48-1.ph3.x86_64.rpm , sha256 : 953d4d1b92f9b8179feb1d46f78e1c87e82a0f19af448f573d9a303b8c479f54 , size : 5.5M , build_date : Tue, 22 Jun 2021 00:05:32 PDT    
httpd-tools-2.4.48-1.ph3.x86_64.rpm , sha256 : 3089b620c6837de54af37e81fa3e2374ff73b9ab8c7f6e3e4eb0ef3c52287fbf , size : 20K , build_date : Tue, 22 Jun 2021 00:05:32 PDT    
libgcrypt-1.8.7-2.ph3.x86_64.rpm , sha256 : a686279c1da8c82cf5334543c25d89484616a596df74dbb34f00bffeccc361d9 , size : 500K , build_date : Tue, 22 Jun 2021 00:02:59 PDT    
libgcrypt-devel-1.8.7-2.ph3.x86_64.rpm , sha256 : 7abeddf657bdc719e38af86f5198492fcaff6d23f6e93d602584a6229dff2604 , size : 29K , build_date : Tue, 22 Jun 2021 00:02:59 PDT    

