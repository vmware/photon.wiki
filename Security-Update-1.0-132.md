



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2018-0132
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2018-05-03
  
Affected Release: 1.0

## Details
  
Updates of ['rsync', 'linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
rsync - ['[CVE-2018-5764](https://nvd.nist.gov/vuln/detail/CVE-2018-5764)']
  
linux - ['[CVE-2018-1000026](https://nvd.nist.gov/vuln/detail/CVE-2018-1000026)', 
'[CVE-2018-8822](https://nvd.nist.gov/vuln/detail/CVE-2018-8822)', 
'[CVE-2018-8897](https://nvd.nist.gov/vuln/detail/CVE-2018-8897)', 
'[CVE-2018-1087](https://nvd.nist.gov/vuln/detail/CVE-2018-1087)', 
'[CVE-2018-8781](https://nvd.nist.gov/vuln/detail/CVE-2018-8781)']
  
linux-esx - ['[CVE-2018-1000026](https://nvd.nist.gov/vuln/detail/CVE-2018-1000026)', 
'[CVE-2018-8822](https://nvd.nist.gov/vuln/detail/CVE-2018-8822)', 
'[CVE-2018-8897](https://nvd.nist.gov/vuln/detail/CVE-2018-8897)', 
'[CVE-2018-1087](https://nvd.nist.gov/vuln/detail/CVE-2018-1087)', 
'[CVE-2018-8781](https://nvd.nist.gov/vuln/detail/CVE-2018-8781)']

### Moderate
  
linux - ['[CVE-2018-1130](https://nvd.nist.gov/vuln/detail/CVE-2018-1130)', 
'[CVE-2018-1094](https://nvd.nist.gov/vuln/detail/CVE-2018-1094)', 
'[CVE-2018-7757](https://nvd.nist.gov/vuln/detail/CVE-2018-7757)', 
'[CVE-2018-1092](https://nvd.nist.gov/vuln/detail/CVE-2018-1092)', 
'[CVE-2017-17975](https://nvd.nist.gov/vuln/detail/CVE-2017-17975)', 
'[CVE-2018-10940](https://nvd.nist.gov/vuln/detail/CVE-2018-10940)']
  
linux-esx - ['[CVE-2018-1130](https://nvd.nist.gov/vuln/detail/CVE-2018-1130)', 
'[CVE-2018-1094](https://nvd.nist.gov/vuln/detail/CVE-2018-1094)', 
'[CVE-2018-7757](https://nvd.nist.gov/vuln/detail/CVE-2018-7757)', 
'[CVE-2018-1092](https://nvd.nist.gov/vuln/detail/CVE-2018-1092)', 
'[CVE-2017-17975](https://nvd.nist.gov/vuln/detail/CVE-2017-17975)', 
'[CVE-2018-10940](https://nvd.nist.gov/vuln/detail/CVE-2018-10940)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
rsync-3.1.3-1.ph1.x86_64.rpm | size : 340K , sha256 : ce2176f2e15b439a448cf39329e5aefa21a2052cfbfa1731aca022d865640e87 ,
 build time : Thu, 03 May 2018 12:29:01 UTC
  
rsync-debuginfo-3.1.3-1.ph1.x86_64.rpm | size : 876K , sha256 : 
bd6bb8c780515f9510708a1de374dd10d6203194bed5311cd8eeaef7b32dd060 , build time : Thu, 03 May 2018 12:29:01 UTC
  
linux-esx-docs-4.4.130-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
4928fe944ae294125dd47cc9ce5930267ab408d3b1ff7fa6cc88fb251621d8ec , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-api-headers-4.4.130-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
f29526e0d4f7126ee7cb1be79a0397985b35acd6a88c91e89b9a20ac9a58b3fc , build time : Thu, 03 May 2018 12:27:35 UTC
  
linux-tools-4.4.130-1.ph1.x86_64.rpm | size : 824K , sha256 : 
fef4fbc1b8b0ca15ba9517a381e358ebce2d103469b4ab30210a4593201828e7 , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-esx-devel-4.4.130-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
130e99f5d9502a4262c45c27f05cf6ddd54034dc5a5c7b70eba038c7631433f3 , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-esx-4.4.130-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
c8868f36acb40fa3acbfe8e3e792d53418564235adc6fd4fbe920e1dcf16b4fa , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-drivers-gpu-4.4.130-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
fdf20dd1cf5a7c5966f799d6ee7ba41719d898496079d8e8d1c10b260ab3b688 , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-docs-4.4.130-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
49954dd15f5898b78242517ff1522f9b52d7d7eb4cc618914b591b05b098f88c , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-sound-4.4.130-1.ph1.x86_64.rpm | size : 256K , sha256 : 
1c49d413c8c909744c32f40e8228a2b34695f71773267ed098319a5d65a23fa6 , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-debuginfo-4.4.130-1.ph1.x86_64.rpm | size : 424M , sha256 : 
2cc25f90f33d576cfc659f9bf382e2ea3ab35f81aab024a0259e240eb33ea797 , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-esx-debuginfo-4.4.130-1.ph1.x86_64.rpm | size : 189M , sha256 : 
1d784e6eadb0439c162ce07ad562c71ace9c8e6611400f4de05d41ff02fc0a68 , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-4.4.130-1.ph1.x86_64.rpm | size : 19M , sha256 : b94106f024635696411d964b77634b7afcc1a395afe24e8b1b4eae22e32c50e7 
, build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-oprofile-4.4.130-1.ph1.x86_64.rpm | size : 44K , sha256 : 
860b18b4092a0bcfb8b4913de9174fbc650fbe0e693002a4ac4727a7675db3a4 , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-dev-4.4.130-1.ph1.x86_64.rpm | size : 10M , sha256 : 
5ef489b675678f7b98c0bb09bbd0ed99a2704cbfdd77b8486a9018deed4b14d4 , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-esx-docs-4.4.130-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
4928fe944ae294125dd47cc9ce5930267ab408d3b1ff7fa6cc88fb251621d8ec , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-api-headers-4.4.130-1.ph1.noarch.rpm | size : 1.1M , sha256 : 
f29526e0d4f7126ee7cb1be79a0397985b35acd6a88c91e89b9a20ac9a58b3fc , build time : Thu, 03 May 2018 12:27:35 UTC
  
linux-tools-4.4.130-1.ph1.x86_64.rpm | size : 824K , sha256 : 
fef4fbc1b8b0ca15ba9517a381e358ebce2d103469b4ab30210a4593201828e7 , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-esx-devel-4.4.130-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
130e99f5d9502a4262c45c27f05cf6ddd54034dc5a5c7b70eba038c7631433f3 , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-esx-4.4.130-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
c8868f36acb40fa3acbfe8e3e792d53418564235adc6fd4fbe920e1dcf16b4fa , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-drivers-gpu-4.4.130-1.ph1.x86_64.rpm | size : 1.5M , sha256 : 
fdf20dd1cf5a7c5966f799d6ee7ba41719d898496079d8e8d1c10b260ab3b688 , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-docs-4.4.130-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
49954dd15f5898b78242517ff1522f9b52d7d7eb4cc618914b591b05b098f88c , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-sound-4.4.130-1.ph1.x86_64.rpm | size : 256K , sha256 : 
1c49d413c8c909744c32f40e8228a2b34695f71773267ed098319a5d65a23fa6 , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-debuginfo-4.4.130-1.ph1.x86_64.rpm | size : 424M , sha256 : 
2cc25f90f33d576cfc659f9bf382e2ea3ab35f81aab024a0259e240eb33ea797 , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-esx-debuginfo-4.4.130-1.ph1.x86_64.rpm | size : 189M , sha256 : 
1d784e6eadb0439c162ce07ad562c71ace9c8e6611400f4de05d41ff02fc0a68 , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-4.4.130-1.ph1.x86_64.rpm | size : 19M , sha256 : b94106f024635696411d964b77634b7afcc1a395afe24e8b1b4eae22e32c50e7 
, build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-oprofile-4.4.130-1.ph1.x86_64.rpm | size : 44K , sha256 : 
860b18b4092a0bcfb8b4913de9174fbc650fbe0e693002a4ac4727a7675db3a4 , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-dev-4.4.130-1.ph1.x86_64.rpm | size : 10M , sha256 : 
5ef489b675678f7b98c0bb09bbd0ed99a2704cbfdd77b8486a9018deed4b14d4 , build time : Thu, 03 May 2018 12:59:50 UTC
  
linux-esx-debuginfo-4.4.130-1.ph1.x86_64.rpm | size : 189M , sha256 : 
1d784e6eadb0439c162ce07ad562c71ace9c8e6611400f4de05d41ff02fc0a68 , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-esx-docs-4.4.130-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
4928fe944ae294125dd47cc9ce5930267ab408d3b1ff7fa6cc88fb251621d8ec , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-esx-4.4.130-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
c8868f36acb40fa3acbfe8e3e792d53418564235adc6fd4fbe920e1dcf16b4fa , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-esx-devel-4.4.130-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
130e99f5d9502a4262c45c27f05cf6ddd54034dc5a5c7b70eba038c7631433f3 , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-esx-debuginfo-4.4.130-1.ph1.x86_64.rpm | size : 189M , sha256 : 
1d784e6eadb0439c162ce07ad562c71ace9c8e6611400f4de05d41ff02fc0a68 , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-esx-docs-4.4.130-1.ph1.x86_64.rpm | size : 6.6M , sha256 : 
4928fe944ae294125dd47cc9ce5930267ab408d3b1ff7fa6cc88fb251621d8ec , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-esx-4.4.130-1.ph1.x86_64.rpm | size : 7.5M , sha256 : 
c8868f36acb40fa3acbfe8e3e792d53418564235adc6fd4fbe920e1dcf16b4fa , build time : Thu, 03 May 2018 12:53:55 UTC
  
linux-esx-devel-4.4.130-1.ph1.x86_64.rpm | size : 9.8M , sha256 : 
130e99f5d9502a4262c45c27f05cf6ddd54034dc5a5c7b70eba038c7631433f3 , build time : Thu, 03 May 2018 12:53:55 UTC
