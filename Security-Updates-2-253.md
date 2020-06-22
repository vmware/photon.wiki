# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0253    
Type : Security   
Severity : {'Important', 'Moderate'}    
Issued on : 2020-06-13   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'kibana', 'elasticsearch', 'openssh'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
kibana - ['[CVE-2020-7013](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-7013)', '[CVE-2020-7012](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-7012)']    
openssh - ['[CVE-2020-12062](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-12062)']    
### Moderate    
kibana - ['[CVE-2019-7621](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7621)']   
elasticsearch - ['[CVE-2019-7614](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7614)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
kibana-6.8.9-1.ph2.x86_64.rpm , sha256 : 96c8c6bc56c81c8d696442cac6fb0e68452eeed50627be81470d8ae6615e11e2 , size : 68M , build_date : Fri, 12 Jun 2020 03:31:29 UTC    
kibana-6.8.9-1.ph2.x86_64.rpm , sha256 : f7c5497456f0fde5156da65f99d6a089c92b2836fe3fe8b6e84672a0804442d6 , size : 68M , build_date : Fri, 12 Jun 2020 00:15:25 UTC    
elasticsearch-6.8.9-1.ph2.x86_64.rpm , sha256 : 191797468ba5bf8e3c354b93da27b3547e3779a5ba9b96aef6946aecf2f13a94 , size : 66M , build_date : Fri, 12 Jun 2020 02:54:07 UTC    
elasticsearch-6.8.9-1.ph2.x86_64.rpm , sha256 : 9d0d1086413acedf7c9e194e57bbb35fb6369c605c1cbb07c347589c222257f8 , size : 66M , build_date : Thu, 11 Jun 2020 23:39:52 UTC    
openssh-clients-7.5p1-16.ph2.x86_64.rpm , sha256 : 76c462ef3c800013fd353c460b3e0c88eb0399c9d6d3bf7078b7f720210343db , size : 1.6M , build_date : Fri, 12 Jun 2020 02:56:32 UTC    
openssh-server-7.5p1-16.ph2.x86_64.rpm , sha256 : e25d93abd83e5b7502c98ebeda1a9adde4e5423e4c92449ec73438f4bb85b574 , size : 443K , build_date : Fri, 12 Jun 2020 02:56:32 UTC    
openssh-7.5p1-16.ph2.x86_64.rpm , sha256 : 7f7e4529712bc46ccd1e77ada188e2c51fafc1fbb920045dbd06fb428e228bc6 , size : 9.1K , build_date : Fri, 12 Jun 2020 02:56:32 UTC    
openssh-clients-7.5p1-16.ph2.x86_64.rpm , sha256 : ed427d60686974ada9eda09926f81887ccbb4a0001b4741a351acb3b520e9963 , size : 1.6M , build_date : Thu, 11 Jun 2020 23:42:06 UTC    
openssh-server-7.5p1-16.ph2.x86_64.rpm , sha256 : c1810381cdf6f886b54b1e2adf269f82b657ee84e689f67ad5cc4e925c97c1b9 , size : 443K , build_date : Thu, 11 Jun 2020 23:42:06 UTC    
openssh-7.5p1-16.ph2.x86_64.rpm , sha256 : 29282165e005cd87e80c03b4f124cc2339aaddf440276cac348fb010fa9e947a , size : 9.1K , build_date : Thu, 11 Jun 2020 23:42:06 UTC    
