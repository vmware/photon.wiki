



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0187
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-11-14
  
Affected Release: 2.0

## Details
  
Updates of ['python2', 'file', 'libpcap', 'python3', 'tar', 'etcd', 'haproxy'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
file - ['[CVE-2019-18218](https://nvd.nist.gov/vuln/detail/CVE-2019-18218)']
  
libpcap - ['[CVE-2018-16301](https://nvd.nist.gov/vuln/detail/CVE-2018-16301)']

### Important
  
python2 - ['[CVE-2019-17514](https://nvd.nist.gov/vuln/detail/CVE-2019-17514)']
  
libpcap - ['[CVE-2019-15163](https://nvd.nist.gov/vuln/detail/CVE-2019-15163)']
  
python3 - ['[CVE-2019-17514](https://nvd.nist.gov/vuln/detail/CVE-2019-17514)']
  
tar - ['[CVE-2016-6321](https://nvd.nist.gov/vuln/detail/CVE-2016-6321)']
  
etcd - ['[CVE-2018-16886](https://nvd.nist.gov/vuln/detail/CVE-2018-16886)']
  
haproxy - ['[CVE-2019-18277](https://nvd.nist.gov/vuln/detail/CVE-2019-18277)']

### Moderate
  
libpcap - ['[CVE-2019-15162](https://nvd.nist.gov/vuln/detail/CVE-2019-15162)', 
'[CVE-2019-15165](https://nvd.nist.gov/vuln/detail/CVE-2019-15165)', 
'[CVE-2019-15164](https://nvd.nist.gov/vuln/detail/CVE-2019-15164)', 
'[CVE-2019-15161](https://nvd.nist.gov/vuln/detail/CVE-2019-15161)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
python2-2.7.15-12.ph2.x86_64.rpm | size : 776K , sha256 : 
33b71c6e065187c1598f9cb950312eee8bb18673957c7904487c70ccec6598eb , build time : Thu, 14 Nov 2019 06:18:10 UTC
  
python2-libs-2.7.15-12.ph2.x86_64.rpm | size : 5.7M , sha256 : 
7cc721e3d1e6f72672eb56912b15cbb924d41bb9e3a3669e046e2e9b1286d211 , build time : Thu, 14 Nov 2019 06:18:10 UTC
  
python-xml-2.7.15-12.ph2.x86_64.rpm | size : 96K , sha256 : 
f01daf48bb42c122afaafbba36d46007b09ac3d2b02e3210612a770db73c7707 , build time : Thu, 14 Nov 2019 06:18:10 UTC
  
python-curses-2.7.15-12.ph2.x86_64.rpm | size : 56K , sha256 : 
902f96cf9ef79419f6657e4b52489d3a95e6bce308c014b2f8c2f9207729294c , build time : Thu, 14 Nov 2019 06:18:10 UTC
  
python2-devel-2.7.15-12.ph2.x86_64.rpm | size : 1.1M , sha256 : 
feb0b8d0ad065ca139f16988b7585546eb0e204561ab7c03bcbd6eea3b668517 , build time : Thu, 14 Nov 2019 06:18:10 UTC
  
python2-tools-2.7.15-12.ph2.x86_64.rpm | size : 12K , sha256 : 
54b1cb6d6f3e916456ff843466189c0d0fe4ec191782eb604c1ba8e47a99b4e5 , build time : Thu, 14 Nov 2019 06:18:10 UTC
  
python2-test-2.7.15-12.ph2.x86_64.rpm | size : 2.6M , sha256 : 
de8ac4ba64108f3f47353a19b81e2158f373e0c37e001c61114a2f0dad7e5595 , build time : Thu, 14 Nov 2019 06:18:10 UTC
  
file-5.30-5.ph2.x86_64.rpm | size : 36K , sha256 : 63e77955fbdb771533d78824dceb86acb361f734045edcfeadc81e8c651eb259 , 
build time : Thu, 14 Nov 2019 06:10:09 UTC
  
file-libs-5.30-5.ph2.x86_64.rpm | size : 312K , sha256 : 
f1b7fed8b9c36ee348cf2c4186b378295f2e9f4253732b34bdbdf0087cfa887b , build time : Thu, 14 Nov 2019 06:10:09 UTC
  
file-devel-5.30-5.ph2.x86_64.rpm | size : 16K , sha256 : 
9ae907c05843d62dec2af48cfc1d0685d20020964ca6e1494301f10a7e7a8abc , build time : Thu, 14 Nov 2019 06:10:09 UTC
  
libpcap-1.9.1-1.ph2.x86_64.rpm | size : 436K , sha256 : c772f781c416539fb29b289a9e575e023c051a2817831f11e83322257cd4b33d
 , build time : Thu, 14 Nov 2019 06:25:35 UTC
  
libpcap-1.9.1-1.ph2.x86_64.rpm | size : 436K , sha256 : c772f781c416539fb29b289a9e575e023c051a2817831f11e83322257cd4b33d
 , build time : Thu, 14 Nov 2019 06:25:35 UTC
  
libpcap-1.9.1-1.ph2.x86_64.rpm | size : 436K , sha256 : c772f781c416539fb29b289a9e575e023c051a2817831f11e83322257cd4b33d
 , build time : Thu, 14 Nov 2019 06:25:35 UTC
  
python3-3.6.5-11.ph2.x86_64.rpm | size : 1.1M , sha256 : 
4a3abd10c72e59d8f792236a38e0a528edcdfaac2848beb693f357f14d368e4c , build time : Thu, 14 Nov 2019 06:18:29 UTC
  
python3-libs-3.6.5-11.ph2.x86_64.rpm | size : 7.5M , sha256 : 
a8dc79e49bd1387f73f7a282fff36413c85088d01c51b180cbdbc1a39b5b72f1 , build time : Thu, 14 Nov 2019 06:18:29 UTC
  
python3-xml-3.6.5-11.ph2.x86_64.rpm | size : 96K , sha256 : 
77c7b60d0ad13347316ea34378cf91ceca8c4f81952430666832336146a185b1 , build time : Thu, 14 Nov 2019 06:18:29 UTC
  
python3-curses-3.6.5-11.ph2.x86_64.rpm | size : 56K , sha256 : 
224baeb641f97f5af39f36d871ca1eb0e49b6d63d32eb767daea414385a8882d , build time : Thu, 14 Nov 2019 06:18:29 UTC
  
python3-devel-3.6.5-11.ph2.x86_64.rpm | size : 172K , sha256 : 
719f091a899ff8b26b7c17f3e01ca6c89ce9b99b636e3311ccbbb6b867648f27 , build time : Thu, 14 Nov 2019 06:18:29 UTC
  
python3-tools-3.6.5-11.ph2.x86_64.rpm | size : 168K , sha256 : 
d5c57d6ceff759991cdfb5fa8afba6dc96f8dc81b678dbb0d57592663a76df70 , build time : Thu, 14 Nov 2019 06:18:29 UTC
  
python3-setuptools-3.6.5-11.ph2.noarch.rpm | size : 548K , sha256 : 
97a19140afc7acdd7d425e2c2922fe1eb3ad22bf0f2ec0686128de57bb65d0a7 , build time : Thu, 14 Nov 2019 06:18:29 UTC
  
python3-test-3.6.5-11.ph2.x86_64.rpm | size : 3.4M , sha256 : 
f2f37b85aa5d9ff9be84bf9ffb4999755604ef49c29e1d26f186435dd811c07d , build time : Thu, 14 Nov 2019 06:18:29 UTC
  
tar-1.29-4.ph2.x86_64.rpm | size : 1.3M , sha256 : b5147c0f3829e170f83bb6cd7dc14fbcaed5b8c104b6e9665bb2d3178cd88bd5 , 
build time : Thu, 14 Nov 2019 06:15:14 UTC
  
etcd-3.3.13-1.ph2.x86_64.rpm | size : 13M , sha256 : ffd9a20adb505d136adee8ed1592dad8b9a9a66cf913ade89fb5aecb2d2736d4 , 
build time : Thu, 14 Nov 2019 06:25:36 UTC
  
haproxy-2.0.6-1.ph2.x86_64.rpm | size : 872K , sha256 : ea39399ddac222d2c09eb367d782e689fa5869a2558ac6cfd33f604f584f4603
 , build time : Thu, 14 Nov 2019 06:26:55 UTC
  
haproxy-doc-2.0.6-1.ph2.x86_64.rpm | size : 396K , sha256 : 
2013a89ad1b37a0b71ddbc4668ad154b23b87a7041b0ef1d774a1d8deb31821e , build time : Thu, 14 Nov 2019 06:26:55 UTC
