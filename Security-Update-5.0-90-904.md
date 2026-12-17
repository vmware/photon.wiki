



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2026-5.0-90-0904

Type            : Security

Severity        : ['Critical', 'Important']

Issue date      : 2026-06-27

Affected Release: 5.0-90

## Details

Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Critical

linux - ['[CVE-2026-46195](https://nvd.nist.gov/vuln/detail/CVE-2026-46195)']

linux-esx - ['[CVE-2026-46195](https://nvd.nist.gov/vuln/detail/CVE-2026-46195)']

### Important

linux - ['[CVE-2026-46180](https://nvd.nist.gov/vuln/detail/CVE-2026-46180)', '[CVE-2026-43303](https://nvd.nist.gov/vuln/detail/CVE-2026-43303)', '[CVE-2026-46190](https://nvd.nist.gov/vuln/detail/CVE-2026-46190)', '[CVE-2026-46208](https://nvd.nist.gov/vuln/detail/CVE-2026-46208)', '[CVE-2026-31700](https://nvd.nist.gov/vuln/detail/CVE-2026-31700)', '[CVE-2026-43116](https://nvd.nist.gov/vuln/detail/CVE-2026-43116)', '[CVE-2026-45996](https://nvd.nist.gov/vuln/detail/CVE-2026-45996)', '[CVE-2026-31715](https://nvd.nist.gov/vuln/detail/CVE-2026-31715)', '[CVE-2026-46125](https://nvd.nist.gov/vuln/detail/CVE-2026-46125)', '[CVE-2026-45991](https://nvd.nist.gov/vuln/detail/CVE-2026-45991)', '[CVE-2026-46191](https://nvd.nist.gov/vuln/detail/CVE-2026-46191)', '[CVE-2026-31709](https://nvd.nist.gov/vuln/detail/CVE-2026-31709)', '[CVE-2026-45999](https://nvd.nist.gov/vuln/detail/CVE-2026-45999)', '[CVE-2026-31712](https://nvd.nist.gov/vuln/detail/CVE-2026-31712)', '[CVE-2026-46052](https://nvd.nist.gov/vuln/detail/CVE-2026-46052)']

