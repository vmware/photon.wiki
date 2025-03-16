



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0299
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-12-15
  
Affected Release: 4.0

## Details
  
Updates of ['linux-secure', 'linux-aws', 'linux-rt'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-secure - ['[CVE-2022-42896](https://nvd.nist.gov/vuln/detail/CVE-2022-42896)']
  
linux-aws - ['[CVE-2022-42896](https://nvd.nist.gov/vuln/detail/CVE-2022-42896)']
  
linux-rt - ['[CVE-2022-42896](https://nvd.nist.gov/vuln/detail/CVE-2022-42896)']

### Moderate
  
linux-secure - ['[CVE-2022-3169](https://nvd.nist.gov/vuln/detail/CVE-2022-3169)', '[CVE-2021-3759](https://nvd.nist.gov/vuln/detail/CVE-2021-3759)', '[CVE-2022-3435](https://nvd.nist.gov/vuln/detail/CVE-2022-3435)', '[CVE-2022-42895](https://nvd.nist.gov/vuln/detail/CVE-2022-42895)', '[CVE-2022-47946](https://nvd.nist.gov/vuln/detail/CVE-2022-47946)']
  
linux-aws - ['[CVE-2022-3169](https://nvd.nist.gov/vuln/detail/CVE-2022-3169)', '[CVE-2021-3759](https://nvd.nist.gov/vuln/detail/CVE-2021-3759)', '[CVE-2022-3435](https://nvd.nist.gov/vuln/detail/CVE-2022-3435)', '[CVE-2022-42895](https://nvd.nist.gov/vuln/detail/CVE-2022-42895)', '[CVE-2022-47946](https://nvd.nist.gov/vuln/detail/CVE-2022-47946)']
  
linux-rt - ['[CVE-2022-3169](https://nvd.nist.gov/vuln/detail/CVE-2022-3169)', '[CVE-2021-3759](https://nvd.nist.gov/vuln/detail/CVE-2021-3759)', '[CVE-2022-3435](https://nvd.nist.gov/vuln/detail/CVE-2022-3435)', '[CVE-2022-42895](https://nvd.nist.gov/vuln/detail/CVE-2022-42895)', '[CVE-2022-47946](https://nvd.nist.gov/vuln/detail/CVE-2022-47946)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux-aws', 'linux-rt'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-secure-5.10.158-1.ph4.x86_64.rpm | size : 26M , sha256 : 57a034877834b3c69ea305725189da5dda832324836822c90af48dd55c088f53 , build time : Thu, 15 Dec 2022 00:11:50 UTC
  
linux-secure-devel-5.10.158-1.ph4.x86_64.rpm | size : 12M , sha256 : 6c0c328e12e3091b071cd4a41bc80305750df3da930cfe5aef8cb8052959b583 , build time : Wed, 14 Dec 2022 22:47:18 UTC
  
linux-secure-docs-5.10.158-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 0c39f9a18e0649e8663270391ec02894aeb08c555afe392dd29c80907b513059 , build time : Wed, 14 Dec 2022 22:47:18 UTC
  
linux-aws-5.10.158-1.ph4.x86_64.rpm | size : 24M , sha256 : e976aac3f3bcf97765e96d003b299147e56f793bc9233b41615b9840545fdba6 , build time : Wed, 14 Dec 2022 22:47:32 UTC
  
linux-aws-devel-5.10.158-1.ph4.x86_64.rpm | size : 12M , sha256 : 5052f25e216d8ae6715f7f28f79571813c14d9b9b7f429e83e9a9573425d7cc2 , build time : Wed, 14 Dec 2022 22:47:32 UTC
  
linux-aws-docs-5.10.158-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 11fd8a7b13693e4ce48bc3fe4ce64c76efd1fac8a45531b2925e15c19095faff , build time : Wed, 14 Dec 2022 22:47:32 UTC
  
linux-aws-drivers-gpu-5.10.158-1.ph4.x86_64.rpm | size : 2.3M , sha256 : fdbb9cb4b4148b81b24a8df405ae9f3dfca2fb83909bc0aa6e5e9d1e4e18d55a , build time : Wed, 14 Dec 2022 22:47:32 UTC
  
linux-aws-oprofile-5.10.158-1.ph4.x86_64.rpm | size : 44K , sha256 : 45584867e8f475cde0efcb1ff018ebec240b5496b34469171584728e56d84548 , build time : Wed, 14 Dec 2022 22:47:32 UTC
  
linux-aws-sound-5.10.158-1.ph4.x86_64.rpm | size : 268K , sha256 : f49d3357cc66a239bd8b3ca255a8687a857277fd1310ed34d75f2af4b5ac16d1 , build time : Wed, 14 Dec 2022 22:47:32 UTC
  
linux-rt-5.10.158-1.ph4.x86_64.rpm | size : 30M , sha256 : 10c3f2178de300a15a547c343c3774d869c8c66ba43107bc96ffbd3c40ec7123 , build time : Thu, 15 Dec 2022 00:14:41 UTC
  
linux-rt-devel-5.10.158-1.ph4.x86_64.rpm | size : 12M , sha256 : 5b5ed4371165e751f5007e484ef4ca7099e618e2f4b3f888fadd4662f47bfb9c , build time : Wed, 14 Dec 2022 22:47:47 UTC
  
linux-rt-docs-5.10.158-1.ph4.x86_64.rpm | size : 7.8M , sha256 : 8867ab5680e7d75f00c9e60215945a5b4e3c11280496fabbfd3e950bb1fe413e , build time : Wed, 14 Dec 2022 22:47:47 UTC
