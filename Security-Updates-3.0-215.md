# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0215    
Type : Security   
Severity : ['Important', 'Low']    
Issued on : 2021-04-02   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'curl', 'openvswitch'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
openvswitch - ['[CVE-2020-27827](https://nvd.nist.gov/vuln/detail/CVE-2020-27827)']    
### Low   
curl - ['[CVE-2021-22876](https://nvd.nist.gov/vuln/detail/CVE-2021-22876)', '[CVE-2021-22890](https://nvd.nist.gov/vuln/detail/CVE-2021-22890)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
curl-7.75.0-1.ph3.x86_64.rpm , sha256 : 80c4325fa64742220e1df9bfd1b158d0b46cc7b77a7cc280bda340051ecf479b , size : 147K , build_date : Thu, 01 Apr 2021 14:31:49 UTC    
curl-devel-7.75.0-1.ph3.x86_64.rpm , sha256 : 22e242e5c0b132707a37cb930b8d1f53dc6c03edb96c2085baa9e0c05503fb1d , size : 761K , build_date : Thu, 01 Apr 2021 14:31:49 UTC    
curl-libs-7.75.0-1.ph3.x86_64.rpm , sha256 : d6b7ceb933609f5eec4d049b374490d86796ae1d1d9ddb3d0f6b908afb65ec4b , size : 292K , build_date : Thu, 01 Apr 2021 14:31:49 UTC    
openvswitch-2.12.0-4.ph3.x86_64.rpm , sha256 : a40513566913d4f5d30072723443686c16b46d0a014415ae408a7a93fc62be75 , size : 4.1M , build_date : Thu, 01 Apr 2021 14:36:18 UTC    
openvswitch-devel-2.12.0-4.ph3.x86_64.rpm , sha256 : d50f4a7cb5c156b356007acf238cbe43ef9cf655ef10d3fa94a997395273e85e , size : 163K , build_date : Thu, 01 Apr 2021 14:36:18 UTC    
openvswitch-devel-static-2.12.0-4.ph3.x86_64.rpm , sha256 : 9bd54d1dfe0812b8c9af1258a510d3adcbc49898351a6fe140a25cb5fa3ab5bb , size : 2.0M , build_date : Thu, 01 Apr 2021 14:36:18 UTC    
openvswitch-doc-2.12.0-4.ph3.x86_64.rpm , sha256 : 8605477eb11d41f06991cc8ec399d571974a66c87005c5a7b1999058b70a6623 , size : 304K , build_date : Thu, 01 Apr 2021 14:36:18 UTC    
python-openvswitch-2.12.0-4.ph3.x86_64.rpm , sha256 : 423dd880ed19b8a61a5189941ce4ba7c3037a0d2236c5d32fe5e6ef711899d65 , size : 108K , build_date : Thu, 01 Apr 2021 14:36:18 UTC    
python3-openvswitch-2.12.0-4.ph3.x86_64.rpm , sha256 : 10a539cdfcbe186cc57184fbe03d1ee8f5740553de95111e985a7548da4d9dd3 , size : 108K , build_date : Thu, 01 Apr 2021 14:36:18 UTC  
