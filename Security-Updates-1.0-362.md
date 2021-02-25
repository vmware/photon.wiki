# [Moderate] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-1.0-0362    
Type : Security   
Severity : ['Moderate']    
Issued on : 2021-02-24   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'mysql', 'unbound', 'binutils'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Moderate    
mysql - ['[CVE-2021-2060](https://nvd.nist.gov/vuln/detail/CVE-2021-2060)', '[CVE-2021-2032](https://nvd.nist.gov/vuln/detail/CVE-2021-2032)', '[CVE-2021-2010](https://nvd.nist.gov/vuln/detail/CVE-2021-2010)', '[CVE-2021-2011](https://nvd.nist.gov/vuln/detail/CVE-2021-2011)', '[CVE-2021-2014](https://nvd.nist.gov/vuln/detail/CVE-2021-2014)', '[CVE-2021-2022](https://nvd.nist.gov/vuln/detail/CVE-2021-2022)']   
unbound - ['[CVE-2020-28935](https://nvd.nist.gov/vuln/detail/CVE-2020-28935)']   
binutils - ['[CVE-2020-35496](https://nvd.nist.gov/vuln/detail/CVE-2020-35496)', '[CVE-2020-35507](https://nvd.nist.gov/vuln/detail/CVE-2020-35507)', '[CVE-2020-35493](https://nvd.nist.gov/vuln/detail/CVE-2020-35493)', '[CVE-2020-35494](https://nvd.nist.gov/vuln/detail/CVE-2020-35494)', '[CVE-2020-35495](https://nvd.nist.gov/vuln/detail/CVE-2020-35495)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
binutils-2.32-3.ph1.x86_64.rpm , sha256 : aa9b1d8a6b89c0639c5e5572f272150dff2c89506ce1e4a6ea815cee94ce8e5d , size : 8.2M , build_date : Wed, 24 Feb 2021 02:56:41 UTC    
binutils-devel-2.32-3.ph1.x86_64.rpm , sha256 : 8e3d7fb0fa49ecb22be74af6c5c685f48b2a712f5ac76b4e9670dd9970459d05 , size : 754K , build_date : Wed, 24 Feb 2021 02:56:41 UTC    
mysql-5.7.33-1.ph1.x86_64.rpm , sha256 : 783d7dac1d797952e5cd38b3b54492908cff5d67c1cbf712eceba4700586e4bc , size : 47M , build_date : Wed, 24 Feb 2021 03:16:03 UTC    
mysql-devel-5.7.33-1.ph1.x86_64.rpm , sha256 : 910df1a738fdf7ac8ade5dfdd78fa73cc86744becbd9776f7dcbb5cbab130275 , size : 1.7M , build_date : Wed, 24 Feb 2021 03:16:03 UTC    
unbound-1.6.8-3.ph1.x86_64.rpm , sha256 : 59b8085165391303934d9e208e8b49941188c4f5cc45529401a32005adea9f90 , size : 1.1M , build_date : Wed, 24 Feb 2021 03:03:55 UTC    
unbound-devel-1.6.8-3.ph1.x86_64.rpm , sha256 : 7d9ea5e36410b8646a3911354cc77e25e36f2a8b2e5cad9748c18224956ac76a , size : 16K , build_date : Wed, 24 Feb 2021 03:03:55 UTC    
unbound-docs-1.6.8-3.ph1.x86_64.rpm , sha256 : fe37bf3f307c340e87fcfd2467ed4398deb6dd5ba7540ba4d437bf4f30b491a2 , size : 56K , build_date : Wed, 24 Feb 2021 03:03:55 UTC    
