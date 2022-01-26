



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2019-0205
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate', 'Low']
  
Issue date      : 2019-02-04
  
Affected Release: 1.0

## Details
  
Updates of ['systemd', 'paramiko', 'python3', 'ruby', 'curl', 'elasticsearch', 'kibana', 'openjdk'] packages of Photon 
OS have been released.
## Affected Packages

### Critical
  
ruby - ['[CVE-2018-16395](https://nvd.nist.gov/vuln/detail/CVE-2018-16395)']
  
curl - ['[CVE-2018-16839](https://nvd.nist.gov/vuln/detail/CVE-2018-16839)', 
'[CVE-2018-14618](https://nvd.nist.gov/vuln/detail/CVE-2018-14618)']

### Important
  
systemd - ['[CVE-2018-16864](https://nvd.nist.gov/vuln/detail/CVE-2018-16864)', 
'[CVE-2018-16865](https://nvd.nist.gov/vuln/detail/CVE-2018-16865)']
  
paramiko - ['[CVE-2018-1000805](https://nvd.nist.gov/vuln/detail/CVE-2018-1000805)']
  
python3 - ['[CVE-2018-14647](https://nvd.nist.gov/vuln/detail/CVE-2018-14647)']
  
ruby - ['[CVE-2018-16396](https://nvd.nist.gov/vuln/detail/CVE-2018-16396)']
  
elasticsearch - ['[CVE-2018-3831](https://nvd.nist.gov/vuln/detail/CVE-2018-3831)']

### Moderate
  
kibana - ['[CVE-2018-3830](https://nvd.nist.gov/vuln/detail/CVE-2018-3830)']

### Low
  
systemd - ['[CVE-2018-16866](https://nvd.nist.gov/vuln/detail/CVE-2018-16866)']
  
