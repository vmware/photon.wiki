



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0263
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2019-12-27
  
Affected Release: 1.0

## Details
  
Updates of ['git', 'sysstat', 'ruby', 'libssh2', 'haproxy', 'libxslt'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
sysstat - ['[CVE-2019-19725](https://nvd.nist.gov/vuln/detail/CVE-2019-19725)']
  
haproxy - ['[CVE-2019-19330](https://nvd.nist.gov/vuln/detail/CVE-2019-19330)']

### Important
  
git - ['[CVE-2019-19604](https://nvd.nist.gov/vuln/detail/CVE-2019-19604)']
  
ruby - ['[CVE-2020-5247](https://nvd.nist.gov/vuln/detail/CVE-2020-5247)', 
'[CVE-2019-16201](https://nvd.nist.gov/vuln/detail/CVE-2019-16201)', 
'[CVE-2019-16255](https://nvd.nist.gov/vuln/detail/CVE-2019-16255)']
  
libssh2 - ['[CVE-2019-17498](https://nvd.nist.gov/vuln/detail/CVE-2019-17498)']
  
libxslt - ['[CVE-2019-5815](https://nvd.nist.gov/vuln/detail/CVE-2019-5815)']

### Moderate
  
ruby - ['[CVE-2019-15845](https://nvd.nist.gov/vuln/detail/CVE-2019-15845)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
git-lang-2.23.1-1.ph1.x86_64.rpm | size : 2.0M , sha256 : 
01cf72551b5f1cc69a4b117a200cd622908b107d323b3ececdedcb927130f274 , build time : Sat, 21 Dec 2019 01:53:44 UTC
  
git-2.23.1-1.ph1.x86_64.rpm | size : 13M , sha256 : a2294db086f5e9d712a1f3b7f74f2f30ec05ee0e16f6f239540ac90d2ed29b0d , 
build time : Sat, 21 Dec 2019 01:53:44 UTC
  
git-debuginfo-2.23.1-1.ph1.x86_64.rpm | size : 40M , sha256 : 
f07864167d311f161d23f953ed1e87335c617716ce1381494a27a7fd4eff8238 , build time : Sat, 21 Dec 2019 01:53:44 UTC
  
sysstat-12.2.0-1.ph1.x86_64.rpm | size : 532K , sha256 : 
9b3758373c5169dd46db8b05a1d3e5d81e405953ea08787213323fc427da955a , build time : Sat, 21 Dec 2019 01:51:36 UTC
  
ruby-debuginfo-2.5.7-1.ph1.x86_64.rpm | size : 12M , sha256 : 
f87c91d6e489669c0464c6aa95bd010ec584db71bdd8fbcccc272fd0506e7eb9 , build time : Sat, 21 Dec 2019 01:56:00 UTC
  
ruby-2.5.7-1.ph1.x86_64.rpm | size : 9.2M , sha256 : 00a7c69d96c0ddb5393695e1d40d45ef29245de9ff612b2b03d0a4a76a877836 , 
build time : Sat, 21 Dec 2019 01:56:00 UTC
  
ruby-debuginfo-2.5.7-1.ph1.x86_64.rpm | size : 12M , sha256 : 
f87c91d6e489669c0464c6aa95bd010ec584db71bdd8fbcccc272fd0506e7eb9 , build time : Sat, 21 Dec 2019 01:56:00 UTC
  
ruby-2.5.7-1.ph1.x86_64.rpm | size : 9.2M , sha256 : 00a7c69d96c0ddb5393695e1d40d45ef29245de9ff612b2b03d0a4a76a877836 , 
build time : Sat, 21 Dec 2019 01:56:00 UTC
  
libssh2-devel-1.9.0-2.ph1.x86_64.rpm | size : 132K , sha256 : 
e5e27bba7f4055faa4c7a35c5e437a47276ad361f681b37e607ce4e809415c83 , build time : Sat, 21 Dec 2019 01:51:52 UTC
  
libssh2-1.9.0-2.ph1.x86_64.rpm | size : 112K , sha256 : ed634de31d294330daf09f6cc1b507713b27cb6733be3c4350b9c7c08c2f377d
 , build time : Sat, 21 Dec 2019 01:51:52 UTC
  
libssh2-debuginfo-1.9.0-2.ph1.x86_64.rpm | size : 484K , sha256 : 
2831aa99c89b44cd8116d10d2d94b3028fb4e7fa9c626716210982edc14651ee , build time : Sat, 21 Dec 2019 01:51:52 UTC
  
haproxy-2.0.10-1.ph1.x86_64.rpm | size : 880K , sha256 : 
0a401a513c50971ae6702959c060968e1a7c9e1433885f00c5c59fa8896e7d3a , build time : Sat, 21 Dec 2019 01:52:46 UTC
  
haproxy-debuginfo-2.0.10-1.ph1.x86_64.rpm | size : 5.6M , sha256 : 
3fadf98b4f994bf3868056a3497e4ef19e20789a95152edd09f6bfffdf868074 , build time : Sat, 21 Dec 2019 01:52:46 UTC
  
haproxy-doc-2.0.10-1.ph1.x86_64.rpm | size : 400K , sha256 : 
c75487fc11080d9126cb3924c785b6f503b34d90a70909a73473b67b237714ad , build time : Sat, 21 Dec 2019 01:52:46 UTC
  
libxslt-debuginfo-1.1.29-8.ph1.x86_64.rpm | size : 636K , sha256 : 
5a600a6ebd534971f7c662b6165bb63a4a0af83900e7275bca847c1b64ce0bde , build time : Sat, 21 Dec 2019 01:51:49 UTC
  
libxslt-devel-1.1.29-8.ph1.x86_64.rpm | size : 336K , sha256 : 
48ad05698cf42aecedd42cf6a1453ba3b1dd58c015878c00c04095b28bc930cc , build time : Sat, 21 Dec 2019 01:51:49 UTC
  
libxslt-1.1.29-8.ph1.x86_64.rpm | size : 176K , sha256 : 
2819147e084b16d2bec5ca19649c2641dd985e5cdd9a293fe7ba69b4a06b26c3 , build time : Sat, 21 Dec 2019 01:51:49 UTC
