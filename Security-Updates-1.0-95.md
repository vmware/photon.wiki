# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2017-1.0-0095    
Type : Security   
Severity : {'Moderate', 'Critical', 'Important'}    
Issued on : 2017-12-28   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'curl', 'docker', 'binutils', 'linux','rpm'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
curl - ['[CVE-2017-8818](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-8818)']    
### Important    
binutils - ['[CVE-2017-17121](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-17121)', '[CVE-2017-17122](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-17122)', '[CVE-2017-17124](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-17124)', '[CVE-2017-17125](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-17125)']    
linux - ['[CVE-2017-1000407](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000407)']    
rpm - ['[CVE-2017-7501](https://nvd.nist.gov/vuln/detail?vulnId=CVE-2017-7501)']      
### Moderate    
docker - ['[CVE-2017-14992](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14992)']   
linux - ['[CVE-2017-12190](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-12190)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
curl-debuginfo-7.56.1-2.ph1.x86_64.rpm , sha256 : 09f59cac6fc59808d16e082da9547b24787a7cbeafb0efb7bf189830115422ce , size : 34K , date : 2017-12-28    
curl-7.56.1-2.ph1.x86_64.rpm , sha256 : aebec1cd9309cd2dcebdacd6b636673167ca5386ce693cd4aa9ecb0e45e1ed46 , size : 1.1M , date : 2017-12-28   
rpm-4.13.0.1-4.ph1.x86_64.rpm , sha256 : ec07f898fe98d6071c4e297b2f2f10c63472a326de441b95a646c951bb0f2e6c , size : 1.8M, date : 2017-12-28   
rpm-debuginfo-4.13.0.1-4.ph1.x86_64.rpm , sha256 :  389b3cfcf6cd738f74586fa39472947de2abc09250d1ba343519bdf0e0b47403 , size : 9.2M , date : 2017-12-28   
docker-doc-17.06.0-2.ph1.x86_64.rpm , sha256 : f6a9ea5b0403b0ea74fb4ae02145882eef995f92e90e5b30955eb3cbaa7ebb4c , size : 224K , date : 2017-12-28    
docker-17.06.0-2.ph1.x86_64.rpm , sha256 : 454e0087e9bb237045a5a86f5a6dfca21bb65e09e7745d1de7ca3d56153dce36 , size : 32M , date : 2017-12-28    
binutils-devel-2.29.1-3.ph1.x86_64.rpm , sha256 : 06812f4d7999119618d9b541ddf39e650ae71dfbd08982d7d5c8ed7b56c82f35 , size : 783K , date : 2017-12-28    
binutils-debuginfo-2.29.1-3.ph1.x86_64.rpm , sha256 : e6a40f06fbbea523d87117de5b3bf0de354ebb1e80401ec7c1ad21d68a555ca6 , size : 44M , date : 2017-12-28    
binutils-2.29.1-3.ph1.x86_64.rpm , sha256 : 19f02f7fdf04a27eb74d1156707e167bd3599895f3f522fc1046460bd705ec43 , size : 7.7M , date : 2017-12-28    
linux-api-headers-4.4.106-1.ph1.noarch.rpm , sha256 : 5618a61c1cf555f2a3abf52f171eaf11d94baa24320515df56543c3e5f0f07e2 , size : 1.1M , date : 2017-12-28    
linux-drivers-gpu-4.4.106-1.ph1.x86_64.rpm , sha256 : bcb9bd43cca8ca6e6155cff6b301e469ec2d25e2871412158d0d04b9809cd969 , size : 1.4M , date : 2017-12-28    
linux-esx-debuginfo-4.4.106-1.ph1.x86_64.rpm , sha256 : dd717c9f3ed00476b3e36a7c2b7e94474c722251194d392cf1ef0a84042c80a5 , size : 159M , date : 2017-12-28    
linux-debuginfo-4.4.106-1.ph1.x86_64.rpm , sha256 : 14bbbe0b0346c59162eb5a7423ee99ae85459fa61701bcdbae3473bc1c665470 , size : 350M , date : 2017-12-28    
linux-docs-4.4.106-1.ph1.x86_64.rpm , sha256 : 990fc2e09cebda524a31de1fefa6a252575b027e1fac12f6228b719bcbecc9a1 , size : 6.6M , date : 2017-12-28    
linux-dev-4.4.106-1.ph1.x86_64.rpm , sha256 : 030980c5056a921687355627710caadb1998a6112eba81066923a3f22828279e , size : 9.9M , date : 2017-12-28    
linux-4.4.106-1.ph1.x86_64.rpm , sha256 : 788ffa606a0b20a16a8167edc108afe20f0564dada00cfbf1edb059563e02606 , size : 18M , date : 2017-12-28    
linux-esx-devel-4.4.106-1.ph1.x86_64.rpm , sha256 : 692f04adb982a28ff0a078784a62c8f2aa694b0c72bdf4511eb2ae41f230bc9b , size : 9.7M , date : 2017-12-28    
linux-tools-4.4.106-1.ph1.x86_64.rpm , sha256 : 75a2fb1234e38c425c16005502501ea4bf8b93500bc76608296435a4704380fd , size : 761K , date : 2017-12-28    
linux-esx-4.4.106-1.ph1.x86_64.rpm , sha256 : 7ab4c7822c697cfe38f45071d65e6c12870bf18f671dea7663989012e9641a2b , size : 7.5M , date : 2017-12-28    
linux-sound-4.4.106-1.ph1.x86_64.rpm , sha256 : 70cf9a9b6aad2606d285dfcc4ee6236d2c499e7946d57c792a576f98a13e0f17 , size : 253K , date : 2017-12-28    
linux-esx-docs-4.4.106-1.ph1.x86_64.rpm , sha256 : 5e031dfce6069837ead8e2859ff49d8f0e7480e8c1ad392ae4d2846443fe3335 , size : 6.6M , date : 2017-12-28    
linux-oprofile-4.4.106-1.ph1.x86_64.rpm , sha256 : d7f739b1bad43501ebc9cce6e7a08816db3877a3b76cf6b73e1ac556037421a9 , size : 40K , date : 2017-12-28    

