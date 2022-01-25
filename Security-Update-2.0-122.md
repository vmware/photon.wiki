



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0122
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2019-01-09
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-esx', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2018-14634](https://nvd.nist.gov/vuln/detail/CVE-2018-14634)', 
'[CVE-2018-10675](https://nvd.nist.gov/vuln/detail/CVE-2018-10675)', 
'[CVE-2017-18270](https://nvd.nist.gov/vuln/detail/CVE-2017-18270)']
  
linux-esx - ['[CVE-2018-7566](https://nvd.nist.gov/vuln/detail/CVE-2018-7566)', 
'[CVE-2018-14634](https://nvd.nist.gov/vuln/detail/CVE-2018-14634)', 
'[CVE-2018-7480](https://nvd.nist.gov/vuln/detail/CVE-2018-7480)']
  
linux-secure - ['[CVE-2018-7566](https://nvd.nist.gov/vuln/detail/CVE-2018-7566)', 
'[CVE-2018-14634](https://nvd.nist.gov/vuln/detail/CVE-2018-14634)', 
'[CVE-2018-7480](https://nvd.nist.gov/vuln/detail/CVE-2018-7480)']

### Moderate
  
linux-aws - ['[CVE-2018-1068](https://nvd.nist.gov/vuln/detail/CVE-2018-1068)', 
'[CVE-2018-1065](https://nvd.nist.gov/vuln/detail/CVE-2018-1065)', 
'[CVE-2016-9604](https://nvd.nist.gov/vuln/detail/CVE-2016-9604)', 
'[CVE-2017-18344](https://nvd.nist.gov/vuln/detail/CVE-2017-18344)', 
'[CVE-2018-7191](https://nvd.nist.gov/vuln/detail/CVE-2018-7191)', 
'[CVE-2015-5327](https://nvd.nist.gov/vuln/detail/CVE-2015-5327)', 
'[CVE-2017-18360](https://nvd.nist.gov/vuln/detail/CVE-2017-18360)', 
'[CVE-2017-18193](https://nvd.nist.gov/vuln/detail/CVE-2017-18193)', 
'[CVE-2018-5750](https://nvd.nist.gov/vuln/detail/CVE-2018-5750)', 
'[CVE-2018-7995](https://nvd.nist.gov/vuln/detail/CVE-2018-7995)']
  
linux-esx - ['[CVE-2018-1068](https://nvd.nist.gov/vuln/detail/CVE-2018-1068)', 
'[CVE-2018-1065](https://nvd.nist.gov/vuln/detail/CVE-2018-1065)', 
'[CVE-2016-9604](https://nvd.nist.gov/vuln/detail/CVE-2016-9604)', 
'[CVE-2017-18344](https://nvd.nist.gov/vuln/detail/CVE-2017-18344)', 
'[CVE-2018-7191](https://nvd.nist.gov/vuln/detail/CVE-2018-7191)', 
'[CVE-2015-5327](https://nvd.nist.gov/vuln/detail/CVE-2015-5327)', 
'[CVE-2017-18360](https://nvd.nist.gov/vuln/detail/CVE-2017-18360)', 
'[CVE-2018-5750](https://nvd.nist.gov/vuln/detail/CVE-2018-5750)', 
'[CVE-2017-18193](https://nvd.nist.gov/vuln/detail/CVE-2017-18193)', 
'[CVE-2018-7995](https://nvd.nist.gov/vuln/detail/CVE-2018-7995)']
  
linux-secure - ['[CVE-2018-1068](https://nvd.nist.gov/vuln/detail/CVE-2018-1068)', 
'[CVE-2018-1065](https://nvd.nist.gov/vuln/detail/CVE-2018-1065)', 
'[CVE-2016-9604](https://nvd.nist.gov/vuln/detail/CVE-2016-9604)', 
'[CVE-2017-18344](https://nvd.nist.gov/vuln/detail/CVE-2017-18344)', 
'[CVE-2018-7191](https://nvd.nist.gov/vuln/detail/CVE-2018-7191)', 
'[CVE-2015-5327](https://nvd.nist.gov/vuln/detail/CVE-2015-5327)', 
'[CVE-2017-18360](https://nvd.nist.gov/vuln/detail/CVE-2017-18360)', 
'[CVE-2018-5750](https://nvd.nist.gov/vuln/detail/CVE-2018-5750)', 
'[CVE-2017-18193](https://nvd.nist.gov/vuln/detail/CVE-2017-18193)', 
'[CVE-2018-7995](https://nvd.nist.gov/vuln/detail/CVE-2018-7995)']

