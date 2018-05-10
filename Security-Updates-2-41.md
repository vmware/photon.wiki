# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0041    
Type : Security   
Severity : {'Important', 'Low'}    
Issued on : 2018-05-03   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'ceph', 'linux-esx', 'rsync', 'linux', 'linux-secure', 'linux-aws'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
rsync - ['[CVE-2018-5764](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5764)']    
ceph - ['[CVE-2018-7262](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7262)']    
### Low   
linux-esx - ['[CVE-2018-1094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1094)', '[CVE-2018-1092](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1092)']   
linux - ['[CVE-2018-1094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1094)', '[CVE-2018-1092](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1092)']   
linux-aws - ['[CVE-2018-1094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1094)', '[CVE-2018-1092](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1092)']   
linux-secure - ['[CVE-2018-1094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1094)', '[CVE-2018-1092](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1092)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux', 'linux-secure','linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
python-ceph-compat-12.2.4-1.ph2.x86_64.rpm , sha256 : be05172913a0f25beab45e2b814b0df4af06da673f9a10355df3c5117b8abd84 , size : 7.3K , date : 2018-05-03    
ceph-base-12.2.4-1.ph2.x86_64.rpm , sha256 : 5e883bfb55289c4dff09a2cef9ba3d7b11550865ab4f96825f44831893a75f2a , size : 3.5M , date : 2018-05-03    
libceph-common-12.2.4-1.ph2.x86_64.rpm , sha256 : f18a3601a62cc80222a64f51d87d96a563e0104291991ee4727f2208368b58db , size : 3.5M , date : 2018-05-03    
ceph-12.2.4-1.ph2.x86_64.rpm , sha256 : b10dfa9ac6d78daacc80b98b170a8bd9d832ef6add7a7d06b1e2a8e315685ee4 , size : 7.2K , date : 2018-05-03    
ceph-mon-12.2.4-1.ph2.x86_64.rpm , sha256 : be2cc99c0125b830b80beb9d6abb43180d2ba7c5af5a48ed8fb004136b2fe0c7 , size : 5.6M , date : 2018-05-03    
python3-ceph-argparse-12.2.4-1.ph2.x86_64.rpm , sha256 : 41adc1887ebf28a6709cf9e3e2b55104fa1b9eeaa9a232b874d8a803700130a4 , size : 24K , date : 2018-05-03    
ceph-mds-12.2.4-1.ph2.x86_64.rpm , sha256 : 13b63cbdfa6f8d8c90e1404e2648b2e2dd33fde84c55e4d3407a9749bbc83839 , size : 5.2M , date : 2018-05-03    
ceph-osd-12.2.4-1.ph2.x86_64.rpm , sha256 : 64fd81bcdbce62f2c6a04dcfa29f7d63813d50e4dd507c8e463e91bcab3eb043 , size : 14M , date : 2018-05-03    
ceph-fuse-12.2.4-1.ph2.x86_64.rpm , sha256 : 8dab7032dc4a1cd5c90a9376694949f0e062398784d77d54a4a2b6fa2534719c , size : 3.6M , date : 2018-05-03    
ceph-mgr-12.2.4-1.ph2.x86_64.rpm , sha256 : 6d8b1b2ef927ad929ba5ba6e8ff74ded7fa47ef74c729777657e91840602c698 , size : 4.9M , date : 2018-05-03    
ceph-common-12.2.4-1.ph2.x86_64.rpm , sha256 : 0a1d4d759be0f40d38f8a5bd0a929ac232a4ec5ed70d557e3eea73b8124beaa0 , size : 22M , date : 2018-05-03    
ceph-radosgw-12.2.4-1.ph2.x86_64.rpm , sha256 : dbfeaebae04013b0d2d10d1e1771dc664967fef1ebf1d38104a7cc2a80f5e1ff , size : 8.4M , date : 2018-05-03    
linux-esx-4.9.97-1.ph2.x86_64.rpm , sha256 : da47961d468fdd15e34fd0d3bf97c5c6a11e59c5f6c2bd6c16d9ae1c9c14f1b7 , size : 7.8M , date : 2018-05-03    
linux-esx-debuginfo-4.9.97-1.ph2.x86_64.rpm , sha256 : 9794c72adad4e245ba98cd11c3d82ab739010cfcbf06394340461cc4a2ba0138 , size : 204M , date : 2018-05-03    
linux-esx-docs-4.9.97-1.ph2.x86_64.rpm , sha256 : 453426228ac9409f24387d2562848f2b77a6c95a906bff9f4109d1828b25e9f4 , size : 7.3M , date : 2018-05-03    
linux-esx-devel-4.9.97-1.ph2.x86_64.rpm , sha256 : 05eee86919e4fb7eb179b647ffde94e18ec2fc8edc8cb54433a00e761c78baf9 , size : 11M , date : 2018-05-03    
rsync-3.1.3-1.ph2.x86_64.rpm , sha256 : 4229d30b12d5411a9bd1d998f1f668111a99324880112aa40806a2d8695b54b4 , size : 329K , date : 2018-05-03    
rsync-debuginfo-3.1.3-1.ph2.x86_64.rpm , sha256 : 236b73447085834068622c37b27e673252bacaafedc91391242dc13eafbfceaf , size : 844K , date : 2018-05-03    
linux-api-headers-4.9.97-1.ph2.noarch.rpm , sha256 : 53950c26c592b65b746e43fa87901ec7c9f93f3b1ce9b4a299ddb19e9fe6d443 , size : 1.2M , date : 2018-05-03    
linux-drivers-gpu-4.9.97-1.ph2.x86_64.rpm , sha256 : 4e8152bb826386508a80127412f62ed0b1637410eb9a6af34f51d39f7eecfb26 , size : 1.5M , date : 2018-05-03    
linux-secure-debuginfo-4.9.97-1.ph2.x86_64.rpm , sha256 : 5ca1afc4e49276407f74aa6acf5ca35c96c9c4e9179baa6dcb9987df82f2c94d , size : 179M , date : 2018-05-03    
linux-sound-4.9.97-1.ph2.x86_64.rpm , sha256 : d129ccbbcaf35a84ad74f3c3d2c399dfaf6b90d9eb738aebafb716ace69cdd66 , size : 263K , date : 2018-05-03    
linux-aws-docs-4.9.97-1.ph2.x86_64.rpm , sha256 : 5814a3982b823457c65e85ff9f260875634cd5559cb1d22927bb394a753d4a66 , size : 7.3M , date : 2018-05-03    
linux-esx-4.9.97-1.ph2.x86_64.rpm , sha256 : da47961d468fdd15e34fd0d3bf97c5c6a11e59c5f6c2bd6c16d9ae1c9c14f1b7 , size : 7.8M , date : 2018-05-03    
linux-aws-drivers-gpu-4.9.97-1.ph2.x86_64.rpm , sha256 : 73eca8382ba705a32a08915f016ee0c8a088ef1675263b734b15081ba6328d69 , size : 1.5M , date : 2018-05-03    
linux-aws-oprofile-4.9.97-1.ph2.x86_64.rpm , sha256 : e6e58701039799ff7dd6fe9f6b1544e7d41e1c3a8c9373196fd99a99f3724bba , size : 31K , date : 2018-05-03    
linux-secure-devel-4.9.97-1.ph2.x86_64.rpm , sha256 : adb028472e546567101dfdcac18343c0b2f8be50d02866802a6c9e5e9d9bff47 , size : 11M , date : 2018-05-03    
linux-debuginfo-4.9.97-1.ph2.x86_64.rpm , sha256 : 096161743c67ac3c609468708a6956803e69427728cca01928846f3e82fa70ec , size : 457M , date : 2018-05-03    
linux-aws-tools-4.9.97-1.ph2.x86_64.rpm , sha256 : ca1bad07da0e52a26020e48437f5db3886f6c1f1085dba2d8afcf7a5a568696d , size : 8.2M , date : 2018-05-03    
linux-secure-lkcm-4.9.97-1.ph2.x86_64.rpm , sha256 : 92d417151fc1b92a33070ded32b1715f70017e6bc2dba28e0c8eedf89432d9ff , size : 21K , date : 2018-05-03    
linux-aws-debuginfo-4.9.97-1.ph2.x86_64.rpm , sha256 : cfcd79fd29c514e9af3cce3cd35ece03b35d3b0c84b0dbe28d123f101e5d7a37 , size : 468M , date : 2018-05-03    
linux-docs-4.9.97-1.ph2.x86_64.rpm , sha256 : c772f9de8470ceaa4385b030157a751934d68b1869f4d81b09f8c87cf8b2d632 , size : 7.3M , date : 2018-05-03    
linux-tools-4.9.97-1.ph2.x86_64.rpm , sha256 : 7888baabcbe855146bd3ebc024a40ddbfc7a74d4c9fb345b1597bf98c3d7f208 , size : 8.2M , date : 2018-05-03    
linux-aws-sound-4.9.97-1.ph2.x86_64.rpm , sha256 : 6a6fdd9fca6fc9a69b700830a8db29faa17943752cba954a5bf73326764c5cba , size : 258K , date : 2018-05-03    
linux-aws-4.9.97-1.ph2.x86_64.rpm , sha256 : 4d42087bbda2f016f6f82ea7da01beb5b3b4c4f0b8ce7eb5ff02753b04223765 , size : 17M , date : 2018-05-03    
linux-secure-4.9.97-1.ph2.x86_64.rpm , sha256 : 34f229d955830048b5ed28edfadf136c9e89fb26f611e55bac2820de50d032a8 , size : 21M , date : 2018-05-03    
linux-devel-4.9.97-1.ph2.x86_64.rpm , sha256 : 11cc1fdeddb289f66a736a6ad5fef51046806325c9fbaf8a404acdc24a8f33d7 , size : 11M , date : 2018-05-03    
linux-oprofile-4.9.97-1.ph2.x86_64.rpm , sha256 : a719e579b9e3565008c82dad67f62466a19d64d76dfa4d797f8af100a3a9ddb5 , size : 43K , date : 2018-05-03    
linux-aws-devel-4.9.97-1.ph2.x86_64.rpm , sha256 : 20297d3ee7a46a0c89c42c5b9ef60db0e70ec262155c19cc679c7cb27a80d949 , size : 11M , date : 2018-05-03    
linux-esx-debuginfo-4.9.97-1.ph2.x86_64.rpm , sha256 : 9794c72adad4e245ba98cd11c3d82ab739010cfcbf06394340461cc4a2ba0138 , size : 204M , date : 2018-05-03    
linux-4.9.97-1.ph2.x86_64.rpm , sha256 : faa4d2413154b5eda17650768cb31728fcf6c238e839b5e5d58d2a761418b222 , size : 19M , date : 2018-05-03    
linux-esx-docs-4.9.97-1.ph2.x86_64.rpm , sha256 : 453426228ac9409f24387d2562848f2b77a6c95a906bff9f4109d1828b25e9f4 , size : 7.3M , date : 2018-05-03    
linux-esx-devel-4.9.97-1.ph2.x86_64.rpm , sha256 : 05eee86919e4fb7eb179b647ffde94e18ec2fc8edc8cb54433a00e761c78baf9 , size : 11M , date : 2018-05-03    
linux-secure-docs-4.9.97-1.ph2.x86_64.rpm , sha256 : 98b4b64cb9dcfc7d525101e1c2ca442e9e7d3fd591097c1eef17214b8dd30618 , size : 7.3M , date : 2018-05-03    
linux-secure-debuginfo-4.9.97-1.ph2.x86_64.rpm , sha256 : 5ca1afc4e49276407f74aa6acf5ca35c96c9c4e9179baa6dcb9987df82f2c94d , size : 179M , date : 2018-05-03    
linux-secure-devel-4.9.97-1.ph2.x86_64.rpm , sha256 : adb028472e546567101dfdcac18343c0b2f8be50d02866802a6c9e5e9d9bff47 , size : 11M , date : 2018-05-03    
linux-secure-lkcm-4.9.97-1.ph2.x86_64.rpm , sha256 : 92d417151fc1b92a33070ded32b1715f70017e6bc2dba28e0c8eedf89432d9ff , size : 21K , date : 2018-05-03    
linux-secure-4.9.97-1.ph2.x86_64.rpm , sha256 : 34f229d955830048b5ed28edfadf136c9e89fb26f611e55bac2820de50d032a8 , size : 21M , date : 2018-05-03    
linux-secure-docs-4.9.97-1.ph2.x86_64.rpm , sha256 : 98b4b64cb9dcfc7d525101e1c2ca442e9e7d3fd591097c1eef17214b8dd30618 , size : 7.3M , date : 2018-05-03    
linux-aws-docs-4.9.97-1.ph2.x86_64.rpm , sha256 : 5814a3982b823457c65e85ff9f260875634cd5559cb1d22927bb394a753d4a66 , size : 7.3M , date : 2018-05-03    
linux-aws-drivers-gpu-4.9.97-1.ph2.x86_64.rpm , sha256 : 73eca8382ba705a32a08915f016ee0c8a088ef1675263b734b15081ba6328d69 , size : 1.5M , date : 2018-05-03    
linux-aws-oprofile-4.9.97-1.ph2.x86_64.rpm , sha256 : e6e58701039799ff7dd6fe9f6b1544e7d41e1c3a8c9373196fd99a99f3724bba , size : 31K , date : 2018-05-03    
linux-aws-tools-4.9.97-1.ph2.x86_64.rpm , sha256 : ca1bad07da0e52a26020e48437f5db3886f6c1f1085dba2d8afcf7a5a568696d , size : 8.2M , date : 2018-05-03    
linux-aws-debuginfo-4.9.97-1.ph2.x86_64.rpm , sha256 : cfcd79fd29c514e9af3cce3cd35ece03b35d3b0c84b0dbe28d123f101e5d7a37 , size : 468M , date : 2018-05-03    
linux-aws-sound-4.9.97-1.ph2.x86_64.rpm , sha256 : 6a6fdd9fca6fc9a69b700830a8db29faa17943752cba954a5bf73326764c5cba , size : 258K , date : 2018-05-03    
linux-aws-4.9.97-1.ph2.x86_64.rpm , sha256 : 4d42087bbda2f016f6f82ea7da01beb5b3b4c4f0b8ce7eb5ff02753b04223765 , size : 17M , date : 2018-05-03    
linux-aws-devel-4.9.97-1.ph2.x86_64.rpm , sha256 : 20297d3ee7a46a0c89c42c5b9ef60db0e70ec262155c19cc679c7cb27a80d949 , size : 11M , date : 2018-05-03    
