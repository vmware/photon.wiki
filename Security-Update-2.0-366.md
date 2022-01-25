



# Moderate Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0366
  
Type            : Security
  
Severity        : ['Moderate']
  
Issue date      : 2021-06-30
  
Affected Release: 2.0

## Details
  
Updates of ['linux-aws', 'linux-secure', 'linux-esx', 'linux', 'curl'] packages of Photon OS have been released.
## Affected Packages

### Moderate
  
linux-aws - ['[CVE-2021-29650](https://nvd.nist.gov/vuln/detail/CVE-2021-29650)']
  
linux-secure - ['[CVE-2021-29650](https://nvd.nist.gov/vuln/detail/CVE-2021-29650)']
  
linux-esx - ['[CVE-2021-29650](https://nvd.nist.gov/vuln/detail/CVE-2021-29650)']
  
linux - ['[CVE-2021-3573](https://nvd.nist.gov/vuln/detail/CVE-2021-3573)', 
'[CVE-2021-3564](https://nvd.nist.gov/vuln/detail/CVE-2021-3564)', 
'[CVE-2021-38208](https://nvd.nist.gov/vuln/detail/CVE-2021-38208)', 
'[CVE-2021-29650](https://nvd.nist.gov/vuln/detail/CVE-2021-29650)', 
'[CVE-2020-26147](https://nvd.nist.gov/vuln/detail/CVE-2020-26147)', 
'[CVE-2020-26139](https://nvd.nist.gov/vuln/detail/CVE-2020-26139)']
  
