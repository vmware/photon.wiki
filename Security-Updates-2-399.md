# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-2.0-0399    
Type : Security   
Severity : ['Critical', 'Important']    
Issued on : 2021-10-01   
Affected Versions : Photon OS 2.0    
   
## Details   
An update of {'linux', 'httpd', 'linux-secure', 'linux-esx', 'linux-aws'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
httpd - ['[CVE-2021-40438](https://nvd.nist.gov/vuln/detail/CVE-2021-40438)']    
### Important    
linux - ['[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)', '[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)']    
httpd - ['[CVE-2021-34798](https://nvd.nist.gov/vuln/detail/CVE-2021-34798)', '[CVE-2021-36160](https://nvd.nist.gov/vuln/detail/CVE-2021-36160)']    
linux-secure - ['[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)', '[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)']    
linux-esx - ['[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)', '[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)']    
linux-aws - ['[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)', '[CVE-2021-40490](https://nvd.nist.gov/vuln/detail/CVE-2021-40490)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux', 'linux-secure', 'linux-esx', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.9.283-1.ph2.noarch.rpm , sha256 : 702b7eac779b6bd1154012bed4466fec4541035e96dd2e3c707d90190752b5d6 , size : 1.2M , build_date : Thu, 30 Sep 2021 19:53:14 PDT    
httpd-2.4.48-3.ph2.x86_64.rpm , sha256 : fe7ab232fcaf9698894037a126b492dafb5f14c3317311fb625e10b8df9897f1 , size : 1.9M , build_date : Thu, 30 Sep 2021 20:30:12 PDT    
httpd-devel-2.4.48-3.ph2.x86_64.rpm , sha256 : d8d8f4955b53d5c5e7fa3b8ceca42e47249f600f9d3213ed4160fbd270240306 , size : 202K , build_date : Thu, 30 Sep 2021 20:30:12 PDT    
httpd-docs-2.4.48-3.ph2.x86_64.rpm , sha256 : 98957b2d7f49c959fb724d8ed14b0eb1840eabe9f555a2aa0a31ba7f07284eab , size : 5.5M , build_date : Thu, 30 Sep 2021 20:30:12 PDT    
httpd-tools-2.4.48-3.ph2.x86_64.rpm , sha256 : fad76af5cab8bdb6a5c04f5d58778de2a49d8184a271c84d43f430aaa0ebbaff , size : 20K , build_date : Thu, 30 Sep 2021 20:30:12 PDT    
linux-4.9.283-1.ph2.x86_64.rpm , sha256 : b4e36d3b9677e3ebbfd1c3201d8c90a8ce2ce0cfc8d29cf7e092bb8bfb56dc05 , size : 19M , build_date : Thu, 30 Sep 2021 22:09:10 PDT    
linux-aws-4.9.283-1.ph2.x86_64.rpm , sha256 : 3e98e882a0c2bfddbb0c67fb9e327c7045bfbd935b5ba499fcfd3a3037ae1410 , size : 16M , build_date : Thu, 30 Sep 2021 20:49:10 PDT    
linux-aws-devel-4.9.283-1.ph2.x86_64.rpm , sha256 : 3a0975edcda9b4dc165f5ef7d459d6f36591bea21021abea4c7db10c02cf74cb , size : 12M , build_date : Thu, 30 Sep 2021 20:49:10 PDT    
linux-aws-docs-4.9.283-1.ph2.x86_64.rpm , sha256 : 4a013f9adace39184f5498e6038614cc777681c2a50af9a445d75df0646a72c6 , size : 7.4M , build_date : Thu, 30 Sep 2021 20:49:10 PDT    
linux-aws-drivers-gpu-4.9.283-1.ph2.x86_64.rpm , sha256 : e62c4e77dff9c1e601a8ace4455bd8ff87ba9cf95df4734b84b22ac6c08ba158 , size : 1.4M , build_date : Thu, 30 Sep 2021 20:49:10 PDT    
linux-aws-oprofile-4.9.283-1.ph2.x86_64.rpm , sha256 : 44760ddcc6827a95f317498e67e9110cb14a409674d007482bf4a2d98aa96df6 , size : 39K , build_date : Thu, 30 Sep 2021 20:49:10 PDT    
linux-aws-sound-4.9.283-1.ph2.x86_64.rpm , sha256 : f7813ad2829c383b1abd0e7320d4ebc3fc7285f9d17fd54f2c9040f9f1bab7f3 , size : 248K , build_date : Thu, 30 Sep 2021 20:49:10 PDT    
linux-devel-4.9.283-1.ph2.x86_64.rpm , sha256 : 6abfa7ecccb1f1d24cbcb0c5e0ea504795843cc94ecbef94fbba196553733b26 , size : 12M , build_date : Thu, 30 Sep 2021 20:50:43 PDT    
linux-docs-4.9.283-1.ph2.x86_64.rpm , sha256 : 9f91bbf338455b943666cd3b8e5c2243d50fe7516441eff6097b411a80bdd384 , size : 7.4M , build_date : Thu, 30 Sep 2021 20:50:43 PDT    
linux-drivers-gpu-4.9.283-1.ph2.x86_64.rpm , sha256 : c2533d0a19d798ddee68054462a904ade2db3518a67fbdad7cf1c46219339c68 , size : 1.4M , build_date : Thu, 30 Sep 2021 20:50:43 PDT    
linux-esx-4.9.283-1.ph2.x86_64.rpm , sha256 : 7c2cdf3a243af51108591d12b551a453cba79ece2cec8ef5e56393ad66cfc91b , size : 8.5M , build_date : Thu, 30 Sep 2021 22:08:43 PDT    
linux-esx-devel-4.9.283-1.ph2.x86_64.rpm , sha256 : 3e6197db41429a3d48654be2efb9a37c00b0574f9c640030997981e23402dfdb , size : 11M , build_date : Thu, 30 Sep 2021 20:45:28 PDT    
linux-esx-docs-4.9.283-1.ph2.x86_64.rpm , sha256 : 23cc29d5456cfcc567f3f180b53f681e798c6f42b3164a8c50888512e96733d2 , size : 7.4M , build_date : Thu, 30 Sep 2021 20:45:28 PDT    
linux-oprofile-4.9.283-1.ph2.x86_64.rpm , sha256 : ddc257617ce97c5ed1f7c46e375b082642315e2c05a86e1d91a42de7c9548052 , size : 51K , build_date : Thu, 30 Sep 2021 20:50:43 PDT    
linux-secure-4.9.283-1.ph2.x86_64.rpm , sha256 : a01e24d3a0a909933353a1dae4b8ec01005ef3fcc1e301f9b1a6459d22bff260 , size : 22M , build_date : Thu, 30 Sep 2021 22:10:08 PDT    
linux-secure-devel-4.9.283-1.ph2.x86_64.rpm , sha256 : e9f3c1361619c00160ab19385a8fce137c1689bbe89d0f855ed815eb0bc43bb1 , size : 12M , build_date : Thu, 30 Sep 2021 20:48:11 PDT    
linux-secure-docs-4.9.283-1.ph2.x86_64.rpm , sha256 : 9b82a59aff62c71588c9cde01abcf07482fd36eb32a4742d005b33d26780ae4d , size : 7.5M , build_date : Thu, 30 Sep 2021 20:48:11 PDT    
linux-secure-lkcm-4.9.283-1.ph2.x86_64.rpm , sha256 : e0c554e1f1f47514e05dcf0f13c4dbfa95a9b254e6ec42b428e3a36f777b5820 , size : 31K , build_date : Thu, 30 Sep 2021 20:48:11 PDT    
linux-sound-4.9.283-1.ph2.x86_64.rpm , sha256 : 2256da113fc6def23173e57bcb28c3c8d790749fd3caf7cfd78afd426f373043 , size : 253K , build_date : Thu, 30 Sep 2021 20:50:43 PDT    
linux-tools-4.9.283-1.ph2.x86_64.rpm , sha256 : e92a09d1f8e09e63ac2fcda0305413e2da9108f1e6d8c95fd34904a11d9ab324 , size : 8.4M , build_date : Thu, 30 Sep 2021 20:50:43 PDT    

