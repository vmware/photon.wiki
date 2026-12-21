



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2025-5.0-92-0597

Type            : Security

Severity        : ['Important', 'Moderate', 'Low']

Issue date      : 2025-08-20

Affected Release: 5.0-92

## Details

Updates of ['libssh', 'postgresql13', 'postgresql14'] packages of Photon OS have been released.
## Affected Packages

### Important

libssh - ['[CVE-2025-5318](https://nvd.nist.gov/vuln/detail/CVE-2025-5318)', '[CVE-2025-5372](https://nvd.nist.gov/vuln/detail/CVE-2025-5372)', '[CVE-2025-5987](https://nvd.nist.gov/vuln/detail/CVE-2025-5987)']

postgresql13 - ['[CVE-2025-8714](https://nvd.nist.gov/vuln/detail/CVE-2025-8714)', '[CVE-2025-8715](https://nvd.nist.gov/vuln/detail/CVE-2025-8715)']

postgresql14 - ['[CVE-2025-8714](https://nvd.nist.gov/vuln/detail/CVE-2025-8714)', '[CVE-2025-8715](https://nvd.nist.gov/vuln/detail/CVE-2025-8715)']

### Moderate

libssh - ['[CVE-2025-4877](https://nvd.nist.gov/vuln/detail/CVE-2025-4877)', '[CVE-2025-5351](https://nvd.nist.gov/vuln/detail/CVE-2025-5351)']

### Low

libssh - ['[CVE-2025-4878](https://nvd.nist.gov/vuln/detail/CVE-2025-4878)']

postgresql13 - ['[CVE-2025-8713](https://nvd.nist.gov/vuln/detail/CVE-2025-8713)']

postgresql14 - ['[CVE-2025-8713](https://nvd.nist.gov/vuln/detail/CVE-2025-8713)']

## Solution

Update the affected packages (tdnf update package)

## Updated Packages Information

libssh-0.11.2-1.ph5.x86_64.rpm | size : 232K , sha256 : 3696c5cccb586c5b8ab36370eb4fee8259e3a474a85c58ab794e6e25653d2b96 , build time : Wed, 20 Aug 2025 10:21:26 UTC

libssh-config-0.11.2-1.ph5.noarch.rpm | size : 12K , sha256 : fadb26fcc47582062165f3ea54fd166845c024c3d1543e3d5ec36fb3154912f1 , build time : Wed, 20 Aug 2025 10:21:26 UTC

libssh-devel-0.11.2-1.ph5.x86_64.rpm | size : 44K , sha256 : bbda46df150969cb3d1994d02b14a7783dd75b440ec535d1b70b60bf0f4abf10 , build time : Wed, 20 Aug 2025 10:21:26 UTC

postgresql13-13.22-1.ph5.x86_64.rpm | size : 12K , sha256 : c18c1cff8927bd701a251a68e382ed0ea29791f724716134e86507cc3be0f082 , build time : Wed, 20 Aug 2025 11:31:40 UTC

postgresql13-client-13.22-1.ph5.x86_64.rpm | size : 992K , sha256 : 7716fc29198451483df420268821a94cafd9553fb1d521badfcf37f3d85af82e , build time : Wed, 20 Aug 2025 11:31:40 UTC

postgresql13-contrib-13.22-1.ph5.x86_64.rpm | size : 608K , sha256 : e3e9b614c423c084cd31010cd9c144e9f861ec8cbd89d08cfe27b382c51a84e1 , build time : Wed, 20 Aug 2025 11:31:40 UTC

postgresql13-devel-13.22-1.ph5.x86_64.rpm | size : 1.6M , sha256 : 4a38aeb4930e556c553471783fbe47fe6c933aae6a20d49d0fa96df723b2b405 , build time : Wed, 20 Aug 2025 11:31:40 UTC

postgresql13-docs-13.22-1.ph5.x86_64.rpm | size : 2.0M , sha256 : 55a570d68c7cb5fbbbf8f31e6592f3c4e70d562e19fffec08213e679f01a3cee , build time : Wed, 20 Aug 2025 11:31:40 UTC

postgresql13-i18n-13.22-1.ph5.x86_64.rpm | size : 2.0M , sha256 : 6338d6b52b4954278c48250d057f4dab08c69e36f909709cf02c18e537f919c9 , build time : Wed, 20 Aug 2025 11:31:40 UTC

postgresql13-libs-13.22-1.ph5.x86_64.rpm | size : 224K , sha256 : 34a36292c37be8ccdbe52d16e7d2bb4d022acfab17b1339c4c7546b3dd2522b1 , build time : Wed, 20 Aug 2025 11:31:40 UTC

