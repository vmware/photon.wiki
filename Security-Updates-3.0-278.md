# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0278    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-08-01   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-esx', 'linux', 'linux-secure', 'linux-rt', 'linux-aws'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-esx - ['[CVE-2021-35039](https://nvd.nist.gov/vuln/detail/CVE-2021-35039)']    
linux - ['[CVE-2021-35039](https://nvd.nist.gov/vuln/detail/CVE-2021-35039)']    
linux-secure - ['[CVE-2021-35039](https://nvd.nist.gov/vuln/detail/CVE-2021-35039)']    
linux-rt - ['[CVE-2021-35039](https://nvd.nist.gov/vuln/detail/CVE-2021-35039)']    
linux-aws - ['[CVE-2021-35039](https://nvd.nist.gov/vuln/detail/CVE-2021-35039)']    
### Moderate    
linux-esx - ['[CVE-2021-34693](https://nvd.nist.gov/vuln/detail/CVE-2021-34693)', '[CVE-2020-36311](https://nvd.nist.gov/vuln/detail/CVE-2020-36311)']   
linux - ['[CVE-2021-34693](https://nvd.nist.gov/vuln/detail/CVE-2021-34693)', '[CVE-2020-36311](https://nvd.nist.gov/vuln/detail/CVE-2020-36311)']   
linux-secure - ['[CVE-2021-34693](https://nvd.nist.gov/vuln/detail/CVE-2021-34693)', '[CVE-2020-36311](https://nvd.nist.gov/vuln/detail/CVE-2020-36311)']   
linux-rt - ['[CVE-2021-34693](https://nvd.nist.gov/vuln/detail/CVE-2021-34693)', '[CVE-2020-36311](https://nvd.nist.gov/vuln/detail/CVE-2020-36311)']   
linux-aws - ['[CVE-2021-34693](https://nvd.nist.gov/vuln/detail/CVE-2021-34693)', '[CVE-2020-36311](https://nvd.nist.gov/vuln/detail/CVE-2020-36311)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux', 'linux-secure', 'linux-rt', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.19.198-1.ph3.noarch.rpm , sha256 : 56ecd25edfedfa6258a514f1524281f2b208670201d2550e16001845376f26f6 , size : 1.4M , build_date : Sat, 31 Jul 2021 16:02:01 PDT    
linux-4.19.198-1.ph3.x86_64.rpm , sha256 : 991fe20130ce5fa53c89c9755e70dc7873b4088241b6b8bb55a26864458960e0 , size : 22M , build_date : Sat, 31 Jul 2021 17:38:42 PDT    
linux-aws-4.19.198-1.ph3.x86_64.rpm , sha256 : 2e7e6431bbf366046ac9f6b4ed1ee2e797d576661a41d8f34996a90dbe49049a , size : 17M , build_date : Sat, 31 Jul 2021 16:40:11 PDT    
linux-aws-devel-4.19.198-1.ph3.x86_64.rpm , sha256 : a0b40f4bb925dad86f7dfb9c8364c38caa6c0827495784f9ad65902669dc772b , size : 17M , build_date : Sat, 31 Jul 2021 16:40:11 PDT    
linux-aws-docs-4.19.198-1.ph3.x86_64.rpm , sha256 : 8d7f18a6f9d6c1618b2a3a09d7363dda6ebcbee1821012807f61e9e286a9c9f1 , size : 8.2M , build_date : Sat, 31 Jul 2021 16:40:11 PDT    
linux-aws-drivers-gpu-4.19.198-1.ph3.x86_64.rpm , sha256 : 2d253c2d6cdd8ff4aff08553f03bb70130f2582ca64424ef80f7e961535d0d57 , size : 1.5M , build_date : Sat, 31 Jul 2021 16:40:11 PDT    
linux-aws-hmacgen-4.19.198-1.ph3.x86_64.rpm , sha256 : 1b1350d99d30af118b4c74ed8c35f255b511401b4edf93cd45ae60eff4ecce9f , size : 23K , build_date : Sat, 31 Jul 2021 16:40:11 PDT    
linux-aws-oprofile-4.19.198-1.ph3.x86_64.rpm , sha256 : 35991ae77c657dac7aa9382488fcf6bb85b6d40e9c275c262d2ce485256a75e4 , size : 38K , build_date : Sat, 31 Jul 2021 16:40:11 PDT    
linux-aws-sound-4.19.198-1.ph3.x86_64.rpm , sha256 : a02a191716d4bb8d59ecd82fe563618d75e6b6f240485eaa2f1943a4aad9e993 , size : 245K , build_date : Sat, 31 Jul 2021 16:40:11 PDT    
linux-devel-4.19.198-1.ph3.x86_64.rpm , sha256 : dc6c9421900571d39091d8a0f580eec65409d14b5ec41e53c5f5cdd0fe6eb0e3 , size : 13M , build_date : Sat, 31 Jul 2021 16:44:13 PDT    
linux-docs-4.19.198-1.ph3.x86_64.rpm , sha256 : 73cd4e70c3f31d180d6c55360893bdf184feb497341630b9d85714c92d3f5bbe , size : 8.3M , build_date : Sat, 31 Jul 2021 16:44:13 PDT    
linux-drivers-gpu-4.19.198-1.ph3.x86_64.rpm , sha256 : 62147f11c27f19fa26505f0240a0e28d15c4cd5bda96b8b92ecb30d3b9127bd4 , size : 1.5M , build_date : Sat, 31 Jul 2021 16:44:13 PDT    
linux-drivers-intel-sgx-4.19.198-1.ph3.x86_64.rpm , sha256 : e5c75c12a202564346cce4400c8679a17b364ba88020f84b4daa1c04d4d550ff , size : 51K , build_date : Sat, 31 Jul 2021 16:44:13 PDT    
linux-drivers-sound-4.19.198-1.ph3.x86_64.rpm , sha256 : b69f005d6383fe4a0b5e67d53816269551c818f8d252f6f41002e7719e756a22 , size : 543K , build_date : Sat, 31 Jul 2021 16:44:13 PDT    
linux-esx-4.19.198-1.ph3.x86_64.rpm , sha256 : 3bf683e62e85776076a445ca8699129f05d280f327a622a65f45707c3995171d , size : 11M , build_date : Sat, 31 Jul 2021 17:38:13 PDT    
linux-esx-devel-4.19.198-1.ph3.x86_64.rpm , sha256 : e6c1f55d8e1b5cf7e0df9d4130d1687cf32718ef0d17af12060a6f277ead6489 , size : 12M , build_date : Sat, 31 Jul 2021 16:37:06 PDT    
linux-esx-docs-4.19.198-1.ph3.x86_64.rpm , sha256 : 7d6a90b9e3027c9f857c2a614d91c41c0940b14dab481ae0bee291be25e0230d , size : 8.3M , build_date : Sat, 31 Jul 2021 16:37:06 PDT    
linux-esx-hmacgen-4.19.198-1.ph3.x86_64.rpm , sha256 : 58c470c27909b12d85bc15295de616eeea204811c60dd8e3bcfcbecbe4cec884 , size : 40K , build_date : Sat, 31 Jul 2021 16:37:06 PDT    
linux-hmacgen-4.19.198-1.ph3.x86_64.rpm , sha256 : 882dbf68bb180cb2c3117665f46538685c6066e9e40a709dbe6c07e75467f261 , size : 42K , build_date : Sat, 31 Jul 2021 16:44:13 PDT    
linux-oprofile-4.19.198-1.ph3.x86_64.rpm , sha256 : a2a072498fa0a4277aa7a3fe3e2bd6e19128754f1b1a5f17e6c0ebe983e01e85 , size : 56K , build_date : Sat, 31 Jul 2021 16:44:13 PDT    
linux-python3-perf-4.19.198-1.ph3.x86_64.rpm , sha256 : e7af16462b195589af3e02e32cdbea854f8ce3569f4efaa5666573d27874a10c , size : 163K , build_date : Sat, 31 Jul 2021 16:44:13 PDT    
linux-rt-4.19.198-1.ph3.x86_64.rpm , sha256 : 1a902e6734fd318a9be04ff8c81f2725cd35ae7cf662e07b1e8a1c1d508bae22 , size : 22M , build_date : Sat, 31 Jul 2021 17:38:46 PDT    
linux-rt-devel-4.19.198-1.ph3.x86_64.rpm , sha256 : 832a8fdf9f14e632c9b2e63a57077db3410e7ce0056b23d7ae7de1051d09fdac , size : 13M , build_date : Sat, 31 Jul 2021 16:39:50 PDT    
linux-rt-docs-4.19.198-1.ph3.x86_64.rpm , sha256 : 264e2d27c082ce07339949d690fdd1c05000a1f4e0bf68a1af612b18965d19e5 , size : 8.2M , build_date : Sat, 31 Jul 2021 16:39:50 PDT    
linux-secure-4.19.198-1.ph3.x86_64.rpm , sha256 : df8d19aa43b83cd6ccd963ff163fea5da51e0d76218e40dc032d7f55f6389af8 , size : 24M , build_date : Sat, 31 Jul 2021 17:38:24 PDT    
linux-secure-devel-4.19.198-1.ph3.x86_64.rpm , sha256 : 4de335d35be1c5e1ed4fcac24fe59c86fa4879f5db0febf2900013708c6f4937 , size : 13M , build_date : Sat, 31 Jul 2021 16:39:02 PDT    
linux-secure-docs-4.19.198-1.ph3.x86_64.rpm , sha256 : 994a2b2a609e584c7e0cd5af51220206ac344a2434827a311cff2c634529b1ac , size : 8.2M , build_date : Sat, 31 Jul 2021 16:39:02 PDT    
linux-secure-hmacgen-4.19.198-1.ph3.x86_64.rpm , sha256 : acadbf018e2966b8119bd67fcc539a7d12ddfe94ee2e5cdb64d779a86b9cb077 , size : 30K , build_date : Sat, 31 Jul 2021 16:39:02 PDT    
linux-secure-lkcm-4.19.198-1.ph3.x86_64.rpm , sha256 : dbd449c744b82985ff8850d8a0e768f6e7afd34c5a4feaccd53553c62febb14b , size : 31K , build_date : Sat, 31 Jul 2021 16:39:02 PDT    
linux-tools-4.19.198-1.ph3.x86_64.rpm , sha256 : 2717dae12ccf10f3b81d188dba03c830e951e98fbed099286d16d7c5195dda4b , size : 9.8M , build_date : Sat, 31 Jul 2021 16:44:13 PDT    
