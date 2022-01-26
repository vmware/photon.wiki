



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0236
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2019-05-30
  
Affected Release: 1.0

## Details
  
Updates of ['python3', 'linux', 'tar', 'linux-esx', 'python2', 'polkit', 'libsoup'] packages of Photon OS have been 
released.
## Affected Packages

### Critical
  
linux - ['[CVE-2019-18805](https://nvd.nist.gov/vuln/detail/CVE-2019-18805)']
  
linux-esx - ['[CVE-2019-18805](https://nvd.nist.gov/vuln/detail/CVE-2019-18805)']

### Important
  
python3 - ['[CVE-2019-5010](https://nvd.nist.gov/vuln/detail/CVE-2019-5010)']
  
linux - ['[CVE-2018-20836](https://nvd.nist.gov/vuln/detail/CVE-2018-20836)', 
'[CVE-2019-11810](https://nvd.nist.gov/vuln/detail/CVE-2019-11810)', 
'[CVE-2019-11815](https://nvd.nist.gov/vuln/detail/CVE-2019-11815)']
  
linux-esx - ['[CVE-2018-20836](https://nvd.nist.gov/vuln/detail/CVE-2018-20836)', 
'[CVE-2019-11810](https://nvd.nist.gov/vuln/detail/CVE-2019-11810)', 
'[CVE-2019-11815](https://nvd.nist.gov/vuln/detail/CVE-2019-11815)']

### Moderate
  
linux - ['[CVE-2019-15214](https://nvd.nist.gov/vuln/detail/CVE-2019-15214)', 
'[CVE-2018-12126](https://nvd.nist.gov/vuln/detail/CVE-2018-12126)', 
'[CVE-2019-3882](https://nvd.nist.gov/vuln/detail/CVE-2019-3882)', 
'[CVE-2019-11091](https://nvd.nist.gov/vuln/detail/CVE-2019-11091)', 
'[CVE-2019-20054](https://nvd.nist.gov/vuln/detail/CVE-2019-20054)', 
'[CVE-2017-18551](https://nvd.nist.gov/vuln/detail/CVE-2017-18551)', 
'[CVE-2018-3646](https://nvd.nist.gov/vuln/detail/CVE-2018-3646)', 
'[CVE-2018-12127](https://nvd.nist.gov/vuln/detail/CVE-2018-12127)', 
'[CVE-2019-11190](https://nvd.nist.gov/vuln/detail/CVE-2019-11190)', 
'[CVE-2018-12130](https://nvd.nist.gov/vuln/detail/CVE-2018-12130)', 
'[CVE-2019-15216](https://nvd.nist.gov/vuln/detail/CVE-2019-15216)']
  
tar - ['[CVE-2018-20482](https://nvd.nist.gov/vuln/detail/CVE-2018-20482)']
  
linux-esx - ['[CVE-2019-15214](https://nvd.nist.gov/vuln/detail/CVE-2019-15214)', 
'[CVE-2018-12126](https://nvd.nist.gov/vuln/detail/CVE-2018-12126)', 
'[CVE-2019-3882](https://nvd.nist.gov/vuln/detail/CVE-2019-3882)', 
'[CVE-2019-11091](https://nvd.nist.gov/vuln/detail/CVE-2019-11091)', 
'[CVE-2019-20054](https://nvd.nist.gov/vuln/detail/CVE-2019-20054)', 
'[CVE-2017-18551](https://nvd.nist.gov/vuln/detail/CVE-2017-18551)', 
'[CVE-2018-3646](https://nvd.nist.gov/vuln/detail/CVE-2018-3646)', 
'[CVE-2018-12127](https://nvd.nist.gov/vuln/detail/CVE-2018-12127)', 
'[CVE-2019-11190](https://nvd.nist.gov/vuln/detail/CVE-2019-11190)', 
'[CVE-2018-12130](https://nvd.nist.gov/vuln/detail/CVE-2018-12130)', 
'[CVE-2019-15216](https://nvd.nist.gov/vuln/detail/CVE-2019-15216)']
  
python2 - ['[CVE-2019-9947](https://nvd.nist.gov/vuln/detail/CVE-2019-9947)']
  
polkit - ['[CVE-2019-6133](https://nvd.nist.gov/vuln/detail/CVE-2019-6133)']
  
