# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0227    
Type : Security   
Severity : {'Moderate', 'Important'}    
Issued on : 2020-04-08   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'libtiff', 'python2', 'bubblewrap', 'postgresql', 'yarn', 'libgcrypt', 'haproxy'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
python2 - ['[CVE-2020-8492](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-8492)']    
bubblewrap - ['[CVE-2020-5291](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-5291)']    
haproxy - ['[CVE-2020-11100](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11100)']    
### Moderate    
libtiff - ['[CVE-2019-14973](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-14973)']   
httpd - ['[CVE-2020-1927](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1927)']   
postgresql - ['[CVE-2020-1720](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-1720)']   
yarn - ['[CVE-2019-15608](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15608)']   
libgcrypt - ['[CVE-2019-12904](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-12904)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
libtiff-debuginfo-4.1.0-1.ph2.x86_64.rpm , sha256 : 01b06a4fbf5fe77c94576cca334d2b2012c3c3c838f0ad70c55553510691daaf , size : 1.2M , build_date : Wed, 08 Apr 2020 02:57:24 UTC    
libtiff-devel-4.1.0-1.ph2.x86_64.rpm , sha256 : 6756d7d8fe26fca160118788fbb63813ac40c917ea16b50eab3b252ba57bdf03 , size : 567K , build_date : Wed, 08 Apr 2020 02:57:24 UTC    
libtiff-4.1.0-1.ph2.x86_64.rpm , sha256 : 486de8ff1efa9ce07283755c9a9033f5fbe8e5f6f2b0acc8f14b1dd4c1aa04fa , size : 460K , build_date : Wed, 08 Apr 2020 02:57:24 UTC    
python2-2.7.15-16.ph2.x86_64.rpm , sha256 : e063d2d4d2af1c86a0f47b8faa507751ae71b8d18498b32a33e31581f5b5d607 , size : 773K , build_date : Wed, 08 Apr 2020 02:50:13 UTC    
python2-devel-2.7.15-16.ph2.x86_64.rpm , sha256 : 2096314a4c45e7a931fd777a7bbc9c1202ebe4d01492e91e0ea5da006ff469d9 , size : 1.1M , build_date : Wed, 08 Apr 2020 02:50:13 UTC    
python2-tools-2.7.15-16.ph2.x86_64.rpm , sha256 : ee2eafd160d325b286bcab60824f597f15399b972b88d83a09389373a22ff77a , size : 11K , build_date : Wed, 08 Apr 2020 02:50:13 UTC    
python2-debuginfo-2.7.15-16.ph2.x86_64.rpm , sha256 : 19a8db13b8103e6118ad30afa95fef54ef142875437e5069f75ddfb4142a74a2 , size : 6.1M , build_date : Wed, 08 Apr 2020 02:50:13 UTC    
python2-libs-2.7.15-16.ph2.x86_64.rpm , sha256 : b9f5f2cfcd70a2d767a139d7516de85e0267d7e96b3bc120e12b93a0be3c3630 , size : 5.7M , build_date : Wed, 08 Apr 2020 02:50:13 UTC    
python2-test-2.7.15-16.ph2.x86_64.rpm , sha256 : c4c55a15b9cd428bdf3f663d313c9706069c6de43118f5945649848a1627938f , size : 2.6M , build_date : Wed, 08 Apr 2020 02:50:13 UTC    
bubblewrap-debuginfo-0.1.8-3.ph2.x86_64.rpm , sha256 : 791b9d37693a37b6b6ab652b1bce87911c06895dd8a055e52ce865f8a59a88e4 , size : 81K , build_date : Wed, 08 Apr 2020 02:56:54 UTC    
bubblewrap-0.1.8-3.ph2.x86_64.rpm , sha256 : 9ccbc67911128f58ad049c728e531298ab98143f9f70dcdfd27888295b6781a7 , size : 30K , build_date : Wed, 08 Apr 2020 02:56:54 UTC    
postgresql-9.6.14-3.ph2.x86_64.rpm , sha256 : b46a27ba6c88b91e0d6ecb2f6db51df58e212e3fd24f90cd4fd7e6bf536109a5 , size : 5.8M , build_date : Wed, 08 Apr 2020 02:58:59 UTC    
postgresql-libs-9.6.14-3.ph2.x86_64.rpm , sha256 : 3b7f09a2ba0cdf5e75dbb3aa9ec82aefb0e2dcd7931cea21e93257c8bce9bd68 , size : 1.2M , build_date : Wed, 08 Apr 2020 02:58:59 UTC    
postgresql-devel-9.6.14-3.ph2.x86_64.rpm , sha256 : b206a97f26e41219aea9219821a6ec4a8319d45bb9c3c64461e984332eaab261 , size : 1.2M , build_date : Wed, 08 Apr 2020 02:58:59 UTC    
postgresql-debuginfo-9.6.14-3.ph2.x86_64.rpm , sha256 : a5e267d4c31d26b9ed4feaf0bf86f0f0f5b7a29f96875808c84e7d9688480df4 , size : 572K , build_date : Wed, 08 Apr 2020 02:58:59 UTC    
yarn-1.10.1-8.ph2.x86_64.rpm , sha256 : f4d5f46adc1ab650a21bff090120a56001e2f95691d9a5ad3aa98dec7acb6637 , size : 32M , build_date : Wed, 08 Apr 2020 03:07:34 UTC    
libgcrypt-devel-1.8.1-3.ph2.x86_64.rpm , sha256 : d8c3c40998388b182b14689a9a76438341b9474f03c3817ae1f8cfd63603a4ad , size : 25K , build_date : Wed, 08 Apr 2020 02:57:06 UTC    
libgcrypt-1.8.1-3.ph2.x86_64.rpm , sha256 : c06eeec8d04e8dd06461b8d1daee637ccf5a40b3a05e4a7d624f3a19d78e01b4 , size : 502K , build_date : Wed, 08 Apr 2020 02:57:06 UTC    
libgcrypt-debuginfo-1.8.1-3.ph2.x86_64.rpm , sha256 : bb75f470ecfc55c87d1240dbe93d0e7853bdd0b3bf33c228db64aa5f1252cc6a , size : 1.8M , build_date : Wed, 08 Apr 2020 02:57:06 UTC    
haproxy-debuginfo-2.0.10-2.ph2.x86_64.rpm , sha256 : 68d40dc13ffb456bd6c8224d5d860b3a7bc9cb4ed9fd0bf0a8efce151b29c30f , size : 6.0M , build_date : Wed, 08 Apr 2020 02:57:21 UTC    
haproxy-2.0.10-2.ph2.x86_64.rpm , sha256 : 9924df6a50d51e19700aee4a558028a777b15dc9bd65dffde5d0e81778f0bfa7 , size : 879K , build_date : Wed, 08 Apr 2020 02:57:21 UTC    
haproxy-doc-2.0.10-2.ph2.x86_64.rpm , sha256 : fa330cb388d1be59a1293e9f46720187e4afc92a4f54020612b868da1c11bfd6 , size : 398K , build_date : Wed, 08 Apr 2020 02:57:21 UTC    