postgresql13-llvmjit-13.22-1.ph5.x86_64.rpm | size : 31M , sha256 : a85944e542a80a00f3e55934b60f86bb28304c6f4fd25a8685424cc9c27d9ee6 , build time : Wed, 20 Aug 2025 11:31:40 UTC

postgresql13-plperl-13.22-1.ph5.x86_64.rpm | size : 60K , sha256 : 29a821b0bae78d497c1333740b433bff6743d3fcbd535228197ced8c68c4f8f6 , build time : Wed, 20 Aug 2025 11:31:40 UTC

postgresql13-plpython3-13.22-1.ph5.x86_64.rpm | size : 72K , sha256 : 0ea34456487bf0912a4ab27e7cb7f13dd29201d5171506dae6510b4b5eebf85a , build time : Wed, 20 Aug 2025 11:31:40 UTC

postgresql13-pltcl-13.22-1.ph5.x86_64.rpm | size : 40K , sha256 : 0164fe624e1d869cbe6adc3eb2f605d875a18279b98de0193bcc421210a79f29 , build time : Wed, 20 Aug 2025 11:31:40 UTC

postgresql13-server-13.22-1.ph5.x86_64.rpm | size : 4.2M , sha256 : 920bcc97fd6a5ed890260b0069531e1b914d1231dc2382d7f66098a9920d7f26 , build time : Wed, 20 Aug 2025 11:31:40 UTC

postgresql14-14.19-1.ph5.x86_64.rpm | size : 16K , sha256 : a9f829796a36884821a6bcd441f4c16db377984b54caa19fee4e9694f36533e0 , build time : Wed, 20 Aug 2025 11:31:39 UTC

postgresql14-client-14.19-1.ph5.x86_64.rpm | size : 1.1M , sha256 : c95580e95e3738f29a4c09d086017aa7fba8df7a3ac340052c91ad2017862565 , build time : Wed, 20 Aug 2025 11:31:39 UTC

postgresql14-contrib-14.19-1.ph5.x86_64.rpm | size : 624K , sha256 : d69769555abba3d066a4c00d1254ca315c3a5d5e5a34e532b0b2650cdb9f3799 , build time : Wed, 20 Aug 2025 11:31:39 UTC

postgresql14-devel-14.19-1.ph5.x86_64.rpm | size : 1.7M , sha256 : aa47a405be44f83c0d22a11b2d40f48fc0c69a65c2bb8e9d37bb5c78c58d8847 , build time : Wed, 20 Aug 2025 11:31:39 UTC

postgresql14-docs-14.19-1.ph5.x86_64.rpm | size : 2.1M , sha256 : 1a5866410f768377533fc4a94367a49e122692cd608125c0260b6ad153034702 , build time : Wed, 20 Aug 2025 11:31:39 UTC

postgresql14-i18n-14.19-1.ph5.x86_64.rpm | size : 2.0M , sha256 : 5af12fe6f1cf4f0aad4e40667aa220342204e07662a5deb41deb4e134964bc9b , build time : Wed, 20 Aug 2025 11:31:39 UTC

postgresql14-libs-14.19-1.ph5.x86_64.rpm | size : 228K , sha256 : e37c07c08d95605929abb4e2d3d92a645d03fa2a6097a717602ae7b3ff482b81 , build time : Wed, 20 Aug 2025 11:31:39 UTC

postgresql14-llvmjit-14.19-1.ph5.x86_64.rpm | size : 32M , sha256 : db72dbb5c189159e1ff7440437f717731a19a62fde5a97bdbca9894cee80a22a , build time : Wed, 20 Aug 2025 11:31:39 UTC

postgresql14-plperl-14.19-1.ph5.x86_64.rpm | size : 64K , sha256 : 94596ef685028dadcff4b638d0a63e193c2fb36aa7188f1f25a711745178bc6b , build time : Wed, 20 Aug 2025 11:31:39 UTC

postgresql14-plpython3-14.19-1.ph5.x86_64.rpm | size : 76K , sha256 : c3c1a94cb20668ebeda4b08f0d845dfda5689a75a1177bc22b4db057875a640f , build time : Wed, 20 Aug 2025 11:31:39 UTC

postgresql14-pltcl-14.19-1.ph5.x86_64.rpm | size : 44K , sha256 : 7e41606d7ec39f480a47836b08f6ade6d93a35ff093a77f9d7a599dc5dfe3b49 , build time : Wed, 20 Aug 2025 11:31:39 UTC

postgresql14-server-14.19-1.ph5.x86_64.rpm | size : 4.4M , sha256 : 626c33e9216f2f3ea35e473a6c54c1e7fec61e77440606a68384f84f4ebfe6f7 , build time : Wed, 20 Aug 2025 11:31:39 UTC
