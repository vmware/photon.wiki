# [Critical] Photon OS Security Update


## Summary
Advisory ID: PHSA-2017-0051    
Type : Security     
Severity : [Critical,Important,Low]       
Issued on : 2017-Dec-07      
Affected versions : PhotonOS 2.0     

## Details
An update of [rsync,linux,openssh,procmail,python2,libvirt] packages for PhotonOS has been released.     

## Affected Packages:

### [Critical]
python2 - [CVE-2017-1000158](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000158)     
procmail - [CVE-2017-16844](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16844)    
rsync - [CVE-2017-16548](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-16548)    

### [Important]
linux - [CVE-2017-15115](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15115)  

### [Low]
openssh - [CVE-2017-15906](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15906)  


## Solution
Install the updated packages ( tdnf update package_name )   
Note: For package [ linux ] after updating, a reboot is required for taking effect.  

## Updated Packages Information
rsync-3.1.2-4.ph2.x86_64.rpm , sha256 : e00c690508e99e3c9c5679c744abb4b8fb7419c7cfca9238708dd350c2f302b5 , size : 322K , date : 2017-12-07     
rsync-debuginfo-3.1.2-4.ph2.x86_64.rpm , sha256 : cb8d53a5d9419f5d01716886af550ed00935800fbe1bf0440de8a70b37358757 , size : 828K , date : 2017-12-07     
linux-api-headers-4.9.66-1.ph2.noarch.rpm , sha256 : 76201ef5c7273f5630af243aed0d6c1dbbb0f54b5b9cc21c28d0dce0f5c17c1f , size : 1.2M , date : 2017-12-07     
linux-4.9.66-2.ph2.x86_64.rpm , sha256 : 1feff1d96f5af6d3654b66659f8188c04725f231986d708ab8eb4f9f649b4e33 , size : 19M , date : 2017-12-07   
linux-debuginfo-4.9.66-2.ph2.x86_64.rpm , sha256 : 9d6311e15195ef189579f9a199e494c2bc946f46d06c2ae03d92748cc8db26d5 , size : 453M , date : 2017-12-07    
linux-devel-4.9.66-2.ph2.x86_64.rpm , sha256 : d2dd214b7e72a3722dd6ff28486e6fbc14c6fece40de83c8c21724e3644f1151 , size : 11M , date : 2017-12-07    
linux-docs-4.9.66-2.ph2.x86_64.rpm , sha256 : d32b6da8e7a0ac4a4cb8925c316c80ff35225d8ea4c6174a86534dcdf06133ff , size : 7.3M , date : 2017-12-07    
linux-drivers-gpu-4.9.66-2.ph2.x86_64.rpm , sha256 : 113b4b1638d31c54736bf6b8cb9f026e35bceef90e037fb0d70b4c645b68f0c5 , size : 1.5M , date : 2017-12-07     
linux-esx-4.9.66-1.ph2.x86_64.rpm , sha256 : 5562ad8f59f90e4c3a3b8c4d88996af570be09d2addd39ad86f93f5abb3383b3 , size : 7.8M , date : 2017-12-07   
linux-esx-debuginfo-4.9.66-1.ph2.x86_64.rpm , sha256 : 92d576d2d151c6cd3814a583c0b5969c5254cd1c95f0b282cd5d55bb5a2f757c , size : 201M , date : 2017-12-07   
linux-esx-devel-4.9.66-1.ph2.x86_64.rpm , sha256 : 87d293cb8ba207fd629ec8e1b13a3b454e384ea56902863652e7ce64ded9d010 , size : 11M , date : 2017-12-07   
linux-esx-docs-4.9.66-1.ph2.x86_64.rpm , sha256 : a0e2ebbcf6f76dd5d0c17fbfb1db9a514845861c524ff9a0944f1163fc8ab2f3 , size : 7.3M , date : 2017-12-07    
linux-oprofile-4.9.66-2.ph2.x86_64.rpm , sha256 : 7868c62b1eb8f51a9adbbfdac6ceee8bea7e13ea498c003208173e44d87c62da , size : 41K , date : 2017-12-07   
linux-secure-4.9.66-1.ph2.x86_64.rpm , sha256 : 5942f893b57f3e45a985526c74ace3b68034843fdbac0753134116280952beb4 , size : 21M , date : 2017-12-07    
linux-secure-debuginfo-4.9.66-1.ph2.x86_64.rpm , sha256 : 078e8b4bd2147cab5c2e0b9c03eb7528416426f8608c75d7b34a6e7702d23bb4 , size : 179M , date : 2017-12-07    
linux-secure-devel-4.9.66-1.ph2.x86_64.rpm , sha256 : 827c16e3e2714ca2ac6073958cfa8039dc84e075b45423b6bb492ed0ad237589 , size : 11M , date : 2017-12-07    
linux-secure-docs-4.9.66-1.ph2.x86_64.rpm , sha256 : 129b3090b4a6a5ff8a250a63138d96956ea1a85081d24ca2f4859cad66409d4b , size : 7.3M , date : 2017-12-07    
linux-secure-lkcm-4.9.66-1.ph2.x86_64.rpm , sha256 : f649b8830cf58b7f242ab19e8eca75b2886fa5e528e0a7cda0d9102b0709fe93 , size : 20K , date : 2017-12-07   
linux-sound-4.9.66-2.ph2.x86_64.rpm , sha256 : 0b49546d9f8108fea597a5b23a5b46150b2f39a13667769836c9fbb0791cf913 , size : 260K , date : 2017-12-07    
linux-tools-4.9.66-2.ph2.x86_64.rpm , sha256 : 8e4ad6b16f32354e455ffd180a71c329f2737adb191b462464d1900a50acc25e , size : 8.2M , date : 2017-12-07   
openssh-7.5p1-10.ph2.x86_64.rpm , sha256 : ec08ed89d283572d6b563de88aad7525e6bd675a463c8c04a363175174166dc3 , size : 8.7K , date : 2017-12-07    
openssh-clients-7.5p1-10.ph2.x86_64.rpm , sha256 : 5a175ddfdcecba96c7d74bb1d7e7b11948d09ac76b4f6611d0dee5266ba26e58 , size : 1.5M , date : 2017-12-07    
openssh-debuginfo-7.5p1-10.ph2.x86_64.rpm , sha256 : ec7ee2219ee379bbbabca7ab619faeaad72eb09af1eb8fbb87db43b57eab3999 , size : 4.6M , date : 2017-12-07    
openssh-server-7.5p1-10.ph2.x86_64.rpm , sha256 : 7619bd3820fa086967ca95c9544edd1300836a1b9da8794d47c4dd0c8d772e31 , size : 442K , date : 2017-12-07    
procmail-3.22-5.ph2.x86_64.rpm , sha256 : 79a64c69695ab07216553381a213f6f4c1cc5b4397e3efc70b6c5d4b7f6ce8cc , size : 134K , date : 2017-12-07   
procmail-debuginfo-3.22-5.ph2.x86_64.rpm , sha256 : 504878697edc9037db1b17f223e0c96378b64a40f7b1aec9b374f57e3557380f , size : 279K , date : 2017-12-07    
python2-2.7.13-11.ph2.x86_64.rpm , sha256 : 7599cc4ba4ae82a57e958d5da461eda79fc08630b4d450414956792cc2075422 , size : 761K , date : 2017-12-07  
python2-debuginfo-2.7.13-11.ph2.x86_64.rpm , sha256 : 2ed443123266e9fc16dab55dfb03bc869d23b28c12ba4bf0c2719ad4e81deea7 , size : 6.0M , date : 2017-12-07    
python2-devel-2.7.13-11.ph2.x86_64.rpm , sha256 : 39896260ee7811634014cb627593c5f47879a68fee6ddb7912c1826120fe6749 , size : 1.1M , date : 2017-12-07     
python2-libs-2.7.13-11.ph2.x86_64.rpm , sha256 : db5054050e3c884e6532a0724b6752b99b62912d44f53d0c11e94a62086c6238 , size : 5.7M , date : 2017-12-07     
python2-test-2.7.13-11.ph2.x86_64.rpm , sha256 : d73eded0f7079b53495456c1181006efb0432129315bbb782938f77c1f800352 , size : 2.6M , date : 2017-12-07     
python2-tools-2.7.13-11.ph2.x86_64.rpm , sha256 : d73f86fab943ffa23aa8a0612b6aa119f7646ecc238376a8cdbd1490f9c73d51 , size : 8.9K , date : 2017-12-07    
libvirt-3.2.0-3.ph2.x86_64.rpm , sha256 : 24101ac0e639fb908ed78e628bea70fd00ab91cd98c133340d0a0661b65b5c05 , size : 4.0M , date : 2017-12-07    
libvirt-debuginfo-3.2.0-3.ph2.x86_64.rpm , sha256 : 0d99f2d92a97869cb05f8dcb31fbc06e19a7c7941308e88868ba79e407357f59 , size : 18M , date : 2017-12-07   
libvirt-devel-3.2.0-3.ph2.x86_64.rpm , sha256 : db0d408f104bfb89a86655da8d753ca1bb3cf1f0152661a38c89e2c97ab83dbb , size : 1.6M , date : 2017-12-07      
libvirt-docs-3.2.0-3.ph2.x86_64.rpm , sha256 : 29e7878357a8bce6b6041faf56591c2210ee29e389d2fad941cfc77e790fca0a , size : 6.3M , date : 2017-12-07   

