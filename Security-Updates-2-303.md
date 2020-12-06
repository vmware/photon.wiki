# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-2.0-0303    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2020-12-03   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'glibc', 'linux-aws'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-aws - ['[CVE-2020-27815](https://nvd.nist.gov/vuln/detail/CVE-2020-27815)']    
### Moderate    
glibc - ['[CVE-2019-7309](https://nvd.nist.gov/vuln/detail/CVE-2019-7309)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
glibc-2.26-19.ph2.x86_64.rpm , sha256 : 73d6b71bccf522a0dd2236496c457d04a759017a3f70fb24ab9cb3744b498ea2 , size : 3.4M , build_date : Thu, 03 Dec 2020 02:54:04 UTC    
glibc-devel-2.26-19.ph2.x86_64.rpm , sha256 : bb757d68b0dc7c2bb7e9125c420a3a368058921a1315981b1ee445475fa73f31 , size : 3.0M , build_date : Thu, 03 Dec 2020 02:54:04 UTC    
glibc-i18n-2.26-19.ph2.x86_64.rpm , sha256 : 0758af6bfa72875d629b8e723617198529154cfafc2128fdf3f18f8e277ab7d5 , size : 3.4M , build_date : Thu, 03 Dec 2020 02:54:04 UTC    
glibc-iconv-2.26-19.ph2.x86_64.rpm , sha256 : a80bbb3a7909a9a9aff5c256fbf415e1f85740e7af393dd2ebaeae3d3aa49dd0 , size : 2.6M , build_date : Thu, 03 Dec 2020 02:54:04 UTC    
glibc-lang-2.26-19.ph2.x86_64.rpm , sha256 : 2e3df2e1bb73b9a873848594d2ce37091362698364bd90e38eb4fd52fef22c4c , size : 1.4M , build_date : Thu, 03 Dec 2020 02:54:04 UTC    
glibc-nscd-2.26-19.ph2.x86_64.rpm , sha256 : 1a2badd76ff02235cf16f91b50875f3ac2b5ed8c7bc7d5d0ddf46d3895c0c16e , size : 80K , build_date : Thu, 03 Dec 2020 02:54:04 UTC    
glibc-tools-2.26-19.ph2.x86_64.rpm , sha256 : d9dc1e5a89434650db28ffaf6e13450646b736c9fdc948b99d6010d0cc7db4d4 , size : 393K , build_date : Thu, 03 Dec 2020 02:54:04 UTC    
linux-aws-4.9.246-1.ph2.x86_64.rpm , sha256 : 8676fb4ccc52e31059c0d16875c8f46350319907292f076f999b534c2845772a , size : 17M , build_date : Thu, 03 Dec 2020 03:31:00 UTC    
linux-aws-devel-4.9.246-1.ph2.x86_64.rpm , sha256 : ca6ef1b6929891d1b59236f73bedba30704add539ee3f8957b66e73897e4ba67 , size : 11M , build_date : Thu, 03 Dec 2020 03:31:00 UTC    
linux-aws-docs-4.9.246-1.ph2.x86_64.rpm , sha256 : 8020da3e19e5531d61f10f87d5c668ca71fffed3b4d7c21b4670faa50e6c3853 , size : 7.3M , build_date : Thu, 03 Dec 2020 03:31:00 UTC    
linux-aws-drivers-gpu-4.9.246-1.ph2.x86_64.rpm , sha256 : 38e131fe6bac0377054c5a6b660c4a1544100efc2c1c38490b3b30bf1c3e3a60 , size : 1.5M , build_date : Thu, 03 Dec 2020 03:31:00 UTC    
linux-aws-oprofile-4.9.246-1.ph2.x86_64.rpm , sha256 : cc43e64de549e378468c8b1f4f3e72d2438efd3a3582120c9ef923bb7f735a1f , size : 40K , build_date : Thu, 03 Dec 2020 03:31:00 UTC    
linux-aws-sound-4.9.246-1.ph2.x86_64.rpm , sha256 : 3468da43a1e10f9a73e6c920d64fbe7fd8e2738aa41b31e520c09724a2ef8504 , size : 267K , build_date : Thu, 03 Dec 2020 03:31:00 UTC    
