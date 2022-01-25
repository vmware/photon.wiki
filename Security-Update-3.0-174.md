



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0174
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2020-12-10
  
Affected Release: 3.0

## Details
  
Updates of ['curl', 'linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
curl - ['[CVE-2020-8286](https://nvd.nist.gov/vuln/detail/CVE-2020-8286)', 
'[CVE-2020-8285](https://nvd.nist.gov/vuln/detail/CVE-2020-8285)']
  
linux-rt - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)', 
'[CVE-2020-14381](https://nvd.nist.gov/vuln/detail/CVE-2020-14381)']
  
linux-esx - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']
  
linux - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']
  
linux-secure - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)', 
'[CVE-2020-14381](https://nvd.nist.gov/vuln/detail/CVE-2020-14381)']
  
linux-aws - ['[CVE-2020-14351](https://nvd.nist.gov/vuln/detail/CVE-2020-14351)']

### Moderate
  
linux-rt - ['[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', 
'[CVE-2020-27777](https://nvd.nist.gov/vuln/detail/CVE-2020-27777)', 
'[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)', 
'[CVE-2019-20908](https://nvd.nist.gov/vuln/detail/CVE-2019-20908)', 
'[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)']
  
linux-esx - ['[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', 
'[CVE-2020-27777](https://nvd.nist.gov/vuln/detail/CVE-2020-27777)', 
'[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)', 
'[CVE-2019-20908](https://nvd.nist.gov/vuln/detail/CVE-2019-20908)', 
'[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)']
  
linux - ['[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', 
'[CVE-2020-27777](https://nvd.nist.gov/vuln/detail/CVE-2020-27777)', 
'[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)', 
'[CVE-2019-20908](https://nvd.nist.gov/vuln/detail/CVE-2019-20908)', 
'[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)']
  
linux-secure - ['[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', 
'[CVE-2020-27777](https://nvd.nist.gov/vuln/detail/CVE-2020-27777)', 
'[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)', 
'[CVE-2019-20908](https://nvd.nist.gov/vuln/detail/CVE-2019-20908)', 
'[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)']
  
linux-aws - ['[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', 
'[CVE-2020-27777](https://nvd.nist.gov/vuln/detail/CVE-2020-27777)', 
'[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)', 
'[CVE-2019-20908](https://nvd.nist.gov/vuln/detail/CVE-2019-20908)', 
'[CVE-2020-25656](https://nvd.nist.gov/vuln/detail/CVE-2020-25656)']

### Low
  
