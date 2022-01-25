



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0332
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-03-24
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'linux-esx', 'linux', 'libtiff'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)', 
'[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', 
'[CVE-2021-28660](https://nvd.nist.gov/vuln/detail/CVE-2021-28660)']
  
linux-secure - ['[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)', 
'[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', 
'[CVE-2021-28660](https://nvd.nist.gov/vuln/detail/CVE-2021-28660)']
  
linux-esx - ['[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)', 
'[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', 
'[CVE-2021-28660](https://nvd.nist.gov/vuln/detail/CVE-2021-28660)']
  
linux - ['[CVE-2021-27364](https://nvd.nist.gov/vuln/detail/CVE-2021-27364)', 
'[CVE-2021-3612](https://nvd.nist.gov/vuln/detail/CVE-2021-3612)', 
'[CVE-2021-27365](https://nvd.nist.gov/vuln/detail/CVE-2021-27365)', 
'[CVE-2021-28972](https://nvd.nist.gov/vuln/detail/CVE-2021-28972)', 
'[CVE-2021-0512](https://nvd.nist.gov/vuln/detail/CVE-2021-0512)', 
'[CVE-2021-28660](https://nvd.nist.gov/vuln/detail/CVE-2021-28660)']
  
libtiff - ['[CVE-2020-35523](https://nvd.nist.gov/vuln/detail/CVE-2020-35523)', 
'[CVE-2020-35524](https://nvd.nist.gov/vuln/detail/CVE-2020-35524)']

### Moderate
  
linux-aws - ['[CVE-2021-28038](https://nvd.nist.gov/vuln/detail/CVE-2021-28038)', 
'[CVE-2021-28964](https://nvd.nist.gov/vuln/detail/CVE-2021-28964)', 
'[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)']
  
linux-secure - ['[CVE-2021-28038](https://nvd.nist.gov/vuln/detail/CVE-2021-28038)', 
'[CVE-2021-28964](https://nvd.nist.gov/vuln/detail/CVE-2021-28964)', 
'[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)']
  
linux-esx - ['[CVE-2021-28038](https://nvd.nist.gov/vuln/detail/CVE-2021-28038)', 
'[CVE-2021-28964](https://nvd.nist.gov/vuln/detail/CVE-2021-28964)', 
'[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)']
  
