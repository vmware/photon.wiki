# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2017-2.0-0008    
Type : Security   
Severity : {'Important', 'Moderate'}    
Issued on : 2017-12-28   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'binutils', 'linux', 'wget'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
binutils - ['[CVE-2017-17121](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-17121)', '[CVE-2017-17122](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-17122)', '[CVE-2017-17124](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-17124)', '[CVE-2017-17125](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-17125)', '[CVE-2017-16826](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16826)', '[CVE-2017-16827](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16827)', '[CVE-2017-16828](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16828)', '[CVE-2017-16829](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16829)', '[CVE-2017-16830](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16830)', '[CVE-2017-16831](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16831)', '[CVE-2017-16832](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16832)']    
linux - ['[CVE-2017-1000405](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000405)', '[CVE-2017-1000407](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000407)']    
### Moderate    
wget - ['[CVE-2017-6508](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-6508)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
binutils-devel-2.29.1-4.ph2.x86_64.rpm , sha256 : c23fbd956001848589975ed295bfdae0af386f587277d60e4283265272b7a140 , size : 788K , date : 2017-12-28    
binutils-2.29.1-4.ph2.x86_64.rpm , sha256 : 9806ed66db8ae7a8fe0da6bab5ef94e544b01a19d0e144da3de9f52394b46ae7 , size : 8.0M , date : 2017-12-28    
binutils-debuginfo-2.29.1-4.ph2.x86_64.rpm , sha256 : 118be3e66b1cc50cbc09fb8a3c3d9b02c674565b82add78b8e41c298c05346c4 , size : 44M , date : 2017-12-28    
linux-api-headers-4.9.71-1.ph2.noarch.rpm , sha256 : b5b731f7a276e52f362d71dca336330c43ecdab4739821f4d9e39a8ac80c0b90 , size : 1.2M , date : 2017-12-28    
linux-secure-lkcm-4.9.71-1.ph2.x86_64.rpm , sha256 : c69738a28efafe23f7b5c5543212f566ffe7bd3b44d0960f435c359bb2b446bf , size : 20K , date : 2017-12-28    
linux-tools-4.9.71-1.ph2.x86_64.rpm , sha256 : ba8dea1c51b80ca6c0b4528b541f5c25a33acc80c2147e4ce08c5313d671ae74 , size : 8.2M , date : 2017-12-28    
linux-debuginfo-4.9.71-1.ph2.x86_64.rpm , sha256 : 705f5559ec0534e10463291b625c659679fc97ff31300179e0f8bdabed22b6e1 , size : 453M , date : 2017-12-28    
linux-esx-4.9.71-1.ph2.x86_64.rpm , sha256 : 914eefdfbd46045bf5a951fd381df30540f58395e3ed3eac293d21d98e5b5e7b , size : 7.8M , date : 2017-12-28    
linux-docs-4.9.71-1.ph2.x86_64.rpm , sha256 : 4465ef6ce700050f5bc8153ba19a692dbf6461ff818bb825a59903882c521fd2 , size : 7.3M , date : 2017-12-28    
linux-oprofile-4.9.71-1.ph2.x86_64.rpm , sha256 : 580d6f8bd3a14ca304a00eb0b2042bf33b87cd15e8be4562c74f548c0473e416 , size : 41K , date : 2017-12-28    
linux-4.9.71-1.ph2.x86_64.rpm , sha256 : ec2af6f03a535fbd65fe580e94a4e39032f1ff06d6a307dff430540dd822f096 , size : 19M , date : 2017-12-28    
linux-esx-devel-4.9.71-1.ph2.x86_64.rpm , sha256 : 9200d09bc9085e000fbe0c3c88cdc7c1783f373e94e9c5bef29714f0cf8f8aa5 , size : 11M , date : 2017-12-28    
linux-secure-devel-4.9.71-1.ph2.x86_64.rpm , sha256 : 804481dc4a41564afd98a5da9c0a5d46d7de3ffa95b61a076069c636aa1f4b4b , size : 11M , date : 2017-12-28    
linux-esx-debuginfo-4.9.71-1.ph2.x86_64.rpm , sha256 : d7423824f24fa92a7dbf4455237a6b273c3d95d69549cc0a07c127f85933fa12 , size : 202M , date : 2017-12-28    
linux-devel-4.9.71-1.ph2.x86_64.rpm , sha256 : 409abeb364d4eaa19a98f00f9fbb084c99ea127af3905ca027b2ee365647ae86 , size : 11M , date : 2017-12-28    
linux-drivers-gpu-4.9.71-1.ph2.x86_64.rpm , sha256 : c037b3af046f7e8ce71b5f56f274ff5db9122c4f544a38b9d8e9a5e8a6d8f4ed , size : 1.5M , date : 2017-12-28    
linux-secure-docs-4.9.71-1.ph2.x86_64.rpm , sha256 : db5a2bd2b21364e18f8194d0f3a4c549cdae61ed9f5cf9c3f501b2d5e7857cef , size : 7.3M , date : 2017-12-28    
linux-sound-4.9.71-1.ph2.x86_64.rpm , sha256 : f7a3c89b0ade3be7876fac97a99a23d413feee4780092beab584f394d42c27eb , size : 260K , date : 2017-12-28    
linux-secure-4.9.71-1.ph2.x86_64.rpm , sha256 : 6c11be2709f80419cee55cfb51debe764e921ce2bd302eaf7318b1724e729507 , size : 21M , date : 2017-12-28    
linux-secure-debuginfo-4.9.71-1.ph2.x86_64.rpm , sha256 : ba57de2ec6cb58f8fb89c291392390977afa34636d25d13ffee76c5cb7670fa0 , size : 179M , date : 2017-12-28    
linux-esx-docs-4.9.71-1.ph2.x86_64.rpm , sha256 : 35ef6021f82e40cdd7c40df0e2c16056cb048714600a9df9e682791e17edabde , size : 7.3M , date : 2017-12-28    
wget-1.19.1-4.ph2.x86_64.rpm , sha256 : 2a16dd3ab63aa0d88fd3bde3953eec31510b712aa6fe4dd08babd452ae1032d5 , size : 992K , date : 2017-12-28    
wget-debuginfo-1.19.1-4.ph2.x86_64.rpm , sha256 : 5a9a2ba2ff8514d7971ef23902dfeecae8ab4b1b07aea25f5d9d5f42e100ab56 , size : 971K , date : 2017-12-28    
