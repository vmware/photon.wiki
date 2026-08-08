



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2024-5.0-91-0196
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2024-01-30
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux-esx', 'wireshark', 'linux-rt', 'linux', 'linux-secure', 'libtiff', 'procps-ng'] packages of Photon OS have been released.
## Affected Packages

### Important
  
wireshark - ['[CVE-2024-0209](https://nvd.nist.gov/vuln/detail/CVE-2024-0209)', '[CVE-2024-0208](https://nvd.nist.gov/vuln/detail/CVE-2024-0208)']
  
libtiff - ['[CVE-2023-52355](https://nvd.nist.gov/vuln/detail/CVE-2023-52355)', '[CVE-2023-52356](https://nvd.nist.gov/vuln/detail/CVE-2023-52356)']

### Moderate
  
linux-esx - ['[CVE-2023-6915](https://nvd.nist.gov/vuln/detail/CVE-2023-6915)']
  
linux-rt - ['[CVE-2023-6915](https://nvd.nist.gov/vuln/detail/CVE-2023-6915)']
  
linux - ['[CVE-2023-6915](https://nvd.nist.gov/vuln/detail/CVE-2023-6915)']
  
linux-secure - ['[CVE-2023-6915](https://nvd.nist.gov/vuln/detail/CVE-2023-6915)']

### Low
  
