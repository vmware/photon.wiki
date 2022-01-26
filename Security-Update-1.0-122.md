



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0122
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-04-05
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'postgresql', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2018-7566](https://nvd.nist.gov/vuln/detail/CVE-2018-7566)', 
'[CVE-2018-7480](https://nvd.nist.gov/vuln/detail/CVE-2018-7480)', 
'[CVE-2017-13166](https://nvd.nist.gov/vuln/detail/CVE-2017-13166)', 
'[CVE-2017-18222](https://nvd.nist.gov/vuln/detail/CVE-2017-18222)']
  
postgresql - ['[CVE-2018-1058](https://nvd.nist.gov/vuln/detail/CVE-2018-1058)']
  
linux-esx - ['[CVE-2018-7566](https://nvd.nist.gov/vuln/detail/CVE-2018-7566)', 
'[CVE-2018-7480](https://nvd.nist.gov/vuln/detail/CVE-2018-7480)', 
'[CVE-2017-13166](https://nvd.nist.gov/vuln/detail/CVE-2017-13166)', 
'[CVE-2017-18222](https://nvd.nist.gov/vuln/detail/CVE-2017-18222)']

### Moderate
  
linux - ['[CVE-2018-5750](https://nvd.nist.gov/vuln/detail/CVE-2018-5750)', 
'[CVE-2018-1065](https://nvd.nist.gov/vuln/detail/CVE-2018-1065)', 
'[CVE-2018-5803](https://nvd.nist.gov/vuln/detail/CVE-2018-5803)', 
'[CVE-2017-18344](https://nvd.nist.gov/vuln/detail/CVE-2017-18344)', 
'[CVE-2018-1066](https://nvd.nist.gov/vuln/detail/CVE-2018-1066)', 
'[CVE-2018-1068](https://nvd.nist.gov/vuln/detail/CVE-2018-1068)', 
'[CVE-2017-18193](https://nvd.nist.gov/vuln/detail/CVE-2017-18193)', 
'[CVE-2018-7995](https://nvd.nist.gov/vuln/detail/CVE-2018-7995)']
  
