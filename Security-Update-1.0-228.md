



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0228
  
Type            : Security
  
Severity        : ['Critical', 'Important']
  
Issue date      : 2019-04-25
  
Affected Release: 1.0

## Details
  
Updates of ['sqlite-autoconf', 'libseccomp', 'systemd', 'tar'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
libseccomp - ['[CVE-2019-9893](https://nvd.nist.gov/vuln/detail/CVE-2019-9893)']

### Important
  
sqlite-autoconf - ['[CVE-2019-9936](https://nvd.nist.gov/vuln/detail/CVE-2019-9936)']
  
systemd - ['[CVE-2019-3842](https://nvd.nist.gov/vuln/detail/CVE-2019-3842)']
  
tar - ['[CVE-2019-9923](https://nvd.nist.gov/vuln/detail/CVE-2019-9923)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
sqlite-autoconf-debuginfo-3.27.2-1.ph1.x86_64.rpm | size : 5.1M , sha256 : 
694acad196c230d01e5d43679917c2b4194f76d74c8ec4210b81e1cc6ee2703e , build time : Thu, 25 Apr 2019 10:10:48 UTC
  
sqlite-autoconf-3.27.2-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
58b85b9bd59c24a4285573b5c2b47cbad151fa92c42235caf00523e6bb95e631 , build time : Thu, 25 Apr 2019 10:10:48 UTC
  
libseccomp-devel-2.4.0-1.ph1.x86_64.rpm | size : 108K , sha256 : 
09d4cf476c2ea1e70adf59a4e610cd40958276307113e103427567ab830ce2ae , build time : Thu, 25 Apr 2019 10:12:02 UTC
  
libseccomp-debuginfo-2.4.0-1.ph1.x86_64.rpm | size : 212K , sha256 : 
574f0d4670db9e02e1bb7b7a470c1352684af7f2d7b8e4abc637679a86d46eea , build time : Thu, 25 Apr 2019 10:12:02 UTC
  
libseccomp-2.4.0-1.ph1.x86_64.rpm | size : 140K , sha256 : 
7584a36da32274a00273b44fd615fe4278450042bc0a6093338b0c07afe200d1 , build time : Thu, 25 Apr 2019 10:12:02 UTC
  
systemd-debuginfo-228-53.ph1.x86_64.rpm | size : 67M , sha256 : 
3bd8012fe1f2e317996260563c9c6c8e31e18157866ea5e16830c67c5a6ef12e , build time : Thu, 25 Apr 2019 10:14:32 UTC
  
systemd-228-53.ph1.x86_64.rpm | size : 13M , sha256 : 3d2f65543eb7a1dc464aa877a2f3318e01b30be95330be7e93bc783b3003952c ,
 build time : Thu, 25 Apr 2019 10:14:32 UTC
  
tar-1.29-2.ph1.x86_64.rpm | size : 1.3M , sha256 : 69356e0cb7c702dc01c2b892af0e48074f71cae087c168ea8661b7681d704cee , 
build time : Thu, 25 Apr 2019 10:10:20 UTC
  
tar-debuginfo-1.29-2.ph1.x86_64.rpm | size : 984K , sha256 : 
5e61b18c83b1acc90b54f5cac968f8a06697be70bb3487e1bfb0da7bab85ec4a , build time : Thu, 25 Apr 2019 10:10:20 UTC
