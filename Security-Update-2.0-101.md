



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0101
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-10-10
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2017-1000363](https://nvd.nist.gov/vuln/detail/CVE-2017-1000363)', 
'[CVE-2018-5390](https://nvd.nist.gov/vuln/detail/CVE-2018-5390)', 
'[CVE-2017-7518](https://nvd.nist.gov/vuln/detail/CVE-2017-7518)', 
'[CVE-2017-7482](https://nvd.nist.gov/vuln/detail/CVE-2017-7482)', 
'[CVE-2018-6555](https://nvd.nist.gov/vuln/detail/CVE-2018-6555)', 
'[CVE-2018-17182](https://nvd.nist.gov/vuln/detail/CVE-2018-17182)']
  
linux-esx - ['[CVE-2017-1000363](https://nvd.nist.gov/vuln/detail/CVE-2017-1000363)', 
'[CVE-2018-5390](https://nvd.nist.gov/vuln/detail/CVE-2018-5390)', 
'[CVE-2017-7518](https://nvd.nist.gov/vuln/detail/CVE-2017-7518)', 
'[CVE-2017-7482](https://nvd.nist.gov/vuln/detail/CVE-2017-7482)', 
'[CVE-2018-6555](https://nvd.nist.gov/vuln/detail/CVE-2018-6555)', 
'[CVE-2018-17182](https://nvd.nist.gov/vuln/detail/CVE-2018-17182)']
  
linux-aws - ['[CVE-2017-1000363](https://nvd.nist.gov/vuln/detail/CVE-2017-1000363)', 
'[CVE-2018-5390](https://nvd.nist.gov/vuln/detail/CVE-2018-5390)', 
'[CVE-2017-7518](https://nvd.nist.gov/vuln/detail/CVE-2017-7518)', 
'[CVE-2017-7482](https://nvd.nist.gov/vuln/detail/CVE-2017-7482)', 
'[CVE-2018-6555](https://nvd.nist.gov/vuln/detail/CVE-2018-6555)', 
'[CVE-2018-17182](https://nvd.nist.gov/vuln/detail/CVE-2018-17182)']
  
linux-secure - ['[CVE-2017-1000363](https://nvd.nist.gov/vuln/detail/CVE-2017-1000363)', 
'[CVE-2018-5390](https://nvd.nist.gov/vuln/detail/CVE-2018-5390)', 
'[CVE-2017-7518](https://nvd.nist.gov/vuln/detail/CVE-2017-7518)', 
'[CVE-2017-7482](https://nvd.nist.gov/vuln/detail/CVE-2017-7482)', 
'[CVE-2018-6555](https://nvd.nist.gov/vuln/detail/CVE-2018-6555)', 
'[CVE-2018-17182](https://nvd.nist.gov/vuln/detail/CVE-2018-17182)']

### Moderate
  
linux - ['[CVE-2018-20511](https://nvd.nist.gov/vuln/detail/CVE-2018-20511)', 
'[CVE-2018-16658](https://nvd.nist.gov/vuln/detail/CVE-2018-16658)', 
'[CVE-2018-6554](https://nvd.nist.gov/vuln/detail/CVE-2018-6554)', 
'[CVE-2018-14609](https://nvd.nist.gov/vuln/detail/CVE-2018-14609)']
  
linux-esx - ['[CVE-2018-20511](https://nvd.nist.gov/vuln/detail/CVE-2018-20511)', 
'[CVE-2018-16658](https://nvd.nist.gov/vuln/detail/CVE-2018-16658)', 
'[CVE-2018-6554](https://nvd.nist.gov/vuln/detail/CVE-2018-6554)', 
'[CVE-2018-14609](https://nvd.nist.gov/vuln/detail/CVE-2018-14609)']
  
linux-aws - ['[CVE-2018-20511](https://nvd.nist.gov/vuln/detail/CVE-2018-20511)', 
'[CVE-2018-16658](https://nvd.nist.gov/vuln/detail/CVE-2018-16658)', 
'[CVE-2018-6554](https://nvd.nist.gov/vuln/detail/CVE-2018-6554)', 
'[CVE-2018-14609](https://nvd.nist.gov/vuln/detail/CVE-2018-14609)']
  