linux-esx - ['[CVE-2018-5750](https://nvd.nist.gov/vuln/detail/CVE-2018-5750)', 
'[CVE-2018-1065](https://nvd.nist.gov/vuln/detail/CVE-2018-1065)', 
'[CVE-2018-5803](https://nvd.nist.gov/vuln/detail/CVE-2018-5803)', 
'[CVE-2017-18344](https://nvd.nist.gov/vuln/detail/CVE-2017-18344)', 
'[CVE-2018-1066](https://nvd.nist.gov/vuln/detail/CVE-2018-1066)', 
'[CVE-2018-1068](https://nvd.nist.gov/vuln/detail/CVE-2018-1068)', 
'[CVE-2017-18193](https://nvd.nist.gov/vuln/detail/CVE-2017-18193)', 
'[CVE-2018-7995](https://nvd.nist.gov/vuln/detail/CVE-2018-7995)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-docs-4.4.124-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
0c3ba07a281c447dceb50810fae8b275a9f9a09fa16bd31eb604e96e7472188b , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-sound-4.4.124-1.ph1.x86_64.rpm | size : 256K , sha256 : 
0a4bac2a69fd0b4140d000c2f83f3967e3d7400b90b619c012de5395420e1df0 , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-drivers-gpu-4.4.124-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
f74cf45d14b80966d4699950929bb6e82d4dbe4c2865c1c1006058ccee2c711e , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-dev-4.4.124-1.ph1.x86_64.rpm | size : 10M , sha256 : 
4d06f65a01a575252efb146b4ffb62d89e1f843685718295100c96954d53d46a , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-tools-4.4.124-1.ph1.x86_64.rpm | size : 812K , sha256 : 
032c3bd0e04bae0f8f4eaf21e1c3a155641b56e5a53c95c372afd489d9295b83 , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-esx-devel-4.4.124-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
9134e6985e7ff948c622adb7560c564afef15e20a7ce7d21776f0f6fd279ea25 , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-4.4.124-1.ph1.x86_64.rpm | size : 19M , sha256 : c8b8f9a59e1be2fef7b811eec646a968d24743da48262ff31bfdfe94abd03227 
, build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-api-headers-4.4.124-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
ddce5b050ac176b1016bbedb232a5ffb739c8b9b0267d1a0e25037afe02b44d0 , build time : Thu, 05 Apr 2018 12:21:04 UTC
  
linux-debuginfo-4.4.124-1.ph1.x86_64.rpm | size : 351M , sha256 : 
83d5c2c9ece47065ca02ad3347aebac3f3fb54a29fd306a8ca25515eea58577a , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-esx-4.4.124-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
88c27f2f788f8deb076f6bea0262608c7f31158ae6be584183a472c341c26846 , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-oprofile-4.4.124-1.ph1.x86_64.rpm | size : 44K , sha256 : 
30962121baa19a7dd6141ca7f81420a1428c1f4ed447c75a2652bb90b33f4cec , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-esx-debuginfo-4.4.124-1.ph1.x86_64.rpm | size : 159M , sha256 : 
6fc583a945b0cc6ced2266defc10df51c4c793dcdfffda90ef5800480dfabf98 , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-docs-4.4.124-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
a17a10a8ac41e261d926a2fbd8cbd631572caeb332342ee2cad3740bce240eaf , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-esx-docs-4.4.124-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
0c3ba07a281c447dceb50810fae8b275a9f9a09fa16bd31eb604e96e7472188b , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-sound-4.4.124-1.ph1.x86_64.rpm | size : 256K , sha256 : 
0a4bac2a69fd0b4140d000c2f83f3967e3d7400b90b619c012de5395420e1df0 , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-drivers-gpu-4.4.124-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 
f74cf45d14b80966d4699950929bb6e82d4dbe4c2865c1c1006058ccee2c711e , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-dev-4.4.124-1.ph1.x86_64.rpm | size : 10M , sha256 : 
4d06f65a01a575252efb146b4ffb62d89e1f843685718295100c96954d53d46a , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-tools-4.4.124-1.ph1.x86_64.rpm | size : 812K , sha256 : 
032c3bd0e04bae0f8f4eaf21e1c3a155641b56e5a53c95c372afd489d9295b83 , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-esx-devel-4.4.124-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
9134e6985e7ff948c622adb7560c564afef15e20a7ce7d21776f0f6fd279ea25 , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-4.4.124-1.ph1.x86_64.rpm | size : 19M , sha256 : c8b8f9a59e1be2fef7b811eec646a968d24743da48262ff31bfdfe94abd03227 
, build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-api-headers-4.4.124-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
ddce5b050ac176b1016bbedb232a5ffb739c8b9b0267d1a0e25037afe02b44d0 , build time : Thu, 05 Apr 2018 12:21:04 UTC
  
linux-debuginfo-4.4.124-1.ph1.x86_64.rpm | size : 351M , sha256 : 
83d5c2c9ece47065ca02ad3347aebac3f3fb54a29fd306a8ca25515eea58577a , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-esx-4.4.124-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
88c27f2f788f8deb076f6bea0262608c7f31158ae6be584183a472c341c26846 , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-oprofile-4.4.124-1.ph1.x86_64.rpm | size : 44K , sha256 : 
30962121baa19a7dd6141ca7f81420a1428c1f4ed447c75a2652bb90b33f4cec , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
linux-esx-debuginfo-4.4.124-1.ph1.x86_64.rpm | size : 159M , sha256 : 
6fc583a945b0cc6ced2266defc10df51c4c793dcdfffda90ef5800480dfabf98 , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-docs-4.4.124-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
a17a10a8ac41e261d926a2fbd8cbd631572caeb332342ee2cad3740bce240eaf , build time : Thu, 05 Apr 2018 12:58:00 UTC
  
postgresql-9.6.8-1.ph1.x86_64.rpm | size : 5.7M , sha256 : 
b824f0aa2877937e167dc973f7133f25c2f153e4cd1ecb0e02da731f7ab66179 , build time : Thu, 05 Apr 2018 12:30:33 UTC
  
postgresql-devel-9.6.8-1.ph1.x86_64.rpm | size : 940K , sha256 : 
28e6a76133afafab56b060b9bdd51656fd1c5e2ac6a0f4ebaf021d994dc4606a , build time : Thu, 05 Apr 2018 12:30:33 UTC
  
postgresql-libs-9.6.8-1.ph1.x86_64.rpm | size : 1.2M , sha256 : 
0e94701051577a981d15233797263d016ce643df9662b534634391450f154f6b , build time : Thu, 05 Apr 2018 12:30:33 UTC
  
postgresql-debuginfo-9.6.8-1.ph1.x86_64.rpm | size : 536K , sha256 : 
4e0a26c87d9d97f42da9fa57a344aa112549720339b790cde9db541dd6cff47d , build time : Thu, 05 Apr 2018 12:30:33 UTC
  
linux-esx-devel-4.4.124-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
9134e6985e7ff948c622adb7560c564afef15e20a7ce7d21776f0f6fd279ea25 , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-esx-docs-4.4.124-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
0c3ba07a281c447dceb50810fae8b275a9f9a09fa16bd31eb604e96e7472188b , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-esx-4.4.124-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
88c27f2f788f8deb076f6bea0262608c7f31158ae6be584183a472c341c26846 , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-esx-debuginfo-4.4.124-1.ph1.x86_64.rpm | size : 159M , sha256 : 
6fc583a945b0cc6ced2266defc10df51c4c793dcdfffda90ef5800480dfabf98 , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-esx-devel-4.4.124-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
9134e6985e7ff948c622adb7560c564afef15e20a7ce7d21776f0f6fd279ea25 , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-esx-docs-4.4.124-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
0c3ba07a281c447dceb50810fae8b275a9f9a09fa16bd31eb604e96e7472188b , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-esx-4.4.124-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
88c27f2f788f8deb076f6bea0262608c7f31158ae6be584183a472c341c26846 , build time : Thu, 05 Apr 2018 12:52:21 UTC
  
linux-esx-debuginfo-4.4.124-1.ph1.x86_64.rpm | size : 159M , sha256 : 
6fc583a945b0cc6ced2266defc10df51c4c793dcdfffda90ef5800480dfabf98 , build time : Thu, 05 Apr 2018 12:52:21 UTC
