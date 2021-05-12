# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-4.0-0023    
Type : Security   
Severity : ['Important']    
Issued on : 2021-05-12   
Affected Versions : Photon OS 4.0    
   
## Details   
An update of {'linux-rt', 'linux-secure', 'linux-esx', 'linux', 'linux-aws'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-rt - ['[CVE-2021-3491](https://nvd.nist.gov/vuln/detail/CVE-2021-3491)', '[CVE-2021-3490](https://nvd.nist.gov/vuln/detail/CVE-2021-3490)', '[CVE-2021-3489](https://nvd.nist.gov/vuln/detail/CVE-2021-3489)']    
linux-secure - ['[CVE-2021-3491](https://nvd.nist.gov/vuln/detail/CVE-2021-3491)', '[CVE-2021-3490](https://nvd.nist.gov/vuln/detail/CVE-2021-3490)', '[CVE-2021-3489](https://nvd.nist.gov/vuln/detail/CVE-2021-3489)']    
linux-esx - ['[CVE-2021-3491](https://nvd.nist.gov/vuln/detail/CVE-2021-3491)', '[CVE-2021-3490](https://nvd.nist.gov/vuln/detail/CVE-2021-3490)', '[CVE-2021-3489](https://nvd.nist.gov/vuln/detail/CVE-2021-3489)']    
linux - ['[CVE-2021-3491](https://nvd.nist.gov/vuln/detail/CVE-2021-3491)', '[CVE-2021-3490](https://nvd.nist.gov/vuln/detail/CVE-2021-3490)', '[CVE-2021-3489](https://nvd.nist.gov/vuln/detail/CVE-2021-3489)']    
linux-aws - ['[CVE-2021-3491](https://nvd.nist.gov/vuln/detail/CVE-2021-3491)', '[CVE-2021-3490](https://nvd.nist.gov/vuln/detail/CVE-2021-3490)', '[CVE-2021-3489](https://nvd.nist.gov/vuln/detail/CVE-2021-3489)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-rt', 'linux-secure', 'linux-esx', 'linux', 'linux-aws'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-5.10.25-7.ph4.x86_64.rpm , sha256 : 4ed3d6becc89401921a20211cd07e3604fb919a2dbe756ec23bc1a8e8af72f25 , size : 29M , build_date : Tue, 11 May 2021 20:34:46 UTC    
linux-aws-5.10.25-5.ph4.x86_64.rpm , sha256 : 9fbb91bc466299bdc322468e9c3afb916542251e239b61f913fee33cbbfaf474 , size : 23M , build_date : Tue, 11 May 2021 18:50:27 UTC    
linux-aws-devel-5.10.25-5.ph4.x86_64.rpm , sha256 : 4a0c924f9b19fe5ed36df1143c63e41acbaa967839a44f71d49d1e58458b63e1 , size : 12M , build_date : Tue, 11 May 2021 18:50:27 UTC    
linux-aws-docs-5.10.25-5.ph4.x86_64.rpm , sha256 : d7f682ff2e56f9f7977c2bca7e8622f4f73030723401b5fdad3dd5219074becd , size : 7.8M , build_date : Tue, 11 May 2021 18:50:27 UTC    
linux-aws-drivers-gpu-5.10.25-5.ph4.x86_64.rpm , sha256 : d05973440276627654d96df0d3a2ed3a5cf463cc0bde396573c0ca660264f069 , size : 2.2M , build_date : Tue, 11 May 2021 18:50:27 UTC    
linux-aws-oprofile-5.10.25-5.ph4.x86_64.rpm , sha256 : 8173c0f85e08dd5b2efa5c38781a15cc1c217dd14cfc5f35182a19d1ba3e73e5 , size : 38K , build_date : Tue, 11 May 2021 18:50:27 UTC    
linux-aws-sound-5.10.25-5.ph4.x86_64.rpm , sha256 : 1d7f1a5541123cee2c5918b551882e857b3cdc2991ad4d04238ad66ec81d560f , size : 251K , build_date : Tue, 11 May 2021 18:50:27 UTC    
linux-devel-5.10.25-7.ph4.x86_64.rpm , sha256 : 839053078c188d5c81abf796ba2a77d4e3231a8fb4e6bd65c0627299c3482e30 , size : 12M , build_date : Tue, 11 May 2021 18:50:26 UTC    
linux-docs-5.10.25-7.ph4.x86_64.rpm , sha256 : 67f412dd5c3a4d8956365b08fe5141d4feaebb8698ed324565dc36d0c425bf5e , size : 7.9M , build_date : Tue, 11 May 2021 18:50:26 UTC    
linux-drivers-gpu-5.10.25-7.ph4.x86_64.rpm , sha256 : 842d4f06ef1f8df45eb4b2c09031245cc3afdecd76628b2a978d0b173d6be193 , size : 3.5M , build_date : Tue, 11 May 2021 18:50:26 UTC    
linux-drivers-intel-sgx-5.10.25-7.ph4.x86_64.rpm , sha256 : 7062e42a359d01a0634505337524515af5cb36d7a5a1035deb95ebde12f6d69e , size : 50K , build_date : Tue, 11 May 2021 18:50:26 UTC    
linux-drivers-sound-5.10.25-7.ph4.x86_64.rpm , sha256 : 335335d88b0d04f9d9e420d2c9d6aeb321668ef39222d28f8e1e27d2e3d8409b , size : 607K , build_date : Tue, 11 May 2021 18:50:26 UTC    
linux-esx-5.10.25-7.ph4.x86_64.rpm , sha256 : c254faa10f9e0e43f22ae4c943366ac98e0e3311fe60949bdf320cb4190198ae , size : 12M , build_date : Tue, 11 May 2021 20:33:05 UTC    
linux-esx-devel-5.10.25-7.ph4.x86_64.rpm , sha256 : cdc04a0edeedb79b35727896f5d4495271e4793dd3c6679232dd02d801967e3d , size : 11M , build_date : Tue, 11 May 2021 18:50:25 UTC    
linux-esx-docs-5.10.25-7.ph4.x86_64.rpm , sha256 : 4660d12d567c428ecd1d4e63d1d40beb08b0f7a05fee8bd176c43af64bc84d5c , size : 7.8M , build_date : Tue, 11 May 2021 18:50:25 UTC    
linux-oprofile-5.10.25-7.ph4.x86_64.rpm , sha256 : 66275203c5098bffcad18454d33b08798f28aaa83e6cdf104f622c630387b6f9 , size : 56K , build_date : Tue, 11 May 2021 18:50:26 UTC    
linux-python3-perf-5.10.25-7.ph4.x86_64.rpm , sha256 : 449230b936c149979c3d08e039af2c8f65f3386c09c7ef89001bb27ecf805353 , size : 167K , build_date : Tue, 11 May 2021 18:50:26 UTC    
linux-rt-5.10.25-7.ph4.x86_64.rpm , sha256 : ae67a31b6ba784485e0cece6d198b5e7ef54da796c7cf245293b9aee872bfccf , size : 28M , build_date : Tue, 11 May 2021 20:33:05 UTC    
linux-rt-devel-5.10.25-7.ph4.x86_64.rpm , sha256 : 7edd67fe2369f2ae426a6a9cbf489271f4f3853882b6d7e31d130e2629decddd , size : 12M , build_date : Tue, 11 May 2021 18:50:34 UTC    
linux-rt-docs-5.10.25-7.ph4.x86_64.rpm , sha256 : d38991d7c5ef52b240d338094179410c8e8fab694db836f5f98adc76e7f919ac , size : 7.8M , build_date : Tue, 11 May 2021 18:50:34 UTC    
linux-secure-5.10.25-7.ph4.x86_64.rpm , sha256 : 38e43bb5d961749488fecc010f70576e6c6b67738a68c057104a21eb423ef452 , size : 26M , build_date : Tue, 11 May 2021 20:33:12 UTC    
linux-secure-devel-5.10.25-7.ph4.x86_64.rpm , sha256 : 9a5aace5c01c3dfc43d2a49a4f0def5a414a86ac81d6691e6ceabfef536a680c , size : 12M , build_date : Tue, 11 May 2021 18:50:24 UTC    
linux-secure-docs-5.10.25-7.ph4.x86_64.rpm , sha256 : 6f43318050343a1cd5c34b525cc0445f6729dde24daee52f5adb5d6bb091a0e8 , size : 7.8M , build_date : Tue, 11 May 2021 18:50:24 UTC    
linux-tools-5.10.25-7.ph4.x86_64.rpm , sha256 : 4dfdb997b555129c61f2ba6dff9e2ee60cb93a0c022d5473cd6f3d8c9bf78b1d , size : 1.7M , build_date : Tue, 11 May 2021 18:50:26 UTC    