libsoup - ['[CVE-2018-11713](https://nvd.nist.gov/vuln/detail/CVE-2018-11713)']

### Low
  
linux - ['[CVE-2019-11884](https://nvd.nist.gov/vuln/detail/CVE-2019-11884)']
  
linux-esx - ['[CVE-2019-11884](https://nvd.nist.gov/vuln/detail/CVE-2019-11884)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
python3-3.5.6-5.ph1.x86_64.rpm | size : 1.1M , sha256 : dd68336df2cb79abada5f495c277b9308bcc5b0094e078268c8c53aeaf1985a8
 , build time : Wed, 29 May 2019 02:01:09 UTC
  
python3-devel-3.5.6-5.ph1.x86_64.rpm | size : 156K , sha256 : 
b18887a90600464ed42d1df775e289f51863f8b2a0c39983c4abe5fcd798ccc6 , build time : Wed, 29 May 2019 02:01:09 UTC
  
python3-debuginfo-3.5.6-5.ph1.x86_64.rpm | size : 7.2M , sha256 : 
21384176ccef992061e6105c2905ba10f949b212b90e415d24f19b188a3233ed , build time : Wed, 29 May 2019 02:01:09 UTC
  
python3-tools-3.5.6-5.ph1.x86_64.rpm | size : 168K , sha256 : 
cff455c9e2ea970fda9488acfca9309577f9525395cd87d105fa7840a07b8fa5 , build time : Wed, 29 May 2019 02:01:09 UTC
  
python3-libs-3.5.6-5.ph1.x86_64.rpm | size : 9.8M , sha256 : 
86633c760bb5dc1aa9f60d85da39d272c7495d83ae0a302ca0a3efb5f05426a6 , build time : Wed, 29 May 2019 02:01:09 UTC
  
linux-esx-4.4.180-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
db1fd7ae9a1f18096975d68a2ab34443d78dc098d13226f221157e130973a6d1 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-4.4.180-2.ph1.x86_64.rpm | size : 19M , sha256 : 3e178a77d7075919743da541fb3242d28cf0725c92b7c6cf69a2cad01fa6860b 
, build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-esx-devel-4.4.180-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
96557906432a676e8026a76e7593a6fd2ec34384cf79e2d57ab84dfbcf7ae652 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-debuginfo-4.4.180-2.ph1.x86_64.rpm | size : 191M , sha256 : 
2221188348873b680d64bad0cf4e6f5050b97d371429778b56d8170fd27713d3 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-debuginfo-4.4.180-2.ph1.x86_64.rpm | size : 427M , sha256 : 
484ec5102556cbba99ff98e72e988c3604f7c441e72068adf41a9f7261bf8ef6 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-sound-4.4.180-2.ph1.x86_64.rpm | size : 260K , sha256 : 
88c01a8ceb05856276d829cde98bbce14b9cbab86e5b117a13e6a2ca0e7281ff , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-drivers-gpu-4.4.180-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
94eb0739cb73013c56356e3e22b0da80bea12118120fe285fd110a373fb02a1e , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-esx-docs-4.4.180-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
97ce21e49d8ada9775252875919197630394e8fd7da4514181fb8e773fd8d481 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-docs-4.4.180-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6d785b373fd5d04daa545387fafeb17ec17c73bec86fd8ddc211e83eb248e401 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-dev-4.4.180-2.ph1.x86_64.rpm | size : 10M , sha256 : 
622103d9209f30ae03e01bc02b4c2328c20b98f792460ce42f8c50c341f9fc3c , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-tools-4.4.180-2.ph1.x86_64.rpm | size : 828K , sha256 : 
0db4d0c6f86209fd51d32a440d0741b3aaabfadf5ba56824cd72b0a297c8f668 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-oprofile-4.4.180-2.ph1.x86_64.rpm | size : 48K , sha256 : 
51e21972b44ef7515df29b0466ed816ffbeb9506c4e68f0fb6e23be661784f06 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-esx-4.4.180-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
db1fd7ae9a1f18096975d68a2ab34443d78dc098d13226f221157e130973a6d1 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-4.4.180-2.ph1.x86_64.rpm | size : 19M , sha256 : 3e178a77d7075919743da541fb3242d28cf0725c92b7c6cf69a2cad01fa6860b 
, build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-esx-devel-4.4.180-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
96557906432a676e8026a76e7593a6fd2ec34384cf79e2d57ab84dfbcf7ae652 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-debuginfo-4.4.180-2.ph1.x86_64.rpm | size : 191M , sha256 : 
2221188348873b680d64bad0cf4e6f5050b97d371429778b56d8170fd27713d3 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-debuginfo-4.4.180-2.ph1.x86_64.rpm | size : 427M , sha256 : 
484ec5102556cbba99ff98e72e988c3604f7c441e72068adf41a9f7261bf8ef6 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-sound-4.4.180-2.ph1.x86_64.rpm | size : 260K , sha256 : 
88c01a8ceb05856276d829cde98bbce14b9cbab86e5b117a13e6a2ca0e7281ff , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-drivers-gpu-4.4.180-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
94eb0739cb73013c56356e3e22b0da80bea12118120fe285fd110a373fb02a1e , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-esx-docs-4.4.180-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
97ce21e49d8ada9775252875919197630394e8fd7da4514181fb8e773fd8d481 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-docs-4.4.180-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6d785b373fd5d04daa545387fafeb17ec17c73bec86fd8ddc211e83eb248e401 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-dev-4.4.180-2.ph1.x86_64.rpm | size : 10M , sha256 : 
622103d9209f30ae03e01bc02b4c2328c20b98f792460ce42f8c50c341f9fc3c , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-tools-4.4.180-2.ph1.x86_64.rpm | size : 828K , sha256 : 
0db4d0c6f86209fd51d32a440d0741b3aaabfadf5ba56824cd72b0a297c8f668 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-oprofile-4.4.180-2.ph1.x86_64.rpm | size : 48K , sha256 : 
51e21972b44ef7515df29b0466ed816ffbeb9506c4e68f0fb6e23be661784f06 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-esx-4.4.180-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
db1fd7ae9a1f18096975d68a2ab34443d78dc098d13226f221157e130973a6d1 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-4.4.180-2.ph1.x86_64.rpm | size : 19M , sha256 : 3e178a77d7075919743da541fb3242d28cf0725c92b7c6cf69a2cad01fa6860b 
, build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-esx-devel-4.4.180-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
96557906432a676e8026a76e7593a6fd2ec34384cf79e2d57ab84dfbcf7ae652 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-debuginfo-4.4.180-2.ph1.x86_64.rpm | size : 191M , sha256 : 
2221188348873b680d64bad0cf4e6f5050b97d371429778b56d8170fd27713d3 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-debuginfo-4.4.180-2.ph1.x86_64.rpm | size : 427M , sha256 : 
484ec5102556cbba99ff98e72e988c3604f7c441e72068adf41a9f7261bf8ef6 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-sound-4.4.180-2.ph1.x86_64.rpm | size : 260K , sha256 : 
88c01a8ceb05856276d829cde98bbce14b9cbab86e5b117a13e6a2ca0e7281ff , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-drivers-gpu-4.4.180-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
94eb0739cb73013c56356e3e22b0da80bea12118120fe285fd110a373fb02a1e , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-esx-docs-4.4.180-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
97ce21e49d8ada9775252875919197630394e8fd7da4514181fb8e773fd8d481 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-docs-4.4.180-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6d785b373fd5d04daa545387fafeb17ec17c73bec86fd8ddc211e83eb248e401 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-dev-4.4.180-2.ph1.x86_64.rpm | size : 10M , sha256 : 
622103d9209f30ae03e01bc02b4c2328c20b98f792460ce42f8c50c341f9fc3c , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-tools-4.4.180-2.ph1.x86_64.rpm | size : 828K , sha256 : 
0db4d0c6f86209fd51d32a440d0741b3aaabfadf5ba56824cd72b0a297c8f668 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-oprofile-4.4.180-2.ph1.x86_64.rpm | size : 48K , sha256 : 
51e21972b44ef7515df29b0466ed816ffbeb9506c4e68f0fb6e23be661784f06 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-esx-4.4.180-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
db1fd7ae9a1f18096975d68a2ab34443d78dc098d13226f221157e130973a6d1 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-4.4.180-2.ph1.x86_64.rpm | size : 19M , sha256 : 3e178a77d7075919743da541fb3242d28cf0725c92b7c6cf69a2cad01fa6860b 
, build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-esx-devel-4.4.180-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
96557906432a676e8026a76e7593a6fd2ec34384cf79e2d57ab84dfbcf7ae652 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-debuginfo-4.4.180-2.ph1.x86_64.rpm | size : 191M , sha256 : 
2221188348873b680d64bad0cf4e6f5050b97d371429778b56d8170fd27713d3 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-debuginfo-4.4.180-2.ph1.x86_64.rpm | size : 427M , sha256 : 
484ec5102556cbba99ff98e72e988c3604f7c441e72068adf41a9f7261bf8ef6 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-sound-4.4.180-2.ph1.x86_64.rpm | size : 260K , sha256 : 
88c01a8ceb05856276d829cde98bbce14b9cbab86e5b117a13e6a2ca0e7281ff , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-drivers-gpu-4.4.180-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
94eb0739cb73013c56356e3e22b0da80bea12118120fe285fd110a373fb02a1e , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-esx-docs-4.4.180-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
97ce21e49d8ada9775252875919197630394e8fd7da4514181fb8e773fd8d481 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-docs-4.4.180-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6d785b373fd5d04daa545387fafeb17ec17c73bec86fd8ddc211e83eb248e401 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-dev-4.4.180-2.ph1.x86_64.rpm | size : 10M , sha256 : 
622103d9209f30ae03e01bc02b4c2328c20b98f792460ce42f8c50c341f9fc3c , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-tools-4.4.180-2.ph1.x86_64.rpm | size : 828K , sha256 : 
0db4d0c6f86209fd51d32a440d0741b3aaabfadf5ba56824cd72b0a297c8f668 , build time : Wed, 29 May 2019 02:22:31 UTC
  
linux-oprofile-4.4.180-2.ph1.x86_64.rpm | size : 48K , sha256 : 
51e21972b44ef7515df29b0466ed816ffbeb9506c4e68f0fb6e23be661784f06 , build time : Wed, 29 May 2019 02:22:31 UTC
  
tar-debuginfo-1.29-3.ph1.x86_64.rpm | size : 988K , sha256 : 
87a28062bc711b7c381cb55b4c2db650de0b2998c50cd4a31fd5827b608bdeef , build time : Wed, 29 May 2019 01:59:58 UTC
  
tar-1.29-3.ph1.x86_64.rpm | size : 1.3M , sha256 : 4a18c9c3b05d5aceae677f9a32b31a8ef2bf3fd223dafc0d76117cbc1a09386f , 
build time : Wed, 29 May 2019 01:59:58 UTC
  
linux-esx-debuginfo-4.4.180-2.ph1.x86_64.rpm | size : 191M , sha256 : 
2221188348873b680d64bad0cf4e6f5050b97d371429778b56d8170fd27713d3 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-docs-4.4.180-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
97ce21e49d8ada9775252875919197630394e8fd7da4514181fb8e773fd8d481 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-4.4.180-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
db1fd7ae9a1f18096975d68a2ab34443d78dc098d13226f221157e130973a6d1 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-devel-4.4.180-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
96557906432a676e8026a76e7593a6fd2ec34384cf79e2d57ab84dfbcf7ae652 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-debuginfo-4.4.180-2.ph1.x86_64.rpm | size : 191M , sha256 : 
2221188348873b680d64bad0cf4e6f5050b97d371429778b56d8170fd27713d3 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-docs-4.4.180-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
97ce21e49d8ada9775252875919197630394e8fd7da4514181fb8e773fd8d481 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-4.4.180-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
db1fd7ae9a1f18096975d68a2ab34443d78dc098d13226f221157e130973a6d1 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-devel-4.4.180-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
96557906432a676e8026a76e7593a6fd2ec34384cf79e2d57ab84dfbcf7ae652 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-debuginfo-4.4.180-2.ph1.x86_64.rpm | size : 191M , sha256 : 
2221188348873b680d64bad0cf4e6f5050b97d371429778b56d8170fd27713d3 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-docs-4.4.180-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
97ce21e49d8ada9775252875919197630394e8fd7da4514181fb8e773fd8d481 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-4.4.180-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
db1fd7ae9a1f18096975d68a2ab34443d78dc098d13226f221157e130973a6d1 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-devel-4.4.180-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
96557906432a676e8026a76e7593a6fd2ec34384cf79e2d57ab84dfbcf7ae652 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-debuginfo-4.4.180-2.ph1.x86_64.rpm | size : 191M , sha256 : 
2221188348873b680d64bad0cf4e6f5050b97d371429778b56d8170fd27713d3 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-docs-4.4.180-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
97ce21e49d8ada9775252875919197630394e8fd7da4514181fb8e773fd8d481 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-4.4.180-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
db1fd7ae9a1f18096975d68a2ab34443d78dc098d13226f221157e130973a6d1 , build time : Wed, 29 May 2019 02:18:55 UTC
  
linux-esx-devel-4.4.180-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
96557906432a676e8026a76e7593a6fd2ec34384cf79e2d57ab84dfbcf7ae652 , build time : Wed, 29 May 2019 02:18:55 UTC
  
python2-2.7.15-6.ph1.x86_64.rpm | size : 776K , sha256 : 
324de0bcc7de5108f9809e1d4e86e9856109b4c045a9cc4e80b3c330d44758d4 , build time : Wed, 29 May 2019 02:01:08 UTC
  
python2-libs-2.7.15-6.ph1.x86_64.rpm | size : 5.6M , sha256 : 
e54ce23f2ba86fde7a7a6cad12092b76bbdda005c6a6f5685c5a0b1cf7cb43fa , build time : Wed, 29 May 2019 02:01:08 UTC
  
python2-tools-2.7.15-6.ph1.x86_64.rpm | size : 16K , sha256 : 
3db70cbe8e5a6eb225d3bfcb095a93fad95d6a24bbdd168cf223bfe8228005b5 , build time : Wed, 29 May 2019 02:01:08 UTC
  
python2-debuginfo-2.7.15-6.ph1.x86_64.rpm | size : 5.4M , sha256 : 
fcedef5355686ca5dad6e821d74f74ac37388d78222a72cbf3dbb50dcce4cfc1 , build time : Wed, 29 May 2019 02:01:08 UTC
  
python2-devel-2.7.15-6.ph1.x86_64.rpm | size : 1.1M , sha256 : 
ff59eae2467c4c09863f58805c0bf011361b45070274908d5dea419d2fd436e8 , build time : Wed, 29 May 2019 02:01:08 UTC
  
polkit-debuginfo-0.113-3.ph1.x86_64.rpm | size : 460K , sha256 : 
698caf93c167e05f2b16af707452bf08bf6a0622dd33fc75da92566c6c4ff21b , build time : Wed, 29 May 2019 02:05:24 UTC
  
polkit-0.113-3.ph1.x86_64.rpm | size : 160K , sha256 : 9b6d56ac724298a22d23155c58d7627f857beaaff0859a27f6a80c517ff39bb8 
, build time : Wed, 29 May 2019 02:05:24 UTC
  
polkit-devel-0.113-3.ph1.x86_64.rpm | size : 88K , sha256 : 
80e7848a79fb15d44617a6011b6e56334d1bc6ae2f59f5e866e7af97ebe30c23 , build time : Wed, 29 May 2019 02:05:24 UTC
  
libsoup-lang-2.53.90-5.ph1.x86_64.rpm | size : 64K , sha256 : 
125d37ddff57a026e776372ecb73d578b26d24cdd07e84f88ff0af1af7fd4db0 , build time : Wed, 29 May 2019 02:06:41 UTC
  
libsoup-doc-2.53.90-5.ph1.x86_64.rpm | size : 256K , sha256 : 
7fa8d6a11bfcd874354acd7336f5ca4fe51b9622122ead0220147247e9f0258e , build time : Wed, 29 May 2019 02:06:41 UTC
  
libsoup-debuginfo-2.53.90-5.ph1.x86_64.rpm | size : 952K , sha256 : 
6ee068ab568406547d66e6f6bc8ba9f5bf04b77d3600641df7bcafbad8168c44 , build time : Wed, 29 May 2019 02:06:41 UTC
  
libsoup-devel-2.53.90-5.ph1.x86_64.rpm | size : 420K , sha256 : 
a7555d8f3b577f78df4fc2b3a26eedb0d5bc8e98269475a2c0a36faf5ccc052a , build time : Wed, 29 May 2019 02:06:41 UTC
  
libsoup-2.53.90-5.ph1.x86_64.rpm | size : 312K , sha256 : 
0de33c82467aa404d0c3debd6041f24a4252b1194ab7d6ddf37a2aad777b41c2 , build time : Wed, 29 May 2019 02:06:41 UTC
