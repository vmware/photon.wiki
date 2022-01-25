



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0322
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-03-02
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'glib', 'linux-secure', 'linux-esx', 'linux', 'openldap'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', 
'[CVE-2021-26930](https://nvd.nist.gov/vuln/detail/CVE-2021-26930)']
  
glib - ['[CVE-2021-27218](https://nvd.nist.gov/vuln/detail/CVE-2021-27218)', 
'[CVE-2021-27219](https://nvd.nist.gov/vuln/detail/CVE-2021-27219)']
  
linux-secure - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', 
'[CVE-2021-26930](https://nvd.nist.gov/vuln/detail/CVE-2021-26930)']
  
linux-esx - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', 
'[CVE-2021-26930](https://nvd.nist.gov/vuln/detail/CVE-2021-26930)']
  
linux - ['[CVE-2021-3347](https://nvd.nist.gov/vuln/detail/CVE-2021-3347)', 
'[CVE-2021-26930](https://nvd.nist.gov/vuln/detail/CVE-2021-26930)']
  
openldap - ['[CVE-2021-27212](https://nvd.nist.gov/vuln/detail/CVE-2021-27212)']

### Moderate
  
linux-aws - ['[CVE-2021-26932](https://nvd.nist.gov/vuln/detail/CVE-2021-26932)', 
'[CVE-2021-26931](https://nvd.nist.gov/vuln/detail/CVE-2021-26931)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']
  
linux-secure - ['[CVE-2021-26932](https://nvd.nist.gov/vuln/detail/CVE-2021-26932)', 
'[CVE-2021-26931](https://nvd.nist.gov/vuln/detail/CVE-2021-26931)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']
  
linux-esx - ['[CVE-2021-26932](https://nvd.nist.gov/vuln/detail/CVE-2021-26932)', 
'[CVE-2021-26931](https://nvd.nist.gov/vuln/detail/CVE-2021-26931)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']
  
