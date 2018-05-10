# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-2.0-0037-(a)    
Type : Security   
Severity : {'Important'}    
Issued on : 2018-04-23   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux-aws','linux-esx', 'linux-secure', 'linux'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-aws - ['[CVE-2018-8822](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8822)','[CVE-2018-8897](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8897)','[CVE-2017-18218](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18218)']    
linux-esx - ['[CVE-2018-8822](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8822)', '[CVE-2018-8897](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8897)', '[CVE-2017-18218](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18218)']    
linux-secure - ['[CVE-2018-8822](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8822)', '[CVE-2018-8897](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8897)', '[CVE-2017-18218](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18218)']    
linux - ['[CVE-2018-8822](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8822)', '[CVE-2018-8897](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8897)', '[CVE-2017-18218](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-18218)']    

## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux-secure', 'linux',linux-aws] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-aws-devel-4.9.94-1.ph2.x86_64.rpm , sha256 : f32fa34d6907b78a263a30efb35729b3eb6167a0e10442ed64b154f1641a3e12 , size : 11M , date : 2018-04-24    
linux-aws-sound-4.9.94-1.ph2.x86_64.rpm , sha256 : cfe17458772db144e371fa76ca9d299fef48ab9677c2835029c64603ae60017d , size : 257K , date : 2018-04-24    
linux-aws-debuginfo-4.9.94-1.ph2.x86_64.rpm , sha256 : 9a240f2fb407e3af827665795d67a6c7ca7fbd6b6174b3b82d42841cda59eb7c , size : 465M , date : 2018-04-24    
linux-aws-docs-4.9.94-1.ph2.x86_64.rpm , sha256 : 29ea389aef37f4c510a865da5910e8a739a8bc12ed6f923b232b2e80c0618075 , size : 7.3M , date : 2018-04-24    
linux-aws-oprofile-4.9.94-1.ph2.x86_64.rpm , sha256 : c56a47bdbf388b5882b03c4694a8335143d5752535d5e1349f00183efe16a7c0 , size : 31K , date : 2018-04-24    
linux-aws-drivers-gpu-4.9.94-1.ph2.x86_64.rpm , sha256 : f83295a818d3a77b86c490ed9fabf959c546239b3c02e9a0d2b81686333af5e8 , size : 1.5M , date : 2018-04-24    
linux-aws-4.9.94-1.ph2.x86_64.rpm , sha256 : e47fbdd40850eccd34b09a165d7c1d5c2a4b8c83d9f13244b772d79fe8ba9a82 , size : 17M , date : 2018-04-24    
linux-aws-tools-4.9.94-1.ph2.x86_64.rpm , sha256 : dfad7163fe9babdc7265c7c95359452c741ec1a02725e2fdd9650a973781d809 , size : 8.2M , date : 2018-04-24    
linux-esx-4.9.94-1.ph2.x86_64.rpm , sha256 : 002601c143e67d4463640609a04252de28402ac23e5b584bcaa4e6e0bb01f4e1 , size : 7.8M , date : 2018-04-24    
linux-esx-debuginfo-4.9.94-1.ph2.x86_64.rpm , sha256 : 19f32b3f25d626eea554d910da4275be5221885526c3c9037157d1efd0b095a7 , size : 203M , date : 2018-04-24    
linux-esx-docs-4.9.94-1.ph2.x86_64.rpm , sha256 : 24b0acd7cc0ad2db6a31461a7c1c5d0edf74902415af9ef727f88e66dcade9bd , size : 7.3M , date : 2018-04-24    
linux-esx-devel-4.9.94-1.ph2.x86_64.rpm , sha256 : 9ed0c1912e0b78d2944d52a3427e078d4ec5eaca4d2ef9bf3a8163e143326f93 , size : 11M , date : 2018-04-24    
linux-secure-docs-4.9.94-1.ph2.x86_64.rpm , sha256 : 316ace77dfcdbd99879e027a6454c05c3d11ef44225890a0fd8c45df0c0735ab , size : 7.3M , date : 2018-04-24    
linux-secure-4.9.94-1.ph2.x86_64.rpm , sha256 : d9bd7c2cbe4f3bbc28972bdc451d19ca4d9a17f8509bc7db1b44f4fd5810f26e , size : 21M , date : 2018-04-24    
linux-secure-devel-4.9.94-1.ph2.x86_64.rpm , sha256 : 75821cd5ddb4a3d56ac993271edcffcface993e99d5584e4c7ec275e57859d3d , size : 11M , date : 2018-04-24    
linux-secure-lkcm-4.9.94-1.ph2.x86_64.rpm , sha256 : 91bbd77a16c492c1cfa755730751fed788cc30b4638a38fd75c361c0009550df , size : 21K , date : 2018-04-24    
linux-secure-debuginfo-4.9.94-1.ph2.x86_64.rpm , sha256 : 0e2ff9dbcabcd7d670c269866e788b67c8879bdbd0a3f5b1e5e2a1017c1cb42b , size : 179M , date : 2018-04-24    
linux-api-headers-4.9.94-1.ph2.noarch.rpm , sha256 : ca5252661425cff81238356b9faf69f7325b4198323209a9118520ff043446e9 , size : 1.2M , date : 2018-04-24    
linux-aws-devel-4.9.94-1.ph2.x86_64.rpm , sha256 : f32fa34d6907b78a263a30efb35729b3eb6167a0e10442ed64b154f1641a3e12 , size : 11M , date : 2018-04-24    
linux-secure-docs-4.9.94-1.ph2.x86_64.rpm , sha256 : 316ace77dfcdbd99879e027a6454c05c3d11ef44225890a0fd8c45df0c0735ab , size : 7.3M , date : 2018-04-24    
linux-aws-sound-4.9.94-1.ph2.x86_64.rpm , sha256 : cfe17458772db144e371fa76ca9d299fef48ab9677c2835029c64603ae60017d , size : 257K , date : 2018-04-24    
linux-aws-debuginfo-4.9.94-1.ph2.x86_64.rpm , sha256 : 9a240f2fb407e3af827665795d67a6c7ca7fbd6b6174b3b82d42841cda59eb7c , size : 465M , date : 2018-04-24    
linux-docs-4.9.94-1.ph2.x86_64.rpm , sha256 : 0597ee8cdbdc943d82987dcf8770a6ec8752a32a8a3a30defc195c9d3005ed9b , size : 7.3M , date : 2018-04-24    
linux-aws-docs-4.9.94-1.ph2.x86_64.rpm , sha256 : 29ea389aef37f4c510a865da5910e8a739a8bc12ed6f923b232b2e80c0618075 , size : 7.3M , date : 2018-04-24    
linux-sound-4.9.94-1.ph2.x86_64.rpm , sha256 : 25480bd67c8438f46bfec39505ff4e96cc7a6be3429abe7d2f33655f90e202b3 , size : 262K , date : 2018-04-24    
linux-secure-4.9.94-1.ph2.x86_64.rpm , sha256 : d9bd7c2cbe4f3bbc28972bdc451d19ca4d9a17f8509bc7db1b44f4fd5810f26e , size : 21M , date : 2018-04-24    
linux-esx-4.9.94-1.ph2.x86_64.rpm , sha256 : 002601c143e67d4463640609a04252de28402ac23e5b584bcaa4e6e0bb01f4e1 , size : 7.8M , date : 2018-04-24    
linux-secure-devel-4.9.94-1.ph2.x86_64.rpm , sha256 : 75821cd5ddb4a3d56ac993271edcffcface993e99d5584e4c7ec275e57859d3d , size : 11M , date : 2018-04-24    
linux-aws-oprofile-4.9.94-1.ph2.x86_64.rpm , sha256 : c56a47bdbf388b5882b03c4694a8335143d5752535d5e1349f00183efe16a7c0 , size : 31K , date : 2018-04-24    
linux-devel-4.9.94-1.ph2.x86_64.rpm , sha256 : e831eac9a3e475958a843039371e4992994898b0230f0521a477fc8208beea7d , size : 11M , date : 2018-04-24    
linux-esx-debuginfo-4.9.94-1.ph2.x86_64.rpm , sha256 : 19f32b3f25d626eea554d910da4275be5221885526c3c9037157d1efd0b095a7 , size : 203M , date : 2018-04-24    
linux-drivers-gpu-4.9.94-1.ph2.x86_64.rpm , sha256 : d3bf62a0cd89e621e3ced8d816e4fc15a1f0c6d18388d18d86174d1129d3574a , size : 1.5M , date : 2018-04-24    
linux-debuginfo-4.9.94-1.ph2.x86_64.rpm , sha256 : e923a4b89a517496336886456d6f4484c0079c2c056b68d3da8609bf35b66601 , size : 454M , date : 2018-04-24    
linux-aws-drivers-gpu-4.9.94-1.ph2.x86_64.rpm , sha256 : f83295a818d3a77b86c490ed9fabf959c546239b3c02e9a0d2b81686333af5e8 , size : 1.5M , date : 2018-04-24    
linux-aws-4.9.94-1.ph2.x86_64.rpm , sha256 : e47fbdd40850eccd34b09a165d7c1d5c2a4b8c83d9f13244b772d79fe8ba9a82 , size : 17M , date : 2018-04-24    
linux-4.9.94-1.ph2.x86_64.rpm , sha256 : e3701a8a1b09fdd0ae7c8f082982a47d11ab56dc765ead9e8b053e4ece180daa , size : 19M , date : 2018-04-24    
linux-aws-tools-4.9.94-1.ph2.x86_64.rpm , sha256 : dfad7163fe9babdc7265c7c95359452c741ec1a02725e2fdd9650a973781d809 , size : 8.2M , date : 2018-04-24    
linux-esx-docs-4.9.94-1.ph2.x86_64.rpm , sha256 : 24b0acd7cc0ad2db6a31461a7c1c5d0edf74902415af9ef727f88e66dcade9bd , size : 7.3M , date : 2018-04-24    
linux-tools-4.9.94-1.ph2.x86_64.rpm , sha256 : e57dc872bc37e95a7e061d0da037e3853e9d50f9dc1d1009d947cdc501956d7c , size : 8.2M , date : 2018-04-24    
linux-secure-lkcm-4.9.94-1.ph2.x86_64.rpm , sha256 : 91bbd77a16c492c1cfa755730751fed788cc30b4638a38fd75c361c0009550df , size : 21K , date : 2018-04-24    
linux-esx-devel-4.9.94-1.ph2.x86_64.rpm , sha256 : 9ed0c1912e0b78d2944d52a3427e078d4ec5eaca4d2ef9bf3a8163e143326f93 , size : 11M , date : 2018-04-24    
linux-oprofile-4.9.94-1.ph2.x86_64.rpm , sha256 : 3f763852a34d8ab4158c9df151905226770d5201d4627a43a76beed9dbbdb9aa , size : 42K , date : 2018-04-24    
linux-secure-debuginfo-4.9.94-1.ph2.x86_64.rpm , sha256 : 0e2ff9dbcabcd7d670c269866e788b67c8879bdbd0a3f5b1e5e2a1017c1cb42b , size : 179M , date : 2018-04-24    
