



# Important Photon OS Security Update

## Summary
  
Advisory Id     : PHSA-2025-5.0-91-0645
  
Type            : Security
  
Severity        : ['Important', 'Moderate']
  
Issue date      : 2025-10-16
  
Affected Release: 5.0-91

## Details
  
Updates of ['linux', 'linux-esx'] packages of Photon OS have been released.
## Affected Packages

### Important
  
linux - ['[CVE-2024-57795](https://nvd.nist.gov/vuln/detail/CVE-2024-57795)']
  
linux-esx - ['[CVE-2024-57795](https://nvd.nist.gov/vuln/detail/CVE-2024-57795)']

### Moderate
  
linux - ['[CVE-2025-38705](https://nvd.nist.gov/vuln/detail/CVE-2025-38705)', '[CVE-2025-39705](https://nvd.nist.gov/vuln/detail/CVE-2025-39705)']
  
linux-esx - ['[CVE-2025-38705](https://nvd.nist.gov/vuln/detail/CVE-2025-38705)', '[CVE-2025-39705](https://nvd.nist.gov/vuln/detail/CVE-2025-39705)']

## Solution
  
Update the affected packages (tdnf update package)
  
Note: For packages ['linux', 'linux-esx'] after updating, a reboot is required for taking effect.
## Updated Packages Information
  
linux-6.1.155-4.ph5.x86_64.rpm | size : 46M , sha256 : 19eb11f8b256303268f92f8d5780f33bf1c7ca63cb2123c5cee6534f0c7711cb , build time : Thu, 16 Oct 2025 12:41:33 UTC
  
linux-devel-6.1.155-4.ph5.x86_64.rpm | size : 13M , sha256 : 295449c5f123193f68710b45883792d335b466fea65aba9dcd37bf722be31527 , build time : Thu, 16 Oct 2025 12:41:33 UTC
  
linux-docs-6.1.155-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 647f2d10e69ebcdb728e936f9447e569637047e3bf886e5344cb657846edef91 , build time : Thu, 16 Oct 2025 12:41:33 UTC
  
linux-drivers-gpu-6.1.155-4.ph5.x86_64.rpm | size : 5.2M , sha256 : 0ee0f3afbdf094aaa2875270e12c5df87e71c532acad62ffe20c32884e5412f0 , build time : Thu, 16 Oct 2025 12:41:33 UTC
  
linux-drivers-intel-i40e-2.22.18-7.0601155004.ph5.x86_64.rpm | size : 268K , sha256 : 67d2bbee9b7b89ce32d8aba588767e412a3584a941c33766c91dba381c1de568 , build time : Thu, 16 Oct 2025 13:43:15 UTC
  
linux-drivers-intel-i40e-docs-2.22.18-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 8382cdeb3636fd6df2d07d69b1cef4dddf11aa0d2b42cb840a26fa558cde9b73 , build time : Thu, 16 Oct 2025 13:43:15 UTC
  
linux-drivers-intel-iavf-4.9.5-7.0601155004.ph5.x86_64.rpm | size : 108K , sha256 : f5f6ca526377143bf84b78a8f249c8e51ee3871d8c523d95bf23a81a4e11a87f , build time : Thu, 16 Oct 2025 13:43:15 UTC
  
linux-drivers-intel-iavf-docs-4.9.5-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 5dc5072395f6288b24e09f05ee43c4ab98dcfcacde4302382fae3756c8c5a7dc , build time : Thu, 16 Oct 2025 13:43:15 UTC
  
linux-drivers-intel-ice-1.13.7-7.0601155004.ph5.x86_64.rpm | size : 532K , sha256 : afb949526d8123a42e28d1823d48488b1a2ec5adad97f79f958eadddb4fc1720 , build time : Thu, 16 Oct 2025 13:43:15 UTC
  
linux-drivers-intel-ice-docs-1.13.7-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 99c8729d409683efb0544bfe2298092e8db923d12399e7d02d1446761ed0cf99 , build time : Thu, 16 Oct 2025 13:43:15 UTC
  
linux-drivers-sound-6.1.155-4.ph5.x86_64.rpm | size : 1012K , sha256 : bf9c724709ad3a068aeace4a84d8e01d6bb306c0c45da22190713315cc29c6c6 , build time : Thu, 16 Oct 2025 12:41:33 UTC
  
