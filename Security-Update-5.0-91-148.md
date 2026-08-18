



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0148
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-11-19
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux', 'linux-rt', 'linux-esx', 'linux-secure', 'openssl'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2023-52872](https://nvd.nist.gov/vuln/detail/CVE-2023-52872)']

### Moderate
  
linux - ['[CVE-2023-52528](https://nvd.nist.gov/vuln/detail/CVE-2023-52528)', '[CVE-2023-52877](https://nvd.nist.gov/vuln/detail/CVE-2023-52877)', '[CVE-2023-5090](https://nvd.nist.gov/vuln/detail/CVE-2023-5090)', '[CVE-2023-46862](https://nvd.nist.gov/vuln/detail/CVE-2023-46862)']
  
linux-rt - ['[CVE-2023-5090](https://nvd.nist.gov/vuln/detail/CVE-2023-5090)', '[CVE-2023-46862](https://nvd.nist.gov/vuln/detail/CVE-2023-46862)']
  
linux-esx - ['[CVE-2023-5090](https://nvd.nist.gov/vuln/detail/CVE-2023-5090)', '[CVE-2023-46862](https://nvd.nist.gov/vuln/detail/CVE-2023-46862)']
  
linux-secure - ['[CVE-2023-5090](https://nvd.nist.gov/vuln/detail/CVE-2023-5090)', '[CVE-2023-46862](https://nvd.nist.gov/vuln/detail/CVE-2023-46862)']
  
