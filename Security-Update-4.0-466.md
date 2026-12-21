



# Important Photon OS Security Update

## Summary

Advisory Id     : PHSA-2023-4.0-0466

Type            : Security

Severity        : ['Important', 'Moderate']

Issue date      : 2023-09-07

Affected Release: 4.0

## Details

Updates of ['apache-tomcat', 'libssh', 'linux', 'linux-rt', 'linux-secure'] packages of Photon OS have been released.
## Affected Packages

### Important

apache-tomcat - ['[CVE-2023-34981](https://nvd.nist.gov/vuln/detail/CVE-2023-34981)']

linux - ['[CVE-2023-2007](https://nvd.nist.gov/vuln/detail/CVE-2023-2007)']

linux-rt - ['[CVE-2023-2007](https://nvd.nist.gov/vuln/detail/CVE-2023-2007)']

linux-secure - ['[CVE-2023-2007](https://nvd.nist.gov/vuln/detail/CVE-2023-2007)']

### Moderate

libssh - ['[CVE-2023-1667](https://nvd.nist.gov/vuln/detail/CVE-2023-1667)', '[CVE-2023-2283](https://nvd.nist.gov/vuln/detail/CVE-2023-2283)']

## Solution

Update the affected packages (tdnf update package)

Note: For packages ['linux', 'linux-rt', 'linux-secure'] after updating, a reboot is required for taking effect.
## Updated Packages Information

apache-tomcat-8.5.93-1.ph4.noarch.rpm | size : 8.0M , sha256 : 7a545b6eb468163ba4a9b1a8b58b19f6e7fc144199fe253146f6feb12bf2031b , build time : Wed, 06 Sep 2023 19:04:37 UTC

apache-tomcat-webapps-8.5.93-1.ph4.noarch.rpm | size : 100K , sha256 : d882bc08f312911fb7757aad85cd497559695e75b2b6b3162fd0f3a0b22df581 , build time : Wed, 06 Sep 2023 19:04:37 UTC

libssh-0.10.5-1.ph4.x86_64.rpm | size : 208K , sha256 : 0ba52b0b61a67e7e2e65efe70bce42ed65a1e8ebcfbae09ea58c8d769828fab7 , build time : Wed, 06 Sep 2023 19:04:43 UTC

libssh-config-0.10.5-1.ph4.noarch.rpm | size : 8.0K , sha256 : 48909435c8db4b885aa1a7673d740f0c6b8928fe1b50b53d4085a3b7cd20111b , build time : Wed, 06 Sep 2023 19:04:43 UTC

libssh-devel-0.10.5-1.ph4.x86_64.rpm | size : 40K , sha256 : 1730badf830e0132c6fa0d2658a9f43ef196c46af17e6b88d2596dac5a3414b9 , build time : Wed, 06 Sep 2023 19:04:43 UTC

linux-5.10.190-2.ph4.x86_64.rpm | size : 32M , sha256 : 9011b477d603f2093e79750d33942cd8411cbf7beaa089e703b0808aeb5c311e , build time : Wed, 06 Sep 2023 20:18:47 UTC

linux-aws-5.10.190-2.ph4.x86_64.rpm | size : 25M , sha256 : a4fead81e1afc5f3f7c700e2e64181e04d7ebee4910e75a570bae7ea1a3d9f33 , build time : Thu, 07 Sep 2023 15:22:15 UTC

linux-aws-devel-5.10.190-2.ph4.x86_64.rpm | size : 12M , sha256 : 04a18b7738c8d11a72d2196d93a1c3f810d7f3ca5d8eec7639689fbaf0b987c8 , build time : Thu, 07 Sep 2023 15:22:15 UTC

linux-aws-docs-5.10.190-2.ph4.x86_64.rpm | size : 7.8M , sha256 : fb9a720986c076df1a712886f1fd6ac8b24cae1b358560c824d9294aa34b421d , build time : Thu, 07 Sep 2023 15:22:15 UTC

linux-aws-drivers-gpu-5.10.190-2.ph4.x86_64.rpm | size : 2.3M , sha256 : 168951858729d5c07f0a5fbb0a92d88d77ed3b5237be51b6c3ae5ab6f4d21fcb , build time : Thu, 07 Sep 2023 15:22:15 UTC

linux-aws-oprofile-5.10.190-2.ph4.x86_64.rpm | size : 48K , sha256 : 29ffd529807979ae151c34823a57e06fa710e414caf2d195b798eca131cb8ca3 , build time : Thu, 07 Sep 2023 15:22:15 UTC

linux-aws-sound-5.10.190-2.ph4.x86_64.rpm | size : 272K , sha256 : 5fbfa7cc82235690c77274169239868ffa917a149f282141d2c9f5f9fc0b589a , build time : Thu, 07 Sep 2023 15:22:15 UTC