linux-esx-6.1.155-4.ph5.x86_64.rpm | size : 17M , sha256 : a91b670af5080d3a3b4eb179ed61b70b8b840560b13832c3d8602082d43884dc , build time : Thu, 16 Oct 2025 12:41:28 UTC
  
linux-esx-devel-6.1.155-4.ph5.x86_64.rpm | size : 12M , sha256 : 89f2e5ec35948cc63455f6aca33fe70c4de87749f127ee8ecc7aab5a5e717862 , build time : Thu, 16 Oct 2025 12:41:28 UTC
  
linux-esx-docs-6.1.155-4.ph5.x86_64.rpm | size : 9.3M , sha256 : d9b0de243ba354096bdb6dcc75dd0382fa241b6e4793c1a0b4e6acb13733637d , build time : Thu, 16 Oct 2025 12:41:28 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-7.0601155004.ph5.x86_64.rpm | size : 232K , sha256 : 999d53dc932efe39edca5cff2b96373f5b2b7a32f4945cd8bb4a42cd111949f0 , build time : Thu, 16 Oct 2025 13:18:20 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 9f2634a069df9d1a3b417d05f45880effb56646ad2f5153c2b42562f9861b2f4 , build time : Thu, 16 Oct 2025 13:18:20 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-7.0601155004.ph5.x86_64.rpm | size : 96K , sha256 : 4cc0a7c46a6bcc3764cb7539cd088c0f60a6fa1c325f2babe7d632cf693c28af , build time : Thu, 16 Oct 2025 13:18:20 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 6009de3a565b36c33ea586377a278c947b1e47582fad606ebddbff32c2233350 , build time : Thu, 16 Oct 2025 13:18:20 UTC
  
linux-esx-drivers-intel-ice-1.13.7-7.0601155004.ph5.x86_64.rpm | size : 456K , sha256 : dbaad2df457d2b8feba901f1d089129ce79c1bb5e8dfc66a5759fe22089a1973 , build time : Thu, 16 Oct 2025 13:19:12 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 997cd8353880a3ef41112edfc2dcccca8b376841dc99ea99d45f77dbcec1721b , build time : Thu, 16 Oct 2025 13:19:12 UTC
  
linux-python3-perf-6.1.155-4.ph5.x86_64.rpm | size : 216K , sha256 : 022607b2d3bca8723fd97615240d4f440fea3c8466205e79d6ecca1993312994 , build time : Thu, 16 Oct 2025 12:41:33 UTC
  
linux-rt-6.1.155-4.ph5.x86_64.rpm | size : 33M , sha256 : 911e43208f7f2ef0d656067cc7cd07c26e17046f3b179f22b15a389d1158ebfe , build time : Thu, 16 Oct 2025 12:41:33 UTC
  
linux-rt-devel-6.1.155-4.ph5.x86_64.rpm | size : 12M , sha256 : f36f17dcfc7a19d3cdb439837de9896c983df81b1f8a1d660680132a10a3f42d , build time : Thu, 16 Oct 2025 12:41:33 UTC
  
linux-rt-docs-6.1.155-4.ph5.x86_64.rpm | size : 9.3M , sha256 : 15096225751ff39a334543351f16094f62834f2ca8c0e96f5250e656fe935268 , build time : Thu, 16 Oct 2025 12:41:33 UTC
  
linux-rt-drivers-intel-i40e-2.22.18-7.0601155004.ph5.x86_64.rpm | size : 252K , sha256 : 9d6e643268c256f65a11b8384a8584aeae8b5e7736b1b6b52e81aae4304816b3 , build time : Thu, 16 Oct 2025 13:37:12 UTC
  
linux-rt-drivers-intel-i40e-2.23.17-7.0601155004.ph5.x86_64.rpm | size : 256K , sha256 : 4a6acdd0e47bae6eb0610acf0205a89f6e0d1799cda19e54f42b279d706212cc , build time : Thu, 16 Oct 2025 13:37:12 UTC
  
linux-rt-drivers-intel-i40e-2.25.7-5.0601155004.ph5.x86_64.rpm | size : 260K , sha256 : 2c4b868bc80d821f23c54781ebba5c092988181a75514dacb19311f5010fab49 , build time : Thu, 16 Oct 2025 13:37:12 UTC
  
linux-rt-drivers-intel-i40e-docs-2.22.18-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 3ffc1b69ad6f5fa015630b5a8240b042f846ae5e466fe35be1080baba9ad0bbc , build time : Thu, 16 Oct 2025 13:37:12 UTC
  
