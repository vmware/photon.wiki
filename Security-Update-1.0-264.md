



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0264
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2020-01-15
  
Affected Release: 1.0

## Details
  
Updates of ['sudo', 'dbus', 'sqlite-autoconf', 'apache-tomcat', 'yarn', 'go', 'openssl', 'bindutils', 'kubernetes'] 
packages of Photon OS have been released.
## Affected Packages

### Critical
  
sqlite-autoconf - ['[CVE-2019-19317](https://nvd.nist.gov/vuln/detail/CVE-2019-19317)', 
'[CVE-2019-19646](https://nvd.nist.gov/vuln/detail/CVE-2019-19646)']

### Important
  
sudo - ['[CVE-2019-19232](https://nvd.nist.gov/vuln/detail/CVE-2019-19232)', 
'[CVE-2019-19234](https://nvd.nist.gov/vuln/detail/CVE-2019-19234)']
  
dbus - ['[CVE-2019-12749](https://nvd.nist.gov/vuln/detail/CVE-2019-12749)']
  
sqlite-autoconf - ['[CVE-2019-20218](https://nvd.nist.gov/vuln/detail/CVE-2019-20218)', 
'[CVE-2019-19880](https://nvd.nist.gov/vuln/detail/CVE-2019-19880)', 
'[CVE-2019-19603](https://nvd.nist.gov/vuln/detail/CVE-2019-19603)']
  
apache-tomcat - ['[CVE-2019-17563](https://nvd.nist.gov/vuln/detail/CVE-2019-17563)', 
'[CVE-2019-12418](https://nvd.nist.gov/vuln/detail/CVE-2019-12418)']
  
yarn - ['[CVE-2019-10773](https://nvd.nist.gov/vuln/detail/CVE-2019-10773)']
  
go - ['[CVE-2019-17596](https://nvd.nist.gov/vuln/detail/CVE-2019-17596)', 
'[CVE-2019-16276](https://nvd.nist.gov/vuln/detail/CVE-2019-16276)']
  
bindutils - ['[CVE-2019-6468](https://nvd.nist.gov/vuln/detail/CVE-2019-6468)', 
'[CVE-2018-5744](https://nvd.nist.gov/vuln/detail/CVE-2018-5744)', 
'[CVE-2019-6469](https://nvd.nist.gov/vuln/detail/CVE-2019-6469)', 
'[CVE-2019-6467](https://nvd.nist.gov/vuln/detail/CVE-2019-6467)', 
'[CVE-2018-5743](https://nvd.nist.gov/vuln/detail/CVE-2018-5743)']
  
kubernetes - ['[CVE-2019-11253](https://nvd.nist.gov/vuln/detail/CVE-2019-11253)']

### Moderate
  
sqlite-autoconf - ['[CVE-2019-19645](https://nvd.nist.gov/vuln/detail/CVE-2019-19645)']
  
openssl - ['[CVE-2019-1551](https://nvd.nist.gov/vuln/detail/CVE-2019-1551)']
  
