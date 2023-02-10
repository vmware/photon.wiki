



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-3.0-0046
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2019-12-17
  
Affected Release: 3.0

## Details
  
Updates of ['linux', 'linux-esx', 'linux-secure', 'linux-aws', 'logstash'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2019-19074](https://nvd.nist.gov/vuln/detail/CVE-2019-19074)', 
'[CVE-2019-19078](https://nvd.nist.gov/vuln/detail/CVE-2019-19078)']
  
linux-esx - ['[CVE-2019-19074](https://nvd.nist.gov/vuln/detail/CVE-2019-19074)', 
'[CVE-2019-19078](https://nvd.nist.gov/vuln/detail/CVE-2019-19078)']
  
linux-secure - ['[CVE-2019-19074](https://nvd.nist.gov/vuln/detail/CVE-2019-19074)', 
'[CVE-2019-19078](https://nvd.nist.gov/vuln/detail/CVE-2019-19078)']
  
linux-aws - ['[CVE-2019-19074](https://nvd.nist.gov/vuln/detail/CVE-2019-19074)', 
'[CVE-2019-19078](https://nvd.nist.gov/vuln/detail/CVE-2019-19078)']
  
logstash - ['[CVE-2019-7620](https://nvd.nist.gov/vuln/detail/CVE-2019-7620)']

### Moderate
  
linux - ['[CVE-2019-19062](https://nvd.nist.gov/vuln/detail/CVE-2019-19062)', 
'[CVE-2019-19072](https://nvd.nist.gov/vuln/detail/CVE-2019-19072)', 
'[CVE-2019-19073](https://nvd.nist.gov/vuln/detail/CVE-2019-19073)', 
'[CVE-2019-15291](https://nvd.nist.gov/vuln/detail/CVE-2019-15291)', 
'[CVE-2019-19524](https://nvd.nist.gov/vuln/detail/CVE-2019-19524)', 
'[CVE-2019-19066](https://nvd.nist.gov/vuln/detail/CVE-2019-19066)']
  
linux-esx - ['[CVE-2019-19062](https://nvd.nist.gov/vuln/detail/CVE-2019-19062)', 
'[CVE-2019-19072](https://nvd.nist.gov/vuln/detail/CVE-2019-19072)', 
'[CVE-2019-19073](https://nvd.nist.gov/vuln/detail/CVE-2019-19073)', 
'[CVE-2019-15291](https://nvd.nist.gov/vuln/detail/CVE-2019-15291)', 
'[CVE-2019-19524](https://nvd.nist.gov/vuln/detail/CVE-2019-19524)', 
'[CVE-2019-19066](https://nvd.nist.gov/vuln/detail/CVE-2019-19066)']
  
linux-secure - ['[CVE-2019-19062](https://nvd.nist.gov/vuln/detail/CVE-2019-19062)', 
'[CVE-2019-19072](https://nvd.nist.gov/vuln/detail/CVE-2019-19072)', 
'[CVE-2019-19073](https://nvd.nist.gov/vuln/detail/CVE-2019-19073)', 
'[CVE-2019-15291](https://nvd.nist.gov/vuln/detail/CVE-2019-15291)', 
'[CVE-2019-19524](https://nvd.nist.gov/vuln/detail/CVE-2019-19524)', 
'[CVE-2019-19066](https://nvd.nist.gov/vuln/detail/CVE-2019-19066)']
  
