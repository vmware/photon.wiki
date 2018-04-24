# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0037    
Type : Security   
Severity : {'Important', 'Critical', 'Low', 'Moderate'}    
Issued on : 2018-04-23   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'mercurial', 'python2', 'zsh', 'pycrypto', 'patch', 'binutils', 'paramiko', 'httpd', 'mysql', 'xerces-c', 'util-linux', 'net-snmp', 'python3', 'sqlite'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
mercurial - ['[CVE-2018-1000132](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000132)']    
paramiko - ['[CVE-2018-7750](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7750)']    
xerces-c - ['[CVE-2017-12627](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-12627)']    
net-snmp - ['[CVE-2018-1000116](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000116)']    
### Important    
python2 - ['[CVE-2018-1000030](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000030)']    
zsh - ['[CVE-2018-7549](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7549)']    
pycrypto - ['[CVE-2018-6594](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6594)']    
patch - ['[CVE-2018-6951](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-6951)']    
binutils - ['[CVE-2018-7208](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7208)', '[CVE-2018-7643](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7643)']    
httpd - ['[CVE-2018-1303](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1303)']    
util-linux - ['[CVE-2018-7738](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7738)']    
sqlite - ['[CVE-2018-8740](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8740)']    
### Moderate    
python3 - ['[CVE-2017-18207](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18207)']   
mysql - ['[CVE-2018-2583](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2583)', '[CVE-2018-2665](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2665)', '[CVE-2018-2703](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2703)', '[CVE-2018-2622](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2622)', '[CVE-2018-2573](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2573)', '[CVE-2018-2640](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2640)', '[CVE-2018-2612](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2612)', '[CVE-2018-2668](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-2668)']   
### Low   
python3 - ['[CVE-2018-1000117](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000117)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
mercurial-4.5.3-1.ph2.x86_64.rpm , sha256 : 310bfbab1b331603d23311c26cbb47761b52a6a34466d28b4b9a775138ab48f1 , size : 4.8M , date : 2018-04-24    
mercurial-debuginfo-4.5.3-1.ph2.x86_64.rpm , sha256 : 5f0ff89384d9779215b6d76d8ac72e9b9d5a774b2c66720be194e7acbeab9aae , size : 255K , date : 2018-04-24    
python2-tools-2.7.13-12.ph2.x86_64.rpm , sha256 : ff1cdc7d048df2c74d201151632b32047a8902e1cbb33ba5ce5a02261a3ba46a , size : 9.0K , date : 2018-04-24    
python2-libs-2.7.13-12.ph2.x86_64.rpm , sha256 : dab4b1c5647a57547933a1d52df5c1a274e7f82909fa5f8813d03aa908f90c82 , size : 5.7M , date : 2018-04-24    
pmd-python2-0.0.5-5.ph2.x86_64.rpm , sha256 : f10a138dc23fc26410f32728b355d753f8f5c842c9f4ca2146c5c5168350a0d0 , size : 40K , date : 2018-04-24    
python2-test-2.7.13-12.ph2.x86_64.rpm , sha256 : 2fa28d78d7e0765a3042c515e7e1b6dc0523e5636f91f371e90fc7b6750b755b , size : 2.6M , date : 2018-04-24    
python2-2.7.13-12.ph2.x86_64.rpm , sha256 : 65d679c53d2fe73d007591504d8537172643fe1e9ab20e2fdece74436133d819 , size : 768K , date : 2018-04-24    
python2-devel-2.7.13-12.ph2.x86_64.rpm , sha256 : f5e22f50c8e5225ec875c3878c8aae7fa605ecb011137ce19159aeba614fd81e , size : 1.1M , date : 2018-04-24    
python2-debuginfo-2.7.13-12.ph2.x86_64.rpm , sha256 : 96ec610d6af33bd5388c631749e4b58858ab8e0b2e69256779b2d3bdea197fe1 , size : 6.0M , date : 2018-04-24    
zsh-5.3.1-6.ph2.x86_64.rpm , sha256 : 39b098e4fd19c2ff061c3def06f14917a8b5cf7d5334f672e77348a438aad2a4 , size : 3.0M , date : 2018-04-24    
zsh-debuginfo-5.3.1-6.ph2.x86_64.rpm , sha256 : fd659862ed4435941bcfae1f90d264d864aa2cf85e0ac4e9e219cd79000d279a , size : 1.9M , date : 2018-04-24    
zsh-html-5.3.1-6.ph2.x86_64.rpm , sha256 : ac4e18055b36518c1b5b800ad28a0a41f1e8f30a3b6df21fee94e22c7f01be48 , size : 580K , date : 2018-04-24    
pycrypto-debuginfo-2.6.1-4.ph2.x86_64.rpm , sha256 : 4dc63208e892d0126d415a941943286173fa20d0a775559ff22e1349daa899cf , size : 61K , date : 2018-04-24    
python3-pycrypto-2.6.1-4.ph2.x86_64.rpm , sha256 : 244f3e145c25411ce911c179d94f23d5d46762d54cc2c7932e50806ed1f02d30 , size : 731K , date : 2018-04-24    
pycrypto-2.6.1-4.ph2.x86_64.rpm , sha256 : 823b1fbb7c5a415798573123ea71cf05e425f6298a5f0a4914b7c84452e968e6 , size : 688K , date : 2018-04-24    
patch-debuginfo-2.7.5-5.ph2.x86_64.rpm , sha256 : 45552868cbd392a0dc4c8647b93c46e07387b8fef211843b12045efc11e1e5ff , size : 423K , date : 2018-04-24    
patch-2.7.5-5.ph2.x86_64.rpm , sha256 : baa8d6d089aeadfcd33ac42e1b75f1fae90013e61410af4263050749a263e7cb , size : 103K , date : 2018-04-24    
binutils-2.30-4.ph2.x86_64.rpm , sha256 : 7e99525b9247461d97094779e7f4d19cda930fdbf2ebdb6a6cccba5f181d2ea9 , size : 8.2M , date : 2018-04-24    
binutils-devel-2.30-4.ph2.x86_64.rpm , sha256 : 5b38c95eb36d43d1afdacc5eeeef5b7f629167e48bcca41e0687727607d8a0a4 , size : 982K , date : 2018-04-24    
binutils-debuginfo-2.30-4.ph2.x86_64.rpm , sha256 : b4135262736ed0166a2c6c87d4ba7027aff2f7e2a2a4e780ac791e179fa2da54 , size : 44M , date : 2018-04-24    
python3-paramiko-2.1.5-1.ph2.noarch.rpm , sha256 : 674ddf9dbba1f1c4296a59f715a8fa97812239c93e97aa22479892b2d2475f93 , size : 380K , date : 2018-04-24    
paramiko-2.1.5-1.ph2.noarch.rpm , sha256 : ab684b78a0aefe5cf5afee4d9d4392dc47a388d532efffe61c40f85d7e16c538 , size : 355K , date : 2018-04-24    
mysql-5.7.21-1.ph2.x86_64.rpm , sha256 : 2235582907565dc6b1ed4e54c9540947145a075e889750721c1fe10a9db4ed8a , size : 51M , date : 2018-04-24    
mysql-debuginfo-5.7.21-1.ph2.x86_64.rpm , sha256 : 1b5cd82605a1d4b385932bd53c55b3d9a95bbd06f21e3ade1ef3cf450f0b2c57 , size : 2.9M , date : 2018-04-24    
mysql-devel-5.7.21-1.ph2.x86_64.rpm , sha256 : 3fdb36fcbd3594cc48e8bce9f55fd67891e469933416f4a1b4497c87ddc0792a , size : 1.9M , date : 2018-04-24    
xerces-c-3.2.1-1.ph2.x86_64.rpm , sha256 : 5a4b9683225a8a170b845292ae4aa47d44001f341982f03e1eecaffecb07a3de , size : 1.4M , date : 2018-04-24    
xerces-c-devel-3.2.1-1.ph2.x86_64.rpm , sha256 : 8c09d7316dc61622793b84e7418f7d6230e8ab18bec41fc123c3d8aa8e8f1a21 , size : 2.8M , date : 2018-04-24    
xerces-c-debuginfo-3.2.1-1.ph2.x86_64.rpm , sha256 : 82e2214478611bf9c49b3049412ea32454a9d6de53a7080dc152f380d84bf22a , size : 8.6M , date : 2018-04-24    
util-linux-devel-2.32-1.ph2.x86_64.rpm , sha256 : 86091a1cce61172cdf534a004ccdcb3131fe65bf7c376986496d571b27ef886a , size : 47K , date : 2018-04-24    
util-linux-libs-2.32-1.ph2.x86_64.rpm , sha256 : 0f51e577c2db928dd9f6e2535ccb8fcb78e9316630ea9272a7e5ad920e6cf7ba , size : 341K , date : 2018-04-24    
util-linux-lang-2.32-1.ph2.x86_64.rpm , sha256 : 4a7df0110ca506cd2224ea22c2dd750ac396ad0b5b47e3ec8587055926eed915 , size : 2.2M , date : 2018-04-24    
util-linux-2.32-1.ph2.x86_64.rpm , sha256 : f88588f18bb53f1d51c072ae9fbcab89fece37ad26a0facd297a731f9c023185 , size : 2.3M , date : 2018-04-24    
util-linux-debuginfo-2.32-1.ph2.x86_64.rpm , sha256 : 7cc9fafe1ef27358fe98721346f54bbe819fbc86f99e933d4872f2ca4f4d6275 , size : 5.8M , date : 2018-04-24    
net-snmp-debuginfo-5.7.3-8.ph2.x86_64.rpm , sha256 : 869f8dd15f0dbbec8553dc3be050fc27bee3d8f35dbb31c0f15f866b8ac2db89 , size : 4.4M , date : 2018-04-24    
net-snmp-5.7.3-8.ph2.x86_64.rpm , sha256 : 4f408afc7f147a98e13c8aa621775c063bab26b7ae8da7d874e4d3b4e59ab20f , size : 2.6M , date : 2018-04-24    
net-snmp-devel-5.7.3-8.ph2.x86_64.rpm , sha256 : ebd7612ea6086bb7e7208ba659b56b94fdd8bdbac73a9e65989884ecc7f5f4c7 , size : 2.3M , date : 2018-04-24    
python3-setuptools-3.6.5-1.ph2.noarch.rpm , sha256 : 9b789f6f9e962c430b3c41a6bc00c782b6820d206f974455123523e624f73a01 , size : 545K , date : 2018-04-24    
python3-paramiko-2.1.5-1.ph2.noarch.rpm , sha256 : 674ddf9dbba1f1c4296a59f715a8fa97812239c93e97aa22479892b2d2475f93 , size : 380K , date : 2018-04-24    
python3-pip-3.6.5-1.ph2.noarch.rpm , sha256 : 9ca28c3d3f67b5fb594516531f8bb0e6c1200f4828203360ecbc6c6f5cf749d8 , size : 1.3M , date : 2018-04-24    
python3-tools-3.6.5-1.ph2.x86_64.rpm , sha256 : 243bf5b09c7e88f36a6860c069862f883a1b594d2343834049f5a7d76eb466c4 , size : 168K , date : 2018-04-24    
python3-pycrypto-2.6.1-4.ph2.x86_64.rpm , sha256 : 244f3e145c25411ce911c179d94f23d5d46762d54cc2c7932e50806ed1f02d30 , size : 731K , date : 2018-04-24    
python3-test-3.6.5-1.ph2.x86_64.rpm , sha256 : 2ca48c2ad29922656a62f8eec651eece0b35e5b8a15527f26332d012047c4522 , size : 3.4M , date : 2018-04-24    
python3-devel-3.6.5-1.ph2.x86_64.rpm , sha256 : a6e28a06b6af0dac1dd8fd5a22b91a7f8a7407924e15d5177ce6e318e631510d , size : 174K , date : 2018-04-24    
python3-3.6.5-1.ph2.x86_64.rpm , sha256 : 5eb4a7e7bb40e6ed275f47b9838b46f37b211fd184477ea0b09cc045f705f9de , size : 1.1M , date : 2018-04-24    
python3-libs-3.6.5-1.ph2.x86_64.rpm , sha256 : 11b0446aee1322288452439c90be6951c5ca9249533867c7f4057dd2a85113cd , size : 8.5M , date : 2018-04-24    
python3-xml-3.6.5-1.ph2.x86_64.rpm , sha256 : 8bfe34b3c79c7d2bf5d0a18b6347c8a9d22683e1f8b78131eaf1cd055ec80d54 , size : 95K , date : 2018-04-24    
python3-curses-3.6.5-1.ph2.x86_64.rpm , sha256 : a7ad7386124e28d6f0598bfeeadca27125eb7f5ab91c9567892d6ec65a9a786e , size : 55K , date : 2018-04-24    
python3-debuginfo-3.6.5-1.ph2.x86_64.rpm , sha256 : 276d3869eb1879d282a71b914aebaf1747374ec60ee0ec2cacba37d5e50a570e , size : 8.2M , date : 2018-04-24    
pmd-python3-0.0.5-5.ph2.x86_64.rpm , sha256 : 6dacab9c7b90d1d990c88368b93fed08a7cd1d5ab9c1b975349ac455fbb9cdeb , size : 40K , date : 2018-04-24    
sqlite-debuginfo-3.22.0-2.ph2.x86_64.rpm , sha256 : 8572a38a56f02d22c0d15654fc72ffedc33f0282d418a4d7e8bfde3b236b9474 , size : 4.4M , date : 2018-04-24    
sqlite-devel-3.22.0-2.ph2.x86_64.rpm , sha256 : eaf190597bffb239c034ad429ede3b4ced80e4eed3d11c2baad4b5fa68882b12 , size : 144K , date : 2018-04-24    
sqlite-3.22.0-2.ph2.x86_64.rpm , sha256 : 12a43d3842e43334d1fe0fe817870b35b7f8188419978c5d4722d29841774a0c , size : 574K , date : 2018-04-24    
sqlite-libs-3.22.0-2.ph2.x86_64.rpm , sha256 : 9e0a162157d2e6394181b52107b81fa77a19a36a90a6db283306d6fdd2a9184c , size : 479K , date : 2018-04-24    
