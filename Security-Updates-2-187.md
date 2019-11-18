# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0187    
Type : Security   
Severity : {'Low', 'Critical', 'Important'}    
Issued on : 2019-11-14   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'haproxy', 'etcd', 'file', 'libpcap', 'tar', 'python3', 'python2'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
libpcap - ['[CVE-2018-16301](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16301)']    
file - ['[CVE-2019-18218](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18218)']    
### Important    
haproxy - ['[CVE-2019-18277](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18277)']    
etcd - ['[CVE-2018-16886](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16886)']    
libpcap - ['[CVE-2019-15163](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15163)']    
tar - ['[CVE-2016-6321](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2016-6321)']    
python3 - ['[CVE-2019-17514](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17514)']    
python2 - ['[CVE-2019-17514](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-17514)']    
### Moderate    
libpcap - ['[CVE-2019-15165](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15165)', '[CVE-2019-15162](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15162)', '[CVE-2019-15164](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15164)', '[CVE-2019-15161](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15161)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
haproxy-doc-2.0.6-1.ph2.x86_64.rpm , sha256 : 2013a89ad1b37a0b71ddbc4668ad154b23b87a7041b0ef1d774a1d8deb31821e , size : 396K , build_date : Thu, 14 Nov 2019 06:26:55 UTC    
haproxy-debuginfo-2.0.6-1.ph2.x86_64.rpm , sha256 : cdd64c50188bb2d018f7509cd6fa8a0e44b831f817bdff6bad762098994c1844 , size : 5.9M , build_date : Thu, 14 Nov 2019 06:26:55 UTC    
haproxy-2.0.6-1.ph2.x86_64.rpm , sha256 : ea39399ddac222d2c09eb367d782e689fa5869a2558ac6cfd33f604f584f4603 , size : 871K , build_date : Thu, 14 Nov 2019 06:26:55 UTC    
etcd-3.3.13-1.ph2.x86_64.rpm , sha256 : ffd9a20adb505d136adee8ed1592dad8b9a9a66cf913ade89fb5aecb2d2736d4 , size : 13M , build_date : Thu, 14 Nov 2019 06:25:36 UTC    
etcd-debuginfo-3.3.13-1.ph2.x86_64.rpm , sha256 : 6649a2e8b415f1349795fd73857e7e37265a319f30de068506ab7b5f5279d878 , size : 9.2M , build_date : Thu, 14 Nov 2019 06:25:36 UTC    
file-5.30-5.ph2.x86_64.rpm , sha256 : 63e77955fbdb771533d78824dceb86acb361f734045edcfeadc81e8c651eb259 , size : 33K , build_date : Thu, 14 Nov 2019 06:10:09 UTC    
file-libs-5.30-5.ph2.x86_64.rpm , sha256 : f1b7fed8b9c36ee348cf2c4186b378295f2e9f4253732b34bdbdf0087cfa887b , size : 310K , build_date : Thu, 14 Nov 2019 06:10:09 UTC    
file-devel-5.30-5.ph2.x86_64.rpm , sha256 : 9ae907c05843d62dec2af48cfc1d0685d20020964ca6e1494301f10a7e7a8abc , size : 14K , build_date : Thu, 14 Nov 2019 06:10:09 UTC    
file-debuginfo-5.30-5.ph2.x86_64.rpm , sha256 : 9c5bba6a3adf53a0edb92eb534dcdf31d9d057ffb1d522c6f73dc6277518a8f3 , size : 269K , build_date : Thu, 14 Nov 2019 06:10:09 UTC    
libpcap-debuginfo-1.9.1-1.ph2.x86_64.rpm , sha256 : c1e19fb14236abe53abc3ac3dd09bcaa112df5dfead6a33fde04077e64753eb2 , size : 593K , build_date : Thu, 14 Nov 2019 06:25:35 UTC    
libpcap-1.9.1-1.ph2.x86_64.rpm , sha256 : c772f781c416539fb29b289a9e575e023c051a2817831f11e83322257cd4b33d , size : 433K , build_date : Thu, 14 Nov 2019 06:25:35 UTC    
tar-debuginfo-1.29-4.ph2.x86_64.rpm , sha256 : 1df75c47c4c73581230c6679b697372e93dfb51a4b569dcb46e2f4d9a4e9930f , size : 1.1M , build_date : Thu, 14 Nov 2019 06:15:14 UTC    
tar-1.29-4.ph2.x86_64.rpm , sha256 : b5147c0f3829e170f83bb6cd7dc14fbcaed5b8c104b6e9665bb2d3178cd88bd5 , size : 1.3M , build_date : Thu, 14 Nov 2019 06:15:14 UTC    
python3-pip-3.6.5-11.ph2.noarch.rpm , sha256 : 8f04a65f0d972514ab14600df22e4c7b55e5dbf4f611867134b2194517743d08 , size : 1.3M , build_date : Thu, 14 Nov 2019 06:18:29 UTC    
python3-setuptools-3.6.5-11.ph2.noarch.rpm , sha256 : 97a19140afc7acdd7d425e2c2922fe1eb3ad22bf0f2ec0686128de57bb65d0a7 , size : 546K , build_date : Thu, 14 Nov 2019 06:18:29 UTC    
python3-xml-3.6.5-11.ph2.x86_64.rpm , sha256 : 77c7b60d0ad13347316ea34378cf91ceca8c4f81952430666832336146a185b1 , size : 96K , build_date : Thu, 14 Nov 2019 06:18:29 UTC    
python3-debuginfo-3.6.5-11.ph2.x86_64.rpm , sha256 : 23c3f8749d3c94209ec64341432420ffe45dd7fa464f7b148c75e012568f1abd , size : 8.2M , build_date : Thu, 14 Nov 2019 06:18:29 UTC    
python3-libs-3.6.5-11.ph2.x86_64.rpm , sha256 : a8dc79e49bd1387f73f7a282fff36413c85088d01c51b180cbdbc1a39b5b72f1 , size : 7.5M , build_date : Thu, 14 Nov 2019 06:18:29 UTC    
python3-devel-3.6.5-11.ph2.x86_64.rpm , sha256 : 719f091a899ff8b26b7c17f3e01ca6c89ce9b99b636e3311ccbbb6b867648f27 , size : 172K , build_date : Thu, 14 Nov 2019 06:18:29 UTC    
python3-3.6.5-11.ph2.x86_64.rpm , sha256 : 4a3abd10c72e59d8f792236a38e0a528edcdfaac2848beb693f357f14d368e4c , size : 1.1M , build_date : Thu, 14 Nov 2019 06:18:29 UTC    
python3-tools-3.6.5-11.ph2.x86_64.rpm , sha256 : d5c57d6ceff759991cdfb5fa8afba6dc96f8dc81b678dbb0d57592663a76df70 , size : 168K , build_date : Thu, 14 Nov 2019 06:18:29 UTC    
python3-test-3.6.5-11.ph2.x86_64.rpm , sha256 : f2f37b85aa5d9ff9be84bf9ffb4999755604ef49c29e1d26f186435dd811c07d , size : 3.4M , build_date : Thu, 14 Nov 2019 06:18:29 UTC    
python3-curses-3.6.5-11.ph2.x86_64.rpm , sha256 : 224baeb641f97f5af39f36d871ca1eb0e49b6d63d32eb767daea414385a8882d , size : 56K , build_date : Thu, 14 Nov 2019 06:18:29 UTC    
python2-2.7.15-12.ph2.x86_64.rpm , sha256 : 33b71c6e065187c1598f9cb950312eee8bb18673957c7904487c70ccec6598eb , size : 773K , build_date : Thu, 14 Nov 2019 06:18:10 UTC    
python2-libs-2.7.15-12.ph2.x86_64.rpm , sha256 : 7cc721e3d1e6f72672eb56912b15cbb924d41bb9e3a3669e046e2e9b1286d211 , size : 5.7M , build_date : Thu, 14 Nov 2019 06:18:10 UTC    
python2-devel-2.7.15-12.ph2.x86_64.rpm , sha256 : feb0b8d0ad065ca139f16988b7585546eb0e204561ab7c03bcbd6eea3b668517 , size : 1.1M , build_date : Thu, 14 Nov 2019 06:18:10 UTC    
python2-test-2.7.15-12.ph2.x86_64.rpm , sha256 : de8ac4ba64108f3f47353a19b81e2158f373e0c37e001c61114a2f0dad7e5595 , size : 2.6M , build_date : Thu, 14 Nov 2019 06:18:10 UTC    
python2-tools-2.7.15-12.ph2.x86_64.rpm , sha256 : 54b1cb6d6f3e916456ff843466189c0d0fe4ec191782eb604c1ba8e47a99b4e5 , size : 10K , build_date : Thu, 14 Nov 2019 06:18:10 UTC    
python2-debuginfo-2.7.15-12.ph2.x86_64.rpm , sha256 : 9b0ebb406e6865a22ca4622df0c516a3a702115efeb19c735fea90fa0fbf8bf7 , size : 6.1M , build_date : Thu, 14 Nov 2019 06:18:10 UTC    