linux - ['[CVE-2021-28038](https://nvd.nist.gov/vuln/detail/CVE-2021-28038)', 
'[CVE-2021-28971](https://nvd.nist.gov/vuln/detail/CVE-2021-28971)', 
'[CVE-2021-28964](https://nvd.nist.gov/vuln/detail/CVE-2021-28964)', 
'[CVE-2021-29265](https://nvd.nist.gov/vuln/detail/CVE-2021-29265)', 
'[CVE-2021-27363](https://nvd.nist.gov/vuln/detail/CVE-2021-27363)', 
'[CVE-2021-30002](https://nvd.nist.gov/vuln/detail/CVE-2021-30002)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
be1f4b90758af49ea35a6ff2954fcf0ecb72d8ade2cda679354fc7ad509eb2e7 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-4.9.263-1.ph2.x86_64.rpm | size : 17M , sha256 : 
03099c21f41589e8fbb27fcd35f84bedb2e94230e73629bd21b0d0a7d2a91f50 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-drivers-gpu-4.9.263-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
35bfe11874cab63acc8febcda717e46074a6b6b7aa23fbc0fdd4d041da596335 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-oprofile-4.9.263-1.ph2.x86_64.rpm | size : 40K , sha256 : 
3072f325d92cb01f0fd62a55b6a459d42f95cdd6cbe95c640606fe40409b55e8 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a28445ee501a82c83b2a550a25d986164234df48dc08b39a79efe42a4657e4d8 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-sound-4.9.263-1.ph2.x86_64.rpm | size : 268K , sha256 : 
1600800efb8a0d22da0015990714050fe5ed058e02e254e5222f5fe45b0cb170 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
be1f4b90758af49ea35a6ff2954fcf0ecb72d8ade2cda679354fc7ad509eb2e7 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-4.9.263-1.ph2.x86_64.rpm | size : 17M , sha256 : 
03099c21f41589e8fbb27fcd35f84bedb2e94230e73629bd21b0d0a7d2a91f50 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-drivers-gpu-4.9.263-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
35bfe11874cab63acc8febcda717e46074a6b6b7aa23fbc0fdd4d041da596335 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-oprofile-4.9.263-1.ph2.x86_64.rpm | size : 40K , sha256 : 
3072f325d92cb01f0fd62a55b6a459d42f95cdd6cbe95c640606fe40409b55e8 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a28445ee501a82c83b2a550a25d986164234df48dc08b39a79efe42a4657e4d8 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-sound-4.9.263-1.ph2.x86_64.rpm | size : 268K , sha256 : 
1600800efb8a0d22da0015990714050fe5ed058e02e254e5222f5fe45b0cb170 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-secure-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8110973606f845ff737247aa7514fe12708d6b3e40d9ed1bcf3e132f56d4dbbf , build time : Sat, 27 Mar 2021 03:26:11 UTC
  
linux-secure-4.9.263-1.ph2.x86_64.rpm | size : 22M , sha256 : 
d374f59edbb283b7c5ff9b4130e400324cf686f62ad81a221536bdd83f2611bc , build time : Sat, 27 Mar 2021 04:34:37 UTC
  
linux-secure-lkcm-4.9.263-1.ph2.x86_64.rpm | size : 32K , sha256 : 
52b9f324fb1a3407098b8038778ad047ad7f3c0fc1675edb0b11eba0e217b502 , build time : Sat, 27 Mar 2021 03:26:11 UTC
  
linux-secure-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ef63cc3b35778cea354e6ba0d1d5e3cda572a11b416da97e0ccc493a3bbaeee1 , build time : Sat, 27 Mar 2021 03:26:11 UTC
  
linux-secure-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8110973606f845ff737247aa7514fe12708d6b3e40d9ed1bcf3e132f56d4dbbf , build time : Sat, 27 Mar 2021 03:26:11 UTC
  
linux-secure-4.9.263-1.ph2.x86_64.rpm | size : 22M , sha256 : 
d374f59edbb283b7c5ff9b4130e400324cf686f62ad81a221536bdd83f2611bc , build time : Sat, 27 Mar 2021 04:34:37 UTC
  
linux-secure-lkcm-4.9.263-1.ph2.x86_64.rpm | size : 32K , sha256 : 
52b9f324fb1a3407098b8038778ad047ad7f3c0fc1675edb0b11eba0e217b502 , build time : Sat, 27 Mar 2021 03:26:11 UTC
  
linux-secure-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ef63cc3b35778cea354e6ba0d1d5e3cda572a11b416da97e0ccc493a3bbaeee1 , build time : Sat, 27 Mar 2021 03:26:11 UTC
  
linux-esx-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ebe541cb176e01d29da7bef928f2912cbb718c0214a127f5e6d4eed9df21aa38 , build time : Sat, 27 Mar 2021 03:24:38 UTC
  
linux-esx-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7c3a45b28dbaeaa8648286b7a9198741bcb3c31372acc554e41e86a3fbd6168b , build time : Sat, 27 Mar 2021 03:24:38 UTC
  
linux-esx-4.9.263-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
6f48215d9eb5e55466f9016c57a9c16ba6ac5143d3ce14b2b2b71e9b8679f647 , build time : Sat, 27 Mar 2021 04:34:03 UTC
  
linux-esx-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ebe541cb176e01d29da7bef928f2912cbb718c0214a127f5e6d4eed9df21aa38 , build time : Sat, 27 Mar 2021 03:24:38 UTC
  
linux-esx-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7c3a45b28dbaeaa8648286b7a9198741bcb3c31372acc554e41e86a3fbd6168b , build time : Sat, 27 Mar 2021 03:24:38 UTC
  
linux-esx-4.9.263-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
6f48215d9eb5e55466f9016c57a9c16ba6ac5143d3ce14b2b2b71e9b8679f647 , build time : Sat, 27 Mar 2021 04:34:03 UTC
  
linux-secure-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ef63cc3b35778cea354e6ba0d1d5e3cda572a11b416da97e0ccc493a3bbaeee1 , build time : Sat, 27 Mar 2021 03:26:11 UTC
  
linux-tools-4.9.263-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
0c4a0715d5ca2d35622a458ff75747802cbb5a12683b9e1a4a218761030575af , build time : Sat, 27 Mar 2021 03:30:55 UTC
  
linux-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
160c77fb84fa0d330e155da0b16241b414b9d5b70c18527a8414871286f0e3de , build time : Sat, 27 Mar 2021 03:30:55 UTC
  
linux-secure-4.9.263-1.ph2.x86_64.rpm | size : 22M , sha256 : 
d374f59edbb283b7c5ff9b4130e400324cf686f62ad81a221536bdd83f2611bc , build time : Sat, 27 Mar 2021 04:34:37 UTC
  
linux-esx-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ebe541cb176e01d29da7bef928f2912cbb718c0214a127f5e6d4eed9df21aa38 , build time : Sat, 27 Mar 2021 03:24:38 UTC
  
linux-sound-4.9.263-1.ph2.x86_64.rpm | size : 276K , sha256 : 
b8ab61ce37b30971243328f07f470a498a369c1c18f40ae06d88066a15670d88 , build time : Sat, 27 Mar 2021 03:30:55 UTC
  
linux-drivers-gpu-4.9.263-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
6714d4359119b70c54a3c010b299f3a579e44442fc4ea5fdc1abae829cffd0f3 , build time : Sat, 27 Mar 2021 03:30:55 UTC
  
linux-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
77c0694bfc62eb4b4af752d1d854886f18d5bd7bf87e8e5230703a3bf6234ccb , build time : Sat, 27 Mar 2021 03:30:55 UTC
  
linux-secure-lkcm-4.9.263-1.ph2.x86_64.rpm | size : 32K , sha256 : 
52b9f324fb1a3407098b8038778ad047ad7f3c0fc1675edb0b11eba0e217b502 , build time : Sat, 27 Mar 2021 03:26:11 UTC
  
linux-esx-4.9.263-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
6f48215d9eb5e55466f9016c57a9c16ba6ac5143d3ce14b2b2b71e9b8679f647 , build time : Sat, 27 Mar 2021 04:34:03 UTC
  
linux-aws-drivers-gpu-4.9.263-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
35bfe11874cab63acc8febcda717e46074a6b6b7aa23fbc0fdd4d041da596335 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-esx-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7c3a45b28dbaeaa8648286b7a9198741bcb3c31372acc554e41e86a3fbd6168b , build time : Sat, 27 Mar 2021 03:24:38 UTC
  
linux-aws-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a28445ee501a82c83b2a550a25d986164234df48dc08b39a79efe42a4657e4d8 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-sound-4.9.263-1.ph2.x86_64.rpm | size : 268K , sha256 : 
1600800efb8a0d22da0015990714050fe5ed058e02e254e5222f5fe45b0cb170 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
be1f4b90758af49ea35a6ff2954fcf0ecb72d8ade2cda679354fc7ad509eb2e7 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-secure-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8110973606f845ff737247aa7514fe12708d6b3e40d9ed1bcf3e132f56d4dbbf , build time : Sat, 27 Mar 2021 03:26:11 UTC
  
linux-api-headers-4.9.263-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
7c2b4468a14239d028070a3a5a39abe5f0131855c7f5750dcd943df7516c7627 , build time : Sat, 27 Mar 2021 02:48:46 UTC
  
linux-4.9.263-1.ph2.x86_64.rpm | size : 20M , sha256 : 6f9285ad00053454038ca102e70253ed27d564c4d071b6a64d506b6cf4869404 
, build time : Sat, 27 Mar 2021 04:33:48 UTC
  
linux-aws-oprofile-4.9.263-1.ph2.x86_64.rpm | size : 40K , sha256 : 
3072f325d92cb01f0fd62a55b6a459d42f95cdd6cbe95c640606fe40409b55e8 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-oprofile-4.9.263-1.ph2.x86_64.rpm | size : 52K , sha256 : 
6aced1153c9a83adbadc02f863fa912beb49644ca5c2606d815415d98ace0973 , build time : Sat, 27 Mar 2021 03:30:55 UTC
  
linux-aws-4.9.263-1.ph2.x86_64.rpm | size : 17M , sha256 : 
03099c21f41589e8fbb27fcd35f84bedb2e94230e73629bd21b0d0a7d2a91f50 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-secure-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ef63cc3b35778cea354e6ba0d1d5e3cda572a11b416da97e0ccc493a3bbaeee1 , build time : Sat, 27 Mar 2021 03:26:11 UTC
  
linux-tools-4.9.263-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
0c4a0715d5ca2d35622a458ff75747802cbb5a12683b9e1a4a218761030575af , build time : Sat, 27 Mar 2021 03:30:55 UTC
  
linux-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
160c77fb84fa0d330e155da0b16241b414b9d5b70c18527a8414871286f0e3de , build time : Sat, 27 Mar 2021 03:30:55 UTC
  
linux-secure-4.9.263-1.ph2.x86_64.rpm | size : 22M , sha256 : 
d374f59edbb283b7c5ff9b4130e400324cf686f62ad81a221536bdd83f2611bc , build time : Sat, 27 Mar 2021 04:34:37 UTC
  
linux-esx-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ebe541cb176e01d29da7bef928f2912cbb718c0214a127f5e6d4eed9df21aa38 , build time : Sat, 27 Mar 2021 03:24:38 UTC
  
linux-sound-4.9.263-1.ph2.x86_64.rpm | size : 276K , sha256 : 
b8ab61ce37b30971243328f07f470a498a369c1c18f40ae06d88066a15670d88 , build time : Sat, 27 Mar 2021 03:30:55 UTC
  
linux-drivers-gpu-4.9.263-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
6714d4359119b70c54a3c010b299f3a579e44442fc4ea5fdc1abae829cffd0f3 , build time : Sat, 27 Mar 2021 03:30:55 UTC
  
linux-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
77c0694bfc62eb4b4af752d1d854886f18d5bd7bf87e8e5230703a3bf6234ccb , build time : Sat, 27 Mar 2021 03:30:55 UTC
  
linux-secure-lkcm-4.9.263-1.ph2.x86_64.rpm | size : 32K , sha256 : 
52b9f324fb1a3407098b8038778ad047ad7f3c0fc1675edb0b11eba0e217b502 , build time : Sat, 27 Mar 2021 03:26:11 UTC
  
linux-esx-4.9.263-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
6f48215d9eb5e55466f9016c57a9c16ba6ac5143d3ce14b2b2b71e9b8679f647 , build time : Sat, 27 Mar 2021 04:34:03 UTC
  
linux-aws-drivers-gpu-4.9.263-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
35bfe11874cab63acc8febcda717e46074a6b6b7aa23fbc0fdd4d041da596335 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-esx-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7c3a45b28dbaeaa8648286b7a9198741bcb3c31372acc554e41e86a3fbd6168b , build time : Sat, 27 Mar 2021 03:24:38 UTC
  
linux-aws-devel-4.9.263-1.ph2.x86_64.rpm | size : 11M , sha256 : 
a28445ee501a82c83b2a550a25d986164234df48dc08b39a79efe42a4657e4d8 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-sound-4.9.263-1.ph2.x86_64.rpm | size : 268K , sha256 : 
1600800efb8a0d22da0015990714050fe5ed058e02e254e5222f5fe45b0cb170 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-aws-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
be1f4b90758af49ea35a6ff2954fcf0ecb72d8ade2cda679354fc7ad509eb2e7 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-secure-docs-4.9.263-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8110973606f845ff737247aa7514fe12708d6b3e40d9ed1bcf3e132f56d4dbbf , build time : Sat, 27 Mar 2021 03:26:11 UTC
  
linux-api-headers-4.9.263-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
7c2b4468a14239d028070a3a5a39abe5f0131855c7f5750dcd943df7516c7627 , build time : Sat, 27 Mar 2021 02:48:46 UTC
  
linux-4.9.263-1.ph2.x86_64.rpm | size : 20M , sha256 : 6f9285ad00053454038ca102e70253ed27d564c4d071b6a64d506b6cf4869404 
, build time : Sat, 27 Mar 2021 04:33:48 UTC
  
linux-aws-oprofile-4.9.263-1.ph2.x86_64.rpm | size : 40K , sha256 : 
3072f325d92cb01f0fd62a55b6a459d42f95cdd6cbe95c640606fe40409b55e8 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
linux-oprofile-4.9.263-1.ph2.x86_64.rpm | size : 52K , sha256 : 
6aced1153c9a83adbadc02f863fa912beb49644ca5c2606d815415d98ace0973 , build time : Sat, 27 Mar 2021 03:30:55 UTC
  
linux-aws-4.9.263-1.ph2.x86_64.rpm | size : 17M , sha256 : 
03099c21f41589e8fbb27fcd35f84bedb2e94230e73629bd21b0d0a7d2a91f50 , build time : Sat, 27 Mar 2021 03:29:04 UTC
  
libtiff-devel-4.1.0-2.ph2.x86_64.rpm | size : 568K , sha256 : 
8e6816b5d1a15faea6266409edeccbc0121e419aafacc1074c8261dee32adbce , build time : Sat, 27 Mar 2021 03:00:21 UTC
  
libtiff-4.1.0-2.ph2.x86_64.rpm | size : 460K , sha256 : b64434a19be054b730648ee904e58e66b1442ec5bcc94719b8e92d0b03f929a6
 , build time : Sat, 27 Mar 2021 03:00:21 UTC
