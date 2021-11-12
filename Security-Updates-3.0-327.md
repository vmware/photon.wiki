# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0327    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-11-10   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'bindutils', 'mysql', 'libgcrypt'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
mysql - ['[CVE-2021-35610](https://nvd.nist.gov/vuln/detail/CVE-2021-35610)']    
### Moderate    
bindutils - ['[CVE-2021-25219](https://nvd.nist.gov/vuln/detail/CVE-2021-25219)']   
mysql - ['[CVE-2021-35546](https://nvd.nist.gov/vuln/detail/CVE-2021-35546)', '[CVE-2021-35647](https://nvd.nist.gov/vuln/detail/CVE-2021-35647)', '[CVE-2021-35644](https://nvd.nist.gov/vuln/detail/CVE-2021-35644)', '[CVE-2021-35626](https://nvd.nist.gov/vuln/detail/CVE-2021-35626)', '[CVE-2021-2479](https://nvd.nist.gov/vuln/detail/CVE-2021-2479)', '[CVE-2021-35630](https://nvd.nist.gov/vuln/detail/CVE-2021-35630)', '[CVE-2021-35648](https://nvd.nist.gov/vuln/detail/CVE-2021-35648)', '[CVE-2021-35632](https://nvd.nist.gov/vuln/detail/CVE-2021-35632)', '[CVE-2021-35612](https://nvd.nist.gov/vuln/detail/CVE-2021-35612)', '[CVE-2021-35624](https://nvd.nist.gov/vuln/detail/CVE-2021-35624)', '[CVE-2021-35641](https://nvd.nist.gov/vuln/detail/CVE-2021-35641)', '[CVE-2021-35591](https://nvd.nist.gov/vuln/detail/CVE-2021-35591)', '[CVE-2021-35597](https://nvd.nist.gov/vuln/detail/CVE-2021-35597)', '[CVE-2021-35631](https://nvd.nist.gov/vuln/detail/CVE-2021-35631)', '[CVE-2021-35635](https://nvd.nist.gov/vuln/detail/CVE-2021-35635)', '[CVE-2021-35621](https://nvd.nist.gov/vuln/detail/CVE-2021-35621)', '[CVE-2021-35622](https://nvd.nist.gov/vuln/detail/CVE-2021-35622)', '[CVE-2021-35638](https://nvd.nist.gov/vuln/detail/CVE-2021-35638)', '[CVE-2021-35637](https://nvd.nist.gov/vuln/detail/CVE-2021-35637)', '[CVE-2021-35646](https://nvd.nist.gov/vuln/detail/CVE-2021-35646)', '[CVE-2021-2478](https://nvd.nist.gov/vuln/detail/CVE-2021-2478)', '[CVE-2021-35628](https://nvd.nist.gov/vuln/detail/CVE-2021-35628)', '[CVE-2021-35642](https://nvd.nist.gov/vuln/detail/CVE-2021-35642)', '[CVE-2021-35645](https://nvd.nist.gov/vuln/detail/CVE-2021-35645)', '[CVE-2021-2471](https://nvd.nist.gov/vuln/detail/CVE-2021-2471)', '[CVE-2021-35634](https://nvd.nist.gov/vuln/detail/CVE-2021-35634)', '[CVE-2021-35627](https://nvd.nist.gov/vuln/detail/CVE-2021-35627)', '[CVE-2021-35643](https://nvd.nist.gov/vuln/detail/CVE-2021-35643)', '[CVE-2021-35596](https://nvd.nist.gov/vuln/detail/CVE-2021-35596)', '[CVE-2021-35636](https://nvd.nist.gov/vuln/detail/CVE-2021-35636)']   
libgcrypt - ['[CVE-2021-40528](https://nvd.nist.gov/vuln/detail/CVE-2021-40528)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
bindutils-9.16.22-1.ph3.x86_64.rpm , sha256 : 08f4a804f2987ccb8ddf5f3c36e17702de04ffcf9ca5d5188e25ee9d5492990a , size : 3.6M , build_date : Tue, 09 Nov 2021 18:32:17 PST    
libgcrypt-1.8.8-1.ph3.x86_64.rpm , sha256 : c946276188b3613a0dc44b7fb720a642e08f68a6b6ae1fdb6c0ff58df7ef8f5c , size : 501K , build_date : Tue, 09 Nov 2021 18:30:40 PST    
libgcrypt-devel-1.8.8-1.ph3.x86_64.rpm , sha256 : 9845c96559d6bb51a700f6823dc366d97d9468b5574420d25c506e01cee2b3c1 , size : 29K , build_date : Tue, 09 Nov 2021 18:30:40 PST    
mysql-8.0.27-1.ph3.x86_64.rpm , sha256 : 33052968259b3063e396136b9e218977f55e8aa172b883e8b9af42f96a2f00d6 , size : 70M , build_date : Tue, 09 Nov 2021 19:03:24 PST    
mysql-devel-8.0.27-1.ph3.x86_64.rpm , sha256 : 3838db4be64484ebcccf7fafda63814260f4f8459a80f08fb58fa07be737f2c6 , size : 2.7M , build_date : Tue, 09 Nov 2021 19:03:24 PST    
