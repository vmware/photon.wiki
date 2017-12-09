# [Critical] Photon OS Security Update

## Summary
Advisory ID: PHSA-2017-0052      
Type : Security    
Severity : [Critical,Important,Low]   
Issued on : 2017-dec-08     
Affected versions : PhotonOS 1.0      

## Details
An update of [rsync,python2,procmail,libvirt,linux,mongodb,openssh,binutils,glibc] packages for photonOS has been released. 

## Affected Packages:

### [Critical]
rsync - [CVE-2017-16548](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16548)  
python2 - [CVE-2017-1000158](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000158)  
procmail - [CVE-2017-16844](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16844)  

### [Important]
libvirt - [CVE-2017-1000256](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000256)    
linux - [CVE-2017-15115](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15115)   
mongodb - [CVE-2017-15535](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15535)   
binutils - [CVE-2017-16826](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16826) [CVE-2017-16827](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16827) [CVE-2017-16828](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16828) [CVE-2017-16829](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16829) [CVE-2017-16830](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16830) [CVE-2017-16831](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16831) [CVE-2017-16832](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16832)  
glibc - [CVE-2016-5417](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2016-5417)

### [Low]
openssh - [CVE-2017-15906](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15906) 


## Solution
Install the update packages ( tdnf update package_name )      
Note:For package [ linux ] after updating, a reboot is required for taking effect.


