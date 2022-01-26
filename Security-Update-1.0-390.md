



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0390
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2021-05-24
  
Affected Release: 1.0

## Details
  
Updates of ['cifs-utils', 'linux', 'unbound', 'mysql'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
unbound - ['[CVE-2019-25035](https://nvd.nist.gov/vuln/detail/CVE-2019-25035)', 
'[CVE-2019-25034](https://nvd.nist.gov/vuln/detail/CVE-2019-25034)', 
'[CVE-2019-25042](https://nvd.nist.gov/vuln/detail/CVE-2019-25042)']

### Important
  
linux - ['[CVE-2020-25671](https://nvd.nist.gov/vuln/detail/CVE-2020-25671)', 
'[CVE-2020-25670](https://nvd.nist.gov/vuln/detail/CVE-2020-25670)', 
'[CVE-2021-22555](https://nvd.nist.gov/vuln/detail/CVE-2021-22555)']
  
unbound - ['[CVE-2019-25036](https://nvd.nist.gov/vuln/detail/CVE-2019-25036)', 
'[CVE-2019-25037](https://nvd.nist.gov/vuln/detail/CVE-2019-25037)']

### Moderate
  
cifs-utils - ['[CVE-2021-20208](https://nvd.nist.gov/vuln/detail/CVE-2021-20208)']
  
linux - ['[CVE-2021-33034](https://nvd.nist.gov/vuln/detail/CVE-2021-33034)', 
'[CVE-2021-31916](https://nvd.nist.gov/vuln/detail/CVE-2021-31916)']
  
unbound - ['[CVE-2019-25031](https://nvd.nist.gov/vuln/detail/CVE-2019-25031)']
  
mysql - ['[CVE-2021-2162](https://nvd.nist.gov/vuln/detail/CVE-2021-2162)', 
'[CVE-2021-2179](https://nvd.nist.gov/vuln/detail/CVE-2021-2179)', 
'[CVE-2021-2194](https://nvd.nist.gov/vuln/detail/CVE-2021-2194)', 
'[CVE-2021-2169](https://nvd.nist.gov/vuln/detail/CVE-2021-2169)', 
'[CVE-2021-2180](https://nvd.nist.gov/vuln/detail/CVE-2021-2180)', 
'[CVE-2021-2307](https://nvd.nist.gov/vuln/detail/CVE-2021-2307)', 
'[CVE-2021-2146](https://nvd.nist.gov/vuln/detail/CVE-2021-2146)', 
'[CVE-2021-2166](https://nvd.nist.gov/vuln/detail/CVE-2021-2166)', 
'[CVE-2021-2226](https://nvd.nist.gov/vuln/detail/CVE-2021-2226)', 
'[CVE-2021-2171](https://nvd.nist.gov/vuln/detail/CVE-2021-2171)', 
'[CVE-2021-2154](https://nvd.nist.gov/vuln/detail/CVE-2021-2154)', 
'[CVE-2021-2174](https://nvd.nist.gov/vuln/detail/CVE-2021-2174)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
cifs-utils-6.4-4.ph1.x86_64.rpm | size : 40K , sha256 : d9b91c9fae2aa3df60d50b01ca807143293f99eacd4d46a2d53773d835c5c4cf
 , build time : Mon, 24 May 2021 16:30:59 UTC
  
cifs-utils-devel-6.4-4.ph1.x86_64.rpm | size : 12K , sha256 : 
2a9cc798ff00d890f31007876a45679e185926449386630cc33f4cc5a20ef295 , build time : Mon, 24 May 2021 16:30:59 UTC
  
linux-api-headers-4.4.269-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
df187c3668d7ea6a69367bd49f00275c41d128f7ab970234f8c8553b2a7d4e9a , build time : Mon, 24 May 2021 16:29:03 UTC
  
linux-drivers-gpu-4.4.269-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
f9e7d6324a3ed5059f29d126b915755bf9b5337d472e33f7b3ae3c6f41feb075 , build time : Mon, 24 May 2021 16:53:54 UTC
  
linux-docs-4.4.269-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
439039463c625792d6ea4e43e54bf8d260d6f388d59cbef2b98d7777c61f38f1 , build time : Mon, 24 May 2021 16:53:54 UTC
  
linux-dev-4.4.269-1.ph1.x86_64.rpm | size : 10M , sha256 : 
825060a4384c4778e90035f3352d514c66c370f53ce31a89ab17431ad112d9e1 , build time : Mon, 24 May 2021 16:53:54 UTC
  
linux-esx-4.4.269-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
965f735ab93f8ebc7ab9bf5f731ae72c74d42b35261052c5fa7f6f465ca3758d , build time : Mon, 24 May 2021 17:37:34 UTC
  
linux-esx-devel-4.4.269-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
faac5e1e1bc9910dc6dc3847b621c877a7da2704bdcfb59bababcb330e8702ca , build time : Mon, 24 May 2021 16:49:05 UTC
  
linux-oprofile-4.4.269-1.ph1.x86_64.rpm | size : 52K , sha256 : 
1aa2454cffb97082bda24ad8974af7799c64ab997c0d2c8346fa98af629d27e8 , build time : Mon, 24 May 2021 16:53:54 UTC
  
linux-sound-4.4.269-1.ph1.x86_64.rpm | size : 268K , sha256 : 
1831cb162011064d86f7cf21b029b0e844b32744bac163cee4f43ddb460293dc , build time : Mon, 24 May 2021 16:53:54 UTC
  
linux-esx-docs-4.4.269-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
99a3c1053a2702e99e3e9478c1b07366b8e7851acde429bd443f9bb9772b8298 , build time : Mon, 24 May 2021 16:49:05 UTC
  
linux-tools-4.4.269-1.ph1.x86_64.rpm | size : 836K , sha256 : 
ba00acd390124dc5d300f7968263cef1ef3852baa3aaa0429e316c0291b64fcf , build time : Mon, 24 May 2021 16:53:54 UTC
  
linux-4.4.269-1.ph1.x86_64.rpm | size : 19M , sha256 : 04ff67e70d48b8f7d4f041d58463e7c2a0ebc2a8d25378c625262a10ccda7a0d 
, build time : Mon, 24 May 2021 17:37:29 UTC
  
linux-api-headers-4.4.269-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
df187c3668d7ea6a69367bd49f00275c41d128f7ab970234f8c8553b2a7d4e9a , build time : Mon, 24 May 2021 16:29:03 UTC
  
linux-drivers-gpu-4.4.269-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
f9e7d6324a3ed5059f29d126b915755bf9b5337d472e33f7b3ae3c6f41feb075 , build time : Mon, 24 May 2021 16:53:54 UTC
  
linux-docs-4.4.269-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
439039463c625792d6ea4e43e54bf8d260d6f388d59cbef2b98d7777c61f38f1 , build time : Mon, 24 May 2021 16:53:54 UTC
  
linux-dev-4.4.269-1.ph1.x86_64.rpm | size : 10M , sha256 : 
825060a4384c4778e90035f3352d514c66c370f53ce31a89ab17431ad112d9e1 , build time : Mon, 24 May 2021 16:53:54 UTC
  
linux-esx-4.4.269-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
965f735ab93f8ebc7ab9bf5f731ae72c74d42b35261052c5fa7f6f465ca3758d , build time : Mon, 24 May 2021 17:37:34 UTC
  
linux-esx-devel-4.4.269-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
faac5e1e1bc9910dc6dc3847b621c877a7da2704bdcfb59bababcb330e8702ca , build time : Mon, 24 May 2021 16:49:05 UTC
  
linux-oprofile-4.4.269-1.ph1.x86_64.rpm | size : 52K , sha256 : 
1aa2454cffb97082bda24ad8974af7799c64ab997c0d2c8346fa98af629d27e8 , build time : Mon, 24 May 2021 16:53:54 UTC
  
linux-sound-4.4.269-1.ph1.x86_64.rpm | size : 268K , sha256 : 
1831cb162011064d86f7cf21b029b0e844b32744bac163cee4f43ddb460293dc , build time : Mon, 24 May 2021 16:53:54 UTC
  
linux-esx-docs-4.4.269-1.ph1.x86_64.rpm | size : 6.7M , sha256 : 
99a3c1053a2702e99e3e9478c1b07366b8e7851acde429bd443f9bb9772b8298 , build time : Mon, 24 May 2021 16:49:05 UTC
  
linux-tools-4.4.269-1.ph1.x86_64.rpm | size : 836K , sha256 : 
ba00acd390124dc5d300f7968263cef1ef3852baa3aaa0429e316c0291b64fcf , build time : Mon, 24 May 2021 16:53:54 UTC
  
linux-4.4.269-1.ph1.x86_64.rpm | size : 19M , sha256 : 04ff67e70d48b8f7d4f041d58463e7c2a0ebc2a8d25378c625262a10ccda7a0d 
, build time : Mon, 24 May 2021 17:37:29 UTC
  
unbound-docs-1.6.8-4.ph1.x86_64.rpm | size : 56K , sha256 : 
517c221fbe248046e8bd05751c2ed0b450bb33072fb3fc6241fe159e596fd579 , build time : Mon, 24 May 2021 16:37:11 UTC
  
unbound-devel-1.6.8-4.ph1.x86_64.rpm | size : 16K , sha256 : 
4f71fa2e438cbbfa9a7c96db00c9148119be90a5d1e596c1baccad24b36e5a00 , build time : Mon, 24 May 2021 16:37:11 UTC
  
unbound-1.6.8-4.ph1.x86_64.rpm | size : 1.1M , sha256 : 7f0a74d8b5bcfc58d8a20375945b4ec0076c48643a5433dcb246720b9f2cb3f4
 , build time : Mon, 24 May 2021 16:37:11 UTC
  
unbound-docs-1.6.8-4.ph1.x86_64.rpm | size : 56K , sha256 : 
517c221fbe248046e8bd05751c2ed0b450bb33072fb3fc6241fe159e596fd579 , build time : Mon, 24 May 2021 16:37:11 UTC
  
unbound-devel-1.6.8-4.ph1.x86_64.rpm | size : 16K , sha256 : 
4f71fa2e438cbbfa9a7c96db00c9148119be90a5d1e596c1baccad24b36e5a00 , build time : Mon, 24 May 2021 16:37:11 UTC
  
unbound-1.6.8-4.ph1.x86_64.rpm | size : 1.1M , sha256 : 7f0a74d8b5bcfc58d8a20375945b4ec0076c48643a5433dcb246720b9f2cb3f4
 , build time : Mon, 24 May 2021 16:37:11 UTC
  
unbound-docs-1.6.8-4.ph1.x86_64.rpm | size : 56K , sha256 : 
517c221fbe248046e8bd05751c2ed0b450bb33072fb3fc6241fe159e596fd579 , build time : Mon, 24 May 2021 16:37:11 UTC
  
unbound-devel-1.6.8-4.ph1.x86_64.rpm | size : 16K , sha256 : 
4f71fa2e438cbbfa9a7c96db00c9148119be90a5d1e596c1baccad24b36e5a00 , build time : Mon, 24 May 2021 16:37:11 UTC
  
unbound-1.6.8-4.ph1.x86_64.rpm | size : 1.1M , sha256 : 7f0a74d8b5bcfc58d8a20375945b4ec0076c48643a5433dcb246720b9f2cb3f4
 , build time : Mon, 24 May 2021 16:37:11 UTC
  
mysql-devel-5.7.34-1.ph1.x86_64.rpm | size : 1.7M , sha256 : 
05f53c666d7cead90c11936f195387dbbc27a0319a6c28798b1b7dc607753a9e , build time : Mon, 24 May 2021 16:48:06 UTC
  
mysql-5.7.34-1.ph1.x86_64.rpm | size : 47M , sha256 : 55e17ab533ba19dbc84fc643fa7f4fea402e9d3365ebd0f97159fb8d05233ffa ,
 build time : Mon, 24 May 2021 16:48:06 UTC
