



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2022-4.0-0195
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2022-06-08
  
Affected Release: 4.0

## Details
  
Updates of ['containerd', 'linux-aws', 'linux-rt', 'linux-esx', 'ImageMagick', 'linux', 'linux-secure'] packages of 
Photon OS have been released.
## Affected Packages

### Important
  
linux-aws - ['[CVE-2022-1966](https://nvd.nist.gov/vuln/detail/CVE-2022-1966)', 
'[CVE-2022-32250](https://nvd.nist.gov/vuln/detail/CVE-2022-32250)', 
'[CVE-2022-1972](https://nvd.nist.gov/vuln/detail/CVE-2022-1972)']
  
linux-rt - ['[CVE-2022-1966](https://nvd.nist.gov/vuln/detail/CVE-2022-1966)', 
'[CVE-2022-32250](https://nvd.nist.gov/vuln/detail/CVE-2022-32250)', 
'[CVE-2022-1972](https://nvd.nist.gov/vuln/detail/CVE-2022-1972)']
  
linux-esx - ['[CVE-2022-1966](https://nvd.nist.gov/vuln/detail/CVE-2022-1966)', 
'[CVE-2022-32250](https://nvd.nist.gov/vuln/detail/CVE-2022-32250)', 
'[CVE-2022-1972](https://nvd.nist.gov/vuln/detail/CVE-2022-1972)']
  
ImageMagick - ['[CVE-2022-1114](https://nvd.nist.gov/vuln/detail/CVE-2022-1114)']
  
linux - ['[CVE-2022-1966](https://nvd.nist.gov/vuln/detail/CVE-2022-1966)', 
'[CVE-2022-32250](https://nvd.nist.gov/vuln/detail/CVE-2022-32250)', 
'[CVE-2022-1972](https://nvd.nist.gov/vuln/detail/CVE-2022-1972)']
  
linux-secure - ['[CVE-2022-1966](https://nvd.nist.gov/vuln/detail/CVE-2022-1966)', 
'[CVE-2022-32250](https://nvd.nist.gov/vuln/detail/CVE-2022-32250)', 
'[CVE-2022-1972](https://nvd.nist.gov/vuln/detail/CVE-2022-1972)']

### Moderate
  
containerd - ['[CVE-2022-31030](https://nvd.nist.gov/vuln/detail/CVE-2022-31030)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux-aws', 'linux-rt', 'linux-esx', 'linux', 'linux-secure'] after updating, a reboot is required 
for taking effect.
## Updated Packages Information
  
containerd-1.4.13-1.ph4.x86_64.rpm | size : 19M , sha256 : 
0c3cfeac4be36fc296a90a0f75a7d47bc199ea6314f345696d379c11a9886425 , build time : Tue, 07 Jun 2022 11:54:58 UTC
  
containerd-doc-1.4.13-1.ph4.x86_64.rpm | size : 20K , sha256 : 
1b173929ab4af6bb8ac8195e83945c48f630bfee034c31c43f2ba3df53b4c422 , build time : Tue, 07 Jun 2022 11:54:58 UTC
  
containerd-extras-1.4.13-1.ph4.x86_64.rpm | size : 8.4M , sha256 : 
cb1201762836b8241c07308eebee1447bafdd2d238281c4834c108ec0cfd014d , build time : Tue, 07 Jun 2022 11:54:58 UTC
  
