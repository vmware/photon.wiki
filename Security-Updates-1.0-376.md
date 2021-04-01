# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-1.0-0376    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-03-31   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'grub2', 'glib', 'kubernetes'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
grub2 - ['[CVE-2021-20233](https://nvd.nist.gov/vuln/detail/CVE-2021-20233)', '[CVE-2020-25647](https://nvd.nist.gov/vuln/detail/CVE-2020-25647)', '[CVE-2020-25632](https://nvd.nist.gov/vuln/detail/CVE-2020-25632)', '[CVE-2020-27779](https://nvd.nist.gov/vuln/detail/CVE-2020-27779)', '[CVE-2020-14372](https://nvd.nist.gov/vuln/detail/CVE-2020-14372)']    
glib - ['[CVE-2021-28153](https://nvd.nist.gov/vuln/detail/CVE-2021-28153)']    
### Moderate    
grub2 - ['[CVE-2021-20225](https://nvd.nist.gov/vuln/detail/CVE-2021-20225)', '[CVE-2020-27749](https://nvd.nist.gov/vuln/detail/CVE-2020-27749)']   
kubernetes - ['[CVE-2020-8565](https://nvd.nist.gov/vuln/detail/CVE-2020-8565)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
glib-2.58.3-4.ph1.x86_64.rpm , sha256 : 5e99c359d518c63a69fb56151dc0ada9f1e1a2a22a2d01035d0f7cc5e83f6175 , size : 1.3M , build_date : Wed, 31 Mar 2021 02:57:01 UTC    
glib-devel-2.58.3-4.ph1.x86_64.rpm , sha256 : 434449c7b59d74e977f27a32f2a44af382aa0fd21717f1482046836908c68e44 , size : 3.1M , build_date : Wed, 31 Mar 2021 02:57:01 UTC    
glib-schemas-2.58.3-4.ph1.x86_64.rpm , sha256 : 6c30e3414024ecde22aaca8b18deeb4e11c5d862b551b3083570f12aff3b1b3e , size : 40K , build_date : Wed, 31 Mar 2021 02:57:01 UTC    
grub2-2.06~rc1-1.ph1.x86_64.rpm , sha256 : 4705c995061f81d9cee91d7907e91b53a65fa976264475f1673d8f821119e691 , size : 5.9M , build_date : Wed, 31 Mar 2021 03:07:40 UTC    
grub2-efi-2.06~rc1-1.ph1.x86_64.rpm , sha256 : 32538942d5ff066fb9ed76766193794d053cd4f9586a451e07df9fc6fc03ec1e , size : 5.7M , build_date : Wed, 31 Mar 2021 03:07:40 UTC    
grub2-lang-2.06~rc1-1.ph1.x86_64.rpm , sha256 : b595cefd2905fdd536cd2a0c04fec3f4255f9e798e031d8e1470bad37be157f3 , size : 1.6M , build_date : Wed, 31 Mar 2021 03:07:40 UTC    
grub2-pc-2.06~rc1-1.ph1.x86_64.rpm , sha256 : 82ad0ff953027baa16051b13fd4b1f8c7de6cae883af5560f44a4dae110b3d9f , size : 5.0M , build_date : Wed, 31 Mar 2021 03:07:40 UTC    
kubernetes-1.17.11-3.ph1.x86_64.rpm , sha256 : 401f9bed93868d2309c501183da1c00ed410b1984426b3ac5ad2c7e1e3a9154d , size : 143M , build_date : Wed, 31 Mar 2021 03:02:17 UTC    
kubernetes-kubeadm-1.17.11-3.ph1.x86_64.rpm , sha256 : aa67fb7a6593c7bbc92292ddfba61adf1b39a4d792c3465829847a0c568c9060 , size : 12M , build_date : Wed, 31 Mar 2021 03:02:17 UTC    
kubernetes-kubectl-extras-1.17.11-3.ph1.x86_64.rpm , sha256 : e2c1343700b8ecea18f34ab094e961de5fb145fd64f327e6fdf1c418b4213154 , size : 38M , build_date : Wed, 31 Mar 2021 03:02:17 UTC    
kubernetes-pause-1.17.11-3.ph1.x86_64.rpm , sha256 : 4f188a228544a778b1d131f7f6875e23a5050193da0a73e0ba4007cb70b5fa0c , size : 317K , build_date : Wed, 31 Mar 2021 03:02:17 UTC    

