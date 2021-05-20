# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-3.0-0237    
Type : Security   
Severity : ['Important']    
Issued on : 2021-05-14   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-aws', 'linux-rt', 'linux', 'linux-esx', 'linux-secure'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-aws - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
linux-rt - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
linux - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
linux-esx - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
linux-secure - ['[CVE-2021-23133](https://nvd.nist.gov/vuln/detail/CVE-2021-23133)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-aws', 'linux-rt', 'linux', 'linux-esx', 'linux-secure'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-4.19.189-5.ph3.x86_64.rpm , sha256 : 4e9c99e69ae3457ffe111a14ab0e88435ef0706a9822b3ab41c18eb06179a710 , size : 22M , build_date : Thu, 13 May 2021 10:29:24 PDT    
linux-aws-4.19.189-3.ph3.x86_64.rpm , sha256 : 3507554f78104270918962744aa86469fe43bf5396f8dd0e86e3c76ff0d0510d , size : 17M , build_date : Thu, 13 May 2021 09:31:13 PDT    
linux-aws-devel-4.19.189-3.ph3.x86_64.rpm , sha256 : e65338d87e43f7233a44197a5abc463416bc156fe49583d668698d970d439d24 , size : 16M , build_date : Thu, 13 May 2021 09:31:13 PDT    
linux-aws-docs-4.19.189-3.ph3.x86_64.rpm , sha256 : 41abfa8b8ca23eb36577ed99fbf9f20e11b08710065cedabb852384857359747 , size : 8.2M , build_date : Thu, 13 May 2021 09:31:13 PDT    
linux-aws-drivers-gpu-4.19.189-3.ph3.x86_64.rpm , sha256 : ad8af4eb4164ac7fdb44a0bc8ce84d845d26152200f445e31eb2a59a4fd51966 , size : 1.5M , build_date : Thu, 13 May 2021 09:31:13 PDT    
linux-aws-hmacgen-4.19.189-3.ph3.x86_64.rpm , sha256 : bb0e6debca7a81d37db5bee159e711770dd88484e79fa65b8018a9cfcb213fd6 , size : 23K , build_date : Thu, 13 May 2021 09:31:13 PDT    
linux-aws-oprofile-4.19.189-3.ph3.x86_64.rpm , sha256 : 03f7535a11e36ed37aa2492721df4b776baf6a265d55521081a62d91e3fe774f , size : 37K , build_date : Thu, 13 May 2021 09:31:13 PDT    
linux-aws-sound-4.19.189-3.ph3.x86_64.rpm , sha256 : d8030f35b919b9f3ceeecd0b5b907b67213c4361b3a145938d1b7fb78fbea62a , size : 245K , build_date : Thu, 13 May 2021 09:31:13 PDT    
linux-devel-4.19.189-5.ph3.x86_64.rpm , sha256 : ec8d501c24362929bb87d25fc3a044276d89035617fcbde3821a52fb8ac01d3a , size : 13M , build_date : Thu, 13 May 2021 09:36:42 PDT    
linux-docs-4.19.189-5.ph3.x86_64.rpm , sha256 : 3fb28da816a3ccf8aa440c9ae340f6d5e7df4a0d2dbf6232c8da09f71084339a , size : 8.3M , build_date : Thu, 13 May 2021 09:36:42 PDT    
linux-drivers-gpu-4.19.189-5.ph3.x86_64.rpm , sha256 : 3dd4559765a7855e03b7574abfadb2f0e323b70fbaa55610829a2be49b994467 , size : 1.5M , build_date : Thu, 13 May 2021 09:36:42 PDT    
linux-drivers-intel-sgx-4.19.189-5.ph3.x86_64.rpm , sha256 : c8570543193d22dc1fdf81c36877081823eca76ac06fa4e4414690edac3f5a55 , size : 50K , build_date : Thu, 13 May 2021 09:36:42 PDT    
linux-drivers-sound-4.19.189-5.ph3.x86_64.rpm , sha256 : f2fa365bc62be6f3ae86282db8618fb8c0136201520a8cc62a782a3092e27f2d , size : 543K , build_date : Thu, 13 May 2021 09:36:42 PDT    
linux-esx-4.19.189-6.ph3.x86_64.rpm , sha256 : d8e935bc48421f188c76c1b05fd5b98d6eff213d6d50ac5d24e4943ebb36ce2c , size : 11M , build_date : Thu, 13 May 2021 10:29:43 PDT    
linux-esx-devel-4.19.189-6.ph3.x86_64.rpm , sha256 : 4acf75d7cf869f0f20b145a361bb05581c3e5dae8b1a1bc755b4f40f9bbdc8cd , size : 12M , build_date : Thu, 13 May 2021 09:28:07 PDT    
linux-esx-docs-4.19.189-6.ph3.x86_64.rpm , sha256 : 1ffda639f9550877dd7bc8c8ed7c831c3521729d1e4553bfa82ce947c8cb75f3 , size : 8.3M , build_date : Thu, 13 May 2021 09:28:07 PDT    
linux-esx-hmacgen-4.19.189-6.ph3.x86_64.rpm , sha256 : ae1b39ea957cf5a2e79b4b8396dd4a35fc78e7649d4e28c13c66d39c3437a7db , size : 39K , build_date : Thu, 13 May 2021 09:28:07 PDT    
linux-hmacgen-4.19.189-5.ph3.x86_64.rpm , sha256 : d4da6a05acf7edf1aded5324af89cc1b270267dadc80e63b5979823022334712 , size : 41K , build_date : Thu, 13 May 2021 09:36:42 PDT    
linux-oprofile-4.19.189-5.ph3.x86_64.rpm , sha256 : 0e1853d7ed4eda57ccc8b25220d87ae702e496a53fc4971a1e700f3f7f20ec32 , size : 55K , build_date : Thu, 13 May 2021 09:36:42 PDT    
linux-python3-perf-4.19.189-5.ph3.x86_64.rpm , sha256 : 90ff9be20b6c389c5fb515a1ab7b8959bdbdf99f2af2c318089ed6033b135477 , size : 162K , build_date : Thu, 13 May 2021 09:36:42 PDT    
linux-rt-4.19.189-4.ph3.x86_64.rpm , sha256 : f4c8b76596c6db642fdc8a3b59a9609ec960c1595f684f7eef8ede39a356a4aa , size : 22M , build_date : Thu, 13 May 2021 10:29:21 PDT    
linux-rt-devel-4.19.189-4.ph3.x86_64.rpm , sha256 : a184180e7e98a72b79a37e02708a793bcbbb23fd57b04892c44af1e1a0b9bd3f , size : 13M , build_date : Thu, 13 May 2021 09:31:34 PDT    
linux-rt-docs-4.19.189-4.ph3.x86_64.rpm , sha256 : 2956863598d5602ec563c71f89447e1cc82c509acc0762851444cbd7bb0c4719 , size : 8.2M , build_date : Thu, 13 May 2021 09:31:34 PDT    
linux-secure-4.19.189-3.ph3.x86_64.rpm , sha256 : 178bffa4c73536b30e0d8c987363b3aa0d112b67dc23f430bd4989d41c579594 , size : 23M , build_date : Thu, 13 May 2021 10:29:19 PDT    
linux-secure-devel-4.19.189-3.ph3.x86_64.rpm , sha256 : 9f1a8867076fba8890b2fd0eff6f168a9de9a87a9b0648a990b23a63156562c0 , size : 13M , build_date : Thu, 13 May 2021 09:30:03 PDT    
linux-secure-docs-4.19.189-3.ph3.x86_64.rpm , sha256 : 4f47cdc03f42f8fbcd23995146d09f1944135e3d9cc3abab9a84ac2fa866efa0 , size : 8.2M , build_date : Thu, 13 May 2021 09:30:03 PDT    
linux-secure-hmacgen-4.19.189-3.ph3.x86_64.rpm , sha256 : d28feb41c10fc04400905e7a671e694defe5d65d4e6c1d1d23b664cc791ad24a , size : 29K , build_date : Thu, 13 May 2021 09:30:03 PDT    
linux-secure-lkcm-4.19.189-3.ph3.x86_64.rpm , sha256 : 2e51c258559181c151e5f8039beee7bf32af222e7328e40ee10018ab3d2c88be , size : 31K , build_date : Thu, 13 May 2021 09:30:03 PDT    
linux-tools-4.19.189-5.ph3.x86_64.rpm , sha256 : 78a38c5c687ac4e3585a7db262f7f4e9c8f79eb2941b3a7e41f6935dc3a9b81b , size : 9.8M , build_date : Thu, 13 May 2021 09:36:42 PDT    

