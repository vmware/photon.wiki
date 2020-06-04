# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0236    
Type : Security   
Severity : {'Important', 'Moderate', 'Critical', 'Low'}    
Issued on : 2019-05-30   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'linux-esx', 'python3', 'libsoup', 'tar', 'python2', 'linux', 'polkit'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
linux-esx - ['[CVE-2019-18805](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18805)']    
linux - ['[CVE-2019-18805](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-18805)']    
### Important    
linux-esx - ['[CVE-2018-20836](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20836)', '[CVE-2019-11815](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11815)', '[CVE-2017-18551](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18551)', '[CVE-2019-11810](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11810)']    
linux - ['[CVE-2018-20836](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20836)', '[CVE-2019-11815](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11815)', '[CVE-2017-18551](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18551)', '[CVE-2019-11810](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11810)']    
python3 - ['[CVE-2019-5010](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-5010)']    
### Moderate    
linux-esx - ['[CVE-2018-12127](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12127)', '[CVE-2019-15214](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15214)', '[CVE-2019-15216](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15216)', '[CVE-2019-20054](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20054)', '[CVE-2019-11091](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11091)', '[CVE-2018-12130](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12130)', '[CVE-2019-3882](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3882)', '[CVE-2019-11190](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11190)', '[CVE-2018-12126](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12126)', '[CVE-2018-3646](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3646)']   
libsoup - ['[CVE-2018-11713](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-11713)']   
tar - ['[CVE-2018-20482](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20482)']   
python2 - ['[CVE-2019-9947](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9947)']   
linux - ['[CVE-2018-12127](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12127)', '[CVE-2019-15214](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15214)', '[CVE-2019-15216](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-15216)', '[CVE-2019-20054](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20054)', '[CVE-2019-11091](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11091)', '[CVE-2018-12130](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12130)', '[CVE-2019-3882](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3882)', '[CVE-2019-11190](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11190)', '[CVE-2018-12126](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12126)', '[CVE-2018-3646](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-3646)']   
polkit - ['[CVE-2019-6133](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-6133)']   
### Low   
linux-esx - ['[CVE-2019-11884](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11884)']   
linux - ['[CVE-2019-11884](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-11884)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-esx-4.4.180-2.ph1.x86_64.rpm , sha256 : db1fd7ae9a1f18096975d68a2ab34443d78dc098d13226f221157e130973a6d1 , size : 7.7M , build_date : Wed, 29 May 2019 02:18:55 UTC    
linux-esx-devel-4.4.180-2.ph1.x86_64.rpm , sha256 : 96557906432a676e8026a76e7593a6fd2ec34384cf79e2d57ab84dfbcf7ae652 , size : 9.8M , build_date : Wed, 29 May 2019 02:18:55 UTC    
linux-esx-debuginfo-4.4.180-2.ph1.x86_64.rpm , sha256 : 2221188348873b680d64bad0cf4e6f5050b97d371429778b56d8170fd27713d3 , size : 191M , build_date : Wed, 29 May 2019 02:18:55 UTC    
linux-esx-docs-4.4.180-2.ph1.x86_64.rpm , sha256 : 97ce21e49d8ada9775252875919197630394e8fd7da4514181fb8e773fd8d481 , size : 6.6M , build_date : Wed, 29 May 2019 02:18:55 UTC    
python3-libs-3.5.6-5.ph1.x86_64.rpm , sha256 : 86633c760bb5dc1aa9f60d85da39d272c7495d83ae0a302ca0a3efb5f05426a6 , size : 9.8M , build_date : Wed, 29 May 2019 02:01:09 UTC    
python3-debuginfo-3.5.6-5.ph1.x86_64.rpm , sha256 : 21384176ccef992061e6105c2905ba10f949b212b90e415d24f19b188a3233ed , size : 7.2M , build_date : Wed, 29 May 2019 02:01:09 UTC    
python3-3.5.6-5.ph1.x86_64.rpm , sha256 : dd68336df2cb79abada5f495c277b9308bcc5b0094e078268c8c53aeaf1985a8 , size : 1.1M , build_date : Wed, 29 May 2019 02:01:09 UTC    
python3-pycrypto-2.6.1-6.ph1.x86_64.rpm , sha256 : f569e3359a7b7658f38da079c2246052cc3429538e83b5b8f94774a4806b32f5 , size : 793K , build_date : Wed, 29 May 2019 02:06:45 UTC    
python3-devel-3.5.6-5.ph1.x86_64.rpm , sha256 : b18887a90600464ed42d1df775e289f51863f8b2a0c39983c4abe5fcd798ccc6 , size : 156K , build_date : Wed, 29 May 2019 02:01:09 UTC    
python3-tools-3.5.6-5.ph1.x86_64.rpm , sha256 : cff455c9e2ea970fda9488acfca9309577f9525395cd87d105fa7840a07b8fa5 , size : 166K , build_date : Wed, 29 May 2019 02:01:09 UTC    
libsoup-debuginfo-2.53.90-5.ph1.x86_64.rpm , sha256 : 6ee068ab568406547d66e6f6bc8ba9f5bf04b77d3600641df7bcafbad8168c44 , size : 949K , build_date : Wed, 29 May 2019 02:06:41 UTC    
libsoup-doc-2.53.90-5.ph1.x86_64.rpm , sha256 : 7fa8d6a11bfcd874354acd7336f5ca4fe51b9622122ead0220147247e9f0258e , size : 254K , build_date : Wed, 29 May 2019 02:06:41 UTC    
libsoup-lang-2.53.90-5.ph1.x86_64.rpm , sha256 : 125d37ddff57a026e776372ecb73d578b26d24cdd07e84f88ff0af1af7fd4db0 , size : 62K , build_date : Wed, 29 May 2019 02:06:41 UTC    
libsoup-devel-2.53.90-5.ph1.x86_64.rpm , sha256 : a7555d8f3b577f78df4fc2b3a26eedb0d5bc8e98269475a2c0a36faf5ccc052a , size : 417K , build_date : Wed, 29 May 2019 02:06:41 UTC    
libsoup-2.53.90-5.ph1.x86_64.rpm , sha256 : 0de33c82467aa404d0c3debd6041f24a4252b1194ab7d6ddf37a2aad777b41c2 , size : 309K , build_date : Wed, 29 May 2019 02:06:41 UTC    
tar-debuginfo-1.29-3.ph1.x86_64.rpm , sha256 : 87a28062bc711b7c381cb55b4c2db650de0b2998c50cd4a31fd5827b608bdeef , size : 985K , build_date : Wed, 29 May 2019 01:59:58 UTC    
tar-1.29-3.ph1.x86_64.rpm , sha256 : 4a18c9c3b05d5aceae677f9a32b31a8ef2bf3fd223dafc0d76117cbc1a09386f , size : 1.3M , build_date : Wed, 29 May 2019 01:59:58 UTC    
python2-tools-2.7.15-6.ph1.x86_64.rpm , sha256 : 3db70cbe8e5a6eb225d3bfcb095a93fad95d6a24bbdd168cf223bfe8228005b5 , size : 15K , build_date : Wed, 29 May 2019 02:01:08 UTC    
python2-libs-2.7.15-6.ph1.x86_64.rpm , sha256 : e54ce23f2ba86fde7a7a6cad12092b76bbdda005c6a6f5685c5a0b1cf7cb43fa , size : 5.6M , build_date : Wed, 29 May 2019 02:01:08 UTC    
python2-devel-2.7.15-6.ph1.x86_64.rpm , sha256 : ff59eae2467c4c09863f58805c0bf011361b45070274908d5dea419d2fd436e8 , size : 1.1M , build_date : Wed, 29 May 2019 02:01:08 UTC    
python2-2.7.15-6.ph1.x86_64.rpm , sha256 : 324de0bcc7de5108f9809e1d4e86e9856109b4c045a9cc4e80b3c330d44758d4 , size : 773K , build_date : Wed, 29 May 2019 02:01:08 UTC    
python2-debuginfo-2.7.15-6.ph1.x86_64.rpm , sha256 : fcedef5355686ca5dad6e821d74f74ac37388d78222a72cbf3dbb50dcce4cfc1 , size : 5.4M , build_date : Wed, 29 May 2019 02:01:08 UTC    
linux-api-headers-4.4.180-1.ph1.noarch.rpm , sha256 : 787577a246483bb659f791ff5049bdb069bd7d5efc1e5c8de6f6e84d14145052 , size : 1.1M , build_date : Wed, 29 May 2019 01:58:08 UTC    
linux-sound-4.4.180-2.ph1.x86_64.rpm , sha256 : 88c01a8ceb05856276d829cde98bbce14b9cbab86e5b117a13e6a2ca0e7281ff , size : 260K , build_date : Wed, 29 May 2019 02:22:31 UTC    
linux-drivers-gpu-4.4.180-2.ph1.x86_64.rpm , sha256 : 94eb0739cb73013c56356e3e22b0da80bea12118120fe285fd110a373fb02a1e , size : 1.5M , build_date : Wed, 29 May 2019 02:22:31 UTC    
linux-esx-4.4.180-2.ph1.x86_64.rpm , sha256 : db1fd7ae9a1f18096975d68a2ab34443d78dc098d13226f221157e130973a6d1 , size : 7.7M , build_date : Wed, 29 May 2019 02:18:55 UTC    
linux-oprofile-4.4.180-2.ph1.x86_64.rpm , sha256 : 51e21972b44ef7515df29b0466ed816ffbeb9506c4e68f0fb6e23be661784f06 , size : 45K , build_date : Wed, 29 May 2019 02:22:31 UTC    
linux-4.4.180-2.ph1.x86_64.rpm , sha256 : 3e178a77d7075919743da541fb3242d28cf0725c92b7c6cf69a2cad01fa6860b , size : 19M , build_date : Wed, 29 May 2019 02:22:31 UTC    
linux-esx-devel-4.4.180-2.ph1.x86_64.rpm , sha256 : 96557906432a676e8026a76e7593a6fd2ec34384cf79e2d57ab84dfbcf7ae652 , size : 9.8M , build_date : Wed, 29 May 2019 02:18:55 UTC    
linux-tools-4.4.180-2.ph1.x86_64.rpm , sha256 : 0db4d0c6f86209fd51d32a440d0741b3aaabfadf5ba56824cd72b0a297c8f668 , size : 828K , build_date : Wed, 29 May 2019 02:22:31 UTC    
linux-debuginfo-4.4.180-2.ph1.x86_64.rpm , sha256 : 484ec5102556cbba99ff98e72e988c3604f7c441e72068adf41a9f7261bf8ef6 , size : 427M , build_date : Wed, 29 May 2019 02:22:31 UTC    
linux-esx-debuginfo-4.4.180-2.ph1.x86_64.rpm , sha256 : 2221188348873b680d64bad0cf4e6f5050b97d371429778b56d8170fd27713d3 , size : 191M , build_date : Wed, 29 May 2019 02:18:55 UTC    
linux-docs-4.4.180-2.ph1.x86_64.rpm , sha256 : 6d785b373fd5d04daa545387fafeb17ec17c73bec86fd8ddc211e83eb248e401 , size : 6.6M , build_date : Wed, 29 May 2019 02:22:31 UTC    
linux-esx-docs-4.4.180-2.ph1.x86_64.rpm , sha256 : 97ce21e49d8ada9775252875919197630394e8fd7da4514181fb8e773fd8d481 , size : 6.6M , build_date : Wed, 29 May 2019 02:18:55 UTC    
linux-dev-4.4.180-2.ph1.x86_64.rpm , sha256 : 622103d9209f30ae03e01bc02b4c2328c20b98f792460ce42f8c50c341f9fc3c , size : 10M , build_date : Wed, 29 May 2019 02:22:31 UTC    
polkit-0.113-3.ph1.x86_64.rpm , sha256 : 9b6d56ac724298a22d23155c58d7627f857beaaff0859a27f6a80c517ff39bb8 , size : 159K , build_date : Wed, 29 May 2019 02:05:24 UTC    
polkit-debuginfo-0.113-3.ph1.x86_64.rpm , sha256 : 698caf93c167e05f2b16af707452bf08bf6a0622dd33fc75da92566c6c4ff21b , size : 458K , build_date : Wed, 29 May 2019 02:05:24 UTC    
polkit-devel-0.113-3.ph1.x86_64.rpm , sha256 : 80e7848a79fb15d44617a6011b6e56334d1bc6ae2f59f5e866e7af97ebe30c23 , size : 88K , build_date : Wed, 29 May 2019 02:05:24 UTC    

