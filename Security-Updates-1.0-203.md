# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0203    
Type : Security   
Severity : {'Important', 'Critical', 'Low', 'Moderate'}    
Issued on : 2019-01-18   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'binutils', 'httpd', 'strongswan', 'net-snmp', 'python2', 'systemd', 'curl'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
systemd - ['[CVE-2018-15686](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-15686)']    
curl - ['[CVE-2018-16842](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16842)', '[CVE-2018-16840](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16840)']    
### Important    
python2 - ['[CVE-2018-14647](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-14647)']    
httpd - ['[CVE-2018-11763](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-11763)']    
strongswan - ['[CVE-2018-16151](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16151)', '[CVE-2018-16152](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-16152)']    
### Moderate    
binutils - ['[CVE-2018-17794](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-17794)']   
net-snmp - ['[CVE-2018-18065](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18065)']   
### Low   
binutils - ['[CVE-2018-18607](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18607)', '[CVE-2018-18484](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18484)', '[CVE-2018-18605](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18605)', '[CVE-2018-18606](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-18606)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
binutils-2.31-2.ph1.x86_64.rpm , sha256 : ebe96f870f6463461ef9d3abb9cfdab6d77b1e1661c249e66e82c3b7b7c1f490 , size : 8.2M , build_date : Thu, 17 Jan 2019 13:26:12 UTC    
binutils-devel-2.31-2.ph1.x86_64.rpm , sha256 : 5c98fe766cd246d751b5a0ff93c2cbdca1b720b89ba9dbbe7068b316664a3693 , size : 754K , build_date : Thu, 17 Jan 2019 13:26:12 UTC    
binutils-debuginfo-2.31-2.ph1.x86_64.rpm , sha256 : db46c41847c86ffa38e92ec6daa964c08518db449b6481c2393ce9ea368e76a5 , size : 44M , build_date : Thu, 17 Jan 2019 13:26:12 UTC    
httpd-tools-2.4.37-1.ph1.x86_64.rpm , sha256 : 87f2d699a982040289401b268b1e587a0d19645f35be532c58f26947585637e4 , size : 18K , build_date : Thu, 17 Jan 2019 13:48:48 UTC    
httpd-2.4.37-1.ph1.x86_64.rpm , sha256 : 84a603331c842d81af6bcbff7eb7e3697ba8ecaaa0a117d5df297c80d7856a29 , size : 1.9M , build_date : Thu, 17 Jan 2019 13:48:48 UTC    
httpd-docs-2.4.37-1.ph1.x86_64.rpm , sha256 : 5fe1c01d40c4bf55743aac2c7e6afda3e3c0db3580b2d8d1be323bf550c2a68a , size : 5.3M , build_date : Thu, 17 Jan 2019 13:48:48 UTC    
httpd-debuginfo-2.4.37-1.ph1.x86_64.rpm , sha256 : b656bae39fd72e959f40949217a912755dfbe36c41a14a2c4ab4a91b6c140a96 , size : 4.9M , build_date : Thu, 17 Jan 2019 13:48:48 UTC    
httpd-devel-2.4.37-1.ph1.x86_64.rpm , sha256 : e35d7cdf6425c6e39aa62e00b8483a57b5ed4233962f2dbeba172a34640a3b9f , size : 190K , build_date : Thu, 17 Jan 2019 13:48:48 UTC    
strongswan-5.5.2-4.ph1.x86_64.rpm , sha256 : 9c314d3ceefb4739c307e0e6a73474e5eaea2effa571150c56e65ac0e94d54f6 , size : 1.1M , build_date : Thu, 17 Jan 2019 13:38:15 UTC    
strongswan-debuginfo-5.5.2-4.ph1.x86_64.rpm , sha256 : 17f53c98aa821cd1453774370874534d0cdce916e3adba4c125dc53b5f90550d , size : 7.2M , build_date : Thu, 17 Jan 2019 13:38:15 UTC    
net-snmp-debuginfo-5.7.3-7.ph1.x86_64.rpm , sha256 : 8f505045b8c968dd988ca1dbab8477da4daa8c6b5766e80594627c7598daaaa8 , size : 4.3M , build_date : Thu, 17 Jan 2019 13:52:19 UTC    
net-snmp-devel-5.7.3-7.ph1.x86_64.rpm , sha256 : 84659d663fbd4d9607194df2f86af77b8f47d466aea8f6fdd9ee89ef2b03ade1 , size : 2.3M , build_date : Thu, 17 Jan 2019 13:52:19 UTC    
net-snmp-5.7.3-7.ph1.x86_64.rpm , sha256 : 0c0eb97701bb60ed05e96d9f054aef7ccfe6f5bc35bb214fdc9251396b162c53 , size : 2.6M , build_date : Thu, 17 Jan 2019 13:52:19 UTC    
python2-tools-2.7.15-3.ph1.x86_64.rpm , sha256 : 5632ef30188e571952c7bf0cde787d082c35968cdd9b49e07d9c49ed9c0b8054 , size : 15K , build_date : Thu, 17 Jan 2019 13:31:24 UTC    
python2-devel-2.7.15-3.ph1.x86_64.rpm , sha256 : 62b455e1a1b495b1ca5781a904de69acbb560f58a2e1beb3111ea28e22ab1e2d , size : 1.1M , build_date : Thu, 17 Jan 2019 13:31:24 UTC    
python2-debuginfo-2.7.15-3.ph1.x86_64.rpm , sha256 : bfa9c458e08ebee45ecad2bf2075898cffaa9cff8edc139db1b2890a86281e7a , size : 5.4M , build_date : Thu, 17 Jan 2019 13:31:24 UTC    
python2-2.7.15-3.ph1.x86_64.rpm , sha256 : aa5e869957324a0ce266a3873c8df56cf3e8ea272376fb48e31eb5c1428938a4 , size : 772K , build_date : Thu, 17 Jan 2019 13:31:24 UTC    
python2-libs-2.7.15-3.ph1.x86_64.rpm , sha256 : 73d34418ddd5a16601400f67e6803a3a11ce87825678f9e59da01b9cba860a64 , size : 5.6M , build_date : Thu, 17 Jan 2019 13:31:24 UTC    
systemd-debuginfo-228-49.ph1.x86_64.rpm , sha256 : e506f4a93acbdf3dfbc6010ba06f268cb955529c2e115460f8f2d8d120ee812f , size : 67M , build_date : Thu, 17 Jan 2019 13:39:01 UTC    
systemd-228-49.ph1.x86_64.rpm , sha256 : 2e6c4de516881530450e3f373a78a77a924e6cf55e557fca32028b0ce548f1cd , size : 13M , build_date : Thu, 17 Jan 2019 13:39:01 UTC    
curl-7.59.0-4.ph1.x86_64.rpm , sha256 : 52cb8253d45b722e2486a12ae0d0cdeb7d57afb56be42d1f1d8dc31fe4e5470e , size : 1.1M , build_date : Thu, 17 Jan 2019 13:35:13 UTC    
curl-debuginfo-7.59.0-4.ph1.x86_64.rpm , sha256 : 511802f0c8a19c2deb94fbdc9d34e53cca0543bb68cd27d4843b88078200e04c , size : 35K , build_date : Thu, 17 Jan 2019 13:35:13 UTC    
