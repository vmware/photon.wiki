



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0256
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-06-27
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'pcre', 'redis', 'linux-esx', 'linux'] packages of Photon OS have been 
released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2020-13974](https://nvd.nist.gov/vuln/detail/CVE-2020-13974)', 
'[CVE-2020-29368](https://nvd.nist.gov/vuln/detail/CVE-2020-29368)']
  
linux-secure - ['[CVE-2020-13974](https://nvd.nist.gov/vuln/detail/CVE-2020-13974)', 
'[CVE-2020-29368](https://nvd.nist.gov/vuln/detail/CVE-2020-29368)']
  
redis - ['[CVE-2020-14147](https://nvd.nist.gov/vuln/detail/CVE-2020-14147)']
  
linux-esx - ['[CVE-2020-13974](https://nvd.nist.gov/vuln/detail/CVE-2020-13974)', 
'[CVE-2020-29368](https://nvd.nist.gov/vuln/detail/CVE-2020-29368)']
  
linux - ['[CVE-2020-13974](https://nvd.nist.gov/vuln/detail/CVE-2020-13974)', 
'[CVE-2020-29368](https://nvd.nist.gov/vuln/detail/CVE-2020-29368)']

### Moderate
  
linux-aws - ['[CVE-2020-12656](https://nvd.nist.gov/vuln/detail/CVE-2020-12656)', 
'[CVE-2020-10766](https://nvd.nist.gov/vuln/detail/CVE-2020-10766)', 
'[CVE-2020-10768](https://nvd.nist.gov/vuln/detail/CVE-2020-10768)', 
'[CVE-2020-0543](https://nvd.nist.gov/vuln/detail/CVE-2020-0543)', 
'[CVE-2019-20810](https://nvd.nist.gov/vuln/detail/CVE-2019-20810)', 
'[CVE-2020-10767](https://nvd.nist.gov/vuln/detail/CVE-2020-10767)']
  
linux-secure - ['[CVE-2020-12656](https://nvd.nist.gov/vuln/detail/CVE-2020-12656)', 
'[CVE-2020-10766](https://nvd.nist.gov/vuln/detail/CVE-2020-10766)', 
'[CVE-2020-10768](https://nvd.nist.gov/vuln/detail/CVE-2020-10768)', 
'[CVE-2020-0543](https://nvd.nist.gov/vuln/detail/CVE-2020-0543)', 
'[CVE-2019-20810](https://nvd.nist.gov/vuln/detail/CVE-2019-20810)', 
'[CVE-2020-10767](https://nvd.nist.gov/vuln/detail/CVE-2020-10767)']
  
pcre - ['[CVE-2020-14155](https://nvd.nist.gov/vuln/detail/CVE-2020-14155)', 
'[CVE-2017-16231](https://nvd.nist.gov/vuln/detail/CVE-2017-16231)']
  
linux-esx - ['[CVE-2020-12656](https://nvd.nist.gov/vuln/detail/CVE-2020-12656)', 
'[CVE-2020-10766](https://nvd.nist.gov/vuln/detail/CVE-2020-10766)', 
'[CVE-2020-10768](https://nvd.nist.gov/vuln/detail/CVE-2020-10768)', 
'[CVE-2020-0543](https://nvd.nist.gov/vuln/detail/CVE-2020-0543)', 
'[CVE-2019-20810](https://nvd.nist.gov/vuln/detail/CVE-2019-20810)', 
'[CVE-2020-10767](https://nvd.nist.gov/vuln/detail/CVE-2020-10767)']
  