bindutils - ['[CVE-2019-6471](https://nvd.nist.gov/vuln/detail/CVE-2019-6471)', 
'[CVE-2018-5745](https://nvd.nist.gov/vuln/detail/CVE-2018-5745)', 
'[CVE-2019-6465](https://nvd.nist.gov/vuln/detail/CVE-2019-6465)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
sudo-1.8.30-1.ph1.x86_64.rpm | size : 1.4M , sha256 : 3a82a1f6d453615a299a9bafe5aeb829af400dd06366feced5eb0ae3b320bd94 ,
 build time : Wed, 15 Jan 2020 02:52:42 UTC
  
dbus-devel-1.13.6-2.ph1.x86_64.rpm | size : 220K , sha256 : 
a91a741ac2a09eaf634032ef5411b14d41080661fa482574c1ad4e049deaefac , build time : Wed, 15 Jan 2020 02:52:33 UTC
  
dbus-1.13.6-2.ph1.x86_64.rpm | size : 684K , sha256 : af2f41111cff692a762cfb04090e722e30f12fa815029d8bf454a53b432928f4 ,
 build time : Wed, 15 Jan 2020 02:52:33 UTC
  
sqlite-autoconf-3.30.1-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
a9e19b4242525fd81e0e8f4cb2feaf1054335ab51214ed540196c891dd486975 , build time : Wed, 15 Jan 2020 02:46:12 UTC
  
sqlite-autoconf-3.30.1-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
a9e19b4242525fd81e0e8f4cb2feaf1054335ab51214ed540196c891dd486975 , build time : Wed, 15 Jan 2020 02:46:12 UTC
  
sqlite-autoconf-3.30.1-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
a9e19b4242525fd81e0e8f4cb2feaf1054335ab51214ed540196c891dd486975 , build time : Wed, 15 Jan 2020 02:46:12 UTC
  
apache-tomcat-8.5.50-1.ph1.noarch.rpm | size : 8.0M , sha256 : 
d46d58b6203147e0dce20d1631ed64fabd8471bb2efe5e2f5897985244a04f08 , build time : Wed, 15 Jan 2020 02:52:08 UTC
  
yarn-1.10.1-4.ph1.x86_64.rpm | size : 32M , sha256 : e771049633da65268dc43a5ddc9a67d594da7ecdf30f7b5353a367c7a805f771 , 
build time : Wed, 15 Jan 2020 03:01:39 UTC
  
go-1.11.13-3.ph1.x86_64.rpm | size : 149M , sha256 : 1efe4c072a5542e37252b140be006e5698425b8c3e619a1dcdfd1d967cb5803a , 
build time : Wed, 15 Jan 2020 02:58:04 UTC
  
openssl-1.0.2u-1.ph1.x86_64.rpm | size : 3.0M , sha256 : 
d2cb405d83b8bfdf4775d5605c64ca0a4da227ea38f85f5b1fcf8598e64a42a2 , build time : Wed, 15 Jan 2020 02:50:09 UTC
  
openssl-devel-1.0.2u-1.ph1.x86_64.rpm | size : 3.0M , sha256 : 
7d5824b37580985d9cd76199f32a7e549ce3f31bcf4272dfcdcca62da90681e4 , build time : Wed, 15 Jan 2020 02:50:09 UTC
  
openssl-perl-1.0.2u-1.ph1.x86_64.rpm | size : 16K , sha256 : 
0c765c995e798258b62d7f67b1dbeac5ad0a6b368d1fdd83cbd0285cad63ff5e , build time : Wed, 15 Jan 2020 02:50:09 UTC
  
openssl-c_rehash-1.0.2u-1.ph1.x86_64.rpm | size : 12K , sha256 : 
052aff6ad16d89a7814dd81b96cdb7bba64c119bff014d45d75aefae72deca46 , build time : Wed, 15 Jan 2020 02:50:09 UTC
  
bindutils-9.15.5-1.ph1.x86_64.rpm | size : 3.3M , sha256 : 
9f5f4a7808e9229f85bbf4199c52de5215136936f38f51474cbd558b1c790a81 , build time : Wed, 15 Jan 2020 02:53:46 UTC
  
bindutils-9.15.5-1.ph1.x86_64.rpm | size : 3.3M , sha256 : 
9f5f4a7808e9229f85bbf4199c52de5215136936f38f51474cbd558b1c790a81 , build time : Wed, 15 Jan 2020 02:53:46 UTC
  
kubernetes-pause-1.13.12-1.ph1.x86_64.rpm | size : 316K , sha256 : 
244e00001f099061d8a59bdc68b6aba629dba6edb87ed9470f77ef44fd319e01 , build time : Wed, 15 Jan 2020 03:19:26 UTC
  
kubernetes-kubectl-extras-1.13.12-1.ph1.x86_64.rpm | size : 35M , sha256 : 
d6805d066a00d00d0fc05d483a11371765594451a811dfc316f58d9547ef3c4a , build time : Wed, 15 Jan 2020 03:19:26 UTC
  
kubernetes-1.13.12-1.ph1.x86_64.rpm | size : 182M , sha256 : 
0ad696c37eb6c1ac02c516c46c10ef5ae177eb817ba7df40fec6e3ec2b3c3c12 , build time : Wed, 15 Jan 2020 03:19:26 UTC
  
kubernetes-kubeadm-1.13.12-1.ph1.x86_64.rpm | size : 11M , sha256 : 
3aba89c3dcd18f71b5efbe7171df3d6411740e22c7908f64bda088a29a9a19e9 , build time : Wed, 15 Jan 2020 03:19:26 UTC
