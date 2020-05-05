# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0236    
Type : Security   
Severity : {'Important', 'Moderate'}    
Issued on : 2020-04-29   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'systemd', 'libtasn1', 'git'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
systemd - ['[CVE-2019-20386](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20386)']    
git - ['[CVE-2020-5260](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-5260)']    
### Moderate    
libtasn1 - ['[CVE-2018-1000654](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000654)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
systemd-233-26.ph2.x86_64.rpm , sha256 : a493acbe07b23ae0e023e32fbf5462fe0cef2cc527509d27c72d2e4edd2a5396 , size : 6.0M , build_date : Wed, 29 Apr 2020 02:55:03 UTC    
systemd-devel-233-26.ph2.x86_64.rpm , sha256 : e0dcf01439c29e5ecb19098302770c69c601b93919fcffe5649c05b2d75e1f94 , size : 252K , build_date : Wed, 29 Apr 2020 02:55:03 UTC    
systemd-lang-233-26.ph2.x86_64.rpm , sha256 : e48b9316a46409f38033b819cbc323ecbe621c4eff8e8322dc4154c6d1805351 , size : 79K , build_date : Wed, 29 Apr 2020 02:55:03 UTC    
systemd-debuginfo-233-26.ph2.x86_64.rpm , sha256 : 878bc7d8fecdc940e16158312452139477b7af1d0db2b08b97be81d83333835a , size : 23M , build_date : Wed, 29 Apr 2020 02:55:03 UTC    
libtasn1-4.14-1.ph2.x86_64.rpm , sha256 : 0241aaf1deaf8a460df3c5ba33a9dccf61fca8bbcb9dd4d18b08a8b87bf5e50a , size : 62K , build_date : Wed, 29 Apr 2020 02:50:58 UTC    
libtasn1-debuginfo-4.14-1.ph2.x86_64.rpm , sha256 : cdeafc82a68a083547f08b3ebe9c8a87bb16dcffa27a9671a13df971f21843b2 , size : 187K , build_date : Wed, 29 Apr 2020 02:50:58 UTC    
libtasn1-devel-4.14-1.ph2.x86_64.rpm , sha256 : a45c2c22643c8e0a714733bf6601f8e81aa11475d0ae844441a39a49061da9dd , size : 97K , build_date : Wed, 29 Apr 2020 02:50:58 UTC    
git-2.23.1-2.ph2.x86_64.rpm , sha256 : 2eb59ac3da9544bc2952565f2097f3348c9957b17e636096c9af7b8008f23362 , size : 12M , build_date : Wed, 29 Apr 2020 02:52:06 UTC    
git-lang-2.23.1-2.ph2.x86_64.rpm , sha256 : cdaba1f4a3be1c745171af77e1038e456d81b2c7f8b68e06c29b1d8483441e8f , size : 2.0M , build_date : Wed, 29 Apr 2020 02:52:06 UTC    
git-debuginfo-2.23.1-2.ph2.x86_64.rpm , sha256 : 0618723c85a767b4efb83a29875a5cb741faf5e4d9640ffd7dc12880ad0f184d , size : 42M , build_date : Wed, 29 Apr 2020 02:52:06 UTC    
