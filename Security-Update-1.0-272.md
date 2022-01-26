



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0272
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2020-02-06
  
Affected Release: 1.0

## Details
  
Updates of ['unbound', 'libxml2', 'libarchive', 'salt'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
salt - ['[CVE-2018-15751](https://nvd.nist.gov/vuln/detail/CVE-2018-15751)', 
'[CVE-2019-17361](https://nvd.nist.gov/vuln/detail/CVE-2019-17361)']

### Important
  
libxml2 - ['[CVE-2019-20388](https://nvd.nist.gov/vuln/detail/CVE-2019-20388)']

### Moderate
  
unbound - ['[CVE-2017-15105](https://nvd.nist.gov/vuln/detail/CVE-2017-15105)']
  
libarchive - ['[CVE-2019-19221](https://nvd.nist.gov/vuln/detail/CVE-2019-19221)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
unbound-debuginfo-1.6.8-1.ph1.x86_64.rpm | size : 3.7M , sha256 : 
48a30e3562525be0f6d73f8c0d25181f95a060906c488db6b67811e42ce524ed , build time : Thu, 06 Feb 2020 01:59:06 UTC
  
unbound-docs-1.6.8-1.ph1.x86_64.rpm | size : 56K , sha256 : 
bd42eb4456ed98a11f9d254defe31141f11dc0e4710975e4765fcdfed7ab74a4 , build time : Thu, 06 Feb 2020 01:59:06 UTC
  
unbound-1.6.8-1.ph1.x86_64.rpm | size : 1.1M , sha256 : 5e5cc781282bc7aadd86b0a4f54c0568cfd5f94de89a10f98f89ced59fbe4623
 , build time : Thu, 06 Feb 2020 01:59:06 UTC
  
unbound-devel-1.6.8-1.ph1.x86_64.rpm | size : 16K , sha256 : 
b94ab174ae7d9dddd0a68ece1e772152e5c0f22cda1416e664207f601b24fa5b , build time : Thu, 06 Feb 2020 01:59:06 UTC
  
libxml2-2.9.10-2.ph1.x86_64.rpm | size : 1.5M , sha256 : 
f7d4768ef10cb23f3bced5938612075f9b284d3719fe11e96849ffb997ffcaf5 , build time : Thu, 06 Feb 2020 01:53:15 UTC
  
libxml2-python-2.9.10-2.ph1.x86_64.rpm | size : 184K , sha256 : 
ff983c3138629418f5c966639ee346657c22f4c3eff2fc789ed6f0142119b1fb , build time : Thu, 06 Feb 2020 01:53:15 UTC
  
libxml2-debuginfo-2.9.10-2.ph1.x86_64.rpm | size : 2.8M , sha256 : 
46942ab400197407ee354b6dcd186e80f528781a17ac43ee1a1fb0b6e0aeb0c1 , build time : Thu, 06 Feb 2020 01:53:15 UTC
  
libxml2-devel-2.9.10-2.ph1.x86_64.rpm | size : 96K , sha256 : 
1a7c98c6083f61821713078f6d804c98e5f71267c10657079c3d28de007665c8 , build time : Thu, 06 Feb 2020 01:53:15 UTC
  
libarchive-devel-3.3.1-5.ph1.x86_64.rpm | size : 568K , sha256 : 
7f6a31dc1e85eec82031dcffdbf10d685b9c49e4b86d1ae901bf7986e49551f2 , build time : Thu, 06 Feb 2020 01:53:10 UTC
  
libarchive-debuginfo-3.3.1-5.ph1.x86_64.rpm | size : 3.0M , sha256 : 
aff37331695da67cb560e0107ce9733065c09a0020956678704bba7226050c0f , build time : Thu, 06 Feb 2020 01:53:10 UTC
  
libarchive-3.3.1-5.ph1.x86_64.rpm | size : 1.1M , sha256 : 
4acd824dec9e181e44390307378bb719c75058e5bca9be94bb790fe398a50ff4 , build time : Thu, 06 Feb 2020 01:53:10 UTC
  
salt-cloud-2018.3.3-2.ph1.noarch.rpm | size : 16K , sha256 : 
a0ab8ea86ffc32e7d0f1c35e1fc342ca8ac89e56d61576be4e5d338bac3b3e92 , build time : Thu, 06 Feb 2020 02:02:13 UTC
  
salt-syndic-2018.3.3-2.ph1.noarch.rpm | size : 12K , sha256 : 
2bf5da901b6e29c3a50952cae811409ab912463adbdb7c061d6d0bf6b74a2143 , build time : Thu, 06 Feb 2020 02:02:13 UTC
  
salt3-syndic-2018.3.3-2.ph1.noarch.rpm | size : 12K , sha256 : 
f22fda9d683de178001bc56bdfcf223d1c0729d9df227daec2c2955b2abddade , build time : Thu, 06 Feb 2020 02:02:33 UTC
  
salt3-cloud-2018.3.3-2.ph1.noarch.rpm | size : 16K , sha256 : 
ac1d8fe0edf223624bfeabd7352e530cb365af67357947c797785e35eaf10daf , build time : Thu, 06 Feb 2020 02:02:33 UTC
  
salt3-minion-2018.3.3-2.ph1.noarch.rpm | size : 28K , sha256 : 
c7d8b670d8e34aa38f247bf98cdbb64475af1a9db3a314a8b6b75ac46e141064 , build time : Thu, 06 Feb 2020 02:02:33 UTC
  
salt3-2018.3.3-2.ph1.noarch.rpm | size : 13M , sha256 : 2c092e0c98ae0f9ac942bf4b74d04545f0e54b0a48ea3c11b95bd834188fef21
 , build time : Thu, 06 Feb 2020 02:02:33 UTC
  
salt-master-2018.3.3-2.ph1.noarch.rpm | size : 2.6M , sha256 : 
7a365b5ab9bcdf3f90e0bbd011ad9308cd55b061b2888fdeca3d4416459acbcc , build time : Thu, 06 Feb 2020 02:02:13 UTC
  
salt-api-2018.3.3-2.ph1.noarch.rpm | size : 12K , sha256 : 
e8dd0f4a994d3500bcc6df8dd5c9b82fbaef8a99a24fb81a577acbeec2f32138 , build time : Thu, 06 Feb 2020 02:02:13 UTC
  
salt3-ssh-2018.3.3-2.ph1.noarch.rpm | size : 12K , sha256 : 
1eccfa4d6d1c76b2155d7a15525e06e78ad6f8babcdacd095a0a869fbba3c479 , build time : Thu, 06 Feb 2020 02:02:33 UTC
  
salt-proxy-2018.3.3-2.ph1.noarch.rpm | size : 12K , sha256 : 
c96ca7c4db7da80ba6e3b1fe479dabfd78e440668efcf3af80ef682f683b13d6 , build time : Thu, 06 Feb 2020 02:02:13 UTC
  
salt3-spm-2018.3.3-2.ph1.noarch.rpm | size : 12K , sha256 : 
b7b4dd7f716be10a01c0b8e17db1a0dc901b0777c2991f4571695b5b2ff6d69f , build time : Thu, 06 Feb 2020 02:02:33 UTC
  
salt-spm-2018.3.3-2.ph1.noarch.rpm | size : 12K , sha256 : 
a72ca2ae0a10e304a77408acd2fa7ee008afc78ca38d6a205c14f07476216d4a , build time : Thu, 06 Feb 2020 02:02:13 UTC
  
salt-2018.3.3-2.ph1.noarch.rpm | size : 12M , sha256 : 1778493621f88260367f7a57ac7747f05cd94804ece61d4bdecec24a2454f0a9 
, build time : Thu, 06 Feb 2020 02:02:13 UTC
  
salt3-proxy-2018.3.3-2.ph1.noarch.rpm | size : 12K , sha256 : 
8d7e37a68817593bb8a27b51cc5c3f76424bd5fdae4fbb3ab8116da44a45bc22 , build time : Thu, 06 Feb 2020 02:02:33 UTC
  
salt3-api-2018.3.3-2.ph1.noarch.rpm | size : 12K , sha256 : 
ebc05eeb53ced2fa5468634b470fb2d5d791ffc6c6624f4d79ca0ed026facc35 , build time : Thu, 06 Feb 2020 02:02:33 UTC
  
salt3-master-2018.3.3-2.ph1.noarch.rpm | size : 2.6M , sha256 : 
7df63ba7054f66093a04b2695dda1e1ef1f5189c371711eb95bf225e84ee3c5f , build time : Thu, 06 Feb 2020 02:02:33 UTC
  
salt-minion-2018.3.3-2.ph1.noarch.rpm | size : 28K , sha256 : 
65497dbe34b9d75e09ce09cb329bde30c4059a4c84d39156d09d5571ab3b3db8 , build time : Thu, 06 Feb 2020 02:02:13 UTC
  
salt-ssh-2018.3.3-2.ph1.noarch.rpm | size : 12K , sha256 : 
2ed218419f67918d8df9f7d2828c9897aefac26ab007d161c2b7a65c4b0d35a3 , build time : Thu, 06 Feb 2020 02:02:13 UTC