linux-aws-5.10.109-4.ph4.x86_64.rpm | size : 23M , sha256 : 
4ec7e295a9e26346d20eb59efc74ffbe0573b5b1e81a3307a88b20db85a5c19d , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
89142eba381661b74e0bf47e5b0c937ee7181ae6f3926bfc5bd9bcfca509b97a , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
eaadb6b6675f1b1b090382d5ddc72ae09a121d9c54b40c4dcf650251b17a0f7f , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-drivers-gpu-5.10.109-4.ph4.x86_64.rpm | size : 2.2M , sha256 : 
cc92346306c11e4a38e912a16791d1fbfafa3eadc5581bebf5f81babde2c1214 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-oprofile-5.10.109-4.ph4.x86_64.rpm | size : 40K , sha256 : 
1547fcf44242182344370e8ae4846d4228e5c5f3e3c9cba774cef8701709b302 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-sound-5.10.109-4.ph4.x86_64.rpm | size : 256K , sha256 : 
15f6805eccc6281aefa6caebc18d320b88a410c5feae4615049b1d47446b64ba , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-5.10.109-4.ph4.x86_64.rpm | size : 23M , sha256 : 
4ec7e295a9e26346d20eb59efc74ffbe0573b5b1e81a3307a88b20db85a5c19d , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
89142eba381661b74e0bf47e5b0c937ee7181ae6f3926bfc5bd9bcfca509b97a , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
eaadb6b6675f1b1b090382d5ddc72ae09a121d9c54b40c4dcf650251b17a0f7f , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-drivers-gpu-5.10.109-4.ph4.x86_64.rpm | size : 2.2M , sha256 : 
cc92346306c11e4a38e912a16791d1fbfafa3eadc5581bebf5f81babde2c1214 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-oprofile-5.10.109-4.ph4.x86_64.rpm | size : 40K , sha256 : 
1547fcf44242182344370e8ae4846d4228e5c5f3e3c9cba774cef8701709b302 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-sound-5.10.109-4.ph4.x86_64.rpm | size : 256K , sha256 : 
15f6805eccc6281aefa6caebc18d320b88a410c5feae4615049b1d47446b64ba , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-5.10.109-4.ph4.x86_64.rpm | size : 23M , sha256 : 
4ec7e295a9e26346d20eb59efc74ffbe0573b5b1e81a3307a88b20db85a5c19d , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
89142eba381661b74e0bf47e5b0c937ee7181ae6f3926bfc5bd9bcfca509b97a , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
eaadb6b6675f1b1b090382d5ddc72ae09a121d9c54b40c4dcf650251b17a0f7f , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-drivers-gpu-5.10.109-4.ph4.x86_64.rpm | size : 2.2M , sha256 : 
cc92346306c11e4a38e912a16791d1fbfafa3eadc5581bebf5f81babde2c1214 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-oprofile-5.10.109-4.ph4.x86_64.rpm | size : 40K , sha256 : 
1547fcf44242182344370e8ae4846d4228e5c5f3e3c9cba774cef8701709b302 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-sound-5.10.109-4.ph4.x86_64.rpm | size : 256K , sha256 : 
15f6805eccc6281aefa6caebc18d320b88a410c5feae4615049b1d47446b64ba , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-rt-5.10.109-4.ph4.x86_64.rpm | size : 28M , sha256 : 
cc0350c86319f08f6f958195e067e7ff4414a2a4278f6474e6adab53f9c3eb26 , build time : Tue, 07 Jun 2022 13:43:26 UTC
  
linux-rt-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
fa364111535ce4e003c3681fb291f7ab582760d39e82c5b817141776d7810362 , build time : Tue, 07 Jun 2022 11:53:02 UTC
  
linux-rt-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
a29c7804fae93c07114900b46ee1642b1740959c09efbf828624f90701625b13 , build time : Tue, 07 Jun 2022 11:53:02 UTC
  
linux-rt-5.10.109-4.ph4.x86_64.rpm | size : 28M , sha256 : 
cc0350c86319f08f6f958195e067e7ff4414a2a4278f6474e6adab53f9c3eb26 , build time : Tue, 07 Jun 2022 13:43:26 UTC
  
linux-rt-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
fa364111535ce4e003c3681fb291f7ab582760d39e82c5b817141776d7810362 , build time : Tue, 07 Jun 2022 11:53:02 UTC
  
linux-rt-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
a29c7804fae93c07114900b46ee1642b1740959c09efbf828624f90701625b13 , build time : Tue, 07 Jun 2022 11:53:02 UTC
  
linux-rt-5.10.109-4.ph4.x86_64.rpm | size : 28M , sha256 : 
cc0350c86319f08f6f958195e067e7ff4414a2a4278f6474e6adab53f9c3eb26 , build time : Tue, 07 Jun 2022 13:43:26 UTC
  
linux-rt-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
fa364111535ce4e003c3681fb291f7ab582760d39e82c5b817141776d7810362 , build time : Tue, 07 Jun 2022 11:53:02 UTC
  
linux-rt-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
a29c7804fae93c07114900b46ee1642b1740959c09efbf828624f90701625b13 , build time : Tue, 07 Jun 2022 11:53:02 UTC
  