linux - ['[CVE-2020-12656](https://nvd.nist.gov/vuln/detail/CVE-2020-12656)', 
'[CVE-2020-10766](https://nvd.nist.gov/vuln/detail/CVE-2020-10766)', 
'[CVE-2020-10768](https://nvd.nist.gov/vuln/detail/CVE-2020-10768)', 
'[CVE-2020-0543](https://nvd.nist.gov/vuln/detail/CVE-2020-0543)', 
'[CVE-2019-20810](https://nvd.nist.gov/vuln/detail/CVE-2019-20810)', 
'[CVE-2020-10767](https://nvd.nist.gov/vuln/detail/CVE-2020-10767)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-4.9.228-1.ph2.x86_64.rpm | size : 17M , sha256 : 
1c2475168a4fef60fdbb56d7c2511cd7c9bdff707b16c153e66ddc5cd412e5d2 , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-oprofile-4.9.228-1.ph2.x86_64.rpm | size : 40K , sha256 : 
327964b8a1e8e739d427ea65f067e0cfdc87e65334f1c6e22d117dc3e6e2e19d , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-sound-4.9.228-1.ph2.x86_64.rpm | size : 268K , sha256 : 
cdee5d0128cd9ff9f237520038af79a885a4f881b83f47d0536e7af73037837f , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
dd4630938db6e3bcbdb8a55b579bb7d4964e820cebf9ce378b94c58a74b50e9d , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-drivers-gpu-4.9.228-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
f6aee71502707432105476901216983fe3c8e5639118da092ccdebf30c0cdd59 , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ffcf1494a63c197b5e441dff174259e03c59f557bf70d338b0bdb76d84e4d518 , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-4.9.228-1.ph2.x86_64.rpm | size : 17M , sha256 : 
1c2475168a4fef60fdbb56d7c2511cd7c9bdff707b16c153e66ddc5cd412e5d2 , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-oprofile-4.9.228-1.ph2.x86_64.rpm | size : 40K , sha256 : 
327964b8a1e8e739d427ea65f067e0cfdc87e65334f1c6e22d117dc3e6e2e19d , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-sound-4.9.228-1.ph2.x86_64.rpm | size : 268K , sha256 : 
cdee5d0128cd9ff9f237520038af79a885a4f881b83f47d0536e7af73037837f , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
dd4630938db6e3bcbdb8a55b579bb7d4964e820cebf9ce378b94c58a74b50e9d , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-drivers-gpu-4.9.228-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
f6aee71502707432105476901216983fe3c8e5639118da092ccdebf30c0cdd59 , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ffcf1494a63c197b5e441dff174259e03c59f557bf70d338b0bdb76d84e4d518 , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-secure-lkcm-4.9.228-1.ph2.x86_64.rpm | size : 28K , sha256 : 
69e6f4ce9228489d824d506643004f767e96fd1581278790eb46e2a3a566e696 , build time : Sat, 27 Jun 2020 03:20:48 UTC
  
linux-secure-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
1fc8c480b9bf1ff5dc5669695eaf0cba45e30b82c0830cddbb770383a644d4e6 , build time : Sat, 27 Jun 2020 03:20:48 UTC
  
linux-secure-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
47a1970844c135dba132c414dbfed3779a59da193d7a2b8d6d64c215ab91210b , build time : Sat, 27 Jun 2020 03:20:48 UTC
  
linux-secure-4.9.228-1.ph2.x86_64.rpm | size : 22M , sha256 : 
f28c46f835f4d8289fdf4dca434234c555c3aadfcbe3f0aedbdddcfce78a75c4 , build time : Sat, 27 Jun 2020 04:19:14 UTC
  
linux-secure-lkcm-4.9.228-1.ph2.x86_64.rpm | size : 28K , sha256 : 
69e6f4ce9228489d824d506643004f767e96fd1581278790eb46e2a3a566e696 , build time : Sat, 27 Jun 2020 03:20:48 UTC
  
linux-secure-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
1fc8c480b9bf1ff5dc5669695eaf0cba45e30b82c0830cddbb770383a644d4e6 , build time : Sat, 27 Jun 2020 03:20:48 UTC
  
linux-secure-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
47a1970844c135dba132c414dbfed3779a59da193d7a2b8d6d64c215ab91210b , build time : Sat, 27 Jun 2020 03:20:48 UTC
  
linux-secure-4.9.228-1.ph2.x86_64.rpm | size : 22M , sha256 : 
f28c46f835f4d8289fdf4dca434234c555c3aadfcbe3f0aedbdddcfce78a75c4 , build time : Sat, 27 Jun 2020 04:19:14 UTC
  
pcre-8.44-1.ph2.x86_64.rpm | size : 300K , sha256 : 1d0587de1321d2f4a3d124a1066df70a3851a331788ccfc6dc4962d542dd6b3f , 
build time : Sat, 27 Jun 2020 02:53:36 UTC
  
pcre-libs-8.44-1.ph2.x86_64.rpm | size : 104K , sha256 : 
7d3a23faed31784e9bcc65bb33f7f5033f6e6ff5b68b80918ca68ce1c3ff1d95 , build time : Sat, 27 Jun 2020 02:53:36 UTC
  
pcre-devel-8.44-1.ph2.x86_64.rpm | size : 756K , sha256 : 
34ab42e73b25720b1434be06f13e377c6659bf9ee2a3f3650d9f62b9fd741ed6 , build time : Sat, 27 Jun 2020 02:53:36 UTC
  
redis-4.0.14-2.ph2.x86_64.rpm | size : 2.5M , sha256 : 7f931b64b91c7a52a91135cd840721c34c6713033f7e464f472ae319a1052a0e 
, build time : Sat, 27 Jun 2020 02:54:48 UTC
  
linux-esx-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c458a5e1366b01590ef93c47d69704688ef4a17a1af1c0f13afc797d7dd61789 , build time : Sat, 27 Jun 2020 03:18:23 UTC
  
linux-esx-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bbb269d8f1fbfd73bf4c0c160f2b6c194d8450028359c6fb62bd55740c532511 , build time : Sat, 27 Jun 2020 03:18:23 UTC
  
linux-esx-4.9.228-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
bc1ad83a11827331b965c2a7dfc441c1dac771be6ff20921b3ce827d24c25bff , build time : Sat, 27 Jun 2020 04:18:55 UTC
  
linux-esx-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c458a5e1366b01590ef93c47d69704688ef4a17a1af1c0f13afc797d7dd61789 , build time : Sat, 27 Jun 2020 03:18:23 UTC
  
linux-esx-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bbb269d8f1fbfd73bf4c0c160f2b6c194d8450028359c6fb62bd55740c532511 , build time : Sat, 27 Jun 2020 03:18:23 UTC
  
linux-esx-4.9.228-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
bc1ad83a11827331b965c2a7dfc441c1dac771be6ff20921b3ce827d24c25bff , build time : Sat, 27 Jun 2020 04:18:55 UTC
  
linux-aws-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
dd4630938db6e3bcbdb8a55b579bb7d4964e820cebf9ce378b94c58a74b50e9d , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-secure-lkcm-4.9.228-1.ph2.x86_64.rpm | size : 28K , sha256 : 
69e6f4ce9228489d824d506643004f767e96fd1581278790eb46e2a3a566e696 , build time : Sat, 27 Jun 2020 03:20:48 UTC
  
linux-oprofile-4.9.228-1.ph2.x86_64.rpm | size : 52K , sha256 : 
a359c9b4034ba55a8f92f04bda88ef1dd056fda53c3ddca51a788d786529fc53 , build time : Sat, 27 Jun 2020 03:23:57 UTC
  
linux-secure-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
47a1970844c135dba132c414dbfed3779a59da193d7a2b8d6d64c215ab91210b , build time : Sat, 27 Jun 2020 03:20:48 UTC
  
linux-aws-oprofile-4.9.228-1.ph2.x86_64.rpm | size : 40K , sha256 : 
327964b8a1e8e739d427ea65f067e0cfdc87e65334f1c6e22d117dc3e6e2e19d , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-sound-4.9.228-1.ph2.x86_64.rpm | size : 268K , sha256 : 
cdee5d0128cd9ff9f237520038af79a885a4f881b83f47d0536e7af73037837f , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bdc00abc780ef612ea8ecf3d56a04d5b678822a800e4704ad2a72d4511ff8dbd , build time : Sat, 27 Jun 2020 03:23:57 UTC
  
linux-esx-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bbb269d8f1fbfd73bf4c0c160f2b6c194d8450028359c6fb62bd55740c532511 , build time : Sat, 27 Jun 2020 03:18:23 UTC
  
linux-4.9.228-1.ph2.x86_64.rpm | size : 20M , sha256 : 53419fbc4f3006b63bb7a42152dd1d13454e92f4c9cd4c79fe8d072e216fd935 
, build time : Sat, 27 Jun 2020 04:18:58 UTC
  
linux-aws-4.9.228-1.ph2.x86_64.rpm | size : 17M , sha256 : 
1c2475168a4fef60fdbb56d7c2511cd7c9bdff707b16c153e66ddc5cd412e5d2 , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-secure-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
1fc8c480b9bf1ff5dc5669695eaf0cba45e30b82c0830cddbb770383a644d4e6 , build time : Sat, 27 Jun 2020 03:20:48 UTC
  
linux-secure-4.9.228-1.ph2.x86_64.rpm | size : 22M , sha256 : 
f28c46f835f4d8289fdf4dca434234c555c3aadfcbe3f0aedbdddcfce78a75c4 , build time : Sat, 27 Jun 2020 04:19:14 UTC
  
linux-sound-4.9.228-1.ph2.x86_64.rpm | size : 272K , sha256 : 
3ade5418d065b7419e7cbc9c15d0462f03166f2f7e723e630fe9ff62f5bc1552 , build time : Sat, 27 Jun 2020 03:23:57 UTC
  
linux-tools-4.9.228-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
7e12faada2b2df068126e80a6058377e75df1c6a0a695417b339ab68301fd832 , build time : Sat, 27 Jun 2020 03:23:57 UTC
  
linux-drivers-gpu-4.9.228-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
95864ed059e4c17802f072cd84c8f350c88785cf6258cb1a5ce4c12e3d0e0b7f , build time : Sat, 27 Jun 2020 03:23:57 UTC
  
linux-aws-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ffcf1494a63c197b5e441dff174259e03c59f557bf70d338b0bdb76d84e4d518 , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-esx-4.9.228-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
bc1ad83a11827331b965c2a7dfc441c1dac771be6ff20921b3ce827d24c25bff , build time : Sat, 27 Jun 2020 04:18:55 UTC
  
linux-api-headers-4.9.228-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
65c00c62df301a823f36c4059e41968c8bc6ff1adfb29ee25bf4e27f369c4058 , build time : Sat, 27 Jun 2020 02:47:50 UTC
  
linux-esx-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c458a5e1366b01590ef93c47d69704688ef4a17a1af1c0f13afc797d7dd61789 , build time : Sat, 27 Jun 2020 03:18:23 UTC
  
linux-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8722b351aa7c138d24b7ff58d93598342a668df10aa3265f45f9a587407bb5b3 , build time : Sat, 27 Jun 2020 03:23:57 UTC
  
linux-aws-drivers-gpu-4.9.228-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
f6aee71502707432105476901216983fe3c8e5639118da092ccdebf30c0cdd59 , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
dd4630938db6e3bcbdb8a55b579bb7d4964e820cebf9ce378b94c58a74b50e9d , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-secure-lkcm-4.9.228-1.ph2.x86_64.rpm | size : 28K , sha256 : 
69e6f4ce9228489d824d506643004f767e96fd1581278790eb46e2a3a566e696 , build time : Sat, 27 Jun 2020 03:20:48 UTC
  
linux-oprofile-4.9.228-1.ph2.x86_64.rpm | size : 52K , sha256 : 
a359c9b4034ba55a8f92f04bda88ef1dd056fda53c3ddca51a788d786529fc53 , build time : Sat, 27 Jun 2020 03:23:57 UTC
  
linux-secure-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
47a1970844c135dba132c414dbfed3779a59da193d7a2b8d6d64c215ab91210b , build time : Sat, 27 Jun 2020 03:20:48 UTC
  
linux-aws-oprofile-4.9.228-1.ph2.x86_64.rpm | size : 40K , sha256 : 
327964b8a1e8e739d427ea65f067e0cfdc87e65334f1c6e22d117dc3e6e2e19d , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-aws-sound-4.9.228-1.ph2.x86_64.rpm | size : 268K , sha256 : 
cdee5d0128cd9ff9f237520038af79a885a4f881b83f47d0536e7af73037837f , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bdc00abc780ef612ea8ecf3d56a04d5b678822a800e4704ad2a72d4511ff8dbd , build time : Sat, 27 Jun 2020 03:23:57 UTC
  
linux-esx-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
bbb269d8f1fbfd73bf4c0c160f2b6c194d8450028359c6fb62bd55740c532511 , build time : Sat, 27 Jun 2020 03:18:23 UTC
  
linux-4.9.228-1.ph2.x86_64.rpm | size : 20M , sha256 : 53419fbc4f3006b63bb7a42152dd1d13454e92f4c9cd4c79fe8d072e216fd935 
, build time : Sat, 27 Jun 2020 04:18:58 UTC
  
linux-aws-4.9.228-1.ph2.x86_64.rpm | size : 17M , sha256 : 
1c2475168a4fef60fdbb56d7c2511cd7c9bdff707b16c153e66ddc5cd412e5d2 , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-secure-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
1fc8c480b9bf1ff5dc5669695eaf0cba45e30b82c0830cddbb770383a644d4e6 , build time : Sat, 27 Jun 2020 03:20:48 UTC
  
linux-secure-4.9.228-1.ph2.x86_64.rpm | size : 22M , sha256 : 
f28c46f835f4d8289fdf4dca434234c555c3aadfcbe3f0aedbdddcfce78a75c4 , build time : Sat, 27 Jun 2020 04:19:14 UTC
  
linux-sound-4.9.228-1.ph2.x86_64.rpm | size : 272K , sha256 : 
3ade5418d065b7419e7cbc9c15d0462f03166f2f7e723e630fe9ff62f5bc1552 , build time : Sat, 27 Jun 2020 03:23:57 UTC
  
linux-tools-4.9.228-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
7e12faada2b2df068126e80a6058377e75df1c6a0a695417b339ab68301fd832 , build time : Sat, 27 Jun 2020 03:23:57 UTC
  
linux-drivers-gpu-4.9.228-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
95864ed059e4c17802f072cd84c8f350c88785cf6258cb1a5ce4c12e3d0e0b7f , build time : Sat, 27 Jun 2020 03:23:57 UTC
  
linux-aws-devel-4.9.228-1.ph2.x86_64.rpm | size : 11M , sha256 : 
ffcf1494a63c197b5e441dff174259e03c59f557bf70d338b0bdb76d84e4d518 , build time : Sat, 27 Jun 2020 03:22:58 UTC
  
linux-esx-4.9.228-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
bc1ad83a11827331b965c2a7dfc441c1dac771be6ff20921b3ce827d24c25bff , build time : Sat, 27 Jun 2020 04:18:55 UTC
  
linux-api-headers-4.9.228-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
65c00c62df301a823f36c4059e41968c8bc6ff1adfb29ee25bf4e27f369c4058 , build time : Sat, 27 Jun 2020 02:47:50 UTC
  
linux-esx-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
c458a5e1366b01590ef93c47d69704688ef4a17a1af1c0f13afc797d7dd61789 , build time : Sat, 27 Jun 2020 03:18:23 UTC
  
linux-docs-4.9.228-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
8722b351aa7c138d24b7ff58d93598342a668df10aa3265f45f9a587407bb5b3 , build time : Sat, 27 Jun 2020 03:23:57 UTC
  
linux-aws-drivers-gpu-4.9.228-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
f6aee71502707432105476901216983fe3c8e5639118da092ccdebf30c0cdd59 , build time : Sat, 27 Jun 2020 03:22:58 UTC
