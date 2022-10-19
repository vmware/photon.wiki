



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-0528
  
Type            : Security
  
Severity        : ['Critical', 'Moderate']
  
Issue date      : 2022-10-18
  
Affected Release: 2.0

## Details
  
Updates of ['ansible', 'influxdb'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
influxdb - ['[CVE-2022-36640](https://nvd.nist.gov/vuln/detail/CVE-2022-36640)']

### Moderate
  
ansible - ['[CVE-2020-10744](https://nvd.nist.gov/vuln/detail/CVE-2020-10744)', 
'[CVE-2021-20178](https://nvd.nist.gov/vuln/detail/CVE-2021-20178)', 
'[CVE-2021-20180](https://nvd.nist.gov/vuln/detail/CVE-2021-20180)', 
'[CVE-2021-20191](https://nvd.nist.gov/vuln/detail/CVE-2021-20191)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
ansible-2.9.27-1.ph2.noarch.rpm | size : 25M , sha256 : 5efa85c356ee57b9ef711fa8ad31a1a79862072e768e39c71e2c0b445539174a
 , build time : Mon, 17 Oct 2022 17:39:36 UTC
  
influxdb-1.8.2-1.ph2.x86_64.rpm | size : 40M , sha256 : ee605040543848c7c731730f75e6c8ee8d15a3c1681faa44a193daf1a6fbc58a
 , build time : Mon, 17 Oct 2022 17:31:41 UTC
