# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-1.0-0416    
Type : Security   
Severity : ['Important', 'Moderate']    
Issued on : 2021-07-22   
Affected Versions : Photon OS 1.0    
   
## Details   
An update of {'linux-esx', 'systemd', 'linux', 'python-numpy'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-esx - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']    
linux - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']    
python-numpy - ['[CVE-2017-12852](https://nvd.nist.gov/vuln/detail/CVE-2017-12852)']    
### Moderate    
systemd - ['[CVE-2020-13529](https://nvd.nist.gov/vuln/detail/CVE-2020-13529)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'systemd', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.4.274-1.ph1.noarch.rpm , sha256 : 072d6cac786b04f92e87af75ef0627dd2826e99d7326fa157ffe643cd937fe53 , size : 1.1M , build_date : Thu, 22 Jul 2021 10:03:57 PDT    
linux-4.4.274-2.ph1.x86_64.rpm , sha256 : a4b43f07c91af1c5622b30ae5911b63cad9cdb3060803b12bba2f3ca038748ba , size : 18M , build_date : Thu, 22 Jul 2021 11:19:37 PDT    
linux-dev-4.4.274-2.ph1.x86_64.rpm , sha256 : 3e518e01b474b9946ac5e9380b01b5ca2583391dd154812522e49bab12353f33 , size : 11M , build_date : Thu, 22 Jul 2021 10:32:10 PDT    
linux-docs-4.4.274-2.ph1.x86_64.rpm , sha256 : 2f612dafcaed0652d8859d947b98db7eb40a7e076a80fe768c8825d85acc5a15 , size : 6.7M , build_date : Thu, 22 Jul 2021 10:32:10 PDT    
linux-drivers-gpu-4.4.274-2.ph1.x86_64.rpm , sha256 : af2e71d8e476d29e4f573716f0536005db545149a613c3672f934a0b07d10e55 , size : 1.4M , build_date : Thu, 22 Jul 2021 10:32:10 PDT    
linux-esx-4.4.274-2.ph1.x86_64.rpm , sha256 : 0608957ccfcbf667dfbe04f52ec9027258d88fbec0502dfe3d1bb140fc5c3534 , size : 7.3M , build_date : Thu, 22 Jul 2021 11:19:36 PDT    
linux-esx-devel-4.4.274-2.ph1.x86_64.rpm , sha256 : 8eb6392b6cfcac6e3f74d484d3a1be8a84dccd7211e144136b13a79ec7665b2f , size : 11M , build_date : Thu, 22 Jul 2021 10:19:45 PDT    
linux-esx-docs-4.4.274-2.ph1.x86_64.rpm , sha256 : 22d4882324ade8f46833b72138db8cd25c6cb86bdd31977e4bd2b7313c721967 , size : 6.7M , build_date : Thu, 22 Jul 2021 10:19:45 PDT    
linux-oprofile-4.4.274-2.ph1.x86_64.rpm , sha256 : cc94224a9b75dd30ab665ec878faaf00652fe1fa0fd309a7925e30f30a478383 , size : 50K , build_date : Thu, 22 Jul 2021 10:32:10 PDT    
linux-sound-4.4.274-2.ph1.x86_64.rpm , sha256 : 7e1d005b75cd53862ee6988f5ad39d06ecf0230b1232e790807cc8aef53ff2b2 , size : 246K , build_date : Thu, 22 Jul 2021 10:32:10 PDT    
linux-tools-4.4.274-2.ph1.x86_64.rpm , sha256 : e47ea792d7a3c35575bd50faa1bddef75bc755151f7193b55eb1bd1af33c300f , size : 839K , build_date : Thu, 22 Jul 2021 10:32:10 PDT    
python-numpy-1.8.2-3.ph1.x86_64.rpm , sha256 : a3803d907f9abbad2477d56ee458aea7e3117e1038bd4fcc49729091ad83c5bf , size : 4.7M , build_date : Thu, 22 Jul 2021 10:13:33 PDT    
systemd-228-62.ph1.x86_64.rpm , sha256 : 3a3a3b91a8f5ed955a29c757c980a4c8c2e1fcc63303a646b8f5dca6d8145363 , size : 13M , build_date : Thu, 22 Jul 2021 10:11:01 PDT   
