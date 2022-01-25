



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0242
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-05-06
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'glibc', 'linux-secure', 'ruby', 'linux-esx', 'linux', 'openldap'] packages of Photon OS have 
been released.
## Affected Packages

### Important
  
ruby - ['[CVE-2020-10663](https://nvd.nist.gov/vuln/detail/CVE-2020-10663)']
  
openldap - ['[CVE-2020-12243](https://nvd.nist.gov/vuln/detail/CVE-2020-12243)']

### Moderate
  
linux-aws - ['[CVE-2020-10711](https://nvd.nist.gov/vuln/detail/CVE-2020-10711)']
  
glibc - ['[CVE-2016-10739](https://nvd.nist.gov/vuln/detail/CVE-2016-10739)', 
'[CVE-2020-10029](https://nvd.nist.gov/vuln/detail/CVE-2020-10029)']
  
linux-secure - ['[CVE-2020-10711](https://nvd.nist.gov/vuln/detail/CVE-2020-10711)']
  
ruby - ['[CVE-2020-10933](https://nvd.nist.gov/vuln/detail/CVE-2020-10933)']
  
linux-esx - ['[CVE-2020-10711](https://nvd.nist.gov/vuln/detail/CVE-2020-10711)']
  
linux - ['[CVE-2020-10711](https://nvd.nist.gov/vuln/detail/CVE-2020-10711)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'glibc', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for
 taking effect.
## Updated Packages Information
  
linux-aws-oprofile-4.9.221-2.ph2.x86_64.rpm | size : 40K , sha256 : 
d1b5a42f7133f675d5b675a8a16939e05fd2d4d7651dfbc865530599e6e2bc53 , build time : Tue, 12 May 2020 21:10:44 UTC
  
linux-aws-4.9.221-2.ph2.x86_64.rpm | size : 17M , sha256 : 
f6dd3061bb5dd2ec17f77dff59a330a55a5c30df02d4bb6dcf97abbd65d0f553 , build time : Tue, 12 May 2020 21:10:44 UTC
  
linux-aws-docs-4.9.221-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a897854c39aa2ecb2af9710d756e302734591d9341e6be08ab05f644c8c6f576 , build time : Tue, 12 May 2020 21:10:44 UTC
  
linux-aws-drivers-gpu-4.9.221-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a904784f344e04ed41be262eeac984229bea26c85db1d196595290a669253f00 , build time : Tue, 12 May 2020 21:10:44 UTC
  
linux-aws-sound-4.9.221-2.ph2.x86_64.rpm | size : 268K , sha256 : 
8084a44a2d2d22f27260cab601af8d44318d1e2be3516c528bdefa25bcb6748f , build time : Tue, 12 May 2020 21:10:44 UTC
  
linux-aws-devel-4.9.221-2.ph2.x86_64.rpm | size : 11M , sha256 : 
62236c3632e0723ffd46d16fbcde4c455d1ee669dfacba6bc21017311a0ea29a , build time : Tue, 12 May 2020 21:10:44 UTC
  
glibc-iconv-2.26-17.ph2.x86_64.rpm | size : 2.6M , sha256 : 
1a359cc070776389df34fc3407a1e840db0da004ed2a29ceca29236182663459 , build time : Tue, 12 May 2020 20:29:01 UTC
  
glibc-lang-2.26-17.ph2.x86_64.rpm | size : 1.4M , sha256 : 
e900073cadfdb5825a1391747465baefca802a8deb7cccb9a749644200bbac12 , build time : Tue, 12 May 2020 20:29:01 UTC
  
glibc-nscd-2.26-17.ph2.x86_64.rpm | size : 80K , sha256 : 
f5499d72fa64832a819baecc701163e7d59656188fbad18ed2645f2d836d24c8 , build time : Tue, 12 May 2020 20:29:01 UTC
  
glibc-2.26-17.ph2.x86_64.rpm | size : 3.5M , sha256 : b737845b4547283fdb325cb92415c024a0b0e51df45309d351043e2c7063650a ,
 build time : Tue, 12 May 2020 20:29:01 UTC
  
glibc-devel-2.26-17.ph2.x86_64.rpm | size : 3.0M , sha256 : 
fa2b732c52c2c1fa8f34275ddce666217f0fe723d136dced03557bd8dadb3032 , build time : Tue, 12 May 2020 20:29:01 UTC
  
glibc-tools-2.26-17.ph2.x86_64.rpm | size : 392K , sha256 : 
d11d0075d39db82924c4a7ec94143850ebcc39154eb540c52f1e05d458de9b1f , build time : Tue, 12 May 2020 20:29:01 UTC
  
glibc-i18n-2.26-17.ph2.x86_64.rpm | size : 3.4M , sha256 : 
e28ad2de14f1098f97d9597aacff9e88abc73147db09354cb0684c885450121b , build time : Tue, 12 May 2020 20:29:01 UTC
  
linux-secure-docs-4.9.221-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
22683add8124ac3721464e27e971c0f0212e412f3196a9c8c0c78abd27a30121 , build time : Tue, 12 May 2020 21:06:52 UTC
  
linux-secure-lkcm-4.9.221-2.ph2.x86_64.rpm | size : 28K , sha256 : 
1c9e83394fee66a53e0a6fbfec6bfa49428eb5564201be843e8a575f1fd03a99 , build time : Tue, 12 May 2020 21:06:52 UTC
  
linux-secure-devel-4.9.221-2.ph2.x86_64.rpm | size : 11M , sha256 : 
b2a3b6ca351ab75a2848a1c849907a9b76d5c0ba29a4bbb3b9db97b24d8ec316 , build time : Tue, 12 May 2020 21:06:52 UTC
  
linux-secure-4.9.221-2.ph2.x86_64.rpm | size : 22M , sha256 : 
c8b1f4496252758aeef64138964e482d2d262a94c9db23673b724af37455cb55 , build time : Tue, 12 May 2020 22:12:41 UTC
  
ruby-2.5.8-1.ph2.x86_64.rpm | size : 9.4M , sha256 : 78e14a2ac3df8370ec8575653f25ecf8ea5b070874da604f1c43c9a0e8501260 , 
build time : Tue, 12 May 2020 20:46:14 UTC
  
ruby-2.5.8-1.ph2.x86_64.rpm | size : 9.4M , sha256 : 78e14a2ac3df8370ec8575653f25ecf8ea5b070874da604f1c43c9a0e8501260 , 
build time : Tue, 12 May 2020 20:46:14 UTC
  
linux-esx-4.9.221-3.ph2.x86_64.rpm | size : 8.9M , sha256 : 
888561047ce6e84987d57f41a604a0593451fa0f38d20fefd8d4f0b0270c5f95 , build time : Tue, 12 May 2020 22:12:26 UTC
  
linux-esx-docs-4.9.221-3.ph2.x86_64.rpm | size : 7.3M , sha256 : 
6861b82616673821553929731dbeee2239e445fe05cfaee8143d8b3d4a96b543 , build time : Tue, 12 May 2020 21:05:33 UTC
  
linux-esx-devel-4.9.221-3.ph2.x86_64.rpm | size : 11M , sha256 : 
b8b1e195022965a7a39d34a75471541720318add57fa1480eba715233bb301fd , build time : Tue, 12 May 2020 21:05:33 UTC
  
linux-aws-oprofile-4.9.221-2.ph2.x86_64.rpm | size : 40K , sha256 : 
d1b5a42f7133f675d5b675a8a16939e05fd2d4d7651dfbc865530599e6e2bc53 , build time : Tue, 12 May 2020 21:10:44 UTC
  
linux-oprofile-4.9.221-2.ph2.x86_64.rpm | size : 52K , sha256 : 
6d52ba239fe80f030931919f45453f41a8f8ceb847ab75094dd8a7894314aa50 , build time : Tue, 12 May 2020 21:11:38 UTC
  
linux-aws-4.9.221-2.ph2.x86_64.rpm | size : 17M , sha256 : 
f6dd3061bb5dd2ec17f77dff59a330a55a5c30df02d4bb6dcf97abbd65d0f553 , build time : Tue, 12 May 2020 21:10:44 UTC
  
linux-secure-devel-4.9.221-2.ph2.x86_64.rpm | size : 11M , sha256 : 
b2a3b6ca351ab75a2848a1c849907a9b76d5c0ba29a4bbb3b9db97b24d8ec316 , build time : Tue, 12 May 2020 21:06:52 UTC
  
linux-drivers-gpu-4.9.221-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
61f342676c8d9f701cb70c8e445520947ce33a03f87252a8ab8acd209b145e18 , build time : Tue, 12 May 2020 21:11:38 UTC
  
linux-sound-4.9.221-2.ph2.x86_64.rpm | size : 272K , sha256 : 
cb0517a0d5a2c9a56f1eb2a6efc8622016be7d0befbbce349f04b4fb0d0277bd , build time : Tue, 12 May 2020 21:11:38 UTC
  
linux-secure-lkcm-4.9.221-2.ph2.x86_64.rpm | size : 28K , sha256 : 
1c9e83394fee66a53e0a6fbfec6bfa49428eb5564201be843e8a575f1fd03a99 , build time : Tue, 12 May 2020 21:06:52 UTC
  
linux-secure-4.9.221-2.ph2.x86_64.rpm | size : 22M , sha256 : 
c8b1f4496252758aeef64138964e482d2d262a94c9db23673b724af37455cb55 , build time : Tue, 12 May 2020 22:12:41 UTC
  
linux-secure-docs-4.9.221-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
22683add8124ac3721464e27e971c0f0212e412f3196a9c8c0c78abd27a30121 , build time : Tue, 12 May 2020 21:06:52 UTC
  
linux-aws-drivers-gpu-4.9.221-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
a904784f344e04ed41be262eeac984229bea26c85db1d196595290a669253f00 , build time : Tue, 12 May 2020 21:10:44 UTC
  
linux-4.9.221-2.ph2.x86_64.rpm | size : 20M , sha256 : 4a49528c0fff57581e2c8fe833f1d212f8d1d3b11b07fec109dbcbfe2e522baa 
, build time : Tue, 12 May 2020 22:12:29 UTC
  
linux-aws-docs-4.9.221-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
a897854c39aa2ecb2af9710d756e302734591d9341e6be08ab05f644c8c6f576 , build time : Tue, 12 May 2020 21:10:44 UTC
  
linux-tools-4.9.221-2.ph2.x86_64.rpm | size : 8.3M , sha256 : 
eac2049d1381ffcc520caf702c8bbd2e558c1742b56f7d58f459802ec4fb4ea1 , build time : Tue, 12 May 2020 21:11:38 UTC
  
linux-aws-sound-4.9.221-2.ph2.x86_64.rpm | size : 268K , sha256 : 
8084a44a2d2d22f27260cab601af8d44318d1e2be3516c528bdefa25bcb6748f , build time : Tue, 12 May 2020 21:10:44 UTC
  
linux-devel-4.9.221-2.ph2.x86_64.rpm | size : 11M , sha256 : 
389091395589a24214d7679c2722fe9fc796418909e2acf1b772c08f7002db5b , build time : Tue, 12 May 2020 21:11:38 UTC
  
linux-docs-4.9.221-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
159aa8376cd56aab2749382f6773aadb0f4b0b6c51669e3fd77a46ff3c782599 , build time : Tue, 12 May 2020 21:11:38 UTC
  
linux-aws-devel-4.9.221-2.ph2.x86_64.rpm | size : 11M , sha256 : 
62236c3632e0723ffd46d16fbcde4c455d1ee669dfacba6bc21017311a0ea29a , build time : Tue, 12 May 2020 21:10:44 UTC
  
openldap-2.4.48-2.ph2.x86_64.rpm | size : 880K , sha256 : 
7405261469eb7abb3df6ddbaf92f71870c07147f5cbdd8ddb9194deebf7e740c , build time : Tue, 12 May 2020 20:42:05 UTC
