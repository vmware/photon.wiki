# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-2.0-0332    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-03-27   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux', 'linux-esx', 'linux-aws', 'linux-secure', 'libtiff'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux - ['[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)', '[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', '[CVE-2021-28660](https://nvd.nist.gov/vuln/detail/CVE-2021-28660)']    
linux-esx - ['[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)', '[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', '[CVE-2021-28660](https://nvd.nist.gov/vuln/detail/CVE-2021-28660)']    
linux-aws - ['[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)', '[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', '[CVE-2021-28660](https://nvd.nist.gov/vuln/detail/CVE-2021-28660)']    
linux-secure - ['[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)', '[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', '[CVE-2021-28660](https://nvd.nist.gov/vuln/detail/CVE-2021-28660)']    
libtiff - ['[CVE-2020-35524](https://nvd.nist.gov/vuln/detail/CVE-2020-35524)', '[CVE-2020-35523](https://nvd.nist.gov/vuln/detail/CVE-2020-35523)']    
### Moderate    
linux-secure - ['[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)']   
linux - ['[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)']   
linux-esx - ['[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)']   
linux-aws - ['[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.9.263-1.ph2.noarch.rpm , sha256 : 7c2b4468a14239d028070a3a5a39abe5f0131855c7f5750dcd943df7516c7627 , size : 1.2M , build_date : Sat, 27 Mar 2021 02:48:46 UTC    
libtiff-4.1.0-2.ph2.x86_64.rpm , sha256 : b64434a19be054b730648ee904e58e66b1442ec5bcc94719b8e92d0b03f929a6 , size : 460K , build_date : Sat, 27 Mar 2021 03:00:21 UTC    
libtiff-devel-4.1.0-2.ph2.x86_64.rpm , sha256 : 8e6816b5d1a15faea6266409edeccbc0121e419aafacc1074c8261dee32adbce , size : 567K , build_date : Sat, 27 Mar 2021 03:00:21 UTC    
linux-4.9.263-1.ph2.x86_64.rpm , sha256 : 6f9285ad00053454038ca102e70253ed27d564c4d071b6a64d506b6cf4869404 , size : 20M , build_date : Sat, 27 Mar 2021 04:33:48 UTC    
linux-aws-4.9.263-1.ph2.x86_64.rpm , sha256 : 03099c21f41589e8fbb27fcd35f84bedb2e94230e73629bd21b0d0a7d2a91f50 , size : 17M , build_date : Sat, 27 Mar 2021 03:29:04 UTC    
linux-aws-devel-4.9.263-1.ph2.x86_64.rpm , sha256 : a28445ee501a82c83b2a550a25d986164234df48dc08b39a79efe42a4657e4d8 , size : 11M , build_date : Sat, 27 Mar 2021 03:29:04 UTC    
linux-aws-docs-4.9.263-1.ph2.x86_64.rpm , sha256 : be1f4b90758af49ea35a6ff2954fcf0ecb72d8ade2cda679354fc7ad509eb2e7 , size : 7.3M , build_date : Sat, 27 Mar 2021 03:29:04 UTC    
linux-aws-drivers-gpu-4.9.263-1.ph2.x86_64.rpm , sha256 : 35bfe11874cab63acc8febcda717e46074a6b6b7aa23fbc0fdd4d041da596335 , size : 1.5M , build_date : Sat, 27 Mar 2021 03:29:04 UTC    
linux-aws-oprofile-4.9.263-1.ph2.x86_64.rpm , sha256 : 3072f325d92cb01f0fd62a55b6a459d42f95cdd6cbe95c640606fe40409b55e8 , size : 40K , build_date : Sat, 27 Mar 2021 03:29:04 UTC    
linux-aws-sound-4.9.263-1.ph2.x86_64.rpm , sha256 : 1600800efb8a0d22da0015990714050fe5ed058e02e254e5222f5fe45b0cb170 , size : 268K , build_date : Sat, 27 Mar 2021 03:29:04 UTC    
linux-devel-4.9.263-1.ph2.x86_64.rpm , sha256 : 77c0694bfc62eb4b4af752d1d854886f18d5bd7bf87e8e5230703a3bf6234ccb , size : 11M , build_date : Sat, 27 Mar 2021 03:30:55 UTC    
linux-docs-4.9.263-1.ph2.x86_64.rpm , sha256 : 160c77fb84fa0d330e155da0b16241b414b9d5b70c18527a8414871286f0e3de , size : 7.3M , build_date : Sat, 27 Mar 2021 03:30:55 UTC    
linux-drivers-gpu-4.9.263-1.ph2.x86_64.rpm , sha256 : 6714d4359119b70c54a3c010b299f3a579e44442fc4ea5fdc1abae829cffd0f3 , size : 1.5M , build_date : Sat, 27 Mar 2021 03:30:55 UTC    
linux-esx-4.9.263-1.ph2.x86_64.rpm , sha256 : 6f48215d9eb5e55466f9016c57a9c16ba6ac5143d3ce14b2b2b71e9b8679f647 , size : 8.9M , build_date : Sat, 27 Mar 2021 04:34:03 UTC    
linux-esx-devel-4.9.263-1.ph2.x86_64.rpm , sha256 : ebe541cb176e01d29da7bef928f2912cbb718c0214a127f5e6d4eed9df21aa38 , size : 11M , build_date : Sat, 27 Mar 2021 03:24:38 UTC    
linux-esx-docs-4.9.263-1.ph2.x86_64.rpm , sha256 : 7c3a45b28dbaeaa8648286b7a9198741bcb3c31372acc554e41e86a3fbd6168b , size : 7.3M , build_date : Sat, 27 Mar 2021 03:24:38 UTC    
linux-oprofile-4.9.263-1.ph2.x86_64.rpm , sha256 : 6aced1153c9a83adbadc02f863fa912beb49644ca5c2606d815415d98ace0973 , size : 52K , build_date : Sat, 27 Mar 2021 03:30:55 UTC    
linux-secure-4.9.263-1.ph2.x86_64.rpm , sha256 : d374f59edbb283b7c5ff9b4130e400324cf686f62ad81a221536bdd83f2611bc , size : 22M , build_date : Sat, 27 Mar 2021 04:34:37 UTC    
linux-secure-devel-4.9.263-1.ph2.x86_64.rpm , sha256 : ef63cc3b35778cea354e6ba0d1d5e3cda572a11b416da97e0ccc493a3bbaeee1 , size : 11M , build_date : Sat, 27 Mar 2021 03:26:11 UTC    
linux-secure-docs-4.9.263-1.ph2.x86_64.rpm , sha256 : 8110973606f845ff737247aa7514fe12708d6b3e40d9ed1bcf3e132f56d4dbbf , size : 7.3M , build_date : Sat, 27 Mar 2021 03:26:11 UTC    
linux-secure-lkcm-4.9.263-1.ph2.x86_64.rpm , sha256 : 52b9f324fb1a3407098b8038778ad047ad7f3c0fc1675edb0b11eba0e217b502 , size : 30K , build_date : Sat, 27 Mar 2021 03:26:11 UTC    
linux-sound-4.9.263-1.ph2.x86_64.rpm , sha256 : b8ab61ce37b30971243328f07f470a498a369c1c18f40ae06d88066a15670d88 , size : 274K , build_date : Sat, 27 Mar 2021 03:30:55 UTC    
linux-tools-4.9.263-1.ph2.x86_64.rpm , sha256 : 0c4a0715d5ca2d35622a458ff75747802cbb5a12683b9e1a4a218761030575af , size : 8.3M , build_date : Sat, 27 Mar 2021 03:30:55 UTC    
