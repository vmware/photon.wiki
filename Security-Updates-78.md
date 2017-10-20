# [Critical] Photon OS Security Update


## Summary
Advisory ID: PHSA-2017-0038    
Type : Security    
Severity : [Critical,Important]     
Issued on : 2017-Oct-19     
Affected versions : PhotonOS 1.0    

## Details
An update of [gnutls, c-ares, nginx, mercurial, linux, mesos, git, binutils, krb5, dnsmasq] packages for PhotonOS has been released.

## Affected Packages:
### [Critical]
mercurial - [CVE-2017-1000116](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000116)

krb5 - [CVE-2017-11462](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-11462)
### [Important]
gnutls - [CVE-2017-7507](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-7507 ) [CVE-2017-10790](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-10790)

c-ares - [CVE-2017-1000381](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000381)   

ncurses -  [CVE-2017-13728](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-13728)     

libgcrypt - [CVE-2017-0379](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-0379)  

nginx - [CVE-2017-7529](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-7529)  

mercurial - [CVE-2017-1000116](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000116)    
 
linux - [CVE-2017-11472](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-11472) [CVE-2017-12154](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-12154)

mesos - [CVE-2017-7687](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-7687)   

git - [CVE-2017-14867](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14867)   

binutils - [CVE-2017-14729](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14729) [CVE-2017-14745](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14745) [CVE-2017-15020](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15020) [CVE-2017-12799](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-12799)   

dnsmasq - [CVE-2017-13704](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-13704)

## Solution
Install the update packages ( tdnf update package_name )     
Note:For package [ linux ] after updating, a reboot is required for taking effect.

