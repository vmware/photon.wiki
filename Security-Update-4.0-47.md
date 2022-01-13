



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0047
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2021-06-16
  
Affected Release: 4.0

## Details
  
Updates of ['lz4', 'linux-secure', 'salt3', 'linux', 'python3-Pygments', 'linux-rt', 'linux-aws'] packages of Photon OS 
have been released.
## Affected Packages

### Critical
  
lz4 - ['[CVE-2021-3520](https://nvd.nist.gov/vuln/detail/CVE-2021-3520)']

### Important
  
linux-secure - ['[CVE-2021-31440](https://nvd.nist.gov/vuln/detail/CVE-2021-31440)', 
'[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']
  
salt3 - ['[CVE-2020-35662](https://nvd.nist.gov/vuln/detail/CVE-2020-35662)', 
'[CVE-2020-28243](https://nvd.nist.gov/vuln/detail/CVE-2020-28243)', 
'[CVE-2021-31607](https://nvd.nist.gov/vuln/detail/CVE-2021-31607)', 
'[CVE-2021-25315](https://nvd.nist.gov/vuln/detail/CVE-2021-25315)', 
'[CVE-2021-3144](https://nvd.nist.gov/vuln/detail/CVE-2021-3144)', 
'[CVE-2021-25283](https://nvd.nist.gov/vuln/detail/CVE-2021-25283)', 
'[CVE-2021-25281](https://nvd.nist.gov/vuln/detail/CVE-2021-25281)', 
'[CVE-2020-28972](https://nvd.nist.gov/vuln/detail/CVE-2020-28972)', 
'[CVE-2021-3197](https://nvd.nist.gov/vuln/detail/CVE-2021-3197)']
  
linux - ['[CVE-2021-31440](https://nvd.nist.gov/vuln/detail/CVE-2021-31440)', 
'[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']
  
python3-Pygments - ['[CVE-2021-20270](https://nvd.nist.gov/vuln/detail/CVE-2021-20270)', 
'[CVE-2021-27291](https://nvd.nist.gov/vuln/detail/CVE-2021-27291)']
  
linux-rt - ['[CVE-2021-31440](https://nvd.nist.gov/vuln/detail/CVE-2021-31440)', 
'[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']
  
linux-aws - ['[CVE-2021-31440](https://nvd.nist.gov/vuln/detail/CVE-2021-31440)', 
'[CVE-2021-32399](https://nvd.nist.gov/vuln/detail/CVE-2021-32399)']

### Moderate
  
linux-secure - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)', 
'[CVE-2021-3543](https://nvd.nist.gov/vuln/detail/CVE-2021-3543)']
  
salt3 - ['[CVE-2021-25284](https://nvd.nist.gov/vuln/detail/CVE-2021-25284)', 
'[CVE-2021-25282](https://nvd.nist.gov/vuln/detail/CVE-2021-25282)', 
'[CVE-2021-3148](https://nvd.nist.gov/vuln/detail/CVE-2021-3148)']
  
linux - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)', 
'[CVE-2021-3543](https://nvd.nist.gov/vuln/detail/CVE-2021-3543)']
  
linux-rt - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)', 
'[CVE-2021-3543](https://nvd.nist.gov/vuln/detail/CVE-2021-3543)']
  
linux-aws - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)', 
'[CVE-2021-3543](https://nvd.nist.gov/vuln/detail/CVE-2021-3543)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux', 'linux-rt', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
lz4-1.9.2-2.ph4.x86_64.rpm | size : 140K , sha256 : 3b4fc3203e32ba87c7f207ae240ab79c2d6f00126c078d883872514835dee7c5 , 
build time : Wed, 16 Jun 2021 02:53:20 UTC
  
lz4-devel-1.9.2-2.ph4.x86_64.rpm | size : 112K , sha256 : 
6377956342223c033398526d06e77542c347a3e28c6e5527046c1123aac4415b , build time : Wed, 16 Jun 2021 02:53:20 UTC
  
linux-secure-5.10.42-1.ph4.x86_64.rpm | size : 26M , sha256 : 
8259d42883cc66b7fc94bdad78b6c341437a0657597e72d79ae5afd5bb78a998 , build time : Wed, 16 Jun 2021 04:38:45 UTC
  
linux-secure-docs-5.10.42-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
bb0dd10739dfebde0d5b8620395a6c9a3adc6fc5a6a297bde6cea20f1b0229ff , build time : Wed, 16 Jun 2021 02:53:36 UTC
  
linux-secure-devel-5.10.42-1.ph4.x86_64.rpm | size : 12M , sha256 : 
e53b2ccace4e1cee6b2bbf9dbb2551df884560beabef2775f28ed0449645d3c8 , build time : Wed, 16 Jun 2021 02:53:36 UTC
  
