# [Important] Photon OS Security Update   
## Summary   
Advisory ID : PHSA-2020-3.0-0118    
Type : Security   
Severity : {'Moderate', 'Important'}    
Issued on : 2020-07-25   
Affected Versions : Photon OS 3.0    
   
## Details   
An update of {'python2', 'mysql', 'python3'} packages of Photon OS has been released.   
   
## Affected Packages:    
### Important    
python2 - ['[CVE-2019-20907](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20907)']    
mysql - ['[CVE-2020-14663](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14663)', '[CVE-2020-14697](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14697)']    
python3 - ['[CVE-2019-20907](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2019-20907)']    
### Moderate    
mysql - ['[CVE-2020-14559](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14559)', '[CVE-2020-14539](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14539)', '[CVE-2020-14702](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14702)', '[CVE-2020-14631](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14631)', '[CVE-2020-14623](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14623)', '[CVE-2020-14575](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14575)', '[CVE-2020-14654](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14654)', '[CVE-2020-14550](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14550)', '[CVE-2020-14586](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14586)', '[CVE-2020-14540](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14540)', '[CVE-2020-14568](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14568)', '[CVE-2020-14624](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14624)', '[CVE-2020-14620](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14620)', '[CVE-2020-14597](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14597)', '[CVE-2020-14576](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14576)', '[CVE-2020-14619](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14619)', '[CVE-2020-14680](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14680)', '[CVE-2020-14643](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14643)', '[CVE-2020-14656](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14656)', '[CVE-2020-14614](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14614)', '[CVE-2020-14651](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14651)', '[CVE-2020-14591](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14591)', '[CVE-2020-14632](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14632)', '[CVE-2020-14553](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14553)', '[CVE-2020-14547](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14547)', '[CVE-2020-14641](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2020-14641)']   
   
## Solution     
Update the affected packages (tdnf update _package_)     
## Updated Packages Information    
python2-tools-2.7.17-5.ph3.x86_64.rpm , sha256 : ffd61810238edb1986d693ce264499714fa492e99d2ebbb0809ebb7e56addea4 , size : 11K , build_date : Thu, 23 Jul 2020 21:58:45 UTC    
python2-test-2.7.17-5.ph3.x86_64.rpm , sha256 : 3dbecee87bb33ab14e23f5006dc705634375206b83fa83f510a3669c950e28e6 , size : 2.7M , build_date : Thu, 23 Jul 2020 21:58:45 UTC    
python2-devel-2.7.17-5.ph3.x86_64.rpm , sha256 : 4ccd3d2f6fea8160ae8dcc378ba93dd477253aa364c755d60bdc2d860d1c9659 , size : 1.1M , build_date : Thu, 23 Jul 2020 21:58:45 UTC    
python2-libs-2.7.17-5.ph3.x86_64.rpm , sha256 : f85dd8184bbba9046548eeba384e810bd512d83da969c44dd02b7611a8011e42 , size : 5.7M , build_date : Thu, 23 Jul 2020 21:58:45 UTC    
python2-2.7.17-5.ph3.x86_64.rpm , sha256 : 84cd35cf7e5263d24354b6291f3cab906e7d376b6f30d7e757d8409dd8cc62ea , size : 763K , build_date : Thu, 23 Jul 2020 21:58:45 UTC    
mysql-8.0.21-1.ph3.x86_64.rpm , sha256 : 871da836508abfff8275fca362c7568a21e18b431334c36665922ea749477236 , size : 65M , build_date : Thu, 23 Jul 2020 22:54:09 UTC    
mysql-devel-8.0.21-1.ph3.x86_64.rpm , sha256 : d99d98f7444b726941a630923bccde68c4c91f9372368f84ee18b6aad3d78249 , size : 2.6M , build_date : Thu, 23 Jul 2020 22:54:09 UTC    
python3-pip-3.7.5-5.ph3.noarch.rpm , sha256 : 319d23a0f0e9e4e56b65bf57db95addbb3cc49ef34df4870a34d5d26b02317a9 , size : 1.3M , build_date : Thu, 23 Jul 2020 22:02:23 UTC    
python3-setuptools-3.7.5-5.ph3.noarch.rpm , sha256 : a323db8680041980b78eab1fafa202c83798a90c2e01c2eb72e9255e49f84242 , size : 556K , build_date : Thu, 23 Jul 2020 22:02:23 UTC    
python3-curses-3.7.5-5.ph3.x86_64.rpm , sha256 : 40306d98ddc81cb12f96234e87cfe8b6c4ae8b9ed9c925151d269c6c74d2144c , size : 56K , build_date : Thu, 23 Jul 2020 22:02:23 UTC    
python3-libs-3.7.5-5.ph3.x86_64.rpm , sha256 : fc8f3c711dd035cb624c555b145095f72a301835c66dc4fd00d892be5aba7649 , size : 7.8M , build_date : Thu, 23 Jul 2020 22:02:23 UTC    
python3-tools-3.7.5-5.ph3.x86_64.rpm , sha256 : 079779fc989c5862403a80564dd671e2c01412e6ec938e7b2cee0288aa74a127 , size : 172K , build_date : Thu, 23 Jul 2020 22:02:23 UTC    
linux-python3-perf-4.19.132-1.ph3.x86_64.rpm , sha256 : f2842657258ed702a11a576c96689372a7a28e8e24ff29f80c0433bac40d2631 , size : 157K , build_date : Thu, 23 Jul 2020 22:54:42 UTC    
python3-3.7.5-5.ph3.x86_64.rpm , sha256 : 5beb2bf8312a41d77d6ee4541a8e44f0f85f401ff8b39fad34a0f8946020760c , size : 1.2M , build_date : Thu, 23 Jul 2020 22:02:23 UTC    
python3-xml-3.7.5-5.ph3.x86_64.rpm , sha256 : 27ae0d14bac624cdf8133556344f40f645246ae6a1824128b956ac120be2c123 , size : 96K , build_date : Thu, 23 Jul 2020 22:02:23 UTC    
python3-test-3.7.5-5.ph3.x86_64.rpm , sha256 : 005dff072a91f5c71c213886986e1b0a3856b71e292ea7f9a0351016f7a26487 , size : 3.7M , build_date : Thu, 23 Jul 2020 22:02:23 UTC    
python3-devel-3.7.5-5.ph3.x86_64.rpm , sha256 : c499e8c5cb486f0c65cdb9ced9cd6f50312548a21988ec3167b91b67dd6695d3 , size : 186K , build_date : Thu, 23 Jul 2020 22:02:23 UTC    

