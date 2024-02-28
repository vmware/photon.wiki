



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0429
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2023-07-18
  
Affected Release: 4.0

## Details
  
Updates of ['podman', 'bindutils', 'fuse-overlayfs-snapshotter'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
fuse-overlayfs-snapshotter - ['[CVE-2021-43816](https://nvd.nist.gov/vuln/detail/CVE-2021-43816)']

### Important
  
podman - ['[CVE-2023-25173](https://nvd.nist.gov/vuln/detail/CVE-2023-25173)', '[CVE-2023-28642](https://nvd.nist.gov/vuln/detail/CVE-2023-28642)', '[CVE-2022-2990](https://nvd.nist.gov/vuln/detail/CVE-2022-2990)', '[CVE-2023-27561](https://nvd.nist.gov/vuln/detail/CVE-2023-27561)', '[CVE-2019-19921](https://nvd.nist.gov/vuln/detail/CVE-2019-19921)']
  
bindutils - ['[CVE-2023-2829](https://nvd.nist.gov/vuln/detail/CVE-2023-2829)']
  
fuse-overlayfs-snapshotter - ['[CVE-2023-25173](https://nvd.nist.gov/vuln/detail/CVE-2023-25173)', '[CVE-2022-23648](https://nvd.nist.gov/vuln/detail/CVE-2022-23648)']

### Moderate
  
podman - ['[CVE-2023-25153](https://nvd.nist.gov/vuln/detail/CVE-2023-25153)', '[CVE-2023-25809](https://nvd.nist.gov/vuln/detail/CVE-2023-25809)', '[CVE-2022-23471](https://nvd.nist.gov/vuln/detail/CVE-2022-23471)']
  
fuse-overlayfs-snapshotter - ['[CVE-2023-25153](https://nvd.nist.gov/vuln/detail/CVE-2023-25153)', '[CVE-2022-31030](https://nvd.nist.gov/vuln/detail/CVE-2022-31030)', '[CVE-2022-23471](https://nvd.nist.gov/vuln/detail/CVE-2022-23471)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
podman-4.5.1-1.ph4.x86_64.rpm | size : 15M , sha256 : 9fac2bfe53680a0440a006938aa2a5f5822b9a735b38b5378e9a1dcf8647f6bc , build time : Mon, 17 Jul 2023 21:54:42 UTC
  
podman-gvproxy-4.5.1-1.ph4.x86_64.rpm | size : 3.4M , sha256 : 7132eb76faac51f6caf64b408b6fef498a669dfc28aab6937093d35364aee12d , build time : Mon, 17 Jul 2023 21:54:42 UTC
  
podman-plugins-4.5.1-1.ph4.x86_64.rpm | size : 1.2M , sha256 : 0d166bf7a27631f2498f2f1b7a23ba210c38fc7f1661e87b2f8e15a85e334b3d , build time : Mon, 17 Jul 2023 21:54:42 UTC
  
podman-remote-4.5.1-1.ph4.x86_64.rpm | size : 9.5M , sha256 : ea523839c4f2528aeac64317d78bebc26a789b7b646964a7136f110ce294e520 , build time : Mon, 17 Jul 2023 21:54:42 UTC
  
podman-tests-4.5.1-1.ph4.x86_64.rpm | size : 152K , sha256 : 6d3edbdb00ae818bd2abc8d79e21eed227a253eb527684f5283d37e96d88858b , build time : Mon, 17 Jul 2023 21:54:42 UTC
  
bindutils-9.16.42-1.ph4.x86_64.rpm | size : 2.0M , sha256 : ebda6f70875f05e8ec1bcd627065211b8e805a0a713fb4ebd492549fb633b5ed , build time : Mon, 17 Jul 2023 21:53:31 UTC
  
fuse-overlayfs-snapshotter-1.0.6-1.ph4.x86_64.rpm | size : 3.2M , sha256 : 2caef093f7983cd89b8394f32ca5a8ad495b6310a3a4c07128a49f446654668a , build time : Mon, 17 Jul 2023 21:54:11 UTC
