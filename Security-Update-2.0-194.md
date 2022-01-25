



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0194
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2019-12-14
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'logstash', 'linux-esx', 'linux'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2019-19807](https://nvd.nist.gov/vuln/detail/CVE-2019-19807)']
  
linux-secure - ['[CVE-2019-19807](https://nvd.nist.gov/vuln/detail/CVE-2019-19807)']
  
logstash - ['[CVE-2019-7620](https://nvd.nist.gov/vuln/detail/CVE-2019-7620)']
  
linux-esx - ['[CVE-2019-19807](https://nvd.nist.gov/vuln/detail/CVE-2019-19807)']
  
linux - ['[CVE-2019-19807](https://nvd.nist.gov/vuln/detail/CVE-2019-19807)']

### Moderate
  
linux-aws - ['[CVE-2019-19066](https://nvd.nist.gov/vuln/detail/CVE-2019-19066)', 
'[CVE-2019-19524](https://nvd.nist.gov/vuln/detail/CVE-2019-19524)', 
'[CVE-2019-15291](https://nvd.nist.gov/vuln/detail/CVE-2019-15291)']
  
linux-secure - ['[CVE-2019-19066](https://nvd.nist.gov/vuln/detail/CVE-2019-19066)', 
'[CVE-2019-19524](https://nvd.nist.gov/vuln/detail/CVE-2019-19524)', 
'[CVE-2019-15291](https://nvd.nist.gov/vuln/detail/CVE-2019-15291)']
  
linux-esx - ['[CVE-2019-19066](https://nvd.nist.gov/vuln/detail/CVE-2019-19066)', 
'[CVE-2019-19524](https://nvd.nist.gov/vuln/detail/CVE-2019-19524)', 
'[CVE-2019-15291](https://nvd.nist.gov/vuln/detail/CVE-2019-15291)']
  
linux - ['[CVE-2019-19066](https://nvd.nist.gov/vuln/detail/CVE-2019-19066)', 
'[CVE-2019-19524](https://nvd.nist.gov/vuln/detail/CVE-2019-19524)', 
'[CVE-2019-15291](https://nvd.nist.gov/vuln/detail/CVE-2019-15291)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
db7aad19b61b1654c9ed163bab93e859772c868118b56a15d84fe7509607f62e , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a5a571b051f03b1e1f67f32c9e501a561342e23f111c6c4865efb07e89b944e9 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-sound-4.9.205-1.ph2.x86_64.rpm | size : 264K , sha256 : 
3273ce898507bf5cf57fea3f8d65b54a83a1949abc530df312b50c07caf185ed , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-drivers-gpu-4.9.205-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
3ac54626317915d3ac716782dd04f821f94f391518239ed0f045b24728a5766c , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-4.9.205-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c58d310653e513cd04e359bd5f5d2c165a03d32544e5c150a66fe70eff4a0825 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 461M , sha256 : 
767b0cbbc264fbd2b1b73cdea1ee32dd45d9461b215552371d7c596604293df3 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-oprofile-4.9.205-1.ph2.x86_64.rpm | size : 36K , sha256 : 
349563f3b7b0c4fef16fbc7da256c0c6d8c37ddec0205bba71a1cd7eeeec1f16 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
db7aad19b61b1654c9ed163bab93e859772c868118b56a15d84fe7509607f62e , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a5a571b051f03b1e1f67f32c9e501a561342e23f111c6c4865efb07e89b944e9 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-sound-4.9.205-1.ph2.x86_64.rpm | size : 264K , sha256 : 
3273ce898507bf5cf57fea3f8d65b54a83a1949abc530df312b50c07caf185ed , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-drivers-gpu-4.9.205-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
3ac54626317915d3ac716782dd04f821f94f391518239ed0f045b24728a5766c , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-4.9.205-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c58d310653e513cd04e359bd5f5d2c165a03d32544e5c150a66fe70eff4a0825 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 461M , sha256 : 
767b0cbbc264fbd2b1b73cdea1ee32dd45d9461b215552371d7c596604293df3 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-oprofile-4.9.205-1.ph2.x86_64.rpm | size : 36K , sha256 : 
349563f3b7b0c4fef16fbc7da256c0c6d8c37ddec0205bba71a1cd7eeeec1f16 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-secure-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
799ecc4de8e35356f33d939a7b28460ac7e76a419865c2a6e9ede4b87610ce9c , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-secure-4.9.205-1.ph2.x86_64.rpm | size : 22M , sha256 : 
4e1e4a463aadf4abf15e6bd5ff84c8e9a8e6da9c7eb5ab2d5feda23db889dd2e , build time : Wed, 11 Dec 2019 04:24:31 UTC
  
linux-secure-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 179M , sha256 : 
1b29c1ecef934cb515fcfd23a4cf9a0867ca129c9e598bb10e2ddb25f3458d93 , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-secure-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
876b1f629e4c2145ff604e11cfaef929da92c1e352fad68a4982f7513f8d7d09 , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-secure-lkcm-4.9.205-1.ph2.x86_64.rpm | size : 28K , sha256 : 
ed7ec9363d490fa100a67f107bdd808138e3ab521003375ba63b73447cddf138 , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-secure-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
799ecc4de8e35356f33d939a7b28460ac7e76a419865c2a6e9ede4b87610ce9c , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-secure-4.9.205-1.ph2.x86_64.rpm | size : 22M , sha256 : 
4e1e4a463aadf4abf15e6bd5ff84c8e9a8e6da9c7eb5ab2d5feda23db889dd2e , build time : Wed, 11 Dec 2019 04:24:31 UTC
  
linux-secure-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 179M , sha256 : 
1b29c1ecef934cb515fcfd23a4cf9a0867ca129c9e598bb10e2ddb25f3458d93 , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-secure-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
876b1f629e4c2145ff604e11cfaef929da92c1e352fad68a4982f7513f8d7d09 , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-secure-lkcm-4.9.205-1.ph2.x86_64.rpm | size : 28K , sha256 : 
ed7ec9363d490fa100a67f107bdd808138e3ab521003375ba63b73447cddf138 , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
logstash-6.7.0-7.ph2.x86_64.rpm | size : 170M , sha256 : 
2fa8f47928fe96687f883433989314ec29f842f1e84b41c8b9cb4863ba2fb621 , build time : Wed, 11 Dec 2019 03:18:10 UTC
  
linux-esx-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 205M , sha256 : 
66a8665d3e122ce2af5cef1c33feac41922c28010ac86c61fd296320a99cfa5b , build time : Wed, 11 Dec 2019 03:21:36 UTC
  
linux-esx-4.9.205-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
53977fc1e2f3baea3c4f0c725d6f5f18573c900d7078e6d1f78e3cdea7649b7b , build time : Wed, 11 Dec 2019 04:24:18 UTC
  
linux-esx-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b35a1fa05d5684efaf2a30c893585b69b79ab5cc3eb2be393a18f865c076be68 , build time : Wed, 11 Dec 2019 03:21:36 UTC
  
linux-esx-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
94f1cf285eb44c0b626340416407f8662bf33b2e3aa65d7657950de764efce31 , build time : Wed, 11 Dec 2019 03:21:36 UTC
  
linux-esx-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 205M , sha256 : 
66a8665d3e122ce2af5cef1c33feac41922c28010ac86c61fd296320a99cfa5b , build time : Wed, 11 Dec 2019 03:21:36 UTC
  
linux-esx-4.9.205-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
53977fc1e2f3baea3c4f0c725d6f5f18573c900d7078e6d1f78e3cdea7649b7b , build time : Wed, 11 Dec 2019 04:24:18 UTC
  
linux-esx-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b35a1fa05d5684efaf2a30c893585b69b79ab5cc3eb2be393a18f865c076be68 , build time : Wed, 11 Dec 2019 03:21:36 UTC
  
linux-esx-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
94f1cf285eb44c0b626340416407f8662bf33b2e3aa65d7657950de764efce31 , build time : Wed, 11 Dec 2019 03:21:36 UTC
  
linux-aws-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
db7aad19b61b1654c9ed163bab93e859772c868118b56a15d84fe7509607f62e , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-4.9.205-1.ph2.x86_64.rpm | size : 20M , sha256 : 2273db72be60b83e84ee17bb31abe3f8d9687c16cbeefd1e2498a264c252e9cd 
, build time : Wed, 11 Dec 2019 04:23:49 UTC
  
linux-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
9e9c8df0e006aa0e935ea8f76725d235bce385b4192a5ed13ac3a608b7d9f518 , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-aws-sound-4.9.205-1.ph2.x86_64.rpm | size : 264K , sha256 : 
3273ce898507bf5cf57fea3f8d65b54a83a1949abc530df312b50c07caf185ed , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-secure-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
799ecc4de8e35356f33d939a7b28460ac7e76a419865c2a6e9ede4b87610ce9c , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-secure-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 179M , sha256 : 
1b29c1ecef934cb515fcfd23a4cf9a0867ca129c9e598bb10e2ddb25f3458d93 , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0a8a6d9ef08bdc51fee789d526b8de32ae0562b6e2401b51b48e8ab0309d53e3 , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-sound-4.9.205-1.ph2.x86_64.rpm | size : 272K , sha256 : 
b321b1a7d898481220613e58d2d25735c61931c73205c917b250eb29f9ed9338 , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-esx-4.9.205-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
53977fc1e2f3baea3c4f0c725d6f5f18573c900d7078e6d1f78e3cdea7649b7b , build time : Wed, 11 Dec 2019 04:24:18 UTC
  
linux-aws-4.9.205-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c58d310653e513cd04e359bd5f5d2c165a03d32544e5c150a66fe70eff4a0825 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-drivers-gpu-4.9.205-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
3ac54626317915d3ac716782dd04f821f94f391518239ed0f045b24728a5766c , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-drivers-gpu-4.9.205-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
034011fb2a99d5a247f678a9fb65c3543bb52078874958b208b7c51081be85a0 , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-secure-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
876b1f629e4c2145ff604e11cfaef929da92c1e352fad68a4982f7513f8d7d09 , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-secure-lkcm-4.9.205-1.ph2.x86_64.rpm | size : 28K , sha256 : 
ed7ec9363d490fa100a67f107bdd808138e3ab521003375ba63b73447cddf138 , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-api-headers-4.9.205-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
44ab1ee96ff5b59aafb43c156cfd1ef5247649644fe7abd86778a17772264cd2 , build time : Wed, 11 Dec 2019 02:47:17 UTC
  
linux-aws-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a5a571b051f03b1e1f67f32c9e501a561342e23f111c6c4865efb07e89b944e9 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-oprofile-4.9.205-1.ph2.x86_64.rpm | size : 36K , sha256 : 
349563f3b7b0c4fef16fbc7da256c0c6d8c37ddec0205bba71a1cd7eeeec1f16 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-esx-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b35a1fa05d5684efaf2a30c893585b69b79ab5cc3eb2be393a18f865c076be68 , build time : Wed, 11 Dec 2019 03:21:36 UTC
  
linux-esx-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
94f1cf285eb44c0b626340416407f8662bf33b2e3aa65d7657950de764efce31 , build time : Wed, 11 Dec 2019 03:21:36 UTC
  
linux-oprofile-4.9.205-1.ph2.x86_64.rpm | size : 48K , sha256 : 
2c53a092a198adf696bc5e518606d333e1e29463cb43dc5874fe8789cb143c9b , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-esx-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 205M , sha256 : 
66a8665d3e122ce2af5cef1c33feac41922c28010ac86c61fd296320a99cfa5b , build time : Wed, 11 Dec 2019 03:21:36 UTC
  
linux-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 475M , sha256 : 
107660ae880d97d1ac80657c64d659f4748a44673ef2701cd30b6518924db34d , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-secure-4.9.205-1.ph2.x86_64.rpm | size : 22M , sha256 : 
4e1e4a463aadf4abf15e6bd5ff84c8e9a8e6da9c7eb5ab2d5feda23db889dd2e , build time : Wed, 11 Dec 2019 04:24:31 UTC
  
linux-aws-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 461M , sha256 : 
767b0cbbc264fbd2b1b73cdea1ee32dd45d9461b215552371d7c596604293df3 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-tools-4.9.205-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
e1b2cc93600f67a939a61584bb5ce9b2b4de8284548ad6b8b0f703046499709a , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-aws-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
db7aad19b61b1654c9ed163bab93e859772c868118b56a15d84fe7509607f62e , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-4.9.205-1.ph2.x86_64.rpm | size : 20M , sha256 : 2273db72be60b83e84ee17bb31abe3f8d9687c16cbeefd1e2498a264c252e9cd 
, build time : Wed, 11 Dec 2019 04:23:49 UTC
  
linux-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
9e9c8df0e006aa0e935ea8f76725d235bce385b4192a5ed13ac3a608b7d9f518 , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-aws-sound-4.9.205-1.ph2.x86_64.rpm | size : 264K , sha256 : 
3273ce898507bf5cf57fea3f8d65b54a83a1949abc530df312b50c07caf185ed , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-secure-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
799ecc4de8e35356f33d939a7b28460ac7e76a419865c2a6e9ede4b87610ce9c , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-secure-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 179M , sha256 : 
1b29c1ecef934cb515fcfd23a4cf9a0867ca129c9e598bb10e2ddb25f3458d93 , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
0a8a6d9ef08bdc51fee789d526b8de32ae0562b6e2401b51b48e8ab0309d53e3 , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-sound-4.9.205-1.ph2.x86_64.rpm | size : 272K , sha256 : 
b321b1a7d898481220613e58d2d25735c61931c73205c917b250eb29f9ed9338 , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-esx-4.9.205-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
53977fc1e2f3baea3c4f0c725d6f5f18573c900d7078e6d1f78e3cdea7649b7b , build time : Wed, 11 Dec 2019 04:24:18 UTC
  
linux-aws-4.9.205-1.ph2.x86_64.rpm | size : 17M , sha256 : 
c58d310653e513cd04e359bd5f5d2c165a03d32544e5c150a66fe70eff4a0825 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-drivers-gpu-4.9.205-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
3ac54626317915d3ac716782dd04f821f94f391518239ed0f045b24728a5766c , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-drivers-gpu-4.9.205-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
034011fb2a99d5a247f678a9fb65c3543bb52078874958b208b7c51081be85a0 , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-secure-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
876b1f629e4c2145ff604e11cfaef929da92c1e352fad68a4982f7513f8d7d09 , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-secure-lkcm-4.9.205-1.ph2.x86_64.rpm | size : 28K , sha256 : 
ed7ec9363d490fa100a67f107bdd808138e3ab521003375ba63b73447cddf138 , build time : Wed, 11 Dec 2019 03:21:44 UTC
  
linux-api-headers-4.9.205-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
44ab1ee96ff5b59aafb43c156cfd1ef5247649644fe7abd86778a17772264cd2 , build time : Wed, 11 Dec 2019 02:47:17 UTC
  
linux-aws-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a5a571b051f03b1e1f67f32c9e501a561342e23f111c6c4865efb07e89b944e9 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-aws-oprofile-4.9.205-1.ph2.x86_64.rpm | size : 36K , sha256 : 
349563f3b7b0c4fef16fbc7da256c0c6d8c37ddec0205bba71a1cd7eeeec1f16 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-esx-devel-4.9.205-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b35a1fa05d5684efaf2a30c893585b69b79ab5cc3eb2be393a18f865c076be68 , build time : Wed, 11 Dec 2019 03:21:36 UTC
  
linux-esx-docs-4.9.205-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
94f1cf285eb44c0b626340416407f8662bf33b2e3aa65d7657950de764efce31 , build time : Wed, 11 Dec 2019 03:21:36 UTC
  
linux-oprofile-4.9.205-1.ph2.x86_64.rpm | size : 48K , sha256 : 
2c53a092a198adf696bc5e518606d333e1e29463cb43dc5874fe8789cb143c9b , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-esx-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 205M , sha256 : 
66a8665d3e122ce2af5cef1c33feac41922c28010ac86c61fd296320a99cfa5b , build time : Wed, 11 Dec 2019 03:21:36 UTC
  
linux-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 475M , sha256 : 
107660ae880d97d1ac80657c64d659f4748a44673ef2701cd30b6518924db34d , build time : Wed, 11 Dec 2019 03:25:55 UTC
  
linux-secure-4.9.205-1.ph2.x86_64.rpm | size : 22M , sha256 : 
4e1e4a463aadf4abf15e6bd5ff84c8e9a8e6da9c7eb5ab2d5feda23db889dd2e , build time : Wed, 11 Dec 2019 04:24:31 UTC
  
linux-aws-debuginfo-4.9.205-1.ph2.x86_64.rpm | size : 461M , sha256 : 
767b0cbbc264fbd2b1b73cdea1ee32dd45d9461b215552371d7c596604293df3 , build time : Wed, 11 Dec 2019 03:24:58 UTC
  
linux-tools-4.9.205-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
e1b2cc93600f67a939a61584bb5ce9b2b4de8284548ad6b8b0f703046499709a , build time : Wed, 11 Dec 2019 03:25:55 UTC
