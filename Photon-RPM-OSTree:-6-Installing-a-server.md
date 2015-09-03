This is the server that is going to be used by a system administrator or a package installer developer to compose filesystem trees. Assuming you've already downloaded the [[Photon ISO File|https://bintray.com/artifact/download/vmware/photon/iso/1.0TP2/x86_64/photon-1.0TP2.iso]], created a new VM in Fusion, Workstation or ESXi box, and went through the steps common to all installation profiles (license agreement, disk partitioning), select the "Photon OSTree Server" option and continue with setting up a host name (like photon-srv1) and a root password.

The server is created, and you are informed that OSTree repository is exposed via http. Now login and get the machine's IP address, you will need it to pass it to the hosts that want to connect to it.  
The Apache web server is configured to only serve http requests. If you want to also serve https, you need to take additional steps - install certificates specific to your organization.  
You may also want to ask your network administrator for a static IP, get a pretty host name and register the Photon server with company's DNS.

Now you are ready to customize the filetree image to be downloaded by hosts, but before that, go to next page to [[install your own host connected to this server|Photon-RPM-OSTree:-Installing-a-host-against-a-custom-server-repo]], as it's more natural to test the server and host in parallel.

[[Back to main page|Photon-RPM-OSTree:-a-simple-guide]] | [[Previous page|Photon-RPM-OSTree:-5-Host-updating-operations]] | [[Next page >|Photon-RPM-OSTree:-7-Installing-a-host-against-a-custom-server-repo]]