curl - ['[CVE-2020-8284](https://nvd.nist.gov/vuln/detail/CVE-2020-8284)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-esx', 'linux', 'linux-secure', 'linux-aws'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
curl-7.61.1-9.ph3.x86_64.rpm | size : 128K , sha256 : 2bfdd9b8155362f75fb33237564325f86eb765a532194b70131d929e4131e3ab ,
 build time : Wed, 09 Dec 2020 10:16:45 UTC
  
curl-devel-7.61.1-9.ph3.x86_64.rpm | size : 688K , sha256 : 
127e352d59fbe843c46e2fe91a68f4bbe971da165236a5abc544c436c3a044d1 , build time : Wed, 09 Dec 2020 10:16:45 UTC
  
curl-libs-7.61.1-9.ph3.x86_64.rpm | size : 264K , sha256 : 
5af51d15348e111b9bf480ae15db0c8db6cfb4da0851d300f65498e75035145d , build time : Wed, 09 Dec 2020 10:16:45 UTC
  
curl-7.61.1-9.ph3.x86_64.rpm | size : 128K , sha256 : 2bfdd9b8155362f75fb33237564325f86eb765a532194b70131d929e4131e3ab ,
 build time : Wed, 09 Dec 2020 10:16:45 UTC
  
curl-devel-7.61.1-9.ph3.x86_64.rpm | size : 688K , sha256 : 
127e352d59fbe843c46e2fe91a68f4bbe971da165236a5abc544c436c3a044d1 , build time : Wed, 09 Dec 2020 10:16:45 UTC
  
curl-libs-7.61.1-9.ph3.x86_64.rpm | size : 264K , sha256 : 
5af51d15348e111b9bf480ae15db0c8db6cfb4da0851d300f65498e75035145d , build time : Wed, 09 Dec 2020 10:16:45 UTC
  
linux-rt-4.19.160-1.ph3.x86_64.rpm | size : 21M , sha256 : 
0d8099e08c379dc8309821a298a258936d6c4f5197aab1e3dd0a009b0d2b3bf4 , build time : Wed, 09 Dec 2020 10:51:59 UTC
  
linux-rt-docs-4.19.160-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
2ad2e13a30ca48417a3444da92d057c84f1388ae2e4a64aee1a19d71f81657a7 , build time : Wed, 09 Dec 2020 10:51:59 UTC
  
linux-rt-devel-4.19.160-1.ph3.x86_64.rpm | size : 13M , sha256 : 
967ee3a4a8ee62d3462df43397236f5ac752b3eb2dbf604e3024cc143027c6d4 , build time : Wed, 09 Dec 2020 10:51:59 UTC
  
linux-rt-4.19.160-1.ph3.x86_64.rpm | size : 21M , sha256 : 
0d8099e08c379dc8309821a298a258936d6c4f5197aab1e3dd0a009b0d2b3bf4 , build time : Wed, 09 Dec 2020 10:51:59 UTC
  
linux-rt-docs-4.19.160-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
2ad2e13a30ca48417a3444da92d057c84f1388ae2e4a64aee1a19d71f81657a7 , build time : Wed, 09 Dec 2020 10:51:59 UTC
  
linux-rt-devel-4.19.160-1.ph3.x86_64.rpm | size : 13M , sha256 : 
967ee3a4a8ee62d3462df43397236f5ac752b3eb2dbf604e3024cc143027c6d4 , build time : Wed, 09 Dec 2020 10:51:59 UTC
  
linux-esx-4.19.160-1.ph3.x86_64.rpm | size : 11M , sha256 : 
8214e9cd25dc0c86596d4cdd38375337227d2eb80a89ed82ba5f6a5cfcc8baf9 , build time : Wed, 09 Dec 2020 11:52:07 UTC
  
linux-esx-docs-4.19.160-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
4e22e1f137bb8a88db22ea2755097a148707b82d796d26cf1d4f4b10ed0c2cf8 , build time : Wed, 09 Dec 2020 10:48:46 UTC
  
linux-esx-devel-4.19.160-1.ph3.x86_64.rpm | size : 12M , sha256 : 
605b4a940c58b194ceef47015b877f7c2da64ed70ed22146db5d987ddd77e859 , build time : Wed, 09 Dec 2020 10:48:46 UTC
  
linux-esx-hmacgen-4.19.160-1.ph3.x86_64.rpm | size : 36K , sha256 : 
18670ce7c6e532d8ffe6898c4f652f2dce99ea356545d7c3aa954a96941b0df9 , build time : Wed, 09 Dec 2020 10:48:46 UTC
  
linux-esx-4.19.160-1.ph3.x86_64.rpm | size : 11M , sha256 : 
8214e9cd25dc0c86596d4cdd38375337227d2eb80a89ed82ba5f6a5cfcc8baf9 , build time : Wed, 09 Dec 2020 11:52:07 UTC
  
linux-esx-docs-4.19.160-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
4e22e1f137bb8a88db22ea2755097a148707b82d796d26cf1d4f4b10ed0c2cf8 , build time : Wed, 09 Dec 2020 10:48:46 UTC
  
linux-esx-devel-4.19.160-1.ph3.x86_64.rpm | size : 12M , sha256 : 
605b4a940c58b194ceef47015b877f7c2da64ed70ed22146db5d987ddd77e859 , build time : Wed, 09 Dec 2020 10:48:46 UTC
  
linux-esx-hmacgen-4.19.160-1.ph3.x86_64.rpm | size : 36K , sha256 : 
18670ce7c6e532d8ffe6898c4f652f2dce99ea356545d7c3aa954a96941b0df9 , build time : Wed, 09 Dec 2020 10:48:46 UTC
  
linux-aws-4.19.160-2.ph3.x86_64.rpm | size : 17M , sha256 : 
59087d29e980d6ed4d9eb64449f23c728fd084d54600c2b22687e4d75f3351ba , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-hmacgen-4.19.160-2.ph3.x86_64.rpm | size : 40K , sha256 : 
e014ba92b82d7cbf9d762542aae18208fd41420f301f9d979d9671bcdbb50a83 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-aws-docs-4.19.160-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
f6d9f6fcc02969715933bed440362d719d9f9fb478c790adadbb5c4d70c16696 , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-secure-devel-4.19.160-2.ph3.x86_64.rpm | size : 13M , sha256 : 
b31e16f48b043acdb2f877594dc39ece98945e32618280ccbccaa826e26446d4 , build time : Mon, 14 Dec 2020 03:00:33 UTC
  
linux-4.19.160-2.ph3.x86_64.rpm | size : 22M , sha256 : 59359de811bf366522d9e0d60b92d3fc9adeafcd1354db4a8bd55b2964a5c987
 , build time : Wed, 09 Dec 2020 11:52:32 UTC
  
linux-aws-oprofile-4.19.160-2.ph3.x86_64.rpm | size : 36K , sha256 : 
ea410d62afa5891dc06b8f5b4c68c0985d948ead3f7349ef8d11f6c2f50d7957 , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-drivers-gpu-4.19.160-2.ph3.x86_64.rpm | size : 1.5M , sha256 : 
ba461b9031ac41516ed0e2995ec0abd0271003302c373c04d3f4b5ebad81b0c1 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-aws-devel-4.19.160-2.ph3.x86_64.rpm | size : 16M , sha256 : 
624d3b94710ce41aee0f8fb8cc8537a4325ffabdebe4590f27439faf21969089 , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-drivers-intel-sgx-4.19.160-2.ph3.x86_64.rpm | size : 48K , sha256 : 
361d7aa3f41989ebe56c426720818561b248067735c0a05e0118b5bea516992c , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-drivers-sound-4.19.160-2.ph3.x86_64.rpm | size : 540K , sha256 : 
c38539a09f31fdef234d7ef36a9acc5640752a81412d4a9da0a933c93dc5f680 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-docs-4.19.160-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
16e6750f783de100abab9dc2513adffebbeaec4592dd8edc26e69f5caa0dab6f , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-aws-hmacgen-4.19.160-2.ph3.x86_64.rpm | size : 24K , sha256 : 
10b4ed8e409b9a3b060dfdfe45debcac5ecfa3eed3a80605d2e87c0bef828bbf , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-secure-hmacgen-4.19.160-2.ph3.x86_64.rpm | size : 28K , sha256 : 
d3a4ae9ba9d340cf35e224c9dc9c015e1f4b8e3fa8bdf34a6116615eb45069df , build time : Mon, 14 Dec 2020 03:00:33 UTC
  
linux-aws-drivers-gpu-4.19.160-2.ph3.x86_64.rpm | size : 1.5M , sha256 : 
ef2faeba012141069de9bfc1903b5bbe4a15616254a394ad0ce7d5b7ca8074bb , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-tools-4.19.160-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
dd9a5da759a9fca5618c96609db98f2de5096634a69ed11dbc5b53380499f830 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-python3-perf-4.19.160-2.ph3.x86_64.rpm | size : 160K , sha256 : 
310f1ca31d277a673688c106531aebd250b8bf89251145aee4ebf48656260961 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-aws-sound-4.19.160-2.ph3.x86_64.rpm | size : 244K , sha256 : 
2301bb28a310bbf47d8cb3f7cd9d9df2632e2f273d9ddaf0da34fb73f08ab087 , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-secure-lkcm-4.19.160-2.ph3.x86_64.rpm | size : 32K , sha256 : 
5dc0172a425b84ca92a9df105323d44d15e3a4b64a0873eaade0539ac5b5ce98 , build time : Mon, 14 Dec 2020 03:00:33 UTC
  
linux-secure-docs-4.19.160-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
2d48a8750bdeb0143a6b6b4a2b66be1a640fa304eaf729f42ee01303d622b6bc , build time : Mon, 14 Dec 2020 03:00:33 UTC
  
linux-oprofile-4.19.160-2.ph3.x86_64.rpm | size : 56K , sha256 : 
53a2e3d318adf46aedd66838571110217419749e3588b49cd0b01e360ffb81f6 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-devel-4.19.160-2.ph3.x86_64.rpm | size : 13M , sha256 : 
fe97eb9307520b807c5c19257c0cbe5fbd66e16884f8a273397baef823bc0d60 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-secure-4.19.160-2.ph3.x86_64.rpm | size : 23M , sha256 : 
7792df4150070b58bef190c236fb1e84d26e7df23a9caddf963497dba3b15f5b , build time : Mon, 14 Dec 2020 03:49:40 UTC
  
linux-aws-4.19.160-2.ph3.x86_64.rpm | size : 17M , sha256 : 
59087d29e980d6ed4d9eb64449f23c728fd084d54600c2b22687e4d75f3351ba , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-hmacgen-4.19.160-2.ph3.x86_64.rpm | size : 40K , sha256 : 
e014ba92b82d7cbf9d762542aae18208fd41420f301f9d979d9671bcdbb50a83 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-aws-docs-4.19.160-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
f6d9f6fcc02969715933bed440362d719d9f9fb478c790adadbb5c4d70c16696 , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-secure-devel-4.19.160-2.ph3.x86_64.rpm | size : 13M , sha256 : 
b31e16f48b043acdb2f877594dc39ece98945e32618280ccbccaa826e26446d4 , build time : Mon, 14 Dec 2020 03:00:33 UTC
  
linux-4.19.160-2.ph3.x86_64.rpm | size : 22M , sha256 : 59359de811bf366522d9e0d60b92d3fc9adeafcd1354db4a8bd55b2964a5c987
 , build time : Wed, 09 Dec 2020 11:52:32 UTC
  
linux-aws-oprofile-4.19.160-2.ph3.x86_64.rpm | size : 36K , sha256 : 
ea410d62afa5891dc06b8f5b4c68c0985d948ead3f7349ef8d11f6c2f50d7957 , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-drivers-gpu-4.19.160-2.ph3.x86_64.rpm | size : 1.5M , sha256 : 
ba461b9031ac41516ed0e2995ec0abd0271003302c373c04d3f4b5ebad81b0c1 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-aws-devel-4.19.160-2.ph3.x86_64.rpm | size : 16M , sha256 : 
624d3b94710ce41aee0f8fb8cc8537a4325ffabdebe4590f27439faf21969089 , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-drivers-intel-sgx-4.19.160-2.ph3.x86_64.rpm | size : 48K , sha256 : 
361d7aa3f41989ebe56c426720818561b248067735c0a05e0118b5bea516992c , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-drivers-sound-4.19.160-2.ph3.x86_64.rpm | size : 540K , sha256 : 
c38539a09f31fdef234d7ef36a9acc5640752a81412d4a9da0a933c93dc5f680 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-docs-4.19.160-2.ph3.x86_64.rpm | size : 8.3M , sha256 : 
16e6750f783de100abab9dc2513adffebbeaec4592dd8edc26e69f5caa0dab6f , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-aws-hmacgen-4.19.160-2.ph3.x86_64.rpm | size : 24K , sha256 : 
10b4ed8e409b9a3b060dfdfe45debcac5ecfa3eed3a80605d2e87c0bef828bbf , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-secure-hmacgen-4.19.160-2.ph3.x86_64.rpm | size : 28K , sha256 : 
d3a4ae9ba9d340cf35e224c9dc9c015e1f4b8e3fa8bdf34a6116615eb45069df , build time : Mon, 14 Dec 2020 03:00:33 UTC
  
linux-aws-drivers-gpu-4.19.160-2.ph3.x86_64.rpm | size : 1.5M , sha256 : 
ef2faeba012141069de9bfc1903b5bbe4a15616254a394ad0ce7d5b7ca8074bb , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-tools-4.19.160-2.ph3.x86_64.rpm | size : 9.8M , sha256 : 
dd9a5da759a9fca5618c96609db98f2de5096634a69ed11dbc5b53380499f830 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-python3-perf-4.19.160-2.ph3.x86_64.rpm | size : 160K , sha256 : 
310f1ca31d277a673688c106531aebd250b8bf89251145aee4ebf48656260961 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-aws-sound-4.19.160-2.ph3.x86_64.rpm | size : 244K , sha256 : 
2301bb28a310bbf47d8cb3f7cd9d9df2632e2f273d9ddaf0da34fb73f08ab087 , build time : Mon, 14 Dec 2020 03:02:32 UTC
  
linux-secure-lkcm-4.19.160-2.ph3.x86_64.rpm | size : 32K , sha256 : 
5dc0172a425b84ca92a9df105323d44d15e3a4b64a0873eaade0539ac5b5ce98 , build time : Mon, 14 Dec 2020 03:00:33 UTC
  
linux-secure-docs-4.19.160-2.ph3.x86_64.rpm | size : 8.2M , sha256 : 
2d48a8750bdeb0143a6b6b4a2b66be1a640fa304eaf729f42ee01303d622b6bc , build time : Mon, 14 Dec 2020 03:00:33 UTC
  
linux-oprofile-4.19.160-2.ph3.x86_64.rpm | size : 56K , sha256 : 
53a2e3d318adf46aedd66838571110217419749e3588b49cd0b01e360ffb81f6 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-devel-4.19.160-2.ph3.x86_64.rpm | size : 13M , sha256 : 
fe97eb9307520b807c5c19257c0cbe5fbd66e16884f8a273397baef823bc0d60 , build time : Wed, 09 Dec 2020 10:57:50 UTC
  
linux-secure-4.19.160-2.ph3.x86_64.rpm | size : 23M , sha256 : 
7792df4150070b58bef190c236fb1e84d26e7df23a9caddf963497dba3b15f5b , build time : Mon, 14 Dec 2020 03:49:40 UTC
  
linux-secure-docs-4.19.160-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
20afaa1783c0d18b3fb8f12d0bdbe2abdb04aa140360cd54250eba70b500678f , build time : Wed, 09 Dec 2020 10:52:13 UTC
  
linux-secure-lkcm-4.19.160-1.ph3.x86_64.rpm | size : 32K , sha256 : 
f47f32f95d0185d0334da5653bcfb5ced42acee4ae54ddcad2954b80d706321b , build time : Wed, 09 Dec 2020 10:52:13 UTC
  
linux-secure-4.19.160-1.ph3.x86_64.rpm | size : 23M , sha256 : 
a1db4e736aa067cf7b9e0e7793a1b6022731e24a36e2d1c9db4ede5b9486c361 , build time : Wed, 09 Dec 2020 11:53:28 UTC
  
linux-secure-devel-4.19.160-1.ph3.x86_64.rpm | size : 13M , sha256 : 
4cbc01e03cd6a7b35da9b76096524f66cec74682a8eb62fe0c87b1c639e9d9c6 , build time : Wed, 09 Dec 2020 10:52:13 UTC
  
linux-secure-hmacgen-4.19.160-1.ph3.x86_64.rpm | size : 28K , sha256 : 
a90c31b18bb7c0cf0c84a7615749d63747a0160b46e0454460d2a19f1f644c56 , build time : Wed, 09 Dec 2020 10:52:13 UTC
  
linux-secure-docs-4.19.160-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
20afaa1783c0d18b3fb8f12d0bdbe2abdb04aa140360cd54250eba70b500678f , build time : Wed, 09 Dec 2020 10:52:13 UTC
  
linux-secure-lkcm-4.19.160-1.ph3.x86_64.rpm | size : 32K , sha256 : 
f47f32f95d0185d0334da5653bcfb5ced42acee4ae54ddcad2954b80d706321b , build time : Wed, 09 Dec 2020 10:52:13 UTC
  
linux-secure-4.19.160-1.ph3.x86_64.rpm | size : 23M , sha256 : 
a1db4e736aa067cf7b9e0e7793a1b6022731e24a36e2d1c9db4ede5b9486c361 , build time : Wed, 09 Dec 2020 11:53:28 UTC
  
linux-secure-devel-4.19.160-1.ph3.x86_64.rpm | size : 13M , sha256 : 
4cbc01e03cd6a7b35da9b76096524f66cec74682a8eb62fe0c87b1c639e9d9c6 , build time : Wed, 09 Dec 2020 10:52:13 UTC
  
linux-secure-hmacgen-4.19.160-1.ph3.x86_64.rpm | size : 28K , sha256 : 
a90c31b18bb7c0cf0c84a7615749d63747a0160b46e0454460d2a19f1f644c56 , build time : Wed, 09 Dec 2020 10:52:13 UTC
  
linux-aws-docs-4.19.160-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
02920d7dd0e6b1a77c12a95aabaa6b47ecf0c67a62cecebb0d24e681477858fc , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-sound-4.19.160-1.ph3.x86_64.rpm | size : 244K , sha256 : 
735b1de804c0497d3dba41cf09510c73353a05f2f8162e7bcc4c382bc7bbb661 , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-4.19.160-1.ph3.x86_64.rpm | size : 17M , sha256 : 
18f05a133cf0f89afaa789bb773162d3ff17030c0001249361a5ef119ad2c2ba , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-hmacgen-4.19.160-1.ph3.x86_64.rpm | size : 20K , sha256 : 
b82cf90e79de42050bc9562f231129f4e5d054a50ee481494c45d4efa7ed4676 , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-oprofile-4.19.160-1.ph3.x86_64.rpm | size : 36K , sha256 : 
7082a7085a2d33d1b54886bb0ae9dc96ceba53bf844033481f039fe71c9f6873 , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-devel-4.19.160-1.ph3.x86_64.rpm | size : 16M , sha256 : 
a7ff108104a1abc64bb6a6c5d8464df6ea1f819a19346a05b8b7e15cc786022b , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-drivers-gpu-4.19.160-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
fa4d841a7a56934df3b24c35a279d877d43c3c17dd55099933ad0338e5ca2526 , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-docs-4.19.160-1.ph3.x86_64.rpm | size : 8.2M , sha256 : 
02920d7dd0e6b1a77c12a95aabaa6b47ecf0c67a62cecebb0d24e681477858fc , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-sound-4.19.160-1.ph3.x86_64.rpm | size : 244K , sha256 : 
735b1de804c0497d3dba41cf09510c73353a05f2f8162e7bcc4c382bc7bbb661 , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-4.19.160-1.ph3.x86_64.rpm | size : 17M , sha256 : 
18f05a133cf0f89afaa789bb773162d3ff17030c0001249361a5ef119ad2c2ba , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-hmacgen-4.19.160-1.ph3.x86_64.rpm | size : 20K , sha256 : 
b82cf90e79de42050bc9562f231129f4e5d054a50ee481494c45d4efa7ed4676 , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-oprofile-4.19.160-1.ph3.x86_64.rpm | size : 36K , sha256 : 
7082a7085a2d33d1b54886bb0ae9dc96ceba53bf844033481f039fe71c9f6873 , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-devel-4.19.160-1.ph3.x86_64.rpm | size : 16M , sha256 : 
a7ff108104a1abc64bb6a6c5d8464df6ea1f819a19346a05b8b7e15cc786022b , build time : Wed, 09 Dec 2020 10:53:14 UTC
  
linux-aws-drivers-gpu-4.19.160-1.ph3.x86_64.rpm | size : 1.5M , sha256 : 
fa4d841a7a56934df3b24c35a279d877d43c3c17dd55099933ad0338e5ca2526 , build time : Wed, 09 Dec 2020 10:53:14 UTC
