



# Critical Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2021-0351
  
Type            : Security
  
Severity        : ['Critical', 'Important', 'Moderate']
  
Issue date      : 2021-06-07
  
Affected Release: 2.0

## Details
  
Updates of ['libxml2', 'mariadb', 'libwebp'] packages of Photon OS have been released.
## Affected Packages

### Critical
  
libwebp - ['[CVE-2018-25010](https://nvd.nist.gov/vuln/detail/CVE-2018-25010)', 
'[CVE-2020-36328](https://nvd.nist.gov/vuln/detail/CVE-2020-36328)', 
'[CVE-2020-36329](https://nvd.nist.gov/vuln/detail/CVE-2020-36329)', 
'[CVE-2018-25009](https://nvd.nist.gov/vuln/detail/CVE-2018-25009)', 
'[CVE-2020-36331](https://nvd.nist.gov/vuln/detail/CVE-2020-36331)', 
'[CVE-2018-25013](https://nvd.nist.gov/vuln/detail/CVE-2018-25013)', 
'[CVE-2018-25012](https://nvd.nist.gov/vuln/detail/CVE-2018-25012)', 
'[CVE-2018-25014](https://nvd.nist.gov/vuln/detail/CVE-2018-25014)', 
'[CVE-2020-36330](https://nvd.nist.gov/vuln/detail/CVE-2020-36330)', 
'[CVE-2018-25011](https://nvd.nist.gov/vuln/detail/CVE-2018-25011)']

### Important
  
libxml2 - ['[CVE-2021-3518](https://nvd.nist.gov/vuln/detail/CVE-2021-3518)', 
'[CVE-2021-3517](https://nvd.nist.gov/vuln/detail/CVE-2021-3517)']
  
mariadb - ['[CVE-2021-27928](https://nvd.nist.gov/vuln/detail/CVE-2021-27928)']
  
libwebp - ['[CVE-2020-36332](https://nvd.nist.gov/vuln/detail/CVE-2020-36332)']

### Moderate
  
libxml2 - ['[CVE-2021-3537](https://nvd.nist.gov/vuln/detail/CVE-2021-3537)']

## Solution
  
Update the affected packages (tdnf update package)

## Updated Packages Information
  
libxml2-2.9.11-1.ph2.x86_64.rpm | size : 1.6M , sha256 : 
214b0d31883ca3dcd9286e71146623b7ae3e5f707c40c888544082d8e5fe604e , build time : Sun, 06 Jun 2021 02:59:12 UTC
  
libxml2-python-2.9.11-1.ph2.x86_64.rpm | size : 188K , sha256 : 
b5f11d5fd4f11a141bcfdb00acfc6d22a4efdf97f093b9f2c039270512b2b497 , build time : Sun, 06 Jun 2021 02:59:12 UTC
  
python3-libxml2-2.9.11-1.ph2.x86_64.rpm | size : 192K , sha256 : 
1d6d934207cacdfdf85f21b73a6794fb68460f2926b5f8e57eda262b49bd75cf , build time : Sun, 06 Jun 2021 02:59:12 UTC
  
libxml2-devel-2.9.11-1.ph2.x86_64.rpm | size : 96K , sha256 : 
d2f65d51b6190dcfa0703e9f08e73daaf205670c5b00223d435aef4db972eb92 , build time : Sun, 06 Jun 2021 02:59:12 UTC
  
libxml2-2.9.11-1.ph2.x86_64.rpm | size : 1.6M , sha256 : 
214b0d31883ca3dcd9286e71146623b7ae3e5f707c40c888544082d8e5fe604e , build time : Sun, 06 Jun 2021 02:59:12 UTC
  
libxml2-python-2.9.11-1.ph2.x86_64.rpm | size : 188K , sha256 : 
b5f11d5fd4f11a141bcfdb00acfc6d22a4efdf97f093b9f2c039270512b2b497 , build time : Sun, 06 Jun 2021 02:59:12 UTC
  
python3-libxml2-2.9.11-1.ph2.x86_64.rpm | size : 192K , sha256 : 
1d6d934207cacdfdf85f21b73a6794fb68460f2926b5f8e57eda262b49bd75cf , build time : Sun, 06 Jun 2021 02:59:12 UTC
  
libxml2-devel-2.9.11-1.ph2.x86_64.rpm | size : 96K , sha256 : 
d2f65d51b6190dcfa0703e9f08e73daaf205670c5b00223d435aef4db972eb92 , build time : Sun, 06 Jun 2021 02:59:12 UTC
  
mariadb-10.2.38-1.ph2.x86_64.rpm | size : 37M , sha256 : 
b4303f3267bd7ca0fde1988365cb408122624a24798cc5d270e5b4aba48fa9a1 , build time : Sun, 06 Jun 2021 04:24:20 UTC
  
mariadb-server-10.2.38-1.ph2.x86_64.rpm | size : 42M , sha256 : 
20c9f0833126e186055a6b5df9a1f74bff09804aa81eb1e2cd4310ae1890d53f , build time : Sun, 06 Jun 2021 04:24:20 UTC
  
mariadb-server-galera-10.2.38-1.ph2.x86_64.rpm | size : 12K , sha256 : 
cc8c996b96fea567e359fc5ca3f3e76c0d1524ffa5ec56cf1408c9c87f5c9b74 , build time : Sun, 06 Jun 2021 04:24:20 UTC
  
mariadb-devel-10.2.38-1.ph2.x86_64.rpm | size : 1.1M , sha256 : 
2d517377e3b8f63b1585b9f8377ed982131412001ca44d43ebe5ec453982f676 , build time : Sun, 06 Jun 2021 04:24:20 UTC
  
mariadb-errmsg-10.2.38-1.ph2.x86_64.rpm | size : 724K , sha256 : 
3612c2d8d18df07b533496c4b92d4e488f8bffd030f26473d619921e9376c483 , build time : Sun, 06 Jun 2021 04:24:20 UTC
  
libwebp-1.0.3-1.ph2.x86_64.rpm | size : 476K , sha256 : 5fc9be8a7d5ee3e70205a0f6d5e0fd64fd80511ded0ae1d435ecda5882d46e60
 , build time : Sun, 06 Jun 2021 02:57:49 UTC
  
libwebp-devel-1.0.3-1.ph2.x86_64.rpm | size : 36K , sha256 : 
c01d871564265f3e9c9f8ab2ab1dfcda501d423907ff6fca3372913e276f97af , build time : Sun, 06 Jun 2021 02:57:49 UTC
  
libwebp-1.0.3-1.ph2.x86_64.rpm | size : 476K , sha256 : 5fc9be8a7d5ee3e70205a0f6d5e0fd64fd80511ded0ae1d435ecda5882d46e60
 , build time : Sun, 06 Jun 2021 02:57:49 UTC
  
libwebp-devel-1.0.3-1.ph2.x86_64.rpm | size : 36K , sha256 : 
c01d871564265f3e9c9f8ab2ab1dfcda501d423907ff6fca3372913e276f97af , build time : Sun, 06 Jun 2021 02:57:49 UTC
