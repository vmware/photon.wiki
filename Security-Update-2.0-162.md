



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0162
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-06-11
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'docker', 'linux-secure', 'vim', 'linux-esx', 'linux', 'sqlite'] packages of Photon OS have 
been released.
## Affected Packages

### Critical
  
linux-aws - ['[CVE-2018-20961](https://nvd.nist.gov/vuln/detail/CVE-2018-20961)']
  
linux-secure - ['[CVE-2018-20961](https://nvd.nist.gov/vuln/detail/CVE-2018-20961)']
  
linux-esx - ['[CVE-2018-20961](https://nvd.nist.gov/vuln/detail/CVE-2018-20961)']
  
sqlite - ['[CVE-2019-8457](https://nvd.nist.gov/vuln/detail/CVE-2019-8457)']

### Important
  
docker - ['[CVE-2018-15664](https://nvd.nist.gov/vuln/detail/CVE-2018-15664)']
  
vim - ['[CVE-2019-12735](https://nvd.nist.gov/vuln/detail/CVE-2019-12735)']

### Moderate
  
linux-aws - ['[CVE-2019-15666](https://nvd.nist.gov/vuln/detail/CVE-2019-15666)', 
'[CVE-2019-20095](https://nvd.nist.gov/vuln/detail/CVE-2019-20095)', 
'[CVE-2019-19966](https://nvd.nist.gov/vuln/detail/CVE-2019-19966)']
  
linux-secure - ['[CVE-2019-15666](https://nvd.nist.gov/vuln/detail/CVE-2019-15666)', 
'[CVE-2019-20095](https://nvd.nist.gov/vuln/detail/CVE-2019-20095)', 
'[CVE-2019-19966](https://nvd.nist.gov/vuln/detail/CVE-2019-19966)']
  
linux-esx - ['[CVE-2019-15666](https://nvd.nist.gov/vuln/detail/CVE-2019-15666)', 
'[CVE-2019-20095](https://nvd.nist.gov/vuln/detail/CVE-2019-20095)', 
'[CVE-2019-19966](https://nvd.nist.gov/vuln/detail/CVE-2019-19966)']
  
