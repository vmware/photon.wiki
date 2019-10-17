# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-3.0-0032    
Type : Security   
Severity : {'Important', 'Critical', 'Low'}    
Issued on : 2019-10-04   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'openssl', 'libvirt', 'curl'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
curl - ['[CVE-2019-5481](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-5481)', '[CVE-2019-5482](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-5482)']    
### Important    
libvirt - ['[CVE-2019-10167](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10167)', '[CVE-2019-10168](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10168)', '[CVE-2019-10166](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-10166)']    
### Low   
openssl - ['[CVE-2019-1547](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1547)', '[CVE-2019-1563](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1563)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
openssl-perl-1.0.2t-1.ph3.x86_64.rpm , sha256 : e4e886e31769a8fca445579ac3cde4916337878de49536cbff03248adcbaf66e , size : 14K , build_date : Thu, 03 Oct 2019 23:37:54 UTC    
openssl-c_rehash-1.0.2t-1.ph3.x86_64.rpm , sha256 : 2cac85dd6c2b3878b6abf06a34a7316e7360c5af327a464910261622a4901b0c , size : 12K , build_date : Thu, 03 Oct 2019 23:37:54 UTC    
openssl-1.0.2t-1.ph3.x86_64.rpm , sha256 : 4805722e29aa5a8304d25bfcdc586572eb9a78374762d9c20b98ca65addecdce , size : 2.1M , build_date : Thu, 03 Oct 2019 23:37:54 UTC    
openssl-debuginfo-1.0.2t-1.ph3.x86_64.rpm , sha256 : ff02fe4f45c46b02ff4711231c23b208d3daa1bb9866b784399741d25866a8a3 , size : 6.5M , build_date : Thu, 03 Oct 2019 23:37:54 UTC    
openssl-devel-1.0.2t-1.ph3.x86_64.rpm , sha256 : f1ded0028071e9c77fb7ea4208d9259c7037afd3f0d39b4dcc15d9e44dd91af5 , size : 3.2M , build_date : Thu, 03 Oct 2019 23:37:54 UTC    
libvirt-4.7.0-4.ph3.x86_64.rpm , sha256 : c8132743919bac0f2dca92a03ecf1d222ac929d375207e5e647750ad1cfd6fa3 , size : 4.8M , build_date : Thu, 03 Oct 2019 23:41:29 UTC    
libvirt-docs-4.7.0-4.ph3.x86_64.rpm , sha256 : 8fa3084607dbcb5186a66ea7bb1e0b83603ec184e6cd813a5eb0649032208477 , size : 6.8M , build_date : Thu, 03 Oct 2019 23:41:29 UTC    
libvirt-devel-4.7.0-4.ph3.x86_64.rpm , sha256 : b7b3437aaf6b879187e4d40ce15988b30bc83a71908e2b7f331a9fcc5c8aa89d , size : 213K , build_date : Thu, 03 Oct 2019 23:41:29 UTC    
libvirt-debuginfo-4.7.0-4.ph3.x86_64.rpm , sha256 : 890af1fe250fa6794b0e8b21cf55887392e715ca7650cbc8801d1fbf83142d45 , size : 18M , build_date : Thu, 03 Oct 2019 23:41:29 UTC    
curl-7.61.1-5.ph3.x86_64.rpm , sha256 : bed9cad730dea1809334ff5252f92879817fb7e9609c301f7f53cf7e563087d3 , size : 180K , build_date : Thu, 03 Oct 2019 23:39:23 UTC    
curl-devel-7.61.1-5.ph3.x86_64.rpm , sha256 : 82d5128a8f1eb3adefd8411b3cfef6b05d00ea79902046022c3f90e80affdb8e , size : 688K , build_date : Thu, 03 Oct 2019 23:39:23 UTC    
curl-debuginfo-7.61.1-5.ph3.x86_64.rpm , sha256 : 4e5ac0669cfeaf50bcaccc1ae4e59e02d639c26baf3b7890760d72958b583e27 , size : 37K , build_date : Thu, 03 Oct 2019 23:39:23 UTC    
curl-libs-7.61.1-5.ph3.x86_64.rpm , sha256 : 0bd9a76835497584f69de90985f245d8a113829ada655cdba7ebd955da834688 , size : 252K , build_date : Thu, 03 Oct 2019 23:39:23 UTC    

