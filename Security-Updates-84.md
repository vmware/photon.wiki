# [Important] Photon OS Security Update

## Summary
Advisory ID: PHSA-2017-0044  
Type : Security  
Severity : [Important,Moderate,Low]    
Issued on : 2017-Nov-15    
Affected versions : PhotonOS 1.0    

## Details
An update of [openvswitch,systemd,curl,mariadb,bash] packages for PhotonOS has been released.  

## Affected Packages:

### [Important]
openvswitch - [CVE-2017-14970](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-14970)    
systemd - [CVE-2017-15908](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-15908)     
curl - [CVE-2017-1000254](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-1000254)

### [Moderate]
mariadb - [CVE-2017-10378](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-10378)

### [Low]
mariadb - [CVE-2017-10268](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2017-10268)
bash - [CVE-2016-9401](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2016-9401)


## Solution
Install the update packages ( tdnf update package_name )

## Updated Packages Information
openvswitch-2.6.1-5.ph1.x86_64.rpm , sha256 : 7748f562f0759bb337728fd7b8c7e90aa260c92164e067dc63080f47c5193168 , size : 535K , date : 2017-11-15    
openvswitch-debuginfo-2.6.1-5.ph1.x86_64.rpm , sha256 : adf3614a21836388959a899bc26e6ec5b67ececfeed29bc5bc9d0bff486bf669 , size : 6.7M , date : 2017-11-15   
openvswitch-devel-2.6.1-5.ph1.x86_64.rpm , sha256 : 2a6e7e1727525c2210a0e164f170fea6ab0724699bd73d3b3db9fdc1fad94c6c , size : 3.1M , date : 2017-11-15  
openvswitch-doc-2.6.1-5.ph1.x86_64.rpm , sha256 : 2bbb8a7f080920af1c642c126425b6a7ec716f19b424706ce0f058c1a29d82bf , size : 301K , date : 2017-11-15    
systemd-228-43.ph1.x86_64.rpm , sha256 : 0c5607703272d2df401617121d441fc7c4865efdf6cbc4a0f70acd5cb7b18510 , size : 13M , date : 2017-11-15    
systemd-debuginfo-228-43.ph1.x86_64.rpm , sha256 : 1a1af6d6143f24ee951a3e5dfe9968c4c7f2ea8d1691c2b944b729602727b0e4 , size : 66M , date : 2017-11-15    
curl-7.54.0-4.ph1.x86_64.rpm , sha256 : 5a2172116c5cd8b8136a8e0d406e5c1144e09e0ad9afaa1781d9ed962a21076d , size : 962K , date : 2017-11-15     
curl-debuginfo-7.54.0-4.ph1.x86_64.rpm , sha256 : 9711af99c282ba8d6977eb4659ec3578dd054bbd4208262017405520ff52dd15 , size : 32K , date : 2017-11-15   
mariadb-10.2.10-1.ph1.x86_64.rpm , sha256 : 5edce58fc2a69acdb17b64eb5e677059052508f88cfab531a77e7e5a864fabcb , size : 35M , date : 2017-11-15    
mariadb-debuginfo-10.2.10-1.ph1.x86_64.rpm , sha256 : bf604b4b1b21ceb098a738b8f9132cb9b3588eb45eeb64cb60efdc4291ba8d3b , size : 5.1M , date : 2017-11-15     
mariadb-devel-10.2.10-1.ph1.x86_64.rpm , sha256 : 7bdfe6f9e5211e5026b3128089a34deaec78904fb73564fa2fbbc8befea4353a , size : 1.1M , date : 2017-11-15     
mariadb-errmsg-10.2.10-1.ph1.x86_64.rpm , sha256 : 6bd4de3eb1a0fb1cbd9437e43c986d3173be3204d3cf287f61f18e04d543b0a2 , size : 720K , date : 2017-11-15    
mariadb-server-10.2.10-1.ph1.x86_64.rpm , sha256 : bb7a186a45f48229c97603fb62ca3ea15528a1be199807259cc125c87998f5e5 , size : 40M , date : 2017-11-15     
mariadb-server-galera-10.2.10-1.ph1.x86_64.rpm , sha256 : a6785762723f0d3adbaabc0eda471495949e67f2da87cce810bddea4424b7d11 , size : 11K , date : 2017-11-15       
bash-4.3.48-2.ph1.x86_64.rpm , sha256 : 6d04ce7e34c5fcda0f24bb2f96126c7f8220d4577d8fbc6b9add4a7387d9fd02 , size : 886K , date : 2017-11-15    
bash-debuginfo-4.3.48-2.ph1.x86_64.rpm , sha256 : bf58f4392638e635eb990b8c67d7e441082007a0396bb1c45a7156e524cb68d5 , size : 1.4M , date : 2017-11-15     
bash-lang-4.3.48-2.ph1.x86_64.rpm , sha256 : 8b1fbc37c9c0b4ea405efb21c329a2c593c02f0f32933ba64a1dfb38fce607fa , size : 1.2M , date : 2017-11-15      

