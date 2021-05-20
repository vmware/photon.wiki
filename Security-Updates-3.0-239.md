# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0239    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2021-05-19   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'tar', 'runc', 'python-cryptography'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
python-cryptography - ['[CVE-2020-36242](https://nvd.nist.gov/vuln/detail/CVE-2020-36242)']    
### Important    
runc - ['[CVE-2021-30465](https://nvd.nist.gov/vuln/detail/CVE-2021-30465)']    
### Moderate    
tar - ['[CVE-2021-20193](https://nvd.nist.gov/vuln/detail/CVE-2021-20193)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
python-cryptography-2.8-2.ph3.x86_64.rpm , sha256 : 69322a48e8113c217f13a0e584c68bf9a8be24c30517059c84752b1f5d1bf3d5 , size : 509K , build_date : Wed, 19 May 2021 10:20:58 UTC    
runc-1.0.0.rc93-2.ph3.x86_64.rpm , sha256 : 38985cdbbcae6d9f3f5b6d765c526e071a350c59851399f7f58240008914d0dd , size : 4.8M , build_date : Wed, 19 May 2021 10:20:26 UTC    
runc-doc-1.0.0.rc93-2.ph3.x86_64.rpm , sha256 : 4ea75938aee8f6a4a837b825adec3852ad31005fc7115959a865083181b4a97e , size : 16K , build_date : Wed, 19 May 2021 10:20:26 UTC    
tar-1.30-5.ph3.x86_64.rpm , sha256 : 9f743082514471ce6ada8cba243818aa9a95aa4e5498f85ccfe462abb9d2dea0 , size : 1.3M , build_date : Wed, 19 May 2021 10:19:52 UTC    
