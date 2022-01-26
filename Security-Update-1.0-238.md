



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0238
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-02-21
  
Affected Release: 1.0

## Details
  
Updates of ['docker', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
docker - ['[CVE-2018-15664](https://nvd.nist.gov/vuln/detail/CVE-2018-15664)']

### Moderate
  
linux - ['[CVE-2019-19966](https://nvd.nist.gov/vuln/detail/CVE-2019-19966)', 
'[CVE-2019-5489](https://nvd.nist.gov/vuln/detail/CVE-2019-5489)', 
'[CVE-2019-15218](https://nvd.nist.gov/vuln/detail/CVE-2019-15218)', 
'[CVE-2019-15666](https://nvd.nist.gov/vuln/detail/CVE-2019-15666)', 
'[CVE-2019-15219](https://nvd.nist.gov/vuln/detail/CVE-2019-15219)', 
'[CVE-2020-10720](https://nvd.nist.gov/vuln/detail/CVE-2020-10720)', 
'[CVE-2019-11833](https://nvd.nist.gov/vuln/detail/CVE-2019-11833)']
  
linux-esx - ['[CVE-2019-19966](https://nvd.nist.gov/vuln/detail/CVE-2019-19966)', 
'[CVE-2019-5489](https://nvd.nist.gov/vuln/detail/CVE-2019-5489)', 
'[CVE-2019-15218](https://nvd.nist.gov/vuln/detail/CVE-2019-15218)', 
'[CVE-2019-15666](https://nvd.nist.gov/vuln/detail/CVE-2019-15666)', 
'[CVE-2019-15219](https://nvd.nist.gov/vuln/detail/CVE-2019-15219)', 
'[CVE-2020-10720](https://nvd.nist.gov/vuln/detail/CVE-2020-10720)', 
'[CVE-2019-11833](https://nvd.nist.gov/vuln/detail/CVE-2019-11833)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
docker-18.03.0-5.ph1.x86_64.rpm | size : 49M , sha256 : a10fd82f045c7ab803815c3b2452f854234a3dbc1b6b583a92cab28d1ee68f1e
 , build time : Thu, 13 Jun 2019 08:29:19 UTC
  
docker-doc-18.03.0-5.ph1.x86_64.rpm | size : 232K , sha256 : 
347ad1deea7d5352db17fa2b54c68f5067b2552d151e18644e28ee8fbb27a747 , build time : Thu, 13 Jun 2019 08:29:19 UTC
  
linux-esx-devel-4.4.181-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
6ad57a966ecf5760f0c47245a2c6b8188cd1f1f843a6e05e6e70e196cbb75265 , build time : Thu, 13 Jun 2019 08:39:07 UTC
  
linux-sound-4.4.181-1.ph1.x86_64.rpm | size : 260K , sha256 : 
ce891d807d9392da58396b3263936ef62dc6e1b4d6245161f04bc0eae66c3608 , build time : Thu, 13 Jun 2019 08:43:45 UTC
  
linux-esx-docs-4.4.181-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6f900f34eb9928d2d588c225bbdd83fd7b67a1059909c4a86e5f103ef4ff8930 , build time : Thu, 13 Jun 2019 08:39:07 UTC
  
linux-debuginfo-4.4.181-1.ph1.x86_64.rpm | size : 427M , sha256 : 
3e3270af66c7d87068aeb8c924d18fe09c8dfdddb023d79f869b783bbe66fffa , build time : Thu, 13 Jun 2019 08:43:45 UTC
  
linux-tools-4.4.181-1.ph1.x86_64.rpm | size : 828K , sha256 : 
a109a9ec7c0ee765381bf893e660c483505e62a38509c2d346fee459ee34fad2 , build time : Thu, 13 Jun 2019 08:43:45 UTC
  
linux-oprofile-4.4.181-1.ph1.x86_64.rpm | size : 48K , sha256 : 
8a7f67b52f08d6bc3e37cab58638b6be231a97f07819024ec9ddaae1704feabb , build time : Thu, 13 Jun 2019 08:43:45 UTC
  
linux-esx-4.4.181-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
edd651184d51eb1a2458e2351b3052d409ebe8ed11c505bae666b811e4f0adad , build time : Thu, 13 Jun 2019 08:39:07 UTC
  
linux-dev-4.4.181-1.ph1.x86_64.rpm | size : 10M , sha256 : 
758ef19a0b4b8c6cf2051cff8fca26bece665236c5b53c63aecbe3788ced3365 , build time : Thu, 13 Jun 2019 08:43:45 UTC
  
linux-api-headers-4.4.181-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
67f1eb3c4fd56350618282e246010109e49b4f781a8f0a8d1bb4232492678a41 , build time : Thu, 13 Jun 2019 08:19:37 UTC
  
linux-4.4.181-1.ph1.x86_64.rpm | size : 19M , sha256 : 45150e9067cee0e2e0ec94b6cb7a12d8e357edd825d5dd63993a7638a9441ef5 
, build time : Thu, 13 Jun 2019 08:43:45 UTC
  
linux-docs-4.4.181-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
34f140b1eae22a596f969dab5cc975687b4482e38cf8a12532f3e999fe2c7e4f , build time : Thu, 13 Jun 2019 08:43:45 UTC
  
linux-drivers-gpu-4.4.181-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
1cc41214f29224631e3a7dbfe7be2056020afc21494a87e51c485baf51930e9c , build time : Thu, 13 Jun 2019 08:43:45 UTC
  
linux-esx-debuginfo-4.4.181-1.ph1.x86_64.rpm | size : 192M , sha256 : 
55b8564e75c6a8670ebd8954d9999edb5d218d42b782edff916f26262aab62c5 , build time : Thu, 13 Jun 2019 08:39:07 UTC
  
linux-esx-4.4.181-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
edd651184d51eb1a2458e2351b3052d409ebe8ed11c505bae666b811e4f0adad , build time : Thu, 13 Jun 2019 08:39:07 UTC
  
linux-esx-docs-4.4.181-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
6f900f34eb9928d2d588c225bbdd83fd7b67a1059909c4a86e5f103ef4ff8930 , build time : Thu, 13 Jun 2019 08:39:07 UTC
  
linux-esx-devel-4.4.181-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
6ad57a966ecf5760f0c47245a2c6b8188cd1f1f843a6e05e6e70e196cbb75265 , build time : Thu, 13 Jun 2019 08:39:07 UTC
  
linux-esx-debuginfo-4.4.181-1.ph1.x86_64.rpm | size : 192M , sha256 : 
55b8564e75c6a8670ebd8954d9999edb5d218d42b782edff916f26262aab62c5 , build time : Thu, 13 Jun 2019 08:39:07 UTC
