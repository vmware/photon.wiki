



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-3.0-0047
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2020-01-15
  
Affected Release: 3.0

## Details
  
Updates of ['sysstat', 'libxslt', 'unbound', 'ncurses', 'ruby', 'haproxy', 'git', 'oniguruma', 'libssh2'] packages of 
Photon OS have been released.
## Affected Packages

### Critical
  
sysstat - ['[CVE-2019-19725](https://nvd.nist.gov/vuln/detail/CVE-2019-19725)']
  
haproxy - ['[CVE-2019-19330](https://nvd.nist.gov/vuln/detail/CVE-2019-19330)']
  
oniguruma - ['[CVE-2019-19012](https://nvd.nist.gov/vuln/detail/CVE-2019-19012)']

### Important
  
libxslt - ['[CVE-2019-5815](https://nvd.nist.gov/vuln/detail/CVE-2019-5815)']
  
unbound - ['[CVE-2019-18934](https://nvd.nist.gov/vuln/detail/CVE-2019-18934)']
  
ruby - ['[CVE-2019-16201](https://nvd.nist.gov/vuln/detail/CVE-2019-16201)', 
'[CVE-2020-5247](https://nvd.nist.gov/vuln/detail/CVE-2020-5247)', 
'[CVE-2019-16255](https://nvd.nist.gov/vuln/detail/CVE-2019-16255)']
  
git - ['[CVE-2019-19604](https://nvd.nist.gov/vuln/detail/CVE-2019-19604)']
  
oniguruma - ['[CVE-2019-19203](https://nvd.nist.gov/vuln/detail/CVE-2019-19203)', 
'[CVE-2019-19246](https://nvd.nist.gov/vuln/detail/CVE-2019-19246)', 
'[CVE-2019-19204](https://nvd.nist.gov/vuln/detail/CVE-2019-19204)']
  
libssh2 - ['[CVE-2019-17498](https://nvd.nist.gov/vuln/detail/CVE-2019-17498)']

### Moderate
  
ncurses - ['[CVE-2019-17594](https://nvd.nist.gov/vuln/detail/CVE-2019-17594)', 
'[CVE-2019-17595](https://nvd.nist.gov/vuln/detail/CVE-2019-17595)']
  
