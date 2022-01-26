



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0208
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2019-02-11
  
Affected Release: 1.0

## Details
  
Updates of ['docker', 'libgcrypt', 'glibc'] packages of Photon OS have been released.
## Affected Packages

### Important
  
docker - ['[CVE-2019-5736](https://nvd.nist.gov/vuln/detail/CVE-2019-5736)']

### Moderate
  
libgcrypt - ['[CVE-2017-7526](https://nvd.nist.gov/vuln/detail/CVE-2017-7526)']
  
glibc - ['[CVE-2017-12132](https://nvd.nist.gov/vuln/detail/CVE-2017-12132)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
docker-18.03.0-3.ph1.x86_64.rpm | size : 49M , sha256 : ed2cbb5092c0bc6b79b7f9afce81be8192c5cbfcd696a0a6a0805b54312cbbde
 , build time : Tue, 12 Feb 2019 20:59:56 UTC
  
docker-doc-18.03.0-3.ph1.x86_64.rpm | size : 232K , sha256 : 
f46ae3dfd613fcd94b1bc8b39d93a123e168402cfaaeef0416f68e4a0835df05 , build time : Tue, 12 Feb 2019 20:59:56 UTC
  
libgcrypt-devel-1.7.6-5.ph1.x86_64.rpm | size : 28K , sha256 : 
3879e764eae58661c6375902af04e2406a9468d19300e222849f7163d8f2e2ca , build time : Tue, 12 Feb 2019 20:54:23 UTC
  
libgcrypt-debuginfo-1.7.6-5.ph1.x86_64.rpm | size : 1.6M , sha256 : 
681ff37e5cc58d480d4bf33ec34a141192da0a38dc35d59d9c0770f609ebebe5 , build time : Tue, 12 Feb 2019 20:54:23 UTC
  
libgcrypt-1.7.6-5.ph1.x86_64.rpm | size : 480K , sha256 : 
3e9131bb6e5492a1b33acafbf867985be828deeada93c33799ea42faaf2058cf , build time : Tue, 12 Feb 2019 20:54:23 UTC
  
glibc-devel-2.22-23.ph1.x86_64.rpm | size : 12M , sha256 : 
a6e295ba2541dcb0b26a0ea1d7555513141d93b2e1f2b5986fd76321d175c55b , build time : Tue, 12 Feb 2019 20:50:21 UTC
  
glibc-lang-2.22-23.ph1.x86_64.rpm | size : 1.4M , sha256 : 
2860bf59a918a95df9040e2f41e7dbb97dceb881c781f0b7f1118bc71fe79b3b , build time : Tue, 12 Feb 2019 20:50:21 UTC
  
glibc-2.22-23.ph1.x86_64.rpm | size : 19M , sha256 : a56065921bdc7dd5968644b6b1dc4fdc2639887aa7a62627167c42f203edd779 , 
build time : Tue, 12 Feb 2019 20:50:21 UTC
