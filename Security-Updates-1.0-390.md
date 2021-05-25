# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-1.0-0390    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2021-05-24   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'unbound', 'cifs-utils', 'mysql'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
unbound - ['[CVE-2019-25042](https://nvd.nist.gov/vuln/detail/CVE-2019-25042)', '[CVE-2019-25034](https://nvd.nist.gov/vuln/detail/CVE-2019-25034)', '[CVE-2019-25035](https://nvd.nist.gov/vuln/detail/CVE-2019-25035)']    
### Important    
unbound - ['[CVE-2019-25036](https://nvd.nist.gov/vuln/detail/CVE-2019-25036)', '[CVE-2019-25037](https://nvd.nist.gov/vuln/detail/CVE-2019-25037)']    
### Moderate    
unbound - ['[CVE-2019-25031](https://nvd.nist.gov/vuln/detail/CVE-2019-25031)']   
cifs-utils - ['[CVE-2021-20208](https://nvd.nist.gov/vuln/detail/CVE-2021-20208)']   
mysql - ['[CVE-2021-2180](https://nvd.nist.gov/vuln/detail/CVE-2021-2180)', '[CVE-2021-2174](https://nvd.nist.gov/vuln/detail/CVE-2021-2174)', '[CVE-2021-2169](https://nvd.nist.gov/vuln/detail/CVE-2021-2169)', '[CVE-2021-2162](https://nvd.nist.gov/vuln/detail/CVE-2021-2162)', '[CVE-2021-2166](https://nvd.nist.gov/vuln/detail/CVE-2021-2166)', '[CVE-2021-2171](https://nvd.nist.gov/vuln/detail/CVE-2021-2171)', '[CVE-2021-2179](https://nvd.nist.gov/vuln/detail/CVE-2021-2179)', '[CVE-2021-2226](https://nvd.nist.gov/vuln/detail/CVE-2021-2226)', '[CVE-2021-2146](https://nvd.nist.gov/vuln/detail/CVE-2021-2146)', '[CVE-2021-2194](https://nvd.nist.gov/vuln/detail/CVE-2021-2194)', '[CVE-2021-2307](https://nvd.nist.gov/vuln/detail/CVE-2021-2307)', '[CVE-2021-2154](https://nvd.nist.gov/vuln/detail/CVE-2021-2154)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
cifs-utils-6.4-4.ph1.x86_64.rpm , sha256 : d9b91c9fae2aa3df60d50b01ca807143293f99eacd4d46a2d53773d835c5c4cf , size : 38K , build_date : Mon, 24 May 2021 09:30:59 PDT    
cifs-utils-devel-6.4-4.ph1.x86_64.rpm , sha256 : 2a9cc798ff00d890f31007876a45679e185926449386630cc33f4cc5a20ef295 , size : 8.7K , build_date : Mon, 24 May 2021 09:30:59 PDT    
mysql-5.7.34-1.ph1.x86_64.rpm , sha256 : 55e17ab533ba19dbc84fc643fa7f4fea402e9d3365ebd0f97159fb8d05233ffa , size : 47M , build_date : Mon, 24 May 2021 09:48:06 PDT    
mysql-devel-5.7.34-1.ph1.x86_64.rpm , sha256 : 05f53c666d7cead90c11936f195387dbbc27a0319a6c28798b1b7dc607753a9e , size : 1.7M , build_date : Mon, 24 May 2021 09:48:06 PDT    
unbound-1.6.8-4.ph1.x86_64.rpm , sha256 : 7f0a74d8b5bcfc58d8a20375945b4ec0076c48643a5433dcb246720b9f2cb3f4 , size : 1.1M , build_date : Mon, 24 May 2021 09:37:11 PDT    
unbound-devel-1.6.8-4.ph1.x86_64.rpm , sha256 : 4f71fa2e438cbbfa9a7c96db00c9148119be90a5d1e596c1baccad24b36e5a00 , size : 16K , build_date : Mon, 24 May 2021 09:37:11 PDT    
unbound-docs-1.6.8-4.ph1.x86_64.rpm , sha256 : 517c221fbe248046e8bd05751c2ed0b450bb33072fb3fc6241fe159e596fd579 , size : 56K , build_date : Mon, 24 May 2021 09:37:11 PDT    