### Low
  
linux-aws - ['[CVE-2017-17807](https://nvd.nist.gov/vuln/detail/CVE-2017-17807)', 
'[CVE-2018-18386](https://nvd.nist.gov/vuln/detail/CVE-2018-18386)']
  
linux-esx - ['[CVE-2017-17807](https://nvd.nist.gov/vuln/detail/CVE-2017-17807)', 
'[CVE-2018-18386](https://nvd.nist.gov/vuln/detail/CVE-2018-18386)']
  
linux-secure - ['[CVE-2017-17807](https://nvd.nist.gov/vuln/detail/CVE-2017-17807)', 
'[CVE-2018-18386](https://nvd.nist.gov/vuln/detail/CVE-2018-18386)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-esx', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-aws-oprofile-4.9.140-2.ph2.x86_64.rpm | size : 36K , sha256 : 
4f43156ac7d8635613fd70d2cbcaa51c0779974c7021d5b2d45c5d6984c8e426 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ac05628c38c28f4ccb360bf9705b08645ddc47bde3ff803ae20b87fe31b63f34 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 465M , sha256 : 
b7c88b8739a8c1054f077bfc99a67b8ce6ab1932d31d4c71fc31f9f72c892517 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-sound-4.9.140-2.ph2.x86_64.rpm | size : 264K , sha256 : 
83fd7901a7efe26d098c4da725f18db7ad2148632c906ecee08a664e5ea84aff , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
c596697880e5aecd77e862ebae34a37e87d845d1b865f11302c55fdec5bdd9a8 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-tools-4.9.140-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
50fad460a987a699131725e99a8534e0a0270ad0f21439ab1adbc440d3a5023c , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-drivers-gpu-4.9.140-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
cfa87053115ba4bb0210393510d837d8caa94fc9e10dc6cf0a2089105477c12b , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-4.9.140-2.ph2.x86_64.rpm | size : 17M , sha256 : 
b8167c36509e1b31eda5381b8e1c46b0d57e2a80c2bf8bccb7b42943c2812c90 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-oprofile-4.9.140-2.ph2.x86_64.rpm | size : 36K , sha256 : 
4f43156ac7d8635613fd70d2cbcaa51c0779974c7021d5b2d45c5d6984c8e426 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ac05628c38c28f4ccb360bf9705b08645ddc47bde3ff803ae20b87fe31b63f34 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 465M , sha256 : 
b7c88b8739a8c1054f077bfc99a67b8ce6ab1932d31d4c71fc31f9f72c892517 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-sound-4.9.140-2.ph2.x86_64.rpm | size : 264K , sha256 : 
83fd7901a7efe26d098c4da725f18db7ad2148632c906ecee08a664e5ea84aff , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
c596697880e5aecd77e862ebae34a37e87d845d1b865f11302c55fdec5bdd9a8 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-tools-4.9.140-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
50fad460a987a699131725e99a8534e0a0270ad0f21439ab1adbc440d3a5023c , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-drivers-gpu-4.9.140-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
cfa87053115ba4bb0210393510d837d8caa94fc9e10dc6cf0a2089105477c12b , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-4.9.140-2.ph2.x86_64.rpm | size : 17M , sha256 : 
b8167c36509e1b31eda5381b8e1c46b0d57e2a80c2bf8bccb7b42943c2812c90 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-oprofile-4.9.140-2.ph2.x86_64.rpm | size : 36K , sha256 : 
4f43156ac7d8635613fd70d2cbcaa51c0779974c7021d5b2d45c5d6984c8e426 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ac05628c38c28f4ccb360bf9705b08645ddc47bde3ff803ae20b87fe31b63f34 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 465M , sha256 : 
b7c88b8739a8c1054f077bfc99a67b8ce6ab1932d31d4c71fc31f9f72c892517 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-sound-4.9.140-2.ph2.x86_64.rpm | size : 264K , sha256 : 
83fd7901a7efe26d098c4da725f18db7ad2148632c906ecee08a664e5ea84aff , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
c596697880e5aecd77e862ebae34a37e87d845d1b865f11302c55fdec5bdd9a8 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-tools-4.9.140-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
50fad460a987a699131725e99a8534e0a0270ad0f21439ab1adbc440d3a5023c , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-drivers-gpu-4.9.140-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
cfa87053115ba4bb0210393510d837d8caa94fc9e10dc6cf0a2089105477c12b , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-4.9.140-2.ph2.x86_64.rpm | size : 17M , sha256 : 
b8167c36509e1b31eda5381b8e1c46b0d57e2a80c2bf8bccb7b42943c2812c90 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-esx-4.9.140-3.ph2.x86_64.rpm | size : 8.8M , sha256 : 
6702d8774c80ab7fbc1efb69631d0e78b0122c6f732ff81dc82007872f86dd64 , build time : Sat, 19 Jan 2019 22:26:19 UTC
  
linux-esx-devel-4.9.140-3.ph2.x86_64.rpm | size : 11M , sha256 : 
76461b4756cbed5daa0eb119f1483debe10907f27afd21f57f7c116359b616cc , build time : Sat, 19 Jan 2019 15:10:16 UTC
  
linux-esx-docs-4.9.140-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7eaa378da7466df832e9f9f3cd61ff8a0b2a6cda8912244fcbbdea4066ad3937 , build time : Sat, 19 Jan 2019 15:10:16 UTC
  
linux-esx-debuginfo-4.9.140-3.ph2.x86_64.rpm | size : 204M , sha256 : 
cad9977d3456f7918f34322da399ef67d2a75dbb8c32349a8d668284c18abbe4 , build time : Sat, 19 Jan 2019 15:10:16 UTC
  
linux-esx-4.9.140-3.ph2.x86_64.rpm | size : 8.8M , sha256 : 
6702d8774c80ab7fbc1efb69631d0e78b0122c6f732ff81dc82007872f86dd64 , build time : Sat, 19 Jan 2019 22:26:19 UTC
  
linux-esx-devel-4.9.140-3.ph2.x86_64.rpm | size : 11M , sha256 : 
76461b4756cbed5daa0eb119f1483debe10907f27afd21f57f7c116359b616cc , build time : Sat, 19 Jan 2019 15:10:16 UTC
  
linux-esx-docs-4.9.140-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7eaa378da7466df832e9f9f3cd61ff8a0b2a6cda8912244fcbbdea4066ad3937 , build time : Sat, 19 Jan 2019 15:10:16 UTC
  
linux-esx-debuginfo-4.9.140-3.ph2.x86_64.rpm | size : 204M , sha256 : 
cad9977d3456f7918f34322da399ef67d2a75dbb8c32349a8d668284c18abbe4 , build time : Sat, 19 Jan 2019 15:10:16 UTC
  
linux-esx-4.9.140-3.ph2.x86_64.rpm | size : 8.8M , sha256 : 
6702d8774c80ab7fbc1efb69631d0e78b0122c6f732ff81dc82007872f86dd64 , build time : Sat, 19 Jan 2019 22:26:19 UTC
  
linux-esx-devel-4.9.140-3.ph2.x86_64.rpm | size : 11M , sha256 : 
76461b4756cbed5daa0eb119f1483debe10907f27afd21f57f7c116359b616cc , build time : Sat, 19 Jan 2019 15:10:16 UTC
  
linux-esx-docs-4.9.140-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
7eaa378da7466df832e9f9f3cd61ff8a0b2a6cda8912244fcbbdea4066ad3937 , build time : Sat, 19 Jan 2019 15:10:16 UTC
  
linux-esx-debuginfo-4.9.140-3.ph2.x86_64.rpm | size : 204M , sha256 : 
cad9977d3456f7918f34322da399ef67d2a75dbb8c32349a8d668284c18abbe4 , build time : Sat, 19 Jan 2019 15:10:16 UTC
  
linux-secure-lkcm-4.9.140-3.ph2.x86_64.rpm | size : 24K , sha256 : 
55d732b0b473627f29aa9e6e156e963944031e8e7d267ae2a1fced85cb2e0d56 , build time : Sat, 19 Jan 2019 15:14:29 UTC
  
linux-secure-docs-4.9.140-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
38f2cda805e770df4368fb0f998d11aa518b2bc9ce83d8208f9a8d22c94745e0 , build time : Sat, 19 Jan 2019 15:14:29 UTC
  
linux-secure-debuginfo-4.9.140-3.ph2.x86_64.rpm | size : 179M , sha256 : 
2966dbd431e9a57b4bd5a6d51a0b8e13d6b2b74c127fb8841b663b2e66748262 , build time : Sat, 19 Jan 2019 15:14:29 UTC
  
linux-secure-4.9.140-3.ph2.x86_64.rpm | size : 21M , sha256 : 
088b97adc858ca298545c209ccb718e0c05f16e5a8b1a6752dc6a2af8e9e1a6a , build time : Sat, 19 Jan 2019 22:26:27 UTC
  
linux-secure-devel-4.9.140-3.ph2.x86_64.rpm | size : 11M , sha256 : 
a754b91404e28b8fcb8d02328616228d56473e9c2cbfa18153eca82c68a655f8 , build time : Sat, 19 Jan 2019 15:14:29 UTC
  
linux-secure-lkcm-4.9.140-3.ph2.x86_64.rpm | size : 24K , sha256 : 
55d732b0b473627f29aa9e6e156e963944031e8e7d267ae2a1fced85cb2e0d56 , build time : Sat, 19 Jan 2019 15:14:29 UTC
  
linux-secure-docs-4.9.140-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
38f2cda805e770df4368fb0f998d11aa518b2bc9ce83d8208f9a8d22c94745e0 , build time : Sat, 19 Jan 2019 15:14:29 UTC
  
linux-secure-debuginfo-4.9.140-3.ph2.x86_64.rpm | size : 179M , sha256 : 
2966dbd431e9a57b4bd5a6d51a0b8e13d6b2b74c127fb8841b663b2e66748262 , build time : Sat, 19 Jan 2019 15:14:29 UTC
  
linux-secure-4.9.140-3.ph2.x86_64.rpm | size : 21M , sha256 : 
088b97adc858ca298545c209ccb718e0c05f16e5a8b1a6752dc6a2af8e9e1a6a , build time : Sat, 19 Jan 2019 22:26:27 UTC
  
linux-secure-devel-4.9.140-3.ph2.x86_64.rpm | size : 11M , sha256 : 
a754b91404e28b8fcb8d02328616228d56473e9c2cbfa18153eca82c68a655f8 , build time : Sat, 19 Jan 2019 15:14:29 UTC
  
linux-secure-lkcm-4.9.140-3.ph2.x86_64.rpm | size : 24K , sha256 : 
55d732b0b473627f29aa9e6e156e963944031e8e7d267ae2a1fced85cb2e0d56 , build time : Sat, 19 Jan 2019 15:14:29 UTC
  
linux-secure-docs-4.9.140-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
38f2cda805e770df4368fb0f998d11aa518b2bc9ce83d8208f9a8d22c94745e0 , build time : Sat, 19 Jan 2019 15:14:29 UTC
  
linux-secure-debuginfo-4.9.140-3.ph2.x86_64.rpm | size : 179M , sha256 : 
2966dbd431e9a57b4bd5a6d51a0b8e13d6b2b74c127fb8841b663b2e66748262 , build time : Sat, 19 Jan 2019 15:14:29 UTC
  
linux-secure-4.9.140-3.ph2.x86_64.rpm | size : 21M , sha256 : 
088b97adc858ca298545c209ccb718e0c05f16e5a8b1a6752dc6a2af8e9e1a6a , build time : Sat, 19 Jan 2019 22:26:27 UTC
  
linux-secure-devel-4.9.140-3.ph2.x86_64.rpm | size : 11M , sha256 : 
a754b91404e28b8fcb8d02328616228d56473e9c2cbfa18153eca82c68a655f8 , build time : Sat, 19 Jan 2019 15:14:29 UTC
