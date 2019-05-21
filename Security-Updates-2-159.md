# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-2.0-0159    
Type : Security   
Severity : {'Important', 'Critical', 'Moderate', 'Low'}    
Issued on : 2019-05-10   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'mercurial', 'ceph', 'openssh', 'envoy', 'openjdk8'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
envoy - ['[CVE-2019-9901](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9901)']    
mercurial - ['[CVE-2018-17983](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-17983)', '[CVE-2018-13347](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13347)']    
### Important    
openjdk8 - ['[CVE-2019-2698](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2698)', '[CVE-2019-2697](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2697)', '[CVE-2019-2602](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2602)']    
ceph - ['[CVE-2018-1128](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1128)']    
mercurial - ['[CVE-2018-13346](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13346)', '[CVE-2018-13348](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13348)']    
### Moderate    
openssh - ['[CVE-2019-6109](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6109)']   
### Low   
openjdk8 - ['[CVE-2019-2684](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-2684)']   
openssh - ['[CVE-2019-6111](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6111)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
mercurial-4.5.3-2.ph2.x86_64.rpm , sha256 : a941e7b658b2c2f751a055a4752b090cc12970fd4c18aefd65039aab2d13508d , size : 4.8M , build_date : Fri, 10 May 2019 19:18:43 UTC    
mercurial-debuginfo-4.5.3-2.ph2.x86_64.rpm , sha256 : a916eeaa6970446160158149cd272310ea63ab65772f01c96dbffedc2f888f77 , size : 255K , build_date : Fri, 10 May 2019 19:18:43 UTC    
libceph-common-12.2.9-1.ph2.x86_64.rpm , sha256 : 496c2a2274618e30649c7ebf1ffe5282c373fbe210df6b8f89976f0bae3efd1b , size : 3.5M , build_date : Fri, 10 May 2019 19:56:55 UTC    
ceph-12.2.9-1.ph2.x86_64.rpm , sha256 : fc3b33fd035e2d100b94c8b1091a3a480b29b1462ce7ed0a3559bf219df799be , size : 7.5K , build_date : Fri, 10 May 2019 19:56:55 UTC    
ceph-common-12.2.9-1.ph2.x86_64.rpm , sha256 : 9077031a8961ae3449b4444d0d2fe0a37d72ac7fe5df26cb50ad07cad34b5044 , size : 23M , build_date : Fri, 10 May 2019 19:56:55 UTC    
ceph-base-12.2.9-1.ph2.x86_64.rpm , sha256 : a70a82df07c582ae13fca477ad93ea8912adf487cb60c6667bc7e4ca11cacbf9 , size : 3.5M , build_date : Fri, 10 May 2019 19:56:55 UTC    
python-ceph-compat-12.2.9-1.ph2.x86_64.rpm , sha256 : 3752c6622eda7d2eae795c83c379ed02135c4d0679110fb4ba86d92146f2ab3b , size : 7.7K , build_date : Fri, 10 May 2019 19:56:55 UTC    
ceph-mon-12.2.9-1.ph2.x86_64.rpm , sha256 : c15dfc0c05d24c9d0d41cc92f25d4e3c21a7d3a601744e696415c00fda6cadeb , size : 5.8M , build_date : Fri, 10 May 2019 19:56:55 UTC    
ceph-mds-12.2.9-1.ph2.x86_64.rpm , sha256 : 1c44686f59133f145bd983a91698818b1b2d0a81d2b99af962a62e6125e80f4b , size : 5.3M , build_date : Fri, 10 May 2019 19:56:55 UTC    
python3-ceph-argparse-12.2.9-1.ph2.x86_64.rpm , sha256 : b61d3327f8f2a4910aa531b7fe10887a7a1bc9f7c7a90d47208dd434eb4634a8 , size : 24K , build_date : Fri, 10 May 2019 19:56:55 UTC    
ceph-mgr-12.2.9-1.ph2.x86_64.rpm , sha256 : 8e48523d340b9cb625acf1773eb02a237b091e0051872bb08a841cd9cae20a5b , size : 4.9M , build_date : Fri, 10 May 2019 19:56:55 UTC    
ceph-radosgw-12.2.9-1.ph2.x86_64.rpm , sha256 : 77e80c17c6818c145012a9af69a43ea38f75c3789ffedde3977b47155e0d5209 , size : 8.5M , build_date : Fri, 10 May 2019 19:56:55 UTC    
ceph-fuse-12.2.9-1.ph2.x86_64.rpm , sha256 : 87d90403ed4718cfb72f81b0826f054ca98ecf063f73ffbb259fd730c8f4ecce , size : 3.6M , build_date : Fri, 10 May 2019 19:56:55 UTC    
ceph-osd-12.2.9-1.ph2.x86_64.rpm , sha256 : ae3bef4eb559f8bd2f97bf96b3470ef3c3092c62313c00472b6451cfa72aca86 , size : 14M , build_date : Fri, 10 May 2019 19:56:55 UTC    
openssh-debuginfo-7.5p1-13.ph2.x86_64.rpm , sha256 : 3b8ea79cd7469a7a76b0d3c3ecca1a8f121101b3942172b655f30a0805759ed9 , size : 4.6M , build_date : Fri, 10 May 2019 19:21:57 UTC    
openssh-7.5p1-13.ph2.x86_64.rpm , sha256 : 38770c48e60c3555bbf26f068f2455b64c9b652a2e87b635e4e88386a479dda8 , size : 8.9K , build_date : Fri, 10 May 2019 19:21:57 UTC    
openssh-clients-7.5p1-13.ph2.x86_64.rpm , sha256 : 6e12ab46b4fa12716c1f1e8290cf7466ce0db1996247fe897359e7983d4eac4c , size : 1.6M , build_date : Fri, 10 May 2019 19:21:57 UTC    
openssh-server-7.5p1-13.ph2.x86_64.rpm , sha256 : ddb9c68f9e5e19310fdcd11232d1ba5e82ba621d127b6f4703e1259ef1912a03 , size : 443K , build_date : Fri, 10 May 2019 19:21:57 UTC    
envoy-1.10.0-1.ph2.x86_64.rpm , sha256 : 65438b64d18c85c9197f13c75253845b1f09ab796e5ac7a82f4ff4066da4177b , size : 13M , build_date : Fri, 10 May 2019 19:52:52 UTC    
envoy-debuginfo-1.10.0-1.ph2.x86_64.rpm , sha256 : 2bd4ae4561ef71dbe0bed3924cea2d368adc2d66c2c2506922487c4998259911 , size : 4.3M , build_date : Fri, 10 May 2019 19:52:52 UTC    
openjdk8-debuginfo-1.8.0.212-1.ph2.x86_64.rpm , sha256 : fe158cbb7c26cb75a3378397ddb88834c74404bcb53afdbf9cfaa4b636e05cdf , size : 10M , build_date : Fri, 10 May 2019 19:28:01 UTC    
openjdk8-doc-1.8.0.212-1.ph2.x86_64.rpm , sha256 : 631b7d296e29f5770f56d18f7d9788872b38cb33d833d77f9aad8ef365669766 , size : 2.4M , build_date : Fri, 10 May 2019 19:28:01 UTC    
openjdk8-sample-1.8.0.212-1.ph2.x86_64.rpm , sha256 : c2e26b5b9bee2c07a898b44c5b23acc4772451e92570eebefc537622e40a2059 , size : 457K , build_date : Fri, 10 May 2019 19:28:01 UTC    
openjdk8-1.8.0.212-1.ph2.x86_64.rpm , sha256 : 0cd14992ee53fffcbdd50cf7f6ec491171916ba4ab8b12650341256027c48ef8 , size : 12M , build_date : Fri, 10 May 2019 19:28:01 UTC    
openjdk8-src-1.8.0.212-1.ph2.x86_64.rpm , sha256 : f25a0088a76e5ac88bfa42024ce1be74c2dd29c34b9f1aeeb9430c2c2a4f2e96 , size : 47M , build_date : Fri, 10 May 2019 19:28:01 UTC    
