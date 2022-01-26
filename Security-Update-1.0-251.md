



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0251
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2019-09-24
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'linux-esx', 'python3'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2016-10906](https://nvd.nist.gov/vuln/detail/CVE-2016-10906)', 
'[CVE-2019-16413](https://nvd.nist.gov/vuln/detail/CVE-2019-16413)', 
'[CVE-2016-10905](https://nvd.nist.gov/vuln/detail/CVE-2016-10905)', 
'[CVE-2019-3900](https://nvd.nist.gov/vuln/detail/CVE-2019-3900)']
  
linux-esx - ['[CVE-2016-10906](https://nvd.nist.gov/vuln/detail/CVE-2016-10906)', 
'[CVE-2019-16413](https://nvd.nist.gov/vuln/detail/CVE-2019-16413)', 
'[CVE-2016-10905](https://nvd.nist.gov/vuln/detail/CVE-2016-10905)', 
'[CVE-2019-3900](https://nvd.nist.gov/vuln/detail/CVE-2019-3900)']
  
python3 - ['[CVE-2019-16056](https://nvd.nist.gov/vuln/detail/CVE-2019-16056)']

### Moderate
  
linux - ['[CVE-2019-15118](https://nvd.nist.gov/vuln/detail/CVE-2019-15118)', 
'[CVE-2019-10638](https://nvd.nist.gov/vuln/detail/CVE-2019-10638)', 
'[CVE-2019-19527](https://nvd.nist.gov/vuln/detail/CVE-2019-19527)', 
'[CVE-2019-15213](https://nvd.nist.gov/vuln/detail/CVE-2019-15213)', 
'[CVE-2019-15902](https://nvd.nist.gov/vuln/detail/CVE-2019-15902)', 
'[CVE-2019-15215](https://nvd.nist.gov/vuln/detail/CVE-2019-15215)', 
'[CVE-2019-15211](https://nvd.nist.gov/vuln/detail/CVE-2019-15211)']
  
