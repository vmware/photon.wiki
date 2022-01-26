



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0301
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-06-18
  
Affected Release: 1.0

## Details
  
Updates of ['systemd', 'expat', 'openssh', 'perl', 'elasticsearch', 'kibana'] packages of Photon OS have been released.
## Affected Packages

### Important
  
systemd - ['[CVE-2020-1712](https://nvd.nist.gov/vuln/detail/CVE-2020-1712)']
  
expat - ['[CVE-2019-15903](https://nvd.nist.gov/vuln/detail/CVE-2019-15903)']
  
openssh - ['[CVE-2020-12062](https://nvd.nist.gov/vuln/detail/CVE-2020-12062)']
  
perl - ['[CVE-2020-10543](https://nvd.nist.gov/vuln/detail/CVE-2020-10543)']
  
elasticsearch - ['[CVE-2020-7014](https://nvd.nist.gov/vuln/detail/CVE-2020-7014)']
  
kibana - ['[CVE-2020-7013](https://nvd.nist.gov/vuln/detail/CVE-2020-7013)', 
'[CVE-2020-7012](https://nvd.nist.gov/vuln/detail/CVE-2020-7012)']

### Moderate
  
systemd - ['[CVE-2020-13776](https://nvd.nist.gov/vuln/detail/CVE-2020-13776)']
  
elasticsearch - ['[CVE-2019-7614](https://nvd.nist.gov/vuln/detail/CVE-2019-7614)']
  
kibana - ['[CVE-2019-7621](https://nvd.nist.gov/vuln/detail/CVE-2019-7621)', 
'[CVE-2019-7616](https://nvd.nist.gov/vuln/detail/CVE-2019-7616)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
systemd-228-59.ph1.x86_64.rpm | size : 13M , sha256 : a8cbbb0fd475d533e96aa63d14093f4e9d136e51de3a05cb563238a4469e000f ,
 build time : Wed, 17 Jun 2020 03:05:29 UTC
  
systemd-228-59.ph1.x86_64.rpm | size : 13M , sha256 : a8cbbb0fd475d533e96aa63d14093f4e9d136e51de3a05cb563238a4469e000f ,
 build time : Wed, 17 Jun 2020 03:05:29 UTC
  
expat-2.2.9-1.ph1.x86_64.rpm | size : 112K , sha256 : 4b2c5e42c16adb5c53bb56ad8d0390c7274d178d5929cfb925aef10cf92ad4ac ,
 build time : Wed, 17 Jun 2020 02:53:32 UTC
  
openssh-7.4p1-12.ph1.x86_64.rpm | size : 2.0M , sha256 : 
2d0a074b4a23b4b9d12080b0e1306719624b06cd1629b397b8d45fcc2cb9ecf2 , build time : Wed, 17 Jun 2020 03:09:54 UTC
  
perl-5.24.1-5.ph1.x86_64.rpm | size : 18M , sha256 : 788b96524d5d13cbf6a86ab3d398d8f92adac52d6b2fb51004aa277d72fe17de , 
build time : Wed, 17 Jun 2020 02:56:27 UTC
  
elasticsearch-6.8.9-1.ph1.x86_64.rpm | size : 66M , sha256 : 
646c343d9a4eff98db00706fa6753d9f084748338202bf24322d3f1116fdc413 , build time : Wed, 17 Jun 2020 03:08:35 UTC
  
elasticsearch-6.8.9-1.ph1.x86_64.rpm | size : 66M , sha256 : 
646c343d9a4eff98db00706fa6753d9f084748338202bf24322d3f1116fdc413 , build time : Wed, 17 Jun 2020 03:08:35 UTC
  
kibana-6.8.9-1.ph1.x86_64.rpm | size : 68M , sha256 : e530bc5304f18b952898c38124e60d5989d16cf009af9236ce1e64739d9ea455 ,
 build time : Wed, 17 Jun 2020 03:51:18 UTC
  
kibana-6.8.9-1.ph1.x86_64.rpm | size : 68M , sha256 : e530bc5304f18b952898c38124e60d5989d16cf009af9236ce1e64739d9ea455 ,
 build time : Wed, 17 Jun 2020 03:51:18 UTC
