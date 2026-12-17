



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-91-0882

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2026-06-16

Affected Release: 5.0-91

## Details

Updates of ['linux', 'python3-lxml', 'python3-mistune', 'ruby', 'python3-ujson', 'python3-mako', 'python3', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-43125](https://nvd.nist.gov/vuln/detail/CVE-2026-43125)']

linux-esx - ['[CVE-2026-43125](https://nvd.nist.gov/vuln/detail/CVE-2026-43125)']

### Important

linux - ['[BDSA-2026-8894](https://nvd.nist.gov/vuln/detail/BDSA-2026-8894)', '[CVE-2026-43215](https://nvd.nist.gov/vuln/detail/CVE-2026-43215)', '[CVE-2026-43249](https://nvd.nist.gov/vuln/detail/CVE-2026-43249)', '[CVE-2026-31709](https://nvd.nist.gov/vuln/detail/CVE-2026-31709)', '[CVE-2026-43239](https://nvd.nist.gov/vuln/detail/CVE-2026-43239)']

python3-lxml - ['[CVE-2026-41066](https://nvd.nist.gov/vuln/detail/CVE-2026-41066)']

python3-mistune - ['[BDSA-2026-9502](https://nvd.nist.gov/vuln/detail/BDSA-2026-9502)']

ruby - ['[CVE-2026-46727](https://nvd.nist.gov/vuln/detail/CVE-2026-46727)']

python3-ujson - ['[CVE-2026-44660](https://nvd.nist.gov/vuln/detail/CVE-2026-44660)']

python3-mako - ['[CVE-2026-41205](https://nvd.nist.gov/vuln/detail/CVE-2026-41205)']

python3 - ['[CVE-2026-7210](https://nvd.nist.gov/vuln/detail/CVE-2026-7210)']

linux-esx - ['[BDSA-2026-8894](https://nvd.nist.gov/vuln/detail/BDSA-2026-8894)', '[CVE-2026-43215](https://nvd.nist.gov/vuln/detail/CVE-2026-43215)', '[CVE-2026-43249](https://nvd.nist.gov/vuln/detail/CVE-2026-43249)', '[CVE-2026-43239](https://nvd.nist.gov/vuln/detail/CVE-2026-43239)']

### Moderate

python3-mako - ['[BDSA-2026-7424](https://nvd.nist.gov/vuln/detail/BDSA-2026-7424)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.1.175-7.ph5.x86_64.rpm | size : 46M , sha256 : b05ed7dbe68116d59ac6a4285624f3660a68449f2538a51148f37d1dd087804b , build time : Tue, 16 Jun 2026 12:50:30 UTC

linux-devel-6.1.175-7.ph5.x86_64.rpm | size : 13M , sha256 : ee266d78d9f7233f2cbc782e0fffec7ada84b6317f6ea2dc4d7d523b310274d6 , build time : Tue, 16 Jun 2026 12:50:30 UTC

linux-docs-6.1.175-7.ph5.x86_64.rpm | size : 9.3M , sha256 : 7cd1fa516853c2d0f4f0a411d986fb9ad73f13ee3e7cc540ebb9bef68808f428 , build time : Tue, 16 Jun 2026 12:50:30 UTC

linux-drivers-gpu-6.1.175-7.ph5.x86_64.rpm | size : 5.2M , sha256 : 892d947faa27f9d1ec7872b6ef6e873da60d6e37d379114934258d8f154eb75d , build time : Tue, 16 Jun 2026 12:50:30 UTC

linux-drivers-intel-i40e-2.22.18-10.0601175007.ph5.x86_64.rpm | size : 268K , sha256 : 109e744eca138a8fa5246b95d98c41f8611e253f4a0203584f353077aae5bbe5 , build time : Tue, 16 Jun 2026 13:52:40 UTC

linux-drivers-intel-i40e-docs-2.22.18-10.0601175007.ph5.x86_64.rpm | size : 12K , sha256 : 07fc6db571e88fa9714c6038c046457a1fdac12d6e02d43f74679f33f3ae5103 , build time : Tue, 16 Jun 2026 13:52:40 UTC

linux-drivers-intel-iavf-4.9.5-9.0601175007.ph5.x86_64.rpm | size : 108K , sha256 : 144eccb4549c6f383ea2508a7b0eae208a2a9a768b26e514911eb5576d08ed88 , build time : Tue, 16 Jun 2026 13:52:47 UTC

linux-drivers-intel-iavf-docs-4.9.5-9.0601175007.ph5.x86_64.rpm | size : 12K , sha256 : 0327c8181e0e235090cc36cc701c7c09568ccf7c01bcd5eb1731694ae660dc07 , build time : Tue, 16 Jun 2026 13:52:47 UTC

linux-drivers-intel-ice-1.13.7-9.0601175007.ph5.x86_64.rpm | size : 524K , sha256 : 7188899dda02c861c1e15222adf70ca201ff88542bf19a042c84b450618921d2 , build time : Tue, 16 Jun 2026 13:52:30 UTC

linux-drivers-intel-ice-docs-1.13.7-9.0601175007.ph5.x86_64.rpm | size : 12K , sha256 : 42a4038c8b156263a05fcc27e881d4e4a597248ba848fb9403ccd0daeddf8476 , build time : Tue, 16 Jun 2026 13:52:30 UTC

linux-drivers-sound-6.1.175-7.ph5.x86_64.rpm | size : 1016K , sha256 : 38fee3a198d5536382a6ff354e7734ad8f0f0879df0d3df410111b1969d04caf , build time : Tue, 16 Jun 2026 12:50:30 UTC

linux-esx-6.1.175-7.ph5.x86_64.rpm | size : 17M , sha256 : 5364379daab3b7d72a9afd38a44e92036199072f6302634af1125ae51f22a3fb , build time : Tue, 16 Jun 2026 12:50:31 UTC

linux-esx-devel-6.1.175-7.ph5.x86_64.rpm | size : 12M , sha256 : 91180d1de48e5c497f6acce56cab41f1b366363ef193906ed2fe6bf8beacf195 , build time : Tue, 16 Jun 2026 12:50:31 UTC

linux-esx-docs-6.1.175-7.ph5.x86_64.rpm | size : 9.3M , sha256 : 0e194ab696097525d27f2decfbb9d7c4ee82c3eb6ebd6811329ac88cce1ece72 , build time : Tue, 16 Jun 2026 12:50:31 UTC

linux-esx-drivers-intel-i40e-2.22.18-10.0601175007.ph5.x86_64.rpm | size : 232K , sha256 : 95e00bc5a515fe37f6225943519320e2689c14b1cd392969ba683b2f31389346 , build time : Tue, 16 Jun 2026 13:21:51 UTC

linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175007.ph5.x86_64.rpm | size : 12K , sha256 : c82ec577ad1d17983bbe1b4fcfa9db012c96454d334cd2ac3d2f2ff0952bc287 , build time : Tue, 16 Jun 2026 13:21:51 UTC

linux-esx-drivers-intel-iavf-4.9.5-9.0601175007.ph5.x86_64.rpm | size : 96K , sha256 : fb9c6be3d6eadfd12bb474f82dec9b76d6819b745458b997245bbde746ea88a3 , build time : Tue, 16 Jun 2026 13:22:02 UTC

linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175007.ph5.x86_64.rpm | size : 12K , sha256 : d328d47743ffabe901e8db8f7be22e87320dbe4805672adaddbe036570df4c88 , build time : Tue, 16 Jun 2026 13:22:02 UTC

linux-esx-drivers-intel-ice-1.13.7-9.0601175007.ph5.x86_64.rpm | size : 456K , sha256 : 963182cbb5f5996e989957ec585720392e2785556187feebf8a278c8a1ad5947 , build time : Tue, 16 Jun 2026 13:21:56 UTC

linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175007.ph5.x86_64.rpm | size : 12K , sha256 : 008903b51abff80f5cf24a6b569bd2704d714a67547a288d771d274d298c007e , build time : Tue, 16 Jun 2026 13:21:56 UTC

linux-rt-6.1.175-7.ph5.x86_64.rpm | size : 33M , sha256 : 5305a360d19da26f0ff00be5b612afb2eb01745bc5f60d16fad163cce4d9e546 , build time : Tue, 16 Jun 2026 12:50:26 UTC

linux-rt-devel-6.1.175-7.ph5.x86_64.rpm | size : 12M , sha256 : e4e31c1c431b73e7a391dbfd5f5022fa523434352b8da460a5309b4d3e2b7474 , build time : Tue, 16 Jun 2026 12:50:26 UTC

linux-rt-docs-6.1.175-7.ph5.x86_64.rpm | size : 9.3M , sha256 : c532182bdcc438caa1c7af54795b19c145d9ece13780fe98e0af098b02ccd999 , build time : Tue, 16 Jun 2026 12:50:26 UTC

linux-rt-drivers-intel-i40e-2.25.7-8.0601175007.ph5.x86_64.rpm | size : 264K , sha256 : 6606eaa00e462c10f71fedb76852a25695ecb66ddb1b22dd3de590e6e1937d51 , build time : Tue, 16 Jun 2026 13:34:37 UTC

linux-rt-drivers-intel-i40e-docs-2.25.7-8.0601175007.ph5.x86_64.rpm | size : 12K , sha256 : a66df565b534e1abe19d45b4e9461a9cf5bb91a1c9185aafd9b4f0da30e9e5ed , build time : Tue, 16 Jun 2026 13:34:37 UTC

linux-rt-drivers-intel-iavf-4.11.1-7.0601175007.ph5.x86_64.rpm | size : 108K , sha256 : 86697d08334c17371ebd9ba5fa9b685a1cd76f87290df5758ab511a1f9c462f1 , build time : Tue, 16 Jun 2026 13:34:30 UTC

linux-rt-drivers-intel-iavf-docs-4.11.1-7.0601175007.ph5.x86_64.rpm | size : 12K , sha256 : 94ee8c0eab2979ac8816fc791b00d1cefa4e940eaa97000ba7c71161d5a6f422 , build time : Tue, 16 Jun 2026 13:34:30 UTC

linux-rt-drivers-intel-ice-1.14.9-7.0601175007.ph5.x86_64.rpm | size : 500K , sha256 : df6f6695fa415a1f96b5b477df51c38fea77478e9dfd7bf8fdf526e56dae7902 , build time : Tue, 16 Jun 2026 13:34:22 UTC

linux-rt-drivers-intel-ice-docs-1.14.9-7.0601175007.ph5.x86_64.rpm | size : 48K , sha256 : cd22145552d05fbfabff8fae351dc8f2ca4e02bf5063e003ba3a0c506fc392ed , build time : Tue, 16 Jun 2026 13:34:22 UTC

linux-rt-stalld-ebpf-plugin-6.1.175-7.ph5.x86_64.rpm | size : 84K , sha256 : a98a70b6d07033200382bc4864fed8312f18cbb202872efafa03193a5459f3f1 , build time : Tue, 16 Jun 2026 12:50:26 UTC

python3-lxml-6.1.1-1.ph5.x86_64.rpm | size : 1.5M , sha256 : f2f40218f9521387b635841ecde480c8f293882380f0a495269643c2d400a651 , build time : Tue, 16 Jun 2026 14:25:08 UTC

python3-mistune-3.2.0-3.ph5.noarch.rpm | size : 136K , sha256 : 4a63509c402178f6f09f573ad1ae591296264dd03117377ef6f70c34bdfe05dd , build time : Tue, 16 Jun 2026 14:25:05 UTC

ruby-4.0.5-1.ph5.x86_64.rpm | size : 15M , sha256 : 83587ef7e75922c46c8be740b1f94d02144720013f0cbec65324951fef7cbdc1 , build time : Tue, 16 Jun 2026 14:14:51 UTC

ruby-devel-4.0.5-1.ph5.x86_64.rpm | size : 16K , sha256 : c57f33c89ba51f5a8940c06f059497028758d5fdf968a0d53144fdb671da584e , build time : Tue, 16 Jun 2026 14:14:51 UTC

python3-ujson-5.4.0-6.ph5.x86_64.rpm | size : 52K , sha256 : f6e8fc325bf47a4a740d8ccab64b45237d2ac0f2de58bac39ec0939224796507 , build time : Tue, 16 Jun 2026 14:25:09 UTC

python3-mako-1.2.4-4.ph5.noarch.rpm | size : 192K , sha256 : 441b4ebb1e488dd80089cc8e754d75b41a8e876f9d547e1d545db1851570dfd2 , build time : Tue, 16 Jun 2026 14:25:19 UTC

python3-3.14.5-2.ph5.x86_64.rpm | size : 1.9M , sha256 : 10e5592449175cd608c211f038273c82088678030fb83127e1d4b33b16772c6e , build time : Tue, 16 Jun 2026 14:14:53 UTC

python3-curses-3.14.5-2.ph5.x86_64.rpm | size : 72K , sha256 : 7c9d3b0da2a8ab1409a2f4fbec928fe7e04c223f4c64eab284fddc6ab4229fb0 , build time : Tue, 16 Jun 2026 14:14:53 UTC

python3-devel-3.14.5-2.ph5.x86_64.rpm | size : 376K , sha256 : 1b03f7f7f88d4f897a1bf13c5633b745a440787da55924424a275eeedebf5dab , build time : Tue, 16 Jun 2026 14:14:53 UTC

python3-libs-3.14.5-2.ph5.x86_64.rpm | size : 38M , sha256 : 8e13598c5ba32ce08d94e9f0b036831e35147db2fe101632bd879b75feb79129 , build time : Tue, 16 Jun 2026 14:14:53 UTC

python3-lxml-6.1.1-1.ph5.x86_64.rpm | size : 1.5M , sha256 : f2f40218f9521387b635841ecde480c8f293882380f0a495269643c2d400a651 , build time : Tue, 16 Jun 2026 14:25:08 UTC

python3-macros-3.14.5-2.ph5.noarch.rpm | size : 24K , sha256 : fb7c9953bd5fa868a243c3f7e14b23bdb3d33bb19d7f0e955a7381effb3932d6 , build time : Tue, 16 Jun 2026 14:14:53 UTC

python3-mako-1.2.4-4.ph5.noarch.rpm | size : 192K , sha256 : 441b4ebb1e488dd80089cc8e754d75b41a8e876f9d547e1d545db1851570dfd2 , build time : Tue, 16 Jun 2026 14:25:19 UTC

python3-mistune-3.2.0-3.ph5.noarch.rpm | size : 136K , sha256 : 4a63509c402178f6f09f573ad1ae591296264dd03117377ef6f70c34bdfe05dd , build time : Tue, 16 Jun 2026 14:25:05 UTC

python3-test-3.14.5-2.ph5.x86_64.rpm | size : 4.5M , sha256 : 3ec890a8f7e5a69d763d1e387c94381cd5023bb30902a7bec38ae560a0f62c7f , build time : Tue, 16 Jun 2026 14:14:53 UTC

python3-ujson-5.4.0-6.ph5.x86_64.rpm | size : 52K , sha256 : f6e8fc325bf47a4a740d8ccab64b45237d2ac0f2de58bac39ec0939224796507 , build time : Tue, 16 Jun 2026 14:25:09 UTC

python3-xml-3.14.5-2.ph5.x86_64.rpm | size : 108K , sha256 : 253088d96a396659eb9455a48e22726dece888803f7cf62b2d1d8bac30356990 , build time : Tue, 16 Jun 2026 14:14:53 UTC

linux-esx-6.1.175-7.ph5.x86_64.rpm | size : 17M , sha256 : 5364379daab3b7d72a9afd38a44e92036199072f6302634af1125ae51f22a3fb , build time : Tue, 16 Jun 2026 12:50:31 UTC

linux-esx-devel-6.1.175-7.ph5.x86_64.rpm | size : 12M , sha256 : 91180d1de48e5c497f6acce56cab41f1b366363ef193906ed2fe6bf8beacf195 , build time : Tue, 16 Jun 2026 12:50:31 UTC

linux-esx-docs-6.1.175-7.ph5.x86_64.rpm | size : 9.3M , sha256 : 0e194ab696097525d27f2decfbb9d7c4ee82c3eb6ebd6811329ac88cce1ece72 , build time : Tue, 16 Jun 2026 12:50:31 UTC

linux-esx-drivers-intel-i40e-2.22.18-10.0601175007.ph5.x86_64.rpm | size : 232K , sha256 : 95e00bc5a515fe37f6225943519320e2689c14b1cd392969ba683b2f31389346 , build time : Tue, 16 Jun 2026 13:21:51 UTC

linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601175007.ph5.x86_64.rpm | size : 12K , sha256 : c82ec577ad1d17983bbe1b4fcfa9db012c96454d334cd2ac3d2f2ff0952bc287 , build time : Tue, 16 Jun 2026 13:21:51 UTC

linux-esx-drivers-intel-iavf-4.9.5-9.0601175007.ph5.x86_64.rpm | size : 96K , sha256 : fb9c6be3d6eadfd12bb474f82dec9b76d6819b745458b997245bbde746ea88a3 , build time : Tue, 16 Jun 2026 13:22:02 UTC

linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601175007.ph5.x86_64.rpm | size : 12K , sha256 : d328d47743ffabe901e8db8f7be22e87320dbe4805672adaddbe036570df4c88 , build time : Tue, 16 Jun 2026 13:22:02 UTC

linux-esx-drivers-intel-ice-1.13.7-9.0601175007.ph5.x86_64.rpm | size : 456K , sha256 : 963182cbb5f5996e989957ec585720392e2785556187feebf8a278c8a1ad5947 , build time : Tue, 16 Jun 2026 13:21:56 UTC

linux-esx-drivers-intel-ice-docs-1.13.7-9.0601175007.ph5.x86_64.rpm | size : 12K , sha256 : 008903b51abff80f5cf24a6b569bd2704d714a67547a288d771d274d298c007e , build time : Tue, 16 Jun 2026 13:21:56 UTC
