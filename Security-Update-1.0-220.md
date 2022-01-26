



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0220
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-03-29
  
Affected Release: 1.0

## Details
  
Updates of ['systemd', 'cairo', 'libssh2', 'haproxy', 'dhcp', 'python2'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
python2 - ['[CVE-2019-9948](https://nvd.nist.gov/vuln/detail/CVE-2019-9948)']

### Important
  
systemd - ['[CVE-2018-6954](https://nvd.nist.gov/vuln/detail/CVE-2018-6954)']
  
libssh2 - ['[CVE-2019-3855](https://nvd.nist.gov/vuln/detail/CVE-2019-3855)']
  
haproxy - ['[CVE-2018-20103](https://nvd.nist.gov/vuln/detail/CVE-2018-20103)', 
'[CVE-2018-20102](https://nvd.nist.gov/vuln/detail/CVE-2018-20102)']
  
dhcp - ['[CVE-2018-5733](https://nvd.nist.gov/vuln/detail/CVE-2018-5733)', 
'[CVE-2017-3144](https://nvd.nist.gov/vuln/detail/CVE-2017-3144)']

### Moderate
  
cairo - ['[CVE-2018-19876](https://nvd.nist.gov/vuln/detail/CVE-2018-19876)', 
'[CVE-2018-18064](https://nvd.nist.gov/vuln/detail/CVE-2018-18064)', 
'[CVE-2019-6461](https://nvd.nist.gov/vuln/detail/CVE-2019-6461)', 
'[CVE-2019-6462](https://nvd.nist.gov/vuln/detail/CVE-2019-6462)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
systemd-228-52.ph1.x86_64.rpm | size : 13M , sha256 : 0f2e3d6437e0af110f13746afa1517ddf636e787f6b22fd973bdd94908ab7619 ,
 build time : Fri, 29 Mar 2019 10:17:31 UTC
  
systemd-debuginfo-228-52.ph1.x86_64.rpm | size : 67M , sha256 : 
45361c67dba22111ab28a67f29150c48d625ce43a18c27e1bdec654d78c065c1 , build time : Fri, 29 Mar 2019 10:17:31 UTC
  
cairo-debuginfo-1.16.0-1.ph1.x86_64.rpm | size : 68K , sha256 : 
4e57a86da04a4839b9f01dcc64b12e0748ffb16c1ae9c7a5626134fdf94b19b7 , build time : Fri, 29 Mar 2019 10:15:27 UTC
  
cairo-devel-1.16.0-1.ph1.x86_64.rpm | size : 44K , sha256 : 
5f7a041669c98296bf0e7e417ce7534f03c9241244fd3789c86cf9115d7c016e , build time : Fri, 29 Mar 2019 10:15:27 UTC
  
cairo-1.16.0-1.ph1.x86_64.rpm | size : 960K , sha256 : 229ea2549360bfe1ee658865c7ca6f210fb4e043cd8bef4ced4284263980a15c 
, build time : Fri, 29 Mar 2019 10:15:27 UTC
  
libssh2-devel-1.8.0-2.ph1.x86_64.rpm | size : 132K , sha256 : 
5145d338b5ac44670c1932dd5da9d099225668b462c90fdd3dbd0f4fdee34cd7 , build time : Fri, 29 Mar 2019 10:15:06 UTC
  
libssh2-debuginfo-1.8.0-2.ph1.x86_64.rpm | size : 408K , sha256 : 
d67c3c2ca075bc36c68075eda49a275ea08ccf7936139e19ff066dae2b2757c9 , build time : Fri, 29 Mar 2019 10:15:06 UTC
  
libssh2-1.8.0-2.ph1.x86_64.rpm | size : 88K , sha256 : 657bdbde06cfd4303e12c5d0a78075ca9d8ed046d0ed84b3bb9bc78025f19f4a 
, build time : Fri, 29 Mar 2019 10:15:06 UTC
  
haproxy-debuginfo-1.8.14-3.ph1.x86_64.rpm | size : 3.9M , sha256 : 
a2e10ffd30d818639607de2a721627ff55ead62af4822a63e8e739a922b72d96 , build time : Fri, 29 Mar 2019 10:21:47 UTC
  
haproxy-1.8.14-3.ph1.x86_64.rpm | size : 660K , sha256 : 
6f7af896fb0c94aabf3b3a6818348234cc1ec7d828b034a4ea60dba79c3dcd4d , build time : Fri, 29 Mar 2019 10:21:47 UTC
  
haproxy-doc-1.8.14-3.ph1.x86_64.rpm | size : 364K , sha256 : 
c5f0f08b5317f5b4a812f6c92ecaa224d443420ad945e16fb314ea6f43adf316 , build time : Fri, 29 Mar 2019 10:21:47 UTC
  
dhcp-libs-4.3.5-4.ph1.x86_64.rpm | size : 68K , sha256 : 
90641ebb668e0acb8f6d0f645d8c14725902e22c4ea68d00ef2d530a143165f9 , build time : Fri, 29 Mar 2019 10:22:49 UTC
  
dhcp-client-4.3.5-4.ph1.x86_64.rpm | size : 904K , sha256 : 
c7f849437eb1292c84015fcf223a36230d0ef49a895480ca84890aa58c5b2169 , build time : Fri, 29 Mar 2019 10:22:49 UTC
  
dhcp-debuginfo-4.3.5-4.ph1.x86_64.rpm | size : 7.3M , sha256 : 
5f5ea736a68c4e1530bff0af82a3181747b89ea7b84e18131697a83b2a715a38 , build time : Fri, 29 Mar 2019 10:22:49 UTC
  
dhcp-server-4.3.5-4.ph1.x86_64.rpm | size : 2.7M , sha256 : 
49a92e92c8b4bc5d12b6f54fc3446437956ff29386e483e131e930cfdaed1370 , build time : Fri, 29 Mar 2019 10:22:49 UTC
  
dhcp-devel-4.3.5-4.ph1.x86_64.rpm | size : 24K , sha256 : 
7d316cd5f38c0669ec05137d40fb5ba873ba0bef8bed5e52d8cd73fc41bb3ec1 , build time : Fri, 29 Mar 2019 10:22:49 UTC
  
python2-libs-2.7.15-5.ph1.x86_64.rpm | size : 5.6M , sha256 : 
73e391908d3b08859aae78d7fbf1d36aea9c460ce624108cb414cf23df303256 , build time : Fri, 29 Mar 2019 10:13:35 UTC
  
python2-tools-2.7.15-5.ph1.x86_64.rpm | size : 16K , sha256 : 
8d2c03ee1a156af0eac8f0ae10d8a0c542ce8b7bbf1dd9615f929683ce3c8437 , build time : Fri, 29 Mar 2019 10:13:35 UTC
  
python2-devel-2.7.15-5.ph1.x86_64.rpm | size : 1.1M , sha256 : 
fbaa0e3e0f35dc183a3bb234e923ace762f4a577e94c9a42e5a41b4e9efd3df5 , build time : Fri, 29 Mar 2019 10:13:35 UTC
  
python2-2.7.15-5.ph1.x86_64.rpm | size : 776K , sha256 : 
78123496e66f734b5bcb68b6fe27aae78beb363fb6d347e362d787032dfd73fb , build time : Fri, 29 Mar 2019 10:13:35 UTC
  
python2-debuginfo-2.7.15-5.ph1.x86_64.rpm | size : 5.4M , sha256 : 
7bf5e160ff3e66be61a4897d217b1c473021294cba530d492476b33d4aec0da8 , build time : Fri, 29 Mar 2019 10:13:35 UTC