linux-esx-5.10.109-4.ph4.x86_64.rpm | size : 13M , sha256 : 
da105ee44cd955b8799c57a60ef4fd22cfcdb24a2bb20e96d2394b1c23c32471 , build time : Tue, 07 Jun 2022 13:45:46 UTC
  
linux-esx-devel-5.10.109-4.ph4.x86_64.rpm | size : 11M , sha256 : 
4e0adc4773b9a24eeba0b4ed5578a9aa666d6f74003d3be87c32a096c9d18365 , build time : Tue, 07 Jun 2022 11:52:39 UTC
  
linux-esx-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
bcaeb71aedd6540747b8d32dbda66d5378e6721017a4ff54065abdc9d94ce4b5 , build time : Tue, 07 Jun 2022 11:52:39 UTC
  
linux-esx-5.10.109-4.ph4.x86_64.rpm | size : 13M , sha256 : 
da105ee44cd955b8799c57a60ef4fd22cfcdb24a2bb20e96d2394b1c23c32471 , build time : Tue, 07 Jun 2022 13:45:46 UTC
  
linux-esx-devel-5.10.109-4.ph4.x86_64.rpm | size : 11M , sha256 : 
4e0adc4773b9a24eeba0b4ed5578a9aa666d6f74003d3be87c32a096c9d18365 , build time : Tue, 07 Jun 2022 11:52:39 UTC
  
linux-esx-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
bcaeb71aedd6540747b8d32dbda66d5378e6721017a4ff54065abdc9d94ce4b5 , build time : Tue, 07 Jun 2022 11:52:39 UTC
  
linux-esx-5.10.109-4.ph4.x86_64.rpm | size : 13M , sha256 : 
da105ee44cd955b8799c57a60ef4fd22cfcdb24a2bb20e96d2394b1c23c32471 , build time : Tue, 07 Jun 2022 13:45:46 UTC
  
linux-esx-devel-5.10.109-4.ph4.x86_64.rpm | size : 11M , sha256 : 
4e0adc4773b9a24eeba0b4ed5578a9aa666d6f74003d3be87c32a096c9d18365 , build time : Tue, 07 Jun 2022 11:52:39 UTC
  
linux-esx-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
bcaeb71aedd6540747b8d32dbda66d5378e6721017a4ff54065abdc9d94ce4b5 , build time : Tue, 07 Jun 2022 11:52:39 UTC
  
ImageMagick-7.1.0.19-2.ph4.x86_64.rpm | size : 96K , sha256 : 
ccbbf91ddb26d54e4f1cb70ca3d33913baaacb0c20bcf583104dbe019a8be276 , build time : Tue, 07 Jun 2022 11:52:31 UTC
  
ImageMagick-c++-7.1.0.19-2.ph4.x86_64.rpm | size : 208K , sha256 : 
604465b2dac9d1df6263d01b1a3f57f54a5f9bb0e839b1c2e856cdf6fd23a000 , build time : Tue, 07 Jun 2022 11:52:31 UTC
  
ImageMagick-c++-devel-7.1.0.19-2.ph4.x86_64.rpm | size : 92K , sha256 : 
fdf267112adc5b7756b88e0b209d688f1562514a51adc50b160a5628d968771f , build time : Tue, 07 Jun 2022 11:52:31 UTC
  
ImageMagick-devel-7.1.0.19-2.ph4.x86_64.rpm | size : 88K , sha256 : 
cee374450d496be459554ab3dd7728d128fe54a83b86a39ba62757e491551e77 , build time : Tue, 07 Jun 2022 11:52:31 UTC
  
ImageMagick-doc-7.1.0.19-2.ph4.x86_64.rpm | size : 5.6M , sha256 : 
9dde0e0d9e4cc8e910a3e26625824af3b613963d7e6cd2dfdef7515426c767af , build time : Tue, 07 Jun 2022 11:52:31 UTC
  
ImageMagick-libs-7.1.0.19-2.ph4.x86_64.rpm | size : 1.7M , sha256 : 
7ca8c71aead38e06ce19e3a70455fdfd9087d4c11a480178e4de8bfbb2f84a40 , build time : Tue, 07 Jun 2022 11:52:31 UTC
  
linux-5.10.109-4.ph4.x86_64.rpm | size : 29M , sha256 : 170253d0ec985c17276bb9b8ba8bf846ee73cbe5a1ca505f7b54b22cb2ee955b
 , build time : Tue, 07 Jun 2022 13:42:42 UTC
  
