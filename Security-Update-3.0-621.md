



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0621
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-07-29
  
Affected Release: 3.0

## Details
  
Updates of ['linux-esx', 'openldap', 'linux-secure', 'linux', 'linux-aws', 'linux-rt'] packages of Photon OS have been released.
## Affected Packages

### Important
  
openldap - ['[CVE-2023-2953](https://nvd.nist.gov/vuln/detail/CVE-2023-2953)']
  
linux - ['[CVE-2023-3111](https://nvd.nist.gov/vuln/detail/CVE-2023-3111)']
  
linux-aws - ['[CVE-2023-3111](https://nvd.nist.gov/vuln/detail/CVE-2023-3111)']

### Moderate
  
linux-esx - ['[CVE-2023-3338](https://nvd.nist.gov/vuln/detail/CVE-2023-3338)']
  
linux-secure - ['[CVE-2023-3338](https://nvd.nist.gov/vuln/detail/CVE-2023-3338)']
  
linux - ['[CVE-2023-3338](https://nvd.nist.gov/vuln/detail/CVE-2023-3338)']
  
linux-aws - ['[CVE-2023-3338](https://nvd.nist.gov/vuln/detail/CVE-2023-3338)']
  
linux-rt - ['[CVE-2023-3338](https://nvd.nist.gov/vuln/detail/CVE-2023-3338)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux-secure', 'linux', 'linux-aws', 'linux-rt'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-4.19.288-1.ph3.x86_64.rpm | size : 11M , sha256 : 21a95125cd0cc5c626067be22988d2945cb915b461c3a189f082c333f40cbd58 , build time : Fri, 28 Jul 2023 21:16:57 UTC
  
linux-esx-devel-4.19.288-1.ph3.x86_64.rpm | size : 13M , sha256 : 4831a55c7e5cf7c1f6af3300fbc41f39539cff6c2b87582a5b97b80755de2f77 , build time : Fri, 28 Jul 2023 20:16:04 UTC
  
linux-esx-docs-4.19.288-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 31ab333d40b2b0121dedf01ea4e4d4c0fa9fc696dad961a90b42a61b6c295a49 , build time : Fri, 28 Jul 2023 20:16:04 UTC
  
linux-esx-hmacgen-4.19.288-1.ph3.x86_64.rpm | size : 48K , sha256 : 2affd7a90ef42e6d44cd093fbe4fe1196de2e8e1a469bdb44dd625f8ea5c9764 , build time : Fri, 28 Jul 2023 20:16:04 UTC
  
openldap-2.4.57-4.ph3.x86_64.rpm | size : 888K , sha256 : 422de808354e98e22b1814936a3249e151900ee7df05c6e24981e07e060f287a , build time : Fri, 28 Jul 2023 19:52:57 UTC
  
linux-secure-4.19.288-1.ph3.x86_64.rpm | size : 24M , sha256 : 512366393f3a014d09c317c55702794fbe06dcb3af919d604ae16b0e5b8964e3 , build time : Fri, 28 Jul 2023 21:15:12 UTC
  
linux-secure-devel-4.19.288-1.ph3.x86_64.rpm | size : 13M , sha256 : 179616c790ef3830d73979502c1fe783cff54a97cc470bc63c374c172010adce , build time : Fri, 28 Jul 2023 20:22:19 UTC
  
linux-secure-docs-4.19.288-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 9c825de435385592bcbe36c603857fc485499a4e5152e38c974579274b1da698 , build time : Fri, 28 Jul 2023 20:22:19 UTC
  
linux-secure-hmacgen-4.19.288-1.ph3.x86_64.rpm | size : 36K , sha256 : 13fa223aa02af3e5a42ed3f87cb0c06ae8622904dd4c0c6fc1e246a183c5b26a , build time : Fri, 28 Jul 2023 20:22:19 UTC
  
linux-secure-lkcm-4.19.288-1.ph3.x86_64.rpm | size : 40K , sha256 : 6d2b7ec63f63698dbcb44fc06b33cd7ba6fb3ed6f38af941ddc278ff62edf127 , build time : Fri, 28 Jul 2023 20:22:19 UTC
  
linux-4.19.288-1.ph3.x86_64.rpm | size : 23M , sha256 : 46decb6adc29c94965eb42cc19bb081d9753c347cc48ccaae9ca1d273ff6b9a8 , build time : Fri, 28 Jul 2023 21:15:17 UTC
  
linux-api-headers-4.19.288-1.ph3.noarch.rpm | size : 1.4M , sha256 : 6e954f0b36021cee1795d19548eaf1ebe7369aa53fcf36d13b1027a01cf53862 , build time : Fri, 28 Jul 2023 19:37:26 UTC
  
linux-aws-4.19.288-1.ph3.x86_64.rpm | size : 17M , sha256 : d2930a178461a8312a2fbdfdee01d9c23d8ca786b9c339faefb21695da944b2b , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-aws-devel-4.19.288-1.ph3.x86_64.rpm | size : 17M , sha256 : 2aef25f88414c9a37a75a1dfa5976ef9357ec18b31dc3159c3f5d8b7b9a5b01c , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-aws-docs-4.19.288-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 035d60c540c7b274f3362881aa6697d5cb90383847ce3e5c36e3188867b8f4d8 , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-aws-drivers-gpu-4.19.288-1.ph3.x86_64.rpm | size : 1.6M , sha256 : a5722e5dd881060bbb1b2ae51825fb6ef82c3064059783625ee9a5e094587a06 , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-aws-hmacgen-4.19.288-1.ph3.x86_64.rpm | size : 32K , sha256 : 35cacf0ec689ff1ef7a681c49cc324f733f527bf9ef153bb2aa65bdc4c3813b0 , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-aws-oprofile-4.19.288-1.ph3.x86_64.rpm | size : 44K , sha256 : d6e7492020e8772e58837e3777a572c8df666f19572b3e058aea03252d889845 , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-aws-sound-4.19.288-1.ph3.x86_64.rpm | size : 260K , sha256 : d8d74f2ee646ff6399805b33af4e9757ddcdc7a78d728e193d3feefb711e820f , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-devel-4.19.288-1.ph3.x86_64.rpm | size : 13M , sha256 : eec98ffdb7bab7de3cdc8eb855b4d7eac331df530d2cf379bcaef8b75a2cd2c3 , build time : Fri, 28 Jul 2023 20:30:38 UTC
  
linux-docs-4.19.288-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 976b092a073c538099458fad941d0b5bbbd95db491e0b5254dd618d714f351df , build time : Fri, 28 Jul 2023 20:30:38 UTC
  
linux-drivers-gpu-4.19.288-1.ph3.x86_64.rpm | size : 1.6M , sha256 : a84fd4edfa386afb2571cad9daf26be4fdbfc4b07b8244e3393c9c1ce8ac4804 , build time : Fri, 28 Jul 2023 20:30:38 UTC
  
linux-drivers-intel-sgx-4.19.288-1.ph3.x86_64.rpm | size : 60K , sha256 : 661920cbe5df6142abe6bb5893723d994e22fd4d4662fea67b9d9d6ba75e5df6 , build time : Fri, 28 Jul 2023 20:30:38 UTC
  
linux-drivers-sound-4.19.288-1.ph3.x86_64.rpm | size : 568K , sha256 : 84b0b475f2f0077ee8f3588f16e381bc511b0be9f8bd7e8340105e16824975b6 , build time : Fri, 28 Jul 2023 20:30:38 UTC
  
linux-esx-4.19.288-1.ph3.x86_64.rpm | size : 11M , sha256 : 21a95125cd0cc5c626067be22988d2945cb915b461c3a189f082c333f40cbd58 , build time : Fri, 28 Jul 2023 21:16:57 UTC
  
linux-esx-devel-4.19.288-1.ph3.x86_64.rpm | size : 13M , sha256 : 4831a55c7e5cf7c1f6af3300fbc41f39539cff6c2b87582a5b97b80755de2f77 , build time : Fri, 28 Jul 2023 20:16:04 UTC
  
linux-esx-docs-4.19.288-1.ph3.x86_64.rpm | size : 8.3M , sha256 : 31ab333d40b2b0121dedf01ea4e4d4c0fa9fc696dad961a90b42a61b6c295a49 , build time : Fri, 28 Jul 2023 20:16:04 UTC
  
linux-esx-hmacgen-4.19.288-1.ph3.x86_64.rpm | size : 48K , sha256 : 2affd7a90ef42e6d44cd093fbe4fe1196de2e8e1a469bdb44dd625f8ea5c9764 , build time : Fri, 28 Jul 2023 20:16:04 UTC
  
linux-hmacgen-4.19.288-1.ph3.x86_64.rpm | size : 52K , sha256 : 50fb01a9da89a2e1fc14cabadd63542171ca4df00dd0a08c9692a998f60d21f1 , build time : Fri, 28 Jul 2023 20:30:38 UTC
  
linux-oprofile-4.19.288-1.ph3.x86_64.rpm | size : 68K , sha256 : 09e924f8bac72d50bc3f983de2971ab1ea51ff2de9f85a9ec99830936dfb9707 , build time : Fri, 28 Jul 2023 20:30:38 UTC
  
linux-python3-perf-4.19.288-1.ph3.x86_64.rpm | size : 172K , sha256 : 2719580c038175a7b0fc4cc64197cd8fe65028f2ec1191e536295d7267fdb452 , build time : Fri, 28 Jul 2023 20:30:38 UTC
  
linux-rt-4.19.288-1.ph3.x86_64.rpm | size : 22M , sha256 : 005ba39af8f09dc5a725529b017b6bbfafdea280461350b9931acbed58f08620 , build time : Fri, 28 Jul 2023 21:15:47 UTC
  
linux-rt-devel-4.19.288-1.ph3.x86_64.rpm | size : 13M , sha256 : b1c4881f0d56a2448538b5ba73d2cbac3149b6ce78122cb865affd6a98fdef02 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-docs-4.19.288-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 264dce5c7c7bc4222928f5d8be7b6ba80449b72b2ca405e8af485beb439961c3 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.288-1.ph3.x86_64.rpm | size : 220K , sha256 : c5159b99e8bc78e586540020b6bfcd3139a03474b3f0b176d6c4c70cf5b000b2 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.288-1.ph3.x86_64.rpm | size : 220K , sha256 : df0ad7bbf769d53ea67b292ca3b9ce31b9efbc7f2b668e6caa135ef27a621941 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.288-1.ph3.x86_64.rpm | size : 224K , sha256 : 55941f11c35a1adeb1868eb63d03cf1e55b7288d9e735effb3ab61e7b81d6a92 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.288-1.ph3.x86_64.rpm | size : 80K , sha256 : 0c00f51a32e4a49e989fc25d680e83e0cf8bc52d4b0101dee550f7a3080c5825 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.288-1.ph3.x86_64.rpm | size : 88K , sha256 : 65b781dcd41e7d11262197de3710f08c16a393583006473b145882fe19cbf7e3 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.288-1.ph3.x86_64.rpm | size : 88K , sha256 : cdef003c162f2df5bf518dbce4a537ecce4eecdeb2e67ef9f525b2d15f09889e , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.288-1.ph3.x86_64.rpm | size : 100K , sha256 : f27f738f454b04d550e7976927171862b64abf5cea6ca75bd6e4b34aff8acc7e , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.288-1.ph3.x86_64.rpm | size : 416K , sha256 : 8162b4d8aa6bbaee1d3682ff2ba6553f91a6eca7f2a20b1886103e5c12e13bde , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.288-1.ph3.x86_64.rpm | size : 344K , sha256 : f7bd2014f389112d55ebc85a8cc0ebfd6ff368f358c35b3247376459773ce3a3 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.288-1.ph3.x86_64.rpm | size : 368K , sha256 : d848ef371b96282d00bdc2058a5b4925f2937b844ce78fdcd62929f37aa38bfa , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.288-1.ph3.x86_64.rpm | size : 380K , sha256 : 1f5a22cb7b5b14ed0b26cb63441b1a1a0bbd14be6d0395f761a271740cff3a4f , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-secure-4.19.288-1.ph3.x86_64.rpm | size : 24M , sha256 : 512366393f3a014d09c317c55702794fbe06dcb3af919d604ae16b0e5b8964e3 , build time : Fri, 28 Jul 2023 21:15:12 UTC
  
linux-secure-devel-4.19.288-1.ph3.x86_64.rpm | size : 13M , sha256 : 179616c790ef3830d73979502c1fe783cff54a97cc470bc63c374c172010adce , build time : Fri, 28 Jul 2023 20:22:19 UTC
  
linux-secure-docs-4.19.288-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 9c825de435385592bcbe36c603857fc485499a4e5152e38c974579274b1da698 , build time : Fri, 28 Jul 2023 20:22:19 UTC
  
linux-secure-hmacgen-4.19.288-1.ph3.x86_64.rpm | size : 36K , sha256 : 13fa223aa02af3e5a42ed3f87cb0c06ae8622904dd4c0c6fc1e246a183c5b26a , build time : Fri, 28 Jul 2023 20:22:19 UTC
  
linux-secure-lkcm-4.19.288-1.ph3.x86_64.rpm | size : 40K , sha256 : 6d2b7ec63f63698dbcb44fc06b33cd7ba6fb3ed6f38af941ddc278ff62edf127 , build time : Fri, 28 Jul 2023 20:22:19 UTC
  
linux-tools-4.19.288-1.ph3.x86_64.rpm | size : 9.8M , sha256 : bf767cd494591ee9305bb90b0141ec41a8643b464cc799a755ff8d3427f02d08 , build time : Fri, 28 Jul 2023 20:30:38 UTC
  
linux-aws-4.19.288-1.ph3.x86_64.rpm | size : 17M , sha256 : d2930a178461a8312a2fbdfdee01d9c23d8ca786b9c339faefb21695da944b2b , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-aws-devel-4.19.288-1.ph3.x86_64.rpm | size : 17M , sha256 : 2aef25f88414c9a37a75a1dfa5976ef9357ec18b31dc3159c3f5d8b7b9a5b01c , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-aws-docs-4.19.288-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 035d60c540c7b274f3362881aa6697d5cb90383847ce3e5c36e3188867b8f4d8 , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-aws-drivers-gpu-4.19.288-1.ph3.x86_64.rpm | size : 1.6M , sha256 : a5722e5dd881060bbb1b2ae51825fb6ef82c3064059783625ee9a5e094587a06 , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-aws-hmacgen-4.19.288-1.ph3.x86_64.rpm | size : 32K , sha256 : 35cacf0ec689ff1ef7a681c49cc324f733f527bf9ef153bb2aa65bdc4c3813b0 , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-aws-oprofile-4.19.288-1.ph3.x86_64.rpm | size : 44K , sha256 : d6e7492020e8772e58837e3777a572c8df666f19572b3e058aea03252d889845 , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-aws-sound-4.19.288-1.ph3.x86_64.rpm | size : 260K , sha256 : d8d74f2ee646ff6399805b33af4e9757ddcdc7a78d728e193d3feefb711e820f , build time : Fri, 28 Jul 2023 20:27:34 UTC
  
linux-rt-4.19.288-1.ph3.x86_64.rpm | size : 22M , sha256 : 005ba39af8f09dc5a725529b017b6bbfafdea280461350b9931acbed58f08620 , build time : Fri, 28 Jul 2023 21:15:47 UTC
  
linux-rt-devel-4.19.288-1.ph3.x86_64.rpm | size : 13M , sha256 : b1c4881f0d56a2448538b5ba73d2cbac3149b6ce78122cb865affd6a98fdef02 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-docs-4.19.288-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 264dce5c7c7bc4222928f5d8be7b6ba80449b72b2ca405e8af485beb439961c3 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-i40e-2.15.9-4.19.288-1.ph3.x86_64.rpm | size : 220K , sha256 : c5159b99e8bc78e586540020b6bfcd3139a03474b3f0b176d6c4c70cf5b000b2 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-i40e-2.16.11-4.19.288-1.ph3.x86_64.rpm | size : 220K , sha256 : df0ad7bbf769d53ea67b292ca3b9ce31b9efbc7f2b668e6caa135ef27a621941 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-4.19.288-1.ph3.x86_64.rpm | size : 224K , sha256 : 55941f11c35a1adeb1868eb63d03cf1e55b7288d9e735effb3ab61e7b81d6a92 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-iavf-4.2.7-4.19.288-1.ph3.x86_64.rpm | size : 80K , sha256 : 0c00f51a32e4a49e989fc25d680e83e0cf8bc52d4b0101dee550f7a3080c5825 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-iavf-4.4.2-4.19.288-1.ph3.x86_64.rpm | size : 88K , sha256 : 65b781dcd41e7d11262197de3710f08c16a393583006473b145882fe19cbf7e3 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-4.19.288-1.ph3.x86_64.rpm | size : 88K , sha256 : cdef003c162f2df5bf518dbce4a537ecce4eecdeb2e67ef9f525b2d15f09889e , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-4.19.288-1.ph3.x86_64.rpm | size : 100K , sha256 : f27f738f454b04d550e7976927171862b64abf5cea6ca75bd6e4b34aff8acc7e , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-ice-1.11.14-4.19.288-1.ph3.x86_64.rpm | size : 416K , sha256 : 8162b4d8aa6bbaee1d3682ff2ba6553f91a6eca7f2a20b1886103e5c12e13bde , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-ice-1.6.4-4.19.288-1.ph3.x86_64.rpm | size : 344K , sha256 : f7bd2014f389112d55ebc85a8cc0ebfd6ff368f358c35b3247376459773ce3a3 , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-ice-1.8.3-4.19.288-1.ph3.x86_64.rpm | size : 368K , sha256 : d848ef371b96282d00bdc2058a5b4925f2937b844ce78fdcd62929f37aa38bfa , build time : Fri, 28 Jul 2023 20:30:33 UTC
  
linux-rt-drivers-intel-ice-1.9.11-4.19.288-1.ph3.x86_64.rpm | size : 380K , sha256 : 1f5a22cb7b5b14ed0b26cb63441b1a1a0bbd14be6d0395f761a271740cff3a4f , build time : Fri, 28 Jul 2023 20:30:33 UTC
