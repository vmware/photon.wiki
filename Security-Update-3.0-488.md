



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-3.0-0488
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-11-16
  
Affected Release: 3.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-rt', 'linux-secure', 'linux-aws', 'powershell'] packages of Photon OS have been
 released.
## Affected Packages

### Important
  
linux - ['[CVE-2022-3524](https://nvd.nist.gov/vuln/detail/CVE-2022-3524)', 
'[CVE-2022-3566](https://nvd.nist.gov/vuln/detail/CVE-2022-3566)', 
'[CVE-2022-3567](https://nvd.nist.gov/vuln/detail/CVE-2022-3567)']
  
linux-esx - ['[CVE-2022-3524](https://nvd.nist.gov/vuln/detail/CVE-2022-3524)', 
'[CVE-2022-3567](https://nvd.nist.gov/vuln/detail/CVE-2022-3567)']
  
linux-rt - ['[CVE-2022-3524](https://nvd.nist.gov/vuln/detail/CVE-2022-3524)', 
'[CVE-2022-3567](https://nvd.nist.gov/vuln/detail/CVE-2022-3567)']
  
linux-secure - ['[CVE-2022-3524](https://nvd.nist.gov/vuln/detail/CVE-2022-3524)', 
'[CVE-2022-3566](https://nvd.nist.gov/vuln/detail/CVE-2022-3566)', 
'[CVE-2022-3567](https://nvd.nist.gov/vuln/detail/CVE-2022-3567)']
  
linux-aws - ['[CVE-2022-3524](https://nvd.nist.gov/vuln/detail/CVE-2022-3524)', 
'[CVE-2022-3566](https://nvd.nist.gov/vuln/detail/CVE-2022-3566)', 
'[CVE-2022-3567](https://nvd.nist.gov/vuln/detail/CVE-2022-3567)']
  
powershell - ['[CVE-2022-26788](https://nvd.nist.gov/vuln/detail/CVE-2022-26788)']

### Moderate
  
