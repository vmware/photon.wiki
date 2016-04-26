This is the server that is going to be used by a system administrator or a package installer developer to compose filesystem trees. Assuming you've already downloaded the [[Photon ISO File|https://bintray.com/artifact/download/vmware/photon/photon-1.0-a6f0f63.iso]], created a new VM in Fusion, Workstation or ESXi box, and went through the steps common to all installation profiles (license agreement, disk partitioning), select the "Photon OSTree Server" option and continue with setting up a host name (like photon-srv) and a root password.

![PhotonChooseServer](https://cloud.githubusercontent.com/assets/13158414/14802949/1c5f92b8-0b0a-11e6-8d69-96e62218dfcb.png)

![PhotonServerLogin](https://cloud.githubusercontent.com/assets/13158414/14802957/2f5ed7e8-0b0a-11e6-960d-04c6202b0c4e.png)

Once the server boots, and you are informed that RPM-OSTree repository is exposed via http. 
The Apache web server is configured to only serve http requests. If you want to also serve https, you need to take additional steps - install certificates specific to your organization.  

Now login and get the machine's IP address, you will need it to pass it to the Photon RPM-OSTree hosts that want to connect to this server.
You may also want to ask your network administrator for a static IP, registered to your company's DNS, so your users who install Photon RPM-OSTree hosts will enter a pretty name like photon-srv.mycompany.com, rather than remember a numeric IP address.

You are ready now to customize the filetree image to be downloaded by hosts, but before that, go to next page to [[install your own host connected to this server|Photon-RPM-OSTree:-5-Installing-a-host-against-a-custom-server-repository]], as it's more natural to test the server and host in parallel.

[[Back to main page|Photon-RPM-OSTree:-a-simple-guide]] | [[Previous page|Photon-RPM-OSTree:-5-Host-updating-operations]] | [[Next page >|Photon-RPM-OSTree:-7-Installing-a-host-against-a-custom-server-repository]]