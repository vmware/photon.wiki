



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2017-0084
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2017-11-15
  
Affected Release: 1.0

## Details
  
Updates of ['systemd', 'curl', 'sqlite-autoconf', 'bash', 'openvswitch'] packages of Photon OS have been released.
## Affected Packages

### Important
  
systemd - ['[CVE-2017-15908](https://nvd.nist.gov/vuln/detail/CVE-2017-15908)']
  
curl - ['[CVE-2017-1000254](https://nvd.nist.gov/vuln/detail/CVE-2017-1000254)']
  
sqlite-autoconf - ['[CVE-2017-15286](https://nvd.nist.gov/vuln/detail/CVE-2017-15286)']

### Moderate
  
sqlite-autoconf - ['[CVE-2017-13685](https://nvd.nist.gov/vuln/detail/CVE-2017-13685)']
  
bash - ['[CVE-2016-9401](https://nvd.nist.gov/vuln/detail/CVE-2016-9401)']
  
openvswitch - ['[CVE-2017-14970](https://nvd.nist.gov/vuln/detail/CVE-2017-14970)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
systemd-debuginfo-228-43.ph1.x86_64.rpm | size : 66M , sha256 : 
1a1af6d6143f24ee951a3e5dfe9968c4c7f2ea8d1691c2b944b729602727b0e4 , build time : Wed, 15 Nov 2017 02:47:37 UTC
  
systemd-228-43.ph1.x86_64.rpm | size : 13M , sha256 : 0c5607703272d2df401617121d441fc7c4865efdf6cbc4a0f70acd5cb7b18510 ,
 build time : Wed, 15 Nov 2017 02:47:37 UTC
  
curl-7.54.0-4.ph1.x86_64.rpm | size : 964K , sha256 : 5a2172116c5cd8b8136a8e0d406e5c1144e09e0ad9afaa1781d9ed962a21076d ,
 build time : Wed, 15 Nov 2017 02:44:05 UTC
  
curl-debuginfo-7.54.0-4.ph1.x86_64.rpm | size : 32K , sha256 : 
9711af99c282ba8d6977eb4659ec3578dd054bbd4208262017405520ff52dd15 , build time : Wed, 15 Nov 2017 02:44:05 UTC
  
sqlite-autoconf-3.21.0-1.ph1.x86_64.rpm | size : 1.2M , sha256 : 
025e3890046fab0f8a7fbb973dff5753f6702f8ba2dfbbb1c8cf8439e54af359 , build time : Wed, 15 Nov 2017 02:41:14 UTC
  
sqlite-autoconf-debuginfo-3.21.0-1.ph1.x86_64.rpm | size : 4.3M , sha256 : 
2061b52958bee3e6d4bca1e56ac2731bc4670838e34942e43a3c08e85924ade6 , build time : Wed, 15 Nov 2017 02:41:14 UTC
  
sqlite-autoconf-3.21.0-1.ph1.x86_64.rpm | size : 1.2M , sha256 : 
025e3890046fab0f8a7fbb973dff5753f6702f8ba2dfbbb1c8cf8439e54af359 , build time : Wed, 15 Nov 2017 02:41:14 UTC
  
sqlite-autoconf-debuginfo-3.21.0-1.ph1.x86_64.rpm | size : 4.3M , sha256 : 
2061b52958bee3e6d4bca1e56ac2731bc4670838e34942e43a3c08e85924ade6 , build time : Wed, 15 Nov 2017 02:41:14 UTC
  
bash-4.3.48-2.ph1.x86_64.rpm | size : 888K , sha256 : 6d04ce7e34c5fcda0f24bb2f96126c7f8220d4577d8fbc6b9add4a7387d9fd02 ,
 build time : Wed, 15 Nov 2017 02:39:21 UTC
  
bash-debuginfo-4.3.48-2.ph1.x86_64.rpm | size : 1.4M , sha256 : 
bf58f4392638e635eb990b8c67d7e441082007a0396bb1c45a7156e524cb68d5 , build time : Wed, 15 Nov 2017 02:39:21 UTC
  
bash-lang-4.3.48-2.ph1.x86_64.rpm | size : 1.2M , sha256 : 
8b1fbc37c9c0b4ea405efb21c329a2c593c02f0f32933ba64a1dfb38fce607fa , build time : Wed, 15 Nov 2017 02:39:21 UTC
  
openvswitch-2.6.1-5.ph1.x86_64.rpm | size : 536K , sha256 : 
7748f562f0759bb337728fd7b8c7e90aa260c92164e067dc63080f47c5193168 , build time : Wed, 15 Nov 2017 02:44:05 UTC
  
openvswitch-doc-2.6.1-5.ph1.x86_64.rpm | size : 304K , sha256 : 
2bbb8a7f080920af1c642c126425b6a7ec716f19b424706ce0f058c1a29d82bf , build time : Wed, 15 Nov 2017 02:44:05 UTC
  
openvswitch-devel-2.6.1-5.ph1.x86_64.rpm | size : 3.1M , sha256 : 
2a6e7e1727525c2210a0e164f170fea6ab0724699bd73d3b3db9fdc1fad94c6c , build time : Wed, 15 Nov 2017 02:44:05 UTC
  
openvswitch-debuginfo-2.6.1-5.ph1.x86_64.rpm | size : 6.7M , sha256 : 
adf3614a21836388959a899bc26e6ec5b67ececfeed29bc5bc9d0bff486bf669 , build time : Wed, 15 Nov 2017 02:44:05 UTC
