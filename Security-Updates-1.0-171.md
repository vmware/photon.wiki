# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-1.0-0171    
Type : Security   
Severity : {'Moderate', 'Important', 'Low'}    
Issued on : 2018-08-03   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'shadow', 'binutils', 'pcre', 'file'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
pcre - ['[CVE-2017-11164](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-11164)']    
### Moderate    
file - ['[CVE-2018-10360](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10360)']   
### Low   
shadow - ['[CVE-2018-7169](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7169)']   
binutils - ['[CVE-2018-10534](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-10534)', '[CVE-2018-7570](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7570)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
shadow-debuginfo-4.2.1-13.ph1.x86_64.rpm , sha256 : 71786944953923623b23926280b99b51b3de2d9e1c67449dd26171d537831efb , size : 1.7M , date : 2018-08-03    
shadow-4.2.1-13.ph1.x86_64.rpm , sha256 : dacf070ad5e2e2122c3a93009498f070944a8bd73724599ec73d6752909c6787 , size : 2.0M , date : 2018-08-03    
binutils-devel-2.31-1.ph1.x86_64.rpm , sha256 : 3bccdc1ddc31d9d5b7dbac63dc4e29a73725dee7de800eac9109155c9c2148b2 , size : 754K , date : 2018-08-03    
binutils-2.31-1.ph1.x86_64.rpm , sha256 : 79cfb9ceb04d0adbd43d7e902d0587f3850222e275982a109fe788105317fc4d , size : 8.2M , date : 2018-08-03    
binutils-debuginfo-2.31-1.ph1.x86_64.rpm , sha256 : 3be94c0e955255d8433d160a18e672c96a3a30d4f256841204f68b6d55acf531 , size : 44M , date : 2018-08-03    
pcre-debuginfo-8.41-2.ph1.x86_64.rpm , sha256 : cb10915f7eec50803c938217d6a32a8dc6fbbd2f486395f1c099a0e2b121343e , size : 932K , date : 2018-08-03    
pcre-devel-8.41-2.ph1.x86_64.rpm , sha256 : bdbd6208a700d17990d4e680413fd524e775dcba13c94ea153493d7cfc3b1553 , size : 754K , date : 2018-08-03    
pcre-8.41-2.ph1.x86_64.rpm , sha256 : 325f4592a27f209ec536d1c7cc36542b1890e879ba0bd3c12c650c4d91475331 , size : 391K , date : 2018-08-03    
linux-oprofile-4.4.145-1.ph1.x86_64.rpm , sha256 : 4237c947a18e378067badfbf85213c4ea29a420f8a2cba5a009d4328a0e6ca34 , size : 43K , date : 2018-08-03    
file-5.24-3.ph1.x86_64.rpm , sha256 : e4df0f28f09840cb7426f60284511db6efd47425a2d8c5b41064d38be2db27f6 , size : 296K , date : 2018-08-03    
file-debuginfo-5.24-3.ph1.x86_64.rpm , sha256 : 245c30fc6eeb8a739471e6fb30b7bd02f0c628391786457b579109fc98612f31 , size : 246K , date : 2018-08-03    
