# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-1.0-0126    
Type : Security   
Severity : {'Moderate', 'Critical', 'Important', 'Low'}    
Issued on : 2018-04-24   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'paramiko', 'mysql', 'mercurial', 'binutils', 'pycrypto', 'patch', 'sqlite-autoconf', 'httpd', 'python3', 'xerces-c', 'strongswan', 'net-snmp'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
net-snmp - ['[CVE-2018-1000116](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000116)']    
xerces-c - ['[CVE-2017-12627](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-12627)']    
paramiko - ['[CVE-2018-7750](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7750)']    
mercurial - ['[CVE-2018-1000132](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000132)']    
### Important    
binutils - ['[CVE-2018-7208](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7208)', '[CVE-2018-7643](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7643)']    
pycrypto - ['[CVE-2018-6594](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6594)']    
patch - ['[CVE-2018-6951](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6951)']    
sqlite-autoconf - ['[CVE-2018-8740](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8740)']    
httpd - ['[CVE-2018-1303](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1303)', '[CVE-2017-15715](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15715)', '[CVE-2017-15710](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15710)']    
strongswan - ['[CVE-2017-9023](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-9023)', '[CVE-2017-9022](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-9022)']    
### Moderate    
python3 - ['[CVE-2017-18207](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18207)']   
mysql - ['[CVE-2018-2583](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2583)', '[CVE-2018-2665](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2665)', '[CVE-2018-2703](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2703)', '[CVE-2018-2668](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2668)', '[CVE-2018-2573](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2573)', '[CVE-2018-2640](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2640)', '[CVE-2018-2622](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2622)', '[CVE-2018-2612](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2612)']   
### Low   
httpd - ['[CVE-2018-1301](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1301)', '[CVE-2018-1302](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1302)']   
python3 - ['[CVE-2018-1000117](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000117)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
python3-paramiko-1.17.6-1.ph1.noarch.rpm , sha256 : 82a74aef340fb6a62e408f0ae3bda29e799bfae712700f6e0281977b7ce923ac , size : 380K , date : 2018-04-24    
paramiko-1.17.6-1.ph1.noarch.rpm , sha256 : d0dda6ca47519431bee24b68be61c339862924bfb297afab7b52922efe450ae6 , size : 355K , date : 2018-04-24    
mysql-debuginfo-5.7.21-1.ph1.x86_64.rpm , sha256 : 47e76bd566c3a717cb75133b3dd3b20166ce8632e8f66ed37144f577c016ea61 , size : 3.0M , date : 2018-04-24    
mysql-5.7.21-1.ph1.x86_64.rpm , sha256 : 8381d2447aea74e6ad46bba349ba9ce20b433f0baf6b240be17a5a6bf1004355 , size : 51M , date : 2018-04-24    
mysql-devel-5.7.21-1.ph1.x86_64.rpm , sha256 : 43b0c1d7a192ee8e2de161b36fa6d5182ff23448e0480b8c6721c04f67dd1603 , size : 1.9M , date : 2018-04-24    
mercurial-debuginfo-4.5.3-1.ph1.x86_64.rpm , sha256 : 18df7b7823ec6325f16d4bd6614fd33b975c48496f2ecc394c10f6912da571de , size : 213K , date : 2018-04-24    
mercurial-4.5.3-1.ph1.x86_64.rpm , sha256 : b703a98119ef8792ec81a6dd6bb86be3561ce8bf7aa9432ffa96679d47b20bd4 , size : 4.8M , date : 2018-04-24    
binutils-2.30-3.ph1.x86_64.rpm , sha256 : 81fc0d2bdaf7c6bce74fe822c40b9fdb4ec202f4ed2d5aa439e3f6323f81677d , size : 7.9M , date : 2018-04-24    
binutils-debuginfo-2.30-3.ph1.x86_64.rpm , sha256 : 3d3d9c4179b2248010adc06e800ac08c06d9ce3279579be25eb23eb03cad5652 , size : 44M , date : 2018-04-24    
binutils-devel-2.30-3.ph1.x86_64.rpm , sha256 : d0959eeb5b43f7960fe30647c8569c04ede4fc059987b38cdcb442447a465240 , size : 779K , date : 2018-04-24    
python3-pycrypto-2.6.1-5.ph1.x86_64.rpm , sha256 : e2d13c9c219c92fbb8b1ae42d60cfa4935b4b0eab83b8562bbecf6bf54481d32 , size : 734K , date : 2018-04-24    
pycrypto-debuginfo-2.6.1-5.ph1.x86_64.rpm , sha256 : 49ed89e41f97901efd4dbcae57562ccb53ad3e3dce39901144cf82f21ac38397 , size : 42K , date : 2018-04-24    
pycrypto-2.6.1-5.ph1.x86_64.rpm , sha256 : 9389c05e24e44bdae4eeed0feb973905829d039c2ef3239545d6910a59a779d1 , size : 684K , date : 2018-04-24    
patch-debuginfo-2.7.5-3.ph1.x86_64.rpm , sha256 : 0b967ae05d99e2f10fe1784874aab1cbc4912e3c9ec1733ee54f7984d1f55eb8 , size : 375K , date : 2018-04-24    
patch-2.7.5-3.ph1.x86_64.rpm , sha256 : e703435615ccb145d9a95152dbab0fd7b5f6d09b6f0da512f623408e30499b62 , size : 102K , date : 2018-04-24    
sqlite-autoconf-debuginfo-3.22.0-2.ph1.x86_64.rpm , sha256 : 2ff2326169f9ee5de7d3598eeef45d21893d77ca26b515b4996738dcffd8acda , size : 4.4M , date : 2018-04-24    
sqlite-autoconf-3.22.0-2.ph1.x86_64.rpm , sha256 : 2b52068723749ce59a9e3bcb69d39fe7bc6dd7bfe87dbef57ad4d1907a3cdd24 , size : 1.2M , date : 2018-04-24    
httpd-devel-2.4.33-1.ph1.x86_64.rpm , sha256 : 10478f2ed71a4e3a3e5c13404966e84e6201a2173a0d3942d3d20774fbbc7d30 , size : 189K , date : 2018-04-24    
httpd-debuginfo-2.4.33-1.ph1.x86_64.rpm , sha256 : 8acfd22f085fb6d3a8e9fa3cde810cd7c3d9abe3f6cf0cb858653612bf87c67f , size : 4.9M , date : 2018-04-24    
httpd-docs-2.4.33-1.ph1.x86_64.rpm , sha256 : 278e449b1aedc310bbd4b8e4084ab9b6ca23c923a20694c652b3f95f5d98a013 , size : 5.3M , date : 2018-04-24    
httpd-2.4.33-1.ph1.x86_64.rpm , sha256 : cfe431503b9995866c9735aad993321172d58ab5ba1ccc532e9e1183da31930d , size : 1.9M , date : 2018-04-24    
httpd-tools-2.4.33-1.ph1.x86_64.rpm , sha256 : be12223e7c11a4fe4bfc0c254244ae209a3c4b5109cc5d4a28a7d217311ee35e , size : 18K , date : 2018-04-24    
python3-paramiko-1.17.6-1.ph1.noarch.rpm , sha256 : 82a74aef340fb6a62e408f0ae3bda29e799bfae712700f6e0281977b7ce923ac , size : 380K , date : 2018-04-24    
python3-pycrypto-2.6.1-5.ph1.x86_64.rpm , sha256 : e2d13c9c219c92fbb8b1ae42d60cfa4935b4b0eab83b8562bbecf6bf54481d32 , size : 734K , date : 2018-04-24    
python3-debuginfo-3.5.4-2.ph1.x86_64.rpm , sha256 : fb3f36acc9a832bce9ca86ed0933c3886bd04119a403998d26f5bcbc486ca98e , size : 7.2M , date : 2018-04-24    
python3-libs-3.5.4-2.ph1.x86_64.rpm , sha256 : d03687c6adb344554868e84dc0e2e25ae7bd9c6169f755255339c4bc54c9ddd8 , size : 9.8M , date : 2018-04-24    
python3-devel-3.5.4-2.ph1.x86_64.rpm , sha256 : 79c8004016efe463399b0710716e553b5b4e31b203fa5468ecf1cf2c40a99d9a , size : 156K , date : 2018-04-24    
python3-3.5.4-2.ph1.x86_64.rpm , sha256 : 823e655b06e5a0cad1d796ad0e600c9ca59d37aff52c2608751140dd2c693de7 , size : 1.1M , date : 2018-04-24    
python3-tools-3.5.4-2.ph1.x86_64.rpm , sha256 : 832fbfd9fd107fa540eacbc185294a3291fa5e61bcde3aec7482fbca70d7207b , size : 165K , date : 2018-04-24    
xerces-c-3.2.1-1.ph1.x86_64.rpm , sha256 : a5a136bf014b3f42defaf69f46cc18539b2ee3dabb57efc1bc563e2bb9f40290 , size : 1.4M , date : 2018-04-24    
xerces-c-debuginfo-3.2.1-1.ph1.x86_64.rpm , sha256 : 41262e0d351bb185d1a056e5019260b764dc24681d83a2edb2b0b4a568619572 , size : 8.1M , date : 2018-04-24    
xerces-c-devel-3.2.1-1.ph1.x86_64.rpm , sha256 : 5bf91a90273ff2269e583c7011bd601f2b4a75169214df4fe4be22e81c51e319 , size : 2.9M , date : 2018-04-24    
strongswan-5.5.2-1.ph1.x86_64.rpm , sha256 : 6955e8894f41e378a8ccb486cd6581ed2ec687c32f4384ebe6fd43e56e1e76e8 , size : 1.1M , date : 2018-04-24    
strongswan-debuginfo-5.5.2-1.ph1.x86_64.rpm , sha256 : c400546664a85b5cc7bf2ffd70f12fc8aca3d1be14198f4b275c47d840273588 , size : 7.2M , date : 2018-04-24    
net-snmp-devel-5.7.3-5.ph1.x86_64.rpm , sha256 : 6cf2217923120f95c96b6295a9774150c7ac0b73172216381df516a92ecbce2a , size : 2.3M , date : 2018-04-24    
net-snmp-debuginfo-5.7.3-5.ph1.x86_64.rpm , sha256 : dc60ee387367ea360e2ae108bd2a5d38920a02b77e3c1871094c74681d7aeba1 , size : 4.3M , date : 2018-04-24    
net-snmp-5.7.3-5.ph1.x86_64.rpm , sha256 : 53ebe303558c5167baef57939407e188ba666ee22c31893b70507052de90efb2 , size : 2.6M , date : 2018-04-24    