linux-rt-drivers-intel-i40e-docs-2.23.17-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 47788d7c95611f46ae828bfed1147516d713a11750e2a9fa5a1bcea176381600 , build time : Thu, 16 Oct 2025 13:37:12 UTC
  
linux-rt-drivers-intel-i40e-docs-2.25.7-5.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : d675f6e5c1407452193d9ebfb921ec294a530e0540fa7166e4b0761a965d068b , build time : Thu, 16 Oct 2025 13:37:12 UTC
  
linux-rt-drivers-intel-iavf-4.11.1-5.0601155004.ph5.x86_64.rpm | size : 108K , sha256 : c7f859d912128f792eb6007b7e90a9d284eee7ba0f1f284df9fc218d638377a7 , build time : Thu, 16 Oct 2025 13:38:13 UTC
  
linux-rt-drivers-intel-iavf-4.5.3-7.0601155004.ph5.x86_64.rpm | size : 88K , sha256 : 956e531099dea9dae37cf2d4beddd8059acb70a4182415a4ea4855781e59a5e6 , build time : Thu, 16 Oct 2025 13:38:14 UTC
  
linux-rt-drivers-intel-iavf-4.8.2-7.0601155004.ph5.x86_64.rpm | size : 100K , sha256 : 85fa75bb495910b045a8131b371b25e02f48b4213029caca840a932a7cd19e3f , build time : Thu, 16 Oct 2025 13:38:17 UTC
  
linux-rt-drivers-intel-iavf-4.9.5-7.0601155004.ph5.x86_64.rpm | size : 104K , sha256 : 674bd6173c7cbe695581066dff5f784205e8d9a37868e4910a9e571b51f952fb , build time : Thu, 16 Oct 2025 13:38:58 UTC
  
linux-rt-drivers-intel-iavf-docs-4.11.1-5.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : d4b00d47dc35864ac337c2177abe34724804c35c25c395664f3b01f8f67c7fad , build time : Thu, 16 Oct 2025 13:38:13 UTC
  
linux-rt-drivers-intel-iavf-docs-4.5.3-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 11f1436f8110fd840625573fec318c58c875715eaf38fc8843f50d7f50731f73 , build time : Thu, 16 Oct 2025 13:38:14 UTC
  
linux-rt-drivers-intel-iavf-docs-4.8.2-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 30a91fd6f68d430f5ab26a848315aa17a252cde94ef0c1f8c42b3796a2a26cfe , build time : Thu, 16 Oct 2025 13:38:17 UTC
  
linux-rt-drivers-intel-iavf-docs-4.9.5-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : d2e18a7fbfe032a9765ca73a98906a6ba9490ade69a8973eaa9f5e29eab725d9 , build time : Thu, 16 Oct 2025 13:38:58 UTC
  
linux-rt-drivers-intel-ice-1.11.14-7.0601155004.ph5.x86_64.rpm | size : 464K , sha256 : cab28c30d91a73b318c6442ebc2d3365eba65abffaa36baa9e58ac694dd6fd74 , build time : Thu, 16 Oct 2025 13:39:02 UTC
  
linux-rt-drivers-intel-ice-1.12.7-7.0601155004.ph5.x86_64.rpm | size : 480K , sha256 : cf7ff60e9a10a616055aa560e4c3be872d959383386cab68d22f09dc0619f70a , build time : Thu, 16 Oct 2025 13:39:03 UTC
  
linux-rt-drivers-intel-ice-1.13.7-7.0601155004.ph5.x86_64.rpm | size : 492K , sha256 : 15d6a1546bc08e102bf2ca8794555e26a6b6143b3936d9b3732db2b865650e41 , build time : Thu, 16 Oct 2025 13:39:50 UTC
  
linux-rt-drivers-intel-ice-1.14.9-5.0601155004.ph5.x86_64.rpm | size : 500K , sha256 : a03c53481e616e2ecf03b2279beae9df6f73be167b32adc331f41a9911a80860 , build time : Thu, 16 Oct 2025 13:40:20 UTC
  
linux-rt-drivers-intel-ice-1.9.11-7.0601155004.ph5.x86_64.rpm | size : 420K , sha256 : da4338c1faddda8cca892d5f18dff658909e73794711924333b28e62b5491e1c , build time : Thu, 16 Oct 2025 13:40:32 UTC
  
linux-rt-drivers-intel-ice-docs-1.11.14-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : d1d718bfce1650b54d0ce78c5d44c9642ab60b5b59472a83787f9a7340e0d2ec , build time : Thu, 16 Oct 2025 13:39:02 UTC
  
