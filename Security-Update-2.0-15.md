



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0015
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-02-01
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2018-6927](https://nvd.nist.gov/vuln/detail/CVE-2018-6927)', 
'[CVE-2018-5332](https://nvd.nist.gov/vuln/detail/CVE-2018-5332)']
  
linux-esx - ['[CVE-2018-6927](https://nvd.nist.gov/vuln/detail/CVE-2018-6927)', 
'[CVE-2018-5332](https://nvd.nist.gov/vuln/detail/CVE-2018-5332)']
  
linux-secure - ['[CVE-2018-6927](https://nvd.nist.gov/vuln/detail/CVE-2018-6927)', 
'[CVE-2018-5332](https://nvd.nist.gov/vuln/detail/CVE-2018-5332)']

### Moderate
  
linux - ['[CVE-2018-5333](https://nvd.nist.gov/vuln/detail/CVE-2018-5333)', 
'[CVE-2017-17741](https://nvd.nist.gov/vuln/detail/CVE-2017-17741)', 
'[CVE-2018-1000004](https://nvd.nist.gov/vuln/detail/CVE-2018-1000004)']
  
linux-esx - ['[CVE-2018-5333](https://nvd.nist.gov/vuln/detail/CVE-2018-5333)', 
'[CVE-2017-17741](https://nvd.nist.gov/vuln/detail/CVE-2017-17741)', 
'[CVE-2018-1000004](https://nvd.nist.gov/vuln/detail/CVE-2018-1000004)']
  
linux-aws - ['[CVE-2017-17741](https://nvd.nist.gov/vuln/detail/CVE-2017-17741)', 
'[CVE-2018-5333](https://nvd.nist.gov/vuln/detail/CVE-2018-5333)']
  