linux-secure-5.10.42-1.ph4.x86_64.rpm | size : 26M , sha256 : 
8259d42883cc66b7fc94bdad78b6c341437a0657597e72d79ae5afd5bb78a998 , build time : Wed, 16 Jun 2021 04:38:45 UTC
  
linux-secure-docs-5.10.42-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
bb0dd10739dfebde0d5b8620395a6c9a3adc6fc5a6a297bde6cea20f1b0229ff , build time : Wed, 16 Jun 2021 02:53:36 UTC
  
linux-secure-devel-5.10.42-1.ph4.x86_64.rpm | size : 12M , sha256 : 
e53b2ccace4e1cee6b2bbf9dbb2551df884560beabef2775f28ed0449645d3c8 , build time : Wed, 16 Jun 2021 02:53:36 UTC
  
salt3-cloud-3003-1.ph4.noarch.rpm | size : 16K , sha256 : 
633b1b0101db3a47c35a91f66bc10ac89df731f7868dd7ab745613c269b697a0 , build time : Wed, 16 Jun 2021 02:59:09 UTC
  
salt3-master-3003-1.ph4.noarch.rpm | size : 3.2M , sha256 : 
32a9571f5bdb992fb853b38d6c7aa072ad9b1b10e3b0c396a9cb270fcb548eef , build time : Wed, 16 Jun 2021 02:59:09 UTC
  
salt3-minion-3003-1.ph4.noarch.rpm | size : 28K , sha256 : 
ba5cd8525527bc813822798e953b762a6e14013e98e9a680fd53a95da81dc887 , build time : Wed, 16 Jun 2021 02:59:09 UTC
  
salt3-syndic-3003-1.ph4.noarch.rpm | size : 12K , sha256 : 
f6b2e637b663cc3e18050555d3ea69111ac6b06aed2fa7f16b32e32ef2974d78 , build time : Wed, 16 Jun 2021 02:58:40 UTC
  
salt3-api-3003-1.ph4.noarch.rpm | size : 12K , sha256 : 40793b40f9795d21cecd5598835e82f1873edc56bd91ae424cc74cda86fe7aa7
 , build time : Wed, 16 Jun 2021 02:58:40 UTC
  
salt3-cloud-3003-1.ph4.noarch.rpm | size : 16K , sha256 : 
20f38e541ffc13e4ab1c3059a9cdcf423e30c065e782e2f201945ff59806d28e , build time : Wed, 16 Jun 2021 02:58:40 UTC
  
salt3-ssh-3003-1.ph4.noarch.rpm | size : 16K , sha256 : 1e625ada48c0bd50a9aa85de64690a30848df516f2b747e9e75f04692ffafa33
 , build time : Wed, 16 Jun 2021 02:58:40 UTC
  
salt3-proxy-3003-1.ph4.noarch.rpm | size : 12K , sha256 : 
ec7a0edb8ab205c370559ae32c8731b68dea5f14eb2300ef28a7169c81297b3c , build time : Wed, 16 Jun 2021 02:59:09 UTC
  
salt3-spm-3003-1.ph4.noarch.rpm | size : 12K , sha256 : cce9dbd5f16c5c0125d39da7be75bb5182c9c500bd6aa0142d357e6d1f268a5e
 , build time : Wed, 16 Jun 2021 02:59:09 UTC
  
salt3-cloud-3003-1.ph4.noarch.rpm | size : 16K , sha256 : 
633b1b0101db3a47c35a91f66bc10ac89df731f7868dd7ab745613c269b697a0 , build time : Wed, 16 Jun 2021 02:59:09 UTC
  
salt3-master-3003-1.ph4.noarch.rpm | size : 3.2M , sha256 : 
32a9571f5bdb992fb853b38d6c7aa072ad9b1b10e3b0c396a9cb270fcb548eef , build time : Wed, 16 Jun 2021 02:59:09 UTC
  
salt3-minion-3003-1.ph4.noarch.rpm | size : 28K , sha256 : 
ba5cd8525527bc813822798e953b762a6e14013e98e9a680fd53a95da81dc887 , build time : Wed, 16 Jun 2021 02:59:09 UTC
  
salt3-syndic-3003-1.ph4.noarch.rpm | size : 12K , sha256 : 
f6b2e637b663cc3e18050555d3ea69111ac6b06aed2fa7f16b32e32ef2974d78 , build time : Wed, 16 Jun 2021 02:58:40 UTC
  
salt3-api-3003-1.ph4.noarch.rpm | size : 12K , sha256 : 40793b40f9795d21cecd5598835e82f1873edc56bd91ae424cc74cda86fe7aa7
 , build time : Wed, 16 Jun 2021 02:58:40 UTC
  
salt3-cloud-3003-1.ph4.noarch.rpm | size : 16K , sha256 : 
20f38e541ffc13e4ab1c3059a9cdcf423e30c065e782e2f201945ff59806d28e , build time : Wed, 16 Jun 2021 02:58:40 UTC
  