linux-rt-drivers-intel-ice-docs-1.12.7-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : d3ee57ae4e771c0376f09c16e3c640c343c16c56e5fe4d5c1736c3ab356e3c7f , build time : Thu, 16 Oct 2025 13:39:03 UTC
  
linux-rt-drivers-intel-ice-docs-1.13.7-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : f51d30904fce2864c9190f61b539f21985cb9d178b609dcbb96f282458d11064 , build time : Thu, 16 Oct 2025 13:39:50 UTC
  
linux-rt-drivers-intel-ice-docs-1.14.9-5.0601155004.ph5.x86_64.rpm | size : 52K , sha256 : 6442b4f9d74cfab90ef4de245027facd33d5b71e528f9bdcb9349442b3c13be0 , build time : Thu, 16 Oct 2025 13:40:20 UTC
  
linux-rt-drivers-intel-ice-docs-1.9.11-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : a0318dcd4d7525edaf12683079d5ffd4aadbcd956b21de9d2418e14d31c6cc7e , build time : Thu, 16 Oct 2025 13:40:32 UTC
  
linux-rt-stalld-ebpf-plugin-6.1.155-4.ph5.x86_64.rpm | size : 104K , sha256 : 5b673c85712798a26dd13f68805dd6e64daf4b1c34fb1ad2fda087659d91265f , build time : Thu, 16 Oct 2025 12:41:33 UTC
  
linux-tools-6.1.155-4.ph5.x86_64.rpm | size : 2.1M , sha256 : 995912a128cddc61d2a44cb809a95ab594bbbcb1506eefbf544d6cbea54ab457 , build time : Thu, 16 Oct 2025 12:41:33 UTC
  
linux-esx-6.1.155-4.ph5.x86_64.rpm | size : 17M , sha256 : a91b670af5080d3a3b4eb179ed61b70b8b840560b13832c3d8602082d43884dc , build time : Thu, 16 Oct 2025 12:41:28 UTC
  
linux-esx-devel-6.1.155-4.ph5.x86_64.rpm | size : 12M , sha256 : 89f2e5ec35948cc63455f6aca33fe70c4de87749f127ee8ecc7aab5a5e717862 , build time : Thu, 16 Oct 2025 12:41:28 UTC
  
linux-esx-docs-6.1.155-4.ph5.x86_64.rpm | size : 9.3M , sha256 : d9b0de243ba354096bdb6dcc75dd0382fa241b6e4793c1a0b4e6acb13733637d , build time : Thu, 16 Oct 2025 12:41:28 UTC
  
linux-esx-drivers-intel-i40e-2.22.18-7.0601155004.ph5.x86_64.rpm | size : 232K , sha256 : 999d53dc932efe39edca5cff2b96373f5b2b7a32f4945cd8bb4a42cd111949f0 , build time : Thu, 16 Oct 2025 13:18:20 UTC
  
linux-esx-drivers-intel-i40e-docs-2.22.18-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 9f2634a069df9d1a3b417d05f45880effb56646ad2f5153c2b42562f9861b2f4 , build time : Thu, 16 Oct 2025 13:18:20 UTC
  
linux-esx-drivers-intel-iavf-4.9.5-7.0601155004.ph5.x86_64.rpm | size : 96K , sha256 : 4cc0a7c46a6bcc3764cb7539cd088c0f60a6fa1c325f2babe7d632cf693c28af , build time : Thu, 16 Oct 2025 13:18:20 UTC
  
linux-esx-drivers-intel-iavf-docs-4.9.5-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 6009de3a565b36c33ea586377a278c947b1e47582fad606ebddbff32c2233350 , build time : Thu, 16 Oct 2025 13:18:20 UTC
  
linux-esx-drivers-intel-ice-1.13.7-7.0601155004.ph5.x86_64.rpm | size : 456K , sha256 : dbaad2df457d2b8feba901f1d089129ce79c1bb5e8dfc66a5759fe22089a1973 , build time : Thu, 16 Oct 2025 13:19:12 UTC
  
linux-esx-drivers-intel-ice-docs-1.13.7-7.0601155004.ph5.x86_64.rpm | size : 12K , sha256 : 997cd8353880a3ef41112edfc2dcccca8b376841dc99ea99d45f77dbcec1721b , build time : Thu, 16 Oct 2025 13:19:12 UTC
