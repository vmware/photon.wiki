



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0091
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2017-12-08
  
Affected Release: 1.0

## Details
  
Updates of ['openssh', 'linux', 'procmail', 'rsync', 'glibc', 'mongodb', 'linux-esx', 'binutils', 'python2', 
'zookeeper'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
procmail - ['[CVE-2017-16844](https://nvd.nist.gov/vuln/detail/CVE-2017-16844)']
  
rsync - ['[CVE-2017-16548](https://nvd.nist.gov/vuln/detail/CVE-2017-16548)']
  
mongodb - ['[CVE-2017-15535](https://nvd.nist.gov/vuln/detail/CVE-2017-15535)']
  
python2 - ['[CVE-2017-1000158](https://nvd.nist.gov/vuln/detail/CVE-2017-1000158)']

### Important
  
linux - ['[CVE-2017-7518](https://nvd.nist.gov/vuln/detail/CVE-2017-7518)', 
'[CVE-2017-15115](https://nvd.nist.gov/vuln/detail/CVE-2017-15115)']
  
glibc - ['[CVE-2016-5417](https://nvd.nist.gov/vuln/detail/CVE-2016-5417)']
  
linux-esx - ['[CVE-2017-7518](https://nvd.nist.gov/vuln/detail/CVE-2017-7518)', 
'[CVE-2017-15115](https://nvd.nist.gov/vuln/detail/CVE-2017-15115)']
  
binutils - ['[CVE-2017-16827](https://nvd.nist.gov/vuln/detail/CVE-2017-16827)', 
'[CVE-2017-16828](https://nvd.nist.gov/vuln/detail/CVE-2017-16828)', 
'[CVE-2017-16831](https://nvd.nist.gov/vuln/detail/CVE-2017-16831)', 
'[CVE-2017-16832](https://nvd.nist.gov/vuln/detail/CVE-2017-16832)', 
'[CVE-2017-16830](https://nvd.nist.gov/vuln/detail/CVE-2017-16830)', 
'[CVE-2017-16826](https://nvd.nist.gov/vuln/detail/CVE-2017-16826)', 
'[CVE-2017-16829](https://nvd.nist.gov/vuln/detail/CVE-2017-16829)']
  
zookeeper - ['[CVE-2017-5637](https://nvd.nist.gov/vuln/detail/CVE-2017-5637)']

### Moderate
  
openssh - ['[CVE-2017-15906](https://nvd.nist.gov/vuln/detail/CVE-2017-15906)']
  
linux - ['[CVE-2017-16994](https://nvd.nist.gov/vuln/detail/CVE-2017-16994)', 
'[CVE-2017-16646](https://nvd.nist.gov/vuln/detail/CVE-2017-16646)', 
'[CVE-2017-16650](https://nvd.nist.gov/vuln/detail/CVE-2017-16650)', 
'[CVE-2017-16537](https://nvd.nist.gov/vuln/detail/CVE-2017-16537)', 
'[CVE-2017-18203](https://nvd.nist.gov/vuln/detail/CVE-2017-18203)', 
'[CVE-2017-16536](https://nvd.nist.gov/vuln/detail/CVE-2017-16536)', 
'[CVE-2017-9150](https://nvd.nist.gov/vuln/detail/CVE-2017-9150)', 
'[CVE-2017-16649](https://nvd.nist.gov/vuln/detail/CVE-2017-16649)']
  
linux-esx - ['[CVE-2017-16994](https://nvd.nist.gov/vuln/detail/CVE-2017-16994)', 
'[CVE-2017-16646](https://nvd.nist.gov/vuln/detail/CVE-2017-16646)', 
'[CVE-2017-16650](https://nvd.nist.gov/vuln/detail/CVE-2017-16650)', 
'[CVE-2017-16537](https://nvd.nist.gov/vuln/detail/CVE-2017-16537)', 
'[CVE-2017-18203](https://nvd.nist.gov/vuln/detail/CVE-2017-18203)', 
'[CVE-2017-16536](https://nvd.nist.gov/vuln/detail/CVE-2017-16536)', 
'[CVE-2017-9150](https://nvd.nist.gov/vuln/detail/CVE-2017-9150)', 
'[CVE-2017-16649](https://nvd.nist.gov/vuln/detail/CVE-2017-16649)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'glibc', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
openssh-debuginfo-7.4p1-7.ph1.x86_64.rpm | size : 4.3M , sha256 : 
9a647b813e30bccdebbe74e175a4fb3cde2ba78be236027168aad0ffe6586954 , build time : Thu, 07 Dec 2017 03:17:07 UTC
  
openssh-7.4p1-7.ph1.x86_64.rpm | size : 2.0M , sha256 : 44298708e2e34fa6bb2cf16cc38dd764f5dfdf4630cab36640949c86a6db823c
 , build time : Thu, 07 Dec 2017 03:17:07 UTC
  
linux-esx-4.4.103-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
fb1f3b25d2e209e998e864e9fe41c09005bf3beff5cc654b532f291e8b4d92ea , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-4.4.103-1.ph1.x86_64.rpm | size : 18M , sha256 : d5b602071d16a14df4c445670d4ed2216a09178202a20c6150e496f7fb782c39 
, build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-esx-devel-4.4.103-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
3830220a4c4cfa36fc0214c876ec9228041627c3575de1e3ef9c5177ff9b5a00 , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-docs-4.4.103-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
7da6922089e7eddf1ebdfa500779254df1d1fa7c41681f2d672e980d8acc9998 , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-sound-4.4.103-1.ph1.x86_64.rpm | size : 256K , sha256 : 
14b9715119800942c60ecceab940adacb8085daa2157e4007109a6cf5f237fce , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-tools-4.4.103-1.ph1.x86_64.rpm | size : 760K , sha256 : 
35bcf19292755cfbbade97e877ce767ca89d83f5037f534d6c66e5d9698f4d88 , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-drivers-gpu-4.4.103-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
a3e004bb08281945a6866afa36d3b282ce22838d553c85474619468691b71005 , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-esx-debuginfo-4.4.103-1.ph1.x86_64.rpm | size : 159M , sha256 : 
ba3adc44cc0bc5fa23163ca05996d5715434da9d36055f714780f5381498de12 , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-oprofile-4.4.103-1.ph1.x86_64.rpm | size : 40K , sha256 : 
8005fc94477ad3d4e913caa0aa0d25b88c74f74150f2d1b937435363e1f87cb1 , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-debuginfo-4.4.103-1.ph1.x86_64.rpm | size : 350M , sha256 : 
4c2c51009cacce8b54d7437708366b79adf4da8cf13ea21c395a84019d932c4c , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-esx-docs-4.4.103-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
679994ec465b09922e545cb88cb26b1c918d3924a0fcdd0587fdb1b1ccdc9b8f , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-api-headers-4.4.103-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
6ca2204cbfa2d751b44475508def187cf70e5e111e08c5bd7c1a97fd1d4be0c0 , build time : Thu, 07 Dec 2017 02:37:47 UTC
  
linux-dev-4.4.103-1.ph1.x86_64.rpm | size : 10M , sha256 : 
61d33c9478d09fa46671c3cdf56c94fffdc327ee42df75a4fb862c32c3258032 , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-esx-4.4.103-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
fb1f3b25d2e209e998e864e9fe41c09005bf3beff5cc654b532f291e8b4d92ea , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-4.4.103-1.ph1.x86_64.rpm | size : 18M , sha256 : d5b602071d16a14df4c445670d4ed2216a09178202a20c6150e496f7fb782c39 
, build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-esx-devel-4.4.103-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
3830220a4c4cfa36fc0214c876ec9228041627c3575de1e3ef9c5177ff9b5a00 , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-docs-4.4.103-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
7da6922089e7eddf1ebdfa500779254df1d1fa7c41681f2d672e980d8acc9998 , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-sound-4.4.103-1.ph1.x86_64.rpm | size : 256K , sha256 : 
14b9715119800942c60ecceab940adacb8085daa2157e4007109a6cf5f237fce , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-tools-4.4.103-1.ph1.x86_64.rpm | size : 760K , sha256 : 
35bcf19292755cfbbade97e877ce767ca89d83f5037f534d6c66e5d9698f4d88 , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-drivers-gpu-4.4.103-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
a3e004bb08281945a6866afa36d3b282ce22838d553c85474619468691b71005 , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-esx-debuginfo-4.4.103-1.ph1.x86_64.rpm | size : 159M , sha256 : 
ba3adc44cc0bc5fa23163ca05996d5715434da9d36055f714780f5381498de12 , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-oprofile-4.4.103-1.ph1.x86_64.rpm | size : 40K , sha256 : 
8005fc94477ad3d4e913caa0aa0d25b88c74f74150f2d1b937435363e1f87cb1 , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-debuginfo-4.4.103-1.ph1.x86_64.rpm | size : 350M , sha256 : 
4c2c51009cacce8b54d7437708366b79adf4da8cf13ea21c395a84019d932c4c , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
linux-esx-docs-4.4.103-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
679994ec465b09922e545cb88cb26b1c918d3924a0fcdd0587fdb1b1ccdc9b8f , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-api-headers-4.4.103-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
6ca2204cbfa2d751b44475508def187cf70e5e111e08c5bd7c1a97fd1d4be0c0 , build time : Thu, 07 Dec 2017 02:37:47 UTC
  
linux-dev-4.4.103-1.ph1.x86_64.rpm | size : 10M , sha256 : 
61d33c9478d09fa46671c3cdf56c94fffdc327ee42df75a4fb862c32c3258032 , build time : Thu, 07 Dec 2017 04:17:09 UTC
  
procmail-3.22-4.ph1.x86_64.rpm | size : 124K , sha256 : 589b2bda8000e9389cfd2308e090a94003557f08156f7fa378ac61cd6e4cec32
 , build time : Thu, 07 Dec 2017 02:52:35 UTC
  
rsync-3.1.2-3.ph1.x86_64.rpm | size : 336K , sha256 : 1ea1b314d1b698da526221fb23b3e7a347422e2a0c48be47f5adebaff2daab89 ,
 build time : Thu, 07 Dec 2017 03:11:36 UTC
  
rsync-debuginfo-3.1.2-3.ph1.x86_64.rpm | size : 860K , sha256 : 
91ed008edc0ae0d7e7175957c8a03da9476805d7db00c66090812088294de381 , build time : Thu, 07 Dec 2017 03:11:36 UTC
  
glibc-2.22-17.ph1.x86_64.rpm | size : 19M , sha256 : 240cca900683aa260813f5bd6c846212d71f00e41964c9d8acc3753f847724e3 , 
build time : Thu, 07 Dec 2017 02:42:02 UTC
  
glibc-lang-2.22-17.ph1.x86_64.rpm | size : 1.4M , sha256 : 
499885ea084bef69a8f6166b68b007a0f21b9e8d761930b8570b55cc281d146e , build time : Thu, 07 Dec 2017 02:42:02 UTC
  
glibc-devel-2.22-17.ph1.x86_64.rpm | size : 9.8M , sha256 : 
f961fa3d0842a3b60d7bc5bca2862bffcc5e6f1e90f91e4c4264dda3b963dd69 , build time : Thu, 07 Dec 2017 02:42:02 UTC
  
mongodb-3.4.10-1.ph1.x86_64.rpm | size : 56M , sha256 : 012fef8590eb5cae96cddb0f07a4199dea31a5d1d128634a66565da085f0165a
 , build time : Thu, 07 Dec 2017 04:16:06 UTC
  
mongodb-debuginfo-3.4.10-1.ph1.x86_64.rpm | size : 644M , sha256 : 
ebbb0d70767056f2ca95769c035c5090367e5bff3fc214d78895e11f7623742e , build time : Thu, 07 Dec 2017 04:16:06 UTC
  
linux-esx-debuginfo-4.4.103-1.ph1.x86_64.rpm | size : 159M , sha256 : 
ba3adc44cc0bc5fa23163ca05996d5715434da9d36055f714780f5381498de12 , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-esx-devel-4.4.103-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
3830220a4c4cfa36fc0214c876ec9228041627c3575de1e3ef9c5177ff9b5a00 , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-esx-docs-4.4.103-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
679994ec465b09922e545cb88cb26b1c918d3924a0fcdd0587fdb1b1ccdc9b8f , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-esx-4.4.103-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
fb1f3b25d2e209e998e864e9fe41c09005bf3beff5cc654b532f291e8b4d92ea , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-esx-debuginfo-4.4.103-1.ph1.x86_64.rpm | size : 159M , sha256 : 
ba3adc44cc0bc5fa23163ca05996d5715434da9d36055f714780f5381498de12 , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-esx-devel-4.4.103-1.ph1.x86_64.rpm | size : 9.7M , sha256 : 
3830220a4c4cfa36fc0214c876ec9228041627c3575de1e3ef9c5177ff9b5a00 , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-esx-docs-4.4.103-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
679994ec465b09922e545cb88cb26b1c918d3924a0fcdd0587fdb1b1ccdc9b8f , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
linux-esx-4.4.103-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
fb1f3b25d2e209e998e864e9fe41c09005bf3beff5cc654b532f291e8b4d92ea , build time : Thu, 07 Dec 2017 03:49:29 UTC
  
binutils-debuginfo-2.29.1-2.ph1.x86_64.rpm | size : 44M , sha256 : 
f63dcfdb9064e22caf580212fee2b79ea6b8c81cac055bed5bcb007abe8acf43 , build time : Thu, 07 Dec 2017 02:45:35 UTC
  
binutils-2.29.1-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
7b5b9d928afa690c954ccfc2b62c16073cdad7ea921601c3b7ed60ea57f92eba , build time : Thu, 07 Dec 2017 02:45:35 UTC
  
binutils-devel-2.29.1-2.ph1.x86_64.rpm | size : 784K , sha256 : 
66fefda9d8d45cb87740028b021085ff2b0e79ee8b4e4d48ec3ea40cd237483b , build time : Thu, 07 Dec 2017 02:45:35 UTC
  
python2-devel-2.7.13-4.ph1.x86_64.rpm | size : 1.1M , sha256 : 
4e00fcd5e9740772ad8afd213725365ba1c524b1cff70e34d7cdcf47926a5a6e , build time : Thu, 07 Dec 2017 02:48:52 UTC
  
python2-libs-2.7.13-4.ph1.x86_64.rpm | size : 5.6M , sha256 : 
f709fc923decb9bdfb8ea22eea217742d5002c7adb65be926d82804253a48656 , build time : Thu, 07 Dec 2017 02:48:52 UTC
  
python2-2.7.13-4.ph1.x86_64.rpm | size : 732K , sha256 : 
27e27e303b6b87dd0059fa525adb71336f3fb75540de64dca614a762c90820da , build time : Thu, 07 Dec 2017 02:48:52 UTC
  
python2-tools-2.7.13-4.ph1.x86_64.rpm | size : 12K , sha256 : 
cd3ca8d9ecce532ab777b158f423acf9c2009712e4ff5a4dc2eb5494a396b81f , build time : Thu, 07 Dec 2017 02:48:52 UTC
  
python2-debuginfo-2.7.13-4.ph1.x86_64.rpm | size : 5.4M , sha256 : 
02bc198af764c5da9c1aad3c6eb2648e6e31f9f409d9f05a8d77b013205157cf , build time : Thu, 07 Dec 2017 02:48:52 UTC
  
zookeeper-3.4.10-2.ph1.x86_64.rpm | size : 3.1M , sha256 : 
4c8998d13f6055cad1b00f5e11fec4f0a6355fdfb3262b54a4420f695e8dc64d , build time : Thu, 07 Dec 2017 03:17:20 UTC