salt3-ssh-3003-1.ph4.noarch.rpm | size : 16K , sha256 : 1e625ada48c0bd50a9aa85de64690a30848df516f2b747e9e75f04692ffafa33
 , build time : Wed, 16 Jun 2021 02:58:40 UTC
  
salt3-proxy-3003-1.ph4.noarch.rpm | size : 12K , sha256 : 
ec7a0edb8ab205c370559ae32c8731b68dea5f14eb2300ef28a7169c81297b3c , build time : Wed, 16 Jun 2021 02:59:09 UTC
  
salt3-spm-3003-1.ph4.noarch.rpm | size : 12K , sha256 : cce9dbd5f16c5c0125d39da7be75bb5182c9c500bd6aa0142d357e6d1f268a5e
 , build time : Wed, 16 Jun 2021 02:59:09 UTC
  
linux-tools-5.10.42-1.ph4.aarch64.rpm | size : 1.4M , sha256 : 
899d196bc7577724e73a5feecab7e34603723ed8d74c4848c4ecdfde83b3e6c2 , build time : Wed, 16 Jun 2021 02:55:23 UTC
  
linux-docs-5.10.42-1.ph4.aarch64.rpm | size : 7.8M , sha256 : 
6c4d44090bec6bccd8be9c8946b095cfcc1f073434607d3ac63e3053514a224d , build time : Wed, 16 Jun 2021 02:55:23 UTC
  
linux-devel-5.10.42-1.ph4.aarch64.rpm | size : 11M , sha256 : 
8dff6aedc59383df716365c5fd1978ab974236a3ed556337b8f623eb9b4335dd , build time : Wed, 16 Jun 2021 02:55:23 UTC
  
linux-drivers-gpu-5.10.42-1.ph4.aarch64.rpm | size : 684K , sha256 : 
ed2b2407e180a164dcfecb1cd19d7db40f3ab86c50a41d9582528b5889b03655 , build time : Wed, 16 Jun 2021 02:55:23 UTC
  
linux-drivers-sound-5.10.42-1.ph4.x86_64.rpm | size : 612K , sha256 : 
9479bdef2a3104239a13800a311e6fd9e6dc186800a430c18dfd1cf566cd5c8d , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-drivers-intel-sgx-5.10.42-1.ph4.x86_64.rpm | size : 52K , sha256 : 
205ddef0fa4ed2298e0c9f80ff072b189f205c57f3fdb47cad0fe6bf680d0218 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-oprofile-5.10.42-1.ph4.x86_64.rpm | size : 60K , sha256 : 
87ec1ea3e9aaad7c931a0ba8c1965f988d7efd03ebeb2516ae42bc44f0f20307 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-tools-5.10.42-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
329bdcc63c1beda6ddac7c105168ef7c5b50043a40b04d5e64a02bbc8857dbcf , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-python3-perf-5.10.42-1.ph4.x86_64.rpm | size : 168K , sha256 : 
3b84e94309a6cdfbc93d587d1bea527f2eb2a1e68caf4868cc5830c256c69380 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-tools-5.10.42-1.ph4.aarch64.rpm | size : 1.4M , sha256 : 
899d196bc7577724e73a5feecab7e34603723ed8d74c4848c4ecdfde83b3e6c2 , build time : Wed, 16 Jun 2021 02:55:23 UTC
  
linux-docs-5.10.42-1.ph4.aarch64.rpm | size : 7.8M , sha256 : 
6c4d44090bec6bccd8be9c8946b095cfcc1f073434607d3ac63e3053514a224d , build time : Wed, 16 Jun 2021 02:55:23 UTC
  
linux-devel-5.10.42-1.ph4.aarch64.rpm | size : 11M , sha256 : 
8dff6aedc59383df716365c5fd1978ab974236a3ed556337b8f623eb9b4335dd , build time : Wed, 16 Jun 2021 02:55:23 UTC
  
linux-drivers-gpu-5.10.42-1.ph4.aarch64.rpm | size : 684K , sha256 : 
ed2b2407e180a164dcfecb1cd19d7db40f3ab86c50a41d9582528b5889b03655 , build time : Wed, 16 Jun 2021 02:55:23 UTC
  