ruby - ['[CVE-2019-15845](https://nvd.nist.gov/vuln/detail/CVE-2019-15845)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
sysstat-12.2.0-1.ph3.x86_64.rpm | size : 536K , sha256 : 
38355d70fa8647858a8b86f05216141091c4a26e1aed4d4cb011a6030ae88896 , build time : Wed, 15 Jan 2020 03:37:25 UTC
  
libxslt-1.1.32-6.ph3.x86_64.rpm | size : 172K , sha256 : 
d5eb19fc718735c912828af34c2bb52a723e04df5bfe55132b3aa575eaac684f , build time : Wed, 15 Jan 2020 03:17:56 UTC
  
libxslt-devel-1.1.32-6.ph3.x86_64.rpm | size : 348K , sha256 : 
419a9d314ddea92e4fc5ca0554596df98ecbf6ef30c7de2c149dc36d0b45500f , build time : Wed, 15 Jan 2020 03:17:56 UTC
  
unbound-1.8.0-3.ph3.x86_64.rpm | size : 1.7M , sha256 : 8ac23285b20c8acf32859bffd50e4e649c7c90cd3647d45dad998f8561783f28
 , build time : Wed, 15 Jan 2020 03:34:29 UTC
  
unbound-devel-1.8.0-3.ph3.x86_64.rpm | size : 20K , sha256 : 
c6545ebed0b727c6392600012e7710788553286e432e6e1899bf9387f0570c99 , build time : Wed, 15 Jan 2020 03:34:29 UTC
  
unbound-docs-1.8.0-3.ph3.x86_64.rpm | size : 64K , sha256 : 
0a68d848baa5a285e32b3a22ec1c1a15be96a818231672d0bc4d9f16c2e613ba , build time : Wed, 15 Jan 2020 03:34:29 UTC
  
ncurses-6.1-2.ph3.x86_64.rpm | size : 208K , sha256 : 9da06013ceeebdf1f5d48bbc5ea2c1e935aa8b202ece9f51ebae7955b6701f8a ,
 build time : Wed, 15 Jan 2020 03:16:55 UTC
  
ncurses-compat-6.1-2.ph3.x86_64.rpm | size : 256K , sha256 : 
ac56c92b9c34c391657395be334816da81b02cf86febcc7f332f37a8272aa2b3 , build time : Wed, 15 Jan 2020 03:16:55 UTC
  
ncurses-devel-6.1-2.ph3.x86_64.rpm | size : 1.4M , sha256 : 
7a47b373fe03a26561994db29860ce1fcec20aa9e1a0007395ff60558564dbad , build time : Wed, 15 Jan 2020 03:16:55 UTC
  
ncurses-libs-6.1-2.ph3.x86_64.rpm | size : 276K , sha256 : 
2469b4b3275ab811b155e23f7ed02bb171d77f122a9b41c63e13f007ec9f05b1 , build time : Wed, 15 Jan 2020 03:16:55 UTC
  
ncurses-terminfo-6.1-2.ph3.x86_64.rpm | size : 620K , sha256 : 
fc4e9b612bbe7a74f1628a8eb4d2ec6d63195768e7c665cd532341d556299dea , build time : Wed, 15 Jan 2020 03:16:55 UTC
  
ncurses-6.1-2.ph3.x86_64.rpm | size : 208K , sha256 : 9da06013ceeebdf1f5d48bbc5ea2c1e935aa8b202ece9f51ebae7955b6701f8a ,
 build time : Wed, 15 Jan 2020 03:16:55 UTC
  
ncurses-compat-6.1-2.ph3.x86_64.rpm | size : 256K , sha256 : 
ac56c92b9c34c391657395be334816da81b02cf86febcc7f332f37a8272aa2b3 , build time : Wed, 15 Jan 2020 03:16:55 UTC
  
ncurses-devel-6.1-2.ph3.x86_64.rpm | size : 1.4M , sha256 : 
7a47b373fe03a26561994db29860ce1fcec20aa9e1a0007395ff60558564dbad , build time : Wed, 15 Jan 2020 03:16:55 UTC
  
ncurses-libs-6.1-2.ph3.x86_64.rpm | size : 276K , sha256 : 
2469b4b3275ab811b155e23f7ed02bb171d77f122a9b41c63e13f007ec9f05b1 , build time : Wed, 15 Jan 2020 03:16:55 UTC
  
ncurses-terminfo-6.1-2.ph3.x86_64.rpm | size : 620K , sha256 : 
fc4e9b612bbe7a74f1628a8eb4d2ec6d63195768e7c665cd532341d556299dea , build time : Wed, 15 Jan 2020 03:16:55 UTC
  
ruby-2.5.7-1.ph3.x86_64.rpm | size : 9.4M , sha256 : 048a4ab4ba3955737128968bec84d3bac3822e1104ca66a44878144e836d06e6 , 
build time : Wed, 15 Jan 2020 03:34:37 UTC
  
ruby-2.5.7-1.ph3.x86_64.rpm | size : 9.4M , sha256 : 048a4ab4ba3955737128968bec84d3bac3822e1104ca66a44878144e836d06e6 , 
build time : Wed, 15 Jan 2020 03:34:37 UTC
  
ruby-2.5.7-1.ph3.x86_64.rpm | size : 9.4M , sha256 : 048a4ab4ba3955737128968bec84d3bac3822e1104ca66a44878144e836d06e6 , 
build time : Wed, 15 Jan 2020 03:34:37 UTC
  
ruby-2.5.7-1.ph3.x86_64.rpm | size : 9.4M , sha256 : 048a4ab4ba3955737128968bec84d3bac3822e1104ca66a44878144e836d06e6 , 
build time : Wed, 15 Jan 2020 03:34:37 UTC
  
ruby-2.5.7-1.ph3.x86_64.rpm | size : 9.4M , sha256 : 048a4ab4ba3955737128968bec84d3bac3822e1104ca66a44878144e836d06e6 , 
build time : Wed, 15 Jan 2020 03:34:37 UTC
  
ruby-2.5.7-1.ph3.x86_64.rpm | size : 9.4M , sha256 : 048a4ab4ba3955737128968bec84d3bac3822e1104ca66a44878144e836d06e6 , 
build time : Wed, 15 Jan 2020 03:34:37 UTC
  
ruby-2.5.7-1.ph3.x86_64.rpm | size : 9.4M , sha256 : 048a4ab4ba3955737128968bec84d3bac3822e1104ca66a44878144e836d06e6 , 
build time : Wed, 15 Jan 2020 03:34:37 UTC
  
ruby-2.5.7-1.ph3.x86_64.rpm | size : 9.4M , sha256 : 048a4ab4ba3955737128968bec84d3bac3822e1104ca66a44878144e836d06e6 , 
build time : Wed, 15 Jan 2020 03:34:37 UTC
  
haproxy-2.0.10-1.ph3.x86_64.rpm | size : 852K , sha256 : 
0a1bfff1a8256df1b89ade65e3c3b000caa3a52f13ec2c4d0ada5e8297a9a723 , build time : Wed, 15 Jan 2020 03:32:25 UTC
  
haproxy-doc-2.0.10-1.ph3.x86_64.rpm | size : 400K , sha256 : 
98ab216d055b63dcf04077e1d7137437f6d55a11bbf4788d057867dde2e8f8b4 , build time : Wed, 15 Jan 2020 03:32:25 UTC
  
git-2.23.1-1.ph3.x86_64.rpm | size : 12M , sha256 : 6965272943512952570b3145a2aba66c0b382d8b6ec3c0b064983df8a64978a2 , 
build time : Wed, 15 Jan 2020 03:28:04 UTC
  
git-lang-2.23.1-1.ph3.x86_64.rpm | size : 2.0M , sha256 : 
239c1a892f91f0cac18b3e8af87c7ecc521ba1dbf85b89b67b1755d44180b483 , build time : Wed, 15 Jan 2020 03:28:04 UTC
  
oniguruma-6.9.3-2.ph3.x86_64.rpm | size : 196K , sha256 : 
7d10b63abd6a94712ae9aeebacf264377b898112273804911b0f832eeb44aa8e , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-devel-6.9.3-2.ph3.x86_64.rpm | size : 32K , sha256 : 
a5968240bffdada178edbce41093cba3a77e8576c768236d04a1b20dc5233439 , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-6.9.3-2.ph3.x86_64.rpm | size : 196K , sha256 : 
7d10b63abd6a94712ae9aeebacf264377b898112273804911b0f832eeb44aa8e , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-devel-6.9.3-2.ph3.x86_64.rpm | size : 32K , sha256 : 
a5968240bffdada178edbce41093cba3a77e8576c768236d04a1b20dc5233439 , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-6.9.3-2.ph3.x86_64.rpm | size : 196K , sha256 : 
7d10b63abd6a94712ae9aeebacf264377b898112273804911b0f832eeb44aa8e , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-devel-6.9.3-2.ph3.x86_64.rpm | size : 32K , sha256 : 
a5968240bffdada178edbce41093cba3a77e8576c768236d04a1b20dc5233439 , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-6.9.3-2.ph3.x86_64.rpm | size : 196K , sha256 : 
7d10b63abd6a94712ae9aeebacf264377b898112273804911b0f832eeb44aa8e , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-devel-6.9.3-2.ph3.x86_64.rpm | size : 32K , sha256 : 
a5968240bffdada178edbce41093cba3a77e8576c768236d04a1b20dc5233439 , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-6.9.3-2.ph3.x86_64.rpm | size : 196K , sha256 : 
7d10b63abd6a94712ae9aeebacf264377b898112273804911b0f832eeb44aa8e , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-devel-6.9.3-2.ph3.x86_64.rpm | size : 32K , sha256 : 
a5968240bffdada178edbce41093cba3a77e8576c768236d04a1b20dc5233439 , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-6.9.3-2.ph3.x86_64.rpm | size : 196K , sha256 : 
7d10b63abd6a94712ae9aeebacf264377b898112273804911b0f832eeb44aa8e , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-devel-6.9.3-2.ph3.x86_64.rpm | size : 32K , sha256 : 
a5968240bffdada178edbce41093cba3a77e8576c768236d04a1b20dc5233439 , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-6.9.3-2.ph3.x86_64.rpm | size : 196K , sha256 : 
7d10b63abd6a94712ae9aeebacf264377b898112273804911b0f832eeb44aa8e , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-devel-6.9.3-2.ph3.x86_64.rpm | size : 32K , sha256 : 
a5968240bffdada178edbce41093cba3a77e8576c768236d04a1b20dc5233439 , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-6.9.3-2.ph3.x86_64.rpm | size : 196K , sha256 : 
7d10b63abd6a94712ae9aeebacf264377b898112273804911b0f832eeb44aa8e , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
oniguruma-devel-6.9.3-2.ph3.x86_64.rpm | size : 32K , sha256 : 
a5968240bffdada178edbce41093cba3a77e8576c768236d04a1b20dc5233439 , build time : Wed, 15 Jan 2020 03:17:47 UTC
  
libssh2-1.9.0-2.ph3.x86_64.rpm | size : 112K , sha256 : 9d198e2b42cecdbe5c37749a4d30d59d571b2ce2e15deae920bf65347ee4cea9
 , build time : Wed, 15 Jan 2020 03:17:57 UTC
  
libssh2-devel-1.9.0-2.ph3.x86_64.rpm | size : 140K , sha256 : 
35921aa53c4caf6f582b8afb79d8f778d4146a8ef0ae0d2df7d479a7a88230a4 , build time : Wed, 15 Jan 2020 03:17:57 UTC