linux-esx - ['[CVE-2026-46180](https://nvd.nist.gov/vuln/detail/CVE-2026-46180)', '[CVE-2026-43303](https://nvd.nist.gov/vuln/detail/CVE-2026-43303)', '[CVE-2026-46190](https://nvd.nist.gov/vuln/detail/CVE-2026-46190)', '[CVE-2026-46208](https://nvd.nist.gov/vuln/detail/CVE-2026-46208)', '[CVE-2026-46110](https://nvd.nist.gov/vuln/detail/CVE-2026-46110)', '[CVE-2026-31700](https://nvd.nist.gov/vuln/detail/CVE-2026-31700)', '[CVE-2026-43116](https://nvd.nist.gov/vuln/detail/CVE-2026-43116)', '[CVE-2026-45996](https://nvd.nist.gov/vuln/detail/CVE-2026-45996)', '[CVE-2026-31715](https://nvd.nist.gov/vuln/detail/CVE-2026-31715)', '[CVE-2026-46125](https://nvd.nist.gov/vuln/detail/CVE-2026-46125)', '[CVE-2026-45991](https://nvd.nist.gov/vuln/detail/CVE-2026-45991)', '[CVE-2026-46191](https://nvd.nist.gov/vuln/detail/CVE-2026-46191)', '[CVE-2026-31709](https://nvd.nist.gov/vuln/detail/CVE-2026-31709)', '[CVE-2026-45999](https://nvd.nist.gov/vuln/detail/CVE-2026-45999)', '[CVE-2026-31712](https://nvd.nist.gov/vuln/detail/CVE-2026-31712)', '[CVE-2026-46052](https://nvd.nist.gov/vuln/detail/CVE-2026-46052)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-6.1.176-1.ph5.x86_64.rpm | size : 46M , sha256 : f1cbfde6108f4e8a884427f09d92eaf9162286ee1e399cf75dc02f2f7b858f2d , build time : Sat, 27 Jun 2026 12:48:22 UTC

linux-devel-6.1.176-1.ph5.x86_64.rpm | size : 13M , sha256 : c5adcfcbb17096ba53acd56dacd194665892ca702a90892d6a9f1fc967df8b67 , build time : Sat, 27 Jun 2026 12:48:22 UTC

linux-docs-6.1.176-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 04fe1ef273657122203a9e52da8153c7c146757e5c3a33d565a59ef8eea553d8 , build time : Sat, 27 Jun 2026 12:48:22 UTC

linux-drivers-gpu-6.1.176-1.ph5.x86_64.rpm | size : 5.2M , sha256 : 43f6650a527a160edb54b00e783a35f2d1968ee24d8bed76dff317c07c753d17 , build time : Sat, 27 Jun 2026 12:48:22 UTC

linux-drivers-intel-i40e-2.22.18-10.0601176001.ph5.x86_64.rpm | size : 268K , sha256 : 3e0787fdd8fa2c87b183f936d5eef12491f6ca665795a7bf0dac7ac8243a284d , build time : Sat, 27 Jun 2026 13:47:01 UTC

linux-drivers-intel-i40e-docs-2.22.18-10.0601176001.ph5.x86_64.rpm | size : 12K , sha256 : 35b83644494a94875e4cc9b46a7eae4399c1997663750822aa8b83621c3b709f , build time : Sat, 27 Jun 2026 13:47:01 UTC

linux-drivers-intel-iavf-4.9.5-9.0601176001.ph5.x86_64.rpm | size : 108K , sha256 : 72ccbbe76aad89ee8d0c5b6ef90fa39cfe664bb5993ff3e088b35cd9eab0a821 , build time : Sat, 27 Jun 2026 13:47:10 UTC

linux-drivers-intel-iavf-docs-4.9.5-9.0601176001.ph5.x86_64.rpm | size : 12K , sha256 : 779352988c2e0639877137e2e3018601f8a2b7674890eefe19b01a4f0190283e , build time : Sat, 27 Jun 2026 13:47:10 UTC

linux-drivers-intel-ice-1.13.7-9.0601176001.ph5.x86_64.rpm | size : 528K , sha256 : 0f9bdb705e5d73ff01243e7120bb7f3c9fcd13432ff3b837839fb02232dc9b87 , build time : Sat, 27 Jun 2026 13:46:53 UTC

linux-drivers-intel-ice-docs-1.13.7-9.0601176001.ph5.x86_64.rpm | size : 12K , sha256 : 3c26ab3c7d320307dec37533696bb4459ecd7f8d71aeab1446799391cc809665 , build time : Sat, 27 Jun 2026 13:46:53 UTC

linux-drivers-sound-6.1.176-1.ph5.x86_64.rpm | size : 1016K , sha256 : c6d27a3d9d809bf9580bb777a37fcdb83230a6c6aa4907600303079d38c48eed , build time : Sat, 27 Jun 2026 12:48:22 UTC

linux-esx-6.1.176-1.ph5.x86_64.rpm | size : 17M , sha256 : 6cf89bee76f459c2ed279d99aee635a54d7513dfa92d53751a6becd60e63848d , build time : Sat, 27 Jun 2026 12:48:36 UTC

linux-esx-devel-6.1.176-1.ph5.x86_64.rpm | size : 12M , sha256 : 81b8f846e970d2c71f3d4a1129095d94af363a55108732e29b5dd90a0e5bf689 , build time : Sat, 27 Jun 2026 12:48:36 UTC

linux-esx-docs-6.1.176-1.ph5.x86_64.rpm | size : 9.3M , sha256 : a375e2fcc6ca142612f1c7e28833138d6b2e20924885b874f15b12d7f3e07135 , build time : Sat, 27 Jun 2026 12:48:36 UTC

linux-esx-drivers-intel-i40e-2.22.18-10.0601176001.ph5.x86_64.rpm | size : 232K , sha256 : 1bd6e039afbea94dc3e70bd1d9379a08a926baa8bb5c535a9b0bd38c2ca1ef8a , build time : Sat, 27 Jun 2026 13:22:46 UTC

linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601176001.ph5.x86_64.rpm | size : 12K , sha256 : a5bcccb2decc1f859733996dba36c9ea0b71dff3e2e732b7588af275fe0e5bb1 , build time : Sat, 27 Jun 2026 13:22:46 UTC

linux-esx-drivers-intel-iavf-4.9.5-9.0601176001.ph5.x86_64.rpm | size : 96K , sha256 : bcb275afac776c27c7378dd50f9751224b4ba854cca362595708b79f6268dced , build time : Sat, 27 Jun 2026 13:22:34 UTC

linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601176001.ph5.x86_64.rpm | size : 12K , sha256 : 768f17dcf9576da94dc9cd8ebf4dbd78ce549463b72f107b237677f100dc3a36 , build time : Sat, 27 Jun 2026 13:22:34 UTC

linux-esx-drivers-intel-ice-1.13.7-9.0601176001.ph5.x86_64.rpm | size : 456K , sha256 : d1df8ba64cdd97f28278ea3789aa3a7839c4757df8b6ef2c08af8ce5423258ef , build time : Sat, 27 Jun 2026 13:22:39 UTC

linux-esx-drivers-intel-ice-docs-1.13.7-9.0601176001.ph5.x86_64.rpm | size : 12K , sha256 : 359196a962270e02b68169266e11e0fc94ddf16b6f88206e590ad37b773c9209 , build time : Sat, 27 Jun 2026 13:22:39 UTC

linux-python3-perf-6.1.176-1.ph5.x86_64.rpm | size : 164K , sha256 : efedf8e8fd0e4a5d466f835253ab242d88c997e8d7289af743774eec7be4883a , build time : Sat, 27 Jun 2026 14:10:17 UTC

linux-tools-6.1.176-1.ph5.x86_64.rpm | size : 2.1M , sha256 : 2866de27df92f5677ec7a878ef375d72e505baa7970267766701f743e12ddc98 , build time : Sat, 27 Jun 2026 14:10:17 UTC

linux-python3-perf-6.1.176-0.1.ph5.x86_64.rpm | size : 164K , sha256 : 4231d07de14ec399241147b9853910b9715203047bc4b870f977ee43ccf54c82 , build time : Sat, 27 Jun 2026 12:48:08 UTC

linux-rt-6.1.176-1.ph5.x86_64.rpm | size : 33M , sha256 : f0b63bed59d68d8f01614cc6098a3665e569854aa2b38836dbed5b5e9265cfca , build time : Sat, 27 Jun 2026 12:48:35 UTC

linux-rt-devel-6.1.176-1.ph5.x86_64.rpm | size : 12M , sha256 : 0ba83cd1b1ebcc1253bf1ca2d2327cf0d1e4674abcc4602c9be52a23e0bd893d , build time : Sat, 27 Jun 2026 12:48:35 UTC

linux-rt-docs-6.1.176-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 3f80ed181acc64ae9af77bbc217b6fd8a566e1bba55329004daace6f3f9687bd , build time : Sat, 27 Jun 2026 12:48:35 UTC

linux-rt-drivers-intel-i40e-2.25.7-8.0601176001.ph5.x86_64.rpm | size : 260K , sha256 : 3044701f2253703437f309eefc827dd629ae2e4e9a415f0db4ab2756b10c87fc , build time : Sat, 27 Jun 2026 13:38:06 UTC

linux-rt-drivers-intel-i40e-docs-2.25.7-8.0601176001.ph5.x86_64.rpm | size : 12K , sha256 : d92cccc194ef6ae36f251fc40336768c16c59a5b7e2c05fef449bce2a68b20ec , build time : Sat, 27 Jun 2026 13:38:06 UTC

linux-rt-drivers-intel-iavf-4.11.1-7.0601176001.ph5.x86_64.rpm | size : 108K , sha256 : 9373f18c389c01b31598c4b0c428b52b593ba6834193ae43c9cd78915fa2db88 , build time : Sat, 27 Jun 2026 13:38:20 UTC

linux-rt-drivers-intel-iavf-docs-4.11.1-7.0601176001.ph5.x86_64.rpm | size : 12K , sha256 : 33e0fe60a309d7602e0f4035ff361738476fcae15361e4eba094ccb213df87a6 , build time : Sat, 27 Jun 2026 13:38:20 UTC

linux-rt-drivers-intel-ice-1.14.9-7.0601176001.ph5.x86_64.rpm | size : 500K , sha256 : 65ceb88f4203c216dd1ad7c22c9298628bb877e5f7cb826d4cf1b9ea17835fa1 , build time : Sat, 27 Jun 2026 13:38:13 UTC

linux-rt-drivers-intel-ice-docs-1.14.9-7.0601176001.ph5.x86_64.rpm | size : 48K , sha256 : 54eee730f898faa13002b934d1233dd2776a80aa7651815f6972f73624fff436 , build time : Sat, 27 Jun 2026 13:38:13 UTC

linux-rt-stalld-ebpf-plugin-6.1.176-1.ph5.x86_64.rpm | size : 84K , sha256 : 1e3c3679d7d1394b348b45231d8ed69861b517a3c3965247dae909449e3b7e3e , build time : Sat, 27 Jun 2026 12:48:35 UTC

linux-tools-6.1.176-0.1.ph5.x86_64.rpm | size : 2.1M , sha256 : 4df55883bc1e9020cdccc96860548d3a5cbd5cf165ef1acc6827c003c0c6a862 , build time : Sat, 27 Jun 2026 12:48:08 UTC

linux-esx-6.1.176-1.ph5.x86_64.rpm | size : 17M , sha256 : 6cf89bee76f459c2ed279d99aee635a54d7513dfa92d53751a6becd60e63848d , build time : Sat, 27 Jun 2026 12:48:36 UTC

linux-esx-devel-6.1.176-1.ph5.x86_64.rpm | size : 12M , sha256 : 81b8f846e970d2c71f3d4a1129095d94af363a55108732e29b5dd90a0e5bf689 , build time : Sat, 27 Jun 2026 12:48:36 UTC

linux-esx-docs-6.1.176-1.ph5.x86_64.rpm | size : 9.3M , sha256 : a375e2fcc6ca142612f1c7e28833138d6b2e20924885b874f15b12d7f3e07135 , build time : Sat, 27 Jun 2026 12:48:36 UTC

linux-esx-drivers-intel-i40e-2.22.18-10.0601176001.ph5.x86_64.rpm | size : 232K , sha256 : 1bd6e039afbea94dc3e70bd1d9379a08a926baa8bb5c535a9b0bd38c2ca1ef8a , build time : Sat, 27 Jun 2026 13:22:46 UTC

linux-esx-drivers-intel-i40e-docs-2.22.18-10.0601176001.ph5.x86_64.rpm | size : 12K , sha256 : a5bcccb2decc1f859733996dba36c9ea0b71dff3e2e732b7588af275fe0e5bb1 , build time : Sat, 27 Jun 2026 13:22:46 UTC

linux-esx-drivers-intel-iavf-4.9.5-9.0601176001.ph5.x86_64.rpm | size : 96K , sha256 : bcb275afac776c27c7378dd50f9751224b4ba854cca362595708b79f6268dced , build time : Sat, 27 Jun 2026 13:22:34 UTC

linux-esx-drivers-intel-iavf-docs-4.9.5-9.0601176001.ph5.x86_64.rpm | size : 12K , sha256 : 768f17dcf9576da94dc9cd8ebf4dbd78ce549463b72f107b237677f100dc3a36 , build time : Sat, 27 Jun 2026 13:22:34 UTC

linux-esx-drivers-intel-ice-1.13.7-9.0601176001.ph5.x86_64.rpm | size : 456K , sha256 : d1df8ba64cdd97f28278ea3789aa3a7839c4757df8b6ef2c08af8ce5423258ef , build time : Sat, 27 Jun 2026 13:22:39 UTC

linux-esx-drivers-intel-ice-docs-1.13.7-9.0601176001.ph5.x86_64.rpm | size : 12K , sha256 : 359196a962270e02b68169266e11e0fc94ddf16b6f88206e590ad37b773c9209 , build time : Sat, 27 Jun 2026 13:22:39 UTC
