



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2023-5.0-91-0093
  
Type            : Security
  
Severity        : ['Important', 'Moderate', 'Low']
  
Issue date      : 2023-09-13
  
Affected Release: 5.0-91

## Details
  
Updates of ['openvswitch', 'apache-tomcat', 'python3', 'syslog-ng', 'redis'] packages of Photon OS have been released.
## Affected Packages

### Important
  
openvswitch - ['[CVE-2023-1668](https://nvd.nist.gov/vuln/detail/CVE-2023-1668)']
  
apache-tomcat - ['[CVE-2023-34981](https://nvd.nist.gov/vuln/detail/CVE-2023-34981)']
  
python3 - ['[CVE-2022-45061](https://nvd.nist.gov/vuln/detail/CVE-2022-45061)', '[CVE-2023-41105](https://nvd.nist.gov/vuln/detail/CVE-2023-41105)', '[CVE-2023-24329](https://nvd.nist.gov/vuln/detail/CVE-2023-24329)']
  
syslog-ng - ['[CVE-2022-38725](https://nvd.nist.gov/vuln/detail/CVE-2022-38725)']

### Moderate
  
python3 - ['[CVE-2023-40217](https://nvd.nist.gov/vuln/detail/CVE-2023-40217)']

### Low
  
redis - ['[CVE-2023-41053](https://nvd.nist.gov/vuln/detail/CVE-2023-41053)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
openvswitch-3.0.2-3.ph5.x86_64.rpm | size : 2.7M , sha256 : 9b6ce3f9ce1f20cc644f2d70c633a9476954ac3639755eab10415b9018d4d3e4 , build time : Tue, 12 Sep 2023 18:31:56 UTC
  
openvswitch-devel-3.0.2-3.ph5.x86_64.rpm | size : 132K , sha256 : a0708f0805ac90dc0003a25ee44d6813358ce1fe44f660f1cf59c3f4f7fc3e81 , build time : Tue, 12 Sep 2023 18:31:56 UTC
  
openvswitch-devel-static-3.0.2-3.ph5.x86_64.rpm | size : 1.6M , sha256 : 9591ee387c8261ddec8125c39f8e9bc418df52a8db23131d86fba0266ded4353 , build time : Tue, 12 Sep 2023 18:31:56 UTC
  
openvswitch-doc-3.0.2-3.ph5.x86_64.rpm | size : 276K , sha256 : b948c91e7a60c0790cf83736556536852a72a9454611a8fdc87b2d83918b37f8 , build time : Tue, 12 Sep 2023 18:31:56 UTC
  
apache-tomcat-10.1.13-1.ph5.noarch.rpm | size : 9.5M , sha256 : 79d6f43209446bd6c19966caf3426a2e046ad4317986402f37a7e4436b6b1dcb , build time : Tue, 12 Sep 2023 19:39:50 UTC
  
apache-tomcat-9-9.0.80-1.ph5.noarch.rpm | size : 8.9M , sha256 : c444c934c163fd494d00cb695d9692ce445e6687f7c67e75eaf7e5e0ede60372 , build time : Tue, 12 Sep 2023 19:39:49 UTC
  
apache-tomcat-9-webapps-9.0.80-1.ph5.noarch.rpm | size : 100K , sha256 : 4160d381ded12cfb679fe35d8549541d1491ccb5bf83e525ebc01378d4958990 , build time : Tue, 12 Sep 2023 19:39:49 UTC
  
apache-tomcat-webapps-10.1.13-1.ph5.noarch.rpm | size : 100K , sha256 : ff5c98eb69a910f32dfe6ef5124ae7ab6c3d8785a1ae9368411dc800d7013b01 , build time : Tue, 12 Sep 2023 19:39:50 UTC
  
python3-3.11.0-9.ph5.x86_64.rpm | size : 1.6M , sha256 : 32fedf005e12d68ee4b13e3b78be36e91394016f0648ec6b2f4737a71bae515e , build time : Tue, 12 Sep 2023 18:16:33 UTC
  
python3-curses-3.11.0-9.ph5.x86_64.rpm | size : 60K , sha256 : def1f489a6484662e7eb56c6f61be19881875dafe5865a3ff1834e0bcdd74dd9 , build time : Tue, 12 Sep 2023 18:16:33 UTC
  
python3-devel-3.11.0-9.ph5.x86_64.rpm | size : 212K , sha256 : 2b729ff80217786d0274bc2d8b04d40edbab66b1bfcd9606fdcde90e2f75c766 , build time : Tue, 12 Sep 2023 18:16:33 UTC
  
python3-libs-3.11.0-9.ph5.x86_64.rpm | size : 30M , sha256 : c6bf02fecde2d1aa5226cf9515abb768f12f544108c28cb20490da3d7bc7c870 , build time : Tue, 12 Sep 2023 18:16:33 UTC
  
python3-macros-3.11.0-9.ph5.noarch.rpm | size : 16K , sha256 : 4b817ca623909e4f8befac277345ffd237fd193dafc9b7ac38b9ac7f49bdd944 , build time : Tue, 12 Sep 2023 18:16:33 UTC
  
python3-openvswitch-3.0.2-3.ph5.x86_64.rpm | size : 116K , sha256 : 9b540f0fdc0ec7e9bdc2bb9dcab9ab38230e46a72cd6532de97893ee1306a480 , build time : Tue, 12 Sep 2023 18:31:56 UTC
  
python3-pip-3.11.0-9.ph5.noarch.rpm | size : 1.2M , sha256 : 387fe56839421f9070890e17f6573b737a49502e2d4684683140356a530d592d , build time : Tue, 12 Sep 2023 18:16:33 UTC
  
python3-setuptools-3.11.0-9.ph5.noarch.rpm | size : 512K , sha256 : 178dc64d4424d219ee63abed192eb9a75d6695c1086e123e907f49bc69b197e0 , build time : Tue, 12 Sep 2023 18:16:33 UTC
  
python3-syslog-ng-3.37.1-3.ph5.x86_64.rpm | size : 96K , sha256 : 7674218745a89876dedb3b7cb4b87b3b764395dbbc4edff16807e6f9eefaafbd , build time : Tue, 12 Sep 2023 18:32:07 UTC
  
python3-test-3.11.0-9.ph5.x86_64.rpm | size : 3.3M , sha256 : e95074f54b9c0e0ec80b44367904256eb559c8e9abd69cf8a597e565445c9bfb , build time : Tue, 12 Sep 2023 18:16:33 UTC
  
python3-tools-3.11.0-9.ph5.x86_64.rpm | size : 148K , sha256 : 054fef723805d3c0575a3ee3613e951f9d0a4fc6db9407634143273d8b6b600a , build time : Tue, 12 Sep 2023 18:16:33 UTC
  
python3-xml-3.11.0-9.ph5.x86_64.rpm | size : 96K , sha256 : f4c3e9df267573be26f90fc73fcaca11d2b2d65e049139830316f7812b95c69a , build time : Tue, 12 Sep 2023 18:16:33 UTC
  
syslog-ng-3.37.1-3.ph5.x86_64.rpm | size : 996K , sha256 : b7fa37062cd1a0357973d5c999634f60f32a065453bdb7cfc5e32ab885ba16f9 , build time : Tue, 12 Sep 2023 18:32:07 UTC
  
syslog-ng-devel-3.37.1-3.ph5.x86_64.rpm | size : 136K , sha256 : 726b3008027d43b3b7eeba37a83a1e40e0864952ce99b794518f614dc0c75374 , build time : Tue, 12 Sep 2023 18:32:07 UTC
  
redis-7.0.13-1.ph5.x86_64.rpm | size : 1.4M , sha256 : bde046eafcfd3591554cb088e227c1e2e0bbcc73cdf76ab3a1049d5a4cad0de9 , build time : Tue, 12 Sep 2023 18:37:37 UTC