linux-secure - ['[CVE-2018-5333](https://nvd.nist.gov/vuln/detail/CVE-2018-5333)', 
'[CVE-2017-17741](https://nvd.nist.gov/vuln/detail/CVE-2017-17741)', 
'[CVE-2018-1000004](https://nvd.nist.gov/vuln/detail/CVE-2018-1000004)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-aws', 'linux-secure'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-debuginfo-4.9.78-1.ph2.x86_64.rpm | size : 453M , sha256 : 
681a1570bf9917f59eed20962fe6cd701aa116c157c4c9990ed3edfe6c7c7689 , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-secure-docs-4.9.78-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d42332d649d763fd1a85af841809f9fbcd3b12760418415b41ebc15c3417c539 , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-sound-4.9.78-1.ph2.x86_64.rpm | size : 264K , sha256 : 
0ababb89a5de2436a831983e3efcc8d002bfb9c18a105dc0faf8f643f228c6cd , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-4.9.78-1.ph2.x86_64.rpm | size : 19M , sha256 : 795105d2db3eedf09a018ee6fcc90c20cb3f5fc3263a2afe00719940d607ec91 ,
 build time : Thu, 01 Feb 2018 00:11:03 UTC
  
linux-secure-4.9.78-1.ph2.x86_64.rpm | size : 21M , sha256 : 
9616916e7803b47e604c48534ffc3b6488d8f707218ee2f3a3f5668b7b4af2d9 , build time : Thu, 01 Feb 2018 00:11:40 UTC
  
linux-esx-debuginfo-4.9.78-1.ph2.x86_64.rpm | size : 202M , sha256 : 
735866ae0210848e779b3ecf95fe2359c2a0af6465c4eaf63d55328f0d4eab70 , build time : Wed, 31 Jan 2018 19:54:11 UTC
  
linux-secure-devel-4.9.78-1.ph2.x86_64.rpm | size : 11M , sha256 : 
829549372156315ab1b4ac0a3071c6dd9ff4829c4b8a46dd8970717f291479ac , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-docs-4.9.78-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
4b7182f76e8a79b2cd2f183e4a039bbe589b72017138078f73f8a4f1e55a5d19 , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-devel-4.9.78-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b1be8d811be3d4dfddebb9fadec2faeb1c2c107b3ca5a5c5078f07829e5f352a , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-esx-devel-4.9.78-1.ph2.x86_64.rpm | size : 11M , sha256 : 
80ce9cab13fb961d39b20342121505779d9e0e211d82b76698dff679b826a8ae , build time : Wed, 31 Jan 2018 19:54:11 UTC
  
linux-esx-4.9.78-1.ph2.x86_64.rpm | size : 7.8M , sha256 : 
926fc39c6ce1b054a745a5c72400ea9ae347f9dbfbd293c4ff313dd62e42e18f , build time : Thu, 01 Feb 2018 00:11:23 UTC
  
linux-esx-docs-4.9.78-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
4bbc83f6a08428ed6b3a66bfe49bd84ec9aa1c224d4cb04cae958e26693a1022 , build time : Wed, 31 Jan 2018 19:54:11 UTC
  
linux-drivers-gpu-4.9.78-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
24343459d8eea1d9357dcb13aab9d55956ddf26985b51d8a0ea17ce8e38d23b5 , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-tools-4.9.78-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
f3f666d154729214685d99f8de4e35e38a97e596ad019a1431c538b5c4e71b67 , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-secure-lkcm-4.9.78-1.ph2.x86_64.rpm | size : 20K , sha256 : 
6130264922090cefe7ef1723dd0e1aabf089346e96b728b5338c7506c20c3e9e , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-api-headers-4.9.78-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
28f1cb95eb0ca4a278db61c6b665cd5e82cfcfbb00ede0a12cde4febc97ea7de , build time : Wed, 31 Jan 2018 18:50:15 UTC
  
linux-secure-debuginfo-4.9.78-1.ph2.x86_64.rpm | size : 179M , sha256 : 
d86b6e7ce232c2d35b0e5b498ee390ebed88ad2d6666ac85484e292f1f01b459 , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-oprofile-4.9.78-1.ph2.x86_64.rpm | size : 44K , sha256 : 
d037549dc4cc60586bc3da446bf94395a355e693e73939f436fe8ae9108ae56e , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-debuginfo-4.9.78-1.ph2.x86_64.rpm | size : 453M , sha256 : 
681a1570bf9917f59eed20962fe6cd701aa116c157c4c9990ed3edfe6c7c7689 , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-secure-docs-4.9.78-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d42332d649d763fd1a85af841809f9fbcd3b12760418415b41ebc15c3417c539 , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-sound-4.9.78-1.ph2.x86_64.rpm | size : 264K , sha256 : 
0ababb89a5de2436a831983e3efcc8d002bfb9c18a105dc0faf8f643f228c6cd , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-4.9.78-1.ph2.x86_64.rpm | size : 19M , sha256 : 795105d2db3eedf09a018ee6fcc90c20cb3f5fc3263a2afe00719940d607ec91 ,
 build time : Thu, 01 Feb 2018 00:11:03 UTC
  
linux-secure-4.9.78-1.ph2.x86_64.rpm | size : 21M , sha256 : 
9616916e7803b47e604c48534ffc3b6488d8f707218ee2f3a3f5668b7b4af2d9 , build time : Thu, 01 Feb 2018 00:11:40 UTC
  
linux-esx-debuginfo-4.9.78-1.ph2.x86_64.rpm | size : 202M , sha256 : 
735866ae0210848e779b3ecf95fe2359c2a0af6465c4eaf63d55328f0d4eab70 , build time : Wed, 31 Jan 2018 19:54:11 UTC
  
linux-secure-devel-4.9.78-1.ph2.x86_64.rpm | size : 11M , sha256 : 
829549372156315ab1b4ac0a3071c6dd9ff4829c4b8a46dd8970717f291479ac , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-docs-4.9.78-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
4b7182f76e8a79b2cd2f183e4a039bbe589b72017138078f73f8a4f1e55a5d19 , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-devel-4.9.78-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b1be8d811be3d4dfddebb9fadec2faeb1c2c107b3ca5a5c5078f07829e5f352a , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-esx-devel-4.9.78-1.ph2.x86_64.rpm | size : 11M , sha256 : 
80ce9cab13fb961d39b20342121505779d9e0e211d82b76698dff679b826a8ae , build time : Wed, 31 Jan 2018 19:54:11 UTC
  
linux-esx-4.9.78-1.ph2.x86_64.rpm | size : 7.8M , sha256 : 
926fc39c6ce1b054a745a5c72400ea9ae347f9dbfbd293c4ff313dd62e42e18f , build time : Thu, 01 Feb 2018 00:11:23 UTC
  
linux-esx-docs-4.9.78-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
4bbc83f6a08428ed6b3a66bfe49bd84ec9aa1c224d4cb04cae958e26693a1022 , build time : Wed, 31 Jan 2018 19:54:11 UTC
  
linux-drivers-gpu-4.9.78-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
24343459d8eea1d9357dcb13aab9d55956ddf26985b51d8a0ea17ce8e38d23b5 , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-tools-4.9.78-1.ph2.x86_64.rpm | size : 8.2M , sha256 : 
f3f666d154729214685d99f8de4e35e38a97e596ad019a1431c538b5c4e71b67 , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-secure-lkcm-4.9.78-1.ph2.x86_64.rpm | size : 20K , sha256 : 
6130264922090cefe7ef1723dd0e1aabf089346e96b728b5338c7506c20c3e9e , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-api-headers-4.9.78-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
28f1cb95eb0ca4a278db61c6b665cd5e82cfcfbb00ede0a12cde4febc97ea7de , build time : Wed, 31 Jan 2018 18:50:15 UTC
  
linux-secure-debuginfo-4.9.78-1.ph2.x86_64.rpm | size : 179M , sha256 : 
d86b6e7ce232c2d35b0e5b498ee390ebed88ad2d6666ac85484e292f1f01b459 , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-oprofile-4.9.78-1.ph2.x86_64.rpm | size : 44K , sha256 : 
d037549dc4cc60586bc3da446bf94395a355e693e73939f436fe8ae9108ae56e , build time : Wed, 31 Jan 2018 19:59:11 UTC
  
linux-esx-debuginfo-4.9.78-1.ph2.x86_64.rpm | size : 202M , sha256 : 
735866ae0210848e779b3ecf95fe2359c2a0af6465c4eaf63d55328f0d4eab70 , build time : Wed, 31 Jan 2018 19:54:11 UTC
  
linux-esx-devel-4.9.78-1.ph2.x86_64.rpm | size : 11M , sha256 : 
80ce9cab13fb961d39b20342121505779d9e0e211d82b76698dff679b826a8ae , build time : Wed, 31 Jan 2018 19:54:11 UTC
  
linux-esx-4.9.78-1.ph2.x86_64.rpm | size : 7.8M , sha256 : 
926fc39c6ce1b054a745a5c72400ea9ae347f9dbfbd293c4ff313dd62e42e18f , build time : Thu, 01 Feb 2018 00:11:23 UTC
  
linux-esx-docs-4.9.78-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
4bbc83f6a08428ed6b3a66bfe49bd84ec9aa1c224d4cb04cae958e26693a1022 , build time : Wed, 31 Jan 2018 19:54:11 UTC
  
linux-esx-debuginfo-4.9.78-1.ph2.x86_64.rpm | size : 202M , sha256 : 
735866ae0210848e779b3ecf95fe2359c2a0af6465c4eaf63d55328f0d4eab70 , build time : Wed, 31 Jan 2018 19:54:11 UTC
  
linux-esx-devel-4.9.78-1.ph2.x86_64.rpm | size : 11M , sha256 : 
80ce9cab13fb961d39b20342121505779d9e0e211d82b76698dff679b826a8ae , build time : Wed, 31 Jan 2018 19:54:11 UTC
  
linux-esx-4.9.78-1.ph2.x86_64.rpm | size : 7.8M , sha256 : 
926fc39c6ce1b054a745a5c72400ea9ae347f9dbfbd293c4ff313dd62e42e18f , build time : Thu, 01 Feb 2018 00:11:23 UTC
  
linux-esx-docs-4.9.78-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
4bbc83f6a08428ed6b3a66bfe49bd84ec9aa1c224d4cb04cae958e26693a1022 , build time : Wed, 31 Jan 2018 19:54:11 UTC
  
linux-secure-docs-4.9.78-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d42332d649d763fd1a85af841809f9fbcd3b12760418415b41ebc15c3417c539 , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-secure-devel-4.9.78-1.ph2.x86_64.rpm | size : 11M , sha256 : 
829549372156315ab1b4ac0a3071c6dd9ff4829c4b8a46dd8970717f291479ac , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-secure-4.9.78-1.ph2.x86_64.rpm | size : 21M , sha256 : 
9616916e7803b47e604c48534ffc3b6488d8f707218ee2f3a3f5668b7b4af2d9 , build time : Thu, 01 Feb 2018 00:11:40 UTC
  
linux-secure-lkcm-4.9.78-1.ph2.x86_64.rpm | size : 20K , sha256 : 
6130264922090cefe7ef1723dd0e1aabf089346e96b728b5338c7506c20c3e9e , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-secure-debuginfo-4.9.78-1.ph2.x86_64.rpm | size : 179M , sha256 : 
d86b6e7ce232c2d35b0e5b498ee390ebed88ad2d6666ac85484e292f1f01b459 , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-secure-docs-4.9.78-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d42332d649d763fd1a85af841809f9fbcd3b12760418415b41ebc15c3417c539 , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-secure-devel-4.9.78-1.ph2.x86_64.rpm | size : 11M , sha256 : 
829549372156315ab1b4ac0a3071c6dd9ff4829c4b8a46dd8970717f291479ac , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-secure-4.9.78-1.ph2.x86_64.rpm | size : 21M , sha256 : 
9616916e7803b47e604c48534ffc3b6488d8f707218ee2f3a3f5668b7b4af2d9 , build time : Thu, 01 Feb 2018 00:11:40 UTC
  
linux-secure-lkcm-4.9.78-1.ph2.x86_64.rpm | size : 20K , sha256 : 
6130264922090cefe7ef1723dd0e1aabf089346e96b728b5338c7506c20c3e9e , build time : Wed, 31 Jan 2018 19:55:33 UTC
  
linux-secure-debuginfo-4.9.78-1.ph2.x86_64.rpm | size : 179M , sha256 : 
d86b6e7ce232c2d35b0e5b498ee390ebed88ad2d6666ac85484e292f1f01b459 , build time : Wed, 31 Jan 2018 19:55:33 UTC
