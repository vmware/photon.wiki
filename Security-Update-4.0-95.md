



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-4.0-0095
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-09-04
  
Affected Release: 4.0

## Details
  
Updates of ['linux-rt', 'linux-aws', 'linux-secure', 'glibc'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-rt - ['[CVE-2021-37576](https://nvd.nist.gov/vuln/detail/CVE-2021-37576)', '[CVE-2021-3656](https://nvd.nist.gov/vuln/detail/CVE-2021-3656)', '[CVE-2021-38166](https://nvd.nist.gov/vuln/detail/CVE-2021-38166)', '[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)']
  
linux-aws - ['[CVE-2021-38166](https://nvd.nist.gov/vuln/detail/CVE-2021-38166)', '[CVE-2021-37576](https://nvd.nist.gov/vuln/detail/CVE-2021-37576)', '[CVE-2021-3656](https://nvd.nist.gov/vuln/detail/CVE-2021-3656)', '[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)']
  
linux-secure - ['[CVE-2021-38166](https://nvd.nist.gov/vuln/detail/CVE-2021-38166)', '[CVE-2021-37576](https://nvd.nist.gov/vuln/detail/CVE-2021-37576)', '[CVE-2021-3656](https://nvd.nist.gov/vuln/detail/CVE-2021-3656)', '[CVE-2021-3653](https://nvd.nist.gov/vuln/detail/CVE-2021-3653)']
  
glibc - ['[CVE-2021-38604](https://nvd.nist.gov/vuln/detail/CVE-2021-38604)']

### Moderate
  
linux-rt - ['[CVE-2021-37159](https://nvd.nist.gov/vuln/detail/CVE-2021-37159)', '[CVE-2021-34556](https://nvd.nist.gov/vuln/detail/CVE-2021-34556)', '[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)', '[CVE-2021-35477](https://nvd.nist.gov/vuln/detail/CVE-2021-35477)', '[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', '[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)']
  
linux-aws - ['[CVE-2020-8694](https://nvd.nist.gov/vuln/detail/CVE-2020-8694)', '[CVE-2020-28941](https://nvd.nist.gov/vuln/detail/CVE-2020-28941)', '[CVE-2021-37159](https://nvd.nist.gov/vuln/detail/CVE-2021-37159)', '[CVE-2021-34556](https://nvd.nist.gov/vuln/detail/CVE-2021-34556)', '[CVE-2020-28974](https://nvd.nist.gov/vuln/detail/CVE-2020-28974)', '[CVE-2020-12352](https://nvd.nist.gov/vuln/detail/CVE-2020-12352)', '[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)', '[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', '[CVE-2021-35477](https://nvd.nist.gov/vuln/detail/CVE-2021-35477)', '[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', '[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)', '[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)']
  
linux-secure - ['[CVE-2020-8694](https://nvd.nist.gov/vuln/detail/CVE-2020-8694)', '[CVE-2020-28941](https://nvd.nist.gov/vuln/detail/CVE-2020-28941)', '[CVE-2021-37159](https://nvd.nist.gov/vuln/detail/CVE-2021-37159)', '[CVE-2021-34556](https://nvd.nist.gov/vuln/detail/CVE-2021-34556)', '[CVE-2020-28974](https://nvd.nist.gov/vuln/detail/CVE-2020-28974)', '[CVE-2020-12352](https://nvd.nist.gov/vuln/detail/CVE-2020-12352)', '[CVE-2021-3679](https://nvd.nist.gov/vuln/detail/CVE-2021-3679)', '[CVE-2020-27675](https://nvd.nist.gov/vuln/detail/CVE-2020-27675)', '[CVE-2021-35477](https://nvd.nist.gov/vuln/detail/CVE-2021-35477)', '[CVE-2021-38204](https://nvd.nist.gov/vuln/detail/CVE-2021-38204)', '[CVE-2020-27673](https://nvd.nist.gov/vuln/detail/CVE-2020-27673)', '[CVE-2020-3702](https://nvd.nist.gov/vuln/detail/CVE-2020-3702)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-rt', 'linux-aws', 'linux-secure', 'glibc'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-rt-5.10.61-1.ph4.x86_64.rpm | size : 28M , sha256 : 1ac2c494721fca37b39dd6c4a35532e12160d44203a758c1842d1203f62878df , build time : Fri, 03 Sep 2021 20:06:59 UTC
  
linux-rt-devel-5.10.61-1.ph4.x86_64.rpm | size : 12M , sha256 : 3b25944e9b9afb91ee01238339f1991392ed13a549fdd8b67f9fc8165bccbadb , build time : Fri, 03 Sep 2021 18:13:59 UTC
  
linux-rt-docs-5.10.61-1.ph4.x86_64.rpm | size : 7.8M , sha256 : fb95f059d72b15aeb32aa847a99e390d0be5ea3534d6fb1f1abc49a903656150 , build time : Fri, 03 Sep 2021 18:13:59 UTC
  
linux-aws-5.10.61-1.ph4.x86_64.rpm | size : 23M , sha256 : 656a3bb53242d2926b4c0b057e5e26fe88c008ca03580222c3216e3c0e2ed4dd , build time : Fri, 03 Sep 2021 18:13:40 UTC
  
linux-aws-devel-5.10.61-1.ph4.x86_64.rpm | size : 12M , sha256 : be79247b64bae0993bc428d9ed5d6b39cc83d11a8d95d4d1cd1dae336b48bf4b , build time : Fri, 03 Sep 2021 18:13:40 UTC
  
linux-aws-docs-5.10.61-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 8a81e1766e39417d0f8673de8dcd2c70f3d8fcd8dec2669e07fa0513979127d2 , build time : Fri, 03 Sep 2021 18:13:40 UTC
  
linux-aws-drivers-gpu-5.10.61-1.ph4.x86_64.rpm | size : 2.2M , sha256 : 4619367e8c509a0992ab90555dc194d7aec0c84cbf4f81612ba31655126ae6ac , build time : Fri, 03 Sep 2021 18:13:40 UTC
  
linux-aws-oprofile-5.10.61-1.ph4.x86_64.rpm | size : 40K , sha256 : 66471c6462f595a749583d1d3718f714c6c62e7fe5b409f9be1131a34815a06e , build time : Fri, 03 Sep 2021 18:13:40 UTC
  
linux-aws-sound-5.10.61-1.ph4.x86_64.rpm | size : 252K , sha256 : dfcb585374fcad8ef67464b03b29e756e7478d6fe1598f70419529b3e654520c , build time : Fri, 03 Sep 2021 18:13:40 UTC
  
linux-secure-5.10.61-1.ph4.x86_64.rpm | size : 26M , sha256 : 1e7e1932f83c35426f2f1752bb09d595d6ab1c87598cc8f195b43bb9b89baeb5 , build time : Fri, 03 Sep 2021 20:06:53 UTC
  
linux-secure-devel-5.10.61-1.ph4.x86_64.rpm | size : 12M , sha256 : ac20a80784ba9fcae4fe3c3aaffa2532fefcbbbaeeaf63c36b9f34811d5a7edb , build time : Fri, 03 Sep 2021 18:13:03 UTC
  
linux-secure-docs-5.10.61-1.ph4.x86_64.rpm | size : 7.8M , sha256 : a4493529c7d61f1b3d3e10bd2c97e2414d51e95904afa4d8c4ee4f1334856859 , build time : Fri, 03 Sep 2021 18:13:03 UTC
  
glibc-2.32-9.ph4.x86_64.rpm | size : 2.7M , sha256 : 44afe3a1cac94f00995ab11644d224fea73262ab75e4645c6a2b61ffed340402 , build time : Fri, 03 Sep 2021 18:07:33 UTC
  
glibc-devel-2.32-9.ph4.x86_64.rpm | size : 1.9M , sha256 : d282f932f27126803186f76e873edcc2104a1e0620985fca416dde8650c7dba8 , build time : Fri, 03 Sep 2021 18:07:33 UTC
  
glibc-i18n-2.32-9.ph4.x86_64.rpm | size : 3.7M , sha256 : 29151f3d718b945f33f69c601ff99d3f866576d2d416f6669f2cf9a9857cb9a4 , build time : Fri, 03 Sep 2021 18:07:33 UTC
  
glibc-iconv-2.32-9.ph4.x86_64.rpm | size : 1.6M , sha256 : 44f0e928e76a81595c51a1f1c68244f1e35be6a9bd8723d9ac248fbc13e1254a , build time : Fri, 03 Sep 2021 18:07:33 UTC
  
glibc-lang-2.32-9.ph4.x86_64.rpm | size : 724K , sha256 : 24a0ce36dc28ce69e9bc2a506dac664f3cae0320029611f0c2a25ec0743963c1 , build time : Fri, 03 Sep 2021 18:07:33 UTC
  
glibc-nscd-2.32-9.ph4.x86_64.rpm | size : 80K , sha256 : 9dfc647c701253540c8db853664f05205cf6e80db9a0525751b5bb340b5989d1 , build time : Fri, 03 Sep 2021 18:07:33 UTC
  
glibc-tools-2.32-9.ph4.x86_64.rpm | size : 332K , sha256 : 2db0df9ee3da2a823bf104bd4ca9ccfea6adf62aecd5b6547d3554f016b8fb40 , build time : Fri, 03 Sep 2021 18:07:33 UTC