linux-drivers-sound-5.10.42-1.ph4.x86_64.rpm | size : 612K , sha256 : 
9479bdef2a3104239a13800a311e6fd9e6dc186800a430c18dfd1cf566cd5c8d , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-drivers-intel-sgx-5.10.42-1.ph4.x86_64.rpm | size : 52K , sha256 : 
205ddef0fa4ed2298e0c9f80ff072b189f205c57f3fdb47cad0fe6bf680d0218 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-oprofile-5.10.42-1.ph4.x86_64.rpm | size : 60K , sha256 : 
87ec1ea3e9aaad7c931a0ba8c1965f988d7efd03ebeb2516ae42bc44f0f20307 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-tools-5.10.42-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 
329bdcc63c1beda6ddac7c105168ef7c5b50043a40b04d5e64a02bbc8857dbcf , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-python3-perf-5.10.42-1.ph4.x86_64.rpm | size : 168K , sha256 : 
3b84e94309a6cdfbc93d587d1bea527f2eb2a1e68caf4868cc5830c256c69380 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
python3-Pygments-2.9.0-1.ph4.noarch.rpm | size : 1.5M , sha256 : 
79a7b385c2d77a4b83a7d1ebc02cbb0ebc43deba3c2920722bff06b4abff7789 , build time : Wed, 16 Jun 2021 02:53:32 UTC
  
linux-rt-5.10.42-1.ph4.x86_64.rpm | size : 28M , sha256 : 
2a94c81d94b30006315846758364c7b1cbdc24bf41b696482b49b92854e86969 , build time : Wed, 16 Jun 2021 04:36:24 UTC
  
linux-rt-docs-5.10.42-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
645a44b7ed06d0171a421c6b8d392bf9974643f6a5be41dcd605b52aa119ae5d , build time : Wed, 16 Jun 2021 02:54:41 UTC
  
linux-rt-devel-5.10.42-1.ph4.x86_64.rpm | size : 12M , sha256 : 
3544d3a879bfa1adfb989e7b0c3925266e8685a6fee0110c5a65b68387e111f4 , build time : Wed, 16 Jun 2021 02:54:41 UTC
  
linux-rt-5.10.42-1.ph4.x86_64.rpm | size : 28M , sha256 : 
2a94c81d94b30006315846758364c7b1cbdc24bf41b696482b49b92854e86969 , build time : Wed, 16 Jun 2021 04:36:24 UTC
  
linux-rt-docs-5.10.42-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
645a44b7ed06d0171a421c6b8d392bf9974643f6a5be41dcd605b52aa119ae5d , build time : Wed, 16 Jun 2021 02:54:41 UTC
  
linux-rt-devel-5.10.42-1.ph4.x86_64.rpm | size : 12M , sha256 : 
3544d3a879bfa1adfb989e7b0c3925266e8685a6fee0110c5a65b68387e111f4 , build time : Wed, 16 Jun 2021 02:54:41 UTC
  
linux-aws-5.10.42-1.ph4.x86_64.rpm | size : 23M , sha256 : 
2a5f66573644470372eee1de5a6661b8dec707c5ab2b7b81b496c095a502bbab , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-aws-docs-5.10.42-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
00700b2493f033031dd3930058f15f1db642cd78913dd2918612d530b42f9a2c , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-aws-devel-5.10.42-1.ph4.x86_64.rpm | size : 12M , sha256 : 
8cf283b0a00efa8a2cc03662ad6d1a9fb331b7813a3b3afe40627ee96ffe3289 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-aws-drivers-gpu-5.10.42-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
a82bd1fafd3b0d2902f847c46461c77d02aceba241fe6df2e2cfd6aa1b5d55f7 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-aws-sound-5.10.42-1.ph4.x86_64.rpm | size : 252K , sha256 : 
109c883820d43dfd99ade187b7d11507215afdfcb1dad2f8d0584c387747bf73 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-aws-oprofile-5.10.42-1.ph4.x86_64.rpm | size : 40K , sha256 : 
9d5b702ec3ad1f30753857169c5b6debee6cc02b9f6b14102679dda8f20d7268 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-aws-5.10.42-1.ph4.x86_64.rpm | size : 23M , sha256 : 
2a5f66573644470372eee1de5a6661b8dec707c5ab2b7b81b496c095a502bbab , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-aws-docs-5.10.42-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 
00700b2493f033031dd3930058f15f1db642cd78913dd2918612d530b42f9a2c , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-aws-devel-5.10.42-1.ph4.x86_64.rpm | size : 12M , sha256 : 
8cf283b0a00efa8a2cc03662ad6d1a9fb331b7813a3b3afe40627ee96ffe3289 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-aws-drivers-gpu-5.10.42-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 
a82bd1fafd3b0d2902f847c46461c77d02aceba241fe6df2e2cfd6aa1b5d55f7 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-aws-sound-5.10.42-1.ph4.x86_64.rpm | size : 252K , sha256 : 
109c883820d43dfd99ade187b7d11507215afdfcb1dad2f8d0584c387747bf73 , build time : Wed, 16 Jun 2021 02:54:33 UTC
  
linux-aws-oprofile-5.10.42-1.ph4.x86_64.rpm | size : 40K , sha256 : 
9d5b702ec3ad1f30753857169c5b6debee6cc02b9f6b14102679dda8f20d7268 , build time : Wed, 16 Jun 2021 02:54:33 UTC