linux-esx - ['[CVE-2019-15118](https://nvd.nist.gov/vuln/detail/CVE-2019-15118)', 
'[CVE-2019-10638](https://nvd.nist.gov/vuln/detail/CVE-2019-10638)', 
'[CVE-2019-19527](https://nvd.nist.gov/vuln/detail/CVE-2019-19527)', 
'[CVE-2019-15213](https://nvd.nist.gov/vuln/detail/CVE-2019-15213)', 
'[CVE-2019-15902](https://nvd.nist.gov/vuln/detail/CVE-2019-15902)', 
'[CVE-2019-15215](https://nvd.nist.gov/vuln/detail/CVE-2019-15215)', 
'[CVE-2019-15211](https://nvd.nist.gov/vuln/detail/CVE-2019-15211)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-api-headers-4.4.191-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
0ce2a660bdaca78f27f9041a8b5bcaad8b32224ad9fee6df4c4cadd8e83fdd5b , build time : Sat, 21 Sep 2019 03:59:33 UTC
  
linux-dev-4.4.191-1.ph1.x86_64.rpm | size : 10M , sha256 : 
aa4f87238b4f2797b3760ebbdd3701a51610737d9b5289203138dd4a6962b74c , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-drivers-gpu-4.4.191-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
6b00eca09ebdb3d9a69a29b834e439ae1a58fd717f1824be9e9ce76a3e17f546 , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-esx-devel-4.4.191-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
f85fedc90bbd33a5169bfec16b4af76cba7cf92357add0f09f2028d529f8dd65 , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-4.4.191-1.ph1.x86_64.rpm | size : 19M , sha256 : 1b14bc5c3e3fc0b5def821c71398f515545f06381d35284cbceeafc257533d8d 
, build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-esx-4.4.191-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
5be118dc39d44bb03bcb896c6c770bee07fb880175f18cad1314e6a85c2e7d8e , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-tools-4.4.191-1.ph1.x86_64.rpm | size : 832K , sha256 : 
d59ead49b14e7d553285b3b3464ffd7b4af1a85f63843e9dbe447f0ba3ef2b45 , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-oprofile-4.4.191-1.ph1.x86_64.rpm | size : 48K , sha256 : 
66aae72ab42436ffa22686d90b7c9c5d44950ad981be689330e8a1e449c213ff , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-debuginfo-4.4.191-1.ph1.x86_64.rpm | size : 427M , sha256 : 
ffcea726413911072823ba4ba5a67b19ffbc91b5c3498c2b17fa12723a1da31f , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-esx-debuginfo-4.4.191-1.ph1.x86_64.rpm | size : 192M , sha256 : 
14a4ec31c4450c39c4ab1c2b49d8e634d7c534e7a9cfe993761106bf9886533b , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-esx-docs-4.4.191-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
2852b713d5b35bc8764a18c2d4740797878415928960e3ef4718d1ca02bb25c5 , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-sound-4.4.191-1.ph1.x86_64.rpm | size : 264K , sha256 : 
9f7a5a034a87cd27d860afbf9d32d4f37e5fea40a63ff1be4b8037fda6a21465 , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-docs-4.4.191-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
5f3a7e2f64d7343bdd0481455f03ccfe1668d68e6aa9af389d42761da244c0c6 , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-api-headers-4.4.191-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
0ce2a660bdaca78f27f9041a8b5bcaad8b32224ad9fee6df4c4cadd8e83fdd5b , build time : Sat, 21 Sep 2019 03:59:33 UTC
  
linux-dev-4.4.191-1.ph1.x86_64.rpm | size : 10M , sha256 : 
aa4f87238b4f2797b3760ebbdd3701a51610737d9b5289203138dd4a6962b74c , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-drivers-gpu-4.4.191-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
6b00eca09ebdb3d9a69a29b834e439ae1a58fd717f1824be9e9ce76a3e17f546 , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-esx-devel-4.4.191-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
f85fedc90bbd33a5169bfec16b4af76cba7cf92357add0f09f2028d529f8dd65 , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-4.4.191-1.ph1.x86_64.rpm | size : 19M , sha256 : 1b14bc5c3e3fc0b5def821c71398f515545f06381d35284cbceeafc257533d8d 
, build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-esx-4.4.191-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
5be118dc39d44bb03bcb896c6c770bee07fb880175f18cad1314e6a85c2e7d8e , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-tools-4.4.191-1.ph1.x86_64.rpm | size : 832K , sha256 : 
d59ead49b14e7d553285b3b3464ffd7b4af1a85f63843e9dbe447f0ba3ef2b45 , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-oprofile-4.4.191-1.ph1.x86_64.rpm | size : 48K , sha256 : 
66aae72ab42436ffa22686d90b7c9c5d44950ad981be689330e8a1e449c213ff , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-debuginfo-4.4.191-1.ph1.x86_64.rpm | size : 427M , sha256 : 
ffcea726413911072823ba4ba5a67b19ffbc91b5c3498c2b17fa12723a1da31f , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-esx-debuginfo-4.4.191-1.ph1.x86_64.rpm | size : 192M , sha256 : 
14a4ec31c4450c39c4ab1c2b49d8e634d7c534e7a9cfe993761106bf9886533b , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-esx-docs-4.4.191-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
2852b713d5b35bc8764a18c2d4740797878415928960e3ef4718d1ca02bb25c5 , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-sound-4.4.191-1.ph1.x86_64.rpm | size : 264K , sha256 : 
9f7a5a034a87cd27d860afbf9d32d4f37e5fea40a63ff1be4b8037fda6a21465 , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-docs-4.4.191-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
5f3a7e2f64d7343bdd0481455f03ccfe1668d68e6aa9af389d42761da244c0c6 , build time : Sat, 21 Sep 2019 04:46:04 UTC
  
linux-esx-debuginfo-4.4.191-1.ph1.x86_64.rpm | size : 192M , sha256 : 
14a4ec31c4450c39c4ab1c2b49d8e634d7c534e7a9cfe993761106bf9886533b , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-esx-docs-4.4.191-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
2852b713d5b35bc8764a18c2d4740797878415928960e3ef4718d1ca02bb25c5 , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-esx-devel-4.4.191-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
f85fedc90bbd33a5169bfec16b4af76cba7cf92357add0f09f2028d529f8dd65 , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-esx-4.4.191-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
5be118dc39d44bb03bcb896c6c770bee07fb880175f18cad1314e6a85c2e7d8e , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-esx-debuginfo-4.4.191-1.ph1.x86_64.rpm | size : 192M , sha256 : 
14a4ec31c4450c39c4ab1c2b49d8e634d7c534e7a9cfe993761106bf9886533b , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-esx-docs-4.4.191-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
2852b713d5b35bc8764a18c2d4740797878415928960e3ef4718d1ca02bb25c5 , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-esx-devel-4.4.191-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
f85fedc90bbd33a5169bfec16b4af76cba7cf92357add0f09f2028d529f8dd65 , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
linux-esx-4.4.191-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
5be118dc39d44bb03bcb896c6c770bee07fb880175f18cad1314e6a85c2e7d8e , build time : Sat, 21 Sep 2019 04:20:08 UTC
  
python3-3.5.6-10.ph1.x86_64.rpm | size : 1.1M , sha256 : 
4febf5bf4c3d4deb1a56e684a9ed185db5c6d13869b7f70793a967c73b95ae07 , build time : Sat, 21 Sep 2019 04:02:52 UTC
  
python3-tools-3.5.6-10.ph1.x86_64.rpm | size : 168K , sha256 : 
d27ed526fa05fa394b2c7a8fbf0a6e702342c36c0ebc067bf8faf86360f0154c , build time : Sat, 21 Sep 2019 04:02:52 UTC
  
python3-libs-3.5.6-10.ph1.x86_64.rpm | size : 8.8M , sha256 : 
a14dc0148cf7b667834072b430672a7838c93f50ed9ec796f0e33e8e8a29af1a , build time : Sat, 21 Sep 2019 04:02:52 UTC
  
python3-debuginfo-3.5.6-10.ph1.x86_64.rpm | size : 7.2M , sha256 : 
25f3a78a186ef67546bab5874f9d7c27b78c6b133f0b1f1acec0b263db05c200 , build time : Sat, 21 Sep 2019 04:02:52 UTC
  
python3-devel-3.5.6-10.ph1.x86_64.rpm | size : 156K , sha256 : 
4c36bae138f3dc758d1bea0b43a47eee4f941d20120ae6010e4e60d7b8a675f1 , build time : Sat, 21 Sep 2019 04:02:52 UTC