linux - ['[CVE-2019-15666](https://nvd.nist.gov/vuln/detail/CVE-2019-15666)', 
'[CVE-2019-20095](https://nvd.nist.gov/vuln/detail/CVE-2019-20095)', 
'[CVE-2019-19966](https://nvd.nist.gov/vuln/detail/CVE-2019-19966)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-oprofile-4.9.180-1.ph2.x86_64.rpm | size : 36K , sha256 : 
99f50664081df3ce805a3af3b6137b1147d4765d43d6ba65f9bfb69a0dcef795 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-4.9.180-1.ph2.x86_64.rpm | size : 17M , sha256 : 
86f99d9166bbdbbe469b5e9f30785714ffea8d66518e50697e1b6dfb6fa188bc , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-tools-4.9.180-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
53b623a5509c4a64b45455d13e072ed3dcb30b312f3a936aa753653cef70131c , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-drivers-gpu-4.9.180-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
159dfa587bc4234af461bb2bf301fe1f2dad7523c4da1278f9f9a68485539211 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-devel-4.9.180-1.ph2.x86_64.rpm | size : 11M , sha256 : 
934283c91f28f4b5e20b1af7b6d9c7524fa18f2d8071f3d5312f8992d61655c0 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-docs-4.9.180-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
33bdacb336c2f6620ec723a1615da653aab23a002004051f94970d8195e58012 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-debuginfo-4.9.180-1.ph2.x86_64.rpm | size : 466M , sha256 : 
48d740d17692d9e072ce232c3c761b6614240c4549cc5f1ae3408c3ba0456567 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-sound-4.9.180-1.ph2.x86_64.rpm | size : 264K , sha256 : 
9f6c07d9353e166f2a1bb1d5959644b59ac508338b6c41238ed1830fbaf230e2 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-oprofile-4.9.180-1.ph2.x86_64.rpm | size : 36K , sha256 : 
99f50664081df3ce805a3af3b6137b1147d4765d43d6ba65f9bfb69a0dcef795 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-4.9.180-1.ph2.x86_64.rpm | size : 17M , sha256 : 
86f99d9166bbdbbe469b5e9f30785714ffea8d66518e50697e1b6dfb6fa188bc , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-tools-4.9.180-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
53b623a5509c4a64b45455d13e072ed3dcb30b312f3a936aa753653cef70131c , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-drivers-gpu-4.9.180-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
159dfa587bc4234af461bb2bf301fe1f2dad7523c4da1278f9f9a68485539211 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-devel-4.9.180-1.ph2.x86_64.rpm | size : 11M , sha256 : 
934283c91f28f4b5e20b1af7b6d9c7524fa18f2d8071f3d5312f8992d61655c0 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-docs-4.9.180-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
33bdacb336c2f6620ec723a1615da653aab23a002004051f94970d8195e58012 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-debuginfo-4.9.180-1.ph2.x86_64.rpm | size : 466M , sha256 : 
48d740d17692d9e072ce232c3c761b6614240c4549cc5f1ae3408c3ba0456567 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-sound-4.9.180-1.ph2.x86_64.rpm | size : 264K , sha256 : 
9f6c07d9353e166f2a1bb1d5959644b59ac508338b6c41238ed1830fbaf230e2 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
docker-doc-18.06.2-3.ph2.x86_64.rpm | size : 232K , sha256 : 
41f16b5b036b64a4d875122903edf9c3c0029f1689294b9c56bafdd59929c059 , build time : Mon, 10 Jun 2019 18:46:57 UTC
  
docker-18.06.2-3.ph2.x86_64.rpm | size : 55M , sha256 : eb000cd4497d17a812eefbf0fa29c8e4facb252b752f10efb6bba9efb4cb2e7b
 , build time : Mon, 10 Jun 2019 18:46:57 UTC
  
linux-secure-lkcm-4.9.180-1.ph2.x86_64.rpm | size : 28K , sha256 : 
b5285f5af6f7dffafe7be3fbe3c69a5a173c9314c82c36e55077ac50e8f983f1 , build time : Mon, 10 Jun 2019 19:08:12 UTC
  
linux-secure-4.9.180-1.ph2.x86_64.rpm | size : 22M , sha256 : 
0bb5e0ac4f401a0808b022daa4068397527455f6f317408205dfdaa0f91f34f0 , build time : Tue, 11 Jun 2019 21:36:37 UTC
  
linux-secure-docs-4.9.180-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
69b6c88765dba3e0a50e903411f03cd27134c530664955e5d1858fa63896b63e , build time : Mon, 10 Jun 2019 19:08:12 UTC
  
linux-secure-debuginfo-4.9.180-1.ph2.x86_64.rpm | size : 179M , sha256 : 
e8b04eefa23c72b7826979085e49ca4ebd459bf8904ea45363cf9ef851b00572 , build time : Mon, 10 Jun 2019 19:08:12 UTC
  
linux-secure-devel-4.9.180-1.ph2.x86_64.rpm | size : 11M , sha256 : 
af20492d2dc83c665fdc64fcdefc779e7cee8480354ba497739fa27ec122c44b , build time : Mon, 10 Jun 2019 19:08:12 UTC
  
linux-secure-lkcm-4.9.180-1.ph2.x86_64.rpm | size : 28K , sha256 : 
b5285f5af6f7dffafe7be3fbe3c69a5a173c9314c82c36e55077ac50e8f983f1 , build time : Mon, 10 Jun 2019 19:08:12 UTC
  
linux-secure-4.9.180-1.ph2.x86_64.rpm | size : 22M , sha256 : 
0bb5e0ac4f401a0808b022daa4068397527455f6f317408205dfdaa0f91f34f0 , build time : Tue, 11 Jun 2019 21:36:37 UTC
  
linux-secure-docs-4.9.180-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
69b6c88765dba3e0a50e903411f03cd27134c530664955e5d1858fa63896b63e , build time : Mon, 10 Jun 2019 19:08:12 UTC
  
linux-secure-debuginfo-4.9.180-1.ph2.x86_64.rpm | size : 179M , sha256 : 
e8b04eefa23c72b7826979085e49ca4ebd459bf8904ea45363cf9ef851b00572 , build time : Mon, 10 Jun 2019 19:08:12 UTC
  
linux-secure-devel-4.9.180-1.ph2.x86_64.rpm | size : 11M , sha256 : 
af20492d2dc83c665fdc64fcdefc779e7cee8480354ba497739fa27ec122c44b , build time : Mon, 10 Jun 2019 19:08:12 UTC
  
vim-extra-8.0.0533-7.ph2.x86_64.rpm | size : 9.0M , sha256 : 
0eda6a4a0be6a8da3abbac894b0f50a5db0b3262b9d9823af5b90013e9d0eb9d , build time : Mon, 10 Jun 2019 18:43:09 UTC
  
vim-8.0.0533-7.ph2.x86_64.rpm | size : 1.2M , sha256 : f915f754b60dccc6f8c739ac7eb150ba9b5901c2644f13a789b34a607dcabb71 
, build time : Mon, 10 Jun 2019 18:43:09 UTC
  
linux-esx-debuginfo-4.9.180-1.ph2.x86_64.rpm | size : 205M , sha256 : 
657edd9f2d491222b26eecaf5af52360975a2ef156c761d0f31bb4f52ee51705 , build time : Mon, 10 Jun 2019 19:05:58 UTC
  
linux-esx-devel-4.9.180-1.ph2.x86_64.rpm | size : 11M , sha256 : 
48d69d4485ab716f3f14a9edde105965124f57ad63b826dc72e0195fd350381c , build time : Mon, 10 Jun 2019 19:05:58 UTC
  
linux-esx-docs-4.9.180-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d5ad793c5a5958001df442ce923e61678ad18fa2241689bed2ee656075b34823 , build time : Mon, 10 Jun 2019 19:05:58 UTC
  
linux-esx-4.9.180-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
59ec4979d73e31d430430f6d782f8fb9ff3b2a5319e0b1766ecb2abaf9bb8164 , build time : Tue, 11 Jun 2019 21:36:30 UTC
  
linux-esx-debuginfo-4.9.180-1.ph2.x86_64.rpm | size : 205M , sha256 : 
657edd9f2d491222b26eecaf5af52360975a2ef156c761d0f31bb4f52ee51705 , build time : Mon, 10 Jun 2019 19:05:58 UTC
  
linux-esx-devel-4.9.180-1.ph2.x86_64.rpm | size : 11M , sha256 : 
48d69d4485ab716f3f14a9edde105965124f57ad63b826dc72e0195fd350381c , build time : Mon, 10 Jun 2019 19:05:58 UTC
  
linux-esx-docs-4.9.180-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d5ad793c5a5958001df442ce923e61678ad18fa2241689bed2ee656075b34823 , build time : Mon, 10 Jun 2019 19:05:58 UTC
  
linux-esx-4.9.180-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
59ec4979d73e31d430430f6d782f8fb9ff3b2a5319e0b1766ecb2abaf9bb8164 , build time : Tue, 11 Jun 2019 21:36:30 UTC
  
linux-4.9.180-1.ph2.x86_64.rpm | size : 20M , sha256 : 5a28c992bde5e371ffaa05c15735690e159edf4c7b8f402f8fb9aa685a190413 
, build time : Tue, 11 Jun 2019 21:36:20 UTC
  
linux-aws-tools-4.9.180-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
53b623a5509c4a64b45455d13e072ed3dcb30b312f3a936aa753653cef70131c , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-secure-4.9.180-1.ph2.x86_64.rpm | size : 22M , sha256 : 
0bb5e0ac4f401a0808b022daa4068397527455f6f317408205dfdaa0f91f34f0 , build time : Tue, 11 Jun 2019 21:36:37 UTC
  
linux-aws-devel-4.9.180-1.ph2.x86_64.rpm | size : 11M , sha256 : 
934283c91f28f4b5e20b1af7b6d9c7524fa18f2d8071f3d5312f8992d61655c0 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-aws-docs-4.9.180-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
33bdacb336c2f6620ec723a1615da653aab23a002004051f94970d8195e58012 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-secure-debuginfo-4.9.180-1.ph2.x86_64.rpm | size : 179M , sha256 : 
e8b04eefa23c72b7826979085e49ca4ebd459bf8904ea45363cf9ef851b00572 , build time : Mon, 10 Jun 2019 19:08:12 UTC
  
linux-secure-devel-4.9.180-1.ph2.x86_64.rpm | size : 11M , sha256 : 
af20492d2dc83c665fdc64fcdefc779e7cee8480354ba497739fa27ec122c44b , build time : Mon, 10 Jun 2019 19:08:12 UTC
  
linux-esx-docs-4.9.180-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d5ad793c5a5958001df442ce923e61678ad18fa2241689bed2ee656075b34823 , build time : Mon, 10 Jun 2019 19:05:58 UTC
  
linux-aws-drivers-gpu-4.9.180-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
159dfa587bc4234af461bb2bf301fe1f2dad7523c4da1278f9f9a68485539211 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-oprofile-4.9.180-1.ph2.x86_64.rpm | size : 48K , sha256 : 
eecd70e2d76c9233aa19bd030b83c306f161dcf17d38ed73dbff40da1a584ddc , build time : Mon, 10 Jun 2019 19:11:38 UTC
  
linux-devel-4.9.180-1.ph2.x86_64.rpm | size : 11M , sha256 : 
efec0eeb328ae0c747fae959d5a47191e5e9d0fd33c59e6dc80d0e445bb126d0 , build time : Mon, 10 Jun 2019 19:11:38 UTC
  
linux-aws-oprofile-4.9.180-1.ph2.x86_64.rpm | size : 36K , sha256 : 
99f50664081df3ce805a3af3b6137b1147d4765d43d6ba65f9bfb69a0dcef795 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-secure-lkcm-4.9.180-1.ph2.x86_64.rpm | size : 28K , sha256 : 
b5285f5af6f7dffafe7be3fbe3c69a5a173c9314c82c36e55077ac50e8f983f1 , build time : Mon, 10 Jun 2019 19:08:12 UTC
  
linux-sound-4.9.180-1.ph2.x86_64.rpm | size : 268K , sha256 : 
ac4ccec6778dff0048332e11f88a581ccc05e03840e812b9b20468e73ff1d907 , build time : Mon, 10 Jun 2019 19:11:38 UTC
  
linux-tools-4.9.180-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
bf7987619e88a3c4728a4678662c35a38f1bc12175c106693ac15acd125b26f3 , build time : Mon, 10 Jun 2019 19:11:38 UTC
  
linux-aws-sound-4.9.180-1.ph2.x86_64.rpm | size : 264K , sha256 : 
9f6c07d9353e166f2a1bb1d5959644b59ac508338b6c41238ed1830fbaf230e2 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-debuginfo-4.9.180-1.ph2.x86_64.rpm | size : 475M , sha256 : 
8cb432409263bb05b7e5e201638fac415ee05fdf7ca5e00c6ffe0d06e38609f9 , build time : Mon, 10 Jun 2019 19:11:38 UTC
  
linux-api-headers-4.9.180-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
ef7312ad85e3e8252efdf3b9f2192cb2754dc12517a4e8461068409c0e9f864c , build time : Mon, 10 Jun 2019 18:23:35 UTC
  
linux-drivers-gpu-4.9.180-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
388887de8d2dfc063c9db1a08a451ebdbd12e90a6bd4a164fcd879c5654da506 , build time : Mon, 10 Jun 2019 19:11:38 UTC
  
linux-aws-4.9.180-1.ph2.x86_64.rpm | size : 17M , sha256 : 
86f99d9166bbdbbe469b5e9f30785714ffea8d66518e50697e1b6dfb6fa188bc , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-esx-devel-4.9.180-1.ph2.x86_64.rpm | size : 11M , sha256 : 
48d69d4485ab716f3f14a9edde105965124f57ad63b826dc72e0195fd350381c , build time : Mon, 10 Jun 2019 19:05:58 UTC
  
linux-docs-4.9.180-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
97a096e74664d19140a5f546e03f23744e88f7dcc873785fac081cb2c030a987 , build time : Mon, 10 Jun 2019 19:11:38 UTC
  
linux-secure-docs-4.9.180-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
69b6c88765dba3e0a50e903411f03cd27134c530664955e5d1858fa63896b63e , build time : Mon, 10 Jun 2019 19:08:12 UTC
  
linux-aws-debuginfo-4.9.180-1.ph2.x86_64.rpm | size : 466M , sha256 : 
48d740d17692d9e072ce232c3c761b6614240c4549cc5f1ae3408c3ba0456567 , build time : Mon, 10 Jun 2019 19:11:36 UTC
  
linux-esx-4.9.180-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
59ec4979d73e31d430430f6d782f8fb9ff3b2a5319e0b1766ecb2abaf9bb8164 , build time : Tue, 11 Jun 2019 21:36:30 UTC
  
linux-esx-debuginfo-4.9.180-1.ph2.x86_64.rpm | size : 205M , sha256 : 
657edd9f2d491222b26eecaf5af52360975a2ef156c761d0f31bb4f52ee51705 , build time : Mon, 10 Jun 2019 19:05:58 UTC
  
sqlite-3.27.2-3.ph2.x86_64.rpm | size : 712K , sha256 : ab8af10071d4946525e078b886f5d7069c1c549007ba86f530ba9a8c9eae8eae
 , build time : Mon, 10 Jun 2019 18:33:31 UTC
  
sqlite-devel-3.27.2-3.ph2.x86_64.rpm | size : 156K , sha256 : 
3ccf6e0cf50180acd66e144b9e023a660db2d26f605cfbba4632ca3f4ac659f0 , build time : Mon, 10 Jun 2019 18:33:31 UTC
  
sqlite-libs-3.27.2-3.ph2.x86_64.rpm | size : 604K , sha256 : 
e3b5b298d8c3c47f6fcde2dfd7037b006ef3a45cec6e0f60b8587922f96595b3 , build time : Mon, 10 Jun 2019 18:33:31 UTC
  
sqlite-debuginfo-3.27.2-3.ph2.x86_64.rpm | size : 5.1M , sha256 : 
970422f894ea7ff1c52f1f2ba3b5337dfb8900e5521854d119d55d919966b022 , build time : Mon, 10 Jun 2019 18:33:31 UTC
