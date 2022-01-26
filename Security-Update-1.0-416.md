



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0416
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2021-07-22
  
Affected Release: 1.0

## Details
  
Updates of ['systemd', 'linux', 'python-numpy', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']
  
python-numpy - ['[CVE-2017-12852](https://nvd.nist.gov/vuln/detail/CVE-2017-12852)']
  
linux-esx - ['[CVE-2021-33909](https://nvd.nist.gov/vuln/detail/CVE-2021-33909)']

### Moderate
  
systemd - ['[CVE-2020-13529](https://nvd.nist.gov/vuln/detail/CVE-2020-13529)']
  
linux - ['[CVE-2021-34693](https://nvd.nist.gov/vuln/detail/CVE-2021-34693)']
  
linux-esx - ['[CVE-2021-34693](https://nvd.nist.gov/vuln/detail/CVE-2021-34693)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['systemd', 'linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
systemd-228-62.ph1.x86_64.rpm | size : 13M , sha256 : 3a3a3b91a8f5ed955a29c757c980a4c8c2e1fcc63303a646b8f5dca6d8145363 ,
 build time : Thu, 22 Jul 2021 17:11:01 UTC
  
linux-tools-4.4.274-2.ph1.x86_64.rpm | size : 840K , sha256 : 
e47ea792d7a3c35575bd50faa1bddef75bc755151f7193b55eb1bd1af33c300f , build time : Thu, 22 Jul 2021 17:32:10 UTC
  
linux-dev-4.4.274-2.ph1.x86_64.rpm | size : 11M , sha256 : 
3e518e01b474b9946ac5e9380b01b5ca2583391dd154812522e49bab12353f33 , build time : Thu, 22 Jul 2021 17:32:10 UTC
  
linux-sound-4.4.274-2.ph1.x86_64.rpm | size : 248K , sha256 : 
7e1d005b75cd53862ee6988f5ad39d06ecf0230b1232e790807cc8aef53ff2b2 , build time : Thu, 22 Jul 2021 17:32:10 UTC
  
linux-docs-4.4.274-2.ph1.x86_64.rpm | size : 6.7M , sha256 : 
2f612dafcaed0652d8859d947b98db7eb40a7e076a80fe768c8825d85acc5a15 , build time : Thu, 22 Jul 2021 17:32:10 UTC
  
linux-esx-4.4.274-2.ph1.x86_64.rpm | size : 7.3M , sha256 : 
0608957ccfcbf667dfbe04f52ec9027258d88fbec0502dfe3d1bb140fc5c3534 , build time : Thu, 22 Jul 2021 18:19:36 UTC
  
linux-esx-devel-4.4.274-2.ph1.x86_64.rpm | size : 11M , sha256 : 
8eb6392b6cfcac6e3f74d484d3a1be8a84dccd7211e144136b13a79ec7665b2f , build time : Thu, 22 Jul 2021 17:19:45 UTC
  
linux-oprofile-4.4.274-2.ph1.x86_64.rpm | size : 52K , sha256 : 
cc94224a9b75dd30ab665ec878faaf00652fe1fa0fd309a7925e30f30a478383 , build time : Thu, 22 Jul 2021 17:32:10 UTC
  
linux-esx-docs-4.4.274-2.ph1.x86_64.rpm | size : 6.7M , sha256 : 
22d4882324ade8f46833b72138db8cd25c6cb86bdd31977e4bd2b7313c721967 , build time : Thu, 22 Jul 2021 17:19:45 UTC
  
linux-4.4.274-2.ph1.x86_64.rpm | size : 18M , sha256 : a4b43f07c91af1c5622b30ae5911b63cad9cdb3060803b12bba2f3ca038748ba 
, build time : Thu, 22 Jul 2021 18:19:37 UTC
  
linux-drivers-gpu-4.4.274-2.ph1.x86_64.rpm | size : 1.4M , sha256 : 
af2e71d8e476d29e4f573716f0536005db545149a613c3672f934a0b07d10e55 , build time : Thu, 22 Jul 2021 17:32:10 UTC
  
linux-tools-4.4.274-2.ph1.x86_64.rpm | size : 840K , sha256 : 
e47ea792d7a3c35575bd50faa1bddef75bc755151f7193b55eb1bd1af33c300f , build time : Thu, 22 Jul 2021 17:32:10 UTC
  
linux-dev-4.4.274-2.ph1.x86_64.rpm | size : 11M , sha256 : 
3e518e01b474b9946ac5e9380b01b5ca2583391dd154812522e49bab12353f33 , build time : Thu, 22 Jul 2021 17:32:10 UTC
  
linux-sound-4.4.274-2.ph1.x86_64.rpm | size : 248K , sha256 : 
7e1d005b75cd53862ee6988f5ad39d06ecf0230b1232e790807cc8aef53ff2b2 , build time : Thu, 22 Jul 2021 17:32:10 UTC
  
linux-docs-4.4.274-2.ph1.x86_64.rpm | size : 6.7M , sha256 : 
2f612dafcaed0652d8859d947b98db7eb40a7e076a80fe768c8825d85acc5a15 , build time : Thu, 22 Jul 2021 17:32:10 UTC
  
linux-esx-4.4.274-2.ph1.x86_64.rpm | size : 7.3M , sha256 : 
0608957ccfcbf667dfbe04f52ec9027258d88fbec0502dfe3d1bb140fc5c3534 , build time : Thu, 22 Jul 2021 18:19:36 UTC
  
linux-esx-devel-4.4.274-2.ph1.x86_64.rpm | size : 11M , sha256 : 
8eb6392b6cfcac6e3f74d484d3a1be8a84dccd7211e144136b13a79ec7665b2f , build time : Thu, 22 Jul 2021 17:19:45 UTC
  
linux-oprofile-4.4.274-2.ph1.x86_64.rpm | size : 52K , sha256 : 
cc94224a9b75dd30ab665ec878faaf00652fe1fa0fd309a7925e30f30a478383 , build time : Thu, 22 Jul 2021 17:32:10 UTC
  
linux-esx-docs-4.4.274-2.ph1.x86_64.rpm | size : 6.7M , sha256 : 
22d4882324ade8f46833b72138db8cd25c6cb86bdd31977e4bd2b7313c721967 , build time : Thu, 22 Jul 2021 17:19:45 UTC
  
linux-4.4.274-2.ph1.x86_64.rpm | size : 18M , sha256 : a4b43f07c91af1c5622b30ae5911b63cad9cdb3060803b12bba2f3ca038748ba 
, build time : Thu, 22 Jul 2021 18:19:37 UTC
  
linux-drivers-gpu-4.4.274-2.ph1.x86_64.rpm | size : 1.4M , sha256 : 
af2e71d8e476d29e4f573716f0536005db545149a613c3672f934a0b07d10e55 , build time : Thu, 22 Jul 2021 17:32:10 UTC
  
python-numpy-1.8.2-3.ph1.x86_64.rpm | size : 4.7M , sha256 : 
a3803d907f9abbad2477d56ee458aea7e3117e1038bd4fcc49729091ad83c5bf , build time : Thu, 22 Jul 2021 17:13:33 UTC
  
linux-esx-devel-4.4.274-2.ph1.x86_64.rpm | size : 11M , sha256 : 
8eb6392b6cfcac6e3f74d484d3a1be8a84dccd7211e144136b13a79ec7665b2f , build time : Thu, 22 Jul 2021 17:19:45 UTC
  
linux-esx-docs-4.4.274-2.ph1.x86_64.rpm | size : 6.7M , sha256 : 
22d4882324ade8f46833b72138db8cd25c6cb86bdd31977e4bd2b7313c721967 , build time : Thu, 22 Jul 2021 17:19:45 UTC
  
linux-esx-4.4.274-2.ph1.x86_64.rpm | size : 7.3M , sha256 : 
0608957ccfcbf667dfbe04f52ec9027258d88fbec0502dfe3d1bb140fc5c3534 , build time : Thu, 22 Jul 2021 18:19:36 UTC
  
linux-esx-devel-4.4.274-2.ph1.x86_64.rpm | size : 11M , sha256 : 
8eb6392b6cfcac6e3f74d484d3a1be8a84dccd7211e144136b13a79ec7665b2f , build time : Thu, 22 Jul 2021 17:19:45 UTC
  
linux-esx-docs-4.4.274-2.ph1.x86_64.rpm | size : 6.7M , sha256 : 
22d4882324ade8f46833b72138db8cd25c6cb86bdd31977e4bd2b7313c721967 , build time : Thu, 22 Jul 2021 17:19:45 UTC
  
linux-esx-4.4.274-2.ph1.x86_64.rpm | size : 7.3M , sha256 : 
0608957ccfcbf667dfbe04f52ec9027258d88fbec0502dfe3d1bb140fc5c3534 , build time : Thu, 22 Jul 2021 18:19:36 UTC