linux-secure - ['[CVE-2018-20511](https://nvd.nist.gov/vuln/detail/CVE-2018-20511)', 
'[CVE-2018-16658](https://nvd.nist.gov/vuln/detail/CVE-2018-16658)', 
'[CVE-2018-6554](https://nvd.nist.gov/vuln/detail/CVE-2018-6554)', 
'[CVE-2018-14609](https://nvd.nist.gov/vuln/detail/CVE-2018-14609)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-esx-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 202M , sha256 : 
288453b3888afbb7a67a059bfd8e0096cb02ba105c7d999b4299e00a24fd838c , build time : Wed, 10 Oct 2018 01:28:40 UTC
  
linux-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
9fae3c328b97227d0630e31de48ca91076750542b6888035d2b7dd7a81160e65 , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-secure-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
437d54c12c04c75b47c82e1db4c4214e77ef249bbaa6d87ae30e6078c0597d33 , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-oprofile-4.9.130-2.ph2.x86_64.rpm | size : 48K , sha256 : 
13bb9b926c55293369e7e01ecce43f033717936e6c2cf4ad79c74e3cd34e26a2 , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-esx-4.9.130-2.ph2.x86_64.rpm | size : 8.8M , sha256 : 
aee6c35cf7f3492af381403759872a6e236a6b21b963cf90ad87cfd9d3d2a90f , build time : Wed, 10 Oct 2018 02:59:33 UTC
  
linux-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
968c88e1b1335628a4cfb142fa9a14539f2cfaf757ec1b9c0eee4a366fe6a0b1 , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-aws-sound-4.9.130-2.ph2.x86_64.rpm | size : 264K , sha256 : 
6a47322b2ecae3d208a89fc1e65df3d1dc1b69524bec01a7083e00771b0581b0 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 463M , sha256 : 
2da82f94891dcc90eb8adf8a651a529fdb9d0ae0f51d174df87836516968d17a , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-drivers-gpu-4.9.130-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
8802508f6e5f13fede2bdcaad082b481f45bf9dfc76239563eaa717b200a8c85 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 472M , sha256 : 
b1a21f9549112146bb433425a1e921ef8bfa39bda3e9727a1480e1cbe5c790f4 , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-aws-4.9.130-2.ph2.x86_64.rpm | size : 17M , sha256 : 
12075d5b34ad7fe58c7b313782b787a83429244082faf513d28e060061e7b014 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
80ce29c8eea0df656c94b17269cb9b402faeedd7c438001224a0745281e092fd , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
46193d437241a059aac99e60ae0f3ce534f4dc058df304d6bfea083a57bed37d , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-secure-lkcm-4.9.130-2.ph2.x86_64.rpm | size : 24K , sha256 : 
5dbf5af08b0ffb61de2ef8fe0d0563f63b41324e3209a30b1aeaa64886c9e6db , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-drivers-gpu-4.9.130-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
1476bb7780f665e01e6c1b636bcc9b7bc2605bdef2ef5230bfde164c7e630c3d , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-aws-oprofile-4.9.130-2.ph2.x86_64.rpm | size : 36K , sha256 : 
1ea09b3fe46b107ee454844f01b44ed4aaf250f49340640f185dc0dc20c752f4 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-4.9.130-2.ph2.x86_64.rpm | size : 20M , sha256 : b551fd069e96743c12b8d4c49ba648c22656cf91157366b3e75655bebebc2def 
, build time : Wed, 10 Oct 2018 02:59:04 UTC
  
linux-esx-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
e5e5163418104eeb4062727cfe837ebc85c7be26d6b499035caa1f7aa2671ace , build time : Wed, 10 Oct 2018 01:28:40 UTC
  
linux-esx-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
4b9d0306ddd7409683127601cd550c3e866894e4e48f4fc5805d4aefd61cf77d , build time : Wed, 10 Oct 2018 01:28:40 UTC
  
linux-tools-4.9.130-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
757fd14bdb87955cccaaec44dac17c961aa8f49e762e671bb26da865f4736f51 , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-secure-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0cb088048d177c86833036449b1e105dcd9f85c9c917f09f27559f8a18f036eb , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-sound-4.9.130-2.ph2.x86_64.rpm | size : 268K , sha256 : 
f0180a34b1ded5e715106e296bc13822f07846fc3c524663100aea8fcc6c27f6 , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-secure-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 178M , sha256 : 
5137e954aff861fb94b8d4348dca6d78da9e6a29dd5662b69768fa1850277991 , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-secure-4.9.130-2.ph2.x86_64.rpm | size : 21M , sha256 : 
e08873658c9120080893b467b04dbcd5f602aef713d3b0c15f95bd4825584527 , build time : Wed, 10 Oct 2018 03:00:03 UTC
  
linux-aws-tools-4.9.130-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
ccc163103b53fe23e0702e6014c71508e8d759a6738538c0b34ea1f09f3a4855 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-esx-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 202M , sha256 : 
288453b3888afbb7a67a059bfd8e0096cb02ba105c7d999b4299e00a24fd838c , build time : Wed, 10 Oct 2018 01:28:40 UTC
  
linux-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
9fae3c328b97227d0630e31de48ca91076750542b6888035d2b7dd7a81160e65 , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-secure-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
437d54c12c04c75b47c82e1db4c4214e77ef249bbaa6d87ae30e6078c0597d33 , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-oprofile-4.9.130-2.ph2.x86_64.rpm | size : 48K , sha256 : 
13bb9b926c55293369e7e01ecce43f033717936e6c2cf4ad79c74e3cd34e26a2 , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-esx-4.9.130-2.ph2.x86_64.rpm | size : 8.8M , sha256 : 
aee6c35cf7f3492af381403759872a6e236a6b21b963cf90ad87cfd9d3d2a90f , build time : Wed, 10 Oct 2018 02:59:33 UTC
  
linux-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
968c88e1b1335628a4cfb142fa9a14539f2cfaf757ec1b9c0eee4a366fe6a0b1 , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-aws-sound-4.9.130-2.ph2.x86_64.rpm | size : 264K , sha256 : 
6a47322b2ecae3d208a89fc1e65df3d1dc1b69524bec01a7083e00771b0581b0 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 463M , sha256 : 
2da82f94891dcc90eb8adf8a651a529fdb9d0ae0f51d174df87836516968d17a , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-drivers-gpu-4.9.130-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
8802508f6e5f13fede2bdcaad082b481f45bf9dfc76239563eaa717b200a8c85 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 472M , sha256 : 
b1a21f9549112146bb433425a1e921ef8bfa39bda3e9727a1480e1cbe5c790f4 , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-aws-4.9.130-2.ph2.x86_64.rpm | size : 17M , sha256 : 
12075d5b34ad7fe58c7b313782b787a83429244082faf513d28e060061e7b014 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
80ce29c8eea0df656c94b17269cb9b402faeedd7c438001224a0745281e092fd , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
46193d437241a059aac99e60ae0f3ce534f4dc058df304d6bfea083a57bed37d , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-secure-lkcm-4.9.130-2.ph2.x86_64.rpm | size : 24K , sha256 : 
5dbf5af08b0ffb61de2ef8fe0d0563f63b41324e3209a30b1aeaa64886c9e6db , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-drivers-gpu-4.9.130-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
1476bb7780f665e01e6c1b636bcc9b7bc2605bdef2ef5230bfde164c7e630c3d , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-aws-oprofile-4.9.130-2.ph2.x86_64.rpm | size : 36K , sha256 : 
1ea09b3fe46b107ee454844f01b44ed4aaf250f49340640f185dc0dc20c752f4 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-4.9.130-2.ph2.x86_64.rpm | size : 20M , sha256 : b551fd069e96743c12b8d4c49ba648c22656cf91157366b3e75655bebebc2def 
, build time : Wed, 10 Oct 2018 02:59:04 UTC
  
linux-esx-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
e5e5163418104eeb4062727cfe837ebc85c7be26d6b499035caa1f7aa2671ace , build time : Wed, 10 Oct 2018 01:28:40 UTC
  
linux-esx-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
4b9d0306ddd7409683127601cd550c3e866894e4e48f4fc5805d4aefd61cf77d , build time : Wed, 10 Oct 2018 01:28:40 UTC
  
linux-tools-4.9.130-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
757fd14bdb87955cccaaec44dac17c961aa8f49e762e671bb26da865f4736f51 , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-secure-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0cb088048d177c86833036449b1e105dcd9f85c9c917f09f27559f8a18f036eb , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-sound-4.9.130-2.ph2.x86_64.rpm | size : 268K , sha256 : 
f0180a34b1ded5e715106e296bc13822f07846fc3c524663100aea8fcc6c27f6 , build time : Wed, 10 Oct 2018 01:39:33 UTC
  
linux-secure-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 178M , sha256 : 
5137e954aff861fb94b8d4348dca6d78da9e6a29dd5662b69768fa1850277991 , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-secure-4.9.130-2.ph2.x86_64.rpm | size : 21M , sha256 : 
e08873658c9120080893b467b04dbcd5f602aef713d3b0c15f95bd4825584527 , build time : Wed, 10 Oct 2018 03:00:03 UTC
  
linux-aws-tools-4.9.130-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
ccc163103b53fe23e0702e6014c71508e8d759a6738538c0b34ea1f09f3a4855 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-esx-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 202M , sha256 : 
288453b3888afbb7a67a059bfd8e0096cb02ba105c7d999b4299e00a24fd838c , build time : Wed, 10 Oct 2018 01:28:40 UTC
  
linux-esx-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
4b9d0306ddd7409683127601cd550c3e866894e4e48f4fc5805d4aefd61cf77d , build time : Wed, 10 Oct 2018 01:28:40 UTC
  
linux-esx-4.9.130-2.ph2.x86_64.rpm | size : 8.8M , sha256 : 
aee6c35cf7f3492af381403759872a6e236a6b21b963cf90ad87cfd9d3d2a90f , build time : Wed, 10 Oct 2018 02:59:33 UTC
  
linux-esx-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
e5e5163418104eeb4062727cfe837ebc85c7be26d6b499035caa1f7aa2671ace , build time : Wed, 10 Oct 2018 01:28:40 UTC
  
linux-esx-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 202M , sha256 : 
288453b3888afbb7a67a059bfd8e0096cb02ba105c7d999b4299e00a24fd838c , build time : Wed, 10 Oct 2018 01:28:40 UTC
  
linux-esx-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
4b9d0306ddd7409683127601cd550c3e866894e4e48f4fc5805d4aefd61cf77d , build time : Wed, 10 Oct 2018 01:28:40 UTC
  
linux-esx-4.9.130-2.ph2.x86_64.rpm | size : 8.8M , sha256 : 
aee6c35cf7f3492af381403759872a6e236a6b21b963cf90ad87cfd9d3d2a90f , build time : Wed, 10 Oct 2018 02:59:33 UTC
  
linux-esx-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
e5e5163418104eeb4062727cfe837ebc85c7be26d6b499035caa1f7aa2671ace , build time : Wed, 10 Oct 2018 01:28:40 UTC
  
linux-aws-drivers-gpu-4.9.130-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
8802508f6e5f13fede2bdcaad082b481f45bf9dfc76239563eaa717b200a8c85 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-4.9.130-2.ph2.x86_64.rpm | size : 17M , sha256 : 
12075d5b34ad7fe58c7b313782b787a83429244082faf513d28e060061e7b014 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-sound-4.9.130-2.ph2.x86_64.rpm | size : 264K , sha256 : 
6a47322b2ecae3d208a89fc1e65df3d1dc1b69524bec01a7083e00771b0581b0 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 463M , sha256 : 
2da82f94891dcc90eb8adf8a651a529fdb9d0ae0f51d174df87836516968d17a , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
80ce29c8eea0df656c94b17269cb9b402faeedd7c438001224a0745281e092fd , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
46193d437241a059aac99e60ae0f3ce534f4dc058df304d6bfea083a57bed37d , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-tools-4.9.130-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
ccc163103b53fe23e0702e6014c71508e8d759a6738538c0b34ea1f09f3a4855 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-oprofile-4.9.130-2.ph2.x86_64.rpm | size : 36K , sha256 : 
1ea09b3fe46b107ee454844f01b44ed4aaf250f49340640f185dc0dc20c752f4 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-drivers-gpu-4.9.130-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
8802508f6e5f13fede2bdcaad082b481f45bf9dfc76239563eaa717b200a8c85 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-4.9.130-2.ph2.x86_64.rpm | size : 17M , sha256 : 
12075d5b34ad7fe58c7b313782b787a83429244082faf513d28e060061e7b014 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-sound-4.9.130-2.ph2.x86_64.rpm | size : 264K , sha256 : 
6a47322b2ecae3d208a89fc1e65df3d1dc1b69524bec01a7083e00771b0581b0 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 463M , sha256 : 
2da82f94891dcc90eb8adf8a651a529fdb9d0ae0f51d174df87836516968d17a , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
80ce29c8eea0df656c94b17269cb9b402faeedd7c438001224a0745281e092fd , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
46193d437241a059aac99e60ae0f3ce534f4dc058df304d6bfea083a57bed37d , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-tools-4.9.130-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
ccc163103b53fe23e0702e6014c71508e8d759a6738538c0b34ea1f09f3a4855 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-aws-oprofile-4.9.130-2.ph2.x86_64.rpm | size : 36K , sha256 : 
1ea09b3fe46b107ee454844f01b44ed4aaf250f49340640f185dc0dc20c752f4 , build time : Wed, 10 Oct 2018 02:06:55 UTC
  
linux-secure-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 178M , sha256 : 
5137e954aff861fb94b8d4348dca6d78da9e6a29dd5662b69768fa1850277991 , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-secure-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
437d54c12c04c75b47c82e1db4c4214e77ef249bbaa6d87ae30e6078c0597d33 , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-secure-4.9.130-2.ph2.x86_64.rpm | size : 21M , sha256 : 
e08873658c9120080893b467b04dbcd5f602aef713d3b0c15f95bd4825584527 , build time : Wed, 10 Oct 2018 03:00:03 UTC
  
linux-secure-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0cb088048d177c86833036449b1e105dcd9f85c9c917f09f27559f8a18f036eb , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-secure-lkcm-4.9.130-2.ph2.x86_64.rpm | size : 24K , sha256 : 
5dbf5af08b0ffb61de2ef8fe0d0563f63b41324e3209a30b1aeaa64886c9e6db , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-secure-debuginfo-4.9.130-2.ph2.x86_64.rpm | size : 178M , sha256 : 
5137e954aff861fb94b8d4348dca6d78da9e6a29dd5662b69768fa1850277991 , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-secure-devel-4.9.130-2.ph2.x86_64.rpm | size : 11M , sha256 : 
437d54c12c04c75b47c82e1db4c4214e77ef249bbaa6d87ae30e6078c0597d33 , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-secure-4.9.130-2.ph2.x86_64.rpm | size : 21M , sha256 : 
e08873658c9120080893b467b04dbcd5f602aef713d3b0c15f95bd4825584527 , build time : Wed, 10 Oct 2018 03:00:03 UTC
  
linux-secure-docs-4.9.130-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0cb088048d177c86833036449b1e105dcd9f85c9c917f09f27559f8a18f036eb , build time : Wed, 10 Oct 2018 01:36:54 UTC
  
linux-secure-lkcm-4.9.130-2.ph2.x86_64.rpm | size : 24K , sha256 : 
5dbf5af08b0ffb61de2ef8fe0d0563f63b41324e3209a30b1aeaa64886c9e6db , build time : Wed, 10 Oct 2018 01:36:54 UTC
