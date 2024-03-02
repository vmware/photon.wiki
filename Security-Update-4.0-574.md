



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-4.0-0574
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2024-02-29
  
Affected Release: 4.0

## Details
  
Updates of ['c-ares', 'linux-rt', 'linux', 'linux-secure', 'apache-tomcat', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2024-23850](https://nvd.nist.gov/vuln/detail/CVE-2024-23850)']
  
linux - ['[CVE-2024-23850](https://nvd.nist.gov/vuln/detail/CVE-2024-23850)']
  
linux-secure - ['[CVE-2024-23850](https://nvd.nist.gov/vuln/detail/CVE-2024-23850)']
  
apache-tomcat - ['[CVE-2023-46589](https://nvd.nist.gov/vuln/detail/CVE-2023-46589)']
  
linux-aws - ['[CVE-2024-23850](https://nvd.nist.gov/vuln/detail/CVE-2024-23850)']

### Moderate
  
c-ares - ['[CVE-2024-25629](https://nvd.nist.gov/vuln/detail/CVE-2024-25629)']
  
linux-rt - ['[CVE-2024-23849](https://nvd.nist.gov/vuln/detail/CVE-2024-23849)', '[CVE-2024-1151](https://nvd.nist.gov/vuln/detail/CVE-2024-1151)']
  
linux - ['[CVE-2024-23849](https://nvd.nist.gov/vuln/detail/CVE-2024-23849)', '[CVE-2024-1151](https://nvd.nist.gov/vuln/detail/CVE-2024-1151)']
  
linux-secure - ['[CVE-2024-23849](https://nvd.nist.gov/vuln/detail/CVE-2024-23849)', '[CVE-2024-1151](https://nvd.nist.gov/vuln/detail/CVE-2024-1151)']
  
linux-aws - ['[CVE-2024-23849](https://nvd.nist.gov/vuln/detail/CVE-2024-23849)', '[CVE-2024-1151](https://nvd.nist.gov/vuln/detail/CVE-2024-1151)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux', 'linux-secure', 'linux-aws'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
c-ares-1.19.1-2.ph4.x86_64.rpm | size : 112K , sha256 : d3430039682fe797b319bc3a5d3acef5955bbfe5dd0e04debc4be0ff9fa27e38 , build time : Thu, 29 Feb 2024 11:12:31 UTC
  
c-ares-devel-1.19.1-2.ph4.x86_64.rpm | size : 156K , sha256 : 1817b44c7f988546a5a51cffd9f8f0c9e7da9d096e8f8537c8d5df391ec13e92 , build time : Thu, 29 Feb 2024 11:12:31 UTC
  
linux-rt-5.10.210-1.ph4.x86_64.rpm | size : 31M , sha256 : df9e129da51315d83ee5a6d358455d23ed541a5d5fc1aca26e338c69e33c8e28 , build time : Thu, 29 Feb 2024 16:07:32 UTC
  
linux-rt-devel-5.10.210-1.ph4.x86_64.rpm | size : 12M , sha256 : 3aed5d4922179208d98b6fffa8d7d93b94ff26242d7e4db5fb1de2ce374b11e1 , build time : Thu, 29 Feb 2024 11:26:52 UTC
  
linux-rt-docs-5.10.210-1.ph4.x86_64.rpm | size : 7.8M , sha256 : d51c919021626407e94ac7921d171af8da0a0d928deee910592fa9c805740464 , build time : Thu, 29 Feb 2024 11:26:52 UTC
  
linux-5.10.210-1.ph4.x86_64.rpm | size : 32M , sha256 : f404c3945efd9030ac0b6394423dff01ed820722a1209784dc2ab8aa6cfd9606 , build time : Thu, 29 Feb 2024 16:06:14 UTC
  
linux-api-headers-5.10.210-1.ph4.noarch.rpm | size : 1.3M , sha256 : 41c88373b8a3ec414f68ef40280f3619e3225f2a5c3aa2925e7b85b4e1c9298b , build time : Thu, 29 Feb 2024 11:07:27 UTC
  
linux-aws-5.10.210-1.ph4.x86_64.rpm | size : 25M , sha256 : 2481dc11a4ecf69236e0d25f422752c2d1f216e6dfb9e59dda69ad929bcd1648 , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-aws-devel-5.10.210-1.ph4.x86_64.rpm | size : 12M , sha256 : f0de44079eb101fc888dc354ab972afb9dad975369f17bcf339dc65db3a3942f , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-aws-docs-5.10.210-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 0ec1568648206c9be6a830a03ee4d78eddc37946c3ffce7209f8a7d550266c7b , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-aws-drivers-gpu-5.10.210-1.ph4.x86_64.rpm | size : 2.3M , sha256 : b43d69cd36d22a8bcb8c72c879b043d9a3ac278246947adb26238a38a7523413 , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-aws-oprofile-5.10.210-1.ph4.x86_64.rpm | size : 48K , sha256 : 33e8e0750b8c3780e29d22cf57f8bac576bc4039528df4d1deb72d774aa6f770 , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-aws-sound-5.10.210-1.ph4.x86_64.rpm | size : 272K , sha256 : 5d09e40489f1437f0363ec012854273450016a83a5783c328e2b34eb27a065c8 , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-devel-5.10.210-1.ph4.x86_64.rpm | size : 12M , sha256 : 97ca38709300f15f2ad6d4f6c12d9e2046f1edd80d5c73af7d402d56633c8d20 , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-docs-5.10.210-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 21be2a2c9d294b09212292284c3fa161ebc67a1f11a663e6fdb2d30e461041d5 , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-drivers-gpu-5.10.210-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 9aa0e372ef0e97f8d613d8061181b885c3f6f3ce4348d5f1c641114fab698070 , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-drivers-intel-sgx-5.10.210-1.ph4.x86_64.rpm | size : 64K , sha256 : 94aed4dd16ba332b848f5484e4bb20a81b72bc78ac74c1081f8bd9d648e91fbb , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-drivers-sound-5.10.210-1.ph4.x86_64.rpm | size : 664K , sha256 : 015fffb6a81b377cda49ec15f1faf4be75c149b96d5942b11b08b47149f268e8 , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-esx-5.10.210-1.ph4.x86_64.rpm | size : 15M , sha256 : 02ca2920b9abc398775c679674b07bb6846d5693cd09bf1845876c1885f93e55 , build time : Thu, 29 Feb 2024 16:06:04 UTC
  
linux-esx-devel-5.10.210-1.ph4.x86_64.rpm | size : 11M , sha256 : 7a9cd33fe656b4692e264e8ca2a9a57e3216e2ad393042d6afef31490abe8913 , build time : Thu, 29 Feb 2024 11:14:01 UTC
  
linux-esx-docs-5.10.210-1.ph4.x86_64.rpm | size : 7.9M , sha256 : 1a26e641d0934d8a463642f67f1a103cd97c1f5262d37b197e23945dea338970 , build time : Thu, 29 Feb 2024 11:14:01 UTC
  
linux-oprofile-5.10.210-1.ph4.x86_64.rpm | size : 72K , sha256 : 87ee968dd29a7285da8fc633d0aa70bd8ffb72fc64bb06104983d895ab3b7eae , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-python3-perf-5.10.210-1.ph4.x86_64.rpm | size : 176K , sha256 : 1a9baa10ae372ad84dde498ad389d7f1ba15d6253edaf78dff681d7ed9ce1f25 , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-rt-5.10.210-1.ph4.x86_64.rpm | size : 31M , sha256 : df9e129da51315d83ee5a6d358455d23ed541a5d5fc1aca26e338c69e33c8e28 , build time : Thu, 29 Feb 2024 16:07:32 UTC
  
linux-rt-devel-5.10.210-1.ph4.x86_64.rpm | size : 12M , sha256 : 3aed5d4922179208d98b6fffa8d7d93b94ff26242d7e4db5fb1de2ce374b11e1 , build time : Thu, 29 Feb 2024 11:26:52 UTC
  
linux-rt-docs-5.10.210-1.ph4.x86_64.rpm | size : 7.8M , sha256 : d51c919021626407e94ac7921d171af8da0a0d928deee910592fa9c805740464 , build time : Thu, 29 Feb 2024 11:26:52 UTC
  
linux-secure-5.10.210-1.ph4.x86_64.rpm | size : 26M , sha256 : f2429aaf66deac6ca8f8d5acb4cb3711bc1e556f91ea1c21befb05680e0e7188 , build time : Thu, 29 Feb 2024 16:06:00 UTC
  
linux-secure-devel-5.10.210-1.ph4.x86_64.rpm | size : 12M , sha256 : fea6ff552852dfeb6b5d2a639d6441f1ed3d9feddce7c2d9b2381b8890ec54f8 , build time : Thu, 29 Feb 2024 11:13:35 UTC
  
linux-secure-docs-5.10.210-1.ph4.x86_64.rpm | size : 7.8M , sha256 : ff3dccaa2e7fb428adb0ec354d224e8c3b636cd56d1a7882aebea94b46f6f758 , build time : Thu, 29 Feb 2024 11:13:35 UTC
  
linux-tools-5.10.210-1.ph4.x86_64.rpm | size : 1.7M , sha256 : 7d5c08bdf226da4d6452ba3927ddb48f651cbfa9c31f05e566e804bf791ed6ad , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-secure-5.10.210-1.ph4.x86_64.rpm | size : 26M , sha256 : f2429aaf66deac6ca8f8d5acb4cb3711bc1e556f91ea1c21befb05680e0e7188 , build time : Thu, 29 Feb 2024 16:06:00 UTC
  
linux-secure-devel-5.10.210-1.ph4.x86_64.rpm | size : 12M , sha256 : fea6ff552852dfeb6b5d2a639d6441f1ed3d9feddce7c2d9b2381b8890ec54f8 , build time : Thu, 29 Feb 2024 11:13:35 UTC
  
linux-secure-docs-5.10.210-1.ph4.x86_64.rpm | size : 7.8M , sha256 : ff3dccaa2e7fb428adb0ec354d224e8c3b636cd56d1a7882aebea94b46f6f758 , build time : Thu, 29 Feb 2024 11:13:35 UTC
  
apache-tomcat-8.5.96-1.ph4.noarch.rpm | size : 8.0M , sha256 : 83ca5dd875ba5315e44c8288790a02a6c96109c199dcdacc6cbc71e0d612a23d , build time : Thu, 29 Feb 2024 11:20:30 UTC
  
apache-tomcat-webapps-8.5.96-1.ph4.noarch.rpm | size : 104K , sha256 : 81a328214b53a069eda3502d502bbca0855f8376ad408a4d809767e25f7c6858 , build time : Thu, 29 Feb 2024 11:20:30 UTC
  
linux-aws-5.10.210-1.ph4.x86_64.rpm | size : 25M , sha256 : 2481dc11a4ecf69236e0d25f422752c2d1f216e6dfb9e59dda69ad929bcd1648 , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-aws-devel-5.10.210-1.ph4.x86_64.rpm | size : 12M , sha256 : f0de44079eb101fc888dc354ab972afb9dad975369f17bcf339dc65db3a3942f , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-aws-docs-5.10.210-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 0ec1568648206c9be6a830a03ee4d78eddc37946c3ffce7209f8a7d550266c7b , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-aws-drivers-gpu-5.10.210-1.ph4.x86_64.rpm | size : 2.3M , sha256 : b43d69cd36d22a8bcb8c72c879b043d9a3ac278246947adb26238a38a7523413 , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-aws-oprofile-5.10.210-1.ph4.x86_64.rpm | size : 48K , sha256 : 33e8e0750b8c3780e29d22cf57f8bac576bc4039528df4d1deb72d774aa6f770 , build time : Thu, 29 Feb 2024 11:20:31 UTC
  
linux-aws-sound-5.10.210-1.ph4.x86_64.rpm | size : 272K , sha256 : 5d09e40489f1437f0363ec012854273450016a83a5783c328e2b34eb27a065c8 , build time : Thu, 29 Feb 2024 11:20:31 UTC
