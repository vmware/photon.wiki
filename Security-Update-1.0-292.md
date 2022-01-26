



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0292
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2020-05-10
  
Affected Release: 1.0

## Details
  
Updates of ['linux', 'ntp', 'linux-esx', 'mysql', 'docker', 'go', 'libtasn1'] packages of Photon OS have been released.
## Affected Packages

### Important
  
ntp - ['[CVE-2020-11868](https://nvd.nist.gov/vuln/detail/CVE-2020-11868)']
  
docker - ['[CVE-2019-13509](https://nvd.nist.gov/vuln/detail/CVE-2019-13509)', 
'[CVE-2019-16884](https://nvd.nist.gov/vuln/detail/CVE-2019-16884)', 
'[CVE-2019-13139](https://nvd.nist.gov/vuln/detail/CVE-2019-13139)']
  
go - ['[CVE-2020-7919](https://nvd.nist.gov/vuln/detail/CVE-2020-7919)']

### Moderate
  
linux - ['[CVE-2020-12114](https://nvd.nist.gov/vuln/detail/CVE-2020-12114)', 
'[CVE-2019-19319](https://nvd.nist.gov/vuln/detail/CVE-2019-19319)', 
'[CVE-2020-12826](https://nvd.nist.gov/vuln/detail/CVE-2020-12826)', 
'[CVE-2020-12464](https://nvd.nist.gov/vuln/detail/CVE-2020-12464)']
  
linux-esx - ['[CVE-2020-12114](https://nvd.nist.gov/vuln/detail/CVE-2020-12114)', 
'[CVE-2019-19319](https://nvd.nist.gov/vuln/detail/CVE-2019-19319)', 
'[CVE-2020-12826](https://nvd.nist.gov/vuln/detail/CVE-2020-12826)', 
'[CVE-2020-12464](https://nvd.nist.gov/vuln/detail/CVE-2020-12464)']
  
mysql - ['[CVE-2020-2804](https://nvd.nist.gov/vuln/detail/CVE-2020-2804)', 
'[CVE-2020-2812](https://nvd.nist.gov/vuln/detail/CVE-2020-2812)', 
'[CVE-2020-2780](https://nvd.nist.gov/vuln/detail/CVE-2020-2780)', 
'[CVE-2020-2814](https://nvd.nist.gov/vuln/detail/CVE-2020-2814)', 
'[CVE-2020-2765](https://nvd.nist.gov/vuln/detail/CVE-2020-2765)', 
'[CVE-2020-2760](https://nvd.nist.gov/vuln/detail/CVE-2020-2760)', 
'[CVE-2020-2763](https://nvd.nist.gov/vuln/detail/CVE-2020-2763)', 
'[CVE-2020-2752](https://nvd.nist.gov/vuln/detail/CVE-2020-2752)']
  
libtasn1 - ['[CVE-2018-1000654](https://nvd.nist.gov/vuln/detail/CVE-2018-1000654)']

### Low
  
