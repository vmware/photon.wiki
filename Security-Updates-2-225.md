# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0225    
Type : Security   
Severity : {'Important', 'Moderate'}    
Issued on : 2020-04-04   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'gdb', 'linux-esx', 'linux-aws', 'linux-secure', 'linux', 'libxml2'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
gdb - ['[CVE-2019-1010180](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-1010180)']    
libxml2 - ['[CVE-2019-20388](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20388)']    
### Moderate    
linux - ['[CVE-2018-13094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13094)', '[CVE-2019-3900](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3900)']   
linux-aws - ['[CVE-2018-13094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13094)', '[CVE-2019-3900](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3900)']   
linux-secure - ['[CVE-2018-13094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13094)', '[CVE-2019-3900](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3900)']   
linux-esx - ['[CVE-2018-13094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-13094)', '[CVE-2019-3900](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-3900)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux-aws', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
gdb-debuginfo-7.12.1-8.ph2.x86_64.rpm , sha256 : acc9835e0971d8f822ab54e4d54842e81c60bc4afb6476f1659fa93eff6694d5 , size : 25M , build_date : Sat, 04 Apr 2020 02:56:57 UTC    
gdb-7.12.1-8.ph2.x86_64.rpm , sha256 : 8a2e1dc0c03065578247d7de392a53725f40280742a39e917ba1f31ce5f9920f , size : 4.5M , build_date : Sat, 04 Apr 2020 02:56:57 UTC    
linux-esx-4.9.217-2.ph2.x86_64.rpm , sha256 : 81d06888037d9c08e458d80ba6fe0b6fdad289a4262660cfd9ebdfc9038f7445 , size : 8.9M , build_date : Sat, 04 Apr 2020 04:29:26 UTC    
linux-esx-devel-4.9.217-2.ph2.x86_64.rpm , sha256 : 2c2b74fb14b54e31ed7c0198e29b9c34eabe81035c7849cbfe59fc7520aec491 , size : 11M , build_date : Sat, 04 Apr 2020 03:24:32 UTC    
linux-esx-docs-4.9.217-2.ph2.x86_64.rpm , sha256 : f6f2e2039f50f029823e733ca19f757c4668a9b67f08dc4c3c9730b40cbfa19b , size : 7.3M , build_date : Sat, 04 Apr 2020 03:24:32 UTC    
linux-esx-debuginfo-4.9.217-2.ph2.x86_64.rpm , sha256 : 8aeba001c3a2f7fe67d2804b7ed342fbdddf8076d8e22bed63e6a9b22f2dd153 , size : 205M , build_date : Sat, 04 Apr 2020 03:24:32 UTC    
linux-aws-devel-4.9.217-2.ph2.x86_64.rpm , sha256 : f0ebc95e59507bce05e75e77a221eaed537458c54066ab7af4e31ac91c1be904 , size : 11M , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-aws-drivers-gpu-4.9.217-2.ph2.x86_64.rpm , sha256 : cf609355d5edd1357166150362607b4b9b287787b0bbad83e3677dbafa4b6c43 , size : 1.5M , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-aws-sound-4.9.217-2.ph2.x86_64.rpm , sha256 : fe3b9232964efbdb37958973b3907d11c23d771e6a73d0f952227f4831c5d5d7 , size : 265K , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-aws-docs-4.9.217-2.ph2.x86_64.rpm , sha256 : 2c4f5b11571876443a7df44fda07219651b79b5eef98ae72cfe66e8e431d2e3e , size : 7.3M , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-aws-oprofile-4.9.217-2.ph2.x86_64.rpm , sha256 : 7ae7e5f06a6bb507fe2f48cba98c9bb018db17741d11041fa6783ce462efea5b , size : 37K , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-aws-debuginfo-4.9.217-2.ph2.x86_64.rpm , sha256 : c316e4a9fa7f75b5f758d755a32847c55e7226bcebb45c8bac89c032e4fb7cc0 , size : 461M , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-aws-4.9.217-2.ph2.x86_64.rpm , sha256 : 6195cde4977534d5fc394d0dd083a8cf52955f9586a4318a70c1cc3884d78de2 , size : 17M , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-secure-lkcm-4.9.217-2.ph2.x86_64.rpm , sha256 : c1bd233480fd3f2a0c1ec40e83b494c220bb3de21936b3c891772165e1b9163a , size : 27K , build_date : Sat, 04 Apr 2020 03:26:49 UTC    
linux-secure-4.9.217-2.ph2.x86_64.rpm , sha256 : b67f40b438e89be5b49aa7dbb87c5914df4c6ffcef9687f280c660cd47ce33ef , size : 22M , build_date : Sat, 04 Apr 2020 04:29:11 UTC    
linux-secure-devel-4.9.217-2.ph2.x86_64.rpm , sha256 : 1a368dd96edd21d772de01248f92d68ade52e06f08b162a2fc26398efdb6c6ae , size : 11M , build_date : Sat, 04 Apr 2020 03:26:49 UTC    
linux-secure-docs-4.9.217-2.ph2.x86_64.rpm , sha256 : 625bafac49b9c460a0cd96b94730a41c5715f404ef1ea2bf33eb2ef4952005e8 , size : 7.3M , build_date : Sat, 04 Apr 2020 03:26:49 UTC    
linux-secure-debuginfo-4.9.217-2.ph2.x86_64.rpm , sha256 : e282700fa8d5e462ac00b0e8db37abf8a50b5bd2647ed3c7a80f300a791bf267 , size : 180M , build_date : Sat, 04 Apr 2020 03:26:49 UTC    
linux-secure-lkcm-4.9.217-2.ph2.x86_64.rpm , sha256 : c1bd233480fd3f2a0c1ec40e83b494c220bb3de21936b3c891772165e1b9163a , size : 27K , build_date : Sat, 04 Apr 2020 03:26:49 UTC    
linux-aws-devel-4.9.217-2.ph2.x86_64.rpm , sha256 : f0ebc95e59507bce05e75e77a221eaed537458c54066ab7af4e31ac91c1be904 , size : 11M , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-4.9.217-2.ph2.x86_64.rpm , sha256 : 5a1ba2948510aeb1ba3dd93b0e9878af3fddf8cce850ab9557528600df9a19df , size : 20M , build_date : Sat, 04 Apr 2020 04:28:57 UTC    
linux-aws-drivers-gpu-4.9.217-2.ph2.x86_64.rpm , sha256 : cf609355d5edd1357166150362607b4b9b287787b0bbad83e3677dbafa4b6c43 , size : 1.5M , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-secure-4.9.217-2.ph2.x86_64.rpm , sha256 : b67f40b438e89be5b49aa7dbb87c5914df4c6ffcef9687f280c660cd47ce33ef , size : 22M , build_date : Sat, 04 Apr 2020 04:29:11 UTC    
linux-aws-sound-4.9.217-2.ph2.x86_64.rpm , sha256 : fe3b9232964efbdb37958973b3907d11c23d771e6a73d0f952227f4831c5d5d7 , size : 265K , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-esx-4.9.217-2.ph2.x86_64.rpm , sha256 : 81d06888037d9c08e458d80ba6fe0b6fdad289a4262660cfd9ebdfc9038f7445 , size : 8.9M , build_date : Sat, 04 Apr 2020 04:29:26 UTC    
linux-aws-docs-4.9.217-2.ph2.x86_64.rpm , sha256 : 2c4f5b11571876443a7df44fda07219651b79b5eef98ae72cfe66e8e431d2e3e , size : 7.3M , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-aws-oprofile-4.9.217-2.ph2.x86_64.rpm , sha256 : 7ae7e5f06a6bb507fe2f48cba98c9bb018db17741d11041fa6783ce462efea5b , size : 37K , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-secure-devel-4.9.217-2.ph2.x86_64.rpm , sha256 : 1a368dd96edd21d772de01248f92d68ade52e06f08b162a2fc26398efdb6c6ae , size : 11M , build_date : Sat, 04 Apr 2020 03:26:49 UTC    
linux-devel-4.9.217-2.ph2.x86_64.rpm , sha256 : 8c70fa245bbc280af5421434bcca00483ace513a9789457bde8a87f67a63112b , size : 11M , build_date : Sat, 04 Apr 2020 03:30:30 UTC    
linux-esx-devel-4.9.217-2.ph2.x86_64.rpm , sha256 : 2c2b74fb14b54e31ed7c0198e29b9c34eabe81035c7849cbfe59fc7520aec491 , size : 11M , build_date : Sat, 04 Apr 2020 03:24:32 UTC    
linux-sound-4.9.217-2.ph2.x86_64.rpm , sha256 : 2d041cbc8184ac8640264f8edf6c018902cdcee6df76542b7bb6f93cced1b7f3 , size : 270K , build_date : Sat, 04 Apr 2020 03:30:30 UTC    
linux-oprofile-4.9.217-2.ph2.x86_64.rpm , sha256 : 000f3ea5df8af8c2f8e17d49ba085d9b940c89b85e0db1380192d2eccf889d0a , size : 49K , build_date : Sat, 04 Apr 2020 03:30:30 UTC    
linux-esx-docs-4.9.217-2.ph2.x86_64.rpm , sha256 : f6f2e2039f50f029823e733ca19f757c4668a9b67f08dc4c3c9730b40cbfa19b , size : 7.3M , build_date : Sat, 04 Apr 2020 03:24:32 UTC    
linux-drivers-gpu-4.9.217-2.ph2.x86_64.rpm , sha256 : 631fe90b9e5346681d2ebd4f0b5fc9f13e6b8d021f61971ff097116280230e67 , size : 1.5M , build_date : Sat, 04 Apr 2020 03:30:30 UTC    
linux-aws-debuginfo-4.9.217-2.ph2.x86_64.rpm , sha256 : c316e4a9fa7f75b5f758d755a32847c55e7226bcebb45c8bac89c032e4fb7cc0 , size : 461M , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-secure-docs-4.9.217-2.ph2.x86_64.rpm , sha256 : 625bafac49b9c460a0cd96b94730a41c5715f404ef1ea2bf33eb2ef4952005e8 , size : 7.3M , build_date : Sat, 04 Apr 2020 03:26:49 UTC    
linux-tools-4.9.217-2.ph2.x86_64.rpm , sha256 : 12e415799bc26bd2c19d96ddeab8edbd02780aa39a9ba064de4d470a10d678b0 , size : 8.3M , build_date : Sat, 04 Apr 2020 03:30:30 UTC    
linux-aws-4.9.217-2.ph2.x86_64.rpm , sha256 : 6195cde4977534d5fc394d0dd083a8cf52955f9586a4318a70c1cc3884d78de2 , size : 17M , build_date : Sat, 04 Apr 2020 03:29:37 UTC    
linux-esx-debuginfo-4.9.217-2.ph2.x86_64.rpm , sha256 : 8aeba001c3a2f7fe67d2804b7ed342fbdddf8076d8e22bed63e6a9b22f2dd153 , size : 205M , build_date : Sat, 04 Apr 2020 03:24:32 UTC    
linux-docs-4.9.217-2.ph2.x86_64.rpm , sha256 : 90ceeb875a14c82c2bdee462446857d9c12df3a37fc8f110d5227d511e722cc4 , size : 7.3M , build_date : Sat, 04 Apr 2020 03:30:30 UTC    
linux-secure-debuginfo-4.9.217-2.ph2.x86_64.rpm , sha256 : e282700fa8d5e462ac00b0e8db37abf8a50b5bd2647ed3c7a80f300a791bf267 , size : 180M , build_date : Sat, 04 Apr 2020 03:26:49 UTC    
linux-debuginfo-4.9.217-2.ph2.x86_64.rpm , sha256 : 78a528e5df6219c8ce3d428a7ec7cd24f539d8bde562d88c55bc37e5ce918fce , size : 476M , build_date : Sat, 04 Apr 2020 03:30:30 UTC    
libxml2-debuginfo-2.9.10-2.ph2.x86_64.rpm , sha256 : c7d635e244d9acc25eecdf8bd2f4fbee0abd81adea0d7413fb832b41293562d7 , size : 2.9M , build_date : Sat, 04 Apr 2020 02:54:30 UTC    
libxml2-python-2.9.10-2.ph2.x86_64.rpm , sha256 : 31f84d7c9473839c89e32589bb5122879e3c20f315cc99fa49dcee64b50cbbf1 , size : 188K , build_date : Sat, 04 Apr 2020 02:54:30 UTC    
libxml2-devel-2.9.10-2.ph2.x86_64.rpm , sha256 : 0ddc05fd3b379b1f1d7db5057274b093ff1e03e7cc94149c6f11f7c4afcb1fa1 , size : 95K , build_date : Sat, 04 Apr 2020 02:54:30 UTC    
libxml2-2.9.10-2.ph2.x86_64.rpm , sha256 : c1cbb9dd00d37045fef29d8dbcd505f548cc829b401e99642f02051a115b62e0 , size : 1.6M , build_date : Sat, 04 Apr 2020 02:54:30 UTC    
python3-libxml2-2.9.10-2.ph2.x86_64.rpm , sha256 : b073f88a3390f5ff3ea499c6fa24ac0d617e4196f3186f3eb6d70fbb53cafdfe , size : 188K , build_date : Sat, 04 Apr 2020 02:54:30 UTC    