linux-aws - ['[CVE-2019-19062](https://nvd.nist.gov/vuln/detail/CVE-2019-19062)', 
'[CVE-2019-19072](https://nvd.nist.gov/vuln/detail/CVE-2019-19072)', 
'[CVE-2019-19073](https://nvd.nist.gov/vuln/detail/CVE-2019-19073)', 
'[CVE-2019-15291](https://nvd.nist.gov/vuln/detail/CVE-2019-15291)', 
'[CVE-2019-19524](https://nvd.nist.gov/vuln/detail/CVE-2019-19524)', 
'[CVE-2019-19066](https://nvd.nist.gov/vuln/detail/CVE-2019-19066)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-4.19.87-1.ph3.x86_64.rpm | size : 22M , sha256 : b91ac0c037638e3befd3dc63e32e50c182febffc9c3ab0c3defe3fc168a7e840 
, build time : Mon, 16 Dec 2019 04:41:57 UTC
  
linux-api-headers-4.19.87-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
e562a1077930942a7ac536fa329f8003e7eb8c774a5fc2e1a909c9afa811da0f , build time : Mon, 16 Dec 2019 03:15:46 UTC
  
linux-aws-4.19.87-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c2862a78fc045058b48b9fc3300a9a1ba3c75873a6231827d2d4ad5f87ca6846 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-devel-4.19.87-1.ph3.x86_64.rpm | size : 16M , sha256 : 
75bc760ad66946c18e8db6e66d9c91997d5b5fc6967bc32f8d2fe6db09a9ba77 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b289863dce6ad9f85fcb2855427fde3185d2bcf414d614745a09cbd18567db7d , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-drivers-gpu-4.19.87-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
7dcfbc2312bc70f81f3117fbd36a502c69e6e8371c9ff77fab144bc16faa88fb , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 16K , sha256 : 
1ff79cccf827c42ab01c677786c4163b5d137d8f50ff0379173b072df26643ba , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-oprofile-4.19.87-1.ph3.x86_64.rpm | size : 32K , sha256 : 
41783ceeac2be90b9cb10fb65029ffe4a9f75a06a2df301a7e4831b040dc441f , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-sound-4.19.87-1.ph3.x86_64.rpm | size : 240K , sha256 : 
7651ca85b082e9f8df29c69e9785f938fdba2a774dadb60485b0455710ba0d81 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-devel-4.19.87-1.ph3.x86_64.rpm | size : 13M , sha256 : 
8cd455f47cc5cce738ae9ef8ca58aca8c662741553da7cd3fac66f881bc36191 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
faa71d9e394ae1e78f96670561121d056c574e8fe0752f977dac6389727a57c6 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-drivers-gpu-4.19.87-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
70dc64ae61c1331ecac03c85eb3ecb58851fa8ce1904abf3685be43232534df6 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-drivers-sound-4.19.87-1.ph3.x86_64.rpm | size : 532K , sha256 : 
b73e71d5c8dee3b5fc3c3d7bafd5b8d7f871421447ed79a8384eb86de6e1f751 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-esx-4.19.87-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f1a6931abc0f47b9a6be7e1ad677d84095a23268695d3683b9eb4d662b3f9e49 , build time : Mon, 16 Dec 2019 04:40:56 UTC
  
linux-esx-devel-4.19.87-1.ph3.x86_64.rpm | size : 12M , sha256 : 
b2b0e558938057d32e55a03f215d2d4619cb776bae05dba2ca61dc8fbc7f50dd , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
fba8f30d55b23917e44d602dce0142cdcd696d76e32ebebf2ac050b979e21b08 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
67a0132d5928a6946413e52e01592e48085a97ffed8ce3c2f2ed5c9adc1f8f86 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 32K , sha256 : 
5c8fb01f00a9fa67d573647638893e213f323e7c54055edabb6eadc50d7f68b0 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-oprofile-4.19.87-1.ph3.x86_64.rpm | size : 48K , sha256 : 
3b25eb17ead8382760e14d0fcf863d7697befe8ce72478d660ab863360f2d73b , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-secure-4.19.87-1.ph3.x86_64.rpm | size : 23M , sha256 : 
da6f36f58dd9b6fa92ddfef0596384ffe478f194dfa066244b776b7932050e9c , build time : Mon, 16 Dec 2019 04:41:14 UTC
  
linux-secure-devel-4.19.87-1.ph3.x86_64.rpm | size : 13M , sha256 : 
c4f8226fb30184329468f7d97d9ec9ee41d888393b2e717607c067be5fbe91e5 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bce7e06bdc828f860b4313dadcf0415c622f386a78e5583854f233f15c0ee97a , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 24K , sha256 : 
53febbe2e104541ea404010759926f98dd32ce23e7f6cef4c4621e0fb832a8b6 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-lkcm-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
6b7aba3a07def2007f7a35b224fd518c1857774c936e3d96e0f936baa5346afc , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-tools-4.19.87-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
6f57c98efa0061cff5131561718d5fa3d0758b6cf072b5c869a3b4c6dcf76891 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-4.19.87-1.ph3.x86_64.rpm | size : 22M , sha256 : b91ac0c037638e3befd3dc63e32e50c182febffc9c3ab0c3defe3fc168a7e840 
, build time : Mon, 16 Dec 2019 04:41:57 UTC
  
linux-api-headers-4.19.87-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
e562a1077930942a7ac536fa329f8003e7eb8c774a5fc2e1a909c9afa811da0f , build time : Mon, 16 Dec 2019 03:15:46 UTC
  
linux-aws-4.19.87-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c2862a78fc045058b48b9fc3300a9a1ba3c75873a6231827d2d4ad5f87ca6846 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-devel-4.19.87-1.ph3.x86_64.rpm | size : 16M , sha256 : 
75bc760ad66946c18e8db6e66d9c91997d5b5fc6967bc32f8d2fe6db09a9ba77 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b289863dce6ad9f85fcb2855427fde3185d2bcf414d614745a09cbd18567db7d , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-drivers-gpu-4.19.87-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
7dcfbc2312bc70f81f3117fbd36a502c69e6e8371c9ff77fab144bc16faa88fb , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 16K , sha256 : 
1ff79cccf827c42ab01c677786c4163b5d137d8f50ff0379173b072df26643ba , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-oprofile-4.19.87-1.ph3.x86_64.rpm | size : 32K , sha256 : 
41783ceeac2be90b9cb10fb65029ffe4a9f75a06a2df301a7e4831b040dc441f , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-sound-4.19.87-1.ph3.x86_64.rpm | size : 240K , sha256 : 
7651ca85b082e9f8df29c69e9785f938fdba2a774dadb60485b0455710ba0d81 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-devel-4.19.87-1.ph3.x86_64.rpm | size : 13M , sha256 : 
8cd455f47cc5cce738ae9ef8ca58aca8c662741553da7cd3fac66f881bc36191 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
faa71d9e394ae1e78f96670561121d056c574e8fe0752f977dac6389727a57c6 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-drivers-gpu-4.19.87-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
70dc64ae61c1331ecac03c85eb3ecb58851fa8ce1904abf3685be43232534df6 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-drivers-sound-4.19.87-1.ph3.x86_64.rpm | size : 532K , sha256 : 
b73e71d5c8dee3b5fc3c3d7bafd5b8d7f871421447ed79a8384eb86de6e1f751 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-esx-4.19.87-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f1a6931abc0f47b9a6be7e1ad677d84095a23268695d3683b9eb4d662b3f9e49 , build time : Mon, 16 Dec 2019 04:40:56 UTC
  
linux-esx-devel-4.19.87-1.ph3.x86_64.rpm | size : 12M , sha256 : 
b2b0e558938057d32e55a03f215d2d4619cb776bae05dba2ca61dc8fbc7f50dd , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
fba8f30d55b23917e44d602dce0142cdcd696d76e32ebebf2ac050b979e21b08 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
67a0132d5928a6946413e52e01592e48085a97ffed8ce3c2f2ed5c9adc1f8f86 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 32K , sha256 : 
5c8fb01f00a9fa67d573647638893e213f323e7c54055edabb6eadc50d7f68b0 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-oprofile-4.19.87-1.ph3.x86_64.rpm | size : 48K , sha256 : 
3b25eb17ead8382760e14d0fcf863d7697befe8ce72478d660ab863360f2d73b , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-secure-4.19.87-1.ph3.x86_64.rpm | size : 23M , sha256 : 
da6f36f58dd9b6fa92ddfef0596384ffe478f194dfa066244b776b7932050e9c , build time : Mon, 16 Dec 2019 04:41:14 UTC
  
linux-secure-devel-4.19.87-1.ph3.x86_64.rpm | size : 13M , sha256 : 
c4f8226fb30184329468f7d97d9ec9ee41d888393b2e717607c067be5fbe91e5 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bce7e06bdc828f860b4313dadcf0415c622f386a78e5583854f233f15c0ee97a , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 24K , sha256 : 
53febbe2e104541ea404010759926f98dd32ce23e7f6cef4c4621e0fb832a8b6 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-lkcm-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
6b7aba3a07def2007f7a35b224fd518c1857774c936e3d96e0f936baa5346afc , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-tools-4.19.87-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
6f57c98efa0061cff5131561718d5fa3d0758b6cf072b5c869a3b4c6dcf76891 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-4.19.87-1.ph3.x86_64.rpm | size : 22M , sha256 : b91ac0c037638e3befd3dc63e32e50c182febffc9c3ab0c3defe3fc168a7e840 
, build time : Mon, 16 Dec 2019 04:41:57 UTC
  
linux-api-headers-4.19.87-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
e562a1077930942a7ac536fa329f8003e7eb8c774a5fc2e1a909c9afa811da0f , build time : Mon, 16 Dec 2019 03:15:46 UTC
  
linux-aws-4.19.87-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c2862a78fc045058b48b9fc3300a9a1ba3c75873a6231827d2d4ad5f87ca6846 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-devel-4.19.87-1.ph3.x86_64.rpm | size : 16M , sha256 : 
75bc760ad66946c18e8db6e66d9c91997d5b5fc6967bc32f8d2fe6db09a9ba77 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b289863dce6ad9f85fcb2855427fde3185d2bcf414d614745a09cbd18567db7d , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-drivers-gpu-4.19.87-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
7dcfbc2312bc70f81f3117fbd36a502c69e6e8371c9ff77fab144bc16faa88fb , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 16K , sha256 : 
1ff79cccf827c42ab01c677786c4163b5d137d8f50ff0379173b072df26643ba , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-oprofile-4.19.87-1.ph3.x86_64.rpm | size : 32K , sha256 : 
41783ceeac2be90b9cb10fb65029ffe4a9f75a06a2df301a7e4831b040dc441f , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-sound-4.19.87-1.ph3.x86_64.rpm | size : 240K , sha256 : 
7651ca85b082e9f8df29c69e9785f938fdba2a774dadb60485b0455710ba0d81 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-devel-4.19.87-1.ph3.x86_64.rpm | size : 13M , sha256 : 
8cd455f47cc5cce738ae9ef8ca58aca8c662741553da7cd3fac66f881bc36191 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
faa71d9e394ae1e78f96670561121d056c574e8fe0752f977dac6389727a57c6 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-drivers-gpu-4.19.87-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
70dc64ae61c1331ecac03c85eb3ecb58851fa8ce1904abf3685be43232534df6 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-drivers-sound-4.19.87-1.ph3.x86_64.rpm | size : 532K , sha256 : 
b73e71d5c8dee3b5fc3c3d7bafd5b8d7f871421447ed79a8384eb86de6e1f751 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-esx-4.19.87-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f1a6931abc0f47b9a6be7e1ad677d84095a23268695d3683b9eb4d662b3f9e49 , build time : Mon, 16 Dec 2019 04:40:56 UTC
  
linux-esx-devel-4.19.87-1.ph3.x86_64.rpm | size : 12M , sha256 : 
b2b0e558938057d32e55a03f215d2d4619cb776bae05dba2ca61dc8fbc7f50dd , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
fba8f30d55b23917e44d602dce0142cdcd696d76e32ebebf2ac050b979e21b08 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
67a0132d5928a6946413e52e01592e48085a97ffed8ce3c2f2ed5c9adc1f8f86 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 32K , sha256 : 
5c8fb01f00a9fa67d573647638893e213f323e7c54055edabb6eadc50d7f68b0 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-oprofile-4.19.87-1.ph3.x86_64.rpm | size : 48K , sha256 : 
3b25eb17ead8382760e14d0fcf863d7697befe8ce72478d660ab863360f2d73b , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-secure-4.19.87-1.ph3.x86_64.rpm | size : 23M , sha256 : 
da6f36f58dd9b6fa92ddfef0596384ffe478f194dfa066244b776b7932050e9c , build time : Mon, 16 Dec 2019 04:41:14 UTC
  
linux-secure-devel-4.19.87-1.ph3.x86_64.rpm | size : 13M , sha256 : 
c4f8226fb30184329468f7d97d9ec9ee41d888393b2e717607c067be5fbe91e5 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bce7e06bdc828f860b4313dadcf0415c622f386a78e5583854f233f15c0ee97a , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 24K , sha256 : 
53febbe2e104541ea404010759926f98dd32ce23e7f6cef4c4621e0fb832a8b6 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-lkcm-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
6b7aba3a07def2007f7a35b224fd518c1857774c936e3d96e0f936baa5346afc , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-tools-4.19.87-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
6f57c98efa0061cff5131561718d5fa3d0758b6cf072b5c869a3b4c6dcf76891 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-4.19.87-1.ph3.x86_64.rpm | size : 22M , sha256 : b91ac0c037638e3befd3dc63e32e50c182febffc9c3ab0c3defe3fc168a7e840 
, build time : Mon, 16 Dec 2019 04:41:57 UTC
  
linux-api-headers-4.19.87-1.ph3.noarch.rpm | size : 1.4M , sha256 : 
e562a1077930942a7ac536fa329f8003e7eb8c774a5fc2e1a909c9afa811da0f , build time : Mon, 16 Dec 2019 03:15:46 UTC
  
linux-aws-4.19.87-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c2862a78fc045058b48b9fc3300a9a1ba3c75873a6231827d2d4ad5f87ca6846 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-devel-4.19.87-1.ph3.x86_64.rpm | size : 16M , sha256 : 
75bc760ad66946c18e8db6e66d9c91997d5b5fc6967bc32f8d2fe6db09a9ba77 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b289863dce6ad9f85fcb2855427fde3185d2bcf414d614745a09cbd18567db7d , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-drivers-gpu-4.19.87-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
7dcfbc2312bc70f81f3117fbd36a502c69e6e8371c9ff77fab144bc16faa88fb , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 16K , sha256 : 
1ff79cccf827c42ab01c677786c4163b5d137d8f50ff0379173b072df26643ba , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-oprofile-4.19.87-1.ph3.x86_64.rpm | size : 32K , sha256 : 
41783ceeac2be90b9cb10fb65029ffe4a9f75a06a2df301a7e4831b040dc441f , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-sound-4.19.87-1.ph3.x86_64.rpm | size : 240K , sha256 : 
7651ca85b082e9f8df29c69e9785f938fdba2a774dadb60485b0455710ba0d81 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-devel-4.19.87-1.ph3.x86_64.rpm | size : 13M , sha256 : 
8cd455f47cc5cce738ae9ef8ca58aca8c662741553da7cd3fac66f881bc36191 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
faa71d9e394ae1e78f96670561121d056c574e8fe0752f977dac6389727a57c6 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-drivers-gpu-4.19.87-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
70dc64ae61c1331ecac03c85eb3ecb58851fa8ce1904abf3685be43232534df6 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-drivers-sound-4.19.87-1.ph3.x86_64.rpm | size : 532K , sha256 : 
b73e71d5c8dee3b5fc3c3d7bafd5b8d7f871421447ed79a8384eb86de6e1f751 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-esx-4.19.87-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f1a6931abc0f47b9a6be7e1ad677d84095a23268695d3683b9eb4d662b3f9e49 , build time : Mon, 16 Dec 2019 04:40:56 UTC
  
linux-esx-devel-4.19.87-1.ph3.x86_64.rpm | size : 12M , sha256 : 
b2b0e558938057d32e55a03f215d2d4619cb776bae05dba2ca61dc8fbc7f50dd , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
fba8f30d55b23917e44d602dce0142cdcd696d76e32ebebf2ac050b979e21b08 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
67a0132d5928a6946413e52e01592e48085a97ffed8ce3c2f2ed5c9adc1f8f86 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 32K , sha256 : 
5c8fb01f00a9fa67d573647638893e213f323e7c54055edabb6eadc50d7f68b0 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-oprofile-4.19.87-1.ph3.x86_64.rpm | size : 48K , sha256 : 
3b25eb17ead8382760e14d0fcf863d7697befe8ce72478d660ab863360f2d73b , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-secure-4.19.87-1.ph3.x86_64.rpm | size : 23M , sha256 : 
da6f36f58dd9b6fa92ddfef0596384ffe478f194dfa066244b776b7932050e9c , build time : Mon, 16 Dec 2019 04:41:14 UTC
  
linux-secure-devel-4.19.87-1.ph3.x86_64.rpm | size : 13M , sha256 : 
c4f8226fb30184329468f7d97d9ec9ee41d888393b2e717607c067be5fbe91e5 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bce7e06bdc828f860b4313dadcf0415c622f386a78e5583854f233f15c0ee97a , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 24K , sha256 : 
53febbe2e104541ea404010759926f98dd32ce23e7f6cef4c4621e0fb832a8b6 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-lkcm-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
6b7aba3a07def2007f7a35b224fd518c1857774c936e3d96e0f936baa5346afc , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-tools-4.19.87-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
6f57c98efa0061cff5131561718d5fa3d0758b6cf072b5c869a3b4c6dcf76891 , build time : Mon, 16 Dec 2019 03:55:57 UTC
  
linux-esx-4.19.87-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f1a6931abc0f47b9a6be7e1ad677d84095a23268695d3683b9eb4d662b3f9e49 , build time : Mon, 16 Dec 2019 04:40:56 UTC
  
linux-esx-devel-4.19.87-1.ph3.x86_64.rpm | size : 12M , sha256 : 
b2b0e558938057d32e55a03f215d2d4619cb776bae05dba2ca61dc8fbc7f50dd , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
fba8f30d55b23917e44d602dce0142cdcd696d76e32ebebf2ac050b979e21b08 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
67a0132d5928a6946413e52e01592e48085a97ffed8ce3c2f2ed5c9adc1f8f86 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-4.19.87-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f1a6931abc0f47b9a6be7e1ad677d84095a23268695d3683b9eb4d662b3f9e49 , build time : Mon, 16 Dec 2019 04:40:56 UTC
  
linux-esx-devel-4.19.87-1.ph3.x86_64.rpm | size : 12M , sha256 : 
b2b0e558938057d32e55a03f215d2d4619cb776bae05dba2ca61dc8fbc7f50dd , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
fba8f30d55b23917e44d602dce0142cdcd696d76e32ebebf2ac050b979e21b08 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
67a0132d5928a6946413e52e01592e48085a97ffed8ce3c2f2ed5c9adc1f8f86 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-4.19.87-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f1a6931abc0f47b9a6be7e1ad677d84095a23268695d3683b9eb4d662b3f9e49 , build time : Mon, 16 Dec 2019 04:40:56 UTC
  
linux-esx-devel-4.19.87-1.ph3.x86_64.rpm | size : 12M , sha256 : 
b2b0e558938057d32e55a03f215d2d4619cb776bae05dba2ca61dc8fbc7f50dd , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
fba8f30d55b23917e44d602dce0142cdcd696d76e32ebebf2ac050b979e21b08 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
67a0132d5928a6946413e52e01592e48085a97ffed8ce3c2f2ed5c9adc1f8f86 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-4.19.87-1.ph3.x86_64.rpm | size : 9.7M , sha256 : 
f1a6931abc0f47b9a6be7e1ad677d84095a23268695d3683b9eb4d662b3f9e49 , build time : Mon, 16 Dec 2019 04:40:56 UTC
  
linux-esx-devel-4.19.87-1.ph3.x86_64.rpm | size : 12M , sha256 : 
b2b0e558938057d32e55a03f215d2d4619cb776bae05dba2ca61dc8fbc7f50dd , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
fba8f30d55b23917e44d602dce0142cdcd696d76e32ebebf2ac050b979e21b08 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-esx-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
67a0132d5928a6946413e52e01592e48085a97ffed8ce3c2f2ed5c9adc1f8f86 , build time : Mon, 16 Dec 2019 03:51:19 UTC
  
linux-secure-4.19.87-1.ph3.x86_64.rpm | size : 23M , sha256 : 
da6f36f58dd9b6fa92ddfef0596384ffe478f194dfa066244b776b7932050e9c , build time : Mon, 16 Dec 2019 04:41:14 UTC
  
linux-secure-devel-4.19.87-1.ph3.x86_64.rpm | size : 13M , sha256 : 
c4f8226fb30184329468f7d97d9ec9ee41d888393b2e717607c067be5fbe91e5 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bce7e06bdc828f860b4313dadcf0415c622f386a78e5583854f233f15c0ee97a , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 24K , sha256 : 
53febbe2e104541ea404010759926f98dd32ce23e7f6cef4c4621e0fb832a8b6 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-lkcm-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
6b7aba3a07def2007f7a35b224fd518c1857774c936e3d96e0f936baa5346afc , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-4.19.87-1.ph3.x86_64.rpm | size : 23M , sha256 : 
da6f36f58dd9b6fa92ddfef0596384ffe478f194dfa066244b776b7932050e9c , build time : Mon, 16 Dec 2019 04:41:14 UTC
  
linux-secure-devel-4.19.87-1.ph3.x86_64.rpm | size : 13M , sha256 : 
c4f8226fb30184329468f7d97d9ec9ee41d888393b2e717607c067be5fbe91e5 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bce7e06bdc828f860b4313dadcf0415c622f386a78e5583854f233f15c0ee97a , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 24K , sha256 : 
53febbe2e104541ea404010759926f98dd32ce23e7f6cef4c4621e0fb832a8b6 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-lkcm-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
6b7aba3a07def2007f7a35b224fd518c1857774c936e3d96e0f936baa5346afc , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-4.19.87-1.ph3.x86_64.rpm | size : 23M , sha256 : 
da6f36f58dd9b6fa92ddfef0596384ffe478f194dfa066244b776b7932050e9c , build time : Mon, 16 Dec 2019 04:41:14 UTC
  
linux-secure-devel-4.19.87-1.ph3.x86_64.rpm | size : 13M , sha256 : 
c4f8226fb30184329468f7d97d9ec9ee41d888393b2e717607c067be5fbe91e5 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bce7e06bdc828f860b4313dadcf0415c622f386a78e5583854f233f15c0ee97a , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 24K , sha256 : 
53febbe2e104541ea404010759926f98dd32ce23e7f6cef4c4621e0fb832a8b6 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-lkcm-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
6b7aba3a07def2007f7a35b224fd518c1857774c936e3d96e0f936baa5346afc , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-4.19.87-1.ph3.x86_64.rpm | size : 23M , sha256 : 
da6f36f58dd9b6fa92ddfef0596384ffe478f194dfa066244b776b7932050e9c , build time : Mon, 16 Dec 2019 04:41:14 UTC
  
linux-secure-devel-4.19.87-1.ph3.x86_64.rpm | size : 13M , sha256 : 
c4f8226fb30184329468f7d97d9ec9ee41d888393b2e717607c067be5fbe91e5 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
bce7e06bdc828f860b4313dadcf0415c622f386a78e5583854f233f15c0ee97a , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 24K , sha256 : 
53febbe2e104541ea404010759926f98dd32ce23e7f6cef4c4621e0fb832a8b6 , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-secure-lkcm-4.19.87-1.ph3.x86_64.rpm | size : 28K , sha256 : 
6b7aba3a07def2007f7a35b224fd518c1857774c936e3d96e0f936baa5346afc , build time : Mon, 16 Dec 2019 03:51:36 UTC
  
linux-aws-4.19.87-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c2862a78fc045058b48b9fc3300a9a1ba3c75873a6231827d2d4ad5f87ca6846 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-devel-4.19.87-1.ph3.x86_64.rpm | size : 16M , sha256 : 
75bc760ad66946c18e8db6e66d9c91997d5b5fc6967bc32f8d2fe6db09a9ba77 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b289863dce6ad9f85fcb2855427fde3185d2bcf414d614745a09cbd18567db7d , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-drivers-gpu-4.19.87-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
7dcfbc2312bc70f81f3117fbd36a502c69e6e8371c9ff77fab144bc16faa88fb , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 16K , sha256 : 
1ff79cccf827c42ab01c677786c4163b5d137d8f50ff0379173b072df26643ba , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-oprofile-4.19.87-1.ph3.x86_64.rpm | size : 32K , sha256 : 
41783ceeac2be90b9cb10fb65029ffe4a9f75a06a2df301a7e4831b040dc441f , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-sound-4.19.87-1.ph3.x86_64.rpm | size : 240K , sha256 : 
7651ca85b082e9f8df29c69e9785f938fdba2a774dadb60485b0455710ba0d81 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-4.19.87-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c2862a78fc045058b48b9fc3300a9a1ba3c75873a6231827d2d4ad5f87ca6846 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-devel-4.19.87-1.ph3.x86_64.rpm | size : 16M , sha256 : 
75bc760ad66946c18e8db6e66d9c91997d5b5fc6967bc32f8d2fe6db09a9ba77 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b289863dce6ad9f85fcb2855427fde3185d2bcf414d614745a09cbd18567db7d , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-drivers-gpu-4.19.87-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
7dcfbc2312bc70f81f3117fbd36a502c69e6e8371c9ff77fab144bc16faa88fb , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 16K , sha256 : 
1ff79cccf827c42ab01c677786c4163b5d137d8f50ff0379173b072df26643ba , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-oprofile-4.19.87-1.ph3.x86_64.rpm | size : 32K , sha256 : 
41783ceeac2be90b9cb10fb65029ffe4a9f75a06a2df301a7e4831b040dc441f , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-sound-4.19.87-1.ph3.x86_64.rpm | size : 240K , sha256 : 
7651ca85b082e9f8df29c69e9785f938fdba2a774dadb60485b0455710ba0d81 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-4.19.87-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c2862a78fc045058b48b9fc3300a9a1ba3c75873a6231827d2d4ad5f87ca6846 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-devel-4.19.87-1.ph3.x86_64.rpm | size : 16M , sha256 : 
75bc760ad66946c18e8db6e66d9c91997d5b5fc6967bc32f8d2fe6db09a9ba77 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b289863dce6ad9f85fcb2855427fde3185d2bcf414d614745a09cbd18567db7d , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-drivers-gpu-4.19.87-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
7dcfbc2312bc70f81f3117fbd36a502c69e6e8371c9ff77fab144bc16faa88fb , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 16K , sha256 : 
1ff79cccf827c42ab01c677786c4163b5d137d8f50ff0379173b072df26643ba , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-oprofile-4.19.87-1.ph3.x86_64.rpm | size : 32K , sha256 : 
41783ceeac2be90b9cb10fb65029ffe4a9f75a06a2df301a7e4831b040dc441f , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-sound-4.19.87-1.ph3.x86_64.rpm | size : 240K , sha256 : 
7651ca85b082e9f8df29c69e9785f938fdba2a774dadb60485b0455710ba0d81 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-4.19.87-1.ph3.x86_64.rpm | size : 17M , sha256 : 
c2862a78fc045058b48b9fc3300a9a1ba3c75873a6231827d2d4ad5f87ca6846 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-devel-4.19.87-1.ph3.x86_64.rpm | size : 16M , sha256 : 
75bc760ad66946c18e8db6e66d9c91997d5b5fc6967bc32f8d2fe6db09a9ba77 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-docs-4.19.87-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
b289863dce6ad9f85fcb2855427fde3185d2bcf414d614745a09cbd18567db7d , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-drivers-gpu-4.19.87-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
7dcfbc2312bc70f81f3117fbd36a502c69e6e8371c9ff77fab144bc16faa88fb , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-hmacgen-4.19.87-1.ph3.x86_64.rpm | size : 16K , sha256 : 
1ff79cccf827c42ab01c677786c4163b5d137d8f50ff0379173b072df26643ba , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-oprofile-4.19.87-1.ph3.x86_64.rpm | size : 32K , sha256 : 
41783ceeac2be90b9cb10fb65029ffe4a9f75a06a2df301a7e4831b040dc441f , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
linux-aws-sound-4.19.87-1.ph3.x86_64.rpm | size : 240K , sha256 : 
7651ca85b082e9f8df29c69e9785f938fdba2a774dadb60485b0455710ba0d81 , build time : Mon, 16 Dec 2019 03:54:23 UTC
  
logstash-6.7.0-5.ph3.x86_64.rpm | size : 170M , sha256 : 
b15e2f5de4509aa1ab715a8cfe5e66443e12eb61147df7686f1b06b09a9b2e9f , build time : Mon, 16 Dec 2019 03:45:43 UTC
