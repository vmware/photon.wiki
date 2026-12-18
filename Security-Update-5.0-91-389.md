



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2024-5.0-91-0389

Type            : Security

Severity        : ['Important', 'Moderate']

Issue date      : 2024-10-25

Affected Release: 5.0-91

## Details

Updates of ['linux-rt', 'linux', 'unbound', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important

linux-rt - ['[CVE-2024-46786](https://nvd.nist.gov/vuln/detail/CVE-2024-46786)']

linux - ['[CVE-2024-47670](https://nvd.nist.gov/vuln/detail/CVE-2024-47670)', '[CVE-2024-46786](https://nvd.nist.gov/vuln/detail/CVE-2024-46786)', '[CVE-2024-46811](https://nvd.nist.gov/vuln/detail/CVE-2024-46811)', '[CVE-2024-50193](https://nvd.nist.gov/vuln/detail/CVE-2024-50193)']

linux-esx - ['[CVE-2024-47670](https://nvd.nist.gov/vuln/detail/CVE-2024-47670)', '[CVE-2024-46786](https://nvd.nist.gov/vuln/detail/CVE-2024-46786)', '[CVE-2024-46811](https://nvd.nist.gov/vuln/detail/CVE-2024-46811)', '[CVE-2024-50193](https://nvd.nist.gov/vuln/detail/CVE-2024-50193)']

### Moderate

linux - ['[CVE-2024-47672](https://nvd.nist.gov/vuln/detail/CVE-2024-47672)', '[CVE-2024-44931](https://nvd.nist.gov/vuln/detail/CVE-2024-44931)', '[CVE-2024-41016](https://nvd.nist.gov/vuln/detail/CVE-2024-41016)', '[CVE-2024-46809](https://nvd.nist.gov/vuln/detail/CVE-2024-46809)', '[CVE-2024-47673](https://nvd.nist.gov/vuln/detail/CVE-2024-47673)', '[CVE-2024-27017](https://nvd.nist.gov/vuln/detail/CVE-2024-27017)', '[CVE-2024-47671](https://nvd.nist.gov/vuln/detail/CVE-2024-47671)', '[CVE-2024-46834](https://nvd.nist.gov/vuln/detail/CVE-2024-46834)', '[CVE-2024-46841](https://nvd.nist.gov/vuln/detail/CVE-2024-46841)']

unbound - ['[CVE-2024-8508](https://nvd.nist.gov/vuln/detail/CVE-2024-8508)']

linux-esx - ['[CVE-2024-47672](https://nvd.nist.gov/vuln/detail/CVE-2024-47672)', '[CVE-2024-44931](https://nvd.nist.gov/vuln/detail/CVE-2024-44931)', '[CVE-2024-41016](https://nvd.nist.gov/vuln/detail/CVE-2024-41016)', '[CVE-2024-46809](https://nvd.nist.gov/vuln/detail/CVE-2024-46809)', '[CVE-2024-47673](https://nvd.nist.gov/vuln/detail/CVE-2024-47673)', '[CVE-2024-27017](https://nvd.nist.gov/vuln/detail/CVE-2024-27017)', '[CVE-2024-47671](https://nvd.nist.gov/vuln/detail/CVE-2024-47671)', '[CVE-2024-46834](https://nvd.nist.gov/vuln/detail/CVE-2024-46834)', '[CVE-2024-46841](https://nvd.nist.gov/vuln/detail/CVE-2024-46841)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux-rt', 'linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information

linux-rt-6.1.112-1.ph5.x86_64.rpm | size : 33M , sha256 : a42a625020578c9d3ffc0eba3cc6242d21825269a9ef9948f53c2d9e4bf20df5 , build time : Fri, 25 Oct 2024 13:55:19 UTC

linux-rt-devel-6.1.112-1.ph5.x86_64.rpm | size : 12M , sha256 : 81700b302942cf49aa7d2fed48417693efa503eeb1a3b091c1f6de3a94281609 , build time : Fri, 25 Oct 2024 12:40:14 UTC

linux-rt-docs-6.1.112-1.ph5.x86_64.rpm | size : 9.3M , sha256 : f3dae23cbdedb6b40395b60be7f97934d05e712df24baacce4d8be9223c6380d , build time : Fri, 25 Oct 2024 12:40:14 UTC

linux-rt-stalld-ebpf-plugin-6.1.112-1.ph5.x86_64.rpm | size : 96K , sha256 : 3a77d624e23d783fc8d7adebd470319331e00e08c847491a349368195f8ab710 , build time : Fri, 25 Oct 2024 12:40:14 UTC

linux-6.1.112-1.ph5.x86_64.rpm | size : 47M , sha256 : 7cd389118fb13a921f9dd1ce3ba236ede3fc691c5762c6c05e9ef8e751ff2998 , build time : Fri, 25 Oct 2024 13:56:14 UTC

linux-devel-6.1.112-1.ph5.x86_64.rpm | size : 13M , sha256 : 394091f0d1aa76bf36f340eed8705344a12fdb5146a60ebfe052b35ff407aadc , build time : Fri, 25 Oct 2024 12:39:48 UTC

linux-docs-6.1.112-1.ph5.x86_64.rpm | size : 9.3M , sha256 : cd7c6d3ac3eded0aaad00a1a59cd9e4b794d3e7bbd96c6dc92e18d16ea3751f4 , build time : Fri, 25 Oct 2024 12:39:48 UTC

linux-drivers-gpu-6.1.112-1.ph5.x86_64.rpm | size : 6.0M , sha256 : 518dfad8fb7533f82446884b1cce46f61fb1e25d39314ea816de659bfc897b2b , build time : Fri, 25 Oct 2024 12:39:48 UTC

linux-drivers-sound-6.1.112-1.ph5.x86_64.rpm | size : 1000K , sha256 : 06fa1350aaeaea79458de9fd1082453d310e44886c2f2f20e69196f0a77dc8ca , build time : Fri, 25 Oct 2024 12:39:48 UTC

linux-esx-6.1.112-1.ph5.x86_64.rpm | size : 16M , sha256 : 80cd94253646589932d3e2d6944ee8b0c44056ccf116d2b194abd0be023211c5 , build time : Fri, 25 Oct 2024 13:56:15 UTC

linux-esx-devel-6.1.112-1.ph5.x86_64.rpm | size : 12M , sha256 : abbcf606ebe85971f19a4bb5b8458bf49be0b02ba7b02bb8f28ab2bcfae6465a , build time : Fri, 25 Oct 2024 12:39:37 UTC

linux-esx-docs-6.1.112-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 114474df7c63798b8dbe2976bc9c4c6cea6da1b184b0db356b2a89dcb1f86361 , build time : Fri, 25 Oct 2024 12:39:37 UTC

linux-python3-perf-6.1.112-1.ph5.x86_64.rpm | size : 204K , sha256 : 99a034764137785ad4bac27f75334003f7273e6366afcfed3bfbd84bccd23d2d , build time : Fri, 25 Oct 2024 12:39:48 UTC

linux-rt-6.1.112-1.ph5.x86_64.rpm | size : 33M , sha256 : a42a625020578c9d3ffc0eba3cc6242d21825269a9ef9948f53c2d9e4bf20df5 , build time : Fri, 25 Oct 2024 13:55:19 UTC

linux-rt-devel-6.1.112-1.ph5.x86_64.rpm | size : 12M , sha256 : 81700b302942cf49aa7d2fed48417693efa503eeb1a3b091c1f6de3a94281609 , build time : Fri, 25 Oct 2024 12:40:14 UTC

linux-rt-docs-6.1.112-1.ph5.x86_64.rpm | size : 9.3M , sha256 : f3dae23cbdedb6b40395b60be7f97934d05e712df24baacce4d8be9223c6380d , build time : Fri, 25 Oct 2024 12:40:14 UTC

linux-rt-stalld-ebpf-plugin-6.1.112-1.ph5.x86_64.rpm | size : 96K , sha256 : 3a77d624e23d783fc8d7adebd470319331e00e08c847491a349368195f8ab710 , build time : Fri, 25 Oct 2024 12:40:14 UTC

linux-tools-6.1.112-1.ph5.x86_64.rpm | size : 2.2M , sha256 : 58772ca7b1797a3bdd97901c99b9df89860dd07fa5a0bbb3b3140b7e32b7894a , build time : Fri, 25 Oct 2024 12:39:48 UTC

unbound-1.21.0-2.ph5.x86_64.rpm | size : 876K , sha256 : 28a13c9e3218bbba31b6a6e1e56d8e00ec479549c4024410571ecf2cc6ffa77f , build time : Fri, 25 Oct 2024 12:39:42 UTC

unbound-devel-1.21.0-2.ph5.x86_64.rpm | size : 20K , sha256 : 5a2c3426ae0e3a87b322829156390fc5423b0475968adad6d377080884e95ae4 , build time : Fri, 25 Oct 2024 12:39:42 UTC

unbound-docs-1.21.0-2.ph5.x86_64.rpm | size : 80K , sha256 : bdb895665eb04ab3a741fd5cfac85433e9cbaafccb36729278ce24f65a795770 , build time : Fri, 25 Oct 2024 12:39:42 UTC

linux-esx-6.1.112-1.ph5.x86_64.rpm | size : 16M , sha256 : 80cd94253646589932d3e2d6944ee8b0c44056ccf116d2b194abd0be023211c5 , build time : Fri, 25 Oct 2024 13:56:15 UTC

linux-esx-devel-6.1.112-1.ph5.x86_64.rpm | size : 12M , sha256 : abbcf606ebe85971f19a4bb5b8458bf49be0b02ba7b02bb8f28ab2bcfae6465a , build time : Fri, 25 Oct 2024 12:39:37 UTC

linux-esx-docs-6.1.112-1.ph5.x86_64.rpm | size : 9.3M , sha256 : 114474df7c63798b8dbe2976bc9c4c6cea6da1b184b0db356b2a89dcb1f86361 , build time : Fri, 25 Oct 2024 12:39:37 UTC