procps-ng - ['[CVE-2023-4016](https://nvd.nist.gov/vuln/detail/CVE-2023-4016)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-esx', 'linux-rt', 'linux', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-esx-6.1.70-4.ph5.x86_64.rpm | size : 17M , sha256 : a1f68156af26c77ee4251fa76b25afdecf59733b9373e5f4ae03c6e537b1b498 , build time : Tue, 30 Jan 2024 19:54:48 UTC
  
linux-esx-devel-6.1.70-4.ph5.x86_64.rpm | size : 12M , sha256 : 1b5773dd7a4ac50275ae6549a9b946979584feede960aed83a78037ab045914b , build time : Tue, 30 Jan 2024 17:42:39 UTC
  
linux-esx-docs-6.1.70-4.ph5.x86_64.rpm | size : 9.3M , sha256 : dd3d02b8b10ab6e1699e1b5e8fc104c4ac1e44191e649c30b5729e1a0da1e43a , build time : Tue, 30 Jan 2024 17:42:39 UTC
  
wireshark-4.0.12-1.ph5.x86_64.rpm | size : 26M , sha256 : 14602d8dc5da9707192015e3fc841f2ee048e2e431f8091d58b8fa3e20ff1358 , build time : Tue, 30 Jan 2024 17:43:38 UTC
  
wireshark-devel-4.0.12-1.ph5.x86_64.rpm | size : 928K , sha256 : 60b05bd7f6e9114ada91b7cb87b0348d60b741df6aa5d4d7eb3d069781cc3fa5 , build time : Tue, 30 Jan 2024 17:43:38 UTC
  
linux-rt-6.1.70-5.ph5.x86_64.rpm | size : 33M , sha256 : e15259d94463dd4b8864eaba9253830e1dd7294231da0b3168fd8fe225383162 , build time : Tue, 30 Jan 2024 19:56:20 UTC
  
linux-rt-devel-6.1.70-5.ph5.x86_64.rpm | size : 12M , sha256 : 7ced706fe7ab8fc838b0cba0d7c8e5f703898f5a9907f4c8404f1e9b4dea0148 , build time : Tue, 30 Jan 2024 17:42:41 UTC
  
linux-rt-docs-6.1.70-5.ph5.x86_64.rpm | size : 9.2M , sha256 : b4490eae45cdd89a4e1235aa0640896554e723c384b847ac61badc6f702c0ba8 , build time : Tue, 30 Jan 2024 17:42:41 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-1.0601070005.ph5.x86_64.rpm | size : 2.6M , sha256 : 869d8638b120192474f2600b9bf0e5047d07307b075330a503f7d0371c93e244 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-1.0601070005.ph5.x86_64.rpm | size : 2.6M , sha256 : 3411eeb195152f3207a467abd4da34cfaaebcd4c37ffd68be3232a3e404a1a5b , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : 0c6e8fd643843fb20431db4f97551ff12902910e9e43341e2fefbfcb5f66d18c , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : b835d4a7bc9963764aad3a067f065c8f46161f40c13bcd28abf65b7622227c2d , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-1.0601070005.ph5.x86_64.rpm | size : 1.1M , sha256 : 41c99edd1e0ebe432c57a4617e2b7e53b61c61fca0656c15c956a8c7e7f7b0d1 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-1.0601070005.ph5.x86_64.rpm | size : 1.2M , sha256 : 0c5f5d68426aba1f13690e79fa1b992b5afe5f3311c5a0ad4ba982ad94bd7317 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-1.0601070005.ph5.x86_64.rpm | size : 1.3M , sha256 : 69bc0e026d4d548ed9910e041072aabd773474fdf3cb8c78168c448e5b44b416 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : 2f04e608e7244c56b6771288c748bd841cc6fd5c36c17b2ace91fdd056b59ec6 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : 6f1eb76ba6b619cd557f75b2170972d34622e832df6622aa8a6b6b771e1b9aaf , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.1-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : 5b2fa9c372400ca06bf9dccd463300122b65bbf1d0e21433ea2a0e7f40e41fc6 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-ice-1.11.14-1.0601070005.ph5.x86_64.rpm | size : 6.9M , sha256 : 8241754dce83770e607f5c65473b1c1b3176295754855f4b3c20d002b09aa4bc , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-ice-1.12.7-1.0601070005.ph5.x86_64.rpm | size : 7.7M , sha256 : 317232ff3cb90fe28247de6a1e758c069bc6d95ff228205b8d6b60798af3e4b0 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-ice-1.9.11-1.0601070005.ph5.x86_64.rpm | size : 6.2M , sha256 : 81596a8fc0476fe6f3185bfa1034336850464a374d7f632dad7edb9009c06c80 , build time : Tue, 30 Jan 2024 19:02:00 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : f3a2d717a81208c8cb5b7041c41593c6e9ec4ebd3328eb2b9c6e1598adea05d1 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : ed2257911ecc50f5e8863274a626223be134c669785b676e2e7a1e94098a1592 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : e6076e7064c176a4069ca23127ce6843e21d8650f2379e89472edae0a32efd9b , build time : Tue, 30 Jan 2024 19:02:00 UTC
  
linux-6.1.70-4.ph5.x86_64.rpm | size : 36M , sha256 : a3ea4ee1f99257b3c3d00c6e0791c310ead12bf6e8b000f22468a629984364fe , build time : Tue, 30 Jan 2024 19:56:11 UTC
  
linux-devel-6.1.70-4.ph5.x86_64.rpm | size : 12M , sha256 : 6efcf86e937aea4095719ca6577baacd9c3ac4a922f4efbf5ebde70944a01c59 , build time : Tue, 30 Jan 2024 17:42:44 UTC
  
linux-docs-6.1.70-4.ph5.x86_64.rpm | size : 9.3M , sha256 : fdff1c27dd37d130dacf13d48a265f6c603df76248d92a199de47b7780cb900b , build time : Tue, 30 Jan 2024 17:42:44 UTC
  
linux-drivers-gpu-6.1.70-4.ph5.x86_64.rpm | size : 4.8M , sha256 : 78ffd913088e984c9ece6ba5f2f26447836d622cdf1b37093bdbd938d07714fd , build time : Tue, 30 Jan 2024 17:42:44 UTC
  
linux-drivers-sound-6.1.70-4.ph5.x86_64.rpm | size : 724K , sha256 : 53097cfd7629290cb47725c3ad46264677af61899e0216f396463d47238ed494 , build time : Tue, 30 Jan 2024 17:42:44 UTC
  
linux-esx-6.1.70-4.ph5.x86_64.rpm | size : 17M , sha256 : a1f68156af26c77ee4251fa76b25afdecf59733b9373e5f4ae03c6e537b1b498 , build time : Tue, 30 Jan 2024 19:54:48 UTC
  
linux-esx-devel-6.1.70-4.ph5.x86_64.rpm | size : 12M , sha256 : 1b5773dd7a4ac50275ae6549a9b946979584feede960aed83a78037ab045914b , build time : Tue, 30 Jan 2024 17:42:39 UTC
  
linux-esx-docs-6.1.70-4.ph5.x86_64.rpm | size : 9.3M , sha256 : dd3d02b8b10ab6e1699e1b5e8fc104c4ac1e44191e649c30b5729e1a0da1e43a , build time : Tue, 30 Jan 2024 17:42:39 UTC
  
linux-python3-perf-6.1.70-4.ph5.x86_64.rpm | size : 200K , sha256 : fa7ac3cd207dbdefb39cb0446cfd3182030f46b6f8c7b43bc74e9b68d6ff5efb , build time : Tue, 30 Jan 2024 17:42:44 UTC
  
linux-rt-6.1.70-5.ph5.x86_64.rpm | size : 33M , sha256 : e15259d94463dd4b8864eaba9253830e1dd7294231da0b3168fd8fe225383162 , build time : Tue, 30 Jan 2024 19:56:20 UTC
  
linux-rt-devel-6.1.70-5.ph5.x86_64.rpm | size : 12M , sha256 : 7ced706fe7ab8fc838b0cba0d7c8e5f703898f5a9907f4c8404f1e9b4dea0148 , build time : Tue, 30 Jan 2024 17:42:41 UTC
  
linux-rt-docs-6.1.70-5.ph5.x86_64.rpm | size : 9.2M , sha256 : b4490eae45cdd89a4e1235aa0640896554e723c384b847ac61badc6f702c0ba8 , build time : Tue, 30 Jan 2024 17:42:41 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-1.0601070005.ph5.x86_64.rpm | size : 2.6M , sha256 : 869d8638b120192474f2600b9bf0e5047d07307b075330a503f7d0371c93e244 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-1.0601070005.ph5.x86_64.rpm | size : 2.6M , sha256 : 3411eeb195152f3207a467abd4da34cfaaebcd4c37ffd68be3232a3e404a1a5b , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : 0c6e8fd643843fb20431db4f97551ff12902910e9e43341e2fefbfcb5f66d18c , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : b835d4a7bc9963764aad3a067f065c8f46161f40c13bcd28abf65b7622227c2d , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-1.0601070005.ph5.x86_64.rpm | size : 1.1M , sha256 : 41c99edd1e0ebe432c57a4617e2b7e53b61c61fca0656c15c956a8c7e7f7b0d1 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-1.0601070005.ph5.x86_64.rpm | size : 1.2M , sha256 : 0c5f5d68426aba1f13690e79fa1b992b5afe5f3311c5a0ad4ba982ad94bd7317 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-iavf-4.9.1-1.0601070005.ph5.x86_64.rpm | size : 1.3M , sha256 : 69bc0e026d4d548ed9910e041072aabd773474fdf3cb8c78168c448e5b44b416 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : 2f04e608e7244c56b6771288c748bd841cc6fd5c36c17b2ace91fdd056b59ec6 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : 6f1eb76ba6b619cd557f75b2170972d34622e832df6622aa8a6b6b771e1b9aaf , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.1-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : 5b2fa9c372400ca06bf9dccd463300122b65bbf1d0e21433ea2a0e7f40e41fc6 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-ice-1.11.14-1.0601070005.ph5.x86_64.rpm | size : 6.9M , sha256 : 8241754dce83770e607f5c65473b1c1b3176295754855f4b3c20d002b09aa4bc , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-ice-1.12.7-1.0601070005.ph5.x86_64.rpm | size : 7.7M , sha256 : 317232ff3cb90fe28247de6a1e758c069bc6d95ff228205b8d6b60798af3e4b0 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-ice-1.9.11-1.0601070005.ph5.x86_64.rpm | size : 6.2M , sha256 : 81596a8fc0476fe6f3185bfa1034336850464a374d7f632dad7edb9009c06c80 , build time : Tue, 30 Jan 2024 19:02:00 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : f3a2d717a81208c8cb5b7041c41593c6e9ec4ebd3328eb2b9c6e1598adea05d1 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : ed2257911ecc50f5e8863274a626223be134c669785b676e2e7a1e94098a1592 , build time : Tue, 30 Jan 2024 19:01:04 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-1.0601070005.ph5.x86_64.rpm | size : 12K , sha256 : e6076e7064c176a4069ca23127ce6843e21d8650f2379e89472edae0a32efd9b , build time : Tue, 30 Jan 2024 19:02:00 UTC
  
linux-secure-6.1.70-5.ph5.x86_64.rpm | size : 30M , sha256 : cb0cc810e28fef668bfcfc2aaa7fa9b9c914e451559bd6923f00b3a8260504a1 , build time : Tue, 30 Jan 2024 19:56:32 UTC
  
linux-secure-devel-6.1.70-5.ph5.x86_64.rpm | size : 12M , sha256 : 05e578eb34a9b01331f2f122be572cbe3fbcf4242a282847b218728c9be94da9 , build time : Tue, 30 Jan 2024 17:42:39 UTC
  
linux-secure-docs-6.1.70-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 77bce38fc6ee0f19eaa416d60f362b379a2095ed5b256a906368d0cbed64e952 , build time : Tue, 30 Jan 2024 17:42:39 UTC
  
linux-tools-6.1.70-4.ph5.x86_64.rpm | size : 2.2M , sha256 : 90a40d2c142d003f474f87287ab1ff35cef51cb9f202ced042b3a140719d06b1 , build time : Tue, 30 Jan 2024 17:42:44 UTC
  
linux-secure-6.1.70-5.ph5.x86_64.rpm | size : 30M , sha256 : cb0cc810e28fef668bfcfc2aaa7fa9b9c914e451559bd6923f00b3a8260504a1 , build time : Tue, 30 Jan 2024 19:56:32 UTC
  
linux-secure-devel-6.1.70-5.ph5.x86_64.rpm | size : 12M , sha256 : 05e578eb34a9b01331f2f122be572cbe3fbcf4242a282847b218728c9be94da9 , build time : Tue, 30 Jan 2024 17:42:39 UTC
  
linux-secure-docs-6.1.70-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 77bce38fc6ee0f19eaa416d60f362b379a2095ed5b256a906368d0cbed64e952 , build time : Tue, 30 Jan 2024 17:42:39 UTC
  
libtiff-4.5.1-3.ph5.x86_64.rpm | size : 380K , sha256 : 0be6edbe1fc69b34b11d995f790f01044894606d8fe865f1ef6eff74f5ba0f04 , build time : Tue, 30 Jan 2024 17:42:29 UTC
  
libtiff-devel-4.5.1-3.ph5.x86_64.rpm | size : 152K , sha256 : 9e1ab0999efa23c91af3eaf42be2ccf62ae2914ef272eef915fedc55365567de , build time : Tue, 30 Jan 2024 17:42:29 UTC
  
procps-ng-4.0.0-4.ph5.x86_64.rpm | size : 424K , sha256 : bc0e2ac1618a1bbd2264ecec512876d140936daf96146877cb6007b0a15bc8ce , build time : Tue, 30 Jan 2024 17:41:48 UTC
  
procps-ng-devel-4.0.0-4.ph5.x86_64.rpm | size : 28K , sha256 : 84c6b1b4a552ecc938b75520e370c5b20a8a4f210bcfba7ae119494873c813da , build time : Tue, 30 Jan 2024 17:41:48 UTC
  
procps-ng-lang-4.0.0-4.ph5.x86_64.rpm | size : 116K , sha256 : 5d4ffba67c7904ef8199e6c79b74094247bfdc181de4324dbfa1b8e813b8ba26 , build time : Tue, 30 Jan 2024 17:41:48 UTC
