



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0116
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2018-12-17
  
Affected Release: 2.0

## Details
  
Updates of ['linux', 'gettext', 'apache-tomcat', 'elasticsearch'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
gettext - ['[CVE-2018-18751](https://nvd.nist.gov/vuln/detail/CVE-2018-18751)']

### Important
  
linux - ['[CVE-2018-7566](https://nvd.nist.gov/vuln/detail/CVE-2018-7566)', 
'[CVE-2018-14634](https://nvd.nist.gov/vuln/detail/CVE-2018-14634)', 
'[CVE-2018-7480](https://nvd.nist.gov/vuln/detail/CVE-2018-7480)']
  
apache-tomcat - ['[CVE-2018-1336](https://nvd.nist.gov/vuln/detail/CVE-2018-1336)', 
'[CVE-2018-8034](https://nvd.nist.gov/vuln/detail/CVE-2018-8034)']
  
elasticsearch - ['[CVE-2018-3831](https://nvd.nist.gov/vuln/detail/CVE-2018-3831)']

### Moderate
  
linux - ['[CVE-2018-1068](https://nvd.nist.gov/vuln/detail/CVE-2018-1068)', 
'[CVE-2018-1065](https://nvd.nist.gov/vuln/detail/CVE-2018-1065)', 
'[CVE-2016-9604](https://nvd.nist.gov/vuln/detail/CVE-2016-9604)', 
'[CVE-2017-18344](https://nvd.nist.gov/vuln/detail/CVE-2017-18344)', 
'[CVE-2018-7191](https://nvd.nist.gov/vuln/detail/CVE-2018-7191)', 
'[CVE-2015-5327](https://nvd.nist.gov/vuln/detail/CVE-2015-5327)', 
'[CVE-2017-18360](https://nvd.nist.gov/vuln/detail/CVE-2017-18360)', 
'[CVE-2018-5750](https://nvd.nist.gov/vuln/detail/CVE-2018-5750)', 
'[CVE-2017-18193](https://nvd.nist.gov/vuln/detail/CVE-2017-18193)', 
'[CVE-2018-7995](https://nvd.nist.gov/vuln/detail/CVE-2018-7995)']
  
apache-tomcat - ['[CVE-2018-8037](https://nvd.nist.gov/vuln/detail/CVE-2018-8037)']

### Low
  
linux - ['[CVE-2017-17807](https://nvd.nist.gov/vuln/detail/CVE-2017-17807)', 
'[CVE-2018-18386](https://nvd.nist.gov/vuln/detail/CVE-2018-18386)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-drivers-gpu-4.9.140-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
038d04a5256a04c9367e67e553f0e07e7eb865ae630d681c49d15f695821a904 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-aws-4.9.140-2.ph2.x86_64.rpm | size : 17M , sha256 : 
b8167c36509e1b31eda5381b8e1c46b0d57e2a80c2bf8bccb7b42943c2812c90 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-oprofile-4.9.140-2.ph2.x86_64.rpm | size : 36K , sha256 : 
4f43156ac7d8635613fd70d2cbcaa51c0779974c7021d5b2d45c5d6984c8e426 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-tools-4.9.140-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
7b8266497732969d6c0914d2fb36a96983c0c205a699603fdf6621dd94b542a3 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-esx-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b12362ef9272e4be3cf0bc7a2abf9c020e0542707c49dc6859dcacfa39aab5b3 , build time : Tue, 11 Dec 2018 09:04:27 UTC
  
linux-aws-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 465M , sha256 : 
b7c88b8739a8c1054f077bfc99a67b8ce6ab1932d31d4c71fc31f9f72c892517 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-tools-4.9.140-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
50fad460a987a699131725e99a8534e0a0270ad0f21439ab1adbc440d3a5023c , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-drivers-gpu-4.9.140-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
cfa87053115ba4bb0210393510d837d8caa94fc9e10dc6cf0a2089105477c12b , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
855cc00e0616c269ba54c8e3fdbf9c9bfd9f4148fff0038753b6886d7f828911 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-oprofile-4.9.140-2.ph2.x86_64.rpm | size : 48K , sha256 : 
d67f99cfba5723dd05029fcdf7d50b87dd810b3e71d2ea001452b0bc69c4dd4f , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-esx-4.9.140-2.ph2.x86_64.rpm | size : 8.8M , sha256 : 
34a120796719f85cfc320c3c87442a2e14f4fb4e0c5e59ee0c7854248f4d2ead , build time : Tue, 11 Dec 2018 16:12:09 UTC
  
linux-aws-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
c596697880e5aecd77e862ebae34a37e87d845d1b865f11302c55fdec5bdd9a8 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-esx-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 204M , sha256 : 
ccce12467983f7f80260e375dec2bd614e897aabc37c984eb1a8efeb20098974 , build time : Tue, 11 Dec 2018 09:04:27 UTC
  
linux-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ee0d8a70b42d2834da62adcf755c9e9acb8ff4be7bf6b7c001e2888b6742f2b0 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-4.9.140-2.ph2.x86_64.rpm | size : 20M , sha256 : 30d03773070442c9d9cafa0e149556737aeb511568cdcc196219959b078a1f4b 
, build time : Sat, 22 Dec 2018 18:55:12 UTC
  
linux-sound-4.9.140-2.ph2.x86_64.rpm | size : 268K , sha256 : 
8728f88727423487332a5301a31b92a8139c00392e92dd5ce7b0ac6be71a403a , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 474M , sha256 : 
e8471d74f6c08020fd2cfac706943afd9379a6ed1ac40bb809a03e10ea4ff2ae , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-aws-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ac05628c38c28f4ccb360bf9705b08645ddc47bde3ff803ae20b87fe31b63f34 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-sound-4.9.140-2.ph2.x86_64.rpm | size : 264K , sha256 : 
83fd7901a7efe26d098c4da725f18db7ad2148632c906ecee08a664e5ea84aff , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-esx-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
ba3469a2cbd508f93cb306dc9a35b3dc11bb536ac1180543b3e8cfe96eabbb65 , build time : Tue, 11 Dec 2018 09:04:27 UTC
  
linux-drivers-gpu-4.9.140-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
038d04a5256a04c9367e67e553f0e07e7eb865ae630d681c49d15f695821a904 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-aws-4.9.140-2.ph2.x86_64.rpm | size : 17M , sha256 : 
b8167c36509e1b31eda5381b8e1c46b0d57e2a80c2bf8bccb7b42943c2812c90 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-oprofile-4.9.140-2.ph2.x86_64.rpm | size : 36K , sha256 : 
4f43156ac7d8635613fd70d2cbcaa51c0779974c7021d5b2d45c5d6984c8e426 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-tools-4.9.140-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
7b8266497732969d6c0914d2fb36a96983c0c205a699603fdf6621dd94b542a3 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-esx-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b12362ef9272e4be3cf0bc7a2abf9c020e0542707c49dc6859dcacfa39aab5b3 , build time : Tue, 11 Dec 2018 09:04:27 UTC
  
linux-aws-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 465M , sha256 : 
b7c88b8739a8c1054f077bfc99a67b8ce6ab1932d31d4c71fc31f9f72c892517 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-tools-4.9.140-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
50fad460a987a699131725e99a8534e0a0270ad0f21439ab1adbc440d3a5023c , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-drivers-gpu-4.9.140-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
cfa87053115ba4bb0210393510d837d8caa94fc9e10dc6cf0a2089105477c12b , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
855cc00e0616c269ba54c8e3fdbf9c9bfd9f4148fff0038753b6886d7f828911 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-oprofile-4.9.140-2.ph2.x86_64.rpm | size : 48K , sha256 : 
d67f99cfba5723dd05029fcdf7d50b87dd810b3e71d2ea001452b0bc69c4dd4f , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-esx-4.9.140-2.ph2.x86_64.rpm | size : 8.8M , sha256 : 
34a120796719f85cfc320c3c87442a2e14f4fb4e0c5e59ee0c7854248f4d2ead , build time : Tue, 11 Dec 2018 16:12:09 UTC
  
linux-aws-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
c596697880e5aecd77e862ebae34a37e87d845d1b865f11302c55fdec5bdd9a8 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-esx-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 204M , sha256 : 
ccce12467983f7f80260e375dec2bd614e897aabc37c984eb1a8efeb20098974 , build time : Tue, 11 Dec 2018 09:04:27 UTC
  
linux-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ee0d8a70b42d2834da62adcf755c9e9acb8ff4be7bf6b7c001e2888b6742f2b0 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-4.9.140-2.ph2.x86_64.rpm | size : 20M , sha256 : 30d03773070442c9d9cafa0e149556737aeb511568cdcc196219959b078a1f4b 
, build time : Sat, 22 Dec 2018 18:55:12 UTC
  
linux-sound-4.9.140-2.ph2.x86_64.rpm | size : 268K , sha256 : 
8728f88727423487332a5301a31b92a8139c00392e92dd5ce7b0ac6be71a403a , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 474M , sha256 : 
e8471d74f6c08020fd2cfac706943afd9379a6ed1ac40bb809a03e10ea4ff2ae , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-aws-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ac05628c38c28f4ccb360bf9705b08645ddc47bde3ff803ae20b87fe31b63f34 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-sound-4.9.140-2.ph2.x86_64.rpm | size : 264K , sha256 : 
83fd7901a7efe26d098c4da725f18db7ad2148632c906ecee08a664e5ea84aff , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-esx-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
ba3469a2cbd508f93cb306dc9a35b3dc11bb536ac1180543b3e8cfe96eabbb65 , build time : Tue, 11 Dec 2018 09:04:27 UTC
  
linux-drivers-gpu-4.9.140-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
038d04a5256a04c9367e67e553f0e07e7eb865ae630d681c49d15f695821a904 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-aws-4.9.140-2.ph2.x86_64.rpm | size : 17M , sha256 : 
b8167c36509e1b31eda5381b8e1c46b0d57e2a80c2bf8bccb7b42943c2812c90 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-oprofile-4.9.140-2.ph2.x86_64.rpm | size : 36K , sha256 : 
4f43156ac7d8635613fd70d2cbcaa51c0779974c7021d5b2d45c5d6984c8e426 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-tools-4.9.140-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
7b8266497732969d6c0914d2fb36a96983c0c205a699603fdf6621dd94b542a3 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-esx-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b12362ef9272e4be3cf0bc7a2abf9c020e0542707c49dc6859dcacfa39aab5b3 , build time : Tue, 11 Dec 2018 09:04:27 UTC
  
linux-aws-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 465M , sha256 : 
b7c88b8739a8c1054f077bfc99a67b8ce6ab1932d31d4c71fc31f9f72c892517 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-tools-4.9.140-2.ph2.x86_64.rpm | size : 8.2M , sha256 : 
50fad460a987a699131725e99a8534e0a0270ad0f21439ab1adbc440d3a5023c , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-drivers-gpu-4.9.140-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
cfa87053115ba4bb0210393510d837d8caa94fc9e10dc6cf0a2089105477c12b , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
855cc00e0616c269ba54c8e3fdbf9c9bfd9f4148fff0038753b6886d7f828911 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-oprofile-4.9.140-2.ph2.x86_64.rpm | size : 48K , sha256 : 
d67f99cfba5723dd05029fcdf7d50b87dd810b3e71d2ea001452b0bc69c4dd4f , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-esx-4.9.140-2.ph2.x86_64.rpm | size : 8.8M , sha256 : 
34a120796719f85cfc320c3c87442a2e14f4fb4e0c5e59ee0c7854248f4d2ead , build time : Tue, 11 Dec 2018 16:12:09 UTC
  
linux-aws-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
c596697880e5aecd77e862ebae34a37e87d845d1b865f11302c55fdec5bdd9a8 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-esx-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 204M , sha256 : 
ccce12467983f7f80260e375dec2bd614e897aabc37c984eb1a8efeb20098974 , build time : Tue, 11 Dec 2018 09:04:27 UTC
  
linux-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ee0d8a70b42d2834da62adcf755c9e9acb8ff4be7bf6b7c001e2888b6742f2b0 , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-4.9.140-2.ph2.x86_64.rpm | size : 20M , sha256 : 30d03773070442c9d9cafa0e149556737aeb511568cdcc196219959b078a1f4b 
, build time : Sat, 22 Dec 2018 18:55:12 UTC
  
linux-sound-4.9.140-2.ph2.x86_64.rpm | size : 268K , sha256 : 
8728f88727423487332a5301a31b92a8139c00392e92dd5ce7b0ac6be71a403a , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-debuginfo-4.9.140-2.ph2.x86_64.rpm | size : 474M , sha256 : 
e8471d74f6c08020fd2cfac706943afd9379a6ed1ac40bb809a03e10ea4ff2ae , build time : Sat, 22 Dec 2018 15:04:02 UTC
  
linux-aws-docs-4.9.140-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
ac05628c38c28f4ccb360bf9705b08645ddc47bde3ff803ae20b87fe31b63f34 , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-aws-sound-4.9.140-2.ph2.x86_64.rpm | size : 264K , sha256 : 
83fd7901a7efe26d098c4da725f18db7ad2148632c906ecee08a664e5ea84aff , build time : Sat, 19 Jan 2019 15:18:46 UTC
  
linux-esx-devel-4.9.140-2.ph2.x86_64.rpm | size : 11M , sha256 : 
ba3469a2cbd508f93cb306dc9a35b3dc11bb536ac1180543b3e8cfe96eabbb65 , build time : Tue, 11 Dec 2018 09:04:27 UTC
  
gettext-0.19.8.1-1.ph2.x86_64.rpm | size : 3.8M , sha256 : 
dfb217edf84fb24f474f732a05cd1e8de6e96c2443b6495d516e7593656e177b , build time : Sat, 22 Dec 2018 14:23:38 UTC
  
gettext-debuginfo-0.19.8.1-1.ph2.x86_64.rpm | size : 5.1M , sha256 : 
cf08844bc38573da0e9e0c385d130eb8e0b2938a8b6813076d49b37020feb35a , build time : Sat, 22 Dec 2018 14:23:38 UTC
  
apache-tomcat-8.5.35-1.ph2.noarch.rpm | size : 7.4M , sha256 : 
5734a869c1ceb38afdcf8ac7f5642b29e20379b0f3fe0d29c6df8eea459fab9c , build time : Sat, 22 Dec 2018 14:34:20 UTC
  
apache-tomcat-8.5.35-1.ph2.noarch.rpm | size : 7.4M , sha256 : 
5734a869c1ceb38afdcf8ac7f5642b29e20379b0f3fe0d29c6df8eea459fab9c , build time : Sat, 22 Dec 2018 14:34:20 UTC
  
elasticsearch-6.4.1-1.ph2.x86_64.rpm | size : 33M , sha256 : 
594cb9864f460cc39c557628d223ace33794d808e3f6be72e87bf4d299852d30 , build time : Sat, 22 Dec 2018 14:54:07 UTC