## Updated Packages Information
rsync-3.1.2-3.ph1.x86_64.rpm , sha256 : 1ea1b314d1b698da526221fb23b3e7a347422e2a0c48be47f5adebaff2daab89 , size : 334K , date : 2017-12-08 
rsync-debuginfo-3.1.2-3.ph1.x86_64.rpm , sha256 : 91ed008edc0ae0d7e7175957c8a03da9476805d7db00c66090812088294de381 , size : 857K , date : 2017-12-08   
python2-2.7.13-4.ph1.x86_64.rpm , sha256 : 27e27e303b6b87dd0059fa525adb71336f3fb75540de64dca614a762c90820da , size : 729K , date : 2017-12-08     
python2-debuginfo-2.7.13-4.ph1.x86_64.rpm , sha256 : 02bc198af764c5da9c1aad3c6eb2648e6e31f9f409d9f05a8d77b013205157cf , size : 5.4M , date : 2017-12-08   
python2-devel-2.7.13-4.ph1.x86_64.rpm , sha256 : 4e00fcd5e9740772ad8afd213725365ba1c524b1cff70e34d7cdcf47926a5a6e , size : 1.1M , date : 2017-12-08     
python2-libs-2.7.13-4.ph1.x86_64.rpm , sha256 : f709fc923decb9bdfb8ea22eea217742d5002c7adb65be926d82804253a48656 , size : 5.6M , date : 2017-12-08    
python2-tools-2.7.13-4.ph1.x86_64.rpm , sha256 : cd3ca8d9ecce532ab777b158f423acf9c2009712e4ff5a4dc2eb5494a396b81f , size : 9.8K , date : 2017-12-08     
procmail-3.22-4.ph1.x86_64.rpm , sha256 : 589b2bda8000e9389cfd2308e090a94003557f08156f7fa378ac61cd6e4cec32 , size : 122K , date : 2017-12-08     
linux-api-headers-4.4.103-1.ph1.noarch.rpm , sha256 : 6ca2204cbfa2d751b44475508def187cf70e5e111e08c5bd7c1a97fd1d4be0c0 , size : 1.1M , date : 2017-12-08    
linux-4.4.103-1.ph1.x86_64.rpm , sha256 : d5b602071d16a14df4c445670d4ed2216a09178202a20c6150e496f7fb782c39 , size : 18M , date : 2017-12-08   
linux-debuginfo-4.4.103-1.ph1.x86_64.rpm , sha256 : 4c2c51009cacce8b54d7437708366b79adf4da8cf13ea21c395a84019d932c4c , size : 350M , date : 2017-12-08    
linux-dev-4.4.103-1.ph1.x86_64.rpm , sha256 : 61d33c9478d09fa46671c3cdf56c94fffdc327ee42df75a4fb862c32c3258032 , size : 9.9M , date : 2017-12-08  
linux-docs-4.4.103-1.ph1.x86_64.rpm , sha256 : 7da6922089e7eddf1ebdfa500779254df1d1fa7c41681f2d672e980d8acc9998 , size : 6.6M , date : 2017-12-08   
linux-drivers-gpu-4.4.103-1.ph1.x86_64.rpm , sha256 : a3e004bb08281945a6866afa36d3b282ce22838d553c85474619468691b71005 , size : 1.4M , date : 2017-12-08   
linux-esx-4.4.103-1.ph1.x86_64.rpm , sha256 : fb1f3b25d2e209e998e864e9fe41c09005bf3beff5cc654b532f291e8b4d92ea , size : 7.5M , date : 2017-12-08  
linux-esx-debuginfo-4.4.103-1.ph1.x86_64.rpm , sha256 : ba3adc44cc0bc5fa23163ca05996d5715434da9d36055f714780f5381498de12 , size : 159M , date : 2017-12-08    
linux-esx-devel-4.4.103-1.ph1.x86_64.rpm , sha256 : 3830220a4c4cfa36fc0214c876ec9228041627c3575de1e3ef9c5177ff9b5a00 , size : 9.7M , date : 2017-12-08  
linux-esx-docs-4.4.103-1.ph1.x86_64.rpm , sha256 : 679994ec465b09922e545cb88cb26b1c918d3924a0fcdd0587fdb1b1ccdc9b8f , size : 6.6M , date : 2017-12-08   
linux-oprofile-4.4.103-1.ph1.x86_64.rpm , sha256 : 8005fc94477ad3d4e913caa0aa0d25b88c74f74150f2d1b937435363e1f87cb1 , size : 40K , date : 2017-12-08  
linux-sound-4.4.103-1.ph1.x86_64.rpm , sha256 : 14b9715119800942c60ecceab940adacb8085daa2157e4007109a6cf5f237fce , size : 253K , date : 2017-12-08 
linux-tools-4.4.103-1.ph1.x86_64.rpm , sha256 : 35bcf19292755cfbbade97e877ce767ca89d83f5037f534d6c66e5d9698f4d88 , size : 760K , date : 2017-12-08   
mongodb-3.4.10-1.ph1.x86_64.rpm , sha256 : 012fef8590eb5cae96cddb0f07a4199dea31a5d1d128634a66565da085f0165a , size : 56M , date : 2017-12-08 
mongodb-debuginfo-3.4.10-1.ph1.x86_64.rpm , sha256 : ebbb0d70767056f2ca95769c035c5090367e5bff3fc214d78895e11f7623742e , size : 644M , date : 2017-12-08  
openssh-7.4p1-7.ph1.x86_64.rpm , sha256 : 44298708e2e34fa6bb2cf16cc38dd764f5dfdf4630cab36640949c86a6db823c , size : 2.0M , date : 2017-12-08   
openssh-debuginfo-7.4p1-7.ph1.x86_64.rpm , sha256 : 9a647b813e30bccdebbe74e175a4fb3cde2ba78be236027168aad0ffe6586954 , size : 4.3M , date : 2017-12-08   
binutils-2.29.1-2.ph1.x86_64.rpm , sha256 : 7b5b9d928afa690c954ccfc2b62c16073cdad7ea921601c3b7ed60ea57f92eba , size : 7.7M , date : 2017-12-08   
binutils-debuginfo-2.29.1-2.ph1.x86_64.rpm , sha256 : f63dcfdb9064e22caf580212fee2b79ea6b8c81cac055bed5bcb007abe8acf43 , size : 44M , date : 2017-12-08   
binutils-devel-2.29.1-2.ph1.x86_64.rpm , sha256 : 66fefda9d8d45cb87740028b021085ff2b0e79ee8b4e4d48ec3ea40cd237483b , size : 784K , date : 2017-12-08   
glibc-2.22-17.ph1.x86_64.rpm , sha256 : 240cca900683aa260813f5bd6c846212d71f00e41964c9d8acc3753f847724e3 , size : 19M , date : 2017-12-08   
glibc-devel-2.22-17.ph1.x86_64.rpm , sha256 : f961fa3d0842a3b60d7bc5bca2862bffcc5e6f1e90f91e4c4264dda3b963dd69 , size : 9.8M , date : 2017-12-08   
glibc-lang-2.22-17.ph1.x86_64.rpm , sha256 : 499885ea084bef69a8f6166b68b007a0f21b9e8d761930b8570b55cc281d146e , size : 1.4M , date : 2017-12-08 

