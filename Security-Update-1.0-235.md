



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0235
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2019-05-23
  
Affected Release: 1.0

## Details
  
Updates of ['snappy', 'mercurial', 'linux', 'linux-esx', 'keepalived'] packages of Photon OS have been released.
## Affected Packages

### Important
  
snappy - ['[CVE-2018-7577](https://nvd.nist.gov/vuln/detail/CVE-2018-7577)']
  
linux - ['[CVE-2019-11599](https://nvd.nist.gov/vuln/detail/CVE-2019-11599)']
  
linux-esx - ['[CVE-2019-11599](https://nvd.nist.gov/vuln/detail/CVE-2019-11599)']
  
keepalived - ['[CVE-2018-19045](https://nvd.nist.gov/vuln/detail/CVE-2018-19045)']

### Moderate
  
mercurial - ['[CVE-2019-3902](https://nvd.nist.gov/vuln/detail/CVE-2019-3902)']
  
keepalived - ['[CVE-2018-19046](https://nvd.nist.gov/vuln/detail/CVE-2018-19046)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
snappy-debuginfo-1.1.7-1.ph1.x86_64.rpm | size : 16K , sha256 : 
606e6b6d6c7364e55727a353613d2c57c1f24727c9efb41ca1ab50800afb85a7 , build time : Tue, 21 May 2019 01:57:36 UTC
  
snappy-1.1.7-1.ph1.x86_64.rpm | size : 40K , sha256 : 0da1c4703b979b201e162a75f20e92dc2409242af6d28ea0b85c8d8c1ed82cf4 ,
 build time : Tue, 21 May 2019 01:57:36 UTC
  
snappy-devel-1.1.7-1.ph1.x86_64.rpm | size : 20K , sha256 : 
0774a3fc51fa294a8e5c63e7a300e254cb3ef2d57c643883107fc14fa07c81b3 , build time : Tue, 21 May 2019 01:57:36 UTC
  
mercurial-debuginfo-4.5.3-3.ph1.x86_64.rpm | size : 216K , sha256 : 
1af146f60706517358213fb3735e57add8c2f6344c51b5e3db5a49033be70302 , build time : Tue, 21 May 2019 01:56:11 UTC
  
mercurial-4.5.3-3.ph1.x86_64.rpm | size : 4.8M , sha256 : 
6eadf1feffb6941855818688273e7e02ed4585f1c90ed37098117edf58230a83 , build time : Tue, 21 May 2019 01:56:11 UTC
  
linux-tools-4.4.178-2.ph1.x86_64.rpm | size : 828K , sha256 : 
d13cf52869249e8eca6a86b154a66347a554a04fba4733e9bd100777ce878779 , build time : Tue, 21 May 2019 02:12:08 UTC
  
linux-drivers-gpu-4.4.178-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
3f0932f8a09e0b3e116d44e0f294eb67d36eef75590bdef7cdc0de11ba7160fd , build time : Tue, 21 May 2019 02:12:08 UTC
  
linux-dev-4.4.178-2.ph1.x86_64.rpm | size : 10M , sha256 : 
bb55bd8b656bb3828e304d8fca47949863afa800f2b52339ef0c66ed1555d26e , build time : Tue, 21 May 2019 02:12:08 UTC
  
linux-esx-devel-4.4.178-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
976c4da61eb5b680d205c13ee17dccb3405e060d918ecc168860bc3a1eca759e , build time : Tue, 21 May 2019 02:08:20 UTC
  
linux-4.4.178-2.ph1.x86_64.rpm | size : 19M , sha256 : 5a787d6ffeb9124a2dace91ddd36507f0a99c998da12bb09a9d67543f0e396c1 
, build time : Tue, 21 May 2019 02:12:08 UTC
  
linux-oprofile-4.4.178-2.ph1.x86_64.rpm | size : 48K , sha256 : 
87ee60b679d49ce99ec3f505d24eb02d5208f2b47ed88adb53eedfcf4bf38b17 , build time : Tue, 21 May 2019 02:12:08 UTC
  
linux-esx-4.4.178-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
af6182494040958a4b8678991bf480142bde06cd8b8e9d9e3aa774c48b1699a8 , build time : Tue, 21 May 2019 02:08:20 UTC
  
linux-esx-docs-4.4.178-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
d233642826838fa678f787fef51ae2adc895cad8c8b1a862dba4a58ff10456c3 , build time : Tue, 21 May 2019 02:08:20 UTC
  
linux-debuginfo-4.4.178-2.ph1.x86_64.rpm | size : 426M , sha256 : 
e2d663eb20ace181c4981636888014e4ceeed794a6e9e02991adbe79ec8d32ad , build time : Tue, 21 May 2019 02:12:08 UTC
  
linux-sound-4.4.178-2.ph1.x86_64.rpm | size : 260K , sha256 : 
5f45039033f52ee3288f43dc546115241092c4b5cac016f0128f42853227ed9d , build time : Tue, 21 May 2019 02:12:08 UTC
  
linux-docs-4.4.178-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
cd25c37ef4e62b388655457c2b9d851b5d24c1afd0df916721e3cfa8c2c786ae , build time : Tue, 21 May 2019 02:12:08 UTC
  
linux-esx-debuginfo-4.4.178-2.ph1.x86_64.rpm | size : 191M , sha256 : 
1640236a7464c810a72db89a399b295fbb3f7200f891fdb09af5396b4acf86be , build time : Tue, 21 May 2019 02:08:20 UTC
  
linux-esx-4.4.178-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
af6182494040958a4b8678991bf480142bde06cd8b8e9d9e3aa774c48b1699a8 , build time : Tue, 21 May 2019 02:08:20 UTC
  
linux-esx-devel-4.4.178-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
976c4da61eb5b680d205c13ee17dccb3405e060d918ecc168860bc3a1eca759e , build time : Tue, 21 May 2019 02:08:20 UTC
  
linux-esx-docs-4.4.178-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
d233642826838fa678f787fef51ae2adc895cad8c8b1a862dba4a58ff10456c3 , build time : Tue, 21 May 2019 02:08:20 UTC
  
linux-esx-debuginfo-4.4.178-2.ph1.x86_64.rpm | size : 191M , sha256 : 
1640236a7464c810a72db89a399b295fbb3f7200f891fdb09af5396b4acf86be , build time : Tue, 21 May 2019 02:08:20 UTC
  
keepalived-debuginfo-2.0.16-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
fe62c0b5436b6084f1644083701d553bbab8375fd594e73a07634610dea6bbbb , build time : Tue, 21 May 2019 01:58:16 UTC
  
keepalived-2.0.16-1.ph1.x86_64.rpm | size : 424K , sha256 : 
fef6183b66c2f371e874661937ec417c7ebf376b7376548226c279292170c321 , build time : Tue, 21 May 2019 01:58:16 UTC
  
keepalived-debuginfo-2.0.16-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
fe62c0b5436b6084f1644083701d553bbab8375fd594e73a07634610dea6bbbb , build time : Tue, 21 May 2019 01:58:16 UTC
  
keepalived-2.0.16-1.ph1.x86_64.rpm | size : 424K , sha256 : 
fef6183b66c2f371e874661937ec417c7ebf376b7376548226c279292170c321 , build time : Tue, 21 May 2019 01:58:16 UTC