openssl - ['[CVE-2023-5678](https://nvd.nist.gov/vuln/detail/CVE-2023-5678)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-rt', 'linux-esx', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.1.62-1.ph5.x86_64.rpm | size : 36M , sha256 : c83595353d42a5aff53f603eadab21ab21a4160d173c8866795d1863f8485b61 , build time : Sun, 19 Nov 2023 04:25:15 UTC
  
linux-api-headers-6.1.62-1.ph5.noarch.rpm | size : 1.4M , sha256 : 4b913a31bb9d52b16c6a612e9590cc4eee0a5aba884ff4bb9381965b910b5bb5 , build time : Sun, 19 Nov 2023 02:41:01 UTC
  
linux-devel-6.1.62-1.ph5.x86_64.rpm | size : 12M , sha256 : 28bb5347b88a70f987e3b50ec2f8a865f5ab5bacfb7dcecae13ca04466090f09 , build time : Sun, 19 Nov 2023 02:46:10 UTC
  
linux-docs-6.1.62-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 435e19fcb3f65dcc9d6b12bccfa4fb0bc97a57f9224875238cef1de698090d1f , build time : Sun, 19 Nov 2023 02:46:10 UTC
  
linux-drivers-gpu-6.1.62-1.ph5.x86_64.rpm | size : 4.8M , sha256 : 1ba317a66f37e8de2bd880334068ab060868db43a8cf3cf86973666e37a45cf5 , build time : Sun, 19 Nov 2023 02:46:10 UTC
  
linux-drivers-sound-6.1.62-1.ph5.x86_64.rpm | size : 724K , sha256 : ab55ea0ffcf7cc4e57662fe5c6655193ea0328d7897c3f60fd248b66467a4e30 , build time : Sun, 19 Nov 2023 02:46:10 UTC
  
linux-esx-6.1.62-1.ph5.x86_64.rpm | size : 17M , sha256 : 9a64d066990164757dae04cf2b7a92613161ffbf2fc6e1f3a34d81dd95d3ac16 , build time : Sun, 19 Nov 2023 04:26:49 UTC
  
linux-esx-devel-6.1.62-1.ph5.x86_64.rpm | size : 12M , sha256 : 9f406863284a9c85959b4c431d458705b515f10041bde84bfda224dfff6c0cf5 , build time : Sun, 19 Nov 2023 02:45:56 UTC
  
linux-esx-docs-6.1.62-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 2a9ddeb3f3c33657983fb5f03d6b23746302ab3d5904212e684ff44ad057f690 , build time : Sun, 19 Nov 2023 02:45:56 UTC
  
linux-python3-perf-6.1.62-1.ph5.x86_64.rpm | size : 200K , sha256 : 405e52f8b2d66ee018b5caf8a0100c124520de50b9098133def5001bfc184833 , build time : Sun, 19 Nov 2023 02:46:10 UTC
  
linux-rt-6.1.62-1.ph5.x86_64.rpm | size : 34M , sha256 : f151fe4243cf5633127dc987352245008443971e26e9d9cadece2f6376e0e672 , build time : Sun, 19 Nov 2023 04:26:32 UTC
  
linux-rt-devel-6.1.62-1.ph5.x86_64.rpm | size : 12M , sha256 : 6f2df14ba5063cff483afbafb20ffbc84b58420d3db71268c66a4b31cdcb6dd3 , build time : Sun, 19 Nov 2023 02:46:10 UTC
  
linux-rt-docs-6.1.62-1.ph5.x86_64.rpm | size : 9.2M , sha256 : bd52580fc968cab7dc1e4983e8ae25ef0663f065f1dbaa6507030da60994698a , build time : Sun, 19 Nov 2023 02:46:10 UTC
  
linux-secure-6.1.62-1.ph5.x86_64.rpm | size : 30M , sha256 : b7a904b61a9706ff5f0e4dfbf813660c8c4c858d261fc05a6c3c895653c7ac6d , build time : Sun, 19 Nov 2023 04:25:21 UTC
  
linux-secure-devel-6.1.62-1.ph5.x86_64.rpm | size : 12M , sha256 : 19f661f69e2088ed4452bd64b69e5affec6e5776f887a2eadcdb3d9819f6ff43 , build time : Sun, 19 Nov 2023 02:45:56 UTC
  
linux-secure-docs-6.1.62-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 00d0fc467269d63eb3b16abe2bff11b89a0230386a3895596eba3aa45db93d93 , build time : Sun, 19 Nov 2023 02:45:56 UTC
  
linux-tools-6.1.62-1.ph5.x86_64.rpm | size : 2.2M , sha256 : afbf01352e072bde84dd996f5aa4c380389c3846c1bf4141dd491fda31a90126 , build time : Sun, 19 Nov 2023 02:46:10 UTC
  
linux-rt-6.1.62-1.ph5.x86_64.rpm | size : 34M , sha256 : f151fe4243cf5633127dc987352245008443971e26e9d9cadece2f6376e0e672 , build time : Sun, 19 Nov 2023 04:26:32 UTC
  
linux-rt-devel-6.1.62-1.ph5.x86_64.rpm | size : 12M , sha256 : 6f2df14ba5063cff483afbafb20ffbc84b58420d3db71268c66a4b31cdcb6dd3 , build time : Sun, 19 Nov 2023 02:46:10 UTC
  
linux-rt-docs-6.1.62-1.ph5.x86_64.rpm | size : 9.2M , sha256 : bd52580fc968cab7dc1e4983e8ae25ef0663f065f1dbaa6507030da60994698a , build time : Sun, 19 Nov 2023 02:46:10 UTC
  
linux-esx-6.1.62-1.ph5.x86_64.rpm | size : 17M , sha256 : 9a64d066990164757dae04cf2b7a92613161ffbf2fc6e1f3a34d81dd95d3ac16 , build time : Sun, 19 Nov 2023 04:26:49 UTC
  
linux-esx-devel-6.1.62-1.ph5.x86_64.rpm | size : 12M , sha256 : 9f406863284a9c85959b4c431d458705b515f10041bde84bfda224dfff6c0cf5 , build time : Sun, 19 Nov 2023 02:45:56 UTC
  
linux-esx-docs-6.1.62-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 2a9ddeb3f3c33657983fb5f03d6b23746302ab3d5904212e684ff44ad057f690 , build time : Sun, 19 Nov 2023 02:45:56 UTC
  
linux-secure-6.1.62-1.ph5.x86_64.rpm | size : 30M , sha256 : b7a904b61a9706ff5f0e4dfbf813660c8c4c858d261fc05a6c3c895653c7ac6d , build time : Sun, 19 Nov 2023 04:25:21 UTC
  
linux-secure-devel-6.1.62-1.ph5.x86_64.rpm | size : 12M , sha256 : 19f661f69e2088ed4452bd64b69e5affec6e5776f887a2eadcdb3d9819f6ff43 , build time : Sun, 19 Nov 2023 02:45:56 UTC
  
linux-secure-docs-6.1.62-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 00d0fc467269d63eb3b16abe2bff11b89a0230386a3895596eba3aa45db93d93 , build time : Sun, 19 Nov 2023 02:45:56 UTC
  
openssl-3.0.9-8.ph5.x86_64.rpm | size : 344K , sha256 : 120972690d87e7d41b130237a5ce1e54484b05fe0c33353d2a8273349437a5b8 , build time : Sun, 19 Nov 2023 02:42:03 UTC
  
openssl-c_rehash-3.0.9-8.ph5.x86_64.rpm | size : 16K , sha256 : 9484c5c058a5ac775355233de9e988fc26a0916423cd2f717a9e2d486e8aa53d , build time : Sun, 19 Nov 2023 02:42:03 UTC
  
openssl-devel-3.0.9-8.ph5.x86_64.rpm | size : 4.8M , sha256 : d6b152b8c181cdf6209f292feb9a79881e047cdeaf77e65525a6572f8a602e65 , build time : Sun, 19 Nov 2023 02:42:03 UTC
  
openssl-docs-3.0.9-8.ph5.x86_64.rpm | size : 2.0M , sha256 : fb3cb0960f8cc47e2640733e8173f8eba9ed4f8d8d8d761c984398239eaa1a4a , build time : Sun, 19 Nov 2023 02:42:03 UTC
  
openssl-libs-3.0.9-8.ph5.x86_64.rpm | size : 1.9M , sha256 : 84f2a5ae9f27547c142d2d5477ad9c203403d7a77be6e7849a80340b2119c380 , build time : Sun, 19 Nov 2023 02:42:03 UTC
  
openssl-perl-3.0.9-8.ph5.x86_64.rpm | size : 20K , sha256 : dbd7faf9a1ef570fd4c3992bdf40c6db40f321239fcc839d3686118769206b28 , build time : Sun, 19 Nov 2023 02:42:03 UTC