linux-devel-5.10.190-2.ph4.x86_64.rpm | size : 12M , sha256 : 963e132118dd80d16fecc9c4f57330d093e3f18b488ec01c3a3d39a8f148d4f6 , build time : Wed, 06 Sep 2023 19:04:47 UTC

linux-docs-5.10.190-2.ph4.x86_64.rpm | size : 7.9M , sha256 : c56b9e1592d4a52e81631a0e6088cfa7cff36322dc6c60c1cade91257061883a , build time : Wed, 06 Sep 2023 19:04:47 UTC

linux-drivers-gpu-5.10.190-2.ph4.x86_64.rpm | size : 3.8M , sha256 : 7133ad46082fd4a5b53b46b9d4588633edba556fabd21acf701e9ff6fdfe1fbc , build time : Wed, 06 Sep 2023 19:04:47 UTC

linux-drivers-intel-sgx-5.10.190-2.ph4.x86_64.rpm | size : 60K , sha256 : 155423d9404186f36e0061d1a7b58835c3f6bf5e170e3e3dfdbe97f858168087 , build time : Wed, 06 Sep 2023 19:04:47 UTC

linux-drivers-sound-5.10.190-2.ph4.x86_64.rpm | size : 664K , sha256 : a93dd45ca7b3b8d94a534e8ae27caaf841677530be80b3a5410b0cddea21f9d9 , build time : Wed, 06 Sep 2023 19:04:47 UTC

linux-esx-5.10.190-2.ph4.x86_64.rpm | size : 15M , sha256 : 574c85550ccb17344bb14402fd4b4d489924ea25553cee925e126a12bf093e30 , build time : Thu, 07 Sep 2023 17:03:52 UTC

linux-esx-devel-5.10.190-2.ph4.x86_64.rpm | size : 11M , sha256 : 831b0971cb068e5c24e2a3202eb4e62405e7cb777d47769f2bbfd769ba3874c5 , build time : Thu, 07 Sep 2023 15:21:56 UTC

linux-esx-docs-5.10.190-2.ph4.x86_64.rpm | size : 7.8M , sha256 : c1af0941e9295202a1336dd5f51c8a955ff62f4ce601a6f1dd854537dd2bdf63 , build time : Thu, 07 Sep 2023 15:21:56 UTC

linux-oprofile-5.10.190-2.ph4.x86_64.rpm | size : 68K , sha256 : 0b8304a49ff9f64f3facbb964564ea97cb9844f72c17948135b889fced03a062 , build time : Wed, 06 Sep 2023 19:04:47 UTC

linux-python3-perf-5.10.190-2.ph4.x86_64.rpm | size : 176K , sha256 : 60c73ecf0f1e1c89e68df386a95d52ae3fd61bfd35078c82ff09ce7c2001d3a1 , build time : Wed, 06 Sep 2023 19:04:47 UTC

linux-rt-5.10.190-2.ph4.x86_64.rpm | size : 31M , sha256 : 5ba3f941519c78d79e2ec80df3d6d55df0b183f9b3ceb6c5f7dc7b89c0221776 , build time : Wed, 06 Sep 2023 20:18:43 UTC

linux-rt-devel-5.10.190-2.ph4.x86_64.rpm | size : 12M , sha256 : 6adf939e4a5fb34aafec91e37109133958afff1ebf0a5d918b676ea328f6d95c , build time : Wed, 06 Sep 2023 19:04:54 UTC

linux-rt-docs-5.10.190-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 65f607794886026a69823bfaf21d4a3dece7f35f5a5bd95260ce1ce44c83add1 , build time : Wed, 06 Sep 2023 19:04:54 UTC

linux-secure-5.10.190-2.ph4.x86_64.rpm | size : 26M , sha256 : 10d6cc051a40e3f406969cf6886d24e54c531dfe52b5f4da15e6a0c399676748 , build time : Wed, 06 Sep 2023 20:18:06 UTC

linux-secure-devel-5.10.190-2.ph4.x86_64.rpm | size : 12M , sha256 : a699f7dfa08b21e060f5ca847f4497ea4ab1fe367db5c220c9b06dfe851815e1 , build time : Wed, 06 Sep 2023 19:04:43 UTC

linux-secure-docs-5.10.190-2.ph4.x86_64.rpm | size : 7.8M , sha256 : 7914cc22b83512e03183b167bae8bc7aea8629c5e0b3eb53ad0671f9b1f91f0b , build time : Wed, 06 Sep 2023 19:04:43 UTC

linux-tools-5.10.190-2.ph4.x86_64.rpm | size : 1.7M , sha256 : 0a515d047f633fe215a465a8df7b9dfe4128df5a5fc9336a53ff65c4517a324d , build time : Wed, 06 Sep 2023 19:04:47 UTC
