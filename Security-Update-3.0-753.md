



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-3.0-0753
  
Type            : Security
  
Severity        : ['Important']
  
Issue date      : 2024-04-29
  
Affected Release: 3.0

## Details
  
Updates of ['linux-aws', 'sssd', 'linux', 'linux-esx', 'linux-secure', 'linux-rt'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2021-46952](https://nvd.nist.gov/vuln/detail/CVE-2021-46952)']
  
sssd - ['[CVE-2023-3758](https://nvd.nist.gov/vuln/detail/CVE-2023-3758)']
  
linux - ['[CVE-2023-52469](https://nvd.nist.gov/vuln/detail/CVE-2023-52469)', '[CVE-2021-46952](https://nvd.nist.gov/vuln/detail/CVE-2021-46952)', '[CVE-2024-26883](https://nvd.nist.gov/vuln/detail/CVE-2024-26883)', '[CVE-2024-26898](https://nvd.nist.gov/vuln/detail/CVE-2024-26898)', '[CVE-2024-26884](https://nvd.nist.gov/vuln/detail/CVE-2024-26884)']
  
linux-esx - ['[CVE-2021-46952](https://nvd.nist.gov/vuln/detail/CVE-2021-46952)']
  
linux-secure - ['[CVE-2021-46952](https://nvd.nist.gov/vuln/detail/CVE-2021-46952)']
  
linux-rt - ['[CVE-2021-46952](https://nvd.nist.gov/vuln/detail/CVE-2021-46952)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux', 'linux-esx', 'linux-secure', 'linux-rt'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-aws-4.19.311-3.ph3.x86_64.rpm | size : 17M , sha256 : e5e3a4fa6152b210f3e6d3d164c906206668c742df91e3e3ddcfedc23aca9d6f , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-aws-devel-4.19.311-3.ph3.x86_64.rpm | size : 13M , sha256 : d021d4ea4d83fed4d905e140aee62c6bedfe14417f02ccdc658be71b7395f401 , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-aws-docs-4.19.311-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 4b41d2c697b012565e6a39e27c670c2e23c6788e312212ee0f2a2388dfe0ee7a , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-aws-drivers-gpu-4.19.311-3.ph3.x86_64.rpm | size : 1.6M , sha256 : bf32f9ff67f0b14ebdbb5e09b4764f1516a9162a433b4a7c9aa1393b7bed04e0 , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-aws-hmacgen-4.19.311-3.ph3.x86_64.rpm | size : 32K , sha256 : 7bab770c0d33ea0a65a7496fb0de745defa1b2ddf14bb8d8cdafc01abea44584 , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-aws-oprofile-4.19.311-3.ph3.x86_64.rpm | size : 48K , sha256 : 0336c504d32b2daf992e1d50bb12781d43d54ab73637dca32e435f40540e8815 , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-aws-sound-4.19.311-3.ph3.x86_64.rpm | size : 264K , sha256 : a32b958d1192a270adb0b2d74d12367548005d510311cd7c3d2b107affc73b0e , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
sssd-2.8.1-13.ph3.x86_64.rpm | size : 24K , sha256 : 2606db7aedb985128f2d56491469ba8519271eacc24c6654ede26afea03c2c90 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-ad-2.8.1-13.ph3.x86_64.rpm | size : 236K , sha256 : dedaff32d00291d67ad0856708d8b495eb002029d1003facce0406648c707b17 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-client-2.8.1-13.ph3.x86_64.rpm | size : 168K , sha256 : 54a16bde89c3788322118857b00f1ba5cf9d5770f42f7c94810e62a55c2995a6 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-common-2.8.1-13.ph3.x86_64.rpm | size : 2.3M , sha256 : 30baabd7b6c8820b66331fd00843038acd0ed9a8d2a7c859147e3bcf3aad728b , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-common-pac-2.8.1-13.ph3.x86_64.rpm | size : 108K , sha256 : 428bab6e5f56e84d5f10ae620d67d5df7f8848242f723a5d1ac8d69ece1e4505 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-dbus-2.8.1-13.ph3.x86_64.rpm | size : 152K , sha256 : 21f42e60193371d238aee57ed730e4ad9804e81de36c71ebf33d5963c0053c29 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-idp-2.8.1-13.ph3.x86_64.rpm | size : 20K , sha256 : bfaa94af5c0fe9187712ad27677a1f782309ff6d3e6deef566cab3e2dbaad2d9 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-ipa-2.8.1-13.ph3.x86_64.rpm | size : 280K , sha256 : bc24dfe486552ae7578ffc3abf3aca080cc75b3903bf2e901a6abd26b5118ae4 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-kcm-2.8.1-13.ph3.x86_64.rpm | size : 168K , sha256 : e912dc3ca23d97919a30420e1613343395b4b81011d585ceb12ac5137d39e322 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-krb5-2.8.1-13.ph3.x86_64.rpm | size : 68K , sha256 : b6294979a3e26494cfd43044252e6ca527028add30cf25b9f87a47f3df4c7805 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-krb5-common-2.8.1-13.ph3.x86_64.rpm | size : 140K , sha256 : a1060181c3c1b338cedb3e0d7275af6240cf61675edf3a239a2b0c8b68d3939b , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-ldap-2.8.1-13.ph3.x86_64.rpm | size : 156K , sha256 : 560969f327ddd36faf2a5679a60d39ecfc941e1afe92a72585c364f4bddf35aa , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-nfs_idmap-2.8.1-13.ph3.x86_64.rpm | size : 36K , sha256 : 162c0fd51b65640dc25595dd40630147889a45d246138595812d0324fe269269 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-polkit-rules-2.8.1-13.ph3.x86_64.rpm | size : 12K , sha256 : b9dd4e4aac5c24e6a214ab5f29854a45c56be3defbb70a73ed7fab38ecc94b7b , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-proxy-2.8.1-13.ph3.x86_64.rpm | size : 72K , sha256 : 24c39b21d87281166b5b87f3f9c7e99d9fad4e1036859633f0f5dedbbdda4d64 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-tools-2.8.1-13.ph3.x86_64.rpm | size : 180K , sha256 : 9429b17ec009b8b5cbd1899236de077c8d770db0249431be2ea7d8e2d0f171c3 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
sssd-winbind_idmap-2.8.1-13.ph3.x86_64.rpm | size : 24K , sha256 : 306c34703d7837a1927d61d5059514ec144178a6b430f53b92d0c243a270c859 , build time : Mon, 29 Apr 2024 13:06:11 UTC
  
linux-4.19.311-3.ph3.x86_64.rpm | size : 23M , sha256 : 25cc774b8dc65616c65a3681b19055fe531089f716e07caa7b833515a20fb3be , build time : Mon, 29 Apr 2024 13:15:06 UTC
  
linux-aws-4.19.311-3.ph3.x86_64.rpm | size : 17M , sha256 : e5e3a4fa6152b210f3e6d3d164c906206668c742df91e3e3ddcfedc23aca9d6f , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-aws-devel-4.19.311-3.ph3.x86_64.rpm | size : 13M , sha256 : d021d4ea4d83fed4d905e140aee62c6bedfe14417f02ccdc658be71b7395f401 , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-aws-docs-4.19.311-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 4b41d2c697b012565e6a39e27c670c2e23c6788e312212ee0f2a2388dfe0ee7a , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-aws-drivers-gpu-4.19.311-3.ph3.x86_64.rpm | size : 1.6M , sha256 : bf32f9ff67f0b14ebdbb5e09b4764f1516a9162a433b4a7c9aa1393b7bed04e0 , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-aws-hmacgen-4.19.311-3.ph3.x86_64.rpm | size : 32K , sha256 : 7bab770c0d33ea0a65a7496fb0de745defa1b2ddf14bb8d8cdafc01abea44584 , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-aws-oprofile-4.19.311-3.ph3.x86_64.rpm | size : 48K , sha256 : 0336c504d32b2daf992e1d50bb12781d43d54ab73637dca32e435f40540e8815 , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-aws-sound-4.19.311-3.ph3.x86_64.rpm | size : 264K , sha256 : a32b958d1192a270adb0b2d74d12367548005d510311cd7c3d2b107affc73b0e , build time : Mon, 29 Apr 2024 12:44:41 UTC
  
linux-devel-4.19.311-3.ph3.x86_64.rpm | size : 13M , sha256 : 6bf4bf2784eb92cb5e38e9f7e81bf485edd0ebeb8f4781168b8ef0eb045fcb05 , build time : Mon, 29 Apr 2024 12:47:47 UTC
  
linux-docs-4.19.311-3.ph3.x86_64.rpm | size : 8.3M , sha256 : baadf4a7cf23079dd9a361e95c9b2cc73a51f59991bc967d2acc2bc4d1520cb2 , build time : Mon, 29 Apr 2024 12:47:47 UTC
  
linux-drivers-gpu-4.19.311-3.ph3.x86_64.rpm | size : 1.6M , sha256 : 7e164e2268f312df0bfedf266d540c0635128f5d06c4c4c5c5adda776efa00d1 , build time : Mon, 29 Apr 2024 12:47:47 UTC
  
linux-drivers-intel-sgx-4.19.311-3.ph3.x86_64.rpm | size : 64K , sha256 : ed007e9c03ba1ceb0e1cca86da32cfaac50127aa269ca949c7fed59d13f2186f , build time : Mon, 29 Apr 2024 12:47:47 UTC
  
linux-drivers-sound-4.19.311-3.ph3.x86_64.rpm | size : 572K , sha256 : 97383af24bb98d36c9308df087f67959a3a93161e432a1db7b4a46f96db9f5ff , build time : Mon, 29 Apr 2024 12:47:47 UTC
  
linux-esx-4.19.311-3.ph3.x86_64.rpm | size : 12M , sha256 : 1e0b8c5ba1ca74c80f0dcc16e99b43b70dd8eb197d4a53b66b1caeb76541733c , build time : Mon, 29 Apr 2024 13:15:40 UTC
  
linux-esx-devel-4.19.311-3.ph3.x86_64.rpm | size : 13M , sha256 : afbf71e3f2fc212e607b6fbca44e7aa9036c3ff0937ff7c8e3174d1c19be4104 , build time : Mon, 29 Apr 2024 12:43:46 UTC
  
linux-esx-docs-4.19.311-3.ph3.x86_64.rpm | size : 8.3M , sha256 : 6ce8ab630f3d4c5f1d042d5479c4cac01760548a4136ff954c8713e1055d30a2 , build time : Mon, 29 Apr 2024 12:43:46 UTC
  
linux-esx-hmacgen-4.19.311-3.ph3.x86_64.rpm | size : 52K , sha256 : 9defacca4b4d71baef4d79875143d2dc50bafaf4ba8b99880dabdf7c96e0b1fa , build time : Mon, 29 Apr 2024 12:43:46 UTC
  
linux-hmacgen-4.19.311-3.ph3.x86_64.rpm | size : 56K , sha256 : 654792b57d93c2b9eb54f84c2b910e61d12a32832ff7d1ed23e0bc74844b34cb , build time : Mon, 29 Apr 2024 12:47:47 UTC
  
linux-oprofile-4.19.311-3.ph3.x86_64.rpm | size : 72K , sha256 : 0a8819fa26cb848bc075f615798cbfd12c0216b42d082f19f41d8e4c4c2b4f0f , build time : Mon, 29 Apr 2024 12:47:47 UTC
  
linux-python3-perf-4.19.311-3.ph3.x86_64.rpm | size : 176K , sha256 : cdc9273264f613a1017c532ff554d4e0e9f36476d9866bbbfc2e0a32b516a35e , build time : Mon, 29 Apr 2024 12:47:47 UTC
  
linux-rt-4.19.311-3.ph3.x86_64.rpm | size : 21M , sha256 : b3f980574aa6c6f453fcd16ec152a44fbba1f01740959da28af4e199be4b5d93 , build time : Mon, 29 Apr 2024 13:15:16 UTC
  
linux-rt-devel-4.19.311-3.ph3.x86_64.rpm | size : 13M , sha256 : 211a22ff7db852ab40160d4f955119acd180bd7a7410290d46f4dbc16d18491a , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-docs-4.19.311-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 92b1fac0d4a430e565f3243d8337f393e22425692cdb4af27fe3464ff12c2202 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.311-3.ph3.x86_64.rpm | size : 224K , sha256 : a7f8f2989bbf1dcbe6cbf1a00846b9269e67780526bb6fa80cbb4737676d3fbb , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.311-3.ph3.x86_64.rpm | size : 224K , sha256 : 0fdef97ed6d79ae7eafad5bdfe4c7f3178821da0c686b809f2185c28a6f49407 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.311-3.ph3.x86_64.rpm | size : 228K , sha256 : 450252d451c253a4a2d237be00326a48b3ef307ed822a9f6e5541de012b1216f , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.311-3.ph3.x86_64.rpm | size : 228K , sha256 : 69785ebd5248caa04654d4ba5fe83d47ff2a6f7a9af3bf7740f6af9287b21dfa , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.311-3.ph3.x86_64.rpm | size : 84K , sha256 : 20a0cdb74f29ff692844639ea307d6b6aafcfe3fc5f9955da03022e8c204c71e , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.311-3.ph3.x86_64.rpm | size : 92K , sha256 : 60d94e6c2e975113ce295877afc1f1d4bade18127afbc0c0f6f8d9714cd3af2e , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.311-3.ph3.x86_64.rpm | size : 92K , sha256 : d955286c38b2068bcd980c641f26c9691e993d11db152cea59c3454ec041bbcd , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.311-3.ph3.x86_64.rpm | size : 104K , sha256 : 94d019b785a539f0ad42a91e32202424454cbd16c59d8d23a101e5476b55b62a , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.311-3.ph3.x86_64.rpm | size : 108K , sha256 : 787a33bb355ce5b8274fe0fb884fb8295494c8f1b9772133b1417fa18d304518 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.311-3.ph3.x86_64.rpm | size : 108K , sha256 : 1bb0b0719905ff83f9237b416dea3eab3859efbd396fc496394eb89adeeb091d , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.311-3.ph3.x86_64.rpm | size : 420K , sha256 : c662b9fb5d4a966b592a358032aa88d5f9c442d784c930ec0e4165f085366e1b , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.311-3.ph3.x86_64.rpm | size : 432K , sha256 : b94a7488327ca2119639bee1a05c576b0d4ae5a45e56b381c7b60282f2da6203 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.311-3.ph3.x86_64.rpm | size : 444K , sha256 : aeda0f01e60e88b35a8bbc1ff1745bd38fb12b446cbbfea9e5b95ccfbf1aec96 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.311-3.ph3.x86_64.rpm | size : 348K , sha256 : 0f6200c87499ba2b82162b0fd4179a795a7120a20847350fe6c9b0ecd9b840a9 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.311-3.ph3.x86_64.rpm | size : 376K , sha256 : cffba1049513b07b8b63fe15058837071e0165edf10a4e6caf5120e113eeafff , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.311-3.ph3.x86_64.rpm | size : 384K , sha256 : 144b9d34879b94d9a78b0374ee905e54dc9d02023f7b44e11c192b3d9deb6eb9 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-secure-4.19.311-3.ph3.x86_64.rpm | size : 24M , sha256 : 661ad1d9966bc1ed008c3527ddb61dbb2ed0c18e84424d9774b8c212d05d5193 , build time : Mon, 29 Apr 2024 13:15:21 UTC
  
linux-secure-devel-4.19.311-3.ph3.x86_64.rpm | size : 13M , sha256 : 2bdf3c2d4c4db2b151ab0085e739d7415a3ea11b817f42969a798a6e65651ca4 , build time : Mon, 29 Apr 2024 12:45:18 UTC
  
linux-secure-docs-4.19.311-3.ph3.x86_64.rpm | size : 8.2M , sha256 : b8f3da8030c66d251f0ec45ad2c76be469a07a0128f0c428cbc4dd22a9143a3f , build time : Mon, 29 Apr 2024 12:45:18 UTC
  
linux-secure-hmacgen-4.19.311-3.ph3.x86_64.rpm | size : 40K , sha256 : bcc070e0f19c9cb0f491ea965de3fcd5a54d2f3124433c7d70e5b013b8efd446 , build time : Mon, 29 Apr 2024 12:45:18 UTC
  
linux-secure-lkcm-4.19.311-3.ph3.x86_64.rpm | size : 44K , sha256 : 8ff0cc017f61c7c55faea45fe168ec918028911cb969dc83d823a140acb6f0f2 , build time : Mon, 29 Apr 2024 12:45:18 UTC
  
linux-tools-4.19.311-3.ph3.x86_64.rpm | size : 9.8M , sha256 : 63d7a68e57d9bd07e16ab5e58079c6cd84e6648d99b34d127b39c2664ea22ed5 , build time : Mon, 29 Apr 2024 12:47:47 UTC
  
linux-esx-4.19.311-3.ph3.x86_64.rpm | size : 12M , sha256 : 1e0b8c5ba1ca74c80f0dcc16e99b43b70dd8eb197d4a53b66b1caeb76541733c , build time : Mon, 29 Apr 2024 13:15:40 UTC
  
linux-esx-devel-4.19.311-3.ph3.x86_64.rpm | size : 13M , sha256 : afbf71e3f2fc212e607b6fbca44e7aa9036c3ff0937ff7c8e3174d1c19be4104 , build time : Mon, 29 Apr 2024 12:43:46 UTC
  
linux-esx-docs-4.19.311-3.ph3.x86_64.rpm | size : 8.3M , sha256 : 6ce8ab630f3d4c5f1d042d5479c4cac01760548a4136ff954c8713e1055d30a2 , build time : Mon, 29 Apr 2024 12:43:46 UTC
  
linux-esx-hmacgen-4.19.311-3.ph3.x86_64.rpm | size : 52K , sha256 : 9defacca4b4d71baef4d79875143d2dc50bafaf4ba8b99880dabdf7c96e0b1fa , build time : Mon, 29 Apr 2024 12:43:46 UTC
  
linux-secure-4.19.311-3.ph3.x86_64.rpm | size : 24M , sha256 : 661ad1d9966bc1ed008c3527ddb61dbb2ed0c18e84424d9774b8c212d05d5193 , build time : Mon, 29 Apr 2024 13:15:21 UTC
  
linux-secure-devel-4.19.311-3.ph3.x86_64.rpm | size : 13M , sha256 : 2bdf3c2d4c4db2b151ab0085e739d7415a3ea11b817f42969a798a6e65651ca4 , build time : Mon, 29 Apr 2024 12:45:18 UTC
  
linux-secure-docs-4.19.311-3.ph3.x86_64.rpm | size : 8.2M , sha256 : b8f3da8030c66d251f0ec45ad2c76be469a07a0128f0c428cbc4dd22a9143a3f , build time : Mon, 29 Apr 2024 12:45:18 UTC
  
linux-secure-hmacgen-4.19.311-3.ph3.x86_64.rpm | size : 40K , sha256 : bcc070e0f19c9cb0f491ea965de3fcd5a54d2f3124433c7d70e5b013b8efd446 , build time : Mon, 29 Apr 2024 12:45:18 UTC
  
linux-secure-lkcm-4.19.311-3.ph3.x86_64.rpm | size : 44K , sha256 : 8ff0cc017f61c7c55faea45fe168ec918028911cb969dc83d823a140acb6f0f2 , build time : Mon, 29 Apr 2024 12:45:18 UTC
  
linux-rt-4.19.311-3.ph3.x86_64.rpm | size : 21M , sha256 : b3f980574aa6c6f453fcd16ec152a44fbba1f01740959da28af4e199be4b5d93 , build time : Mon, 29 Apr 2024 13:15:16 UTC
  
linux-rt-devel-4.19.311-3.ph3.x86_64.rpm | size : 13M , sha256 : 211a22ff7db852ab40160d4f955119acd180bd7a7410290d46f4dbc16d18491a , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-docs-4.19.311-3.ph3.x86_64.rpm | size : 8.2M , sha256 : 92b1fac0d4a430e565f3243d8337f393e22425692cdb4af27fe3464ff12c2202 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.311-3.ph3.x86_64.rpm | size : 224K , sha256 : a7f8f2989bbf1dcbe6cbf1a00846b9269e67780526bb6fa80cbb4737676d3fbb , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.311-3.ph3.x86_64.rpm | size : 224K , sha256 : 0fdef97ed6d79ae7eafad5bdfe4c7f3178821da0c686b809f2185c28a6f49407 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.311-3.ph3.x86_64.rpm | size : 228K , sha256 : 450252d451c253a4a2d237be00326a48b3ef307ed822a9f6e5541de012b1216f , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-4.19.311-3.ph3.x86_64.rpm | size : 228K , sha256 : 69785ebd5248caa04654d4ba5fe83d47ff2a6f7a9af3bf7740f6af9287b21dfa , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.311-3.ph3.x86_64.rpm | size : 84K , sha256 : 20a0cdb74f29ff692844639ea307d6b6aafcfe3fc5f9955da03022e8c204c71e , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.311-3.ph3.x86_64.rpm | size : 92K , sha256 : 60d94e6c2e975113ce295877afc1f1d4bade18127afbc0c0f6f8d9714cd3af2e , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.311-3.ph3.x86_64.rpm | size : 92K , sha256 : d955286c38b2068bcd980c641f26c9691e993d11db152cea59c3454ec041bbcd , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.311-3.ph3.x86_64.rpm | size : 104K , sha256 : 94d019b785a539f0ad42a91e32202424454cbd16c59d8d23a101e5476b55b62a , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-4.19.311-3.ph3.x86_64.rpm | size : 108K , sha256 : 787a33bb355ce5b8274fe0fb884fb8295494c8f1b9772133b1417fa18d304518 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-4.19.311-3.ph3.x86_64.rpm | size : 108K , sha256 : 1bb0b0719905ff83f9237b416dea3eab3859efbd396fc496394eb89adeeb091d , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.311-3.ph3.x86_64.rpm | size : 420K , sha256 : c662b9fb5d4a966b592a358032aa88d5f9c442d784c930ec0e4165f085366e1b , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-ice-1.12.7-4.19.311-3.ph3.x86_64.rpm | size : 432K , sha256 : b94a7488327ca2119639bee1a05c576b0d4ae5a45e56b381c7b60282f2da6203 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-ice-1.13.7-4.19.311-3.ph3.x86_64.rpm | size : 444K , sha256 : aeda0f01e60e88b35a8bbc1ff1745bd38fb12b446cbbfea9e5b95ccfbf1aec96 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.311-3.ph3.x86_64.rpm | size : 348K , sha256 : 0f6200c87499ba2b82162b0fd4179a795a7120a20847350fe6c9b0ecd9b840a9 , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.311-3.ph3.x86_64.rpm | size : 376K , sha256 : cffba1049513b07b8b63fe15058837071e0165edf10a4e6caf5120e113eeafff , build time : Mon, 29 Apr 2024 12:48:05 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.311-3.ph3.x86_64.rpm | size : 384K , sha256 : 144b9d34879b94d9a78b0374ee905e54dc9d02023f7b44e11c192b3d9deb6eb9 , build time : Mon, 29 Apr 2024 12:48:05 UTC