linux - ['[CVE-2021-26932](https://nvd.nist.gov/vuln/detail/CVE-2021-26932)', 
'[CVE-2021-26931](https://nvd.nist.gov/vuln/detail/CVE-2021-26931)', 
'[CVE-2020-27825](https://nvd.nist.gov/vuln/detail/CVE-2020-27825)', 
'[CVE-2021-3178](https://nvd.nist.gov/vuln/detail/CVE-2021-3178)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
1fd0ab05b4031fff9f6a81899962b358e46881cb1a69c67d1a88de7fe9960bc5 , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-4.9.258-1.ph2.x86_64.rpm | size : 17M , sha256 : 
1196c036a6204f573989f2ed11c265632450db33bccca51663583950b152155c , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
55bf774d13a473fcaf4d2a0f3647e944e8178d858197499324a772c6236ec414 , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-sound-4.9.258-1.ph2.x86_64.rpm | size : 268K , sha256 : 
285b48474783a657e8f5610a2be92f5575c813b74630741ffcd211310ef3cdee , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-drivers-gpu-4.9.258-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
df9630b04feac0b163e2a0e81b98b5563628f242fb969971e45c81b5ec9ba7eb , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-oprofile-4.9.258-1.ph2.x86_64.rpm | size : 40K , sha256 : 
5800d5f24545b430b822922c318c8faafdf7a947d1ca87aa2d78f227de591253 , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
1fd0ab05b4031fff9f6a81899962b358e46881cb1a69c67d1a88de7fe9960bc5 , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-4.9.258-1.ph2.x86_64.rpm | size : 17M , sha256 : 
1196c036a6204f573989f2ed11c265632450db33bccca51663583950b152155c , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
55bf774d13a473fcaf4d2a0f3647e944e8178d858197499324a772c6236ec414 , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-sound-4.9.258-1.ph2.x86_64.rpm | size : 268K , sha256 : 
285b48474783a657e8f5610a2be92f5575c813b74630741ffcd211310ef3cdee , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-drivers-gpu-4.9.258-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
df9630b04feac0b163e2a0e81b98b5563628f242fb969971e45c81b5ec9ba7eb , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-oprofile-4.9.258-1.ph2.x86_64.rpm | size : 40K , sha256 : 
5800d5f24545b430b822922c318c8faafdf7a947d1ca87aa2d78f227de591253 , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
glib-schemas-2.58.3-3.ph2.x86_64.rpm | size : 40K , sha256 : 
3a0d6bae91e742f064fa0525ebe9cbd4e3da5f6ec65157b17512fa5635adf3e8 , build time : Tue, 02 Mar 2021 03:01:40 UTC
  
glib-2.58.3-3.ph2.x86_64.rpm | size : 1.3M , sha256 : f09a20d98ff00140efef7f081a161f08a4fd755b65097d8ad91a3b3266a60586 ,
 build time : Tue, 02 Mar 2021 03:01:40 UTC
  
glib-devel-2.58.3-3.ph2.x86_64.rpm | size : 3.1M , sha256 : 
72fd19c13114a8add865a506b6f35f9875806bd72170b437f487c95ba49dc682 , build time : Tue, 02 Mar 2021 03:01:40 UTC
  
linux-secure-lkcm-4.9.258-1.ph2.x86_64.rpm | size : 32K , sha256 : 
057ec1b93e37ec92760a9c3d893c578175a160fcaac684f0e11ea3aa44850881 , build time : Tue, 02 Mar 2021 03:27:40 UTC
  
linux-secure-4.9.258-1.ph2.x86_64.rpm | size : 22M , sha256 : 
afe1a404a42639b196642a711aa408db24a1e320fed17e5ffab86edfccd5883c , build time : Tue, 02 Mar 2021 05:07:21 UTC
  
linux-secure-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
f904199fb1bb13ae37b1e9776eae9aa087aab3352dce4e1cbd7b3ad1355e7dfa , build time : Tue, 02 Mar 2021 03:27:40 UTC
  
linux-secure-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9ca0849c35e3b2b975880fe4ebf876ee7b21a26d46d3d91fa11c3f8a8965afc5 , build time : Tue, 02 Mar 2021 03:27:40 UTC
  
linux-secure-lkcm-4.9.258-1.ph2.x86_64.rpm | size : 32K , sha256 : 
057ec1b93e37ec92760a9c3d893c578175a160fcaac684f0e11ea3aa44850881 , build time : Tue, 02 Mar 2021 03:27:40 UTC
  
linux-secure-4.9.258-1.ph2.x86_64.rpm | size : 22M , sha256 : 
afe1a404a42639b196642a711aa408db24a1e320fed17e5ffab86edfccd5883c , build time : Tue, 02 Mar 2021 05:07:21 UTC
  
linux-secure-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
f904199fb1bb13ae37b1e9776eae9aa087aab3352dce4e1cbd7b3ad1355e7dfa , build time : Tue, 02 Mar 2021 03:27:40 UTC
  
linux-secure-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9ca0849c35e3b2b975880fe4ebf876ee7b21a26d46d3d91fa11c3f8a8965afc5 , build time : Tue, 02 Mar 2021 03:27:40 UTC
  
linux-esx-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
8de5db438928f5a710f5d2da6c509540fb849dcff8f66f2aa93372a666a2e2d2 , build time : Tue, 02 Mar 2021 03:25:17 UTC
  
linux-esx-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fd34ccf0d1efe13ba9ed64a7210c1386ed2e98045cae2096be8a2960e94902e5 , build time : Tue, 02 Mar 2021 03:25:17 UTC
  
linux-esx-4.9.258-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
936179af8cad06c5779adca21b00ba6457d9ef13fb36d94b0701b7d2bdfe0f2a , build time : Tue, 02 Mar 2021 05:07:50 UTC
  
linux-esx-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
8de5db438928f5a710f5d2da6c509540fb849dcff8f66f2aa93372a666a2e2d2 , build time : Tue, 02 Mar 2021 03:25:17 UTC
  
linux-esx-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fd34ccf0d1efe13ba9ed64a7210c1386ed2e98045cae2096be8a2960e94902e5 , build time : Tue, 02 Mar 2021 03:25:17 UTC
  
linux-esx-4.9.258-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
936179af8cad06c5779adca21b00ba6457d9ef13fb36d94b0701b7d2bdfe0f2a , build time : Tue, 02 Mar 2021 05:07:50 UTC
  
linux-esx-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fd34ccf0d1efe13ba9ed64a7210c1386ed2e98045cae2096be8a2960e94902e5 , build time : Tue, 02 Mar 2021 03:25:17 UTC
  
linux-aws-4.9.258-1.ph2.x86_64.rpm | size : 17M , sha256 : 
1196c036a6204f573989f2ed11c265632450db33bccca51663583950b152155c , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-esx-4.9.258-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
936179af8cad06c5779adca21b00ba6457d9ef13fb36d94b0701b7d2bdfe0f2a , build time : Tue, 02 Mar 2021 05:07:50 UTC
  
linux-oprofile-4.9.258-1.ph2.x86_64.rpm | size : 52K , sha256 : 
7674b14d2268e6dc47ab06502589a1166f27582a9a55c6829f3d93a7079c8960 , build time : Tue, 02 Mar 2021 03:34:38 UTC
  
linux-secure-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9ca0849c35e3b2b975880fe4ebf876ee7b21a26d46d3d91fa11c3f8a8965afc5 , build time : Tue, 02 Mar 2021 03:27:40 UTC
  
linux-esx-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
8de5db438928f5a710f5d2da6c509540fb849dcff8f66f2aa93372a666a2e2d2 , build time : Tue, 02 Mar 2021 03:25:17 UTC
  
linux-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2416bd2adc6b8c45c29145bb9a835c242c0d9e6539b63f102b471398dc8225c7 , build time : Tue, 02 Mar 2021 03:34:38 UTC
  
linux-aws-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
1fd0ab05b4031fff9f6a81899962b358e46881cb1a69c67d1a88de7fe9960bc5 , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-secure-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
f904199fb1bb13ae37b1e9776eae9aa087aab3352dce4e1cbd7b3ad1355e7dfa , build time : Tue, 02 Mar 2021 03:27:40 UTC
  
linux-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
aa8bca82de916db7f1ba167c706ef75a1d1821c9fe7798792bd5d136061740cb , build time : Tue, 02 Mar 2021 03:34:38 UTC
  
linux-aws-drivers-gpu-4.9.258-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
df9630b04feac0b163e2a0e81b98b5563628f242fb969971e45c81b5ec9ba7eb , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-secure-4.9.258-1.ph2.x86_64.rpm | size : 22M , sha256 : 
afe1a404a42639b196642a711aa408db24a1e320fed17e5ffab86edfccd5883c , build time : Tue, 02 Mar 2021 05:07:21 UTC
  
linux-sound-4.9.258-1.ph2.x86_64.rpm | size : 276K , sha256 : 
010c72cca9b1f313c8f5b84bee2ced7385354e02f31dbb39d53b9df42be14bde , build time : Tue, 02 Mar 2021 03:34:38 UTC
  
linux-drivers-gpu-4.9.258-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
7dd8c0f6af41e90547d59fec7cc21579cc35f37246f47c926a60778215bfcf62 , build time : Tue, 02 Mar 2021 03:34:38 UTC
  
linux-4.9.258-1.ph2.x86_64.rpm | size : 20M , sha256 : 2e4ce0fe6b30dd2a924257987ba5c8c89146420b334e3c9afa6fd260715b9af6 
, build time : Tue, 02 Mar 2021 05:07:33 UTC
  
linux-tools-4.9.258-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
bba2a8af347899ac378b71875863f84d897a5856e8797d579bbf0ca25a178488 , build time : Tue, 02 Mar 2021 03:34:38 UTC
  
linux-secure-lkcm-4.9.258-1.ph2.x86_64.rpm | size : 32K , sha256 : 
057ec1b93e37ec92760a9c3d893c578175a160fcaac684f0e11ea3aa44850881 , build time : Tue, 02 Mar 2021 03:27:40 UTC
  
linux-aws-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
55bf774d13a473fcaf4d2a0f3647e944e8178d858197499324a772c6236ec414 , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-api-headers-4.9.258-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
418425b8b0f41cc52b76640642a3dce5424389847b2d08a9e87188eba31d9698 , build time : Tue, 02 Mar 2021 02:48:45 UTC
  
linux-aws-sound-4.9.258-1.ph2.x86_64.rpm | size : 268K , sha256 : 
285b48474783a657e8f5610a2be92f5575c813b74630741ffcd211310ef3cdee , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-oprofile-4.9.258-1.ph2.x86_64.rpm | size : 40K , sha256 : 
5800d5f24545b430b822922c318c8faafdf7a947d1ca87aa2d78f227de591253 , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-esx-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
fd34ccf0d1efe13ba9ed64a7210c1386ed2e98045cae2096be8a2960e94902e5 , build time : Tue, 02 Mar 2021 03:25:17 UTC
  
linux-aws-4.9.258-1.ph2.x86_64.rpm | size : 17M , sha256 : 
1196c036a6204f573989f2ed11c265632450db33bccca51663583950b152155c , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-esx-4.9.258-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
936179af8cad06c5779adca21b00ba6457d9ef13fb36d94b0701b7d2bdfe0f2a , build time : Tue, 02 Mar 2021 05:07:50 UTC
  
linux-oprofile-4.9.258-1.ph2.x86_64.rpm | size : 52K , sha256 : 
7674b14d2268e6dc47ab06502589a1166f27582a9a55c6829f3d93a7079c8960 , build time : Tue, 02 Mar 2021 03:34:38 UTC
  
linux-secure-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
9ca0849c35e3b2b975880fe4ebf876ee7b21a26d46d3d91fa11c3f8a8965afc5 , build time : Tue, 02 Mar 2021 03:27:40 UTC
  
linux-esx-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
8de5db438928f5a710f5d2da6c509540fb849dcff8f66f2aa93372a666a2e2d2 , build time : Tue, 02 Mar 2021 03:25:17 UTC
  
linux-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2416bd2adc6b8c45c29145bb9a835c242c0d9e6539b63f102b471398dc8225c7 , build time : Tue, 02 Mar 2021 03:34:38 UTC
  
linux-aws-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
1fd0ab05b4031fff9f6a81899962b358e46881cb1a69c67d1a88de7fe9960bc5 , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-secure-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
f904199fb1bb13ae37b1e9776eae9aa087aab3352dce4e1cbd7b3ad1355e7dfa , build time : Tue, 02 Mar 2021 03:27:40 UTC
  
linux-devel-4.9.258-1.ph2.x86_64.rpm | size : 11M , sha256 : 
aa8bca82de916db7f1ba167c706ef75a1d1821c9fe7798792bd5d136061740cb , build time : Tue, 02 Mar 2021 03:34:38 UTC
  
linux-aws-drivers-gpu-4.9.258-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
df9630b04feac0b163e2a0e81b98b5563628f242fb969971e45c81b5ec9ba7eb , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-secure-4.9.258-1.ph2.x86_64.rpm | size : 22M , sha256 : 
afe1a404a42639b196642a711aa408db24a1e320fed17e5ffab86edfccd5883c , build time : Tue, 02 Mar 2021 05:07:21 UTC
  
linux-sound-4.9.258-1.ph2.x86_64.rpm | size : 276K , sha256 : 
010c72cca9b1f313c8f5b84bee2ced7385354e02f31dbb39d53b9df42be14bde , build time : Tue, 02 Mar 2021 03:34:38 UTC
  
linux-drivers-gpu-4.9.258-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
7dd8c0f6af41e90547d59fec7cc21579cc35f37246f47c926a60778215bfcf62 , build time : Tue, 02 Mar 2021 03:34:38 UTC
  
linux-4.9.258-1.ph2.x86_64.rpm | size : 20M , sha256 : 2e4ce0fe6b30dd2a924257987ba5c8c89146420b334e3c9afa6fd260715b9af6 
, build time : Tue, 02 Mar 2021 05:07:33 UTC
  
linux-tools-4.9.258-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
bba2a8af347899ac378b71875863f84d897a5856e8797d579bbf0ca25a178488 , build time : Tue, 02 Mar 2021 03:34:38 UTC
  
linux-secure-lkcm-4.9.258-1.ph2.x86_64.rpm | size : 32K , sha256 : 
057ec1b93e37ec92760a9c3d893c578175a160fcaac684f0e11ea3aa44850881 , build time : Tue, 02 Mar 2021 03:27:40 UTC
  
linux-aws-docs-4.9.258-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
55bf774d13a473fcaf4d2a0f3647e944e8178d858197499324a772c6236ec414 , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-api-headers-4.9.258-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
418425b8b0f41cc52b76640642a3dce5424389847b2d08a9e87188eba31d9698 , build time : Tue, 02 Mar 2021 02:48:45 UTC
  
linux-aws-sound-4.9.258-1.ph2.x86_64.rpm | size : 268K , sha256 : 
285b48474783a657e8f5610a2be92f5575c813b74630741ffcd211310ef3cdee , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
linux-aws-oprofile-4.9.258-1.ph2.x86_64.rpm | size : 40K , sha256 : 
5800d5f24545b430b822922c318c8faafdf7a947d1ca87aa2d78f227de591253 , build time : Tue, 02 Mar 2021 03:33:50 UTC
  
openldap-2.4.57-2.ph2.x86_64.rpm | size : 884K , sha256 : 
aee034be4c0a7552455038c5a3819c5a9221462c631aa4a5d526143a406d68e3 , build time : Tue, 02 Mar 2021 03:08:07 UTC