linux-aws-5.10.109-4.ph4.x86_64.rpm | size : 23M , sha256 : 
4ec7e295a9e26346d20eb59efc74ffbe0573b5b1e81a3307a88b20db85a5c19d , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
89142eba381661b74e0bf47e5b0c937ee7181ae6f3926bfc5bd9bcfca509b97a , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
eaadb6b6675f1b1b090382d5ddc72ae09a121d9c54b40c4dcf650251b17a0f7f , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-drivers-gpu-5.10.109-4.ph4.x86_64.rpm | size : 2.2M , sha256 : 
cc92346306c11e4a38e912a16791d1fbfafa3eadc5581bebf5f81babde2c1214 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-oprofile-5.10.109-4.ph4.x86_64.rpm | size : 40K , sha256 : 
1547fcf44242182344370e8ae4846d4228e5c5f3e3c9cba774cef8701709b302 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-sound-5.10.109-4.ph4.x86_64.rpm | size : 256K , sha256 : 
15f6805eccc6281aefa6caebc18d320b88a410c5feae4615049b1d47446b64ba , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
a424278bcf1ee969adbb82157f0957e2e1137140fcb1bfe4d10acee54b9e04cd , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.9M , sha256 : 
299016c13bac34b5e18978d533f1fee9517904d840ac71fd4310b4e90f18e2b8 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-drivers-gpu-5.10.109-4.ph4.x86_64.rpm | size : 3.5M , sha256 : 
66b117600a1fd84e5a8e1df1c1c1e39dd00b2d3684c93f541bc61ae81102ef9f , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-drivers-intel-sgx-5.10.109-4.ph4.x86_64.rpm | size : 56K , sha256 : 
659cb3a4c82de6d7e41d434a16804b05dcbf1736e824a876a115b1948032b8fb , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-drivers-sound-5.10.109-4.ph4.x86_64.rpm | size : 616K , sha256 : 
7fedee36a513b8ff2a2e3808fa78d298911465c8628b5494c8ed322199e08dee , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-esx-5.10.109-4.ph4.x86_64.rpm | size : 13M , sha256 : 
da105ee44cd955b8799c57a60ef4fd22cfcdb24a2bb20e96d2394b1c23c32471 , build time : Tue, 07 Jun 2022 13:45:46 UTC
  
linux-esx-devel-5.10.109-4.ph4.x86_64.rpm | size : 11M , sha256 : 
4e0adc4773b9a24eeba0b4ed5578a9aa666d6f74003d3be87c32a096c9d18365 , build time : Tue, 07 Jun 2022 11:52:39 UTC
  
linux-esx-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
bcaeb71aedd6540747b8d32dbda66d5378e6721017a4ff54065abdc9d94ce4b5 , build time : Tue, 07 Jun 2022 11:52:39 UTC
  
linux-oprofile-5.10.109-4.ph4.x86_64.rpm | size : 60K , sha256 : 
144c31d4631cff6ed3e459090b22014d38c59deef24e9d8a338f6d7f0c577da0 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-python3-perf-5.10.109-4.ph4.x86_64.rpm | size : 172K , sha256 : 
c8eea50e0898e1815a3f3b5c086ab52b2e2ed44f999eedfea8d777aebd79e547 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-rt-5.10.109-4.ph4.x86_64.rpm | size : 28M , sha256 : 
cc0350c86319f08f6f958195e067e7ff4414a2a4278f6474e6adab53f9c3eb26 , build time : Tue, 07 Jun 2022 13:43:26 UTC
  
linux-rt-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
fa364111535ce4e003c3681fb291f7ab582760d39e82c5b817141776d7810362 , build time : Tue, 07 Jun 2022 11:53:02 UTC
  
linux-rt-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
a29c7804fae93c07114900b46ee1642b1740959c09efbf828624f90701625b13 , build time : Tue, 07 Jun 2022 11:53:02 UTC
  
linux-secure-5.10.109-4.ph4.x86_64.rpm | size : 26M , sha256 : 
af2b4a6adf3654c6e06e21daf4cc827b8eb2b867ae45f92ba2e9d7731451ebde , build time : Tue, 07 Jun 2022 13:45:09 UTC
  