mysql - ['[CVE-2020-2922](https://nvd.nist.gov/vuln/detail/CVE-2020-2922)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-tools-4.4.221-1.ph1.x86_64.rpm | size : 832K , sha256 : 
d59d45f9c1a9197d4b0427d313573a9d8e6c4a3be497039bbb00d93c5c4da534 , build time : Sat, 09 May 2020 03:44:43 UTC
  
linux-dev-4.4.221-1.ph1.x86_64.rpm | size : 10M , sha256 : 
63f053f59ea30ea44aa456320def24d45d621a16cc848153581404efa23d72a7 , build time : Sat, 09 May 2020 03:44:43 UTC
  
linux-4.4.221-1.ph1.x86_64.rpm | size : 19M , sha256 : 83dd9f68a99aa279a1fb6c7e568b3c4885fa660b8d7f0e37e6450b760becaea5 
, build time : Sat, 09 May 2020 04:36:11 UTC
  
linux-esx-docs-4.4.221-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
06d02515f8e62716e41cdda0aa771c01418a7410a7a99c6fd9c76a69bd86d30a , build time : Sat, 09 May 2020 03:07:07 UTC
  
linux-api-headers-4.4.221-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
f5399e3d54f9813a539b670ddd7459e98c8890ae33de4529680b136bcfac535f , build time : Sat, 09 May 2020 02:53:11 UTC
  
linux-sound-4.4.221-1.ph1.x86_64.rpm | size : 264K , sha256 : 
89c93d921038c4d2701439c08c7016a4f0fb810429a503cdd8d7cfeb6e553a80 , build time : Sat, 09 May 2020 03:44:43 UTC
  
linux-oprofile-4.4.221-1.ph1.x86_64.rpm | size : 48K , sha256 : 
2137a4023284e1f0d951893b59f9f8836e7c84a0d2d3ae6f751bed3c9fb7c1b9 , build time : Sat, 09 May 2020 03:44:43 UTC
  
linux-debuginfo-4.4.221-1.ph1.x86_64.rpm | size : 427M , sha256 : 
97287cc9d25b24bf240b6635a505c35a9b97c1bd165f0bd4d26c148afb8d6df0 , build time : Sat, 09 May 2020 03:44:43 UTC
  
linux-esx-4.4.221-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
3e602dc76abb271786263570fd6c222ad67fcb80ca79f3b8172d171b51cd92b3 , build time : Sat, 09 May 2020 04:35:51 UTC
  
linux-esx-devel-4.4.221-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
93ab48bffe533012acaa34e3ab1dc2bc43233012b58e4a09ecab09f0f3e96738 , build time : Sat, 09 May 2020 03:07:07 UTC
  
linux-drivers-gpu-4.4.221-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
a6a46eb17b595f3234ebd2979e3a0ad43f450f1c5293ca0e11ab8a2823b04aa3 , build time : Sat, 09 May 2020 03:44:43 UTC
  
linux-docs-4.4.221-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
97f2e65e77907caeefceb95987265de4b1ec0875b9c8123a674d051fd86acbe8 , build time : Sat, 09 May 2020 03:44:43 UTC
  
linux-esx-debuginfo-4.4.221-1.ph1.x86_64.rpm | size : 192M , sha256 : 
a6895541a6e94291a79502128095003e71dc67f889eaf7883b9055db8208eb2d , build time : Sat, 09 May 2020 03:07:07 UTC
  
ntp-4.2.8p14-1.ph1.x86_64.rpm | size : 3.6M , sha256 : 3444c0a6bb40b983dc68839006e6efb157574e90dc1971a9b917b34bbb7f2176 
, build time : Sat, 09 May 2020 03:00:17 UTC
  
ntp-debuginfo-4.2.8p14-1.ph1.x86_64.rpm | size : 3.7M , sha256 : 
4fb40c47fc97e986be6f33b031bc13b119234eaccb84821bfe4d9d06de78e990 , build time : Sat, 09 May 2020 03:00:17 UTC
  
ntpstat-4.2.8p14-1.ph1.x86_64.rpm | size : 16K , sha256 : 
90fa4b43754e8234c76a23113fa4da034b2c60f3764ab563e6ddfa8d3b99ed71 , build time : Sat, 09 May 2020 03:00:17 UTC
  
linux-esx-docs-4.4.221-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
06d02515f8e62716e41cdda0aa771c01418a7410a7a99c6fd9c76a69bd86d30a , build time : Sat, 09 May 2020 03:07:07 UTC
  
linux-esx-4.4.221-1.ph1.x86_64.rpm | size : 7.7M , sha256 : 
3e602dc76abb271786263570fd6c222ad67fcb80ca79f3b8172d171b51cd92b3 , build time : Sat, 09 May 2020 04:35:51 UTC
  
linux-esx-devel-4.4.221-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
93ab48bffe533012acaa34e3ab1dc2bc43233012b58e4a09ecab09f0f3e96738 , build time : Sat, 09 May 2020 03:07:07 UTC
  
linux-esx-debuginfo-4.4.221-1.ph1.x86_64.rpm | size : 192M , sha256 : 
a6895541a6e94291a79502128095003e71dc67f889eaf7883b9055db8208eb2d , build time : Sat, 09 May 2020 03:07:07 UTC
  
mysql-devel-5.7.30-1.ph1.x86_64.rpm | size : 1.7M , sha256 : 
42033f5ef06775de023c494a29c2e0f65d16951c31e3f013004c5e28d886554a , build time : Sat, 09 May 2020 03:06:28 UTC
  
mysql-5.7.30-1.ph1.x86_64.rpm | size : 47M , sha256 : 4b41d84cde425ef5d911eb3c218676bcf1900bc1fa67a577b27e02997cdd7aeb ,
 build time : Sat, 09 May 2020 03:06:28 UTC
  
mysql-debuginfo-5.7.30-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
1f4362139f94523a3b6480078a8aa03240195d8b8c06d027d3dce2d18ffa50e5 , build time : Sat, 09 May 2020 03:06:28 UTC
  
mysql-devel-5.7.30-1.ph1.x86_64.rpm | size : 1.7M , sha256 : 
42033f5ef06775de023c494a29c2e0f65d16951c31e3f013004c5e28d886554a , build time : Sat, 09 May 2020 03:06:28 UTC
  
mysql-5.7.30-1.ph1.x86_64.rpm | size : 47M , sha256 : 4b41d84cde425ef5d911eb3c218676bcf1900bc1fa67a577b27e02997cdd7aeb ,
 build time : Sat, 09 May 2020 03:06:28 UTC
  
mysql-debuginfo-5.7.30-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
1f4362139f94523a3b6480078a8aa03240195d8b8c06d027d3dce2d18ffa50e5 , build time : Sat, 09 May 2020 03:06:28 UTC
  
docker-18.09.9-2.ph1.x86_64.rpm | size : 69M , sha256 : 917be777315809218aad37786a0eab39848c92631defbe29970b7308179b642e
 , build time : Sat, 09 May 2020 03:30:10 UTC
  
docker-doc-18.09.9-2.ph1.x86_64.rpm | size : 240K , sha256 : 
7ea69b7f0843d0eecdc98b6d00499ee1b92ffbab8dc625dfdebac3d1a6ab1187 , build time : Sat, 09 May 2020 03:30:10 UTC
  
go-1.11.13-4.ph1.x86_64.rpm | size : 149M , sha256 : ee176b5a748f6a3badcb63a8c83ccd6b06028ccbd7d6d3f162b3820bba2abdd1 , 
build time : Sat, 09 May 2020 03:02:42 UTC
  
libtasn1-debuginfo-4.14-1.ph1.x86_64.rpm | size : 176K , sha256 : 
d6f35fb4f524060bf997542859fdcbaca5fb240d6d059cc2692049d5ec7ad30a , build time : Sat, 09 May 2020 02:55:08 UTC
  
libtasn1-4.14-1.ph1.x86_64.rpm | size : 100K , sha256 : 57cea30562e29be352046d5d351c64145592915bf38bf40520555550153985af
 , build time : Sat, 09 May 2020 02:55:08 UTC
  
libtasn1-devel-4.14-1.ph1.x86_64.rpm | size : 56K , sha256 : 
f61b2578bb5be75d3e7b6f142ff42b9232aa6c45ddd945de044491e6fff4d178 , build time : Sat, 09 May 2020 02:55:08 UTC
