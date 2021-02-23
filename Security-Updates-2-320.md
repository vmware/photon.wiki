# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-2.0-0320    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-02-19   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'unbound', 'mysql', 'glibc'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
glibc - ['[CVE-2021-3326](https://nvd.nist.gov/vuln/detail/CVE-2021-3326)']    
### Moderate    
unbound - ['[CVE-2020-28935](https://nvd.nist.gov/vuln/detail/CVE-2020-28935)']   
mysql - ['[CVE-2021-2011](https://nvd.nist.gov/vuln/detail/CVE-2021-2011)', '[CVE-2021-2010](https://nvd.nist.gov/vuln/detail/CVE-2021-2010)', '[CVE-2021-2060](https://nvd.nist.gov/vuln/detail/CVE-2021-2060)', '[CVE-2021-2014](https://nvd.nist.gov/vuln/detail/CVE-2021-2014)', '[CVE-2021-2032](https://nvd.nist.gov/vuln/detail/CVE-2021-2032)', '[CVE-2021-2022](https://nvd.nist.gov/vuln/detail/CVE-2021-2022)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
glibc-2.26-21.ph2.x86_64.rpm , sha256 : a90f75339b2115c6dcd6ff4498f8e2119c14a4742f7a6e4cbae86d1b38ad2234 , size : 3.4M , build_date : Fri, 19 Feb 2021 02:53:20 UTC    
glibc-devel-2.26-21.ph2.x86_64.rpm , sha256 : 94190b817cbec0b646555afc87d3bf10c3342e040eada032e10852d26b638b41 , size : 3.0M , build_date : Fri, 19 Feb 2021 02:53:20 UTC    
glibc-i18n-2.26-21.ph2.x86_64.rpm , sha256 : 3a0378a6c4deae8e34ee8ed76d88da07815d998f8c0654caf8d38f88eb8ef649 , size : 3.4M , build_date : Fri, 19 Feb 2021 02:53:20 UTC    
glibc-iconv-2.26-21.ph2.x86_64.rpm , sha256 : d07bd4603b6dc8b4ff74561f5d4869133b1bcac9966bf4801bab095ae4bdbfcb , size : 2.6M , build_date : Fri, 19 Feb 2021 02:53:20 UTC    
glibc-lang-2.26-21.ph2.x86_64.rpm , sha256 : f5b2a4b7e12b36d9d2d8ac96a0297aad7a5f976a0f612776e8377da13de5c212 , size : 1.4M , build_date : Fri, 19 Feb 2021 02:53:20 UTC    
glibc-nscd-2.26-21.ph2.x86_64.rpm , sha256 : 3c65074cc78f9b26b8a1e9b01d37cbbdfcf7252f975d4fc5509a2b19e46b2e0e , size : 80K , build_date : Fri, 19 Feb 2021 02:53:20 UTC    
glibc-tools-2.26-21.ph2.x86_64.rpm , sha256 : c31252aca7576a78ca56eb4186c12ca39a3e8399615b0f4f28ad8e562c24812e , size : 393K , build_date : Fri, 19 Feb 2021 02:53:20 UTC    
mysql-5.7.33-1.ph2.x86_64.rpm , sha256 : a5adbbfcba08da8196c7f7b6efd77f22c427308bc0b020376cb1cdda3f0e4f50 , size : 47M , build_date : Fri, 19 Feb 2021 03:16:43 UTC    
mysql-devel-5.7.33-1.ph2.x86_64.rpm , sha256 : d915a8eb4ab56d460f8ffa674ac831c00c5d0040ba3638ef6e4289a41151eea0 , size : 1.7M , build_date : Fri, 19 Feb 2021 03:16:43 UTC    
unbound-1.6.8-3.ph2.x86_64.rpm , sha256 : 27403038fe3d2907df0eccc15e11af7034de56091ef3eba53c9bfc9d2d6f95bc , size : 1.1M , build_date : Fri, 19 Feb 2021 03:05:12 UTC    
unbound-devel-1.6.8-3.ph2.x86_64.rpm , sha256 : 3378d47de635414e0a21a47f635e29ef0fc973907ae0be9ea722fa9fcc47fa83 , size : 16K , build_date : Fri, 19 Feb 2021 03:05:12 UTC    
unbound-docs-1.6.8-3.ph2.x86_64.rpm , sha256 : a7e0f3ebb35a38fffa4922b3d7d6b6419d538fbcc15c44293f976f323b0851b1 , size : 56K , build_date : Fri, 19 Feb 2021 03:05:12 UTC    