curl - ['[CVE-2021-22897](https://nvd.nist.gov/vuln/detail/CVE-2021-22897)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-secure', 'linux-esx', 'linux'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-aws-drivers-gpu-4.9.273-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
de946215ec5f0671858e0ebf41d18407b649b9831853801a22d6fe336013066c , build time : Fri, 02 Jul 2021 03:32:09 UTC
  
linux-aws-devel-4.9.273-1.ph2.x86_64.rpm | size : 11M , sha256 : 
566c47ec97a35e2b4b044c9d687c63926afc581c4f4487da298db6ab25076e46 , build time : Fri, 02 Jul 2021 03:32:09 UTC
  
linux-aws-docs-4.9.273-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2996feaa64999ca1ee1a9ba29cd8fc5b541809738bf9680c5b8f274fb9a617b7 , build time : Fri, 02 Jul 2021 03:32:09 UTC
  
linux-aws-sound-4.9.273-1.ph2.x86_64.rpm | size : 272K , sha256 : 
5047adccc107782827882f0d8057eef58606b8ce6927426bee41ac3e5c41d35f , build time : Fri, 02 Jul 2021 03:32:09 UTC
  
linux-aws-4.9.273-1.ph2.x86_64.rpm | size : 17M , sha256 : 
3ee3564fef334fa01787630680b780cecfd4b9a34c61bc3996a399209447387f , build time : Fri, 02 Jul 2021 03:32:09 UTC
  
linux-aws-oprofile-4.9.273-1.ph2.x86_64.rpm | size : 44K , sha256 : 
f54cd6366a7a21a38129fe22f5d7e6363ab642da9e750a1307354864c507bcbd , build time : Fri, 02 Jul 2021 03:32:09 UTC
  
linux-secure-4.9.273-1.ph2.x86_64.rpm | size : 22M , sha256 : 
61e2e94519062692a6700175bfb02eb80bccae91b34da331e6ff8ec121c375bb , build time : Fri, 02 Jul 2021 04:41:33 UTC
  
linux-secure-lkcm-4.9.273-1.ph2.x86_64.rpm | size : 32K , sha256 : 
4567320c35d7d9cbcc6067d24ce2143e4450b3a0fdcf18a0d36e7837bc2f5671 , build time : Fri, 02 Jul 2021 03:28:55 UTC
  
linux-secure-docs-4.9.273-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d54228d2c353bfdebe3635e6d61c9af0e814e46aa74610ed2c67126f7ae90712 , build time : Fri, 02 Jul 2021 03:28:55 UTC
  
linux-secure-devel-4.9.273-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c79452e14e2819761f50c9aa7b14181930d92b380a4eca45c31ffb1ecdd2883d , build time : Fri, 02 Jul 2021 03:28:55 UTC
  
linux-esx-4.9.273-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
0db930901cf4c70ec88f92df4a7fb5687aed7a4bd54218bb85be56ebcef52ead , build time : Fri, 02 Jul 2021 04:40:43 UTC
  
linux-esx-devel-4.9.273-1.ph2.x86_64.rpm | size : 11M , sha256 : 
4759f613cd469d73d5209a498b2c48d148ab17378fdbb5ef4cbb167957218950 , build time : Fri, 02 Jul 2021 03:27:04 UTC
  
linux-esx-docs-4.9.273-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
75f0aa71868967e0c0afb71397930e98d4eac796016d63cc2536582b11bab170 , build time : Fri, 02 Jul 2021 03:27:04 UTC
  
linux-oprofile-4.9.273-1.ph2.x86_64.rpm | size : 56K , sha256 : 
30dfa77823d5ce54fc55c51ac6e05a9f470b6b8bc351bf0810a21bf3aeca012f , build time : Fri, 02 Jul 2021 03:33:29 UTC
  
linux-esx-docs-4.9.273-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
75f0aa71868967e0c0afb71397930e98d4eac796016d63cc2536582b11bab170 , build time : Fri, 02 Jul 2021 03:27:04 UTC
  
linux-tools-4.9.273-1.ph2.x86_64.rpm | size : 8.3M , sha256 : 
ea874e54e8a8dea57ec5fbf8cb2cdb08787e9901438a4fa7f0a63509e1da8649 , build time : Fri, 02 Jul 2021 03:33:29 UTC
  
linux-secure-4.9.273-1.ph2.x86_64.rpm | size : 22M , sha256 : 
61e2e94519062692a6700175bfb02eb80bccae91b34da331e6ff8ec121c375bb , build time : Fri, 02 Jul 2021 04:41:33 UTC
  
linux-secure-lkcm-4.9.273-1.ph2.x86_64.rpm | size : 32K , sha256 : 
4567320c35d7d9cbcc6067d24ce2143e4450b3a0fdcf18a0d36e7837bc2f5671 , build time : Fri, 02 Jul 2021 03:28:55 UTC
  
linux-secure-devel-4.9.273-1.ph2.x86_64.rpm | size : 11M , sha256 : 
c79452e14e2819761f50c9aa7b14181930d92b380a4eca45c31ffb1ecdd2883d , build time : Fri, 02 Jul 2021 03:28:55 UTC
  
linux-aws-drivers-gpu-4.9.273-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
de946215ec5f0671858e0ebf41d18407b649b9831853801a22d6fe336013066c , build time : Fri, 02 Jul 2021 03:32:09 UTC
  
linux-sound-4.9.273-1.ph2.x86_64.rpm | size : 276K , sha256 : 
65843be32aa8c48a0aa924392b5a0b4b28199596fd33eefa3420ea003f4d189c , build time : Fri, 02 Jul 2021 03:33:29 UTC
  
linux-aws-docs-4.9.273-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
2996feaa64999ca1ee1a9ba29cd8fc5b541809738bf9680c5b8f274fb9a617b7 , build time : Fri, 02 Jul 2021 03:32:09 UTC
  
linux-esx-4.9.273-1.ph2.x86_64.rpm | size : 8.9M , sha256 : 
0db930901cf4c70ec88f92df4a7fb5687aed7a4bd54218bb85be56ebcef52ead , build time : Fri, 02 Jul 2021 04:40:43 UTC
  
linux-secure-docs-4.9.273-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
d54228d2c353bfdebe3635e6d61c9af0e814e46aa74610ed2c67126f7ae90712 , build time : Fri, 02 Jul 2021 03:28:55 UTC
  
linux-drivers-gpu-4.9.273-1.ph2.x86_64.rpm | size : 1.5M , sha256 : 
3f6cfa3adf255b38f9e0ffc81e7c61acb1b5302686ad3cdd572288dd95671c07 , build time : Fri, 02 Jul 2021 03:33:29 UTC
  
linux-4.9.273-1.ph2.x86_64.rpm | size : 20M , sha256 : 280252c5c523ee707101de3bee1e0debfd8b4e3b3018c7e77b6266ede6a2b072 
, build time : Fri, 02 Jul 2021 04:40:36 UTC
  
linux-aws-oprofile-4.9.273-1.ph2.x86_64.rpm | size : 44K , sha256 : 
f54cd6366a7a21a38129fe22f5d7e6363ab642da9e750a1307354864c507bcbd , build time : Fri, 02 Jul 2021 03:32:09 UTC
  
linux-api-headers-4.9.273-1.ph2.noarch.rpm | size : 1.2M , sha256 : 
e6eb82af121c3f9a44ef44a4f8733b8fa0945b42789c4fabad08768c3da6dc63 , build time : Fri, 02 Jul 2021 02:49:48 UTC
  
linux-aws-devel-4.9.273-1.ph2.x86_64.rpm | size : 11M , sha256 : 
566c47ec97a35e2b4b044c9d687c63926afc581c4f4487da298db6ab25076e46 , build time : Fri, 02 Jul 2021 03:32:09 UTC
  
linux-docs-4.9.273-1.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ac267f2524ea04bdf7024146c6280f65bbf6da7397e239797aedd6beede2591f , build time : Fri, 02 Jul 2021 03:33:29 UTC
  
linux-esx-devel-4.9.273-1.ph2.x86_64.rpm | size : 11M , sha256 : 
4759f613cd469d73d5209a498b2c48d148ab17378fdbb5ef4cbb167957218950 , build time : Fri, 02 Jul 2021 03:27:04 UTC
  
linux-aws-4.9.273-1.ph2.x86_64.rpm | size : 17M , sha256 : 
3ee3564fef334fa01787630680b780cecfd4b9a34c61bc3996a399209447387f , build time : Fri, 02 Jul 2021 03:32:09 UTC
  
linux-aws-sound-4.9.273-1.ph2.x86_64.rpm | size : 272K , sha256 : 
5047adccc107782827882f0d8057eef58606b8ce6927426bee41ac3e5c41d35f , build time : Fri, 02 Jul 2021 03:32:09 UTC
  
linux-devel-4.9.273-1.ph2.x86_64.rpm | size : 11M , sha256 : 
b21e8d01139633945696b65f83be0a8db582a7bec0e48df8a126663cac18a6ec , build time : Fri, 02 Jul 2021 03:33:29 UTC
  
curl-libs-7.75.0-3.ph2.x86_64.rpm | size : 292K , sha256 : 
a1bce7f62cd7651d7a3bf92b44b7fcf36c575e79c797020eb18dc12082316411 , build time : Fri, 02 Jul 2021 03:00:32 UTC
  
curl-7.75.0-3.ph2.x86_64.rpm | size : 196K , sha256 : 14a4259303fcebbacb8db3a5dc773ac964cc69c128c1b8384b6c08b22eac0a91 ,
 build time : Fri, 02 Jul 2021 03:00:32 UTC
  
curl-devel-7.75.0-3.ph2.x86_64.rpm | size : 748K , sha256 : 
81c6f251ab283437d19edd5ba9dc87bcfce38bc8d7d037a75cc09e1cd8a01651 , build time : Fri, 02 Jul 2021 03:00:32 UTC
