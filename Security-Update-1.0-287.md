



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0287
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-04-04
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'gdb', 'linux-esx', 'python2', 'bindutils', 'postgresql'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2020-12653](https://nvd.nist.gov/vuln/detail/CVE-2020-12653)', 
'[CVE-2020-12654](https://nvd.nist.gov/vuln/detail/CVE-2020-12654)', 
'[CVE-2020-8648](https://nvd.nist.gov/vuln/detail/CVE-2020-8648)']
  
gdb - ['[CVE-2019-1010180](https://nvd.nist.gov/vuln/detail/CVE-2019-1010180)']
  
linux-esx - ['[CVE-2020-12653](https://nvd.nist.gov/vuln/detail/CVE-2020-12653)', 
'[CVE-2020-12654](https://nvd.nist.gov/vuln/detail/CVE-2020-12654)', 
'[CVE-2020-8648](https://nvd.nist.gov/vuln/detail/CVE-2020-8648)']
  
bindutils - ['[CVE-2019-6470](https://nvd.nist.gov/vuln/detail/CVE-2019-6470)']

### Moderate
  
linux - ['[CVE-2020-8649](https://nvd.nist.gov/vuln/detail/CVE-2020-8649)', 
'[CVE-2020-8647](https://nvd.nist.gov/vuln/detail/CVE-2020-8647)', 
'[CVE-2018-13094](https://nvd.nist.gov/vuln/detail/CVE-2018-13094)']
  
linux-esx - ['[CVE-2020-8649](https://nvd.nist.gov/vuln/detail/CVE-2020-8649)', 
'[CVE-2020-8647](https://nvd.nist.gov/vuln/detail/CVE-2020-8647)', 
'[CVE-2018-13094](https://nvd.nist.gov/vuln/detail/CVE-2018-13094)']
  
python2 - ['[CVE-2019-18348](https://nvd.nist.gov/vuln/detail/CVE-2019-18348)']
  