powershell - ['[CVE-2022-24512](https://nvd.nist.gov/vuln/detail/CVE-2022-24512)', 
'[CVE-2020-8927](https://nvd.nist.gov/vuln/detail/CVE-2020-8927)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-rt', 'linux-secure', 'linux-aws'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
linux-4.19.264-2.ph3.x86_64.rpm | size : 23M , sha256 : 0a7e9c2fd04988b3b573744adefefd2a6dd67665118b86abb8393041563724f8
 , build time : Tue, 15 Nov 2022 17:30:59 UTC
  
linux-aws-4.19.264-2.ph3.x86_64.rpm | size : 17M , sha256 : 
90526317d7068a30a8cf32bbefb97f87cfa60175fb1301b53a2b25bba3c2c68c , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-devel-4.19.264-2.ph3.x86_64.rpm | size : 17M , sha256 : 
05abf0b599cb6cf7fad8c5071f549537098459e495d7396782fd54c87a373072 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
205a88b63e71058d81e218a88b3893853e77bf4a6fcc5799c6b020fffb65d5e8 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-drivers-gpu-4.19.264-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
04aee357d542aa377542275837fc5869e8edb4ef05198eefba65a1082d79cbe7 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 28K , sha256 : 
e12ec27feb55de6026a0e0b4f06add0650c5cb5be8dca7a8bf29348420e4cfc4 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-oprofile-4.19.264-2.ph3.x86_64.rpm | size : 44K , sha256 : 
71a3c167866f4b317d62c99d958459889368aa5f4899281a741e0b69a0d002ab , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-sound-4.19.264-2.ph3.x86_64.rpm | size : 260K , sha256 : 
c4b7bdbc7d942a7367b13ee0dc5c608e0b2e454cdc08b256b65ed54ffefacf72 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
163b16274a60f1349d78702a1e95606092dc5634bea0b04d4e425b2d8546ec97 , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
daeee0e9e176b0ed7a3124a201ab318d96c0dd1d8d5438aa57f6707d86df06e5 , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-drivers-gpu-4.19.264-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
923e97035652dddda5594f8e8a361bed96ce44ffc5ef4f955e54e643b6e40a6d , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-drivers-intel-sgx-4.19.264-2.ph3.x86_64.rpm | size : 56K , sha256 : 
e2876ac60c0c17f47aaf86112d6e0f0fedb2d33364ccb9a87158971734aa1d0f , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-drivers-sound-4.19.264-2.ph3.x86_64.rpm | size : 564K , sha256 : 
d3de340f28a7f3778474831b521ac7199f4aca6b739d9ed7397c395673160f0b , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-esx-4.19.264-2.ph3.x86_64.rpm | size : 11M , sha256 : 
e7024419feac03b102fe4777a3f2daa0229ae5adf9eb15d28b6810480e642016 , build time : Tue, 15 Nov 2022 17:32:16 UTC
  
linux-esx-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
03fba2c09e0dd8aab5d1ebe64659ff88436da38889b31d40860c1bf957abf81f , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-esx-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
61eadb6f7fa7671312377cd8c2a2f438ed88427fdfda528d7bfd04b302e73000 , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-esx-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 48K , sha256 : 
fce0abf509d54976e408e057002007b109c78f6c2c49a19d54a0834acbc0fee1 , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 48K , sha256 : 
7d37f39705a2f3cc547a5282142662c0cd3f884dfe268340f4f9e0d830e16c1d , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-oprofile-4.19.264-2.ph3.x86_64.rpm | size : 64K , sha256 : 
00daea21a359a56549657023b147f339386dcd61229b896dea77aff600e49107 , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-python3-perf-4.19.264-2.ph3.x86_64.rpm | size : 168K , sha256 : 
447ea0b420abd4c5f209811d57c58c2a37512ee3238105156dde9c5baac5f127 , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-rt-4.19.264-2.ph3.x86_64.rpm | size : 22M , sha256 : 
9e6299480c24745920a6002c7e1cb000b7a2dbcb929a1100f9ccd5a63ee06600 , build time : Tue, 15 Nov 2022 17:29:59 UTC
  
linux-rt-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
94a6840ae93144423d987bc6006c2704e8b408867dd708d116f579345625b00e , build time : Tue, 15 Nov 2022 16:46:34 UTC
  
linux-rt-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bb1686071c03d559899bb3ac062d739c7176e9251447d70038931c882a6b73a3 , build time : Tue, 15 Nov 2022 16:46:34 UTC
  
linux-secure-4.19.264-2.ph3.x86_64.rpm | size : 24M , sha256 : 
65005bf01fdfabfdb19b60ebe9530c9318692dcbd47f63e6c12fe1cb29939a63 , build time : Tue, 15 Nov 2022 17:31:49 UTC
  
linux-secure-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
089ff1c4be944a03abb635e0f7c7fe317ef488fa10663a251abca4549ded10c4 , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
3e3e9c29bfbf8cc7257fbdc3159fdf6255cc3b1b6bba3e35143dd0a438d5343b , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 36K , sha256 : 
c7aa171fefd7c5142ba1f05c79edf00f5607edcef7b9505afb9fb0f580506e36 , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-lkcm-4.19.264-2.ph3.x86_64.rpm | size : 36K , sha256 : 
dcada2550039119ffc2d48c7c662c450e4cf93abd945dfc1d72f59d50c0c244a , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-tools-4.19.264-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
13f73e587c17772f633f26792ea4d493bb7621087c05c5f82aea0d69b239ce3f , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-4.19.264-2.ph3.x86_64.rpm | size : 23M , sha256 : 0a7e9c2fd04988b3b573744adefefd2a6dd67665118b86abb8393041563724f8
 , build time : Tue, 15 Nov 2022 17:30:59 UTC
  
linux-aws-4.19.264-2.ph3.x86_64.rpm | size : 17M , sha256 : 
90526317d7068a30a8cf32bbefb97f87cfa60175fb1301b53a2b25bba3c2c68c , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-devel-4.19.264-2.ph3.x86_64.rpm | size : 17M , sha256 : 
05abf0b599cb6cf7fad8c5071f549537098459e495d7396782fd54c87a373072 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
205a88b63e71058d81e218a88b3893853e77bf4a6fcc5799c6b020fffb65d5e8 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-drivers-gpu-4.19.264-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
04aee357d542aa377542275837fc5869e8edb4ef05198eefba65a1082d79cbe7 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 28K , sha256 : 
e12ec27feb55de6026a0e0b4f06add0650c5cb5be8dca7a8bf29348420e4cfc4 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-oprofile-4.19.264-2.ph3.x86_64.rpm | size : 44K , sha256 : 
71a3c167866f4b317d62c99d958459889368aa5f4899281a741e0b69a0d002ab , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-sound-4.19.264-2.ph3.x86_64.rpm | size : 260K , sha256 : 
c4b7bdbc7d942a7367b13ee0dc5c608e0b2e454cdc08b256b65ed54ffefacf72 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
163b16274a60f1349d78702a1e95606092dc5634bea0b04d4e425b2d8546ec97 , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
daeee0e9e176b0ed7a3124a201ab318d96c0dd1d8d5438aa57f6707d86df06e5 , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-drivers-gpu-4.19.264-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
923e97035652dddda5594f8e8a361bed96ce44ffc5ef4f955e54e643b6e40a6d , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-drivers-intel-sgx-4.19.264-2.ph3.x86_64.rpm | size : 56K , sha256 : 
e2876ac60c0c17f47aaf86112d6e0f0fedb2d33364ccb9a87158971734aa1d0f , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-drivers-sound-4.19.264-2.ph3.x86_64.rpm | size : 564K , sha256 : 
d3de340f28a7f3778474831b521ac7199f4aca6b739d9ed7397c395673160f0b , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-esx-4.19.264-2.ph3.x86_64.rpm | size : 11M , sha256 : 
e7024419feac03b102fe4777a3f2daa0229ae5adf9eb15d28b6810480e642016 , build time : Tue, 15 Nov 2022 17:32:16 UTC
  
linux-esx-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
03fba2c09e0dd8aab5d1ebe64659ff88436da38889b31d40860c1bf957abf81f , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-esx-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
61eadb6f7fa7671312377cd8c2a2f438ed88427fdfda528d7bfd04b302e73000 , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-esx-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 48K , sha256 : 
fce0abf509d54976e408e057002007b109c78f6c2c49a19d54a0834acbc0fee1 , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 48K , sha256 : 
7d37f39705a2f3cc547a5282142662c0cd3f884dfe268340f4f9e0d830e16c1d , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-oprofile-4.19.264-2.ph3.x86_64.rpm | size : 64K , sha256 : 
00daea21a359a56549657023b147f339386dcd61229b896dea77aff600e49107 , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-python3-perf-4.19.264-2.ph3.x86_64.rpm | size : 168K , sha256 : 
447ea0b420abd4c5f209811d57c58c2a37512ee3238105156dde9c5baac5f127 , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-rt-4.19.264-2.ph3.x86_64.rpm | size : 22M , sha256 : 
9e6299480c24745920a6002c7e1cb000b7a2dbcb929a1100f9ccd5a63ee06600 , build time : Tue, 15 Nov 2022 17:29:59 UTC
  
linux-rt-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
94a6840ae93144423d987bc6006c2704e8b408867dd708d116f579345625b00e , build time : Tue, 15 Nov 2022 16:46:34 UTC
  
linux-rt-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bb1686071c03d559899bb3ac062d739c7176e9251447d70038931c882a6b73a3 , build time : Tue, 15 Nov 2022 16:46:34 UTC
  
linux-secure-4.19.264-2.ph3.x86_64.rpm | size : 24M , sha256 : 
65005bf01fdfabfdb19b60ebe9530c9318692dcbd47f63e6c12fe1cb29939a63 , build time : Tue, 15 Nov 2022 17:31:49 UTC
  
linux-secure-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
089ff1c4be944a03abb635e0f7c7fe317ef488fa10663a251abca4549ded10c4 , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
3e3e9c29bfbf8cc7257fbdc3159fdf6255cc3b1b6bba3e35143dd0a438d5343b , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 36K , sha256 : 
c7aa171fefd7c5142ba1f05c79edf00f5607edcef7b9505afb9fb0f580506e36 , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-lkcm-4.19.264-2.ph3.x86_64.rpm | size : 36K , sha256 : 
dcada2550039119ffc2d48c7c662c450e4cf93abd945dfc1d72f59d50c0c244a , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-tools-4.19.264-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
13f73e587c17772f633f26792ea4d493bb7621087c05c5f82aea0d69b239ce3f , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-4.19.264-2.ph3.x86_64.rpm | size : 23M , sha256 : 0a7e9c2fd04988b3b573744adefefd2a6dd67665118b86abb8393041563724f8
 , build time : Tue, 15 Nov 2022 17:30:59 UTC
  
linux-aws-4.19.264-2.ph3.x86_64.rpm | size : 17M , sha256 : 
90526317d7068a30a8cf32bbefb97f87cfa60175fb1301b53a2b25bba3c2c68c , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-devel-4.19.264-2.ph3.x86_64.rpm | size : 17M , sha256 : 
05abf0b599cb6cf7fad8c5071f549537098459e495d7396782fd54c87a373072 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
205a88b63e71058d81e218a88b3893853e77bf4a6fcc5799c6b020fffb65d5e8 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-drivers-gpu-4.19.264-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
04aee357d542aa377542275837fc5869e8edb4ef05198eefba65a1082d79cbe7 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 28K , sha256 : 
e12ec27feb55de6026a0e0b4f06add0650c5cb5be8dca7a8bf29348420e4cfc4 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-oprofile-4.19.264-2.ph3.x86_64.rpm | size : 44K , sha256 : 
71a3c167866f4b317d62c99d958459889368aa5f4899281a741e0b69a0d002ab , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-sound-4.19.264-2.ph3.x86_64.rpm | size : 260K , sha256 : 
c4b7bdbc7d942a7367b13ee0dc5c608e0b2e454cdc08b256b65ed54ffefacf72 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
163b16274a60f1349d78702a1e95606092dc5634bea0b04d4e425b2d8546ec97 , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
daeee0e9e176b0ed7a3124a201ab318d96c0dd1d8d5438aa57f6707d86df06e5 , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-drivers-gpu-4.19.264-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
923e97035652dddda5594f8e8a361bed96ce44ffc5ef4f955e54e643b6e40a6d , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-drivers-intel-sgx-4.19.264-2.ph3.x86_64.rpm | size : 56K , sha256 : 
e2876ac60c0c17f47aaf86112d6e0f0fedb2d33364ccb9a87158971734aa1d0f , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-drivers-sound-4.19.264-2.ph3.x86_64.rpm | size : 564K , sha256 : 
d3de340f28a7f3778474831b521ac7199f4aca6b739d9ed7397c395673160f0b , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-esx-4.19.264-2.ph3.x86_64.rpm | size : 11M , sha256 : 
e7024419feac03b102fe4777a3f2daa0229ae5adf9eb15d28b6810480e642016 , build time : Tue, 15 Nov 2022 17:32:16 UTC
  
linux-esx-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
03fba2c09e0dd8aab5d1ebe64659ff88436da38889b31d40860c1bf957abf81f , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-esx-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
61eadb6f7fa7671312377cd8c2a2f438ed88427fdfda528d7bfd04b302e73000 , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-esx-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 48K , sha256 : 
fce0abf509d54976e408e057002007b109c78f6c2c49a19d54a0834acbc0fee1 , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 48K , sha256 : 
7d37f39705a2f3cc547a5282142662c0cd3f884dfe268340f4f9e0d830e16c1d , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-oprofile-4.19.264-2.ph3.x86_64.rpm | size : 64K , sha256 : 
00daea21a359a56549657023b147f339386dcd61229b896dea77aff600e49107 , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-python3-perf-4.19.264-2.ph3.x86_64.rpm | size : 168K , sha256 : 
447ea0b420abd4c5f209811d57c58c2a37512ee3238105156dde9c5baac5f127 , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-rt-4.19.264-2.ph3.x86_64.rpm | size : 22M , sha256 : 
9e6299480c24745920a6002c7e1cb000b7a2dbcb929a1100f9ccd5a63ee06600 , build time : Tue, 15 Nov 2022 17:29:59 UTC
  
linux-rt-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
94a6840ae93144423d987bc6006c2704e8b408867dd708d116f579345625b00e , build time : Tue, 15 Nov 2022 16:46:34 UTC
  
linux-rt-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bb1686071c03d559899bb3ac062d739c7176e9251447d70038931c882a6b73a3 , build time : Tue, 15 Nov 2022 16:46:34 UTC
  
linux-secure-4.19.264-2.ph3.x86_64.rpm | size : 24M , sha256 : 
65005bf01fdfabfdb19b60ebe9530c9318692dcbd47f63e6c12fe1cb29939a63 , build time : Tue, 15 Nov 2022 17:31:49 UTC
  
linux-secure-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
089ff1c4be944a03abb635e0f7c7fe317ef488fa10663a251abca4549ded10c4 , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
3e3e9c29bfbf8cc7257fbdc3159fdf6255cc3b1b6bba3e35143dd0a438d5343b , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 36K , sha256 : 
c7aa171fefd7c5142ba1f05c79edf00f5607edcef7b9505afb9fb0f580506e36 , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-lkcm-4.19.264-2.ph3.x86_64.rpm | size : 36K , sha256 : 
dcada2550039119ffc2d48c7c662c450e4cf93abd945dfc1d72f59d50c0c244a , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-tools-4.19.264-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
13f73e587c17772f633f26792ea4d493bb7621087c05c5f82aea0d69b239ce3f , build time : Tue, 15 Nov 2022 16:49:20 UTC
  
linux-esx-4.19.264-2.ph3.x86_64.rpm | size : 11M , sha256 : 
e7024419feac03b102fe4777a3f2daa0229ae5adf9eb15d28b6810480e642016 , build time : Tue, 15 Nov 2022 17:32:16 UTC
  
linux-esx-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
03fba2c09e0dd8aab5d1ebe64659ff88436da38889b31d40860c1bf957abf81f , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-esx-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
61eadb6f7fa7671312377cd8c2a2f438ed88427fdfda528d7bfd04b302e73000 , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-esx-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 48K , sha256 : 
fce0abf509d54976e408e057002007b109c78f6c2c49a19d54a0834acbc0fee1 , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-esx-4.19.264-2.ph3.x86_64.rpm | size : 11M , sha256 : 
e7024419feac03b102fe4777a3f2daa0229ae5adf9eb15d28b6810480e642016 , build time : Tue, 15 Nov 2022 17:32:16 UTC
  
linux-esx-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
03fba2c09e0dd8aab5d1ebe64659ff88436da38889b31d40860c1bf957abf81f , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-esx-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
61eadb6f7fa7671312377cd8c2a2f438ed88427fdfda528d7bfd04b302e73000 , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-esx-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 48K , sha256 : 
fce0abf509d54976e408e057002007b109c78f6c2c49a19d54a0834acbc0fee1 , build time : Tue, 15 Nov 2022 16:39:32 UTC
  
linux-rt-4.19.264-2.ph3.x86_64.rpm | size : 22M , sha256 : 
9e6299480c24745920a6002c7e1cb000b7a2dbcb929a1100f9ccd5a63ee06600 , build time : Tue, 15 Nov 2022 17:29:59 UTC
  
linux-rt-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
94a6840ae93144423d987bc6006c2704e8b408867dd708d116f579345625b00e , build time : Tue, 15 Nov 2022 16:46:34 UTC
  
linux-rt-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bb1686071c03d559899bb3ac062d739c7176e9251447d70038931c882a6b73a3 , build time : Tue, 15 Nov 2022 16:46:34 UTC
  
linux-rt-4.19.264-2.ph3.x86_64.rpm | size : 22M , sha256 : 
9e6299480c24745920a6002c7e1cb000b7a2dbcb929a1100f9ccd5a63ee06600 , build time : Tue, 15 Nov 2022 17:29:59 UTC
  
linux-rt-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
94a6840ae93144423d987bc6006c2704e8b408867dd708d116f579345625b00e , build time : Tue, 15 Nov 2022 16:46:34 UTC
  
linux-rt-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bb1686071c03d559899bb3ac062d739c7176e9251447d70038931c882a6b73a3 , build time : Tue, 15 Nov 2022 16:46:34 UTC
  
linux-secure-4.19.264-2.ph3.x86_64.rpm | size : 24M , sha256 : 
65005bf01fdfabfdb19b60ebe9530c9318692dcbd47f63e6c12fe1cb29939a63 , build time : Tue, 15 Nov 2022 17:31:49 UTC
  
linux-secure-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
089ff1c4be944a03abb635e0f7c7fe317ef488fa10663a251abca4549ded10c4 , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
3e3e9c29bfbf8cc7257fbdc3159fdf6255cc3b1b6bba3e35143dd0a438d5343b , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 36K , sha256 : 
c7aa171fefd7c5142ba1f05c79edf00f5607edcef7b9505afb9fb0f580506e36 , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-lkcm-4.19.264-2.ph3.x86_64.rpm | size : 36K , sha256 : 
dcada2550039119ffc2d48c7c662c450e4cf93abd945dfc1d72f59d50c0c244a , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-4.19.264-2.ph3.x86_64.rpm | size : 24M , sha256 : 
65005bf01fdfabfdb19b60ebe9530c9318692dcbd47f63e6c12fe1cb29939a63 , build time : Tue, 15 Nov 2022 17:31:49 UTC
  
linux-secure-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
089ff1c4be944a03abb635e0f7c7fe317ef488fa10663a251abca4549ded10c4 , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
3e3e9c29bfbf8cc7257fbdc3159fdf6255cc3b1b6bba3e35143dd0a438d5343b , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 36K , sha256 : 
c7aa171fefd7c5142ba1f05c79edf00f5607edcef7b9505afb9fb0f580506e36 , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-lkcm-4.19.264-2.ph3.x86_64.rpm | size : 36K , sha256 : 
dcada2550039119ffc2d48c7c662c450e4cf93abd945dfc1d72f59d50c0c244a , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-4.19.264-2.ph3.x86_64.rpm | size : 24M , sha256 : 
65005bf01fdfabfdb19b60ebe9530c9318692dcbd47f63e6c12fe1cb29939a63 , build time : Tue, 15 Nov 2022 17:31:49 UTC
  
linux-secure-devel-4.19.264-2.ph3.x86_64.rpm | size : 13M , sha256 : 
089ff1c4be944a03abb635e0f7c7fe317ef488fa10663a251abca4549ded10c4 , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
3e3e9c29bfbf8cc7257fbdc3159fdf6255cc3b1b6bba3e35143dd0a438d5343b , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 36K , sha256 : 
c7aa171fefd7c5142ba1f05c79edf00f5607edcef7b9505afb9fb0f580506e36 , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-secure-lkcm-4.19.264-2.ph3.x86_64.rpm | size : 36K , sha256 : 
dcada2550039119ffc2d48c7c662c450e4cf93abd945dfc1d72f59d50c0c244a , build time : Tue, 15 Nov 2022 16:44:21 UTC
  
linux-aws-4.19.264-2.ph3.x86_64.rpm | size : 17M , sha256 : 
90526317d7068a30a8cf32bbefb97f87cfa60175fb1301b53a2b25bba3c2c68c , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-devel-4.19.264-2.ph3.x86_64.rpm | size : 17M , sha256 : 
05abf0b599cb6cf7fad8c5071f549537098459e495d7396782fd54c87a373072 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
205a88b63e71058d81e218a88b3893853e77bf4a6fcc5799c6b020fffb65d5e8 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-drivers-gpu-4.19.264-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
04aee357d542aa377542275837fc5869e8edb4ef05198eefba65a1082d79cbe7 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 28K , sha256 : 
e12ec27feb55de6026a0e0b4f06add0650c5cb5be8dca7a8bf29348420e4cfc4 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-oprofile-4.19.264-2.ph3.x86_64.rpm | size : 44K , sha256 : 
71a3c167866f4b317d62c99d958459889368aa5f4899281a741e0b69a0d002ab , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-sound-4.19.264-2.ph3.x86_64.rpm | size : 260K , sha256 : 
c4b7bdbc7d942a7367b13ee0dc5c608e0b2e454cdc08b256b65ed54ffefacf72 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-4.19.264-2.ph3.x86_64.rpm | size : 17M , sha256 : 
90526317d7068a30a8cf32bbefb97f87cfa60175fb1301b53a2b25bba3c2c68c , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-devel-4.19.264-2.ph3.x86_64.rpm | size : 17M , sha256 : 
05abf0b599cb6cf7fad8c5071f549537098459e495d7396782fd54c87a373072 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
205a88b63e71058d81e218a88b3893853e77bf4a6fcc5799c6b020fffb65d5e8 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-drivers-gpu-4.19.264-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
04aee357d542aa377542275837fc5869e8edb4ef05198eefba65a1082d79cbe7 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 28K , sha256 : 
e12ec27feb55de6026a0e0b4f06add0650c5cb5be8dca7a8bf29348420e4cfc4 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-oprofile-4.19.264-2.ph3.x86_64.rpm | size : 44K , sha256 : 
71a3c167866f4b317d62c99d958459889368aa5f4899281a741e0b69a0d002ab , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-sound-4.19.264-2.ph3.x86_64.rpm | size : 260K , sha256 : 
c4b7bdbc7d942a7367b13ee0dc5c608e0b2e454cdc08b256b65ed54ffefacf72 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-4.19.264-2.ph3.x86_64.rpm | size : 17M , sha256 : 
90526317d7068a30a8cf32bbefb97f87cfa60175fb1301b53a2b25bba3c2c68c , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-devel-4.19.264-2.ph3.x86_64.rpm | size : 17M , sha256 : 
05abf0b599cb6cf7fad8c5071f549537098459e495d7396782fd54c87a373072 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-docs-4.19.264-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
205a88b63e71058d81e218a88b3893853e77bf4a6fcc5799c6b020fffb65d5e8 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-drivers-gpu-4.19.264-2.ph3.x86_64.rpm | size : 1.6M , sha256 : 
04aee357d542aa377542275837fc5869e8edb4ef05198eefba65a1082d79cbe7 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-hmacgen-4.19.264-2.ph3.x86_64.rpm | size : 28K , sha256 : 
e12ec27feb55de6026a0e0b4f06add0650c5cb5be8dca7a8bf29348420e4cfc4 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-oprofile-4.19.264-2.ph3.x86_64.rpm | size : 44K , sha256 : 
71a3c167866f4b317d62c99d958459889368aa5f4899281a741e0b69a0d002ab , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
linux-aws-sound-4.19.264-2.ph3.x86_64.rpm | size : 260K , sha256 : 
c4b7bdbc7d942a7367b13ee0dc5c608e0b2e454cdc08b256b65ed54ffefacf72 , build time : Tue, 15 Nov 2022 16:45:42 UTC
  
powershell-7.1.7-1.ph3.x86_64.rpm | size : 64M , sha256 : 
186202fa6d0122222d9ff196da89f3cd02176e6055ccf76af0663538e3fc3e1b , build time : Tue, 15 Nov 2022 16:43:51 UTC
  
powershell-7.1.7-1.ph3.x86_64.rpm | size : 64M , sha256 : 
186202fa6d0122222d9ff196da89f3cd02176e6055ccf76af0663538e3fc3e1b , build time : Tue, 15 Nov 2022 16:43:51 UTC
  
powershell-7.1.7-1.ph3.x86_64.rpm | size : 64M , sha256 : 
186202fa6d0122222d9ff196da89f3cd02176e6055ccf76af0663538e3fc3e1b , build time : Tue, 15 Nov 2022 16:43:51 UTC
  
powershell-7.1.7-1.ph3.x86_64.rpm | size : 64M , sha256 : 
186202fa6d0122222d9ff196da89f3cd02176e6055ccf76af0663538e3fc3e1b , build time : Tue, 15 Nov 2022 16:43:51 UTC
  
powershell-7.1.7-1.ph3.x86_64.rpm | size : 64M , sha256 : 
186202fa6d0122222d9ff196da89f3cd02176e6055ccf76af0663538e3fc3e1b , build time : Tue, 15 Nov 2022 16:43:51 UTC
  
powershell-7.1.7-1.ph3.x86_64.rpm | size : 64M , sha256 : 
186202fa6d0122222d9ff196da89f3cd02176e6055ccf76af0663538e3fc3e1b , build time : Tue, 15 Nov 2022 16:43:51 UTC
