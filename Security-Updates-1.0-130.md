# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-1.0-0130    
Type : Security   
Severity : {'Low', 'Important'}    
Issued on : 2018-04-30   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'mysql', 'openjdk',openjre} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
mysql - ['[CVE-2018-2755](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2755)']    
openjdk - ['[CVE-2018-2825](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2825)', '[CVE-2018-2783](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2783)', '[CVE-2018-2811](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2811)', '[CVE-2018-2794](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2794)', '[CVE-2018-2814](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2814)', '[CVE-2018-2826](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2826)']    
openjre - ['[CVE-2018-2825](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2825)', '[CVE-2018-2783](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2783)', '[CVE-2018-2811](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2811)', '[CVE-2018-2794](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2794)', '[CVE-2018-2814](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2814)', '[CVE-2018-2826](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2826)']    
### Low   
openjdk - ['[CVE-2018-2796](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2796)', '[CVE-2018-2815](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2815)', '[CVE-2018-2795](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2795)', '[CVE-2018-2798](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2798)', '[CVE-2018-2797](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2797)', '[CVE-2018-2799](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2799)']   
openjre - ['[CVE-2018-2796](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2796)', '[CVE-2018-2815](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2815)', '[CVE-2018-2795](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2795)', '[CVE-2018-2798](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2798)', '[CVE-2018-2797](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2797)', '[CVE-2018-2799](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2799)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
mysql-devel-5.7.22-1.ph1.x86_64.rpm , sha256 : 477fe343fb25042bf5889e01aa2f8615ec9759a0dc54086d2cb60c8906327840 , size : 1.9M , date : 2018-04-29    
mysql-debuginfo-5.7.22-1.ph1.x86_64.rpm , sha256 : 38ffc5fd86255ec0f2a875a416c07e3069dfc9bf601c2834b1399af46093f7ca , size : 3.0M , date : 2018-04-29    
mysql-5.7.22-1.ph1.x86_64.rpm , sha256 : 2c8951b9ec3cb13941dc08252d2a226c5abf9471f7cf4268e619ec94c29d9198 , size : 51M , date : 2018-04-29    
openjdk-doc-1.8.0.172-1.ph1.x86_64.rpm , sha256 : 43edc1b63d6753e1a480a35b0990d80fe0a1f7189fac5d70be65feb3f8803739 , size : 2.4M , date : 2018-04-29    
openjdk-src-1.8.0.172-1.ph1.x86_64.rpm , sha256 : b972d24182139303e2b369747a340a283c718dd2ac84bda698f31d2934eb16d2 , size : 22M , date : 2018-04-29    
openjdk-1.8.0.172-1.ph1.x86_64.rpm , sha256 : eee1f6534e20a4af3d3e158d5093f564fd91efed524702afc43929eb13467e02 , size : 12M , date : 2018-04-29    
openjdk-sample-1.8.0.172-1.ph1.x86_64.rpm , sha256 : 7e3380b21c61a8904a0009d483c113d68416e7346549b052b12c6771aa4e7bf3 , size : 456K , date : 2018-04-29    
openjdk-debuginfo-1.8.0.172-1.ph1.x86_64.rpm , sha256 : 4ff7ba2d0a19876424436ec16ad93b4a38134d55fe03acfb0ddf6bbe7f447ca6 , size : 2.3M , date : 2018-04-29    

