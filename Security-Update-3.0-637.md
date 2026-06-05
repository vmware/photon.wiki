



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-3.0-0637
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-08-23
  
Affected Release: 3.0

## Details
  
Updates of ['haproxy', 'gdb', 'nxtgn-openssl', 'iperf'] packages of Photon OS have been released.
## Affected Packages

### Important
  
haproxy - ['[CVE-2023-40225](https://nvd.nist.gov/vuln/detail/CVE-2023-40225)']
  
gdb - ['[CVE-2021-3549](https://nvd.nist.gov/vuln/detail/CVE-2021-3549)']
  
iperf - ['[CVE-2023-38403](https://nvd.nist.gov/vuln/detail/CVE-2023-38403)']

### Moderate
  
gdb - ['[CVE-2022-4285](https://nvd.nist.gov/vuln/detail/CVE-2022-4285)', '[CVE-2022-38533](https://nvd.nist.gov/vuln/detail/CVE-2022-38533)']
  
nxtgn-openssl - ['[CVE-2023-3446](https://nvd.nist.gov/vuln/detail/CVE-2023-3446)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
haproxy-2.2.31-1.ph3.x86_64.rpm | size : 1.1M , sha256 : af1fd6c3786a592ce7f4e30e7ef5ccf69cc6d0814c1e98e11fe84029048fb1cb , build time : Tue, 22 Aug 2023 17:09:07 UTC
  
haproxy-doc-2.2.31-1.ph3.x86_64.rpm | size : 440K , sha256 : 048c166c268b931fd992545c9187c23be2ac4adc1f66e52fc4e884f099ede298 , build time : Tue, 22 Aug 2023 17:09:07 UTC
  
gdb-10.1-4.ph3.x86_64.rpm | size : 4.7M , sha256 : 098c43c6813a23be36140a9e5156b0b4607d55c4619881c8527a28f0d6943c2e , build time : Tue, 22 Aug 2023 17:11:36 UTC
  
nxtgn-openssl-1.1.1o-8.ph3.x86_64.rpm | size : 1.9M , sha256 : 29bbb374ee8d1a9d53e70e33bb5909cd88fba0506b0dbded5e6beeca31c349a3 , build time : Tue, 22 Aug 2023 17:15:20 UTC
  
nxtgn-openssl-c_rehash-1.1.1o-8.ph3.x86_64.rpm | size : 16K , sha256 : 63f3bcbfabf2920f182fcd5799236f71bb65cceaecf52d27840b8b62825ecb0b , build time : Tue, 22 Aug 2023 17:15:20 UTC
  
nxtgn-openssl-devel-1.1.1o-8.ph3.x86_64.rpm | size : 2.1M , sha256 : 78a700697293b6a00c9c5c99d94da1b04bc4880b050eb60ae31ec00adf93f3f7 , build time : Tue, 22 Aug 2023 17:15:20 UTC
  
nxtgn-openssl-perl-1.1.1o-8.ph3.x86_64.rpm | size : 16K , sha256 : ebb8ce184aef71a4102a156d23b009c2f3570cc5e057db9b721c9553b78ccd49 , build time : Tue, 22 Aug 2023 17:15:20 UTC
  
iperf-3.14-1.ph3.x86_64.rpm | size : 200K , sha256 : bd98e4a520fbca69ca521b61458ac9d64db8abab2c78f6232134a77aa9614ea9 , build time : Tue, 22 Aug 2023 17:09:06 UTC
  
iperf-doc-3.14-1.ph3.x86_64.rpm | size : 16K , sha256 : 1012032dd72edef859f868a059c7b6fda52949de9586fa05748021d8cfbc9bd6 , build time : Tue, 22 Aug 2023 17:09:06 UTC
