



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-0476
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2022-03-03
  
Affected Release: 1.0

## Details
  
Updates of ['mariadb', 'go', 'expat'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
go - ['[CVE-2022-23806](https://nvd.nist.gov/vuln/detail/CVE-2022-23806)', 
'[CVE-2021-38297](https://nvd.nist.gov/vuln/detail/CVE-2021-38297)']
  
expat - ['[CVE-2022-25315](https://nvd.nist.gov/vuln/detail/CVE-2022-25315)']

### Important
  
mariadb - ['[CVE-2021-46665](https://nvd.nist.gov/vuln/detail/CVE-2021-46665)', 
'[CVE-2021-46661](https://nvd.nist.gov/vuln/detail/CVE-2021-46661)', 
'[CVE-2021-46663](https://nvd.nist.gov/vuln/detail/CVE-2021-46663)', 
'[CVE-2021-46668](https://nvd.nist.gov/vuln/detail/CVE-2021-46668)', 
'[CVE-2021-46664](https://nvd.nist.gov/vuln/detail/CVE-2021-46664)']
  
go - ['[CVE-2021-33196](https://nvd.nist.gov/vuln/detail/CVE-2021-33196)', 
'[CVE-2021-33195](https://nvd.nist.gov/vuln/detail/CVE-2021-33195)', 
'[CVE-2021-33198](https://nvd.nist.gov/vuln/detail/CVE-2021-33198)', 
'[CVE-2020-28367](https://nvd.nist.gov/vuln/detail/CVE-2020-28367)', 
'[CVE-2021-39293](https://nvd.nist.gov/vuln/detail/CVE-2021-39293)', 
'[CVE-2022-23772](https://nvd.nist.gov/vuln/detail/CVE-2022-23772)', 
'[CVE-2021-29923](https://nvd.nist.gov/vuln/detail/CVE-2021-29923)', 
'[CVE-2020-28366](https://nvd.nist.gov/vuln/detail/CVE-2020-28366)', 
'[CVE-2021-27918](https://nvd.nist.gov/vuln/detail/CVE-2021-27918)', 
'[CVE-2021-44716](https://nvd.nist.gov/vuln/detail/CVE-2021-44716)', 
'[CVE-2022-23773](https://nvd.nist.gov/vuln/detail/CVE-2022-23773)', 
'[CVE-2021-44717](https://nvd.nist.gov/vuln/detail/CVE-2021-44717)']
  
expat - ['[CVE-2022-25314](https://nvd.nist.gov/vuln/detail/CVE-2022-25314)']

### Moderate
  
go - ['[CVE-2021-41772](https://nvd.nist.gov/vuln/detail/CVE-2021-41772)', 
'[CVE-2021-36221](https://nvd.nist.gov/vuln/detail/CVE-2021-36221)', 
'[CVE-2021-33197](https://nvd.nist.gov/vuln/detail/CVE-2021-33197)', 
'[CVE-2021-34558](https://nvd.nist.gov/vuln/detail/CVE-2021-34558)', 
'[CVE-2021-3114](https://nvd.nist.gov/vuln/detail/CVE-2021-3114)', 
'[CVE-2021-41771](https://nvd.nist.gov/vuln/detail/CVE-2021-41771)', 
'[CVE-2021-31525](https://nvd.nist.gov/vuln/detail/CVE-2021-31525)', 
'[CVE-2020-29510](https://nvd.nist.gov/vuln/detail/CVE-2020-29510)', 
'[CVE-2020-24553](https://nvd.nist.gov/vuln/detail/CVE-2020-24553)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
mariadb-server-10.2.43-1.ph1.x86_64.rpm | size : 42M , sha256 : 
c737de136cf943790e92127c44ce3ece74874fc8ad18666903e0df513c470f77 , build time : Sat, 05 Mar 2022 03:21:20 UTC
  
mariadb-devel-10.2.43-1.ph1.x86_64.rpm | size : 1.2M , sha256 : 
d017a92646a756b0a63a1e4ab2f777158e66dddf76846ab9da0b8eb4c8fd035c , build time : Sat, 05 Mar 2022 03:21:20 UTC
  
mariadb-server-galera-10.2.43-1.ph1.x86_64.rpm | size : 12K , sha256 : 
776a617426b1d6ce774d8e0634c77886845aba701d41e981f8c506c279d9b6e5 , build time : Sat, 05 Mar 2022 03:21:20 UTC
  
mariadb-10.2.43-1.ph1.x86_64.rpm | size : 37M , sha256 : 
ea8bd7e36ffa73959c8fb0cff43d4611cf1227eaf8e0319ac89a59a8d743cdd2 , build time : Sat, 05 Mar 2022 03:21:20 UTC
  
mariadb-errmsg-10.2.43-1.ph1.x86_64.rpm | size : 724K , sha256 : 
d83db397a6c43eac15e73c3e588e90c2350dc8561b3ddaf7df4a03b40f2a3997 , build time : Sat, 05 Mar 2022 03:21:20 UTC
  
go-1.17.2-1.ph1.x86_64.rpm | size : 136M , sha256 : 9106266ad61013138c86cced3655420b4906f82730df920c469f376befdc86ce , 
build time : Sat, 05 Mar 2022 03:07:43 UTC
  
go-1.17.2-1.ph1.x86_64.rpm | size : 136M , sha256 : 9106266ad61013138c86cced3655420b4906f82730df920c469f376befdc86ce , 
build time : Sat, 05 Mar 2022 03:07:43 UTC
  
go-1.17.2-1.ph1.x86_64.rpm | size : 136M , sha256 : 9106266ad61013138c86cced3655420b4906f82730df920c469f376befdc86ce , 
build time : Sat, 05 Mar 2022 03:07:43 UTC
  
expat-2.2.9-7.ph1.x86_64.rpm | size : 116K , sha256 : 506ff049682ffbd99c4ce2112e231914ee6a2d2247e774dcf26c3ba3b441d01b ,
 build time : Sat, 05 Mar 2022 02:56:32 UTC
  
expat-2.2.9-7.ph1.x86_64.rpm | size : 116K , sha256 : 506ff049682ffbd99c4ce2112e231914ee6a2d2247e774dcf26c3ba3b441d01b ,
 build time : Sat, 05 Mar 2022 02:56:32 UTC
