



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0198
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-12-13
  
Affected Release: 1.0

## Details
  
Updates of ['haproxy', 'linux', 'linux-esx', 'libtirpc'] packages of Photon OS have been released.
## Affected Packages

### Important
  
haproxy - ['[CVE-2018-14645](https://nvd.nist.gov/vuln/detail/CVE-2018-14645)']
  
libtirpc - ['[CVE-2018-14621](https://nvd.nist.gov/vuln/detail/CVE-2018-14621)']

### Moderate
  
linux - ['[CVE-2018-10883](https://nvd.nist.gov/vuln/detail/CVE-2018-10883)', 
'[CVE-2018-18710](https://nvd.nist.gov/vuln/detail/CVE-2018-18710)', 
'[CVE-2018-10938](https://nvd.nist.gov/vuln/detail/CVE-2018-10938)']
  
linux-esx - ['[CVE-2018-10883](https://nvd.nist.gov/vuln/detail/CVE-2018-10883)', 
'[CVE-2018-18710](https://nvd.nist.gov/vuln/detail/CVE-2018-18710)', 
'[CVE-2018-10938](https://nvd.nist.gov/vuln/detail/CVE-2018-10938)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
haproxy-1.8.14-1.ph1.x86_64.rpm | size : 660K , sha256 : 
8551ab49aab954a3e4b6520d5ae896615d61d1d719813a64e579e08c5b7a512a , build time : Wed, 12 Dec 2018 13:27:25 UTC
  
haproxy-doc-1.8.14-1.ph1.x86_64.rpm | size : 364K , sha256 : 
52bac84f269acece48e752ed5717114ddf96d19c46d3932c09f0ecd4368ccd44 , build time : Wed, 12 Dec 2018 13:27:25 UTC
  
haproxy-debuginfo-1.8.14-1.ph1.x86_64.rpm | size : 3.9M , sha256 : 
6623aad5c69fea361a6239d0b1adbb48a3327beb3917fc3155cab1d2c240abfd , build time : Wed, 12 Dec 2018 13:27:25 UTC
  
linux-esx-devel-4.4.164-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
b4a0939aa216bcc78bb36a81e094ece4ee249b9e61239d838707df3fa3c06643 , build time : Wed, 12 Dec 2018 13:48:22 UTC
  
linux-api-headers-4.4.164-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
dba7dde0b885b8cf22d727d4ecbfe0c452efd756df905109295b016c42511366 , build time : Wed, 12 Dec 2018 13:18:52 UTC
  
linux-oprofile-4.4.164-1.ph1.x86_64.rpm | size : 44K , sha256 : 
ffb85c4469ca473aef41a2ebea9b5357f03c67d6e33edfc08af56a24bd212779 , build time : Wed, 12 Dec 2018 13:54:00 UTC
  
linux-docs-4.4.164-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
232afe07a5a24571671d47faf084e23e4c94d85e2d7603f8820620509919b70d , build time : Wed, 12 Dec 2018 13:54:00 UTC
  
linux-tools-4.4.164-1.ph1.x86_64.rpm | size : 828K , sha256 : 
0ff112332b87b6c907fe5b7ba2635f79357c9b5a8ee86f96fb0903070eb029fb , build time : Wed, 12 Dec 2018 13:54:00 UTC
  
linux-esx-debuginfo-4.4.164-1.ph1.x86_64.rpm | size : 190M , sha256 : 
3334b7df05e20e7e00d2b7513ad257ab6e3d08ca0278313442b7d12985e5f934 , build time : Wed, 12 Dec 2018 13:48:22 UTC
  
linux-4.4.164-1.ph1.x86_64.rpm | size : 19M , sha256 : cad061a6f4d6509b880061cc496c6c5226655dcc79aa58772052665ef938ac69 
, build time : Wed, 12 Dec 2018 13:54:00 UTC
  
linux-dev-4.4.164-1.ph1.x86_64.rpm | size : 10M , sha256 : 
4dca61827448961648493e7ab84f44c8c4139b960ca8a3c5c232cc711ce87088 , build time : Wed, 12 Dec 2018 13:54:00 UTC
  
linux-esx-4.4.164-1.ph1.x86_64.rpm | size : 7.6M , sha256 : 
b3122e304c1633a716445d63a404c4e3b244d49ddfb910b811c64e3b9135d69f , build time : Wed, 12 Dec 2018 13:48:22 UTC
  
linux-esx-docs-4.4.164-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
7f721f5724d025b2390af9d4ab671c8eedc3d7a023d8204706136e3b5130d863 , build time : Wed, 12 Dec 2018 13:48:22 UTC
  
linux-debuginfo-4.4.164-1.ph1.x86_64.rpm | size : 424M , sha256 : 
73b95d48824900d2049cad98cd5626857feb404d08cd1c579b59e8a14924cdda , build time : Wed, 12 Dec 2018 13:54:00 UTC
  
linux-drivers-gpu-4.4.164-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
eec050c6c16b1cffdf771d7e34b66e8a82b8089591a66011e1ea2549e7055f71 , build time : Wed, 12 Dec 2018 13:54:00 UTC
  
linux-sound-4.4.164-1.ph1.x86_64.rpm | size : 260K , sha256 : 
f009623fe7f5e3acbbf8b7d6c9c73b11766a7ba05ddbbb10c99f03371eb5ce8a , build time : Wed, 12 Dec 2018 13:54:00 UTC
  
linux-esx-devel-4.4.164-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
b4a0939aa216bcc78bb36a81e094ece4ee249b9e61239d838707df3fa3c06643 , build time : Wed, 12 Dec 2018 13:48:22 UTC
  
linux-esx-docs-4.4.164-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
7f721f5724d025b2390af9d4ab671c8eedc3d7a023d8204706136e3b5130d863 , build time : Wed, 12 Dec 2018 13:48:22 UTC
  
linux-esx-debuginfo-4.4.164-1.ph1.x86_64.rpm | size : 190M , sha256 : 
3334b7df05e20e7e00d2b7513ad257ab6e3d08ca0278313442b7d12985e5f934 , build time : Wed, 12 Dec 2018 13:48:22 UTC
  
linux-esx-4.4.164-1.ph1.x86_64.rpm | size : 7.6M , sha256 : 
b3122e304c1633a716445d63a404c4e3b244d49ddfb910b811c64e3b9135d69f , build time : Wed, 12 Dec 2018 13:48:22 UTC
  
libtirpc-devel-1.0.1-5.ph1.x86_64.rpm | size : 48K , sha256 : 
5d687f77e241dc43f2989e8dafac79e1360d427f5933f6e363251c4f29c3c2c3 , build time : Wed, 12 Dec 2018 13:27:37 UTC
  
libtirpc-debuginfo-1.0.1-5.ph1.x86_64.rpm | size : 476K , sha256 : 
bef3ef683320cd265c7a1ba63394e37b24a38598bc8b824fe0aa20c39c7c2e10 , build time : Wed, 12 Dec 2018 13:27:37 UTC
  
libtirpc-1.0.1-5.ph1.x86_64.rpm | size : 284K , sha256 : 
c20399c5c40f7bd31f8c189f37bfa4e7fb0a29f160ae8c9d27e4a4f2c3da71b5 , build time : Wed, 12 Dec 2018 13:27:37 UTC