## Updated Packages Information
gnutls-3.5.15-1.ph1.x86_64.rpm , sha256 : 1dc2d20814dddf8800d7597e4ab7cc2c41b7da86772a111062fcfd58ae3b6463 , size : 2.2M , date : 2017-10-19     
gnutls-debuginfo-3.5.15-1.ph1.x86_64.rpm , sha256 : b83529813d18769a9d3516e3588d3d1268ac08d4bcd2cd3ef94789fad8bce374 , size : 3.6M , date : 2017-10-19      
gnutls-devel-3.5.15-1.ph1.x86_64.rpm , sha256 : 863a8314fd544ee5ba5ef4ee79308eba055d72df03faa6256756594d72871f3a , size : 62K , date : 2017-10-19      
c-ares-1.12.0-2.ph1.x86_64.rpm , sha256 : c4f09bb953a07cc3bb1f20bb19c1289780bc8ba8471883cc2ef183ccd87a9ea2 , size : 91K , date : 2017-10-19     
c-ares-debuginfo-1.12.0-2.ph1.x86_64.rpm , sha256 : d7d1f9796e16ee6308491e3e07aa4dcec1d7443fea8edb0c0a2df2311c2654a8 , size : 12K , date : 2017-10-19      
c-ares-devel-1.12.0-2.ph1.x86_64.rpm , sha256 : 4935ccb67042c0170eca9a5a06e2459b68ce174c77bcde348a8b00b4f7786f47 , size : 80K , date : 2017-10-19      
nginx-1.11.13-4.ph1.x86_64.rpm , sha256 : 044f85859db038f3e12a6f25b474bd6f7ec93ffe35698e778b5edf3de01f9725 , size : 404K , date : 2017-10-19        
nginx-debuginfo-1.11.13-4.ph1.x86_64.rpm , sha256 : 30360dcd6037727cd0589349a2ea9ac03a140da873567c3fa82ff0482a535947 , size : 3.2M , date : 2017-10-19      
mercurial-4.3.3-1.ph1.x86_64.rpm , sha256 : 709294e321337a77f045aba6f184453bd53ebf486283a7b014bd67d39a476eff , size : 4.7M , date : 2017-10-19      
mercurial-debuginfo-4.3.3-1.ph1.x86_64.rpm , sha256 : da96f101209732949eb44968b3c987f60ec21a8d85b86154542f3e6f63a08048 , size : 830K , date : 2017-10-19       
linux-api-headers-4.4.92-1.ph1.noarch.rpm , sha256 : ec153a80dbea6163ebad43ca764a229eeb4602623fa7beea9e4b48a5cb5d782b , size : 1.1M , date : 2017-10-19         
linux-4.4.92-1.ph1.x86_64.rpm , sha256 : 417295511bbb8a578322526359753edd62903baf062a36bfe438d1bb6ee5c5e3 , size : 18M , date : 2017-10-19      
linux-debuginfo-4.4.92-1.ph1.x86_64.rpm , sha256 : 0cc636104e1292f9a7501371232d79aea316e61995a8978aca878d9244ec2526 , size : 350M , date : 2017-10-19      
linux-dev-4.4.92-1.ph1.x86_64.rpm , sha256 : ba9547728cd53ea383e020962c400d59c63681e8125eec396ec6b6ed767ab180 , size : 9.9M , date : 2017-10-19     
linux-docs-4.4.92-1.ph1.x86_64.rpm , sha256 : 5bd1ecba1a102a5a3d4b7fd719bb9e1fcf2c7ed2e59d6d1e21075cd7c44de3d9 , size : 6.6M , date : 2017-10-19      
linux-drivers-gpu-4.4.92-1.ph1.x86_64.rpm , sha256 : 40c57094130b7c3f07ef1337a43071f85afda20f33740f8e28aae59004153a1b , size : 1.4M , date : 2017-10-19      
linux-esx-4.4.92-2.ph1.x86_64.rpm , sha256 : 3ad7f52d491a89f75ce29a42d2d3f701e39a5fb0b9d452a49165fc0934c32273 , size : 7.5M , date : 2017-10-19     
linux-esx-debuginfo-4.4.92-2.ph1.x86_64.rpm , sha256 : 1110754794ff63d947acfdd706a9ecf09e0e7062f9a22c58562a9b9c65b3fcc0 , size : 159M , date : 2017-10-19       
linux-esx-devel-4.4.92-2.ph1.x86_64.rpm , sha256 : 5b25f46719e34e60ac6348c9873e45ba7b3b01182fb297e60f8825e30eafcc0d , size : 9.7M , date : 2017-10-19     
linux-esx-docs-4.4.92-2.ph1.x86_64.rpm , sha256 : 58b9536d7be469c01c13206ee06b23d72b41c3a2aa14779615a6de3407cab008 , size : 6.6M , date : 2017-10-19     
linux-oprofile-4.4.92-1.ph1.x86_64.rpm , sha256 : 8c6221a3baadf5e7e6e484513ab8ba05618bc83de6d25a0e628f28af1f04ce36 , size : 40K , date : 2017-10-19    
linux-sound-4.4.92-1.ph1.x86_64.rpm , sha256 : 86c6427f8c2351aa69d95233d2b2837439fb2ef84fe0af0891da938596e33c75 , size : 252K , date : 2017-10-19    
linux-tools-4.4.92-1.ph1.x86_64.rpm , sha256 : b89cf154e8fee580760feb029a6904a2ad212f34a781b0ae912e1c52b2afcfec , size : 760K , date : 2017-10-19     
mesos-1.2.2-1.ph1.x86_64.rpm , sha256 : a1e3252c1dc3623bf41c79f1234c14f35b5ed442dc09b8f3ead0c019750b3243 , size : 13M , date : 2017-10-19   
mesos-debuginfo-1.2.2-1.ph1.x86_64.rpm , sha256 : 87449a01b8935ab65adf14f45025274e502003b4184daf7ee2f45cfb41ae96d4 , size : 329M , date : 2017-10-19   
mesos-devel-1.2.2-1.ph1.x86_64.rpm , sha256 : 85fa4b77e1b5bb572fb5eed28617f412f4f54490293ba0d73cdbade0c6d695c1 , size : 960K , date : 2017-10-19     
mesos-python-1.2.2-1.ph1.x86_64.rpm , sha256 : 4d0e9a17f2acf0653a6c7ac6fa85eb1306141cdd7a001941a34ad7e366a911d9 , size : 12M , date : 2017-10-19     
git-2.14.2-1.ph1.x86_64.rpm , sha256 : 9b8b983bbbb3b6b8316d5ee5b868442f697c5e8fb96725bdba3f3bdb1c7c76c1 , size : 11M , date : 2017-10-19     
git-debuginfo-2.14.2-1.ph1.x86_64.rpm , sha256 : 1553b009460931dda48747498cbc6b967dbd3fc4c6959b16d0010d4f62e9d24f , size : 30M , date : 2017-10-19    
git-lang-2.14.2-1.ph1.x86_64.rpm , sha256 : 2a5ed6e31b9ae0364426ea3ab49e136d2877007dce9099299316b6b442c6e3e2 , size : 1.3M , date : 2017-10-19   
binutils-2.29.1-1.ph1.x86_64.rpm , sha256 : 0438cb3a4ebb438e59ced4b9f64a3cdc4cea805c8cdc1358026c185f24c44c70 , size : 8.0M , date : 2017-10-19   
binutils-debuginfo-2.29.1-1.ph1.x86_64.rpm , sha256 : 0cd184d02ed906ce1aec5a41ff078bab966696d815032fcfc48201fa03c811c5 , size : 44M , date : 2017-10-19  
binutils-devel-2.29.1-1.ph1.x86_64.rpm , sha256 : 1dec66c130865ed20d29f51eb5c4b5965000fc7402643f91128f5da3431d75fb , size : 786K , date : 2017-10-19    
krb5-1.15.2-1.ph1.x86_64.rpm , sha256 : 457a60d1872b5d03d9bdceb0cf1a868ba3c5183376253928a0b32a03b2a3e193 , size : 1.5M , date : 2017-10-19   
krb5-debuginfo-1.15.2-1.ph1.x86_64.rpm , sha256 : 404b66dd864a3701fdb45b7c3e34bf1998ca5b8330e15cb980bd8603d7ae321f , size : 4.7M , date : 2017-10-19     
dnsmasq-2.76-3.ph1.x86_64.rpm , sha256 : 2e1bf820e2178df001ecb199a4081bc5eb06fe55a864d1cd505b538acc28af0d , size : 223K , date : 2017-10-19  
dnsmasq-debuginfo-2.76-3.ph1.x86_64.rpm , sha256 : 92b4839ec7849deb977e9c8390ac586f9c88e0a3efc6c97d6b87c0ea1ef461c9 , size : 18K , date : 2017-10-19  

