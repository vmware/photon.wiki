# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0228    
Type : Security   
Severity : {'Critical', 'Important'}    
Issued on : 2019-04-25   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'libseccomp', 'sqlite-autoconf', 'systemd', 'tar'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
libseccomp - ['[CVE-2019-9893](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9893)']    
### Important    
sqlite-autoconf - ['[CVE-2019-9936](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9936)', '[CVE-2019-9937](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9937)']    
systemd - ['[CVE-2019-3842](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3842)']    
tar - ['[CVE-2019-9923](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9923)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
libseccomp-debuginfo-2.4.0-1.ph1.x86_64.rpm , sha256 : 574f0d4670db9e02e1bb7b7a470c1352684af7f2d7b8e4abc637679a86d46eea , size : 212K , build_date : Thu, 25 Apr 2019 10:12:02 UTC    
libseccomp-2.4.0-1.ph1.x86_64.rpm , sha256 : 7584a36da32274a00273b44fd615fe4278450042bc0a6093338b0c07afe200d1 , size : 140K , build_date : Thu, 25 Apr 2019 10:12:02 UTC    
libseccomp-devel-2.4.0-1.ph1.x86_64.rpm , sha256 : 09d4cf476c2ea1e70adf59a4e610cd40958276307113e103427567ab830ce2ae , size : 107K , build_date : Thu, 25 Apr 2019 10:12:02 UTC    
sqlite-autoconf-debuginfo-3.27.2-1.ph1.x86_64.rpm , sha256 : 694acad196c230d01e5d43679917c2b4194f76d74c8ec4210b81e1cc6ee2703e , size : 5.1M , build_date : Thu, 25 Apr 2019 10:10:48 UTC    
sqlite-autoconf-3.27.2-1.ph1.x86_64.rpm , sha256 : 58b85b9bd59c24a4285573b5c2b47cbad151fa92c42235caf00523e6bb95e631 , size : 1.5M , build_date : Thu, 25 Apr 2019 10:10:48 UTC    
systemd-228-53.ph1.x86_64.rpm , sha256 : 3d2f65543eb7a1dc464aa877a2f3318e01b30be95330be7e93bc783b3003952c , size : 13M , build_date : Thu, 25 Apr 2019 10:14:32 UTC    
systemd-debuginfo-228-53.ph1.x86_64.rpm , sha256 : 3bd8012fe1f2e317996260563c9c6c8e31e18157866ea5e16830c67c5a6ef12e , size : 67M , build_date : Thu, 25 Apr 2019 10:14:32 UTC    
tar-debuginfo-1.29-2.ph1.x86_64.rpm , sha256 : 5e61b18c83b1acc90b54f5cac968f8a06697be70bb3487e1bfb0da7bab85ec4a , size : 984K , build_date : Thu, 25 Apr 2019 10:10:20 UTC    
tar-1.29-2.ph1.x86_64.rpm , sha256 : 69356e0cb7c702dc01c2b892af0e48074f71cae087c168ea8661b7681d704cee , size : 1.3M , build_date : Thu, 25 Apr 2019 10:10:20 UTC    
