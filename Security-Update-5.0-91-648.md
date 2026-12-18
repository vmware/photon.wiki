



# Critical Photon OS Security Update

## Summary

Advisory Id     : PHSA-2025-5.0-91-0648

Type            : Security

Severity        : ['Critical', 'Important', 'Moderate']

Issue date      : 2025-10-21

Affected Release: 5.0-91

## Details

Updates of ['krb5', 'linux', 'linux-esx', 'samba-client', 'openssl', 'gdb'] packages of Photon OS have been released.
## Affected Packages

### Critical

samba-client - ['[CVE-2025-10230](https://nvd.nist.gov/vuln/detail/CVE-2025-10230)', '[BDSA-2025-13946](https://nvd.nist.gov/vuln/detail/BDSA-2025-13946)']

openssl - ['[CVE-2025-9230](https://nvd.nist.gov/vuln/detail/CVE-2025-9230)']

### Important

krb5 - ['[BDSA-2025-0719](https://nvd.nist.gov/vuln/detail/BDSA-2025-0719)', '[CVE-2025-24528](https://nvd.nist.gov/vuln/detail/CVE-2025-24528)']

linux - ['[CVE-2024-35949](https://nvd.nist.gov/vuln/detail/CVE-2024-35949)']

linux-esx - ['[CVE-2024-35949](https://nvd.nist.gov/vuln/detail/CVE-2024-35949)']

### Moderate

openssl - ['[CVE-2025-9232](https://nvd.nist.gov/vuln/detail/CVE-2025-9232)']

