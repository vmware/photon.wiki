# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0174    
Type : Security   
Severity : ['Important', 'Moderate', 'Low']    
Issued on : 2020-12-10   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'linux-esx', 'linux-rt', 'curl', 'linux-aws', 'linux-secure', 'linux'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
linux-esx - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']    
linux-rt - ['[CVE-2020-14381](https://nvd.nist.gov/vuln/detail/CVE-2020-14381)', '[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']    
curl - ['[CVE-2020-8286](https://nvd.nist.gov/vuln/detail/CVE-2020-8286)', '[CVE-2020-8285](https://nvd.nist.gov/vuln/detail/CVE-2020-8285)']    
linux-aws - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']    
linux-secure - ['[CVE-2020-14381](https://nvd.nist.gov/vuln/detail/CVE-2020-14381)', '[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']    
linux - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']    
### Moderate    
linux-esx - ['[CVE-2019-20908](https://nvd.nist.gov/vuln/detail/CVE-2019-20908)', '[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)', '[CVE-2020-27777](https://nvd.nist.gov/vuln/detail/CVE-2020-27777)', '[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)', '[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)']   
linux-rt - ['[CVE-2019-20908](https://nvd.nist.gov/vuln/detail/CVE-2019-20908)', '[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)', '[CVE-2020-27777](https://nvd.nist.gov/vuln/detail/CVE-2020-27777)', '[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)', '[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)']   
linux-secure - ['[CVE-2019-20908](https://nvd.nist.gov/vuln/detail/CVE-2019-20908)', '[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)', '[CVE-2020-27777](https://nvd.nist.gov/vuln/detail/CVE-2020-27777)', '[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)', '[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)']   
linux-aws - ['[CVE-2019-20908](https://nvd.nist.gov/vuln/detail/CVE-2019-20908)', '[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)', '[CVE-2020-27777](https://nvd.nist.gov/vuln/detail/CVE-2020-27777)', '[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)', '[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)']   
linux - ['[CVE-2019-20908](https://nvd.nist.gov/vuln/detail/CVE-2019-20908)', '[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)', '[CVE-2020-27777](https://nvd.nist.gov/vuln/detail/CVE-2020-27777)', '[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)', '[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)']   
### Low   
curl - ['[CVE-2020-8284](https://nvd.nist.gov/vuln/detail/CVE-2020-8284)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-esx', 'linux-rt', 'linux-aws', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-4.19.160-1.ph3.noarch.rpm , sha256 : 25f9b8152c7f47c6ced5f5d0a67554ad781d10b902c1a9846f9a44b63c7421bb , size : 1.4M , build_date : Wed, 09 Dec 2020 02:10:39 PST    
curl-7.61.1-9.ph3.x86_64.rpm , sha256 : 2bfdd9b8155362f75fb33237564325f86eb765a532194b70131d929e4131e3ab , size : 127K , build_date : Wed, 09 Dec 2020 02:16:45 PST    
curl-devel-7.61.1-9.ph3.x86_64.rpm , sha256 : 127e352d59fbe843c46e2fe91a68f4bbe971da165236a5abc544c436c3a044d1 , size : 688K , build_date : Wed, 09 Dec 2020 02:16:45 PST    
curl-libs-7.61.1-9.ph3.x86_64.rpm , sha256 : 5af51d15348e111b9bf480ae15db0c8db6cfb4da0851d300f65498e75035145d , size : 263K , build_date : Wed, 09 Dec 2020 02:16:45 PST    
linux-4.19.160-2.ph3.x86_64.rpm , sha256 : 59359de811bf366522d9e0d60b92d3fc9adeafcd1354db4a8bd55b2964a5c987 , size : 22M , build_date : Wed, 09 Dec 2020 03:52:32 PST    
linux-aws-4.19.160-1.ph3.x86_64.rpm , sha256 : 18f05a133cf0f89afaa789bb773162d3ff17030c0001249361a5ef119ad2c2ba , size : 17M , build_date : Wed, 09 Dec 2020 02:53:14 PST    
linux-aws-devel-4.19.160-1.ph3.x86_64.rpm , sha256 : a7ff108104a1abc64bb6a6c5d8464df6ea1f819a19346a05b8b7e15cc786022b , size : 16M , build_date : Wed, 09 Dec 2020 02:53:14 PST    
linux-aws-docs-4.19.160-1.ph3.x86_64.rpm , sha256 : 02920d7dd0e6b1a77c12a95aabaa6b47ecf0c67a62cecebb0d24e681477858fc , size : 8.2M , build_date : Wed, 09 Dec 2020 02:53:14 PST    
linux-aws-drivers-gpu-4.19.160-1.ph3.x86_64.rpm , sha256 : fa4d841a7a56934df3b24c35a279d877d43c3c17dd55099933ad0338e5ca2526 , size : 1.5M , build_date : Wed, 09 Dec 2020 02:53:14 PST    
linux-aws-hmacgen-4.19.160-1.ph3.x86_64.rpm , sha256 : b82cf90e79de42050bc9562f231129f4e5d054a50ee481494c45d4efa7ed4676 , size : 20K , build_date : Wed, 09 Dec 2020 02:53:14 PST    
linux-aws-oprofile-4.19.160-1.ph3.x86_64.rpm , sha256 : 7082a7085a2d33d1b54886bb0ae9dc96ceba53bf844033481f039fe71c9f6873 , size : 36K , build_date : Wed, 09 Dec 2020 02:53:14 PST    
linux-aws-sound-4.19.160-1.ph3.x86_64.rpm , sha256 : 735b1de804c0497d3dba41cf09510c73353a05f2f8162e7bcc4c382bc7bbb661 , size : 243K , build_date : Wed, 09 Dec 2020 02:53:14 PST    
linux-devel-4.19.160-2.ph3.x86_64.rpm , sha256 : fe97eb9307520b807c5c19257c0cbe5fbd66e16884f8a273397baef823bc0d60 , size : 13M , build_date : Wed, 09 Dec 2020 02:57:50 PST    
linux-docs-4.19.160-2.ph3.x86_64.rpm , sha256 : 16e6750f783de100abab9dc2513adffebbeaec4592dd8edc26e69f5caa0dab6f , size : 8.3M , build_date : Wed, 09 Dec 2020 02:57:50 PST    
linux-drivers-gpu-4.19.160-2.ph3.x86_64.rpm , sha256 : ba461b9031ac41516ed0e2995ec0abd0271003302c373c04d3f4b5ebad81b0c1 , size : 1.5M , build_date : Wed, 09 Dec 2020 02:57:50 PST    
linux-drivers-intel-sgx-4.19.160-2.ph3.x86_64.rpm , sha256 : 361d7aa3f41989ebe56c426720818561b248067735c0a05e0118b5bea516992c , size : 48K , build_date : Wed, 09 Dec 2020 02:57:50 PST    
linux-drivers-sound-4.19.160-2.ph3.x86_64.rpm , sha256 : c38539a09f31fdef234d7ef36a9acc5640752a81412d4a9da0a933c93dc5f680 , size : 540K , build_date : Wed, 09 Dec 2020 02:57:50 PST    
linux-esx-4.19.160-1.ph3.x86_64.rpm , sha256 : 8214e9cd25dc0c86596d4cdd38375337227d2eb80a89ed82ba5f6a5cfcc8baf9 , size : 11M , build_date : Wed, 09 Dec 2020 03:52:07 PST    
linux-esx-devel-4.19.160-1.ph3.x86_64.rpm , sha256 : 605b4a940c58b194ceef47015b877f7c2da64ed70ed22146db5d987ddd77e859 , size : 12M , build_date : Wed, 09 Dec 2020 02:48:46 PST    
linux-esx-docs-4.19.160-1.ph3.x86_64.rpm , sha256 : 4e22e1f137bb8a88db22ea2755097a148707b82d796d26cf1d4f4b10ed0c2cf8 , size : 8.2M , build_date : Wed, 09 Dec 2020 02:48:46 PST    
linux-esx-hmacgen-4.19.160-1.ph3.x86_64.rpm , sha256 : 18670ce7c6e532d8ffe6898c4f652f2dce99ea356545d7c3aa954a96941b0df9 , size : 35K , build_date : Wed, 09 Dec 2020 02:48:46 PST    
linux-hmacgen-4.19.160-2.ph3.x86_64.rpm , sha256 : e014ba92b82d7cbf9d762542aae18208fd41420f301f9d979d9671bcdbb50a83 , size : 38K , build_date : Wed, 09 Dec 2020 02:57:50 PST    
linux-oprofile-4.19.160-2.ph3.x86_64.rpm , sha256 : 53a2e3d318adf46aedd66838571110217419749e3588b49cd0b01e360ffb81f6 , size : 53K , build_date : Wed, 09 Dec 2020 02:57:50 PST    
linux-python3-perf-4.19.160-2.ph3.x86_64.rpm , sha256 : 310f1ca31d277a673688c106531aebd250b8bf89251145aee4ebf48656260961 , size : 160K , build_date : Wed, 09 Dec 2020 02:57:50 PST    
linux-rt-4.19.160-1.ph3.x86_64.rpm , sha256 : 0d8099e08c379dc8309821a298a258936d6c4f5197aab1e3dd0a009b0d2b3bf4 , size : 21M , build_date : Wed, 09 Dec 2020 02:51:59 PST    
linux-rt-devel-4.19.160-1.ph3.x86_64.rpm , sha256 : 967ee3a4a8ee62d3462df43397236f5ac752b3eb2dbf604e3024cc143027c6d4 , size : 13M , build_date : Wed, 09 Dec 2020 02:51:59 PST    
linux-rt-docs-4.19.160-1.ph3.x86_64.rpm , sha256 : 2ad2e13a30ca48417a3444da92d057c84f1388ae2e4a64aee1a19d71f81657a7 , size : 8.2M , build_date : Wed, 09 Dec 2020 02:51:59 PST    
linux-secure-4.19.160-1.ph3.x86_64.rpm , sha256 : a1db4e736aa067cf7b9e0e7793a1b6022731e24a36e2d1c9db4ede5b9486c361 , size : 23M , build_date : Wed, 09 Dec 2020 03:53:28 PST    
linux-secure-devel-4.19.160-1.ph3.x86_64.rpm , sha256 : 4cbc01e03cd6a7b35da9b76096524f66cec74682a8eb62fe0c87b1c639e9d9c6 , size : 13M , build_date : Wed, 09 Dec 2020 02:52:13 PST    
linux-secure-docs-4.19.160-1.ph3.x86_64.rpm , sha256 : 20afaa1783c0d18b3fb8f12d0bdbe2abdb04aa140360cd54250eba70b500678f , size : 8.2M , build_date : Wed, 09 Dec 2020 02:52:13 PST    
linux-secure-hmacgen-4.19.160-1.ph3.x86_64.rpm , sha256 : a90c31b18bb7c0cf0c84a7615749d63747a0160b46e0454460d2a19f1f644c56 , size : 27K , build_date : Wed, 09 Dec 2020 02:52:13 PST    
linux-secure-lkcm-4.19.160-1.ph3.x86_64.rpm , sha256 : f47f32f95d0185d0334da5653bcfb5ced42acee4ae54ddcad2954b80d706321b , size : 29K , build_date : Wed, 09 Dec 2020 02:52:13 PST    
linux-tools-4.19.160-2.ph3.x86_64.rpm , sha256 : dd9a5da759a9fca5618c96609db98f2de5096634a69ed11dbc5b53380499f830 , size : 9.8M , build_date : Wed, 09 Dec 2020 02:57:50 PST    
