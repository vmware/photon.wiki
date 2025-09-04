



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0370
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-04-05
  
Affected Release: 4.0

## Details
  
Updates of ['dnsmasq', 'linux', 'httpd'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
httpd - ['[CVE-2023-25690](https://nvd.nist.gov/vuln/detail/CVE-2023-25690)']

### Important
  
dnsmasq - ['[CVE-2023-28450](https://nvd.nist.gov/vuln/detail/CVE-2023-28450)']
  
linux - ['[CVE-2023-1078](https://nvd.nist.gov/vuln/detail/CVE-2023-1078)', '[CVE-2023-23559](https://nvd.nist.gov/vuln/detail/CVE-2023-23559)']
  
httpd - ['[CVE-2023-27522](https://nvd.nist.gov/vuln/detail/CVE-2023-27522)']

### Moderate
  
linux - ['[CVE-2023-3358](https://nvd.nist.gov/vuln/detail/CVE-2023-3358)', '[CVE-2023-3161](https://nvd.nist.gov/vuln/detail/CVE-2023-3161)', '[CVE-2023-2162](https://nvd.nist.gov/vuln/detail/CVE-2023-2162)', '[CVE-2023-1074](https://nvd.nist.gov/vuln/detail/CVE-2023-1074)', '[CVE-2023-32269](https://nvd.nist.gov/vuln/detail/CVE-2023-32269)', '[CVE-2023-1073](https://nvd.nist.gov/vuln/detail/CVE-2023-1073)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
dnsmasq-2.85-4.ph4.x86_64.rpm | size : 256K , sha256 : 335d7ad977b1925463b362cdac473f86a5bbe665f6f1a8197f2fa5a05de9c083 , build time : Wed, 05 Apr 2023 02:56:57 UTC
  
dnsmasq-utils-2.85-4.ph4.x86_64.rpm | size : 24K , sha256 : a736c2414d316f66f8abed2cc6c518d83a4649ad2798702132a958f4b61003a8 , build time : Wed, 05 Apr 2023 02:56:57 UTC
  
linux-5.10.168-6.ph4.x86_64.rpm | size : 31M , sha256 : b5f1a8a6191b235f94377168c85fb41981c7d8816e44c97c0534abc4a6e02ac0 , build time : Wed, 05 Apr 2023 04:24:53 UTC
  
linux-aws-5.10.168-2.ph4.x86_64.rpm | size : 24M , sha256 : 8c7c095e13d777ed61bdec807a3925c557436d1a830b8463deaa4d2bcb87cf32 , build time : Wed, 05 Apr 2023 02:57:23 UTC
  
linux-aws-devel-5.10.168-2.ph4.x86_64.rpm | size : 12M , sha256 : 0819b54d6a44c4fb2ad25034a6e699202bbe3e960c2032fcdcb13634ee12c69a , build time : Wed, 05 Apr 2023 02:57:23 UTC
  
linux-aws-docs-5.10.168-2.ph4.x86_64.rpm | size : 7.8M , sha256 : e5ae388d2cd33286ddbe9daba412759bc628ba52bbbb5145a8782149935e3561 , build time : Wed, 05 Apr 2023 02:57:23 UTC
  
linux-aws-drivers-gpu-5.10.168-2.ph4.x86_64.rpm | size : 2.3M , sha256 : 09cad3bfc20286fffc4b1b0adea292737fe9b801209626c2895389b00292111b , build time : Wed, 05 Apr 2023 02:57:23 UTC
  
linux-aws-oprofile-5.10.168-2.ph4.x86_64.rpm | size : 48K , sha256 : 97abcd461f6b53cd8bb2911e79a8eefd882f791ca7dcc6c79e11c51428fd81ea , build time : Wed, 05 Apr 2023 02:57:23 UTC
  
linux-aws-sound-5.10.168-2.ph4.x86_64.rpm | size : 268K , sha256 : bb496269f1fe3e0df182db157061e18716117ddd6b0ed1cba5be1d9936a38b2c , build time : Wed, 05 Apr 2023 02:57:23 UTC
  
linux-devel-5.10.168-6.ph4.x86_64.rpm | size : 12M , sha256 : bcf529cdf01fa8f5906cc2c60dd433e2b31a9a8ca2ef365e3e640b2b4d33f40f , build time : Wed, 05 Apr 2023 02:57:29 UTC
  
linux-docs-5.10.168-6.ph4.x86_64.rpm | size : 7.9M , sha256 : 0968f5a7b2427a9ac133a36b9518cb1e9e7dc92240ab27aaf1f9b01da234a1de , build time : Wed, 05 Apr 2023 02:57:29 UTC
  
linux-drivers-gpu-5.10.168-6.ph4.x86_64.rpm | size : 3.8M , sha256 : e5e0a4dbacd277e30478dcb30a1fbfd9b561081c2524ff921f76134814bf023e , build time : Wed, 05 Apr 2023 02:57:29 UTC
  
linux-drivers-intel-sgx-5.10.168-6.ph4.x86_64.rpm | size : 60K , sha256 : 2b4eaef5ed7bfa98fe18725d65fcabdada562ac9b0eccaee070d69981110fa5d , build time : Wed, 05 Apr 2023 02:57:29 UTC
  
linux-drivers-sound-5.10.168-6.ph4.x86_64.rpm | size : 660K , sha256 : 2b744223720f00ea3bab3b22019e6b889aa38a2aa2d8930fd13e204a8951192b , build time : Wed, 05 Apr 2023 02:57:29 UTC
  
linux-esx-5.10.168-4.ph4.x86_64.rpm | size : 14M , sha256 : a2edba2c12155f88a43950819795ad85d8c69f542dcd6a8bd961ed3eec660efd , build time : Wed, 05 Apr 2023 04:23:57 UTC
  
linux-esx-devel-5.10.168-4.ph4.x86_64.rpm | size : 11M , sha256 : 5162d80e20d0f9bbf5d935b3115c4460510ee07cc960dcb97c2092863c799f97 , build time : Wed, 05 Apr 2023 02:57:20 UTC
  
linux-esx-docs-5.10.168-4.ph4.x86_64.rpm | size : 7.8M , sha256 : bd7ca949723f737f11d7da16bb84fbb08a9100463c6c739f7c7e365836a90024 , build time : Wed, 05 Apr 2023 02:57:20 UTC
  
linux-oprofile-5.10.168-6.ph4.x86_64.rpm | size : 68K , sha256 : eb3cd2062afd07d4a5d1bd99d4f715e06165c78e38fe00db3508ea0d8857bb0a , build time : Wed, 05 Apr 2023 02:57:29 UTC
  
linux-python3-perf-5.10.168-6.ph4.x86_64.rpm | size : 172K , sha256 : a28fa5e2108a7be318e92013f2e4a9feb624f8eb86a3b8f73175ba08875a5de3 , build time : Wed, 05 Apr 2023 02:57:29 UTC
  
linux-rt-5.10.168-4.ph4.x86_64.rpm | size : 30M , sha256 : 77666f8358441b366757e8820e940fad6fd1fb7e3e13714c8df756f6d3db7505 , build time : Wed, 05 Apr 2023 04:26:40 UTC
  
linux-rt-devel-5.10.168-4.ph4.x86_64.rpm | size : 12M , sha256 : c09372091f303cd25724fb08036894f9fa973a1a5ac9f7eb1df3147eec47530b , build time : Wed, 05 Apr 2023 02:57:34 UTC
  
linux-rt-docs-5.10.168-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 299771bfe80c3943b44557e649cc43283cf64a4d2c49bda70d5470a8f11a6a5e , build time : Wed, 05 Apr 2023 02:57:34 UTC
  
linux-secure-5.10.168-2.ph4.x86_64.rpm | size : 26M , sha256 : 5dead1b52feb6581f2b65d6e5de0ed84cfe1931bfcc109450180c6229746a2c6 , build time : Wed, 05 Apr 2023 04:25:57 UTC
  
linux-secure-devel-5.10.168-2.ph4.x86_64.rpm | size : 12M , sha256 : 48b17cd24b6491ec298a3d43aa38783b7c3e880fbd0e5818f1c44dbda01fbd4a , build time : Wed, 05 Apr 2023 02:57:24 UTC
  
linux-secure-docs-5.10.168-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 8e260f644bb942d4a4f296c2a8a0957361195a8119ee92fc17e5c8d425e82881 , build time : Wed, 05 Apr 2023 02:57:24 UTC
  
linux-tools-5.10.168-6.ph4.x86_64.rpm | size : 1.7M , sha256 : 98233ae1581a871b5ceca8af39d181158128e36b4baf53698340787dcf138d94 , build time : Wed, 05 Apr 2023 02:57:29 UTC
  
httpd-2.4.56-1.ph4.x86_64.rpm | size : 1.7M , sha256 : c7c7c6a12d035fee2a4713f12cfd374e00133ea570fed7f74a9192b17164c443 , build time : Wed, 05 Apr 2023 02:57:09 UTC
  
httpd-devel-2.4.56-1.ph4.x86_64.rpm | size : 176K , sha256 : 7431b6612e287eec51ea7a04541340922da810d19f0183ad4085e29f9224aad1 , build time : Wed, 05 Apr 2023 02:57:09 UTC
  
httpd-docs-2.4.56-1.ph4.x86_64.rpm | size : 3.8M , sha256 : 0797121c6b2575302964c0ba14d51c300f1a21333d50c7e0af094710f5ff9c76 , build time : Wed, 05 Apr 2023 02:57:09 UTC
  
httpd-mod_jk-1.2.48-7.ph4.x86_64.rpm | size : 184K , sha256 : ec9f87d7a0c3b27e385907bd405eb3b9cea6adc01e61a305bd24c9add52d36ce , build time : Wed, 05 Apr 2023 03:08:53 UTC
  
httpd-tools-2.4.56-1.ph4.x86_64.rpm | size : 24K , sha256 : 301788b663f361404804b8355d50ac849649a43e4f84366aaa82d7677543a3d9 , build time : Wed, 05 Apr 2023 02:57:09 UTC
