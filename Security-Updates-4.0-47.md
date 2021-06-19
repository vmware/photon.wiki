# [Critical] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2021-4.0-0047    
Type : Security   
Severity : ['Critical', 'Important', 'Moderate']    
Issued on : 2021-06-16   
Affected Versions : Photon OS 4.0    
   
## Details   
An update of {'linux-rt', 'linux-aws', 'linux-secure', 'salt3', 'python3-Pygments', 'linux', 'lz4'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Critical    
salt3 - ['[CVE-2021-3197](https://nvd.nist.gov/vuln/detail/CVE-2021-3197)', '[CVE-2021-25281](https://nvd.nist.gov/vuln/detail/CVE-2021-25281)', '[CVE-2021-25283](https://nvd.nist.gov/vuln/detail/CVE-2021-25283)', '[CVE-2021-3144](https://nvd.nist.gov/vuln/detail/CVE-2021-3144)', '[CVE-2021-25282](https://nvd.nist.gov/vuln/detail/CVE-2021-25282)', '[CVE-2021-3148](https://nvd.nist.gov/vuln/detail/CVE-2021-3148)']    
lz4 - ['[CVE-2021-3520](https://nvd.nist.gov/vuln/detail/CVE-2021-3520)']    
### Important    
linux-rt - ['[CVE-2021-31440](https://nvd.nist.gov/vuln/detail/CVE-2021-31440)', '[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']    
linux-aws - ['[CVE-2021-31440](https://nvd.nist.gov/vuln/detail/CVE-2021-31440)', '[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']    
linux-secure - ['[CVE-2021-31440](https://nvd.nist.gov/vuln/detail/CVE-2021-31440)', '[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']    
salt3 - ['[CVE-2021-31607](https://nvd.nist.gov/vuln/detail/CVE-2021-31607)', '[CVE-2020-28243](https://nvd.nist.gov/vuln/detail/CVE-2020-28243)', '[CVE-2020-35662](https://nvd.nist.gov/vuln/detail/CVE-2020-35662)', '[CVE-2021-25315](https://nvd.nist.gov/vuln/detail/CVE-2021-25315)']    
python3-Pygments - ['[CVE-2021-20270](https://nvd.nist.gov/vuln/detail/CVE-2021-20270)', '[CVE-2021-27291](https://nvd.nist.gov/vuln/detail/CVE-2021-27291)']    
linux - ['[CVE-2021-31440](https://nvd.nist.gov/vuln/detail/CVE-2021-31440)', '[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']    
### Moderate    
linux-rt - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']   
linux-aws - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']   
linux-secure - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']   
salt3 - ['[CVE-2021-25284](https://nvd.nist.gov/vuln/detail/CVE-2021-25284)', '[CVE-2020-28972](https://nvd.nist.gov/vuln/detail/CVE-2020-28972)']   
linux - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
Note: For packages ['linux-rt', 'linux-aws', 'linux-secure', 'linux'] after updating, a reboot is required for taking effect.   
## Updated Packages Information    
linux-api-headers-5.10.42-1.ph4.noarch.rpm , sha256 : 6c92eec6cbbac0313e0824e9c21a5240fad8e9f84e2d4f0713bbc856b618963e , size : 1.3M , build_date : Tue, 15 Jun 2021 19:52:12 PDT    
python3-Pygments-2.9.0-1.ph4.noarch.rpm , sha256 : 79a7b385c2d77a4b83a7d1ebc02cbb0ebc43deba3c2920722bff06b4abff7789 , size : 1.5M , build_date : Tue, 15 Jun 2021 19:53:32 PDT    
salt3-3003-1.ph4.noarch.rpm , sha256 : 4141ec5fcc6dc83caca346e0eff785b7f958c3df2db2a87f749206315ab6b26c , size : 9.4M , build_date : Tue, 15 Jun 2021 19:58:40 PDT    
salt3-api-3003-1.ph4.noarch.rpm , sha256 : 40793b40f9795d21cecd5598835e82f1873edc56bd91ae424cc74cda86fe7aa7 , size : 9.9K , build_date : Tue, 15 Jun 2021 19:58:40 PDT    
salt3-cloud-3003-1.ph4.noarch.rpm , sha256 : 20f38e541ffc13e4ab1c3059a9cdcf423e30c065e782e2f201945ff59806d28e , size : 14K , build_date : Tue, 15 Jun 2021 19:58:40 PDT    
salt3-master-3003-1.ph4.noarch.rpm , sha256 : d0e3e5dd17464b0d3bfc68e15b1def147f903a97ddd6903f71ed692603f0611b , size : 3.2M , build_date : Tue, 15 Jun 2021 19:58:40 PDT    
salt3-minion-3003-1.ph4.noarch.rpm , sha256 : 823614c38e98953718868cd0e8e4e022472b4890d2ff940d4cb16b74619ee8a4 , size : 26K , build_date : Tue, 15 Jun 2021 19:58:40 PDT    
salt3-proxy-3003-1.ph4.noarch.rpm , sha256 : 849407835438c577381056078ec9b287beb4ffcdd553f78898e72df3093ace35 , size : 9.7K , build_date : Tue, 15 Jun 2021 19:58:40 PDT    
salt3-spm-3003-1.ph4.noarch.rpm , sha256 : 25eb243df106bc278e24f6d331a5cd9a1b8ab808a021008536e0e5f064cfe5e8 , size : 9.7K , build_date : Tue, 15 Jun 2021 19:58:40 PDT    
salt3-ssh-3003-1.ph4.noarch.rpm , sha256 : 1e625ada48c0bd50a9aa85de64690a30848df516f2b747e9e75f04692ffafa33 , size : 13K , build_date : Tue, 15 Jun 2021 19:58:40 PDT    
salt3-syndic-3003-1.ph4.noarch.rpm , sha256 : f6b2e637b663cc3e18050555d3ea69111ac6b06aed2fa7f16b32e32ef2974d78 , size : 10K , build_date : Tue, 15 Jun 2021 19:58:40 PDT    
linux-5.10.42-1.ph4.x86_64.rpm , sha256 : 1552feeb20778bd1b75bb7cd225f6e6ec0c50750b400d27decab97290ae7e090 , size : 29M , build_date : Tue, 15 Jun 2021 21:38:05 PDT    
linux-aws-5.10.42-1.ph4.x86_64.rpm , sha256 : 2a5f66573644470372eee1de5a6661b8dec707c5ab2b7b81b496c095a502bbab , size : 23M , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-aws-devel-5.10.42-1.ph4.x86_64.rpm , sha256 : 8cf283b0a00efa8a2cc03662ad6d1a9fb331b7813a3b3afe40627ee96ffe3289 , size : 12M , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-aws-docs-5.10.42-1.ph4.x86_64.rpm , sha256 : 00700b2493f033031dd3930058f15f1db642cd78913dd2918612d530b42f9a2c , size : 7.8M , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-aws-drivers-gpu-5.10.42-1.ph4.x86_64.rpm , sha256 : a82bd1fafd3b0d2902f847c46461c77d02aceba241fe6df2e2cfd6aa1b5d55f7 , size : 2.2M , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-aws-oprofile-5.10.42-1.ph4.x86_64.rpm , sha256 : 9d5b702ec3ad1f30753857169c5b6debee6cc02b9f6b14102679dda8f20d7268 , size : 38K , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-aws-sound-5.10.42-1.ph4.x86_64.rpm , sha256 : 109c883820d43dfd99ade187b7d11507215afdfcb1dad2f8d0584c387747bf73 , size : 251K , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-devel-5.10.42-1.ph4.x86_64.rpm , sha256 : 60feb0b9af451d62ec2d822cff8531c4be9944211b93e805adef7448234b5fa2 , size : 12M , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-docs-5.10.42-1.ph4.x86_64.rpm , sha256 : 21e6a74a9f27fcd4a994c695efac7c6043eb3dfe16feaf3229fe1eb65335ffd1 , size : 7.8M , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-drivers-gpu-5.10.42-1.ph4.x86_64.rpm , sha256 : 3809477d528cf81245245c69e1fff8fb64030ab9f563f346876ae0259f62bd0f , size : 3.5M , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-drivers-intel-sgx-5.10.42-1.ph4.x86_64.rpm , sha256 : 205ddef0fa4ed2298e0c9f80ff072b189f205c57f3fdb47cad0fe6bf680d0218 , size : 51K , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-drivers-sound-5.10.42-1.ph4.x86_64.rpm , sha256 : 9479bdef2a3104239a13800a311e6fd9e6dc186800a430c18dfd1cf566cd5c8d , size : 609K , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-esx-5.10.42-1.ph4.x86_64.rpm , sha256 : 02b72c974133dc08bfaccfc5ecab5cf680460b7d1cfb6249acace78a1ec9762a , size : 12M , build_date : Tue, 15 Jun 2021 21:38:07 PDT    
linux-esx-devel-5.10.42-1.ph4.x86_64.rpm , sha256 : 2f69c197c3952572e9c9c17fea127356ab34d240398d2093f326bc5092bebf9b , size : 11M , build_date : Tue, 15 Jun 2021 19:54:22 PDT    
linux-esx-docs-5.10.42-1.ph4.x86_64.rpm , sha256 : f573e4640b7e17df65497f7d48f57cf829a90a8f827e506a4079e36a8e3800e4 , size : 7.8M , build_date : Tue, 15 Jun 2021 19:54:22 PDT    
linux-oprofile-5.10.42-1.ph4.x86_64.rpm , sha256 : 87ec1ea3e9aaad7c931a0ba8c1965f988d7efd03ebeb2516ae42bc44f0f20307 , size : 57K , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-python3-perf-5.10.42-1.ph4.x86_64.rpm , sha256 : 3b84e94309a6cdfbc93d587d1bea527f2eb2a1e68caf4868cc5830c256c69380 , size : 168K , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
linux-rt-5.10.42-1.ph4.x86_64.rpm , sha256 : 2a94c81d94b30006315846758364c7b1cbdc24bf41b696482b49b92854e86969 , size : 28M , build_date : Tue, 15 Jun 2021 21:36:24 PDT    
linux-rt-devel-5.10.42-1.ph4.x86_64.rpm , sha256 : 3544d3a879bfa1adfb989e7b0c3925266e8685a6fee0110c5a65b68387e111f4 , size : 12M , build_date : Tue, 15 Jun 2021 19:54:41 PDT    
linux-rt-docs-5.10.42-1.ph4.x86_64.rpm , sha256 : 645a44b7ed06d0171a421c6b8d392bf9974643f6a5be41dcd605b52aa119ae5d , size : 7.8M , build_date : Tue, 15 Jun 2021 19:54:41 PDT    
linux-secure-5.10.42-1.ph4.x86_64.rpm , sha256 : 8259d42883cc66b7fc94bdad78b6c341437a0657597e72d79ae5afd5bb78a998 , size : 26M , build_date : Tue, 15 Jun 2021 21:38:45 PDT    
linux-secure-devel-5.10.42-1.ph4.x86_64.rpm , sha256 : e53b2ccace4e1cee6b2bbf9dbb2551df884560beabef2775f28ed0449645d3c8 , size : 12M , build_date : Tue, 15 Jun 2021 19:53:36 PDT    
linux-secure-docs-5.10.42-1.ph4.x86_64.rpm , sha256 : bb0dd10739dfebde0d5b8620395a6c9a3adc6fc5a6a297bde6cea20f1b0229ff , size : 7.8M , build_date : Tue, 15 Jun 2021 19:53:36 PDT    
linux-tools-5.10.42-1.ph4.x86_64.rpm , sha256 : 329bdcc63c1beda6ddac7c105168ef7c5b50043a40b04d5e64a02bbc8857dbcf , size : 1.7M , build_date : Tue, 15 Jun 2021 19:54:33 PDT    
lz4-1.9.2-2.ph4.x86_64.rpm , sha256 : 3b4fc3203e32ba87c7f207ae240ab79c2d6f00126c078d883872514835dee7c5 , size : 140K , build_date : Tue, 15 Jun 2021 19:53:20 PDT    
lz4-devel-1.9.2-2.ph4.x86_64.rpm , sha256 : 6377956342223c033398526d06e77542c347a3e28c6e5527046c1123aac4415b , size : 110K , build_date : Tue, 15 Jun 2021 19:53:20 PDT    

