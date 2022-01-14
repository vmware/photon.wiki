



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0212
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-02-13
  
Affected Release: 2.0

## Details
  
Updates of ['linux-secure', 'linux-esx', 'linux', 'linux-aws'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux-secure - ['[CVE-2019-10220](https://nvd.nist.gov/vuln/detail/CVE-2019-10220)', 
'[CVE-2019-19447](https://nvd.nist.gov/vuln/detail/CVE-2019-19447)']
  
linux-esx - ['[CVE-2019-10220](https://nvd.nist.gov/vuln/detail/CVE-2019-10220)', 
'[CVE-2019-19447](https://nvd.nist.gov/vuln/detail/CVE-2019-19447)']
  
linux - ['[CVE-2019-10220](https://nvd.nist.gov/vuln/detail/CVE-2019-10220)', 
'[CVE-2019-19447](https://nvd.nist.gov/vuln/detail/CVE-2019-19447)']
  
linux-aws - ['[CVE-2019-10220](https://nvd.nist.gov/vuln/detail/CVE-2019-10220)', 
'[CVE-2019-19447](https://nvd.nist.gov/vuln/detail/CVE-2019-19447)']

### Moderate
  
linux-secure - ['[CVE-2019-19332](https://nvd.nist.gov/vuln/detail/CVE-2019-19332)', 
'[CVE-2019-19037](https://nvd.nist.gov/vuln/detail/CVE-2019-19037)', 
'[CVE-2019-16233](https://nvd.nist.gov/vuln/detail/CVE-2019-16233)', 
'[CVE-2019-20812](https://nvd.nist.gov/vuln/detail/CVE-2019-20812)', 
'[CVE-2019-19965](https://nvd.nist.gov/vuln/detail/CVE-2019-19965)', 
'[CVE-2019-19062](https://nvd.nist.gov/vuln/detail/CVE-2019-19062)', 
'[CVE-2019-19338](https://nvd.nist.gov/vuln/detail/CVE-2019-19338)', 
'[CVE-2019-20636](https://nvd.nist.gov/vuln/detail/CVE-2019-20636)']
  
linux-esx - ['[CVE-2019-19332](https://nvd.nist.gov/vuln/detail/CVE-2019-19332)', 
'[CVE-2019-19037](https://nvd.nist.gov/vuln/detail/CVE-2019-19037)', 
'[CVE-2019-16233](https://nvd.nist.gov/vuln/detail/CVE-2019-16233)', 
'[CVE-2019-20812](https://nvd.nist.gov/vuln/detail/CVE-2019-20812)', 
'[CVE-2019-19965](https://nvd.nist.gov/vuln/detail/CVE-2019-19965)', 
'[CVE-2019-19062](https://nvd.nist.gov/vuln/detail/CVE-2019-19062)', 
'[CVE-2019-19338](https://nvd.nist.gov/vuln/detail/CVE-2019-19338)', 
'[CVE-2019-20636](https://nvd.nist.gov/vuln/detail/CVE-2019-20636)']
  
linux - ['[CVE-2019-19332](https://nvd.nist.gov/vuln/detail/CVE-2019-19332)', 
'[CVE-2019-19037](https://nvd.nist.gov/vuln/detail/CVE-2019-19037)', 
'[CVE-2019-16233](https://nvd.nist.gov/vuln/detail/CVE-2019-16233)', 
'[CVE-2019-20812](https://nvd.nist.gov/vuln/detail/CVE-2019-20812)', 
'[CVE-2019-19965](https://nvd.nist.gov/vuln/detail/CVE-2019-19965)', 
'[CVE-2019-19062](https://nvd.nist.gov/vuln/detail/CVE-2019-19062)', 
'[CVE-2019-19338](https://nvd.nist.gov/vuln/detail/CVE-2019-19338)', 
'[CVE-2019-20636](https://nvd.nist.gov/vuln/detail/CVE-2019-20636)']
  
linux-aws - ['[CVE-2019-19332](https://nvd.nist.gov/vuln/detail/CVE-2019-19332)', 
'[CVE-2019-19037](https://nvd.nist.gov/vuln/detail/CVE-2019-19037)', 
'[CVE-2019-16233](https://nvd.nist.gov/vuln/detail/CVE-2019-16233)', 
'[CVE-2019-20812](https://nvd.nist.gov/vuln/detail/CVE-2019-20812)', 
'[CVE-2019-19965](https://nvd.nist.gov/vuln/detail/CVE-2019-19965)', 
'[CVE-2019-19062](https://nvd.nist.gov/vuln/detail/CVE-2019-19062)', 
'[CVE-2019-19338](https://nvd.nist.gov/vuln/detail/CVE-2019-19338)', 
'[CVE-2019-20636](https://nvd.nist.gov/vuln/detail/CVE-2019-20636)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-secure', 'linux-esx', 'linux', 'linux-aws'] after updating, a reboot is required for taking 
effect.
## Updated Packages Information
  
linux-secure-4.9.210-2.ph2.x86_64.rpm | size : 22M , sha256 : 
79ac4f9c636a31d4ea017a217678ec8658ef8031066557820e45581f2d15b5e7 , build time : Tue, 25 Feb 2020 21:12:50 UTC
  
linux-secure-lkcm-4.9.210-2.ph2.x86_64.rpm | size : 28K , sha256 : 
65137da11c36403a4c6f7da7da0da3c436be9d402acde29fadf34ea6f51a869f , build time : Tue, 25 Feb 2020 20:15:02 UTC
  
linux-secure-docs-4.9.210-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
89a9d29b808a9b47cebe25133c163cee754b3b4b8cd003a9c766b53ff102eccf , build time : Tue, 25 Feb 2020 20:15:02 UTC
  
linux-secure-devel-4.9.210-2.ph2.x86_64.rpm | size : 11M , sha256 : 
04d988b1abcfed713f34d997aebd8f3da5bdc41a5d52d00f6eb3fe339cc06eab , build time : Tue, 25 Feb 2020 20:15:02 UTC
  
linux-secure-4.9.210-2.ph2.x86_64.rpm | size : 22M , sha256 : 
79ac4f9c636a31d4ea017a217678ec8658ef8031066557820e45581f2d15b5e7 , build time : Tue, 25 Feb 2020 21:12:50 UTC
  
linux-secure-lkcm-4.9.210-2.ph2.x86_64.rpm | size : 28K , sha256 : 
65137da11c36403a4c6f7da7da0da3c436be9d402acde29fadf34ea6f51a869f , build time : Tue, 25 Feb 2020 20:15:02 UTC
  
linux-secure-docs-4.9.210-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
89a9d29b808a9b47cebe25133c163cee754b3b4b8cd003a9c766b53ff102eccf , build time : Tue, 25 Feb 2020 20:15:02 UTC
  
linux-secure-devel-4.9.210-2.ph2.x86_64.rpm | size : 11M , sha256 : 
04d988b1abcfed713f34d997aebd8f3da5bdc41a5d52d00f6eb3fe339cc06eab , build time : Tue, 25 Feb 2020 20:15:02 UTC
  
linux-esx-4.9.210-2.ph2.x86_64.rpm | size : 8.9M , sha256 : 
b84d1ca711bf12352a6abd71415d1873113d723c1732180f7be9db3c9f2ad88a , build time : Tue, 25 Feb 2020 21:13:11 UTC
  
linux-esx-docs-4.9.210-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b88edac61c86bb148fc4b019af47c012def93fb5e26716e00cc8c274f50cae0b , build time : Tue, 25 Feb 2020 20:15:23 UTC
  
linux-esx-devel-4.9.210-2.ph2.x86_64.rpm | size : 11M , sha256 : 
e253d6516c33ad09ccb83be65ad61bce2e381dfb083277c833ff483dcd3d0de7 , build time : Tue, 25 Feb 2020 20:15:23 UTC
  
linux-esx-4.9.210-2.ph2.x86_64.rpm | size : 8.9M , sha256 : 
b84d1ca711bf12352a6abd71415d1873113d723c1732180f7be9db3c9f2ad88a , build time : Tue, 25 Feb 2020 21:13:11 UTC
  
linux-esx-docs-4.9.210-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b88edac61c86bb148fc4b019af47c012def93fb5e26716e00cc8c274f50cae0b , build time : Tue, 25 Feb 2020 20:15:23 UTC
  
linux-esx-devel-4.9.210-2.ph2.x86_64.rpm | size : 11M , sha256 : 
e253d6516c33ad09ccb83be65ad61bce2e381dfb083277c833ff483dcd3d0de7 , build time : Tue, 25 Feb 2020 20:15:23 UTC
  
linux-4.9.210-2.ph2.x86_64.rpm | size : 20M , sha256 : 8fa59dde7a4498e9c19ce6158934a074db107bddd0e5baa30cbd15e1a2156421 
, build time : Tue, 25 Feb 2020 21:12:58 UTC
  
linux-docs-4.9.210-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b6e18b8c76a762ef24e0c667b0391db1e834cbc3093252fa7f025638d43a29f8 , build time : Tue, 25 Feb 2020 20:19:17 UTC
  
linux-devel-4.9.210-2.ph2.x86_64.rpm | size : 11M , sha256 : 
78f8c94b65e10c5bccbfd842c786e39acc64ced4a18f629d4751eb9c5f2df99f , build time : Tue, 25 Feb 2020 20:19:17 UTC
  
linux-drivers-gpu-4.9.210-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
12baaa52c7e2556f281774654a7990bbcfd083d6619c97e8cbcf7fe1c0f073b5 , build time : Tue, 25 Feb 2020 20:19:17 UTC
  
linux-sound-4.9.210-2.ph2.x86_64.rpm | size : 272K , sha256 : 
e4d7c99f0666326f8df6fe90d145f55b28265e07cf87387e3b8a801ae4638bba , build time : Tue, 25 Feb 2020 20:19:17 UTC
  
linux-oprofile-4.9.210-2.ph2.x86_64.rpm | size : 52K , sha256 : 
3d8c8fad1150133d5ede95b30ff10c8d09310d23ab7eefe32c1f67fdf1213058 , build time : Tue, 25 Feb 2020 20:19:17 UTC
  
linux-tools-4.9.210-2.ph2.x86_64.rpm | size : 8.3M , sha256 : 
2d7109004e7a8ea785aa9fc9217b4fc4ffa8b0102a0a7cbb1a3bd79d20d6fa58 , build time : Tue, 25 Feb 2020 20:19:17 UTC
  
linux-4.9.210-2.ph2.x86_64.rpm | size : 20M , sha256 : 8fa59dde7a4498e9c19ce6158934a074db107bddd0e5baa30cbd15e1a2156421 
, build time : Tue, 25 Feb 2020 21:12:58 UTC
  
linux-docs-4.9.210-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
b6e18b8c76a762ef24e0c667b0391db1e834cbc3093252fa7f025638d43a29f8 , build time : Tue, 25 Feb 2020 20:19:17 UTC
  
linux-devel-4.9.210-2.ph2.x86_64.rpm | size : 11M , sha256 : 
78f8c94b65e10c5bccbfd842c786e39acc64ced4a18f629d4751eb9c5f2df99f , build time : Tue, 25 Feb 2020 20:19:17 UTC
  
linux-drivers-gpu-4.9.210-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
12baaa52c7e2556f281774654a7990bbcfd083d6619c97e8cbcf7fe1c0f073b5 , build time : Tue, 25 Feb 2020 20:19:17 UTC
  
linux-sound-4.9.210-2.ph2.x86_64.rpm | size : 272K , sha256 : 
e4d7c99f0666326f8df6fe90d145f55b28265e07cf87387e3b8a801ae4638bba , build time : Tue, 25 Feb 2020 20:19:17 UTC
  
linux-oprofile-4.9.210-2.ph2.x86_64.rpm | size : 52K , sha256 : 
3d8c8fad1150133d5ede95b30ff10c8d09310d23ab7eefe32c1f67fdf1213058 , build time : Tue, 25 Feb 2020 20:19:17 UTC
  
linux-tools-4.9.210-2.ph2.x86_64.rpm | size : 8.3M , sha256 : 
2d7109004e7a8ea785aa9fc9217b4fc4ffa8b0102a0a7cbb1a3bd79d20d6fa58 , build time : Tue, 25 Feb 2020 20:19:17 UTC
  
linux-aws-4.9.210-2.ph2.x86_64.rpm | size : 17M , sha256 : 
246e2b07dfa9cb32421965bce8b23d79ef4b02bead501337e5b86fe001cab34f , build time : Tue, 25 Feb 2020 20:18:06 UTC
  
linux-aws-docs-4.9.210-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f15a4522f65ec24facfb6af9302202067d4d091018c005874ebf8d35b9ce53ae , build time : Tue, 25 Feb 2020 20:18:06 UTC
  
linux-aws-devel-4.9.210-2.ph2.x86_64.rpm | size : 11M , sha256 : 
975c6c6eb2cedbab89b259ed819ec6151a46e950098a86e7988b30349f985506 , build time : Tue, 25 Feb 2020 20:18:06 UTC
  
linux-aws-drivers-gpu-4.9.210-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
f581877632b66a4f4b489bb2eb3ffcd1764e62f53ed7d3c8b5e9d92e55c6eec4 , build time : Tue, 25 Feb 2020 20:18:06 UTC
  
linux-aws-sound-4.9.210-2.ph2.x86_64.rpm | size : 264K , sha256 : 
c30945eb58895bb1e1e6c1d78c2c7e5a4ac5a1bed034a88174201c87a82f7c5b , build time : Tue, 25 Feb 2020 20:18:06 UTC
  
linux-aws-oprofile-4.9.210-2.ph2.x86_64.rpm | size : 36K , sha256 : 
0ed67818e541ed925b66206768276959789e705f99af49e74c8006a6e3bf8671 , build time : Tue, 25 Feb 2020 20:18:06 UTC
  
linux-aws-4.9.210-2.ph2.x86_64.rpm | size : 17M , sha256 : 
246e2b07dfa9cb32421965bce8b23d79ef4b02bead501337e5b86fe001cab34f , build time : Tue, 25 Feb 2020 20:18:06 UTC
  
linux-aws-docs-4.9.210-2.ph2.x86_64.rpm | size : 7.3M , sha256 : 
f15a4522f65ec24facfb6af9302202067d4d091018c005874ebf8d35b9ce53ae , build time : Tue, 25 Feb 2020 20:18:06 UTC
  
linux-aws-devel-4.9.210-2.ph2.x86_64.rpm | size : 11M , sha256 : 
975c6c6eb2cedbab89b259ed819ec6151a46e950098a86e7988b30349f985506 , build time : Tue, 25 Feb 2020 20:18:06 UTC
  
linux-aws-drivers-gpu-4.9.210-2.ph2.x86_64.rpm | size : 1.5M , sha256 : 
f581877632b66a4f4b489bb2eb3ffcd1764e62f53ed7d3c8b5e9d92e55c6eec4 , build time : Tue, 25 Feb 2020 20:18:06 UTC
  
linux-aws-sound-4.9.210-2.ph2.x86_64.rpm | size : 264K , sha256 : 
c30945eb58895bb1e1e6c1d78c2c7e5a4ac5a1bed034a88174201c87a82f7c5b , build time : Tue, 25 Feb 2020 20:18:06 UTC
  
linux-aws-oprofile-4.9.210-2.ph2.x86_64.rpm | size : 36K , sha256 : 
0ed67818e541ed925b66206768276959789e705f99af49e74c8006a6e3bf8671 , build time : Tue, 25 Feb 2020 20:18:06 UTC
