



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0153
  
Type            : Security
  
Severity        : ['Important']
  
Issue date      : 2019-04-25
  
Affected Release: 2.0

## Details
  
Updates of ['polkit', 'apache-tomcat', 'systemd', 'libgd'] packages of Photon OS have been released.
## Affected Packages

### Important
  
polkit - ['[CVE-2018-19788](https://nvd.nist.gov/vuln/detail/CVE-2018-19788)']
  
apache-tomcat - ['[CVE-2019-0199](https://nvd.nist.gov/vuln/detail/CVE-2019-0199)']
  
systemd - ['[CVE-2019-3842](https://nvd.nist.gov/vuln/detail/CVE-2019-3842)']
  
libgd - ['[CVE-2019-6977](https://nvd.nist.gov/vuln/detail/CVE-2019-6977)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
polkit-devel-0.113-3.ph2.x86_64.rpm | size : 88K , sha256 : 
e8b462d2a2a71d66522edbe00bfbf5361b671190526a73a97da9a3d017f4f750 , build time : Wed, 24 Apr 2019 03:31:32 UTC
  
polkit-0.113-3.ph2.x86_64.rpm | size : 164K , sha256 : 5b932f3259fb0f1a5ec3fc41fea45a7cb40fed0e361b15d6c943b1c76ce90dc2 
, build time : Wed, 24 Apr 2019 03:31:32 UTC
  
polkit-debuginfo-0.113-3.ph2.x86_64.rpm | size : 508K , sha256 : 
b89340e572e839f0c8dc0280bb10c75b3118dfd4ebf1eff73b17c2ca20b529c2 , build time : Wed, 24 Apr 2019 03:31:32 UTC
  
apache-tomcat-8.5.40-1.ph2.noarch.rpm | size : 7.4M , sha256 : 
028d3d779fd8a2af4c01453e5d24b4bb6c7280f434741772ce0b580e51803f3e , build time : Wed, 24 Apr 2019 03:31:27 UTC
  
systemd-lang-233-19.ph2.x86_64.rpm | size : 80K , sha256 : 
dcd8cfa80112f353cb4c82d2aedffd6bee0d110badf3512312f2e032ec472277 , build time : Wed, 24 Apr 2019 03:29:55 UTC
  
systemd-devel-233-19.ph2.x86_64.rpm | size : 252K , sha256 : 
435dc2932aeec95f864be2544615378f565df0b085df89e156270e94268cc9bf , build time : Wed, 24 Apr 2019 03:29:55 UTC
  
systemd-debuginfo-233-19.ph2.x86_64.rpm | size : 23M , sha256 : 
04a898e0f4533c9acf8235101d1189f34efcde89c7752c1cf1b4037170b971cb , build time : Wed, 24 Apr 2019 03:29:55 UTC
  
systemd-233-19.ph2.x86_64.rpm | size : 6.0M , sha256 : c7795dd5eadf7348051ce4fe06e30d70054900f160630ce74c31517ca2855910 
, build time : Wed, 24 Apr 2019 03:29:55 UTC
  
libgd-2.2.5-4.ph2.x86_64.rpm | size : 164K , sha256 : 066ec48975b597a75257a7e51160b994890fc9e02f76d7220bc47d20ae1f014d ,
 build time : Wed, 24 Apr 2019 03:25:19 UTC
  
libgd-devel-2.2.5-4.ph2.x86_64.rpm | size : 40K , sha256 : 
c05514aa48f8084dad0e44f5742ae05a46d896892dfa6c52ef18fe5673075755 , build time : Wed, 24 Apr 2019 03:25:19 UTC
  
libgd-debuginfo-2.2.5-4.ph2.x86_64.rpm | size : 492K , sha256 : 
c01390d68bfafa8d7872f5b42c84c4e467097d71a8f4a0872391f0acae4607bd , build time : Wed, 24 Apr 2019 03:25:19 UTC