linux-secure-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
7a4aa32c2915a5867c569163cabc60f417e98a13669c4e98d175e967be5cb941 , build time : Tue, 07 Jun 2022 11:52:43 UTC
  
linux-secure-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
50439ee4cdb25ff40728fb201791958a87b7726842dc24296a76e06d54cd3619 , build time : Tue, 07 Jun 2022 11:52:43 UTC
  
linux-tools-5.10.109-4.ph4.x86_64.rpm | size : 1.7M , sha256 : 
87ac349faf3201568850d303e71791ba20884cf012e9278cf31d9e93dc894c47 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-5.10.109-4.ph4.x86_64.rpm | size : 29M , sha256 : 170253d0ec985c17276bb9b8ba8bf846ee73cbe5a1ca505f7b54b22cb2ee955b
 , build time : Tue, 07 Jun 2022 13:42:42 UTC
  
linux-aws-5.10.109-4.ph4.x86_64.rpm | size : 23M , sha256 : 
4ec7e295a9e26346d20eb59efc74ffbe0573b5b1e81a3307a88b20db85a5c19d , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
89142eba381661b74e0bf47e5b0c937ee7181ae6f3926bfc5bd9bcfca509b97a , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
eaadb6b6675f1b1b090382d5ddc72ae09a121d9c54b40c4dcf650251b17a0f7f , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-drivers-gpu-5.10.109-4.ph4.x86_64.rpm | size : 2.2M , sha256 : 
cc92346306c11e4a38e912a16791d1fbfafa3eadc5581bebf5f81babde2c1214 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-oprofile-5.10.109-4.ph4.x86_64.rpm | size : 40K , sha256 : 
1547fcf44242182344370e8ae4846d4228e5c5f3e3c9cba774cef8701709b302 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-sound-5.10.109-4.ph4.x86_64.rpm | size : 256K , sha256 : 
15f6805eccc6281aefa6caebc18d320b88a410c5feae4615049b1d47446b64ba , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
a424278bcf1ee969adbb82157f0957e2e1137140fcb1bfe4d10acee54b9e04cd , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.9M , sha256 : 
299016c13bac34b5e18978d533f1fee9517904d840ac71fd4310b4e90f18e2b8 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-drivers-gpu-5.10.109-4.ph4.x86_64.rpm | size : 3.5M , sha256 : 
66b117600a1fd84e5a8e1df1c1c1e39dd00b2d3684c93f541bc61ae81102ef9f , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-drivers-intel-sgx-5.10.109-4.ph4.x86_64.rpm | size : 56K , sha256 : 
659cb3a4c82de6d7e41d434a16804b05dcbf1736e824a876a115b1948032b8fb , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-drivers-sound-5.10.109-4.ph4.x86_64.rpm | size : 616K , sha256 : 
7fedee36a513b8ff2a2e3808fa78d298911465c8628b5494c8ed322199e08dee , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-esx-5.10.109-4.ph4.x86_64.rpm | size : 13M , sha256 : 
da105ee44cd955b8799c57a60ef4fd22cfcdb24a2bb20e96d2394b1c23c32471 , build time : Tue, 07 Jun 2022 13:45:46 UTC
  
linux-esx-devel-5.10.109-4.ph4.x86_64.rpm | size : 11M , sha256 : 
4e0adc4773b9a24eeba0b4ed5578a9aa666d6f74003d3be87c32a096c9d18365 , build time : Tue, 07 Jun 2022 11:52:39 UTC
  
linux-esx-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
bcaeb71aedd6540747b8d32dbda66d5378e6721017a4ff54065abdc9d94ce4b5 , build time : Tue, 07 Jun 2022 11:52:39 UTC
  
linux-oprofile-5.10.109-4.ph4.x86_64.rpm | size : 60K , sha256 : 
144c31d4631cff6ed3e459090b22014d38c59deef24e9d8a338f6d7f0c577da0 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-python3-perf-5.10.109-4.ph4.x86_64.rpm | size : 172K , sha256 : 
c8eea50e0898e1815a3f3b5c086ab52b2e2ed44f999eedfea8d777aebd79e547 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-rt-5.10.109-4.ph4.x86_64.rpm | size : 28M , sha256 : 
cc0350c86319f08f6f958195e067e7ff4414a2a4278f6474e6adab53f9c3eb26 , build time : Tue, 07 Jun 2022 13:43:26 UTC
  
