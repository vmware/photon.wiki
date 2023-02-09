



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-3.0-0032
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2019-10-04
  
Affected Release: 3.0

## Details
  
Updates of ['curl', 'openssl', 'libvirt'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
curl - ['[CVE-2019-5481](https://nvd.nist.gov/vuln/detail/CVE-2019-5481)', 
'[CVE-2019-5482](https://nvd.nist.gov/vuln/detail/CVE-2019-5482)']

### Important
  
libvirt - ['[CVE-2019-10168](https://nvd.nist.gov/vuln/detail/CVE-2019-10168)', 
'[CVE-2019-10167](https://nvd.nist.gov/vuln/detail/CVE-2019-10167)', 
'[CVE-2019-10166](https://nvd.nist.gov/vuln/detail/CVE-2019-10166)']

### Moderate
  
openssl - ['[CVE-2019-1547](https://nvd.nist.gov/vuln/detail/CVE-2019-1547)']

### Low
  
openssl - ['[CVE-2019-1563](https://nvd.nist.gov/vuln/detail/CVE-2019-1563)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
curl-7.61.1-5.ph3.x86_64.rpm | size : 180K , sha256 : bed9cad730dea1809334ff5252f92879817fb7e9609c301f7f53cf7e563087d3 ,
 build time : Thu, 03 Oct 2019 23:39:23 UTC
  
curl-debuginfo-7.61.1-5.ph3.x86_64.rpm | size : 40K , sha256 : 
4e5ac0669cfeaf50bcaccc1ae4e59e02d639c26baf3b7890760d72958b583e27 , build time : Thu, 03 Oct 2019 23:39:23 UTC
  
curl-devel-7.61.1-5.ph3.x86_64.rpm | size : 688K , sha256 : 
82d5128a8f1eb3adefd8411b3cfef6b05d00ea79902046022c3f90e80affdb8e , build time : Thu, 03 Oct 2019 23:39:23 UTC
  
curl-libs-7.61.1-5.ph3.x86_64.rpm | size : 252K , sha256 : 
0bd9a76835497584f69de90985f245d8a113829ada655cdba7ebd955da834688 , build time : Thu, 03 Oct 2019 23:39:23 UTC
  
curl-7.61.1-5.ph3.x86_64.rpm | size : 180K , sha256 : bed9cad730dea1809334ff5252f92879817fb7e9609c301f7f53cf7e563087d3 ,
 build time : Thu, 03 Oct 2019 23:39:23 UTC
  
curl-debuginfo-7.61.1-5.ph3.x86_64.rpm | size : 40K , sha256 : 
4e5ac0669cfeaf50bcaccc1ae4e59e02d639c26baf3b7890760d72958b583e27 , build time : Thu, 03 Oct 2019 23:39:23 UTC
  
curl-devel-7.61.1-5.ph3.x86_64.rpm | size : 688K , sha256 : 
82d5128a8f1eb3adefd8411b3cfef6b05d00ea79902046022c3f90e80affdb8e , build time : Thu, 03 Oct 2019 23:39:23 UTC
  
curl-libs-7.61.1-5.ph3.x86_64.rpm | size : 252K , sha256 : 
0bd9a76835497584f69de90985f245d8a113829ada655cdba7ebd955da834688 , build time : Thu, 03 Oct 2019 23:39:23 UTC
  
openssl-1.0.2t-1.ph3.x86_64.rpm | size : 2.1M , sha256 : 
4805722e29aa5a8304d25bfcdc586572eb9a78374762d9c20b98ca65addecdce , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-c_rehash-1.0.2t-1.ph3.x86_64.rpm | size : 12K , sha256 : 
2cac85dd6c2b3878b6abf06a34a7316e7360c5af327a464910261622a4901b0c , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-debuginfo-1.0.2t-1.ph3.x86_64.rpm | size : 6.5M , sha256 : 
ff02fe4f45c46b02ff4711231c23b208d3daa1bb9866b784399741d25866a8a3 , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-devel-1.0.2t-1.ph3.x86_64.rpm | size : 3.2M , sha256 : 
f1ded0028071e9c77fb7ea4208d9259c7037afd3f0d39b4dcc15d9e44dd91af5 , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-perl-1.0.2t-1.ph3.x86_64.rpm | size : 16K , sha256 : 
e4e886e31769a8fca445579ac3cde4916337878de49536cbff03248adcbaf66e , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-1.0.2t-1.ph3.x86_64.rpm | size : 2.1M , sha256 : 
4805722e29aa5a8304d25bfcdc586572eb9a78374762d9c20b98ca65addecdce , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-c_rehash-1.0.2t-1.ph3.x86_64.rpm | size : 12K , sha256 : 
2cac85dd6c2b3878b6abf06a34a7316e7360c5af327a464910261622a4901b0c , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-debuginfo-1.0.2t-1.ph3.x86_64.rpm | size : 6.5M , sha256 : 
ff02fe4f45c46b02ff4711231c23b208d3daa1bb9866b784399741d25866a8a3 , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-devel-1.0.2t-1.ph3.x86_64.rpm | size : 3.2M , sha256 : 
f1ded0028071e9c77fb7ea4208d9259c7037afd3f0d39b4dcc15d9e44dd91af5 , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-perl-1.0.2t-1.ph3.x86_64.rpm | size : 16K , sha256 : 
e4e886e31769a8fca445579ac3cde4916337878de49536cbff03248adcbaf66e , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-1.0.2t-1.ph3.x86_64.rpm | size : 2.1M , sha256 : 
4805722e29aa5a8304d25bfcdc586572eb9a78374762d9c20b98ca65addecdce , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-c_rehash-1.0.2t-1.ph3.x86_64.rpm | size : 12K , sha256 : 
2cac85dd6c2b3878b6abf06a34a7316e7360c5af327a464910261622a4901b0c , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-debuginfo-1.0.2t-1.ph3.x86_64.rpm | size : 6.5M , sha256 : 
ff02fe4f45c46b02ff4711231c23b208d3daa1bb9866b784399741d25866a8a3 , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-devel-1.0.2t-1.ph3.x86_64.rpm | size : 3.2M , sha256 : 
f1ded0028071e9c77fb7ea4208d9259c7037afd3f0d39b4dcc15d9e44dd91af5 , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-perl-1.0.2t-1.ph3.x86_64.rpm | size : 16K , sha256 : 
e4e886e31769a8fca445579ac3cde4916337878de49536cbff03248adcbaf66e , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-1.0.2t-1.ph3.x86_64.rpm | size : 2.1M , sha256 : 
4805722e29aa5a8304d25bfcdc586572eb9a78374762d9c20b98ca65addecdce , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-c_rehash-1.0.2t-1.ph3.x86_64.rpm | size : 12K , sha256 : 
2cac85dd6c2b3878b6abf06a34a7316e7360c5af327a464910261622a4901b0c , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-debuginfo-1.0.2t-1.ph3.x86_64.rpm | size : 6.5M , sha256 : 
ff02fe4f45c46b02ff4711231c23b208d3daa1bb9866b784399741d25866a8a3 , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-devel-1.0.2t-1.ph3.x86_64.rpm | size : 3.2M , sha256 : 
f1ded0028071e9c77fb7ea4208d9259c7037afd3f0d39b4dcc15d9e44dd91af5 , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
openssl-perl-1.0.2t-1.ph3.x86_64.rpm | size : 16K , sha256 : 
e4e886e31769a8fca445579ac3cde4916337878de49536cbff03248adcbaf66e , build time : Thu, 03 Oct 2019 23:37:54 UTC
  
libvirt-4.7.0-4.ph3.x86_64.rpm | size : 4.8M , sha256 : c8132743919bac0f2dca92a03ecf1d222ac929d375207e5e647750ad1cfd6fa3
 , build time : Thu, 03 Oct 2019 23:41:29 UTC
  
libvirt-debuginfo-4.7.0-4.ph3.x86_64.rpm | size : 18M , sha256 : 
890af1fe250fa6794b0e8b21cf55887392e715ca7650cbc8801d1fbf83142d45 , build time : Thu, 03 Oct 2019 23:41:29 UTC
  
libvirt-devel-4.7.0-4.ph3.x86_64.rpm | size : 216K , sha256 : 
b7b3437aaf6b879187e4d40ce15988b30bc83a71908e2b7f331a9fcc5c8aa89d , build time : Thu, 03 Oct 2019 23:41:29 UTC
  
libvirt-docs-4.7.0-4.ph3.x86_64.rpm | size : 6.8M , sha256 : 
8fa3084607dbcb5186a66ea7bb1e0b83603ec184e6cd813a5eb0649032208477 , build time : Thu, 03 Oct 2019 23:41:29 UTC
  
libvirt-4.7.0-4.ph3.x86_64.rpm | size : 4.8M , sha256 : c8132743919bac0f2dca92a03ecf1d222ac929d375207e5e647750ad1cfd6fa3
 , build time : Thu, 03 Oct 2019 23:41:29 UTC
  
libvirt-debuginfo-4.7.0-4.ph3.x86_64.rpm | size : 18M , sha256 : 
890af1fe250fa6794b0e8b21cf55887392e715ca7650cbc8801d1fbf83142d45 , build time : Thu, 03 Oct 2019 23:41:29 UTC
  
libvirt-devel-4.7.0-4.ph3.x86_64.rpm | size : 216K , sha256 : 
b7b3437aaf6b879187e4d40ce15988b30bc83a71908e2b7f331a9fcc5c8aa89d , build time : Thu, 03 Oct 2019 23:41:29 UTC
  
libvirt-docs-4.7.0-4.ph3.x86_64.rpm | size : 6.8M , sha256 : 
8fa3084607dbcb5186a66ea7bb1e0b83603ec184e6cd813a5eb0649032208477 , build time : Thu, 03 Oct 2019 23:41:29 UTC
  
libvirt-4.7.0-4.ph3.x86_64.rpm | size : 4.8M , sha256 : c8132743919bac0f2dca92a03ecf1d222ac929d375207e5e647750ad1cfd6fa3
 , build time : Thu, 03 Oct 2019 23:41:29 UTC
  
libvirt-debuginfo-4.7.0-4.ph3.x86_64.rpm | size : 18M , sha256 : 
890af1fe250fa6794b0e8b21cf55887392e715ca7650cbc8801d1fbf83142d45 , build time : Thu, 03 Oct 2019 23:41:29 UTC
  
libvirt-devel-4.7.0-4.ph3.x86_64.rpm | size : 216K , sha256 : 
b7b3437aaf6b879187e4d40ce15988b30bc83a71908e2b7f331a9fcc5c8aa89d , build time : Thu, 03 Oct 2019 23:41:29 UTC
  
libvirt-docs-4.7.0-4.ph3.x86_64.rpm | size : 6.8M , sha256 : 
8fa3084607dbcb5186a66ea7bb1e0b83603ec184e6cd813a5eb0649032208477 , build time : Thu, 03 Oct 2019 23:41:29 UTC
