# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2019-1.0-0239    
Type : Security   
Severity : {'Important', 'Low', 'Moderate'}    
Issued on : 2019-06-17   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'krb5', 'elfutils', 'binutils', 'nss', 'mesos'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
mesos - ['[CVE-2019-0204](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-0204)']    
### Moderate    
elfutils - ['[CVE-2019-7149](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7149)', '[CVE-2019-7148](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7148)']   
### Low   
krb5 - ['[CVE-2018-20217](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-20217)', '[CVE-2018-5729](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5729)']   
binutils - ['[CVE-2018-17358](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-17358)', '[CVE-2018-17360](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-17360)', '[CVE-2019-9074](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-9074)']   
nss - ['[CVE-2018-12404](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-12404)']   
elfutils - ['[CVE-2019-7150](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-7150)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
krb5-1.17-1.ph1.x86_64.rpm , sha256 : 1d25520aca9587f76439887fba53f630a29d74046695f936c84566ee3db32e97 , size : 1.7M , build_date : Sat, 15 Jun 2019 04:14:22 UTC    
krb5-debuginfo-1.17-1.ph1.x86_64.rpm , sha256 : c036da54fc2a6590bddb9835e716c466f14d8e38fbc08202598e11b9957ecc9e , size : 4.8M , build_date : Sat, 15 Jun 2019 04:14:22 UTC    
elfutils-devel-static-0.176-1.ph1.x86_64.rpm , sha256 : 75054600c9d80900716a620e45276d471b0b8593900b3608f76fa0b289bebd5e , size : 224K , build_date : Sat, 15 Jun 2019 04:03:59 UTC    
elfutils-libelf-devel-static-0.176-1.ph1.x86_64.rpm , sha256 : 749be879feff81bd90049f7975e8f5d752796e406dc6f48eada67629cab2f63e , size : 89K , build_date : Sat, 15 Jun 2019 04:03:59 UTC    
elfutils-libelf-devel-0.176-1.ph1.x86_64.rpm , sha256 : 188b1698a29387ecdc8c20c5250c5bd891d48942ac4ff538a55872bf4033b0cd , size : 39K , build_date : Sat, 15 Jun 2019 04:03:59 UTC    
elfutils-debuginfo-0.176-1.ph1.x86_64.rpm , sha256 : 1743bd0588e0e37aab665b4d5fe88b50c35a5320cbba227897345d3505ae7a05 , size : 3.0M , build_date : Sat, 15 Jun 2019 04:03:59 UTC    
elfutils-libelf-0.176-1.ph1.x86_64.rpm , sha256 : fdddd690674e2e1c40895a77cec28eac055023f5b262579ac0188ce836924f36 , size : 305K , build_date : Sat, 15 Jun 2019 04:03:59 UTC    
elfutils-0.176-1.ph1.x86_64.rpm , sha256 : 4c6b17ab7d9cae052d7a9b811346c512d37a51ea50c7d83a3f0b67d8b9d9a231 , size : 716K , build_date : Sat, 15 Jun 2019 04:03:59 UTC    
elfutils-devel-0.176-1.ph1.x86_64.rpm , sha256 : 6407b672e7e47dbafa0d816e5efb952c37c183835635ac113b13301adc5a75c5 , size : 98K , build_date : Sat, 15 Jun 2019 04:03:59 UTC    
binutils-devel-2.31-7.ph1.x86_64.rpm , sha256 : 91086892c23e53d12a803b7e775ec51642bece1d21ae7718f297df73e340f459 , size : 755K , build_date : Sat, 15 Jun 2019 04:01:59 UTC    
binutils-2.31-7.ph1.x86_64.rpm , sha256 : bcb02cfc726cb5da559136c9f19d0c10195b46dfd62594674b4bb8fabf431bda , size : 8.2M , build_date : Sat, 15 Jun 2019 04:01:59 UTC    
binutils-debuginfo-2.31-7.ph1.x86_64.rpm , sha256 : 08825a709afdb30bb5aa8af55be285016d58d430863c1bd207f261d2a6570791 , size : 44M , build_date : Sat, 15 Jun 2019 04:01:59 UTC    
nss-debuginfo-3.44-1.ph1.x86_64.rpm , sha256 : 1977a193d5329bc0c93306be17af2044c39eadd29007c7be807aebfda1103f7e , size : 210K , build_date : Sat, 15 Jun 2019 04:11:40 UTC    
nss-3.44-1.ph1.x86_64.rpm , sha256 : 847172a548a0dcc2bc013184ca5a89a96225371746eae0d6463a9e49c615f27d , size : 1.8M , build_date : Sat, 15 Jun 2019 04:11:40 UTC    
nss-devel-3.44-1.ph1.x86_64.rpm , sha256 : 8c75813fcda2a77aa343818820e16bd013c09ba937a110ad6b5cb127cf2c45ab , size : 496K , build_date : Sat, 15 Jun 2019 04:11:40 UTC    
mesos-debuginfo-1.5.3-1.ph1.x86_64.rpm , sha256 : 06d653b8abc70639e2eeb5b9c939e337b75856492af0aaca914ebce867c19cd5 , size : 470M , build_date : Sat, 15 Jun 2019 06:31:10 UTC    
mesos-python-1.5.3-1.ph1.x86_64.rpm , sha256 : 9fd2f87c9e457f99f8524a9c916f7e6c262e69770121b218d63740d15750dc74 , size : 16M , build_date : Sat, 15 Jun 2019 06:31:10 UTC    
mesos-devel-1.5.3-1.ph1.x86_64.rpm , sha256 : eacf45e5caaa3ea1b6ff8ab958e77c0e17fd9b7be4ac9724ac334982f9d72008 , size : 1.3M , build_date : Sat, 15 Jun 2019 06:31:10 UTC    
mesos-1.5.3-1.ph1.x86_64.rpm , sha256 : 6e7eb18a059a5e462a9e6440550d8f337f059071b94f9f05974cc7c78c97ff14 , size : 16M , build_date : Sat, 15 Jun 2019 06:31:10 UTC    