linux-rt-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
fa364111535ce4e003c3681fb291f7ab582760d39e82c5b817141776d7810362 , build time : Tue, 07 Jun 2022 11:53:02 UTC
  
linux-rt-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
a29c7804fae93c07114900b46ee1642b1740959c09efbf828624f90701625b13 , build time : Tue, 07 Jun 2022 11:53:02 UTC
  
linux-secure-5.10.109-4.ph4.x86_64.rpm | size : 26M , sha256 : 
af2b4a6adf3654c6e06e21daf4cc827b8eb2b867ae45f92ba2e9d7731451ebde , build time : Tue, 07 Jun 2022 13:45:09 UTC
  
linux-secure-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
7a4aa32c2915a5867c569163cabc60f417e98a13669c4e98d175e967be5cb941 , build time : Tue, 07 Jun 2022 11:52:43 UTC
  
linux-secure-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
50439ee4cdb25ff40728fb201791958a87b7726842dc24296a76e06d54cd3619 , build time : Tue, 07 Jun 2022 11:52:43 UTC
  
linux-tools-5.10.109-4.ph4.x86_64.rpm | size : 1.7M , sha256 : 
87ac349faf3201568850d303e71791ba20884cf012e9278cf31d9e93dc894c47 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-5.10.109-4.ph4.x86_64.rpm | size : 29M , sha256 : 170253d0ec985c17276bb9b8ba8bf846ee73cbe5a1ca505f7b54b22cb2ee955b
 , build time : Tue, 07 Jun 2022 13:42:42 UTC
  
linux-aws-5.10.109-4.ph4.x86_64.rpm | size : 23M , sha256 : 
4ec7e295a9e26346d20eb59efc74ffbe0573b5b1e81a3307a88b20db85a5c19d , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
89142eba381661b74e0bf47e5b0c937ee7181ae6f3926bfc5bd9bcfca509b97a , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
eaadb6b6675f1b1b090382d5ddc72ae09a121d9c54b40c4dcf650251b17a0f7f , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-drivers-gpu-5.10.109-4.ph4.x86_64.rpm | size : 2.2M , sha256 : 
cc92346306c11e4a38e912a16791d1fbfafa3eadc5581bebf5f81babde2c1214 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-oprofile-5.10.109-4.ph4.x86_64.rpm | size : 40K , sha256 : 
1547fcf44242182344370e8ae4846d4228e5c5f3e3c9cba774cef8701709b302 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-aws-sound-5.10.109-4.ph4.x86_64.rpm | size : 256K , sha256 : 
15f6805eccc6281aefa6caebc18d320b88a410c5feae4615049b1d47446b64ba , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
a424278bcf1ee969adbb82157f0957e2e1137140fcb1bfe4d10acee54b9e04cd , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.9M , sha256 : 
299016c13bac34b5e18978d533f1fee9517904d840ac71fd4310b4e90f18e2b8 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-drivers-gpu-5.10.109-4.ph4.x86_64.rpm | size : 3.5M , sha256 : 
66b117600a1fd84e5a8e1df1c1c1e39dd00b2d3684c93f541bc61ae81102ef9f , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-drivers-intel-sgx-5.10.109-4.ph4.x86_64.rpm | size : 56K , sha256 : 
659cb3a4c82de6d7e41d434a16804b05dcbf1736e824a876a115b1948032b8fb , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-drivers-sound-5.10.109-4.ph4.x86_64.rpm | size : 616K , sha256 : 
7fedee36a513b8ff2a2e3808fa78d298911465c8628b5494c8ed322199e08dee , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-esx-5.10.109-4.ph4.x86_64.rpm | size : 13M , sha256 : 
da105ee44cd955b8799c57a60ef4fd22cfcdb24a2bb20e96d2394b1c23c32471 , build time : Tue, 07 Jun 2022 13:45:46 UTC
  
linux-esx-devel-5.10.109-4.ph4.x86_64.rpm | size : 11M , sha256 : 
4e0adc4773b9a24eeba0b4ed5578a9aa666d6f74003d3be87c32a096c9d18365 , build time : Tue, 07 Jun 2022 11:52:39 UTC
  
linux-esx-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
bcaeb71aedd6540747b8d32dbda66d5378e6721017a4ff54065abdc9d94ce4b5 , build time : Tue, 07 Jun 2022 11:52:39 UTC
  
