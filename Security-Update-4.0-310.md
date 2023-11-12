



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-4.0-0310
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2023-01-09
  
Affected Release: 4.0

## Details
  
Updates of ['systemd', 'squid'] packages of Photon OS have been released.
## Affected Packages

### Important
  
squid - ['[CVE-2022-41318](https://nvd.nist.gov/vuln/detail/CVE-2022-41318)']

### Moderate
  
systemd - ['[CVE-2022-3821](https://nvd.nist.gov/vuln/detail/CVE-2022-3821)']
  
squid - ['[CVE-2022-41317](https://nvd.nist.gov/vuln/detail/CVE-2022-41317)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
systemd-247.13-1.ph4.x86_64.rpm | size : 7.3M , sha256 : c570278d40cf2aa36f386e83c15a2e011a2a894deed8727167abbd608cc11bff , build time : Mon, 09 Jan 2023 16:38:39 UTC
  
systemd-container-247.13-1.ph4.x86_64.rpm | size : 212K , sha256 : 5ee38c1618c39e642fd24b1e7986457ecbd04d41451c00087b6f7a25d606b30f , build time : Mon, 09 Jan 2023 16:38:39 UTC
  
systemd-devel-247.13-1.ph4.x86_64.rpm | size : 44K , sha256 : 780f51ed1b49f997801e4e2615c26178ee18136028b4af7abc6d07ecaa9aa7c5 , build time : Mon, 09 Jan 2023 16:38:39 UTC
  
systemd-journal-remote-247.13-1.ph4.x86_64.rpm | size : 72K , sha256 : ad650f93507c7b43baf82760431e248c0129027f131595c78156b2fb53567299 , build time : Mon, 09 Jan 2023 16:38:39 UTC
  
systemd-lang-247.13-1.ph4.x86_64.rpm | size : 96K , sha256 : 1de6c3f1716c7d04addba26312a3151cc73664ad7c2f9aceb5b8d1c75c380155 , build time : Mon, 09 Jan 2023 16:38:39 UTC
  
systemd-libs-247.13-1.ph4.x86_64.rpm | size : 548K , sha256 : 19db990a073f91647fc3a2e516ca3285b04a758a6911e82119af97f93051a9bc , build time : Mon, 09 Jan 2023 16:38:39 UTC
  
systemd-pam-247.13-1.ph4.x86_64.rpm | size : 208K , sha256 : b928e77bf98d603df27992b6607aa9860192c9803116ad7ea024d4fcbb6ca511 , build time : Mon, 09 Jan 2023 16:38:39 UTC
  
systemd-rpm-macros-247.13-1.ph4.noarch.rpm | size : 20K , sha256 : 65fcea52788646bc49a891235f0187080c814e513edd611f8a13af3ff5618672 , build time : Mon, 09 Jan 2023 16:38:39 UTC
  
systemd-tests-247.13-1.ph4.x86_64.rpm | size : 4.0M , sha256 : 6f2e3c13105ae0cfcd1c7f52a50c2c29423e00e2922e7765785c810a6e826b40 , build time : Mon, 09 Jan 2023 16:38:39 UTC
  
systemd-udev-247.13-1.ph4.x86_64.rpm | size : 1.3M , sha256 : e0a965cd72fa8520da39ca61b4f6ca95fede3e1351e7b0da67b1c4bfb54e35cd , build time : Mon, 09 Jan 2023 16:38:39 UTC
  
squid-4.17-2.ph4.x86_64.rpm | size : 3.5M , sha256 : d45c535d417950f1376eac045bb103400059c919e4b5efd0e90271e61695eaf1 , build time : Mon, 09 Jan 2023 16:44:16 UTC
