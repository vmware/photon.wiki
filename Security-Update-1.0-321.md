



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0321
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-09-11
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'elasticsearch', 'linux-esx', 'kibana', 'postgresql'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2020-25212](https://nvd.nist.gov/vuln/detail/CVE-2020-25212)']
  
linux-esx - ['[CVE-2020-25212](https://nvd.nist.gov/vuln/detail/CVE-2020-25212)']
  
postgresql - ['[CVE-2020-14350](https://nvd.nist.gov/vuln/detail/CVE-2020-14350)', 
'[CVE-2020-14349](https://nvd.nist.gov/vuln/detail/CVE-2020-14349)']

### Moderate
  
linux - ['[CVE-2020-14314](https://nvd.nist.gov/vuln/detail/CVE-2020-14314)', 
'[CVE-2020-15437](https://nvd.nist.gov/vuln/detail/CVE-2020-15437)', 
'[CVE-2020-26088](https://nvd.nist.gov/vuln/detail/CVE-2020-26088)']
  
elasticsearch - ['[CVE-2020-7019](https://nvd.nist.gov/vuln/detail/CVE-2020-7019)']
  
linux-esx - ['[CVE-2020-14314](https://nvd.nist.gov/vuln/detail/CVE-2020-14314)', 
'[CVE-2020-15437](https://nvd.nist.gov/vuln/detail/CVE-2020-15437)', 
'[CVE-2020-26088](https://nvd.nist.gov/vuln/detail/CVE-2020-26088)']
  
kibana - ['[CVE-2020-7016](https://nvd.nist.gov/vuln/detail/CVE-2020-7016)', 
'[CVE-2020-7017](https://nvd.nist.gov/vuln/detail/CVE-2020-7017)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-api-headers-4.4.234-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
d73494a913557a9bf3a9703aa3c3a4057067e037b87a8b1e3ea66b7c3baa889e , build time : Sat, 05 Sep 2020 02:59:44 UTC
  
linux-esx-docs-4.4.234-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
0461a83d3a77ef92b3f55b82edb18c796946c3a1936ed3b38953e1074637ec21 , build time : Sat, 05 Sep 2020 04:03:50 UTC
  
linux-esx-devel-4.4.234-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
a535121adbc5193024bd93d6c9409bd521a177e79c50f28fc065cc12ebc41d62 , build time : Sat, 05 Sep 2020 04:03:50 UTC
  
linux-dev-4.4.234-1.ph1.x86_64.rpm | size : 10M , sha256 : 
6ea24fdc0b04ea8d27e051c0507ab7dd69599908a3efe62bce1d3534188f6e68 , build time : Sat, 05 Sep 2020 04:07:52 UTC
  
linux-tools-4.4.234-1.ph1.x86_64.rpm | size : 832K , sha256 : 
3e3dbdee55d44de503bf3c82f66bb5c336b25f22bc4e7fd5600c073a7a02a24a , build time : Sat, 05 Sep 2020 04:07:52 UTC
  
linux-docs-4.4.234-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
747adf5231661bb727c263e009130dd1076d4c449e827beb6844e728f4d0de36 , build time : Sat, 05 Sep 2020 04:07:52 UTC
  
linux-esx-4.4.234-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
2ffc80a6bb14e09fb11b877e75d771da3e5f5ab41b338841294353f54384a73b , build time : Sat, 05 Sep 2020 05:27:14 UTC
  
linux-oprofile-4.4.234-1.ph1.x86_64.rpm | size : 52K , sha256 : 
d0bbea5a7c049695b26e21c82939039a76013307b391876267275bc93d7703d4 , build time : Sat, 05 Sep 2020 04:07:52 UTC
  
linux-drivers-gpu-4.4.234-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
0873e19e0aaf91c0732ab9cb560b489488bae39e28692d806f644ca348b7fd1e , build time : Sat, 05 Sep 2020 04:07:52 UTC
  
linux-sound-4.4.234-1.ph1.x86_64.rpm | size : 264K , sha256 : 
e775fd8be704b3964d2daa5067ffdbd0653b6ace32e75ba0d18d97fffdd462d9 , build time : Sat, 05 Sep 2020 04:07:52 UTC
  
linux-4.4.234-1.ph1.x86_64.rpm | size : 19M , sha256 : db89dd5d96794834d0127b1220de82ee24a3004b7afeb5a1abb9741fad676c49 
, build time : Sat, 05 Sep 2020 05:27:59 UTC
  
linux-api-headers-4.4.234-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
d73494a913557a9bf3a9703aa3c3a4057067e037b87a8b1e3ea66b7c3baa889e , build time : Sat, 05 Sep 2020 02:59:44 UTC
  
linux-esx-docs-4.4.234-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
0461a83d3a77ef92b3f55b82edb18c796946c3a1936ed3b38953e1074637ec21 , build time : Sat, 05 Sep 2020 04:03:50 UTC
  
linux-esx-devel-4.4.234-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
a535121adbc5193024bd93d6c9409bd521a177e79c50f28fc065cc12ebc41d62 , build time : Sat, 05 Sep 2020 04:03:50 UTC
  
linux-dev-4.4.234-1.ph1.x86_64.rpm | size : 10M , sha256 : 
6ea24fdc0b04ea8d27e051c0507ab7dd69599908a3efe62bce1d3534188f6e68 , build time : Sat, 05 Sep 2020 04:07:52 UTC
  
linux-tools-4.4.234-1.ph1.x86_64.rpm | size : 832K , sha256 : 
3e3dbdee55d44de503bf3c82f66bb5c336b25f22bc4e7fd5600c073a7a02a24a , build time : Sat, 05 Sep 2020 04:07:52 UTC
  
linux-docs-4.4.234-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
747adf5231661bb727c263e009130dd1076d4c449e827beb6844e728f4d0de36 , build time : Sat, 05 Sep 2020 04:07:52 UTC
  
linux-esx-4.4.234-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
2ffc80a6bb14e09fb11b877e75d771da3e5f5ab41b338841294353f54384a73b , build time : Sat, 05 Sep 2020 05:27:14 UTC
  
linux-oprofile-4.4.234-1.ph1.x86_64.rpm | size : 52K , sha256 : 
d0bbea5a7c049695b26e21c82939039a76013307b391876267275bc93d7703d4 , build time : Sat, 05 Sep 2020 04:07:52 UTC
  
linux-drivers-gpu-4.4.234-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
0873e19e0aaf91c0732ab9cb560b489488bae39e28692d806f644ca348b7fd1e , build time : Sat, 05 Sep 2020 04:07:52 UTC
  
linux-sound-4.4.234-1.ph1.x86_64.rpm | size : 264K , sha256 : 
e775fd8be704b3964d2daa5067ffdbd0653b6ace32e75ba0d18d97fffdd462d9 , build time : Sat, 05 Sep 2020 04:07:52 UTC
  
linux-4.4.234-1.ph1.x86_64.rpm | size : 19M , sha256 : db89dd5d96794834d0127b1220de82ee24a3004b7afeb5a1abb9741fad676c49 
, build time : Sat, 05 Sep 2020 05:27:59 UTC
  
elasticsearch-6.8.12-1.ph1.x86_64.rpm | size : 65M , sha256 : 
7a9d877641db3918c4307eeb0ef62a025523bc37be63fc1555b992f5062fa7f6 , build time : Sat, 05 Sep 2020 03:43:58 UTC
  
linux-esx-devel-4.4.234-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
a535121adbc5193024bd93d6c9409bd521a177e79c50f28fc065cc12ebc41d62 , build time : Sat, 05 Sep 2020 04:03:50 UTC
  
linux-esx-docs-4.4.234-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
0461a83d3a77ef92b3f55b82edb18c796946c3a1936ed3b38953e1074637ec21 , build time : Sat, 05 Sep 2020 04:03:50 UTC
  
linux-esx-4.4.234-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
2ffc80a6bb14e09fb11b877e75d771da3e5f5ab41b338841294353f54384a73b , build time : Sat, 05 Sep 2020 05:27:14 UTC
  
linux-esx-devel-4.4.234-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
a535121adbc5193024bd93d6c9409bd521a177e79c50f28fc065cc12ebc41d62 , build time : Sat, 05 Sep 2020 04:03:50 UTC
  
linux-esx-docs-4.4.234-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
0461a83d3a77ef92b3f55b82edb18c796946c3a1936ed3b38953e1074637ec21 , build time : Sat, 05 Sep 2020 04:03:50 UTC
  
linux-esx-4.4.234-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
2ffc80a6bb14e09fb11b877e75d771da3e5f5ab41b338841294353f54384a73b , build time : Sat, 05 Sep 2020 05:27:14 UTC
  
kibana-6.8.12-1.ph1.x86_64.rpm | size : 70M , sha256 : 14e45dd7799fe01a7589192783259572f2c95abf8d35046f4d9d355ae8198f15 
, build time : Sat, 05 Sep 2020 04:32:22 UTC
  
postgresql-libs-9.6.19-1.ph1.x86_64.rpm | size : 1.2M , sha256 : 
40097000ded1bf3f9fb9e2b840a82d1a65737709049e867c973a93689a62d107 , build time : Sat, 05 Sep 2020 03:53:07 UTC
  
postgresql-9.6.19-1.ph1.x86_64.rpm | size : 5.7M , sha256 : 
2233cd0a4bb17fe5ef2cb4efdea233574fc431c61707c2844ac932b427adc8bf , build time : Sat, 05 Sep 2020 03:53:07 UTC
  
postgresql-devel-9.6.19-1.ph1.x86_64.rpm | size : 944K , sha256 : 
33d200a00b9dedbe3cd6b5e562791851f4897da23688402089673dbcbc5061d2 , build time : Sat, 05 Sep 2020 03:53:07 UTC