linux-oprofile-5.10.109-4.ph4.x86_64.rpm | size : 60K , sha256 : 
144c31d4631cff6ed3e459090b22014d38c59deef24e9d8a338f6d7f0c577da0 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-python3-perf-5.10.109-4.ph4.x86_64.rpm | size : 172K , sha256 : 
c8eea50e0898e1815a3f3b5c086ab52b2e2ed44f999eedfea8d777aebd79e547 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-rt-5.10.109-4.ph4.x86_64.rpm | size : 28M , sha256 : 
cc0350c86319f08f6f958195e067e7ff4414a2a4278f6474e6adab53f9c3eb26 , build time : Tue, 07 Jun 2022 13:43:26 UTC
  
linux-rt-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
fa364111535ce4e003c3681fb291f7ab582760d39e82c5b817141776d7810362 , build time : Tue, 07 Jun 2022 11:53:02 UTC
  
linux-rt-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
a29c7804fae93c07114900b46ee1642b1740959c09efbf828624f90701625b13 , build time : Tue, 07 Jun 2022 11:53:02 UTC
  
linux-secure-5.10.109-4.ph4.x86_64.rpm | size : 26M , sha256 : 
af2b4a6adf3654c6e06e21daf4cc827b8eb2b867ae45f92ba2e9d7731451ebde , build time : Tue, 07 Jun 2022 13:45:09 UTC
  
linux-secure-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
7a4aa32c2915a5867c569163cabc60f417e98a13669c4e98d175e967be5cb941 , build time : Tue, 07 Jun 2022 11:52:43 UTC
  
linux-secure-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
50439ee4cdb25ff40728fb201791958a87b7726842dc24296a76e06d54cd3619 , build time : Tue, 07 Jun 2022 11:52:43 UTC
  
linux-tools-5.10.109-4.ph4.x86_64.rpm | size : 1.7M , sha256 : 
87ac349faf3201568850d303e71791ba20884cf012e9278cf31d9e93dc894c47 , build time : Tue, 07 Jun 2022 11:52:53 UTC
  
linux-secure-5.10.109-4.ph4.x86_64.rpm | size : 26M , sha256 : 
af2b4a6adf3654c6e06e21daf4cc827b8eb2b867ae45f92ba2e9d7731451ebde , build time : Tue, 07 Jun 2022 13:45:09 UTC
  
linux-secure-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
7a4aa32c2915a5867c569163cabc60f417e98a13669c4e98d175e967be5cb941 , build time : Tue, 07 Jun 2022 11:52:43 UTC
  
linux-secure-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
50439ee4cdb25ff40728fb201791958a87b7726842dc24296a76e06d54cd3619 , build time : Tue, 07 Jun 2022 11:52:43 UTC
  
linux-secure-5.10.109-4.ph4.x86_64.rpm | size : 26M , sha256 : 
af2b4a6adf3654c6e06e21daf4cc827b8eb2b867ae45f92ba2e9d7731451ebde , build time : Tue, 07 Jun 2022 13:45:09 UTC
  
linux-secure-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
7a4aa32c2915a5867c569163cabc60f417e98a13669c4e98d175e967be5cb941 , build time : Tue, 07 Jun 2022 11:52:43 UTC
  
linux-secure-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
50439ee4cdb25ff40728fb201791958a87b7726842dc24296a76e06d54cd3619 , build time : Tue, 07 Jun 2022 11:52:43 UTC
  
linux-secure-5.10.109-4.ph4.x86_64.rpm | size : 26M , sha256 : 
af2b4a6adf3654c6e06e21daf4cc827b8eb2b867ae45f92ba2e9d7731451ebde , build time : Tue, 07 Jun 2022 13:45:09 UTC
  
linux-secure-devel-5.10.109-4.ph4.x86_64.rpm | size : 12M , sha256 : 
7a4aa32c2915a5867c569163cabc60f417e98a13669c4e98d175e967be5cb941 , build time : Tue, 07 Jun 2022 11:52:43 UTC
  
linux-secure-docs-5.10.109-4.ph4.x86_64.rpm | size : 7.8M , sha256 : 
50439ee4cdb25ff40728fb201791958a87b7726842dc24296a76e06d54cd3619 , build time : Tue, 07 Jun 2022 11:52:43 UTC