openjdk - ['[CVE-2019-2426](https://nvd.nist.gov/vuln/detail/CVE-2019-2426)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
systemd-debuginfo-228-50.ph1.x86_64.rpm | size : 67M , sha256 : 
6f172650486c07819d2bfae4a3406662a5a5e24e2569193320d1fcc7a7d254c9 , build time : Mon, 04 Feb 2019 13:28:53 UTC
  
systemd-228-50.ph1.x86_64.rpm | size : 13M , sha256 : 2b82a863b3bda48df8cb6e665e2e96c06e6ad8ef9e7a4e3258670d90afd5cbd0 ,
 build time : Mon, 04 Feb 2019 13:28:53 UTC
  
systemd-debuginfo-228-50.ph1.x86_64.rpm | size : 67M , sha256 : 
6f172650486c07819d2bfae4a3406662a5a5e24e2569193320d1fcc7a7d254c9 , build time : Mon, 04 Feb 2019 13:28:53 UTC
  
systemd-228-50.ph1.x86_64.rpm | size : 13M , sha256 : 2b82a863b3bda48df8cb6e665e2e96c06e6ad8ef9e7a4e3258670d90afd5cbd0 ,
 build time : Mon, 04 Feb 2019 13:28:53 UTC
  
paramiko-1.17.6-2.ph1.noarch.rpm | size : 356K , sha256 : 
1b93d7a752bebfb403400944b633f768e2f05a61734e68cd772a68e015121c68 , build time : Mon, 04 Feb 2019 13:20:22 UTC
  
python3-devel-3.5.6-2.ph1.x86_64.rpm | size : 156K , sha256 : 
5fd55ba0d7c924c09ad2c15d73f4a6d09ff155f730d4c0b8697f342965a5b78f , build time : Mon, 04 Feb 2019 13:17:38 UTC
  
python3-libs-3.5.6-2.ph1.x86_64.rpm | size : 9.8M , sha256 : 
f7d28a389c62e3e72ce4bfae965ca59eb2ecf37e9c9493ee788f48edd85cfc07 , build time : Mon, 04 Feb 2019 13:17:38 UTC
  
python3-tools-3.5.6-2.ph1.x86_64.rpm | size : 168K , sha256 : 
ff00d8ba1002fe52ee8d8311658b119ed1b88cffe9fdc0756d89e1f0a64eb496 , build time : Mon, 04 Feb 2019 13:17:38 UTC
  
python3-3.5.6-2.ph1.x86_64.rpm | size : 1.1M , sha256 : 4e92103321d08c7840f08ac19d06719e15541febf29fe702815d9a0ccef51175
 , build time : Mon, 04 Feb 2019 13:17:38 UTC
  
python3-debuginfo-3.5.6-2.ph1.x86_64.rpm | size : 7.2M , sha256 : 
5dc814250de2d397651cdee2c59ad432608936f4ba77e71849d404693369a025 , build time : Mon, 04 Feb 2019 13:17:38 UTC
  
ruby-debuginfo-2.5.3-1.ph1.x86_64.rpm | size : 12M , sha256 : 
aac046a1ae57b31c6932526f5aa409dc239a5386a16824c29b92e453f23e9e84 , build time : Mon, 04 Feb 2019 13:30:49 UTC
  
ruby-2.5.3-1.ph1.x86_64.rpm | size : 9.4M , sha256 : 3ac29e1625c87d7cecab997603e3f72fd97255c94bff25093cb9021adb05f5d8 , 
build time : Mon, 04 Feb 2019 13:30:49 UTC
  
ruby-debuginfo-2.5.3-1.ph1.x86_64.rpm | size : 12M , sha256 : 
aac046a1ae57b31c6932526f5aa409dc239a5386a16824c29b92e453f23e9e84 , build time : Mon, 04 Feb 2019 13:30:49 UTC
  
ruby-2.5.3-1.ph1.x86_64.rpm | size : 9.4M , sha256 : 3ac29e1625c87d7cecab997603e3f72fd97255c94bff25093cb9021adb05f5d8 , 
build time : Mon, 04 Feb 2019 13:30:49 UTC
  
curl-debuginfo-7.59.0-5.ph1.x86_64.rpm | size : 36K , sha256 : 
50700589753444ae7d8bab45ffe9f21b18e146f5453ed139778cfd7c1d1f8282 , build time : Mon, 04 Feb 2019 13:21:45 UTC
  
curl-7.59.0-5.ph1.x86_64.rpm | size : 1.1M , sha256 : c8b4570dd8ebe808e5875720809b0a228f3ec488c04f1443c6fd8abde0dc623f ,
 build time : Mon, 04 Feb 2019 13:21:45 UTC
  
elasticsearch-6.4.1-1.ph1.x86_64.rpm | size : 33M , sha256 : 
0c9bd938a86f8e98e09916ea844c10a531b9e99cc95771cff3b4e0a3e26b9324 , build time : Mon, 04 Feb 2019 14:00:04 UTC
  
kibana-6.4.1-1.ph1.x86_64.rpm | size : 58M , sha256 : f43bbf6cb52e7035f9570c3759962cb93a5569e0ae00a95df04f197aebce0c8e ,
 build time : Mon, 04 Feb 2019 15:44:47 UTC
  
openjdk-debuginfo-1.8.0.202-1.ph1.x86_64.rpm | size : 9.5M , sha256 : 
23bb87ad72aa86fbdefa29bc2d936584f4389db45762639d2f59ae1062b6cfc1 , build time : Mon, 04 Feb 2019 13:53:27 UTC
  
openjdk-doc-1.8.0.202-1.ph1.x86_64.rpm | size : 2.4M , sha256 : 
638ff22fbe2b1e1513c9042a70b35fc3ffc1eaa44e33c4d4966e660d9ea6cdb5 , build time : Mon, 04 Feb 2019 13:53:27 UTC
  
openjdk-sample-1.8.0.202-1.ph1.x86_64.rpm | size : 460K , sha256 : 
c688ada42b63dbbddb84bbc89e2058ca5a42d10203155860a6458156c041c9fc , build time : Mon, 04 Feb 2019 13:53:27 UTC
  
openjdk-1.8.0.202-1.ph1.x86_64.rpm | size : 12M , sha256 : 
bfe92df163c6b44fd4dd515246a9f655d57b82b2fa135fc0817e099dcf1352fd , build time : Mon, 04 Feb 2019 13:53:27 UTC
  
openjdk-src-1.8.0.202-1.ph1.x86_64.rpm | size : 47M , sha256 : 
56d5559a1749917db753a267b13d54c04e489ce8860a0f846f43d79c2bc717be , build time : Mon, 04 Feb 2019 13:53:27 UTC