postgresql - ['[CVE-2020-1720](https://nvd.nist.gov/vuln/detail/CVE-2020-1720)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-4.4.217-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
e21e4f700f1d39f0b7b5bff288182d2e2f16326bbd93fa36e8abc7e7329b16f1 , build time : Fri, 03 Apr 2020 19:43:24 UTC
  
linux-debuginfo-4.4.217-2.ph1.x86_64.rpm | size : 427M , sha256 : 
2d6f9acfe70070f9fa5266cc89fe22ca81677164730a2ce63437900653d33827 , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-4.4.217-2.ph1.x86_64.rpm | size : 19M , sha256 : aad5bb50dc8711166dca5ad781cfd568fd6dc52955f8792e372f79ec96970013 
, build time : Fri, 03 Apr 2020 19:43:19 UTC
  
linux-docs-4.4.217-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
2d8bdb4bc4a5777cbb77c11d6df022979ebc5e3a3c250dd96184572d258ad398 , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-sound-4.4.217-2.ph1.x86_64.rpm | size : 264K , sha256 : 
c0032597dafa9856bd94052460a08cefa6e711aa09786cdd812d31f754a8e1a4 , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-esx-debuginfo-4.4.217-2.ph1.x86_64.rpm | size : 192M , sha256 : 
a8c7aed6282ad01f41e2b55fdc389cfc91bfb49cd6528c92bf11812085326fbf , build time : Fri, 03 Apr 2020 19:02:44 UTC
  
linux-dev-4.4.217-2.ph1.x86_64.rpm | size : 10M , sha256 : 
5c43a92881215124d0b55e35624b99ba5f619496be0b5ef634936834fb02e51d , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-esx-docs-4.4.217-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6ee08c0814891b79dc6924104d71b17e2fe7fd9ba89835e3b0b429998b7676ad , build time : Fri, 03 Apr 2020 19:02:44 UTC
  
linux-tools-4.4.217-2.ph1.x86_64.rpm | size : 832K , sha256 : 
b8ee07b27e42b430c6ca012d4dc41f3ca95351f2903ec4ae06d37ce95395322a , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-drivers-gpu-4.4.217-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
be3c51a4f254d8d8ca13e84ce274e73aa446c735bf88c39507285733560f542f , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-esx-devel-4.4.217-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
a0909ce90c318a53dc8bc6d93c275066a3227164ab8894133b5db2df20998854 , build time : Fri, 03 Apr 2020 19:02:44 UTC
  
linux-oprofile-4.4.217-2.ph1.x86_64.rpm | size : 48K , sha256 : 
d1b7ac22a4ff480a72391d0b06b01c4f3b2f7feca7a47dba7ef8e13b02c07fd1 , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-esx-4.4.217-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
e21e4f700f1d39f0b7b5bff288182d2e2f16326bbd93fa36e8abc7e7329b16f1 , build time : Fri, 03 Apr 2020 19:43:24 UTC
  
linux-debuginfo-4.4.217-2.ph1.x86_64.rpm | size : 427M , sha256 : 
2d6f9acfe70070f9fa5266cc89fe22ca81677164730a2ce63437900653d33827 , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-4.4.217-2.ph1.x86_64.rpm | size : 19M , sha256 : aad5bb50dc8711166dca5ad781cfd568fd6dc52955f8792e372f79ec96970013 
, build time : Fri, 03 Apr 2020 19:43:19 UTC
  
linux-docs-4.4.217-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
2d8bdb4bc4a5777cbb77c11d6df022979ebc5e3a3c250dd96184572d258ad398 , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-sound-4.4.217-2.ph1.x86_64.rpm | size : 264K , sha256 : 
c0032597dafa9856bd94052460a08cefa6e711aa09786cdd812d31f754a8e1a4 , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-esx-debuginfo-4.4.217-2.ph1.x86_64.rpm | size : 192M , sha256 : 
a8c7aed6282ad01f41e2b55fdc389cfc91bfb49cd6528c92bf11812085326fbf , build time : Fri, 03 Apr 2020 19:02:44 UTC
  
linux-dev-4.4.217-2.ph1.x86_64.rpm | size : 10M , sha256 : 
5c43a92881215124d0b55e35624b99ba5f619496be0b5ef634936834fb02e51d , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-esx-docs-4.4.217-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6ee08c0814891b79dc6924104d71b17e2fe7fd9ba89835e3b0b429998b7676ad , build time : Fri, 03 Apr 2020 19:02:44 UTC
  
linux-tools-4.4.217-2.ph1.x86_64.rpm | size : 832K , sha256 : 
b8ee07b27e42b430c6ca012d4dc41f3ca95351f2903ec4ae06d37ce95395322a , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-drivers-gpu-4.4.217-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
be3c51a4f254d8d8ca13e84ce274e73aa446c735bf88c39507285733560f542f , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
linux-esx-devel-4.4.217-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
a0909ce90c318a53dc8bc6d93c275066a3227164ab8894133b5db2df20998854 , build time : Fri, 03 Apr 2020 19:02:44 UTC
  
linux-oprofile-4.4.217-2.ph1.x86_64.rpm | size : 48K , sha256 : 
d1b7ac22a4ff480a72391d0b06b01c4f3b2f7feca7a47dba7ef8e13b02c07fd1 , build time : Fri, 03 Apr 2020 19:07:46 UTC
  
gdb-debuginfo-7.8.2-10.ph1.x86_64.rpm | size : 16M , sha256 : 
6c74bf99ecf4358b92308354c31f4197edd83d9716aa3fca8ed57356fd028065 , build time : Fri, 03 Apr 2020 18:41:11 UTC
  
gdb-7.8.2-10.ph1.x86_64.rpm | size : 4.2M , sha256 : b2baad1f9f7158ca01c116a22f25ceaefd477d3998fcf5c9b7ead7bfb0f51e9a , 
build time : Fri, 03 Apr 2020 18:41:11 UTC
  
linux-esx-docs-4.4.217-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6ee08c0814891b79dc6924104d71b17e2fe7fd9ba89835e3b0b429998b7676ad , build time : Fri, 03 Apr 2020 19:02:44 UTC
  
linux-esx-4.4.217-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
e21e4f700f1d39f0b7b5bff288182d2e2f16326bbd93fa36e8abc7e7329b16f1 , build time : Fri, 03 Apr 2020 19:43:24 UTC
  
linux-esx-debuginfo-4.4.217-2.ph1.x86_64.rpm | size : 192M , sha256 : 
a8c7aed6282ad01f41e2b55fdc389cfc91bfb49cd6528c92bf11812085326fbf , build time : Fri, 03 Apr 2020 19:02:44 UTC
  
linux-esx-devel-4.4.217-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
a0909ce90c318a53dc8bc6d93c275066a3227164ab8894133b5db2df20998854 , build time : Fri, 03 Apr 2020 19:02:44 UTC
  
linux-esx-docs-4.4.217-2.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6ee08c0814891b79dc6924104d71b17e2fe7fd9ba89835e3b0b429998b7676ad , build time : Fri, 03 Apr 2020 19:02:44 UTC
  
linux-esx-4.4.217-2.ph1.x86_64.rpm | size : 7.7M , sha256 : 
e21e4f700f1d39f0b7b5bff288182d2e2f16326bbd93fa36e8abc7e7329b16f1 , build time : Fri, 03 Apr 2020 19:43:24 UTC
  
linux-esx-debuginfo-4.4.217-2.ph1.x86_64.rpm | size : 192M , sha256 : 
a8c7aed6282ad01f41e2b55fdc389cfc91bfb49cd6528c92bf11812085326fbf , build time : Fri, 03 Apr 2020 19:02:44 UTC
  
linux-esx-devel-4.4.217-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
a0909ce90c318a53dc8bc6d93c275066a3227164ab8894133b5db2df20998854 , build time : Fri, 03 Apr 2020 19:02:44 UTC
  
python2-tools-2.7.15-15.ph1.x86_64.rpm | size : 16K , sha256 : 
3f72b080d9d11f93f56bf7263fa43af8ed1951a16876467a51afb448224b474f , build time : Fri, 03 Apr 2020 18:36:20 UTC
  
python2-libs-2.7.15-15.ph1.x86_64.rpm | size : 5.6M , sha256 : 
077b61978753ab2edce2a31ddb6e63c2b12b71fe6adb8c0bb3ac88c0494d188e , build time : Fri, 03 Apr 2020 18:36:20 UTC
  
python2-debuginfo-2.7.15-15.ph1.x86_64.rpm | size : 5.4M , sha256 : 
1ae5d511da032b596b481263e7e928c89a55f893767508502a69bb2b39bb2e00 , build time : Fri, 03 Apr 2020 18:36:20 UTC
  
python2-2.7.15-15.ph1.x86_64.rpm | size : 748K , sha256 : 
62148b87b79e570075ffae4d9fbcdbdbb130387c55896184bb6f3af0aa4431d0 , build time : Fri, 03 Apr 2020 18:36:20 UTC
  
python2-devel-2.7.15-15.ph1.x86_64.rpm | size : 1.1M , sha256 : 
4898017dfb80e2b9215d9e4a9b6893dd185b87c0121a61b3b1aa5c485e1a9ea5 , build time : Fri, 03 Apr 2020 18:36:20 UTC
  
bindutils-debuginfo-9.15.6-1.ph1.x86_64.rpm | size : 9.1M , sha256 : 
01fcefb8bff601840e4e7944f5a84585c21f521effb1b552870966aa3cf5e7e2 , build time : Fri, 03 Apr 2020 18:40:29 UTC
  
bindutils-9.15.6-1.ph1.x86_64.rpm | size : 3.4M , sha256 : 
cdd38227b36477a27a7152dca719f5650c3c63fe2d7dde74186ad0c553e4d72c , build time : Fri, 03 Apr 2020 18:40:29 UTC
  
postgresql-libs-9.6.16-2.ph1.x86_64.rpm | size : 1.2M , sha256 : 
977edf0a65284e53237d09c34a93dc3cb0332353923d94a51fb27393743bbe8d , build time : Fri, 03 Apr 2020 18:48:28 UTC
  
postgresql-debuginfo-9.6.16-2.ph1.x86_64.rpm | size : 532K , sha256 : 
e7ae935106471080c0933e73596873a2a19775943613da623a6d1bee8719be8a , build time : Fri, 03 Apr 2020 18:48:28 UTC
  
postgresql-devel-9.6.16-2.ph1.x86_64.rpm | size : 944K , sha256 : 
151e27d10f7e8d717b81b826a59b4c1943facdfce557dbf4ccf6ff8ba2037483 , build time : Fri, 03 Apr 2020 18:48:28 UTC
  
postgresql-9.6.16-2.ph1.x86_64.rpm | size : 5.7M , sha256 : 
a692f10a86115d667737bb360061e146826f912869f63deadb4473f88dc6080a , build time : Fri, 03 Apr 2020 18:48:28 UTC
