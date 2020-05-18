# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-1.0-0294    
Type : Security   
Severity : {'Important', 'Moderate', 'Critical'}    
Issued on : 2020-05-14   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'salt', 'salt3', 'ruby'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
salt - ['[CVE-2020-11651](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11651)']    
salt3 - ['[CVE-2020-11651](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11651)']    
### Important    
ruby - ['[CVE-2020-10663](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10663)', '[CVE-2020-10933](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-10933)']    
### Moderate    
salt - ['[CVE-2020-11652](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11652)']   
salt3 - ['[CVE-2020-11652](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-11652)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
salt-api-2019.2.4-1.ph1.noarch.rpm , sha256 : bfd1f44199131d65a8ec52a0c00f7308e83111e53b27ba5fe6a9db10348d3b2e , size : 9.1K , build_date : Wed, 13 May 2020 09:26:02 UTC    
salt-ssh-2019.2.4-1.ph1.noarch.rpm , sha256 : cec21b760ab6bb0362d261c9973088adf712f9f796db65d93346c5504897a067 , size : 12K , build_date : Wed, 13 May 2020 09:26:02 UTC    
salt-2019.2.4-1.ph1.noarch.rpm , sha256 : dad17bff595f6f983d3d1122966acbdd76da0138b8a96c97661c541a97454f2a , size : 13M , build_date : Wed, 13 May 2020 09:26:02 UTC    
salt-syndic-2019.2.4-1.ph1.noarch.rpm , sha256 : 8b045e0a416afd071006130874c9127b40a6f5d53be905b2336515b38b60fe1f , size : 9.3K , build_date : Wed, 13 May 2020 09:26:02 UTC    
salt-cloud-2019.2.4-1.ph1.noarch.rpm , sha256 : 33f8fd07cd3c1b52ea86ada21af6fc91599611569f4342f1e2cb34286b433218 , size : 13K , build_date : Wed, 13 May 2020 09:26:02 UTC    
salt-minion-2019.2.4-1.ph1.noarch.rpm , sha256 : ee7b274f0c35148a3ddde2f319b530c928118fffb55deb26a25fd8a77300b451 , size : 26K , build_date : Wed, 13 May 2020 09:26:02 UTC    
salt-master-2019.2.4-1.ph1.noarch.rpm , sha256 : d5dc19a33d33253115f050d781650b45179dcd8ea409c3b47291ee2a813596e5 , size : 3.0M , build_date : Wed, 13 May 2020 09:26:02 UTC    
salt-proxy-2019.2.4-1.ph1.noarch.rpm , sha256 : 3261db7ebc04b70cd4a6d4e5a57317cebe054dd56e89903ab6a3c32a733be8de , size : 9.3K , build_date : Wed, 13 May 2020 09:26:02 UTC    
salt-spm-2019.2.4-1.ph1.noarch.rpm , sha256 : e0e4dfcbd38c6249c99e4b19808ae2d57700efbaa79650f80d012c6857991638 , size : 9.0K , build_date : Wed, 13 May 2020 09:26:02 UTC    
salt3-ssh-2019.2.4-1.ph1.noarch.rpm , sha256 : 036612a9ae59c0b0952589c23a8b7dab58039453690266c685090e6f73d3fdd0 , size : 12K , build_date : Wed, 13 May 2020 09:26:43 UTC    
salt3-syndic-2019.2.4-1.ph1.noarch.rpm , sha256 : 9aa776699a487003df923f159f1371f18488425baf0b216c763b286775c04b0c , size : 9.1K , build_date : Wed, 13 May 2020 09:26:43 UTC    
salt3-master-2019.2.4-1.ph1.noarch.rpm , sha256 : 1df7d14bcc25becc1b6068567c2972508024c1643eded94a9b0b358f00ca05fd , size : 3.0M , build_date : Wed, 13 May 2020 09:26:43 UTC    
salt3-proxy-2019.2.4-1.ph1.noarch.rpm , sha256 : 8e31d6487e59b6bfd85a6b36076c070deb4714fb6c383023ee26eb5b530fa629 , size : 9.1K , build_date : Wed, 13 May 2020 09:26:43 UTC    
salt3-2019.2.4-1.ph1.noarch.rpm , sha256 : b5daf6b60bcbadbaeb7138d03574d8713f4b5abcda7286489c7afe4f2e6c7001 , size : 14M , build_date : Wed, 13 May 2020 09:26:43 UTC    
salt3-cloud-2019.2.4-1.ph1.noarch.rpm , sha256 : 203da6b5b66fc9c0d8c1814f5951aca8d785abff3e1da8e65b3df8cf5146b0fc , size : 13K , build_date : Wed, 13 May 2020 09:26:43 UTC    
salt3-spm-2019.2.4-1.ph1.noarch.rpm , sha256 : b8921c4ded54668d336ddb6fdbaced169c4e582930cbd95e28095987420e0eb7 , size : 8.8K , build_date : Wed, 13 May 2020 09:26:43 UTC    
salt3-minion-2019.2.4-1.ph1.noarch.rpm , sha256 : abdac43c0b420e20b3fc126364dc29150b0d0683d0cab53ce0321d89802a6d70 , size : 26K , build_date : Wed, 13 May 2020 09:26:43 UTC    
salt3-api-2019.2.4-1.ph1.noarch.rpm , sha256 : fc7bfabf1cfeddbd8e35787daf4d47355d049af0b8271352d34fb71dcd5b54ba , size : 8.9K , build_date : Wed, 13 May 2020 09:26:43 UTC    
ruby-2.5.8-1.ph1.x86_64.rpm , sha256 : 38f3c0d231454da39f908053b9b7b827800463cd8841b15afe3962f312d3c8b1 , size : 9.2M , build_date : Wed, 13 May 2020 09:27:57 UTC    
