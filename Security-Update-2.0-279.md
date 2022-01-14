



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2020-0279
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2020-08-29
  
Affected Release: 2.0

## Details
  
Updates of ['ntp', 'bindutils', 'net-snmp'] packages of Photon OS have been released.
## Affected Packages

### Important
  
bindutils - ['[CVE-2020-8623](https://nvd.nist.gov/vuln/detail/CVE-2020-8623)']
  
net-snmp - ['[CVE-2020-15862](https://nvd.nist.gov/vuln/detail/CVE-2020-15862)', 
'[CVE-2020-15861](https://nvd.nist.gov/vuln/detail/CVE-2020-15861)']

### Moderate
  
ntp - ['[CVE-2020-15025](https://nvd.nist.gov/vuln/detail/CVE-2020-15025)']
  
bindutils - ['[CVE-2020-8624](https://nvd.nist.gov/vuln/detail/CVE-2020-8624)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
ntp-4.2.8p14-2.ph2.x86_64.rpm | size : 3.6M , sha256 : ac0f48c1c2fcb5d5627b438803865ad03d45a23bb9490e85c13cd168c5ae8893 
, build time : Sat, 29 Aug 2020 04:04:28 UTC
  
ntp-perl-4.2.8p14-2.ph2.x86_64.rpm | size : 28K , sha256 : 
80185819824f3d8ca17cb1ccbd01af2f5f7f6627f5172d717ada1784e24e1f09 , build time : Sat, 29 Aug 2020 04:04:28 UTC
  
ntpstat-4.2.8p14-2.ph2.x86_64.rpm | size : 16K , sha256 : 
c6ff32288b95b8138c172f32f7115867341e2f58370b0006c53e65d5f1c84869 , build time : Sat, 29 Aug 2020 04:04:28 UTC
  
bindutils-9.16.6-1.ph2.x86_64.rpm | size : 3.5M , sha256 : 
1613748a5d0e05c364c756937f544b00b8ee4338b75f27ae455f3cb0ce7722b3 , build time : Sat, 29 Aug 2020 04:04:14 UTC
  
bindutils-9.16.6-1.ph2.x86_64.rpm | size : 3.5M , sha256 : 
1613748a5d0e05c364c756937f544b00b8ee4338b75f27ae455f3cb0ce7722b3 , build time : Sat, 29 Aug 2020 04:04:14 UTC
  
net-snmp-5.7.3-15.ph2.x86_64.rpm | size : 2.8M , sha256 : 
1fe63e4de44ec9d07f5ef8a1afd249c9c51b130928db9246f6a77c8f14a8cdea , build time : Sat, 29 Aug 2020 04:06:19 UTC
  
net-snmp-devel-5.7.3-15.ph2.x86_64.rpm | size : 788K , sha256 : 
54101eed41ffcfcd26d8ce2aec878495c8148adbaef5f0fe8ba0350acfaa0590 , build time : Sat, 29 Aug 2020 04:06:19 UTC
