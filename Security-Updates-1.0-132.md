# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2018-1.0-0132    
Type : Security   
Severity : {'Important', 'Low'}    
Issued on : 2018-05-03   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'linux-esx', 'rsync', 'linux'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-esx - ['[CVE-2018-1000026](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000026)', '[CVE-2018-8822](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8822)']    
rsync - ['[CVE-2018-5764](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-5764)']    
linux - ['[CVE-2018-1000026](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1000026)', '[CVE-2018-8822](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-8822)']    
### Low   
linux-esx - ['[CVE-2018-7757](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7757)', '[CVE-2018-1094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1094)', '[CVE-2018-1092](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1092)']   
linux - ['[CVE-2018-7757](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-7757)', '[CVE-2018-1094](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1094)', '[CVE-2018-1092](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2018-1092)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-esx-docs-4.4.130-1.ph1.x86_64.rpm , sha256 : 4928fe944ae294125dd47cc9ce5930267ab408d3b1ff7fa6cc88fb251621d8ec , size : 6.6M , date : 2018-05-03    
linux-esx-debuginfo-4.4.130-1.ph1.x86_64.rpm , sha256 : 1d784e6eadb0439c162ce07ad562c71ace9c8e6611400f4de05d41ff02fc0a68 , size : 189M , date : 2018-05-03    
linux-esx-devel-4.4.130-1.ph1.x86_64.rpm , sha256 : 130e99f5d9502a4262c45c27f05cf6ddd54034dc5a5c7b70eba038c7631433f3 , size : 9.8M , date : 2018-05-03    
linux-esx-4.4.130-1.ph1.x86_64.rpm , sha256 : c8868f36acb40fa3acbfe8e3e792d53418564235adc6fd4fbe920e1dcf16b4fa , size : 7.5M , date : 2018-05-03    
rsync-debuginfo-3.1.3-1.ph1.x86_64.rpm , sha256 : bd6bb8c780515f9510708a1de374dd10d6203194bed5311cd8eeaef7b32dd060 , size : 873K , date : 2018-05-03    
rsync-3.1.3-1.ph1.x86_64.rpm , sha256 : ce2176f2e15b439a448cf39329e5aefa21a2052cfbfa1731aca022d865640e87 , size : 340K , date : 2018-05-03    
linux-api-headers-4.4.130-1.ph1.noarch.rpm , sha256 : f29526e0d4f7126ee7cb1be79a0397985b35acd6a88c91e89b9a20ac9a58b3fc , size : 1.1M , date : 2018-05-03    
linux-sound-4.4.130-1.ph1.x86_64.rpm , sha256 : 1c49d413c8c909744c32f40e8228a2b34695f71773267ed098319a5d65a23fa6 , size : 255K , date : 2018-05-03    
linux-esx-docs-4.4.130-1.ph1.x86_64.rpm , sha256 : 4928fe944ae294125dd47cc9ce5930267ab408d3b1ff7fa6cc88fb251621d8ec , size : 6.6M , date : 2018-05-03    
linux-oprofile-4.4.130-1.ph1.x86_64.rpm , sha256 : 860b18b4092a0bcfb8b4913de9174fbc650fbe0e693002a4ac4727a7675db3a4 , size : 42K , date : 2018-05-03    
linux-drivers-gpu-4.4.130-1.ph1.x86_64.rpm , sha256 : fdf20dd1cf5a7c5966f799d6ee7ba41719d898496079d8e8d1c10b260ab3b688 , size : 1.5M , date : 2018-05-03    
linux-tools-4.4.130-1.ph1.x86_64.rpm , sha256 : fef4fbc1b8b0ca15ba9517a381e358ebce2d103469b4ab30210a4593201828e7 , size : 822K , date : 2018-05-03    
linux-dev-4.4.130-1.ph1.x86_64.rpm , sha256 : 5ef489b675678f7b98c0bb09bbd0ed99a2704cbfdd77b8486a9018deed4b14d4 , size : 10M , date : 2018-05-03    
linux-esx-debuginfo-4.4.130-1.ph1.x86_64.rpm , sha256 : 1d784e6eadb0439c162ce07ad562c71ace9c8e6611400f4de05d41ff02fc0a68 , size : 189M , date : 2018-05-03    
linux-esx-devel-4.4.130-1.ph1.x86_64.rpm , sha256 : 130e99f5d9502a4262c45c27f05cf6ddd54034dc5a5c7b70eba038c7631433f3 , size : 9.8M , date : 2018-05-03    
linux-4.4.130-1.ph1.x86_64.rpm , sha256 : b94106f024635696411d964b77634b7afcc1a395afe24e8b1b4eae22e32c50e7 , size : 19M , date : 2018-05-03    
linux-esx-4.4.130-1.ph1.x86_64.rpm , sha256 : c8868f36acb40fa3acbfe8e3e792d53418564235adc6fd4fbe920e1dcf16b4fa , size : 7.5M , date : 2018-05-03    
linux-docs-4.4.130-1.ph1.x86_64.rpm , sha256 : 49954dd15f5898b78242517ff1522f9b52d7d7eb4cc618914b591b05b098f88c , size : 6.6M , date : 2018-05-03    
linux-debuginfo-4.4.130-1.ph1.x86_64.rpm , sha256 : 2cc25f90f33d576cfc659f9bf382e2ea3ab35f81aab024a0259e240eb33ea797 , size : 424M , date : 2018-05-03    