gdb - ['[CVE-2023-39128](https://nvd.nist.gov/vuln/detail/CVE-2023-39128)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

krb5-1.20.2-10.ph5.x86_64.rpm | size : 1.1M , sha256 : ea6c6a662a50c0bc815f8952a5b106b011997a3e47da9605b5cc6dbed620007e , build time : Tue, 21 Oct 2025 12:43:22 UTC

krb5-devel-1.20.2-10.ph5.x86_64.rpm | size : 140K , sha256 : 72b16a291e652911824068c8615b170d16da3e9e615c54ce82e6e75b76537232 , build time : Tue, 21 Oct 2025 12:43:22 UTC

krb5-doc-1.20.2-10.ph5.x86_64.rpm | size : 96K , sha256 : 1215dac82e0ec16f067e3f2cd3cb46f813c5395bbae01d943fb814a9e64594c7 , build time : Tue, 21 Oct 2025 12:43:22 UTC

krb5-lang-1.20.2-10.ph5.x86_64.rpm | size : 68K , sha256 : 64d23d6845ffef3ba1bf68d5ac19f0752440ca723015d33c70a135b3d2a5bdd0 , build time : Tue, 21 Oct 2025 12:43:22 UTC

linux-6.1.155-5.ph5.x86_64.rpm | size : 46M , sha256 : 0823ac5fedabc22510ba1a3c17cdfc280fadadaf551f8700347d7b76c24131f4 , build time : Tue, 21 Oct 2025 12:55:43 UTC

linux-devel-6.1.155-5.ph5.x86_64.rpm | size : 13M , sha256 : 8fd3dd37a5905fc45e1abdff055ecacf1841a0a55a6550286631ea21a9536bfa , build time : Tue, 21 Oct 2025 12:55:43 UTC

linux-docs-6.1.155-5.ph5.x86_64.rpm | size : 9.3M , sha256 : bc6b9d1f469f038bfc32d153b5e1c32758ae6fee011f904ab71b01dca3462e42 , build time : Tue, 21 Oct 2025 12:55:43 UTC

linux-drivers-gpu-6.1.155-5.ph5.x86_64.rpm | size : 5.2M , sha256 : d78ededbfa10aa6ef953be69a9e5a30f69f7921acd2260f2e354cc9ef4131c4f , build time : Tue, 21 Oct 2025 12:55:43 UTC

linux-drivers-sound-6.1.155-5.ph5.x86_64.rpm | size : 1012K , sha256 : f349ac1f46ede22b0a43edfccb9dec7f38b9b2e9aec683d0bea4ecf4c8e8e3b2 , build time : Tue, 21 Oct 2025 12:55:43 UTC

linux-esx-6.1.155-5.ph5.x86_64.rpm | size : 17M , sha256 : 5dc5d7e77ee62f864623b56ad947c652ce764f24816a6b32abd24cf10c39fbb3 , build time : Tue, 21 Oct 2025 12:56:00 UTC

linux-esx-devel-6.1.155-5.ph5.x86_64.rpm | size : 12M , sha256 : 92b61802a6265e7d522255c626dd6154c02080750104c612d28fcc32990f3a96 , build time : Tue, 21 Oct 2025 12:56:00 UTC

linux-esx-docs-6.1.155-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 78447234c8a7484aebdeb27a3f71f619a6045aafaed511be754b1bdb60308434 , build time : Tue, 21 Oct 2025 12:56:00 UTC

linux-python3-perf-6.1.155-5.ph5.x86_64.rpm | size : 216K , sha256 : 16ff6998d884007d11b49329e6c4fcf274e93367d3872d30c772bdd42f2db8c9 , build time : Tue, 21 Oct 2025 12:55:43 UTC

linux-rt-6.1.155-5.ph5.x86_64.rpm | size : 33M , sha256 : 2bee05ac81f953af85a0e81d62bbca0044e54d39ec724ec0475e74f2519d9f1a , build time : Tue, 21 Oct 2025 12:55:47 UTC

linux-rt-devel-6.1.155-5.ph5.x86_64.rpm | size : 12M , sha256 : 69452c2a2ad7b1aad4d993a02340a1483f624e1541e7e946d20bf9a431563793 , build time : Tue, 21 Oct 2025 12:55:47 UTC

linux-rt-docs-6.1.155-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 438ee5fdc7bca7999b5f9201def1d72aa8e82efa1248f54da3f0c7651bbc01bd , build time : Tue, 21 Oct 2025 12:55:47 UTC

linux-rt-stalld-ebpf-plugin-6.1.155-5.ph5.x86_64.rpm | size : 104K , sha256 : ff4c6b85cb6eaeaf4449965447991e63cf99b7f1cd57c895b6483f2aa1caa959 , build time : Tue, 21 Oct 2025 12:55:47 UTC

linux-tools-6.1.155-5.ph5.x86_64.rpm | size : 2.1M , sha256 : d4639f72734449701a2bdfef81498e260551d2aa1de6acf1d033012bb733ee3c , build time : Tue, 21 Oct 2025 12:55:43 UTC

linux-esx-6.1.155-5.ph5.x86_64.rpm | size : 17M , sha256 : 5dc5d7e77ee62f864623b56ad947c652ce764f24816a6b32abd24cf10c39fbb3 , build time : Tue, 21 Oct 2025 12:56:00 UTC

linux-esx-devel-6.1.155-5.ph5.x86_64.rpm | size : 12M , sha256 : 92b61802a6265e7d522255c626dd6154c02080750104c612d28fcc32990f3a96 , build time : Tue, 21 Oct 2025 12:56:00 UTC

linux-esx-docs-6.1.155-5.ph5.x86_64.rpm | size : 9.3M , sha256 : 78447234c8a7484aebdeb27a3f71f619a6045aafaed511be754b1bdb60308434 , build time : Tue, 21 Oct 2025 12:56:00 UTC

samba-client-4.19.3-4.ph5.x86_64.rpm | size : 1.2M , sha256 : 000b84d584467d8f973c2326a77818252156cebdda9cfe0eabaf6c0c36d56381 , build time : Tue, 21 Oct 2025 12:45:24 UTC

samba-client-devel-4.19.3-4.ph5.x86_64.rpm | size : 216K , sha256 : 57c3031929b9e1a88642a3997c3e46aa142ef629f3a238fbeabc285bddd70f38 , build time : Tue, 21 Oct 2025 12:45:24 UTC

samba-client-libs-4.19.3-4.ph5.x86_64.rpm | size : 6.1M , sha256 : 6dcb5d09a4d1521c4fccfcf5fb79045881bfa5365ee038726612de7045073b39 , build time : Tue, 21 Oct 2025 12:45:24 UTC

openssl-3.0.18-1.ph5.x86_64.rpm | size : 352K , sha256 : 5061b262e7376546fefb0f8fe48a0be1a2857168fbeaab731a3081b44ba73341 , build time : Tue, 21 Oct 2025 12:40:33 UTC

openssl-c_rehash-3.0.18-1.ph5.x86_64.rpm | size : 20K , sha256 : cb6ff7967907a34998a0986bde888082c58760af2ae211b1fd209f79b05ff74e , build time : Tue, 21 Oct 2025 12:40:33 UTC

openssl-devel-3.0.18-1.ph5.x86_64.rpm | size : 4.4M , sha256 : 5051509b2fdd4cb529fbb0e6f2ee85eed27b4895ab31500d856a718087c33a8c , build time : Tue, 21 Oct 2025 12:40:33 UTC

openssl-docs-3.0.18-1.ph5.x86_64.rpm | size : 1.9M , sha256 : ad70770563a0aee42eb0576d2cb7ce94b7eae39b867f4b9755b07829c55a1796 , build time : Tue, 21 Oct 2025 12:40:33 UTC

openssl-libs-3.0.18-1.ph5.x86_64.rpm | size : 2.0M , sha256 : 6872a857c994e97f2779a41b42bc54d33a109e50acb081824b816e1793030eff , build time : Tue, 21 Oct 2025 12:40:33 UTC

openssl-perl-3.0.18-1.ph5.x86_64.rpm | size : 24K , sha256 : 12785e3cae73ae44a8715475f54be98717522c57c6fe089fe44c60102ba0dc5a , build time : Tue, 21 Oct 2025 12:40:33 UTC

gdb-13.2-6.ph5.x86_64.rpm | size : 4.9M , sha256 : 262e9a10d21355d9edf149508fb207278d15d860e00b5be7b9cb78393806a9a9 , build time : Tue, 21 Oct 2025 12:43:23 UTC

gdb-minimal-13.2-6.ph5.x86_64.rpm | size : 3.5M , sha256 : 0620bf519f203de9e5b8acb5c138cdf0312deafe5b295e9325c4cb3f6308ab57 , build time : Tue, 21 Oct 2025 12:43:23 UTC
