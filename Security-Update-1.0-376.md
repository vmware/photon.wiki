



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0376
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-03-31
  
Affected Release: 1.0

## Details
  
Updates of ['glib', 'grub2', 'kubernetes'] packages of Photon OS have been released.
## Affected Packages

### Important
  
glib - ['[CVE-2021-28153](https://nvd.nist.gov/vuln/detail/CVE-2021-28153)']
  
grub2 - ['[CVE-2020-25647](https://nvd.nist.gov/vuln/detail/CVE-2020-25647)', 
'[CVE-2020-14372](https://nvd.nist.gov/vuln/detail/CVE-2020-14372)', 
'[CVE-2020-25632](https://nvd.nist.gov/vuln/detail/CVE-2020-25632)', 
'[CVE-2020-27779](https://nvd.nist.gov/vuln/detail/CVE-2020-27779)', 
'[CVE-2021-20233](https://nvd.nist.gov/vuln/detail/CVE-2021-20233)']

### Moderate
  
grub2 - ['[CVE-2021-20225](https://nvd.nist.gov/vuln/detail/CVE-2021-20225)', 
'[CVE-2020-27749](https://nvd.nist.gov/vuln/detail/CVE-2020-27749)', 
'[CVE-2021-3418](https://nvd.nist.gov/vuln/detail/CVE-2021-3418)']
  
kubernetes - ['[CVE-2020-8565](https://nvd.nist.gov/vuln/detail/CVE-2020-8565)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
glib-2.58.3-4.ph1.x86_64.rpm | size : 1.3M , sha256 : 5e99c359d518c63a69fb56151dc0ada9f1e1a2a22a2d01035d0f7cc5e83f6175 ,
 build time : Wed, 31 Mar 2021 02:57:01 UTC
  
glib-devel-2.58.3-4.ph1.x86_64.rpm | size : 3.1M , sha256 : 
434449c7b59d74e977f27a32f2a44af382aa0fd21717f1482046836908c68e44 , build time : Wed, 31 Mar 2021 02:57:01 UTC
  
glib-schemas-2.58.3-4.ph1.x86_64.rpm | size : 40K , sha256 : 
6c30e3414024ecde22aaca8b18deeb4e11c5d862b551b3083570f12aff3b1b3e , build time : Wed, 31 Mar 2021 02:57:01 UTC
  
grub2-lang-2.06~rc1-1.ph1.x86_64.rpm | size : 1.6M , sha256 : 
b595cefd2905fdd536cd2a0c04fec3f4255f9e798e031d8e1470bad37be157f3 , build time : Wed, 31 Mar 2021 03:07:40 UTC
  
grub2-efi-2.06~rc1-1.ph1.x86_64.rpm | size : 5.7M , sha256 : 
32538942d5ff066fb9ed76766193794d053cd4f9586a451e07df9fc6fc03ec1e , build time : Wed, 31 Mar 2021 03:07:40 UTC
  
grub2-pc-2.06~rc1-1.ph1.x86_64.rpm | size : 5.0M , sha256 : 
82ad0ff953027baa16051b13fd4b1f8c7de6cae883af5560f44a4dae110b3d9f , build time : Wed, 31 Mar 2021 03:07:40 UTC
  
grub2-2.06~rc1-1.ph1.x86_64.rpm | size : 5.9M , sha256 : 
4705c995061f81d9cee91d7907e91b53a65fa976264475f1673d8f821119e691 , build time : Wed, 31 Mar 2021 03:07:40 UTC
  
grub2-lang-2.06~rc1-1.ph1.x86_64.rpm | size : 1.6M , sha256 : 
b595cefd2905fdd536cd2a0c04fec3f4255f9e798e031d8e1470bad37be157f3 , build time : Wed, 31 Mar 2021 03:07:40 UTC
  
grub2-efi-2.06~rc1-1.ph1.x86_64.rpm | size : 5.7M , sha256 : 
32538942d5ff066fb9ed76766193794d053cd4f9586a451e07df9fc6fc03ec1e , build time : Wed, 31 Mar 2021 03:07:40 UTC
  
grub2-pc-2.06~rc1-1.ph1.x86_64.rpm | size : 5.0M , sha256 : 
82ad0ff953027baa16051b13fd4b1f8c7de6cae883af5560f44a4dae110b3d9f , build time : Wed, 31 Mar 2021 03:07:40 UTC
  
grub2-2.06~rc1-1.ph1.x86_64.rpm | size : 5.9M , sha256 : 
4705c995061f81d9cee91d7907e91b53a65fa976264475f1673d8f821119e691 , build time : Wed, 31 Mar 2021 03:07:40 UTC
  
kubernetes-pause-1.17.11-3.ph1.x86_64.rpm | size : 320K , sha256 : 
4f188a228544a778b1d131f7f6875e23a5050193da0a73e0ba4007cb70b5fa0c , build time : Wed, 31 Mar 2021 03:02:17 UTC
  
kubernetes-kubeadm-1.17.11-3.ph1.x86_64.rpm | size : 12M , sha256 : 
aa67fb7a6593c7bbc92292ddfba61adf1b39a4d792c3465829847a0c568c9060 , build time : Wed, 31 Mar 2021 03:02:17 UTC
  
kubernetes-kubectl-extras-1.17.11-3.ph1.x86_64.rpm | size : 38M , sha256 : 
e2c1343700b8ecea18f34ab094e961de5fb145fd64f327e6fdf1c418b4213154 , build time : Wed, 31 Mar 2021 03:02:17 UTC
  
kubernetes-1.17.11-3.ph1.x86_64.rpm | size : 143M , sha256 : 
401f9bed93868d2309c501183da1c00ed410b1984426b3ac5ad2c7e1e3a9154d , build time : Wed, 31 Mar 2021 03:02:17 UTC
