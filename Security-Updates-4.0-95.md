# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-4.0-0095    
Type : Security   
Severity : ['Important']    
Issued on : 2021-09-03   
Affected Versions : Photon OS 4.0    
   
## Details   
An update of {'glibc', 'linux-aws', 'linux', 'linux-secure', 'linux-rt'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
glibc - ['[CVE-2021-38604](https://nvd.nist.gov/vuln/detail/CVE-2021-38604)']    
linux-aws - ['[CVE-2021-38166](https://nvd.nist.gov/vuln/detail/CVE-2021-38166)', '[CVE-2021-37576](https://nvd.nist.gov/vuln/detail/CVE-2021-37576)']    
linux - ['[CVE-2021-38166](https://nvd.nist.gov/vuln/detail/CVE-2021-38166)', '[CVE-2021-37576](https://nvd.nist.gov/vuln/detail/CVE-2021-37576)']    
linux-secure - ['[CVE-2021-38166](https://nvd.nist.gov/vuln/detail/CVE-2021-38166)', '[CVE-2021-37576](https://nvd.nist.gov/vuln/detail/CVE-2021-37576)']    
linux-rt - ['[CVE-2021-38166](https://nvd.nist.gov/vuln/detail/CVE-2021-38166)', '[CVE-2021-37576](https://nvd.nist.gov/vuln/detail/CVE-2021-37576)']    
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['glibc', 'linux-aws', 'linux', 'linux-secure', 'linux-rt'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-5.10.61-1.ph4.noarch.rpm , sha256 : a0a8242b1e355e7862a39dbe864f0f3904089bfb8a1517578f87ee1d0625d97e , size : 1.3M , build_date : Fri, 03 Sep 2021 11:06:03 PDT    
glibc-2.32-9.ph4.x86_64.rpm , sha256 : 44afe3a1cac94f00995ab11644d224fea73262ab75e4645c6a2b61ffed340402 , size : 2.7M , build_date : Fri, 03 Sep 2021 11:07:33 PDT    
glibc-devel-2.32-9.ph4.x86_64.rpm , sha256 : d282f932f27126803186f76e873edcc2104a1e0620985fca416dde8650c7dba8 , size : 1.9M , build_date : Fri, 03 Sep 2021 11:07:33 PDT    
glibc-i18n-2.32-9.ph4.x86_64.rpm , sha256 : 29151f3d718b945f33f69c601ff99d3f866576d2d416f6669f2cf9a9857cb9a4 , size : 3.7M , build_date : Fri, 03 Sep 2021 11:07:33 PDT    
glibc-iconv-2.32-9.ph4.x86_64.rpm , sha256 : 44f0e928e76a81595c51a1f1c68244f1e35be6a9bd8723d9ac248fbc13e1254a , size : 1.6M , build_date : Fri, 03 Sep 2021 11:07:33 PDT    
glibc-lang-2.32-9.ph4.x86_64.rpm , sha256 : 24a0ce36dc28ce69e9bc2a506dac664f3cae0320029611f0c2a25ec0743963c1 , size : 721K , build_date : Fri, 03 Sep 2021 11:07:33 PDT    
glibc-nscd-2.32-9.ph4.x86_64.rpm , sha256 : 9dfc647c701253540c8db853664f05205cf6e80db9a0525751b5bb340b5989d1 , size : 78K , build_date : Fri, 03 Sep 2021 11:07:33 PDT    
glibc-tools-2.32-9.ph4.x86_64.rpm , sha256 : 2db0df9ee3da2a823bf104bd4ca9ccfea6adf62aecd5b6547d3554f016b8fb40 , size : 331K , build_date : Fri, 03 Sep 2021 11:07:33 PDT    
linux-5.10.61-1.ph4.x86_64.rpm , sha256 : 4f1bec98ff3b4b5bcbb8d7481bcd16201b648f57d879428fb506126ab4815c0f , size : 29M , build_date : Fri, 03 Sep 2021 13:08:14 PDT    
linux-aws-5.10.61-1.ph4.x86_64.rpm , sha256 : 656a3bb53242d2926b4c0b057e5e26fe88c008ca03580222c3216e3c0e2ed4dd , size : 23M , build_date : Fri, 03 Sep 2021 11:13:40 PDT    
linux-aws-devel-5.10.61-1.ph4.x86_64.rpm , sha256 : be79247b64bae0993bc428d9ed5d6b39cc83d11a8d95d4d1cd1dae336b48bf4b , size : 12M , build_date : Fri, 03 Sep 2021 11:13:40 PDT    
linux-aws-docs-5.10.61-1.ph4.x86_64.rpm , sha256 : 8a81e1766e39417d0f8673de8dcd2c70f3d8fcd8dec2669e07fa0513979127d2 , size : 7.8M , build_date : Fri, 03 Sep 2021 11:13:40 PDT    
linux-aws-drivers-gpu-5.10.61-1.ph4.x86_64.rpm , sha256 : 4619367e8c509a0992ab90555dc194d7aec0c84cbf4f81612ba31655126ae6ac , size : 2.2M , build_date : Fri, 03 Sep 2021 11:13:40 PDT    
linux-aws-oprofile-5.10.61-1.ph4.x86_64.rpm , sha256 : 66471c6462f595a749583d1d3718f714c6c62e7fe5b409f9be1131a34815a06e , size : 38K , build_date : Fri, 03 Sep 2021 11:13:40 PDT    
linux-aws-sound-5.10.61-1.ph4.x86_64.rpm , sha256 : dfcb585374fcad8ef67464b03b29e756e7478d6fe1598f70419529b3e654520c , size : 252K , build_date : Fri, 03 Sep 2021 11:13:40 PDT    
linux-devel-5.10.61-1.ph4.x86_64.rpm , sha256 : c740057ca4eba44dfa5eea6416812f8dace44b4e2dff5a4d8e6775f5d72acd92 , size : 12M , build_date : Fri, 03 Sep 2021 11:13:46 PDT    
linux-docs-5.10.61-1.ph4.x86_64.rpm , sha256 : c9fd8dcbe6d28474925b1bf9d0ecabb5386a80d87e168c047ae133df6e3b159b , size : 7.9M , build_date : Fri, 03 Sep 2021 11:13:46 PDT    
linux-drivers-gpu-5.10.61-1.ph4.x86_64.rpm , sha256 : 49c0d150eaf11e4da3154663c91f586238895b297952b96854ba0aa992eff53b , size : 3.5M , build_date : Fri, 03 Sep 2021 11:13:46 PDT    
linux-drivers-intel-sgx-5.10.61-1.ph4.x86_64.rpm , sha256 : 8c54ecdf9163f1615c535c7310067658ac40c9a14d92e37556966c33b14457ce , size : 51K , build_date : Fri, 03 Sep 2021 11:13:46 PDT    
linux-drivers-sound-5.10.61-1.ph4.x86_64.rpm , sha256 : a3825ae20741d7fb3706a89bf05fbd8e62aa5c8f9325acf01cd3359e0ed0b336 , size : 610K , build_date : Fri, 03 Sep 2021 11:13:46 PDT    
linux-esx-5.10.61-1.ph4.x86_64.rpm , sha256 : daf3f8b9dd5a9999d4fd529f9c0fa81086f424c1ce57bb6d0e89f607074edaca , size : 12M , build_date : Fri, 03 Sep 2021 13:06:14 PDT    
linux-esx-devel-5.10.61-1.ph4.x86_64.rpm , sha256 : 3785326f9d0384b034b807f033b22d352d2bc8c48aa05e9331b4c4f1adff0382 , size : 11M , build_date : Fri, 03 Sep 2021 11:13:03 PDT    
linux-esx-docs-5.10.61-1.ph4.x86_64.rpm , sha256 : 3afee83c55b12a05baa39b85bb8128379d47e4a1c7bb92cace545b9836e0088f , size : 7.8M , build_date : Fri, 03 Sep 2021 11:13:03 PDT    
linux-oprofile-5.10.61-1.ph4.x86_64.rpm , sha256 : 3dd61e27f34cb12f7e548b905f5b77d82a2bc7c4d56549ad59e717a0836f2622 , size : 57K , build_date : Fri, 03 Sep 2021 11:13:46 PDT    
linux-python3-perf-5.10.61-1.ph4.x86_64.rpm , sha256 : c152e0c8b7e0bfd71b3df63f4f9e85c18aea6de03f2bbcdaf3b84937f7d4205d , size : 169K , build_date : Fri, 03 Sep 2021 11:13:46 PDT    
linux-rt-5.10.61-1.ph4.x86_64.rpm , sha256 : 1ac2c494721fca37b39dd6c4a35532e12160d44203a758c1842d1203f62878df , size : 28M , build_date : Fri, 03 Sep 2021 13:06:59 PDT    
linux-rt-devel-5.10.61-1.ph4.x86_64.rpm , sha256 : 3b25944e9b9afb91ee01238339f1991392ed13a549fdd8b67f9fc8165bccbadb , size : 12M , build_date : Fri, 03 Sep 2021 11:13:59 PDT    
linux-rt-docs-5.10.61-1.ph4.x86_64.rpm , sha256 : fb95f059d72b15aeb32aa847a99e390d0be5ea3534d6fb1f1abc49a903656150 , size : 7.8M , build_date : Fri, 03 Sep 2021 11:13:59 PDT    
linux-secure-5.10.61-1.ph4.x86_64.rpm , sha256 : 1e7e1932f83c35426f2f1752bb09d595d6ab1c87598cc8f195b43bb9b89baeb5 , size : 26M , build_date : Fri, 03 Sep 2021 13:06:53 PDT    
linux-secure-devel-5.10.61-1.ph4.x86_64.rpm , sha256 : ac20a80784ba9fcae4fe3c3aaffa2532fefcbbbaeeaf63c36b9f34811d5a7edb , size : 12M , build_date : Fri, 03 Sep 2021 11:13:03 PDT    
linux-secure-docs-5.10.61-1.ph4.x86_64.rpm , sha256 : a4493529c7d61f1b3d3e10bd2c97e2414d51e95904afa4d8c4ee4f1334856859 , size : 7.8M , build_date : Fri, 03 Sep 2021 11:13:03 PDT    
linux-tools-5.10.61-1.ph4.x86_64.rpm , sha256 : 84cf41180473a467c065eae14f751c365674f4dd825485e3449cba168a8f334d , size : 1.7M , build_date : Fri, 03 Sep 2021 11:13:46 PDT    
